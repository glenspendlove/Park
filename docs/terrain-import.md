# Terrain Import Notes

## Source

The first terrain test uses `n31_e035_1arc_v3.tif`, a 1-arc-second elevation tile downloaded from USGS EarthExplorer.

The processed MVP crop lives at:

`terrain/processed/jerusalem_mvp_heightmap_16bit.png`

The preview image lives at:

`terrain/processed/jerusalem_mvp_heightmap_preview_8bit.png`

## Crop

- Bounds: 35.15 to 35.34 longitude, 31.68 to 31.84 latitude.
- Size: 686 x 577 pixels.
- Local elevation range: 114m to 973m.

The crop is intended to include Jerusalem-area terrain and land eastward for an early wilderness transition.

## WorldPainter Import Settings

Use **File > Import new world > From height map**.

Test 01 settings:

- Map format: Minecraft 26.1 or later.
- Invert: off.
- Create as master dimension: off.
- Scale: 300%.
- Offset: 0, 0.
- Build limits: -64 to 320.
- Low mapping: image 0 -> Minecraft 55.
- Water level: 45.
- High mapping: image 65,535 -> Minecraft 190.

Test 02 settings, currently preferred:

- Map format: Minecraft 26.1 or later.
- Invert: off.
- Create as master dimension: off.
- Scale: 300%.
- Offset: 0, 0.
- Build limits: -64 to 320.
- Low mapping: image 0 -> Minecraft 70.
- Water level: 50.
- High mapping: image 65,535 -> Minecraft 150.
- Export world border: centre 0, 0; size 2500.
- Export game mode: Creative.
- Export difficulty: Peaceful.
- Allow cheats: on.
- Include chest of goodies: off.
- Generate structures: off.

Theme:

- -64: Sand.
- 90: Coarse Dirt.
- 125: Sandstone for Test 02; 135 for Test 01.
- 140: Stone Mix for Test 02; 170 for Test 01.

Layers:

- Delete Frost.
- Leave automatic layers empty for the first test.

## WorldPainter Project

Current first test project:

`world/Park - Jerusalem Terrain Test 01.world`

Current preferred terrain baseline:

`world/Park - Jerusalem Terrain Test 02.world`

Test 02 lowered the elevation range to 80 blocks and felt more playable than Test 01.

Commit WorldPainter `.world` source files when they represent useful milestones. Do not commit exported Minecraft save folders until the project has a storage/release plan.

## Build Anchor Notes

Record these after scouting the exported Minecraft map:

- Spawn/orientation coordinates:
- Jerusalem edge coordinates:
- Wilderness path direction:
- First camp coordinates:
- Valley of Lemuel candidate coordinates:
