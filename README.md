# Space Invaders

The arcade classic rebuilt as **one self-contained HTML file** — vanilla
JavaScript and Canvas 2D, zero dependencies, zero external requests — with a
55-invader formation whose march, fire control, dive-bombers and volleys all
run on explicit, readable logic, and an autoplay AI that plays the game by
itself in the attract mode that runs on load. The invaders are not passive
targets: their bolts **lead your cannon's motion**, weighted shooter
selection deliberately **chews through the shield above you**, dive-bombers
swoop at your **predicted** position, and from wave 3 the formation sends
flankers against players who camp under a bunker. The demo player answers
with predictive dodging, shield-preserving lane selection, and a missile
doctrine of its own. Ship artwork is not image files: every craft is
“rendered” once at load onto offscreen canvases by a procedural 3D-style
painting pipeline — metallic hulls, glass canopies, baked engine bloom — and
blitted each frame.

![Gameplay](gameplay.gif)

*Attract mode: the autoplay AI plays alone on wave 2 (the `AI DEMO` watermark
is drawn by the game itself), with a full missile rack for the showpiece.*

## How to run

- **Local:** open `index.html` (it redirects to `Space Invaders.html`, the
  game itself) in any modern browser. No build step, no server, no install.
- **Live:** <https://linhtruong.com/game/spaceinvader>

The game starts in attract mode. Clicking, tapping, or pressing a key takes
you to the menu; **START** begins a run. During a run, the **AI** button (or
`O`) hands control to the autoplay AI at any time.

## How to play

Destroy all 55 invaders before any of them reaches your line (the dashed
line at `H − 96`). You have **3 cannons**; an extra cannon is awarded once at
**1,500 points**. Clearing a wave pays a bonus of **wave × 100** points,
resupplies **+2 missiles**, and starts the next, faster wave.

| Action | Desktop | Mobile |
| --- | --- | --- |
| Move | `←` / `→` or `A` / `D`, or move the mouse (cannon follows it) | Drag on the playfield |
| Fire | `Space` or left-click | **FIRE** button |
| Launch homing missile | `X` or right-click | **MSL** button |
| Auto-AI on/off | `O` or the **AI** button | **AI** button |
| Pause | `P` or the pause button (auto-pauses when the tab hides) | Pause button |
| Menu | `M` or the **M** button | **M** button (hidden on narrow screens) |
| Sound on/off | Sound button | Sound button |
| Help | **?** button | — (hidden on narrow screens) |

On touch devices the **FIRE** and **MSL** buttons appear automatically.

## Mechanics & scoring

### The formation

11 columns × 5 rows = **55 invaders**, in three classes set by row
(`ALIEN_TYPES`):

| Row | Class | Points |
| --- | --- | --- |
| 0 (top) | Scout | **30** |
| 1–2 | Gunship | **20** |
| 3–4 | Dreadnought | **10** |

### Mystery probe (UFO)

A recon probe crosses the top of the screen on a timer
(`ufoEvery = max(9, 22 − (wave − 1) × 2)` seconds, ±30 % jitter). Its value
is **not random**: it cycles deterministically through
**50 → 100 → 150 → 300** by `shotsFired % 4`, so the 300-point shot is every
fourth shot fired. From wave 3 it weaves and sometimes reverses; from wave 4
it flies at low altitude; and it actively jinks away from rising shots.

### Shields

Four aegis bunkers, each a **22 × 15 cell grid** (`BK_W × BK_H`) in the
classic arch silhouette. They block shots from **both** sides and erode per
cell: every bullet impact removes a circular blast of radius ≈ 4.2 cells,
descending invaders plough through them, missile detonations and the railgun
tear larger holes, and a shield-repair pickup restores 35 % of the missing
cells of the most damaged bunker. A bunker's colour reports its integrity:
cyan above 50 %, amber above 25 %, red below.

### Weapons

| Weapon | How | Behaviour |
| --- | --- | --- |
| Blaster | Default | One bolt on screen at a time, 0.22 s cooldown |
| Homing missiles | `X` / right-click / **MSL**; start with 3, max 6, +1 recharges every 20 s, +2 per wave clear | Proportional-navigation steering to the nearest invader (or the probe), proximity fuse, area detonation of radius `max(80, W × 0.062)` that kills at most the **6 nearest** invaders in the blast |
| Spread shot | Pickup, 14 s | 3 pellets in a fan (5 from wave 4), up to 8 on screen, 0.30 s cooldown |
| Railgun | Pickup, 14 s | Instant piercing column 11 px wide that kills everything in its path, 1.0 s cooldown |

Kills drop a pickup **14 %** of the time (missiles +2, spread, railgun, or
shield repair, weighted toward missiles). Kills chained inside a 2.4 s window
announce **Double / Triple / Quad Kill** and **Rampage ×n** from five.

### Losing

A cannon is lost to any invader bolt (including homing seeker bolts) — your
own weapons never harm you — and a dive-bomber's kamikaze ram costs both
ships. You
respawn after 1.4 s while cannons remain. The game ends when the last cannon
falls, or immediately when the formation's lowest invader reaches your line.

## Design & algorithms

Everything lives in the single file `Space Invaders.html`: markup, CSS, and
one inline `<script>` in strict mode, organised into banner-commented
sections (utils, audio, sprite pipeline, state, bunkers, effects, firing,
formation march, AI, collisions, update, render, input, loop, boot). A
`window.__si` handle exposes the internals for automated testing.

```mermaid
graph TD
    subgraph Shell["Browser shell"]
        LOOP["Main loop<br/>requestAnimationFrame · dt clamped to 1/30 s"]
        INPUT["Input<br/>keyboard · mouse · touch drag · FIRE / MSL buttons"]
        HUD["HUD + overlays<br/>score · wave · weapon · missiles · lives"]
        STORE["localStorage<br/>neoninvaders_v1_high / _wave / _muted"]
    end
    subgraph World["Simulation — update(dt)"]
        MARCH["Formation march<br/>marchStep · marchInterval"]
        FIRE["Invader fire control<br/>alienFire · pickShooter · volleyFire"]
        DIVE["Dive-bombers<br/>startDive · updateDivers — Bézier swoops"]
        UFO["Mystery probe<br/>spawn timer · jink / weave / reversal"]
        WEAP["Weapons<br/>playerFire · fireMissile · fireRail · pickups"]
        SKILL["Adaptive skill<br/>30-shot accuracy windows → G.skill"]
        COLL["Collisions<br/>collideBullets — bolts · bunkers · cannon"]
    end
    subgraph AI["Autoplay AI — aiDrive"]
        DODGE["Predictive dodge<br/>bolt projection + Gaussian escape sampling"]
        AIM["Targeting<br/>diver → probe → lowest invader"]
        LANE["Shield lanes<br/>laneBlocked · openLaneNear"]
        DOCTRINE["Weapon doctrine<br/>missiles for clusters/divers · rail down columns"]
    end
    subgraph Art["Pre-rendered art"]
        SPR["Sprite pipeline<br/>paintShip → offscreen canvases at load"]
        BG["Background<br/>painted once per resize · parallax star layers"]
        AUDIO["WebAudio<br/>procedural tones + noise, no audio files"]
    end
    INPUT --> LOOP
    LOOP --> MARCH & FIRE & DIVE & UFO & WEAP & COLL
    SKILL --> FIRE
    SKILL --> DIVE
    AI -->|drives the cannon when aiOn| WEAP
    DODGE --> AIM --> LANE --> DOCTRINE
    COLL --> HUD
    HUD --> STORE
    SPR --> LOOP
    BG --> LOOP
    LOOP --> AUDIO
```

### Game states

```mermaid
stateDiagram-v2
    [*] --> Attract : boot — startAttract()
    Attract --> Menu : click / tap / any key
    Menu --> Playing : START
    Playing --> Paused : P / pause button / tab hidden
    Paused --> Playing : resume
    Paused --> Playing : RESTART (fresh run)
    Paused --> Menu : MENU
    Playing --> Over : last cannon lost, or formation reaches the line
    Over --> Playing : PLAY AGAIN
    Over --> Menu : MENU
    Playing --> Menu : M
    note right of Attract
        demoAI + aiOn, wave 2, skill 0.35,
        6 missiles. Endless respawns;
        an invasion restarts the demo.
    end note
    note right of Playing
        Auto-AI (O) can take over
        or hand back at any time
        without leaving Playing.
    end note
```

### Formation march — the classic speed-up, made continuous

The fleet steps on a timer, `marchInterval()`:

```text
marchBase(wave) = 0.70 × 0.90^(wave − 1)          seconds at full strength
marchInterval   = max(0.055, marchBase × (0.12 + 0.88 × alive / 55))
```

At full strength on wave 1 a step takes 0.70 s; with one invader left it
takes ≈ 0.10 s — the arcade's “fewer invaders, faster march”, as a smooth
function of the surviving fraction rather than a lookup table. Each step
(`marchStep`) moves the formation `gapX × 0.28` sideways; when the living
extremes would cross a margin of `W × 0.035`, the fleet instead reverses
direction and drops `gapY × 0.38`, eroding any bunker cells it now overlaps.
The four-note bass loop (`Audio8.bassTick`, 98 / 92.5 / 87.31 / 82.41 Hz)
runs on the same fraction: its interval is `0.09 + 0.42 × alive/55` seconds.

### Invader fire control

- **Who shoots:** only the bottom-most living invader of each column is
  eligible. `pickShooter` chooses among them by weighted random: weight
  **2.4** for a column whose line of fire passes over a bunker (from wave 2),
  weight 1 otherwise — the fleet preferentially chews through your cover.
- **Aim:** `fireAlienBullet` *leads the target*. It computes the bolt's
  flight time to the cannon line and aims at
  `cannon.x + cannon.vx × tLead × 0.85`, converting the lead into a clamped
  horizontal bolt velocity. 30 % of bolts zigzag; from wave 4, 22 % are
  **seeker bolts** that curve toward the cannon in flight.
- **Volume:** at most `min(1 + (wave − 1), 4)` bolts at once (+1 when the
  adaptive skill value is high), bolt speed scaling
  `1 + min(0.9, (wave − 1) × 0.12)`, shots every
  `rnd(0.35, 0.9) / max(1, aBulletMax × 0.7)` seconds.
- **Volleys:** every `max(3.2, 7.5 − wave × 0.5 − skill × 2.5)` seconds
  (±20 %), the three bottom invaders nearest the cannon fire together at
  1.12× bolt speed; if you are sheltering under a bunker, one bolt already
  in flight toward you is sped up 1.15× to chew the shield faster.

### Dive-bombers

From wave 2 (while more than 8 invaders live), an invader from the top two
rows peels off every `max(4.5, 10 − wave × 0.7 − skill × 3)` seconds and
swoops along a **quadratic Bézier curve** from its formation slot to a point
below the screen, over 2.0–2.7 s, with a sinusoidal wobble added. Its target
point is your **predicted** position, `cannon.x + cannon.vx × 1.15` (±70 px
noise). A diver that touches the cannon destroys both; one that misses
rejoins the formation. From wave 3, 45 % of dives launch a wingman 0.55 s
later, and **camping detection** (cannon under a bunker, moved < 10 px for
2.5 s) cuts the dive interval to 0.45× and restricts divers to the edge
columns — flankers, specifically because a camper's shield blocks the
middle.

### Adaptive difficulty — `G.skill`

The game tracks the player's accuracy in windows of 30 blaster shots:
accuracy above 0.45 raises `skill` by 0.10, below 0.20 lowers it by 0.08
(clamped 0–1); losing a cannon subtracts 0.15. `skill` feeds the probe's
speed, the dive and volley intervals, and the +1 concurrent-bolt bonus
above 0.55. The attract demo runs at a fixed 0.35.

### The autoplay AI — `aiDrive`

The same AI runs the attract demo and the toggleable Auto-AI. Each frame:

```mermaid
flowchart TD
    A["Project every bolt to the cannon line<br/>tHit &lt; 1.4 s → danger at x + vx × tHit,<br/>weight 1.6 / (0.25 + tHit); divers past 45% add weight 2.2"]
    A --> B{dangers?}
    B -- yes --> C["Sample escape x in ±170 px, step 17<br/>score = −0.0012 × |offset| − Σ w × exp(−d² / 2·55²)<br/>move to the best-scoring x"]
    B -- no --> D["Target priority:<br/>1. any diver &nbsp; 2. probe — only when shotsFired % 4 = 3 (the 300-pt shot)<br/>3. lowest invader: score = 2y − 0.35|x − cannon| − 400 if lane blocked"]
    D --> E["Shield check: laneBlocked(target)?<br/>→ openLaneNear slides ±18 px steps to a clear lane"]
    E --> F["Pickup detour if one is falling within 220 px"]
    C --> G["Move at up to W × 0.85 / s"]
    F --> G
    G --> H{threat level &lt; 2.5?}
    H -- no --> I["Hold fire while dodging"]
    H -- yes --> J["Missile if ≥3 invaders within 110 px or a diver is past 25%<br/>Rail if ≥2 invaders share the cannon's column<br/>Else fire when aligned within 10 px and the lane is clear"]
```

Two details make the demo watchable rather than merely competent: it
**refuses to shoot through its own shields** (`laneBlocked` scans the actual
bunker cell grid between the cannon and the target, and `openLaneNear`
relocates to the nearest clear firing lane), and it only hunts the probe on
the shot that pays 300 — the deterministic bonus cycle above is something
the AI exploits and a human can too.

### Sprite pipeline — procedural “3D-rendered” ships

There are no image assets. At load, `buildFleetSprites()` renders each class
once onto an offscreen canvas at high resolution (`paintShip`, with per-class
material definitions in `SHIPDEF`): a metallic base gradient clipped to the
hull silhouette, a directional key light, 430 brushed-metal micro-streaks, a
noise-texture overlay, ambient-occlusion pools, hot specular streaks, etched
panel lines with a light lip, accent rim light, a glass canopy with a fake
environment reflection (`paintCanopy3D`), and baked engine bloom. The probe
saucer and the player cannon get the same treatment. Per frame the renderer
simply blits these sprites and adds the cheap dynamic parts — engine flicker,
muzzle heat, recoil, banking into the march — plus pre-rendered particle
sprites (flash, fireball, smoke, spark), a background painted once per
resize and panned for parallax under three live star layers, and a film-grain
overlay. That split is what keeps a 55-ship fleet with full particle effects
at 60 fps in a single file.

## Tech notes

- **Single file:** `Space Invaders.html` (~117 KB) holds all markup, CSS and
  JavaScript; `index.html` is only a redirect to it. No build step, no
  bundler, no assets.
- **Zero dependencies, zero external requests:** no CDN, no web fonts
  (system font stack), no images, no network calls of any kind. All sound is
  WebAudio oscillators and filtered noise synthesised in code (`Audio8`);
  there are no audio files.
- **Rendering:** two stacked canvases (background + game) driven by
  `requestAnimationFrame` with delta timing clamped to 1/30 s. The logical
  playfield `W × H` tracks the viewport (min 320 × 420), so the game is
  fullscreen and responsive; formation geometry is derived from `W`, which
  is why speeds and radii above are written as fractions of it.
- **Persistence:** only `localStorage`, under the keys
  `neoninvaders_v1_high` (hi-score), `neoninvaders_v1_wave` (best wave) and
  `neoninvaders_v1_muted`.
- **Style:** strict-mode script in a deliberately widely compatible dialect
  (`var`, function declarations, no transpile step), so the file that ships
  runs as-is on any modern browser, straight off disk.

## Tests

```bash
node tests/smoke.mjs
```

The smoke test (Node 18+, zero dependencies) reads the game HTML and
verifies: **zero external requests** (no external `<script src>`,
`<link href>` or `<img src>`, no remote CSS `@import` or `url()`); the
**single-file shape** (exactly one inline `<script>`, no external scripts);
that the JavaScript **parses**; and that the game **initialises and runs 30
animation frames** against a stubbed DOM/canvas without throwing. Exit code
0 means pass.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Linh Truong.
