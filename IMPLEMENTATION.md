# IMPLEMENTATION.md: The Vault, step-by-step build plan

This is the build order for Claude Code. Work **top to bottom**. Each phase ends with **acceptance checks**. Don't start the next phase until they pass. Tick tasks as you go and write one line per finished task in the phase's **Progress log**.

- Rules of the game, scoring and policy requirements: `PRD.md` (source of truth)
- Coding rules and commands: `CLAUDE.md`
- Platform facts below were checked against the official React template (Devvit **0.15.4**) and the Devvit docs source. Still confirm any Devvit API with the `devvit_search` MCP tool before first use.

## Timeline (IST; hard deadline Wed Dec 9, 07:30 IST = Tue Dec 8, 6:00 pm PT)

| Day | Phases | Must be true by end of day |
|---|---|---|
| Fri Dec 4 | 0, 1 | Template running on test sub; engine generates unique, fair vaults with tests passing |
| Sat Dec 5 | 2, 3 | Daily post auto-created; board renders; crew can be placed |
| Sun Dec 6 | 4, 5 | EXECUTE plus playback; result card, stats, streaks, share, flair |
| Mon Dec 7 | 6, 7 (P1), start 8 | Inline splash, start screen, tutorial; Builder if on schedule |
| Tue Dec 8 | 8, 9 | Polish and compliance audit; demo sub, posts, video; **submit by 22:00 IST** (8.5 h buffer) |

**Cut line:** if Phase 6 isn't done by Mon Dec 7, 18:00 IST, **skip Phase 7 entirely** and go to Phase 8. Polish beats features.

---

## Phase 0: Project setup

**User does (Claude Code cannot):**
- [ ] 0.1 Install Node **24.18 or newer** (`node -v`).
- [ ] 0.2 Go to https://developers.reddit.com/new, choose **React**, finish the wizard (Reddit account plus developer connection), and run the printed `npm create devvit@latest --template=react` command. App name suggestion: `the-vault-daily` (3 to 20 chars, `^[a-z][a-z0-9-]*$`; must not contain "reddit").
  - **If you're using this folder** (it already contains a raw clone of `reddit/devvit-template-react`): `package.json` and `devvit.json` still have the `<% name %>` placeholder. Either run the official create command in a fresh folder and copy these four .md files into it (recommended), or replace both placeholders with your app name and run `npm install`.
- [ ] 0.3 `npm run login` (browser login).
- [ ] 0.4 `npm run dev` once to confirm the counter template works. Note the printed playtest URL and test subreddit.
- [ ] 0.5 Copy `README.md`, `PRD.md`, `CLAUDE.md`, `IMPLEMENTATION.md` into the project root (replace the template README).
- [ ] 0.6 `claude mcp add devvit -- npx -y @devvit/mcp`

**Claude Code does:**
- [ ] 0.7 `git init` if needed; commit the clean template.
- [ ] 0.8 Install dependencies:
  ```sh
  npm i @fontsource/press-start-2p @fontsource/inter
  npm i -D vitest
  ```
- [ ] 0.9 Add scripts to `package.json`:
  ```json
  "test:engine": "vitest run src/shared",
  "test:engine:watch": "vitest src/shared"
  ```
  Keep all existing scripts. Never call `launch`.
- [ ] 0.10 Delete the counter demo: `src/client/hooks/useCounter.ts`, the counter UI, `/api/increment` and `/api/decrement`, `forms.ts` example and its `devvit.json` entries, `public/snoo.png` (Reddit IP; must not ship).
- [ ] 0.11 Create the folder skeleton:
  ```
  src/shared/engine/        (pure puzzle engine + tests in __tests__/)
  src/shared/api.ts          (all request/response types)
  src/shared/constants.ts    (crew, ranks, word lists, copy)
  src/shared/dates.ts        (UTC day keys, weekday, puzzle number)
  src/server/core/           (keys.ts, puzzles.ts, dailyPost.ts, runs.ts, stats.ts, users.ts, flair.ts, share.ts, vaults.ts, cleanup.ts)
  src/server/routes/         (api.ts, menu.ts, triggers.ts, scheduler.ts)
  src/client/game/           (App.tsx, state.ts, api.ts, screens/, components/, art/, playback/)
  src/client/splash/         (Splash.tsx and tiny components)
  assets/                    (icon.png 1024×1024 for marketingAssets)
  ```
- [ ] 0.12 Write the initial `devvit.json` (finalized in Phase 2):
  ```json
  {
    "$schema": "https://developers.reddit.com/schema/config-file.v1.json",
    "name": "the-vault-daily",
    "post": {
      "dir": "dist/client",
      "entrypoints": {
        "default": { "inline": true, "entry": "splash.html", "height": "tall" },
        "game": { "entry": "game.html" },
        "_direct_launch": { "entry": "game.html" }
      }
    },
    "server": { "dir": "dist/server", "entry": "index.cjs" },
    "permissions": {
      "redis": true,
      "reddit": {
        "enable": true,
        "asUser": ["SUBMIT_COMMENT", "SUBMIT_POST", "SUBSCRIBE_TO_SUBREDDIT"]
      }
    },
    "scripts": { "dev": "vite build --watch", "build": "vite build" }
  }
  ```
  Notes:
  - `_direct_launch` is the reserved entrypoint that opens the game in expanded mode from Reddit discovery surfaces (Daily Games, Featured). It needs CLI 0.14.6 or newer; the template is 0.15.4.
  - Keep `name` equal to the app name the user created in 0.2.
- [ ] 0.13 Generate `assets/icon.png` (1024×1024): a pixel vault door on navy blueprint. Write `tools/make-icon.mjs` using `pngjs` (dev dependency) that draws from a pixel map scaled ×32. Add `"marketingAssets": { "icon": "assets/icon.png" }` to `devvit.json`.

**Acceptance checks**
- `npm run test:types && npm run lint` pass; `npm run test:engine` runs (zero tests is OK).
- `npm run dev` still deploys to the test subreddit, and the post opens (blank placeholder screens are fine).

**Progress log**
-

---

## Phase 1: Puzzle engine (`src/shared/engine/`), the heart of the game

Pure TypeScript. No Devvit, no React, no `Math.random`. Everything is deterministic from a seed. **Write tests alongside each file.**

### 1.1 `types.ts`

```ts
export type Dir = 'N' | 'E' | 'S' | 'W';
export type Pos = { r: number; c: number };
export type TileKind = 'floor' | 'wall' | 'crate' | 'server' | 'vaultDoor' | 'getaway' | 'laser';
export type CrewId = 'BYTE' | 'TANK' | 'WHEELS' | 'MOLE' | 'HAWK';
export type RoomName = 'Lobby' | 'Office' | 'Server Room' | 'Vault Hall' | 'Loading Bay' | 'Break Room' | 'Corridor';
export type Room = { id: number; name: RoomName };
export type Guard = { id: string; name: string; pos: Pos; facing: Dir };

export type Board = {
  rows: number;
  cols: number;
  tiles: TileKind[][];      // [r][c]
  roomOf: number[][];       // [r][c] room id, -1 for walls
  rooms: Room[];
  guards: Guard[];          // guards stand on floor tiles; those tiles are not standable
};

export type Clue =
  | { kind: 'IN_ROOM' | 'NOT_IN_ROOM'; a: CrewId; room: number }
  | { kind: 'ON_EDGE' | 'NOT_ON_EDGE' | 'NEXT_TO_GUARD'; a: CrewId }
  | { kind: 'SAME_ROOM' | 'DIFFERENT_ROOM' | 'SAME_ROW' | 'SAME_COL' | 'NORTH_OF' | 'WEST_OF'; a: CrewId; b: CrewId }
  | { kind: 'DISTANCE'; a: CrewId; b: CrewId; k: number };

export type Placement = Partial<Record<CrewId, Pos>>;

export type PublicPuzzle = {
  id: string;                 // e.g. "daily-2026-12-05" or "bonus-2026-12-05-2" or "community-<postId>"
  dayKey: string;             // "YYYY-MM-DD" (UTC)
  weekday: number;            // 0=Sun … 6=Sat (UTC)
  stars: 1 | 2 | 3 | 4 | 5;
  board: Board;
  crew: CrewId[];             // in display order
  clues: Clue[];
  deductionLevel: 0 | 1;
};
export type SecretPuzzle = PublicPuzzle & { solution: Placement };

export type FailureCode = 'INCOMPLETE' | 'BLOCKED_TILE' | 'SHARED_TILE' | 'LASER' | 'SPOTTED' | 'HUDDLED' | 'ROLE' | 'CLUE';
export type Failure = {
  code: FailureCode;
  crew: CrewId[];              // who is involved (1 or 2)
  guardId?: string;            // for SPOTTED
  clueIndex?: number;          // for CLUE (0-based)
  message: string;             // in-voice text, e.g. "Guard Dolores spotted BYTE."
};
```

### 1.2 `rng.ts`
- [ ] `hashString(s): number` (FNV-1a 32-bit)
- [ ] `createRng(seed: number)` → `{ next(): number /*[0,1)*/, int(min,max), pick<T>(arr), shuffle<T>(arr) }` using mulberry32.
- Test: same seed gives the same sequence; different seeds give different sequences.

### 1.3 `grid.ts` (geometry helpers)
- [ ] `inBounds`, `key(p) => "r,c"`, `neighbors4(p)`, `manhattan(a,b)`, `isEdge(board,p)`
- [ ] `tileAt(board,p)` that **throws** on out-of-bounds (keeps `noUncheckedIndexedAccess` happy)
- [ ] `isSolid(kind)`: `wall | crate | server | vaultDoor` block sight. `laser` and `getaway` don't.
- [ ] `guardAt(board,p)`
- [ ] `beamTiles(board, guard): Pos[]`: from the guard, step in `facing` until out of bounds or a solid tile. Crew and other guards do **not** block (other guards also block nothing, for simplicity; document this in the PRD if changed).
- [ ] `allBeamKeys(board): Set<string>`
- [ ] `isStandable(board,p)`: tile ∈ {floor, getaway}, not a guard's tile.
- [ ] `clearLineTo(board, from, to)`: same row or column, and every tile strictly between is non-solid (used by HAWK).
- Tests: beam stops at a wall and a crate, passes over lasers; edge detection; clear line blocked by a crate.

### 1.4 `layouts.ts` (hand-authored blueprints)

Hand-made room layouts look intentional, and random walls look like slop. Author **6 layouts per size** (6×6, 7×7, 8×8) as ASCII. Lowercase letters are floor tiles of a room; `#` is wall. Adjacent different letters with no wall between them form a doorway, which is fine.

```ts
export const LAYOUTS_7: string[][] = [
  [
    'aaa#bbb',
    'aaa#bbb',
    'aaaabbb',
    '##c####',
    'ccccddd',
    'ccc#ddd',
    'ccc#ddd',
  ],
  // … 5 more, varied: L-shaped rooms, a central corridor, a 4-room grid, etc.
];
```

- [ ] Write 6 for each size. Rules: every room has 4 or more tiles; 3 to 5 rooms; at least one room touches each edge that could hold a getaway.
- [ ] `variants(layout)`: the 8 rotations and mirrors.
- [ ] `parseLayout(ascii) → { tiles, roomOf, roomCount }`
- Tests: every layout parses, every room has 4 or more tiles, and the grid is rectangular.

### 1.5 `rules.ts` (house rules and role rules)
- [ ] `unaryOk(board, crew: CrewId, p: Pos): boolean`: H1 standable, H3 not in a beam, H4 not a laser, and the role rule:
  - BYTE: some `neighbors4(p)` tile is `server`
  - TANK: some `neighbors4(p)` tile is `vaultDoor`
  - WHEELS: tile is `getaway`
  - MOLE: `roomOf[p]` has a guard standing in that same room
  - HAWK: `clearLineTo(p, vaultDoorPos)` and `p` is not adjacent to the vault door (otherwise it is trivial)
- [ ] `pairOk(p, q)`: H2 (not the same tile) and H5 (`manhattan(p,q) !== 1`)
- Tests: one per rule.

### 1.6 `clues.ts`
- [ ] `evalClue(board, clue, placement): boolean | null`: `null` when a referenced crew member isn't placed yet (used for partial checks in solvers).
- [ ] `clueText(board, clue): string`, using the in-voice templates from PRD §7.3, with crew names in CAPS and room names from `board.rooms`.
- [ ] `isBinary(clue)`, `crewInClue(clue)`
- [ ] `candidateClues(board, crew, solution): Clue[]`: every clue instance that is **true** for the solution and **informative** (it eliminates at least one value from some crew member's unary domain). DISTANCE only for k in 2..5. NOT_IN_ROOM only for rooms that intersect the crew member's domain.
- Tests: evaluation truth table for each kind; text snapshots for each kind.

### 1.7 `solver.ts` (counting solver: proves uniqueness)
- [ ] `domains(board, crew, clues)`: per crew member, every tile where `unaryOk` holds and all **unary** clues about them hold.
- [ ] `countSolutions(board, crew, clues, cap = 2): { count: number; first?: Placement }`
  - Order variables by ascending domain size.
  - Backtrack. When assigning, check `pairOk` against all assigned crew, then every binary clue whose crew are all assigned.
  - Stop when `count === cap`.
- Tests: a hand-built 4×4 puzzle with a known unique solution returns 1; removing a clue returns 2; contradictory clues return 0.

### 1.8 `deduce.ts` (human-style solver: rates difficulty)
- [ ] `propagate(domains, constraints)`: AC-3 over all pairs. The pair constraint is `pairOk` plus any binary clue for that pair. Remove value `v` from A's domain if no `w` in B's domain satisfies the pair. Repeat until stable. Returns `'contradiction' | 'solved' | 'stuck'` plus the domains and a count of rounds.
- [ ] `deductionLevel(board, crew, clues): 0 | 1 | 2`
  - Level 0: `propagate` alone reaches `'solved'`.
  - Level 1: repeatedly, for each crew member A and value v in A's domain, copy the domains, set A = {v}, propagate. On contradiction, remove v from the real domains and propagate. Stop when solved (level 1) or when nothing changes (level 2, too hard).
- [ ] `nextEliminations(board, crew, clues, currentDomains?, n = 3)`: up to n `(crew, pos)` pairs that are provably impossible, for the tip feature. Take values removed by level-0 propagation first, then level-1 probes, and prefer the crew member with the largest remaining domain.
- Tests: a known level-0 puzzle returns 0; a crafted puzzle that needs one probe returns 1.

### 1.9 `generator.ts`
```ts
export type DayProfile = {
  size: 6 | 7 | 8;
  crew: CrewId[];
  guards: [number, number];   // min,max
  lasers: [number, number];
  crates: [number, number];
  level: (0 | 1)[];           // accepted deduction levels
  clues: [number, number];    // min,max total clues after minimisation
  maxBinary: number;
  preferBinary: boolean;
  stars: 1 | 2 | 3 | 4 | 5;
};
export const PROFILES: Record<number /*weekday 0=Sun*/, DayProfile> = { /* from PRD §7.6 */ };
export function generatePuzzle(opts: { id: string; dayKey: string; weekday: number; seed: string }): SecretPuzzle;
```
Algorithm (each attempt uses `createRng(hashString(seed + ':' + attempt))`; up to 300 attempts, time-boxed to 1500 ms, then relax `clues` max by 1 and continue):
1. Pick a layout variant for `size`.
2. Place 1 server, 1 vault door, and 1 to 2 adjacent getaway tiles on an outer edge floor tile. The vault door goes in a room that does not contain the server. Rename that room **Vault Hall** and the server's room **Server Room**. Name the other rooms from a shuffled pool of the remaining names.
3. Place guards on floor tiles (not adjacent to each other) with facings whose beams are 2 or more tiles long. Give them names from `GUARD_NAMES` in constants.
4. Place lasers and crates on floor tiles that are not adjacent to the server, vault door or getaway.
5. Reject the attempt if any crew member's unary domain (no clues) is empty or larger than 60% of floor tiles.
6. Sample a solution: random-order backtracking over unary domains with `pairOk`. Reject if there are none.
7. `cands = shuffle(candidateClues(...))`. If `preferBinary`, put binary clues first, up to `maxBinary`.
8. Greedy: `clues = []`. For each candidate, if adding it **reduces** `countSolutions(cap = 500).count`, keep it. Stop when the count is 1. If candidates run out with the count above 1, go to the next attempt.
9. Minimize: for each clue (in random order), remove it if the count stays 1.
10. Check `deductionLevel ∈ profile.level`, clue count within range, and binary count ≤ `maxBinary`. Otherwise go to the next attempt.
11. Return `SecretPuzzle` with `stars` from the profile.

- [ ] `toPublic(p: SecretPuzzle): PublicPuzzle` removes `solution` (explicitly build a new object; don't spread).
- [ ] `tutorial.ts`: a **hand-made** 4×4 tutorial vault (BYTE and WHEELS, 1 guard, 1 clue) and its solution.

**Tests (`__tests__/generator.test.ts`)**
- For every weekday, generate 52 seeds (one year). Every puzzle: `countSolutions === 1` with its clues; the stored solution satisfies `validate`; `deductionLevel` is accepted; generation takes under 1500 ms each (assert max), and average under 300 ms on CI.
- The same seed produces a deep-equal puzzle (determinism).
- `toPublic` output has no `solution` key, even nested (search `JSON.stringify`).

### 1.10 `validate.ts`
- [ ] `validatePlacement(puzzle: PublicPuzzle, placement: Placement): { ok: true } | { ok: false; failure: Failure }`, implementing the **exact check order** from PRD §7.5. Messages are in-voice; use guard names from the board. It never reveals a correct position.
- [ ] Sanitize input: positions must be integers in bounds, and only crew in `puzzle.crew` count. Anything else gives a `BLOCKED_TILE` or `INCOMPLETE` failure.
- Tests: one for each failure code; the solution returns `ok: true`.

### 1.11 `builder.ts` (P1, but the engine part is cheap, so build it now)
- [ ] `sealVault(board, crew, creatorPlacement): { ok: true; clues: Clue[]; level: 0 | 1 } | { ok: false; reason: string }`. Same as steps 7 to 10, but the solution is the creator's placement. Reasons are friendly: "MOLE needs a guard in their room."
- [ ] `checkBuilderBoard(board)`: exactly 1 server, 1 vault door, 1 or 2 getaway tiles on one edge, 1 to 3 guards, lasers ≤ 3, crates ≤ 4.

**Acceptance checks**
- `npm run test:engine` is green, including the 365-puzzle test.
- `src/shared/engine/index.ts` re-exports the public API.
- Print 3 sample puzzles (Mon, Thu, Sun) as ASCII plus clue text into the progress log, so the user can read them for fun and fairness.

**Progress log**
-

---

## Phase 2: Server (Hono on Devvit)

### 2.1 `src/shared/dates.ts`
- [ ] `utcDayKey(d: Date): string` ("YYYY-MM-DD"), `prevDayKey(k)`, `weekdayOf(k)` (0 to 6, UTC), `puzzleNumber(k)` = days since `EPOCH_DAY = '2026-12-01'`, plus 1. Tests included.

### 2.2 `src/shared/constants.ts`
- [ ] `CREW_INFO` (name, role, color token, rule text, accessory), `GUARD_NAMES`, `ROOM_NAMES`, `DAILY_RANKS` (0 Mastermind, 1 Professional, 2 to 3 Rookie, 4+ Close Call), `CAREER_RANKS` (0 Rookie, 3 Locksmith, 10 Safecracker, 25 Ghost, 50 Legend), `VAULT_ADJECTIVES` and `VAULT_NOUNS` (40 each, family-friendly), `STAR_TEXT`.

### 2.3 `src/shared/api.ts` (single source of request/response types)
```ts
export type PostKind = 'daily' | 'bonus' | 'community';
export type PostMeta = { // stored in postData (keep ≤ 2 KB)
  kind: PostKind; puzzleId: string; dayKey: string; number: number; weekday: number;
  stars: 1|2|3|4|5; title: string; creatorName?: string; thumb: string; // thumb: board as compact string, 1 char per tile, rows joined by '/'
};
export type DailyRank = 'Mastermind' | 'Professional' | 'Rookie' | 'Close Call';
export type TrailStep = 'fail' | 'tip' | 'win';
export type StatsView = { attempts: number; solves: number; clean: number; histogram: [number, number, number, number, number]; medianTimeSec: number | null };
export type LeaderRow = { rank: number; username: string; alarms: number; timeSec: number };
export type LeaderboardView = { top: LeaderRow[]; me: LeaderRow | null };
export type UserView = { loggedIn: boolean; username: string | null; streak: number; bestStreak: number; cleanJobs: number; careerRank: string; flairOptIn: boolean; tutorialDone: boolean };
export type ResultView = {
  alarms: number; tips: number; timeSec: number; dailyRank: DailyRank; trail: TrailStep[];
  streak: number; streakExtended: boolean; cleanJobs: number; careerRank: string;
  stats: StatsView; leaderboard: LeaderboardView; shareText: string; isToday: boolean; shared: boolean;
};
export type RunView = { state: 'new' | 'planning' | 'solved'; alarms: number; tips: number; trail: TrailStep[]; result: ResultView | null };
export type InitResponse = { status: 'ok'; meta: PostMeta; puzzle: PublicPuzzle; user: UserView; run: RunView; isToday: boolean; creatorStats: { caught: number; cracked: number } | null };
export type SplashResponse = { status: 'ok'; user: Pick<UserView, 'loggedIn' | 'streak'>; runState: RunView['state']; attempts: number; cleanPct: number | null };
export type ExecuteRequest = { placement: Placement };
export type ExecuteResponse =
  | { status: 'ok'; outcome: 'fail'; failure: Failure; alarms: number; trail: TrailStep[] }
  | { status: 'ok'; outcome: 'win'; result: ResultView };
export type TipResponse = { status: 'ok'; eliminated: { crew: CrewId; pos: Pos }[]; tips: number; trail: TrailStep[] };
export type ShareResponse = { status: 'ok' };
export type FlairRequest = { enabled: boolean };
export type ErrorResponse = { status: 'error'; message: string };
```

### 2.4 `src/server/core/keys.ts` (all Redis keys; prefix `v1:`)
| Key | Type | Content | Expiry |
|---|---|---|---|
| `v1:daily` | hash | dayKey → postId | none |
| `v1:dailyLock:{dayKey}` | string | creation lock (`nx`) | 2 min |
| `v1:post:{postId}` | hash | kind, dayKey, puzzleId, stickyCommentId, creatorId, createdAt | deleted with post |
| `v1:puzzle:{postId}` | string | JSON `SecretPuzzle` | deleted with post |
| `v1:run:{postId}:{userId}` | hash | startedAt, alarms, tips, trail, solvedAt, timeSec, shared | 30 d (refresh on write) |
| `v1:runs:{postId}` | zset | userId → startedAt (to clean runs on delete) | 30 d |
| `v1:stats:{postId}` | hash | attempts, solves, clean, h0..h4 | 30 d |
| `v1:times:{postId}` | zset | userId → timeSec (median) | 30 d |
| `v1:lb:{postId}` | zset | userId → `(alarms+tips)*100000 + timeSec` | 30 d |
| `v1:names:{postId}` | hash | userId → username | 30 d |
| `v1:user:{userId}` | hash | streak, best, lastSolvedDay, cleanJobs, solves, flairOptIn, tutorialDone | 35 d (refresh on activity) |
| `v1:vaults` | zset | community postId → createdAt | none |
| `v1:builderDay:{userId}:{dayKey}` | string | rate limit | 2 d |
| `v1:creator:{postId}` | hash | caught, cracked | deleted with post |

Confirm the exact Devvit Redis signatures before use (`zAdd(key, { member, score })`, `zRange(key, start, stop, { by: 'rank' })`, `zRank`, `zCard`, `hIncrBy`, `expire(key, seconds)`, and `set` options for `nx` and expiration). Redis in Devvit has **no plain sets or lists**; use sorted sets. **No pipelining.** Keep calls per request low.

### 2.5 `src/server/core/puzzles.ts`
- [ ] `loadPuzzle(postId): SecretPuzzle | null` (parse JSON with a type guard)
- [ ] `savePuzzle(postId, p)`
- [ ] `metaFor(p, kind, extra) → PostMeta` including `thumb` (compact board string for the inline splash)

### 2.6 `src/server/core/dailyPost.ts`
```ts
export async function ensureDailyPost(dayKey: string): Promise<{ postId: string; created: boolean }>
```
1. `hGet(v1:daily, dayKey)`. If found, return it (**idempotent**).
2. Acquire `v1:dailyLock:{dayKey}` with `nx`. If not acquired, wait about 1 s, re-read, and return.
3. `generatePuzzle({ id: 'daily-'+dayKey, dayKey, weekday, seed: 'daily:'+dayKey })`.
4. Create the post:
   ```ts
   const post = await reddit.submitCustomPost({
     subredditName: context.subredditName!, // guard: throw if missing
     title: `The Vault #${n} · ${weekdayName} · ${stars}`,
     entry: 'default',
     postData: meta,
     textFallback: { text: `Vault #${n} (${weekdayName}). Place your crew, dodge the guards, crack the vault. Open this post in the Reddit app or on reddit.com to play.` },
   });
   ```
5. `savePuzzle`, `hSet(v1:post:{id})`, `hSet(v1:daily, dayKey → id)`.
6. Debrief sticky (wrap in try/catch; a failure must not break the post):
   ```ts
   const c = await reddit.submitComment({ id: post.id, text: debriefText(n) }); // runAs APP (default)
   await c.distinguish(true); // pin
   ```
   Save `stickyCommentId`.
- [ ] `createBonusPost()`: same flow with `kind: 'bonus'`, a seed of `bonus:{dayKey}:{counter}`, and title `The Vault · Bonus Job · ★★★☆☆`. Not part of the daily index.

### 2.7 `src/server/routes/scheduler.ts`, `menu.ts`, `triggers.ts`
- [ ] `POST /internal/scheduler/daily-vault` calls `ensureDailyPost(utcDayKey(new Date()))` and returns `{ status: 'ok' }` (type `TaskResponse`).
- [ ] `POST /internal/menu/post-daily` calls `ensureDailyPost(today)` and returns `UiResponse` with `navigateTo` the post URL (or `showToast` if it already existed).
- [ ] `POST /internal/menu/post-bonus` calls `createBonusPost()` and navigates to it.
- [ ] `POST /internal/triggers/on-app-install` and `on-app-upgrade` call `ensureDailyPost(today)`.
- [ ] `POST /internal/triggers/on-post-delete` calls `cleanup.deletePostData(postId)` (idempotent): delete puzzle, post, stats, times, lb, names and creator keys; for each member of `v1:runs:{postId}`, delete its run key; remove from `v1:vaults`; `hDel(v1:daily, dayKey)` if it maps to this post.
- [ ] Update `devvit.json`:
  ```json
  "scheduler": { "tasks": { "daily-vault": { "endpoint": "/internal/scheduler/daily-vault", "cron": "5 0 * * *" } } },
  "triggers": {
    "onAppInstall": "/internal/triggers/on-app-install",
    "onAppUpgrade": "/internal/triggers/on-app-upgrade",
    "onPostDelete": "/internal/triggers/on-post-delete"
  },
  "menu": { "items": [
    { "label": "The Vault: post today's vault", "description": "Creates today's vault if it's missing", "location": "subreddit", "forUserType": "moderator", "endpoint": "/internal/menu/post-daily" },
    { "label": "The Vault: post a bonus vault", "description": "Extra practice vault", "location": "subreddit", "forUserType": "moderator", "endpoint": "/internal/menu/post-bonus" }
  ] }
  ```
  Remove the template's `forms` block if it isn't used.

### 2.8 `src/server/core/users.ts`, `runs.ts`, `stats.ts`
- [ ] `getUserView(userId?)`: if the user is not logged in, return defaults (`loggedIn:false`). The streak shown is 0 if `lastSolvedDay` is older than yesterday (UTC).
- [ ] `startRun(postId, userId)`: `hSetNX startedAt=now`. On first start, `hIncrBy stats.attempts` and `zAdd runs`.
- [ ] `recordFail(postId, userId, failure)`: `hIncrBy alarms`; append `F` to the trail string.
- [ ] `recordTip`: `hIncrBy tips`; append `T`.
- [ ] `recordWin(postId, userId, username, puzzleMeta)`, **only if not already solved** (guard with `hSetNX solvedAt`):
  - `timeSec = round((now - startedAt)/1000)`, clamped to 1..86400 (if `startedAt` is missing, use 0 and start now).
  - Stats: `solves++`; `clean++` if alarms+tips = 0; histogram bucket `min(alarms+tips,4)`; `zAdd times`; `zAdd lb`; `hSet names`.
  - Streak: only if `meta.kind === 'daily'` and `meta.dayKey === utcDayKey(now)`. If `lastSolvedDay === dayKey`, no change; if it equals the previous day, `streak + 1`; otherwise `streak = 1`. Update `best`. Set `lastSolvedDay`.
  - `cleanJobs++` if clean (any vault kind). `solves++`.
  - Community vault: `creator.cracked++` if clean. On every fail, `creator.caught++`.
  - If `flairOptIn`, call `flair.update(...)` (try/catch, non-fatal).
  - Refresh expiries.
- [ ] `getStats(postId)`, `getLeaderboard(postId, userId?)` (top 10 by rank ascending, plus `me` via `zRank`). Median from `times` (`zCard`, then `zRange` at the middle rank).
- [ ] `buildShareText(meta, result)`:
  ```
  🗝 The Vault #12 · Thu ★★★★☆
  🚨🚨🟢 Professional · 3:41
  🔥 Streak 6
  ```
  Trail emoji: fail 🚨, tip 💡, win 🟢. **No board positions** (no spoilers).

### 2.9 `src/server/routes/api.ts` (client API; all are `/api/*`)

| Method and path | Behavior |
|---|---|
| `GET /api/init` | Load meta (`context.postData` or post hash) and puzzle; 404-style error if missing. Return `InitResponse` with `toPublic(puzzle)`. If the run is solved, include the full `ResultView`. `isToday = meta.dayKey === utcDayKey(now)`. |
| `GET /api/splash` | Lightweight `SplashResponse` (no puzzle). Used by the inline view. Must be fast: 3 Redis calls at most. |
| `POST /api/start` | `startRun` (logged-in only; no-op otherwise) |
| `POST /api/execute` | Body `ExecuteRequest`; validate the shape with a type guard. Run `validatePlacement`. Fail: `recordFail` (logged in), return `fail`. Win: `recordWin`, return `ResultView`. Logged out: no persistence, return a computed result with `streak 0`, current stats, and share text. |
| `POST /api/tip` | `nextEliminations` using the puzzle and the player's tips count (deterministic: tip k returns the k-th batch). `recordTip`. |
| `POST /api/share` | Logged in, solved and not yet shared. `reddit.submitComment({ id: stickyCommentId, text: shareText, runAs: 'USER' })`; set `shared=1`. If there is no sticky, reply to the post. |
| `POST /api/flair` | `FlairRequest`. Enabled: set the opt-in and call `flair.update`. Disabled: clear the opt-in and remove the flair. |
| `POST /api/subscribe` | `reddit.subscribeToCurrentSubreddit()` |
| `POST /api/tutorial-done` | Set `tutorialDone=1` |
| `POST /api/vault/publish` | P1, Phase 7 |

Every handler: `try/catch`, `console.error('[route]', err)`, and `ErrorResponse` with 400/404/500. Read `context.userId`, `context.postId` and `context.subredditName` from `@devvit/web/server`. Get the username with `reddit.getCurrentUsername()` only when needed (on a win), not on every call.

### 2.10 `src/server/core/flair.ts`
- [ ] `update(username, text)` uses `reddit.setUserFlair({ subredditName, username, text })`; `remove(username)` uses the documented remove method (confirm its signature with `devvit_search`). The text is `🗝 ${careerRank} · 🔥 ${streak}`, at most 64 chars.

**Acceptance checks**
- `npm run dev`. In the test sub, use the mod menu "post today's vault" to get a post titled `The Vault #N · …` with a pinned Crew Debrief comment. Running it again creates no duplicate.
- Opening the post and fetching `/api/init` (temporary debug view showing JSON) shows a puzzle with **no `solution`** in the network response.
- Deleting the post triggers cleanup (check the playtest logs).
- Unit tests for `dates.ts` and `buildShareText` pass.

**Progress log**
-

---

## Phase 3: Client foundation, design system, board

### 3.1 Design tokens (`src/client/index.css`, Tailwind 4 `@theme`)
```css
@import "tailwindcss";
@import "@fontsource/inter/400.css";
@import "@fontsource/inter/600.css";
@import "@fontsource/press-start-2p/400.css";

@theme {
  --color-ink: #0B1530;        /* page background (deep navy) */
  --color-paper: #12224A;      /* blueprint panel */
  --color-grid: #1E3466;       /* grid lines */
  --color-chalk: #E8F1FF;      /* primary text and lines */
  --color-chalk-dim: #9FB3D9;  /* secondary text (AA on paper) */
  --color-wall: #3A4F7A;
  --color-beam: #FFD166;       /* guard flashlight */
  --color-laser: #FF4D6D;
  --color-gold: #FFC43D;
  --color-alarm: #FF3B30;
  --color-crew-byte: #2EC4B6;
  --color-crew-tank: #FF9F1C;
  --color-crew-wheels: #E84393;
  --color-crew-mole: #A3E635;
  --color-crew-hawk: #9B5DE5;
  --font-display: "Press Start 2P", monospace;
  --font-body: "Inter", system-ui, sans-serif;
}
```
- Body: `font-body`, `text-chalk`, `bg-ink`. Headings and numbers: `font-display`, 12 px or larger.
- Room tints: 6 subtle variants of `paper`, plus a room label stamp (uppercase, 9 to 10 px display font, `chalk-dim`) in the room's top-left floor tile.
- Beam: `beam` at 28% opacity plus a **45° hatch** (`repeating-linear-gradient`) so it reads without color.
- Laser: a red dashed border plus a small emitter sprite.
- Buttons: a chunky 2 px chalk outline with a hard 3 px offset shadow (no blur). The primary button is filled gold with ink text. Pressed state translates 2 px.
- Motion: 120 to 180 ms ease-out for UI; respect `@media (prefers-reduced-motion: reduce)`.

### 3.2 Pixel art (`src/client/game/art/`)
- [ ] `sprites.ts`: 16×16 pixel maps as string arrays with a palette per sprite. Sprites: BYTE (with laptop), TANK (crowbar), WHEELS (cap and keys), MOLE (guard-style cap and fake badge), HAWK (binoculars), guard (flashlight; 4 facings by flipping/rotating), van, server rack, vault door (closed and open), crate, laser emitter, loot bag, the "!" bubble. Two idle frames per crew member.
- [ ] `Sprite.tsx`: renders a pixel map as an inline `<svg viewBox="0 0 16 16" shape-rendering="crispEdges">` with one `<rect>` per run of same-color pixels (merge horizontal runs for performance). Memoize per sprite and frame. **No external images.**
- Visual quality bar: distinct silhouettes at 28 px; each crew member is readable in grayscale. Show the user a contact sheet (a temporary dev screen) for approval.

### 3.3 State (`src/client/game/state.ts`)
```ts
type Screen = 'loading' | 'error' | 'tutorial' | 'start' | 'plan' | 'playback' | 'result' | 'builder';
type GameState = {
  screen: Screen; init: InitResponse | null; error: string | null;
  placement: Placement; selected: CrewId | null;
  marks: Record<string, true>;          // "r,c" → ✕ marks
  struck: Record<number, true>;         // crossed-off clues
  alarms: number; tips: number; trail: TrailStep[];
  eliminated: { crew: CrewId; pos: Pos }[];
  lastFailure: Failure | null; result: ResultView | null;
  executing: boolean;
};
```
Actions: `INIT_OK`, `INIT_FAIL`, `SELECT`, `PLACE`, `PICK_UP`, `TOGGLE_MARK`, `TOGGLE_STRIKE`, `EXEC_START`, `EXEC_FAIL`, `EXEC_WIN`, `TIP_OK`, `GOTO`. Keep it a pure reducer with unit tests (run in Vitest by importing from `src/client/...`; add `src/client` to the vitest include if needed).

### 3.4 API client (`src/client/game/api.ts`)
- Typed `get<T>` and `post<T>` wrappers around `fetch('/api/...')` with a 10 s timeout (`AbortController`). Return `{ ok: true, data } | { ok: false, message }`. Never throw into components.

### 3.5 Layout (`screens/PlanScreen.tsx`)
Mobile portrait (360×640 minimum) without page scroll:
```
┌──────────────────────────────┐
│ VAULT #12 · THU ★★★★☆   ⏱ 1:23 │  header 44px (timer counts from start)
├──────────────────────────────┤
│                              │
│         BOARD (square)       │  size = min(width-16, height - header - dock - clues - action)
│                              │
├──────────────────────────────┤
│ [BYTE][TANK][WHEELS][MOLE]   │  crew dock 64px: sprite + name + rule chip
├──────────────────────────────┤
│ 1 WHEELS is north of TANK  ✓ │  clue list, max 3 visible rows, internal scroll OK (expanded only)
│ 2 BYTE and MOLE share a room │
├──────────────────────────────┤
│ [House rules] [Tip]  [EXECUTE]│  action bar 56px
└──────────────────────────────┘
```
Desktop or landscape (width ≥ 900): board on the left, dock, clues and actions in a right column.
- [ ] `useBoardSize()` uses `ResizeObserver` on the container and computes the tile size (integer px, minimum 28).

### 3.6 Board (`components/Board.tsx`) and interactions
Layers (absolutely positioned within one relative square): room tint → grid lines → walls → objects (server, vault, getaway and van outside the edge, crates, lasers) → guard beams (SVG polygons with hatch pattern) → ✕ marks and tip eliminations (dim crew-colored ✕) → crew tokens → guards.
- [ ] Each tile is a `<button>` with `aria-label` like "Row 3, column 4, Vault Hall, floor, in Guard Gus's beam".
- [ ] **Tap flow:** tap a crew member in the dock (selected; glowing outline) then tap a tile to place. Tapping a placed crew member picks them up (selected again). Tapping an occupied tile with another crew member selected swaps them.
- [ ] **Drag flow:** pointer events with `setPointerCapture`; ghost sprite follows the finger; drop snaps to the tile. Only in the expanded game.
- [ ] **Marks:** long-press (450 ms) or right-click toggles ✕. Also add a "✕ mode" toggle in the action bar for accessibility.
- [ ] **Allowed placement:** any standable tile (H1 enforced by the UI; walls aren't drop targets). Don't hint other rules live. The planning is the puzzle.
- [ ] Crew dock cards: sprite, name, one-line rule ("Next to a server"). Tapping the rule chip highlights matching target tiles for 1.5 s (servers glow). This is a **contextual hint** that teaches without a wall of text.
- [ ] Clue list: numbered; crew names rendered as colored chips; tap to strike through.
- [ ] House rules sheet: a bottom sheet with 4 illustrated one-liners (mini sprites).
- [ ] EXECUTE is disabled until every crew member is placed; the label shows "Place 2 more".

**Acceptance checks**
- On the test sub, the board renders today's vault crisply at 360×640 and 1280×800 with no page scroll.
- Crew can be placed, moved, swapped and picked up by tap and by drag; marks work; clues strike.
- Lighthouse isn't measured yet; no console errors.

**Progress log**
-

---

## Phase 4: EXECUTE and heist playback (the signature moment)

### 4.1 Execute flow
- [ ] On first interaction with the board, `POST /api/start` (once).
- [ ] EXECUTE: dispatch `EXEC_START`. The screen dims (lights-out transition, at least 600 ms, which hides latency). `POST /api/execute`, then go to `playback` with either the failure or the win.
- [ ] Network error: restore the plan, show an in-character toast ("The radio cut out. Try again."), and add no alarm.

### 4.2 Playback engine (`src/client/game/playback/`)
- [ ] `timeline.ts`: a tiny scheduler of `{ at: ms, run: () => void }` driven by `requestAnimationFrame`. Exposes `play`, `skip` (jump to the end state) and `dispose`.
- [ ] `scripts.ts` builds a timeline from the outcome, using CSS classes and transforms on board layers (no canvas library):

**WIN (about 4.5 s):**
1. Night palette fades in (board darkens, beams glow).
2. MOLE (if present) flashes the fake badge; the nearest guard nods (bob animation).
3. BYTE taps the laptop; the server LEDs blink green; the beams flicker and dim.
4. HAWK (if present) raises binoculars; a dotted sightline draws to the vault.
5. TANK swings the crowbar; the vault door swings open; gold sparkles (6 pixels, 3 frames).
6. A loot bag hops tile to tile along a computed path (BFS over floor tiles) to WHEELS.
7. The van at the edge revs (shake), then slides off-screen.
8. Stamp: **CLEAN GETAWAY** (or **GETAWAY** if alarms > 0), then go to the Result card.

**FAIL (about 2.5 s), chosen by `failure.code`:**
- `SPOTTED`: the guard's beam brightens and the guard turns toward the crew member, a "!" bubble pops, a slow red vignette pulse (1.5 Hz, 2 pulses), and the crew sprite jumps. Caption: `failure.message`.
- `LASER`: the laser flashes; the crew sprite does a 2-frame "zap" with smoke.
- `HUDDLED`: the two crew members bump, "?" bubbles appear above nearby guards, and the guards turn.
- `ROLE`: the crew member performs their action at nothing (BYTE taps the laptop: "NO SIGNAL"; TANK swings at air; WHEELS waves on an empty street; MOLE's badge gets checked; HAWK's view is blocked by a crate).
- `CLUE`: a stamp reads "CLUE {n} BROKEN"; the clue row shakes and highlights; the involved crew members get outlined.

Then show the overlay **"ALARM #k: {message}"** with one primary button, **Back to the plan**. Returning keeps all placements and marks, and the header shows the alarm count.
- [ ] **Skip** button visible at all times during playback.
- [ ] `prefers-reduced-motion`: replace the movement with 3 static frames (500 ms each) and the same captions.
- [ ] Sound (P2; skip if short on time): WebAudio-synthesized blips (no audio files), **muted by default**, a mute toggle in the header, and auto-mute on `document.visibilitychange`.

**Acceptance checks**
- Every failure code has a distinct, readable vignette (temporarily force each with a dev menu in playtest).
- A win plays the full sequence and lands on the result card; Skip works; reduced motion works.
- No frame drops on a mid-range phone (ask the user to test on their phone); total JS for the game entry is under about 400 KB gzipped.

**Progress log**
-

---

## Phase 5: Result card, community and retention

### 5.1 Result card (`screens/ResultScreen.tsx`), **one** card, no stacked end screens
```
┌──────────────────────────────┐
│  CLEAN GETAWAY               │
│  PROFESSIONAL                │  daily rank (display font)
│  🚨🟢   3:41   🔥 6 (+1)      │  trail · time · streak (+1 if extended)
├──────────────────────────────┤
│  Crew report: 412 attempts   │
│  ▇▅▃▂▁  0  1  2  3  4+       │  alarm histogram, your bar highlighted
│  31% clean · median 4:12     │
├──────────────────────────────┤
│  Top crews  (tap to expand)  │  top 3 inline; sheet shows top 10 plus you
├──────────────────────────────┤
│ [ Share to Crew Debrief ]    │  PRIMARY
│  Watch replay · Build a vault│  secondary text buttons
│  ☐ Show my rank as flair     │  opt-in toggle (logged in)
│  Join r/<sub> for tomorrow   │  small secondary
└──────────────────────────────┘
```
- [ ] **Share flow:** a confirm sheet shows the exact text plus "Posts as **u/{username}** as a reply to the pinned Crew Debrief comment." with **Post comment** / **Cancel** buttons. On success, show a toast "Debrief posted" and replace the button with "Shared ✓". Logged out: the button reads "Log in to share" and calls `showLoginPrompt()` (confirm the import path with `devvit_search`; the docs show both `@devvit/web/client` and `@devvit/client`).
- [ ] Also add **Copy result** (clipboard plus `showToast('Copied')`) as a fallback that is always available.
- [ ] **Flair toggle:** `POST /api/flair` with optimistic UI; revert with a toast on error.
- [ ] **Join** button: `POST /api/subscribe`, then a toast. Hide it after success for the session.
- [ ] **Watch replay:** re-run the WIN timeline over the solved board.
- [ ] **Not today's vault:** show a banner "Archive vault: streaks count on the day's vault only" plus a button "Go to today's vault" (navigate to today's post URL; add `todayPostUrl` to `InitResponse`).
- [ ] **Logged-out:** after the win, show "Log in to save your streak and rank" with a button that calls `showLoginPrompt()`. Before prompting, save `{ postId, alarms, tips, timeSec }` to `localStorage` (try/catch). After login, `/api/init` can't trust it, so only use it for display ("You cracked this vault earlier") and **don't** write stats from it.

### 5.2 Returning players
- [ ] If `run.state === 'solved'` on load, open the Result card directly (with a "Replay" option), not the board.
- [ ] If `run.state === 'planning'`, restore the alarm count and trail (placements aren't persisted; that's fine).

**Acceptance checks**
- From two different accounts (the user and an alt), solve the same vault: stats, histogram, leaderboard and median update correctly.
- Share posts a reply under the sticky (from the app account for non-owners before approval; that's expected and documented).
- Streak goes 0 → 1 on today's vault; solving an archive vault doesn't change it.
- Flair appears in the subreddit when opted in and disappears when opted out.

**Progress log**
-

---

## Phase 6: Inline splash, start screen, onboarding

### 6.1 Inline splash (`src/client/splash.tsx`, entry `default`, **inline**)
Strict rules: tap only, no scroll, no gesture capture, loads in under 1 s, no auto-expand.
- [ ] Render immediately from `context.postData` (`PostMeta`) with no network wait: the wordmark **THE VAULT** (display font), "Vault #12 · Thursday · ★★★★☆", and a **mini blueprint** drawn from `meta.thumb` as a CSS grid (walls, server, vault and getaway only; no beams and no crew, so no spoilers).
- [ ] Then `GET /api/splash` fills in "412 crews tried · 31% clean" and the streak chip "🔥 6". On error, just hide those lines.
- [ ] Primary button: **Plan the Heist** (or **See your debrief** if solved), calling `requestExpandedMode(e.nativeEvent, 'game')` synchronously inside the click handler.
- [ ] Community vault variant: "Community Vault by u/{creator}" and "Caught 37 crews".
- [ ] CSS: no `touch-action: none` and no `overscroll-behavior: none` anywhere in the splash bundle. The root uses `overflow: hidden` only if all content fits, and `touch-action: pan-y` is OK.
- [ ] Bundle check: `splash` must not import `game/*`, the engine, or sprites beyond a single small vault-door SVG.

### 6.2 Start screen (expanded, `screens/StartScreen.tsx`)
Exactly these fields (from the brief): **game name, one-line description, date, vault number and stars, attribution** ("Daily vault" or "Community vault by u/x"), **stats** (attempts, clean %), and the **streak**. One button: **Begin planning**. Nothing else.

### 6.3 Interactive tutorial (`screens/TutorialScreen.tsx`)
Shown automatically on first play (`user.tutorialDone === false` and no `localStorage` flag). Uses the hand-made 4×4 vault from `engine/tutorial.ts`. Three coach-mark steps, one sentence each:
1. "This is BYTE. Hackers work next to the **server**. Drag BYTE there." (the server pulses)
2. "Guards see straight ahead. Put WHEELS on the **getaway**, out of the beam." (the beam pulses)
3. "Plan done? Hit **EXECUTE**." The win animation plays (a shortened version).
Then: "Every day: new vault, same crew. Rules for each crew member are on their card." Then go to the Start screen. A "Skip" link is always visible. On finish, `POST /api/tutorial-done` and set a `localStorage` flag.
- A wrong move during the tutorial shows the short failure animation and a one-line hint. It doesn't count anywhere.

### 6.4 First-session hint bar
On the Plan screen, for the first 2 daily vaults per user, a single dismissible line above the dock reacts to state: "Tip: tap a crew card's rule to see where it applies", then after the first alarm "Each alarm counts. Use ✕ marks to rule out tiles". Never more than one hint at a time.

**Acceptance checks**
- In the feed (inline), scrolling over the post with a mouse wheel, trackpad and finger swipe always scrolls the feed (the user checks on desktop and mobile).
- Lighthouse mobile on the inline webview scores above 80 (steps in Devvit docs: open the webview element in a new tab, then run Lighthouse in mobile mode).
- A fresh account sees the tutorial; the second visit goes straight to the Start screen.

**Progress log**
-

---

## Phase 7: Vault Builder (P1). Skip if past the cut line.

- [ ] Entry: "Build a vault" on the Result card, logged in only; rate-limited to 1 publish per user per UTC day.
- [ ] `screens/BuilderScreen.tsx` with 5 steps and a stepper header: **Blueprint** (choose 1 of the 6 7×7 layouts; rooms auto-named) → **Furnish** (palette: server, vault door, getaway, guard (tap again to rotate), laser, crate, eraser; live counts against `checkBuilderBoard` limits) → **Hide the crew** (4 crew; house and role rules checked live, showing why a tile is invalid) → **Seal** (calls `sealVault` client-side for instant feedback; shows the generated clues and difficulty stars, or the reason it can't be sealed) → **Name** (two wheels: adjective + noun) → **Publish**.
- [ ] `POST /api/vault/publish` with `{ layoutIndex, variant, objects, guards, crewPlacement, nameAdj, nameNoun }`. The server **rebuilds the board from those inputs** (never trusts a client board), re-runs `checkBuilderBoard` and `sealVault`, enforces the rate limit, then:
  ```ts
  await reddit.submitCustomPost({
    runAs: 'USER',
    userGeneratedContent: { text: `Community Vault "${name}" built with The Vault puzzle builder.` },
    subredditName, title: `Community Vault: ${name}`, entry: 'default', postData: meta,
    textFallback: { text: `A community-built vault: ${name}. Open in the Reddit app or on reddit.com to play.` },
  });
  ```
  Then save the puzzle, post hash (with `creatorId`), `v1:vaults`, and a debrief sticky (as the app).
- [ ] The confirm sheet before publishing says: "This creates a post as **u/{username}** in r/{sub}."
- [ ] Community vault posts reuse the whole game; the start screen shows the creator and the "caught / cracked" counts.

**Acceptance checks:** build and publish a vault, solve it from an alt account, and check that the creator stats update. Bad inputs (5 guards, no server, illegal crew) are rejected server-side with a friendly reason.

**Progress log**
-

---

## Phase 8: Polish, accessibility, performance, compliance audit

### 8.1 Visual and UX polish pass (do this against the judging criteria)
- [ ] Every screen at 360×640, 390×844, 768×1024 and 1280×800 fits without page scroll; nothing is clipped; no text is under 12 px.
- [ ] Consistent spacing scale (4/8/12/16/24); every button has pressed and disabled states; every async action shows feedback within 100 ms.
- [ ] Empty, loading and error states are designed (in-voice): loading shows the vault door spinning its dial; errors show "The blueprint got smudged" with **Try again**.
- [ ] Copy review: every string short, in-voice and typo-free; clue texts unambiguous (have the user read 10 generated clue sets).
- [ ] Remove every leftover template string, the Snoo image, "Hey user 👋", and links to Discord or Docs from the template footer.

### 8.2 Accessibility
- [ ] Keyboard: arrow keys move focus across tiles, Enter places the selected crew member, X marks, E executes (expanded only; **never** capture keys in inline).
- [ ] Contrast AA for all text; beams and lasers distinguishable without color (hatch and dashes); crew distinguishable without color (silhouette and letter badge).
- [ ] Screen reader labels on tiles, crew and clues; result announced via `aria-live`.

### 8.3 Performance
- [ ] Inline splash: first render from postData; `/api/splash` takes 3 Redis calls at most; bundle has no game code.
- [ ] Game entry: memoized tiles; beams computed once per puzzle; no re-render of the whole board on timer ticks (isolate the timer component).
- [ ] Server: `/api/execute` makes 10 Redis calls or fewer on the fail path; generation happens only in scheduler, menu and install paths.

### 8.4 Compliance checklist (Devvit Rules and docs); tick each with evidence
- [ ] No `@devvit/public-api` imports. No external URLs in the client. No HTTP fetch permission.
- [ ] Inline: tap only; scroll passes through (tested on desktop, Android and iOS if available); no auto-expand.
- [ ] Sound muted by default, mute button, visibility mute (if sound shipped).
- [ ] User actions: share, publish and subscribe only via explicit buttons with confirm text; never required; never combined with gameplay.
- [ ] Score sharing goes as a reply to a sticky, `runAs: 'USER'`.
- [ ] No free-text user content anywhere.
- [ ] `onPostDelete` cleanup implemented; user keys expire.
- [ ] No Reddit or third-party IP; original name, art and characters.
- [ ] README in the root is non-developer friendly and updated with real links.
- [ ] `devvit.json`: every `/internal/*` endpoint is mapped and implemented; permissions are only what's used.

### 8.5 Reliability
- [ ] Simulate a missed scheduler run: `/api/init` on yesterday's post still works, and the menu creates today's post.
- [ ] Concurrency: two near-simultaneous wins from the same user don't double count (`hSetNX solvedAt`).
- [ ] Load test lite: run the engine for 365 days × 3 seeds in a test; no throw, no timeouts.

**Progress log**
-

---

## Phase 9: Content, playtest, submission (Tue Dec 8)

### 9.1 Demo environment (user and Claude Code together)
- [ ] Create a **public** subreddit for the game (e.g. r/TheVaultDaily; under 200 members is fine). Set the icon and banner from the pixel art, and the description "A new heist puzzle every day."
- [ ] Create post flairs "Daily Vault" and "Community Vault".
- [ ] `npm run deploy` to upload a **stable** version. Install that uploaded version on the demo subreddit (confirm the install command with `devvit_search`, e.g. `npx devvit install <subreddit>`). Judges must see an **installed, uploaded version**, not a playtest session that depends on a running terminal.
- [ ] Confirm the daily scheduler fires on the demo sub (a post appears at 00:05 UTC). Use the mod menu if needed.
- [ ] Seed content: make sure there are **at least 3 to 4 vault posts** (daily posts from Dec 5 onward plus 1 to 2 bonus vaults) and **one community vault** (if Phase 7 shipped). Ask 5 to 10 friends to play, so stats, histograms, leaderboards and the debrief thread aren't empty.
- [ ] Pin a short "How to play" text post written by the user (not AI-sounding).

### 9.2 Demo video (under 60 seconds; judges may score from it)
Shot list: 0 to 5 s feed scroll to the inline post, tap **Plan the Heist** → 5 to 15 s place the crew (show a clue) → 15 to 25 s EXECUTE → **failure vignette** (guard spots BYTE) → 25 to 40 s fix the plan → **clean getaway** → 40 to 50 s result card, histogram, share to debrief → 50 to 58 s quick Builder and difficulty ramp montage. Upload publicly to YouTube.

### 9.3 Devpost submission form
- [ ] App listing: `https://developers.reddit.com/apps/<app-name>`
- [ ] Demo post link: the **current daily vault** post in the public demo subreddit
- [ ] Description: pitch, how to play, daily system, community features, what's original, tech notes (engine guarantees a unique solution and logical solvability). **Never** describe it as a clone or reskin of another game.
- [ ] Video link, optional repo link
- [ ] Developer feedback survey completed (Feedback Award eligibility)
- [ ] **Do not** run `devvit publish`.

### 9.4 Judging week (Dec 9 to 16) rules
- Don't upload new versions unless fixing a real bug, and only after a full playtest.
- Check the demo sub each day: a new vault posted, no errors in the logs (`devvit logs <subreddit>`; confirm the syntax).

**Final acceptance checks:** a fresh account, logged out, on mobile: sees the inline post, opens it, completes the tutorial, solves Monday's vault, sees the result card. A logged-in alt solves, shares, and toggles flair. No console errors on any path.

**Progress log**
-
