---
name: rct-scenario-objectives
description: >-
  Actively track, plan, and win OpenRCT2 scenario objectives before the deadline using
  `get_objective_progress` and `get_park_summary().objective_progress`. Covers every
  OpenRCT2 ScenarioObjectiveType (guestsBy, guestsAndRating, parkValueBy, repayLoanAndParkValue,
  monthlyRideIncome, monthlyFoodIncome, 10Rollercoasters, 10RollercoastersLength,
  finish5Rollercoasters, buildTheBest, haveFun), pacing by months_remaining & urgency,
  soft guest cap math, and deadline sprint tactics. Activate at the start of every park
  and whenever checking scenario progress or urgency.
---

# OpenRCT2 Scenario Objective Execution & Winning Playbook

Every turn in a scenario should advance BOTH park quality AND the concrete win condition! Never lose track of the deadline, minimum rating floor, or remaining gap.

## 1. Check `get_objective_progress()` Early & Often
`get_objective_progress()` (also embedded inside `get_park_summary().objective_progress`) gives you exact live win telemetry:
- `objective_type`, `summary`, `scenario_status` (`"inProgress" | "completed" | "failed"`)
- `current_value` vs `target_value`, `remaining`, `percent_complete` (`0..100`)
- `deadline_year`, `months_remaining`, and `urgency` (`"plenty" | "approaching" | "urgent" | "overdue"`)
- `park_rating` vs `min_required_rating` (`rating_ok`)
- `suggested_guest_maximum` & `soft_cap_gap` (for guest count goals)
- `qualifying_coasters` vs `non_qualifying_coasters` (with exact missing excitement/length reasons!)
- `bank_loan` & `loan_repaid` (for repay-loan goals)
- `recommended_actions` (live engine-computed priority checklist!)

## 2. Exact Strategy by `objective_type`

### A. `guestsBy` (N guests by End of October, Year Y, Park Rating >= 600)
1. **Watch `soft_cap_gap`:** Organic guest arrivals slow to a trickle once `guests >= suggested_guest_maximum`. Every new distinct open flat ride adds ~`+25..45` to the soft cap, and every coaster adds ~`+60..100+`! Build diverse rides until `suggested_guest_maximum >= target_value`.
2. **Protect `park_rating >= 700`:** Higher park rating = faster guest spawn rate AND zero risk of failing the `>= 600` check on October 31!
3. **Final-year sprint (`urgency == "approaching"` or `"urgent"`, `months_remaining <= 6`):**
   - Run stacked marketing campaigns via `start_marketing`: `"park_advert"` (4 wks) + `"half_price_park_entry"` (4 wks) + `"ride_advert"` or `"free_ride"` on your highest-excitement coaster! Marketing **bypasses the soft guest cap** and surges guests straight through the gate.
   - Do NOT demolish rides or close popular attractions right before October!

### B. `guestsAndRating` (Reach N guests WITHOUT Park Rating EVER dropping below 700!)
- **HIGHEST DANGER MODE:** If `park_rating` drops below `700`, a failure warning triggers!
- Keep `park_rating >= 800` at all times: run `audit_park_hygiene()` regularly (zero stranded paths, zero 2×2 double-wide paths, zero lost guests), over-staff Handymen (`orders=7`, mowing OFF) and Mechanics on ride exits, place plenty of litter bins/benches, and avoid building anything that traps guests.
- Grow guest count steadily with high-excitement rides + marketing once rating is rock-solid `800+`.

### C. `parkValueBy` (Park Value >= X by End of October, Year Y)
- **Age depreciation rule:** Brand-new high-excitement coasters contribute HUGE Park Value, while older rides lose value each year!
- **Early game:** Build a strong cash-flow engine (flat rides + 1–2 profitable coasters + stalls) and keep cash growing.
- **Final year (`months_remaining <= 8`):** Convert accumulated cash + loan headroom into **fresh high-excitement coasters** (`list_prebuilt_track_designs(min_excitement=600, affordable_only=true)` or custom coasters) right before the deadline!

### D. `repayLoanAndParkValue` (Bank Loan = $0 AND Park Value >= X)
- Use loan capital early ONLY to build profitable rides that accelerate cash flow.
- Track both `current_value / target_value` AND `bank_loan`: once `park_value` approaches target, stop unnecessary scenery/landscaping spend and pay down `set_loan(0)` as soon as cash covers it (leaving a `$500` reserve!).

### E. `monthlyRideIncome` (Monthly Ride Ticket Income >= X)
- Only **ride tickets** count (not entrance fees or shops).
- Focus on high-capacity, high-throughput rides: multi-train coasters (`num_trains >= 2`, `departure=153`), Go-Karts (`mode=12` Race Mode, 12 karts, 2 laps), Log Flumes/River Rapids (8+ boats), and Launched Freefall.
- Price right near guest willingness ceiling (`excitement / 10` in tenths) and run `park_advert` so queues stay full all month!

### F. `monthlyFoodIncome` (Monthly Food & Merchandise Profit >= X)
- Grow total guest count first (hungry/thirsty guests buy more!).
- Spread varied Food, Drink, Hat/Balloon/Souvenir stalls, and Info Kiosks (umbrellas!) across every active zone, set healthy profit margins, and never stack duplicate stalls on top of each other.

### G. `10Rollercoasters` / `10RollercoastersLength` / `finish5Rollercoasters` / `buildTheBest`
- Inspect `qualifying_coasters` and `non_qualifying_coasters` in `get_objective_progress()`!
- Every qualifying coaster must be **open**, rated, meet `excitement >= threshold` (600 or 700), and (for `10RollercoastersLength`) meet `length >= objective.length` meters!
- **Fastest path to qualifying coasters:**
  1. Check `list_prebuilt_track_designs(category="rollercoaster", min_excitement=..., max_intensity=850, affordable_only=true)` to drop proven, varied coasters across different coaster types.
  2. For any coaster sitting just below the excitement threshold (e.g. `570` vs `600`), add lush framing scenery (`decorate_ride`) and scenery near drops/stations — scenery proximity directly boosts Excitement by `+0.30` to `+0.80`!
  3. Never build duplicate boring layouts — use varied ride types, terrain-hugging coasters, and multi-train block sections.

### H. `haveFun` / Sandbox (`no_money: true` or no deadline)
- Aim for a showcase theme park: 3+ distinct themed areas leveraging existing terrain (`rct-themed-lands`), iconic pre-built + custom coasters, multi-station transport, spotless hygiene (`audit_park_hygiene`), and `900+` Park Rating!

## 3. Pacing & Urgency Discipline
- **`urgency == "plenty"` (`> 8` months left):** Build clean infrastructure, strong cash flow, diverse themed areas, and balanced staff.
- **`urgency == "approaching"` (`4–8` months left):** Pivot spending 80% directly toward the remaining `objective_progress` gap (missing soft cap rides, fresh coasters for Park Value, loan repayment, or remaining qualifying coasters).
- **`urgency == "urgent"` (`<= 3` months left):** Execute deadline sprint — stack marketing campaigns (for guest goals), finish & open any testing/closed coasters, pay off remaining loan, and fix ANY rating drop immediately!
