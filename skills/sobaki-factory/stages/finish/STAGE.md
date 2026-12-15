---
name: finish
description: sobaki-factory stage - remove prototype, screenshots, open PR
---

> **sobaki-factory stage.** The sobaki-factory router runs this file; it is not a standalone skill. When this stage is done, return to the router (`SKILL.md`).

# Finish

Remove the prototype, capture what changed, and open a PR. Never merge, never enable auto-merge, never push to the main branch.

**Fallbacks:** without Playwright, ask the user to take the agreed screenshots and save them under the names below. Without the `gh` CLI, push the branch, write the PR body to `docs/delivery/<feature>/pr.md`, and give the user the link to open the PR by hand.

## 1. Remove the prototype (feature track with a prototype)

1. Delete the prototype: the app's `prototypes/<feature>/` folder and every route registration or other file `status.md` lists as touched by it; or, for static HTML, `docs/delivery/<feature>/prototype/`.
2. Keep `docs/delivery/<feature>/screenshots/prototype/`.
3. Search the code for the prototype folder's path and its mock-data names. Nothing may remain.
4. Run the test suite, linter, type checker and build again; quote the result. Commit: "Remove <feature> prototype".

## 2. Gate: agree the screenshot list (skip when nothing visible changed)

Propose a list and wait for the user to confirm or edit it:
- every screen and state the change affects, from `spec.md` and the diff;
- each at desktop (1440×900) and mobile (390×844) width;
- for the feature track, each final screenshot next to its approved prototype screenshot.

## 3. Take the screenshots

1. Run the app from the feature branch with realistic data (the project's seed or test data; never production data). Run it in the workspace path and on the dev-server URL recorded in `status.md`; in a worktree that is often not the default port.
2. Capture each agreed item with the Playwright CLI into `docs/delivery/<feature>/screenshots/final/`, using the same names as the prototype screenshots:
   ```bash
   npx playwright screenshot --viewport-size=1440,900 --full-page "<url>" docs/delivery/<feature>/screenshots/final/<screen>-<state>-desktop.png
   ```
   For pages behind a login, reuse the project's Playwright auth setup (`--load-storage=<state-file>`).
3. Look at every screenshot before using it. If one shows a bug, a broken layout, or a difference from the approved prototype that the spec does not explain, stop: tell the user and fix it (back to build) before the PR.
4. Commit the screenshots and push the branch.

## 4. Open the PR

1. Get the commit SHA that contains the screenshots (`git rev-parse HEAD` after the commit). Link images by SHA, so they keep working after the branch is deleted: `https://github.com/<owner>/<repo>/blob/<sha>/docs/delivery/<feature>/screenshots/final/<file>.png?raw=true`. This renders for everyone who can see the repo, private repos included.
2. Write the PR body:
   - **What and why:** 2–4 lines from `spec.md`.
   - **Screenshots:** a table per screen, columns "Approved prototype" and "Final" (feature track), or "Before" and "After" when there is no prototype and a before state matters.
   - **How it was checked:** the test, lint, type and build results, quoted briefly, and the spec requirements covered.
   - **Links:** `spec.md`, `plan.md`, ADRs added.
   - The attribution line the environment asks for, if any.
3. `gh pr create` with that body. Never pass flags that merge or enable auto-merge.
4. In `status.md`: set stage to `pr-open`, record the PR URL and date, then commit (`"Update <feature> status: PR open"`) and push so the branch is clean and the PR reflects `pr-open`.
5. Tell the user the PR link and anything left open. The flow ends here.
