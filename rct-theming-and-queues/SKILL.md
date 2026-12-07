---
name: rct-theming-and-queues
description: >-
  Properly size ride queues, lay clean path networks, place footpath furniture and
  Do Not Enter banners, style ride colors and station buildings, and cohesively theme
  rides and park zones using OpenRCT2 scenery groups. Activate when connecting rides,
  sizing queues, decorating rides or plazas, or customizing ride appearance.
---

# OpenRCT2 Theming, Ride Styling & Queue Craft

Great parks look intentional: cohesive themed zones, varied vibrant ride colors, properly sized queues (never 0-tile jams or 20-tile frustration traps), and clean path furniture.

## 1. Queue Length Guidelines
Always match queue length to ride capacity and popularity:
- **Roller Coasters & Major Water Rides:** `queue_length: 5..8` tiles (with Queue TVs automatically added on `>= 4` tile queues!).
- **Thrill & Gentle Flat Rides (Carousel, Ferris Wheel, Twist, Swinging Ship, Mini Golf):** `queue_length: 2..4` tiles.
- **Transport Ride Stations:** `target_length: 3..5` tiles per station.
- **Shops, Food/Drink Stalls, Toilets, Info Kiosk, ATM, First Aid:** **0 queue** — ALWAYS place stalls directly facing a regular footpath (`build_stall` auto-faces the adjacent path!).
- **Ride Exits:** ALWAYS use the **shortest regular footpath** back to the main walkway (never use queue tiles for exits!). If an exit path is 3+ tiles long, place a **Do Not Enter** banner at its junction with the main walkway (`place_banner(tile_x, tile_y, direction=..., no_entry=true)`) so guests never wander up the exit and get lost!

**Tool workflow:**
- `build_flat_ride` and `build_coaster` automatically validate adjacent perimeter booth slots, enforce exact inward directions, and auto-connect exits + sized queues (`auto_connect_paths: true`).
- Leave 2–4 tiles of space between a new ride and the main walkway when you want room for a crisp 3–6 tile queue!
- Use `build_queue_line(ride_id, target_length=...)` anytime an existing ride needs a clean, non-branching queue connected to the nearest walkway.

## 2. Cohesive Zone Theming (Not Random Clutter!)
1. Call `list_scenery_groups()` at the start of a park to see which official OpenRCT2 theme packs are loaded (e.g., `Trees`, `Shrubs and Ornaments`, `Gardens`, `Pirate Theming`, `Medieval Theming`, `Egyptian Theming`, `Sci-Fi Theming`, `Mine Theming`, `Spooky Theming`, `Wonderland Theming`).
2. Assign each park zone a **consistent theme pack**, matching terrain texture (`list_available_surfaces` + `paint_surface`), matching **footpath & queue textures** (`list_available_paths()` -> `surface_object`, `queue_surface_object` with `is_queue: true`, `railings_object`), and station entrance style (`list_available_paths().entrance_styles` + `set_ride_appearance(entrance_style=...)`):
   - **Garden / Main Street Plaza:** `style="garden"` or `"plaza"`, Tarmac/Crazy Paving + Wood/Concrete railings, Classical/Canvas/Abstract station style, flowers + fountains + alternating benches/bins/lamps.
   - **Woodland / Timber Zone:** `style="forest"`, Dirt/Ash path + Bamboo/Wood railings, Wooden station style, classic wood colors on Wooden/Mine Train coasters, varied pine/oak/birch backdrop trees.
   - **Themed Zone (Pirate / Medieval / Egyptian / Sci-Fi / Jungle / Mine):** `style="themed"`, pass `scenery_group="<theme name>"` to `decorate_ride`, match themed paths/queues/railings (e.g. Medieval/Circuitboard/Space/Dirt) and station style (Jungle/Mine/Space/Pagoda), and add 1–2 iconic large scenery pieces (`list_available_scenery(object_type="large_scenery", scenery_group=...)` + `place_large_scenery`) or themed perimeter fences/walls (`place_wall`).
3. **Micro-curate biome-consistent objects (see `rct-themed-lands`):** Even inside the same `scenery_group`, NEVER mix clashing biomes (e.g., desert cacti inside a pine forest or tropical palms in snow!). Stick to 4–6 complementary items per themed area and match themed footpaths + real `is_queue: true` queue surfaces!
4. Call `decorate_ride(ride_id=..., style=..., scenery_group=..., density="medium")` right after building every new ride or coaster! It automatically respects a cash-aware budget (12% of cash, protecting a `$300` reserve), filters out biome-clashing flora, and layers:
   - Alternating **lamps, litter bins, and benches** on adjacent regular footpaths (and **Queue TVs** on queues),
   - **Flowers and low shrubs** framing the foreground near paths/queues,
   - A **focal fountain/statue/themed centerpiece** near the entrance,
   - **Varied trees and themed props** around the outer backdrop without blocking paths or track clearance.
5. **Zero leftover clutter:** Never leave orphan queues, stranded paths, or double-wide (2×2) path blobs around a ride — verify with `audit_park_hygiene()` and clean with `cleanup_stranded_paths()`.

## 3. Ride Visual Variety (`set_ride_appearance`)
Never leave all rides the same default color! Call `set_ride_appearance` (or pass color params to `build_coaster` / `build_flat_ride`) to give each ride a signature look:
- Classic vibrant OpenRCT2 color indices (`0..31`): `0` Black, `1` Grey, `2` White, `4` Dark Purple, `6` Bright Blue, `7` Light Blue, `9` Teal, `12` Bright Green, `14` Lime, `18` Bright Yellow, `19` Light Orange, `21` Bright Orange, `23` Light Brown, `24` Saturated Brown, `26` Bright Red, `27` Salmon Pink, `29` Bright Pink.
- Match `entrance_style` from `list_available_paths().entrance_styles` to the zone's theme!
- Give every ride a memorable themed name (`set_ride_name`) and consider naming the park (`set_park_name`).
