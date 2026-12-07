---
name: rct-ride-operations
description: >-
  Exact OpenRCT2 ride settings reference for `set_ride_setting`, `set_ride_vehicles`,
  `set_ride_price`, and `set_ride_status`: operating mode codes, departure bitmasks,
  waiting times, inspection intervals, lift hill speed, lap counts, vehicle capacity,
  and excitement-based ticket pricing. Activate when optimizing rides, configuring
  Go-Karts, multi-train coasters, shuttles, towers, or fixing long queues and breakdowns.
---

# OpenRCT2 Ride Operations & Tuning Reference

Use `set_ride_setting`, `set_ride_vehicles`, `set_ride_price`, and `set_ride_status` to maximize throughput, reliability, and profit on every attraction.

## 1. Operating Modes (`set_ride_setting(ride_id, "mode", value)`)
Exact OpenRCT2 `RideMode` codes:
- `1` — **Continuous Circuit** (standard closed-loop coasters, log flumes, car rides)
- `2` — **Reverse-Incline Launched Shuttle** (open-circuit boomerang/shuttle coasters)
- `3` — **Powered Launch (pass through station)**
- `4` — **Shuttle** (point-to-point transport)
- `5` — **Boat Hire** (free-roaming water boats)
- `6` — **Upward Launch** (Launched Freefall)
- `7` — **Rotating Lift** (Observation Tower)
- `8` — **Station to Station**
- `11` — **Maze** (Hedge Maze)
- `12` — **Race Mode** (Go-Karts — much higher excitement & fun!)
- `13` — **Dodgems**
- `14` — **Swing** (Swinging Ship)
- `16` / `17` / `18` — **Rotation / Forward / Backward** (Carousel, Twist, Enterprise)
- `31` — **Downward Launch** (Launched Freefall)
- `33` — **Freefall Drop** (Roto-Drop)
- `34` — **Continuous Circuit Block Sectioned** (use on coasters with `block_brakes` to run 2–3 trains safely!)
- `35` — **Powered Launch (don't pass through station)**

Note: Changing `mode` or vehicle counts (`set_ride_vehicles`) usually requires the ride to be `closed` first (`set_ride_status(ride_id, "closed")` -> adjust -> `set_ride_status(ride_id, "open")`).

## 2. Departure Flags (`set_ride_setting(ride_id, "departure", bitmask)`)
Combine load bits (`0..4` in lower 3 bits) with control flags:
- Load level (bits `0..2`): `0`=1/4 load, `1`=1/2 load, `2`=3/4 load, `3`=Full load, `4`=Any load
- `8` (`1 << 3`) — **Wait for load** (combine with load level, e.g., `8 + 1 = 9` = wait for 1/2 load, `8 + 3 = 11` = wait for full load)
- `16` (`1 << 4`) — **Leave if another train arrives at station** (great for multi-train coasters!)
- `32` (`1 << 5`) — **Synchronize with adjacent stations** (dueling coasters boost Excitement!)
- `64` (`1 << 6`) — **Minimum waiting time** (set seconds with `minWaitingTime`)
- `128` (`1 << 7`) — **Maximum waiting time** (ALWAYS set with `wait for load` so trains don't stall forever when queue is light! Set seconds with `maxWaitingTime`)

**Recommended presets:**
- **Coasters (high throughput):** `departure = 8 + 1 + 16 + 128 = 153` (wait for 1/2 load OR leave when next train arrives, max wait 30s -> `maxWaitingTime = 30`).
- **Flat Rides:** `departure = 8 + 1 + 128 = 137`, `minWaitingTime = 5`, `maxWaitingTime = 25`.
- **Transport Rides:** `departure = 8 + 1 + 128 = 137`, `maxWaitingTime = 35`.

## 3. Leverage EVERY Ride Setting (`get_ride_details` + `set_ride_setting` + `list_available_music`)
Call `get_ride_details(ride_id)` to inspect every ride's `mode_name`, `supported_modes`, `operating_range`, `depart_flags`, `min_lift_hill_speed`..`max_lift_hill_speed`, `music_name`, `allow_music`, `satisfaction`, and `popularity` — don't leave rides on boring factory defaults!

- **`inspectionInterval`:** `0`=never, `1`=10 min (**best for coasters & high-breakdown rides!**), `2`=20 min (good for flat rides), `3`=30 min, `4`=45 min, `5`=1 hr.
- **`liftHillSpeed`:** Check `get_ride_details(ride_id).max_lift_hill_speed` FIRST (Wooden/Classic coasters max out at `5`, modern steel at `6–8`) — set to `min(max_lift_hill_speed, 6)` so you cut dead lift time without hitting out-of-range errors!
- **`operation` (HUGE excitement booster on flat & thrill rides!):** Check `operating_range: { min, max }` in `get_ride_details` or `list_available_rides`:
  - **Merry-Go-Round (`rotation`):** bump `operation=10..16` rotations (directly increases Excitement!).
  - **Swinging Ship / Pirate Ship (`swing`):** `operation=10..14` swings.
  - **Ferris Wheel (`forwardRotation`/`backwardRotation`):** `operation=2..3` rotations (or switch to `mode=18` backward for variety!).
  - **Twist / Scramble / Enterprise:** `operation=6..10` rotations.
  - **Dodgems:** `operation=40..60` seconds time limit.
  - **Top Spin:** try `mode=27` (`intense`) or `mode=28` (`berserk`) for higher Thrill Excitement!
  - **Motion Simulator / 3D Cinema:** vary films via `mode` (`19`/`24` for Motion Sim, `20`/`25`/`26` for 3D Cinema)!
  - **Launched Freefall / Powered Launch coasters:** tune `operation` launch speed carefully so trains crest hills cleanly without crashing!
- **`numCircuits`:** `1` for long coasters, `2` for short compact Junior/Kiddie coasters (boosts ride time & excitement!), `2–3` for Go-Karts in Race Mode (`mode=12`).
- **`music` & `musicType` (Theme Park Atmosphere!):**
  - Call `list_available_music()` once to get loaded music `object_index` values (Fairground, Rock, Pirate, Wild West, Medieval, Horror, Techno, Gentle, Water, etc.).
  - Enable matching themed music on flat rides & coasters (`allow_music: true`) right on `build_flat_ride` / `build_coaster` / `place_prebuilt_track_design` via `music_enabled=true, music_type=<index>`, OR on existing rides via `set_ride_setting(ride_id, "musicType", index)` + `set_ride_setting(ride_id, "music", 1)`!
- **Per-Train / Per-Car Colors & Station Styles (`set_ride_appearance`):**
  - Set `vehicle_colour_scheme=1` (per-train colors!) or `2` (per-car rainbow/striped trains!) plus themed `entrance_style` (from `list_available_paths.entrance_styles`) so every attraction pops visually!

## 4. Multi-Train Vehicles (`set_ride_vehicles`)
- **Rule:** Always close the ride first (`set_ride_status(ride_id, "closed")`), adjust `mode` and `set_ride_vehicles`, then reopen (`set_ride_status(ride_id, "open")`).
- **Block-Sectioned Coasters (`has_block_brakes: true`):**
  1. Set `set_ride_setting(ride_id, setting="mode", value=34)` (`continuousCircuitBlockSectioned`).
  2. Set `set_ride_vehicles(ride_id, num_trains=2)` (with Station + Lift + Final Block Brake = 3 block sections -> 2 trains; add a mid-course `block_brakes` for 3 trains!).
  3. Set `departure=153` and `maxWaitingTime=30` so trains dispatch briskly without stalling.
- **Standard Continuous Circuit (`mode=1`, no block brakes):** Can run 2 trains ONLY if `station_length` fits both trains (or reduce `cars_per_train` within `min_cars_per_train..max_cars_per_train`).
- **Go-Karts:** `num_trains = 10..16`.
- **Mini Golf:** `num_trains = 6..8`.
- **Transport Rides:** `num_trains = 2`, `cars_per_train = 4..6`.
- **Queue Length <-> Throughput Coupling:** Increasing trains/vehicles directly increases safe queue capacity! Check `get_ride_details(ride_id).recommended_queue_length` and `stations[0].queue_time`: if `queue_time > 6` min, first boost throughput (`num_trains`, `liftHillSpeed`, `departure=153`), or shorten the queue on low-capacity rides (`Spiral Slide`, `Mini Golf`, `Space Rings`, `Boat Hire` -> `1–2` tiles max!).

## 5. Optimal Ticket & On-Ride Photo Pricing (`set_ride_price`)
Check `get_ride_details(ride_id)` once ratings populate (`excitement` is in hundredths, e.g., `650` = `6.50`):
- **On-Ride Photos (`has_on_ride_photo: true`):**
  - Call `set_ride_price(ride_id=..., price=25, is_primary_price=false)` (or `30`–`35` = `$3.00–$3.50` on flagship coasters!).
  - **CRITICAL:** Even in **pay-at-gate parks (`free_park_entry: false`)** where rides are free, guests STILL happily pay `$2.50–$3.50` for on-ride photos — it is one of the best profit streams in RCT2!
- **Pay-per-ride parks (`free_park_entry: true`):**
  - Fresh coasters (`age < 12` months): charge roughly `Math.round(excitement / 10)` in tenths (e.g., Excitement `650` -> `60`–`65` = `$6.00–$6.50`; Excitement `450` -> `40`–`45` = `$4.00–$4.50`).
  - Flat rides: `$1.50–$3.50` (`15–35`).
  - Older rides (`age > 24` months): lower price by ~20–30% if guests complain `"I'm not paying that much"` in `get_guest_summary`.
- **Pay-at-gate parks (`free_park_entry: false`):** Keep primary ride tickets free (`0`) or cheap (`5–10`) so guests ride happily and stay in the park, charge `$2.50–$3.50` (`25–35`) for on-ride photos, and capture main revenue at the park entrance (`set_entrance_fee`).
