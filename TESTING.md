# Manual Testing (v3)

> Local working notes — delete before opening a PR.

The vendored installer defaults to the public test repo
`bart-demo-org-terraform/cli-binary-release-test`, which has the CLI v1.19.2
binary archives and per-target manifests published. No installer overrides are
needed for these tests.

## 1. Push the branch somewhere runnable

The branch is local-only. To exercise the workflows, push it to a fork or a
private test repo:

```sh
cd ~/github/cloudsmith-cli-action
git remote add fork git@github.com:<you>/cloudsmith-cli-action.git   # once
git push fork feat/v3-composite-action
```

`test.yml` triggers on any push, so the run starts immediately (Actions tab →
"Test"). It can also be started via workflow_dispatch.

## 2. What runs without any configuration

On a bare fork (no secrets/vars), these jobs must pass:

- **Lint shell / Lint PowerShell / Vendored installer drift check**
- **Install (ubuntu-latest / ubuntu-24.04-arm / macos-latest / windows-latest)** —
  installs the CLI with placeholder OIDC inputs (env-only, no exchange), checks
  `cloudsmith` is on PATH, outputs are set, and
  `CLOUDSMITH_ORG` / `CLOUDSMITH_SERVICE_SLUG` /
  `CLOUDSMITH_OIDC_AUDIENCE=https://github.com/<owner>` are exported.
- **Install pinned version** — `cli-version: 1.19.2` + custom
  `install-directory` + explicit `oidc-audience`.
- **Input validation** — asserts the action fails with no auth inputs, with an
  incomplete OIDC pair, and on `verify-auth: true` with a bad API key.

The api-key and OIDC auth jobs are skipped until configured (below).

## 3. API-key auth test

1. Fork repo → Settings → Secrets and variables → Actions → Secrets →
   add `CLOUDSMITH_API_KEY` (a valid key; a `bart-demo-org-terraform`
   service-account key works).
2. Re-run the workflow (or push again).
3. **API key auth (ubuntu/macos/windows)** jobs now run: the action sets
   `CLOUDSMITH_API_KEY`, `verify-auth: true` runs `cloudsmith whoami` inside
   the action, and a follow-up step runs `cloudsmith whoami` from PATH.

Note: the key previously stored on the fork was invalid and caused 401s —
verify the secret is current before blaming the action.

## 4. OIDC auth test

Prerequisites on the Cloudsmith side (org `bart-demo-org-terraform`):

1. An OIDC provider configured under Organization → Settings → OpenID Connect:
   - Provider URL: `https://token.actions.githubusercontent.com`
   - Claims matching the workflow's GitHub token, e.g.
     `{"repository_owner": "<your-github-user-or-org>"}` (any claim from the
     GitHub OIDC token works; `repository_owner` is the simplest for a fork).
   - Service account: `tf-test-service-cs` (or your own).
2. The default audience the action requests is `https://github.com/<owner>` —
   if the provider restricts audiences, allow that value.

On the fork: Settings → Secrets and variables → Actions → Variables →

- `CLOUDSMITH_NAMESPACE` = `bart-demo-org-terraform`
- `CLOUDSMITH_SERVICE_SLUG` = `tf-test-service-cs`

Re-run the workflow. **OIDC auth (ubuntu/macos/windows)** jobs now run; the
workflow already grants `id-token: write` on those jobs. The CLI performs the
token exchange during `cloudsmith whoami`.

## 5. Expected outputs (spot checks)

- Action log ends with
  `Cloudsmith CLI 1.19.2 is available at <path>/cloudsmith[.exe]`.
- Step outputs: `cli-version=1.19.2`,
  `target` ∈ {`linux-x86_64-gnu`, `linux-aarch64-gnu`, `macos-arm64`,
  `windows-x86_64`}, `cli-path`, `bin-directory`.
- `cloudsmith whoami` prints the service account identity, exits 0.
- With a bad key and `verify-auth: true`, the action step fails.

## 6. Local (no GitHub) smoke test of the wrapper

```sh
cd /tmp && mkdir -p gha && cd gha && touch env path out && mkdir -p rt
env -i PATH="/usr/bin:/bin" HOME="$HOME" \
  GITHUB_ENV="$PWD/env" GITHUB_PATH="$PWD/path" GITHUB_OUTPUT="$PWD/out" \
  RUNNER_TEMP="$PWD/rt" GITHUB_REPOSITORY_OWNER=me \
  GITHUB_ACTION_PATH=~/github/cloudsmith-cli-action \
  ACTIONS_ID_TOKEN_REQUEST_URL=https://example.invalid \
  INPUT_CLI_VERSION=latest INPUT_OIDC_NAMESPACE=ns INPUT_OIDC_SERVICE_SLUG=svc \
  INPUT_INSTALL_DIRECTORY= INPUT_API_KEY= INPUT_OIDC_AUDIENCE= INPUT_API_HOST= \
  INPUT_API_PROXY= INPUT_API_SSL_VERIFY= INPUT_API_USER_AGENT= INPUT_VERIFY_AUTH=false \
  bash ~/github/cloudsmith-cli-action/scripts/setup.sh
cat env path out
```

Reminder: this Mac's keyring holds an invalid Cloudsmith API key, so local
`cloudsmith whoami` failures are not action bugs.

## Known issue: verify-auth vs. 1.19.2 whoami exit code

The vendored **1.19.2** build's `cloudsmith whoami` exits **0** on a 401 (prints
the error to stdout but returns success). Public 1.19.0 exits nonzero. This
originally failed the "Input validation" CI job's bad-key assertion.

Fixed: `verify-auth` no longer trusts the exit code alone — it also fails when
the whoami output contains "Failed to retrieve your authentication status"
(both `setup.sh` and `setup.ps1`). The 1.19.2 exit-0-on-401 itself is a CLI
regression to report upstream. See WORKLOG "Debugging" section.
