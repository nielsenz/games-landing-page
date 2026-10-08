# THE MOVING FRONTIER
## Implementation brief — a persistent frontier campaign of supply, escort and defense

### Assignment and authority

Act as lead gameplay engineer and game designer for a new original browser game. Read this entire brief and the surrounding repository instructions, then implement **M0 and M1: a technical foundation and a 20–30 minute playable campaign slice** that proves the central causal chain. Do not stop at a design document. Do not build the full campaign before the slice proves that its parts affect one another.

The owner chose this concept on October 7, 2026, over a full Scrap Knights GBA campaign and an online co-op heist game. It is deliberately the most ambitious project in the arcade: the first game in which management, real-time action and defense share **one campaign state**, and the first with a defined ending from day one.

### Fixed owner requirements

- One campaign in which production, convoy escort and settlement defense are linked by real inventory. A convoy carries actual goods, and what arrives (or doesn't) changes what the player can build or afford at the next defense.
- The player personally escorts convoys in real-time action and personally defends settlements.
- The campaign has an ending. Scope is bounded from the start; there is no endless sandbox mode in the first release.
- A browser game for the owner's arcade at games.zacharynielsen.com, playable offline once loaded, with no accounts, backend, analytics or runtime AI calls.

## 1. Product promise

**Light the road, and the frontier moves with you.** You rebuild a chain of settlements up a fog-choked valley. Every crate you bring through the dark makes the next town stronger, and every crate you lose shows up later as a wall you couldn't build.

The core chain:

`plan the day → dispatch convoys → escort the one that matters most → defend the settlement the fog targets tonight → see the consequences at dawn`

The decisive question for M1: **does a convoy outcome make the next defense more interesting?** If a lost timber run does not create a different, still-winnable siege, the design has failed regardless of polish.

This is not three minigames behind a menu. Reuse ideas and lessons from the arcade (see §9), not whole games bolted together.

## 1b. Making it fun (owner priority)

The owner's instruction for this project is **make sure it's fun.** A coherent simulation that is dull to play is a failure. Treat fun as a requirement with a gate, not as polish for later.

### Fun pillars

1. **The rig is a toy on its own.** Driving and shooting on an empty road for two minutes should already feel good: weight and momentum, a little drift, punchy recoil, enemies that react with knockback and hit-flash, short hit-stop on kills, and crunchy sound. Build this first and tune it longest.
2. **Light is your weapon.** The lamplight circle is the core verb, not a backdrop. Creatures circle at its edge and dart in. Flares are a big, satisfying, scarce button that blasts the dark back. Some creatures are only vulnerable when lit. Players should *think* in light.
3. **Clutch saves.** The best stories are "I got back to the last wagon with one hit left" and "I scrambled for the dropped oil in the dark while the convoy rolled on." Design for these on purpose: wagons call for help with a clear radio bark and direction marker, cargo drops become a timed scramble, and the convoy doesn't wait for you.
4. **Quick decisions, visible stakes.** Dawn planning should take **under 90 seconds**, with at most about three meaningful choices a day: which convoy to ride, what to load, and what to build. Worker assignments carry over by default. No spreadsheet.
5. **No two nights the same.** Each day the Murk shows an **omen** at dawn that changes that day's danger, e.g. *Fog Tide* (light radius −25%), *Swarm Night* (many small creatures), *The Brute Walks* (one big armored creature). The omen should change which convoy you choose to ride and how you build.
6. **Roads have moments.** Every convoy run includes at least one authored or seeded event: a fork (a lit long road or a dark shortcut), a stranded traveler to pick up (a new worker), a roadside cache, or a collapsed bridge that forces a detour. A convoy run must never be just "hold right and shoot."
7. **See your progress.** Lit roads glow on the campaign map. Towns visibly grow building by building. Named townsfolk react briefly to what you did. The relit beacon is a celebratory moment with a light bloom, sound and a short scene, not a toast.
8. **Tension in spending.** Iron spent on rig upgrades is iron not spent on traps, and a wagon of oil for the beacon is a wagon not carrying timber. Every resource should have two good uses.

### Pacing targets

A full day is about **6–9 minutes**: dawn ~1 minute, convoy 2–4 minutes, siege 3–4 minutes. Night 1 of the campaign should put the player in the rig within **30 seconds** of pressing New Game. The first-day guide teaches by doing, not by text walls.

### Anti-fun to design out

- **Babysitting slow wagons.** Wagons move fast enough that the rig ranges out and back, not inching alongside. If the escort feels like waiting, raise wagon speed or shorten the road.
- **Empty road.** Aim for something to react to every 10–15 seconds of a convoy run.
- **The game playing itself.** Auto-resolve is a fallback, never the best option. Riding with a convoy should always beat its auto-resolve odds when played decently.
- **Walls doing all the work.** In a siege, the rig and lamps must matter even with a strong build. A siege the player can watch without touching the controls is a failed design.
- **Death spirals.** One bad night should hurt but not snowball. Let the Murk ease slightly after a fallen beacon, give dark towns a cheap relight path, and verify with the recovery validator (§11).

### The fun gate (blocks M1)

M1 does not start until the M0 toy passes this check. Record the result in `docs/PLAYTEST.md`:

- A tuning panel (`?debug`) exposes rig speed, acceleration, drift, fire rate, recoil, knockback, light radius, creature speed and spawn rhythm, so feel can be iterated in seconds without code edits.
- Record a short gameplay capture or screenshot sequence of a 2-minute M0 run.
- A human, ideally the owner, plays the M0 road for 5 minutes and answers: *Did you want to play again? What was the best moment? What was boring?* If no human is available, say so explicitly and stop for owner review instead of self-certifying.
- If the toy isn't fun after two tuning passes, write down why and propose a change (camera, vehicle on foot, light rules) before building more systems on it.

## 2. Setting and tone

Working setting: **the Long Valley**, a river valley swallowed years ago by the **Murk**, a cold fog that breeds creatures at night and retreats from steady light. Settlements survive around **beacons**, great lanterns that burn oil and hold the Murk back. Roads between lit settlements are safe by day and dangerous at dusk.

The player is the **Warden**, newly appointed at Hearthford, the last lit town at the valley mouth. The goal is to relight the chain of old beacons up the valley to the **Crown Beacon** at its head, which ends the campaign.

Tone: hopeful frontier grit, closer to a lantern-lit folk tale than grimdark survival. Townsfolk are named and few, and they react briefly to what the player has done ("The timber made it. Thank you, Warden."). The enemies are Murk creatures, not human raiders, so defending is never morally ambiguous and enemy design can be clear and readable.

Names are editable. The structure of lit settlements, an advancing frontier and a final beacon is not.

## 3. The three modes and one state

All three modes read from and write to one `CampaignState`. Each mission is a pure function of explicit inputs that produces explicit results; the campaign applies the results. No mode reaches into another mode's internals.

```
CampaignState --(MissionInput)--> Convoy or Siege simulation --(MissionResult)--> CampaignState
```

### 3a. Campaign map (management, paused, turn = one day)

An authored regional map of settlements connected by roads. Each day has three phases:

| Phase | Player does | Time |
|---|---|---|
| Dawn | Review overnight results, assign workers, queue construction, load and dispatch convoys | Paused; no clock |
| Day | Choose **one** convoy to escort personally; others auto-resolve | One convoy mission |
| Dusk | The Murk targets one settlement (telegraphed at dawn); defend it | One siege mission, or auto-resolve if the threat is low |

Settlements have a small set of buildings that produce goods from workers. Goods are physical: they exist in a settlement's store or in a convoy's cargo, never in a global wallet.

**Unescorted convoys** auto-resolve with deterministic rules and a **displayed risk** before dispatch (e.g. "Ridge Road at dusk: 30% of cargo likely lost"). Choosing which convoy to ride with is the central management choice. Never hide the odds.

### 3b. Convoy escort (real-time action)

Top-down. The player drives the **Warden's rig**, a light armed wagon or outrider, alongside 1–4 slow cargo wagons on a fixed authored road. Murk creatures attack wagons, not just the player. Each wagon has health. A destroyed wagon drops its cargo as salvage that the rig can try to recover before the convoy moves too far ahead.

Controls (M1, keyboard/mouse): WASD move, mouse aim, left click fire, right click or Space for one utility (flare that pushes back the Murk briefly; costs oil from the convoy's own cargo). Esc/P pauses.

The convoy's moving pool of lamplight is visible. Creatures avoid steady light and dive in from the dark edges. Light radius is a gameplay mechanic, not decoration.

Result: cargo delivered per good, wagons lost, salvage recovered, oil spent, time taken.

### 3c. Siege defense (real-time, build phase then wave phase)

Played at the targeted settlement's authored map. In the **build phase** (paused), the player spends **that settlement's local store** on defenses: palisade segments (timber), lamp posts (oil + iron), spike traps (iron), and a small number of towers (timber + iron). In the **wave phase**, the Murk attacks the beacon. The player drives the same Warden's rig with the same controls as the convoy and can reposition and fire.

The rig is the bridge between modes: same controls, same feel, same upgrades.

Result: beacon health, buildings damaged/destroyed, defenses consumed, workers injured, goods looted.

**A siege must remain winnable with a poor store**, but harder and with a different plan, e.g. fewer walls and more reliance on the rig and lamps. Design and test the "lost the convoy" branch as carefully as the "convoy arrived" branch.

## 4. Economy (M1 scope)

M1 uses three goods. Values are tuning defaults to be documented in `docs/BALANCE.md`.

| Good | Produced at | Used for |
|---|---|---|
| Timber | Hearthford woodlot | Palisades, towers, new buildings |
| Iron | Hearthford smithy (slow) | Traps, towers, lamp posts, rig upgrades |
| Oil | Mill Crossing press | Beacon fuel (consumed nightly), lamp posts, flares |

The asymmetry is the point: Hearthford makes timber and iron; Mill Crossing makes oil but has no timber. Each settlement needs what the other makes, so the road between them matters.

**Beacon fuel**: each lit settlement consumes oil each night. A beacon that runs out dims. The Murk gets stronger there, and a dark beacon cannot be the source of a new road. This is the pressure that keeps convoys moving. It must be readable on the map ("Mill Crossing: 3 nights of oil").

Workers are a small integer per settlement (3–8), assigned at dawn. No individual worker stats, no happiness meter, no food chain in M1.

## 5. Failure and recovery

- A lost convoy is a setback, never a dead end. The campaign must stay winnable after any single lost convoy, and the validator (§10) must prove it for the M1 map.
- A settlement whose beacon falls becomes **dark**: its buildings stop, and it can be relit by delivering oil plus timber. It is not deleted.
- The campaign is lost only if **Hearthford's** beacon falls. Then offer "Return to this morning" (the dawn autosave). No permadeath ironman in M1.
- Siege defeat is not the same as campaign defeat: the beacon can survive with damage while buildings burn.

## 6. Campaign scope and ending

**Full release target (M3, after M1/M2 review):** six settlements, ~10 roads, one Crown Beacon finale siege, roughly 3–4 hours of first-time play, credits. Each new settlement adds one new good or building and one new Murk creature. Planned goods beyond M1: stone (walls), grain (worker growth), glass (stronger lamps). These are scope targets, not M1 work.

The ending must be reachable by a player who loses several convoys and one settlement along the way. Difficulty comes from choices and recovery, not from a required perfect run.

## 7. Technical contract

- **Repository:** a new sibling project at `../moving-frontier/` with its own Git repo, following Blackwater's (`../pirates-redo/`) setup: Vite, TypeScript (strict), Vitest, ESLint, and `npm run check` = build + lint + test. Read Blackwater's `AGENTS.md` and `DEVELOPMENT.md` for conventions worth copying. Do not copy its code wholesale.
- **Layout:** `src/sim/` (pure, deterministic, no DOM), `src/campaign/` (state, day loop, auto-resolve), `src/modes/convoy/`, `src/modes/siege/`, `src/render/` (Canvas 2D), `src/ui/`, `src/persistence/`, `content/` (authored data: map, settlements, buildings, creatures, balance).
- **Determinism:** fixed 60 Hz simulation step separate from rendering. Seeded RNG stored in state. Given the same `MissionInput`, seed and input log, a mission produces the same `MissionResult`. Test this with replays.
- **Rendering:** Canvas 2D, crisp pixel art at an integer scale. No WebGL requirement for M1. Bundle all assets locally. No external font, art or audio fetches.
- **Saving:** versioned JSON in `localStorage` with a schema version, checksum and two rotating slots (write the new slot, verify it, then retire the old one). Autosave at every phase transition: dawn, after convoy, after siege. Mid-mission save/resume is **not** required in M1. Pausing or hiding the tab freezes the mission, and closing the tab mid-mission resumes from the phase start. State this clearly in the UI. Export/import save as a file. Future-version and corrupt saves fail with a message, never a silent wipe.
- **Atomic results:** applying a `MissionResult` is one operation with a stable ID, so reloading, double-clicking or replaying cannot deliver cargo twice.
- **Input:** M1 is keyboard + mouse on desktop. The campaign map must also work with touch. Touch controls for action modes are deferred and must be labeled as such in the arcade listing, as Blackwater is labeled keyboard-only.
- **Performance target:** 60 fps on a mid-range laptop with the M1 worst-case siege (document the creature cap). Measure it and report the numbers.
- **Audio:** synthesized or original short cues, starts muted or at low volume with a visible toggle, like the other arcade games.

## 8. Art direction

**Lamplight against cold fog.** The Murk is a deep blue-violet wash with drifting texture. Lit areas are warm amber and cream with sharp falloff. Settlements are timber and slate with distinct silhouettes per building type. Creatures read as dark shapes with a single glowing tell (eyes, cores) that also signals their attack.

The defining image, and the screenshot the M1 delivery must include: a convoy's moving circle of lamplight on a dark road, with shapes circling at its edge.

Readability rules: the light radius, wagon health and creature telegraphs must be legible at a glance. Never communicate state by color alone; use shapes and icons as well. Provide a reduced-effects toggle for fog animation and screen shake.

## 9. What to reuse from the arcade

Inspect these before designing a system; take lessons and patterns, not files.

| Source | Take |
|---|---|
| Night Relay (`public/night-relay/play.html`, `projects/night-relay/`) | Escort pacing, vulnerable-courier tension, squad-wave spreading, radio-text barks, debrief screen |
| Dreadworks (`projects/dreadworks/`) | Trap placement UX, build/wave phase split, refund preview, its balance-sweep harness approach |
| Riverward Exchange (`projects/riverward-exchange/`) | Readable goods UI, order-slip trade box, economy doc style |
| Pinecone Pass / Idle Farm | Day recap, production readability, first-session guided onboarding |
| Blackwater (`../pirates-redo/`) | Sim/render split, command dispatch, save slots/import/export, lifecycle tests |
| The Last Keep (`../gbc/last-keep/`) | Build sites, tower roles, branch unlocks |

## 10. Milestones

**M0 — foundation (proof of feel).** Repo, build, CI, deterministic sim step, save round trip with fault-injection test. A single test road with the rig, one wagon, one creature type and the light-radius mechanic working. Gray geometry is acceptable **only** here. Include the `?debug` tuning panel, flares, one road event and hit feedback (knockback, hit-stop, sound). Prove that driving and shooting feel good before building the campaign. **M0 ends at the fun gate (§1b).**

**M1 — the causal-chain slice (20–30 minutes of first-time play).**
- Two settlements (Hearthford, Mill Crossing), one road (Ridge Road), three goods.
- A full day loop (dawn → convoy → dusk siege) that runs for about 4–5 days, ending with the first beacon relit, or a clear "slice complete" screen.
- One authored convoy route with at least two creature types, salvage recovery, flares and at least two road events.
- At least three dawn omens that visibly change convoy and siege danger.
- One authored siege map per settlement (two total), with at least four defense types and a two- or three-wave night.
- Auto-resolve for unescorted convoys and low-threat nights, with risk displayed before dispatch.
- A first-day guide that teaches the loop by doing it and can be skipped. It is remembered locally.
- Real, deliberately drawn art for everything on screen, plus the lamplight convoy screenshot.

**M2 — only after owner review of M1.** A third and fourth settlement, stone and grain, two more creatures, rig upgrades, and touch controls for action modes. Improve the content pipeline based on M1 pain.

**M3 — full campaign** per §6.

Do not stub later settlements as locked map nodes and count them as progress. A visible "beyond the fog" teaser on the map is fine if it is honestly labeled.

## 11. Acceptance checks (M1)

1. `npm ci && npm run check` passes from a fresh clone. `npm run build` produces a self-contained `dist/` that runs from static hosting.
2. The full slice is playable start to finish with keyboard and mouse, including pause, guide, save/reload at every phase boundary, and the ending screen.
3. **The causal chain test:** a scripted harness plays the same siege twice, once with the convoy's timber delivered and once with it lost. Both sieges are winnable by the harness's reference strategy, and the stores, available defenses and outcomes measurably differ. Record both runs in `docs/BALANCE.md`.
4. **Recovery validator:** for the M1 map, a search over convoy outcomes (each convoy delivered / half lost / fully lost) shows that no single bad outcome makes the campaign unwinnable, given a reasonable reference policy. Report the worst-case branch.
5. Auto-resolve matches its displayed risk within the stated range over a seeded batch (e.g. 1,000 runs).
6. Mission determinism: replaying a recorded input log with the same seed and input yields an identical `MissionResult` checksum.
7. Applying a result twice (reload, double submit) never duplicates goods. Corrupt and future-version saves fail safely. Export/import round-trips.
8. Pause and tab-hide freeze every clock, including beacon burn, creature timers and production.
9. Measured frame timing in the worst-case siege meets the target, or the shortfall is reported.
10. A human playtest note in `docs/PLAYTEST.md` records whether a tester could explain, without prompting, why their second siege was harder or easier. Keep it separate from automated results. If no human playtest happened, say so.

At delivery, answer two questions plainly: **did losing a convoy make the next night more interesting?** And **was the convoy run fun on its own?**

## 12. Delivery discipline and arcade integration

- Log friction with `papercut -m <model> "..."`. Keep `docs/DECISIONS.md` for assumptions and choices, and a milestone checklist in `docs/`.
- Do not modify the arcade repo (`games-landing-page`) during M0/M1 except to update this brief if the owner revises it. After the owner accepts M1, integration follows the Blackwater pattern: add a `--from-siblings` copy entry in `scripts/sync-games.cjs`, a catalog entry, a wrapper page, card art, and run the arcade tests.
- Do not deploy, publish, push to a public remote or buy assets without explicit authorization.
- Do not fabricate screenshots, playtest results or performance numbers. Label host, browser and human evidence accurately.

Brief prepared October 7, 2026. Names, numbers and content counts are design defaults unless listed under fixed owner requirements.
