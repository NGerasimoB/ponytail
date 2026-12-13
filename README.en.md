# Ponytail

**Solve development tasks with less code while preserving requirements.**

Codex · 2026.12.13 · [Русский](README.md)

[Features](#features) · [Install](#install) · [Commands](#commands) · [FAQ](#faq)

<a name="features"></a>

## What Ponytail does

```text
$ponytail Simplify this handler without changing behavior.
```

Minimal solution with requirements checked.

## Why use it

Validating one field may take an existing validator rather than a new module and dependency. Ponytail looks for that option first. A shorter solution that breaks an edge case does not qualify.

## How it works

1. State expected behavior and exceptions.
2. Check what the project already provides.
3. Compare the smallest change against the requirements.

<a name="install"></a>

## Installation

Paste into Codex:

```text
Install from https://github.com/NGerasimoB/ponytail, branch main:
. → $CODEX_HOME/skills/ponytail
Copy the folders with resources, excluding .git. A dot means the repository root.
CODEX_HOME defaults to ~/.codex. Preserve local edits.
Check dependencies and skill discovery. Report missing components.
Do not run production tasks during setup.
```

<details>
<summary><strong>Requirements and dependencies</strong></summary>

Codex · Windows / macOS / Linux

Codex and a task are sufficient. Project-specific tooling is separate.

</details>

<details>
<summary><strong>Manual installation and setup</strong></summary>

1. Download and extract the [ZIP](https://github.com/NGerasimoB/ponytail/archive/refs/heads/main.zip) or run `git clone --depth 1 https://github.com/NGerasimoB/ponytail.git`.
2. From the checkout copy the root contents (`.`) except `.git` into the folder below. The usual `$CODEX_HOME` is `~/.codex` or `%USERPROFILE%\.codex` on Windows.

| Source | Installed file |
|---|---|
| [.](./SKILL.md) | `$CODEX_HOME/skills/ponytail/SKILL.md` |

</details>

<details>
<summary><strong>Verification, updates and removal</strong></summary>

- Type `$` in a new Codex chat and select an installed skill such as `$ponytail`. Ask for required inputs without running the task.
- Download the latest version and replace only the chosen folder after saving local edits.
- To uninstall remove only that skill folder from `skills` and start a new chat.

</details>

<a name="commands"></a>

## Commands

| Request | Result |
| :--- | :--- |
| `$ponytail Find an existing replacement for this function without edits` | Reuse candidates |
| `$ponytail Compare complexity and empty-input handling in these alternatives` | An edge-case-aware comparison |

<a name="faq"></a>

## FAQ

<details>
<summary><strong>Is the shortest answer always best?</strong></summary>

No. Requirements and observable behavior come first.

</details>

<details>
<summary><strong>How do I limit the scope?</strong></summary>

Name the function and ask to apply the approach only to that task.

</details>

<details>
<summary><strong>Change history</strong></summary>

2026.12.13 · First publication of this Codex package. Prepared by NGerasimoB.

</details>

<details>
<summary><strong>Technical documentation</strong></summary>

- [ponytail](./SKILL.md)
- [upstream-lock.json](upstream-lock.json)

</details>

<details>
<summary><strong>License and sources</strong></summary>

[MIT](LICENSE) · [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)

</details>

---

Package by [NGerasimoB](https://github.com/NGerasimoB) · [More skills](https://github.com/NGerasimoB?tab=repositories)
