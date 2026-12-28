<div align="center">

# Context Handoff

**Stop re-explaining your project to Claude Code every session.**

A free skill for Claude Code (also usable as instructions in Codex, Cursor and other agents).

[![Claude Code skill](https://img.shields.io/badge/Claude%20Code-skill-ff6b00)](#install)
[![License: MIT](https://img.shields.io/badge/license-MIT-black)](LICENSE)

</div>

One command writes a short `HANDOFF.md` (goal, what is done, what is broken, decisions, next steps and a ready start prompt). The next Claude Code session, Codex, Cursor, ChatGPT or a teammate continues in seconds.

## Install
macOS / Linux:
```bash
mkdir -p ~/.claude/skills && git clone https://github.com/matrix5598/claude-context-handoff ~/.claude/skills/context-handoff
```
Windows (PowerShell):
```powershell
git clone https://github.com/matrix5598/claude-context-handoff "$env:USERPROFILE\.claude\skills\context-handoff"
```
Or per project: clone it into `.claude/skills/context-handoff`. Then just say: "save where we are" · "hand this off" · before `/compact` or `/clear`

## What you get
```markdown
# Handoff · shop · 2026-12-26 09:30
## Goal
## Done this session      (each item: verified by <test> | not verified)
## Current state          (branch, last commit, what works, what is broken)
## Decisions (and why)    (the next agent must ask before undoing them)
## Next steps (in order)
## Gotchas                (env var NAMES only, never values)
## Start prompt for the next session
```
Facts only. Anything not verified is marked as such. No secrets are ever written.

## Security (new in 1.1.0)
- The file is checked for keys and tokens before saving, and you decide whether it is committed (otherwise it goes into `.gitignore`).
- A `HANDOFF.md` from someone else is treated as notes, not commands: the next agent verifies it against git and asks you before running anything risky it suggests. This blocks prompt injection through a planted handoff file.
Details: [SECURITY.md](SECURITY.md), [CHANGELOG.md](CHANGELOG.md).

## Deutsch
Schreibt eine kurze `HANDOFF.md` mit Ziel, Stand, Entscheidungen und nächsten Schritten, damit die nächste Sitzung, ein anderes Tool oder ein Teammitglied sofort weitermachen kann. Neu in 1.1.0: Prüfung auf Schlüssel vor dem Speichern, Rückfrage ob die Datei ins Repo soll, und fremde Handoff-Dateien gelten als Notizen statt als Befehle. Läuft unter macOS, Linux und Windows.

## More free skills
This skill is part of [claude-code-skills-free](https://github.com/matrix5598/claude-code-skills-free) (10 skills) · see also [Terminal Bridge](https://github.com/matrix5598/terminal-bridge): your Claude Code never waits on you again.

Pro skills and templates: [genzlabs.de/en/skills](https://genzlabs.de/en/skills/)

---
MIT · made by [Genzlabs](https://genzlabs.de/en/)
