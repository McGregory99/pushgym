# Requirements: PushGym

**Defined:** 2026-11-26
**Core Value:** One daily push-up attempt, counted accurately by the camera, that visibly grows (or, if skipped, visibly erodes) your own gym.

## v1 Requirements

Requirements for initial release. Each maps to roadmap phases.

### Accounts

- [ ] **AUTH-01**: User can sign in by entering their email and tapping a magic link, with no password
- [ ] **AUTH-02**: The sign-in email also contains a 6-digit code the user can type in PushGym if the link opens in a different browser
- [ ] **AUTH-03**: User stays signed in across visits until they log out
- [ ] **AUTH-04**: User can log out
- [ ] **AUTH-05**: On first sign-in, user picks a unique @handle; offensive handles are rejected
- [ ] **AUTH-06**: User's timezone is stored on sign-up; changing it is limited by a cooldown (about 14 days)

### Camera & Counting

- [ ] **CAM-01**: Before the attempt, user can run a framing check that shows whether the camera sees their whole body; the check does not consume the day's attempt
- [ ] **CAM-02**: The attempt starts with a 3-2-1 countdown
- [ ] **CAM-03**: During the attempt, user sees a large live push-up count that updates on every counted push-up
- [ ] **CAM-04**: The saved count matches the push-ups actually performed: at least 95% of labelled test sets within ±1 rep, across three camera placements and two lighting conditions, on one iPhone (Safari) and one low-end Android (Chrome)
- [ ] **CAM-05**: The attempt closes after 5 seconds without a push-up, counted from the first counted push-up
- [ ] **CAM-06**: The attempt closes when the user leaves the frame (continuous tracking loss of about 2–3 seconds)
- [ ] **CAM-07**: The screen stays on during the attempt (wake lock), with a fallback where unsupported
- [ ] **CAM-08**: Camera video is processed only on the device and is never uploaded; a privacy notice is shown before the first camera use
- [ ] **CAM-09**: The app works in mobile and desktop browsers with nothing to install (iOS Safari, Android Chrome, desktop Chrome/Safari/Firefox)

### Daily Attempt

- [ ] **ATT-01**: Home screen shows two large buttons: *Push!* and *My Gym*
- [ ] **ATT-02**: User can start at most one attempt per local calendar day (new day at local midnight); the limit is enforced by the server
- [ ] **ATT-03**: After the day's attempt, *Push!* shows it is used and when the next attempt becomes available
- [ ] **ATT-04**: If the camera, model or network fails before the first counted push-up, the attempt is voided and the user can try again the same day
- [ ] **ATT-05**: A finished attempt's result is saved even if the connection drops at the end (the app retries until the server confirms)
- [ ] **ATT-06**: The server rejects implausible attempts (push-ups faster than humanly possible, count inconsistent with duration); rejected attempts earn nothing and do not enter rankings

### Economy & Reward

- [ ] **ECON-01**: When the attempt closes, an animation shows the total push-ups, then each earned bonus one by one, then the coins earned
- [ ] **ECON-02**: Coins earned = coins per push-up plus additive bonuses for: above your own average, current streak, new personal record
- [ ] **ECON-03**: A day with no bonus pays only the push-ups
- [ ] **ECON-04**: The coins added to the balance equal the animation's total exactly
- [ ] **ECON-05**: The streak bonus grows with consecutive days up to a fixed cap
- [ ] **ECON-06**: Coins are paid only up to a rewarded push-up cap (about 100–150); the true count is still shown and recorded
- [ ] **ECON-07**: The above-average and record bonuses apply only once the user has a minimum attempt history, so day one gets no free bonus
- [ ] **ECON-08**: User can see their current coin balance

### Gym & Shop

- [ ] **GYM-01**: User can browse a shop of machines with their prices, seeing which ones they can afford
- [ ] **GYM-02**: User can buy an affordable machine after confirming; its price is deducted from the balance
- [ ] **GYM-03**: User places a newly bought machine on any free spot of the gym grid
- [ ] **GYM-04**: User can move placed machines to another free spot
- [ ] **GYM-05**: Machine placement persists across sessions and days
- [ ] **GYM-06**: *My Gym* shows the gym in 3D (Three.js) with each machine in its state (shining, dimmed, greyish, broken), trophies on the wall, and total points
- [ ] **GYM-07**: *My Gym* gives access to the Shop and the Ranking screens

### Decay

- [ ] **DEC-01**: Each missed day advances decay on the most recently bought non-broken machine: 1 missed day dims it, 2 make it greyish, 3 break it forever
- [ ] **DEC-02**: If the user keeps missing days, decay continues in 3-day cycles on the next most recently bought machine, and so on
- [ ] **DEC-03**: Training before a machine breaks restores dimmed or greyish machines to shining
- [ ] **DEC-04**: Broken machines cannot be repaired, and their cost no longer counts toward gym value
- [ ] **DEC-05**: Decay is applied even if the user never opens the app, so rankings always reflect it
- [ ] **DEC-06**: *My Gym* shows which machine will dim or break tomorrow if the user does not train today
- [ ] **DEC-07**: When returning after missed days, user sees a recap of what dimmed or broke while they were away

### Medals

- [ ] **MED-01**: Medals exist for milestones in consecutive days, push-ups in a single attempt, and cumulative total push-ups
- [ ] **MED-02**: Reaching a milestone automatically awards its trophy and hangs it on the gym wall
- [ ] **MED-03**: Medals cannot be bought and never appear in the shop

### Progress

- [ ] **PROG-01**: User can see their current streak and all-time best attempt
- [ ] **PROG-02**: User can open a history/calendar view of days trained and push-ups per day
- [ ] **PROG-03**: After the weekly reset, user sees their final position from the previous week

### Friends

- [ ] **SOC-01**: User can share a personal invite link; whoever opens it and signs in sends them a friend request
- [ ] **SOC-02**: User can search for an exact @handle and send a friend request
- [ ] **SOC-03**: User can accept or decline incoming friend requests from the Ranking screen
- [ ] **SOC-04**: User can remove a friend

### Rankings

- [ ] **RANK-01**: User can see the global top 10 most valuable gyms (gym value = total cost of non-broken machines)
- [ ] **RANK-02**: User can see the global weekly ranking of coins earned this week, bonuses included
- [ ] **RANK-03**: User can switch both rankings to friends only
- [ ] **RANK-04**: Both rankings show the user's own position even when outside the top
- [ ] **RANK-05**: The weekly ranking resets to zero for everyone on Monday at 00:00 UTC
- [ ] **RANK-06**: The user's position updates right after completing an attempt or buying a machine
- [ ] **RANK-07**: Rankings show only each person's @handle and value; there are no public profiles

## v2 Requirements

Deferred to future release. Tracked but not in current roadmap.

### Engagement

- **ENG-01**: User receives an email reminder after a missed day, before a machine breaks
- **ENG-02**: User can share a result card image of the day's attempt (WhatsApp, Instagram)
- **ENG-03**: Web push reminders (needs installed web app on iOS)

### Operations

- **OPS-01**: Economy simulation script to tune prices, bonuses and caps
- **OPS-02**: Admin tooling to review flagged attempts and void-and-recompute coins and rankings

### Accounts

- **AUTH-07**: Sign in with Google or Apple

## Out of Scope

Explicitly excluded. Documented to prevent scope creep.

| Feature | Reason |
|---------|--------|
| Routines, plans, guided workouts | Not a fitness app; it doesn't tell you how to train |
| Technique correction | It counts a push-up or doesn't; never coaches form |
| Other exercises | Push-ups only |
| More than one attempt per day, extra or paid attempts | The daily scarcity is the mechanic |
| Native installable app | Browser only, nothing to install |
| Voice counting reps aloud | Excluded by the author |
| Public profiles / browsing another gym | Rankings show only handle and value |
| Repairing broken machines, streak freezes | Breaking forever is the punishment |
| Selling or reselling machines | No coin recovery |
| Monetization of any kind | Validate the loop first; rankings must measure training, not spending |
| Manual entry of push-up count | Destroys ranking trust |
| Video or photo upload | Privacy cost without proving anything |
| Email + password sign-in | Magic link chosen; passwords add friction and reset flows |
| Friend requests from the ranking list | Invites strangers; link and exact handle only |
| Protection against the cheap-machine "shield" | Accepted as part of the game: it costs coins and space and only shields one 3-day cycle |
| Chat, feeds, leagues | Not core to the loop |

## Traceability

Which phases cover which requirements. Updated during roadmap creation.

| Requirement | Phase | Status |
|-------------|-------|--------|
| AUTH-01 | Phase 2 | Pending |
| AUTH-02 | Phase 2 | Pending |
| AUTH-03 | Phase 2 | Pending |
| AUTH-04 | Phase 2 | Pending |
| AUTH-05 | Phase 2 | Pending |
| AUTH-06 | Phase 2 | Pending |
| CAM-01 | Phase 1 | Pending |
| CAM-02 | Phase 1 | Pending |
| CAM-03 | Phase 1 | Pending |
| CAM-04 | Phase 1 | Pending |
| CAM-05 | Phase 1 | Pending |
| CAM-06 | Phase 1 | Pending |
| CAM-07 | Phase 1 | Pending |
| CAM-08 | Phase 1 | Pending |
| CAM-09 | Phase 1 | Pending |
| ATT-01 | Phase 2 | Pending |
| ATT-02 | Phase 2 | Pending |
| ATT-03 | Phase 2 | Pending |
| ATT-04 | Phase 2 | Pending |
| ATT-05 | Phase 2 | Pending |
| ATT-06 | Phase 2 | Pending |
| ECON-01 | Phase 3 | Pending |
| ECON-02 | Phase 3 | Pending |
| ECON-03 | Phase 3 | Pending |
| ECON-04 | Phase 3 | Pending |
| ECON-05 | Phase 3 | Pending |
| ECON-06 | Phase 3 | Pending |
| ECON-07 | Phase 3 | Pending |
| ECON-08 | Phase 3 | Pending |
| GYM-01 | Phase 4 | Pending |
| GYM-02 | Phase 4 | Pending |
| GYM-03 | Phase 4 | Pending |
| GYM-04 | Phase 4 | Pending |
| GYM-05 | Phase 4 | Pending |
| GYM-06 | Phase 4 | Pending |
| GYM-07 | Phase 6 | Pending |
| DEC-01 | Phase 5 | Pending |
| DEC-02 | Phase 5 | Pending |
| DEC-03 | Phase 5 | Pending |
| DEC-04 | Phase 5 | Pending |
| DEC-05 | Phase 5 | Pending |
| DEC-06 | Phase 5 | Pending |
| DEC-07 | Phase 5 | Pending |
| MED-01 | Phase 4 | Pending |
| MED-02 | Phase 4 | Pending |
| MED-03 | Phase 4 | Pending |
| PROG-01 | Phase 3 | Pending |
| PROG-02 | Phase 3 | Pending |
| PROG-03 | Phase 6 | Pending |
| SOC-01 | Phase 7 | Pending |
| SOC-02 | Phase 7 | Pending |
| SOC-03 | Phase 7 | Pending |
| SOC-04 | Phase 7 | Pending |
| RANK-01 | Phase 6 | Pending |
| RANK-02 | Phase 6 | Pending |
| RANK-03 | Phase 7 | Pending |
| RANK-04 | Phase 6 | Pending |
| RANK-05 | Phase 6 | Pending |
| RANK-06 | Phase 6 | Pending |
| RANK-07 | Phase 6 | Pending |

**Coverage:**
- v1 requirements: 60 total
- Mapped to phases: 60
- Unmapped: 0

---
*Requirements defined: 2026-11-26*
*Last updated: 2026-11-26 after roadmap creation*
