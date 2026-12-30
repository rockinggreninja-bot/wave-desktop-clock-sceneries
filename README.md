# Wave Desktop Clock

An animated layered-wave desktop clock widget for **Windows** powered by **Windhawk**, complete with a custom Fluent **Settings Island**, dynamic day/night & weather atmosphere, interactive shoreline sceneries (`.wdcscene`), and importable custom clock faces (`.wdcface`).

<p align="center">
  <img src="./previews/forest_beach_showcase.gif" alt="Coastal Pine Forest + Animated Beach & People Showcase" width="320" />
  &nbsp;&nbsp;
  <img src="./previews/sakura_shrine_showcase.gif" alt="Sakura Shrine Showcase" width="320" />
</p>

---

## Windhawk Mod (`wave-desktop-clock.wh.cpp`)

- **Mod source:** [`wave-desktop-clock.wh.cpp`](./wave-desktop-clock.wh.cpp) (`v3.7.4`)
- **Windhawk submission:** [ramensoftware/windhawk-mods PR #8540](https://github.com/ramensoftware/windhawk-mods/pull/8540)
- **Highlights:**
  - 6 layered animated waves with themeable palettes, opacity controls, and optional **Audio-Reactive** motion
  - 8 built-in clock faces (resizable `50%–180%`) + importable `.wdcface` clock faces with a visual **Clock Faces Gallery**
  - Dynamic sky & weather modes (**Clear**, **Rain**, **Snow / Haze**, **Storm**, **Sunny**, **Random**) plus dedicated **Always Sunset (Golden Hour)**
  - Interactive animated props (sailboat, surfer, whale, birds, clouds, hot air balloon, lighthouse, and more)
  - Modular `.wdcscene` sceneries across foreground (`shore1`), background (`shore2`), and panorama (`shore3`) slots with a visual **Sceneries & Gallery** mode preview
  - Custom Fluent **Settings Island** with live preview, quick presets, and custom preset storage

### How to Install the Mod

1. Install **[Windhawk](https://windhawk.net/)**.
2. Create a new mod in Windhawk (**Mods → Create a new mod**), replace its code with [`wave-desktop-clock.wh.cpp`](./wave-desktop-clock.wh.cpp), and click **Compile Mod**.
3. Open **Settings Island** (right-click the clock → **Settings**) to customize faces, waves, weather, props, and sceneries.

---

## Sceneries Pack (9 `.wdcscene` Files)

- **[Download `all-sceneries.zip` (Latest Pack)](https://github.com/rockinggreninja-bot/wave-desktop-clock-sceneries/releases/latest/download/all-sceneries.zip)** — includes every `.wdcscene` file in a single zip.

### How to Install Sceneries

1. Download **`all-sceneries.zip`** above (and extract it) **or** click **Download** next to any individual scenery below.
2. Place the `.wdcscene` files in:
   ```text
   %ProgramData%\Windhawk\Engine\ModsWritable\mod-storage\local@wave-desktop-clock\Sceneries\
   ```
   *(Or click **Import** in Settings Island → **Sceneries & Gallery**.)*
3. Click **Refresh** in **Sceneries & Gallery** and select your scenery!

| Scenery | Slot | Download | Description |
| :--- | :--- | :--- | :--- |
| **Harbor Village & Fishing Pier** | Foreground (`shore1`) | [Download](https://github.com/rockinggreninja-bot/wave-desktop-clock-sceneries/releases/latest/download/Harbor.wdcscene) · [View](./sceneries/Harbor.wdcscene) | Cottages, stone quay, wave-floating boats, fisherman 5-species catch loop, cat play-fetch-eat-sleep state machine, seagull & night watchman |
| **Cozy Waterfront Boardwalk** | Foreground (`shore1`) | [Download](https://github.com/rockinggreninja-bot/wave-desktop-clock-sceneries/releases/latest/download/Boardwalk.wdcscene) · [View](./sceneries/Boardwalk.wdcscene) | Elevated 2-lane timber boardwalk with viewer-side wrought-iron railing & glowing globe bollards, café umbrellas with sipping patrons & fairy lights, strolling couple, teal cruiser cyclist, signpost with swaying lifebuoy, guitar busker, bench reader, rain puddle ripples & 3D depth shading |
| **Modern City Skyline** | Background (`shore2`) | [Download](https://github.com/rockinggreninja-bot/wave-desktop-clock-sceneries/releases/latest/download/City.wdcscene) · [View](./sceneries/City.wdcscene) | Layered skyline with curved glass tower sun-glint, wind turbine, rooftop crane, steam wisps, animated night windows, pedestrians/cyclists (umbrellas in Rain/Storm), full Snow mode & interactive animations |
| **Twin-Tower Bridge** | Background (`shore2`) | [Download](https://github.com/rockinggreninja-bot/wave-desktop-clock-sceneries/releases/latest/download/Bridge.wdcscene) · [View](./sceneries/Bridge.wdcscene) | Reference-matched Gothic twin towers, London Eye, Big Ben, Shard, Gherkin, St. Paul's, Victorian townhouses, twinkling night skyline lights, uninterruptible `2.6×` traffic clearing, `76°` drawbridge & slow diagonal cruise ship riding live Wave 1 |
| **Autumn Windmill** | Background (`shore2`) | [Download](https://github.com/rockinggreninja-bot/wave-desktop-clock-sceneries/releases/latest/download/AutumnWindmill.wdcscene) · [View](./sceneries/AutumnWindmill.wdcscene) | Rotating wooden sails, horizon scarecrow with visiting crow, grain wagon, miller crate-delivery loop, pumpkin gatherer, cottage resident & sleeping dog, drifting leaves & reflections |
| **Desert Oasis & Caravan** | Panorama (`shore3`) | [Download](https://github.com/rockinggreninja-bot/wave-desktop-clock-sceneries/releases/latest/download/Desert.wdcscene) · [View](./sceneries/Desert.wdcscene) | Rounded desert dunes, Kasbah fortress, day caravan & tumbleweed, night campfire with sitting nomad & resting camels, gazelle & warm Haze mode |
| **Grand Mansion & Rose Garden** | Panorama (`shore3`) | [Download](https://github.com/rockinggreninja-bot/wave-desktop-clock-sceneries/releases/latest/download/Mansion.wdcscene) · [View](./sceneries/Mansion.wdcscene) | Classical mansion, cypress trees, rose gazebo, 3-tier fountain, Victorian couple (parasol in Rain/Storm), girl Swing ↔ Fountain state machine with pigeon/butterfly interactions, white swan & ambient butterflies |
| **Seaside Carnival, Circus & Coaster** | Panorama (`shore3`) | [Download](https://github.com/rockinggreninja-bot/wave-desktop-clock-sceneries/releases/latest/download/Carnival.wdcscene) · [View](./sceneries/Carnival.wdcscene) | Closed-loop twin-hill roller coaster, Ferris wheel, Big-Top, teal carousel, shooting gallery, juggling joker, unicyclist, night fire breather & 10s fireworks |
| **Sakura Shrine** | Panorama (`shore3`) | [Download](https://github.com/rockinggreninja-bot/wave-desktop-clock-sceneries/releases/latest/download/SakuraShrine.wdcscene) · [View](./sceneries/SakuraShrine.wdcscene) | Shinto Haiden shrine & Mount Fuji, crimson Torii gate, carved `tōrō` lanterns, sacred white Inari kitsune walking the wall at night, calico cat by day, uninterruptible directional sakura breeze, pond koi & Wave 1 reflections |
| **Beach Festival & Night Party** | Background (`shore2`) | [Download](https://github.com/rockinggreninja-bot/wave-desktop-clock-sceneries/releases/latest/download/BeachParty.wdcscene) · [View](./sceneries/BeachParty.wdcscene) | Thatched Tiki bar with patrons, wooden stage & guitarist, tall lifeguard watch tower, festoon lights, drink cart, cozy bonfire, night dancers, smooth click interactions & seamless `shore1` overlay |

*(Built-in default sceneries inside the mod are **Animated Beach & People** for `shore1` and **Animated Coastal Forest** for `shore2`.)*

---

## Custom Clock Faces (4 `.wdcface` Files)

Import via Settings Island → **Clock Faces Gallery** → **Import**, or copy into `%ProgramData%\Windhawk\Engine\ModsWritable\mod-storage\local@wave-desktop-clock\Faces\`:

- [`EclipseAstrolabe.wdcface`](./faces/EclipseAstrolabe.wdcface)
- [`NeonTunnel.wdcface`](./faces/NeonTunnel.wdcface)
- [`PrismShards.wdcface`](./faces/PrismShards.wdcface)
- [`WaveHarmonic.wdcface`](./faces/WaveHarmonic.wdcface)

---

## Mode Previews (Day · Sunset · Night · Rain · Storm · Snow)

### Harbor Village & Fishing Pier (`shore1`)
![Harbor Village & Fishing Pier — 6 Modes](./previews/Harbor.png)

**[⬇️ Download `Harbor.wdcscene`](https://github.com/rockinggreninja-bot/wave-desktop-clock-sceneries/releases/latest/download/Harbor.wdcscene)** · [View Script](./sceneries/Harbor.wdcscene)

### Modern City Skyline (`shore2`)
![Modern City Skyline — 6 Modes](./previews/City.png)

**[⬇️ Download `City.wdcscene`](https://github.com/rockinggreninja-bot/wave-desktop-clock-sceneries/releases/latest/download/City.wdcscene)** · [View Script](./sceneries/City.wdcscene)

### Twin-Tower Bridge (`shore2`)
![Twin-Tower Bridge — 6 Modes](./previews/Bridge.png)

**[⬇️ Download `Bridge.wdcscene`](https://github.com/rockinggreninja-bot/wave-desktop-clock-sceneries/releases/latest/download/Bridge.wdcscene)** · [View Script](./sceneries/Bridge.wdcscene)

### Autumn Windmill (`shore2`)
![Autumn Windmill — 6 Modes](./previews/AutumnWindmill.png)

**[⬇️ Download `AutumnWindmill.wdcscene`](https://github.com/rockinggreninja-bot/wave-desktop-clock-sceneries/releases/latest/download/AutumnWindmill.wdcscene)** · [View Script](./sceneries/AutumnWindmill.wdcscene)

### Desert Oasis & Caravan (`shore3`)
![Desert Oasis & Caravan — 6 Modes](./previews/Desert.png)

**[⬇️ Download `Desert.wdcscene`](https://github.com/rockinggreninja-bot/wave-desktop-clock-sceneries/releases/latest/download/Desert.wdcscene)** · [View Script](./sceneries/Desert.wdcscene)

### Grand Mansion & Rose Garden (`shore3`)
![Grand Mansion & Rose Garden — 6 Modes](./previews/Mansion.png)

**[⬇️ Download `Mansion.wdcscene`](https://github.com/rockinggreninja-bot/wave-desktop-clock-sceneries/releases/latest/download/Mansion.wdcscene)** · [View Script](./sceneries/Mansion.wdcscene)

### Seaside Carnival, Circus & Coaster (`shore3`)
![Seaside Carnival, Circus & Coaster — 6 Modes](./previews/Carnival.png)

**[⬇️ Download `Carnival.wdcscene`](https://github.com/rockinggreninja-bot/wave-desktop-clock-sceneries/releases/latest/download/Carnival.wdcscene)** · [View Script](./sceneries/Carnival.wdcscene)

### Sakura Shrine (`shore3`)
![Sakura Shrine — 6 Modes](./previews/SakuraShrine.png)

**[⬇️ Download `SakuraShrine.wdcscene`](https://github.com/rockinggreninja-bot/wave-desktop-clock-sceneries/releases/latest/download/SakuraShrine.wdcscene)** · [View Script](./sceneries/SakuraShrine.wdcscene)

### Beach Festival & Night Party (`shore2`)
![Beach Festival & Night Party — 6 Modes](./previews/BeachParty.png)

**[⬇️ Download `BeachParty.wdcscene`](https://github.com/rockinggreninja-bot/wave-desktop-clock-sceneries/releases/latest/download/BeachParty.wdcscene)** · [View Script](./sceneries/BeachParty.wdcscene)

### Cozy Waterfront Boardwalk (`shore1`)
![Cozy Waterfront Boardwalk — 6 Modes](./previews/Boardwalk.png)

**[⬇️ Download `Boardwalk.wdcscene`](https://github.com/rockinggreninja-bot/wave-desktop-clock-sceneries/releases/latest/download/Boardwalk.wdcscene)** · [View Script](./sceneries/Boardwalk.wdcscene)

---

## Create Your Own Scenery

Sceneries are lightweight animated vector scripts (`.wdcscene`). See [`GUIDE.md`](./GUIDE.md) for the full scripting API (transforms, paths, gradients, wave helpers, `state.*`, day/night, weather, hover/click reactions, and Wave 1 reflections).

Pull requests adding new `.wdcscene` or `.wdcface` files are welcome!
