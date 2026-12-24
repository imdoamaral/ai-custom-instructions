# ai-custom-instructions

## Files
- `instructions.md` — Instructions for AI chats (not coding agents)
- `AGENTS.md` — Instructions for AI coding agents
- `coding-standards-template.md` — `CLAUDE.md` template for coding standards (by Fábio Akita; original source inside)
- `statusline-command.sh` — Custom Claude Code statusline script for Linux/macOS
- `statusline-command.ps1` — Custom Claude Code statusline script for Windows

---

## Claude Code Statusline
Displays the active model, effort level, and colored progress bars in the Claude Code terminal UI:

```text
Opus 5.5 · medium  |  ctx [████████░░░░░░░░░░░░] 42% 84k/200k  5h [██░░░░░░░░] 18%  7d [█░░░░░░░░░] 9%
```

### How to Use

#### Linux / macOS
Add the following to `~/.claude/settings.json`:

```json
{
  "statusLine": {
    "type": "command",
    "command": "sh /path/to/statusline-command.sh"
  }
}
```

#### Windows
Add the following to `%USERPROFILE%\.claude\settings.json`:

```json
{
  "statusLine": {
    "type": "command",
    "command": "pwsh -NoProfile -File C:/Users/<you>/.claude/statusline-command.ps1"
  }
}
```
