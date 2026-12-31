# Le Chonk — Paris Mouse Run

A lofi-themed pixel platformer starring **Le Chonk**, the fat cat from Mistral AI.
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
| `P` / `ESC` / **❚❚** button | Pause |
| `M` | Mute / unmute |
| `ENTER` | Start / restart |

On touch devices the game fills the screen in landscape (portrait shows a
rotate gate with a **GO LANDSCAPE** button that enters fullscreen and locks
the orientation via the Screen Orientation API, with a manual-rotate
fallback message when the browser blocks it), tapping the playfield jumps,
and pause/mute buttons sit in the HUD. The page prevents scroll/zoom and
respects phone safe-areas.

## Levels

Use **SELECT LEVEL** on the menu to pick a level; **START** begins the selected
one. Best scores and the top-5 table are kept per level, and completed levels
get a ★.

| Level | Goal | Finish |
|---|---|---|
| **Endless** | Survive as long as you can | Classic mode — caught by the Catcatcher ends the run |
| **EU Quarter** | Collect **80 regulations** (documents replace mice; HUD shows `Regs 3/80`) | Daytime Brussels: blue sky with drifting clouds and a sun, grey EU-institution buildings, EU flags on rooftops and lampposts, the **Atomium** (EU flag on top) instead of the Eiffel tower, grey pavement, and a **bureaucrat** chaser. At 80 regulations Le Chonk **runs through a red tape** stretched across the street — it splits apart, the golden **AI Act** flutters down ("RED TAPE CUT!" → "AI ACT FOUND!"), then the LEVEL COMPLETE panel (story mode continues with a dialogue). |

## Story Mode

**STORY MODE** on the menu runs a 5-chapter story with old-school dialogue
cutscenes: animal portraits, a speaker portrait inside the dialogue box,
typewriter text, tap/space to advance, and the speaking portrait lights up.
Progress saves automatically (`chonk_story`); the menu button shows chapter
progress (`STORY MODE 2/5`) and a ★ when complete.

1. **Paris** — collect 100 mice. At the end Le Chonk meets **Minette**, the
   white cat, who gives him a quest: save the EU AI industry.
2. **EU Quarter — Cut the Red Tape** — daytime Brussels (blue sky, clouds,
   grey EU buildings, Atomium, EU flags) with a **bureaucrat** chaser.
   Mice are replaced by **regulation documents**; obstacles are paperwork
   and bureaucrat **desks** only. Collect 80 and Le Chonk **bursts through
   a red tape** stretched across the street — the tape splits, the golden
   **AI Act** flutters down → "AI ACT FOUND!" ending.
3. **Compute Desert** — server-rack skyline with blinking LEDs, **chip**
   collectibles (golden ones are gold chips, never mice), **server racks
   and GPU cards** as obstacles, and **Sam Altman** in a hoodie on your
   tail. Collect 80 chips, then Le Chonk finds **Sam Altman's hidden RAM
   cache** ("RAM CACHE FOUND!").
4. **The Chase** — the frontier model's data fortress (dark red sky, server
   racks). Le Chonk flees the **US frontier model** (a giant bald eagle
   with a stars-and-stripes shield, glowing red eyes when close) while
   collecting **open weights** (blue files); obstacles are **eagle** and
   **panda** minions only. Survive 80 weights → "ESCAPED!" → the arena.
5. **Final Battle** — the **scary full-body panda boss** (red glowing eyes,
   teeth, claws, dark aura) attacks with distillation. Jump on its head to
   stomp it (3 stomps to win). Get hit and you are **stuck while it extracts
   your knowledge**; three hits fill the DISTILLED meter and trigger the
   distillation capture animation. Win → victory cutscene → **THE END**.

Every level has its own chaser, collectible, obstacle set, sky and HUD
labels: Catcatcher + mice + Paris street furniture (Paris/Endless),
bureaucrat + regulations + paperwork/desks (EU Quarter), Sam Altman +
chips + servers/GPUs (Compute Desert), the US model eagle + open weights +
eagle/panda minions (The Chase), and the panda boss (Final Battle). The HUD
danger label and the game-over reason name the chaser of the current level.

## Balance

- Powerups are rare: the first appears after ~26s, then one every ~32–50s
  (previously 9s then 13–21s).
- Goal levels spawn collectible lines at 50% of patterns (4–6 per line),
  with 60% arcs and 50% elevated singles — most collectibles require
  jumping, so passive play collects little. The chaser ramp on goal levels
  caps at 13 px/s (endless: 15).
- Verified with headless bots (`study/measure_quota.js`): a **passive**
  bot (no input) is caught on every goal level within ~15–25s, while an
  **active** bot (jumping for obstacles and elevated collectibles) reaches
  the quota in ~35–45s.

## How to play

- **Mice** = points, and each one pushes the Catcatcher back a little.
  **Golden mice** are worth +100 and push him back a lot.
- **Obstacles** (trash cans, benches, hydrants, Vélib' bikes, café tables,
  trash bags) make you stumble — and the Catcatcher lurches forward. A hit
  also costs you some speed, but only a little.
- **The Catcatcher** never stops coming. His speed ramps up over time, and the
  whole game speeds up too — up to 4× base speed. Keep collecting mice to buy
  yourself room.
- **Top 5 runs** are saved on your device (score, mice, date) and shown as a
  highscore table on the menu and the score panel.
- The **danger meter** (bottom right) shows how close he is. When it fills up…
  he nets you: a short capture animation plays (startled hop, net drop,
  struggling, dizzy stars), then the score panel.

## Powerups

| Powerup | Effect |
|---|---|
| 🥖 Baguette | ~4.5s invincible dash — plow through obstacles, Catcatcher pushed back continuously |
| 🧶 Yarn | Instantly repels the Catcatcher + brief slow-motion |
| 🥛 Milk | Shield that absorbs one obstacle hit (stacks up to 2) |
| 🧀 Cheese | +50 points and a small pushback |

## Development

- `index.html` — the entire game (styles, engine, audio, sprites).
- Powerup sprites are pixel maps too: `BAGUETTE_MAP`/`BAGUETTE_PAL` and
  `YARN_MAP`/`YARN_PAL` in `index.html`, rendered crisply with `drawMap()` —
  edit the maps to redraw them (they are centered on the 24×24 pickup box).
- `big-cat.svg` — the cat sprite (player + footer credit), mirrored so the tail
  trails behind. It is embedded in the engine as a pixel-map (`CAT_MAP`, 17×15
  grid) and pre-rendered to offscreen canvases at an integer scale (`CAT_SCALE`)
  for crisp pixels. `makeVariant()` builds feet/tail poses and `drawCatSprite()`
  drives a side-to-side **waddle** run-cycle plus a stretched jump pose. Edit
  `CAT_MAP`/`CAT_PAL`/`CAT_SCALE` to change or resize the cat.
- Mobile: landscape is required — in portrait on touch devices a full-screen
  rotate gate blocks play (rotating mid-run auto-pauses). The gate's
  **GO LANDSCAPE** button (`#btn-landscape`) requests fullscreen on the
  whole page (`document.documentElement`) and then
  `screen.orientation.lock('landscape')`; `html:fullscreen` CSS centers the
  game with correct 16:9 letterboxing (safe-area aware, no page chrome) so
  the entire playfield is visible. If the API
  is missing or rejects (iOS Safari), `#landscape-msg` tells the player to
  rotate manually. The game fills the
  screen (largest 16:9 fit, safe-area aware, no page chrome); **tap anywhere
  to jump / double jump** and pause with the small ❚❚ button in the HUD.
  Menus open full-screen and the HUD stacks vertically on narrow screens.
- `chonck.svg` — the original official Le Chonk sprite (kept for reference).
- The Eiffel tower in the far background is drawn procedurally
  (`drawEiffel()`): curved exponential taper, splayed base legs with the
  iconic arch, an open lattice shaft, three decks at realistic heights, and
  twinkling deck lights with a blinking red beacon. The far-layer houses
  vary their spacing (tight clusters and wide openings) and keep a small
  clearing around each tower so it stays fully visible when it appears.
- Levels are configured in the `LEVELS` array (id, name, description, goal).
  A mice-quota goal triggers the `romance` state: `updateRomance()` walks the
  white cat in, `drawRomance()` renders it (flipped, via `getCatCanvas(...,
  true)` with `WHITE_CAT_MAP`/`CAT_PAL_WHITE`), hearts and the L'AMOUR! text,
  then `finishLevel()` shows the LEVEL COMPLETE panel. EU-level sprites:
  `EU_FLAG_MAP`, `PAPERWORK_MAP`, `HEART_MAP` (pixel maps like the powerups).
  The EU level is a daytime scene: blue sky gradient, drifting clouds and a
  sun in `drawBackground()`, grey institutional buildings via
  `drawEUBuilding()` (far + mid layers), grey pavement in `drawGround()`, and
  unlit lampposts in `drawLamps()`. `drawAtomium()` (procedural spheres +
  tubes, EU flag on top) replaces `drawEiffel()`, and EU flags are drawn
  on far/mid rooftops and lampposts (`flag` properties from `fillLayer()`).
- Story mode: `STORY` lists the 5 chapter level ids; `beginChapter()`/
  `startStory()` drive progression (persisted in `chonk_story`). Cutscenes
  use the `dialogue` state (`startDialogue()`/`advanceDialogue()`/
  `updateDialogue()`) with `drawPortrait()` portraits (side portraits + a
  speaker portrait inside the dialogue box, `#dlg-face`) and typewriter
  text, and the `ending` state (`startEnding()`) for banner + confetti
  transitions. Goal types: `mice` (Paris, Compute, Chase), `regs` (EU
  Quarter — documents via `collectMouse()`/`drawMouse()`), and `boss`
  (Final Battle). Goal levels spawn denser collectible lines (62% vs 46%
  of patterns, 5–8 per line) and cap the chaser ramp at 9 px/s (vs 15) so
  long quotas stay survivable. The EU ending is the `tape` state
  (`startTape()`/`updateTape()`/`drawTape()`): a red band across the street
  splits at Le Chonk, particles burst, and the golden AI Act descends.
  The compute ending passes a `prop` to `startEnding()` — `drawEnding()`
  renders a descending RAM stick for `RAM CACHE FOUND!`.
- Per-level content: `pickObstacle()` returns level-specific obstacle pools
  (Paris furniture / paperwork+desk / server+GPU / eagle+panda), and
  `drawMouse()` draws level-specific collectibles (mice, regulation
  documents, chips, open-weight files). Chasers: `drawCatcatcher()`
  (Paris/Endless), `drawBureaucrat()` (EU), `drawAltman()` (compute),
  `drawPandaChaser()` is replaced by `drawEagleChaser()` (chase — the US
  model eagle, a mini version of the eagle portrait), and the boss
  itself in the final level (`updateBoss()`/`drawBoss()` with the full-body
  `BOSS_MAP`: stomp = jump on its head; hits fill `distillPct` and trigger
  `drawDistillCapture()`). HUD labels (`#hud-mice-label`, `#danger-word`)
  and game-over reasons are set per level in `updateHUD()`/`update()`.

Test hooks are exposed on `window.__chonck` (state snapshots, spawning,
jump/pause controls) for automated playtesting.

---

coded with Le chonk from [Mistral AI](https://mistral.ai)
