# AI Authoring & Logic Guide for `.wdcscene` Files

This guide complements [GUIDE.md](./GUIDE.md) (the API reference). It teaches AI models **how to structure, layer, shade, and validate** WaveDesktopClock sceneries so they render reliably on the first try with real depth, clean weather logic, and zero DSL errors.

---

## 1. Hard DSL Constraints (Check Every File!)

The `.wdcscene` scripting engine is a lightweight custom interpreter — **not** JavaScript, C++, or GLSL.

- **No ternary operator (`? :`)** — Never write `cond ? a : b`. Always use:
  - `if (cond) { x = a; } else { x = b; }`
  - or `lerp(a, b, clamp(weight, 0, 1))` for numeric blends.
- **No unsupported helpers** — Never invent functions like `rgbHex()`, `rgbMix()`, `pathQuad()`, `clamp01()`, or array indexing (`arr[i]`). Use only functions listed in [GUIDE.md](./GUIDE.md) (`rgb`, `rgba`, `withAlpha`, `blend`, `hsl`, `pathBezier`, etc.).
- **Define `fn` helpers at top level** — Do not declare `fn` inside `if` or `for` blocks. (Helper closures inside another top-level `fn` work, e.g. `drawFrond` inside `drawPalm`, but top-level is safest.)
- **Inclusive loop bounds** — `for i = 0, 5 { ... }` runs **6** iterations (`0, 1, 2, 3, 4, 5`). Loops cap at 512 iterations.
- **Execution budgets** — Max call depth `24`; max execution budget `80,000` steps per frame. Avoid nested heavy loops.
- **Safe math** — Use `mod(a, b)` for wrap-around (always returns non-negative remainder) and `max(1, W)` before dividing by `W`.
- **Scale everything by `s`** — `s = W / 250.0 * propScalePct / 100.0`. Multiply all pixel offsets, sizes, stroke widths, and travel margins by `s`.
- **Frame-rate independent state** — When using `state.*`, advance with `dt * speedScale` (not fixed per-frame constants).

---

## 2. Architecture: Strict Painter's Algorithm (Back → Front)

Always organize a `.wdcscene` file into numbered depth layers drawn strictly from farthest to nearest:

1. **Header & Shared Palettes** — `@name`, `@author`, `@slot`, ink hierarchy (`ink`, `archInk`, `mntInk`), and shared weather/haze RGB channels (`hzR, hzG, hzB`).
2. **Layer 1: Distant Backdrop** — Mountains, plateaus, far skyline silhouettes.
   - *Insert Haze Veil 1 right after Layer 1 (before Layer 2).*
3. **Layer 2: Back Landforms** — Dunes, hills, distant tree lines, rolling ridges.
   - *Insert Haze Veil 2 right after Layer 2 (before Layer 3).*
4. **Layer 3: Midground Ground & Architecture** — Causeway, walls, buildings, stalls, shrines, windmills.
   - *Insert Haze Veil 3 right after Layer 3 (before Layer 4).*
5. **Layer 4: Midground Actors** — Caravans, pedestrians, campfires, vehicles, boats.
   - *Insert Haze Veil 4 right after Layer 4 (before Layer 5).*
6. **Layer 5: Foreground Bank & Hero Props** — Shore bank, water/lagoon, hero trees/palms/cacti, rocks, wildlife.
7. **Layer 6: Foreground-Crossing Atmosphere & FX** — Wind streaks, drifting low wisps, tumbleweeds, fireflies, hover birds, click bursts.
8. **Layer 7: Water Reflections** — `addReflection(...)` calls at the very bottom.

---

## 3. Better Atmospheric Haze & Depth Logic

### Rule A: Never dump all haze at the end of the file
Drawing multiple semi-transparent ellipses after Layer 5 covers **everything** (foreground rocks, trees, and actors included). Always place each haze veil **between** the layer it obscures and the next layer closer to the camera.

### Rule B: Plan opacity from farthest → nearest
In painter's algorithm, earlier layers are covered by *every* veil drawn after them. Calculate cumulative visibility (transmittance):

$$T_{\text{layer}} = \prod_{k \ge \text{layer}} \left(1 - \frac{\alpha_k}{255}\right)$$

Target clear visual separation from back to front:

| Depth Plane | Desired Visibility | Typical Veil Strategy |
|---|---|---|
| **Distant mountains** | ~5–15% (almost buried) | `alpha 224–238` silhouette veil + soft ridge drift |
| **Back landforms (dunes/hills)** | ~20–35% (heavily washed out) | `alpha 172–200` per-shape silhouette veil + valley drifts |
| **Midground architecture** | ~45–60% (noticeably hazy) | `alpha 105–125` clipped to building/wall silhouettes + base drift |
| **Midground actors (caravan)** | ~70–80% (lightly dusty) | Vertical gradient `0 → 68` + subtle low rolling drift |
| **Foreground (near viewer)** | ~95–100% (crisp & sharp) | No opaque veil — wind streaks & 1 small low wisp only |

### Rule C: Match silhouettes — never bleed boxes into the sky
A solid `fillRect` or oversized `fillGradEllipse` over mountains creates an ugly tan box floating in the dark night/storm sky.
- For **mountains & dunes**: re-trace the exact shape path (`pathBegin` → `pathBezier` → `pathClose`) and fill with `pathFillGrad(...)`.
- For **architecture**: veil the exact bounding rectangles of towers, walls, and stalls (or trace their combined outline).
- For **full-width actor bands**: use a vertical `pathFillGrad` starting at `alpha = 0` at the top edge down to the target alpha at the ground plane so there is never a hard horizontal seam.

### Rule D: Know the host vs. scenery boundary
The WaveDesktopClock host mod (`.wh.cpp`) renders **global weather effects** (sky darkening, diagonal storm/rain streaks, snow particles) on top of the widget canvas. A `.wdcscene` script **cannot** disable the host mod's rain overlay — only react to `isRain`, `isStorm`, `isSnow`, `storm`, `stormDark` with scene-local behavior (shelter, wind bend, haze veils, campfire state, drifting sand/snow).

---

## 4. Visual Craft & Interactive Logic

- **Two-weight ink hierarchy** — Define three tones that adapt to `isNight` and `isSnow`:
  - `ink` (strongest): foreground props, actors, wildlife.
  - `archInk` (medium): buildings, walls, causeway rims.
  - `mntInk` (softest): distant mountain horizons.
- **Avoid cloned props** — Parameterize reusable helpers with variation flags (`darkVar`, `shapeVar`, `lean`, `scale`) so rocks, trees, and shrubs don't look copy-pasted.
- **Scope click interactions** — Never make clicking *anywhere* trigger every prop. Check distance:
  ```text
  let targetClicked = shoreClickU >= 0 && abs(clickX - 0.21) < 0.095;
  ```
- **Use smooth blends for weather & time** — Prefer `dayMix`, `nightMix`, `goldenMix`, `hoverMix`, and `propHoverMix` where gradual transitions look better than hard boolean snaps.
- **Respect `save()` / `restore()`** — Always pair transforms and `clipRect` / `pathClip` cleanly.
- **Smooth organic geometry** — Use `pathBezier` for hills, trunks, dunes, and fronds rather than kinked polyline segments.

---

## 5. Mandatory Pre-Delivery Validation (PowerShell)

Before finishing any edit, run this check to verify clean syntax and identical copies across scenery folders:

```powershell
$src = 'C:/Users/ZXCITE/Documents/WaveDesktopClock/Sceneries/YourScene.wdcscene'
$txt = Get-Content -Path $src -Raw
$tern  = ([regex]::Matches($txt, '\?')).Count
$rgbh  = ([regex]::Matches($txt, 'rgbHex|rgbMix')).Count
$pquad = ([regex]::Matches($txt, 'pathQuad')).Count
$openB = ([regex]::Matches($txt, '\{')).Count
$closeB = ([regex]::Matches($txt, '\}')).Count
Write-Output "TERNARY=$tern RGB_HELPERS=$rgbh PATHQUAD=$pquad BRACES=$openB/$closeB"
```

Pass criteria:
- `TERNARY=0`
- `RGB_HELPERS=0`
- `PATHQUAD=0`
- `BRACES` counts match (`N/N`)
- No `fn ` declarations nested inside `if (...) { ... }` blocks
- All synced destinations share the exact same SHA-256 hash (`Get-FileHash`)

---

## 6. Minimal Layered `.wdcscene` Template

```text
// @name Example Layered Scenery
// @author your-name
// @slot shore3

let night = isNight;
let mist = isSnow;
let shoreBase = wy;
let dy = shoreBase - 26 * s;

// Two-weight ink hierarchy
let ink = rgba(42, 26, 18, 222);
let archInk = rgba(54, 34, 22, 178);
let mntInk = rgba(76, 52, 64, 145);
if (night) {
    ink = rgba(18, 16, 28, 228);
    archInk = rgba(24, 22, 38, 185);
    mntInk = rgba(28, 26, 48, 155);
}

// Shared storm haze RGB palette
let hzR = 216; let hzG = 172; let hzB = 112;
if (night) { hzR = 74; hzG = 64; hzB = 78; }

// Top-level helpers (never inside `if`)
fn drawHill(pkXF, wL, wR, h, col) {
    let px = ox + W * pkXF; let py = dy - 3 * s; let topY = py - h * s;
    pathBegin();
    pathMove(px - wL * s, py);
    pathBezier(px - wL * 0.5 * s, py - h * 0.6 * s, px - wL * 0.2 * s, topY, px, topY);
    pathBezier(px + wR * 0.2 * s, topY, px + wR * 0.5 * s, py - h * 0.55 * s, px + wR * s, py);
    pathClose();
    pathFill(col);
}

// 1. Distant mountains
// ...draw mountain silhouette...
if (isStorm) {
    // Re-trace mountain silhouette with heavy haze (alpha 224-238)
}

// 2. Back landforms
drawHill(0.25, 40, 40, 26, rgb(212, 142, 72));
if (isStorm) {
    // Re-trace hill silhouettes with medium-heavy haze (alpha 172-200)
}

// 3. Midground architecture
// ...draw buildings/walls...
if (isStorm) {
    // Veil exact building silhouettes with medium haze (alpha 105-125)
}

// 4. Midground actors (walkers, caravan, campfire)
// ...draw actors...
if (isStorm) {
    // Vertical gradient veil from alpha 0 (top) to alpha 68 (ground)
}

// 5. Foreground bank & hero props (drawn crisp ON TOP of all veils)
// ...draw sand/grass/water/trees/rocks...

// 6. Foreground-crossing wind streaks & particles
if (isStorm) {
    for si = 0, 15 {
        let sx = ox + mod(time * (88 + (si % 4) * 28) + si * 29, W + 60 * s) - 30 * s;
        let sy = dy - (4 + (si % 6) * 7) * s;
        drawLine(rgba(hzR, hzG, hzB, 145), 1.2 * s, sx, sy, sx + 24 * s, sy + 1.5 * s);
    }
}

// 7. Wave 1 reflections
// addReflection(0.5, 14 * s, 7 * s, 14, 4, rgba(...), rgba(...));
```
