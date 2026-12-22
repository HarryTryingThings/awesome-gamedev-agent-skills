# Living-world geography and inside-out construction

Use for compact open worlds, settlements and travel-driven games. Preserve the game's
approved scope and freedom; this is not a mandate to add a sandbox to a linear game.

## Plan connectivity, not terrain acreage

- Model locations (stable ID, purpose, anchors, access, services) and connections (endpoints,
  direction, traversable modes, constraints, approximate cost). Sketch the full intended
  connectivity cheaply; only build the active slice. Reserve believable expansion seams.
- For free-roaming games, contracts and quests provide reasons to travel, not invisible
  route locks. Allow the player to choose destinations, visit places without a contract,
  accept compatible multi-stop jobs where the design allows, and change routes.
- Connect settlements and districts with junctions, loops and rejoining alternatives.
  Avoid a mandatory hub return when a sensible direct route exists. Use meaningful
  differences: road quality, grade, width, travel effort, cargo/vehicle restrictions,
  safety, discoveries, weather or opening hours. Keep a viable recovery route.
- Natural boundaries, terrain folds, sightlines and recognizable landmarks create
  scale without empty land. Do not promise seamless streaming until a real need is
  measured; a small connected scene can be the correct first implementation.

## Build and verify one increment at a time

1. Measure player/camera and largest relevant transport dimensions. Approve references and
   a representative asset proving ground using the asset and visuals skills.
2. Construct one functional landmark/building or small plaza at target visual quality,
   with actual entry/exit, collision, interaction anchors, atmosphere and one useful NPC.
3. Connect it to a short street and a meaningful second destination. Add routine travel
   and a choice of routes; prove navigation and player control before expanding.
4. Grow a district, then settlement and outskirts, then neighboring settlements.
   Each increment must be playable without relying on unbuilt future areas.
5. Use modular scene instances and authored set pieces; procedural tools may accelerate
   vegetation, repeated details and authoring, but inspect every output. Never fill a
   huge map with random props just to meet a size target.
6. Expand only after the agreed quality gate. Reuse the tested scene patterns without
   making every place identical.

## Checks

- For each offered destination and eligible transport mode, run graph reachability from
  the actual pickup/start location under the offered conditions. Reject dangling/duplicate
  location IDs and unreachable offers. For planned route choice, verify distinct viable
  paths rather than duplicated edges, and check the return/recovery path.
- Graph reachability is not geometry. Walk and drive the actual routes with cargo,
  including intersections, bridges, slopes, doors, parking, shortcuts and transitions.
  Check alternate approaches, camera collision, stuck NPCs and terrain/prop placement.
- Inspect a daylight, dusk, night and interior capture plus motion on the target renderer.
  Test at the intended camera, not only a flattering cinematic camera. Keep evidence.
- Evaluate density by useful decisions, environmental stories, NPC interactions and
  traversal time; not map area, prop count or NPC count. Review frame time in the busiest
  representative area. Record what passed, what was not tested and the next slice.

Use the existing `game-ai` skill for schedules, `game-visuals` for presentation and
`game-loop` for iteration. Keep world-specific decisions in the game's own repository.
