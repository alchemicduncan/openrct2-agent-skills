---
name: rct-park-strategy
description: >-
  Master OpenRCT2 park layout planning, themed zoning, financial strategy, pricing,
  research priorities, marketing campaigns, staff ratios, patrol zones, and scenario
  objective execution. Activate when starting a park, planning expansion, managing cash
  or loans, diagnosing guest thoughts, or hiring and assigning park staff.
---

# OpenRCT2 Park Strategy & Management

## 1. Initial Park Survey & Park Rating Priority
On your first turn in a park, gather the baseline state:
1. `get_park_summary` & `get_objective_progress` — check `objective`, `park_rating` (**always keep `800–999`!** If `< 750`, pause new builds and fix rating causes FIRST!), `cash`, `bank_loan`, `free_park_entry`, `no_money`, `guests`, and `date`.
2. `get_map_overview` — inspect `park_entrances`, `owned_bounds`, `land_for_sale` (`land_price` + `adjacent_sample_rect`), and `construction_rights_for_sale` (`construction_rights_price` + `adjacent_sample_rect`).
3. `list_rides`, `list_available_rides`, `list_scenery_groups`, and `list_staff`.

## 2. Balanced Ride Portfolio & Zoned Park Layout (Never Clump or Spam One Type!)
Maintain a **balanced mix across ALL attraction categories** (guests have diverse intensity preferences, and variety maximizes `suggested_guest_maximum`!):
- **Target mix as the park grows:**
  - **Gentle Rides (~25–30%):** Merry-Go-Round, Ferris Wheel, Spiral Slide, Mini Golf, Car Ride, Haunted House, Observation Tower (serves low-intensity/family guests).
  - **Thrill Rides (~20–25%):** Twist, Swinging Ship, Top Spin, Enterprise, Go-Karts, Launched Freefall, Motion Simulator, 3D Cinema.
  - **Roller Coasters (~25–30%):** **Prefer designing your own unique custom coasters** (`build_coaster` tailored to your terrain & zone — use pre-built `.TD6` designs only occasionally!) across distinct coaster types (Family/Junior, Wooden, Looping/Corkscrew, Wild Mouse, Mine Train, Hyper/Twister). Never build two identical ride types back-to-back!
  - **Water & Transport Rides (~15–20%):** Log Flume, River Rapids, Splash Boats, Boat Hire, Miniature Railway / Monorail / Chairlift.
  - **Facilities & Stalls:** Info Kiosk near entrance + evenly spaced Food, Drink, Toilets, First Aid, ATM across zones.
- Before building a new attraction, check `list_rides()` and pick from whichever category is currently under-represented!

Lay out a real theme park with **closed looping paths (ZERO dead ends and ZERO 2×2 double-wide paths!)** and **clean breathing room (`buffer=1`) between attractions** so nothing is ever built in the way of another ride or main walkway:
- **Main Street Plaza & Food Courts (near park entrance and expansion hubs):** Use `build_food_court()` to create ringed 5×5 themed food courts (Food + Drink + Restroom + Info/Souvenir stalls + centerpiece fountain + pavilion roofs + benches/bins/lamps) rather than scattering lone stalls!
- **Family & Formal Garden Plazas:** Use `build_garden_plaza(size=5|7)` to anchor park zones with hedged botanical/oasis gardens, benches, lamps, and fountains alongside gentle rides spaced with `buffer=1`, themed music (`list_available_music`), tuned `operation` cycles, and throughput-sized queues.
- **Buying Land & Construction Rights to Expand:** Whenever owned buildable space gets tight (or in compact maps like *Dinky Park*, *Katie's World*, *Bumbly Beach*, or *Dynamite Dunes*' outer dunes), check `get_map_overview()` for `land_for_sale` (`$` in `get_map_region` ASCII maps) and `construction_rights_for_sale` (`C` in ASCII maps). Call `buy_land(x1, y1, x2, y2)` using `adjacent_sample_rect` (keeping a `$500+` operating cash reserve!) to unlock new flat expansion pads, or `buy_construction_rights(x1, y1, x2, y2)` to bridge paths/coasters over roads or water!
- **Thrill & Coaster District:** Custom terrain-hugging coasters (`build_coaster` with `auto_relocate=true`) + Thrill rides + occasional signature pre-built design (`place_prebuilt_track_design`), with distinct colors, multi-train block sections, on-ride photos, and themed music!
- **Water & Scenic Zone:** Log Flume, River Rapids, Splash Boats, or Boat Hire around existing lakes/hills, connected with looping paths or a multi-station Transport Ride.

Always create **closed looping path networks — dead ends are bad for ANY normal footpath** because guests wander into them, turn around, and get lost. If `audit_park_hygiene()` flags `dead_end_stubs`, either loop them into another walkway with `connect_footpath` or remove unused stubs (`cleanup_stranded_paths(remove_dead_end_stubs=true)`). Place `place_banner(..., no_entry=true)` on ride exits `>= 3` tiles long.

## 3. Financial Strategy
- **Pay-per-ride parks (`free_park_entry: true`):** Keep park entrance free and charge strong per-ride tickets (`set_ride_price`) proportional to Excitement (roughly `excitement * 0.8` to `excitement * 1.1` in currency units; e.g., Excitement `6.50` -> `$5.50`–`$6.50` = `55`–`65` tenths, reducing slightly as the ride ages). Set umbrellas to `$5.00–$10.00` (`50–100`) — guests pay eagerly in rain!
- **Pay-at-gate parks (`free_park_entry: false`):** Keep rides free (or low) and raise `set_entrance_fee` as you add major rides (typically `$25`–`$50` = `250`–`500` once you have 4+ rides including a coaster).
- **Build Budgeting & Cash Reserve:** ALWAYS check `cash` and `max_bank_loan - bank_loan` before building! Keep at least `$500–$1,000` (`5000–10000`) in liquid reserve for paths, booths, wages, and repairs. Use `list_prebuilt_track_designs(affordable_only=true)` or `query_only=true` before committing big coasters, and keep scenery/landscaping spend under ~10–15% of liquid cash per turn.
- **Loans:** Take loan capital early (`set_loan`) to build a high-ROI compact coaster (`$2,500–$5,000`) that prints cash, then pay down the loan once monthly income is strongly positive.
- **Research (`set_research`):** Fund at normal (`2`) or maximum (`3`) early; prioritize `rollercoaster`, `thrill`, `gentle`, and `shop` when you lack coasters, toilets, or info kiosks.
- **Marketing (`start_marketing`):** Once you have 3+ good rides and clean paths, run `park_advert` or `ride_advert` (2–4 weeks) to surge guest count toward guest-count objectives.

## 4. Full Staff Coverage & Patrols
Maintain all 4 staff types as guest counts grow (use `hire_staff` + `set_staff_patrol`):
- **Handymen:** ~1 per 150–200 guests. Assign patrol zones covering busy plazas and food courts. Set `set_staff_orders` to `7` (sweep + water + empty bins — disable mowing bit `8` so they stay on paths!).
- **Mechanics:** ~1 per 3–4 rides (more for coasters/high-breakdown rides). Patrol zones around ride exits so they reach breakdowns fast. Set `inspectionInterval` = `1` (10 min) on coasters, `2` (20 min) on flat rides.
- **Security Guards:** ~1 per 300–400 guests once vandalism risk rises; patrol busy walkways with benches/lamps.
- **Entertainers:** 1–2 patrolling high-traffic plazas and long coaster queues to boost guest happiness and park rating.

## 5. Responding to Guest Diagnostics
Call `get_guest_summary` and `get_events` regularly:
- **Hungry / Thirsty / Toilet:** Add food stall, drink stall, or restroom in the underserved zone (not stacked next to existing ones).
- **Litter / Vomit / Disgusting paths:** Add litter bins + hire/re-patrol handymen.
- **"I want to go on something more thrilling":** Build a high-excitement custom coaster (`rct-coaster-designer`).
- **"I've been queuing for ages":** Shorten queue, add trains/vehicles (`set_ride_vehicles`), tune departure settings (`rct-ride-operations`), or add Queue TVs.
- **Rain / Bad weather:** Ensure an Information Kiosk is open and add covered rides (Carousel, Haunted House, 3D Cinema, Motion Simulator).
