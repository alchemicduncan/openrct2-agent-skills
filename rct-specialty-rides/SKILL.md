---
name: rct-specialty-rides
description: >-
  Blueprints for building non-coaster tracked and specialty rides in OpenRCT2: Mini Golf,
  Go-Karts, Water Rides (Log Flume, River Rapids, Splash Boats, Boat Hire), Multi-Station
  Transport Rides (Miniature Railway, Monorail, Chairlift), Tower & Shuttle Rides
  (Observation Tower, Launched Freefall, Roto-Drop), and Hedge Mazes. Activate before
  building any of these ride types.
---

# OpenRCT2 Specialty Rides Blueprints

Every tracked, water, transport, tower, and maze ride in OpenRCT2 is buildable via **pre-built `.TD6` designs** (`list_prebuilt_track_designs(category="water"|"gentle"|"thrill", affordable_only=true)` + `place_prebuilt_track_design` — great for Go-Karts, Log Flumes, River Rapids, and Car Rides!) OR custom layouts via `build_coaster` (which handles ANY tracked ride, defaults to `auto_relocate=true` + `buffer=1` so it never builds in the way, and automatically sets multi-vehicle defaults: `12` Go-Karts, `8` Log Flume/River Rapids/Car Ride/Boat Hire, `6` Mini Golf!). Always check `get_ride_track_parts(ride_type=...)` and your cash budget (`rct-finances-and-scenarios`) first.

## 1. Mini Golf (`ride_type: 67`)
Mini Golf has tiny footprint, cheap cost, and great guest appeal!
- **Track pieces:** `station:2` + `minigolf_hole_a`, `minigolf_hole_b`, `minigolf_hole_c`, `minigolf_hole_d`, `minigolf_hole_e` (each hole piece adds directly to Excitement!), connected with `flat`, `left_turn_1`, `right_turn_1`, and `auto_close: true`.
- **Example `build_coaster` call:**
  - `pieces: ["station:2", "flat:1", "minigolf_hole_a", "right_turn_1", "minigolf_hole_b", "flat:1", "right_turn_1", "minigolf_hole_c", "right_turn_1", "minigolf_hole_d"]`, `auto_close: true`, `queue_length: 3`.
- **Settings:** Set `set_ride_vehicles(ride_id, num_trains=6)` (6 golfers at once) and price `$2.50–$3.50` (`25–35`).

## 2. Go-Karts (`ride_type: 22`)
One of the highest-profit, highest-demand rides in RCT2!
- **Track design:** Build a punchy circuit with elevation changes (`climb:1`, `drop:1`, bridges over paths) and tight turns (`left_turn_1`, `right_turn_1`) using `build_coaster` with `auto_close: true`, `station_length: 4`, `queue_length: 5`.
- **Example:** `pieces: ["station:4", "flat:2", "climb:1", "right_turn_1", "flat:2", "right_turn_1", "drop:1", "flat:2", "left_turn_1", "flat:1", "right_turn_1", "flat:2", "right_turn_1"]`, `auto_close: true`.
- **Critical Operations Tuning:**
  - `set_ride_setting(ride_id, setting="mode", value=12)` (`RideMode::race` — Race Mode!).
  - `set_ride_setting(ride_id, setting="numCircuits", value=2)` (2 laps keeps turnover fast and queue happy!).
  - `set_ride_vehicles(ride_id, num_trains=12)` (10–16 karts for high capacity!).

## 3. Water Rides
### Log Flume (`ride_type: 23`) & Splash Boats (`ride_type: 60`)
- Use `build_coaster` with `lift:4..6`, elevated scenic meanders (`flat`, `left_turn_3`, `right_turn_3`), a thrilling `drop:3..5`, and `water_splash` (if listed in `get_ride_track_parts`) + `photo`, `auto_close: true`, `queue_length: 5`.
- Optional: place over a scenic pond created with `lower_land` + `raise_water`!

### River Rapids (`ride_type: 24`)
- Wide scenic channel (`station:4`, `lift:3`, `rapids`, `waterfall`, `whirlpool`, `drop:2`, `left_turn_3`, `right_turn_3`, `auto_close: true`, `queue_length: 5`).

### Boat Hire (`ride_type: 8`)
- Needs water! Use `lower_land` + `raise_water` to form a scenic lake (or use an existing lake).
- Build a dock right at water level (`z = water_height`) with `build_coaster(..., pieces=["station:2"], allow_open_circuit=true, queue_length=3)`.
- Set `set_ride_setting(ride_id, setting="mode", value=5)` (`RideMode::boatHire`) and `set_ride_vehicles(ride_id, num_trains=8)`.

## 4. Multi-Station Transport Rides (`Miniature Railway: 5`, `Monorail: 6`, `Chairlift: 18`)
Transport rides move guests cleanly between distant park zones (e.g., Main Street <-> Thrill District)!
1. Design a closed loop `pieces` containing **two (or more) `station:4` blocks** placed in different park zones (e.g., `["station:4", "flat:6", "right_turn_5", "flat:10", "right_turn_5", "flat:4", "station:4", "flat:6"]` with `auto_close: true`).
2. `build_coaster` automatically places Station 0's entrance & exit booths.
3. For Station 1 (and 2, 3):
   - Call `get_valid_booth_slots(ride_id, station=1)` to get exact valid adjacent booth slots.
   - Call `place_ride_entrance_exit(ride_id, station=1, tile_x=..., tile_y=..., is_exit=false)` and `is_exit=true`.
   - Call `build_queue_line(ride_id, station=1, target_length=4)` and connect the exit `path_tile` to the zone's walkway with **`connect_footpath(start_tile_x=..., start_tile_y=..., connect_to_nearest_path=true)`** (handles elevated stations & height ramps automatically!).
4. Set `set_ride_vehicles(ride_id, num_trains=2, cars_per_train=5)` (close ride first, set `cars_per_train` before `num_trains`, then reopen!), enable matching music (`list_available_music`), and tune `departure` (`rct-ride-operations`).

## 5. Tower & Shuttle Rides (`Observation Tower: 14`, `Launched Freefall: 12`, `Roto-Drop: 69`)
Tower rides go straight up vertically and do NOT close a horizontal loop:
- Call `build_coaster` with `allow_open_circuit: true`, `pieces: ["tower_base", "tower_section:12"]` (adjust height 8–18 based on budget and `max_height`), `queue_length: 3`.
- For Launched Freefall (`12`), tune `set_ride_setting(ride_id, setting="mode", value=6)` (Upward Launch) or `value=31` (Downward Launch).

## 6. Hedge Maze (`ride_type: 20`)
1. `create_tracked_ride(ride_type=20, ride_object=...)` -> `ride_id`.
2. Call `place_maze_tile(ride_id, tile_x, tile_y, maze_entry=...)` across a 4×4 or 5×5 flat rectangle to build the maze footprint.
3. Call `get_valid_booth_slots(ride_id, station=0)` -> place entrance & exit via `place_ride_entrance_exit` -> connect paths with `build_queue_line(ride_id, target_length=3)` + `place_footpath_line`.
4. Open via `set_ride_status(ride_id, "open")` and set price `$1.50–$2.50` (`15–25`).
