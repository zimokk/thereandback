# Kenney — Background Elements Remastered (subset)

Source: <https://kenney.nl/assets/background-elements-remastered>
(the page `background-elements-redux` redirects there), downloaded
2026-12-30. Licence: **CC0 1.0** — see `License.txt`, copied from the pack
unchanged. Credit is not required; we give it here anyway.

Only the `PNG/Retina` silhouettes that fit the game's setting are kept
(vegetation, a dead tree, two small towers). The pack's houses, pyramids,
cacti, fences and clouds are deliberately left out.

These files are inputs to `tools/generate_scene_art.py` (its `KenneyProp`
library), not app assets: the generator keeps only each file's alpha, as a
hard silhouette filled with the biome layer's own flat colour (CLAUDE.md
§9), and bakes it into `assets/journeys/*/segments/*_{mid,front}.webp`.
Nothing here is bundled into the app.
