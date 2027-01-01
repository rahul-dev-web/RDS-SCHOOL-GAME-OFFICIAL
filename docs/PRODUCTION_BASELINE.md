# Production Baseline

Status: Initial proposal / to validate during first vertical slice.

## Engine

- Godot 4.7.2 Stable.
- GDScript.
- Project renderer: Mobile renderer for the intended modern Android + desktop target.
- The development machine's GPU must be tested with this renderer before enabling advanced rendering features. If editor compatibility is an issue, test a Compatibility-renderer launch/override separately; do not silently redefine the production target.

## DCC and interchange

- Blender 5.3.x for authored 3D assets (confirm the exact installed patch before a production session).
- glTF 2.0 / GLB for approved runtime asset delivery.
- Keep editable .blend source files separately controlled. Decide on Git LFS and storage policy before adding large source files to this repository.

## Target visual/performance envelope

The first visual goal is high-quality 3D on modern/high-end Android devices and desktop, with scalable quality presets.

Initial targets to measure:
- High-end Android: aim for sustained 60 FPS at a 1080p-class output/internal resolution.
- Desktop: aim for sustained 60 FPS at 1080p or higher.
- Add High, Balanced and Performance settings after a representative scene can be profiled.

These are targets, not validated results. A target device, OS, thermal conditions, resolution and graphics settings must be recorded for every performance claim.

## Mobile asset rules

- Prefer shared materials and instancing for repeated objects.
- Start with 1K textures; use 2K selectively for hero assets after measurement. Avoid routine 4K environment textures.
- Use LODs where objects are seen at materially different distances.
- Prefer baked/static lighting for static architecture; limit real-time lights and shadow casters.
- Avoid unbounded crowds, dense transparency, expensive real-time reflections and excessive unique materials.
- Profile GPU, CPU, frame time, memory and thermal behaviour on target Android hardware.

## Scene production pipeline

1. Read the canonical scene/design pages in Notion.
2. Greybox camera, scale, navigation and interactions in Godot.
3. Review the blockout before detailed asset production.
4. Create reusable final meshes/materials in Blender.
5. Export approved assets as GLB.
6. Import and validate scale, pivots, normals, materials, collision and runtime cost in Godot.
7. Commit small, reviewable changes.

## First milestone

Opening-sequence vertical slice:
- SC-01: compact fictional-city establishing shot; background environment only.
- SC-02: apartment environment where the protagonist first appears; only camera-visible/gameplay-required interior spaces need full detail.
- SC-03: stair/exit/road/parking route and a bicycle placeholder.

The complete city, school campus, detailed classroom, final character rig and long-route gameplay are out of scope for this first milestone.

## Safety and migration

- Keep legacy Blender masters/variants and prior Godot test projects untouched until migration has been verified and cleanup is explicitly approved.
- Do not bulk-copy old files into the new project.
- Do not commit credentials, keystores, export secrets, local caches, generated exports or personal-machine absolute paths.
- Keep private story and character documentation in Notion unless the repository owner explicitly approves publication.
