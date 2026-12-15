---
name: sobaki-factory
description: "Delivery flow for code changes: spec, UI prototype, plan, build, verify, PR with screenshots. Run only when the user names sobaki-factory."
---

# sobaki-factory

A delivery flow for code changes: spec → UI prototype → plan → build → verify → PR with screenshots. This file is the router. It decides the order; each stage lives in `stages/<name>/STAGE.md` next to this file. Read a stage file by path when the flow reaches it, follow it, then come back here.

Run this flow only when the user asks for it (`/sobaki-factory`, "use sobaki-factory"). Do not start it on your own.

**Announce at start:** "Using sobaki-factory." Then say which track you picked and why, in one line.

## Rules for the whole flow

- **The order lives here.** A stage never picks the next stage. When a stage file says "return to the router", come back to this file and look up the next step.
- **Gates are hard stops.** At a gate, show what needs approval and wait for the user's clear yes. Silence or "looks fine so far" mid-discussion is not approval.
- **Changes go spec-first.** Anything the user changes after the spec gate (at the prototype gate, during the plan, during the build) goes into `spec.md` first, then into the prototype, plan or code.
- **Never merge.** The flow ends with an open PR. Never merge it, enable auto-merge or push to the main branch.
- **Keep `status.md` current.** Update it at every stage change, gate decision and choice. A new session must be able to resume from it alone.
- **User instructions win.** The project's AGENTS.md / CLAUDE.md and the user's direct requests override any stage file.
- **"Invoke a skill" works in every tool.** Where the tool has a skill-loading tool (Claude Code, Cursor), use it. Where it doesn't, read that skill's `SKILL.md` by path and follow it. **In Antigravity**, read `references/antigravity-tools.md` once at the start: it maps skills, subagents and todos to Antigravity's tools.

## Start

1. **Check the helper skills once per session.** The flow works best with `grilling` and `domain-modeling` (spec stage) and `impeccable` (prototype stage), plus the `gh` CLI and Playwright (finish stage). If any is missing, tell the user in one line which, what the flow uses instead, and how to install it (see the repo README). Don't stop for it.
2. **Look for open features.** List `docs/delivery/*/status.md` in the repo. A feature is open when its stage is anything but `pr-open` or `abandoned`. If there are open features, ask: resume one of them (name each with its stage), or start a new one? To resume, read its `status.md`, then `spec.md` and `plan.md` if they exist, and continue at the recorded stage.
3. **Pick the track** for a new request and say it in one line. The user can override it.

| Track | Use when | Stages |
|---|---|---|
| **Feature** | New behavior, new screens, anything that needs decisions | setup → spec → prototype (only if UI changes) → plan → build mode → build → verify → cross-model review (off) → finish |
| **Bug fix** | Existing behavior is wrong | setup → debug → build (inline) → verify → finish |
| **Small change** | One obvious edit: copy, config, a style tweak, a rename | setup → edit → verify → finish |

If a bug fix or small change turns out to need decisions or new UI, stop and offer to switch to the feature track.

## Setup (all tracks)

1. Choose the workspace, branch or worktree: read `stages/using-git-worktrees/STAGE.md` and follow it. It uses the project's default (`sobaki-factory workspace: branch | worktree` in AGENTS.md) or asks. Either way the feature gets its own branch; never work on the main branch. Everything after this (spec, prototype, plan, code, screenshots) is committed on the feature branch, so the PR carries it.
2. Inside that workspace, make the feature folder `docs/delivery/YYYY-MM-DD-<short-feature-name>/` (today's date, kebab-case name).
3. Copy `templates/status.md` into it and fill in the track, request, and the workspace from step 1 (branch or worktree, its path, and the dev-server port in a worktree). Later stages read the path and port from there.

## Feature track

### 1. Spec — gate

1. Invoke the `grilling` skill and the `domain-modeling` skill together (that pair is what `grill-with-docs` does). Grill the user about the request until the design tree is empty. `domain-modeling` keeps `GLOSSARY.md` and ADRs in `docs/adr/` up to date as terms and hard decisions settle.
   - **If `grilling` is not installed:** interview the user yourself. Ask in rounds; each round holds every question you can ask now without guessing earlier answers, each with your recommended answer. Go on until nothing is left silently assumed.
   - **If `domain-modeling` is not installed:** skip the glossary and ADRs; record decisions in the spec's Decisions section.
2. Write `spec.md` in the feature folder from `templates/spec.md`.
3. Self-review the spec: no placeholders or TBDs; no sections that contradict each other; every requirement testable and readable only one way; scope small enough for one plan (if not, propose splitting into separate features, each with its own folder).
4. Commit the spec. **Gate:** ask the user to review `spec.md`. Apply changes and repeat until they approve. Record the approval in `status.md`.

### 2. Prototype — gate (skip when the feature changes no UI)

Read `stages/prototype/STAGE.md` and follow it. It ends with approved prototype screenshots in `screenshots/prototype/` and, if anything changed, an updated `spec.md`. Record the approval in `status.md`. If the feature changes no UI, record "prototype: skipped (no UI)" and go on.

### 3. Plan

Read `stages/writing-plans/STAGE.md` and write `plan.md` in the feature folder. No approval gate on the plan's content: show the user where it is and a 3–5 line summary, then go on.

### 4. Build mode — ask

Ask the user how to build, and record the answer in `status.md`:

> How should I build this plan?
> 1. **Subagent-driven:** a fresh subagent for each task, a review after each task, a final review of the whole branch. Runs without stopping between tasks.
> 2. **Inline:** I run the tasks in this session in batches, with checkpoints where you can review.

Present both options the same way, with no "recommended" label. If the tool has no subagents, say so and use inline.

### 5. Build

- Subagent-driven: read and follow `stages/subagent-driven-development/STAGE.md`.
- Inline: read and follow `stages/executing-plans/STAGE.md`.

Both use `stages/test-driven-development/STAGE.md` for each task. When anything fails in a way you don't understand, use `stages/systematic-debugging/STAGE.md`. When a reviewer's findings come in, use `stages/receiving-code-review/STAGE.md`. For two or more independent failures, `stages/dispatching-parallel-agents/STAGE.md`.

### 6. Verify

Read `stages/verification-before-completion/STAGE.md` and follow it, and also check:
- The full test suite, linter and type checker pass (run them; quote the result).
- Every numbered requirement in `spec.md` is covered by the build. List any that are not.
- Nothing in the app imports from the prototype folder, and no prototype mock data is used outside it (search the code for the prototype folder's path and its mock-data names).

Record the result in `status.md`.

### 7. Cross-model review (off)

Only if `status.md` says `cross-model review: on`: read `stages/cross-model-review/STAGE.md`. Otherwise skip without mentioning it.

### 8. Finish — gate on the screenshot list

Read `stages/finish/STAGE.md` and follow it: remove the prototype, take screenshots, open the PR. It never merges.

## Bug fix track

1. Setup (above).
2. Debug: read `stages/systematic-debugging/STAGE.md`. Find the root cause before any fix. Write the cause and the planned fix in `status.md`.
3. Build inline with `stages/test-driven-development/STAGE.md`: a failing test that reproduces the bug first, then the fix.
4. Verify (feature track step 6, without the spec and prototype checks).
5. Finish (`stages/finish/STAGE.md`). Screenshots only if the fix changes something visible.

## Small change track

1. Setup (above).
2. Make the edit. Add or update a test when behavior changes.
3. Verify (feature track step 6, without the spec and prototype checks).
4. Finish (`stages/finish/STAGE.md`). Screenshots only if the change is visible.

## Files in each feature folder

| File | Written by | Kept after the PR |
|---|---|---|
| `status.md` | router, every stage change | yes |
| `spec.md` | spec stage | yes |
| `prototype/` | prototype stage (static HTML, only for projects with no app yet) | no, removed in finish |
| `plan.md` | plan stage | yes |
| `screenshots/prototype/`, `screenshots/final/` | prototype and finish stages | yes |

An in-app prototype lives in the app's own `prototypes/<feature>/` folder (see the prototype stage) and is also removed in finish.
