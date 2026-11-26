# Architecture Research

**Domain:** Browser-based, camera-counted daily habit game (on-device pose rep counting + server-authoritative gamified economy, decay, leaderboards, friends)
**Researched:** 2026-11-26
**Confidence:** MEDIUM-HIGH (MediaPipe web API and Postgres/Supabase security facts verified against official docs; the rep-counting heuristics and the anti-cheat limits are domain judgment, to be validated by a spike with real recordings)

## The One Idea That Shapes Everything

The camera count is computed **on the user's device and cannot be verified by the server**. Everything else (coins, bonuses, decay, ranks, the once-per-day rule) is derived data the server can and must own. So the architecture is a **thin untrusted measurement edge** (pose pipeline + rep state machine) feeding a **single authoritative server core** that treats the rep count as an untrusted claim, bounds it with plausibility checks, and computes every consequence itself.

Rule of thumb for every piece of logic:

- Needs the camera or must feel instant (60 fps feedback, animation) -> client.
- Changes money, ranking, ownership, or "what day it is" -> server, inside one DB transaction.
- Client may *preview* server rules for UX, never *decide* them.

## Standard Architecture

### System Overview

```
┌──────────────────────────────────────────────────────────────────────┐
│                      CLIENT (browser, untrusted)                      │
├──────────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌───────────┐  ┌────────────┐   │
│  │ Camera +     │→ │ Rep counter  │→ │ Attempt   │  │ UI screens │   │
│  │ Pose runtime │  │ state machine│  │ recorder  │  │ Home/Gym/  │   │
│  │ (MediaPipe)  │  │ (pure fn)    │  │ + outbox  │  │ Shop/Rank  │   │
│  └──────────────┘  └──────────────┘  └─────┬─────┘  └─────┬──────┘   │
│                                            │ rep timestamps │ reads   │
├────────────────────────────────────────────┼────────────────┼────────┤
│                  SERVER API  (commands = RPC / route handlers)        │
│   start_attempt · finish_attempt · buy_machine · move_machine         │
│   send/accept_friend_request · get_gym · get_leaderboard              │
├──────────────────────────────────────────────────────────────────────┤
│                     AUTHORITATIVE CORE (one txn per command)          │
│  ┌───────────┐ ┌───────────┐ ┌────────────┐ ┌────────┐ ┌───────────┐ │
│  │ Day clock │ │ Plausibil.│ │ Economy    │ │ Decay  │ │ Medals    │ │
│  │ (user tz) │ │ validator │ │ (bonuses + │ │ engine │ │ evaluator │ │
│  │           │ │           │ │  ledger)   │ │(cursor)│ │           │ │
│  └───────────┘ └───────────┘ └────────────┘ └────────┘ └───────────┘ │
├──────────────────────────────────────────────────────────────────────┤
│                          DATA (relational, Postgres)                  │
│ profiles · attempts · coin_ledger · machines · user_medals ·          │
│ friendships · weekly_scores · catalogs (machine_types, medal_defs)    │
└──────────────────────────────────────────────────────────────────────┘
        ▲ scheduled: decay sweep (idempotent), stale-attempt finalizer
```

### Component Responsibilities

| Component | Lives | Responsibility | Typical Implementation |
|-----------|-------|----------------|------------------------|
| Camera + pose runtime | Client | getUserMedia stream, run pose model per frame, output normalized landmarks + timestamps | MediaPipe Tasks Vision `PoseLandmarker`, `runningMode: "VIDEO"`, `numPoses: 1`, `lite` model, GPU delegate, driven by `requestAnimationFrame` (this is the documented live-camera web pattern) |
| Rep counter | Client | Turn a landmark stream into `rep` / `lost_frame` / `inactive` events; owns the 5-second close rule and "left the frame" rule | Pure function `step(state, frame, tMs) -> {state, events}` with no DOM/MediaPipe imports, so it is unit-testable against recorded landmark traces |
| Attempt recorder + outbox | Client | Holds rep timestamps (ms offset from server-confirmed start), persists them locally (IndexedDB/localStorage), retries `finish_attempt` until acknowledged | Small state machine: `idle -> positioning -> counting -> closing -> submitting -> done` |
| Day clock | Server | Decides "which day is it for this user" from **DB time + stored IANA tz**; never trusts client clock | `(now() at time zone profile.tz)::date` in SQL |
| Attempt gate | Server | Enforces once per day; creates the day's attempt row at *start* so a refresh/relaunch cannot buy a retry | `UNIQUE (user_id, day)` constraint on `attempts`, `INSERT` at `start_attempt` |
| Plausibility validator | Server | Bounds the untrusted rep claim (elapsed time, rep rate, inter-rep gaps, 5 s rule consistency) | Pure function over `(started_at, now, rep_offsets_ms[])` |
| Economy | Server | Base coins + additive bonuses, coin ledger, balance, weekly points, purchases | One transactional command per mutation, row-locked profile |
| Decay engine | Server | Advances machine states for missed days; restores on training; materializes `gym_value` | Idempotent `advance_decay(user, up_to_day)` with a per-user cursor, called lazily on read/submit and by a sweep |
| Medal evaluator | Server | Awards milestone medals after each attempt | Generic criteria table (`kind`, `threshold`), `INSERT ... ON CONFLICT DO NOTHING` |
| Leaderboards | Server | Two rankings, global + friends filter, caller's own rank | Indexed cached columns (`gym_value`, `weekly_scores.points`), `COUNT(*)` for own rank |
| Friendships | Server | Request / accept / list; friend-set filter for rankings | `friendships(requester, addressee, status)` with unordered-pair unique index |
| Catalog | Server data, client cache | Machine types + prices, medal definitions | Seeded tables via migrations; price **snapshotted** onto each owned machine |
| Reward animation | Client | Plays total -> each bonus -> coins from a **server-returned breakdown** | Pure presentation over the response payload |

## Recommended Project Structure

Stack is decided in STACK.md; this layout is framework-neutral TypeScript and maps onto Next.js/Vite + Postgres (e.g. Supabase RPC) equally.

```
src/
├── domain/                  # PURE logic, zero I/O, shared types
│   ├── rep-counter/         # step(), thresholds, angle math, smoothing  (client-only use)
│   ├── economy-preview/     # optional: bonus preview for UI copy (NEVER authoritative)
│   └── types.ts             # AttemptResult, BonusLine, MachineState, etc.
├── features/
│   ├── attempt/             # camera hook, pose loop, recorder, outbox, Push! screen
│   ├── reward/              # animation driven by server breakdown
│   ├── gym/                 # My Gym view, placement/drag, trophy wall
│   ├── shop/
│   ├── ranking/             # two lists + friends toggle + request UI
│   └── friends/
├── lib/
│   ├── api/                 # thin typed wrappers over server commands/queries
│   └── pose/                # MediaPipe loader (self-hosted wasm + model files)
server/ (or supabase/migrations + functions)
├── schema/                  # tables, constraints, indexes, RLS
├── commands/                # start_attempt, finish_attempt, buy_machine, move_machine, friend ops
├── decay/                   # advance_decay + sweep job
├── catalog/                 # seed: machine_types, medal_defs, bonus config
└── tests/                   # rule tests incl. concurrency + decay table-driven
fixtures/
└── landmark-traces/         # recorded real push-ups + negatives (squat, wave, half-reps)
```

### Structure Rationale

- **`domain/rep-counter` pure and separate from MediaPipe:** the highest-risk component must be testable in CI by replaying recorded landmark JSON, not by doing push-ups in front of a webcam for every tweak.
- **Authoritative rules in exactly one place on the server:** two implementations of the bonus math (client + server) drift; the client only renders what the server returned.
- **`fixtures/landmark-traces`:** a recorder/debug mode in the app that dumps landmark traces makes this possible; it is the single best investment for counting accuracy.

## Architectural Patterns

### Pattern 1: Measurement edge + authoritative core ("untrusted claim, server-derived consequences")

**What:** The client sends only a *claim* (`rep_offsets_ms[]`, `end_reason`). The server validates and computes bonuses, coins, medals, rank and returns a complete result object. The client never sends coins, bonuses, or "day".
**When to use:** Always here; it is the integrity constraint in PROJECT.md.
**Trade-offs:** The claimed rep count itself remains forgeable by a determined user (no server can verify on-device vision without the video). Plausibility bounds + social context (friends) + review flags are the realistic ceiling for v1. Do not upload video (privacy, cost, and still not a proof).

```typescript
// Client -> server: a claim, nothing derived
await api.finishAttempt({ attemptId, repOffsetsMs: [812, 1630, 2480 /* ... */], endReason: "idle_5s" });

// Server -> client: everything derived, ready to animate
type AttemptResult = {
  pushups: number;
  breakdown: { type: "above_average" | "streak" | "record"; pct: number; coins: number }[];
  baseCoins: number; totalCoins: number; // totalCoins === baseCoins + sum(breakdown.coins)
  newBalance: number; streak: number; weeklyPoints: number;
  medalsAwarded: string[]; rank: { weekly: number; gymValue: number };
};
```

### Pattern 2: Claim-the-slot-at-start, finalize-at-end (once-per-day)

**What:** `start_attempt` inserts the day's attempt row (`status='open'`, `started_at=now()`) guarded by `UNIQUE (user_id, day)`. A second call returns "already used" (409). `finish_attempt` is idempotent by `attempt_id` (a retried submit returns the stored result).
**When to use:** Always. A read-then-write check ("has an attempt today?") races and is bypassable; the DB constraint is the real gate.
**Trade-offs:** Consuming the slot at start means a crash mid-attempt costs the day. Mitigate with a local outbox (rep timestamps survive tab close; submit allowed within a grace window, e.g. 10-15 min) and a stale-attempt finalizer that closes abandoned `open` attempts at 0 reps (or last checkpoint) after the window.

```sql
-- authoritative day + gate
insert into attempts (user_id, day, status, started_at)
values (auth.uid(), (now() at time zone p.tz)::date, 'open', now());
-- violates unique (user_id, day) => "already used today"
```

### Pattern 3: Plausibility validation of the untrusted count

**What:** Cheap, explainable checks using server time and the submitted rep offsets: last rep offset <= `now - started_at` (+ slack); minimum inter-rep interval (e.g. >= ~0.35 s, tunable); no gap > 5 s + slack *between* reps (the client closes at 5 s, so a longer gap is impossible in an honest run); hard ceiling on attempt duration; first-rep latency bound; absolute rep cap and "> N x personal best" -> `flagged`.
**When to use:** Every `finish_attempt`.
**Trade-offs:** Thresholds too tight punish honest fast users; start generous, log `validation_status` (`ok | clamped | flagged`), and tune from data. Flagged attempts should not feed rankings until reviewed (decide policy; see Open Decisions).

### Pattern 4: Decay as an idempotent cursor-driven state machine (lazy + sweep)

**What:** Store per user `last_attempt_day` and `decay_cursor` (last day already processed). `advance_decay(user, up_to_day)` iterates days `cursor+1 .. up_to_day` and applies one step per *missed* day, then moves the cursor. Safe to call any number of times, from any caller (read path, submit path, cron) because the cursor makes it idempotent.
**Per missed day step:** if some non-broken machine is mid-decay (dimmed/greyish), advance **that** machine one stage (shining -> dimmed -> greyish -> broken); otherwise pick the **most recently bought** shining non-broken machine and dim it. This yields exactly the spec (day 1 dim, day 2 grey, day 3 broken; then the next-most-recent starts on day 4) and is stable if the player buys a new machine mid-streak (the in-progress one finishes its cycle; the new one waits its turn), which a closed-form `f(missed_days, purchase_order)` is not.
**On training day D:** run `advance_decay(user, D-1)` first (breaks that already happened are permanent), then restore all dimmed/greyish machines to shining, set `last_attempt_day = D`, `decay_cursor = D`.
**Why both lazy and sweep:** lazy-on-read makes the owner's own gym exact with no job. But `gym_value` drives a *global leaderboard*; a lapsed player whose machines "should" be broken must not sit in the top 10 until they next log in. A periodic sweep (hourly, per-user local day) calls the same function for users with `today - last_attempt_day >= 3` and updates the cached `gym_value`. Only *breaking* changes gym value (dimmed/greyish still count), so the sweep only has real work every ~3rd missed day per user.
**Trade-offs:** Slightly more state than a pure function; in exchange it is deterministic, testable table-style, and consistent between self-view and leaderboard.

```sql
-- sketch
create function advance_decay(p_user uuid, p_up_to date) returns void ...
  -- for d in (cursor+1 .. p_up_to): if no attempt on d => step one machine
  -- update machines set state=..., broken_at=...; update profiles set decay_cursor=p_up_to,
  --   gym_value=(select coalesce(sum(cost),0) from machines where user_id=p_user and state<>'broken')
```

### Pattern 5: Weekly reset by key rotation, not deletion

**What:** Weekly points are `weekly_scores(user_id, week_start, points)` upserted in the same transaction as the attempt. "Reset to zero for everyone" = the leaderboard queries a new `week_start`. No job, no race at the boundary, history for free (past champions, later).
**Week definition (recommended):** canonical **UTC Monday 00:00**, assigned from the attempt's *server finish time*. Everyone resets at the same instant; the daily attempt stays local-day based. Show a "resets in X" countdown and the reset moment in the user's tz.
**Trade-offs:** An evening attempt in the Americas may land in next UTC week. Accept and display it; using each user's local week makes "current week" ambiguous in the global list.

### Pattern 6: Coin ledger + cached balance, one command per mutation

**What:** Every earn/spend is an append-only `coin_ledger` row (`delta`, `reason`, `attempt_id|machine_id`); `profiles.coins` is the cached balance updated in the same transaction. Purchases use an atomic guarded update (`... set coins = coins - :price where coins >= :price`) plus profile row lock.
**When to use:** Always for anything the rankings depend on; it makes "balance matches animation" and audits (support: "where did my coins go") trivial.
**Rounding rule (important):** compute **each bonus line as its own rounded integer** (`round(pushups * pct)`) and set `total = base + sum(lines)`. Never round the sum separately, or the animated line items will not add up to the total.

### Pattern 7: Client writes only through commands; RLS on reads

**What:** No direct table writes from the browser. Tables have RLS enabled with read policies only (own rows; friends' limited fields via views); all mutations go through server commands. If using Supabase RPC: `SECURITY DEFINER` functions bypass RLS and Postgres grants `EXECUTE` to `PUBLIC` by default, so **explicitly `REVOKE EXECUTE ... FROM anon, public`** on internal/privileged functions, set `search_path = ''`, and keep helper functions in a non-exposed `private` schema (official Supabase advisor/guidance).
**Trade-offs:** More ceremony than "just insert from the client", but it is the only way the once-per-day and economy rules mean anything.

## The Pose Pipeline and Rep State Machine (client)

```
getUserMedia (front/back cam, HTTPS)
   -> <video playsinline muted>  (iOS Safari requirement)
   -> rAF loop: if video.currentTime changed -> poseLandmarker.detectForVideo(video, performance.now())
   -> landmarks (2D normalized + visibility) [+ worldLandmarks]
   -> quality gate (visibility, body-in-frame, roughly horizontal torso)
   -> signal: elbow angle (shoulder-elbow-wrist) averaged L/R, EMA-smoothed
   -> hysteresis state machine:  UP --(angle < DOWN_T)--> DOWN --(angle > UP_T)--> UP  => rep++
   -> events: rep(t) | frame_lost | idle(5s)  -> attempt recorder
```

Design decisions:

- **Timestamps, not frame counts.** Phone frame rate varies (15-30 fps under load); the 5 s rule and rep timestamps use milliseconds from a monotonic clock.
- **Hysteresis (two thresholds), not one.** Prevents jitter double-counting. Typical starting point: down < ~100 deg, up > ~155 deg elbow angle, tuned on recordings. Add a minimum-depth/min-duration sanity so arm waves and squats do not count; gate on torso roughly horizontal (shoulder-hip-ankle line) and landmark visibility.
- **Pre-attempt "positioning" phase.** Before `start_attempt` fires the 5 s inactivity clock, require the user to be framed and in plank pose; show a framing guide. Otherwise "5 s with no push-up" kills attempts while the user is still getting down. (Spec detail to confirm: inactivity timer starts after pose is detected in position, or after first rep.)
- **Frame-lost rule:** no pose or low visibility for > ~1-2 s = "left the frame" -> close attempt (distinct from the 5 s idle rule).
- **Keep the pose loop out of React state.** Per-frame `setState` causes render storms; drive the loop and canvas overlay via refs, and push only low-frequency state (rep count, phase) into UI state.
- **Wake Lock + camera constraints:** request a screen wake lock during the attempt so the phone does not sleep; request a modest resolution (e.g. 640x480) - pose models resize internally and higher resolution only costs battery/frame rate.
- **Self-host the MediaPipe wasm and model files and pin the version.** The docs' example pulls the wasm from jsdelivr `@latest`; for a product, an unpinned CDN is both a reliability and a supply-chain risk.
- **Model choice:** start with `pose_landmarker_lite` (official alternatives: `full`, `heavy`); measure on a low-end Android and an older iPhone before escalating.
- **Main thread first, worker later.** The documented web pattern is a main-thread rAF loop; move to a worker only if profiling shows UI jank.
- **Replay-testable:** a debug/record mode dumps `{t, landmarks}` frames; CI replays fixtures (real push-ups, half reps, squats, arm waves, someone walking by) through `step()` and asserts counts.

## Data Model (essentials)

| Table | Key columns / constraints | Notes |
|-------|--------------------------|-------|
| `profiles` | `id (=auth uid)`, `handle` (unique), `tz`, `coins`, `best`, `streak`, `last_attempt_day`, `decay_cursor`, `gym_value`, `tz_changed_at` | `gym_value` is a cached derived column, updated on buy and on break |
| `attempts` | `id`, `user_id`, `day`, **`UNIQUE(user_id, day)`**, `status (open/final/abandoned)`, `started_at`, `finished_at`, `pushups`, `rep_offsets_ms` (or compact), `bonuses jsonb`, `coins_earned`, `validation_status` | Store the raw claim for later review/tuning |
| `coin_ledger` | `user_id`, `delta`, `reason`, `ref_id`, `created_at` | Append-only |
| `machine_types` | `id`, `name`, `price`, `sprite` | Catalog (seeded) |
| `machines` | `id`, `user_id`, `type_id`, **`cost` (snapshot)**, `state (shining/dimmed/greyish/broken)`, `x`, `y`, `bought_at`, `broken_at` | Decay order = `bought_at desc` |
| `medal_defs` / `user_medals` | defs: `kind (streak/single/total)`, `threshold`; user: `UNIQUE(user_id, medal_id)`, `earned_at` | Wall slots derived by client from the earned list; no stored positions |
| `friendships` | `requester`, `addressee`, `status`, unique **unordered pair** (`least/greatest` index) | Accept allowed only for the addressee |
| `weekly_scores` | `PK(user_id, week_start)`, `points` | Index `(week_start, points desc)` |

## Data Flow

### Daily attempt (the critical path)

```
[Tap Push!]
   │ 1. GET today-status ──────────────► day (server tz math), used? ──► button state
   │ 2. start_attempt ─────────────────► INSERT attempts(open) UNIQUE(user,day)  ── 409 if used
   │ 3. positioning → counting (client only: pose → rep SM → rep_offsets_ms[])
   │ 4. close (5 s idle / left frame) → persist claim to local outbox
   │ 5. finish_attempt(attempt_id, rep_offsets_ms, end_reason)
   │        ┌────────────── ONE TRANSACTION (profile row locked) ──────────────┐
   │        │ validate plausibility → advance_decay(D-1) → restore dim/grey    │
   │        │ → streak/best/average → bonus lines → coins + ledger             │
   │        │ → weekly_scores upsert → medals → gym_value → ranks              │
   │        └───────────────────────────────────────────────────────────────────┘
   ◄ 6. AttemptResult (breakdown, total, balance, medals, ranks) → reward animation
```

### Purchase / placement

```
[Buy] → buy_machine(type, x, y) → txn: lock profile; coins >= price; insert machine (cost snapshot,
        bought_at=now); ledger −price; gym_value += price → returns gym + new rank
[Move] → move_machine(id, x, y) → validates ownership + bounds only (placement is cosmetic)
```

### Reading the gym / leaderboards

```
get_gym → advance_decay(self, today−1) (lazy, cheap, usually no-op) → machines + medals + coins
get_leaderboard(kind, scope) →
   kind=gym   : top 10 by profiles.gym_value (+ own rank via COUNT where gym_value > mine)
   kind=weekly: top 10 by weekly_scores.points for current UTC week_start (+ own rank)
   scope=friends: same queries filtered to {accepted friends} ∪ {self}
   deterministic tie-break (earlier reached score, then user id)
```

### Where each rule lives

| Rule | Client | Server | Why |
|------|:------:|:------:|-----|
| Pose inference, rep detection, 5 s / left-frame close | **owns** | ignores mechanism, validates *result* | Needs camera; unverifiable by server |
| "Which day is it", once-per-day | never | **owns** (DB clock + tz + UNIQUE) | Client clock/UI is bypassable |
| Rep-claim plausibility | - | **owns** | Only defense against a forged claim |
| Bonuses, coins, balance, ledger | animation only | **owns** | Rankings depend on it |
| Streak, average, personal record | display | **owns** | Derived from history |
| Purchase, price, balance check | UI hint | **owns** | Atomic with balance |
| Machine position | drag UX | validates ownership/bounds | Cosmetic, low risk |
| Decay and broken-forever | display state only | **owns** | Affects ranking value |
| Medals | wall layout | **owns** award | Must not be forgeable |
| Rankings, weekly reset | render | **owns** | Trust |
| Friends | UI | **owns** (addressee-only accept) | Authorization |

## Scaling Considerations

| Scale | Architecture Adjustments |
|-------|--------------------------|
| 0-1k users | Single Postgres, direct indexed queries, `COUNT(*)` for own rank, hourly sweep over lapsed users; no cache, no websockets (refetch ranks from the command response) |
| 1k-100k users | Add partial index for the sweep (`last_attempt_day` where machines exist); cache top-10 per scope for 30-60 s; friends filter via indexed friend-id array/join; batch sweep |
| 100k+ users | Redis sorted sets or periodic materialized rank snapshots for global lists; keep Postgres as source of truth; the per-frame pose work is already free (on-device) |

### Scaling Priorities

1. **First bottleneck:** own-rank `COUNT(*)` on big leaderboards -> composite indexes, then cached snapshots.
2. **Second bottleneck:** the decay sweep over all users -> restrict to users with a pending break (`today - last_attempt_day >= 3` and not yet processed).
3. Pose compute never scales with users; it scales with *device* quality - that is the real "performance" risk (low-end phones).

## Anti-Patterns

### Anti-Pattern 1: Client computes or submits coins/bonuses
**What people do:** Compute the reward in the browser and POST the total (or POST "I did X and earned Y").
**Why it's wrong:** Any user can edit the request; rankings stop measuring training (PROJECT.md fairness constraint).
**Do this instead:** Send only the rep claim; return a server-derived `AttemptResult` and animate that.

### Anti-Pattern 2: "Once per day" enforced by UI or read-then-write
**What people do:** Disable the button / check "attempt exists today?" before inserting.
**Why it's wrong:** Races (two tabs), refresh retries, clock changes.
**Do this instead:** `UNIQUE(user_id, day)`, day derived from DB time and stored tz, slot claimed at start; restrict tz changes (e.g. once per 7 days) so tz can't be flipped to farm a second attempt.

### Anti-Pattern 3: Decay only in a cron job (or only in the UI)
**What people do:** Nightly job flips states; or the front-end shows "dimmed" from dates without persisting.
**Why it's wrong:** Missed/double runs corrupt state; the owner sees stale data until the job runs; leaderboard disagrees with the gym screen.
**Do this instead:** Cursor-based idempotent `advance_decay` callable from the read path, submit path, and sweep.

### Anti-Pattern 4: Pure closed-form decay `f(missed_days)` over purchase order
**What people do:** Derive state from `last_attempt` and machine order on every read.
**Why it's wrong:** Buying a machine mid-streak reshuffles who is decaying (un-dims one, dims another); "broken forever" has no persistent record; leaderboard needs a per-user recompute.
**Do this instead:** Persisted per-machine state advanced by the cursor model (Pattern 4).

### Anti-Pattern 5: Resetting the week by deleting/zeroing rows
**What people do:** Cron at Monday 00:00 `UPDATE ... SET points = 0`.
**Why it's wrong:** Boundary races, failed-job states, lost history.
**Do this instead:** Key by `week_start`; the new week simply has no rows yet.

### Anti-Pattern 6: Balance as a bare number
**What people do:** `coins` column modified in several places.
**Why it's wrong:** Drift, double-spend under concurrency, no audit.
**Do this instead:** Ledger + guarded atomic update in the command transaction.

### Anti-Pattern 7: Rendering the pose loop through React state / unpinned CDN model
**What people do:** `setState` per frame; load MediaPipe wasm from `@latest`.
**Why it's wrong:** Jank and dropped frames on mid-range phones; silent breakage on upstream release.
**Do this instead:** Refs + canvas for per-frame work; self-hosted, version-pinned assets.

### Anti-Pattern 8: Uploading video to verify counts
**What people do:** Stream or store camera footage for "verification".
**Why it's wrong:** Privacy/regulatory burden and cost, for a check you still cannot fully automate.
**Do this instead:** On-device only. If disputes matter later, store a compact landmark trace, not video.

## Integration Points

### External Services

| Service | Integration Pattern | Notes |
|---------|---------------------|-------|
| MediaPipe Tasks Vision (`@mediapipe/tasks-vision`) | npm dependency; self-host wasm + `.task` model; `PoseLandmarker.createFromOptions` | Verified in official docs: `runningMode: "VIDEO"`, `detectForVideo(video, ts)` with timestamps strictly increasing, rAF loop with `currentTime` change guard; web has `IMAGE`/`VIDEO` only (no `LIVE_STREAM`) |
| Managed auth | Email magic link / OAuth; `profiles.id = auth uid` | Accounts are required (friends, rankings, server-side once-per-day) |
| Scheduler | Postgres `pg_cron` (e.g. Supabase Cron: `cron.schedule(name, cron_expr, sql)`) or the host's cron hitting a protected endpoint | Only for the decay sweep and stale-attempt finalizer; correctness must not depend on it |
| Browser APIs | `getUserMedia` (HTTPS only), Screen Wake Lock, IndexedDB/localStorage | Test on iOS Safari and a low-end Android early |

### Internal Boundaries

| Boundary | Communication | Notes |
|----------|---------------|-------|
| Pose runtime -> Rep counter | Direct function call per frame | Rep counter must not import MediaPipe types beyond a plain `Landmark[]` |
| Attempt recorder -> Server | `start_attempt` / `finish_attempt` commands; idempotent by `attempt_id` | Outbox retries; server returns stored result on repeat |
| UI -> Server | Typed API wrapper; commands for writes, RLS-protected reads | No direct table writes |
| Commands -> Decay / Economy / Medals | In-process calls within the same DB transaction | Never split across requests; atomicity is the point |
| Leaderboards <- friendships | Query-time filter by accepted friend set | Friends exposure limited to handle + two numbers (no public profiles) |

## Build Order (dependency-driven; informs roadmap phases)

1. **Foundations (auth, schema, RLS/command skeleton, catalogs seed, deploy over HTTPS).** Everything server-side depends on it; HTTPS is also a hard requirement for the camera.
2. **Pose + rep-counter spike (parallel with 1; pure client).** Highest technical risk and independent of the backend. Deliver: recorder/debug mode, landmark fixtures, `step()` with tests, accuracy on real devices. Do not build the economy on top of an unproven counter. This phase most deserves a deeper research flag.
3. **Attempt lifecycle:** day clock, `start_attempt`/`finish_attempt`, once-per-day constraint, plausibility validator, outbox/retry, stale-attempt finalizer. Needs 1 and 2.
4. **Economy + reward:** bonus config, streak/average/record, ledger, weekly_scores upsert, `AttemptResult`, animation. Needs 3.
5. **Gym:** shop, `buy_machine`, placement/move, `gym_value`. Needs 4 (coins to spend).
6. **Decay:** cursor, `advance_decay`, restore-on-train, broken-forever, `gym_value` maintenance, sweep. Needs 3 (attempt history) and 5 (machines). Heavily table-driven tests.
7. **Medals + wall:** generic criteria evaluator inside `finish_attempt`; wall layout. Needs 3-4 (can slot earlier; low risk).
8. **Leaderboards (global first):** gym-value and weekly lists, own rank, UTC week key. Needs 4, 5, 6 (value must be decay-correct).
9. **Friends + friends filter:** requests/accept, friends-only toggle, rank refresh after actions. Needs 8 (a filter over it) and auth.
10. **Hardening:** flagging/review path, rate limits (friend requests, tz changes), observability on validation rejections, sweep monitoring.

Why this order: the pose spike de-risks the premise; the attempt+economy core must be authoritative before any ranking exists (never retrofit server authority); decay precedes leaderboards because gym value is only trustworthy once decay is materialized; friends are a filter on rankings, so they come last and can ship after a global-only release.

## Open Decisions (to resolve in requirements/phase planning)

| Decision | Recommendation | Why it matters |
|----------|----------------|----------------|
| Definition of "day" | User local day via stored IANA tz; tz change limited (e.g. 1 per 7 days) | UTC day is simpler but puts midnight at 4-5 pm on the US west coast |
| Week boundary | UTC Monday 00:00 by server finish time | Same reset instant for all; show countdown |
| When the 5 s timer starts | After in-position detection / first rep, with a separate positioning phase | Prevents unfair early closes |
| "Above average" definition | Mean of prior *finalized* attempts (exclude today), only after >= N prior attempts | First attempts are trivially "above average" and "record" |
| First-attempt "personal record" | Do not award until >= 2 prior attempts | Avoids a free +50% on day 1 |
| Buying while machines are dimmed | Allow; cursor model handles it (new machine waits its turn) | Must be stated in rules and UI copy |
| Flagged attempts | Earn nothing and are excluded from rankings until reviewed | Fairness vs. false positives |
| Streak bonus shape | Linear per step with a cap | Spec says "+X% per streak step"; uncapped linear still grows unbounded |
| Abandoned open attempt | Finalize at 0 reps after grace window | Slot already consumed at start |

## Sources

- MediaPipe Pose Landmarker (Web) official docs via Context7 (`/websites/developers_google_edge_mediapipe`): `runningMode` IMAGE/VIDEO on web, `detectForVideo` with monotonic timestamps, rAF live-camera pattern, `numPoses`, confidence options, `lite`/`full`/`heavy` model files - HIGH
- Supabase docs via Context7 (`/websites/supabase`): `cron.schedule` for pg_cron jobs; `SECURITY DEFINER` bypasses RLS and `EXECUTE` defaults to `PUBLIC`/`anon` (advisors guidance: revoke, private schema, `search_path = ''`) - HIGH
- Web search on client-reported-score trust models (practitioner posts, e.g. dev.to "Don't trust the score", bugnet.io leaderboard cheating guides): consensus that client-submitted scores are untrusted input; range checks, rate limits and anomaly flags are the practical baseline; replay is strongest but impossible for camera-derived reps - LOW-MEDIUM (vendor/blog sources, consistent with each other)
- Rep-counting thresholds, wake-lock and iOS Safari notes, decay cursor model, UTC-week and ledger patterns: domain judgment; validate in the pose spike and phase planning - MEDIUM

---
*Architecture research for: camera-counted daily push-up habit game with gamified economy*
*Researched: 2026-11-26*
