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
- `wy`, `baseY`, `amp`, `phase` — Wave 1 Y coordinate (`oy + baseY`), relative height, amplitude, and phase
- `s` — Scale factor (`W / 250.0 * propScalePct / 100.0`)
- `time`, `cloudTime`, `nowSec`, `dt` — Animation time, cloud clock, monotonic seconds, and frame delta
- `hour`, `min`, `sec` — Local wall-clock time
- `dayMix`, `nightMix`, `goldenMix`, `isNight` — Day/night and golden-hour blend (`0..1`)
- `hoverMix`, `propHoverMix`, `isHover` — Smooth hover blends (`0..1`) and boolean hover state
- `clickEnv`, `clickU`, `shoreClickU`, `bu`, `eggBridgeU` — Click envelope (`0..1`), progress (`-1` when idle), and bridge egg progress
- `newClick`, `clickSeq`, `clickX` — Edge-triggered click flag, incrementing counter, and normalized X (`0..1`)
- `rain`, `snow`, `storm`, `sunny`, `stormDark`, `isRain`, `isStorm`, `isSnow` — Weather weights & flags
- `sway`, `audio`, `speedScale` — Wind sway offset, WASAPI audio level, and speed multiplier
- `shore1On`, `shore2On` — Whether Foreground / Background slots are active

## 3. Persistent State (`state.*`)
Use `state.myVar` to keep state across frames (for uninterrupted animations and state machines):
```text
state.angle = state.angle + dt * speedScale * (1.2 + hoverMix * 1.5);
```
*(Gallery preview cards run with isolated temporary state so live animations are never disturbed.)*

## 4. Syntax
- Variables: `let x = 10;` and `x = x + 1;`
- Conditionals: `if (nightMix > 0.3) { ... } else { ... }`
- Loops: `for i = 0, 5 { ... }` (inclusive, capped at 512 iterations)
- Functions: `fn drawTree(x, y) { ... }` (max call depth 24, execution budget 80,000 steps per frame)

## 5. Functions
- **Math & Waves:** `sin, cos, tan, atan2, exp, abs, min, max, clamp, lerp, smoothstep, hypot, sign, rand, floor, ceil, mod, sqrt, pow, pi(), waveY(x), waveSlope(x), wrapX(t, spd, margin, rev)`
  - `mod(a, b)` always returns a non-negative remainder.
  - `pow(base, exp)` supports negative bases for integer exponents.
- **Color:** `rgb(r, g, b)`, `rgba(r, g, b, a)`, `withAlpha(col, a)`, `blend(c1, c2, t)`, `hsl(a, h, s, l)`
- **Transform & Clip Stack:** `save()`, `restore()`, `translate(dx, dy)`, `rotate(deg)`, `scale(sx, sy)`, `clipRect(x, y, w, h)` *(all un-restored states are auto-restored at end of frame)*
- **Path Builder:**
  - `pathBegin()`, `pathMove(x, y)`, `pathLine(x, y)`, `pathBezier(cx1, cy1, cx2, cy2, x, y)`
  - `pathArc(x, y, w, h, startDeg, sweepDeg)` *(updates current point to exact arc endpoint)*
  - `pathEllipse(x, y, w, h)`, `pathRoundRect(x, y, w, h, r)`, `pathCurve(x1, y1, ...)`, `pathClose()`
  - `pathFill(col)`, `pathStroke(col, strokeW)`, `pathFillGrad(c1, c2, x1, y1, x2, y2)`, `pathClip()`
- **Drawing:**
  - `fillRect(col, x, y, w, h)` / `drawRect(col, strokeW, x, y, w, h)`
  - `fillRoundRect(col, x, y, w, h, r)` / `drawRoundRect(col, strokeW, x, y, w, h, r)`
  - `fillEllipse(col, x, y, w, h)` / `drawEllipse(col, strokeW, x, y, w, h)` / `fillGradEllipse(cInner, cOuter, x, y, w, h)`
  - `fillPie(col, x, y, w, h, startDeg, sweepDeg)` / `drawPie(col, strokeW, x, y, w, h, startDeg, sweepDeg)`
  - `drawArc(col, strokeW, x, y, w, h, startDeg, sweepDeg)`
  - `drawLine(col, strokeW, x1, y1, x2, y2)` / `drawLineCap(col, strokeW, x1, y1, x2, y2)`
  - `drawBezier(col, strokeW, x1, y1, x2, y2, x3, y3, x4, y4)`
  - `drawCurve(col, strokeW, x1, y1, ...)` / `fillClosedCurve(col, x1, y1, ...)`
  - `fillGradRect(cTop, cBot, x, y, w, h)` / `fillGradRectH(cLeft, cRight, x, y, w, h)`
  - `fillTri(col, x1, y1, x2, y2, x3, y3)`
  - `fillQuad` / `fillPoly(col, x1, y1, x2, y2, ...)` / `fillGradPoly(cTop, cBot, x1, y1, ...)` / `drawPoly(col, strokeW, x1, y1, ...)`
- **Wave 1 Reflections:**
  - `addReflection(xFrac, wTop, wBot, depth, slices, topCol, botCol)`

## 6. Authoring & Depth-Layering Logic (For AI Models)
For strict DSL pitfalls (no `? :` ternary, top-level `fn` rules), painter's-algorithm Z-order, cumulative atmospheric haze veils, and a copy-pasteable template + lint check, see [AI_SCENE_GUIDE.md](./AI_SCENE_GUIDE.md).
