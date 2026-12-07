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

## 1. Queue Length by Ride Capacity & Throughput (Minimum 2–5+ Tiles!)
**Every non-stall ride should have a real queue of at least `2–5` tiles** (never a 0-tile or cramped 1-tile doorway jam! Leave **2–4 tiles of setback** between a new ride and the main walkway so a proper queue fits cleanly!). Each queue tile holds **~4 guests**, and guests complain (`"I've been queuing for ages"`) once wait time exceeds **~6 minutes**. Check `get_ride_details(ride_id).recommended_queue_length` and `stations[0].queue_time`:
- **Low-Throughput Rides (`2–3` tiles):** Spiral Slide, Mini Golf, Space Rings, Boat Hire, Hedge Maze, Launched Freefall, Haunted House, Crooked House.
- **Medium-Throughput Flat Rides (`3–5` tiles):**
  - 8–16 seats (Merry-Go-Round, Ferris Wheel, Twist): `3–4` tiles.
  - 20–32 seats (Swinging Ship, Top Spin, 3D Cinema, Motion Simulator, Enterprise): `4–5` tiles.
- **Single-Train Coasters or Long-Circuit Rides (`3–5` tiles):** Keeps boarding steady without 10+ minute waits!
- **Continuous-Loading / Multi-Vehicle Rides (`4–6` tiles):** Log Flume (8+ boats), River Rapids, Car Ride, Ghost Train, Go-Karts (12+ karts), Multi-Station Transport Rides (`3–5` tiles/station).
- **High-Throughput Multi-Train Coasters (`6–10` tiles, with Queue TVs!):**
  - 2 trains × 20–24 seats: `6–8` tiles.
  - 3 trains × 24–28 seats: `8–10` tiles.
- **Shops, Food/Drink Stalls, Toilets, Info Kiosk, ATM, First Aid:** **0 queue** — ALWAYS place stalls directly facing a regular footpath (`build_stall` auto-faces the adjacent path!).
- **Ride Exits (NEVER Strand Riders!):** ALWAYS use the **shortest regular footpath** back to the main walkway (never queue tiles!). Do **NOT** put `Do Not Enter` banners on short 1–2 tile exits; on long exits (`>= 3` tiles), ensure any `no_entry=true` banner ONLY blocks main-path guests from walking INTO the exit spur and NEVER blocks exiting riders walking OUT (verify `trapping_banners` is empty in `audit_park_hygiene()`!).

**Tool workflow:**
- Leaving `queue_length` omitted on `build_flat_ride`, `build_coaster`, `place_prebuilt_track_design`, and `build_queue_line` automatically computes the throughput-optimal queue length from actual seat capacity, train count, and ride duration (and adds Queue TVs automatically when `>= 4` tiles)!
- If `get_ride_details(ride_id).stations[0].queue_time > 6` minutes, either **increase throughput** (add trains/vehicles, raise lift speed, tune `departure=153`) OR **shorten the queue**!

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
