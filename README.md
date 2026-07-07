# Cloudsmith CLI Setup Action

[![Test Status](https://github.com/cloudsmith-io/cloudsmith-cli-action/actions/workflows/test.yml/badge.svg)](https://github.com/cloudsmith-io/cloudsmith-cli-action/actions/workflows/test.yml)
[![GitHub Marketplace](https://img.shields.io/badge/Marketplace-Cloudsmith%20CLI%20Install-blue.svg?colorA=24292e&colorB=0366d6&style=flat&longCache=true&logo=github)](https://github.com/marketplace/actions/cloudsmith-cli-install-action)
[![License](https://img.shields.io/github/license/cloudsmith-io/cloudsmith-cli-action.svg)](LICENSE)
[![Version](https://img.shields.io/github/v/release/cloudsmith-io/cloudsmith-cli-action.svg)](https://github.com/cloudsmith-io/cloudsmith-cli-action/releases)

Installs the standalone [Cloudsmith CLI](https://github.com/cloudsmith-io/cloudsmith-cli) binary, adds it to `PATH`, and configures API key or OIDC authentication for the rest of your job. No Python or Node.js required. 🚀

Runs on Linux, macOS, and Windows runners, including ARM64.

## Usage with OIDC (recommended)

Cloudsmith OIDC [documentation](https://docs.cloudsmith.com/authentication/openid-connect). The workflow (or job) needs the `id-token: write` permission; the CLI exchanges the GitHub OIDC token for a Cloudsmith token on its first authenticated command.

```yaml
permissions:
  id-token: write
  contents: read

steps:
  - uses: cloudsmith-io/cloudsmith-cli-action@v3
    with:
      oidc-namespace: 'your-namespace'
      oidc-service-slug: 'your-service-account-slug'

  - run: cloudsmith whoami
```

## Usage with an API Key

Personal API keys can be found [here](https://cloudsmith.io/user/settings/api/). For CI/CD deployments we recommend [Service Accounts](https://docs.cloudsmith.com/accounts-and-teams/service-accounts).

```yaml
steps:
  - uses: cloudsmith-io/cloudsmith-cli-action@v3
    with:
      api-key: ${{ secrets.CLOUDSMITH_API_KEY }}

  - run: cloudsmith whoami
```

## Inputs

| Input | Description | Required | Default |
|-------|-------------|----------|---------|
| `cli-version` | Cloudsmith CLI version to install, e.g. `1.19.2` | No | `latest` |
| `install-directory` | Root directory for versioned CLI installations | No | `RUNNER_TEMP/cloudsmith-cli` |
| `api-key` | Cloudsmith API key | No | - |
| `oidc-namespace` | Cloudsmith organisation/namespace for OIDC | No | - |
| `oidc-service-slug` | Cloudsmith service account slug for OIDC | No | - |
| `oidc-audience` | Audience to request for the GitHub OIDC token | No | `https://github.com/{repository-owner}` |
| `api-host` | API host override for Cloudsmith | No | - |
| `api-proxy` | API proxy for Cloudsmith | No | - |
| `api-ssl-verify` | Verify SSL certificates for the Cloudsmith API (`true`/`false`) | No | CLI default |
| `api-user-agent` | User agent override for the Cloudsmith API | No | - |
| `verify-auth` | Run `cloudsmith whoami` after setup to verify authentication | No | `false` |

Either `api-key` or the `oidc-namespace`/`oidc-service-slug` pair must be provided.

## Outputs

| Output | Description |
|--------|-------------|
| `cli-version` | Resolved Cloudsmith CLI version |
| `target` | Resolved binary target, e.g. `linux-x86_64-gnu` |
| `cli-path` | Absolute path to the Cloudsmith CLI executable |
| `bin-directory` | Directory added to `PATH` for subsequent steps |

## Environment Variables Set for Later Steps

Depending on the inputs, the action exports: `CLOUDSMITH_API_KEY`, or `CLOUDSMITH_ORG` + `CLOUDSMITH_SERVICE_SLUG` + `CLOUDSMITH_OIDC_AUDIENCE`, plus `CLOUDSMITH_API_HOST`, `CLOUDSMITH_API_PROXY`, `CLOUDSMITH_API_USER_AGENT`, and `CLOUDSMITH_WITHOUT_API_SSL_VERIFY` when the matching inputs are set.

## Migrating from v2

v3 installs the standalone CLI binary instead of the Python package, and the CLI itself now performs the OIDC token exchange. Existing v2 workflows that set `api-key` or `oidc-namespace`/`oidc-service-slug` work unchanged, including the default OIDC audience (`https://github.com/{repository-owner}`).

The following v2 inputs and outputs were removed:

| Removed (v2) | Type | Migration |
|--------------|------|-----------|
| `pip-install` | input | Remove. The standalone binary is always installed; Python is no longer used. |
| `oidc-auth-only` | input | Remove. The action no longer exchanges tokens, so there is no install-free auth mode. If you only need a Cloudsmith token without the CLI, request it directly from the [Cloudsmith OIDC endpoint](https://docs.cloudsmith.com/authentication/openid-connect). |
| `oidc-auth-retry` | input | Remove. The CLI handles the token exchange, including retries. |
| `oidc-token-validate` | input | Remove. Use `verify-auth: 'true'` to verify authentication after setup. |
| `executable-path` | input | Use `install-directory` to choose where the CLI is installed. The exact location is available in the `cli-path` and `bin-directory` outputs. |
| `oidc-token` | output | Removed by design; the action never holds a Cloudsmith token. Authenticate follow-up API calls with the CLI, or fetch a token yourself from the OIDC endpoint. |

Behaviour changes:

- The CLI is authenticated lazily: with OIDC inputs, the token exchange happens on the first authenticated CLI command rather than during this action. Set `verify-auth: 'true'` to fail fast on bad credentials.
- A config file is no longer written; `api-host`, `api-proxy`, `api-ssl-verify`, and `api-user-agent` are exported as `CLOUDSMITH_*` environment variables instead.

## Example: Publish a Package

For all supported package formats and upload commands please visit our [Supported Formats](https://docs.cloudsmith.com/formats) page.

```yaml
name: Publish Python Package

on:
  push:
    branches:
      - main

permissions:
  id-token: write
  contents: read

jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install Cloudsmith CLI
        uses: cloudsmith-io/cloudsmith-cli-action@v3
        with:
          oidc-namespace: 'your-namespace'
          oidc-service-slug: 'your-service-account-slug'

      - name: Push package to Cloudsmith
        run: |
          cloudsmith push python your-namespace/your-repository dist/*.tar.gz
```

## Contribution

Please check our [CONTRIBUTION](CONTRIBUTION.md) doc for more information. 🤝

## License

This project is licensed under the MIT License - see the LICENSE file for details. 📄

## Support

If you have any questions or need further assistance, please open an issue on GitHub. We're here to help! Alternatively, you can contact us at [support.cloudsmith.com](https://support.cloudsmith.com/).
