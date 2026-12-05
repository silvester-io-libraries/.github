Requires Bash, authenticated `op` and `gh` CLIs. Run without shell tracing.

## Local
```bash
(
  set -e
  reference='op://Silvester IO/github.credentials.service-account.nuget-restore-token'
  username="$(op read "$reference/username")"
  token="$(op read "$reference/password")"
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
  repository='silvester-io-libraries/library-dotnet-client-albert-heijn'
  reference='op://Silvester IO/github.credentials.service-account.nuget-restore-token'
  username="$(op read "$reference/username")"
  token="$(op read "$reference/password")"
  test -n "$username" && test -n "$token" || exit 1
  printf '%s' "$token" | gh secret set NUGET_RESTORE_TOKEN -R "$repository"
  printf '%s' "$username" | gh secret set NUGET_RESTORE_USERNAME -R "$repository"
)
```

##### Verify Repository Secrets
```bash
gh secret list -R silvester-io-libraries/library-dotnet-client-albert-heijn | grep NUGET_RESTORE
```
