# Feature Research

**Domain:** Browser-based camera-counted daily push-up habit game (rep counter + streak/habit gamification + builder game with decay + social rankings)
**Researched:** 2026-11-26
**Confidence:** MEDIUM. Genre patterns (Duolingo, Forest, Finch, Habitica, Strava) are well established and cross-checked across several sources. The seam rates plain web search as LOW, so quantitative claims (retention uplifts, accuracy numbers) are marked unverified. The one primary source (JMIR mHealth 2026) is cited where used.

## Feature Landscape

### Table Stakes (Users Expect These)

Missing any of these and the product feels broken or untrustworthy. Several are not in PROJECT.md Active and should be added.

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| Live rep count on screen, large and readable from 1-2 m away | Every rep counter shows the number big; the user is on the floor, not holding the phone | LOW | Add a per-rep tick sound/haptic with a mute toggle. This is not "voice counting" (Out of Scope). |
| Camera permission flow and graceful denial/error states | Camera apps live or die on first-run permission UX; Safari/iOS prompts are fragile | MEDIUM | Must not consume the daily attempt on a permission failure. |
| Pre-attempt framing check ("we can see you") that does NOT use the attempt | Accuracy depends heavily on camera angle and distance (JMIR 2026: diagonal view at ~90-200 cm gave best detection, front at 360 cm was worst) | MEDIUM | Live body-detected indicator or skeleton overlay plus a short "place your phone like this" guide. Critical because the attempt is once per day. |
| Start countdown / get-in-position grace before counting | The 5 s inactivity rule would otherwise close the attempt while the user is still getting down | LOW | Spec gap: define whether the 5 s timer starts only after the first rep. See Spec Ambiguities below. |
| Clear attempt-closed state and "used today" state on Push! | Core loop; once-per-day must be obvious | LOW | Already in Active. Show "next attempt in HH:MM". |
| Server-enforced one attempt/day with a defined day boundary (timezone) | Rankings and streaks are meaningless otherwise | MEDIUM | Already a Constraint. Decide the boundary (user-local midnight vs fixed) before building streak and decay logic. |
| Accounts with low-friction sign-up (magic link or OAuth) | Server state, friends and rankings require identity | MEDIUM | Avoid password-first flows. |
| Visible streak counter and a calendar/history of attempts | Table stakes of every streak app (Duolingo, Habitica, Finch) | LOW | Personal best, total, current streak, last N attempts. Data already exists. |
| Reward feedback moment (animation) after the attempt | Gamified apps all have a payoff beat; the user earned it | MEDIUM | Already in Active (total, each bonus, coins). Count-up must exactly match the credited coins. |
| Unmistakable machine state visuals (shining/dimmed/greyish/broken) | Decay is only motivating if it is legible at a glance | MEDIUM | Art/asset heavy. Four states per machine type multiplies assets; use filters/shaders on one base sprite where possible. |
| "While you were away" recap when returning after missed days | Decay happens offline; the user must understand what happened and why | LOW-MEDIUM | Decay should be computed lazily on open from the last-attempt date, then explained. A silent change feels like a bug. |
| Shop with price, affordability state and confirmation | Any spend mechanic needs a clear "can't afford yet" and a mis-tap guard | LOW | Buying is irreversible (no selling), so confirm. |
| Drag-and-drop machine placement that works on touch | Builder games assume direct manipulation; "anywhere you choose" is in the spec | MEDIUM-HIGH | Biggest UI risk in the build half. Snap-to-grid still counts as "anywhere" and is far cheaper. |
| Leaderboard with your own position pinned even if outside top 10 | Standard (Strava, Duolingo leagues) | LOW-MEDIUM | Already in Active. Needs a rank query, not a full sort per request. |
| Friend add by shareable link or exact username, plus accept/decline | Friend requests are useless if you cannot find the person | MEDIUM | PROJECT.md says "send friend requests" but not how to find people. A share link and username search are needed. Without discovery, friends-only ranking is empty. |
| Display name and basic moderation on the global ranking | Names appear publicly to strangers | LOW-MEDIUM | Unique handle, length limit, profanity filter, block/remove-friend. |
| Privacy statement for camera use (video stays on device) | Users are wary of cameras, and on-device processing is a selling point | LOW | Process frames locally; never upload video. Only the integer count leaves the device. |
| Weekly reset with a "last week" result | Weekly boards are expected to show how you finished | LOW | Reset is in Active. A one-line recap of last week's rank/points is cheap and expected. |

### Differentiators (Competitive Advantage)

Aligned with Core Value: one daily camera-counted attempt that visibly grows or erodes your gym.

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| Decay ladder on the most recent machine (dim -> grey -> broken forever) | Rare combination: Forest/Finch/Duolingo punish softly or not at all; Habitica punishes abstractly (HP). Visible, specific, permanent loss makes stakes concrete | MEDIUM | The 2-day dim/grey stages are themselves a built-in grace window (see Anti-Features: streak freeze). |
| Camera counting with no hardware or install | Most competing push-up counters are native apps; browser + instant start is a real wedge | HIGH | Main technical risk per PROJECT.md. Counting quality is the product. |
| One attempt per day scarcity | Turns the attempt into a daily ritual and event rather than a workout log | LOW | Cheap to build, huge for identity. Makes the framing check and failure handling essential. |
| Additive bonus stack revealed one by one | Makes streak/record/above-average feel earned and legible | LOW-MEDIUM | Animation is the feature; the math is trivial. |
| Medals on the gym wall (milestones auto-hang) | Collection display that lives in the gym, not a hidden badge screen | LOW-MEDIUM | Non-purchasable, so they signal genuine training. |
| Gym value ranking (cost of non-broken machines) | A ranking that rewards both earning and preserving; decay directly moves your rank | LOW | Rank changes from decay create reasons to come back. |
| Weekly points ranking counting bonuses | Rewards consistency over one-off effort; weekly reset keeps newcomers in the race | LOW | Already in Active. |
| Global board with one-tap friends filter | Stranger competition plus a social circle one tap away | LOW | Already in Active. |
| Shareable result card (image via Web Share API) | Cheap acquisition loop that does not require public profiles | LOW-MEDIUM | Not in PROJECT.md. Share only a static image of the day's result and gym; no profile page, so it does not conflict with the Out of Scope "public profiles". Candidate P2. |
| Position-change feedback ("you moved from #14 to #9") after attempt or purchase | Closes the loop between action and rank; already implied by "position updates" | LOW | Show the delta, not only the new rank. |

### Anti-Features (Commonly Requested, Often Problematic)

| Feature | Why Requested | Why Problematic | Alternative |
|---------|---------------|-----------------|-------------|
| Manual entry of push-up count when the camera fails | Fixes frustration when counting misfires | Destroys leaderboard trust and the "counted by camera" core value | Pre-attempt framing check, better detection tuning, and a defined policy for technical failure (see Spec Ambiguities) |
| Streak freeze / vacation mode / paid repair | Duolingo ships freezes; users hate losing long streaks; common request | Conflicts with Out of Scope ("breaking forever is the punishment", no repair, no monetization). It also removes the stakes that define the product | The dim/grey stages already give a 2-day grace before anything breaks, and training again restores them. Revisit only if retention data shows churn at the breaking point |
| Extra attempts, paid revive, paid machines | Obvious monetization | Rankings would measure who pays, not who trains (Out of Scope, Constraint) | None in v1 |
| Technique/form scoring ("go lower") | Competing counters market form feedback | Out of Scope; also moves from counting to coaching and raises liability and accuracy expectations | Count or don't count against a fixed rule |
| Routines, plans, guided workouts, other exercises | Fitness app default scope | Out of Scope; dilutes the one-attempt ritual | Stay push-ups only |
| Public profiles / visiting other gyms | Social proof, curiosity | Out of Scope; adds privacy, moderation and rendering load | Ranking shows name and value only; share-card is a static image |
| Selling or reselling machines | Players want to rebalance | Out of Scope; breaks the gym-value fairness and decay stakes | None |
| Login/daily-open bonus coins independent of training | Standard idle-game retention hook | Decouples coins from training and breaks "ranking measures training" | Coins only from attempts |
| Chat, comments, likes, activity feed | "Social" checkbox | Moderation burden and scope explosion for a validation-stage product | Friends list plus leaderboard is enough |
| Leagues with promotion/demotion tiers | Duolingo leagues drive engagement | Extra systems on top of two boards; weekly reset already gives the same cycle | Keep the two lists |
| Storing or uploading workout video | "Proof" against cheating | Privacy burden, cost, and loses the on-device selling point | Server-side plausibility checks on the submitted count |
| Native-app-style push notifications as a hard dependency | Reminders are the top retention lever in habit apps | iOS web push generally requires an installed home-screen PWA, which collides with "nothing to install" (verify during stack research) | Optional email reminder in v1.x; optional PWA push later |

## Feature Dependencies

```
Accounts/auth
    └──requires──> Server-enforced one attempt per day (and day boundary/timezone rule)
                       └──requires──> Camera counting + framing check
                                          └──requires──> Attempt result (count)
                                                             ├──> Bonuses (avg, streak, record)
                                                             │        └──> Coins credited + reward animation
                                                             │                   └──> Shop / buy machine
                                                             │                              └──> Placement (persisted)
                                                             │                                     └──> Gym value
                                                             │                                            └──> Gym ranking
                                                             ├──> Streak ──> Streak medals
                                                             ├──> Weekly points ──> Weekly ranking (+ weekly reset)
                                                             └──> Milestone medals (single attempt, cumulative)

Last-attempt date ──> Decay (lazy, computed on open)
                          ├──> Machine states (visual) and restore-on-training
                          ├──> Broken machine excluded from gym value ──> Gym ranking
                          └──> "While you were away" recap

Display name/handle ──> Leaderboards (public names) and Friend discovery
Friend discovery (link/username) ──> Friend requests ──> Friends-only filter on both rankings

Share card ──enhances──> Attempt result + Gym render
Reminders ──enhances──> Streak/decay retention (conflicts with "no install" if push)
Manual count entry ──conflicts──> Ranking integrity
Streak freeze/repair ──conflicts──> Decay design / Out of Scope
```

### Dependency Notes

- **Everything economic requires a trustworthy count:** camera counting plus the framing check are the foundation. If accuracy is poor, coins, ranking and decay all inherit the distrust, so counting quality gates the whole roadmap.
- **Decay requires a defined day boundary:** the timezone/day rule must exist before streaks, decay and weekly reset, because all three read "day".
- **Decay should be computed lazily from last-attempt date**, not by a nightly job that mutates state. That avoids missed-job bugs and makes the recap and restore rules deterministic.
- **Gym ranking requires decay and shop:** gym value changes with purchases and breakage; ranking is meaningless before both exist. Weekly ranking only needs attempts and can ship earlier.
- **Friends-only filter requires friend discovery:** requests alone are not enough; a share link or handle search is the practical unlock.
- **Placement requires the shop but not the rankings:** it can ship before any social feature.
- **Medals depend on attempt history, not the shop:** cheap to add once attempts and streaks are stored.

## Spec Ambiguities Worth Resolving Before Requirements

These are not new features but gaps in PROJECT.md that genre experience shows will bite.

1. **What counts as an attempt consumed?** Camera error, permission denied, tab closed mid-set, phone call, zero push-ups. Recommend: attempt is consumed only once the first rep is counted; zero-rep or technical-failure sessions do not burn it.
2. **Does a 0-rep or very low attempt keep the streak alive?** Duolingo's reported experiment of decoupling the streak from the daily goal (lower bar, more streaks kept; the 40% figure is unverified) suggests keeping the streak threshold low, e.g. at least 1 counted push-up.
3. **5 s inactivity timer start:** before or after the first rep? Recommend after the first rep, with a countdown before.
4. **Day boundary:** user-local midnight vs fixed UTC. Local is friendlier; travel/DST needs a rule.
5. **Cheating surface:** the server cannot see the camera, only the posted count. Add rate limits, server-side plausibility caps (reps vs elapsed time), and outlier flagging for the global boards. Research on gamified fitness apps shows leaderboards attract cheating and no anti-cheat is airtight (Strava removed millions of "impossible" entries), so scale effort to a validation-stage product.
6. **Decay with 0 or 1 machine:** define behavior for new players so day 1 of play is never punishing (a starter machine or a no-decay-until-first-purchase rule).
7. **Rep definition:** the depth/angle threshold that makes a push-up count is a product rule, not technique correction, but must be fixed and consistent.

## MVP Definition

### Launch With (v1)

- [ ] Accounts + server-enforced once-per-day attempt with defined day boundary: integrity foundation
- [ ] Camera counting with framing check, countdown, on-screen count and sound tick: Core Value
- [ ] Coins with the three additive bonuses and the reward animation: the payoff loop
- [ ] Shop, purchase, placement with persistence (snap-to-grid acceptable): the builder half
- [ ] Decay with four visual states, restore rule, lazy computation and "while you were away" recap: the differentiating stakes
- [ ] Medals on the wall (consecutive days, single-attempt, cumulative): collection layer, cheap
- [ ] Handles, friend requests with share-link/handle discovery, both rankings with own position and friends toggle, weekly reset: social layer
- [ ] History/calendar, personal best, streak display: table stakes for habit apps

### Add After Validation (v1.x)

- [ ] Optional email reminder (or PWA push): trigger is observed churn after first missed day
- [ ] Shareable result card: trigger is organic sharing or a need for acquisition
- [ ] Last-week recap and rank-delta polish
- [ ] Anti-cheat hardening and report/block tooling: trigger is the first suspicious entries on the boards

### Future Consideration (v2+)

- [ ] Streak-protection mechanic (non-paid): only if data shows the breaking point is the churn cliff and the design intent allows it
- [ ] Seasonal or themed machines/medals: after the catalog proves engaging
- [ ] Monetization: Out of Scope for v1; any later form must not touch rankings or attempts

## Feature Prioritization Matrix

| Feature | User Value | Implementation Cost | Priority |
|---------|------------|---------------------|----------|
| Camera counting + framing check | HIGH | HIGH | P1 |
| Once-per-day server enforcement + accounts | HIGH | MEDIUM | P1 |
| Coins, bonuses, reward animation | HIGH | MEDIUM | P1 |
| Shop + placement + persistence | HIGH | MEDIUM-HIGH | P1 |
| Decay + states + restore + recap | HIGH | MEDIUM | P1 |
| Weekly + gym rankings with own position, friends filter | HIGH | MEDIUM | P1 |
| Friend discovery (link/handle) and requests | HIGH | MEDIUM | P1 |
| Handles + basic name moderation | MEDIUM | LOW-MEDIUM | P1 |
| Medals on wall | MEDIUM | LOW-MEDIUM | P1 |
| History/calendar/streak display | MEDIUM | LOW | P1 |
| Technical-failure policy (attempt not burned) | HIGH | LOW | P1 |
| Email reminders | MEDIUM | LOW-MEDIUM | P2 |
| Share card | MEDIUM | LOW-MEDIUM | P2 |
| Anti-cheat hardening | MEDIUM | MEDIUM | P2 |
| Rank-delta feedback / last-week recap | LOW-MEDIUM | LOW | P2 |
| PWA push notifications | MEDIUM | MEDIUM | P3 |
| Streak-protection mechanic | MEDIUM | LOW | P3 (conflicts with design intent) |

**Priority key:**
- P1: Must have for launch
- P2: Should have, add when possible
- P3: Nice to have, future consideration

## Competitor Feature Analysis

| Feature | Camera push-up counters (PushX, Setshot, RepStandard, PushUp Counter listings) | Duolingo | Forest / Finch / Habitica | Strava | Our Approach |
|---------|------|----------|----------------------|--------|--------------|
| Rep counting | On-device pose detection in native apps; reviews cite missed or false counts | n/a | n/a | n/a | Browser-based; add framing check, since angle and distance drive accuracy |
| Streaks | Basic counters/calendars | Core feature; Streak Freeze as a safety net | Habitica resets streak and costs HP (reported anxiety); Finch designs out penalties | n/a | Streak feeds an additive bonus; the decay ladder is the consequence |
| Penalty for missing | None | Streak loss (softened by freezes) | Forest: tree withers only on in-session phone use; Finch: pets never die; Habitica: HP loss | n/a | Visible, specific, permanent loss with a 2-day restorable window |
| Virtual world/collection | Rare | Light (cosmetics) | Forest: grow forest; Finch: pet and rooms; Habitica: gear and pets | n/a | Player-arranged gym is the progress surface |
| Social competition | Mostly none | Leagues, friend streaks | Habitica parties; Forest friends | Segments and global leaderboards, anti-cheat integrity tooling | Two boards, global with friends filter |
| Reminders | Often | Aggressive, central | Present | Present | Not table stakes at launch; web constraints (see Anti-Features) |
| Monetization | Subscriptions common | Subscription plus gem/freeze economy | Subscription/IAP | Subscription | None in v1 |

## Sources

- JMIR mHealth 2026, smartphone camera placement for push-up and squat counting: https://mhealth.jmir.org/2026/1/e82412/ (primary study; MEDIUM-HIGH, but lab conditions)
- Duolingo blog, "how duolingo streak builds habit": https://blog.duolingo.com/how-duolingo-streak-builds-habit (first party; loss aversion framing, Streak Freeze up to two)
- Mobbin, "streaks are about losing: a study of 859 streak designs": https://mobbin.com/blog/streaks-are-about-losing-a-study-of-859-streak-designs (secondary; LOW-MEDIUM)
- Habit Doom, "Streak Anxiety: Habit Trackers That Forgive": https://habitdoom.com/blog/streak-anxiety-habit-trackers (vendor-biased; LOW). Habitica/Finch comparison posts (goalsandprogress.com, habi.app) for the Habitica HP anxiety and Finch no-death design (LOW; anecdotal)
- "Embracing cheating in gamified fitness applications": https://runi.ac.il/media/ywynp5m4/embracing-cheating-in-gamified-fitness-applications.pdf and PMC10403254 (preregistered study on competitive gamification and intrinsic motivation; MEDIUM)
- Strava leaderboard integrity coverage: https://runningmagazine.ca/the-scene/strava_removes_6-5_million_impossible_performances_from_leaderboards/ (LOW-MEDIUM, secondary)
- App Store listings (PushX, Setshot, PushUp Counter) and Product Hunt RepStandard for competitor scope; vendor claims unverified (LOW)
- Unverified/needs checking in later phases: Duolingo "40% more 7-day streaks" and "3.6x" figures (no primary source found); iOS web push requiring an installed PWA (from training knowledge, verify in STACK research)

---
*Feature research for: browser-based camera-counted push-up habit game*
*Researched: 2026-11-26*
