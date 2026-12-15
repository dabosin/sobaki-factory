# Changelog

## 0.3.1 — 2026-12-15

- Stages call themselves stages, not skills: the plan and inline-build stages open with "Plan stage…" / "Build stage (inline)…", and cross-references say "stage".
- `plan.md` no longer starts with superpowers' "REQUIRED SUB-SKILL" line; it says the plan was built with sobaki-factory and points to `status.md` for the build mode.
- Stage files drop the skill-style `name` / `description` frontmatter (only `stage: <name>`), so nothing mistakes them for installable skills.
- "your human partner" (superpowers' wording) is now "the user".

## 0.3.0 — 2026-12-15

- Setup asks plainly: **branch** (this folder) or **worktree** (a second folder), with the trade-off of each. A project can set its default in AGENTS.md (`sobaki-factory workspace: branch` or `worktree`) and skip the question.
- Uncommitted changes are listed before a worktree is made, with the choice to commit them, carry them over or leave them.
- Worktree setup installs with the package manager the lockfile shows, offers to copy ignored env files, says whether the dev database is shared (and asks before migrations), and picks a free dev-server port.
- `status.md` records the workspace, branch, path and dev-server URL; the prototype and finish screenshots use that URL.
- The setup stage no longer calls itself a "skill".

## 0.2.0 — 2026-12-15

- Antigravity support: `.antigravity-plugin/plugin.json` for `agy plugin install`, and `references/antigravity-tools.md`, which maps skills, subagents, todos and worktrees to Antigravity's tools. The skills CLI already installs it for Antigravity. Not yet tested in a real Antigravity session.
- "Invoke a skill" now also means "read its `SKILL.md`" in tools without a skill-loading tool.
- Fixes since 0.1.0: setup/finish ordering, task-brief parsing, reviewer template.

## 0.1.0 — 2026-12-09

First public version. Experimental.

- Router with three tracks: feature, bug fix, small change.
- Feature track: spec (grilling + domain-modeling) → UI prototype (impeccable) → plan → build (subagent-driven or inline) → verify → PR with prototype-vs-final screenshots.
- Approval gates: spec, prototype, screenshot list. Never merges.
- Per-feature folder `docs/delivery/YYYY-MM-DD-<feature>/` with `status.md` for resuming.
- Plan, build, TDD, debugging, review and verification stages adapted from obra/superpowers 6.1.1.
- Fallbacks when grilling, domain-modeling, impeccable, gh or Playwright are missing.
- Cross-model review is a stub.
