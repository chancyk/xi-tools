# xi zone export

Export an FFXI **zone** (static area geometry) to a self-contained `.glb` and a
texture-embedded `.fbx`, with every object instanced and placed in world space.

```bash
uv run xi zone export <dat> [--fbx] [--no-sky] [--no-vfx] [--objects] [--collision] [--json] [--right-handed] [--lift-decals] [--base] [--raw] [--alpha-scale N]
uv run xi zone export ROM/1/41            # Lower Jeuno
# A zone for a game engine (Godot/Unreal), collision + metadata + decal lift:
uv run xi zone export ROM/0/123 --right-handed --collision --json --lift-decals
```

`<dat>` may be a ROM-relative spec like `ROM/1/41` (resolved against `FFXI_DIR`).
Output goes to `exports/zone/<rom path>/<stem>/`.

Zones are a different format from entity models (no skeleton); see
[../mesh/export.md](../mesh/export.md) for character/object models.

## What it does

1. **Decrypts** the encrypted mesh chunks (`0x2E` ZoneMesh) and the placement
   table (`0x1C` ZoneDef) — two different encryption schemes, keyed off tables
   read automatically from `FFXiMain.dll`.
2. Parses each chunk's static geometry (positions, normals, UVs, per-chunk
   texture) and the `0x20` zone textures.
3. Reads the **placement table**: every placed object is a record of
   `mesh id + position + rotation + scale`, so one mesh can be instanced many
   times (e.g. a wall segment repeated along a street).
4. Emits **one glTF mesh per unique chunk** and **one node per placement** (with
   the object's transform), so in the DCC you get the zone laid out correctly,
   each instance a named object whose transform you can read.

## Options

| Flag | Effect |
|------|--------|
| `--fbx` | Also export a texture-embedded `.fbx` via Blender (for editors like C4D that can't open `.glb`). Import always expects `.glb`. |
| `--no-sky` | Omit the skybox/celestial chunks (sun, moon, stars, clouds). |
| `--no-vfx` | Omit every **unplaced** (non-world) mesh — any `0x2E` mesh with no `0x1C` placement that isn't sky. Covers effect-placed VFX (water jets, light glows, `lcut`/`lightstp`, prop generators) **and** dead/unreferenced geometry the client never renders (`cyst`, `sh-u`). Combine with `--no-sky` to leave only placed world geometry (empty `unplaced_skybox` node). |
| `--objects` | Export **each mesh as its own file** — `<meshname>.glb` (and `<meshname>.fbx` with `--fbx`) into a `<stem>_objects/` subfolder, instead of one combined zone file. Each object is emitted in local space at the origin (its raw geometry) with textures embedded, oriented by the same `ffxi_root_correction` node. Honors `--no-sky`/`--no-vfx` for which meshes are written. **Note:** with `--fbx` this spawns Blender once per object, so a full zone (100s of meshes) takes a while. |
| `--collision` | Also dump the **player-collision mesh** (the `0x1C` MZB triangle soup) to `<stem>.collision.obj` + `.mtl` + `.collision.json`. Same frame as the `.glb` so it overlays. See [collision.md](collision.md). |
| `--json` | Also write `<stem>.zone.json`: every placement (TRS, LOD radii, links), mesh and texture lists, weather and its ambient-sound refs, companion DATs, sub-areas, and the whole `0x36` trigger-volume section as `trigger_volumes` with the zone lines repeated as `zone_lines` — each trigger carrying the decoded `dest_zone_id`/`dest_zone_name`, each entrance marker being the arrival point for the line before it (see [subareas.md](subareas.md)). |
| `--right-handed` | Bake the FFXI→glTF handedness flip into a single 180° rotation about Z (no negative node-scale), so game engines that drop non-uniform/negative node scale (Godot, Unreal) get the un-mirrored layout with collision and lighting intact. Use this for any engine target; DCC viewers can omit it. See [format.md](format.md). |
| `--lift-decals` | Push each blend-detail (`*_alpha`) surface 1.5 cm out along its vertex normals so it clears the coplanar opaque base it duplicates. See [Blend-detail decals](#blend-detail-decals---lift-decals) below. |
| `--base` | Export from the pristine original instead of your edited DAT — handy to regenerate a clean model after edits. |
| `--raw` | Omit the orientation-correction node (raw FFXI coords). View-only — a raw export is not meant to be re-imported. |
| `--alpha-scale N` | Multiply texture alpha by `N` (clamped to 255) before writing the PNGs. **Default `2.0`** — see below. Pass `1.0` for the raw FFXI alpha, or higher to force more opacity. |

## Texture opacity (`--alpha-scale`)

FFXI stores texture alpha at **half scale**: `0x80` (128), not `0xFF`, means fully
opaque. The game (and xim) double it at draw time — the shaders compute
`4·vColor.a·tex.a`, and the neutral vertex alpha `vColor.a` is `0x80`, a net **×2**
on the texture alpha. A standalone exported PNG has no shader, so opaque texels
would read as **~50% transparent** in Blender/C4D/etc.

The exporter bakes the same ×2 into the PNG by default, so opaque texels come out
opaque while real cutouts (alpha 0) and gradients scale proportionally — matching
the in-game look. Pass `--alpha-scale 1.0` to keep the raw (faint) FFXI alpha.

## Blend-detail decals (`--lift-decals`)

Many zones ship a **blend-detail decal** over their terrain: a second, translucent
surface over a hill or path (exported as the `*_alpha` / glTF `BLEND` materials)
laid exactly on top of the opaque base to add a darker detail pass. Measured on
North Gustaberg the overlapping triangles sit at **0.0 m vertex delta, 49,490
duplicate triangles zone-wide**. Coplanar at equal depth, the GPU cannot decide
which surface wins per pixel, and the choice flips as the camera moves, so the
hills z-fight.

The positions are duplicated; the rest is not. Across the GLB's 205 unique
meshes, 3,522 of 6,519 decal triangles (54%) match a base triangle's positions
exactly — but 1,778 of those sample a *different* texture than the base under
them, and 3,460 of the 3,522 carry unrelated UVs, with base and `_alpha` sharing
one glTF texture index. So the decal is a real second detail pass rather than a
redundant copy: dropping it loses detail, and merging it into the base would
need a per-mesh UV re-atlas, not an offline image blend.

**A decal's vertex alpha is its fade, and is exported as such.** `COLOR_0` alpha
is pinned to 1.0 on an opaque base — the texture already carries the
(`scale_alpha`'d) cutout, and folding doubled vertex alpha in would punch holes
wherever a vert is low — but a `BLEND` decal's vertex alpha is not a cutout: it
is the weight the client fades the detail pass with. Pinning it made the decals
draw full strength edge to edge, as hard-edged opaque quads over the ground.
Measured on North Gustaberg (half scale, so 0.5 is opaque):

| mesh | base | decal |
|---|---|---|
| `yama03_m` | 1.00 flat | 0.00 – 0.49, mean 0.30 |
| `miti02_m` | 0.50 – 1.00 | 0.00 – 0.50, mean 0.24 |
| `mawari01_m` | 0.50 flat | 0.00 – 0.49, mean 0.24 |

Every base is >= 0.5 and stays opaque through the doubling; every decal ramps
from 0. `build_glb` therefore writes `min(1, a * 2)` for `BLEND` surfaces and
keeps 1.0 for the rest.

`--lift-decals` pushes every such surface `DECAL_GROW = 0.015` m (1.5 cm, asserted
— tuned by eye, not decoded) out along its own (re-normalised) vertex normals, so
it clears the base in the geometry itself. The base keeps its exact vertices. This
is **off by default**: it perturbs the mesh, and a DCC round-trip through
`zone import` should see the untouched geometry. It is baked into the `.glb`
(not a material flag), so the fix rides along for every consumer — Blender, Unreal,
and Godot's Forward+ renderer, where 1.5 cm cleanly resolves the depth test.

**1.5 cm is enough on a low-precision depth buffer too.** This was doubted for a
while — the web demo's ground showed dark patches under Godot's
**Compatibility / WebGL2** renderer, which read as the lift being too small for a
24-bit integer depth buffer over a wide near/far range. It was not: painting the
decals flat red under `godot --rendering-method gl_compatibility` draws crisp
solid polygons, the same as Forward+, so the decals were clearing the base on
both. The patches were shadow-map acne on the demo's own directional light,
which the lift merely made visible by moving the decal to the other side of the
bias. See the root `README.md` → **The two renderers** for the elimination chain
and the fix (the zone draws unlit, as the client draws it).

## Skybox vs placed geometry

Skybox/celestial meshes are **not** in the placement table — the engine wraps
them around the camera at runtime — so they're stored at the origin. The exporter
groups them under an `unplaced_skybox` node (hide it, or use `--no-sky`). All
placed world geometry sits under its real transforms.

The same `unplaced_skybox` node also catches every other **unplaced** mesh — any
`0x2E` mesh with no `0x1C` placement. These are never positioned world geometry;
they're one of: effect-placed VFX (water jets, light glows, prop generators like
`rnp*`, `lcut`, `lightstp`, the `lowsea` ocean — positioned solely by a `0x05`
generator) or dead/unreferenced geometry the client never renders (`cyst`, `sh-u`).
Use `--no-vfx` to drop all of them; add `--no-sky` to also drop the sky, leaving an
empty `unplaced_skybox` node and only your placed world geometry.

## Per-object export (`--objects`)

Instead of one combined zone file, `--objects` writes **one file per mesh** into a
`<stem>_objects/` subfolder — e.g. `t_obj05.glb`, `tower_a1.glb` (and `.fbx` too
with `--fbx`). Each object is emitted in **local space at the origin** (its raw
geometry, not its world placements), textures embedded, oriented by the same
`ffxi_root_correction` node as the full export. This is the way to pull a zone's
props out as a reusable asset library.

```bash
# Every placed world object as its own fbx (sky + vfx pruned)
uv run xi zone export ROM/1/41 --objects --fbx --no-sky --no-vfx
#   -> exports/zone/.../41_objects/t_obj05.fbx, tower_a1.fbx, ...
```

`--no-sky` / `--no-vfx` decide which meshes are written (same filtering as the
combined export). With `--fbx`, Blender is spawned once per object, so a full zone
(100s of meshes) takes a while — progress prints per object.

## Requirements & limits

- Needs `FFXiMain.dll` at `FFXI_DIR` (the decryption key tables are read from it).
- Needs Blender (`BLENDER_PATH`) for the `--fbx` step; omit `--fbx` to skip it.
- LOD: objects with `_l`/`_m`/`_h` ids resolve to the highest-detail mesh.
- Vertex colours (FFXI baked lighting) are written as `COLOR_0`, with the
  FFXI ×2 modulate folded in.

Re-importing an edited GLB back into the DAT is done via `xi zone import` (placements, mesh-merge) and `xi object import` (individual objects). See [import.md](import.md).

## Format reference

Mesh + texture binary, the two decryption schemes, and the ZoneDef placement
record layout: [format.md](format.md).
