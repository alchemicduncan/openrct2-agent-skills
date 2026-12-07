---
name: rct-landscaping-and-water
description: >-
  Shape terrain and water like an expert OpenRCT2 player using flatten_land, raise_land,
  lower_land, smooth_land, paint_surface, list_available_surfaces, raise_water, and
  lower_water. Covers leveling coaster pads, sculpting scenic lakes and rivers for water
  rides and Boat Hire, painting themed zone surfaces and cliff edges, and respecting
  landscaping budgets. Activate before modifying terrain or water.
---

# OpenRCT2 Landscaping & Water Craft

All landscaping tools (`flatten_land`, `raise_land`, `lower_land`, `smooth_land`, `paint_surface`, `raise_water`, `lower_water`) are normal player actions that respect park ownership, cash, and scenario rules (`forbidLandscapeChanges`).

## 1. Work With Existing Land & Carve Path/Ride Corridors Within Budget
- **Leverage natural terrain FIRST (`rct-themed-lands`):** Don't bulldoze scenic hills or lakes flat unless needed — build hillside coasters, lakeside water rides, and terraced plazas that fit the existing landscape!
- **Shape land when needed to link footpaths:** When uneven slopes, 1-tile bumps, or steep cliffs block a clean footpath/ramp connection, use `flatten_land`, `raise_land`, `lower_land`, or `smooth_land` along a narrow 1–2 tile corridor first, THEN call `connect_footpath` so the 3D router builds crisp ramps seamlessly!
- **Leveling build pads on hilly maps:**
  - Inspect the target patch first with `get_map_region` to check `surface_z`, `slope`, `owned`, and existing rides/paths.
  - Clear trees blocking terrain changes first with `clear_scenery` if needed.
  - Call `flatten_land(x1, y1, x2, y2)` (up to 12×12; defaults to median elevation to minimize cash cost!) or pass an explicit `target_z` (multiple of `16`, e.g., `112` or `128`).
  - Soften harsh stepped cliff edges around a flattened pad with `smooth_land(x1, y1, x2, y2)` so it blends naturally into surrounding hills.
- **Budget discipline:** Keep landscaping under **10–15% of liquid cash** and preserve a `$500+` operating reserve (`rct-finances-and-scenarios`). Avoid flattening huge 12×12 mountains when a 5×5 pad or an elevated coaster (`z = surface_z + 16/+32`) costs far less!

## 2. Sculpting Scenic Lakes, Ponds, & Rivers
Water dramatically boosts scenery aesthetics and unlocks **Boat Hire**, **Log Flume**, and **Splash Boats** flyovers!
1. Pick a clear owned rectangle (e.g., `6×6` to `10×10`) with a 2-tile clear border around existing paths and rides.
2. Lower the interior basin 1–2 steps (`lower_land(x1+1, y1+1, x2-1, y2-1)` — repeat once for a deeper lake).
3. Fill the basin using `raise_water(x1+1, y1+1, x2-1, y2-1)` (water fills all connected lower tiles cleanly!).
4. Inspect `list_available_surfaces()` and paint the shoreline & basin with `paint_surface`:
   - Sand or dirt surface along the lake bank,
   - Rock or wood cliff `edge_style` around steep embankments.
5. Frame the shoreline with trees, bushes, flowers, and a lakeside walkway (`decorate_ride(x1, y1, x2, y2, style="garden")`).

## 3. Cohesive Zone Surface Painting & Non-Abrupt Transitions
Use `list_available_surfaces()` + `paint_surface(x1, y1, x2, y2, surface_style=..., edge_style=...)` to reshape and visually distinguish themed zones — **always handle the boundary intentionally**:
- **Main Street / Plaza:** Checkerboard, grid, cobblestone, or manicured grass.
- **Desert / Western / Egyptian Zone:** Sand / red sand / brown sand + red rock or sandstone cliff edges.
- **Alpine / Mountain / Mine Zone:** Rock / dirt / snow + grey rock edges.
- **Woodland / Forest Zone:** Grass / dark grass + wood/rock edges.
- **NO Abrupt Unframed Patches (e.g. a raw green rectangle slapped onto desert sand!):**
  - **For natural/organic transitions:** Blend across 1–2 intermediate tiles (`Sand` → `Sand Brown`/`Dirt` → `Grass` around an oasis; `Grass` → `Dirt` → `Rock` around a mountain), break up straight rectangular edges into organic outlines, use `smooth_land` to soften elevation steps, and place rocks/shrubs/trees along the seam.
  - **For crisp intentional transitions (plazas, gardens, terraces, castle/sci-fi pads):** Connect and frame the exact edge with matching **walls, hedges, fences, retaining cliffs (`edge_style`), or themed entrance archways** (`place_wall`, `place_banner`, `place_large_scenery`) so guests walk through a clear threshold between areas!

## 4. Terrain-Hugging Coasters & Hillsides
- Building a coaster station at the top of a natural hill lets the lift hill stay short while the first drop plunges down the hillside — huge Excitement boost for lower cost!
- When raising a small hill for scenery or a viewpoint, use `raise_land` in concentric shrinking rectangles (e.g., `6×6`, then inner `4×4`, then inner `2×2`) followed by `smooth_land` for natural slopes instead of blocky cubes.
