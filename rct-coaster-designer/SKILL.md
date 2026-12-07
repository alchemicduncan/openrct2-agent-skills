---
name: rct-coaster-designer
description: >-
  Design thrilling, high-excitement, varied roller coasters in OpenRCT2 using special
  track elements (vertical loops, corkscrews, zero-G rolls, 60°/90° steep drops, banked
  helices, banked turns, S-bends, on-ride photos, boosters, block brakes) and the 3D
  auto-closing coaster builder. Activate before building any roller coaster.
---

# OpenRCT2 Roller Coaster Designer

Never build boring plain flat ovals! Every roller coaster in the park should have a distinct personality, layout, elevation profile, color scheme, and special track elements matching its ride type.

## 1. Choose Between Iconic Pre-Built Designs OR Custom Coasters!
You have **TWO great ways** to build thrilling, zero-collision coasters and tracked rides:
### Option A: Iconic Pre-Built RCT1/RCT2 Track Designs (`list_prebuilt_track_designs` + `place_prebuilt_track_design`) — RECOMMENDED FOR FLAGSHIP RIDES!
1. Call `list_prebuilt_track_designs(category="rollercoaster", max_intensity=850, affordable_only=true)` (or check `estimated_cost`, `affordable_now`, `affordable_with_loan` against your cash + loan headroom before picking a massive design!).
2. Pick a researched, affordable design (`design_id`, e.g. a classic wooden coaster, looping coaster, mine train, log flume, or go-kart track!) with high `excitement` (`550–800`), safe `intensity` (`< 850`), and a footprint that fits your park! Leave `$500+` reserve for paths & scenery!
3. Place it in ONE call with **`place_prebuilt_track_design(design_id=..., near_tile_x=..., near_tile_y=..., auto_find_spot=true, buffer=1, price=..., photo_price=30, music_enabled=true, music_type=...)`**:
   - Automatically searches owned park land across positions & all 4 rotations (`direction 0..3`) to find a **zero-collision spot with buffer clearance** (never builds in the way of existing rides/paths!).
   - Automatically elevates over terrain, places authentic multi-train setups, track/vehicle colors, departure rules, and auto-connects the exit path + sized queue line with Queue TVs!

### Option B: Custom & Archetype Coasters (`build_coaster`)
1. Call `list_available_rides(coasters_only=true)` to inspect all researched coasters and their `special_elements`, `max_height`, `min_drop_height`, `min_num_drops`, `supported_modes`, and `operating_range`.
2. Call `get_ride_track_parts(ride_type=...)` on your chosen coaster to see EVERY supported OpenRCT2 track piece (out of all 350 `TrackElemType`s) and `recommended_macros`.

## 2. Zero-Collision Placement & Buffer Space (NEVER Build In The Way!)
- Always leave breathing room around existing rides & walkways: use `find_buildable_area(width=14, height=10, buffer=1, near_tile_x=..., near_tile_y=...)` (max 20×20; `buffer=1` is default for rides >=2×2).
- Both `build_coaster` (`auto_relocate=true` default!) and `place_prebuilt_track_design` (`auto_find_spot=true` default!) automatically rotate and shift to a zero-collision, buffer-clean spot if your requested spot is obstructed.
- Clear blocking trees with `clear_scenery` (keep surrounding trees as backdrop for excitement bonus!).
- Level lumpy ground if needed with `flatten_land`, or raise the station `z` by `+16` or `+32` above surface Z so the coaster glides smoothly over gentle hills and paths!
- Dry-run validate complex layouts with `build_coaster(..., query_only=true)` or `place_prebuilt_track_design(..., query_only=true)` before committing.

## 3. Custom Coaster Archetypes & 3D Auto-Closer (`build_coaster`)
### Varied Thrilling Archetypes (Never Repeat the Same Preset Twice!)
Pass `preset` to `build_coaster` matched to the ride's capabilities:
- `"looper"` — tall lift, 60° steep drop, vertical loop, on-ride photo, banked turnaround, airtime hill, S-bend.
- `"corkscrew"` — tall lift, steep drop, vertical loop + corkscrew inversion, photo, banked sweeping return, camelback hill.
- `"twister"` — steep drop, S-bends, airtime hills, banked downward helix, photo, winding return.
- `"hyper_hills"` — mega lift (`lift_height=8..10`), 60° steep drop, wide 5-tile banked turnaround, triple airtime camelback hills, photo.
- `"figure_eight"` — elevated intertwining figure-8 crossing over/under itself (works great on Wooden, Junior, Mine Train, and steel coasters!).
- `"helix_drop"` — steep drop straight into a double 360° downward banked helix, S-bend, and airtime finish.
- `"wild_mouse"` — tight 1-tile hairpin switchbacks high in the air + sudden dips (for Steel/Wooden/Spinning Wild Mouse).

### Option B: Custom Creative Coasters (`pieces` + `auto_close: true`)
Because `build_coaster` has a built-in **3D circuit auto-closer** (`auto_close: true`), you can invent ANY wild, asymmetrical layout and the bridge automatically computes the closing return track + brakes back into the station!

**Key compound macros (all flat-to-flat so they chain effortlessly):**
- `station:5` — 5-tile station (use 4–6 tiles so longer trains fit!)
- `lift:7` — 25° chain lift rising `(7+1)*16 = 128` world Z (use `lift:6` to `lift:9` to easily exceed `min_drop_height`!)
- `steep_drop:0` (-80 Z in 4 tiles) / `steep_drop:1` (-144 Z in 5 tiles) — thrilling 60° drops!
- `vertical_drop:1` — 90° dive drop (Vertical Drop Coaster)
- `drop:H` / `climb:H` — 25° drops & airtime camelback hills (`-(H+1)*16` / `+(H+1)*16` Z)
- `loop_left` / `loop_right` — complete vertical loop (requires ~112+ Z of drop energy beforehand!)
- `corkscrew_left` / `corkscrew_right` — straight corkscrew inversion (net 0° turn, 0 Z)
- `corkscrew_turn_left` / `corkscrew_turn_right` — 180° turnaround corkscrew!
- `large_corkscrew_left/right`, `zero_g_roll_left/right`, `barrel_roll_left/right` — modern/inverted/twister inversions
- `helix_left_down:1` / `helix_right_down:1` / `helix_right_down:2` (`_large` too) — banked 180°/360° helices (-16 Z per half-turn)
- `banked_turn_left_3` / `banked_turn_right_3` / `banked_turn_left_5` / `banked_turn_right_5` — smooth high-speed banked curves (prevent extreme lateral G's!)
- `s_bend_left` / `s_bend_right` — quick lateral weave
- `photo` — on-ride photo section (adds extra profit!)
- `brakes`, `block_brakes`, `booster` — speed control & multi-train capacity!
- Plus **ALL 350 raw OpenRCT2 `TrackElemType` snake_case names** returned by `get_ride_track_parts`!

**Example Custom Looping-Corkscrew Coaster:**
```json
{
  "pieces": [
    "station:5", "flat:1", "lift:8", "flat:1",
    "right_turn_3", "flat:2", "right_turn_3", "flat:1",
    "steep_drop:1", "flat:1", "loop_right", "flat:1",
    "photo", "corkscrew_right", "flat:1",
    "banked_turn_right_3", "flat:1", "banked_turn_right_3",
    "flat:1", "climb:2", "drop:2", "s_bend_left"
  ],
  "auto_close": true,
  "num_trains": 2,
  "block_sectioned": true,
  "photo_price": 30,
  "queue_length": 6,
  "status": "testing"
}
```

## 4. Multi-Train, Block Brakes, & On-Ride Photos
- **Multi-train throughput (2–3 trains):** Whenever a coaster supports `block_brakes`, `build_coaster` automatically places `brakes` + `block_brakes` before the station, switches to **Continuous Circuit Block Sectioned (`mode=34`)**, and launches **2 trains** by default (`num_trains=2`, `block_sectioned=true`)! To run **3 trains**, include an extra mid-course `"block_brakes"` section in your `pieces` and pass `num_trains: 3`.
- **On-ride photos (pure profit even in pay-at-gate parks!):** Include `"photo"` (after a fast drop!) whenever `"on_ride_photo"` appears in `special_elements`. Pass `photo_price: 25`–`35` (`$2.50–$3.50`) on `build_coaster`, or tune anytime via `set_ride_price(ride_id=..., price=30, is_primary_price=false)`!

## 5. Physics & High-Excitement Design Rules
- **Energy budget:** Every hill, loop, or corkscrew MUST be lower than the initial lift peak (leave ~2–3 height steps of margin so trains never stall!).
- **Bank fast turns:** Always use `banked_turn_*_3` or `banked_turn_*_5` (or `helix_*`) after major drops so lateral G-forces stay safe and intensity stays in the sweet spot (`4.5–8.5`, never `> 10.0`!).
- **Include 2+ drops & an on-ride photo:** Most coasters require `min_num_drops >= 2` and `min_drop_height >= 10–12m` to avoid severe excitement penalties.
- **Test, verify, style, and theme:**
  1. Check `get_ride_details(ride_id=...)` once ratings calculate (`excitement`, `intensity`, `num_vehicles`, `has_on_ride_photo`, `has_block_brakes`, `max_lift_hill_speed`).
  2. Customize colors & station style (`set_ride_appearance`) so each coaster looks unique.
  3. Immediately theme around the coaster with `decorate_ride(ride_id=..., style="themed"|"forest"|"garden")` — nearby trees & scenery directly boost coaster Excitement!
