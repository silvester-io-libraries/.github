## Prerequisites

Install the 1Password CLI (`op`) and GitHub CLI (`gh`). Sign in to 1Password with access to the `Silvester IO` vault, and authenticate `gh` with permission to manage Actions secrets in the target repository.

The examples use Bash (including Git Bash on Windows). The credentials are read from the 1Password item `github.credentials.service-account.nuget-restore-token` in the `Silvester IO` vault. The examples assume the item uses the standard `username` and `password` fields; if the PAT is stored under a different field label, adjust the secret reference, not the secret value.

## Local

Register the NuGet source using the service-account credentials from 1Password:

```bash
(
  set -e
  secret_reference='op://Silvester IO/github.credentials.service-account.nuget-restore-token'
  username="$(op read "$secret_reference/username")"
  token="$(op read "$secret_reference/password")"
  test -n "$username" && test -n "$token" || exit 1

  dotnet nuget add source "https://nuget.pkg.github.com/silvester-io-libraries/index.json" \
    --name "silvester-io-libraries" \
    --username "$username" \
    --password "$token"
)
```

If the source already exists, use `dotnet nuget update source` instead, with `--source` followed by the feed URL. NuGet encrypts stored passwords on Windows by default; on platforms without password encryption, prefer supplying credentials at restore time instead of storing them in clear text. The local NuGet command passes the resolved password as a process argument, so run it only on a trusted machine.

## Actions

Workflows need the service-account PAT secrets. GitHub Free organizations cannot make organization-level Actions secrets available to private repositories, so provision these secrets for each private repository that needs to restore packages.

##### Add Repository Secrets

Change only the repository name. Both credentials are resolved from 1Password and passed to `gh secret set` through standard input, not as command-line arguments. Existing secrets are updated if present.

```bash
(
  set -e
  repository='silvester-io-libraries/library-dotnet-client-albert-heijn'
  secret_reference='op://Silvester IO/github.credentials.service-account.nuget-restore-token'
  username="$(op read "$secret_reference/username")"
  token="$(op read "$secret_reference/password")"
  test -n "$username" && test -n "$token" || exit 1

  printf '%s' "$token" | gh secret set NUGET_RESTORE_TOKEN -R "$repository"
  printf '%s' "$username" | gh secret set NUGET_RESTORE_USERNAME -R "$repository"
)
```

Do not enable shell tracing (`set -x`) when running commands that handle credentials.

##### Verify Repository Has Secrets

```bash
gh secret list -R silvester-io-libraries/library-dotnet-client-albert-heijn | grep NUGET_RESTORE
```

This lists secret names and update times, not their values. Both `NUGET_RESTORE_TOKEN` and `NUGET_RESTORE_USERNAME` should be present.
