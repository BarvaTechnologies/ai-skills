# Skill: Bootstrap AI Agents

## Purpose

Set up a complete, enforced AI agent handoff system in any code repository.
After this skill runs, any AI agent (Claude Code, Cursor, OpenAI Codex, Antigravity, etc.)
can pick up where the last one left off — with zero ambiguity.

## When to invoke

Run this skill when:
- Starting a new repo that will involve multiple AI agents or models
- An existing repo has no handoff system and context is being lost between sessions
- Onboarding a new AI tool to an existing project

## What it creates

| File | Location | Purpose |
|---|---|---|
| `AGENTS.md` | repo root | Master context file — stack, architecture, conventions, gotchas, current state |
| `CLAUDE.md` | repo root | Auto-read by Claude Code; uses `@AGENTS.md` import |
| `.cursorrules` | repo root | Auto-read by Cursor IDE; compact rules + pointer to AGENTS.md |
| `SCRATCHPAD.md` | repo root | Rolling session log — append-only, read by every agent at session start |

---

## Step-by-Step Execution

### Step 1 — Gather context

Before writing any files, ask the user (or infer from the repo) the following:

1. **Project description** — What does this repo do in one sentence?
2. **Stack** — Language, runtime, frameworks, databases, infra
3. **Primary repo path** — Absolute path on the user's machine
4. **Key entry points** — The 3–5 files an agent must know about first
5. **How to run tests** — The single command that validates everything
6. **How to start the dev environment** — The single command to get it running
7. **Any OFF LIMITS paths or files** — Things that must never be deleted or committed
8. **Current status** — What's working, what's in progress, what's deferred

If the repo already exists, infer what you can from:
```bash
ls -la
cat README.md
git log --oneline -10
cat package.json   # or pom.xml, Cargo.toml, go.mod, etc.
```

---

### Step 2 — Create `AGENTS.md`

Write to `AGENTS.md` at the repo root using the template below.
Fill in ALL sections — do not leave placeholders.

```markdown
# AGENTS.md — AI Coding Agent Handoff System

> **Single source of truth** for any AI coding agent, model, or IDE working in this repo.
> Read this file **completely** before taking any action.
> Update the **Current State** section and write a `SCRATCHPAD.md` entry at the end of every session.

**Last updated:** [DATE]
**Updated by:** [Agent/Model Name]

---

## 1. Project Overview

**Project:** [One-sentence description]
**Stack:** [Language · Framework · Database · Infra]
**Primary repo path:** [Absolute path]
**Key entry points:**
- [file path] — [what it does]
- [file path] — [what it does]

---

## 2. Architecture & Structure

[Directory tree with inline comments explaining each key folder/file]

**Key architectural decisions:**
- [e.g. "No ORM — raw SQL"]
- [e.g. "Auth uses JWT, not sessions"]

---

## 3. Dev Environment Setup

```bash
# Prerequisites: [list them]

# Validate everything works (run this first)
[test command]

# Start the dev environment
[dev start command]

# Any other useful one-liners
```

**Ports / Services:**
- [port] — [what runs there]

**Credentials / Secrets:**
- [how to find them — never put actual secrets here]

---

## 4. Coding Conventions

- **Language/runtime:** [version]
- **Formatting:** [tool and how to run it]
- **Naming:** [conventions]
- **Test framework:** [name]
- **Commit format:** [e.g. Conventional Commits, or custom]
- **TDD rule:** [yes/no and expectations]

---

## 5. Constraints & Gotchas

- **STRICT COMMIT RULE:** NEVER run `git commit` without first updating `SCRATCHPAD.md` with your latest changes. The scratchpad update and the code changes must be in the exact same commit.
- **[Topic]:** [What not to do and why]
- **[Topic]:** [Known footgun]
- **[Topic]:** [Hard-won lesson]

---

## 6. Current State

**Overall status:** [e.g. "In active development", "Pre-launch", "Maintenance"]

### What's working:
- ✅ [feature]

### What's in progress:
- 🔄 [feature]

### What's intentionally deferred:
- [feature — reason]

---

## 7. Open Decisions

| Decision | Options | Status |
|---|---|---|
| [topic] | [Option A / Option B] | [Pending / Leaning A] |

---

## 8. Session Handoff Protocol

### Every agent MUST do at session START:

```bash
cat AGENTS.md
cat SCRATCHPAD.md
git log --oneline -10
grep -r "TODO(handoff)" . 2>/dev/null
[test command]
```

Then confirm:
> "Based on AGENTS.md and SCRATCHPAD.md, here is what I understand about the current state…"

### Every agent MUST do at session END:

1. Run the test command — must pass
2. Commit all changes
3. Write a `SCRATCHPAD.md` entry
4. Update **Current State** above if anything changed
5. `git add AGENTS.md SCRATCHPAD.md && git commit -m "chore: update agent handoff notes"`

---

## 9. SCRATCHPAD.md Entry Template

```markdown
---
## Session: [DATE] — [Agent/Model Name]

### Accomplished:
- 

### Not finished / why:
- 

### New blockers or decisions needed:
- 

### Recommended next action:
> 
---
```

---

## 10. Inline Handoff Markers

Leave breadcrumbs in code:

```
// TODO(handoff): <what needs to happen>
// Context: <why it's not done>
// Blocked on: <decision or dependency>
```

Find all open markers:
```bash
grep -r "TODO(handoff)" . 2>/dev/null
```

---

## 11. Agent-Specific Entry Points

| Agent | Auto-reads | Notes |
|---|---|---|
| Claude Code | `CLAUDE.md` | Uses `@AGENTS.md` import |
| Cursor | `.cursorrules` | Compact rules + pointer to this file |
| OpenAI Codex/CLI | `AGENTS.md` | Native support |
| Antigravity | Persistent context + KIs | Reads via knowledge items |
| Any other | — | Paste Section 8 session-start prompt manually |

---

## 12. Repo Snapshot Command

```bash
echo "=== GIT LOG ===" && git log --oneline -10 && \
echo "" && echo "=== TEST STATUS ===" && [TEST COMMAND] 2>&1 | tail -5 && \
echo "" && echo "=== OPEN HANDOFF MARKERS ===" && grep -r "TODO(handoff)" . 2>/dev/null || echo "None" && \
echo "" && echo "=== UNSTAGED CHANGES ===" && git status --short
```
```

---

### Step 3 — Create `CLAUDE.md`

```markdown
# [Project Name] — Claude Code Entry Point

@AGENTS.md

> The above imports the full project context from AGENTS.md.
> Read it completely before taking any action in this repo.
```

---

### Step 4 — Create `.cursorrules`

```markdown
# [Project Name] — Cursor Rules

Read AGENTS.md at the repo root before taking any action. It is the single source of truth.

## Quick Reference (full details in AGENTS.md)

- Stack: [one-liner]
- Run tests: [test command]
- Start dev: [dev command]

## Critical Rules
- **NEVER run `git commit` without first updating `SCRATCHPAD.md` with your latest changes.** The scratchpad update and the code changes must be in the same commit.
- [Most important constraint #1]
- [Most important constraint #2]
- [Most important constraint #3]

## Session Protocol
START: read AGENTS.md → read SCRATCHPAD.md → git log -10 → [test command]
END: [test command] → write SCRATCHPAD.md entry → git commit (all changes + scratchpad)
```

---

### Step 5 — Create `SCRATCHPAD.md`

```markdown
# SCRATCHPAD.md — Rolling Session Log

> Append a new entry at the end of every session. Newest entry at the bottom.
> Keep entries concise. This file is read by the next agent to orient themselves quickly.

---

## Session: [DATE] — [Agent/Model Name]

### Accomplished:
- Bootstrapped AI agent handoff system for this repo

### Not finished / why:
- N/A

### New blockers or decisions needed:
- None

### Recommended next action:
> [First real task for the next session]

---
```

---

### Step 6 — Verify and commit

```bash
# Check all files exist
ls -la AGENTS.md CLAUDE.md .cursorrules SCRATCHPAD.md

# Commit
git add AGENTS.md CLAUDE.md .cursorrules SCRATCHPAD.md
git commit -m "chore: bootstrap AI agent handoff system"
git push
```

---

## Enforcement mechanism

The system is self-enforcing because:

1. **Session START** — agents are instructed in `AGENTS.md` to read it and `SCRATCHPAD.md` before doing anything. Any agent that doesn't will be missing context and will produce lower-quality work.
2. **Session END** — agents must update `SCRATCHPAD.md` and commit. The commit history becomes an audit trail of what each agent did.
3. **`TODO(handoff)` markers** — in-code breadcrumbs that survive across sessions. The snapshot command surfaces them automatically.
4. **Versioned header** — `Last updated` + `Updated by` fields make stale docs visible at a glance.

## What makes a good AGENTS.md

- **Specific, not generic** — "run `make test`" not "run the tests"
- **Gotchas are the most valuable section** — what burned you once, write it down
- **Current State is always honest** — don't mark things ✅ until they truly work end-to-end
- **Short enough to read in 2 minutes** — if it takes longer, it won't be read
