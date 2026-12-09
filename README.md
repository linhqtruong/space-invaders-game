# Space Invaders Game

The arcade classic rebuilt with photoreal 3D-rendered ship artwork, escalating waves and destructible shields.

**▶ Play the live demo: [linhtruong.com/game/spaceinvader](https://linhtruong.com/game/spaceinvader)** — no install, runs in your browser.
You can also open `Space Invaders.html` from this repo locally, or use this repo's GitHub Pages site once enabled.

![Gameplay](gameplay.gif)

**Controls:** Arrow keys / mouse to move, Space to fire — touch controls on mobile.

## The AI in this game

The attract-mode agent plays full waves unaided, and the invader formation runs its own coordinated descent logic. Every game in this series ships with an **AI attract mode** (idle on the menu and the game demos itself) and a **toggleable Auto-AI** that can take over play at any time.

## Architecture

```mermaid
flowchart LR
    IN[Input<br/>keys · mouse · touch] --> LOOP[Game loop]
    LOOP --> FORM[Formation controller<br/>grid movement · descent · fire control]
    FORM --> ENT[Entities<br/>invaders · bullets · shields · mothership]
    ENT --> COL[Collision & scoring]
    COL --> REN[Render<br/>3D-rendered sprites on canvas]
    AGENT[Attract-mode agent<br/>aim · dodge · shield play] -->|demo input| ENT
    ENT --> SAVE[(localStorage<br/>high score)]
```

The whole game — engine, AI, graphics, sound — lives in the single file `Space Invaders.html`: a strict-mode IIFE with banner-sectioned modules (input, loop, entities, AI, render, audio), so the file that ships is the file you read.

## Engineering rules

- **One self-contained HTML file** — no build step, no dependencies, no frameworks. View source; that's the whole project.
- **Zero external requests** — graphics are procedural canvas, sound is synthesized WebAudio, and any fonts are embedded in the file. Disconnect the network and it still runs perfectly.
- **Deliberate dialect** — the JavaScript sticks to a widely compatible style (strict-mode IIFE, `var`, function declarations) so the exact file that ships runs on any modern or modest browser, straight off disk, with no transpile step.
- **Desktop + mobile** — keyboard/mouse and touch controls, responsive fullscreen layout.
- **Persistent records** — best scores and settings in `localStorage`.

## Testing

Headless smoke tests ship in `tests/` (Node 18+, zero dependencies):

```sh
node tests/smoke.mjs
```

They verify zero external requests, the single-file shape, a clean parse, and 30 animation frames of runtime without throwing.

## Run locally

```sh
git clone https://github.com/linhqtruong/space-invaders-game.git
cd space-invaders-game
# open index.html (redirects to the game) — or open Space Invaders.html directly
```

## Author

Built by [Linh Q Truong](https://github.com/linhqtruong) — Senior AI Engineer. One of eight single-file AI arcade games, all playable at [linhtruong.com/games](https://linhtruong.com/games/).

**Website: [LinhTruong.com](https://linhtruong.com)**

## License

MIT — see [LICENSE](LICENSE).
