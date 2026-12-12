# Responsible Disclosure Principles

How I handle security findings, in coursework, CTFs, and real systems.

1. **Authorization first.** I test systems I own, coursework targets, CTF environments, or systems with explicit permission. Curiosity is not authorization.
2. **Prove, don't plunder.** Demonstrate impact with the minimum access necessary. One authenticated session proves an authentication bypass; dumping a database proves nothing extra and harms real people.
3. **Protect data.** No personal data is copied, kept, shared, or published. Evidence is redacted before it enters any report.
4. **Report to the owner first.** Findings go privately to the system owner or through the course/official channel, with reproduction steps and a fix, before any public discussion.
5. **Give time to fix.** Public writeups wait until the issue is remediated or the agreed disclosure window passes, and they describe the bug class and mitigation, not a roadmap against a live target.
6. **Anonymize by default.** Public case studies name the vulnerability class (for example CWE-89), severity, methodology, and lessons — not the victim system, its URL, or its users.
7. **Help verify the fix.** A finding is closed when the patch is confirmed working, not when the email is sent.

Security research earns trust by making systems safer. That is the standard I hold my own work to, including the applications I build and ship.
