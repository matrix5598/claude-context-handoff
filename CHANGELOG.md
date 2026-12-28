# Changelog

## 1.1.0 (2026-12-28)

Security release. Thanks to the community member who reported security problems in our skills.

### Security
- **Medium:** prompt injection through a planted `HANDOFF.md`. The start prompt told the next agent to read and continue from the file without any caution, so a handoff from a pull request or cloned repo could steer the agent. Handoffs are now treated as notes: verified against git, risky commands need the user's OK, injection attempts are reported.
- **Medium:** secrets could end up in a committed `HANDOFF.md`. The skill now checks for key patterns before saving and asks whether the file may be committed (otherwise `.gitignore`).
- **Low:** the skill could write through a symlinked `HANDOFF.md` and change more than one line in `CLAUDE.md`. Both are now excluded.

### Added
- Section "Reading a handoff (security)" in SKILL.md.
- Windows install command (PowerShell). The skill itself is plain Markdown and works the same on macOS, Linux and Windows.
- SECURITY.md with the security model and how to report problems.

## 1.0.0
- First release.
