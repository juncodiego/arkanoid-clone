# Arkanoid

A single-player brick-breaker game faithful to the 1986 Taito arcade classic, implemented as a **single self-contained HTML file** — no build tools, no dependencies, no server required.

## Play

Open `index.html` in any modern browser and start playing immediately.

## Controls

| Action | Keyboard | Mouse / Touch |
|---|---|---|
| Move paddle | Arrow keys / A & D | Move cursor or finger |
| Launch ball | Space | Click / tap |
| Fire laser | Space (with Laser active) | Click / tap |
| Pause / Resume | Esc or P | — |
| Confirm / Start | Enter | Click |

## Features

- **8 levels** with increasing difficulty — more reinforced and indestructible bricks, faster ball, fewer power-ups
- **8 power-up types** that drop from destroyed bricks:

  | Letter | Name | Effect |
  |---|---|---|
  | E | Expand | Paddle grows 50% wider |
  | S | Shrink | Paddle shrinks 33% |
  | C | Catch | Ball sticks to paddle; re-launch with Space |
  | L | Laser | Paddle fires laser bolts that destroy bricks |
  | D | Disrupt | Ball splits into three |
  | B | Break | Opens a gap in the right wall (warp exit) |
  | P | Player | +1 extra life (max 5) |
  | N | Next | Instantly advance to the next level |

- **3 brick types**: Standard (1 hit), Reinforced (2 hits), Indestructible (never destroyed)
- **Procedural audio** via Web Audio API — no audio files needed
- **Particle effects** on brick destruction
- **High score** persisted to `localStorage` across sessions
- **Responsive canvas** that scales to any screen while preserving the 480×640 aspect ratio
- **Touch support** for mobile browsers

## Scoring

| Event | Points |
|---|---|
| Destroy standard brick | 10 × row multiplier (1×–8× from bottom to top) |
| Destroy reinforced brick | 20 × row multiplier |
| Collect power-up | 100 |
| Clear a full level | 1 000 bonus |

## Development Approach

This project was built using **spec-driven development**:

1. **Functional specification** (`SPEC.md`) — defined all game rules, entities, states, controls, scoring, and audio requirements before any code was written.
2. **Technical implementation plan** (`PLAN.md`) — derived from the spec; describes architecture, data structures, collision algorithms, and a phased build order.
3. **Task-based implementation** — the plan was split into discrete tasks and implemented end-to-end by [Claude Code](https://claude.ai/code).

## Technical Notes

The entire game — HTML, CSS, JavaScript, level data, and audio — lives in `index.html`. Key implementation details:

- **Rendering**: HTML5 Canvas 2D API at a logical 480×640 resolution
- **Game loop**: `requestAnimationFrame` with delta-time capped at 50 ms to handle tab blur
- **Collision**: Circle–AABB for ball vs. bricks/paddle; AABB–AABB for lasers and power-ups
- **Audio**: Synthesised tones via Web Audio API (created on first user gesture to satisfy autoplay policy)
- **Persistence**: `localStorage` key `arkanoid_hi`

See `SPEC.md` for full functional requirements and `PLAN.md` for the technical implementation plan.

## Browser Compatibility

Works in any browser that supports HTML5 Canvas and Web Audio API: Chrome, Firefox, Safari, and Edge.
