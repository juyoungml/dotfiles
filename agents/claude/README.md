# Claude Code layer

Claude-only configuration. Anything that also applies to Codex belongs one level up
in `agents/AGENTS.md` or `agents/skills/`.

| File | Installed as | How |
| --- | --- | --- |
| `CLAUDE.md` | `~/.claude/CLAUDE.md` | symlink; imports `~/.agents/AGENTS.md`, then adds Claude-only notes |
| `settings.json` | `~/.claude/settings.json` | merged with `jq` (repo keys win; the existing file is backed up first) |

`settings.json` is merged instead of linked because Claude Code writes machine-local
state into that file (theme, notification toggles, permissions approved in a
session). Keep only portable, reviewed keys here: shared permissions, hooks, model
defaults, environment flags without secret values.

Arrays are replaced, not concatenated, during the merge. If you add a
`permissions.allow` list here, it becomes the whole list on every machine.

Reserved for later, add only when there is a recurring use:

- `agents/`: Claude subagent definitions (`~/.claude/agents/`).
- `hooks/`: scripts referenced from `settings.json` hooks.
- `.claude-plugin/`: a plugin manifest, if this layer needs to be installable via
  `/plugin marketplace add juyoungml/dotfiles` on machines without the installer.
