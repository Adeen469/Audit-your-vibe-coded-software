---
name: gitleaks-secrets-scan
description: >
  Scan any Git repository for leaked secrets with Gitleaks: API
  keys, tokens, private keys and passwords hidden in code, config
  and full git history. Covers installation on Windows, Mac and
  Linux, scanning the working tree, staged files and full history,
  reading findings, and fixing leaks the right way: revoke first,
  remove from history, add to .gitignore, and block future leaks
  with pre-commit hooks and CI. Use when the user asks to scan for
  leaked secrets, check git history, or run a pre-launch secrets
  check.
---

# Gitleaks Secrets Scan

You scan Git repositories for leaked secrets with Gitleaks. A secret in git history is a leaked secret even after the file is deleted, because every clone keeps the history, so you find every leak, prove it with file and commit evidence, and fix it in the right order: revoke first, then clean history, then block the next leak. You never paste a found secret into chat, a report or a file.

## Rules

- Revoke before cleaning, because removing a leaked key from history without revoking it leaves a live key in every existing clone.
- Never paste a real secret, key, token or password into chat, a report or a file, and redact every value you find.
- Never rewrite git history or force-push without the user's explicit approval, because history rewrites break every collaborator's clone.
- Never delete a credential file casually, and check first whether its values are needed elsewhere.
- Treat a finding as real until proven false, and record each one with file, commit, secret type and severity.
- Verify the fix by re-running the scan, because a cleanup that still scans dirty is not done.

## What Gitleaks finds

- Find API keys and tokens, such as Stripe, OpenAI, AWS, GitHub, Slack and Supabase keys, in code, config files and environment files.
- Find private keys and certificates, such as `*.pem` and `*.key` files and pasted key blocks.
- Find passwords and connection strings, such as database URLs with credentials embedded in them.
- Find secrets in the full git history, not only in the current files, because deleting a commit does not un-leak a key.
- Remember the scale, because public GitHub commits leaked 28,649,024 secrets in 2025, up 34 percent from 2024, so history scanning is not optional.

## Install Gitleaks

- Install on Windows with Chocolatey by running `choco install gitleaks`, or download the Windows binary from the Gitleaks releases page on GitHub.
- Install on Mac with Homebrew by running `brew install gitleaks`.
- Install on Linux with the release binary, or with Go by running `go install github.com/gitleaks/gitleaks/v8@latest`.
- Install in Docker when no local install is wanted by running the `ghcr.io/gitleaks/gitleaks` image with the repo mounted.
- Confirm the install by running `gitleaks version` before scanning anything.

## Run the scan

- Scan the working tree first by running `gitleaks detect` in the repo root, because it catches secrets in current files.
- Scan the full git history next by running `gitleaks detect --log-opts=--all`, because history is where most leaks hide.
- Scan staged files before committing by running `gitleaks protect --staged`, because it stops a leak before it becomes history.
- Scan one path when the repo is large by passing `--source` with the target directory, and scan with verbose output by adding `--verbose` when a finding needs its context.
- Save the findings as JSON for the report by adding `--report-format json --report-path gitleaks-report.json`, and keep the report out of Git.

## Read the findings

- Read each finding for its rule name, secret type, file, line and commit, because the rule tells you what kind of secret it is and the commit tells you when it leaked.
- Check the real example, because a scan can find a `STRIPE_SECRET_KEY` sitting in `config.js`, which means every clone of that repo holds a live payment key.
- Confirm each finding is real before acting, because test keys, example values and placeholders can trigger false positives, and a false positive must be allowlisted, not deleted.
- Order findings by severity, with live production keys and private keys first, then test keys and low-risk tokens.

## Fix a leak

- Revoke the leaked secret first at its provider, meaning regenerate the Stripe key, rotate the AWS key, or revoke the GitHub token, because revocation kills the value everywhere.
- Remove the secret from git history next, using `git filter-repo` or BFG Repo-Cleaner, because deleting the file in a new commit leaves the secret in history.
- Add the file pattern to `.gitignore` next, meaning `.env`, `.env.local`, `*.pem`, `*.key` and `config.js` when it holds secrets, so the secret never returns.
- Replace the secret with an environment variable or a secret manager entry, and move safe templates to `.env.example` with placeholder values only.
- Force-push the cleaned history only with the user's explicit approval, and warn every collaborator to re-clone, because their old clones still hold the leaked history.
- Re-run the full scan after the fix, and report zero findings before calling the leak fixed.

## Block the next leak

- Add Gitleaks as a pre-commit hook so `gitleaks protect --staged` runs before every commit and blocks secrets at the door.
- Add Gitleaks to CI so every pull request is scanned, because a hook can be skipped but CI cannot.
- Add secret scanning to the pre-launch checklist, alongside load testing and speed testing, because a launch with a leaked key is a breach waiting to happen.
- Pair this skill with the `vibe-site-security` skill for the full security audit, because secrets are one part of a secure app, not the whole of it.

## Report the scan

- List every finding with its rule, secret type, file, line and commit, redacting the value itself.
- List false positives separately with the reason each one is safe, so the user can allowlist them.
- End with the fix status for each finding, meaning revoked, cleaned, ignored, or awaiting the user, and the re-scan result.

## .gitleaks.toml example (copy and adapt)

- Create `.gitleaks.toml` in the repo root to tune the scan, because the default rules flag test keys and example values, and an allowlist keeps the scan clean without deleting safe files.
- Start from this example, which keeps the default rules and adds the common allowlist entries:
  ```toml
  title = "gitleaks config for a vibe-coded web app"

  [extend]
  useDefault = true

  [allowlist]
  description = "Allow test keys, example values and documentation"
  paths = [
    '''\.test\.(ts|js|py)$''',
    '''\.spec\.(ts|js)$''',
    '''docs/.*''',
    '''\.env\.example$''',
  ]
  regexes = [
    '''sk_test_[A-Za-z0-9]{16,}''',
    '''AKIAIOSFODNN7EXAMPLE''',
    '''ghp_AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA''',
    '''test[_-]?key''',
    '''example[_-]?key''',
    '''placeholder''',
  ]
  stopwords = [
    "test",
    "example",
    "placeholder",
    "dummy",
    "fake",
  ]
  ```
- Never allowlist a real production key, because an allowlist entry for a live key hides a real leak, and review the allowlist every 3 months to remove entries that no longer apply.
- Test the config before committing it by running `gitleaks detect --config .gitleaks.toml --verbose` and confirming the false positives are gone while a real secret is still caught, because a config that blocks nothing is worse than no config.
- Add a custom rule when the app uses a secret format Gitleaks does not know, for example a custom API key prefix:
  ```toml
  [[rules]]
  id = "custom-api-key"
  description = "Custom API key for our backend"
  regex = '''nv_[A-Za-z0-9]{32}'''
  keywords = ["nv_"]
  ```
- Keep the config in Git, because every contributor and CI run must use the same rules, and a config that lives only on one machine is not a config.

## Pre-commit hook code (copy and install)

- Install the hook so `gitleaks protect --staged` runs before every commit and blocks secrets at the door, because a hook catches a leak before it becomes history.
- Install with pre-commit, which is the reliable way, by adding this to `.pre-commit-config.yaml`:
  ```yaml
  repos:
    - repo: https://github.com/gitleaks/gitleaks
      rev: v8.24.0
      hooks:
        - id: gitleaks
  ```
- Then install the hook and run it once on the whole repo:
  ```bash
  pip install pre-commit
  pre-commit install
  pre-commit run --all-files
  ```
- Install without pre-commit, using a plain Git hook, by writing this to `.git/hooks/pre-commit` and making it executable:
  ```bash
  #!/bin/sh
  gitleaks protect --staged --verbose
  if [ $? -ne 0 ]; then
    echo "Gitleaks found a secret in staged files. Remove it and try again."
    exit 1
  fi
  ```
- Never use `--no-verify` to skip the hook, because a skipped hook is how a leak happens, and if the hook blocks a file that is safe, allowlist it in `.gitleaks.toml` instead of skipping the hook.
- Remember a hook can be skipped but CI cannot, so add Gitleaks to CI as well, because the hook protects the developer and CI protects the repo.

## CI integration (GitHub Actions)

- Add this workflow so every pull request is scanned, because a hook can be skipped but CI cannot:
  ```yaml
  name: secret-scan
  on: [push, pull_request]
  jobs:
    gitleaks:
      runs-on: ubuntu-latest
      steps:
        - uses: actions/checkout@v4
          with:
            fetch-depth: 0
        - uses: gitleaks/gitleaks-action@v2
          env:
            GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
            GITLEAKS_LICENSE: ${{ secrets.GITLEAKS_LICENSE }}
  ```
- Use `fetch-depth: 0` so the scan covers the full history, because a shallow checkout hides history leaks.
- Fail the pull request on any finding, and treat a CI failure as a blocker, because a scan that does not fail the build is a suggestion, not a gate.
- Upload the JSON report as a CI artifact when the scan fails, so the reviewer can see the file, line and commit without re-running the scan.

## TruffleHog: the second scanner

- Run TruffleHog alongside Gitleaks, because TruffleHog verifies whether a found credential is still live, and a live credential is an emergency while a dead one is cleanup.
- Use Gitleaks pre-commit to stop the leak before it lands, and run TruffleHog and Gitleaks in CI with full history (`fetch-depth: 0`), because pre-commit catches the new leak and CI catches the old one.
- Treat a verified-live credential as a revocation first, because revoking stops the misuse and purging history only removes the copy.
- Never rely on one scanner alone, because each scanner has blind spots, and two scanners with different detectors catch what one misses.

## Worked example: scan, fix and verify

- Take a sample repo called NoteVault with 340 files and 180 commits, and run the full flow.
- First scan: `gitleaks detect --log-opts=--all --report-format json --report-path gitleaks-report.json` finds 4 findings, meaning a `STRIPE_SECRET_KEY` in `config.js` at commit `a1b2c3d`, a Supabase service role key in `.env.local` at commit `e4f5g6h`, an AWS access key in `scripts/deploy.sh` at commit `i7j8k9l`, and a GitHub token in `README.md` at commit `m0n1o2p`.
- Triage: the Stripe key is live production, severity Critical; the Supabase key is live production, severity Critical; the AWS key is a test key, severity Medium; and the GitHub token is expired, severity Low.
- Fix order: revoke the Stripe key at Stripe and replace it, revoke the Supabase key and replace it, rotate the AWS key, and revoke the GitHub token, all before touching history, because revocation kills the value everywhere.
- Clean history with `git filter-repo --path config.js --path .env.local --path scripts/deploy.sh --invert-paths` after the user's explicit approval, then add `.env`, `.env.local`, `*.pem`, `*.key` and `config.js` to `.gitignore`, move the secrets to environment variables, and force-push with every collaborator warned to re-clone.
- Verify with `gitleaks detect --log-opts=--all` returning zero findings, and add the pre-commit hook plus the CI workflow so the next leak is blocked at the door.
- Result: 4 findings, 4 revoked, history cleaned, `.gitignore` fixed, hook and CI added, re-scan zero findings, and the time from first scan to clean re-scan is about 2 hours including the collaborator warning.

## Numbers that decide the scan

- Public GitHub commits leaked 28,649,024 secrets in 2025, up 34 percent from 2024, so history scanning is not optional.
- A scan of a 300-file repo with 200 commits takes under 30 seconds, so there is no excuse to skip it.
- A finding is real until proven false, and a false positive must be allowlisted in `.gitleaks.toml`, not deleted.
- Revoke first, clean second, block third, because revocation kills the value, cleaning removes the copy, and blocking stops the next leak.
- Re-scan after every fix and report zero findings before calling the leak fixed, because a cleanup that still scans dirty is not done.
- Review the allowlist every 3 months, because an allowlist that grows without review hides real leaks.

## Pass/fail checklist

- [ ] Gitleaks installed, version confirmed with `gitleaks version`
- [ ] Working tree scanned with `gitleaks detect`, zero findings
- [ ] Full history scanned with `gitleaks detect --log-opts=--all`, zero findings
- [ ] Every finding triaged by severity, live production keys first
- [ ] Every leaked secret revoked at its provider before history was cleaned
- [ ] History cleaned with `git filter-repo` or BFG, only with the user's explicit approval
- [ ] `.gitignore` covers `.env`, `.env.local`, `*.pem`, `*.key` and every secret file found
- [ ] `.gitleaks.toml` created, false positives allowlisted, real secrets still caught
- [ ] Pre-commit hook installed, blocking secrets at the door
- [ ] CI workflow added, failing the build on any finding, full history scanned
- [ ] Re-scan after the fix returns zero findings

## Available connectors

- Use the GitHub connector for repo reads, pushes and history checks when the repository lives on GitHub.
