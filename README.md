# Augment Rules — Karpathy Extended for 2026

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Augment Code](https://img.shields.io/badge/Augment-Code-4A90E2?logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0xMiAyTDIgN2wxMCA1IDEwLTV6TTIgMTdsOCA0IDgtNE0yIDEybDggNCA4LTQiLz48L3N2Zz4=&logoColor=white)](https://www.augmentcode.com/)
[![VS Code](https://img.shields.io/badge/VS%20Code-Extension-007ACC?logo=visualstudiocode&logoColor=white)](https://marketplace.visualstudio.com/items?itemName=augment.vscode-augment)
[![Claude](https://img.shields.io/badge/Claude-Anthropic-D97757?logo=anthropic&logoColor=white)](https://www.anthropic.com/)
[![Based on Karpathy Skills](https://img.shields.io/badge/Based%20on-andrej--karpathy--skills-brightgreen?logo=github&logoColor=white)](https://github.com/forrestchang/andrej-karpathy-skills)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)

> **11 behavioral rules** that make [Augment Code](https://www.augmentcode.com/) act more like a careful senior engineer and less like an eager junior who runs with assumptions.
> Extends [Karpathy's 4 core principles](https://x.com/karpathy/status/2015883857489522876) with 7 Augment-specific rules for 2026 — covering Skills, the Context Engine, sub-agents, MCP tools, and hierarchical rule loading.

---

## The Problem

From Andrej Karpathy's original post:

> *"The models make wrong assumptions on your behalf and just run along with them without checking. They don't manage their confusion, don't seek clarifications, don't surface inconsistencies, don't present tradeoffs, don't push back when they should."*

> *"They really like to overcomplicate code and APIs, bloat abstractions… implement a bloated construction over 1000 lines when 100 would do."*

> *"They still sometimes change/remove comments and code they don't sufficiently understand as side effects, even if orthogonal to the task."*

These three files directly address all of this — and then go further to tame Augment-specific patterns that weren't on Karpathy's radar in 2025.

---

## The Three Files

| File | Purpose | Edit before use? | Size |
|---|---|---|---|
| [`01-karpathy-core.md`](01-karpathy-core.md) | 4 meta-principles for LLM coding behavior | No — drop in as-is | ~2 KB |
| [`02-augment-modern.md`](02-augment-modern.md) | 7 Augment-specific extensions for 2026 | No — drop in as-is | ~3 KB |
| [`03-personal-conventions.md`](03-personal-conventions.md) | Personal stack preferences template | **Yes — fill in your stack** | ~2 KB |

> **File 03 is a template.** Open it, keep sections where you have strong preferences, delete the rest. An empty or generic rule is noisier than no rule. A 2 KB file with five real preferences beats a 10 KB file full of generic advice the model already knows.

---

## The 11 Principles at a Glance

### 📁 File 01 — Karpathy Core (principles 1–4)

These four principles are the original Karpathy guidelines, lightly reformatted for Augment's rule format. They address the core LLM coding pitfalls.

| # | Principle | Addresses |
|---|---|---|
| 1 | **Think Before Coding** — state assumptions, surface tradeoffs, ask when confused | Silent wrong assumptions, hidden confusion |
| 2 | **Simplicity First** — minimum code, no speculative features or abstractions | Bloated 1000-line solutions, over-engineering |
| 3 | **Surgical Changes** — touch only what you must, clean up only your own mess | Drive-by refactoring, orphaned imports |
| 4 | **Goal-Driven Execution** — define success criteria, loop until verified | Imperative instructions without verifiable goals |

> *From Karpathy:* "LLMs are exceptionally good at looping until they meet specific goals. Don't tell it what to do, give it success criteria and watch it go."

### 📁 File 02 — Augment Modern (principles 5–11)

Seven extensions that map the Karpathy discipline onto Augment's specific tooling and 2026 feature set.

| # | Principle | What it prevents |
|---|---|---|
| 5 | **Use Existing Skills, Commands, and Hooks First** — check before improvising | Reimplementing Augment extension points from scratch |
| 6 | **Verify Assumptions Against the Codebase** — use Context Engine before stating anything | Hallucinated function signatures, wrong callers |
| 7 | **Delegate to Sub-agents Only When Verifiable** — orthogonal tasks only | Token waste on poorly parallelized work |
| 8 | **Prefer MCP Tools Over Reimplementing** — use connected servers directly | Brittle ad-hoc HTTP clients instead of MCP calls |
| 9 | **Respect Hierarchical Rules** — subdirectory rules override root rules | Root conventions silently overriding project rules |
| 10 | **Watch Plan Drift on Long Tasks** — surface changes, don't silently re-derive | Quiet mid-task restarts that undo earlier work |
| 11 | **Token and Credit Awareness** — weigh loop termination and scope before starting | Runaway retrieval chains, unbounded sub-agent loops |

### 📁 File 03 — Personal Conventions (your template)

A template for your own stack preferences. Sections cover: languages & frameworks, database & persistence, frontend, backend/server, code style, communication, security defaults, and testing. Fill in only what you have strong opinions about — or delete sections entirely.

---

## Install

Drop the files into Augment's **user-rules directory**. Augment loads all `.md` files from this directory as **"Always" rules** that apply across every workspace, automatically.

### 🐧 Linux / macOS

```bash
git clone https://github.com/Hessevalentino/Augment-Rules-Karpathy-Extended-for-2026.git
cd Augment-Rules-Karpathy-Extended-for-2026

mkdir -p ~/.augment/rules
cp 01-karpathy-core.md 02-augment-modern.md 03-personal-conventions.md ~/.augment/rules/
```

Or, to always stay up to date, symlink instead of copy:

```bash
ln -s "$(pwd)/01-karpathy-core.md" ~/.augment/rules/
ln -s "$(pwd)/02-augment-modern.md" ~/.augment/rules/
ln -s "$(pwd)/03-personal-conventions.md" ~/.augment/rules/
```

### 🪟 Windows (PowerShell)

```powershell
git clone https://github.com/Hessevalentino/Augment-Rules-Karpathy-Extended-for-2026.git
cd Augment-Rules-Karpathy-Extended-for-2026

New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.augment\rules"
Copy-Item 01-karpathy-core.md, 02-augment-modern.md, 03-personal-conventions.md `
  -Destination "$env:USERPROFILE\.augment\rules\"
```

### 🪟 Windows (cmd.exe — no PowerShell)

```cmd
mkdir "%USERPROFILE%\.augment\rules"
copy 01-karpathy-core.md "%USERPROFILE%\.augment\rules\"
copy 02-augment-modern.md "%USERPROFILE%\.augment\rules\"
copy 03-personal-conventions.md "%USERPROFILE%\.augment\rules\"
```

### 🪟 Windows (File Explorer, no shell)

1. Type `%USERPROFILE%` into File Explorer's address bar → press Enter.
2. Create a folder named `.augment` (the leading dot is fine on Windows).
3. Inside it, create a folder named `rules`.
4. Drop the three `.md` files in.

### 🖥️ VS Code UI (no filesystem access needed)

If you can't write to `~/.augment/rules/` (e.g. locked-down work laptop):

1. Open the **Augment panel** → click `(⋯)` → **Settings** → **User Guidelines and Rules**
2. Click **Add Rules & Guidelines**
3. Paste each file's contents into the Guidelines textarea, separated by `---`

> **Note:** This stores rules in IDE-local storage, not `~/.augment/rules/`. They won't sync to the Auggie CLI on the same machine. For most users this is fine — use the filesystem method if you also use the CLI.

---

## Verify the Install

In a new Augment chat, ask:

```
List the rules and guidelines you're currently following.
```

Augment should report all three rule files under its user-rules section. If a file is missing, double-check the path — common mistake is a typo in `.augment/rules/` (note: **no** `s` on `.augment`).

---

## Customizing File 03

The personal conventions file has these sections — keep what applies, delete the rest:

```
Languages and Frameworks   ← your actual stack, not the placeholders
Database and Persistence   ← engine choice, ORM preference, migration strategy
Frontend                   ← build tooling, CSS approach, browser targets
Backend / Server           ← runtime, process manager, config style
Code Style and Comments    ← formatter, linter, comment density
Communication              ← chat language, commit message style
Security Defaults          ← baselines (keep these — they're universally useful)
Testing                    ← framework, coverage expectations, naming
```

**Decision rule for each section:** *"Do I have a real preference here that differs from the model's default?"* If no — delete the section. If yes — edit the placeholders to match your actual stack.

---

## Rule Hierarchy

```
Workspace rules (.augment/rules/ inside a project repo)
        ↓  override
These user rules (~/.augment/rules/)
        ↓  override
LLM defaults
```

If a project's `.augment/rules/` directory or `AGENTS.md`/`CLAUDE.md` files conflict with anything here, **project rules win**. This is by design — your personal preferences shouldn't override what a project's maintainers have decided.

---

## Size and Budget

| File | Approximate size |
|---|---|
| `01-karpathy-core.md` | ~2 KB |
| `02-augment-modern.md` | ~3 KB |
| `03-personal-conventions.md` (filled in) | ~2–4 KB |
| **Total** | **~7–9 KB** |

Augment's character cap for workspace rules + guidelines combined is **49,512 characters**, but **user rules don't compete for that budget**. These files are well within limits.

---

## How to Know It's Working

These rules are working if you observe:

- ✅ **Fewer unnecessary diff lines** — only the requested changes appear
- ✅ **Simpler first drafts** — code is reasonably sized the first time
- ✅ **Clarifying questions before mistakes** — not after
- ✅ **Clean, minimal PRs** — no drive-by refactoring or unsolicited "improvements"
- ✅ **Verified codebase references** — no hallucinated function signatures
- ✅ **Explicit plan changes** — the model says when and why it's pivoting

---

## Credits

- **Original 4 principles:** [Andrej Karpathy](https://x.com/karpathy/status/2015883857489522876) — post that started it all
- **Upstream skill repo:** [forrestchang/andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills) — the `CLAUDE.md` this builds on
- **Augment-specific extensions (rules 5–11):** Derived from [Augment Code](https://www.augmentcode.com/) documentation and changelog as of early 2026.

---

## License

[MIT](LICENSE) — same as the upstream Karpathy ruleset. Fork, adapt, share.
