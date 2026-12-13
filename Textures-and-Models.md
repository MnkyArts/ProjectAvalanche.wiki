# Textures and Models

Textures, 3-D models, materials and game objects can be replaced by id or added under your package's namespace.
Riders, gear and boards have their own page ([Riders, Gear and Boards](Riders-Gear-and-Boards)), skies and lighting
too ([Skies, Lighting and Shaders](Skies-Lighting-and-Shaders)).

## Textures

```toml
[override]
"ssx:texture/character/textures/custom_0064_board_b0_diffuse" = "textures/my_board.png"
[add]
"texture/stripes" = "textures/stripes.png"    # first-mod:texture/stripes
```

`ssx-assets content ids --kind texture` lists the game's texture ids.

| Format | Extensions | Takes |
|---|---|---|
| PNG | `.png` | every colour type and depth (16-bit rounded to 8), interlaced; an APNG's first frame |
| JPEG | `.jpg`, `.jpeg` | baseline and progressive, grey, colour, CMYK |
| KTX2 | `.ktx2` | BC1 to BC5, BC7, 8-bit RGBA and its orders; planes and cube maps with mipmaps; levels plain, Zstandard or zlib. Not Basis Universal, ETC, ASTC, BC6H |
| DDS | `.dds` | BC1 to BC5 (DXT1 to DXT5), BC7, 8-bit formats; planes and whole cube maps with mipmaps |

**Limits.** At most 4 096 × 4 096 at level 0, 256 MiB as a file and 256 MiB decoded (with mipmaps). The extension
must match the file's content (`named .png, but its content is JPEG`). Colours are used as stored: no colour profile
or gamma is applied.

**A replacement keeps the game's mapping**: paint in the layout of the original (export it with
`ssx-assets content export <id>` as a guide). The shape must be the use's: a cube map for a cube map, a plane for a
plane.

**`textures.toml`** in a folder says how the game should read its pictures, one table per file name:

```toml
["rock_n.png"]
kind = "normal"     # color | normal | data
```

| `kind` | Use |
|---|---|
| `color` | colour pictures (the default where the game samples colour) |
| `normal` | the game's two-channel normal maps: X in red, Y in green (the default where the game samples one) |
| `data` | anything else read raw: masks, three-channel normal maps the game reads as RGB |

**A broken texture falls back.** A texture that fails to decode or does not fit its use is passed over for the next
package down, or the game's, with the reason in the log:
`content: <id> from <package> not used: <why>; ssx is used instead`.

## Models

A model is a glTF 2.0 file: one `.glb`, or a `.gltf` whose buffers and images are files of your package beside it.

```toml
[add]
"model/prop" = "models/prop.glb"
```

| Rule | |
|---|---|
| Primitives | triangles, strips and fans; not points or lines |
| Attributes read | positions, normals, tangents, texture coordinates (materials sample UV 0), `COLOR_0` |
| Vertex colours | green is the ambient occlusion (1 open), blue the snow cover (0.5 neutral) |
| Normals, tangents | missing normals are flat; missing tangents are made (MikkTSpace) |
| Images | PNG or JPEG, from a buffer or a file, on UV 0 |
| Not read | skins (but see riders), morph targets, cameras, lights, optional extensions (each a note); a required extension (Draco, meshopt, KTX2 textures) is an error |
| Caps | a file 256 MiB; the JSON 16 MiB; 1 048 576 vertices a primitive; 4 194 304 vertices and triangles a model; 8 LODs; coordinates within ±1 000 000 m |

**LODs.** A mesh node whose name ends in `_lod1` … `_lod99` belongs to that level of detail; the others are LOD 0.
LODs must be contiguous, and LOD 0 must have a mesh.

**Collision.** Every mesh below a node named `collision` is collision, not drawn. Each one needs the custom property
`ava_surface` (in Blender: Object or Mesh or Material properties, exported as glTF `extras`), and may have `ava_group`:

| `ava_surface` | | `ava_group` | |
|---|---|---|---|
| `rock`, `ice`, `wood`, `metal`, `concrete`, `metal_hollow` | the surface | `0` (default) | solid, ridable |
| the same with `_snow` (`rock_snow` …) | snow-covered | `2` | a rail you grind |
| `powder` | powder | `1`, `11` | not ridden on |

`snow` and `packed` are for maps' terrain, not objects. Collision built from a package is rebuilt at the next level
start, never in the middle of a ride.

## Materials: `material.toml`

```toml
family = "object"
effect = "object_default"
[textures]
diffuseTexture = "box-rocks:texture/crate"
[parameters]
diffuseTile = [1.0, 1.0]
```

| Key | Type | What |
|---|---|---|
| `family` | `"object"`, `"foreground"`, `"sky"` | objects; the background mountains placed as objects; a sky dome |
| `effect` | string | object: `object_default`, `object_default_anim`, `object_alpha`, `object_alpha_anim`, `object_foliage`, `object_foliage_anim`, `object_advanced`, `object_texture_anim`, `object_shadow`; foreground: `terrain_foreground` |
| `technique` | `"prelight"`, `"forward"`, `"translucent"` | optional; `prelight` as most of the game's materials |
| `double_sided` | boolean | optional; both sides drawn |
| `shader` | a `.wgsl` path | optional; a shader hook ([Skies, Lighting and Shaders](Skies-Lighting-and-Shaders)) |
| `[textures]` | name = texture id | object: `diffuseTexture`, `normalTexture`, `specularTexture`, `scatterNormalMap`, `sparkleNormalMap`; foreground: `maskTexture`, `baseChannelTexture`, `redChannelTexture`, `greenChannelTexture`, `ambOcclusionTexture`, `normalTexture` |
| `[parameters]` | name = number or 2 to 4 numbers | object: `specularIntensity`, `specularEccentricity`, `glowEnable`, `glowIntensity`, the `snow…` parameters, `diffuseTile`, `normalTile`, `specularTile`, `snowFallDirection`; foreground: `snowBias`, the `…Tile`s and `aoTile` |

**A texture needs its tile.** The game multiplies a texture's coordinates by its tile (`diffuseTexture` by
`diffuseTile` …), and a tile left out is 0: the texture would show one texel everywhere. `mod check` refuses a
texture without its tile.

A glTF material with no `material.toml` is turned into an object material: OPAQUE as `object_default`, MASK and BLEND
as `object_alpha`; the base colour texture as `diffuseTexture` with tile 1; the normal map as `normalTexture`;
metallic and roughness as a shine.

## Game objects: `object.toml`

| Key | Type | What |
|---|---|---|
| `model` | a model id | the object's model: its LODs and its `collision` node; left out: an object that draws nothing |
| `lod_thresholds` | list, one per LOD | with a model, required: the screen size from which each LOD shows (`[0.4, 0.2, 0.05]`; 0 where the list is shorter) |
| `material` | a material id | optional: for parts whose glTF material is unbound and unnamed |
| `collision` | a model id or `"none"` | optional: another model's collision, or none |
| `controller` | an `ssx:script/…` id | optional: one of the game's own Lua controllers |
| `[materials]` | glTF material name = material id | binds the model's materials |
| `[audio]` | `type`, `sub_type` | optional: the audio object (`GenericObject`, `Rock` …) |
| `[rigid_body]` | all of `offset`, `axis`, `half_height`, `radius`, `fat`, `inv_mass`, `inv_inertia`, `max_speed`, `max_angular_speed`, `linear_damping`, `angular_damping`, `material` | optional: a dynamic cylinder for a controlled object |

**An object without a model** draws nothing: it has no `lod_thresholds`, `material` or `[materials]`, and no
collision (`collision` left out or `"none"`); its `controller`, `[audio]` and `[rigid_body]` work as for any object.
`content export` writes 280 of the game's 640 objects so, an `object.toml` without `model` and no `.glb`: 115 that
are only a trigger volume, and those whose model has no mesh on the disc. A game object's trigger volumes are not in
its `object.toml`: an `[override]` keeps the game's. An exported `object.toml` leaves out what a package cannot
name, with a comment saying so (one flare's sound type, which has a trailing space).

An `[override]` of a game object (`ssx:object/<name>`; `content ids --kind object`) draws yours in its place at every
placement on every track, with its collision. New placements of your own come with [maps](Making-a-Map).

## Example: boxes in place of a boulder

`ssx-assets mod new box-rocks --template prop` makes a 1 m box (with a wood collision box), its material and its
object; the `[override]` puts it in place of a boulder.

```text
box-rocks/
  resource.toml
  models/prop.glb          (the template's box)
  objects/prop.toml
  materials/prop.toml
  textures/textures.toml
```

<!-- file: box-rocks/resource.toml -->
```toml
[resource]
name = "box-rocks"
version = "1.0.0"
title = "Box Rocks"
authors = ["Your Name"]
description = "A wooden box wherever the mountains have a medium boulder."
api = 1
type = "mod"

[add]
"model/prop" = "models/prop.glb"
"material/prop" = "materials/prop.toml"
"object/prop" = "objects/prop.toml"

[override]
"ssx:object/rock_boulder_m_gameobject" = "objects/prop.toml"
```

<!-- file: box-rocks/objects/prop.toml -->
```toml
# A game object.
# The model: its LODs and, unless `collision` names another model or "none", its `collision` node.
model = "box-rocks:model/prop"
# LODThresholds, one per LOD, LOD 0 first: the screen-size metric from which a LOD shows (the disc's props use e.g.
# [0.4, 0.2, 0.05]; 0.02 is a common last one).
lod_thresholds = [0.02]
# collision = "none"
# For parts whose glTF material is not bound below and has no name: a material id.
# material = "box-rocks:material/prop"
# A controller script: one of the game's own Lua scripts by id (ssx:script/…).
# controller = "ssx:script/scripts/..."

# glTF material name = material id (a package's material.toml or a disc material, ssx:material/…). An unbound glTF
# material is mapped onto the object family by the port's rule.
[materials]
"prop" = "box-rocks:material/prop"

# The audio object's type and sub-type (the disc's props: GenericObject).
# [audio]
# type = "GenericObject"
# sub_type = "Rock"

# A dynamic cylinder for a controlled object (the marker flares'): all of these.
# [rigid_body]
# offset = [0.0, 0.5, 0.0]
# axis = [0.0, 1.0, 0.0]
# half_height = 0.5
# radius = 0.1
# fat = 0.0
# inv_mass = 1.0
# inv_inertia = [12.0, 12.0, 50.0]
# max_speed = 100.0
# max_angular_speed = 50.0
# linear_damping = 0.1
# angular_damping = 0.1
# material = [0.2, 0.2, 0.1]
```

<!-- file: box-rocks/materials/prop.toml -->
```toml
# A material of the object family.
family = "object"
# The game's effect: object_default, object_default_anim, object_alpha, object_alpha_anim, object_foliage,
# object_foliage_anim, object_advanced, object_texture_anim, object_shadow.
effect = "object_default"
# prelight (the default of the disc's materials), forward or translucent.
# technique = "prelight"
# Draw both sides whatever the effect's culling.
# double_sided = false

# The effect's textures by id: diffuseTexture, normalTexture, specularTexture (object_advanced also scatterNormalMap,
# sparkleNormalMap). A texture of this package: [add] "texture/<name>" = "textures/<file>".
[textures]
# diffuseTexture = "ssx:texture/worlds/textures/..."

# The effect's parameters: specularIntensity, specularEccentricity, glowEnable, glowIntensity, normalTile,
# specularTile, diffuseTile (vectors of 2 to 4 numbers), and object_advanced's snow parameters. A texture's tile
# multiplies its coordinates and is 0 when left out (one texel everywhere): set it with the texture.
[parameters]
specularIntensity = 0.2
specularEccentricity = 8.0
glowEnable = 0.0
glowIntensity = 0.0
# diffuseTile = [1.0, 1.0]
```

<!-- file: box-rocks/textures/textures.toml -->
```toml
# Settings for the image files of this folder, one table per file name (optional).
# kind = "color" | "normal" | "data": undeclared, a texture is sampled as the game samples the one it replaces
# (two-channel normal maps where the game's texture is one, raw colour channels elsewhere).
#
# ["rock_basalt_n.dds"]
# kind = "normal"
```

**What you see.** Wherever a track places that boulder, your box stands in its place, at the boulder's position,
turn and scale: where a slope had a group of big rocks, small pale boxes sit on the snow. The box's collision takes the
boulder's place too, so you hit the box as wood, not the rock. The game's log, on a track with these boulders:

```text
track objects: drawn from a package: ssx:object/rock_boulder_m_gameobject from box-rocks
```

`ssx-assets mod check box-rocks` prints:

```text
box-rocks/models/prop.glb: note: LOD 0: 1 parts, 24 vertices, 12 triangles; collision 12 triangles in 1 clusters
box-rocks/resource.toml: note: the tracks' package decisions measured on 6 tracks its overrides reach
box-rocks/resource.toml:16:1: note: ssx:object/rock_boulder_m_gameobject: drawn at the disc's placements; its collision, rigid body and controller are simulation content (a ride with this package is not the base game's)
check: 0 errors, 0 warnings, 3 notes; 5 files compared with the disc's and the exports' hashes (0 below 64 bytes not compared)
```

### Variations

- **A texture on the box:** add `"texture/crate" = "textures/crate.png"`, then in `materials/prop.toml`
  `diffuseTexture = "box-rocks:texture/crate"` and `diffuseTile = [1.0, 1.0]`.
- **Your own model:** export a `.glb` from Blender with `prop` as the material's name, `prop_lod1` for a coarser copy
  and a `collision` node with `ava_surface = "rock"`.
- **Shiny metal:** `specularIntensity = 0.8`, `specularEccentricity = 64.0`, collision `ava_surface = "metal"`.

## Next

- [Making a Map](Making-a-Map): your objects placed on a map of your own.
- [Skies, Lighting and Shaders](Skies-Lighting-and-Shaders).
- [Mod Limits](Mod-Limits).
