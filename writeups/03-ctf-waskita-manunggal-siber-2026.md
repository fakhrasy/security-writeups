# CTF Reflection — Waskita Manunggal Siber 2026

In 2026 I competed in **Waskita Manunggal Siber**, a Capture The Flag competition, as part of my cybersecurity coursework journey at Cyber University.

## What CTFs Teach That Lectures Don't

- **Triage under time pressure.** You cannot solve everything; you learn to read a challenge, estimate difficulty, and allocate time where points are reachable.
- **Hypothesis-driven testing.** Every challenge is a small system with one intended weakness. Stating the hypothesis before firing tools saves hours.
- **Tool fluency.** Burp Suite, Kali Linux utilities, and scripting stop being theory when the clock is running.
- **Documentation discipline.** Notes taken during a challenge become the writeup after it. The same habit makes penetration test reports reproducible.

## How It Changed My Testing

Before CTFs, my testing was checklist-first. After competing, it is hypothesis-first: map the application, guess where the developer trusted input, then test that boundary manually. That mindset is what found the SQL injection authentication bypass in my coursework assessment (CWE-89, CVSS 9.8) — a login form is exactly the kind of ordinary surface CTFs teach you to question.

## Advice for Students Starting CTFs

1. Start with web challenges; they map directly to real application security work.
2. Keep a personal notebook of payload classes and fixes, not just flags.
3. Always write the mitigation next to the exploit. Employers hire defenders who understand both sides.
4. Compete with a team when you can; explaining a solve out loud exposes gaps in your own understanding.

CTF participation is now a permanent part of how I learn: compete, reflect, write it up, apply it to real systems I build — including security-testing my own ZETA super-app before every release.
