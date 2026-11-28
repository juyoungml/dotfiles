# Codex layer

Codex-only configuration. Anything that also applies to Claude belongs one level up
in `agents/AGENTS.md` or `agents/skills/`.

| File | Installed as | How |
| --- | --- | --- |
| `../AGENTS.md` | `~/.codex/AGENTS.md` | symlink |
| `../skills/*` | `~/.agents/skills/*` | symlink per skill |
| `config.toml` | `~/.codex/config.toml` | copied once, only if missing |

`config.toml` is a seed, not a synced file: Codex records project trust levels and
connector state in it, which differ per machine. To change a portable default on a
machine that already has a config, edit `~/.codex/config.toml` by hand and mirror
the key here.
