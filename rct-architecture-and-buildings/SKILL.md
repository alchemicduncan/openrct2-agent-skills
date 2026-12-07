---
name: rct-architecture-and-buildings
description: >-
  Construct custom themed architecture and structures in OpenRCT2 using walls, fences,
  large scenery, small scenery roofs/props, and banners: coaster station covers, themed
  food-court pavilions, entrance gateways, and queue enclosures. Activate when building
  custom architectural facades or elevating a themed park zone.
---

# OpenRCT2 Custom Architecture & Buildings

Combining walls (`place_wall`), large scenery (`place_large_scenery`), small scenery roofs/pillars (`place_small_scenery`), banners (`place_banner`), and matching station entrance styles turns a functional park into a showcase theme park.

## 1. Discovering Architectural Pieces
1. Call `list_scenery_groups()` to pick a cohesive architectural pack (e.g., Medieval, Classical/Roman, Egyptian, Pirate, Mine, Jungle, Sci-Fi, Abstract, Wonderland).
2. Query matching building pieces:
   - Walls & fences: `list_available_scenery(object_type="wall", scenery_group=...)`
   - Iconic structures / arches / towers: `list_available_scenery(object_type="large_scenery", scenery_group=...)`
   - Roofs, pillars, lamps, crates, signs: `list_available_scenery(object_type="small_scenery", scenery_group=...)`
   - Overhead footpath signs: `list_available_scenery(object_type="banner")`

## 2. Wall Edge Geometry (`place_wall`)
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

## 4. Budgeting & Zero Half-Built Leftovers
- Build custom architecture **after** core cash-generating rides are open and profitable; keep decorative wall/roof spending within **10–15% of liquid cash** (preserving a `$500+` reserve).
- If a wall, roof, or archway misaligns or gets replaced, immediately remove unused pieces (`remove_wall`, `remove_small_scenery`, `remove_large_scenery`, `remove_banner`) — never leave floating walls or unfinished facades behind!
