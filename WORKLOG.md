# v3 Worklog

> Local working notes — delete before opening a PR.

Ticket: ENG-12917 (parent ENG-12915). Branch: `feat/v3-composite-action`. Local only, never pushed.

## Status

Implementation complete; local validation green. Remaining work listed at the bottom.

## What was done

- Deleted all Node runtime code and toolchain: `src/`, `dist/`, `package.json`,
  `package-lock.json`, `eslint.config.js`, `.npmrc`, `.husky/`, `node_modules/`.
- `action.yml` rewritten as a composite action. Two steps selected by
  `runner.os` (bash / pwsh); every `${{ }}` expression is passed via `env:`,
  nothing is interpolated into script bodies (zizmor `--pedantic` clean).
- Wrapper logic lives in `scripts/setup.sh` + `scripts/setup.ps1` instead of
  inline `run:` blocks so shellcheck/PSScriptAnalyzer can lint them directly.
- Vendored `install.sh` + `install.ps1` byte-for-byte from
  `cloudsmith-cli-install-script` (verified with `cmp`). `installer/VERSION`
  holds `unreleased` (installer repo has no release yet); `installer/SHA256SUMS`
  records vendor-time checksums; CI drift job runs `sha256sum -c`.
- CI: `test.yml` (lint-shell, lint-powershell, installer-drift, install matrix
  incl. `ubuntu-24.04-arm`, pinned-version test, input-validation tests,
  secret-gated api-key + vars-gated OIDC auth jobs), `zizmor.yml`, and a
  rewritten `release.yml` (gh CLI instead of archived `actions/create-release`,
  major tag moved via `gh api` so checkout can keep `persist-credentials: false`).
- README rewritten for v3 with full v2→v3 migration table; CHANGELOG Unreleased
  entry; CONTRIBUTION.md rewritten (no more Node/husky/dist flow).

## Decisions and rationale

- **No-auth is a hard error** (matches v2 `main.js`, which threw when neither
  api-key nor the OIDC pair was given). The error message names both options and
  the `id-token: write` requirement. CI's "install-only" jobs therefore pass
  placeholder OIDC inputs — safe because the action only exports env vars; no
  token exchange happens until an authenticated CLI command runs.
- **Missing `ACTIONS_ID_TOKEN_REQUEST_URL` with OIDC inputs is a hard error**
  with the `id-token: write` hint (spec requirement; v2 behaved the same).
- **Audience compat kept**: when OIDC inputs are set and `oidc-audience` isn't,
  the action exports `CLOUDSMITH_OIDC_AUDIENCE=https://github.com/{owner}`
  (v2 default) instead of letting the CLI default to `cloudsmith`. Open ticket
  question about when to drop this remains open — documented in README as the
  default, so dropping it later is another breaking change.
- **`--output-file` instead of parsing installer stdout**: the installer writes
  the key=value result to a temp file, avoiding any stray-stdout parsing risk.
  Result keys consumed: `version`, `target`, `bin_dir`, `executable`
  (exact contract from install.sh `write_result` / install.ps1
  `Write-InstallResult`).
- **Empty `cli-version` maps to `latest`**: v2's default was `''`; the installer
  rejects an empty `--version`, so the wrapper normalises for migration safety.
- **`api-ssl-verify` maps to `CLOUDSMITH_WITHOUT_API_SSL_VERIFY`** (inverted) —
  verified against the CLI source (`decorators.py`, envvar with `invert=True`).
  `CLOUDSMITH_API_HOST/PROXY/USER_AGENT`, `CLOUDSMITH_ORG`,
  `CLOUDSMITH_SERVICE_SLUG`, `CLOUDSMITH_OIDC_AUDIENCE` also verified there.
- **Newline guard on GITHUB_ENV writes** (both scripts): a value containing a
  newline could inject extra variables; the scripts fail instead.
- **`Write-JobEnvironment`** (not `Set-`): PSScriptAnalyzer's PSGallery ruleset
  flags `Set-*` functions without ShouldProcess support.
- **Windows `--version` output has CRLF line endings** when piped, so workflow
  assertions use `tr -d '\r'` before `grep -Fx`.
- **Vendored installer still points at the test repo**
  `bart-demo-org-terraform/cli-binary-release-test` (TODO markers in the
  scripts). Intentional for pre-release testing; re-vendor from the real
  installer release before GA.
- Auth CI jobs gated: API-key job via a gate job exposing `has-api-key` (secrets
  aren't available in job-level `if`), OIDC job via `vars.CLOUDSMITH_NAMESPACE`
  / `vars.CLOUDSMITH_SERVICE_SLUG` (vars are allowed in job-level `if`).

## Deviations from the draft action.yml

- Logic moved out of inline `run:` into `scripts/` (lintability).
- `$GITHUB_ACTION_PATH` env var used directly instead of passing
  `${{ github.action_path }}` through `env:` (composite actions set it).
- Added the no-auth and missing-id-token validations (draft had neither).
- `--output-file` instead of stdout redirection.
- Draft's `ACTION_PATH`/`INPUT_*` env names otherwise kept.

## Local validation results

- `bash -n`, `sh -n`, `shellcheck --severity=style` on both shell scripts: clean.
- pwsh AST parse + `Invoke-ScriptAnalyzer -Settings PSGallery -EnableExit`: clean.
- `python3 yaml.safe_load` on action.yml + all workflows: OK.
- `zizmor --pedantic --offline .github/workflows/ action.yml`: no findings.
- Functional: `setup.sh` run locally (macOS arm64) with simulated
  GITHUB_ENV/PATH/OUTPUT against the test repo — installed CLI 1.19.2, correct
  env/path/output files; all 5 failure paths produce the right `::error::`.
- `setup.ps1` failure paths tested locally via pwsh (throws at correct points;
  installer itself is Windows-only so happy path is CI-verified).

## Review outcome

External review done. Fixed:

- `api-host` normalization: bare hosts (no `://`) now get an `https://` prefix
  before export, matching v2 behaviour.
- CR/LF validation: `install-directory` input and all parsed installer result
  values (version/target/bin_dir/executable) are rejected if they contain a
  newline, since they're written line-by-line to GITHUB_PATH/ENV/OUTPUT.

Intentionally deferred (flagged in review):

- Vendored installer defaults to the test repository — revert before GA
  (already in Remaining work).
- Drift check compares only local checksums — pin against a real installer
  release once one exists.

## Debugging: input-validation CI failure (2026-07-08)

Fork run 28930876178, job "Input validation" → step "Check outcomes" failed.
`BAD_KEY_OUTCOME=success`, expected `failure`.

Root cause (reproduced locally with the vendored 1.19.2 binary):

- `scripts/setup.sh:135-137` verifies auth by running `"$executable" whoami`
  and relying on `set -e` to abort on a nonzero exit.
- The vendored **1.19.2** test-repo build's `whoami` exits **0** on a 401
  (prints "ERROR" / "Failed to retrieve your authentication status!" to stdout
  but returns success). Public **1.19.0** exits 145 (`ctx.exit(exc.status or 1)`,
  401 & 0xFF = 145) — so this is a regression in the 1.19.2 build.
- With exit 0, `set -e` doesn't fire → setup.sh runs to completion → action
  step succeeds despite the bad key → `bad-key.outcome=success` →
  `test "$BAD_KEY_OUTCOME" = "failure"` fails.

Repro: `install.sh --version 1.19.2 --install-root <dir>`, then
`env -i CLOUDSMITH_API_KEY=bad <bin> whoami; echo $?` → prints 401, exit 0.
All whoami output is on stdout (nothing on stderr).

Fix (action-side defensive check, both scripts): verify-auth now captures
whoami output, prints it, and fails if the exit code is nonzero OR the output
contains "Failed to retrieve your authentication status". Robust across the
1.19.0 (nonzero exit) and 1.19.2 (exit 0) builds.
`scripts/setup.sh:135-147`, `scripts/setup.ps1:149-159`.

Verified: bad key → action fails (exit 1, `::error::`); success message +
exit 0 → passes; nonzero exit → fails. Tested on the real 1.19.2 binary
end-to-end plus a bash/pwsh stub matrix. shellcheck + PSScriptAnalyzer clean.

Still worth flagging separately: 1.19.2 whoami exit-0-on-401 is a CLI
regression vs 1.19.0 — report upstream so the exit code can be trusted again.

## Remaining work

- Push to a fork and run the workflows (see TESTING.md).
- Re-vendor from a real installer release: update `installer/*`, `VERSION`,
  `SHA256SUMS`; the installer scripts' default repository must be reverted to
  the production repo in the installer repo first (their TODO).
- Automated vendoring PR flow (parent ticket) — not part of this branch.
- Decide v3 GA position on dropping the v2 audience default (open ticket note).
- Marketplace/docs updates are a separate docs sub-ticket.
