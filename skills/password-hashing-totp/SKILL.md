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

## Argon2id code

- Python, with the `argon2-cffi` package:

```python
from argon2 import PasswordHasher
from argon2.low_level import hash_secret_raw, Type

ph = PasswordHasher(
    time_cost=3,        # 3 iterations
    memory_cost=65536,  # 64 MiB
    parallelism=1,      # 1 thread
    hash_len=32,
    salt_len=16,
)

password_hash = ph.hash("correct horse battery staple")
print(ph.verify(password_hash, "correct horse battery staple"))  # True
print(ph.verify(password_hash, "wrong password"))                # raises VerifyMismatchError
```

- Node.js, with the `argon2` package:

```js
import argon2 from "argon2";

const hash = await argon2.hash("correct horse battery staple", {
  type: argon2.argon2id,
  memoryCost: 65536, // 64 MiB
  timeCost: 3,
  parallelism: 1,
});

const ok = await argon2.verify(hash, "correct horse battery staple"); // true
```

- Argon2id parameters, OWASP recommendation: memory 19 MiB minimum, time 2, parallelism 1 for a first defence, and memory 64 MiB, time 3, parallelism 1 for a stronger setup, because more memory is what stops the GPU.
- The salt is generated inside the hash function, because a salt you generate yourself is a salt you can get wrong, and the library does it right.
- Never cap the password length below 64 characters, because a long passphrase is a strong passphrase, and a 72-byte cap is a bcrypt limit, not an Argon2id limit.

## bcrypt code

- Python, with the `bcrypt` package:

```python
import bcrypt

password = b"correct horse battery staple"
hashed = bcrypt.hashpw(password, bcrypt.gensalt(rounds=12))
print(bcrypt.checkpw(password, hashed))  # True
print(bcrypt.checkpw(b"wrong password", hashed))  # False
```

- Node.js, with the `bcryptjs` package:

```js
import bcrypt from "bcryptjs";

const hash = await bcrypt.hash("correct horse battery staple", 12);
const ok = await bcrypt.compare("correct horse battery staple", hash); // true
```

- Use cost factor 12, because cost 12 takes about 250 ms on a normal server, cost 10 takes about 60 ms and is too fast, and cost 14 takes about 1 second and is too slow for login.
- bcrypt truncates passwords at 72 bytes, so hash long passwords with SHA-256 first and then bcrypt the digest, because a 100-character password that is silently cut to 72 is a password that is weaker than it looks.
- scrypt parameters when Argon2id is missing: N=32768, r=8, p=1, because those are the OWASP values, and scrypt is the fallback, not the first choice.

## Migrating from a weak hash

- Migrate on next login, because the old hash cannot be converted without the plain password, so verify the old hash, then hash the same password with Argon2id and store the new hash.
- Mark migrated accounts, because a migration that does not track progress never finishes.
- Force a password reset for accounts that never log in, because a weak hash that never migrates is a weak hash forever.
- Never downgrade a strong hash to a weak one, because a migration must only go one way.

## Migration code

```python
def login(email, password):
    user = db.users.find_one({"email": email})
    if user.hash_algo == "md5":
        # Verify against the old hash first, then upgrade.
        if md5(password) != user.password_hash:
            return "Invalid email or password"
        user.password_hash = ph.hash(password)  # Argon2id
        user.hash_algo = "argon2id"
        user.migrated_at = now()
        db.users.save(user)
    elif not ph.verify(user.password_hash, password):
        return "Invalid email or password"
    return start_session(user)
```

- Track migration with one query, because a migration you cannot measure is a migration that never finishes:

```sql
SELECT hash_algo, COUNT(*) FROM users GROUP BY hash_algo;
```

- Force a reset for accounts still on the weak hash after 90 days, because a weak hash that never migrates is a weak hash forever.

## TOTP setup

- Use TOTP, the time-based one-time password from RFC 6238, because it is the standard authenticator apps use, including Google Authenticator, Microsoft Authenticator, and Authy.
- Generate a random secret per user, store it encrypted, and show it once as a QR code, because the secret is the second factor.
- Verify the code with a time window of one step before and after, meaning 30 seconds each way, because clocks drift.
- Require the TOTP code on login after the password, because a second factor that is optional is a second factor nobody uses.
- Allow the user to disable TOTP only after verifying the current code and the password, because a disable without verification is an account takeover.

## TOTP libraries and code

- Use `otplib` in JavaScript and TypeScript, `pyotp` in Python, and `pquerna/otp` in Go, because those are the maintained libraries, and a hand-rolled TOTP is a TOTP with a bug.
- Python, with `pyotp`:

```python
import pyotp

secret = pyotp.random_base32()  # 32 chars, one per user
totp = pyotp.TOTP(secret)
print(totp.now())                       # the 6-digit code right now
print(totp.verify("123456", valid_window=1))  # True if within ±1 step
```

- Node.js, with `otplib`:

```js
import { authenticator } from "otplib";

const secret = authenticator.generateSecret(); // base32, one per user
const token = authenticator.generate(secret);  // the 6-digit code right now
const ok = authenticator.verify({ token: "123456", secret, window: 1 });
```

- TOTP numbers: 6 digits, 30-second step, window of ±1 step, meaning 30 seconds each way, because clocks drift and a window of 0 locks out users with a slow phone.
- The secret is 32 base32 characters, meaning 160 bits of entropy, because a short secret is a guessable secret.
- Never accept the same TOTP code twice, because a code that works twice is a code that was replayed.

## QR code generation

- The QR code encodes an `otpauth://` URL, because that is the format every authenticator app reads:

```
otpauth://totp/ExampleApp:user@example.com?secret=JBSWY3DPEHPK3PXP&issuer=ExampleApp&digits=6&period=30
```

- Python, generate the QR with `qrcode` and `pyotp`:

```python
import pyotp, qrcode

secret = pyotp.random_base32()
uri = pyotp.TOTP(secret).provisioning_uri(
    name="user@example.com", issuer_name="ExampleApp"
)
img = qrcode.make(uri)
img.save("totp-qr.png")  # show it once, then never show it again
```

- Node.js, generate the QR with `qrcode` and `otplib`:

```js
import QRCode from "qrcode";
import { authenticator } from "otplib";

const secret = authenticator.generateSecret();
const uri = authenticator.keyuri("user@example.com", "ExampleApp", secret);
const dataUrl = await QRCode.toDataURL(uri); // <img src={dataUrl}>
```

- Show the QR code once, and the secret as text once, because a secret that can be viewed again is a secret that can be stolen again.
- Never email the secret or the QR code, because email is not a secure channel for a second factor.

## Encrypted TOTP secret storage

- Store the TOTP secret encrypted, because a plain secret in the database is a second factor anyone with a database dump can use.
- Encrypt the secret with AES-256-GCM and a per-user data key, because GCM gives both encryption and a tamper check in one step.
- Protect the data key with ML-KEM (FIPS 203, post-quantum key encapsulation), never with RSA, because the rule for this project is post-quantum everywhere.
- Envelope encryption, the shape to copy:

```python
# 1. Generate a random data key per user (32 bytes for AES-256).
data_key = os.urandom(32)
# 2. Wrap the data key with the server ML-KEM public key (FIPS 203).
wrapped_key = mlkem_encapsulate(server_public_key, data_key)
# 3. Encrypt the TOTP secret with the data key, AES-256-GCM.
nonce = os.urandom(12)
ciphertext, tag = aes_256_gcm_encrypt(data_key, nonce, totp_secret.encode())
# 4. Store only: wrapped_key, nonce, ciphertext, tag. Never the data key, never the plain secret.
```

- The data key never touches the disk in plain form, because a key on disk is a key in the breach.
- Rotate the wrapping key every 90 days and re-wrap the data keys, because a wrapping key that never rotates is a wrapping key that is only a matter of time.
- Decrypt only in memory, only for the moment of verification, because a secret that sits decrypted in memory is a secret waiting to be dumped.

## Backup codes and recovery

- Give the user single-use backup codes at setup, because a lost phone must not lock the user out.
- Hash backup codes like passwords, because a backup code is a password.
- Offer a second recovery path, meaning a verified email code, because a user can lose both the phone and the backup codes.
- Log every MFA change, because an MFA change is a high-value event.
- Support account recovery with identity verification, because a recovery without verification is an account takeover.

## Backup code numbers

- Give 8 to 10 backup codes at setup, each 8 characters, because 8 codes is enough for a lost phone and a forgotten code, and 1 code is not.
- Hash each backup code with Argon2id, mark it used after one use, and never show the codes again, because a backup code is a password that works without the phone.
- Send the recovery email code with a 15-minute expiry and a 5-attempt limit, because a recovery code that never expires is a permanent backdoor.

## Worked example: signup to lost phone, end to end

- User: a student signs up, enables TOTP, then loses her phone.
- Step 1, signup: the server hashes the password with Argon2id, memory 64 MiB, time 3, and stores the hash, because a fast hash is a cracked hash.
- Step 2, TOTP enrol: the server generates a 32-character base32 secret, encrypts it with AES-256-GCM under a data key wrapped by ML-KEM, and shows the QR code once.
- Step 3, verify enrol: the user scans the QR, enters the 6-digit code, the server verifies it with a ±1 step window, and only then marks TOTP as enabled, because a TOTP that was never verified is a TOTP that locks the user out.
- Step 4, backup codes: the server gives 8 backup codes, hashes each with Argon2id, and shows them once, because a lost phone must not mean a lost account.
- Step 5, login: the user enters the password and the 6-digit code, the server verifies both, and the login succeeds.
- Step 6, lost phone: the user logs in with the password and one backup code, the server marks that code used, and asks her to set up TOTP again on the new phone.
- Step 7, recovery: the user has no backup codes left, so the server sends a code to the verified email, the user enters it within 15 minutes, and the server disables the old TOTP and starts a new enrol, because a recovery without verification is an account takeover.

## Password policy (NIST SP 800-63B-4, July 2025)

- Require at least 15 characters when the password is the only factor and at least 8 when it is used with MFA, accept at least 64 characters, and set no composition rules, because length beats complexity rules.
- Never force periodic password rotation, and rotate only on evidence of compromise, because forced rotation makes users pick weaker passwords.
- Check every new password against a breached-password and common-password list, because a password that is already public is already cracked.
- Allow at most 100 consecutive failed attempts per authenticator, because a lockout that never triggers is an invitation to brute force.
- Prefer Argon2id with the parameters from the hashing section, because the policy and the hashing are two halves of the same defence.

## Report the auth security

- List the hashing algorithm, the cost, the salt, and the pepper status.
- List the migration status, meaning how many accounts still use a weak hash.
- List the TOTP setup, the secret storage, the backup codes, and the recovery path.
- List the test results, meaning a wrong password fails, a wrong TOTP fails, and a lost phone recovers.
- End with a verdict, meaning passwords and 2FA are correct, or the list of gaps.
- Pair this skill with the `secure-auth` skill for the full login flow and the `vibe-site-security` skill for the full security picture.

## Pass/fail checklist

- [ ] Passwords are hashed with Argon2id (memory 64 MiB, time 3) or bcrypt cost 12, never MD5, SHA1, or SHA256.
- [ ] Every password has a unique random salt, and the pepper is stored outside the database when one is used.
- [ ] Hashing takes 100 to 500 ms per login, measured, not guessed.
- [ ] Migration is tracked by hash algorithm, and accounts still on a weak hash after 90 days are forced to reset.
- [ ] TOTP uses a 32-character base32 secret, 6 digits, 30-second step, ±1 step window.
- [ ] TOTP secret is encrypted with AES-256-GCM, data key wrapped by ML-KEM, never stored plain, never RSA.
- [ ] QR code and secret are shown once, never emailed, never shown again.
- [ ] The same TOTP code cannot be used twice.
- [ ] 8 to 10 single-use backup codes are given, hashed with Argon2id, and shown once.
- [ ] Disabling TOTP needs the current code and the password.
- [ ] Every MFA change is logged.

## Available connectors

- Use the GitHub connector for repo reads when the app lives on GitHub.
