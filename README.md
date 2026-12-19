<div align="center">
  <a href="https://sadaqahmed.github.io/neon-snake/">
    <img src="./docs/banner.svg" alt="Neon Snake — play now" width="100%" />
  </a>

  <br />
  <br />

  **A complete arcade game in one HTML file. No dependencies, no build step, no framework.**

  [![Play](https://img.shields.io/badge/%E2%96%B6%20PLAY%20NOW-2ce8c0?style=for-the-badge&logoColor=0d1117&labelColor=0d1117)](https://sadaqahmed.github.io/neon-snake/)
  [![HTML](https://img.shields.io/badge/HTML-single%20file-e34f26?style=flat-square&logo=html5&logoColor=white)](#)
  [![Deps](https://img.shields.io/badge/dependencies-0-brightgreen?style=flat-square)](#)
  [![License](https://img.shields.io/badge/license-MIT-2ce8c0?style=flat-square)](LICENSE)

</div>

---

## Play it

**→ [sadaqahmed.github.io/neon-snake](https://sadaqahmed.github.io/neon-snake/)**

Works on a phone and on a desktop. There is nothing to install.

## Controls

| Action | Desktop | Mobile |
| --- | --- | --- |
| Move | `↑` `↓` `←` `→` or `W` `A` `S` `D` | Swipe on the board, or the on-screen pad |
| Pause / resume | `Space` | Tap the board, then use the button |
| Restart | `R` | "Play again" |
| Sound on / off | `M` | — |

Eat the pink orbs. Each one is **+10** and makes the snake slightly faster. Hitting a wall or your own body ends the run. Your best score is kept in `localStorage`, so it survives a refresh.

## Features

- **Neon rendering** — every segment is drawn with a hue ramp from head to tail plus a `shadowBlur` glow, on a dark grid with a CRT scanline overlay.
- **Fixed-timestep game loop** — `requestAnimationFrame` measures real delta time and drains a fixed accumulator, so the snake moves at the same speed on a 60 Hz and a 144 Hz screen, and slows down instead of teleporting after a tab switch.
- **Input queue** — up to two buffered turns, validated against the *queued* direction rather than the current one, so a fast double-tap can never fold the snake into itself.
- **Speed curve** — the tick interval drops from 140 ms to 72 ms as the score climbs.
- **Particles** — a small burst on every pickup, with velocity decay and a fade-out.
- **Web Audio blips** — generated with `OscillatorNode`, no audio files; the whole game stays self-contained.
- **Responsive square board** — the canvas is sized from the container in CSS pixels and re-rendered at device pixel ratio, so it stays sharp on retina screens and never overflows a short laptop viewport.
- **Crash-proof persistence** — `localStorage` access is wrapped, so private mode just means no saved high score.

## Run locally

```bash
git clone https://github.com/sadaqahmed/neon-snake.git
cd neon-snake
```

Then either open `index.html` directly in a browser, or serve it:

```bash
npx serve .
# or
python -m http.server 8000
```

There is no install step, no bundler and no dependency graph.

## How the loop works

```js
function frame(now) {
  const dt = Math.min(now - lastTime, 100); // clamp after tab switches
  lastTime = now;

  if (phase === 'running') {
    accumulator += dt;
    while (accumulator >= stepMs) {
      accumulator -= stepMs;
      step();                               // one grid cell of movement
    }
  }

  draw(now);                                // render at display rate
  requestAnimationFrame(frame);
}
```

Rendering is decoupled from simulation: the game state advances in discrete steps, the animation loop runs as fast as the display allows. That is the whole trick behind smooth-looking movement on a grid.

## Project structure

```text
neon-snake/
├── docs/
│   └── banner.svg    # README banner
├── index.html        # the entire game: markup, CSS and JS
└── LICENSE
```

## Ideas / roadmap

- Power-ups: slow-motion, ghost mode (pass through your own tail), double points.
- Obstacles that appear as the score grows.
- A proper `best score` table stored per device, not just one number.
- Optional 8-bit soundtrack with a mute toggle that persists.
- A tiny juice pass: screen shake on death, combo counter for quick pickups.
- Split the single file into modules if it ever needs to grow — right now one file *is* the feature.

## License

MIT — see [LICENSE](LICENSE).

<div align="center">
  <sub>Built by <a href="https://github.com/sadaqahmed">Sadaq Ahmed</a> — because a game loop teaches you things a framework hides.</sub>
</div>
