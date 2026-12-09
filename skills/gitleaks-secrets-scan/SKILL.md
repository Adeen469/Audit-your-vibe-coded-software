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

## Available connectors

- Use the GitHub connector for repo reads, pushes and history checks when the repository lives on GitHub.
