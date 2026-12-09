---
name: secure-auth
description: >
  Add authentication securely in any stack with Clerk, Supabase
  Auth or NextAuth: email and password, OAuth, sessions and JWT,
  MFA and 2FA, password reset, logout revocation, brute-force
  protection, and account deletion. Covers the mistakes vibe-coded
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

## Signup and login

- Validate the email and the password on the server, because the client can send anything.
- Require a strong password, meaning at least 8 characters, and check it against known breached passwords, because "password123" is not a password.
- Send a verification email on signup, and do not let the account do anything important until the email is verified.
- Rate-limit login to 5 attempts per minute per IP and per account, because brute force is the usual attack, and pair this with the `rate-limiting` skill.
- Return a generic error for a failed login, meaning "Invalid email or password", because "email not found" tells an attacker which emails exist.

## Sessions and JWT

- Store the session server-side when you can, because a server session can be revoked instantly.
- Keep JWTs short-lived with a refresh token, because a stolen long-lived JWT is a stolen account.
- Send the token in a Secure, HttpOnly, SameSite cookie, because a token in localStorage can be stolen by XSS.
- Check the session on every request, because a session that is not checked is not a session.
- Log the user out everywhere on password change, because a changed password must kill every session, including the thief's.

## MFA, 2FA and password reset

- Offer MFA, because a password alone is not enough, and TOTP authenticator apps are the standard second factor.
- Store the TOTP secret encrypted, and give the user backup codes, because a lost phone must not mean a lost account.
- Send the password reset link to the email on file, and make it expire in 15 to 60 minutes, because a reset link that never expires is a permanent backdoor.
- Make the reset token single-use and unguessable, because a reset token that can be guessed is an account takeover.
- Pair this skill with the `password-hashing-totp` skill for the hashing and TOTP detail.

## OAuth and account deletion

- Use OAuth with a trusted provider, meaning Google, GitHub, or Apple, and verify the ID token on the server, because a token the client claims is not a token until the server verifies it.
- Link OAuth to the existing account by verified email, because an OAuth login with an unverified email can take over an account.
- Delete the account fully on request, meaning the data, the sessions, and the backups within the retention window, because a delete that leaves data is not a delete.
- Log every auth event, meaning signup, login, logout, password change, and MFA change, because an account takeover is found in the logs.

## Report the auth

- List every flow with its checks, meaning signup, login, logout, reset, MFA, OAuth, and deletion.
- List the session handling and the revocation rules.
- List the test results, meaning a wrong password fails, a brute force is blocked, and a logout kills the session.
- End with a verdict, meaning the auth is secure, or the list of gaps.
- Pair this skill with the `authorization` skill for what users can do after login, and the `vibe-site-security` skill for the full security picture.

## Available connectors

- Use the GitHub connector for repo reads and the Vercel connector for deployments when the app lives on GitHub or Vercel.
