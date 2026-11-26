# Pitfalls Research

**Domain:** Browser-based, camera-counted push-up habit game (one daily attempt, on-device pose detection, coin economy with additive bonuses, decaying virtual gym, medals, friends, global/friends leaderboards with weekly reset)
**Researched:** 2026-11-26
**Confidence:** MEDIUM overall. Time/day-boundary, server authority and economy pitfalls are well established (HIGH in substance). Rep-counting and iOS Safari findings rest on one 2026 study, WebKit bug threads and MediaPipe docs/issues (MEDIUM). Retention/punishment findings are mostly practitioner writing, not primary studies (LOW-MEDIUM).

**Evidence tags used below:** `[docs]` official docs via Context7 (tier MEDIUM), `[web]` web search results (tier LOW per the confidence classifier; treated as corroborating, not authoritative), `[exp]` established engineering practice / reasoning from the PROJECT.md spec (not independently sourced; verify during phase research).

**How to read this:** Pitfalls are ordered by how likely they are to force a rewrite or kill the product. Items marked **(SPEC)** are traps inside the current PROJECT.md rules themselves, so they should be resolved in requirements/planning, not discovered in code.

---

## Critical Pitfalls

### Pitfall 1: Counting with fixed 2D elbow-angle thresholds and no framing gate

**What goes wrong:**
The counter works on the developer's laptop with a side-on, full-body view and falls apart on the real setup: a phone propped on the floor, facing the user's face or at an oblique angle. The 2D elbow angle seen by the camera changes with viewpoint, hips and legs are out of frame or occluded by the arms, and the model still emits *plausible-looking* landmarks for joints it cannot see. Result: missed reps, phantom reps from head bobbing, and "it counted 3 when I did 20" on day one.

**Why it happens:**
Tutorials (Ultralytics AIGym defaults 145 deg up / 90 deg down; common examples use elbow > 160 / < 90) are written for a clean side view. [web] A 2026 JMIR mHealth study of 12 smartphone setups (3 angles x 4 distances, 22 participants) found push-ups best detected from diagonal views at 90-180 cm (up to 85.7% detection) and worst from the front at 360 cm (20%), with occlusion from angle/distance the stated cause. Even the best configuration was not close to perfect. Pose models also return landmarks with a visibility/presence score; code that checks "landmark exists" rather than "visibility > threshold" counts hallucinated joints. [exp]

**How to avoid:**
- Treat the counter as a **pure, deterministic state machine** fed `(timestamp, landmarks[])`. No DOM, no camera, no React inside it. This makes it testable against recorded traces (see Pitfall 2).
- Do **not** rely on absolute angle thresholds. Use a viewpoint-robust signal: vertical displacement of shoulders (and/or nose) normalized by a body-scale reference (shoulder width or shoulder-to-hip length), plus elbow angle only when elbow/wrist visibility is high. Calibrate the person's up/down range from the first 1-2 reps or a 2-second "hold the top position" step, then count relative to that range with hysteresis (Schmitt trigger: separate down-threshold and up-threshold, plus minimum dwell frames).
- Add a **pre-attempt framing gate**: require shoulders + hips + at least knees/ankles (or the landmarks your signal needs) at visibility above threshold for N consecutive frames before the attempt can start; show a silhouette/ghost guide and a plain "move the phone back / turn it sideways" message. This is framing help, not technique correction, so it does not violate the "never says go lower" Out of Scope line.
- Show a recommended setup in onboarding: phone landscape, on the floor, roughly 1.0-2.0 m away, diagonal-to-side view of the full body (consistent with the study's best band).
- Lock onto one person (largest/most centered) and ignore other poses (pets, kids, partner walking by). Use `numPoses: 1` plus a tracking-continuity check. [docs]

**Warning signs:**
- Counts differ by more than +/-1 on a 20-rep set between two camera positions.
- Count increments while the user is only moving their head or adjusting the phone.
- Count rate collapses when the user wears loose or dark clothing, or when the window is behind them.
- You tuned thresholds "until it worked" on one person, one phone.

**Phase to address:**
Counting spike (first technical phase, before any reward/economy work). This is the highest-risk assumption in PROJECT.md ("Saved count matches the push-ups actually performed"); validate it before building on it.

---

### Pitfall 2: No ground truth, so "accurate" is unmeasurable and regressions are invisible

**What goes wrong:**
Every threshold tweak fixes one setup and silently breaks another. There is no definition of "matches the push-ups actually performed," so the team ships when it "feels right," then discovers real-world error from user complaints.

**Why it happens:**
Camera counting is hard to unit-test, so people test by hand in front of the webcam.

**How to avoid:**
- Define an **acceptance contract up front** (suggested, tune in planning): on labelled clips, >= 95% of sets within +/-1 rep for sets of 10-40 reps, across at least 3 camera placements (side, diagonal, floor-front), 2+ lighting conditions, and one low-end Android + one iPhone.
- Build a **trace recorder** (debug mode) that saves raw landmark time-series (not video) plus a hand-entered true count. Replay traces through the counter in CI. A corpus of 30-60 traces from real devices is the regression suite.
- Define the counting contract in words *before* coding: what is a rep (depth reached relative to the user's calibrated range, returns to top), what is NOT (bobbing, partial range, knees-and-elbows dips, pauses at half height). The spec says it "counts a push-up or doesn't," so that line must be explicit and consistent.
- In-product **miscount signal**: a "count looks wrong" button that flags the attempt and attaches the trace (consent required). Do not auto-apply user-corrected counts (that is a cheating vector); use them only as a tuning signal.
- Record per-attempt quality metrics (average FPS, average landmark visibility, min tracking gap, rep-interval stats) to spot bad device/setup combinations.

**Warning signs:**
- Counter changes are merged without a replay run.
- "Works on my machine" is the only evidence.
- Beta testers report errors in only one direction (all under-counts or all over-counts), which indicates a systematically mis-set threshold.

**Phase to address:**
Counting spike, then continuously (replay suite runs in CI for every later phase).

---

### Pitfall 3: Silent non-counting, fatigue drift and tracking dropouts feel like theft

**What goes wrong:**
Three related counting failures that hit hardest at the moment of highest emotional investment (the end of the set):
1. Late reps get shallower, slower and sagging; a counter calibrated on fresh reps rejects them, or conversely counts momentum/partial reps that a human would not. [web] (partial reps/momentum at set end is a documented failure of rep counters.)
2. Pose tracking drops for 0.3-2 s when the body is occluded or on a frame-rate hitch, and the attempt is closed as "left the frame," ending the daily attempt early. (The spec's 5-second no-pushup and leave-frame rules interact badly with detector dropouts.)
3. The user has no feedback on why a rep did not count, and no technique feedback is allowed.

**Why it happens:**
Fixed thresholds, no dwell/debounce on "lost" state, no distinction between "no person tracked" and "person stopped pushing," and no live feedback channel.

**How to avoid:**
- Use **adaptive range** (rolling estimate of the user's top/bottom positions with a floor so it cannot collapse to zero range) so fatigue-shortened reps are judged consistently. Decide explicitly how lenient the floor is: too strict is churn, too lenient is inflation and an invitation to bob.
- Separate states: `TRACKING`, `TRACKING_LOST(since t)`, `IDLE(since t)`. Only start the 5-second idle clock while tracking is healthy; close on "left frame" only after a debounce (suggest 2-3 s of continuous loss, tuned from traces).
- **Live feedback**: immediate audible/haptic/visual tick per counted rep, plus a large visible count. Silence makes users doubt the counter. A neutral "tracking lost" indicator (not technique advice) when visibility drops.
- Use real timestamps (`requestVideoFrameCallback` or `performance.now()` per frame), never "N frames" for dwell/idle logic, because frame rate varies from 30 to under 10 fps on weak phones (Pitfall 7).

**Warning signs:**
- Attempts closing at a suspiciously round "10 reps" because tracking dies at the same fatigue point.
- Users report "it stopped counting at the end."
- Idle-timeout closures that occur while the user is still moving.

**Phase to address:**
Counting spike (state machine, debounce) and Daily attempt phase (attempt lifecycle).

---

### Pitfall 4: The once-per-day attempt is consumed by infrastructure failures **(SPEC)**

**What goes wrong:**
User taps *Push!*, the model fails to load, the camera permission is denied, the camera is busy, iOS kills the tab, a phone call arrives, or the network drops at submit, and the single daily attempt is gone, along with the streak and a decay step. For a game where the scarcity is the mechanic, a lost attempt is a catastrophic, rage-quit event and cannot be recovered under the stated rules.

**Why it happens:**
The "attempt used" flag is flipped when the button is pressed (or when the row is inserted), not when a real attempt has meaningfully occurred. Also, results are submitted only once at the end from the client, so any interruption loses everything.

**How to avoid:**
- Define attempt states server-side: `OPEN` (created when camera + model + framing are confirmed ready) -> `ACTIVE` (first counted rep) -> `CLOSED(count)` / `VOID`. Only `ACTIVE`/`CLOSED` consumes the day. An `OPEN` attempt with zero reps that expires (TTL, e.g., 10 minutes) is voided and the day stays available.
- Add a **non-consuming practice/camera-check mode** (no coins, no records) so users can verify framing, lighting and device speed before committing the one attempt. This is a small addition not listed in PROJECT.md but is the cheapest fix for most failure modes. Flag it as a scope decision for the roadmap.
- **Checkpoint progress**: client sends rep-count heartbeats (every N reps or every few seconds) with the attempt id; server finalizes an interrupted `ACTIVE` attempt at its last checkpoint on TTL/idle expiry. Close-submit uses an idempotency key and is retried with backoff; the reward animation reads the *server's* response, never client math.
- Handle `track.onended`, `track.onmute`, `visibilitychange`, and `webglcontextlost` as first-class events with a defined result (pause vs close vs void). Decide the semantics once; document them.
- Two-tab/two-device races: enforce one-per-day with a **DB unique constraint** on `(user_id, local_date)` and a single open-attempt constraint, not an app-level "check then insert."

**Warning signs:**
- Support messages of the form "it says I already did today but it didn't count."
- Attempts with 0-2 reps clustered right at model-load time or at permission-denial time.
- Any code path where "used today" is computed client-side.

**Phase to address:**
Daily attempt phase (attempt state machine and server rules). Camera-check mode belongs with the counting/attempt UX.

---

### Pitfall 5: Day boundary, timezone and DST bugs break the once-per-day rule, streaks and decay

**What goes wrong:**
Streaks reset for people who trained before their local midnight, a second attempt becomes possible, or decay hits a machine a day early/late. Timezone-dependent streak bugs recur across mature products. [web] (freeCodeCamp issues where streak and challenge dates used UTC while the heatmap used local time; CodeChef streak tracked in IST only; Clozemaster counters in different timezones; Chess.com resets at midnight in the account's selected timezone; Microsoft Rewards uses device timezone so VPN/different-zone devices miss registration; anecdotes of lost Duolingo streaks after changing timezones.)

**Why it happens:**
"Day" is a timezone-dependent calendar construct. Typical errors: comparing `Date` objects in UTC; computing "days since" as `ms / 86400000` (wrong on 23/25-hour DST days); trusting the client's clock or offset; deriving the week from the server's timezone; storing only an instant and not the local date.

**How to avoid:**
- Store, per user, one **pinned IANA timezone** (e.g., `Europe/Madrid`), not an offset. Per attempt, store both the UTC instant (server-generated) and `local_date` computed **server-side** from instant + the user's tz at that moment; also store the tz used.
- Compute "days between" as calendar-date arithmetic on `local_date` values (Postgres `date`, `Temporal`, Luxon, or date-fns-tz), never by dividing milliseconds.
- Day attribution rule for attempts that span midnight: the day is the **local date at attempt start**. Server forbids a second open attempt while one is `OPEN`/`ACTIVE`.
- **Timezone-hopping exploit:** do an attempt in UTC-12 at 20:00 on day D (= 08:00 UTC D+1), switch profile tz to UTC+14, and a "new day" is available 2 hours later. Prevent with (a) a cooldown on timezone changes (e.g., once per 14 days, effective from next local day), (b) monotonic rule `new_local_date > last_local_date`, and (c) a minimum real-time gap between attempts (e.g., >= 8-12 h). Choose values in planning, but have all three mechanisms.
- Decide the travel policy explicitly: a single generous rule such as "streak continues if `local_date` gap <= 1 under the pinned tz; tz change takes effect after cooldown." Do not auto-follow the device tz silently.
- UI: the "Push! is available" state must come from the server. A tab left open across midnight goes stale; refetch on `visibilitychange`, on focus, and with a timer to the next local midnight (timers drift on sleeping devices, so verify against the server on wake).

**Warning signs:**
- Unit tests only run in the developer's own timezone; no tests parameterized over `Pacific/Kiritimati`, `Pacific/Pago_Pago`, `Asia/Kolkata` (half-hour offset), `Australia/Lord_Howe` (30-min DST), `America/New_York` DST dates.
- Any use of `new Date()` on the client to decide eligibility.
- Streak breaks reported near DST changes or by travellers.

**Phase to address:**
Foundations phase (time model, schema, constraints) before the daily attempt is built. Test matrix in CI.

---

### Pitfall 6: Decay rules are ambiguous in ways that produce off-by-one, ghost leaders and exploits **(SPEC)**

**What goes wrong:**
Several concrete problems hide in the Decay requirements:
1. **Off-by-one on "day 1 missed → dimmed."** At 00:01 on day D+1, the player has not missed D+1 yet (it is still available). If dimming starts at the start of D+1, every player begins every morning with a dimmed machine. Correct: `missed_days = max(0, today_local - last_attempt_local - 1)`, so the first dim shows once a *full* local day has elapsed without an attempt.
2. **Ghost leaders in Ranking 1 (gym value).** If decay is applied only when the owner opens the app or on their next attempt, inactive accounts keep their full gym value on the leaderboard forever. Decay must be derived (or materialized by a scheduler), not triggered by the owner's activity.
3. **Sacrificial junk machine exploit.** Decay targets the *most recently bought* non-broken machine. Buying a cheap machine last absorbs the first decay cycle and shields expensive machines. The "predictable risk" rationale in Key Decisions inverts into a trivial optimization. Decide whether that is acceptable (arguably it is "strategy") or choose a different target (e.g., highest value, random with seed, or oldest first).
4. **Purchases during decay.** If a player has a dimmed machine and buys a new one, the "most recently bought" target changes mid-cycle. Spec says nothing about which stage the new machine starts at or whether the dimmed one continues. Define it.
5. **Restoration semantics.** "Training restores dimmed/greyish machines" is an assumption in PROJECT.md. After 4 missed days (A broken, B dimmed), does one attempt restore B only? What if the player trains on day 2 of 3 and then misses again: does the cycle restart from machine A or continue? Without a pure function this becomes untestable.
6. **Permanent loss + no repair + no catch-up = death spiral.** A returning player after a 2-week break has ~4-5 broken machines, lower gym value forever (broken cost no longer counts) and no way to repair. Combined with a streak reset this is a double punishment (see Pitfall 14).

**How to avoid:**
- Model decay as a **pure function**: `decay_state(machine_stack_ordered, last_attempt_local_date, today_local_date) -> per-machine state`. Persist *facts* (attempts, purchases) and persist the `broken` transition once (it is permanent) via an **idempotent hourly job, timezone-aware** (evaluate each user at their own local midnight). The function must give the same answer whether the job ran on time, late, or was down for a day.
- Use the function for leaderboard reads too, so inactive users' values fall without their involvement.
- Write the decay spec as a table of test cases (missed 0/1/2/3/4/5/6/7 days x stack sizes 1/2/3/5, with purchases mid-decay and restoration after various gaps) and make them the acceptance tests.
- Decide on the sacrificial-machine exploit in planning, deliberately.
- Show "what will decay if you miss today" prominently in My Gym so the stake is legible (the loss-aversion lever only works if the player can see what is at risk).

**Warning signs:**
- Decay logic lives in more than one place (UI, API, SQL).
- Different values for the same user's gym on Home, My Gym and the leaderboard.
- Top-10 gym ranking stable for weeks with accounts that haven't trained.

**Phase to address:**
Gym/Shop/Decay phase for the spec and function; Rankings phase for the "derived on read" requirement.

---

### Pitfall 7: Camera pipeline on mobile browsers: permissions, power, performance and WebKit quirks

**What goes wrong:**
The demo works on desktop Chrome, then real phones fail in distinct ways:
- **Screen locks during the attempt.** Counting involves no touch input, and the phone is on the floor; auto-lock/dimming kills the camera stream and `requestAnimationFrame` mid-set. Screen Wake Lock is supported in Safari 16.4+ but only for visible documents, is released when the page is hidden, re-acquire after returning from the home screen can fail with `NotAllowedError`, and it does not work in iOS home-screen (standalone) web apps. [web] (WebKit bug 254545 thread; MDN/Chrome docs.)
- **iOS standalone/PWA camera instability.** Long-standing WebKit bugs: getUserMedia permission re-prompts and streams stop on route/hash changes in standalone mode (bugs 215884, 212040), failures to play the getUserMedia stream in a PWA (252465), earlier total failure in standalone (185448). [web] Status of each is unverified for current iOS.
- **Permission handling.** "Don't allow" is sticky; you cannot re-prompt. Need browser-specific recovery instructions, and distinct handling of `NotAllowedError`, `NotFoundError`, `NotReadableError` (camera used by another app) and `OverconstrainedError` (caused by `exact` constraints). [exp]
- **In-app browsers.** Links shared to friends (the invite flow!) are opened in Instagram/WhatsApp/TikTok webviews where camera access is often limited or broken. [exp] Detect and show "Open in Safari/Chrome."
- **Video element rules.** iOS needs `playsinline`, `muted`, `autoplay` on the `<video>` or it goes fullscreen/blocks playback; `getUserMedia` and `play()` generally need to occur from a user gesture. [exp]
- **GPU delegate roulette.** MediaPipe Pose Landmarker on web supports `delegate: "GPU"` (opt-in; CPU is default) [docs], but there are GPU-delegate issues on iOS Safari for other MediaPipe tasks (GitHub #6142, CPU delegate correct) and a WebKit report of a Safari GPU-process crash with a Pose Landmarker GPU session on an iOS 27 beta. [web] Safari's frozen user agent makes OS-version gating unreliable. Anecdotally GPU gives ~20-30% faster frames on iPhone 12 but throttled from 30 to 18 fps after ~8 minutes (unverified). [web]
- **Low-end Android.** WebGL context loss, memory pressure and 10-15 fps are expected; I found no authoritative sources on Pose Landmarker FPS on low-end Android (gap), so measure on real devices.
- **Doc sample trap.** The official sample loads WASM from `cdn.jsdelivr.net/.../tasks-vision@latest/wasm`. `@latest` can drift from the npm package version you bundled and break at runtime. [docs] Pin both the package and the WASM/model assets and self-host them.

**How to avoid:**
- Request modest video: `{ facingMode: "user", width: {ideal: 640}, height: {ideal: 480}, frameRate: {ideal: 30} }` (never `exact`). Higher resolution only burns CPU/thermals; the pose model input is 224/256 px anyway. [docs]
- Use the **lite** pose model by default (lite/full/heavy exist) [docs]; offer heavier only after a measured FPS check.
- **Capability probe, not UA sniffing**: try GPU, measure FPS and error events over the first ~2 s, fall back to CPU/WASM lite automatically; if sustained FPS is below a floor (e.g., < 10), show "this device is too slow for reliable counting" in the practice mode, not after the attempt.
- Acquire Wake Lock on attempt start, re-acquire on `visibilitychange`; add a hidden-video fallback (NoSleep-style) for browsers without it; tell users to disable Low Power Mode if FPS is capped.
- Keep the camera page as a **single non-navigating view**: no route/hash changes while the stream is live (avoids the standalone bugs). Prefer in-browser tab on iOS for v1, and treat "Add to Home Screen" as unsupported until the camera is verified there.
- Preload the model and WASM on the Home screen (or after first interaction) and cache via service worker so *Push!* is not a 5-10 s cold start on mobile data.
- Keep the render loop separate from the UI: inference in `requestAnimationFrame`/`requestVideoFrameCallback`, skip frames when busy (the docs' livestream pattern does this) [docs], and keep animations off the critical path.

**Warning signs:**
- Testing only on desktop Chrome, a recent iPhone and the developer's flagship Android.
- Screen dims during the first real set.
- Error telemetry shows rising `NotReadableError`/`webglcontextlost`.
- Users from shared links report "camera doesn't work."

**Phase to address:**
Counting spike (device matrix, GPU/CPU fallback, wake lock), Foundations (self-hosted assets, HTTPS, no hash routing), Social phase (in-app browser detection for invite links).

---

### Pitfall 8: The count is client-authored, so the leaderboard is cheatable by design

**What goes wrong:**
On-device inference means the browser decides the number and tells the server. Anyone with devtools or `curl` can POST `pushups: 400`. Even without technical skill, people can play a video of push-ups in front of the camera, use a virtual camera (OBS), bob or shake the phone, or have a friend do the reps. This is the standard failure of client-submitted scores: authentication proves identity, not that the number is honest; bounds checks only reject absurd numbers, not plausible fakes. [web] (multiple developer sources; itch.io/Firebase leaderboard hacked in minutes.) Cheaters at the top of a *global* ranking are the fastest way to lose honest users.

**Why it happens:**
The product wants "nothing to install" and "on-device pose," which structurally cannot be made tamper-proof. A perfect fix does not exist; the practical goal is to raise the cost of cheating and catch the obvious cases. [web]

**How to avoid (layered, cheap first):**
1. **Server-authoritative attempt sessions.** Server creates the attempt (id, nonce, start time). The client can only submit a result for an open session; the server enforces duration: `count <= duration / min_rep_seconds` (e.g., >= ~0.7 s per rep; tune from real traces), an absolute per-attempt cap (also used by the economy, see Pitfall 9), and rejects results whose claimed duration is implausible versus the server's own clock.
2. **Checkpoint heartbeats** (Pitfall 4): the server sees counts arriving over time. A client that sends `0 ... 0 ... 300` at the end is suspect; humans produce roughly steady cadence with slowing intervals.
3. **Statistical signals on submitted rep timestamps:** inter-rep interval variance (video replays and bots are too regular), identical sequences across days (replayed video), rate that does not decay with fatigue. Store per-attempt rep timestamps (a few hundred bytes), not video.
4. **Hybrid audit for the top of the board.** For top-N weekly and top-10 gym entries, optionally retain a compact keypoint trace for later review. Disclose this in privacy copy; do not upload video.
5. **Tooling to undo damage:** an **append-only coin ledger** and attempts table so an admin can void an attempt/user and recompute balances, weekly points and gym value. If coins are a mutable counter on the user row, cheater cleanup is impossible. Define the cascade rule now (what happens to machines bought with voided coins; likely: void the account's attempts, recompute, and let purchases that exceed balance fall off in reverse purchase order).
6. **Social enforcement:** report button on leaderboard rows; friends-only is naturally trust-based, and global is where scrutiny matters.
7. **Be honest about the limit.** Position the global board as "best effort" and make friends-only the default/primary view in v1 if the beta shows cheating.

**Warning signs:**
- Attempts with count high but duration tiny, or perfectly even rep intervals.
- New accounts instantly in the weekly top 10.
- Reps counted with no pose-quality metadata (visibility near 0) or from `videoWidth` = 0 / virtual-camera device labels (`OBS Virtual Camera`; device labels are only available after permission and are trivially spoofable, so only a weak signal).
- Any table writable directly by the client (e.g., a BaaS with permissive row-level rules) so users can set their own coins.

**Phase to address:**
Foundations (server-authoritative mutations, ledger schema) and Daily attempt (session/heartbeat protocol). Anti-cheat hardening and admin tooling before enabling the global ranking publicly.

---

### Pitfall 9: Economy inflation, sandbagging and bonus edge cases **(SPEC)**

**What goes wrong:**
The additive-bonus design is sound (linear, not multiplicative), but gaps in the rules cause trouble:
- **"Above your average" is gameable and ill-defined.** Average over what window? All-time (gets harder forever; punishes consistent performers) or rolling N days (sandbagging: deliberately do 5 for a few days, then 20 and collect the bonus). Do zero-days (missed) count in the average? On day 1 there is no average, and the first attempt is also automatically a personal record; define whether the first attempt gets both bonuses.
- **Streak bonus is unbounded.** "+X% per streak step" is linear but still unbounded: at day 100 it can dominate the base reward and make the weekly ranking a pure streak-length contest. Cap it (e.g., max +100% at step N).
- **Record bonus fires too often early and then dies.** New users get a record bonus nearly every day for a week, then never. Players at the plateau feel the loop is dry.
- **No upper bound on reps per attempt.** One attempt per day makes "max out" the only strategy, and cheaters (Pitfall 8) send huge numbers.
- **Finite catalog = finite sink.** When a player owns everything, coins have no use; Ranking 1 saturates and ties; veterans are permanently ahead of newcomers (gym value accumulates, never resets), so a new player sees the top-10 gym ranking as unreachable. Only the weekly ranking resets.
- **Float rounding.** `pushups * (1 + 0.25 + 0.10 + 0.50)` on floats creates 1-coin disagreements between the animation and the stored balance ("Coins earned ... match the animation's total").
- **Repricing breaks fairness.** If you change catalog prices later, gym values (cost of owned machines) become inconsistent between early and late buyers.

**How to avoid:**
- Compute rewards **server-side only**, in integer arithmetic (basis points or integer percent; define rounding mode once, e.g., floor of total, not floor of each bonus). Return the full breakdown `[{label, amount}]` and total; the animation just plays that list.
- Specify bonus rules as formulas with edge cases: average = mean of the last N *attempted* days (N around 7-14) excluding the current attempt, `null` -> no average bonus on day 1; record = strictly greater than all-time best; first attempt gets record only (or neither); streak bonus step cap.
- Cap counted reps per attempt for rewards (e.g., 100-150 counted for coins; the true count is still displayed and used for medals). This limits both inflation and cheating blast radius. Decide in planning.
- **Simulate the economy before shipping:** a throwaway script with realistic distributions (casual 10-25, regular 30-60, enthusiast 60+, some zero-days) and your catalog to answer: day to first purchase (target: first machine on day 1-2), days to full catalog for a median/high user, expected share of days with at least one bonus (aim: roughly 30-50% so the animation feels rewarding and not routinely "push-ups only"), and inflation of weekly points over 8 weeks.
- Design a long-tail sink early (even cosmetic color variants or tiered machine upgrades, but remember monetization is Out of Scope) or accept the cap and communicate it. Consider ranking 1 tie-breaker (earliest to reach value, or weekly-active) and showing a "closest rivals" window around the player rather than only the top 10.
- Keep the owned machine's `cost_at_purchase` (already in the data model); never reprice downward without a migration policy.

**Warning signs:**
- The animation total and balance diverge by 1.
- Median player cannot afford the first machine within 2 days or can afford the whole catalog in 2 weeks.
- Weekly leaderboard top is always the longest-streak accounts.
- Players deliberately skip days or do low reps ("sandbagging") in telemetry: reps oscillating just under/over the rolling average.

**Phase to address:**
Reward/Economy phase (formulas, simulation script as a deliverable). Catalog pricing is a tuning task that needs real beta data; plan a post-beta tuning pass.

---

### Pitfall 10: Weekly reset and ranking correctness

**What goes wrong:**
- **Whose Monday?** A global ranking spans timezones; resetting at a server-chosen instant makes users in some zones lose or gain hours. A destructive "zero everyone" cron job can fail halfway, run twice, or wipe points of attempts in progress.
- **Rank queries and ties.** Naive `ORDER BY score LIMIT 10` plus "your rank" computed by loading everyone is O(n) per request. Ties produce unstable ordering and two users claiming the same position.
- **Staleness.** Spec: "position updates after buying a machine or completing an attempt." A cached/materialized leaderboard refreshed every few minutes violates read-your-writes.
- **Friends filter bugs.** Friendship stored as `(requester, addressee)` is directional; queries that join one way miss half the friends. Simultaneous A->B and B->A requests create duplicates.

**How to avoid:**
- Key weekly points by `week_id` derived from the attempt's **local date** (ISO week, Monday start), e.g., `weekly_points(week_id, user_id, points)`. A "reset" is just a new `week_id`; no destructive job, no race. Snapshot final standings once for the history (optional) and define how late attempts from UTC-12 users are attributed (by local date, consistent).
- Compute the player's own rank via an indexed count (`count(*) where points > mine` + tie rule) or a Redis sorted set; at the expected scale (hundreds to low tens of thousands of users) a Postgres index is enough. Don't build a leaderboard infrastructure before you need one.
- Deterministic tie-break (earlier achievement time, then user id) so ranks are stable and reproducible.
- Update the denormalized weekly points / gym value **in the same transaction** as the attempt/purchase so the next read is consistent.
- Normalize friendships: unique pair index on `(least(a,b), greatest(a,b))`; on a reverse pending request, auto-accept. Block/report/remove-friend and rate-limit requests. Use a unique handle for search, but avoid exposing email or enumerable user lists.

**Warning signs:**
- The reset job has retry logic but no idempotency key.
- Two users display the same rank; top-10 order flickers on refresh.
- Friends tab shows a different count depending on who sent the request.

**Phase to address:**
Social & Rankings phase; the `week_id` decision belongs in Foundations (schema).

---

## Moderate Pitfalls

### Pitfall 11: Purchase and placement race conditions, and layout that breaks across screens
**What goes wrong:** Two tabs buy simultaneously and spend the same coins (negative balance); double-tap creates two machines; placement is stored in pixels, so the gym breaks between phone and desktop; machines overlap or drop off-screen; touch dragging fights page scroll.
**Prevention:** Purchase as a single transaction with a balance check (ledger sum or `CHECK (balance >= 0)` plus row lock) and an idempotency key. Store placement in a logical grid or normalized coordinates, validate bounds/collisions on the server, define overlap policy, debounce saves, use `touch-action: none` on drag handles, and test the gym at 360 px and 1440 px widths.
**Phase:** Gym/Shop.

### Pitfall 12: Reward animation owns the truth
**What goes wrong:** Coins are credited when the animation finishes; closing the tab mid-animation loses coins or double-credits on replay; animation shows client-computed bonuses that differ from the server.
**Prevention:** Credit at attempt close on the server; animation is a pure replay of the stored breakdown and is re-playable from the attempt record. Allow skip after the first week (a long unskippable animation daily becomes the most-hated 8 seconds).
**Phase:** Reward.

### Pitfall 13: Medals awarded incorrectly or twice
**What goes wrong:** Milestone checks run on the client or in several paths (attempt close, backfill), awarding duplicates; adding a new medal to the catalog never retroactively awards it; voiding a cheated attempt does not revoke medals.
**Prevention:** Unique `(user_id, medal_id)`; one server function `evaluate_medals(user)` called inside the attempt-close transaction and by a catalog backfill; medals derive from attempts so recompute is possible. "Consecutive days" must use the same streak function as bonuses.
**Phase:** Medals.

### Pitfall 14: Punishment stacking drives churn, and the first week has nothing to lose **(SPEC)**
**What goes wrong:** Missing a day costs the streak, the streak bonus, a machine step, and eventually permanent loss with no repair. After a gap (illness, travel, a bad week), the returning player faces an empty/wrecked gym and a long climb back, which is the standard "abstinence violation" spiral: one lapse becomes "I've ruined it, why bother." [web] (sources are practitioner-level; a cited 2023 consumer research paper on broken streaks reducing engagement below baseline was not verified.) Conversely, loss aversion needs something to lose: new users have no machines yet, and early churn happens before the stake exists, so friction and early reward matter more than decay in week 1. [web] (opinion pieces, unverified.)
**Prevention:**
- Front-load rewards: first machine affordable from the first attempt or by day 2; make early medals easy (e.g., first attempt, 3-day streak); delay decay's first bite until the player owns something worth protecting (e.g., decay starts only after the first purchase, which is already implied, plus a short onboarding grace).
- Provide a **comeback path** that respects "broken forever": e.g., a cheap "starter" machine always buyable, a "welcome back" bonus payout on the first attempt after 7+ days, or a streak freeze earned by medals. Pick one deliberately; PROJECT.md currently has none and explicitly forbids repair and monetization.
- Consider a bounded worst-case: decay stops after N machines (e.g., at most a defined fraction of the gym per absence period) or pauses entirely during a declared vacation (limited uses). This conflicts with "breaking forever is the punishment," so flag it as a product decision with data from the beta.
- Make the stake visible and the message non-shaming ("Your Treadmill is dimming. One attempt restores it.").
- Instrument day-1/day-3/day-7/day-14/day-30 retention and "returning after decay" rate from the first beta.
**Warning signs:** Large drop-off exactly at the first day with a dimmed/broken machine; very low return rate after the first broken machine; users who stop after a streak break.
**Phase:** Gym/Decay (rules) and Onboarding/Beta (instrumentation).

### Pitfall 15: Daily setup friction kills the habit before the mechanics matter
**What goes wrong:** Every day the user must: open the site, log in, grant/confirm camera, wait for model, place the phone, pass framing, then do the set. Ninety seconds of friction per day, repeated, outweighs any reward. Habit apps lose most users in the first week, long before loss aversion engages. [web]
**Prevention:** Persist login via first-party HttpOnly cookie (see Security), remember the last working camera/constraints, preload model, one-tap *Push!* -> framing screen, an explicit "ready" countdown with hands-free start (auto-start on first detected plank pose), and no required taps during the set. Measure time from tap to first counted rep and treat > 20 s median as a bug.
**Phase:** Daily attempt / UX polish.

### Pitfall 16: Reminders are structurally weak in a browser-only product
**What goes wrong:** Retention for a daily habit relies on reminders, but there is no native push. On iOS, web push requires the site to be installed to the Home Screen (iOS 16.4+) [exp], which collides with the iOS standalone camera bugs (Pitfall 7). Players forget, decay punishes them for forgetting, and the lack of a nudge is what looks like "the game is cruel."
**Prevention:** Decide the reminder channel in planning: email (simple, works everywhere, needs consent and unsubscribe), web push on Android/desktop, and verify iOS standalone camera on current iOS before relying on PWA install. Do not add punishment mechanics until at least one reminder channel exists.
**Phase:** Foundations (decision), later phase (implementation). Flag for deeper research.

### Pitfall 17: Safety, overexertion and minors
**What goes wrong:** A single daily "max reps" attempt with record bonuses and weekly rankings rewards pushing to failure every day, risking wrist/shoulder strain and, in extreme cases, rhabdomyolysis. Rankings may attract minors. [exp]
**Prevention:** Cap counted reps per attempt for rewards (Pitfall 9) so there is no incentive to exceed a reasonable max; add short neutral copy ("Stop if you feel pain; rest days are fine") that does not break the "no technique correction" boundary; age gate/ToS decision for under-16s (GDPR-K in the EU); do not show real names.
**Phase:** Reward (cap), Social (privacy/ToS).

### Pitfall 18: Auth and session loss on Safari
**What goes wrong:** Safari's Intelligent Tracking Prevention limits script-writable storage and third-party cookies. A session stored in `localStorage`, or an API on a different registrable domain than the app, can drop the login for exactly the users who return after a gap (the decay scenario). [exp]
**Prevention:** First-party, server-set HttpOnly cookies on the same site as the app (put API behind the same domain); magic-link or social login with a long-lived refresh; test "return after 8+ days" on iOS Safari.
**Phase:** Foundations.

---

## Minor Pitfalls

### Pitfall 19: Mirrored front camera and orientation changes
**What goes wrong:** Front camera previews are mirrored; landmarks and overlays flip or lag; rotating the phone mid-attempt changes `videoWidth/Height` and the coordinate normalization.
**Prevention:** Normalize coordinates once by video dimensions per frame; lock the UI orientation hint; re-init on `resize`/`orientationchange`; never assume portrait.

### Pitfall 20: Low light, backlight and auto-exposure drift
**What goes wrong:** Backlit windows, dark rooms and auto-exposure shifting as the body moves reduce landmark confidence. Loose clothing hides joints.
**Prevention:** Check mean frame luminance in the framing gate and warn ("too dark"/"bright window behind you"); log average visibility per attempt; include these conditions in the trace corpus.

### Pitfall 21: Display-name and friend-request abuse
**What goes wrong:** Offensive or impersonating names on a public ranking; friend-request spam; user enumeration through search.
**Prevention:** Handle uniqueness plus a basic profanity/impersonation filter; report and block; rate-limit requests and search; do not expose email.

### Pitfall 22: Clock drift displays
**What goes wrong:** Client countdown to "next attempt" disagrees with the server after sleep or manual clock changes.
**Prevention:** Always display server-derived times; recompute on focus.

### Pitfall 23: Privacy copy and camera trust
**What goes wrong:** Users refuse the camera because it is unclear whether video is uploaded. Later, uploading keypoint traces for audit surprises them.
**Prevention:** State plainly "video is processed on your device and never uploaded"; disclose any trace retention; minimize retention and make it deletable; GDPR basics (lawful basis, deletion, export) from day one.

---

## Technical Debt Patterns

| Shortcut | Immediate Benefit | Long-term Cost | When Acceptable |
|----------|-------------------|----------------|-----------------|
| Counter logic embedded in the camera/React component | Fast demo | Untestable; every change is a manual webcam session | Never; build it as a pure state machine from day one |
| Coins as a mutable integer on the user row | Simple | Cannot audit, void cheaters, or fix bugs; race-prone purchases | Never; use an append-only ledger (derived balance may be cached) |
| Trusting client-submitted `pushups` and `coins` | One endpoint | Instantly cheatable; unfixable later without a data migration | Never for coins; only the raw count is client-supplied, and only inside a server-issued session |
| Decay applied on owner login | No scheduler | Ghost leaders, inconsistent values across screens | Never; derive on read plus idempotent materializer |
| Client-side `new Date()` for "available today" | No server call | Wrong at midnight, timezone, clock tampering | Only for cosmetic countdown, never for eligibility |
| `days = ms / 86400000` | One line | DST and timezone bugs | Never; use calendar-date arithmetic |
| Float math for percent bonuses | Simple | 1-coin mismatches vs animation | Never; integers/basis points |
| Hard-coded thresholds from a tutorial | Counter "works" | Breaks on other angles/devices | Prototype only |
| Pixel coordinates for machine placement | Quick drag/drop | Gym breaks between phone/desktop | Prototype only |
| `@latest` WASM/CDN URLs for MediaPipe | Copy-paste from docs | Silent runtime break on upstream release; no offline caching | Never; pin versions and self-host |
| Destructive weekly "reset to zero" cron | Easy to describe | Races, partial failures, lost history | Never; key by `week_id` |

## Integration Gotchas

| Integration | Common Mistake | Correct Approach |
|-------------|----------------|------------------|
| MediaPipe Tasks Vision (web) | `@latest` WASM path; GPU delegate assumed everywhere; non-monotonic timestamps to `detectForVideo`; processing every frame regardless of load | Pin package/WASM/model, self-host; try GPU with measured fallback to CPU; pass monotonic timestamps; skip frames when busy [docs] |
| `getUserMedia` | `exact` constraints, 1080p, no `playsinline`, no handling of the four error types, no `track.onended` | Ideal low-res constraints, handle `NotAllowedError/NotFoundError/NotReadableError/OverconstrainedError`, listen for track `ended`/`mute` |
| Screen Wake Lock | Acquire once and forget; assume it works in iOS home-screen apps | Acquire on start, re-acquire on `visibilitychange`, handle `NotAllowedError`, fallback video loop [web] |
| BaaS (Supabase/Firebase) | Client writes directly to `attempts`/`coins` tables with permissive RLS/rules | All reward/purchase mutations via server functions (RPC/Edge) with row-level rules denying direct writes [web] |
| Scheduler (cron) for decay/week | One global midnight job, non-idempotent | Hourly, per-timezone-aware, idempotent; state derived from dates not "ticks" |
| Date libraries | `Intl`/`Date` offsets assumed constant | Use IANA tz with Temporal/Luxon/date-fns-tz or Postgres `AT TIME ZONE`; test DST dates |
| Web push | Assuming push works on iOS Safari tabs | iOS needs Home Screen install; plan email as fallback [exp] |

## Performance Traps

| Trap | Symptoms | Prevention | When It Breaks |
|------|----------|------------|----------------|
| Running pose inference at full camera resolution/FPS | Phone heats, FPS drops 30 -> 18, battery drain | 640x480 ideal; lite model; throttle to ~15-24 fps if rep detection is unaffected | Within a 1-3 min attempt on mid-range phones; worse on repeated practice runs |
| Model + WASM downloaded at *Push!* time | 5-10 s wait on mobile data; users abandon | Preload on Home, service-worker cache, self-host with long cache headers | Every cold session on cellular |
| Re-rendering UI each frame (overlay in React state) | Dropped inference frames, jank | Draw overlay to canvas imperatively; keep counter outside React state | Low-end Android |
| Leaderboard rank computed by loading all rows | Slow Ranking screen | Indexed count with tie-break; denormalized weekly points | Roughly > 10k users (not before) |
| Per-user decay computed for all users on each leaderboard read | Slow reads | Pure SQL function on indexed `last_attempt_local_date`; materialize `broken` once | > ~50k users |
| Animation + inference on the same main thread | Visual stutter at attempt end | Stop inference before animation; defer heavy work | Always on weak devices |
| Uploading keypoint traces for every attempt | Storage/egress cost, privacy burden | Upload only for flagged/top-N attempts | When daily attempts exceed ~10k/day |

## Security Mistakes

| Mistake | Risk | Prevention |
|---------|------|------------|
| Accepting client-computed coins, bonuses or streaks | Arbitrary balance and ranking | Server computes everything from the stored attempt and history |
| No server-issued attempt session/nonce | Replay and direct API submission of fabricated counts | Signed session id, TTL, single use, duration/plausibility checks |
| No rate limit on attempt/purchase/friend endpoints | Scripted abuse | Per-user and per-IP limits; unique constraints |
| Eligibility computed from client time/timezone | Multiple attempts per day via clock/tz manipulation | Server time + pinned tz + cooldown + min gap |
| Leaderboard endpoints expose email/ids | Privacy leak, enumeration | Public handle only; opaque ids |
| IDOR on friend/purchase/placement endpoints | Users modify others' gyms | Authorize by session user on every mutation |
| Storing raw video or frames "for debugging" | Privacy/legal liability | Never; keypoint traces only, opt-in, with retention limit |
| Trusting device labels to detect virtual cameras | False sense of security | Treat as a weak signal only; rely on server-side statistics |

## UX Pitfalls

| Pitfall | User Impact | Better Approach |
|---------|-------------|-----------------|
| Counter gives no live feedback | User unsure if it works, stops or restarts | Large count, beep/haptic per rep, "tracking lost" indicator |
| "Why didn't that count?" with no answer | Distrust, churn | Visible counted/not-counted tick; neutral, consistent rule; no technique lectures |
| Permission-denied dead end | User locked out | Browser-specific re-enable instructions, retry button |
| Whole attempt lost on interruption | Rage-quit | Checkpoints, void-if-0-reps, defined interruption policy |
| Unskippable long reward animation | Daily annoyance | Skippable after first week; the result is already saved |
| Gym looks the same when healthy and when decaying | Stake not felt | Clear state visuals plus a "what's at risk tomorrow" hint |
| Shaming copy on decay/streak loss | Quits | Neutral, forward-looking copy; comeback bonus |
| Global top-10 unreachable for newcomers | Demotivation | Show nearby ranks, friends default, weekly board as the main competitive surface |
| Setup friction every day | Habit never forms | One-tap start, remembered settings, preloaded model |

## "Looks Done But Isn't" Checklist

- [ ] **Rep counting:** Often missing the replay-corpus test and multi-angle validation. Verify >= 95% of labelled sets within +/-1 rep on 3 placements and 2 real devices (one low-end Android, one iPhone).
- [ ] **Camera:** Often missing wake lock, track-ended handling and denied-permission recovery. Verify by locking the screen, taking a call, switching apps and denying permission mid-attempt.
- [ ] **One attempt/day:** Often missing the DB unique constraint and multi-device race handling. Verify by firing two simultaneous requests and by changing device timezone/clock.
- [ ] **Attempt consumption:** Often consumed on tap. Verify that camera failure, model-load failure and 0-rep timeouts leave the day available.
- [ ] **Timezones:** Often only tested in the developer's zone. Verify a matrix including Pacific/Kiritimati, Pacific/Pago_Pago, Asia/Kolkata, and DST-change days; a 23:59 start closing at 00:03.
- [ ] **Decay:** Often missing the off-by-one rule, mid-decay purchase and restoration cases. Verify with the case table and by checking that an inactive account's leaderboard value drops without logging in.
- [ ] **Rewards:** Often float-rounded and client-computed. Verify the animation total equals stored coins for 1,000 randomized attempts; verify first-attempt (no average) and cap behavior.
- [ ] **Weekly reset:** Often a destructive job. Verify by running the transition twice and by killing it halfway; no data loss, no double reset.
- [ ] **Leaderboards:** Often wrong ties and stale own-position. Verify own rank updates immediately after purchase/attempt and ties are deterministic.
- [ ] **Friends:** Often one-directional queries. Verify A-requests-B and B-requests-A, accept, remove, block; friends-only ranking from both sides.
- [ ] **Anti-cheat:** Often only bounds checks. Verify that directly POSTing a count outside a server-issued session fails, and that a voided attempt recomputes balance, weekly points, gym value and medals.
- [ ] **iOS:** Often only tested on desktop or one iPhone. Verify camera in Safari tab, in-app browser (open from WhatsApp/Instagram link), and (if supported) Home Screen mode.
- [ ] **Economy:** Often untuned. Verify the simulation output and a beta-derived time-to-first-purchase and bonus-hit rate.
- [ ] **Placement:** Often pixel-based. Verify the same gym renders correctly at phone and desktop widths and survives overlap/out-of-bounds input.

## Recovery Strategies

| Pitfall | Recovery Cost | Recovery Steps |
|---------|---------------|----------------|
| Counter systematically over/under counts after launch | MEDIUM | Ship counter fix behind a version flag; keep raw traces for flagged attempts; offer a one-time "recount" only via admin tooling; do not retroactively change economy except by ledger adjustments |
| Cheated leaderboard entries discovered | MEDIUM (LOW with a ledger) | Void attempts, recompute ledger/weekly/gym value, revoke medals, ban; publish a brief note; add the detection rule that caught them |
| Timezone/DST bug broke streaks | MEDIUM | Recompute streaks and decay from stored `local_date` facts (possible only if you stored them); grant goodwill coins to affected users |
| Decay bug wrongly broke machines (permanent) | HIGH | Because broken is permanent, store the transition event and its reason; restore from event log; grant compensation machines. This is why the materializer must be idempotent and auditable |
| Economy inflation | HIGH | Cannot reduce balances without anger; add sinks, new catalog tiers, or season boundaries; never nerf retroactively without compensation |
| Lost daily attempts due to infrastructure | LOW-MEDIUM | Admin "grant extra attempt for date D" tool; apology bonus; fix the consumption rule |
| iOS camera regressions after an OS update | MEDIUM | Feature-flag GPU/CPU path, server-side kill switch for model config, publish "known issue" banner |

## Pitfall-to-Phase Mapping

Suggested phase names (the roadmapper may rename or merge):

| Pitfall | Prevention Phase | Verification |
|---------|------------------|--------------|
| 1 Counter design/framing | Counting spike | Multi-angle replay corpus meets acceptance contract |
| 2 No ground truth | Counting spike (continuous) | CI replay suite exists and gates merges |
| 3 Fatigue/dropout/feedback | Counting spike + Daily attempt | Traces with fatigue and tracking gaps pass; live feedback implemented |
| 4 Attempt consumed by failures | Daily attempt | Fault-injection tests: camera denied, model fail, tab kill, network loss |
| 5 Timezone/day boundary | Foundations (schema/time) | Timezone/DST test matrix, tz-hop exploit test |
| 6 Decay ambiguity | Gym/Shop/Decay (spec) + Rankings (derive on read) | Decay case table; inactive account's rank value drops |
| 7 Mobile camera/performance | Counting spike (device matrix) + Foundations (assets, HTTPS, routing) | Real-device matrix incl. low-end Android, iPhone Safari, in-app browser |
| 8 Cheating | Foundations (server authority, ledger) + Daily attempt (session/heartbeat) + pre-public-launch hardening | Direct-POST rejection; void-and-recompute drill |
| 9 Economy | Reward/Economy | Simulation output reviewed; integer-rounding property test |
| 10 Weekly reset/ranking | Social & Rankings (+ schema `week_id` in Foundations) | Idempotent transition test; own-rank read-your-writes |
| 11 Purchase/placement races | Gym/Shop | Concurrent purchase test; viewport matrix |
| 12 Animation owns truth | Reward | Close tab mid-animation: coins still credited, replay consistent |
| 13 Medals | Medals | Duplicate/backfill tests |
| 14 Punishment churn | Decay rules + Beta instrumentation | D1/D3/D7/D14/D30 retention; return-after-decay rate |
| 15 Daily friction | Daily attempt/UX polish | Tap-to-first-rep time metric |
| 16 Reminders | Foundations (decision) + later phase | Channel chosen and tested on iOS and Android |
| 17 Safety/minors | Reward (cap) + Social (ToS/privacy) | Cap in place; ToS/age decision recorded |
| 18 Safari session loss | Foundations | Return-after-8-days test on iOS Safari |
| 19-23 Minor items | Counting spike / Social / UX polish | Checklist items |

**Research flags for phases (what needs deeper phase-level research):**
- **Counting spike:** HIGH priority. Needs hands-on prototyping and device testing; sources on low-end Android Pose Landmarker performance were not found.
- **Anti-cheat hardening:** MEDIUM. Decide the verification level (statistical vs trace audit) and legal/privacy basis.
- **Economy tuning:** MEDIUM. Needs the simulation plus real beta data.
- **Reminders/PWA on iOS:** MEDIUM. Verify the current state of WebKit standalone camera bugs.
- Foundations, Rankings, Medals, Shop: standard patterns; unlikely to need research beyond the rules above.

## Sources

- [JMIR mHealth 2026, smartphone camera setup accuracy for exercise detection (12 setups, 22 participants)](https://mhealth.jmir.org/2026/1/e82412/) [web, LOW tier, specific numbers quoted from search summary; verify before citing in user-facing material]
- [Ultralytics workouts monitoring (angle-threshold counting, defaults 145/90)](https://docs.ultralytics.com/guides/workouts-monitoring) [web]
- [Labellerr AI push-up counter write-up (elbow > 160 / < 90, hip check)](https://www.labellerr.com/blog/ai-powered-pushup-counter-form-corrector/) [web]
- [MediaPipe Pose Landmarker (web) docs: runningMode VIDEO, `delegate: "GPU"`, lite/full/heavy models, monotonic timestamps](https://developers.google.com/edge/mediapipe/solutions/vision/pose_landmarker) [docs via Context7, MEDIUM tier]
- [MediaPipe GitHub issue #6142, GPU delegate on iOS Safari gives wrong results, CPU correct (ImageSegmenter)](https://github.com/google-ai-edge/mediapipe/issues/6142) [web]
- [WebKit bug 321693, GPU process crash in Safari on iOS 27 beta with Pose Landmarker GPU session (single report)](https://bugs.webkit.org/show_bug.cgi?id=321693) [web]
- [WebKit bug 215884, getUserMedia recurring prompts in standalone](https://bugs.webkit.org/show_bug.cgi?id=215884) and [212040](https://bugs.webkit.org/show_bug.cgi?id=212040), [252465](https://lists.webkit.org/pipermail/webkit-unassigned/2023-March/1093801.html), [185448](https://bugs.webkit.org/show_bug.cgi?id=185448) [web; current status unverified]
- [WebKit bug 254545, Wake Lock re-acquire fails after home screen; not working in home-screen apps](https://bugs.webkit.org/show_bug.cgi?id=254545); [MDN Screen Wake Lock API](https://developer.mozilla.org/docs/Web/API/Screen_Wake_Lock_API) [web]
- [Streak, timezone and DST handling guide (DEV Community)](https://dev.to/charlie_brinicombe/streak-timezone-dst-handling-the-complete-implementation-guide-3bja); [freeCodeCamp issue 10154](https://www.github.com/freeCodeCamp/freeCodeCamp/issues/10154); [Chess.com daily streaks thread](https://www.chess.com/forum/view/help-support/daily-streaks); [CodeChef daily streak local time](https://discuss.codechef.com/t/daily-streak-doesnt-use-local-time/105617); [Clozemaster streak timezones](https://forum.clozemaster.com/t/streaks-and-how-they-are-counted/1345) [web]
- [Leaderboard cheating: validate scores server-side](https://crux.supercraft.host/blog/leaderboard-cheating-public-leaderboard-server-validation-2026/); [Don't trust the score: server-authoritative validation](https://dev.to/gowtham_r_2002/dont-trust-the-score-building-server-authoritative-validation-for-a-prize-based-mobile-game-246i); [How I hacked a Firebase leaderboard in 5 minutes](https://groups.google.com/g/firebase-talk/c/ATd7CaqF3E4) [web]
- [Designing a streak system: UX and psychology (Smashing Magazine, 2026)](https://smashingmagazine.com/2026/02/designing-streak-system-ux-psychology/); [Streaks are about losing: study of 859 streak designs (Mobbin)](https://mobbin.com/blog/streaks-are-about-losing-a-study-of-859-streak-designs); [Do streaks build habits or just delay churn? (Product Hunt)](https://www.producthunt.com/p/general/do-streaks-build-habits-or-just-delay-churn) [web; practitioner opinion, no primary retention data verified]
- PROJECT.md (/Users/gcancio/DEVELOPMENT/pushgym/.planning/PROJECT.md) for the rules analyzed in the **(SPEC)** pitfalls [exp]
- Items tagged `[exp]` (iOS `playsinline`/gesture rules, in-app browser camera limits, iOS web push requiring Home Screen install, Safari ITP storage limits, safety/rhabdomyolysis concern) are established engineering knowledge not independently verified in this session; confirm during phase-level research.

---
*Pitfalls research for: browser-based camera-counted push-up habit game*
*Researched: 2026-11-26*
