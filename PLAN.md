# Arkanoid Clone — Technical Implementation Plan

## Constraint: Single HTML File

All HTML, CSS, JavaScript, level data, and audio are self-contained in `index.html`. No build tools, no external dependencies, no network requests.

---

## 1. Technology Choices

| Concern        | Choice                     | Rationale                                                        |
|----------------|----------------------------|------------------------------------------------------------------|
| Rendering      | HTML5 Canvas 2D API        | Pixel-precise control, no framework overhead, works offline      |
| Game loop      | `requestAnimationFrame`    | Browser-synced at 60 fps; provides timestamp for delta-time      |
| Audio          | Web Audio API (procedural) | No audio files needed; synthesised tones fit in a single file    |
| Persistence    | `localStorage`             | Key-value store available in all browsers without a server       |
| Level data     | JS literal (const array)   | JSON-in-JS embedded in `<script>`; no fetch required             |
| Styling        | Inline `<style>` block     | Canvas is full-screen; minimal CSS needed                        |

---

## 2. File Structure

```
index.html
├── <head>
│   ├── <meta charset, viewport, title>
│   └── <style>          ← all CSS (body, canvas centering, cursor hide)
└── <body>
    ├── <canvas id="c"> ← single rendering surface
    └── <script>         ← entire game (constants → classes → loop → init)
        ├── CONSTANTS
        ├── LEVEL_DATA
        ├── AudioEngine
        ├── Input
        ├── Entities (Paddle, Ball, Brick, PowerUp, Laser)
        ├── CollisionSystem
        ├── ParticleSystem
        ├── StateMachine + States
        ├── Renderer
        ├── Game (orchestrator)
        └── bootstrap (window.onload)
```

---

## 3. Constants & Configuration

Define all magic numbers at the top of the script as a frozen `CFG` object. This makes tuning trivial without hunting through code.

```js
const CFG = Object.freeze({
  // Canvas
  W: 480, H: 640,

  // Play field insets (wall thickness)
  WALL_LEFT: 14, WALL_RIGHT: 14, WALL_TOP: 30, WALL_BOTTOM: 0,

  // Paddle
  PADDLE_Y_OFFSET: 40,       // px from bottom
  PADDLE_W: 80, PADDLE_H: 12,
  PADDLE_SPEED: 380,         // px/s (keyboard)
  PADDLE_EXPAND_MULT: 1.5,
  PADDLE_SHRINK_MULT: 0.67,
  POWERUP_DURATION: 15000,   // ms for timed power-ups

  // Ball
  BALL_R: 7,
  BALL_SPEED_BASE: 260,      // px/s level 1
  BALL_SPEED_INC: 10,        // px/s added per level
  BALL_TRAIL_LEN: 6,

  // Bricks
  BRICK_COLS: 13, BRICK_ROWS: 13,
  BRICK_W: 32, BRICK_H: 14,
  BRICK_MARGIN: 2,
  BRICK_GRID_TOP: 60,

  // Power-up capsule
  POWERUP_W: 24, POWERUP_H: 12,
  POWERUP_SPEED: 80,

  // Laser
  LASER_W: 4, LASER_H: 16,
  LASER_SPEED: 500,
  LASER_COOLDOWN: 400,       // ms between shots

  // Scoring
  SCORE_POWERUP: 100,
  SCORE_LEVEL_CLEAR: 1000,

  // Lives
  LIVES_START: 3, LIVES_MAX: 5,

  // Animation
  DEATH_ANIM_MS: 1200,
  LEVEL_COMPLETE_MS: 1800,
  TRANSITION_MS: 400,
});
```

---

## 4. Level Data Format

Levels are a plain JS array of objects embedded in the script. Cell codes:

| Code | Brick type       | Power-up inside |
|------|------------------|-----------------|
| `0`  | Empty            | —               |
| `1`  | Standard         | None            |
| `2`  | Reinforced       | None            |
| `X`  | Indestructible   | —               |
| `1E` | Standard + Expand| —               |
| `1L` | Standard + Laser | —               |
| …    | (any combo)      | —               |

```js
const LEVELS = [
  {
    ballSpeed: 260,
    grid: [          // 13 cols × 13 rows, top-to-bottom
      "0000000000000",
      "1111111111111",
      "1111111111111",
      "2222222222222",
      "0000000000000",
      // …
    ],
    powerups: {      // row,col → powerup type character
      "1,4": "E",
      "2,9": "L",
    },
  },
  // … 7 more levels
];
```

The grid string is parsed at level-load time into a 2D array of `Brick` objects. Keeping it as strings makes it easy to author visually in the source.

---

## 5. Entity Design

All entities are plain JS objects (no classes needed). Factory functions create them; update functions mutate them in-place.

### 5.1 Paddle

```js
// Shape: rectangle
{
  x,          // left edge (centre would require extra arithmetic everywhere)
  y,          // top edge
  w,          // current width (modified by E/S power-ups)
  baseW,      // default width (used to restore on new level)
  h,
  laserActive,
  laserTimer,
  laserCooldownRemaining,
  catchActive,
  catchTimer,
}
```

### 5.2 Ball

```js
// Shape: circle
{
  x, y,       // centre
  vx, vy,     // velocity px/s
  r,
  stuck,      // boolean — attached to paddle pre-launch
  stuckOffsetX, // offset from paddle centre when stuck
  trail: [],  // [{x,y}, …] last N positions for trail rendering
}
```

Multiple balls are stored in a `balls[]` array. All game logic iterates the array.

### 5.3 Brick

```js
{
  x, y,       // top-left pixel position (computed from grid col/row)
  w, h,
  col, row,   // grid coordinates
  type,       // 'standard' | 'reinforced' | 'indestructible'
  hitsLeft,   // 1 | 2 | Infinity
  powerup,    // null | 'E'|'S'|'C'|'L'|'D'|'B'|'P'|'N'
  alive,
  crackPhase, // 0 or 1 (visual crack on reinforced after first hit)
}
```

Bricks are stored in a flat `bricks[]` array (pre-filtered to `alive === true` each frame for collision; pre-filtering is fast enough for ≤169 bricks).

### 5.4 PowerUp Capsule

```js
{
  x, y,       // centre
  type,       // 'E'|'S'|'C'|'L'|'D'|'B'|'P'|'N'
  vy,         // constant downward speed
  alive,
}
```

### 5.5 Laser Bolt

```js
{
  x, y,       // top-centre
  vy,         // negative (upward)
  alive,
}
```

---

## 6. Collision System

All collision is AABB-based (axis-aligned bounding boxes) for bricks and capsules; circle-AABB for the ball.

### 6.1 Ball vs. Wall

```
if ball.x - ball.r < WALL_LEFT  → ball.vx = +|ball.vx|, play wallHit sound
if ball.x + ball.r > W - WALL_RIGHT → ball.vx = -|ball.vx|, play wallHit sound
if ball.y - ball.r < WALL_TOP   → ball.vy = +|ball.vy|, play wallHit sound
if ball.y + ball.r > H          → ball is lost (life-lost sequence)
```

### 6.2 Ball vs. Paddle (Circle–AABB)

1. Find the closest point on the paddle rect to the ball centre.
2. If distance from ball centre to closest point ≤ `ball.r`, collision occurred.
3. Compute normalised offset: `t = (ball.x − paddle.x − paddle.w/2) / (paddle.w/2)` clamped to [−1, 1].
4. Map to angle: `angle = t × MAX_ANGLE` (e.g., `MAX_ANGLE = 60°`).
5. Recompute velocity: `vx = speed × sin(angle)`, `vy = -speed × cos(angle)`.
6. Nudge ball above paddle to prevent tunnelling.

### 6.3 Ball vs. Brick (Circle–AABB)

For each alive brick:
1. Clamp ball centre to brick rect to get closest point.
2. If distance ≤ `ball.r`, collision.
3. Determine axis: if `|dx| > |dy|` hit came from left/right → invert `vx`; else invert `vy`.
4. Call `damageBrick(brick)`.

**Tunnelling prevention**: if `ball.speed × dt > ball.r` (fast ball), use swept-circle test or sub-step (split the dt into two half-steps). With `BALL_SPEED_BASE ≤ 320 px/s` and 60 fps (`dt ≈ 16ms`), max travel per frame ≈ 5.5 px < `ball.r = 7 px`, so tunnelling cannot occur without sub-stepping being needed until the ball exceeds ~430 px/s.

### 6.4 Laser vs. Brick (AABB–AABB)

Simple rectangle overlap test per bolt per alive brick. Bolt destroyed on contact.

### 6.5 PowerUp vs. Paddle (AABB–AABB)

Capsule rect overlaps paddle rect → collect.

### 6.6 Collision Priority (multiple simultaneous hits)

When the ball hits multiple bricks in the same frame, collect all hits first, then:
- Invert `vx` if any hit was from a left/right face.
- Invert `vy` if any hit was from a top/bottom face.
- Damage all hit bricks.

This avoids double-inverting the velocity.

---

## 7. State Machine

```js
const STATE = {
  TITLE:          'title',
  PLAYING:        'playing',
  PAUSED:         'paused',
  LIFE_LOST:      'lifeLost',
  LEVEL_COMPLETE: 'levelComplete',
  GAME_OVER:      'gameOver',
  VICTORY:        'victory',
};

let state = STATE.TITLE;
let stateTimer = 0;   // ms elapsed in current state (used for animations)

function setState(next) {
  state = next;
  stateTimer = 0;
  onEnter[next]?.();
}
```

Each state has an `onEnter`, `update(dt)`, and `render()` handler stored in plain objects. The main game loop calls `update[state](dt)` and `render[state]()`.

---

## 8. Game Loop

```js
let lastTime = 0;

function loop(ts) {
  const dt = Math.min((ts - lastTime) / 1000, 0.05); // cap at 50ms to survive tab blur
  lastTime = ts;

  update(dt);
  render();

  requestAnimationFrame(loop);
}

requestAnimationFrame(ts => { lastTime = ts; requestAnimationFrame(loop); });
```

The `dt` cap prevents huge jumps when the tab re-gains focus after being hidden.

---

## 9. Input System

```js
const keys = {};
const mouse = { x: 0, pressed: false };

window.addEventListener('keydown', e => {
  keys[e.code] = true;
  handleKeyPress(e.code);   // for one-shot actions (launch, pause, fire)
  e.preventDefault();       // prevent Space from scrolling
});
window.addEventListener('keyup',   e => { keys[e.code] = false; });

canvas.addEventListener('mousemove', e => {
  const rect = canvas.getBoundingClientRect();
  mouse.x = (e.clientX - rect.left) * (CFG.W / rect.width);
});
canvas.addEventListener('mousedown', () => { mouse.pressed = true; handleClick(); });
canvas.addEventListener('mouseup',   () => { mouse.pressed = false; });

// Touch
canvas.addEventListener('touchmove', e => {
  const rect = canvas.getBoundingClientRect();
  mouse.x = (e.touches[0].clientX - rect.left) * (CFG.W / rect.width);
  e.preventDefault();
}, { passive: false });
canvas.addEventListener('touchstart', () => handleClick());
```

Paddle movement per frame:
```js
// Keyboard
if (keys['ArrowLeft'] || keys['KeyA']) paddle.x -= CFG.PADDLE_SPEED * dt;
if (keys['ArrowRight'] || keys['KeyD']) paddle.x += CFG.PADDLE_SPEED * dt;

// Mouse (when pointer is over canvas, track directly)
if (mouse.active) paddle.x = mouse.x - paddle.w / 2;

paddle.x = clamp(paddle.x, CFG.WALL_LEFT, CFG.W - CFG.WALL_RIGHT - paddle.w);
```

---

## 10. Audio Engine

Use the Web Audio API with procedural sounds (no audio files). A single `AudioContext` is created on first user gesture (browser autoplay policy).

```js
let audioCtx = null;

function ensureAudio() {
  if (!audioCtx) audioCtx = new AudioContext();
}

function playTone({ freq = 440, type = 'square', duration = 0.08, gain = 0.3, freqEnd = null }) {
  if (!audioCtx || muted) return;
  const osc = audioCtx.createOscillator();
  const vol = audioCtx.createGain();
  osc.connect(vol);
  vol.connect(audioCtx.destination);
  osc.type = type;
  osc.frequency.setValueAtTime(freq, audioCtx.currentTime);
  if (freqEnd) osc.frequency.linearRampToValueAtTime(freqEnd, audioCtx.currentTime + duration);
  vol.gain.setValueAtTime(gain, audioCtx.currentTime);
  vol.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + duration);
  osc.start();
  osc.stop(audioCtx.currentTime + duration);
}
```

Sound definitions:

| Event          | Parameters                                           |
|----------------|------------------------------------------------------|
| wallHit        | freq 480, type 'square', dur 0.05                    |
| paddleHit      | freq 300, type 'sine', dur 0.08                      |
| brickBreak     | freq 600→100, type 'sawtooth', dur 0.12 (sweep down) |
| brickHit       | freq 350, type 'square', dur 0.06                    |
| powerupCollect | freq 800→1200, type 'sine', dur 0.2 (sweep up)       |
| lifeLost       | freq 200→50, type 'sawtooth', dur 0.6 (sweep down)   |
| levelComplete  | freq 523→784→1047, type 'sine', dur 0.5 (arpeggio)   |
| gameOver       | freq 220→110, type 'sawtooth', dur 1.0               |
| laserFire      | freq 1200→400, type 'square', dur 0.1                |

Background music: a simple `setInterval`-driven arpeggio pattern using the same `playTone` function, swapped per level.

---

## 11. Renderer

All drawing is done on the single `<canvas>` with the 2D context. Each frame:

1. **Clear**: `ctx.clearRect(0, 0, W, H)` (or fill with background colour).
2. **Walls**: filled rectangles for left, right, top border.
3. **Bricks**: filled rect (brick colour) + stroke (border). Reinforced bricks draw a crack overlay when `crackPhase === 1`.
4. **Paddle**: rounded rect (`ctx.roundRect` or manual arc path).
5. **Balls**: for each ball, draw trail (semi-transparent circles, decreasing opacity) then the ball itself.
6. **Power-up capsules**: rounded pill shape + letter.
7. **Laser bolts**: thin rectangle.
8. **Particles**: small squares/circles emitted on brick break, fading over lifetime.
9. **HUD**: score (top-right), lives as mini-paddle icons (top-left), level number (top-centre). Drawn last so always on top.
10. **State overlays**: semi-transparent black fill + centred text for PAUSED / GAME OVER / VICTORY / LEVEL COMPLETE.

**Scaling**: the canvas logical size is `480 × 640`. CSS scales it to fit the viewport while preserving aspect ratio:

```css
canvas {
  display: block;
  margin: auto;
  width: min(100vw, calc(100vh * 0.75));
  height: min(100vh, calc(100vw / 0.75));
  image-rendering: pixelated;
}
```

---

## 12. Particle System

A lightweight system for visual feedback on brick destruction.

```js
const particles = [];

function spawnParticles(x, y, color, count = 8) {
  for (let i = 0; i < count; i++) {
    const angle = (Math.PI * 2 * i) / count;
    particles.push({
      x, y,
      vx: Math.cos(angle) * (60 + Math.random() * 80),
      vy: Math.sin(angle) * (60 + Math.random() * 80),
      life: 1.0,   // normalised, decrements each frame
      decay: 1.5 + Math.random(),
      r: 3 + Math.random() * 3,
      color,
    });
  }
}

function updateParticles(dt) {
  for (const p of particles) {
    p.x += p.vx * dt;
    p.y += p.vy * dt;
    p.vy += 200 * dt;   // gravity
    p.life -= p.decay * dt;
  }
  // Remove dead particles (splice-in-place, backwards loop)
  for (let i = particles.length - 1; i >= 0; i--) {
    if (particles[i].life <= 0) particles.splice(i, 1);
  }
}
```

---

## 13. Power-Up Logic

Active timed power-up state tracked in the `paddle` object and a separate `activeEffects` map:

```js
const activeEffects = {
  paddleSize: null,   // { type: 'E'|'S', timer: ms }
  catch:      null,   // { timer: ms }
  laser:      null,   // { timer: ms }
};
```

On collection:
- **E**: `paddle.w = paddle.baseW * CFG.PADDLE_EXPAND_MULT`; set/reset `activeEffects.paddleSize`.
- **S**: `paddle.w = paddle.baseW * CFG.PADDLE_SHRINK_MULT`; set/reset `activeEffects.paddleSize`.
- **C**: set `activeEffects.catch`; on next paddle–ball contact, set `ball.stuck = true`.
- **L**: set `activeEffects.laser`; Space/click fires laser bolts from both paddle edges.
- **D**: for each current ball, push two additional balls with identical position but ±15° rotated velocity.
- **B**: set a flag `breakWallOpen = true`; in wall-collision check, skip the right-wall bounce.
- **P**: `lives = Math.min(lives + 1, CFG.LIVES_MAX)`.
- **N**: call `setState(STATE.LEVEL_COMPLETE)` immediately.

Timer countdown per frame in `update()`. On expiry, revert the effect and clear the slot.

---

## 14. Persistence

```js
const LS_KEY = 'arkanoid_hi';

function loadHighScore() {
  return parseInt(localStorage.getItem(LS_KEY) || '0', 10);
}

function saveHighScore(score) {
  if (score > loadHighScore()) localStorage.setItem(LS_KEY, String(score));
}
```

Called when the game transitions to `GAME_OVER` or `VICTORY`.

---

## 15. Implementation Phases

### Phase 1 — Skeleton & Render Loop
- `index.html` with canvas, CSS scaling, empty `<script>`.
- `CFG` constants.
- `requestAnimationFrame` loop with delta-time.
- Draw play-field walls and background.

### Phase 2 — Paddle & Ball
- Paddle entity + keyboard/mouse input.
- Single ball, wall bounces, stuck-to-paddle launch.
- Ball trail rendering.

### Phase 3 — Bricks & Basic Collision
- Level data for level 1 parsed into brick array.
- Ball–brick AABB collision, damage, destruction.
- Row-multiplier scoring, score displayed in HUD.

### Phase 4 — Lives & State Machine
- Life counter, lost-ball detection, death animation.
- `TITLE → PLAYING → LIFE_LOST → GAME_OVER` flow.
- `PAUSED` overlay.

### Phase 5 — Power-Ups
- Power-up capsule spawn on brick destroy.
- All 8 power-up types implemented.
- Timed effect timers, HUD indicators.

### Phase 6 — All Levels + Difficulty Curve
- All 8 level grids authored.
- `LEVEL_COMPLETE → (next level | VICTORY)` flow.
- Ball speed increment per level.

### Phase 7 — Audio
- Web Audio API integration.
- All 9 sound effects.
- Background music arpeggio.
- Mute toggle.

### Phase 8 — Particles & Polish
- Particle system on brick break.
- Fade-in/out transitions between states.
- HUD lives as mini-paddle icons.
- Indestructible brick shimmer effect.

### Phase 9 — Persistence & Final QA
- `localStorage` high score.
- Cross-browser testing (Chrome, Firefox, Safari, Edge).
- Performance pass: confirm 60 fps with all particles active.
- Mobile touch testing.

---

## 16. Key Risks & Mitigations

| Risk                                      | Mitigation                                                      |
|-------------------------------------------|-----------------------------------------------------------------|
| Ball tunnels through thin bricks at high speed | Sub-step movement when `speed × dt > ball.r`               |
| Web Audio blocked by autoplay policy       | Create `AudioContext` inside first `keydown` or `click` handler |
| Canvas scaling blurry on retina displays  | Set `canvas.width/height` to logical size; CSS scales up; use `image-rendering: pixelated` |
| Tab blur causes huge dt spike              | Cap `dt` at `0.05` (50 ms) per frame                           |
| Single-file grows unwieldy (>2000 lines)  | Organise with clear `// ── SECTION ──` comment banners; use factory functions, not classes |
| Power-up stacking bugs                    | Each power-up category has a single slot in `activeEffects`; new pickup resets the timer, never stacks |
