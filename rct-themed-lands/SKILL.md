---
name: rct-themed-lands
description: >-
  Design cohesive, visually curated themed areas and lands in OpenRCT2 inspired by world-class
  theme parks: leveraging existing scenario terrain, lakes, hills, and landmarks; picking tight
  biome-consistent object palettes (never mixing incompatible objects like cacti in pine forests
  even within the same scenery group); matching paths, queues, terrain, station styles, and music;
  and maintaining clean sightlines and zero leftover clutter. Activate when planning or decorating
  a park zone or themed area.
---

# OpenRCT2 Themed Areas & Environmental Design

Great theme parks feel like real places — distinct themed areas that **grow naturally out of the existing landscape** instead of flattening everything into a featureless grid or scattering random unrelated props.

## 1. Leverage the Existing Land First!
Before placing rides or bulldozing terrain, survey the scenario's natural features with `get_map_overview`, `get_map_region`, and `capture_view`:
- **Existing Lakes, Rivers, or Shorelines -> Waterfront / Harbor / Lagoon Area:** Wrap Log Flumes, Boat Hire, Splash Boats, or River Rapids around the existing water. Use wooden railings, boardwalk-style paths, weeping willows or shoreline reeds, and Water/Pirate music.
- **Existing Hills, Ridges, & Forests -> Timberland / Alpine / Mine Country:** Build Wooden Coasters, Mine Trains, or Chairlifts that hug the hillside and dive through the existing trees (preserving natural trees around tracks gives free Excitement!). Use Dirt/Ash paths, Wooden/Mine station styles, and pine/oak/fir palettes.
- **Existing Sandy / Rocky Basins -> Canyon / Desert Frontier:** Use red sand/rock terrain, rocky cliff edges, Mine/Western rides, wooden fences, and desert flora (cacti, dry shrubs).
- **Park Entrance Corridor -> Main Street / Garden Entry Plaza:** Keep the entrance area welcoming and open with Tarmac or Crazy Paving, flower beds, a centerpiece fountain, Info Kiosk, shops, Toilets, and a classic Merry-Go-Round or Ferris Wheel.
- **Open Meadows -> Dedicated Themed District (Medieval, Pirate, Sci-Fi, Fantasy, Thrill Midway):** Pick 1 clear theme supported by `list_scenery_groups()` for each expansion area so the park tells a visual story.

## 2. Micro-Curate a Strict Biome-Consistent Palette (NO Clashing Objects!)
**CRITICAL RULE:** OpenRCT2's built-in scenery groups (like `Trees`, `Shrubs and Ornaments`, or `Gardens`) lump **incompatible biomes and styles** into the same group!
- **NEVER mix desert cacti (`cactus`) with lush pine/oak/birch forests, snow trees, or tropical palms in the same area!**
- **NEVER scatter 15 random scenery objects from a group just because they share a `scenery_group`!**
- Instead, inspect `list_available_scenery` names/identifiers and pick a **tight 4–6 item palette per themed area**:
  1. **1–2 climate-matched trees** (e.g., ONLY pine/fir/spruce in Alpine; ONLY palm/fern in Tropical; ONLY cactus/dry rock in Desert; ONLY oak/cypress/flowers in Formal Garden).
  2. **1–2 matching low shrubs or flower beds** framing paths and queues.
  3. **1 matching footpath surface + 1 matching railing + 1 matching queue surface** (`list_available_paths()`, verifying `is_queue: true` for queues and `editor_only: false`).
  4. **1 matching ground texture / cliff edge** (`list_available_surfaces()` + `paint_surface()`).
  5. **1 matching station style** (`list_available_paths().entrance_styles`) + **1 matching ride music style** (`list_available_music()`).
  6. **1–2 focal landmarks or themed structures** (fountain, statue, archway, or large themed centerpiece).

## 3. Sightlines, Focal Landmarks & Clean Landscape Transitions
- **Anchor every themed area with a visual landmark:** Place a flagship coaster lift hill, Ferris Wheel, Observation Tower, fountain courtyard, or themed archway at the end of a walkway so guests (and players watching!) have a clear visual focal point.
- **Shape & repaint the landscape for theming — NEVER leave abrupt, unframed patches:**
  - You SHOULD reshape terrain (`raise_land`, `lower_land`, `smooth_land`, `raise_water`) and repaint ground surfaces (`paint_surface`) to create rich themed areas (e.g., an oasis garden around water in a desert, a rocky canyon, a snow terrace, or a cobblestone courtyard).
  - **Option A — Soft Organic Transitions (natural biomes):** Never paint a harsh green grass rectangle on bare desert sand! Feather biome transitions using an intermediate ground texture (`Sand` → `Sand Brown`/`Dirt` → `Grass`, or `Grass` → `Dirt` → `Rock`), irregular/organic shapes, `smooth_land` slopes, and clusters of rocks/shrubs/trees straddling the seam.
  - **Option B — Architectural Framed Transitions (deliberate crisp boundaries):** Whenever a sharp surface or elevation change IS intentional (e.g., a manicured garden courtyard inside a desert, a cobblestone Medieval/Classical plaza, a Sci-Fi deck, or a sunken terrace), **frame the exact border** with matching **walls, hedges, fences, retaining cliffs, or themed entry archways/banners** (`place_wall`, `place_large_scenery`, `place_banner`) so the crisp boundary connects the two areas cleanly and reads as deliberate architecture!
- **Separate adjacent themed areas gracefully:** Use a 2–3 tile buffer of blended foliage, a terrain berm, a water crossing/bridge, or a walled gateway/banner between contrasting areas (e.g., transitioning from Garden Plaza into Sci-Fi or Desert Frontier) so themes never awkwardly collide.

## 4. Zero-Clutter Curated Park Discipline
A beautiful themed area is defined as much by what you **remove** as what you add:
- **NEVER leave unused items behind:** If a ride build is cancelled, relocated, or replaced, immediately remove any leftover test paths, orphan queue tiles, stray fences, or misplaced scenery (`remove_footpath`, `remove_small_scenery`, `demolish_ride`).
- **NEVER build double-wide (2×2) paths** — use crisp single-tile loops and landscaped courtyard rings (3×3 or 5×5 loop around a garden/fountain center!).
- Run `audit_park_hygiene()` and `cleanup_stranded_paths(remove_dead_end_stubs=true)` after building each area to guarantee zero stranded paths, orphan queues, dead-end stubs, or forgotten closed rides!
