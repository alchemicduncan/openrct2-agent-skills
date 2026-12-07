---
name: rct-park-strategy
description: >-
  Master OpenRCT2 park layout planning, themed zoning, financial strategy, pricing,
  research priorities, marketing campaigns, staff ratios, patrol zones, and scenario
  objective execution. Activate when starting a park, planning expansion, managing cash
  or loans, diagnosing guest thoughts, or hiring and assigning park staff.
---

# OpenRCT2 Park Strategy & Management

## 1. Initial Park Survey
On your first turn in a park, gather the baseline state:
1. `get_park_summary` — check `objective`, `cash`, `bank_loan`, `free_park_entry`, `no_money`, `park_rating`, `guests`, and `date`.
2. `get_map_overview` — inspect `park_entrances` and `owned_bounds`.
3. `list_rides`, `list_available_rides`, `list_scenery_groups`, and `list_staff`.

## 2. Zoned Park Layout (Never Clump or Block Existing Rides!)
Lay out a real theme park with distinct, connected loop paths (avoid dead-end spokes that trap guests) and **clean breathing room (`buffer=1`) between attractions** so nothing is ever built in the way of another ride or main walkway:
- **Main Street Plaza (near park entrance):** Information Kiosk (sell maps & umbrellas — essential when it rains!), 1–2 food/drink stalls, Toilets, First Aid, benches, litter bins, lamps, flowers, and a focal fountain (`decorate_ride(style="plaza")`).
- **Family & Gentle Garden Zone:** Merry-Go-Round, Ferris Wheel, Spiral Slide, Mini Golf, Car Ride, Haunted House spaced out with gardens (`find_buildable_area(..., buffer=1)`), themed music (`list_available_music`), tuned `operation` cycles, and 2–4 tile queues.
- **Thrill & Coaster District:** Mix **iconic pre-built coasters** (`list_prebuilt_track_designs` + `place_prebuilt_track_design` with `auto_find_spot=true, buffer=1`) AND **custom varied coasters** (`build_coaster` with `auto_relocate=true`) — distinct ride types, layouts, colors, multi-train block sections, on-ride photos, and themed music!
- **Water & Scenic Zone:** Log Flume, River Rapids, Splash Boats, or Boat Hire around lakes/hills (check `list_prebuilt_track_designs(category="water")` too!), connected with wide paths or a multi-station Transport Ride.

Always create **looping path networks** so guests circulate smoothly without getting lost. If `get_guest_summary` reports `lost_guests > 0`, connect dead-end paths into loops and place `place_banner(..., no_entry=true)` on long ride exits.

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
