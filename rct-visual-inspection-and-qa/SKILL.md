---
name: rct-visual-inspection-and-qa
description: >-
  Visually inspect park builds with capture_view and audit rides, paths, ratings, and
  park health like a real player. Detects extreme-intensity coasters, disconnected
  zero-customer rides, stalled trains, overpriced aging rides, vandalism, and ugly
  clutter. Activate after building major attractions or periodically during park audits.
---

# OpenRCT2 Visual Inspection & Park QA

Don't build blindly — periodically inspect your park both visually and quantitatively, just like a player panning the camera around.

## 1. Visual Verification (`capture_view`)
After completing a major roller coaster, themed plaza, or specialty ride:
1. Call `capture_view(tile_x=..., tile_y=..., width=800, height=600, zoom=0, rotation=0)` centered on the new attraction.
2. Check visually for:
   - Clean, connected entrance queues and exit footpaths (no awkward stubs or unlinked booths),
   - Cohesive scenery framing (flowers/shrubs near queues, trees/props framing the ride, no bare concrete wasteland),
   - Structurally grounded architecture (every wall reaches ground/foundation, every roof rests flush on supporting walls, zero floating roofs/walls/props — remove any floating piece immediately with `remove_small_scenery` / `remove_wall`!),
   - Distinct, tasteful ride colors and station buildings (not clashing or identical),
   - Clean walkways with benches, bins, and lamps.
3. For a full park overview check every ~10–15 turns, call `capture_view(zoom=1)` or pan across zones to spot empty pockets, clumping, or unfinished paths.

## 2. Ride Health & Ratings Audit (`list_rides` + `get_ride_details`)
Check every open ride regularly for these failure modes:
- **Extreme Intensity (`intensity >= 1000`, i.e., `10.00+`):** Very few guests will ride a coaster with Extreme intensity (and it kills profit!). Causes: unbanked fast turns, huge drops straight into tight turns, or excessive lateral/vertical G's. Fix: demolish and redesign with banked 3/5-tile turns, gentler drop-to-turn transitions, or brakes before tight curves.
- **Unrated / Stalled Coaster (`status == "open"` or `"testing"` with `excitement == -1` after several minutes):** The train likely stalled on a hill that was too high for its speed, or the coaster is still waiting to finish a test lap. Inspect with `get_ride_details` & `capture_view`; if stalled, lower the hill or add a `booster` / higher lift and rebuild cleanly.
- **Zero Customers / Stuck Riders (`status == "open"`, `age >= 2`, `total_customers == 0`):**
  1. Check `stations[0].entrance` and `stations[0].exit` + `get_path_connections` — is the queue or exit disconnected from the main park path? Fix with `build_queue_line` / `place_footpath_line`.
  2. If `guest_count > 0` with `total_customers == 0` (e.g., Boat Hire guests circling forever unable to row back into the back of the dock, or a stalled coaster): check `audit_park_hygiene()`! For Boat Hire, ensure clear navigable water exists both in front of and behind the dock with no booths/low paths damming the lake (or close into a guided track loop).
  3. Check `price` — is it too expensive for the ride's excitement or age? Lower via `set_ride_price`.
  4. Check `intensity` / `nausea` — is it too intense or nauseating?
- **High Downtime / Frequent Breakdowns (`downtime > 10` or `reliability < 60`):**
  - Set `inspectionInterval = 1` (10 min), assign a mechanic patrol covering the ride's exit, or renew very old rides (`demolish_ride(ride_id, renew=true)`).

## 3. Park Hygiene, Anti-Clutter, Multi-Train & Vandalism Audit
Run **`audit_park_hygiene()`** every ~5–10 turns (and immediately after any cancelled/relocated build):
- **Trapped exit riders (`trapping_banners`), dead ends, stranded paths, & orphan queues:** NEVER let a reversed `Do Not Enter` banner strand guests at a ride exit! If `audit_park_hygiene()` reports `trapping_banners`, `stranded_path_tiles`, `orphan_queue_tiles`, or `dead_end_stubs`, call `cleanup_stranded_paths(remove_dead_end_stubs=true)` immediately (it removes trapping banners too!) — and loop dead ends or demolish leftover `closed_empty_rides`!
- **Ride variety balance:** Check `list_rides()` periodically to verify a healthy balance across Gentle, Thrill, Custom Roller Coasters, Water, and Transport rides (don't let one ride type dominate the park!).
- **Double-wide (2×2) path blobs (`double_wide_path_tiles`):** Remove 1 corner tile (`remove_footpath`) and drop a flower bed/tree/fountain there so peep pathfinding stays crisp!
- **Under-utilized ride capacity (`num_vehicles == 1`) & oversized queues (`queue_time > 6` min):** Check `get_ride_details(ride_id)` on coasters, Go-Karts, Log Flumes, Car Rides, Boat Hire, and Transport Rides — compare `stations[0].queue_time` & `recommended_queue_length`! Close briefly to boost `num_trains` to `2+` (`10–14` for Go-Karts, `6–10` for water/car rides), or shorten overlong queues on low-throughput rides (`1–2` tiles for Spiral Slide / Mini Golf / Space Rings)!
- **Biome/scenery clashes:** When inspecting `capture_view`, verify no out-of-place props slipped into a zone (e.g., cacti inside a pine forest, mismatched path textures) — surgically clean strays with `remove_small_scenery`!
- **Vandalism / Litter:** When `get_guest_summary` mentions `"The vandalism here is really bad"` or `"The paths are disgusting"`, hire/re-patrol **Security Guards** in busy corridors, replace broken benches/bins/lamps (`remove_footpath_addition` + `place_footpath_addition`), and ensure **Handymen** have `set_staff_orders(staff_id, 7)` (mowing OFF!).
