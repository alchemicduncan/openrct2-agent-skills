---
name: rct-architecture-and-buildings
description: >-
  Construct custom themed architecture and structures in OpenRCT2 using walls, fences,
  large scenery, small scenery roofs/props, and banners: coaster station covers, themed
  food-court pavilions, entrance gateways, and queue enclosures. Activate when building
  custom architectural facades or elevating a themed park zone.
---

# OpenRCT2 Custom Architecture & Buildings

Real showcase theme parks don't just place bare rides and trees — they have **custom coaster station houses, food-court pavilions, themed zone entrance gateways, landmark buildings (temples/castles/lodges/towers), and walled courtyards**.

## 1. Fast 1-Call Architectural & Plaza Builders (PREFERRED!)
Instead of spending 30+ individual `place_wall` / `place_small_scenery` calls per structure, use the five high-level architectural tools (they auto-select biome/theme-matched walls, roofs, animated track doors, and flora, keep all track portals and footpath doorways cleanly open, avoid double-wide 2×2 paths, and respect cash reserves!):

1. **`build_station_building(ride_id=..., enclose_booths=true, portal_headers=true, scenery_group=..., height_tiers=2)`** — *Rides STARTING INSIDE a full building!*
   - Wraps a coaster, water ride, dark ride, or transport ride station **AND its entrance/exit booths + lobby** inside a full rectangular multi-tier architectural station depot with a uniform flush roof!
   - Automatically leaves open track entry/exit portals and guest booth doorways at ground level with **solid header wall courses above every portal** (plus animated swinging doors on dark rides like Ghost Train / Car Ride!).
   - Omit `station` to automatically house **ALL stations (`0..3`)** of a multi-station Miniature Railway, Monorail, or Chairlift in one call.
2. **`build_ride_building(ride_id=..., mode="auto"|"track_passthrough"|"station_hall"|"flat_ride", ...)`** — *Buildings Rides GO THROUGH or OPERATE INSIDE!*
   - **`mode="track_passthrough"`** (default for tracked rides): Builds a multi-tier enclosed **show building, mine shed, castle gatehouse, desert temple, or train tunnel** directly around a track section! Auto-selects the best non-overlapping mid-course section (or uses explicit `x1,y1,x2,y2`), automatically detects every track entry & exit portal, builds foundation walls *below* elevated tracks, leaves open tunnel mouths (or installs animated swinging doors on Ghost Trains/Car Rides), places solid header walls *above* portals, and caps the entire structure with a flush roof! Calling it twice on a long coaster/railway automatically creates a **second** distinct show building on another section of track!
   - **`mode="station_hall"`**: Encloses the ride's station + entrance/exit booths + first 2–3 launch/departure track tiles inside ONE grand continuous hall so trains start indoors and burst out through a framed portal.
   - **`mode="flat_ride"`** (default for flat rides): Wraps an entire flat ride (Carousel, Dodgems, Twister, Gravitron, Motion Simulator, etc.) + its entrance/exit booths inside an indoor ride hall with open guest doorways, header walls above them, and a full roof above ride clearance!
3. **`build_food_court(tile_x?, tile_y?, scenery_group?, add_roofs=true)`**
   - Constructs a complete themed **5×5 Food Court** in ONE call: hollow 3×3 single-tile walkway ring auto-connected to the main park network, centerpiece fountain/statue, up to 3–4 complementary researched stalls (Food, Drink, Restroom, Info/Souvenir) facing inward with pavilion walls & roof awnings, alternating benches/bins/lamps, and biome-matched corner trees & fencing! Omit `tile_x`/`tile_y` to auto-find the best flat spot near paths.
4. **`build_garden_plaza(tile_x?, tile_y?, size=5|7, scenery_group?)`**
   - Constructs a complete **Formal Garden or Oasis Plaza** (`5×5` or `7×7`) in ONE call: single-tile hollow loop walkway auto-connected to the main park network, framed hedge/fence/wall perimeter with clean open path doorway (zero abrupt unframed terrain patches!), centerpiece fountain/statue, symmetrical flower beds & biome-matched corner trees, plus benches, bins, and lamps for tired guests & Most Beautiful Park awards!
5. **`build_themed_structure(kind=..., ...)`**
   - **`kind="landmark_building"` (`x1, y1, x2, y2`, `height_tiers=2..3`)**: Constructs a standalone themed centerpiece building (e.g. desert sandstone temple/watchtower, medieval stone keep, timber lodge, or plaza pavilion) on clear owned tiles (`2×2` to `5×5`), leaving a clean front doorway facing the nearest footpath + full roof + focal accent!
   - **`kind="pavilion"` (`x1, y1, x2, y2`)**: Builds a walled + roofed food-court pavilion over a cluster of stalls or a plaza, automatically keeping footpath edges and stall counter faces open!
   - **`kind="gateway"` (`tile_x, tile_y`, `text="OASIS PLAZA"`)**: Places a named overhead zone entrance banner spanning a footpath flanked by twin 2-tier walled & roofed gatehouse pillars!
   - **`kind="courtyard_enclosure"` (`x1, y1, x2, y2`)**: Frames a plaza, garden courtyard, or intentional biome/terrain transition border with matching perimeter walls/hedges/fences, automatically leaving open doorways everywhere footpaths cross!

## 2. Fine-Grained Discovering & Custom Detailing
When adding custom towers, facades, or large scenery pieces manually:
1. Call `list_scenery_groups()` to pick a cohesive architectural pack (e.g., Medieval, Classical/Roman, Egyptian, Pirate, Mine, Jungle, Sci-Fi, Abstract, Wonderland).
2. Query matching building pieces:
   - Walls & fences: `list_available_scenery(object_type="wall", scenery_group=...)`
   - Iconic structures / arches / towers: `list_available_scenery(object_type="large_scenery", scenery_group=...)`
   - Roofs, pillars, lamps, crates, signs: `list_available_scenery(object_type="small_scenery", scenery_group=...)`
   - Overhead footpath signs: `list_available_scenery(object_type="banner")`

## 3. Wall Edge Geometry (`place_wall`)
Each tile `(tile_x, tile_y)` has 4 perimeter edges (`edge: 0..3`):
- `edge = 0` — NE edge (`-X` side)
- `edge = 1` — SE edge (`+Y` side)
- `edge = 2` — SW edge (`+X` side)
- `edge = 3` — NW edge (`-Y` side)
- Always dry-run test tricky wall heights with `query_only: true` if building around elevated stations!
- Match `primary_colour` and `secondary_colour` across all walls and roofs of the same building so the structure looks unified.

## 3. High-Impact Architectural Patterns

### A. Coaster Station Building / Enclosure
- First match the ride's built-in station theme via `set_ride_appearance(ride_id, entrance_style=...)` (e.g., Wooden, Mine, Jungle, Classical, Space).
- Frame the back and sides of the station tiles with themed `place_wall` pieces at the station's `z` (and stack a second wall tier at `z + 16` or `z + 32` for tall facades!).
- Never place solid walls across the entrance/exit booth doorway edge (`path_tile`) or across the track entry/exit ends unless using an open doorway/arch wall piece!

### B. Queue, Ride Perimeter & Terrain-Transition Fencing / Walls
- Place low wooden fences, iron railings, stone walls, or hedges (`place_wall`) along the outer boundary of a flat ride, garden courtyard, or themed plaza.
- **Connect abrupt landscape/biome transitions with architecture:** Whenever you repaint ground surfaces sharply (e.g., a manicured grass garden or checkerboard plaza inside a desert, a castle courtyard, or a raised terrace), enclose the crisp perimeter with matching walls/hedges/fences and leave clean doorway openings where footpaths cross (framed with pillars or a themed archway/banner) so the two zones connect naturally instead of looking like an unframed painted square.

### C. Themed Zone Entrance Archway
- At the walkway entering each major park zone (e.g., "Pirate Cove", "Timber Ridge", "Cosmic Plaza"):
  1. Place an overhead footpath banner (`place_banner(tile_x, tile_y, direction=..., text="PIRATE COVE")`) spanning the entrance path.
  2. Flank both sides of the path with matching pillars, torches/lamps, or large scenery arches (`place_large_scenery` / `place_small_scenery`) + flowers.

### D. Stall Facades & Food-Court Pavilions
- Group 2–3 complementary stalls (e.g., Burger Bar + Drink Stall + Restrooms) facing a shared **single-tile ringed courtyard** (never a 2×2 double-wide path blob!), frame the backs of the stalls with matching walls and trees, and place a centerpiece fountain + benches + litter bins in the courtyard so it reads as a deliberate food court rather than lonely boxes.

## 4. Zero-Floating Architecture, Budgeting & Clean Finishes
- **NOTHING EVER FLOATS IN MIDAIR (MANDATORY):**
  - Every building wall MUST start grounded on terrain/water level (even for elevated coaster/monorail stations — stack continuous foundation walls from ground up to the roofline!).
  - Every roof tile MUST rest directly flush on top of real supporting perimeter walls/columns at the exact wall top `z` (NEVER place a roof sheet without supporting walls underneath, and NEVER leave an air gap between walls and roofs!).
  - Every rooftop prop/finial MUST sit directly on the roof's `clearanceZ` (never elevated into midair), and portal/doorway header walls MUST attach to solid vertical walls on the building facade.
  - Prefer the 5 built-in builders (`build_station_building`, `build_ride_building`, `build_food_court`, `build_garden_plaza`, `build_themed_structure`) because they automatically enforce ground-to-roof wall continuity and flush roof attachment!
- Build custom architecture **after** core cash-generating rides are open and profitable; keep decorative wall/roof spending within **10–15% of liquid cash** (preserving a `$500+` reserve).
- If a manually placed wall, roof, prop, or archway misaligns, floats, or gets replaced, immediately remove unused pieces (`remove_wall`, `remove_small_scenery`, `remove_large_scenery`, `remove_banner`) — never leave floating roofs, disconnected walls, or half-built facades behind!
