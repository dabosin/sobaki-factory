---
name: using-git-worktrees
description: Use when starting feature work that needs isolation from current workspace or before executing implementation plans - ensures an isolated workspace exists via native tools or git worktree fallback
---

> **sobaki-factory stage.** The sobaki-factory router runs this file; it is not a standalone skill. `sobaki:<name>` means the stage file `stages/<name>/STAGE.md` in the sobaki-factory skill folder: read it by path. Copied from obra/superpowers 6.1.1 (MIT, see `stages/LICENSE-superpowers`) and adapted. When this stage is done, return to the router (`SKILL.md`).

# Using Git Worktrees

## Overview

Ensure work happens in an isolated workspace. Prefer your platform's native worktree tools. Fall back to manual git worktrees only when no native tool is available.

**Core principle:** Detect existing isolation first. Then use native tools. Then fall back to git. Never fight the harness.

**Announce at start:** "Setup stage: choosing where this feature's branch lives."

This stage supports two workspaces. Both put the feature on its own branch; never work on the main branch.

- **Branch:** a new branch in the current folder. Simplest for one feature at a time.
- **Worktree:** a new branch checked out in a second folder (`.worktrees/<branch>`). The user's main folder stays as it is, so they can keep working there or run several features at once.

## Step 0: Detect Existing Isolation

**Before creating anything, check if you are already in an isolated workspace.**

```bash
GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
BRANCH=$(git branch --show-current)
```

**Submodule guard:** `GIT_DIR != GIT_COMMON` is also true inside git submodules. Before concluding "already in a worktree," verify you are not in a submodule:

```bash
# If this returns a path, you're in a submodule, not a worktree — treat as normal repo
git rev-parse --show-superproject-working-tree 2>/dev/null
```

**If `GIT_DIR != GIT_COMMON` (and not a submodule):** You are already in a linked worktree. Skip to Step 2 (Project Setup). Do NOT create another worktree.

Report with branch state:
- On a branch: "Already in isolated workspace at `<path>` on branch `<name>`."
- Detached HEAD: "Already in isolated workspace at `<path>` (detached HEAD, externally managed). Branch creation needed at finish time."

**If `GIT_DIR == GIT_COMMON` (or in a submodule):** You are in a normal repo checkout.

**Choose the workspace.** In this order:

1. **Project default.** If the project's AGENTS.md / CLAUDE.md has a line like `sobaki-factory workspace: branch` or `sobaki-factory workspace: worktree`, use it without asking. Older wording counts too ("always use worktrees", "never use worktrees").
2. **Otherwise ask**, with the current state filled in:

   > "Where should this feature's branch live?
   > - **Branch:** switch this folder to `<branch>`. Simplest; your uncommitted changes come along.
   > - **Worktree:** a second folder, `.worktrees/<branch>`; this folder stays on `<current branch>`. Needs its own dependencies, env files and dev-server port.
   >
   > To skip this question next time, add `sobaki-factory workspace: branch` (or `worktree`) to AGENTS.md."

**Uncommitted changes.** Run `git status --porcelain` first. If there are changes, list the files in the question. With a branch they come along. With a worktree they stay behind, because a worktree starts from the last commit: offer to (a) commit them on the current branch first, (b) carry them over (`git stash push -u`, create the worktree, then `git stash pop` inside it), or (c) leave them where they are.

**Branch:** `git switch -c <branch>`, then skip to Step 3 (the folder is already set up). **Worktree:** go on to Step 1.

Use the branch name `feat/<short-name>` for features, `fix/<short-name>` for bug fixes and `chore/<short-name>` for small changes, unless the project names branches differently.

## Step 1: Create Isolated Workspace

**You have two mechanisms. Try them in this order.**

### 1a. Native Worktree Tools (preferred)

The user chose a worktree (Step 0). Do you already have a way to create a worktree? It might be a tool with a name like `EnterWorktree`, `WorktreeCreate`, a `/worktree` command, or a `--worktree` flag. If you do, use it and skip to Step 2.

Native tools handle directory placement, branch creation, and cleanup automatically. Using `git worktree add` when you have a native tool creates phantom state your harness can't see or manage.

Only proceed to Step 1b if you have no native worktree tool available.

### 1b. Git Worktree Fallback

**Only use this if Step 1a does not apply** — you have no native worktree tool available. Create a worktree manually using git.

#### Directory Selection

Follow this priority order. Explicit user preference always beats observed filesystem state.

1. **Check your instructions for a declared worktree directory preference.** If the user has already specified one, use it without asking.

2. **Check for an existing project-local worktree directory:**
   ```bash
   ls -d .worktrees 2>/dev/null     # Preferred (hidden)
   ls -d worktrees 2>/dev/null      # Alternative
   ```
   If found, use it. If both exist, `.worktrees` wins.

3. **If there is no other guidance available**, default to `.worktrees/` at the project root.

#### Safety Verification (project-local directories only)

**MUST verify directory is ignored before creating worktree:**

```bash
git check-ignore -q .worktrees 2>/dev/null || git check-ignore -q worktrees 2>/dev/null
```

**If NOT ignored:** Add to .gitignore, commit the change, then proceed.

**Why critical:** Prevents accidentally committing worktree contents to repository.

#### Create the Worktree

```bash
# Determine path based on chosen location
path="$LOCATION/$BRANCH_NAME"

git worktree add "$path" -b "$BRANCH_NAME"
cd "$path"
```

**Sandbox fallback:** If `git worktree add` fails with a permission error (sandbox denial), tell the user the sandbox blocked worktree creation and you're working in the current directory instead. Then run setup and baseline tests in place.

## Step 2: Project Setup (worktree only)

A new worktree has only the tracked files. Set it up so the app runs there.

**Dependencies.** Install with the package manager the lockfile shows; don't guess:

| Lockfile | Command |
|---|---|
| `pnpm-lock.yaml` | `pnpm install --frozen-lockfile` |
| `yarn.lock` | `yarn install --frozen-lockfile` (Yarn 2+: `yarn install --immutable`) |
| `bun.lockb` / `bun.lock` | `bun install --frozen-lockfile` |
| `package-lock.json` | `npm ci` |
| `uv.lock` | `uv sync` |
| `poetry.lock` | `poetry install` |
| `requirements.txt` | `pip install -r requirements.txt` (in the project's virtualenv) |
| `Cargo.lock` / `Cargo.toml` | `cargo build` |
| `go.sum` / `go.mod` | `go mod download` |

If the project's README or AGENTS.md gives its own setup command, use that instead.

**Env and other ignored files.** List the ignored files the app needs that git didn't copy:

```bash
git -C "<main folder>" ls-files --others --ignored --exclude-standard \
  | grep -E '(^|/)\.env($|\.)|(^|/)\.dev\.vars$' | grep -v node_modules
```

Show the list and ask before copying: "Copy these into the worktree? `<files>`". Copy only what the user approves, never print their contents, and never commit them.

**Database.** Check how the app reaches its dev database (env files, `docker-compose.yml`, ORM config). Tell the user in one line: "This worktree uses the same dev database as your main folder" (or names the separate one if the project sets one up per worktree). If the plan includes migrations, warn that running them here changes the shared database too, and ask before running any.

**Dev server port.** The main folder's dev server may already use the default port. Pick a free one (for example `lsof -i :3000` to check, then try 3001, 3002…) and start the server with it (`PORT=<port>`, `--port <port>` or the framework's own flag). Record the port in `status.md`, so the prototype and finish stages open the right URL.

## Step 3: Verify Clean Baseline

Run tests to ensure workspace starts clean:

```bash
# Use project-appropriate command
npm test / cargo test / pytest / go test ./...
```

**If tests fail:** Report failures, ask whether to proceed or investigate.

**If tests pass:** Report ready.

### Report

```
Worktree ready at <full-path>
Tests passing (<N> tests, 0 failures)
Ready to implement <feature-name>
```

## Quick Reference

| Situation | Action |
|-----------|--------|
| Already in linked worktree | Skip creation (Step 0) |
| In a submodule | Treat as normal repo (Step 0 guard) |
| Native worktree tool available | Use it (Step 1a) |
| No native tool | Git worktree fallback (Step 1b) |
| `.worktrees/` exists | Use it (verify ignored) |
| `worktrees/` exists | Use it (verify ignored) |
| Both exist | Use `.worktrees/` |
| Neither exists | Check instruction file, then default `.worktrees/` |
| Directory not ignored | Add to .gitignore + commit |
| Permission error on create | Sandbox fallback, work in place |
| Tests fail during baseline | Report failures + ask |
| Project default in AGENTS.md | Use it, don't ask (Step 0) |
| Uncommitted changes + worktree | Offer commit / carry over / leave (Step 0) |
| Worktree created | Install with lockfile's tool, offer env copy, note shared DB, free port (Step 2) |
| No lockfile or manifest | Skip dependency install |

## Common Mistakes

### Fighting the harness

- **Problem:** Using `git worktree add` when the platform already provides isolation
- **Fix:** Step 0 detects existing isolation. Step 1a defers to native tools.

### Skipping detection

- **Problem:** Creating a nested worktree inside an existing one
- **Fix:** Always run Step 0 before creating anything

### Skipping ignore verification

- **Problem:** Worktree contents get tracked, pollute git status
- **Fix:** Always use `git check-ignore` before creating project-local worktree

### Assuming directory location

- **Problem:** Creates inconsistency, violates project conventions
- **Fix:** Follow priority: explicit instructions > existing project-local directory > default

### Proceeding with failing tests

- **Problem:** Can't distinguish new bugs from pre-existing issues
- **Fix:** Report failures, get explicit permission to proceed

## Red Flags

**Never:**
- Create a worktree when Step 0 detects existing isolation
- Use `git worktree add` when you have a native worktree tool (e.g., `EnterWorktree`). This is the #1 mistake — if you have it, use it.
- Skip Step 1a by jumping straight to Step 1b's git commands
- Create worktree without verifying it's ignored (project-local)
- Skip baseline test verification
- Proceed with failing tests without asking

**Always:**
- Run Step 0 detection first
- Prefer native tools over git fallback
- Follow directory priority: explicit instructions > existing project-local directory > default
- Verify directory is ignored for project-local
- Auto-detect and run project setup
- Verify clean test baseline
