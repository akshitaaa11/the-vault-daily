# The Vault: Product Requirements Document

**Status:** Build spec for Reddit's Game of the Day Hackathon
**Deadline:** Tue Dec 8, 2026, 6:00 pm PT (Wed Dec 9, 7:30 am IST). Judging runs Dec 9 to Dec 16, 2026.
**Platform:** Devvit Web interactive posts (React template, Devvit 0.15.x)

---

## 1. One-line pitch

A daily heist logic puzzle. Place your crew on a bank blueprint so every rule holds, hit EXECUTE, and watch your plan play out as either a clean getaway or a comic alarm that shows exactly what went wrong.

## 2. Why this can win (mapped to the official criteria)

The hackathon judges in two stages. **Stage One** is pass/fail: the idea fits the theme and the project uses the required SDKs. **Stage Two** weights four criteria equally. Every feature below exists to score on at least one of them.

| Criterion (from the official brief) | How The Vault scores |
|---|---|
| **Delightful UX**: exciting layouts and themes; easy and fun to discover what the app offers | Blueprint-noir art style; drag-and-drop crew; the **EXECUTE playback** as the signature moment; failure animations that explain themselves |
| **Polish**: close to publishable; compliant with Devvit Rules; judges understand everything from the example posts | Inline splash plus expanded game; fits the viewport on mobile and desktop with no scrolling; interactive tutorial; Devvit Rules checklist (§11) followed |
| **Reddit-y**: community-minded; its own identity; brings something fresh | Same vault for everyone; pinned Crew Debrief thread with share-as-user replies; opt-in rank and streak flair; community alarm histogram; player-built vaults posted to the sub |
| **Daily Content**: recurring content, challenges, intrigue | Auto-posted daily vault from a generator that guarantees a unique solution; difficulty ramps Monday to Sunday; the weekend crew member; a community vault queue |

### Hackathon "stand out" checklist (from the brief)

| Brief says | Our implementation |
|---|---|
| Intuitive onboarding: meaningful play fast, contextual hints, no wall of text | First visit opens a **3-step interactive mini-vault** (4×4 board, 2 crew). Rules appear as tappable chips on crew cards. A one-line hint bar reacts to what the player does. |
| Visual craft: clear identity, accessible contrast, legible text, uncluttered controls, responsive feedback | Custom palette and pixel sprites, WCAG AA contrast, 44 px tap targets, haptic-style micro-animations on placement, no stock UI |
| Calibrated daily content: fresh, bite-sized, fair, solvable, calibrated difficulty | Generator plus solver prove **exactly one solution** and **solvable by deduction** (no guessing). Weekday difficulty bands (§7.6). Target 3 to 6 minutes. |
| Focused gameplay: start screen shows name, description, date, attribution, stats; no clutter during play | Start screen has exactly those fields. During play: board, crew dock, clues, EXECUTE, and nothing else. |
| Clear end state and re-engagement: one result card with stats, streak, comment or subscribe | Single result card: rank, alarm trail, time, streak, histogram, one primary CTA (share to debrief), secondary actions (replay, build a vault, join the sub) |

### "What we're NOT looking for" (from the brief), and how we avoid each

| Anti-pattern | Mitigation |
|---|---|
| AI slop | Hand-tuned palette and type, original pixel sprites, copy written in character, everything fits the viewport, no default Tailwind look, no emoji as UI icons |
| On-the-nose Reddit theming | Nothing about karma, Snoo or subreddits. The Reddit-ness is in how the community plays together. |
| Common ideas (clones, trivia, platformers) | Original rule set (sight lines + role rules + spread-out + relational clues) and the plan-playback payoff. **Never** describe it as "Murdoku as a heist" in any copy or submission. |
| Games not on Reddit | Runs only on Devvit Web; deployed to the test subreddit on day 1 |

## 3. Goals and non-goals

**Goals**
1. Every day, a new, fair, uniquely solvable vault is posted automatically and works for judges at any time from Dec 9 to Dec 16.
2. A new player understands and enjoys the game within 30 seconds of tapping the post, with no external instructions.
3. The EXECUTE playback is memorable enough to be the thing judges talk about.
4. Community features (debrief, stats, flair, streaks, community vaults) make it feel native to a subreddit.
5. Zero crashes or blank screens; graceful fallbacks for every server error.

**Non-goals (for the hackathon)**
- Monetization or payments
- Realtime multiplayer
- Push notifications (a beta program that requires an application)
- Publishing the app (the rules ask entrants not to publish)
- Free-text user input of any kind

## 4. Users

| Persona | Need | Design response |
|---|---|---|
| **Hackathon judge** (Reddit staff) | Understand the game from the demo post in under a minute; see daily content, polish and community features | Self-explanatory splash, tutorial, a pre-seeded archive of earlier vaults, populated stats from playtesting, an under-1-minute demo video |
| **Daily puzzler** | A satisfying 3 to 6 minute puzzle; streaks; bragging | Weekday ramp, streaks, ranks, share text |
| **Lurker or logged-out visitor** | Try without commitment | Fully playable logged out; login prompt only on the result card, with a clear reason |
| **Creator** | Make something others play | Vault Builder with auto-generated clues and guaranteed uniqueness |
| **Moderator** | Zero maintenance | Automatic daily posts, idempotent menu actions, deletion cleanup |

## 5. Core loop

```
Feed (inline splash) → tap "Plan the Heist" → expanded game
  → (first time) 3-step tutorial
  → Plan: place crew, read clues, mark tiles
  → EXECUTE → server validates → playback
       ├─ fail → alarm vignette + broken rule named → back to Plan (alarms +1)
       └─ success → getaway animation → Result card
  → Result card: rank · alarm trail · time · streak · histogram · leaderboard
       → [Share to Crew Debrief] (comment as user, optional)
       → [Watch replay] [Build a vault] [Join r/<sub>] [Show my rank as flair]
Tomorrow: new post, streak at risk, so the player comes back.
```

## 6. Content and characters (all original)

### Crew

| Name | Role | Color token | Personal rule | Days |
|---|---|---|---|---|
| BYTE | Hacker | `--crew-byte` teal `#2EC4B6` | Must stand orthogonally adjacent to a **Server** tile | All |
| TANK | Muscle | `--crew-tank` amber `#FF9F1C` | Must stand orthogonally adjacent to the **Vault Door** | All |
| WHEELS | Driver | `--crew-wheels` magenta `#E84393` | Must stand **on a Getaway tile** (edge tiles marked by the van) | All |
| MOLE | Inside Man | `--crew-mole` lime `#A3E635` | Must stand in a **room that contains at least one guard** | Tue to Sun |
| HAWK | Lookout | `--crew-hawk` violet `#9B5DE5` | Must have a **clear straight line** (same row or column, nothing blocking) to the Vault Door, and is **not** orthogonally adjacent to it | Sat, Sun |

Every crew member also has a distinct pixel silhouette and an accessory (laptop, crowbar, keys, fake badge, binoculars), so color is never the only cue.

### Guards

Guards are named per vault from a list (Gus, Dolores, Pete, Marlene, Ray, Bev...). Each guard faces N, E, S or W, and the flashlight beam covers every tile straight ahead until a wall or obstacle. Crew members do **not** block beams.

### Tile types

`floor`, `wall`, `crate` (obstacle that blocks sight), `server`, `vaultDoor`, `getaway` (edge floor tile; the van is drawn outside the edge), `laser` (floor that no one may stand on; does not block sight), `guard` (occupied, not standable).

### Rooms

Floor tiles belong to named rooms: Lobby, Office, Server Room, Vault Hall, Loading Bay, Break Room, Corridor. Rooms are drawn as tinted regions with a label stamp.

## 7. Game rules (the engine's source of truth)

### 7.1 House rules (every vault)

- **H1 Floor only:** crew can stand only on `floor`, `getaway` or other standable tiles; never on walls, crates, servers, the vault door, guards or lasers.
- **H2 One per tile.**
- **H3 Out of sight:** no crew member on a tile inside any guard's beam.
- **H4 No lasers.**
- **H5 Spread out:** no two crew members orthogonally adjacent.

### 7.2 Role rules: see §6

### 7.3 Clue kinds (generated per vault)

| Kind | Arity | Text template (in-voice) |
|---|---|---|
| `IN_ROOM` | 1 | "{A} is waiting in the {Room}." |
| `NOT_IN_ROOM` | 1 | "{A} won't set foot in the {Room}." |
| `ON_EDGE` | 1 | "{A} stays against an outer wall." |
| `NOT_ON_EDGE` | 1 | "{A} keeps away from the outer walls." |
| `NEXT_TO_GUARD` | 1 | "{A} is right beside a guard (but out of the beam)." |
| `SAME_ROOM` | 2 | "{A} and {B} share a room." |
| `DIFFERENT_ROOM` | 2 | "{A} and {B} are in different rooms." |
| `SAME_ROW` | 2 | "{A} and {B} stand in the same row." |
| `SAME_COL` | 2 | "{A} and {B} stand in the same column." |
| `NORTH_OF` | 2 | "{A} is somewhere north of {B}." (strictly smaller row) |
| `WEST_OF` | 2 | "{A} is somewhere west of {B}." (strictly smaller column) |
| `DISTANCE` | 2 | "{A} is exactly {k} steps from {B}." (Manhattan distance) |

### 7.4 Solving

A placement is **correct** if and only if it satisfies all house rules, all role rules and all clues. The generator guarantees exactly one correct placement, so "correct" means "the solution". The server never compares with a stored answer string; it re-checks the rules. That also gives specific failure reasons.

### 7.5 Failure order for EXECUTE (the first failing check becomes the animation)

1. H1 or H2 (impossible tile): "WHEELS tried to stand inside a wall."
2. H4 laser: "TANK walked into a laser grid."
3. H3 sight: "Guard Dolores spotted BYTE." (the most common one and the funniest animation)
4. H5 spread out: "BYTE and MOLE were huddled together. Suspicious."
5. Role rules in crew order
6. Clues in listed order: "Clue 3 broken: WHEELS was supposed to be north of TANK."

The response names the rule and the crew involved, never the correct tile.

### 7.6 Difficulty calibration

The engine has two solvers:
- **Counting solver** (backtracking): proves uniqueness (counts solutions up to 2).
- **Deduction solver** (constraint propagation): models how a human solves. Level 0 means pure elimination solves it. Level 1 means a one-step "what if" (assume a placement, propagate, find a contradiction) is needed. Level 2 or higher is rejected as unfair.

| Day | Size | Crew | Lasers | Deduction level | Clues | Max binary clues |
|---|---|---|---|---|---|---|
| Mon | 6×6 | 3 | 0 | 0 | 2 to 4 | 1 |
| Tue | 6×6 | 4 | 0 | 0 | 3 to 5 | 2 |
| Wed | 7×7 | 4 | 0 to 1 | 0 | 3 to 5 | 3 |
| Thu | 7×7 | 4 | 1 to 3 | 0 | 4 to 6 | 3 |
| Fri | 7×7 | 4 | 1 to 3 | 0 or 1 | 4 to 6 | 4 |
| Sat | 8×8 | 5 | 1 to 3 | 1 | 4 to 7 | 4 |
| Sun | 8×8 | 5 | 2 to 4 | 1 | 5 to 7 | 5 |

The star rating shown is 1 (Mon) to 5 (Sun). After launch, adjust bands using median solve times from stats. Target medians: Mon about 2 min, Sun about 6 min.

## 8. Scoring, ranks, streaks

- **Alarms:** failed EXECUTEs. **Tips** used count as alarms for ranking.
- **Time:** server-measured from the first `/api/start` to the successful `/api/execute`, in whole seconds.
- **Daily rank:** 0 → **Mastermind**; 1 → **Professional**; 2 to 3 → **Rookie**; 4 or more → **Close Call**.
- **Alarm trail:** e.g. `🚨🚨🟢` (each fail, then success). Used in the share text.
- **Leaderboard (per vault):** sorted by alarms, then time. Top 10 plus "your rank".
- **Streak:** increments when a player solves the vault **on its UTC day** (the post's `dayKey` equals today's UTC `dayKey`). It resets when a day is missed. Solving old vaults never changes the streak.
- **Career rank (flair title)** by total clean jobs (0 alarms, 0 tips): 0 Rookie · 3 Locksmith · 10 Safecracker · 25 Ghost · 50 Legend.
- **Flair text** (opt-in): `🗝 Safecracker · 🔥 7`.

## 9. Community features

1. **Crew Debrief sticky comment:** when a daily post is created, the app comments "🗝 **Crew Debrief** for Vault #N. Share your alarm trail below. No spoilers in top-level comments, please." and distinguishes it with `makeSticky = true`.
2. **Share result:** a button on the result card opens a confirm sheet showing the exact comment text and "This will post as **u/username** as a reply to the Crew Debrief." On confirm: `reddit.submitComment({ id: stickyCommentId, text, runAs: 'USER' })`. This follows the Devvit Rules: score sharing goes as the user, as a reply to a sticky, from an explicit action, never required. Fixed text only, no free text.
3. **Opt-in flair:** a toggle on the result card. On enable, set user flair text in this subreddit. Update it after each solve while opted in. On disable, remove the flair.
4. **Subscribe prompt:** a small "Join r/<sub> for tomorrow's vault" button (hidden if the player is already subscribed, when that can be known; otherwise always shown but secondary). It uses `reddit.subscribeToCurrentSubreddit()` and is explicit and separate.
5. **Community stats:** attempts, clean %, alarm histogram (0, 1, 2, 3, 4+), median time.
6. **Vault Builder (P1):** described in §10.
7. **Share sheet (P2):** `showShareSheet` with "I cracked Vault #N with 0 alarms. Can you?"

## 10. Vault Builder (P1, with a cut line in IMPLEMENTATION.md)

- Entry: the "Build a vault" button on the result card (only after solving that day's vault, which also teaches the rules).
- Step 1 **Blueprint:** pick one of 6 hand-made room layouts (walls and rooms fixed) at 7×7.
- Step 2 **Furnish:** tap to place the server (1), vault door (1), getaway tiles (1 to 2 on an edge), guards (1 to 3, tap again to rotate), lasers (0 to 3), crates (0 to 4).
- Step 3 **Hide the crew:** place 4 crew members legally. House and role rules are checked live here, because the creator knows the answer.
- Step 4 **Seal it:** the engine auto-selects a minimal clue set that makes the plan the unique solution at an acceptable deduction level. If impossible, it explains what to change.
- Step 5 **Name it:** adjective + noun from fixed lists ("The Velvet Ledger", "The Quiet Furnace"). No free text.
- Publish: the server re-validates everything with the same engine, creates a post titled `Community Vault: The Velvet Ledger`, `runAs: 'USER'` with `userGeneratedContent.text` describing the vault, and stores it. Rate limit: 1 per user per day. Before approval, posts come from the app account (documented platform behavior).
- Creator reputation: "Crews caught: 37 · Clean cracks: 12" shown on the vault's start screen.

## 11. Platform and policy requirements (from Devvit docs and Devvit Rules)

**Inline (feed) view, required for approval or featuring**
- Loads in under 1 s; Lighthouse mobile score above 80
- **Tap and click only.** No scroll traps: no `preventDefault` on wheel or touchmove; no `touch-action: none` or `overscroll-behavior: none` on html, body, root or full-surface elements; no internal scrolling; content fits the inline viewport.
- No auto-launch into expanded mode; expanded mode opens only from an explicit click via `requestExpandedMode(event, 'game')`.
- Sound only after interaction, a mute button, and mute on `visibilitychange`.

**Expanded view**
- Fits the viewport on mobile and desktop with no page scroll during play. Sheets may scroll internally.

**Rules**
- No Reddit trademarks or Snoo; no third-party IP; original name and art.
- User actions only from explicit, labeled buttons; never gate progress on them; keep each action separate.
- Score-sharing comments go as the user, as replies to a sticky comment.
- No free-text user content. Builder names come from predefined dictionaries.
- Honor deletions: `onPostDelete` removes that post's data; user data expires (30 to 35 days).
- No external links out of Reddit. No HTTP fetch.
- README in the app root for non-developers (overview under 1000 words, plus setup and usage).

**Technical limits:** serverless request time 30 s; payload 4 MB; response 10 MB; no websockets or streaming; client cannot fetch external URLs (CSP), so fonts and images must be bundled; `localStorage` is cleared on every app version, so persistent data lives in Redis; postData is 2 KB or less; server bundle must be CommonJS.

## 12. Hackathon submission requirements (official rules)

- [ ] App listing link: `developers.reddit.com/apps/<app-name>` (uploaded, **not published**)
- [ ] Demo post link: a **public** subreddit (fewer than 200 members recommended) with a public post running the game
- [ ] `README.md` in the app root describing the game and how to play
- [ ] Text description of features (Devpost form)
- [ ] Demo video **under 1 minute**, public on YouTube or Vimeo (optional, but judges may judge from it)
- [ ] Optional: public repo link; developer feedback survey (Feedback Award)
- [ ] Stays free and working for judges through **Dec 16, 6 pm PT**. Do not upload risky versions during judging.
- [ ] English everywhere

## 13. Success metrics (playtest)

- Tutorial completion over 90% of first-time players
- Median solve time within the weekday band
- No generator failures over 365 simulated days (test)
- Zero console errors; Lighthouse inline score above 80
- At least 20 real playtest attempts before submission, so stats are not empty for judges

## 14. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Generator too slow inside a 30 s request | Budget of 1.5 s per vault, tested over 365 seeds; generate inside the scheduler job; fall back to a cached pre-generated vault |
| Puzzles not fun or too easy | Deduction level and clue-count bands; playtest Mon and Sun puzzles on day 2 |
| Scheduler did not fire | Menu "post today's vault" plus an idempotent check in `/api/init` (if today's post is missing, show the latest vault) |
| User actions behave differently before approval | Documented: before approval, comments come from the app account except for the app owner. Code is still written for `runAs: 'USER'`. |
| Flair permission errors | Wrap in try/catch, show a toast, and keep the game working |
| Scope creep | Builder is P1 behind a hard cut line; sound and share sheet are P2 |
