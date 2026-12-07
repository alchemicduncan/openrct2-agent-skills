---
name: rct-staff-and-guest-care
description: >-
  Manage OpenRCT2 staff (handymen, mechanics, security guards, entertainers) with exact
  set_staff_orders bitmasks, optimal patrol zone placement, staffing ratios, and a
  complete Guest Thought -> Action triage table. Activate when hiring or tuning staff,
  fixing litter/vomit/vandalism/breakdowns, or diagnosing get_guest_summary thoughts.
---

# OpenRCT2 Staff Operations & Guest Care

## 1. Exact `set_staff_orders` Bitmasks
Always configure orders right after hiring (`hire_staff(staff_type=..., tile_x=..., tile_y=...)` -> `set_staff_orders(staff_id=..., orders=...)` -> `set_staff_patrol(staff_id=..., x1=..., y1=..., x2=..., y2=...)`):

- **Handyman (`staff_type: "handyman"`):**
  - `1` = Sweep footpaths (litter & vomit)
  - `2` = Water gardens/flowers
  - `4` = Empty litter bins
  - `8` = Mow grass
  - **Best setting:** **`orders = 7`** (`1 + 2 + 4` — **ALWAYS disable mowing!** Handymen mowing grass wander off paths into empty fields while vomit and litter tank your park rating).
  - **Ratio & Patrol:** ~1 per 150–200 guests; assign compact 8×8 to 14×14 patrol zones covering main walkways, food courts, and high-nausea ride exits.

- **Mechanic (`staff_type: "mechanic"`):**
  - `1` = Inspect rides
  - `2` = Fix rides
  - **Best setting:** **`orders = 3`** (`1 + 2`, both enabled).
  - **Ratio & Patrol:** ~1 per 3–4 rides (1 per 2–3 coasters). **CRITICAL:** Mechanics ONLY enter a ride through its **Exit booth** — always center each mechanic's `set_staff_patrol` directly over the **exit tiles** of the rides they cover!

- **Security Guard (`staff_type: "security"`):**
  - **Ratio & Patrol:** Start hiring once `guests >= 250` (~1 per 300–400 guests) or immediately if vandalism appears. Patrol walkways with benches, bins, and lamps — especially near intense rides and long queues where frustrated guests smash furniture.

- **Entertainer (`staff_type: "entertainer"`):**
  - **Ratio & Patrol:** 1–2 patrolling the busiest Main Street plaza and outside popular coaster queues to keep guest happiness high and offset queue impatience.

## 2. Guest Thought → Action Triage (`get_guest_summary`)
Use `top_thoughts` and `averages` to fix root causes fast:

| Guest Thought / Symptom | Root Cause | Immediate Fix |
|---|---|---|
| `"I'm hungry"` / `hunger < 80` | Not enough food stalls in active zones | Build a varied food stall (`build_stall`) along a busy loop away from existing food stalls |
| `"I'm thirsty"` / `thirst < 80` | Not enough drink stalls | Build a drink stall (Drinks/Lemonade/Coffee) in the underserved zone |
| `"I need to go to the bathroom"` / `toilet < 80` | Not enough Toilets | Build Restrooms (`ride_type: 36`) near food courts & coaster exits; charge `$0.00–$0.20` (`0–2`) |
| `"I'm running out of cash"` | Guests spent their money | Build an ATM / Cash Machine (`ride_type: 45`) on Main Street & Thrill Zone |
| `"I feel sick"` / `nausea > 80` | High-nausea rides without recovery | Build **First Aid** (`ride_type: 48`), place **benches** + **litter bins** right outside intense ride exits, and patrol a Handyman there |
| `"The paths are disgusting"` / `"Litter"` | Missing bins or handymen mowing grass | Place litter bins (`decorate_ride` / `place_footpath_addition`), hire Handyman with `orders = 7` |
| `"The vandalism here is really bad"` | Unhappy guests smashing benches/bins | Hire Security Guard on that corridor, replace broken path furniture, fix root happiness issue |
| `"I'm lost!"` / `"Can't find exit"` | Dead-ends, 2×2 double-wide paths, stranded paths, or unblocked exits | Run `audit_park_hygiene()` + `cleanup_stranded_paths()`, break up 2×2 paths, close loops with `connect_footpath`, add `Do Not Enter` banner on exits, open Info Kiosk |
| `"It's too crowded here"` | Bottleneck single walkway with stacked rides | Add parallel looping walkways & spread new attractions into new zones |
| `"I've been queuing for ages"` | Overlong queue or slow ride throughput | Add Queue TVs, increase trains/vehicles (`set_ride_vehicles`), tune `departure` (`rct-ride-operations`), or shorten queue |
| `"I'm not paying that much for X"` | Ticket price exceeds guest willingness | Lower `set_ride_price` by 15–25% (especially on rides older than 18 months) |
| `"I want to go on something more thrilling"` | Too many gentle rides, not enough coasters | Build a high-excitement coaster (`rct-coaster-designer`) |
| `"It's raining"` / wet guests | Guests lack umbrellas | Open an Information Kiosk (`ride_type: 35`) and add covered rides |
