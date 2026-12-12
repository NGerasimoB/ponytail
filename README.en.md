# Ponytail

[Русский](README.md) · Codex · 2026.12.13

Solve development tasks with less code while preserving requirements.

## Examples

> `$ponytail` Simplify this handler without changing behavior.

Minimal solution with requirements checked.

## Requirements

Codex · Windows / macOS / Linux

Codex and a task are sufficient. Project-specific tooling is separate.

## Agent prompt

> Install into Codex from https://github.com/NGerasimoB/ponytail, branch main: . → $CODEX_HOME/skills/ponytail. Copy complete folders with resources, exclude .git and preserve local edits. Check dependencies and skill discovery. Report paths and missing components without running a production task.

## Manual setup

1. Download and extract the [ZIP](https://github.com/NGerasimoB/ponytail/archive/refs/heads/main.zip) or run `git clone --depth 1 https://github.com/NGerasimoB/ponytail.git`.
2. From the checkout copy the root contents (`.`) except `.git` into the folder below. The usual `$CODEX_HOME` is `~/.codex` or `%USERPROFILE%\.codex` on Windows.

| Source | Installed file |
|---|---|
| [.](./SKILL.md) | `$CODEX_HOME/skills/ponytail/SKILL.md` |

## Verify, update and uninstall

- Type `$` in a new Codex chat and select an installed skill such as `$ponytail`. Ask for required inputs without running the task.
- Download the latest version and replace only the chosen folder after saving local edits.
- To uninstall remove only that skill folder from `skills` and start a new chat.

## Version and credits

2026.12.13 · First publication of this Codex package. Prepared by NGerasimoB.

[MIT](LICENSE) · [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)
