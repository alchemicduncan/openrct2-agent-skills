---
name: rct-finances-and-scenarios
description: >-
  Scenario-specific winning playbooks for OpenRCT2 (Guests by Date, Park Value, Company
  Value, Monthly Ride Income, Build N Coasters, No-Money Sandbox), exact Park Rating
  (0-999) rescue mechanics, loan management, and marketing timing. Activate when planning
  financial strategy, chasing scenario objectives, or rescuing a dropping park rating.
---

# OpenRCT2 Finances, Marketing & Scenario Playbooks

Always check `get_park_summary().objective`, `date`, `cash`, `bank_loan`, `max_bank_loan`, `free_park_entry`, and `no_money` before spending!

## 1. Scenario Objective Playbooks

### A. Guests by Date (e.g., Forest Frontiers, Electric Fields, Dynamite Dunes)
- **Key levers:** `suggested_guest_maximum` grows with **each distinct open ride** (coasters add +60–100+ soft cap each; flat rides add +25–45 each).
- **Early game (Year 1):** Build fast-ROI variety (2–3 flat rides + 1–2 stalls + Info Kiosk + first thrilling coaster). Keep park rating `> 700` to maximize organic guest spawn rate.
- **Final 3–6 months before deadline:** Launch simultaneous **marketing campaigns** (`start_marketing("park_advert", 4)`, `start_marketing("half_price_park_entry", 4)` or `start_marketing("free_ride", 4, item=top_coaster_id)`) — marketing bypasses the soft guest cap and floods the gates! Keep paths spotless so park rating stays `>= 600` (required to win!).

### B. Park Value / Company Value by Date
- **Formula:** `company_value = park_value + cash - bank_loan`.
- **Strategy:** Maximize `park_value` with high-excitement coasters built in the **final year** (rides lose park value contribution as they age!), and pay down `bank_loan` to `0` (`set_loan(0)`) before the deadline if it's a Company Value goal.

### C. Monthly Ride Ticket Income
- Only **ride tickets** count (not park entrance or shop sales!).
- Build high-capacity, high-excitement attractions with fast turnover: **Go-Karts** (Race Mode, 2 laps, 12 karts), **multi-train looping/corkscrew coasters** with on-ride photos, **Launched Freefall**, and **Log Flumes**.
- Keep queues 5–7 tiles with fast dispatch (`rct-ride-operations`) and charge right at the guest willingness ceiling (`excitement * 0.9`–`1.0`).

### D. Build N Roller Coasters with Excitement >= X
- Use `rct-coaster-designer` to build varied coasters with 60° steep drops, loops/corkscrews/helices, banked turns, and lush surrounding scenery (`decorate_ride`) to push Excitement comfortably above the threshold (`6.00`–`8.00+`).
- Check every coaster's actual `excitement` via `get_ride_details` (in hundredths, e.g., `650` = `6.50`).

### E. No-Money / Sandbox Scenarios (`no_money: true`)
- Ignore loans/prices — focus 100% on extraordinary park design: multi-zone theming, custom landmark coasters, scenic lakes, multi-station transport railways, and `900+` park rating!

## 2. Park Rating Rescue (0–999 Scale)
If `park_rating` drops below `700` (or dangerously near `600`, which triggers a park-closure warning!), check these exact RCT2 penalty drivers immediately:
1. **Lost guests (`lost_guests > 0`):** Huge rating penalty — connect dead-ends into loops & add Do Not Enter banners on exits (`rct-path-engineering`).
2. **Litter & vomit (`litter_count > 15`):** Add litter bins every 2–3 path tiles + hire Handymen with mowing OFF (`orders = 7`).
3. **Crowded paths / unhappy guests:** Spread attractions out across a loop, add benches & entertainers, ensure food/drink/toilets are nearby.
4. **Crashed or broken rides:** Fix/renew immediately and assign mechanics to ride exits.
5. **Queue frustration ("queuing for ages"):** Add Queue TVs, increase train/vehicle count, or shorten overlong queues.

## 3. Build Budgeting, Cash Reserves & Loans (NEVER Go Broke Mid-Build!)
- **Always check cash & loan headroom BEFORE building:** Read `cash`, `bank_loan`, and `max_bank_loan` (`loan_headroom = max_bank_loan - bank_loan`). Remember all money values are in **tenths** (`10000` = `$1,000.00`).
- **Keep a `$500–$1,000` (`5000–10000`) operating reserve** after every major build so staff wages, ride upkeep, path connections, and research never starve.
- **Check exact cost BEFORE spending:**
  - For pre-built coasters/rides, call `list_prebuilt_track_designs(affordable_only=true)` (or check `estimated_cost`, `affordable_now`, `affordable_with_loan`) and dry-run with `place_prebuilt_track_design(..., query_only=true)`.
  - For custom coasters, dry-run with `build_coaster(..., query_only=true)` first — and both tools now run an automatic zero-loss upfront cash check so they will NEVER half-build and waste refund value!
- **Phase your spending to match cash flow (High-ROI Order):**
  1. **Starter Cash Engine (`$1,500–$3,000`):** 2–3 affordable flat rides + Info Kiosk + Food/Drink/Toilets -> immediately generates positive cash flow.
  2. **First Compact Coaster (`$2,500–$4,500`):** Take a modest loan (`set_loan`) if needed, build a compact high-excitement coaster with an on-ride photo (`$2.50–$3.50`), and set smart ticket prices (`rct-ride-operations`).
  3. **Scenery & Landscaping Cap:** Never spend more than **10–15% of liquid cash** on scenery or landscaping in a single build pass! (`decorate_ride` automatically caps default spend to 12% of cash and protects a `$300` reserve.)
  4. **Flagship Coasters (`$6,000–$12,000+`):** Only build giant coasters once monthly profit is strongly positive or you have deliberate loan headroom — and pay down `bank_loan` (`set_loan`) once `cash > $5,000` with steady profit to eliminate interest drag.
