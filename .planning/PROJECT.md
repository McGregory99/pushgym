# PushGym (working title)

## What This Is

A browser app (mobile or desktop, nothing to install) that gives you one attempt per day to do as many push-ups as you can, counts them with the camera, and turns them into coins you spend building a virtual gym — a gym that decays if you stop training. It is for the author and for people who already exercise at home but quit after two weeks because they can't see progress.

## Core Value

One daily push-up attempt, counted accurately by the camera, that visibly grows (or, if skipped, visibly erodes) your own gym.

## Requirements

### Validated

(None yet — ship to validate)

### Active

**Daily attempt (camera counting)**
- [ ] *Push!* starts the day's attempt; available once per day only
- [ ] Camera counts push-ups in real time while you do them
- [ ] Attempt closes after 5 seconds with no push-up, or when you leave the frame
- [ ] Saved count matches the push-ups actually performed
- [ ] After the day's attempt, *Push!* shows it's used and no new attempt is possible until tomorrow

**Reward**
- [ ] When the attempt closes, an animation shows: total push-ups → each earned bonus one by one → coins earned
- [ ] Bonuses: above your average, streak of N days, new personal record
- [ ] Bonuses are **additive** (e.g. +25% above average, +X% per streak step, +50% record) — exact values tuned during planning
- [ ] A day with no bonus pays push-ups only
- [ ] Coins earned are added to the balance and match the animation's total

**Build the gym**
- [ ] Shop lists machines with prices from a catalog
- [ ] Buying a machine deducts its price from the balance
- [ ] Player places the machine anywhere they choose in the gym, and can move machines later
- [ ] Placement persists across sessions/days

**Medals**
- [ ] Milestones: consecutive days, push-ups in a single attempt, cumulative total
- [ ] Reaching a milestone automatically hangs a trophy on the gym wall
- [ ] Trophies cannot be bought with coins and are not in the shop

**Decay**
- [ ] Missing days drives decay on the **most recently bought** non-broken machine: day 1 missed → dimmed, day 2 → greyish, day 3 → broken forever
- [ ] Decay continues in **3-day cycles**: day 4 the next most recent machine starts dimming, greyish on day 5, broken on day 6, and so on
- [ ] Training again before a machine breaks restores dimmed/greyish machines to shining (confirmed — only broken is permanent)
- [ ] A broken machine's cost no longer counts toward gym value

**Social & rankings**
- [ ] Send, receive and accept friend requests
- [ ] Ranking 1: top 10 most valuable gyms (gym value = cost of non-broken machines)
- [ ] Ranking 2: weekly points = coins earned **including bonuses** during the current week
- [ ] Both rankings are **global**, with a toggle to show friends only
- [ ] Both rankings show your own position even if outside the top
- [ ] Weekly ranking resets to zero for everyone at the start of the week
- [ ] Your position updates after buying a machine or completing an attempt

**Screens**
- [ ] Home: two big buttons — *Push!* and *My Gym*
- [ ] *My Gym*: machines with their state (shining/dimmed/greyish/broken), trophies on the wall, total points; entry to Shop and Ranking
- [ ] Shop: buy machines with coins
- [ ] Ranking: the two lists with your position; friend requests sent/accepted here

### Out of Scope

- Routines, plans and guided workouts — it's not a fitness app; it doesn't tell you how to train
- Technique correction — it counts a push-up or doesn't, never says "go lower"
- Other exercises — push-ups only
- More than one attempt per day — the scarcity is the mechanic
- Native installable app — browser only
- Voice counting reps aloud during training
- Public profiles / browsing another person's gym — ranking shows only name and value
- Repairing broken machines — breaking forever is the punishment
- Selling/reselling machines for coins
- Monetization of any kind in v1 — validate the loop first; paying to revive machines, extra attempts or paid machines would make rankings measure who pays, not who trains

## Context

- Source: "El Plano" spec written by the author (12 Sep 2026), lane "kilómetros"
- Greenfield, empty repo
- Camera-based rep counting in the browser is the main technical risk (pose detection on mobile browsers, framing, lighting)
- Persistent data: per person (name, unspent coins, all-time best, current streak, last attempt date); per attempt (day, push-ups, bonuses applied, coins earned); per owned machine (type, cost, state, position); per medal earned (which, when); per friendship (requester, addressee, pending/accepted); catalog (machines + prices, medals + criteria); weekly ranking (current week start)
- Rankings, friends and the once-per-day rule imply user accounts and server-side state

## Constraints

- **Platform**: Web only, works on mobile and desktop browsers — no install
- **Fairness**: Rankings must keep measuring training, not spending — rules out pay-to-win mechanics
- **Integrity**: One attempt per day must be enforced server-side, not just in the UI
- **Graphics**: Gym scene built with Three.js (not PixiJS) — author's choice; needs 3D (glTF) machine assets in four visual states

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Decay targets the most recently bought machine | Predictable: you know what you're risking | — Pending |
| Decay repeats in 3-day cycles per machine | Steady, legible erosion rather than instant wipe-out | — Pending |
| Training before a machine breaks restores it to shining | The dim/greyish days are a grace window; only broken is permanent | — Pending |
| Bonuses add, not multiply | Linear growth, easy to understand and balance; long streaks don't blow up the economy | — Pending |
| Weekly ranking counts coins including bonuses | Rewards consistency (streaks count) | — Pending |
| Rankings global with friends-only filter | Competition with everyone, social circle one tap away | — Pending |
| No monetization in v1 | Validate the core loop first; protect ranking fairness | — Pending |
| Sign-in by magic link only (plus 6-digit code fallback) | No passwords, lowest friction without third-party providers | — Pending |
| Day boundary at the user's local midnight, timezone change cooldown | Natural for users; cooldown blocks timezone-hopping for a second attempt | — Pending |
| Weekly ranking resets Monday 00:00 UTC for everyone | One instant keeps the global board comparable | — Pending |
| Cheap-machine "shield" accepted | Costs coins and space, only shields one 3-day cycle | — Pending |
| Gym rendered with Three.js (three 0.187 + @react-three/fiber 9 + drei), replacing the researched PixiJS option | Author's choice: a 3D gym; R3F 9 peers with React 19 (<19.4) | — Pending |
| MediaPipe Tasks Vision runs in the browser with wasm + model self-hosted on our domain | No runtime dependency on Google's CDN, pinned versions, camera video never leaves the device | — Pending |

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `/gsd-transition`):
1. Requirements invalidated? → Move to Out of Scope with reason
2. Requirements validated? → Move to Validated with phase reference
3. New requirements emerged? → Add to Active
4. Decisions to log? → Add to Key Decisions
5. "What This Is" still accurate? → Update if drifted

**After each milestone** (via `/gsd-complete-milestone`):
1. Full review of all sections
2. Core Value check — still the right priority?
3. Audit Out of Scope — reasons still valid?
4. Update Context with current state

---
*Last updated: 2026-11-26 after initialization*
