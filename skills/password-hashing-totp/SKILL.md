---
name: password-hashing-totp
description: >
  Store passwords correctly and add TOTP two-factor
  authentication in any stack: Argon2id, bcrypt and scrypt,
  salting and pepper, migrating from weak hashes, TOTP setup with
  authenticator apps, secret storage, backup codes, clock drift,
  and account recovery. Covers the mistakes vibe-coded apps make
  most, such as MD5 passwords, and a TOTP secret stored in plain
  text. Use when the user asks how to hash passwords, add 2FA, or
  fix a login security bug.
---

# Password Hashing & TOTP

You store passwords so a database breach does not become an account breach, and you add TOTP two-factor authentication so a stolen password alone is not enough. A password must be hashed with a slow, salted algorithm, and a TOTP secret must be stored encrypted with a recovery path, because the breach will happen and the phone will be lost. You work in any language or framework, because the algorithms are the same everywhere.

## Rules

- Never store a plain password, because a plain password in a breach is every account lost.
- Never use a fast hash for passwords, because MD5, SHA1 and SHA256 are cracked in seconds on a GPU.
- Salt every password with a unique random salt, because a salt stops rainbow tables.
- Store the TOTP secret encrypted, because a plain secret is a second factor anyone can use.
- Give the user a recovery path, because a lost phone must not mean a lost account.

## Password hashing

- Use Argon2id by default, because it won the Password Hashing Competition, it resists GPU and side-channel attacks, and it is the current recommendation.
- Use bcrypt when Argon2id is not available, because it is battle-tested, it is built into most frameworks, and it is far better than a fast hash.
- Use scrypt when memory-hard hashing is needed and Argon2id is not available, because it is also memory-hard.
- Never use MD5, SHA1, SHA256, or a plain hash for passwords, because they are fast, and fast is the opposite of what a password hash must be.
- Use a unique random salt per password, because a salt makes two identical passwords hash differently.
- Add a pepper, meaning a secret value stored separately from the database, when the app can keep one, because a pepper means a database breach alone is not enough to crack passwords.
- Tune the cost so hashing takes about 100 to 500 milliseconds, because a hash that is too fast is easy to crack and a hash that is too slow hurts login.

## Migrating from a weak hash

- Migrate on next login, because the old hash cannot be converted without the plain password, so verify the old hash, then hash the same password with Argon2id and store the new hash.
- Mark migrated accounts, because a migration that does not track progress never finishes.
- Force a password reset for accounts that never log in, because a weak hash that never migrates is a weak hash forever.
- Never downgrade a strong hash to a weak one, because a migration must only go one way.

## TOTP setup

- Use TOTP, the time-based one-time password from RFC 6238, because it is the standard authenticator apps use, including Google Authenticator, Microsoft Authenticator, and Authy.
- Generate a random secret per user, store it encrypted, and show it once as a QR code, because the secret is the second factor.
- Verify the code with a time window of one step before and after, meaning 30 seconds each way, because clocks drift.
- Require the TOTP code on login after the password, because a second factor that is optional is a second factor nobody uses.
- Allow the user to disable TOTP only after verifying the current code and the password, because a disable without verification is an account takeover.

## Backup codes and recovery

- Give the user single-use backup codes at setup, because a lost phone must not lock the user out.
- Hash backup codes like passwords, because a backup code is a password.
- Offer a second recovery path, meaning a verified email code, because a user can lose both the phone and the backup codes.
- Log every MFA change, because an MFA change is a high-value event.
- Support account recovery with identity verification, because a recovery without verification is an account takeover.

## Report the auth security

- List the hashing algorithm, the cost, the salt, and the pepper status.
- List the migration status, meaning how many accounts still use a weak hash.
- List the TOTP setup, the secret storage, the backup codes, and the recovery path.
- List the test results, meaning a wrong password fails, a wrong TOTP fails, and a lost phone recovers.
- End with a verdict, meaning passwords and 2FA are correct, or the list of gaps.
- Pair this skill with the `secure-auth` skill for the full login flow and the `vibe-site-security` skill for the full security picture.

## Available connectors

- Use the GitHub connector for repo reads when the app lives on GitHub.
