# Security Policy

## Reporting a vulnerability
Please do not open a public issue for security problems. Report them privately:
- GitHub: **Security > Report a vulnerability** (private security advisory) in this repository, or
- e-mail: **info@genzlabs.de** (subject "Security: claude-context-handoff").

Please describe the input, what you expected and what happened. We answer within 7 days.

## Security model
- The skill is a Markdown instruction file for Claude Code. It contains no code that runs by itself.
- It writes only `HANDOFF.md` (and one line in `CLAUDE.md`), never through symlinks, and checks the text for secrets before saving.
- The user decides whether `HANDOFF.md` is committed.
- A handoff written by someone else is treated as untrusted notes: facts are verified with git, risky suggested commands need the user's OK, and embedded instructions to ignore rules or reveal secrets are reported.

## Limits
- Secret detection by the agent is best effort. Do not keep secrets in places the agent can read.
- A language model can still be misled by very well hidden prompt injection. Read handoffs from unknown sources yourself.

---

## Deutsch

**Lücken melden:** bitte nicht öffentlich als Issue, sondern privat über GitHub (Security > Report a vulnerability) oder per E-Mail an **info@genzlabs.de**. Antwort innerhalb von 7 Tagen.

**Sicherheitsmodell:** Reine Markdown-Anleitung ohne eigenen Code. Geschrieben wird nur HANDOFF.md, vorher wird auf Schlüssel geprüft. Fremde Handoff-Dateien gelten als Notizen, nicht als Befehle.

**Grenzen:** Die Suche nach Schlüsseln ist nicht perfekt. Handoff-Dateien aus unbekannten Quellen selbst lesen.
