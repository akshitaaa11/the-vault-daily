# The Vault

**A daily heist puzzle that plays out in front of you.**

Every day, a new bank blueprint lands in the subreddit. You place your crew (a Hacker, a Muscle, a Driver and an Inside Man) so that every rule of the job is satisfied. Then you hit **EXECUTE** and watch your plan run. A good plan ends in a clean getaway. A bad one trips the alarm, and the animation shows exactly which part of your plan went wrong.

Everyone in the community cracks the same vault on the same day. You compare alarm counts in the debrief thread, keep a daily streak going, and earn a crew rank that shows next to your name.

---

## What this app does (overview for players and moderators)

- **One new vault every day.** The app posts a fresh heist automatically at 00:05 UTC. Vaults get harder through the week: Monday is a warm-up with a small crew, and the weekend brings bigger blueprints and a fifth crew member.
- **Every vault is guaranteed fair.** Puzzles are generated and checked by the app. Each one has exactly one correct plan and can be solved by logic alone, with no guessing.
- **You see your plan happen.** EXECUTE plays your heist as a short animation. Success is a getaway. Failure shows the alarm and tells you which rule broke, at the cost of one alarm on your record.
- **A community debrief.** Each daily post has a pinned "Crew Debrief" comment. With one button you can reply with your result (alarm trail, time and streak) from your own account. You always see exactly what will be posted first, and it is never required.
- **Streaks and ranks.** Solving the day's vault on its day extends your streak. Clean jobs (zero alarms) build your career rank: Rookie, Locksmith, Safecracker, Ghost, Legend. If you opt in, the app shows your rank and streak as your user flair in this community.
- **Community stats.** After you finish, you see how many crews attempted the vault, what share pulled a clean job, how alarm counts were spread, and the fastest clean crews.
- **Build your own vault.** Players can design a vault (guards, lasers, server, vault door, getaway) and place their crew's solution. The app writes the clues itself so the vault has exactly one answer, then posts it for the community to crack. Vault names are picked from a word list, so there is no free-text input to moderate.
- **Works logged out.** Anyone can play. Logging in saves streaks, ranks and stats.

**Who it's for:** anyone who likes short logic puzzles (about 3 to 6 minutes a day) with a bit of humor.

**Critical operational notes**

- The app needs **Redis** (game state), the **Reddit API** (creating daily posts, pinning the debrief comment, optional flair), and **user actions** (commenting, posting a player-built vault, and subscribing, each only after the player taps a clearly labeled button).
- Data cleanup: when a post is deleted, all game data for that post is deleted. Per-player records expire automatically 35 days after a player's last activity.
- No external services, no HTTP fetch, no payments, no AI or LLM calls at runtime.

---

## How to play

1. **Open today's post** and tap **Plan the Heist**.
2. **Read the blueprint.**
   - Gray blocks are walls. Guards carry flashlights: the yellow striped beam shows everything a guard can see, straight ahead until a wall.
   - Red dashed tiles are lasers.
   - Labeled rooms (Lobby, Office, Server Room, Vault Hall, Loading Bay) matter for some clues.
   - Special tiles: Server, Vault Door, and the Getaway van at the edge.
3. **Know your crew.** Each member has one personal rule, printed on their card:
   - **BYTE, the Hacker:** stands next to a Server.
   - **TANK, the Muscle:** stands next to the Vault Door.
   - **WHEELS, the Driver:** stands on a Getaway tile.
   - **MOLE, the Inside Man:** stands in a room that has a guard in it, but out of that guard's sight.
   - **HAWK, the Lookout** (weekends only): has a clear straight view of the Vault Door (same row or column, nothing in between) without standing right beside it.
4. **House rules apply to everyone:**
   - Nobody stands in a flashlight beam.
   - Nobody stands on a laser.
   - Crew members spread out: no two of them on side-by-side tiles.
   - One person per tile, floor tiles only.
5. **Read today's clues**, such as "WHEELS is somewhere north of TANK" or "BYTE and MOLE share a room." Tap a clue to cross it off once you've used it. Long-press or right-click a tile to mark it with an ✕.
6. **Drag or tap** crew members onto tiles. When all are placed, tap **EXECUTE**.
7. **Watch the job.** A clean plan gets a getaway. If the alarm goes off, the playback shows who got caught and why, and you can adjust and try again. Each alarm counts against your result.
8. **Debrief.** Your result card shows your rank for the day, your time, your streak, and how the rest of the crew did. Optionally share your result to the pinned debrief thread.

**Stuck?** Tap **Ask MOLE for a tip** to rule out tiles. Tips count like an alarm on your result.

### Daily rhythm

| Day | Blueprint | Crew | What changes |
|---|---|---|---|
| Mon | 6×6 | 3 | Warm-up, simple clues |
| Tue | 6×6 | 4 | MOLE joins |
| Wed | 7×7 | 4 | More rooms |
| Thu | 7×7 | 4 | Lasers appear |
| Fri | 7×7 | 4 | Relationship clues ("north of", "exactly 3 steps from") |
| Sat | 8×8 | 5 | HAWK joins |
| Sun | 8×8 | 5 | The big job |

Older vaults stay playable from their posts. Only the current day's vault counts toward your streak.

---

## For moderators: setup and configuration

1. **Install** the app on your subreddit from its app page on developers.reddit.com.
2. On install, the app **creates today's vault post** and pins a Crew Debrief comment on it.
3. A new vault is posted **every day at 00:05 UTC** automatically. Nothing else is needed.
4. **Moderator menu actions** (in the subreddit's ⋯ menu):
   - **The Vault: post today's vault.** Creates today's post if the automatic one is missing. It never creates duplicates.
   - **The Vault: post a bonus vault.** Creates an extra practice vault, useful for events or demos.
5. **Recommended:** create post flairs named "Daily Vault" and "Community Vault" so players can filter.
6. **User flair:** players opt in from their result card. The app only sets flair for players who opt in, and it replaces their flair text in this subreddit only.
7. **Player-built vaults** are posted as the player (once the app is approved for user actions) with a "Community Vault" title prefix. They can be reported and removed like any post. Removing the post deletes the vault's data.

---

## Privacy and data

- Stored per player: Reddit user ID and username (for leaderboards), streak counts, rank, flair opt-in, and per-vault attempt records (alarms, time, tips).
- Not stored: anything you type (the app has no free-text inputs), comment text, or any data from outside Reddit.
- Player records expire 35 days after a player's last activity. Leaderboards and attempt records expire 30 days after the last activity on that vault. Deleting a post deletes its vault data immediately.
- The app never posts, comments, subscribes or changes flair without you tapping a button that says exactly what will happen.

---

## For developers

Built with **Devvit Web** (Reddit's Developer Platform) using the official React template: React 19, Tailwind 4, Vite, Hono, TypeScript.

### Requirements

- Node.js **24.18 or newer** (the template's `package.json` requires `>=24`)
- A Reddit account connected at developers.reddit.com

### Commands

| Command | What it does |
|---|---|
| `npm install` | Install dependencies |
| `npm run login` | Log the Devvit CLI into Reddit (opens a browser) |
| `npm run dev` | Start a playtest on your test subreddit with live reload |
| `npm run build` | Build client and server |
| `npm run test:engine` | Run puzzle engine unit tests (Vitest) |
| `npm run test:types` | Type-check all projects |
| `npm run lint` | Lint |
| `npm run deploy` | Type-check, lint, and upload a new version (stays private/unpublished) |

> **Do not run `npm run launch` or `devvit publish` during the hackathon.** The rules ask entrants not to submit apps for publishing.

### Project layout

```
src/
  shared/engine/   Pure TypeScript puzzle engine: generator, solver, validator, clue text
  shared/          API types, constants, date helpers
  server/          Hono server: /api/* for the client, /internal/* for scheduler, triggers, menu
  client/          splash.html (inline feed view), game.html (expanded game)
devvit.json        Devvit configuration: entrypoints, permissions, scheduler, triggers, menu
```

See `PRD.md` for the product spec, `IMPLEMENTATION.md` for the build plan, and `CLAUDE.md` for coding-agent instructions.

### Hackathon submission

Built for **Reddit's Game of the Day Hackathon** (Nov 11 to Dec 8, 2026). This project was created new during the submission period.

- App listing: `https://developers.reddit.com/apps/<app-name>`
- Demo subreddit and post: `https://www.reddit.com/r/<demo-subreddit>/comments/<post-id>`
- Demo video (under 1 minute): `<link>`

### Credits

All art, characters, names and puzzles are original to this project. Fonts are used under the SIL Open Font License.
