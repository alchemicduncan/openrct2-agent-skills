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

## 1. Prefer Custom Coasters Built for Your Park (Pre-Builts Secondary!)
**PREFERRED — Option A: Design Your Own Custom Coaster (`build_coaster`)**
Whenever possible, **design your own unique coaster** tailored to the park's existing hills, lakes, budget, and themed area (using `pieces` + `auto_close: true`, or varied archetypes — NEVER repeat the same coaster type or preset back-to-back!):
1. Check `list_rides()` first to ensure you're **balancing ride types** (don't build 4 coasters when the park still lacks Gentle, Thrill, Water, or Transport rides!) and picking a coaster type you haven't built yet.
2. Call `list_available_rides(coasters_only=true)` to inspect all researched coasters and their `special_elements`, `max_height`, `min_drop_height`, `min_num_drops`, `supported_modes`, and `operating_range`.
3. Call `get_ride_track_parts(ride_type=...)` on your chosen coaster to see EVERY supported OpenRCT2 track piece (out of all 350 `TrackElemType`s) and `recommended_macros`.

**Study Iconic Pre-Builts for Realistic Inspiration (`inspect_prebuilt_track_design`):**
Before designing a custom coaster for a ride type, call `list_prebuilt_track_designs(ride_type=...)` and **`inspect_prebuilt_track_design(design_id=...)`** on a top-rated (`650–850` excitement) classic RCT2 coaster! Study its real-world pacing (how many lift segments, drop heights, banked turn radii, airtime hills, helices, inversions, mid-course brakes, and train counts it uses) — then design your own **original** terrain-fitting layout inspired by those proportions!

**SECONDARY — Option B: Occasional Pre-Built `.TD6` Designs (`list_prebuilt_track_designs` + `place_prebuilt_track_design`)**
Use pre-built `.TD6` designs selectively (e.g. for an occasional classic flagship ride, compact specialty tracked ride, or a tight scenario-deadline sprint — not as a crutch for every coaster!):
1. Call `list_prebuilt_track_designs(category="rollercoaster", max_intensity=850, affordable_only=true)` (checking `estimated_cost`, `affordable_now`, `affordable_with_loan` and keeping `$500+` reserve!).
2. Place via `place_prebuilt_track_design(design_id=..., near_tile_x=..., near_tile_y=..., auto_find_spot=true, buffer=1, price=..., photo_price=30, music_enabled=true, music_type=...)`.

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

## 5. Realistic Coaster Architecture & Maximizing Excitement (`7.00–8.50+`)
Base your custom coasters on **real-world coaster engineering** rather than tiny flat boxes or awkward zig-zags:
1. **Classic Real-Life Pacing Arc:**
   - **Station (`5–6` tiles)** → short pre-lift curve/flat → **Tall Lift Hill** (`lift:7..10`, rising smoothly; even shorter if starting atop a natural hill!).
   - **Signature First Drop** (`steep_drop:1` / `vertical_drop:1`) — optionally sweeping off a high turnaround.
   - **High-Energy First Half:** Big elements while speed is highest — vertical loop (`loop_left`/`loop_right`), corkscrew/zero-G roll, OR sweeping 5-tile banked turnaround + large camelback airtime hills!
   - **Mid-Course Block Brake (`block_brakes`)** at medium height: enables **3-train operation** AND trims speed smoothly so the second half never pulls extreme lateral G's!
   - **Twisty Low-to-Ground Finale:** Airtime bunny hops (`climb:1, drop:1`), fast `photo` section, banked downward helix (`helix_right_down:1`), `s_bend_left/right` weaving close to terrain/paths/water, and gradual final brake run (`brakes`, `block_brakes`) back into the station!
2. **Exact OpenRCT2 Excitement Maximizers (Keep Intensity `5.5–8.2`, NEVER `>= 10.0`!):**
   - **4–8 distinct drops & tall first drop:** Huge Excitement multiplier (`min_drop_height` + drop count bonus).
   - **Airtime camelback hills (`climb:2, drop:2` & `climb:1, drop:1`):** One of the highest Excitement-per-Intensity elements in RCT2!
   - **Headchoppers & Park Interactions (`+0.50` to `+1.50` FREE Excitement!):** Route drops or helices **over footpaths**, **skimming over lakes/water**, **hugging natural hills**, **threading through trees**, or **crossing near another ride**!
   - **1–4 smooth inversions** (on looping/corkscrew/twister/inverted coasters) — stop before 6+ so Intensity never hits Extreme (`10.0+`, which halves Excitement!).
   - **Always bank fast turns** (`banked_turn_*_3/5`, `helix_*`) so lateral G's stay smooth and Nausea stays low.
   - **Energy budget:** Every hill, loop, or corkscrew MUST be lower than the initial lift peak (leave ~2–3 height steps of margin so trains never stall!).
   - **Test, verify, style, and theme:**
     1. Check `get_ride_details(ride_id=...)` once ratings calculate (`excitement`, `intensity`, `nausea`, `num_vehicles`, `has_on_ride_photo`, `has_block_brakes`, `recommended_queue_length`).
     2. Customize colors & station style (`set_ride_appearance`) and enable matching music (`list_available_music`).
     3. Immediately theme around the coaster with `decorate_ride(ride_id=..., style="themed"|"forest"|"garden")`, enclose the station + booths inside a depot (`build_station_building(ride_id=...)`), and add 1–2 mid-course **pass-through show buildings / mine sheds / castle gatehouses** (`build_ride_building(ride_id=...)`) — nearby trees, enclosed stations, and buildings the track zooms through directly boost Excitement and make the coaster a centerpiece!
