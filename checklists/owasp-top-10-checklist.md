# OWASP Top 10 Web Security Checklist

The manual checklist I run against web applications I build or am authorized to test. Primary tools: **Burp Suite** for intercepting and replaying traffic, **Kali Linux** for supporting utilities, and a browser with devtools. Automation supports the process; manual hypothesis testing leads it.

## A01 Broken Access Control
- [ ] Change object IDs in URLs and API calls; can I read another user's data (IDOR)?
- [ ] Call admin endpoints with a regular user session.
- [ ] Check forced browsing to authenticated pages after logout.

## A02 Cryptographic Failures
- [ ] HTTPS everywhere, HSTS set, no mixed content.
- [ ] Passwords hashed with Argon2id/bcrypt; no plaintext or MD5 anywhere.
- [ ] Sensitive data not exposed in URLs, logs, or error messages.

## A03 Injection
- [ ] SQL injection probes on every input that reaches a query (login first).
- [ ] XSS: reflected, stored, and DOM-based, including file names and profile fields.
- [ ] Command injection where filenames or system calls are involved.

## A04 Insecure Design
- [ ] Business logic abuse: negative quantities, price tampering, workflow skipping.
- [ ] Rate limits on expensive or sensitive actions.

## A05 Security Misconfiguration
- [ ] Default credentials removed, debug mode off in production.
- [ ] Security headers present (CSP, X-Content-Type-Options, frame protection).
- [ ] Directory listing and verbose errors disabled.

## A06 Vulnerable and Outdated Components
- [ ] Dependencies inventoried and patched; check known CVEs for framework versions.
- [ ] Unused features, pages, and endpoints removed.

## A07 Identification and Authentication Failures
- [ ] Brute force resistance: rate limiting, lockout/backoff, MFA for privileged accounts (CWE-307).
- [ ] Session tokens unpredictable, rotated after login, invalidated on logout.
- [ ] Password reset tokens single-use and expiring.

## A08 Software and Data Integrity Failures
- [ ] File uploads validated by type and content, stored outside web root, never executed.
- [ ] CI/CD and update mechanisms verify integrity.

## A09 Security Logging and Monitoring Failures
- [ ] Authentication failures and access-control denials are logged.
- [ ] Alerts exist for brute force and anomalous access patterns.

## A10 Server-Side Request Forgery
- [ ] URL-fetching features validate destination against an allowlist.
- [ ] Internal metadata endpoints unreachable from the application.

## Reporting
For every confirmed finding: title, CWE, severity (CVSS), affected parameter, reproduction steps with redacted evidence, business impact, and the concrete fix. No finding ships without a mitigation a developer can apply.
