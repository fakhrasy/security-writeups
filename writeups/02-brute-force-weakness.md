# Brute Force Weakness on Login Endpoints

| Field | Detail |
|-------|--------|
| Bug class | Improper Restriction of Excessive Authentication Attempts (CWE-307) |
| Framework | OWASP A07:2021 — Identification and Authentication Failures |
| Severity | High |
| Context | Coursework penetration test, target anonymized |
| Tools | Burp Suite Intruder, Kali Linux |

## Summary

The same coursework assessment found a login endpoint with no rate limiting, no account lockout, and no multi-factor authentication. Repeated password guesses were accepted indefinitely at full speed, so a weak or reused password could be found by automated guessing with no friction and no alert.

No credentials were harvested and no account was taken over for this finding; the weakness was demonstrated with controlled test attempts and reported with mitigations.

## Why It Matters

Credential stuffing and password spraying are automated and cheap. Without throttling, the only thing protecting an account is password entropy, and real users reuse passwords across breaches. CWE-307 turns every weak password into an eventual account compromise, and it chains with other bugs: one low-privilege account is often enough to reach internal features.

## Mitigations That Work

1. **Rate limiting** per account and per IP, with exponential backoff after repeated failures.
2. **Account lockout or step-up challenges** (CAPTCHA) after a small number of failed attempts, designed so attackers cannot lock out legitimate users permanently.
3. **Multi-factor authentication**, at minimum for administrator and privileged accounts.
4. **Breached-password screening** at registration and password change, rejecting passwords known from public breaches.
5. **Strong password hashing** (Argon2id / bcrypt) so a leaked database does not become instant plaintext.
6. **Monitoring and alerting** on authentication failure spikes, impossible travel, and credential-stuffing patterns.
7. **Generic error messages** and consistent response timing so responses do not reveal valid usernames.

## Testing Notes

- Measure baseline: how many attempts per minute does the endpoint accept, and does behavior change after failures?
- Check whether limits apply per account, per IP, or not at all; attackers rotate IPs, so per-account controls matter most.
- Verify lockout recovery is safe: unlock links must be single-use, expiring, and sent only to the account owner.

## Lessons Learned

Authentication hardening is layered. Rate limiting slows attackers, MFA makes a guessed password insufficient, and monitoring makes the attempt visible. Any single layer alone is bypassable; together they close the CWE-307 class.
