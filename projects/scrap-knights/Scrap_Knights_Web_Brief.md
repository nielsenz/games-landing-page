# SCRAP KNIGHTS (WEB)
## Implementation brief — a robot-collecting adventure for the browser

### Assignment and authority

Act as lead gameplay engineer and game designer for a new original browser game. Read this entire brief and the surrounding repository instructions, then implement **M0 and M1: a technical foundation and a polished 30–45 minute first region**. Do not stop at a design document. Do not build later regions before the first proves its loop.

### Relationship to the GBA Scrap Knights

`../gbc/scrap-knights/` is a separate native GBA game with its own brief (`../gbc/Scrap_Knights_Codex_Brief.md`). **Leave it unchanged.** This web game keeps its premise, cast and tone but **deliberately reverses several of its rules at the owner's request (October 7, 2026)**:

| GBA brief said | This web game does |
|---|---|
| One active mech, no roster | The player owns several robots and fields a party |
| No collectible robot species | Robots come in distinct models that can be bought or captured in the wild |
| Field capabilities separate from the battle loadout | Traversal requires the right **part equipped** on a party robot, with a quick refit at the gate (see §4) |
| Real-time duels (provisional) | Turn-based party battles (see §5) |
| No XP or levels | Light, capped levels (see §6) |

Where this brief and the GBA brief conflict, this brief wins for the web game. Where this brief is silent (world tone, anti-grind attitude, honest reward sources, softlock-free traversal), follow the GBA brief's spirit.

### Fixed owner requirements

- **Pokémon-inspired** structure: towns, routes, rival pilots, wild robots, a growing collection.
- The player **starts with one robot**: Mote, inherited from Uncle Otis.
- The player can get more robots in two ways: **buy one** with money earned from battles and adventuring, or **find one in the wild and capture it by damaging it enough**.
- A browser game for the owner's arcade at games.zacharynielsen.com. It works offline once loaded, with no accounts, backend, analytics or runtime AI calls.
- Original characters, robots, art and names. Do not copy Pokémon creatures, names, UI layouts, music, sound or type chart.

## 1. Product promise

**Start with a junker. Build a crew of machines no one else would have picked.**

The core chain:

`explore → spot a wild bot or a pilot → battle → earn scrap money, or weaken and capture → refit and choose your party → reach somewhere new`

Collecting is fun because robots are **mechanically different**, not stat-inflated copies. A captured junkyard crane should play differently from a bought courier drone, and the player should have a reason to field each one.

## 2. Story and cast (kept from the GBA brief)

**Pip**, a resourceful orphan, inherits a workshop lease, a letter, a marked maintenance atlas and **Mote**, a battered utility bot, from distant uncle **Otis Vale**. Mote is not secretly legendary. Pilots compete in regulated, non-lethal duels for prize money and licenses. Wild robots are feral or abandoned machines: old maintenance units, runaway farm bots and security drones that have gone strange. Capturing one is salvage and repair, framed as rescue. Captured robots are not caged.

The long arc is unchanged: a wealthy engineering guild, **the Consortium**, is monopolizing parts and routes. Otis's atlas reveals neglected connections between communities. Pip rises from errands to regional champion and helps reopen the region.

Mote stays special by identity, not power. Mote cannot be sold, has a unique upgrade path that grows across the campaign, and comments on new teammates.

## 3. Robots

### 3a. Models and types

Each robot is an instance of a **model**, such as "Hopper-class Courier" or "Brakk Excavator", with base stats, a **type**, a movepool and one passive **trait**.

Use **six types** with a small, learnable effectiveness chart. Each type is strong against two types and weak against two. Draft:

| Type | Fiction | Strong vs | Weak vs |
|---|---|---|---|
| Volt | Electrical, fast | Hydraulic, Aero | Ground, Thermal |
| Hydraulic | Pumps, presses, water | Thermal, Ground | Volt, Magnet |
| Thermal | Furnaces, cutters | Magnet, Aero | Hydraulic, Ground |
| Ground | Diggers, haulers | Volt, Thermal | Hydraulic, Aero |
| Magnet | Cranes, salvagers | Hydraulic, Aero | Thermal, Volt |
| Aero | Drones, fans | Ground, Volt | Magnet, Thermal |

Validate the chart with a script: every type should have the same number of advantages and weaknesses, and no type should dominate in a simple matchup simulation. Rename or rebalance freely, but keep it to six types for M1.

Stats: HP, Attack, Armor, Speed, Energy. No hidden individual values, natures or breeding. Two robots of the same model and level are identical except for parts.

### 3b. Parts (the Scrap Knights identity)

Every robot has **three part slots**:

| Slot | Does | Examples |
|---|---|---|
| **Drive** | How the robot moves, in battle *and* in the world. **Traversal parts live here** (see §4). | Service Treads (default), Spider Legs, Float Hull, Hover Fans |
| **Tool** | Modifies or adds a move | Rivet Driver, Magnet Grapple, Arc Welder |
| **Mod** | Passive stat or trait tweak | Plated Shell, Overclock Chip |

Parts are owned unlocks, transferable between robots and limited by a per-model **weight capacity**. Some models can't mount some drives (a tiny drone can't carry Spider Legs). The parts list makes that clear, and every traversal part has at least one compatible model the player is guaranteed to own by that point. This keeps the GBA brief's mech-building heart without making it a spreadsheet: parts change what a robot does, not just its numbers.

Drive parts must be a real battle choice, not just a key. For example, Spider Legs give +Armor, Stall immunity and −Speed. Float Hull gives Hydraulic moves a boost and resists Volt poorly. Hover Fans give +Speed but can't mount heavy Tools. A player should sometimes leave Spider Legs on because they're good in a fight.

### 3c. Getting robots

| Route | How it works |
|---|---|
| **Starter** | Mote (Magnet type, balanced, unique evolving trait). Never sellable. |
| **Buy** | The **Bot Yard** in each town sells 2–3 models at fixed listed prices. Stock is authored per town and knowable in advance. Buying a robot should feel like a real purchase: roughly 3–5 pilot battles' earnings in Region 1. |
| **Capture** | Wild robots roam visibly on routes, with no random grass encounters. Battle one, damage it, then use a **Tether**, a consumable bought at shops. Capture chance rises as the robot's HP falls and is **shown on screen before you throw** (e.g. "Tether: 62%"). It also rises when the robot is Stalled (a status effect). A failed tether is consumed and the battle continues. A robot at 0 HP cannot be captured, because it powers down and drops scrap instead, so overkill has a cost. |
| **Gift / story** | At most one or two in the whole game, clearly authored. |

Each model should be clearly either a **Yard model** (bought) or a **Wild model** (captured), with a few in both pools. Wild-only models give exploration a reason. Yard models give money a reason. Region 1 target: **8–10 models**, of which about 5 are wild and 3–4 are sold, plus Mote.

### 3d. Party and garage

Field a **party of up to 4**. Extra robots live in the **workshop garage** (cap 30 in M1) and can be swapped at any workbench, which every town has. Robots that sit in the garage do not decay. No daycare, breeding or trading in M1.

## 4. World and encounters

Authored, connected towns and routes with a top-down tile world. Towns have a Bot Yard, a parts shop, a workbench, a few named people and a landmark. Routes have visible pilots, visible wild robots that wander in their habitat zone, side paths and at least one gate to come back to later.

- **Pilots** (trainer analogs) battle once for prize money. They are visible, and optional ones offer a clear choice. Defeated pilots stay defeated, and rematches are voluntary and pay less.
- **Wild robots** respawn slowly on routes, so capture and scrap farming are possible but never required.
- **No mandatory grinding.** A player who fights every pilot once and a reasonable number of wild bots should be at the right level for each region boss. Prove it with a progression sim (§10).
- **Healing:** a free full repair at any workbench, plus Patch Kits bought as consumables. No long walk to a recovery center.
- **Defeat** (whole party at 0): return to the last workbench with all robots repaired and lose 10% of carried money. Keep all progress, captures and items.

### Traversal gates: parts open the world (owner requirement)

**Specific robot parts are needed to traverse the environment.** Each gate type needs one Drive or Tool part equipped on a robot in the active party:

| Obstacle | Needs | Visible preview | Region |
|---|---|---|---|
| Unstable rockslide / scree | **Spider Legs** (Drive) | Pale broken stone beside Route 1 | 1 |
| Calm canal / flooded cut | **Float Hull** (Drive) | The turquoise canal on Route 1 | 2 |
| Scrap barricade / anchor gap | **Magnet Grapple** (Tool) | A rusted heap blocking a side path | 2–3 |
| Steam vents / hot service tunnel | **Heat Plating** (Mod) | A venting pipe corridor | 3+ |
| Wind gap / broken bridge | **Hover Fans** (Drive) | A gap with an updraft | 4+ |

Rules:
- **The robot visibly does it.** The party robot with the part steps out, the legs unfold, and it carries Pip over the rubble. This is a short skippable animation, not a flag flip.
- **No equipment chores.** If you own the needed part but no party robot has it equipped, the gate offers **"Refit Mote with Spider Legs?"** (or any compatible party robot) as a one-button swap on the spot. If no party robot is compatible, say so plainly ("Spider Legs need a robot that can carry 3 weight. Hopper is too light."). Don't send the player back to a workbench.
- **Traversal parts are guaranteed,** never random drops. Each comes from a story event, a fixed boss reward or a fixed, visible location such as a salvage cache across the region. They cannot be sold.
- Gates show what they need before you have it ("Unstable rubble: needs climbing legs"). Previewing an obstacle long before you can cross it is the point.
- Every crossing supports a return trip, and you can never save in a position that strands you. Build a reachability validator over the authored world and part requirements.

Region 1 has one gate (the rockslide on Route 2). **Spider Legs are a guaranteed reward** from the Quarry Rise salvage boss, a feral excavator. It also shows the canal (Float Hull) as an honest future promise.

## 5. Battles (turn-based)

One active robot per side, Pokémon-style, with swapping. Each turn, choose one: **Move**, **Swap**, **Item**, **Tether** (wild only) or **Run** (wild only).

- Each robot has up to **4 moves**, from its model's movepool plus any granted by its Tool part.
- **Energy** is the per-robot move resource: moves cost energy, and a basic attack costs none and regenerates a little. This replaces PP and adds a light tempo decision.
- Turn order follows Speed with a few priority moves. Show the predicted turn order when choosing.
- Damage uses a simple formula (attack, armor, power, type multiplier ×2/×1/×0.5, small seeded variance of ±10% at most). Show effectiveness clearly before and after a move.
- **Three status effects** in M1: **Stalled** (skips some turns; helps capture), **Overheated** (takes damage over time; Thermal-themed) and **Shorted** (energy drain). Keep them few and readable.
- Pilot AI picks reasonable moves and swaps on bad matchups, but it is not omniscient: it doesn't read the player's choice before acting.
- Battles are fast: snappy animations, text that advances instantly on input, and a battle-speed option. Target 1–3 minutes for ordinary battles and 4–6 minutes for region bosses.

Keep battle logic in a pure, deterministic module (seeded RNG in state) testable without the DOM.

## 6. Progression and economy

- **Levels:** robots earn XP from battles, including those that participated and, at a reduced share, those in the party that didn't. A **region level cap** (Region 1: level 12) stops overleveling, and robots at the cap convert XP to a little scrap. Levels raise stats along a fixed curve and unlock movepool entries. No evolution in M1. Evolution can be considered in M2 as a part-based **refit** rather than an automatic event.
- **Money (scrap):** pilot victories (main source), wild robot scrap drops (minor) and errands. Spend on robots at the Bot Yard, parts, Tethers and Patch Kits.
- First-clear rewards (pilots, story) are atomic events with stable IDs that can't be duplicated by reload or replay.
- Region 1 tuning target: by the boss, a no-grind player can afford **one Yard robot or two good parts, not both**, plus a sensible number of Tethers. Document the curve in `docs/BALANCE.md`.

## 7. Region 1 content (M1)

- **Rustwick** (start town): Otis's workshop, workbench, Bot Yard (two models), parts shop, rival introduction.
- **Route 1: Canal Path:** 3 pilots and 3 wild models. A visible canal you can't cross yet.
- **Route 2: Quarry Rise:** 3 pilots, 2 more wild models, the rockslide gate, and the salvage boss that guarantees **Spider Legs**.
- **Gearholt** (second town) beyond the rockslide: Bot Yard (two more models, one shared), the region **Circuit Chief** (gym-leader analog) with a 3-robot team, and a slice-complete screen after the win.
- **Rival:** two battles, one early and one before the Chief. The rival's team responds to Pip's starter type.
- 8–10 robot models, about 24 moves, 9–10 parts across all three slots (including Spider Legs), 3 status effects.

## 8. Art and audio direction

Keep the GBA brief's art direction, adapted to the browser: **bright enamel machinery in a lush, lived-in industrial fairytale.** Warm cream and vermilion walls, turquoise canals, brass fittings, deep indigo shadows, chartreuse status lights, and green vegetation reclaiming old machines. Crisp pixel art at an integer scale (suggested logical canvas 480×270 or similar, 16 px tiles). Each robot model needs a distinct silhouette readable at battle size, a front and back battle sprite, and a small overworld sprite. Equipped parts should visibly change the battle sprite where practical.

Must-have polish for M1: Mote's idle animation, a capture sequence with a tether, wobble and lock-in, type-effectiveness hit effects, a rival portrait, Bot Yard purchase presentation and a **Bot Log** (dex analog) that shows seen, owned, habitat and whether a model is Yard or Wild. Original synthesized or authored sound effects, with optional chiptune loops. Audio starts muted or low with a visible toggle.

## 9. Technical contract

- **Repository:** a new sibling project at `../scrap-knights-web/` with its own Git repo, following Blackwater's (`../pirates-redo/`) setup: Vite, TypeScript (strict), Vitest, ESLint, and `npm run check` = build + lint + test.
- **Layout:** `src/battle/` (pure turn engine), `src/world/` (map, movement, encounters), `src/party/` (robots, parts, XP), `src/economy/`, `src/render/` (Canvas 2D), `src/ui/`, `src/persistence/`, `content/` (authored models, moves, types, parts, maps, dialogue, shops). Authored content is validated at build time: unknown IDs, missing sprites, bad type references and unreachable gates fail the build.
- **Input:** keyboard (arrows/WASD, Z/Enter confirm, X/Esc back) **and touch**. Turn-based battles and menus make full touch play achievable, so it is required for M1. A gamepad via the Gamepad API is nice to have.
- **Saving:** versioned JSON in `localStorage` with a checksum and two rotating slots. Saves happen on map transitions, after battles, at workbenches and through a manual save. Export/import as a file. A save made mid-battle resumes that battle exactly (it is small, deterministic state). Corrupt and future-version saves fail with a message, never a silent wipe.
- **Determinism:** seeded RNG in state. A recorded battle input log replays to an identical result.
- Bundle everything locally. No external fetches. Pause on tab hide.

## 10. Milestones

**M0: foundation.** Repo, CI, the battle engine with all M1 rules running headless, and a save round trip. One test map, one wild robot, and a capture working end to end in the browser with placeholder art (allowed **only** here). Prove the battle feels snappy.

**M1: Region 1 (30–45 minutes first-time).** Everything in §7 with real art, the Bot Log, a skippable first-route guide, touch and keyboard controls, and the slice-complete screen.

**M2: only after owner review.** Region 2 with the Float Hull canal gate, the Magnet Grapple, more models, part-based refits and a second Circuit Chief.

**M3: full game ceiling (subject to playtest).** About five regions, ~40 models, a Consortium finale, a champion and credits, in roughly 5–7 hours. These are targets, not a mandate to stub empty regions.

## 11. Acceptance checks (M1)

1. `npm ci && npm run check` passes from a fresh clone. `dist/` runs from static hosting.
2. The full region is playable start to finish with keyboard **and** with touch only.
3. **Both acquisition routes work and feel distinct:** a playthrough buys at least one Yard robot and captures at least one wild robot, and both appear in the party, garage and Bot Log.
4. **Capture honesty:** over a seeded batch (e.g. 10,000 throws at fixed HP and status), observed success rates match the displayed percentage within ±2 points. 0-HP robots are uncapturable and drop scrap.
5. **No-grind proof:** a progression sim that fights each pilot once plus a modest, documented number of wild battles reaches the Circuit Chief at an appropriate level and beats them with a reasonable reference policy. Report the result and the cash curve.
6. Type chart validator passes. A matchup sim shows no model dominating all others at equal level, and the result is recorded.
7. The rockslide is blocked with a specific reason before Spider Legs are owned. Once they're owned, it can be crossed when they're equipped on a party robot or through the one-button refit at the gate. An incompatible party shows a clear reason. Both directions and save/reload on each side are tested, and the reachability validator reports no softlocks.
8. First-clear rewards can't duplicate across reload or replay. Mid-battle save resumes the same state. Corrupt and future saves fail safely, and export/import round-trips.
9. Battle replay determinism: the same seed and input log produce the same result checksum.
10. `docs/PLAYTEST.md` records human feedback separately from automated results, or states that no human playtest has happened yet.

At delivery, answer plainly: **did a tester want to go back for a wild robot they'd seen, and did buying one feel worth the money?**

## 12. Delivery discipline and arcade integration

- Log friction with `papercut -m <model> "..."`. Keep `docs/DECISIONS.md` and a milestone checklist.
- Do not modify the GBA project or the arcade repo during M0/M1. After owner acceptance, integration follows the Blackwater pattern: add a `--from-siblings` entry in `scripts/sync-games.cjs`, a catalog entry, a wrapper, card art and passing arcade tests.
- Do not deploy, publish, push to a public remote or buy assets without explicit authorization. Do not fabricate screenshots, playtests or measurements.

Brief prepared October 7, 2026. Names, numbers and content counts are design defaults unless listed under fixed owner requirements.
