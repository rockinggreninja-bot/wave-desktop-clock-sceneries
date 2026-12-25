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

## Included Sceneries (14)

| Scenery | Slot | File | Description |
| :--- | :--- | :--- | :--- |
| **Harbor Village & Fishing Pier** | Foreground (`shore1`) | [`Harbor.wdcscene`](./sceneries/Harbor.wdcscene) | Cottages, stone quay, wave-floating boats, fisherman 5-species catch loop, black/orange cat play-fetch-eat-sleep state machine, realistic seagull & night watchman |
| **Rocky Tide-Pool Cove** | Foreground (`shore1`) | [`TidePoolCove.wdcscene`](./sceneries/TidePoolCove.wdcscene) | Stone sea stack arch, swaying kelp, bioluminescent boulders, scuttling crab & harbor seal |
| **Modern City Skyline** | Background (`shore2`) | [`City.wdcscene`](./sceneries/City.wdcscene) | Layered skyline with domed glass tower, wind turbine, rooftop crane, glowing night windows, traffic & 5 Wave 1 reflections |
| **Twin-Tower Bridge** | Background (`shore2`) | [`Bridge.wdcscene`](./sceneries/Bridge.wdcscene) | Gothic twin towers, suspension cables, 3-stage drawbridge traffic clearing & tall-masted ship passage, cyclists, flags & night beacons |
| **Volcanic Island & Waterfall** | Background (`shore2`) | [`Volcano.wdcscene`](./sceneries/Volcano.wdcscene) | Jagged volcanic cone, crater lava glow, rising smoke puffs & cascading tropical waterfall |
| **Arctic Iceberg & Penguins** | Background (`shore2`) | [`Arctic.wdcscene`](./sceneries/Arctic.wdcscene) | Crystalline icebergs, drifting ice floe & waddling/belly-sliding penguin |
| **Ancient Ruins & Temple** | Background (`shore2`) | [`Ruins.wdcscene`](./sceneries/Ruins.wdcscene) | Weathered temple colonnade, broken pediment, swaying vines & mystical glowing runes |
| **Dinosaur Land** | Background (`shore2`) | [`DinoLand.wdcscene`](./sceneries/DinoLand.wdcscene) | Smoking volcano, grazing brontosaurus, baby dino egg & gliding pterodactyl |
| **Desert Oasis & Caravan** | Panorama (`shore3`) | [`Desert.wdcscene`](./sceneries/Desert.wdcscene) | Rounded desert dunes, Kasbah fortress, day caravan & tumbleweed, night campfire with sitting nomad & resting camels, gazelle & campfire-only night reflection |
| **Grand Mansion & Rose Garden** | Panorama (`shore3`) | [`Mansion.wdcscene`](./sceneries/Mansion.wdcscene) | Classical sandstone mansion, 7 cypress trees, rose gazebo, 3-tier fountain with animated jets & rainbow mist, drinking birds & squirrel, 5 night reflections |
| **Seaside Carnival, Circus & Coaster** | Panorama (`shore3`) | [`Carnival.wdcscene`](./sceneries/Carnival.wdcscene) | Yellow closed-loop twin-hill roller coaster, Ferris wheel, Big-Top, teal carousel, shooting gallery, juggling joker, unicyclist, night fire breather & 10s fireworks |
| **Sakura Shrine** | Panorama (`shore3`) | [`SakuraShrine.wdcscene`](./sceneries/SakuraShrine.wdcscene) | Crimson Torii gate, cherry blossom trees, glowing stone lanterns, drifting sakura petals, day/night & Wave 1 reflections |
| **Autumn Windmill** | Panorama (`shore3`) | [`AutumnWindmill.wdcscene`](./sceneries/AutumnWindmill.wdcscene) | Rotating wooden windmill sails, cozy cottage with glowing night windows, drifting autumn leaves & reflections |
| **Beach Festival & Night Party** | Panorama (`shore3`) | [`BeachParty.wdcscene`](./sceneries/BeachParty.wdcscene) | Thatched beach bar, festoon string lights, roaring bonfire, dancing crowd & bouncing beach ball |

*(Built-in default sceneries inside the mod are **Animated Beach & People** for `shore1` and **Animated Coastal Forest** for `shore2`.)*

---

## Create Your Own Scenery

Sceneries are lightweight animated vector scripts (`.wdcscene`). See [`GUIDE.md`](./GUIDE.md) for the full v2 scripting API (transforms, paths, gradients, wave helpers, `state.*`, day/night, weather, hover/click reactions, and Wave 1 reflections).

Pull requests adding new `.wdcscene` files to `sceneries/` are welcome!
