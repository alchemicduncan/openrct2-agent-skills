# AGENTS.md

Guidelines for coding agents working in `openrct2-agent-skills` (`.agents/skills/`).

## Repository Layout

This repository contains 13 modular OpenRCT2 domain skills, each stored as `<skill-name>/SKILL.md`:

- `rct-scenario-objectives/` — Tracking and winning every OpenRCT2 `ScenarioObjectiveType` before deadline.
- `rct-park-strategy/` — Park layout, attraction category balance, zoning, land/construction-rights expansion, and reserves.
- `rct-coaster-designer/` — Custom terrain-hugging multi-train coasters, block brakes, on-ride photos, and excitement tuning.
- `rct-specialty-rides/` — Mini Golf, Go-Karts, Water Rides (including Boat Hire return-loop rules), Multi-Station Transport, Towers, and Hedge Mazes.
- `rct-architecture-and-buildings/` — 1-call enclosed station depots, pass-through ride buildings, indoor flat-ride halls, food courts, formal gardens, gateways, and zero-floating grounding rules.
- `rct-themed-lands/` — Biome-consistent themed zones, smooth vs. walled landscape transitions, and clutter-free sightlines.
- `rct-theming-and-queues/` — Queue length sizing, path furniture, ride appearance styling, and zone theming.
- `rct-landscaping-and-water/` — Terrain shaping, pad flattening, scenic lakes/rivers, and themed surface/cliff painting.
- `rct-path-engineering/` — Looping single-tile walkways, avoiding double-wide `2x2` blobs, elevated bridges (`>= waterHeight + 16`), and `Do Not Enter` banner safety.
- `rct-ride-operations/` — Exact OpenRCT2 `set_ride_setting` codes, departure bitmasks, inspection intervals, and ticket pricing.
- `rct-staff-and-guest-care/` — Exact `set_staff_orders` bitmasks, patrol zones, staffing ratios, and guest thought triage.
- `rct-finances-and-scenarios/` — Scenario financial playbooks, Park Rating rescue mechanics, loan discipline, and marketing timing.
- `rct-visual-inspection-and-qa/` — Visual checks via `capture_view`, `audit_park_hygiene`, stuck-rider detection, and cleanup checklists.

## Authoring & Design Conventions

- **Valid Skill Frontmatter:** Every `SKILL.md` must begin with YAML frontmatter containing `name` (matching its directory name) and a clear, trigger-oriented `description` explaining both *when to use* and *what the skill covers*.
- **Single-Domain Focus & Zero Contradictions:** Keep each skill focused on its domain. Cross-reference sibling skills by name (e.g., `rct-architecture-and-buildings`, `rct-specialty-rides`) instead of duplicating large tables or diverging instructions across files.
- **Exact Tool & Parameter Accuracy:** Every MCP tool name, parameter name, enum value, ride type ID, operating mode ID, and bitmask referenced in a skill must match `rct-agent-bridge/src/mcp/server.ts` and `rct-agent-bridge/src/protocol/constants.ts` (OpenRCT2 Plugin API `v127`).
- **Prefer 1-Call High-Level Blueprints:** Document concrete, copy-ready examples for the bridge's high-level tools (`build_coaster`, `build_station_building`, `build_ride_building`, `build_food_court`, `build_garden_plaza`, `build_themed_structure`, `decorate_ride`, `connect_footpath`, `audit_park_hygiene`) before low-level piece-by-piece fallbacks.
- **Concise, Scannable Prose:** Keep skills crisp and high-signal so agents can load them on demand without wasting context window.

## Definition of Done for Skill Changes

Before committing or handing off changes:

1. Verify every modified `rct-*/SKILL.md` has valid YAML frontmatter with matching `name` and non-empty `description`.
2. Cross-check all referenced MCP tool names, arguments, and numeric codes against `rct-agent-bridge/src/mcp/server.ts` and `rct-agent-bridge/src/protocol/constants.ts`.
3. Update `README.md` if adding, renaming, or removing a skill directory.
4. Keep the repository strictly free of runtime logs, saves (`*.park`), screenshots (`*.png`), or temporary files.
