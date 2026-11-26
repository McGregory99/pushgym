<!-- GSD:project-start source:PROJECT.md -->

## Project

**PushGym (working title)**

A browser app (mobile or desktop, nothing to install) that gives you one attempt per day to do as many push-ups as you can, counts them with the camera, and turns them into coins you spend building a virtual gym — a gym that decays if you stop training. It is for the author and for people who already exercise at home but quit after two weeks because they can't see progress.

**Core Value:** One daily push-up attempt, counted accurately by the camera, that visibly grows (or, if skipped, visibly erodes) your own gym.

### Constraints

- **Platform**: Web only, works on mobile and desktop browsers — no install
- **Fairness**: Rankings must keep measuring training, not spending — rules out pay-to-win mechanics
- **Integrity**: One attempt per day must be enforced server-side, not just in the UI
- **Graphics**: Gym scene built with Three.js (not PixiJS) — author's choice; needs 3D (glTF) machine assets in four visual states

<!-- GSD:project-end -->

<!-- GSD:stack-start source:research/STACK.md -->

## Technology Stack

## Recommendation in one paragraph

## Recommended Stack

### Core Technologies

| Technology | Version | Purpose | Why Recommended | Confidence |
|------------|---------|---------|-----------------|------------|
| Node.js | 24 LTS ("Krypton", v24.22.x) | Runtime for dev/build/server | Active LTS, satisfies every engine constraint found: supabase-js `>=22`, Vite 8 `>=20.19`, Next `>=20.9`. Node 26 is also LTS now; use it only if Vercel's runtime list includes it when you deploy | MEDIUM |
| TypeScript | **6.0.3** (pin `~6.0`) | Language | TS 7.0.2 (native port) is `latest` on npm but `typescript-eslint` caps its peer at `<6.1.0`, and nothing I verified certifies Next/Vitest/Biome against 7. Stay on 6.0.x for v1, revisit at the first milestone boundary | MEDIUM |
| Next.js | **16.4.6** | App framework, routing, Server Actions/Route Handlers, landing page + OG share images | Turbopack is the default bundler in 16, `proxy.ts` replaces `middleware.ts`, Cache Components is opt-in in 16.x and becomes default in 17. Gives one deploy for UI plus trusted server code, which is exactly what "server-enforced once per day" needs | HIGH |
| React / react-dom | **19.3.1** | UI | Required by Next 16 and `@pixi/react` 9 (`react >=19`) | HIGH |
| @mediapipe/tasks-vision | **1.2.3** (pin exact, no `^`) | In-browser pose landmarks (`PoseLandmarker`) | The current Google-maintained web pose solution (last modified 2026-11-22). Official model bundles lite 5.8 MB / full 9.4 MB / heavy 30.7 MB, 33 landmarks, `runningMode: "VIDEO"` + synchronous `detectForVideo()`, WASM CPU or WebGL GPU delegate. Pin exactly because the `.wasm` files you self-host must match the JS bundle | HIGH (API) / MEDIUM (mobile perf) |
| PixiJS | **8.23.0** | Gym scene renderer (isometric sprites, drag-to-place, dim/grey/broken tinting) | WebGL/WebGPU 2D renderer with built-in federated pointer events (drag needs no gesture library), `ColorMatrixFilter`/tint for the shining/dimmed/greyish/broken states, sprite atlases, 60 fps on low-end phones. MIT. Actively released (modified today) | HIGH (lib) / MEDIUM (vs. DOM, see Variants) |
| @pixi/react | **9.0.0** | Declarative Pixi inside React | Peer `react >=19`, `pixi.js ^8.2.6`. v8+ uses the `extend({ Container, Sprite })` + `<pixiSprite>` pattern, which keeps the bundle tree-shaken. Must be rendered client-only (`"use client"` + dynamic import with `ssr: false`) | MEDIUM-HIGH |
| Supabase (hosted Postgres + Auth) | managed | Database, accounts, email OTP / OAuth, backups | One dashboard for Postgres, Auth, backups and a free tier to start. Used as plain Postgres + Auth, not as a client-side data API, so there is no lock-in to PostgREST/RLS-as-business-logic | HIGH |
| @supabase/supabase-js | **2.119.2** | Auth client (sign-in/out, session) and server-side user verification | Requires Node `>=22` | HIGH |
| @supabase/ssr | **0.12.7** | Cookie-based sessions for Next (server client + `proxy.ts` token refresh) | Official SSR helper. Peer `supabase-js ^2.114`. Use the new `sb_publishable_…` key client-side and keep any `sb_secret_…` key server-only | HIGH |
| Drizzle ORM | **0.45.4** (stable `latest`) | Typed SQL + transactions for every game command | One language for domain logic and persistence, testable, plain SQL escape hatch for `SELECT … FOR UPDATE`, window-function ranks. Do **not** adopt the `1.0.0-rc.*` line for v1 | HIGH (version) / MEDIUM (choice) |
| drizzle-kit | **0.31.11** | Schema → SQL migrations (source of truth) | Pairs with 0.45.x. Declare `.enableRLS()` on every table so the public API surface is deny-all | HIGH |
| postgres (postgres.js) | **4.1.1** | Driver for Drizzle | drizzle-orm 0.45.4 peers `postgres >=3`. Through Supabase's transaction pooler you **must** create the client with `{ prepare: false }` (verified in Drizzle's Supabase docs) | MEDIUM-HIGH |
| Tailwind CSS | **4.3.5** (+ `@tailwindcss/postcss` 4.3.5) | Styling for non-canvas UI | Standard with Next 16; CSS-first config | HIGH |
| Zod | **4.6.7** | Validate every server input (attempt payload, friend requests, placement coordinates) | Shared schemas between client form and Server Action | HIGH |

### Supporting Libraries

| Library | Version | Purpose | When to Use |
|---------|---------|---------|-------------|
| @tanstack/react-query | 5.108.4 | Client cache for leaderboard/gym/balance with invalidate-after-mutation | Needed for the "position updates after buying or finishing an attempt" requirement without manual refetch plumbing. Skip if everything is RSC + `revalidatePath` |
| zustand | 5.1.0 | Ephemeral UI state (camera session phase, placement mode, selected machine) | Anything that must not hit the server. The rep counter itself stays a pure class/reducer outside React |
| motion | 14.14.0 | Reward sequence (push-ups → each bonus one by one → coins count-up) | DOM-side animations. Use Pixi's ticker for in-scene animation instead |
| date-fns + @date-fns/tz | 4.4.0 + 1.5.0 | Display-side date math in a user's IANA time zone | Display only. **Authoritative "what day is it" is computed in Postgres** (see Patterns) |
| lucide-react | 1.81.0 | Icons | UI chrome |
| shadcn (CLI) | 4.23.1 | Copy-in accessible dialogs, forms, tabs (shop, friend requests, ranking toggle) | Optional; avoids hand-rolling a11y for non-game screens |
| @sentry/nextjs | 11.19.0 | Error + performance monitoring | Add before public launch; also send anonymous per-attempt device/inference stats (model, delegate, p50/p95 ms, fps) with the attempt row to tune counting |
| Resend (SMTP via Supabase custom SMTP) | service | Transactional email for OTP/magic links | Supabase's built-in mail sender is for development only; configure custom SMTP before inviting real users |

### Development Tools

| Tool | Version | Purpose | Notes |
|------|---------|---------|-------|
| pnpm | 12.23.0 | Package manager | Lockfile + strict deps; copy MediaPipe wasm in a `postinstall` script |
| Vitest | 5.1.2 | Unit tests: domain rules (bonuses, decay, streaks, gym value) and **rep-counter replay tests** | Peer: Vite `^6.4 \|\| ^7 \|\| ^8`, `@types/node ^22 \|\| >=24` |
| Playwright | 1.65.1 | E2E, including a real camera-pipeline test in Chromium using `--use-fake-device-for-media-stream --use-file-for-fake-video-capture=pushups.y4m` | Fake-capture flags are Chromium-only; real iOS Safari must be tested on a physical device |
| Biome | 2.6.9 | Lint + format | Single tool, avoids the `typescript-eslint` peer cap on TS 7 |
| Supabase CLI | 2.122.x | Local Postgres stack for integration tests (`supabase start`) | Test the transactional commands against real Postgres, not a mock |
| Vercel CLI / project | – | Deploy, env management | Use Preview deployments to test on real phones over HTTPS (camera requires a secure context) |

## Installation

# Core

# Supporting

# Dev dependencies

# postinstall: version-locked wasm next to the JS bundle

# one-time/CI fetch, commit checksum:

# also fetch pose_landmarker_lite.task (adaptive fallback)

## Alternatives Considered

| Recommended | Alternative | When to Use Alternative |
|-------------|-------------|-------------------------|
| MediaPipe `tasks-vision` PoseLandmarker | `@tensorflow-models/pose-detection` (MoveNet/BlazePose on TF.js) | Never for a new build: package last published 2023-10, `@tensorflow/tfjs` 4.22.0 last published 2025-01. MoveNet's 17 keypoints are sufficient for elbow angles, but you would adopt an unmaintained runtime |
| MediaPipe | ONNX Runtime Web (1.31.1) + RTMPose / YOLO-pose | Only if the Phase-1 spike shows MediaPipe cannot hold ~20 fps on target phones. Larger integration cost (pre/post-processing, NMS, keypoint decode). Check model licences: Ultralytics YOLO is AGPL-3.0 (verify before use) |
| PixiJS 8 + @pixi/react | Plain DOM/SVG + CSS transforms/filters + Pointer Events | If the final art is a flat grid with ≤ ~40 objects and no depth sorting. Cheapest to build and fully accessible. Prefer this if you want the smallest v1; switch to Pixi when isometric depth-sorting or animations appear |
| PixiJS | Phaser 4.2.1 | If the gym becomes an actual game (physics, characters walking, scenes). Overkill and awkward to embed in React for a static placeable room |
| PixiJS | Konva 10.11 / react-konva 19.3 | Canvas-2D only, no GPU filter pipeline; acceptable for flat editors, weaker for tinted/greyed sprites at scale |
| Next.js 16 | Vite 8.4 SPA + separate API | If you decide there is no landing page/OG images and want zero server rendering. You would still need a trusted server for attempts, so you add a second deployable. Not worth it |
| Supabase (Postgres + Auth) | Neon/any Postgres + Better Auth 1.7.28 | If you want to avoid Supabase's free-tier pausing and platform coupling. Drizzle code is portable. Costs you hosting your own auth surface |
| Supabase Auth | Clerk, Auth.js | Clerk if you want prebuilt UI and accept per-MAU cost. Auth.js adds nothing over Supabase Auth here |
| Drizzle + server transactions | Supabase RPC (`SECURITY DEFINER` plpgsql) called via PostgREST | If you prefer logic in SQL. Valid, but then you must `REVOKE EXECUTE … FROM anon, public`, pin `search_path`, and check `auth.uid()` in the body (Supabase docs warn definer functions bypass RLS and are callable by `anon` by default). Harder to unit test and version |
| Postgres rank queries | Redis/Upstash sorted sets | Only past ~1M active users. Adds a second source of truth to keep consistent with gym value and coins |

## What NOT to Use

| Avoid | Why | Use Instead |
|-------|-----|-------------|
| Legacy `@mediapipe/pose` (old "Solutions" JS API) | Deprecated by Google in favour of Tasks | `@mediapipe/tasks-vision` `PoseLandmarker` |
| `@tensorflow-models/pose-detection` + `@tensorflow/tfjs` | Stale (2023/2025 last publishes), heavy runtime | MediaPipe tasks-vision |
| Hot-linking `https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@latest/wasm` and the model from the docs snippet | `@latest` can silently change the wasm out from under your pinned JS; third-party availability in the hot path of the core feature; no immutable caching control | Self-host version-locked wasm + model |
| `pose_landmarker_heavy` | 30.7 MB download, ~55 ms/frame CPU on a phone per one native-iOS report; not worth it for counting | `full` default, `lite` fallback |
| Browser → Postgres/PostgREST writes with the publishable key (attempts, coins, gym) | Any user could POST arbitrary counts/coins; defeats "server-enforced" | Deny-all RLS on game tables; writes only via Server Actions → Drizzle transaction |
| Trusting the client for "is today's attempt used" | Violates the project's Integrity constraint | `UNIQUE (user_id, attempt_day)` row created at attempt **start** on the server |
| Service worker/PWA install as a v1 dependency (Serwist 9.6.0 etc.) | Multiple open WebKit bugs: camera permission re-prompts and `getUserMedia` stopping in iOS standalone (Safari bugs 215884, 212040, 254129, 252465; some old, persistence still reported open in 2024). "Nothing to install" is the requirement anyway | Ship as a normal website; add "Add to Home Screen" only after verifying on real iOS |
| Vercel Cron on Hobby for time-critical jobs | Hobby crons run at most daily with ±59 min precision | No cron needed (derive week/decay lazily); if a job is needed use Supabase `pg_cron` |
| Supabase Realtime / websockets for leaderboards | Not required: rankings update on user actions | Refetch on mutation + short `staleTime` |
| Supabase Edge Functions for game logic | Splits your runtime (Deno) from the Next server and from your tests | Next Server Actions / Route Handlers |
| `middleware.ts` | Renamed in Next 16 | `proxy.ts` exporting `proxy` (Node runtime); required for Supabase session refresh |
| Legacy `anon`/`service_role` keys in new code | Supabase is deprecating them by end of 2026 | `sb_publishable_…` (browser) and `sb_secret_…` (server only) |
| Three.js / WebGL 3D | Isometric is a 2D illusion; 3D adds assets, loaders, bundle size | Pre-rendered isometric sprites in a Pixi atlas |
| Prisma, Firebase, Mongo | No concrete advantage; leaderboards and friend filters are relational/aggregate queries | Postgres + Drizzle |

## Stack Patterns by Variant

- `getUserMedia({ video: { facingMode: "user", width: { ideal: 640 }, height: { ideal: 480 }, frameRate: { ideal: 30 } } })` into a `<video playsinline muted>`; never ask for more than ~640×480 (the model input is 256×256 anyway).
- `PoseLandmarker.createFromOptions(vision, { baseOptions: { modelAssetPath, delegate: "GPU" }, runningMode: "VIDEO", numPoses: 1 })`; wrap creation in try/catch and **fall back to `delegate: "CPU"`**; measure p50 inference and drop to the `lite` model if p50 exceeds ~40 ms.
- Run on the main thread in a `requestVideoFrameCallback` loop (fallback `requestAnimationFrame` with the `video.currentTime !== last` guard from the official sample), calling `detectForVideo(video, performance.now())`. A worker adds OffscreenCanvas/GPU-context complexity and is not needed for a UI this light.
- Rep counter = pure TS module `(landmarkFrame, t) → { state, reps, closedReason }`: pick the more-visible body side, compute shoulder–elbow–wrist angle (or shoulder height relative to wrist/torso length), smooth it (EMA or One-Euro, ~30 lines, no dependency), two-threshold hysteresis (open-source examples use ~150–160° up and ~70–100° down; **these are starting points, tune on fixtures**), minimum rep duration, visibility gating. "Leave the frame" = no pose / low visibility for N frames; "5 s with no push-up" = timer on last completed rep.
- Build a **fixture recorder** (dev-only page that dumps landmark frames as JSON) and replay fixtures in Vitest. MediaPipe tasks-vision does not run in Node, so landmark replays plus the Playwright fake-video test are how you regression-test counting accuracy ("saved count matches push-ups actually performed").
- Request a screen wake lock (`navigator.wakeLock.request("screen")`, Safari iOS 16.4+, ~96% global support per caniuse) during an attempt, with feature detection.
- Instruct users to prop the phone on the floor at ~side-on, landscape. Side-view self-occlusion of the far arm is the dominant accuracy risk, not the model choice.
- `POST start` (Server Action) inserts `attempts(user_id, attempt_day, started_at, status='open')` with `UNIQUE (user_id, attempt_day)`, where `attempt_day = (now() AT TIME ZONE profile.timezone)::date` evaluated in Postgres. Consuming the attempt at *start* defeats refresh-and-retry.
- `POST finish` sends `{ count, repTimestampsMs[], clientStats }`, validated with Zod: `count === repTimestamps.length`, monotonic, min per-rep interval (e.g. ≥ ~0.4 s), `lastRep ≤ now - started_at`, sane upper bound. Then, in **one transaction**: compute bonuses (pure TS domain function), insert coins into `balance`, update `streak`/`best`, upsert `weekly_scores`, award medals. This is plausibility checking, not proof; on-device counting cannot be made cheat-proof, and that is acceptable for a friends-scale game (note for PITFALLS).
- Do not upload video. It is a privacy, cost and consent liability with no v1 benefit.
- `weekly_scores(user_id, week_start, coins)` keyed by week; the current week is just a different key, so "reset to zero" is automatic. Index `(week_start, coins DESC)`.
- Top 10 + "your position": `rank() OVER (ORDER BY coins DESC)` for top-N, plus `count(*) WHERE coins > :mine` for the caller. Friends filter = join on accepted `friendships`.
- Gym value: maintain `profiles.gym_value` transactionally on purchase and on decay-break events (so ranking is an indexed read).
- Decay is a pure function of `(today, last_attempt_day, machines ordered by purchase)`; compute it on read (`dimmed`/`greyish`) and **persist only the irreversible transition** (`broken`) via an idempotent "settle" step run at the start of any request that reads the gym (and optionally a nightly `pg_cron` safety net). Keeps "training again restores dimmed/greyish" trivial and avoids a scheduler dependency.
- Default to `delegate: "CPU"` on iOS and offer GPU only after an on-device self-check. One related MediaPipe issue reported GPU output errors on iOS Safari for another task and a developer report describes thermal throttling on long GPU sessions (native iOS, LOW confidence). Attempts are short, so thermals matter less than correctness; validate on real iPhones.
- Drop Pixi: render machines as absolutely-positioned DOM/SVG on a CSS grid with Pointer Events and `filter: grayscale() brightness()`. Same server model.
- Move Vercel to Pro (Hobby is non-commercial only) and keep ranking fairness constraints in PROJECT.md.
- All game code is Drizzle + SQL; replace Supabase Auth with Better Auth and keep the schema.

## Hosting & Operations

- **Vercel** for Next.js (Hobby is fine for a personal, non-commercial v1; commercial use requires Pro). Preview deployments give the HTTPS origin needed to test camera on phones.
- **Supabase Free pauses projects after ~1 week of low activity** and sends a warning email beforehand; use the Pro plan before inviting friends or add a real usage pattern, otherwise your daily-habit app's database may be asleep. Use the **transaction pooler** connection string with `prepare: false`.
- Enable RLS on every table with no policies for `anon`/`authenticated` (deny-all) as defense in depth; all access goes through the server's DB role.
- Store secrets only in Vercel env vars; never `NEXT_PUBLIC_` anything but the URL and publishable key.

## Version Compatibility

| Package A | Compatible With | Notes |
|-----------|-----------------|-------|
| next@16.4.6 | react / react-dom ^19; Node ≥ 20.9 | `proxy.ts`, not `middleware.ts`; Turbopack default |
| @pixi/react@9.0.0 | react ≥19, pixi.js ^8.2.6 | Pixi must render client-side only |
| @supabase/ssr@0.12.7 | @supabase/supabase-js ^2.114 | supabase-js 2.119.2 requires Node ≥ 22 |
| drizzle-orm@0.45.4 | drizzle-kit@0.31.11, postgres ≥3 (use 4.1.1) | Transaction pooler → `postgres(url, { prepare: false })`; advisory locks / `SET LOCAL` need session mode or direct connection |
| vitest@5.1.2 | vite ^6.4 \|\| ^7 \|\| ^8, @types/node ^22 \|\| ≥24 | Vitest does not need Vite installed separately for Node-only domain tests |
| typescript@6.0.x | typescript-eslint (peer `<6.1.0`) | TS 7.0.2 exists; not recommended yet (compat unverified) |
| @mediapipe/tasks-vision@1.2.3 | self-hosted `wasm/` from the **same** version | Mismatched JS/wasm versions fail at init; wasm ≈ 14.7 MB per variant file, models 5.8 / 9.4 MB |
| tailwindcss@4.3.5 | @tailwindcss/postcss@4.3.5 | Keep versions in lockstep |

## Sources

- Context7 `/google-ai-edge/mediapipe` (+ official `PoseLandmarker`, `VisionTaskOptions`, `PoseLandmarkerOptions` sources) — createFromOptions, runningMode VIDEO, delegate/canvas, numPoses/confidence defaults (HIGH)
- https://developers.google.com/edge/mediapipe/solutions/vision/pose_landmarker/web_js — web setup, `detectForVideo` loop, model list (HIGH)
- https://developers.google.com/edge/mediapipe/solutions/vision/pose_landmarker — lite/full/heavy bundles, 224/256 input shapes, Hugging Face model URLs (HIGH)
- Direct HEAD requests to `storage.googleapis.com/mediapipe-models/pose_landmarker/*` and jsDelivr package listing for `@mediapipe/tasks-vision@1.2.3` — model sizes 5,777,746 / 9,398,198 / 30,664,242 bytes; wasm ≈ 14.67 MB (HIGH, measured 2026-11-26)
- npm registry (`npm view`, 2026-11-26) — all version numbers, dist-tags, peer deps, engines, publish dates (HIGH)
- Context7 `/supabase/supabase`, `/websites/supabase` — `SECURITY DEFINER` + RLS guidance, `pg_cron`, `@supabase/ssr` server client and `proxy.ts` (HIGH)
- https://supabase.com/docs/guides/getting-started/migrating-to-new-api-keys — publishable/secret keys replacing anon/service_role by end of 2026 (MEDIUM-HIGH; exact deadline TBC)
- https://supabase.com/docs/guides/platform/free-project-pausing — Free plan pausing after a week of low activity (HIGH)
- Context7 `/websites/orm_drizzle_team` + https://orm.drizzle.team/docs/connect-supabase — `prepare: false` for transaction pooler (HIGH)
- Context7 `/pixijs/pixi-react` — `extend()` API, `<Application>`, `pixiSprite` (HIGH)
- https://nextjs.org/blog/next-16 and https://nextjs.org/blog/next-16-4 — Turbopack default, `proxy.ts`, Cache Components timeline (HIGH)
- https://vercel.com/docs/plans/hobby and https://vercel.com/docs/cron-jobs/usage-and-pricing — Hobby non-commercial, daily cron limits (MEDIUM; Vercel updated these in 2026, re-verify before relying)
- https://caniuse.com/wakelock — Screen Wake Lock support on iOS Safari 16.4+ (MEDIUM)
- WebKit bugs https://bugs.webkit.org/show_bug.cgi?id=215884, 212040, 254129, 252465 — iOS standalone camera permission/stream issues (MEDIUM; several are old)
- https://github.com/google-ai-edge/mediapipe/issues/6041 and a related ImageSegmenter iOS-Safari GPU issue; https://dev.to/diyoraharshit52/mediapipe-on-ios-what-the-docs-leave-out-22bl (native iOS, anecdotal) — GPU delegate risk on iOS (LOW; treat as hypothesis to test)
- Open-source push-up counters (e.g. huggingface.co/spaces/khelverse/live-train push_up.py: up 150° / down 70°; rootstrap mediapipe-pose-demo: 160°/30°) — starting thresholds only, no measured accuracy (LOW)
- https://research.google/blog/on-device-real-time-body-pose-tracking-with-mediapipe-blazepose/ — lite < full < heavy accuracy ordering; full as balanced default; no push-up error rates (MEDIUM)

## Gaps to Close in Phase-Specific Research

<!-- GSD:stack-end -->

<!-- GSD:conventions-start source:CONVENTIONS.md -->

## Conventions

Conventions not yet established. Will populate as patterns emerge during development.
<!-- GSD:conventions-end -->

<!-- GSD:architecture-start source:ARCHITECTURE.md -->

## Architecture

Architecture not yet mapped. Follow existing patterns found in the codebase.
<!-- GSD:architecture-end -->

<!-- GSD:skills-start source:skills/ -->

## Project Skills

No project skills found. Add skills to any of: `.claude/skills/`, `.agents/skills/`, `.cursor/skills/`, `.github/skills/`, or `.codex/skills/` with a `SKILL.md` index file.
<!-- GSD:skills-end -->

<!-- GSD:workflow-start source:GSD defaults -->

## GSD Workflow Enforcement

Before using Edit, Write, or other file-changing tools, start work through a GSD command so planning artifacts and execution context stay in sync.

Use these entry points:
- `/gsd-fast` for a trivial task inline, with no subagents and no PLAN.md
- `/gsd-quick` for small fixes, doc updates, and ad-hoc tasks
- `/gsd-debug` for investigation and bug fixing
- `/gsd-execute-phase` for planned phase work

Do not make direct repo edits outside a GSD workflow unless the user explicitly asks to bypass it.
<!-- GSD:workflow-end -->

<!-- GSD:profile-start -->

## Developer Profile

> Profile not yet configured. Run `/gsd-profile-user` to generate your developer profile.
> This section is managed by `generate-claude-profile` -- do not edit manually.
<!-- GSD:profile-end -->
