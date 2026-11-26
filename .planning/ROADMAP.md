# Roadmap: PushGym

## Overview

PushGym is built risk-first, in seven vertical slices. It starts with the riskiest promise: camera counting that is accurate on real phones, proven against a labelled accuracy gate before anything is built on top of it. Next, the attempt becomes personal and scarce (accounts plus one server-enforced attempt per local day). Attempts then turn into coins and visible progress. Coins buy machines for a 3D gym that also collects trophies. Skipped days erode that gym. Finally, gyms and weekly effort go on global rankings, then on friends-only rankings. Every phase leaves a working browser app that a person can use end to end.

**Accuracy gate:** Phase 3 (economy) does not start until the Phase 1 counting accuracy contract (CAM-04) passes on real devices. If it fails, the counting approach is revisited before any economy work.

## Phases

**Phase Numbering:**
- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions (marked with INSERTED)

Decimal phases appear between their surrounding integers in numeric order.

- [ ] **Phase 1: Accurate Push-Up Counting** - Anyone can open PushGym in a browser and have a set of push-ups counted live and accurately by the camera, on device
- [ ] **Phase 2: Accounts & Daily Attempt** - Users sign in by magic link, pick a handle, and get exactly one server-enforced attempt per local day that is saved reliably
- [ ] **Phase 3: Coins, Bonuses & Progress** - Each finished attempt pays coins through an animated bonus breakdown; users see balance, streak, best and history
- [ ] **Phase 4: Gym, Shop & Medals** - Users spend coins on machines, place them in a 3D gym, and earn trophies that hang on the wall automatically
- [ ] **Phase 5: Decay** - Missed days dim, grey and finally break the newest machines, with a warning before and a recap after
- [ ] **Phase 6: Global Rankings** - Users compare gym value and weekly coins against everyone, always see their own position, and race again every Monday
- [ ] **Phase 7: Friends** - Users add friends by invite link or exact handle and filter both rankings to friends only

## Phase Details

### Phase 1: Accurate Push-Up Counting
**Goal**: A person can open PushGym in their browser, frame themselves, do a set of push-ups, and see every push-up counted live and correctly, without the video ever leaving the device
**Mode:** mvp
**Depends on**: Nothing (first phase)
**Requirements**: CAM-01, CAM-02, CAM-03, CAM-04, CAM-05, CAM-06, CAM-07, CAM-08, CAM-09
**Success Criteria** (what must be TRUE):
  1. User opens PushGym's public HTTPS address in iOS Safari, Android Chrome, or desktop Chrome/Safari/Firefox, installs nothing, and sees a privacy notice saying the video stays on the device before the camera is first used
  2. User runs a framing check that tells them whether the camera sees their whole body, then starts a set with a 3-2-1 countdown and sees a large live count that goes up on every counted push-up
  3. The set closes by itself 5 seconds after the last counted push-up (the timer never runs before the first one) or after about 2-3 seconds out of frame, and the screen does not go to sleep during the set
  4. On one iPhone (Safari) and one low-end Android phone (Chrome), at least 95% of labelled test sets, recorded across three camera placements and two lighting conditions, end with a count within plus or minus 1 of the push-ups actually done
  5. During a set, the browser's network activity shows no video or image sent anywhere; the camera feed is processed only on the device
**Plans**: TBD
**UI hint**: yes

### Phase 2: Accounts & Daily Attempt
**Goal**: Users have their own account and exactly one attempt per local day, enforced by the server, with a result that is saved even when the device or network misbehaves
**Mode:** mvp
**Depends on**: Phase 1
**Requirements**: AUTH-01, AUTH-02, AUTH-03, AUTH-04, AUTH-05, AUTH-06, ATT-01, ATT-02, ATT-03, ATT-04, ATT-05, ATT-06
**Success Criteria** (what must be TRUE):
  1. User signs in by entering their email and tapping the magic link, or by typing the 6-digit code from the same email when the link opens in another browser; they stay signed in across visits until they log out
  2. On first sign-in, user picks a unique @handle (taken or offensive handles are refused) and their timezone is saved; changing the timezone again within the cooldown is refused
  3. The home screen shows two large buttons, Push! and My Gym; after the day's attempt, Push! shows it is used and when the next attempt opens (local midnight), and a second attempt the same day is refused by the server even if the UI is bypassed
  4. If the camera, model or network fails before the first counted push-up, the attempt is voided and the user can try again the same day; running the framing check never uses up the day
  5. A finished attempt is saved even if the connection drops at the end (the app keeps retrying until the server confirms), and an implausible attempt (push-ups faster than humanly possible, or a count that does not fit the duration) is rejected and marked as not counting
**Plans**: TBD
**UI hint**: yes

### Phase 3: Coins, Bonuses & Progress
**Goal**: Every finished attempt turns into coins through an animated, exact bonus breakdown, and users can see their balance and their progress over time
**Mode:** mvp
**Depends on**: Phase 2 (and the Phase 1 accuracy gate passed)
**Requirements**: ECON-01, ECON-02, ECON-03, ECON-04, ECON-05, ECON-06, ECON-07, ECON-08, PROG-01, PROG-02
**Success Criteria** (what must be TRUE):
  1. When the attempt closes, an animation shows the total push-ups, then each earned bonus one by one, then the coins earned, and the balance goes up by exactly that total
  2. Coins equal coins per push-up plus additive bonuses for beating your own average, your current streak, and a new personal record; a day with no bonus pays only the push-ups, and the streak bonus stops growing at its cap
  3. A brand-new user's first attempts get no above-average or record bonus, and push-ups above the rewarded cap are still shown and recorded but earn no coins
  4. User can see their coin balance, current streak and all-time best attempt, and can open a history/calendar view of the days trained with push-ups per day
**Plans**: TBD
**UI hint**: yes

### Phase 4: Gym, Shop & Medals
**Goal**: Users spend their coins building their own 3D gym, and their milestones appear on its wall as trophies that coins cannot buy
**Mode:** mvp
**Depends on**: Phase 3
**Requirements**: GYM-01, GYM-02, GYM-03, GYM-04, GYM-05, GYM-06, MED-01, MED-02, MED-03
**Success Criteria** (what must be TRUE):
  1. User browses a shop of machines with their prices and can tell which ones they can afford; buying one after confirming deducts its price from the balance
  2. User places a newly bought machine on any free spot of the gym grid and can later move it to another free spot; the layout is the same after closing the app and returning on another day
  3. My Gym shows the gym in 3D (Three.js) with every owned machine where it was placed, the trophies on the wall, and the total points
  4. Reaching a milestone in consecutive days, push-ups in one attempt, or cumulative push-ups hangs its trophy on the gym wall automatically, including milestones reached before medals existed
  5. Trophies never appear in the shop and cannot be bought with coins
**Plans**: TBD
**UI hint**: yes

### Phase 5: Decay
**Goal**: Skipping days visibly costs the user their newest machines, in a predictable way they can see coming and recover from before it is too late
**Mode:** mvp
**Depends on**: Phase 4
**Requirements**: DEC-01, DEC-02, DEC-03, DEC-04, DEC-05, DEC-06, DEC-07
**Success Criteria** (what must be TRUE):
  1. After 1 missed day the most recently bought non-broken machine shows dimmed, after 2 greyish, after 3 broken; if the user keeps missing days, the next most recent machine goes through the same 3-day cycle, and so on
  2. Training again before a machine breaks restores every dimmed or greyish machine to shining; a broken machine stays broken, offers no repair, and its cost no longer counts toward gym value
  3. My Gym tells the user which machine will dim or break tomorrow if they do not train today
  4. A user returning after missed days sees a recap screen of what dimmed or broke while they were away
  5. Decay lands on the right days even for a user who never opens the app: their machine states and gym value are already updated the next time anything reads them
**Plans**: TBD
**UI hint**: yes

### Phase 6: Global Rankings
**Goal**: Users can see how their gym and their week compare with everyone, with their own position always visible and a fresh weekly race every Monday
**Mode:** mvp
**Depends on**: Phase 5
**Requirements**: GYM-07, RANK-01, RANK-02, RANK-04, RANK-05, RANK-06, RANK-07, PROG-03
**Success Criteria** (what must be TRUE):
  1. From My Gym, user opens the Shop and the Ranking screen; Ranking shows the global top 10 most valuable gyms (non-broken machines only) and the global weekly ranking of coins earned this week, bonuses included
  2. Both rankings show the user's own position even when they are outside the top, and show only each person's @handle and value, with no way to open anyone's profile or gym
  3. Right after finishing an attempt or buying a machine, the user's value and position in the rankings are updated
  4. At Monday 00:00 UTC the weekly ranking starts from zero for everyone, and afterwards the user sees their final position from the previous week
**Plans**: TBD
**UI hint**: yes

### Phase 7: Friends
**Goal**: Users can bring their own circle into PushGym and compete with just them
**Mode:** mvp
**Depends on**: Phase 6
**Requirements**: SOC-01, SOC-02, SOC-03, SOC-04, RANK-03
**Success Criteria** (what must be TRUE):
  1. User shares a personal invite link; whoever opens it and signs in sends them a friend request
  2. User searches for an exact @handle and sends a friend request; there is no browsing of other users
  3. On the Ranking screen, user accepts or declines incoming friend requests and can remove an existing friend
  4. User switches both rankings to friends only and still sees their own position there
**Plans**: TBD
**UI hint**: yes

## Progress

**Execution Order:**
Phases execute in numeric order: 1 → 2 → 3 → 4 → 5 → 6 → 7

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Accurate Push-Up Counting | 0/TBD | Not started | - |
| 2. Accounts & Daily Attempt | 0/TBD | Not started | - |
| 3. Coins, Bonuses & Progress | 0/TBD | Not started | - |
| 4. Gym, Shop & Medals | 0/TBD | Not started | - |
| 5. Decay | 0/TBD | Not started | - |
| 6. Global Rankings | 0/TBD | Not started | - |
| 7. Friends | 0/TBD | Not started | - |
