# CLAUDE.md: instructions for Claude Code

You are building **The Vault**, a daily heist logic puzzle for Reddit, on **Devvit Web** (React template, Devvit 0.15.x) for Reddit's Game of the Day Hackathon. The submission deadline is **Dec 8, 2026, 6:00 pm PT**. The game must keep working for judges until **Dec 16, 2026, 6:00 pm PT**.

## Read first, in this order

1. `PRD.md` is **what** to build (rules, content, scoring, community features, policy requirements). It is the source of truth for game rules.
2. `IMPLEMENTATION.md` is **how and in what order**. Work phase by phase. Do not start a phase until the previous phase's acceptance checks pass.
3. `AGENTS.md` (ships with the template) holds Reddit's own agent rules for this stack. Follow it, with one correction: the template's server uses **Hono routes in `src/server/routes/*.ts`**, not tRPC. Do not add tRPC.

When you finish a task, tick it in `IMPLEMENTATION.md` (`- [ ]` to `- [x]`) and add a one-line note under that phase's **Progress log**.

## Look things up, don't guess

Add the Devvit MCP server once:

```sh
claude mcp add devvit -- npx -y @devvit/mcp
```

Use `devvit_search` before using **any** Devvit API you haven't already used in this repo, and whenever a call fails. Docs index: https://developers.reddit.com/docs/llms.txt. Never invent API names or options. If the docs and this file disagree, the docs win; note the discrepancy in the progress log.

## Hard rules (never break)

1. **Never run `npm run launch`, `devvit publish`, or `devvit publish --public`.** The hackathon asks entrants not to publish. `npm run deploy` (upload) and `npm run dev` (playtest) are allowed.
2. **Devvit Web only.** Never import `@devvit/public-api` or use "blocks". Ignore any code you find that does.
3. **Server routes:** client-callable endpoints start with `/api/`. Scheduler, trigger, menu and form endpoints start with `/internal/`. Every `/internal/` endpoint must be mapped in `devvit.json`, and every mapping must have a handler.
4. **The solution never leaves the server.** `/api/init` sends the public puzzle (no `solution` field). Validation happens server-side in `/api/execute`. Responses name the broken rule, never a correct tile.
5. **No free-text user input anywhere.** Vault names come from word lists. Share text is fixed and generated.
6. **User actions** (comment, post, or subscribe as the user) only run from an explicit button press after a confirm sheet that shows exactly what will happen. Never automatic, never required for progress, never bundled with a gameplay action.
7. **Inline view (`splash.html`):** tap and click only. No `preventDefault` on wheel or touch. No `touch-action: none` or `overscroll-behavior: none` on html, body or root. No internal scroll. Content must fit. Expanded mode opens only via `requestExpandedMode(event.nativeEvent, 'game')` inside a click handler. Keep `splash.tsx` tiny: no board rendering library, no heavy imports.
8. **No external network from the client.** CSP blocks it. Bundle fonts with `@fontsource/*` packages and draw sprites in code. No CDN links, no Google Fonts URLs, no `<img src="https://...">`.
9. **No Reddit IP** (no Snoo, no "Reddit" in the game name or art) and **no third-party IP** (no Money Heist or Among Us references, no copied sprites).
10. **Don't use `localStorage` for anything that must persist.** It is wiped on every app version. Use Redis. `localStorage` is OK for logged-out convenience only, wrapped in try/catch.
11. **Don't use `window.alert`, `confirm` or `prompt`**, `window.location`, file downloads or geolocation. Use `showToast`, in-app sheets, `navigateTo`, and the clipboard.
12. **Don't add runtime dependencies** beyond those listed in `IMPLEMENTATION.md` Phase 0 without writing the reason in the progress log. Never add native or `fs`-dependent packages to the server.

## Commands

| Task | Command |
|---|---|
| Install | `npm install` |
| Playtest (live on Reddit test sub) | `npm run dev`. The user must have run `npm run login` first (interactive browser login; ask the user to do it). |
| Build | `npm run build` |
| Engine unit tests | `npm run test:engine` (Vitest; added in Phase 0) |
| Type-check | `npm run test:types` (the template has no `type-check` script despite what AGENTS.md says) |
| Lint | `npm run lint` |
| Upload new private version | `npm run deploy` (runs types, lint, then `devvit upload`) |

**After every change**, run `npm run test:types && npm run lint && npm run test:engine`. Fix every error before moving on. Don't disable lint rules or add `// @ts-ignore` or `as` casts to silence errors. The template's style is "never cast TypeScript types"; use type guards instead.

You cannot see Reddit yourself. When a task needs visual or on-Reddit verification, tell the user exactly what to open and what to check, and ask for a screenshot or the playtest logs. Client logs stream into the playtest terminal when the page is opened with `?playtest=<app-name>`.

## TypeScript settings that will bite you

- `exactOptionalPropertyTypes: true` (client and shared): don't assign `undefined` to optional props. Omit the key instead, or type it `prop?: T | undefined`.
- `noUncheckedIndexedAccess: true`: `arr[i]` is `T | undefined`. Use helpers like `at(grid, r, c)` that throw or return a sentinel.
- `noUnusedLocals` and `noUnusedParameters`: prefix intentionally unused parameters with `_`.
- Shared code is compiled with `lib: ["WebWorker", "ES2023"]`: no DOM types and no Node types in `src/shared`.
- Server bundle must be **CommonJS** (`dist/server/index.cjs`); the template's Vite plugin handles this. Don't change the server build target.

## Code style

- TypeScript everywhere. Prefer `type` aliases over `interface`. **Named exports only.**
- `src/shared/engine/**` is **pure**: no Devvit imports, no React, no randomness except the seeded RNG passed in, and deterministic for a given seed. It is used by both server and client.
- Server: thin route handlers in `src/server/routes/`, logic in `src/server/core/`. All Redis keys come from `src/server/core/keys.ts`, never inline strings.
- Client: React function components, one component per file, game state in a single `useReducer` (`src/client/game/state.ts`). API calls only through `src/client/game/api.ts`.
- Request and response types for every `/api/*` endpoint live in `src/shared/api.ts` and are used on both sides.
- Every server handler: try/catch, `console.error` with the route name, and a typed error JSON `{ status: 'error', message }` with the right HTTP status. The client shows a friendly in-character error ("The blueprint got smudged. Try again.") and never a blank screen.
- Copy voice: short, dry, heist-movie humor. Never cutesy, never wordy. Clue text must be unambiguous first and flavorful second.

## Design system (short version; full tokens in IMPLEMENTATION.md Phase 3)

- Theme: **"blueprint noir"**. Day mode is a deep navy blueprint with chalk-white lines; the EXECUTE playback switches to a night palette.
- Fonts: `@fontsource/press-start-2p` (pixel display, **headings and numbers only**, at 12 px or larger) and `@fontsource/inter` (all body text and clues, 15 px or larger on mobile).
- Crew colors: BYTE `#2EC4B6`, TANK `#FF9F1C`, WHEELS `#E84393`, MOLE `#A3E635`, HAWK `#9B5DE5`. Each crew member also has a unique silhouette and letter badge, so color is never the only cue.
- Guard beams: warm yellow **with diagonal hatching** (colorblind-safe). Lasers: red **dashed** pattern.
- Tap targets 44×44 px or larger. Text contrast WCAG AA. Respect `prefers-reduced-motion` (playback becomes a 3-frame summary).
- No flashing faster than 3 Hz. The alarm uses a slow red pulse, not a strobe.

## Definition of done (any task)

- Types, lint and engine tests pass.
- No `console.error` in the normal flow; errors are handled with user-facing fallbacks.
- Works logged in and logged out (the server handles missing `context.userId`).
- Fits a 360×640 mobile viewport and a 1280×800 desktop expanded view without page scroll.
- The relevant PRD rule or requirement still holds. If you changed behavior, update the PRD in the same change.

## When unsure

Prefer the simpler implementation that keeps the game working for judges. Ask the user only for decisions that are theirs (app name, subreddit name, logging in, recording the video). Otherwise decide, write the decision in the progress log, and continue.
