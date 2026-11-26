# Project Research Summary

**Project:** PushGym (working title)
**Domain:** Browser-only, camera-counted daily push-up habit game (one server-enforced attempt per day, on-device pose counting, coin economy with additive bonuses, a decaying placeable gym, medals, friends, global and friends leaderboards with weekly reset)
**Researched:** 2026-11-26
**Confidence:** MEDIUM overall (MEDIUM-HIGH on stack and server design, MEDIUM on counting accuracy and mobile camera behaviour, LOW-MEDIUM on retention and punishment design)

## Executive Summary

PushGym is a camera-based habit app with a game economy on top. Experts building this kind of product split it into two halves: a thin, untrusted measurement edge (the phone counts reps) and an authoritative server core (the server owns the day, the coins, the decay, the ranks and the once-per-day rule). The camera count cannot be verified by the server, so the design goal is not cheat-proofing. It is making the count an untrusted claim, bounding it with plausibility checks, and deriving every consequence on the server inside one database transaction per command.

The recommended build is one TypeScript codebase: Next.js 16 (App Router) on Vercel for UI and server commands, Supabase used only as managed Postgres and Auth, Drizzle ORM for transactional writes, MediaPipe Tasks Vision `PoseLandmarker` (self-hosted, version-pinned) for pose on the main thread, a hand-written pure rep-counter state machine, and PixiJS 8 for the gym scene. Ranking, decay and the day boundary are computed from stored dates and an idempotent cursor, not from cron jobs. Weekly reset is a key (`week_start`), not a deletion.

The main risks are, in order: (1) the counting accuracy on real phones and real camera placements, which is the product's core promise and has no public benchmark; (2) spec traps in PROJECT.md that cause lost attempts, off-by-one decay and cheap-machine exploits if not resolved before schema freeze; (3) integrity holes, where any client-computed coin, streak or count becomes cheatable. The mitigation is a counting spike with a replay corpus that runs before any economy is built, a non-consuming camera-check mode, a server-side attempt session with plausibility bounds, and a decay written as a case table before code.

## Key Findings

### Recommended Stack (STACK.md)

- **Next.js 16.4.6 + React 19.3.1 on Vercel:** one deploy for UI and trusted server code. Use `proxy.ts`, not `middleware.ts`. Vercel Hobby is non-commercial only.
- **Supabase (Postgres + Auth), `@supabase/supabase-js` 2.119.2, `@supabase/ssr` 0.12.7:** Postgres and email or OAuth auth only. RLS on every table with no client policies. Browsers never write game tables.
- **Drizzle ORM 0.45.4, drizzle-kit 0.31.11, postgres.js 4.1.1:** all game writes run as transactions. Use the transaction pooler with `prepare: false`. Do not adopt the 1.0 RC line.
- **@mediapipe/tasks-vision 1.2.3 (exact pin):** `PoseLandmarker` with `runningMode: "VIDEO"`, `numPoses: 1`, `full` model by default and `lite` as fallback. Self-host wasm and model files. Never hot-link `@latest`; never use the deprecated `@mediapipe/pose`.
- **PixiJS 8.23.0 + @pixi/react 9.0.0:** gym scene with drag, tint and filter states. Client-only. Fall back to DOM/CSS grid if the gym stays flat.
- **Zod 4.6.7:** validate every server input.
- **Tooling:** TypeScript pinned to 6.0.x, Vitest 5.1.2 (domain rules and rep-counter replay), Playwright 1.65.1 (fake-camera Chromium; real iOS Safari on device), Biome 2.6.9, Supabase CLI for local Postgres tests.
- **Requirements:** wasm must match the JS bundle version exactly; long immutable cache headers on `/mediapipe/*`; `sb_publishable_` key in the browser, `sb_secret_` on the server only.

### Expected Features (FEATURES.md)

- **Must have (table stakes):** live large rep count with per-rep tick and a "tracking lost" state; pre-attempt framing check that does not consume the attempt; countdown before counting; server-enforced once-per-day with defined day boundary; low-friction sign-in; streak, history and personal best; reward animation whose count-up matches stored coins; four machine states, "while you were away" recap, shop with affordability and confirmation; touch drag placement (snap-to-grid acceptable); both leaderboards with own position pinned and a friends toggle; friend discovery by share link or exact handle (added; not in PROJECT.md); handle moderation; camera privacy statement; weekly reset with last-week result.
- **Should have (differentiators):** decay ladder on the most recent machine; additive bonus stack revealed one at a time; medals on the gym wall; gym-value ranking; position-change feedback; shareable result card as a static image (P2).
- **Defer (v1.x / v2+):** email reminders (iOS web push needs an installed PWA); anti-cheat beyond basics; streak protection of any kind; seasonal content; monetization.
- **Do not build:** manual count entry, streak freezes or paid repair, extra or paid attempts, technique scoring, public profiles, chat or feeds, leagues, login bonus coins decoupled from training, video upload.

### Architecture Approach (ARCHITECTURE.md)

Rule: anything needing the camera or instant feedback is client-side; anything that changes money, ranks, ownership or "what day it is" is server-side in one transaction.

1. **Camera and pose runtime (client):** `getUserMedia` into `<video playsinline muted>`; MediaPipe `detectForVideo` in a `requestVideoFrameCallback` or rAF loop. Keep per-frame work out of React state.
2. **Rep counter (client, pure):** `step(state, landmarks, tMs) -> {state, events}`, no DOM or MediaPipe imports, replay-testable. Owns idle-5s and left-frame rules.
3. **Attempt recorder and outbox (client):** rep timestamps relative to the server-confirmed start; retries `finish` until acknowledged.
4. **Attempt gate and plausibility validator (server):** `start_attempt` inserts with `UNIQUE (user_id, day)`, with `day` computed in Postgres from the stored IANA timezone. `finish_attempt` checks last rep vs elapsed time, minimum inter-rep gap, no gap over 5 s, duration ceiling.
5. **Economy and ledger (server):** integer bonus lines; total is their sum. Append-only `coin_ledger`; cached balance updated in the same transaction.
6. **Decay engine (server):** idempotent `advance_decay(user, up_to_day)` with per-user cursor, called lazily on read and submit and by an hourly sweep. Persists only the irreversible `broken` transition.
7. **Medals (server):** criteria table, `INSERT ... ON CONFLICT DO NOTHING`, inside the finish transaction.
8. **Leaderboards (server):** indexed `gym_value` and `weekly_scores(user_id, week_start, points)`; own rank by `COUNT`; deterministic tie-break; friends filter as a join.
9. **Friendships (server):** unordered-pair unique index; only the addressee accepts.

Patterns: untrusted claim in, server-derived `AttemptResult` out; claim the daily slot at start; weekly reset by key rotation; clients write only through commands.

### Critical Pitfalls (PITFALLS.md)

1. **Counter fails on real setups.** Fixed elbow-angle thresholds break across viewpoints, and the model emits plausible landmarks for hidden joints. Prevent with a viewpoint-robust signal (normalized shoulder displacement; elbow angle only when visible), per-person calibrated range, hysteresis with dwell, a visibility-based framing gate, `numPoses: 1`.
2. **No ground truth.** Prevent with an acceptance contract before coding (for example, at least 95% of labelled sets within plus or minus 1 rep across three placements, two lighting conditions, one low-end Android and one iPhone), a landmark trace recorder, and a replay corpus in CI.
3. **Attempt consumed by infrastructure failures (SPEC).** Prevent with states `OPEN -> ACTIVE -> CLOSED / VOID`, where only a counted rep consumes the day and an expired zero-rep `OPEN` is voided; a non-consuming camera-check mode; checkpoint heartbeats; fault-injection tests.
4. **Day boundary, timezone and DST, plus the timezone-hop exploit.** Pinned IANA timezone with a change cooldown; monotonic local-date rule; minimum real-time gap between attempts; calendar-date arithmetic only; test matrix including `Pacific/Kiritimati`, `Pacific/Pago_Pago`, `Asia/Kolkata`, DST days, and a 23:59 start closing at 00:03.
5. **Decay ambiguity and integrity holes (SPEC).** Off-by-one: `missed = max(0, today - last_attempt - 1)`. Inactive accounts must drop on the leaderboard without logging in. Cheap-machine shield: buying a cheap machine last absorbs the first cycle. Mid-decay purchases and restoration are undefined. Prevent with a decay case table as acceptance tests, one function serving gym and leaderboard, and no client-computed coins, bonuses or streaks.

Also carry forward: integer bonus math with the total as the sum of rounded lines (animation equals stored coins across 1,000 random attempts); rewarded-rep cap of about 100 to 150; no video upload; wake lock with fallback; in-app browser detection for invite links; Safari storage limits; a reminder decision before any punishment mechanic ships.

## Implications for Roadmap

Ten phases. The roadmapper may merge 6 and 7, or 8 and 9.

### Phase 1: Foundations
**Rationale:** Server-side depends on it; the time model and schema constraints are costly to change. HTTPS is required for the camera.
**Delivers:** Next.js on Vercel with HTTPS previews; Supabase auth with first-party cookies; Drizzle schema with `UNIQUE (user_id, day)`, `coin_ledger`, `weekly_scores` keyed by `week_start`, friendships; deny-all RLS; catalog seed; self-hosted pinned MediaPipe assets; timezone model decided and tested.
**Avoids:** Pitfalls 5, 8, 10; Pitfall 18 to be tested later.

### Phase 2: Counting Spike (parallel with Phase 1)
**Rationale:** Highest technical risk and independent of the backend.
**Delivers:** pure `step()` counter with calibrated range and hysteresis; dev-only trace recorder; 30 to 60 real traces (side, diagonal, front; lighting; clothing; half reps; squats and waves as negatives); Vitest replay in CI; device matrix (iPhone Safari, low-end Android Chrome) comparing `lite` vs `full` and GPU vs CPU on p50 and p95; wake lock behaviour; written counting contract.
**Avoids:** Pitfalls 1, 2, 3, 7, 19, 20.
**Gate:** the acceptance contract must pass before Phase 4 starts. If it does not, revisit the model before building further.

### Phase 3: Daily Attempt Lifecycle
**Rationale:** Defines what consumes the day, a product rule, so it precedes reward logic.
**Delivers:** `start_attempt` (creates `OPEN`) and idempotent `finish_attempt`; plausibility validator tuned from traces; outbox with retries; states `OPEN / ACTIVE / CLOSED / VOID` with TTL; non-consuming camera-check mode; checkpoint heartbeats; handling of `track.onended`, `visibilitychange`, `webglcontextlost`; fault-injection tests. The 5 s idle timer starts after the first rep, with a countdown before it.
**Avoids:** Pitfalls 4, 8 (session and nonce), 15.

### Phase 4: Economy and Reward
**Rationale:** Needs a trusted count. Coins and weekly points must be correct before rankings.
**Delivers:** integer bonus functions (average over last N finalized attempts excluding today, no bonus on day 1; record strictly above all-time best and not before 2 prior attempts; capped streak bonus); `coin_ledger` and cached balance; `weekly_scores` upsert; `AttemptResult` breakdown; animation replaying the stored breakdown (skippable after week one); rewarded-rep cap; economy simulation script.
**Avoids:** Pitfalls 9, 12, 17.

### Phase 5: Gym, Shop and Placement
**Rationale:** Needs coins. Machine state and cost snapshot feed decay and gym value, so this data model locks early.
**Delivers:** catalog shop with affordability and confirmation; `buy_machine` as an atomic guarded update under row lock with idempotency key; `move_machine` with ownership and bounds; grid-based placement; `gym_value` maintained on purchase; PixiJS scene (client-only) with touch drag.
**Avoids:** Pitfalls 9 (cost snapshot, no repricing), 11.

### Phase 6: Decay
**Rationale:** Depends on attempts and machines. The spec is most ambiguous here, so the case table comes first.
**Delivers:** decay case table as acceptance tests (missed 0 to 7 days times stacks of 1, 2, 3, 5; mid-decay purchases; restoration gaps); cursor-based idempotent `advance_decay` called lazily and by an hourly sweep; restore-on-train; `broken` persisted once; "what decays tomorrow" hint; "while you were away" recap; written decisions on the shield exploit and purchase-during-decay.
**Avoids:** Pitfalls 6, 14.

### Phase 7: Medals and Gym Wall
**Rationale:** Low risk; cheapest after the Phase 4 streak function is stable.
**Delivers:** medal definitions (consecutive days, single attempt, cumulative); `evaluate_medals` in the finish transaction with unique `(user_id, medal_id)`; backfill path; wall layout.
**Avoids:** Pitfall 13.

### Phase 8: Global Leaderboards
**Rationale:** Must read decay-correct values, so it follows Phases 4 to 6.
**Delivers:** gym-value and weekly rankings for the current `week_start` (UTC Monday 00:00 recommended); top 10 plus own position by indexed count; deterministic tie-break; read-your-writes after attempts and purchases; "resets in" countdown; last-week result line.
**Avoids:** Pitfall 10; ghost leaders.

### Phase 9: Friends and Friends Filter
**Rationale:** A filter over global rankings; can ship after a global-only release.
**Delivers:** handle uniqueness and moderation; share-link and exact-handle discovery; request, accept, decline, remove, block; friends toggle; rate limits; no email exposure.
**Avoids:** Pitfalls 10 (directional queries), 21.

### Phase 10: Hardening and Launch Readiness
**Rationale:** Required before the global board is public.
**Delivers:** anti-cheat signals and flags that exclude attempts from rankings until reviewed; admin void-and-recompute tooling; miscount report with consent; privacy copy; "stop if you feel pain" copy; age and ToS decision; retention instrumentation (D1, D3, D7, D14, D30, return-after-decay); Sentry; custom SMTP; in-app browser detection; reminder channel decision; Supabase Pro before inviting users.
**Avoids:** Pitfalls 8, 14, 16, 17, 18, 22, 23.

### Phase Ordering Rationale

- Counting runs in parallel with Foundations and its gate blocks economy work (risk first).
- Attempt lifecycle precedes economy because the consumption rule defines a day.
- Economy precedes gym (purchases spend coins); gym precedes decay (decay acts on machines); decay precedes rankings (gym value must be correct before ranking).
- Friends come last as a filter.

### Research Flags

- **Phase 2 (Counting spike):** HIGH. No public benchmark; low-end Android data missing. Verify the JMIR placement figures before quoting them.
- **Phase 3 (Attempt lifecycle):** MEDIUM. Void rules and iOS standalone and in-app browser behaviour need device checks.
- **Phase 4 (Economy):** MEDIUM. Needs simulation and beta data.
- **Phase 10 (Anti-cheat, reminders):** MEDIUM. Verification level and legal basis (GDPR, minors) need a decision.
- **Standard patterns (skip research):** Phase 1 (only the timezone decision is needed), Phase 5, Phase 7, Phase 8, Phase 9.

## Decisions to Lock Before Schema Freeze

Recommendations; the user owns the final call.

| Decision | Recommendation | Why |
|---|---|---|
| What consumes the day | Claim at start as `OPEN`; a counted rep moves it to `ACTIVE` (consumes); a zero-rep `OPEN` that expires (about 10 min) becomes `VOID` | Resolves "consume at start" (ARCHITECTURE, STACK) vs "consume on first rep" (PITFALLS) |
| Camera-check mode | Include in v1 | Cheapest fix for most failures; a scope decision not in PROJECT.md |
| Day boundary | Pinned IANA timezone; change cooldown (for example 14 days); minimum real gap between attempts | Blocks the timezone-hop exploit |
| Weekly reset | UTC Monday 00:00 by server finish time | One instant for everyone; PITFALLS suggests local ISO week, but a single instant keeps the global board comparable |
| 5 s idle timer | Starts after the first counted rep, with a countdown before | Avoids early closes |
| Left-frame close | After 2 to 3 s of continuous tracking loss | Pose dropouts otherwise end the day early |
| Rep signal | Calibrated, viewpoint-robust (normalized shoulder displacement); elbow angle only when visible | Tutorial angle thresholds fail across placements |
| Minimum rep interval | About 0.4 s to start; tune from traces | Sources disagree (0.35, 0.4, 0.7 s) |
| Decay target | Most recently bought non-broken machine (PROJECT.md); make the shield exploit an explicit trade-off or change the rule | Trivially gameable as written |
| Decay timing | `missed = max(0, today_local - last_attempt_local - 1)` | Avoids starting every day dimmed |
| Purchase during decay | New machine waits its turn; in-progress cycle finishes | Keeps cursor model deterministic |
| Above-average bonus | Mean of last N finalized attempts (N about 7 to 14), excluding today; none before N prior attempts | No free day-1 bonus |
| Record bonus | Strictly above all-time best; not before 2 prior attempts | No free day-1 bonus |
| Streak bonus | Linear per step, capped | Uncapped growth dominates the economy |
| Rewarded-rep cap | About 100 to 150 for coins; true count still shown | Inflation, cheating blast radius, overexertion |
| Flagged attempts | Earn nothing and are excluded from rankings until reviewed | Fairness over false positives |
| Friend discovery | Share link and exact handle | Friends-only ranking is otherwise empty |
| Reminder channel | Decide in Phase 1; email preferred over iOS web push | Needed before punishment mechanics |
| Hosting | Vercel Pro if commercial; Supabase Pro before inviting users | Hobby terms and Supabase free-tier pausing |

## Confidence Assessment

| Area | Confidence | Notes |
|---|---|---|
| Stack | MEDIUM-HIGH | Versions and APIs verified (npm, Context7, official docs, 2026-11-26). Mobile performance and GPU vs CPU unproven until Phase 2. |
| Features | MEDIUM | Genre patterns consistent; retention figures unverified; accuracy study from a search summary. |
| Architecture | MEDIUM-HIGH | MediaPipe and Supabase facts from official docs; rep heuristics and anti-cheat limits are judgment. |
| Pitfalls | MEDIUM | Time, authority and economy pitfalls well established; counting and iOS findings rest on one study and WebKit threads; retention is practitioner opinion. |

**Overall:** MEDIUM. The server design is solid; the core promise (accurate counting on real phones) is the least proven part and must be validated first.

### Gaps to Address

- **Counting accuracy on real devices:** resolved by the Phase 2 spike and its gate.
- **Low-end Android Pose Landmarker performance:** measure on a real device.
- **iOS Safari GPU delegate:** default to CPU on iOS until verified on real iPhones.
- **Current status of iOS standalone camera bugs:** avoid Home Screen install in v1 unless verified.
- **Isometric art and depth sorting:** decides Pixi vs DOM; decide before Phase 5.
- **Economy values:** need the Phase 4 simulation and beta data.
- **Retention and punishment design:** instrument from the first beta; decide a comeback path before launch.
- **Legal and privacy basis:** minors, GDPR, any keypoint-trace retention; decide before public launch.

## Sources

**Primary (HIGH):** npm registry (2026-11-26); Context7 MediaPipe, Supabase, Drizzle, PixiJS docs; nextjs.org Next 16 notes; official MediaPipe web docs; direct HEAD checks on model and wasm sizes.

**Secondary (MEDIUM):** JMIR mHealth 2026 (verify figures; quoted from a search summary); Duolingo blog; Mobbin streak study; WebKit bugs 215884, 212040, 252465, 185448, 254545, 321693; Supabase pausing and Vercel Hobby docs; caniuse wake lock; Strava integrity coverage; server-authoritative leaderboard practitioner writing.

**Tertiary (LOW):** open-source push-up thresholds (150/70, 160/30 degrees; starting points only); Duolingo "40%" figures (no primary source); practitioner posts on streaks, timezones and punishment design; iOS GPU delegate anecdotes.

---
*Research completed: 2026-11-26*
*Ready for roadmap: yes*
