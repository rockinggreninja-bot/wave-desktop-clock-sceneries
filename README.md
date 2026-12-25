# Wave Desktop Clock — Sceneries

Community & custom animated sceneries (`.wdcscene`) for the **Wave Desktop Clock** Windhawk mod.

## How to Install a Scenery

1. Download any `.wdcscene` file from the [`sceneries/`](./sceneries) folder.
2. Put it in your sceneries folder:
   ```text
   Documents\WaveDesktopClock\Sceneries\
   ```
   *(Or right-click the clock → **Shoreline Sceneries → Custom Sceneries → Import Scenery File (.wdcscene)...** or **Open Theme Gallery...** → **Import File...**)*
3. Click **Refresh Sceneries** (or **Refresh** in the Theme Gallery) and select your new scenery!

---

## Included Sceneries

| Scenery | Slot | File | Description |
| :--- | :--- | :--- | :--- |
| **Sakura Shrine** | Panorama (`shore3`) | [`SakuraShrine.wdcscene`](./sceneries/SakuraShrine.wdcscene) | Crimson Torii gate, cherry blossom trees, glowing stone lanterns, drifting sakura petals, day/night & Wave 1 reflections |
| **Autumn Windmill** | Panorama (`shore3`) | [`AutumnWindmill.wdcscene`](./sceneries/AutumnWindmill.wdcscene) | Rotating wooden windmill sails, cozy cottage with glowing night windows, drifting autumn leaves & reflections |
| **Beach Festival & Night Party** | Panorama (`shore3`) | [`BeachParty.wdcscene`](./sceneries/BeachParty.wdcscene) | Thatched beach bar, festoon string lights, roaring bonfire, dancing crowd & bouncing beach ball |
| **Rocky Tide-Pool Cove** | Foreground (`shore1`) | [`TidePoolCove.wdcscene`](./sceneries/TidePoolCove.wdcscene) | Stone sea stack arch, swaying kelp, bioluminescent boulders, scuttling crab & harbor seal |
| **Volcanic Island & Waterfall** | Background (`shore2`) | [`Volcano.wdcscene`](./sceneries/Volcano.wdcscene) | Jagged volcanic cone, crater lava glow, rising smoke puffs & cascading tropical waterfall |
| **Arctic Iceberg & Penguins** | Background (`shore2`) | [`Arctic.wdcscene`](./sceneries/Arctic.wdcscene) | Crystalline icebergs, drifting ice floe & waddling/belly-sliding penguin |
| **Ancient Ruins & Temple** | Background (`shore2`) | [`Ruins.wdcscene`](./sceneries/Ruins.wdcscene) | Weathered temple colonnade, broken pediment, swaying vines & mystical glowing runes |
| **Dinosaur Land** | Background (`shore2`) | [`DinoLand.wdcscene`](./sceneries/DinoLand.wdcscene) | Smoking volcano, grazing brontosaurus, baby dino egg & gliding pterodactyl |

---

## Create Your Own Scenery

Sceneries are lightweight animated vector scripts (`.wdcscene`). See [`GUIDE.md`](./GUIDE.md) for the full scripting API (`fillRect`, `fillEllipse`, `fillPoly`, `drawArc`, `blend`, `state.*`, day/night, weather, hover/click reactions, and Wave 1 reflections).

Pull requests adding new `.wdcscene` files to `sceneries/` are welcome!
