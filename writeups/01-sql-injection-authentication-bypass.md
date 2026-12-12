# SQL Injection Authentication Bypass — Case Study

| Field | Detail |
|-------|--------|
| Bug class | SQL Injection (CWE-89) |
| Severity | CVSS 9.8 Critical |
| Context | Coursework penetration test, target anonymized |
| Tools | Burp Suite, Kali Linux, manual testing |

## Summary

During a coursework penetration test of a web application, the login form built its authentication query by concatenating user input directly into SQL. A classic injection payload in the username field changed the logic of the `WHERE` clause, so the database returned a valid user row without knowing any password. The application then created an authenticated session with that account's privileges.

No real user data is reproduced here. The target is described only as a coursework web application, and all evidence was reported through the course channel.

## Methodology

1. **Recon and mapping** — identified the login endpoint, its parameters, and how errors were reflected.
2. **Hypothesis** — login forms that concatenate input are a textbook CWE-89 location, so I tested how the application handled quotes and boolean conditions.
3. **Confirmation** — a boolean-based payload made the query evaluate true for the first matching account, and the application issued a session. I stopped at proving authentication bypass; I did not dump tables or extract other users' data.
4. **Reporting** — documented the vulnerable parameter, the payload class, the impact, and the fix, with evidence redacted for the report.

## Why It Matters

Authentication is the front door. If the query logic itself can be rewritten by input, password strength, account lockout, and user training all become irrelevant: the attacker does not guess a credential, they change the question the database answers. With an administrator session, impact extends to full data access and application takeover, which is why this class scores CVSS 9.8.

## The Fix

**Parameterized queries (prepared statements) everywhere.** User input must travel as data, never as SQL syntax:

```php
// Vulnerable pattern (never do this)
$sql = "SELECT * FROM users WHERE username = '$username' AND password = '$password'";

// Safe pattern
$stmt = $pdo->prepare('SELECT * FROM users WHERE username = :username');
$stmt->execute(['username' => $username]);
$user = $stmt->fetch();
if ($user && password_verify($password, $user['password_hash'])) {
    // create session
}
```

Supporting controls:

- Hash passwords with `password_hash` / Argon2id, never store or compare plaintext.
- Least-privilege database account for the application; it should not be able to read unrelated schemas.
- Generic login error messages that do not reveal whether the username exists.
- Regression tests with injection payloads in CI, plus a WAF as defense in depth, not as the primary fix.

## Lessons Learned

- The most critical bug in an application is often in the most ordinary place: the login form.
- Proving impact does not require exploiting it fully. One authenticated session proved the point; stopping there protected real users.
- Developers fix faster when the report shows the exact vulnerable pattern and the safe replacement side by side.
