# sobaki-factory

> **Experimental (v0.3).** I use this daily and it changes often. Expect breaking changes until 1.0.

A delivery flow for coding agents (Claude Code, Cursor and Antigravity): **spec → UI prototype → plan → build → verify → PR with screenshots.**

You approve the spec and a clickable prototype *before* any real code is written, so a wrong idea costs a prototype tweak, not a rewrite.

## Why

Agent workflows like [superpowers](https://github.com/obra/superpowers) are great at planning and building, but most rework happens after you *see* the result. sobaki-factory adds what I was missing:

- **Deeper spec alignment:** a relentless grilling interview that also keeps a glossary and decision records, instead of a few brainstorming questions.
- **UI prototype before the plan:** built with your real components (or static HTML for a new project). You change it or approve it, and changes go back into the spec first.
- **PR with screenshots:** the approved prototype next to the final build, desktop and mobile.

## The flow

The router sorts each request into one of three tracks and tells you which. You can override it.

| Track | Stages |
|---|---|
| Feature | spec → prototype (UI only) → plan → build → verify → PR |
| Bug fix | debug → failing test → fix → verify → PR |
| Small change | edit → verify → PR |

It stops for your approval at three points: **the spec**, **the prototype**, and **the screenshot list** before the PR. It never merges.

Each feature gets a folder, `docs/delivery/YYYY-MM-DD-<feature>/`, with `spec.md`, `plan.md`, `screenshots/` and a `status.md`, so any session can resume it.

## Install

Pick one:

```bash
# Claude Code, Cursor and Antigravity, via the skills CLI
npx skills add dabosin/sobaki-factory
```

```text
# Claude Code plugin
/plugin marketplace add dabosin/sobaki-factory
/plugin install sobaki-factory@sobaki-factory
```

```bash
# Antigravity plugin (not tested yet)
agy plugin install https://github.com/dabosin/sobaki-factory
```

Then, in a repo: `/sobaki-factory` or "use sobaki-factory". It never starts on its own.

Each feature gets its own branch, either in your current folder or in a separate worktree folder. To skip that question, add one line to your project's AGENTS.md: `sobaki-factory workspace: branch` (or `worktree`).

### Works best with

- [`grilling`](https://github.com/mattpocock/skills) and [`domain-modeling`](https://github.com/mattpocock/skills) (spec stage):
  `npx skills add mattpocock/skills -s grilling -s domain-modeling`
- [`impeccable`](https://github.com/pbakaus/impeccable) (prototype stage): `npx skills add pbakaus/impeccable`
- `gh` (GitHub CLI) and Playwright (screenshots)

If one is missing, the flow says so and uses a simpler fallback.

## Status

In place: the router, the feature, bug fix and small change tracks, both build modes (subagent-driven and inline).
Not yet: cross-model review (a stub), automated tests for the skill itself.

**Changing next:** more configurable: choose which skills run at each stage, from spec to PR.

## Credits

The plan, build, TDD, debugging, review and verification stages are adapted from [obra/superpowers](https://github.com/obra/superpowers) (MIT, notice kept in `skills/sobaki-factory/stages/LICENSE-superpowers`). Not affiliated with superpowers.

MIT © Maks Dabosin
