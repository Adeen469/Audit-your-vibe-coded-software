---
name: secure-auth
description: >
  Add authentication securely in any stack with Clerk, Supabase
  Auth or NextAuth: passkeys first (WebAuthn/FIDO2), email and
  password, OAuth, sessions and JWT, MFA and 2FA, password reset,
  logout revocation, brute-force protection, and account deletion. Covers the mistakes vibe-coded
  apps make most, such as storing plain passwords, and a reset
  link that never expires. Use when the user asks to add login,
  fix an auth bug, or check a signup flow.
---

# Secure Auth

You add authentication so only the right user gets into the right account, and a stolen password alone is not enough. You use a managed auth provider when you can, because auth is the easiest thing to get wrong, and you check every flow, from signup to logout to deletion. You work in any stack with Clerk, Supabase Auth, NextAuth, or a custom flow, because the rules are the same everywhere.

## Rules

- Never store a plain password, because a plain password in a breach is every account lost.
- Hash with Argon2id or bcrypt, because fast hashes like MD5 and SHA1 are cracked in seconds.
- Use a managed auth provider when you can, because Clerk, Supabase Auth, and Auth.js have been audited and your custom code has not.
- Verify every session on the server, because a session the client claims is not a session until the server says so.
- Revoke on logout and on password change, because a session that survives logout is a session a thief can use.

## Provider setup steps

- Clerk, the fastest path: create an application in the Clerk dashboard, copy the publishable key and secret key into environment variables, install the SDK for your framework, wrap the app in the provider, and protect routes with the provider's middleware, because Clerk handles the UI, the sessions, and the MFA for you.
- Supabase Auth, the database path: enable email and the OAuth providers you need in the Supabase dashboard, copy the project URL and anon key, set the site URL and redirect URLs exactly, and create the auth tables and RLS policies, because a wrong redirect URL is the most common Supabase Auth failure.
- Auth.js / NextAuth, the self-hosted path: install the package, set `AUTH_SECRET` to a random 32-byte value, configure one provider at a time, use the database adapter for sessions, and set the session strategy to database, because database sessions can be revoked instantly and JWT sessions cannot.
- Whichever provider you pick, set the session cookie, the redirect URLs, and the email templates before launch, because a provider with default settings is a provider that leaks the brand and the security.
- Never run two auth systems at once, because a user who signs up in one system and logs in through the other is a user with two accounts.

## Signup and login

- Validate the email and the password on the server, because the client can send anything.
- Require a strong password, meaning at least 15 characters when the password is the only factor and at least 8 when it is used with MFA, accept at least 64 characters, set no composition rules and no forced periodic rotation, and check every new password against a breached-password list, because NIST SP 800-63B-4 (final July 2025) says length and breach checks beat complexity rules, and "password123" is not a password.
- Send a verification email on signup, and do not let the account do anything important until the email is verified.
- Rate-limit login to 5 attempts per minute per IP and per account, because brute force is the usual attack, and pair this with the `rate-limiting` skill.
- Return a generic error for a failed login, meaning "Invalid email or password", because "email not found" tells an attacker which emails exist.
- Make signup, password reset and OTP responses identical whether or not the account exists, meaning same message, same status and roughly same timing, because account enumeration through a reset form is how attackers build the target list for credential stuffing.
- Defend against credential stuffing, meaning attackers replaying email and password pairs leaked from other sites, with the breached-password check at signup and password change, per-account plus per-IP rate limits, CAPTCHA after failures, and MFA, because rate limiting alone does not stop one correct leaked password per account.
- Alert the user on a login from a new device or location, because a stuffing success the user hears about is an account they can still save.

## Sessions and JWT

- Store the session server-side when you can, because a server session can be revoked instantly.
- Keep JWTs short-lived with a refresh token, because a stolen long-lived JWT is a stolen account.
- Send the token in a Secure, HttpOnly, SameSite cookie, because a token in localStorage can be stolen by XSS.
- Check the session on every request, because a session that is not checked is not a session.
- Log the user out everywhere on password change, because a changed password must kill every session, including the thief's.
- Issue a fresh session id after login and after any privilege change, and never accept a session id the client chose before login, because session fixation plants a known session id and waits for the victim to log in with it.
- Bind sessions to a server-side record you can revoke, and show users their active sessions with a revoke button, because a hijacked session you cannot kill stays hijacked until it expires.

## Session cookie settings

- Copy this cookie exactly, changing only the name and the max age:

```
Set-Cookie: session=eyJhbGciOiJFZERTQSIs...; Path=/; HttpOnly; Secure; SameSite=Lax; Max-Age=604800
```

- `HttpOnly` means JavaScript cannot read the cookie, because a token JavaScript can read is a token XSS can steal.
- `Secure` means the cookie only travels over HTTPS, because a cookie over HTTP is a cookie anyone on the network can read.
- `SameSite=Lax` means the cookie is sent on top-level navigation but not on cross-site POSTs, because Lax stops CSRF on forms while keeping login links working, and `SameSite=Strict` breaks login from email links.
- `Path=/` means the cookie is sent to every route, because a cookie scoped to `/login` is a cookie that never reaches the app.
- Set `Max-Age` to the session lifetime, meaning 604800 seconds (7 days) for a normal session and 3600 seconds (1 hour) for a sensitive one, because a cookie that never expires is a session that never dies.
- Never put the token in localStorage or sessionStorage, because any script on the page can read it, and one XSS hole is a stolen account.
- Set the `Domain` attribute only when subdomains must share the session, because a cookie on the parent domain is a cookie every subdomain can read.

## JWT claims and signing

- A JWT has three parts, meaning header, payload, and signature, and the signature is what proves the token was issued by your server.
- Copy this payload shape, with the claims that matter and nothing extra:

```json
{
  "sub": "user_01HXYZ",
  "iss": "https://example.com",
  "aud": "example-app",
  "iat": 1765296000,
  "exp": 1765296900,
  "jti": "tok_9f2c41",
  "role": "user"
}
```

- `sub` is the user id, `iss` is your domain, `aud` is your app, `iat` is when the token was issued, `exp` is when it dies, `jti` is the unique token id, and `role` is what the user may do.
- Keep the access token lifetime at 15 minutes, because a stolen 15-minute token is a 15-minute problem, and a stolen 30-day token is a 30-day problem.
- Keep the refresh token lifetime at 7 to 30 days, rotate it on every use, and revoke the whole family when a reused refresh token appears, because a reused refresh token means the token was stolen.
- Sign JWTs with ML-DSA (FIPS 204, post-quantum) or Ed25519, never with RSA, because RSA is not quantum-safe and the rule for this project is post-quantum everywhere.
- ML-DSA header: `"alg": "ML-DSA-65"`, Ed25519 header: `"alg": "EdDSA"`, and the server must reject any token whose `alg` is not on the allowlist, because an attacker who can change `alg` to `none` can forge any token.
- Verify the signature, the issuer, the audience, and the expiry on every request, because a token that passes only the signature check is a token from the wrong app that never expires.
- Store the signing key in an environment variable or a key manager, never in code, and rotate it every 90 days, because a key that never rotates is a key that is only a matter of time.

## MFA, 2FA and password reset

- Offer MFA, because a password alone is not enough, and TOTP authenticator apps are the standard second factor.
- Store the TOTP secret encrypted, and give the user backup codes, because a lost phone must not mean a lost account.
- Send the password reset link to the email on file, and make it expire in 15 to 60 minutes, because a reset link that never expires is a permanent backdoor.
- Make the reset token single-use and unguessable, because a reset token that can be guessed is an account takeover.
- Pair this skill with the `password-hashing-totp` skill for the hashing and TOTP detail.
- Treat every one-time code as a password with a tiny keyspace, meaning a 6-digit OTP has only a million options, so cap attempts at 5 per code, expire the code in 5 to 10 minutes, make it single-use, and rate-limit code requests per account and per IP, because an OTP without an attempt cap is guessable by a script in minutes.
- Generate OTPs and reset tokens with a cryptographic random generator, store only a hash of the code server-side, and compare in constant time, because a predictable or plainly stored code is a backdoor with a database read.
- Never accept an OTP for a different purpose or account than it was issued for, and invalidate earlier codes when a new one is sent, because a login code that also resets the password doubles the attack surface.

## Passkeys first (WebAuthn/FIDO2)

- Offer passkeys first at signup and sign-in, because passkeys are the best authentication available in 2026: phishing-resistant and origin-bound, 93% login success against 78% for passwords plus traditional MFA, and about 3 times faster.
- Use a vetted library or identity provider for WebAuthn, never hand-roll it, because the ceremony, attestation, and replay checks are easy to get wrong.
- Synced passkeys (phone/laptop, backed up in the cloud) meet NIST SP 800-63B-4 AAL2 as a single factor, and device-bound FIDO2 security keys meet AAL3, so require a device-bound key for admin and break-glass accounts.
- Keep TOTP as the fallback, because TOTP works offline and survives a lost passkey device, but retire SMS OTP: NIST SP 800-63B-4 (final July 2025) makes SMS a restricted authenticator, and SMS is beaten by SIM-swap and adversary-in-the-middle proxies.
- Roll out in order: passkeys first with conditional UI/autofill and identifier-first routing, keep password plus TOTP for 12 to 18 months, and sunset the password once about 60% of active users have enrolled a passkey, because a live password next to a passkey leaves the account phishable.
- Design recovery before launch: at least 2 enrolled recovery factors (for example an alternate verified email plus TOTP), rate-limited recovery, and a manual support path for high-value accounts, because a user who loses every factor and has no recovery path is a user lost.
- Enforce MFA by policy, not as an optional toggle, and re-authenticate for sensitive actions, because optional MFA is MFA nobody turns on.

## OAuth and account deletion

- Use OAuth with a trusted provider, meaning Google, GitHub, or Apple, and verify the ID token on the server, because a token the client claims is not a token until the server verifies it.
- Link OAuth to the existing account by verified email, because an OAuth login with an unverified email can take over an account.
- Delete the account fully on request, meaning the data, the sessions, and the backups within the retention window, because a delete that leaves data is not a delete.
- Log every auth event, meaning signup, login, logout, password change, and MFA change, because an account takeover is found in the logs.

## Numbers that protect accounts

- Password minimum 15 characters single-factor, 8 with MFA, accept at least 64, no composition rules, no forced rotation, breached-password check on every new password, because NIST SP 800-63B-4 says length plus breach checks beat complexity rules.
- Login rate limit: 5 attempts per minute per IP and per account, then lock the account for 15 minutes after 10 failed attempts, because brute force is the usual attack.
- Access token 15 minutes, refresh token 7 to 30 days with rotation, reset link 15 to 60 minutes, email verification link 24 hours, because a token that lives too long is a token that is stolen too long.
- Session idle timeout 30 days for a normal app, 1 hour for a sensitive one, because a session that never times out is a session a thief keeps.
- Signing key rotation every 90 days, because a key that never rotates is a key that is only a matter of time.
- Log every auth event and keep the logs 180 days for apps operating in India, because CERT-In requires 180 days of ICT logs.

## Worked example: full login flow, end to end

- User: a student signs up with an email and a password on a learning site.
- Step 1, signup: the server validates the email format and the password length, checks the password against a breached-password list, hashes it with Argon2id, and creates the account as unverified.
- Step 2, verification: the server sends a verification email with a link that expires in 24 hours, and the account cannot start a course until the email is verified.
- Step 3, login: the user logs in, the server checks the password, rate-limits to 5 attempts per minute, and returns a generic error on failure, because "email not found" tells an attacker which emails exist.
- Step 4, MFA: the user has TOTP enabled, so the server asks for the 6-digit code, verifies it with a ±1 step window, and only then issues the session.
- Step 5, session: the server creates a session row, sets a `session` cookie with `HttpOnly; Secure; SameSite=Lax; Max-Age=604800`, and issues a 15-minute access token signed with ML-DSA plus a rotating refresh token.
- Step 6, use: every request checks the session on the server, because a session the client claims is not a session until the server says so.
- Step 7, logout: the user logs out, the server deletes the session row and clears the cookie, because a session that survives logout is a session a thief can use.
- Step 8, password change: the user changes the password, the server revokes every session for that user, because a changed password must kill every session, including the thief's.

## Report the auth

- List every flow with its checks, meaning signup, login, logout, reset, MFA, OAuth, and deletion.
- List the session handling and the revocation rules.
- List the test results, meaning a wrong password fails, a brute force is blocked, and a logout kills the session.
- End with a verdict, meaning the auth is secure, or the list of gaps.
- Pair this skill with the `authorization` skill for what users can do after login, and the `vibe-site-security` skill for the full security picture.

## Pass/fail checklist

- [ ] Passkeys are offered first at signup and sign-in, with TOTP as the fallback and SMS OTP retired.
- [ ] Admin and break-glass accounts use device-bound FIDO2 keys (AAL3).
- [ ] Recovery is designed before launch, with at least 2 enrolled recovery factors.
- [ ] Passwords are hashed with Argon2id or bcrypt, never stored plain, never MD5 or SHA1.
- [ ] Signup requires email verification before the account can do anything important.
- [ ] Login is rate-limited to 5 attempts per minute, with a 15-minute lockout after 10 failures.
- [ ] Failed login returns a generic error, never "email not found".
- [ ] Sessions are verified on the server on every request, and stored server-side when possible.
- [ ] Token travels in a `HttpOnly; Secure; SameSite=Lax` cookie, never in localStorage.
- [ ] Access token lives 15 minutes, refresh token 7 to 30 days with rotation.
- [ ] JWTs are signed with ML-DSA or Ed25519, never RSA, and `alg` is allowlisted.
- [ ] Logout revokes the session, password change revokes every session.
- [ ] Reset link expires in 15 to 60 minutes, is single-use, and is unguessable.
- [ ] TOTP secret is stored encrypted and backup codes are given.
- [ ] OAuth ID tokens are verified on the server and linked by verified email.
- [ ] Account deletion removes data, sessions, and backups within the retention window.
- [ ] Every auth event is logged, and logs are kept 180 days for India.
- [ ] OTPs expire in 5 to 10 minutes, allow at most 5 attempts, are single-use, hashed at rest and rate-limited per account and IP.
- [ ] Signup, reset and OTP responses do not reveal whether an account exists, and new passwords are checked against breached-password lists.
- [ ] Session id rotates after login and privilege change, and sessions can be listed and revoked server-side.

## Available connectors

- Use the GitHub connector for repo reads and the Vercel connector for deployments when the app lives on GitHub or Vercel.
