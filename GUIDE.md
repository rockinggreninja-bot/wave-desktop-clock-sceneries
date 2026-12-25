# `.wdcscene` Scripting Guide

A `.wdcscene` file is a plain-text script placed in `Documents\WaveDesktopClock\Sceneries\`.

## 1. Metadata Headers
Put these at the top of your file:
```text
// @name My Scenery Name
// @author your-name
// @slot shore3
```
- `@slot` can be `shore1` (Foreground), `shore2` (Background), or `shore3` (Full Panorama).

## 2. Built-in Context Variables (Read-Only)
- `ox, oy` — Top-left of the widget card
- `W, H` — Width and height of the widget card
- `wy` — Shoreline Y coordinate (top of Wave 1)
- `s` — Scale factor (`W / 250.0 * propScalePct / 100.0`)
- `time` — Animation time in seconds
- `dt` — Frame delta time in seconds
- `dayMix`, `nightMix`, `isNight` — Day/night blend (`0..1`)
- `hoverMix` — Smooth hover blend (`0..1`)
- `clickEnv`, `clickU` — Smooth sinusoidal click envelope (`0..1`) and progress (`0..1`, or `-1` when idle)
- `rain`, `snow`, `storm`, `sunny` — Weather weights (`0..1`)
- `sway` — Smooth wind sway offset in pixels

## 3. Persistent State (`state.*`)
Use `state.myVar` to keep state across frames (for uninterrupted animations):
```text
state.angle = state.angle + dt * (1.2 + hoverMix * 1.5);
```

## 4. Syntax
- Variables: `let x = 10;` and `x = x + 1;`
- Conditionals: `if (nightMix > 0.3) { ... } else { ... }`
- Loops: `for i = 0, 5 { ... }` (inclusive, capped at 512 iterations)
- Functions: `fn drawTree(x, y) { ... }`

## 5. Functions
- **Math:** `sin, cos, tan, abs, min, max, clamp, lerp, floor, ceil, mod, sqrt, pow, pi()`
- **Color:** `rgb(r, g, b)`, `rgba(r, g, b, a)`, `blend(c1, c2, t)`, `hsl(a, h, s, l)`
- **Drawing:**
  - `fillRect(col, x, y, w, h)` / `drawRect(col, strokeW, x, y, w, h)`
  - `fillEllipse(col, x, y, w, h)` / `drawEllipse(col, strokeW, x, y, w, h)`
  - `fillPie(col, x, y, w, h, startDeg, sweepDeg)`
  - `drawArc(col, strokeW, x, y, w, h, startDeg, sweepDeg)`
  - `drawLine(col, strokeW, x1, y1, x2, y2)`
  - `drawBezier(col, strokeW, x1, y1, x2, y2, x3, y3, x4, y4)`
  - `fillGradRect(cTop, cBot, x, y, w, h)`
  - `fillTri(col, x1, y1, x2, y2, x3, y3)`
  - `fillPoly(col, x1, y1, x2, y2, ...)` / `drawPoly(col, strokeW, x1, y1, ...)`
- **Wave 1 Reflections:**
  - `addReflection(xFrac, wTop, wBot, depth, slices, topCol, botCol)`
