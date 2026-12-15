---
name: prototype
description: sobaki-factory stage - UI prototype the user approves before the plan
---

> **sobaki-factory stage.** The sobaki-factory router runs this file; it is not a standalone skill. When this stage is done, return to the router (`SKILL.md`).

# Prototype

Show the user the UI before any real code is written, so wrong ideas, gaps in the spec and forgotten states come out while they are cheap to fix. The prototype is a throwaway reference: the build re-creates it properly with tests. It never grows into product code.

Use the `impeccable` skill (invoke it, or read its `SKILL.md` where the tool has no skill-loading tool) for all design work in this stage (setup, `shape`, `generate`/`live`, `critique`). If `impeccable` is not installed, say so and use `frontend-design` instead.

## 1. Load the design context

- Run impeccable's setup (`impeccable context`) as its SKILL.md says.
- In an existing app with no `DESIGN.md`: offer to run `impeccable document` first, so the prototype follows the app's current tokens, components and layout patterns (it scans the Tailwind config, CSS variables and the main components such as button, card, input, navigation and dialog). If the user declines, read the app's components and layout directly before designing.
- The existing design system is the authority. A feature inside an existing app extends it; it does not invent a new look, unless the spec says the feature is a redesign.

## 2. Decide where the prototype lives

**Existing app (has a running UI):** build it inside the app, so it uses the real components.

- Put all prototype code in one folder: `prototypes/<feature>/` in the app's source tree, next to where routes or pages live (for example `src/prototypes/<feature>/`). Mock data goes in that folder too (for example `prototypes/<feature>/mock-data.ts`).
- Register one route for it that exists only in development, using the framework's own mechanism. For example, in Next.js put the page under `app/__prototypes/<feature>/page.tsx` and return `notFound()` when `process.env.NODE_ENV === "production"`. Keep the registration to as few lines as possible and list every file you touched outside `prototypes/<feature>/` in `status.md`, so finish can remove all of it.
- The prototype may import the app's components, styles and types. App code must never import from the prototype.
- No real API calls, no database writes, no new dependencies. Everything comes from the mock data.

**No app yet (new project):** build static HTML in the feature folder: `docs/delivery/<feature>/prototype/index.html` (more pages if needed), with its mock data inside that folder.

## 3. Shape, then build

1. Run impeccable `shape` with `spec.md` as the brief: the screens, the user's main task on each, the content and data they show, and the states (empty, loading, error, success, long content, permissions). Confirm the shape with the user only where the spec leaves a real gap; otherwise go on.
2. Build the prototype for every screen and state in the spec. Use realistic mock data at typical and extreme sizes (long names, empty lists, many items).
3. Where there is a real design choice (layout, density, navigation pattern), offer variants with impeccable `generate` or `live` and let the user pick. Don't offer variants for choices the design system already settles.
4. Run impeccable `critique` on the result and fix what it finds before showing the user.

## 4. Gate: the user approves the prototype

1. Give the user the URL (dev route) or the file path (static HTML) and list the screens and states to look at.
2. Collect their changes. For each change, decide whether it changes the spec (a new requirement, a removed one, a changed rule). If it does, update `spec.md` first and tell the user what changed in it, then update the prototype.
3. Repeat until the user clearly approves.

## 5. Save the approved design

1. Take screenshots of every screen and key state at desktop (1440×900) and mobile (390×844) width into `docs/delivery/<feature>/screenshots/prototype/`, named `<screen>-<state>-<desktop|mobile>.png`. Open the prototype on the dev-server URL recorded in `status.md` (in a worktree, often not the default port). Use the Playwright CLI, for example:
   ```bash
   npx playwright screenshot --viewport-size=1440,900 --full-page "<url>" docs/delivery/<feature>/screenshots/prototype/<screen>-<state>-desktop.png
   ```
   For pages behind a login, reuse the project's Playwright auth setup (`--load-storage=<state-file>`); if there is none, ask the user how to sign in for the screenshots.
2. Commit the prototype, the screenshots and any spec changes.
3. In `status.md`: prototype approved (date), where the prototype lives, every file it touched outside its folder, and the screenshot folder.
4. Return to the router.
