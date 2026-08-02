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

Recommended first-test settings:

- Map format: Minecraft 26.1 or later.
- Invert: off.
- Create as master dimension: off.
- Scale: 300%.
- Offset: 0, 0.
- Build limits: -64 to 320.
- Low mapping: image 0 -> Minecraft 55.
- Water level: 45.
- High mapping: image 65,535 -> Minecraft 190.

Theme:

- -64: Sand.
- 90: Coarse Dirt.
- 135: Sandstone.
- 170: Stone Mix.

Layers:

- Delete Frost.
- Leave automatic layers empty for the first test.

## WorldPainter Project

Current first test project:

`world/Park - Jerusalem Terrain Test 01.world`

Commit WorldPainter `.world` source files when they represent useful milestones. Do not commit exported Minecraft save folders until the project has a storage/release plan.

