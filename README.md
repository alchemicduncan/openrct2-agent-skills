# OpenRCT2 Agent Skills

13 modular, domain-focused Agent Skills (`SKILL.md`) teaching autonomous AI agents how to win scenarios and design, build, theme, operate, and manage world-class RollerCoaster Tycoon 2 parks via [OpenRCT2 Agent Bridge](https://github.com/alchemicduncan/openrct2-agent-bridge).

## Included Skills
1. **`rct-scenario-objectives`** — Actively tracking and winning every OpenRCT2 scenario objective (`get_objective_progress`), deadline urgency pacing, soft guest cap math, and marketing/value/coaster sprint playbooks.
2. **`rct-park-strategy`** — Zoned park layout, buffer spacing, cash reserves, attraction mix, and overall progression.
2. **`rct-themed-lands`** — Creating cohesive themed areas that leverage existing terrain, lakes, and hills, with strict biome-consistent object palettes (preventing clashes like cacti in pine forests) and zero clutter.
3. **`rct-coaster-designer`** — Placing iconic pre-built `.TD6` track designs or building custom 3D auto-closing multi-train coasters with special track elements and on-ride photos.
4. **`rct-specialty-rides`** — Blueprints for Mini Golf, Go-Karts, Water Rides (Log Flume, River Rapids, Splash Boats, Boat Hire), Multi-Station Transport Rides, Towers, and Hedge Mazes.
5. **`rct-ride-operations`** — Full OpenRCT2 ride settings reference (`mode`, `operation`, `departure` bitmasks, waiting times, `liftHillSpeed`, `numCircuits`, music, multi-train vehicles, and ticket/photo pricing).
6. **`rct-theming-and-queues`** — Right-sized queues, themed footpaths & real `is_queue` surfaces, cash-aware `decorate_ride`, color palettes, and station styling.
7. **`rct-path-engineering`** — 3D height-aware path/bridge routing (`connect_footpath`), avoiding 2×2 double-wide paths, terrain ramp corridors, Do Not Enter exit banners, and stranded-path hygiene cleanup.
8. **`rct-landscaping-and-water`** — Terrain-hugging rides, carving path ramp corridors, leveling pads within budget, sculpting lakes/rivers, and zone surface/cliff painting.
9. **`rct-architecture-and-buildings`** — Coaster station enclosures, zone entrance archways, perimeter fencing, and ringed food-court pavilions.
10. **`rct-finances-and-scenarios`** — Build budgeting, cash reserves, scenario-specific playbooks, Park Rating rescue, loans, and marketing timing.
11. **`rct-staff-and-guest-care`** — Exact `set_staff_orders` bitmasks (handymen mowing OFF), mechanic exit patrols, staff ratios, and Guest Thought triage.
12. **`rct-visual-inspection-and-qa`** — Visual inspection via `capture_view`, park hygiene audits (`audit_park_hygiene`), multi-train checks, and catching extreme-intensity/stalled/unconnected rides.

## Usage
Clone directly into your workspace's `.agents/skills/` directory:
```bash
git clone https://github.com/alchemicduncan/openrct2-agent-skills.git .agents/skills
```

## Related Repos
- [`openrct2-agent-bridge`](https://github.com/alchemicduncan/openrct2-agent-bridge) — Stock OpenRCT2 plugin and MCP server.
- [`rct-agent-py`](https://github.com/alchemicduncan/rct-agent-py) — Python client and live real-time runner.
