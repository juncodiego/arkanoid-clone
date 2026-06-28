# Arkanoid Clone — Functional Requirements Specification

## 1. Overview

A single-player brick-breaker game faithful to the 1986 Taito arcade classic. The player controls a paddle to deflect a ball and destroy all bricks on screen to advance through levels.

---

## 2. Game Entities

### 2.1 Paddle

- Horizontal bar anchored near the bottom of the play field.
- Moves left and right only, constrained to the play field boundaries.
- Controlled via keyboard (arrow keys / A–D) and optionally mouse/touch.
- Width is modified by power-ups (Expand, Shrink).
- Has a default fixed width and height.

### 2.2 Ball

- Circular projectile that bounces off walls, the paddle, and bricks.
- Starts attached to the paddle; launches on player input (Space / click).
- Has a fixed speed that may increase as levels progress or after power-up pickup.
- Reflection angle off the paddle depends on where the ball hits (center = straight, edges = steeper angles), giving the player directional control.
- Reflection off bricks and walls is symmetric (angle of incidence = angle of reflection).
- Multiple balls may exist simultaneously (Multi-Ball power-up).

### 2.3 Bricks

Each brick occupies a fixed cell in a grid layout.

| Type       | Hits to destroy | Color (default) | Notes                          |
|------------|-----------------|-----------------|--------------------------------|
| Standard   | 1               | Various         | Destroyed in one hit           |
| Reinforced | 2               | Silver / gray   | Changes appearance after 1 hit |
| Indestructible | ∞           | Gold            | Never destroyed; deflects ball |

- Bricks may contain a hidden power-up released on destruction.
- Brick grid is defined per level in a level data file.

### 2.4 Power-Ups

Power-ups fall straight down from destroyed bricks and are collected by the paddle.

| ID  | Name        | Effect                                                        | Duration    |
|-----|-------------|---------------------------------------------------------------|-------------|
| E   | Expand      | Increases paddle width by 50%                                 | Timed       |
| S   | Shrink      | Decreases paddle width by 33%                                 | Timed       |
| C   | Catch       | Ball sticks to paddle on contact; re-launch with Space        | Timed       |
| L   | Laser       | Paddle fires laser bolts that destroy bricks                  | Timed       |
| D   | Disrupt     | Splits ball into three balls                                  | Until 1 left|
| B   | Break       | Opens a gap at the bottom-right wall for the ball to exit (warp) | Instant |
| P   | Player      | Awards one extra life                                         | Instant     |
| N   | Next (Warp) | Immediately advances to the next level                        | Instant     |

- Only one timed power-up of each category (paddle-size, catch, laser) is active at a time; a new pickup of the same category resets the timer.
- Power-up visual: colored capsule with letter identifier, falls at constant speed.

---

## 3. Play Field

- Fixed resolution logical canvas (e.g., 480 × 640 units).
- Left, right, and top boundaries are solid walls; the ball bounces off them.
- Bottom boundary is lethal: losing the ball there costs a life.
- A border/frame surrounds the play field on three sides (left, right, top).
- Brick grid starts a fixed number of rows below the top wall.

---

## 4. Game States

```
 ┌─────────────┐
 │  Title / Menu│
 └──────┬──────┘
        │ Start
 ┌──────▼──────┐      ┌──────────┐
 │   Playing   │◄─────┤  Paused  │
 └──────┬──────┘ Esc  └──────────┘
        │                   ▲ Esc
   ┌────┴────┐
   │         │
Ball lost  All bricks
           destroyed
   │         │
 ┌─▼──┐   ┌──▼──────┐
 │Lives│   │Level    │
 │> 0  │   │Complete │
 └─┬───┘   └──┬──────┘
   │           │ Next level
 Lives == 0    │
   │       ┌───▼──────┐
 ┌─▼──┐    │Last level?│
 │Game│    └─────┬─────┘
 │Over│          │ Yes
 └────┘    ┌─────▼─────┐
           │  Victory   │
           └────────────┘
```

### 4.1 Title Screen
- Displays game name, high score, and "Press Enter / Start" prompt.
- Animates demo or static art.

### 4.2 Playing
- Active gameplay loop.
- Displays current score, lives, and level number (HUD).

### 4.3 Paused
- Toggled with Esc or P key.
- Freezes all game objects; overlay shows "PAUSED".

### 4.4 Life Lost
- Short death animation when the ball exits the bottom.
- If lives > 0: re-attach ball to paddle and resume.
- If lives == 0: transition to Game Over.

### 4.5 Level Complete
- All destroyable bricks cleared.
- Brief celebration animation / fanfare.
- Advance to next level or Victory if last level.

### 4.6 Game Over
- Displays final score and high score.
- Option to restart or return to Title.

### 4.7 Victory
- Shown after clearing the final level.
- Displays final score and credits.

---

## 5. Scoring

| Event                        | Points          |
|------------------------------|-----------------|
| Destroy Standard brick        | 10 × row multiplier |
| Destroy Reinforced brick (hit 1) | 0             |
| Destroy Reinforced brick (hit 2) | 20 × row multiplier |
| Collect power-up capsule      | 100             |
| Clear entire level            | 1 000 bonus     |
| Extra life awarded (P pickup) | 0               |

- **Row multiplier**: bricks in higher rows (closer to the top) are worth more points. Rows are divided into bands with multipliers 1×–8× from bottom to top.
- **High score** is persisted to local storage / file across sessions.

---

## 6. Lives

- Player starts with **3 lives**.
- Displayed as paddle icons in the HUD.
- One life is lost when all active balls exit through the bottom.
- Maximum lives capped at **5** (P power-up has no effect at cap).

---

## 7. Levels

- Minimum of **8 levels** included.
- Each level is defined by a grid layout specifying brick type per cell.
- Increasing difficulty per level:
  - More reinforced and indestructible bricks.
  - Slightly faster ball speed.
  - Fewer or harder-to-reach power-up bricks.
- Level data is stored in an external file (JSON or similar) to allow easy authoring.

---

## 8. Physics & Collision

### 8.1 Ball Movement
- Ball moves at a constant speed vector; speed magnitude is fixed per level.
- Frame-rate-independent movement (delta-time based).

### 8.2 Collision Detection
- **Wall collisions**: invert the appropriate velocity component on contact.
- **Paddle collision**: reflect Y-velocity; adjust X-velocity based on offset from paddle center.
  - Offset normalized to [−1, 1]; maps to an X-velocity range that keeps speed magnitude constant.
- **Brick collision**: determine which face of the brick was hit (top/bottom vs. left/right) and invert the corresponding velocity component. Destroy/damage the brick.
- **Multiple simultaneous collisions**: handle gracefully (prioritise the closest contact point).

### 8.3 Laser (Power-up L)
- Laser bolts travel upward from the paddle at fixed speed.
- Destroy a brick (or reduce its hit count) on contact; bolt is consumed.
- Bolts do not interact with the ball or indestructible bricks.

---

## 9. Controls

| Action           | Keyboard          | Mouse / Touch               |
|------------------|-------------------|-----------------------------|
| Move paddle left | Left arrow / A    | Move cursor / finger left   |
| Move paddle right| Right arrow / D   | Move cursor / finger right  |
| Launch ball      | Space             | Left click / tap            |
| Fire laser       | Space (with L up) | Left click / tap (with L up)|
| Pause / Resume   | Esc or P          | —                           |
| Confirm / Start  | Enter             | Left click                  |

---

## 10. Audio

| Sound Effect         | Trigger                                      |
|----------------------|----------------------------------------------|
| Ball–wall hit        | Ball bounces off side or top wall            |
| Ball–paddle hit      | Ball contacts paddle                         |
| Brick destroyed      | Standard / reinforced brick eliminated        |
| Brick hit (no destroy)| Reinforced brick takes first hit            |
| Power-up collected   | Paddle catches a capsule                     |
| Life lost            | Ball exits bottom                            |
| Level complete       | All destroyable bricks cleared               |
| Game over            | Lives reach zero                             |
| Laser fire           | Player fires a laser bolt                    |

- Background music track per level (loop); separate track for title screen.
- Master volume control accessible from the title/pause menu.
- Sounds are optional (mutable) without affecting gameplay.

---

## 11. Visual Requirements

- Smooth 60 fps rendering.
- Distinct visual style per brick type (color + shape variation).
- Power-up capsules clearly distinguishable by color and letter.
- HUD (score, lives, level) displayed without obscuring the play field.
- Transition animations between states (fade in/out).
- Ball leaves a short motion trail for visibility.

---

## 12. Persistence

- High score saved locally across sessions.
- No server-side storage required for v1.

---

## 13. Out of Scope (v1)

- Multiplayer.
- Level editor UI.
- Leaderboard / online scores.
- Mobile app distribution.
- Controller / gamepad support.
