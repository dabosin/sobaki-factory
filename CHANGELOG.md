# Changelog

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
