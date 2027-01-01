# RDS School Life Game

A 3D narrative school-life game project, developed with Godot and Blender.

## Project status

The repository is being bootstrapped. The initial production milestone is an opening-sequence vertical slice, beginning with a compact city establishing shot and the first Rahul-centred apartment environment.

## Technical baseline

- Engine: Godot 4.7.2 Stable
- Scripting: GDScript
- Production renderer: Godot Mobile renderer (to be validated on target Android hardware)
- 3D asset authoring: Blender 5.3.x
- Asset interchange: glTF 2.0 / GLB
- Initial targets: Android and desktop

The renderer and performance targets are documented as engineering decisions to validate, not as achieved benchmarks.

## Repository structure

- `scenes/` — Godot scenes
- `scripts/` — GDScript source
- `assets/` — approved runtime assets
- `docs/` — technical and production documentation
- `tests/` — repeatable validation scenes and checks

The detailed story canon, character profiles, scene documents and continuity decisions remain in the project's Notion workspace. Do not copy private story material into this public repository unless explicitly approved.

## Working rules

1. Greybox in Godot before producing detailed Blender assets.
2. Keep existing legacy test projects and Blender source files untouched until a migration is approved.
3. Import approved Blender deliverables as GLB and validate scale, pivots, materials, normals and collision in Godot.
4. Do not commit secrets, local editor caches, exports, backup files or unreviewed binary assets.
5. Record Android performance measurements with the exact device and settings used.

See [Production Baseline](docs/PRODUCTION_BASELINE.md) for the current technical plan.
