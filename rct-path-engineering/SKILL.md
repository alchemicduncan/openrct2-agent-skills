---
name: rct-path-engineering
description: >-
  Engineer clean, guest-friendly footpath networks in OpenRCT2: looping arterial walkways,
  avoiding wide-path peep confusion, building sloped paths and elevated bridges over rides
  or water, diagnosing and fixing lost guests, placing Do Not Enter exit banners, and
  spacing stalls and facilities evenly across zones. Activate when laying out park paths,
  building bridges, placing shops/facilities, or fixing lost/crowded guests.
---

# OpenRCT2 Path Engineering & Circulation

Guest navigation in RCT2 follows strict local pathfinding rules. Clean path geometry prevents lost guests, crowding, and park-rating collapse.

## 1. Golden Rules of RCT2 Path Geometry
- **NEVER build double-wide (2×2+) paths — ALWAYS bad in RCT2!** Double-wide solid path squares break peep pathfinding, trap guests in wandering loops, and wreck park rating. `audit_park_hygiene()` explicitly flags `double_wide_path_tiles`!
  - **How to build a grand plaza safely:** Make a **3×3 or 5×5 ring** of single-tile paths with a **flower bed, tree, or fountain island in the center** — it looks far nicer AND eliminates peep pathfinding loops!
- **NEVER leave dead ends on ANY normal footpath — dead ends are ALWAYS bad!** Every normal guest walkway MUST connect into a closed loop/circuit (the ONLY valid single-ended paths are ride entrance queues and short ride exits, with a `Do Not Enter` banner on any exit `>= 3` tiles long!). Guests who walk down normal dead ends turn around repeatedly, get lost, and tank Park Rating. Whenever you extend a path toward a new zone, **close the loop back** to another walkway via `connect_footpath` right away, and trim any leftover dead-end stubs with `cleanup_stranded_paths(remove_dead_end_stubs=true)`!
- **Consistent, themed path surfaces & queues per zone:** Call `list_available_paths()` to see `dominant_park_surface`, `dominant_park_railings`, normal walkways (`is_queue: false, editor_only: false`), real queue surfaces (`is_queue: true` — yellow/blue/red/green/medieval/etc.), and `railings`.
  - When extending an existing walkway or auto-connecting ride exits, omitting `surface_object`/`railings_object` automatically inherits the **adjacent zone's exact footpath surface & railings** (and picks a real `is_queue: true` queue surface for queues!).
  - When building a **new themed zone**, explicitly pass matching `surface_object`, `railings_object`, and `queue_surface_object` (e.g., Tarmac/Crazy Paving + Wood/Concrete railings for Main Street, Dirt/Ash + Bamboo/Wood railings for Forest/Mine/Frontier, Medieval/Mosaic for Fantasy, Tarmac Red + Space railings for Sci-Fi) on `place_footpath_line`, `connect_footpath`, `build_flat_ride`, `build_coaster`, and `place_prebuilt_track_design`! Never use `editor_only: true` surfaces or normal walkways as queues!
- **Space facilities evenly (~20–30 tiles apart):** Place food stall + drink stall + Toilets + benches + litter bins in small neighborhood clusters along the loop. Never stack duplicate stalls next to each other. Always place an **Information Kiosk** near the park entrance (maps dramatically reduce lost guests, and umbrellas boost happiness in rain!).

## 2. Height-Aware Path Linking, Ramps, Bridges & Terrain Shaping
**DO NOT guess manual Z values or slope directions when linking paths across hills, elevated stations, tracks, or water!**
1. **Use `connect_footpath` (or `place_footpath_line`, which is height-aware by default!):**
   - `connect_footpath(start_tile_x=..., start_tile_y=..., end_tile_x=..., end_tile_y=...)` (or `connect_to_nearest_path=true`) runs a **3D height-aware A\* router** that automatically calculates exact flat tiles, up/down ramps (`slope_direction`), and elevated bridges over tracks/water/paths — AND rolls back atomically on failure so zero stranded tiles are left behind!
2. **Shape the land when terrain blocks a clean path link:**
   - Sometimes uneven hills, sharp cliffs, or diagonal ground slopes prevent a clean ramp or bridge!
   - When `connect_footpath` reports terrain obstruction, use **`flatten_land`**, **`raise_land`**, **`lower_land`**, or **`smooth_land`** along the corridor to carve a gentle terrace or smooth slope first, then call `connect_footpath` again!
3. **Manual single-tile slope math (only if hand-building a custom bridge with `place_footpath`):**
   - Direction vectors: `0 = -X`, `1 = +Y`, `2 = +X`, `3 = -Y`.
   - A sloped tile placed at `(x, y, z)` with `slope_direction: d` starts at `z` on side `(d + 2) & 3` and rises to **`z + 16`** on side `d`!
   - Always verify continuity afterward with `get_path_connections(tile_x, tile_y, z)`!

## 3. Zero-Clutter Hygiene, Safe Do-Not-Enter Banners & Rescuing Lost Guests
**CRITICAL BANNER SAFETY RULE (NEVER STRAND GUESTS AT RIDE EXITS!):**
- In OpenRCT2, `place_banner(tile_x, tile_y, direction=d, no_entry=true)` blocks guests standing ON `(tile_x, tile_y)` from walking OUT in direction `d`!
- **NEVER place a `no_entry=true` banner facing the direction exiting riders walk to reach the main path** — that traps every exiting rider inside the exit forever!
- Do **NOT** even place `Do Not Enter` banners on short 1–2 tile ride exits (unnecessary and risky!). Only use them on long (`>= 3` tile) exclusive ride exit spurs, facing **INTO the exit spur** (blocking main-path guests from walking toward the exit booth, while exiting riders walk freely OUT!).
- `place_banner` now automatically checks for trapped ride exits and flips/refuses any banner that would strand riders, and `audit_park_hygiene()` flags any existing `trapping_banners` (which `cleanup_stranded_paths()` removes automatically!).

Run **`audit_park_hygiene()`** regularly (and ALWAYS after major builds or failed placement attempts!):
- If `trapping_banners`, `stranded_path_tiles`, `orphan_queue_tiles`, or unused `dead_end_stubs` exist -> call **`cleanup_stranded_paths(remove_dead_end_stubs=true)`** immediately!
- If `double_wide_path_tiles` exist -> remove 1 corner tile (`remove_footpath`) and put a flower bed/tree/fountain there instead!
- If `unconnected_rides` exist -> link their entrance/exit with `connect_footpath(..., connect_to_nearest_path=true)` or `build_queue_line`.
- If `closed_empty_rides` exist -> either finish & open them or demolish unused leftovers (`demolish_ride`).
When `get_guest_summary` shows `lost_guests > 0` or `"I'm lost!"` / `"I can't find the park exit"` in `top_thoughts`:
1. Call `list_guests(filter="lost", limit=15)` to see the exact `(tile_x, tile_y)` cluster where guests are trapped.
2. Inspect that region with `get_map_region(x=..., y=..., width=..., height=...)` and `get_path_connections(tile_x=..., tile_y=...)`.
3. Common root causes & fixes:
   - **Disconnected exit or isolated island:** Connect it to the main loop with `place_footpath_line(start_tile_x=..., start_tile_y=..., end_tile_x=..., end_tile_y=...)`.
   - **Guests wandering up a long ride exit path:** Place a **Do Not Enter** banner at the junction tile where the exit path meets the main walkway (`place_banner(tile_x=..., tile_y=..., direction=..., no_entry=true)`).
   - **Long dead-end spur:** Loop the far end back to another walkway.
   - **No park maps:** Ensure an open Information Kiosk is placed near the entrance.
   - **Path furniture:** Place benches/bins/lamps via `place_footpath_addition(tile_x=..., tile_y=..., object_index=...)` (remove broken ones first with `remove_footpath_addition(tile_x=..., tile_y=...)`).
