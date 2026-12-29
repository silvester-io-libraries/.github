Requires Bash, authenticated `op` and `gh` CLIs. Run without shell tracing.

## Local
```bash
(
  set -e
  reference='op://Silvester IO/github.credentials.service-account.nuget-restore-token'
  username="$(op read "$reference/username")"
  token="$(op read "$reference/credential")"
  test -n "$username" && test -n "$token" || exit 1
  dotnet nuget add source "https://nuget.pkg.github.com/silvester-io-libraries/index.json" --name "silvester-io-libraries" --username "$username" --password "$token"
)
```

## Actions
GitHub Free requires repository-level secrets for private repositories.

##### Add Repository Secrets
```bash
(
  set -e
  organizations="$(gh api --paginate user/orgs --jq '.[].login')"
  test -n "$organizations" || exit 1
  mapfile -t choices <<< "$organizations"
  PS3="Organization: "
  select organization in "${choices[@]}"; do
    if [[ -n "$organization" ]]; then break; fi
  done
  test -n "$organization" || exit 1
  read -rp "Repository: " repository_name
  [[ "$repository_name" =~ ^[a-zA-Z0-9._-]+$ ]] || exit 1
  repository="$organization/$repository_name"
  gh repo view "$repository" --json name --jq .name >/dev/null

  reference='op://Silvester IO/github.credentials.service-account.nuget-restore-token'
  username="$(op read "$reference/username")"
  token="$(op read "$reference/credential")"
  test -n "$username" && test -n "$token" || exit 1
  printf '%s' "$token" | gh secret set NUGET_RESTORE_TOKEN -R "$repository"
  printf '%s' "$username" | gh secret set NUGET_RESTORE_USERNAME -R "$repository"
  gh secret list -R "$repository" | grep NUGET_RESTORE
)
```

