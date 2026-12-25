# Le Chonck — Paris Mouse Run

A lofi-themed pixel platformer starring **Le Chonck**, the fat cat from Mistral AI.
Dusk on the streets of Paris: scoop up mice, jump over street furniture, grab
powerups — and whatever you do, don't let **The Catcatcher** catch you.

Built as a single self-contained `index.html` (canvas engine + generative
WebAudio lofi soundtrack + Mistral pixel UI). No dependencies, no build step.

## Play

Open `index.html` in any modern browser. That's it.

Or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Controls

| Input | Action |
|---|---|
| `SPACE` / `↑` / `W` / tap | Jump — press again mid-air to double jump |
| `P` / `ESC` | Pause |
| `M` | Mute / unmute |
| `ENTER` | Start / restart |

## How to play

- **Mice** = points, and each one pushes the Catcatcher back a little.
  **Golden mice** are worth +100 and push him back a lot.
- **Obstacles** (trash cans, benches, hydrants, Vélib' bikes, café tables,
  trash bags) make you stumble — and the Catcatcher lurches forward.
- **The Catcatcher** never stops coming. His speed ramps up over time, and the
  whole game speeds up too. Keep collecting mice to buy yourself room.
- The **danger meter** (bottom right) shows how close he is. When it fills up…
  it's over.

## Powerups

| Powerup | Effect |
|---|---|
| 🥖 Baguette | ~4.5s invincible dash — plow through obstacles, Catcatcher pushed back continuously |
| 🧶 Yarn | Instantly repels the Catcatcher + brief slow-motion |
| 🥛 Milk | Shield that absorbs one obstacle hit (stacks up to 2) |
| 🧀 Cheese | +50 points and a small pushback |

## Development

- `index.html` — the entire game (styles, engine, audio, sprites).
- `big-cat.svg` — the cat sprite (player + footer credit). It is embedded in
  the engine as a pixel-map (`CAT_MAP`, 17×15 grid) and pre-rendered to an
  offscreen canvas at an integer scale (`CAT_SCALE`) so the in-game cat is
  pixel-identical and crisp. Edit `CAT_MAP`/`CAT_PAL`/`CAT_SCALE` to change or
  resize the cat.
- `chonck.svg` — the original official Le Chonck sprite (kept for reference).

Test hooks are exposed on `window.__chonck` (state snapshots, spawning,
jump/pause controls) for automated playtesting.

---

coded with Le chonck from [Mistral AI](https://mistral.ai)
