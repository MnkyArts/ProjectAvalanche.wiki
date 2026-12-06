# Skies, Lighting and Shaders

A package can give the mountains a sky of its own, change the game's lighting and post-processing presets, change the
particles, and plug small shader functions (hooks) into the game's object, sky and rider shaders.

## Skies: `sky.toml`

A lighting preset names the sky it draws; the game's own is `ava:sky/scattering`. Add a sky and point a preset at it:

```toml
[add]
"sky/dusk" = "skies/dusk.toml"      # or an .hdr / .exr / .ktx2 / .dds file alone
[patch]
"ssx:lighting/day_sunny_lighting" = "lighting/day_sunny.toml"   # sky = "<package>:sky/dusk"
```

| Key | Type | Default | What |
|---|---|---|---|
| `type` | `"cubemap"` or `"dome"` | | |
| `equirect` | path | | a cubemap from an equirectangular Radiance HDR (`.hdr`) or OpenEXR (`.exr`) image |
| `cube` | path | | a cubemap from a KTX2 or DDS cube |
| `faces` | 6 paths | | a cubemap from six pictures: +X, −X, +Y, −Y, +Z, −Z |
| `color` | `"srgb"` or `"linear"` | `"srgb"` | how 8-bit faces are read (float images are linear) |
| `face_size` | integer | a quarter of the image's width | an equirectangular image's cube face size |
| `tint` | 3 numbers | `[1, 1, 1]` | linear multiplier |
| `exposure` | number | 1 | the game's sky is about 1 to 20 in these units |
| `rotation` | degrees | 0 | about the world's up axis |
| `sun` | boolean | `true` | the game's sun or moon and its glare over the sky |
| `clouds` | boolean | `false` | the game's cloud layer over the sky |
| `midground` | boolean | `true` | the game's distant mountains in front of it |
| `reflection` | boolean | `false` | the materials' reflections from this sky |
| `model`, `material` | ids | | a dome: a glTF model drawn around the camera, with a material of the `sky` family |

A cubemap takes exactly one of `equirect`, `cube` or `faces`. An equirectangular image's centre column looks along +Z
and its top row up.

**Caps.** A file 256 MiB; an equirectangular image 8 192 a side; faces 2 048; 512 MiB decoded in all. A sky that
fails falls back to the game's, with the reason in the log and on the `--mod-dev` overlay.

**The `sky` material family** (for a dome): `effect = "sky_dome"`, texture `skyTexture`, parameters `skyTile`
(default `[1, 1]`), `tint` (default `[1, 1, 1]`), `exposure` (default 1).

## Lighting presets: `lighting.toml`

The game's 39 presets are `ssx:lighting/<name>` (`content ids --kind lighting`; `content export` writes one whole). A
patch names only the fields it changes: numbers, four numbers for vectors, texture ids for textures
(`cloudDensityTexture`, `cloudDensityNormalTexture`, `dirLightTexture`, `reflectCubeTexture`), and the port's `sky`.
A field the game has no name for is written as its key, `"0x1234abcd" = 3.0`.

An `[override]` is the whole preset: a field it leaves out reads as 0 (`mod check` warns with the count).

**Simulation fields.** `dirLight_Direction`, `dirLight_Offset`, `isNightCondition` and `headLampScaleFactor` are read
by the ride itself (the shade, night, the head lamp): a package that sets one changes the simulation, as a
[data patch](Data-Patches#simulation-and-servers) does. `mod check` notes them.

## Post-processing: `postfx.toml`

The game's 70 presets are `ssx:postfx/<name>`. A patch changes their numbers (`bloom_blur_x = 2.0`), their colour
cube blends (`[[colour_cubes]]`), or replaces the colour cube with a picture of your own:

```toml
cube = "my-look:postfx/teal"     # [add] "postfx/teal" = "postfx/teal.png"
```

The cube picture is an 8-bit RGB or RGBA PNG of exactly 1 024 × 32: 32 slices of 32 × 32 side by side, slice `b` at
`x = 32 · b`, red along x, green along y. `content export ssx:postfx/<name>` writes a preset's cube in that layout, a
starting point to recolour in a paint program.

## Particles: `particles.toml`

The game's 135 particle systems are `ssx:particles/fx/lynx/<name>`, and the board's snow spray tables
`ssx:particles/snowspray/base_snowspray` and `…/lod_snowspray`. A system is its effects, groups and actions with
their parameters (export one to see its whole structure); a spray table names, per slot, the system and effect it
plays:

```toml
# a patch of ssx:particles/snowspray/base_snowspray
[snow.carve]
particles = "my-fx:particles/sparks"
effect = "fx_spray_carve"
```

Caps: 16 effects, 64 groups an effect, 256 actions a group, 1 024 parameters an action. An action's class must be one
of the game's particle actions.

## Shader hooks

A hook is a small WGSL file whose functions run inside one of the game's shaders. The game keeps everything else:
the pipeline, the textures, the lighting, the fog.

| Family | Where | Named by |
|---|---|---|
| object | the track objects and your models | `material.toml` `shader = "shaders/x.wgsl"` |
| sky | a sky dome | the dome's `material.toml` |
| character | the riders' worn items | a [look](Item-Looks)'s `hook` |

Declare every shader file:

```toml
[shaders]
files = ["shaders/*.wgsl"]
```

The launcher's Mods page then says the package "contains GPU code". A shader file that is not declared, or GPU code
that is not WGSL, is an error; **servers refuse packages with shaders**: hooks are for client mods.

### The object family

```wgsl
fn surface(input: SurfaceIn, base: Surface, diffuse: texture_2d<f32>, diffuse_sampler: sampler,
           normal_map: texture_2d<f32>, specular_map: texture_2d<f32>, map_sampler: sampler) -> Surface
fn vertex_offset(input: VertexIn) -> vec3<f32>    // world space, added before the projection
```

Both are optional. `surface` runs after the material's texture reads and before its alpha test and lighting.

| `SurfaceIn` | | `Surface` | |
|---|---|---|---|
| `uv`, `uv_b` | UV 0 and UV 1 | `base_color` | the diffuse texel, raw (the game squares it); `a` the alpha test's value and glow mask |
| `world_position`, `world_normal` | world space | `normal_xy` | the normal map's x, y (0.5, 0.5 is the vertex normal) |
| `to_eye` | unit vector to the eye | `specular` | the specular map's value |
| `time` | seconds of the shader clock | `emission` | added to the lit colour before the fog |

`VertexIn` is `{ position, normal, uv, time }`.

### The sky family

```wgsl
fn surface(input: SurfaceIn, base: Surface, sky_texture: texture_2d<f32>, sky_sampler: sampler) -> Surface
fn vertex_offset(input: VertexIn) -> vec3<f32>
```

`SurfaceIn` is `{ direction, uv, sun_direction, time }`; `Surface` is `{ color }`, linear, before the material's tint
and exposure.

A working hook of the family to start your own from (the dome's colour brightened towards the sun):

```wgsl
// A shader hook of the sky dome family, a package's own from a copy of this one: WGSL, no bindings, no entry points;
// `for` loops with a constant bound only. Named by the dome's material.toml: `shader = "shaders/<this file>"`.
// Types (SurfaceIn, Surface, VertexIn): https://github.com/MnkyArts/ProjectAvalanche/wiki/Skies-Lighting-and-Shaders

// the dome's colour: the texture as it came, brightened towards the sun
fn surface(input: SurfaceIn, base: Surface, sky_texture: texture_2d<f32>, sky_sampler: sampler) -> Surface {
    var out = base;
    let toward_sun = max(dot(input.direction, input.sun_direction), 0.0);
    out.color = base.color * (1.0 + 0.5 * pow(toward_sun, 8.0));
    return out;
}
```

### The character family

```wgsl
fn surface(input: SurfaceIn, base: Surface, look: Look, diffuse: texture_2d<f32>, diffuse_sampler: sampler,
           normal_map: texture_2d<f32>, specular_map: texture_2d<f32>, part_mask: texture_2d<f32>,
           map_sampler: sampler) -> Surface
fn vertex_offset(input: VertexIn) -> vec3<f32>
```

`SurfaceIn` is the object family's plus `slot` (the worn slot: 0 head … 15 snowboard, 16 none) and `effect` (0 body,
1 hair, 2 eye, 3 apparel, 4 board, 5 wingsuit, 6 secondary). `Surface` is the object family's with `specular` as three
numbers, plus `specular_intensity`, `eccentricity`, `rim`, `glow` and `glow_mult`. A [look](Item-Looks)'s `hook` names the file (and a rider's
`material.toml` its `shader`). `look` is the worn item's look; entry 0 is the whole material, entries 1 to 8 the parts
its mask names:

| `Look` field | What |
|---|---|
| `info` | x the parts the look sets (0 to 8), y 1 when the material has a part mask, z the slot |
| `colour[k]` | the colour as a diffuse texel (raw; the game squares it), a 1 when set |
| `finish[k]` | specular intensity, eccentricity, rim, w 1 when set |
| `glow[k]` | the glow's colour × intensity, w its flags: 1 set, 2 shown always, 4 multiplied by the albedo |

The hook the game draws a look with, when the look names none, is this one. Copy it as the start of your own:

```wgsl
// A shader hook of the character family (the hook the game draws a look with when the look names none; a package
// starts its own from a copy). WGSL, no bindings, no entry points; `for` loops with a constant bound only. A look names
// a hook as `look.set(slot, {hook = "shaders/<this file>", …})`, a character material.toml as
// `shader = "shaders/<this file>"`; `[shaders]` in resource.toml declares the file. The types (SurfaceIn, Surface,
// Look, VertexIn) are the family's: https://github.com/MnkyArts/ProjectAvalanche/wiki/Skies-Lighting-and-Shaders
//
// This one draws the look: the whole material's entry, then the part its mask names over it. A mask texel's red
// channel names the part: 0 none, 32 part 1, 64 part 2, … 224 part 7, 255 part 8 (the nearest of these), read texel by
// texel (no filtering across a part's edge). A colour keeps the texel's shading (a mid grey texel takes the colour as
// it is), a finish replaces the specular intensity, eccentricity and rim, a part's glow is drawn over the whole part
// (and stops its alpha kill, as the effects' glowEnable does).

// the part (1 to 8) the mask names at `uv`, 0 for none (UVs clamped, as the effects' samplers address)
fn part_at(part_mask: texture_2d<f32>, uv: vec2<f32>) -> u32 {
    let size = vec2<f32>(textureDimensions(part_mask, 0));
    let texel = vec2<i32>(min(floor(clamp(uv, vec2<f32>(0.0), vec2<f32>(1.0)) * size), size - 1.0));
    let red = textureLoad(part_mask, texel, 0).r * 255.0;
    return u32(clamp(round(red / 32.0), 0.0, 8.0));
}

// entry `k` of the look over `s` (entry 0 the whole material, its glow masked by the texel's alpha as the effects'
// glow; a part's glow over the whole part)
fn apply(s: Surface, look: Look, k: u32) -> Surface {
    var out = s;
    let colour = look.colour[k];
    if colour.a > 0.5 {
        let shade = 2.0 * dot(s.base_color.rgb, vec3<f32>(0.299, 0.587, 0.114));
        out.base_color = vec4<f32>(saturate(colour.rgb * shade), s.base_color.a);
    }
    let finish = look.finish[k];
    if finish.w > 0.5 {
        out.specular_intensity = finish.x;
        out.eccentricity = finish.y;
        out.rim = finish.z;
    }
    // the glow's flags: 1 set, 2 shown always, 4 multiplied by the albedo
    let glow = look.glow[k];
    let flags = u32(round(glow.w));
    if (flags & 1u) != 0u {
        out.glow = vec4<f32>(glow.rgb, select(0.0, 1.0, (flags & 4u) != 0u));
        if (flags & 2u) != 0u {
            out.glow_mult = 1.0;
        }
        if k > 0u {
            out.base_color.a = 1.0;
        }
    }
    return out;
}

fn surface(
    input: SurfaceIn,
    base: Surface,
    look: Look,
    diffuse: texture_2d<f32>,
    diffuse_sampler: sampler,
    normal_map: texture_2d<f32>,
    specular_map: texture_2d<f32>,
    part_mask: texture_2d<f32>,
    map_sampler: sampler,
) -> Surface {
    var out = apply(base, look, 0u);
    if look.info.y > 0.5 {
        let part = part_at(part_mask, input.uv);
        if part > 0u && f32(part) <= look.info.x {
            out = apply(out, look, part);
        }
    }
    return out;
}

// the vertex: no offset
fn vertex_offset(input: VertexIn) -> vec3<f32> {
    return vec3<f32>(0.0);
}
```

### What a hook may do

A hook is checked before the game uses it, at `mod check` and at load, and refused with its reason:

- valid WGSL, at most 64 KiB; no bindings, no entry points, no directives (`enable`, `requires`, `diagnostic`);
- it names nothing outside itself: no global, binding or function of the game's shader;
- loops only as counted `for` loops with constant bounds, at most 256 passes each; no recursion;
- at most 32 768 scalar operations, 64 texture reads and 2 048 bytes of function memory per run (`mod check` prints
  each function's worst case).

A hook refused at load leaves the material's own shader, with the reason in the log.

## Example: a dusk sky and glowing wood

`ssx-assets mod new dusk-glow --template sky` makes the sky (six gradient faces it paints itself) and the lighting
patch; the shader template's material and hook are added to the same package.

```text
dusk-glow/
  resource.toml
  skies/dusk.toml
  skies/px.png … skies/nz.png   (the template's six faces)
  lighting/day_sunny.toml
  materials/glow_wood.toml
  shaders/glow.wgsl
```

<!-- file: dusk-glow/resource.toml -->
```toml
[resource]
name = "dusk-glow"
version = "1.0.0"
title = "Dusk Glow"
authors = ["Your Name"]
description = "A dusk sky on sunny days, and chalet walls that glow."
api = 1
type = "mod"

[add]
"sky/dusk" = "skies/dusk.toml"
"material/glow_wood" = "materials/glow_wood.toml"

[patch]
"ssx:lighting/day_sunny_lighting" = "lighting/day_sunny.toml"

# Draw the material in place of a chalet wall material of the game.
[override]
"ssx:material/chalet_wood_c_mat" = "materials/glow_wood.toml"

# GPU code: declared, so the Mods page says "contains GPU code".
[shaders]
files = ["shaders/*.wgsl"]
```

<!-- file: dusk-glow/skies/dusk.toml -->
```toml
# A cubemap sky. Faces +X, -X, +Y, -Y, +Z, -Z.
type = "cubemap"
faces = ["skies/px.png", "skies/nx.png", "skies/py.png", "skies/ny.png", "skies/pz.png", "skies/nz.png"]
# how 8-bit faces are read: srgb (what image tools write) or linear
color = "srgb"
# linear multiplier and factor (the game's sky is about 1 to 20 in these units)
tint = [1.0, 1.0, 1.0]
exposure = 6.0
# degrees about the world's up axis
rotation = 0.0
# the game's sun (disc, moon or sun texture, glare), clouds and mid-ground mountains over the sky
sun = true
clouds = false
midground = true
# the materials' reflection cube from this sky (in place of the preset's)
reflection = false
```

<!-- file: dusk-glow/lighting/day_sunny.toml -->
```toml
# A patch of the game's sunny day preset: only the fields given change.
sky = "dusk-glow:sky/dusk"
rampIntensity = 1.4
fog_color = [0.55, 0.6, 0.75, 1.0]
```

<!-- file: dusk-glow/materials/glow_wood.toml -->
```toml
# An object material with a shader hook.
family = "object"
effect = "object_default"
# the hook module: its `surface` and `vertex_offset` (both optional) run inside the family's shader
shader = "shaders/glow.wgsl"

[textures]
diffuseTexture = "ssx:texture/worlds/textures/chalet_wood_a_diff"
normalTexture = "ssx:texture/worlds/textures/chalet_wood_a_norm"

[parameters]
diffuseTile = [1.0, 1.0]
normalTile = [1.0, 1.0]
specularIntensity = 0.3
```

<!-- file: dusk-glow/shaders/glow.wgsl -->
```wgsl
// A shader hook of the object family (`mod new --template shader`): WGSL, no bindings, no entry points; `for` loops
// with a constant bound only. Named by a material.toml: `shader = "shaders/<this file>"`.
// The types (SurfaceIn, Surface, VertexIn) are the family's: see the wiki's Skies, Lighting and Shaders page.

const GLOW: vec3<f32> = vec3<f32>(0.2, 0.6, 1.0);

// the surface: here the diffuse tinted by a slow pulse along the world x axis, and a glow on its bright texels
fn surface(
    input: SurfaceIn,
    base: Surface,
    diffuse: texture_2d<f32>,
    diffuse_sampler: sampler,
    normal_map: texture_2d<f32>,
    specular_map: texture_2d<f32>,
    map_sampler: sampler,
) -> Surface {
    var out = base;
    let pulse = 0.5 + 0.5 * sin(input.time * 2.0 + input.world_position.x * 0.25);
    out.emission = GLOW * pulse * smoothstep(0.6, 0.9, base.base_color.g);
    return out;
}

// the vertex: no offset
fn vertex_offset(input: VertexIn) -> vec3<f32> {
    return vec3<f32>(0.0);
}
```

**What you see.** On a drop lit by the sunny day preset the sky is your six faces, a dusk from deep red overhead to
orange at the horizon, with the game's sun and mid-ground mountains over it. Every building of the kind
`chalet_wood_c` wears the wood of `chalet_wood_a`, and its bright parts (the snow on its roofs) pulse with a blue glow.
The game's log:

```text
content: ssx:lighting/day_sunny_lighting: the lighting preset from ssx, patched by dusk-glow
shader hook shaders/glow.wgsl: composed, validated and analysed for 488 def sets (472 distinct) on this device; as composed: object family hooks, surface: at most 57 scalar operations, 0 texture reads, 160 bytes of function memory; vertex_offset: at most 6 scalar operations, 0 texture reads, 48 bytes of function memory; the entry points' function memory at most 2088 bytes
```

`ssx-assets mod check dusk-glow` prints:

```text
dusk-glow/resource.toml:22:1: note: the package contains GPU code ([shaders]): a client mod only — servers refuse it, the Mods page marks it
dusk-glow/shaders/glow.wgsl: note: accepted: object family hooks, surface: at most 57 scalar operations, 0 texture reads, 160 bytes of function memory; vertex_offset: at most 6 scalar operations, 0 texture reads, 48 bytes of function memory
dusk-glow/shaders/glow.wgsl: note: composed with the object family and validated for 37793 def sets on all features (34262 distinct; 2050 that Bevy 0.20's own module cannot compose either)
dusk-glow/shaders/glow.wgsl: note: as composed with the object family on all features (the module that runs): object family hooks, surface: at most 57 scalar operations, 0 texture reads, 160 bytes of function memory; vertex_offset: at most 6 scalar operations, 0 texture reads, 48 bytes of function memory; the entry points' function memory at most 2120 bytes of WGSL's 8192
dusk-glow/shaders/glow.wgsl: note: composed with the object family and validated for 37789 def sets on required features, downlevel limits (34268 distinct; 2050 that Bevy 0.20's own module cannot compose either)
dusk-glow/shaders/glow.wgsl: note: as composed with the object family on required features, downlevel limits (the module that runs): object family hooks, surface: at most 57 scalar operations, 0 texture reads, 160 bytes of function memory; vertex_offset: at most 6 scalar operations, 0 texture reads, 48 bytes of function memory; the entry points' function memory at most 2120 bytes of WGSL's 8192
dusk-glow/shaders/glow.wgsl:8:1: note: as a look's hook (the character family): `surface` must be `fn surface(input: SurfaceIn, base: Surface, look: Look, diffuse: texture_2d<f32>, diffuse_sampler: sampler, normal_map: texture_2d<f32>, specular_map: texture_2d<f32>, part_mask: texture_2d<f32>, map_sampler: sampler) -> Surface`
dusk-glow/skies/dusk.toml: note: a cubemap sky: faces 64², 7 levels, 393192 bytes decoded
check: 0 errors, 0 warnings, 8 notes; 11 files compared with the disc's and the exports' hashes (0 below 64 bytes not compared)
```

### Variations

- **A photo sky:** `type = "cubemap"` with `equirect = "skies/my_panorama.hdr"`.
- **Clouds over your sky:** `clouds = true`.
- **Waving flags:** a `vertex_offset` that returns `vec3(sin(input.time + input.position.x) * 0.1, 0.0, 0.0)`.
- **Night everywhere:** patch more presets (`content ids --kind lighting`) with the same `sky`.

## Next

- [Textures and Models](Textures-and-Models): materials and objects.
- [Item Looks](Item-Looks): the character family's hook.
