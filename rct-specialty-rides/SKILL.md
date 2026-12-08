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
- Needs a scenic lake! Use `lower_land` + `raise_water` to form at least a **5×5** lake (or use an existing lake).
- **CRITICAL RETURN-LOOP RULE (Never trap boats on the lake!):**
  - Boats depart forward out of `EndStation` and can **ONLY re-enter the dock from BEHIND `BeginStation`**!
  - **Option A — Open-Lake Boat Hire:** Place the `station:2` dock at water level (`z = water_height`) along **one straight shoreline edge**, leaving **at least 1–2 tiles of unobstructed open water BOTH in front of `EndStation` AND behind `BeginStation`**, connected around the open lake side! `build_coaster` automatically places BOTH entrance & exit booths on the dry shoreline side, raises any footpath bridges over water to `z >= water_height + 16` so boats pass underneath, and verifies the full navigable water return loop before allowing the ride to open!
  - **Option B — Guided Track Boat Hire (zero lost-boat risk):** Close the Boat Hire into a scenic track loop over the lake (`pieces: ["station:2", "flat:2", "right_turn_3", "flat:2", "right_turn_3", ...]`, `auto_close: true`) — boats follow the guided channel smoothly around fountains/islands and always return cleanly!
- Set `set_ride_vehicles(ride_id, num_trains=8)` (or let `build_coaster` auto-set 8 boats and `mode=5`!).

## 4. Multi-Station Transport Rides (`Miniature Railway: 5`, `Monorail: 6`, `Chairlift: 18`)
Real transport rides connect **two or more distinct park zones** (e.g., Main Street <-> Back Coaster District or Waterfront) — prefer **2+ stations** over a single-station circle whenever your park spans multiple zones!
`build_coaster` now supports **automatic multi-station setup in ONE call**: it automatically places entrance & exit booths on **every** station (`0..3`), auto-connects queues & exits via 3D A\* ramps/bridges, sets `mode=4` (`shuttle`) for open-ended point-to-point lines, and runs 1 train per station on closed loops!
- **Option A — 2-Station Closed Loop (Miniature Railway `5` / Monorail `6`):**
  - `build_coaster(..., pieces=["station:4", "flat:8", "right_turn_5", "flat:8", "right_turn_5", "flat:4", "station:4", "flat:4"], auto_close=true, queue_length=4)`
  - Automatically places & connects Station 0 and Station 1 booths and assigns 2 circulating trains!
- **Option B — 2-Station Point-to-Point Shuttle (Monorail `6` / Miniature Railway `5`):**
  - `build_coaster(..., pieces=["station:4", "flat:14", "station:4"], allow_open_circuit=true, mode=4, queue_length=4)`
  - Automatically configures `Shuttle Mode (4)` with booths & paths at BOTH ends — super compact for bridging across narrow corridors or lakes!
- **Option C — 2-Station Chairlift (`18`):**
  - `build_coaster(..., pieces=["station:3", "flat:2", "climb:2", "flat:8", "drop:2", "flat:2", "station:3"], allow_open_circuit=true, mode=8, queue_length=3)` (great for spanning hills or water!).
- **Station Houses for ALL Stations in 1 Call:** Call `build_station_building(ride_id=...)` (omitting `station`) to build matching themed station houses on EVERY station of the transport ride at once!
- **Note:** If a secondary station spawns in a brand-new zone with no nearby walkway yet, connect its exit & queue to your main walkway via `connect_footpath` (or expand a new loop around Station 1!) and then call `set_ride_status(ride_id, "open")`.

## 5. Tower & Shuttle Rides (`Observation Tower: 14`, `Launched Freefall: 12`, `Roto-Drop: 69`)
Tower rides go straight up vertically and do NOT close a horizontal loop:
- Call `build_coaster` with `allow_open_circuit: true`, `pieces: ["tower_base", "tower_section:12"]` (adjust height 8–18 based on budget and `max_height`), `queue_length: 3`.
- For Launched Freefall (`12`), tune `set_ride_setting(ride_id, setting="mode", value=6)` (Upward Launch) or `value=31` (Downward Launch).

## 6. Hedge Maze (`ride_type: 20`)
1. `create_tracked_ride(ride_type=20, ride_object=...)` -> `ride_id`.
2. Call `place_maze_tile(ride_id, tile_x, tile_y, maze_entry=...)` across a 4×4 or 5×5 flat rectangle to build the maze footprint.
3. Call `get_valid_booth_slots(ride_id, station=0)` -> place entrance & exit via `place_ride_entrance_exit` -> connect paths with `build_queue_line(ride_id, target_length=3)` + `place_footpath_line`.
4. Open via `set_ride_status(ride_id, "open")` and set price `$1.50–$2.50` (`15–25`).
