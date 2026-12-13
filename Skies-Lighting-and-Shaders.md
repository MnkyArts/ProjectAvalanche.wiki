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

**View fields.** On the presets where darkness or a whiteout is play — a night preset (`isNightCondition` set), and the
presets the game's scripts switch to in a whiteout or the survive fog (`whiteout_lighting`, `whiteout_pre_lighting`) —
the fields that decide what you can see of the course are *view* content: the light terms (`dirLight_Colour`,
`fill…`, `rim…`, `ramp…`, `globalLightingMult`, `globalSpecularColour`, `localLightsIntensity`,
`dirLightTextureUVScale`), the exposure and tone mapping (`dynamicExposure…`, `toneMapping…`), the shadows'
attenuations (`max…Attenuation`, `fillMaxShadowAttenuation`, `rimMaxShadowAttenuation`), the bloom (`bloom_threshold`,
`bloom_weight`), the fog (`fog_color`, `fog_data`) and the aerial perspective (the `atmos…` fields, not the sky's
`…Sky`). Brightening the night or lifting the whiteout would show what the game hides, so view content is treated like
simulation: on a server that allows only your mods' looks it is switched off ([Client Mods on
Servers](Client-Mods-on-Servers#what-changes-what-you-see)); alone, it is drawn and a result ridden with it is
recorded as one ridden with mods that change the game. On a day preset these fields are looks like any other.

## Post-processing: `postfx.toml`

The game's 70 presets are `ssx:postfx/<name>`. A patch changes their numbers (`bloom_blur_x = 2.0`), their colour
cube blends (`[[colour_cubes]]`), or replaces the colour cube with a picture of your own:

```toml
cube = "my-look:postfx/teal"     # [add] "postfx/teal" = "postfx/teal.png"
```

The cube picture is an 8-bit RGB or RGBA PNG of exactly 1 024 × 32: 32 slices of 32 × 32 side by side, slice `b` at
`x = 32 · b`, red along x, green along y. `content export ssx:postfx/<name>` writes a preset's cube in that layout, a
starting point to recolour in a paint program.

A preset's colour cube (`cube`, `colour_cubes`), its shader hook (`shader`), its `layer` and the pulse goggles' grid
(`topogrid_…`) are view content, as the night's lighting is (above); its bloom blur, vignette and motion blur are
looks.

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
| terrain | the slopes | a terrain `material.toml` in place of a game one |
| mid-ground | the distant mountains | a mid-ground `material.toml` in place of a game one |
| particles | snow spray, snowfall, sparks | `particles.toml` `shader` |
| post | the whole picture | `postfx.toml` `shader` |
| UI | the menus and the HUD | `resource.toml` `[shaders] ui` |
| ghost | the rival ghosts' holograms | a ghost `material.toml` in `ghost_character_mat`'s place |
| geotag | the geotags' spheres | a geotag `material.toml` in a geotag material's place |
| ribbon | the racers' trails | `resource.toml` `[shaders] ribbon` |
| globe | the front end's earth and its halo | a globe `material.toml` in `fe_globe_earth_mat`'s or `fe_globe_halo_mat`'s place |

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

A hook that defines `vertex_offset` can draw the rider's shape anywhere, a shell around the whole course in the dark
or in a whiteout, so it counts like a change to the ride: on a `presentation` server the riders' materials are drawn
without it ([Client Mods on Servers](Client-Mods-on-Servers#what-changes-what-you-see)), and a result ridden with it
alone is recorded as one ridden with mods that change the ride. A hook with `surface` only is a look and stays.

### The terrain family

```wgsl
fn surface(input: SurfaceIn, base: Surface, base_diffuse_1: texture_2d<f32>, base_normal_1: texture_2d<f32>,
           base_diffuse_2: texture_2d<f32>, base_normal_2: texture_2d<f32>, snow_normal: texture_2d_array<f32>,
           scatter_normal: texture_2d<f32>, terrain_sampler: sampler) -> Surface
```

A terrain material names the hook in a disc terrain material's place; its textures and numbers stay the disc's:

```toml
# resource.toml
[override]
"ssx:material/terrain_rock_rockies_mat" = "materials/ice_rock.toml"
```

```toml
# materials/ice_rock.toml
family = "terrain"
effect = "terrain_default"
shader = "shaders/ice.wgsl"
```

`surface` runs after the terrain has worked out its snow cover, colour and normal, and before its light, reflection,
sparkle and fog.

| `SurfaceIn` | | `Surface` | |
|---|---|---|---|
| `world_position`, `world_normal`, `to_eye` | world space | `albedo` | the colour (linear) |
| `snow_weights`, `snow_layers` | the four snow lanes' weights and layers (0 Windswept, 1 Crusty, 2 Wet, 3 Groomed, 4 Crud, 5 Powder, 7 none) | `specular` | the specular intensity |
| `coverage` | the snow cover, 0 rock to 1 snow | `normal` | world space, unit length |
| `base_blend` | rock surface 1 → 2 | `eccentricity` | the highlight's sharpness |
| `fade_snow`, `fade_base` | the game's distance fades | `emission` | added before the fog |
| `technique_set` | the face group's technique set (0 full … 3 simple) | | |
| `time` | seconds of the shader clock | | |

There is no vertex hook: the ground you see is the ground you ride. The snow tracks are part of the terrain: the
riders' tracks are in `base.normal` when your hook runs.

### The mid-ground family

```wgsl
fn surface(input: SurfaceIn, base: Surface, mask_texture: texture_2d<f32>, base_channel: texture_2d<f32>,
           red_channel: texture_2d<f32>, green_channel: texture_2d<f32>, ao_texture: texture_2d<f32>,
           normal_texture: texture_2d<f32>, mg_sampler: sampler) -> Surface
fn vertex_offset(input: VertexIn) -> vec3<f32>    // model space, before the mountains are placed
```

The distant mountains around a course. A mid-ground material (`family = "midground"`, `effect =
"terrain_midground"`) in a disc one's place gives all six textures (`maskTexture`, `baseChannelTexture`,
`redChannelTexture`, `greenChannelTexture`, `ambOcclusionTexture`, `normalTexture`), the tiles (`baseChannelTile`,
`redChannelTile`, `greenChannelTile`, `aoTile`), `snowBias` and the `shader`; `mod new --template midground-shader`
writes the Rockies' with their disc values. `SurfaceIn` is `{ uv, world_position, world_normal, to_eye, time }`,
`Surface` `{ albedo, normal, ao, emission }` (the emission added before the haze), `VertexIn` `{ position, normal, uv,
time }`.

### The particles family

```wgsl
fn surface(input: SurfaceIn, base: Surface, particle_texture: texture_2d<f32>, particle_sampler: sampler) -> Surface
```

A particle system's `particles.toml` names it with `shader`; a patch of a game system may name only the hook and
leave the system as it is:

```toml
# resource.toml
[patch]
"ssx:particles/fx/lynx/fx_spray_carve_packed" = "particles/spray_carve.toml"
```

```toml
# particles/spray_carve.toml
shader = "shaders/warm.wgsl"
```

`SurfaceIn` is `{ uv, age (0 to 1 over the particle's life), technique, time }`; `Surface` is `{ texel, color }`, the
texture's texel and the particle's colour as the game's technique reads them. A hook cannot make a particle cover
less than the game's: an alpha-blended particle keeps at least the game's alpha, an additive one at least the game's
light in each channel.

### The post family

```wgsl
fn surface(input: SurfaceIn, base: Surface) -> Surface
```

The whole picture, pixel by pixel, after the game's tone mapping, bloom and colour cube and before the HUD.
A post-FX preset's `postfx.toml` names it with `shader`; a ride draws the hook of its drop's preset:

```toml
# resource.toml
[patch]
"ssx:postfx/day_sunny_postfx" = "postfx/day_sunny.toml"
```

```toml
# postfx/day_sunny.toml
shader = "shaders/grade.wgsl"
```

`SurfaceIn` is `{ uv (0 to 1, top left 0, 0), pixel, size, time }`; `Surface` is `{ color }`, as the monitor is sent it
(0 to 1).

The template's hook, a vignette with a little more contrast:

```wgsl
// A shader hook of the post family (`mod new --template post-shader`): WGSL, no bindings, no entry points; `for`
// loops with a constant bound only. Named by a postfx.toml: `shader = "shaders/<this file>"`; a ride draws the hook of
// its drop's post-FX preset. A view hook: in a network session only where the server allows any client mod.
// Types (SurfaceIn, Surface): https://github.com/MnkyArts/ProjectAvalanche/wiki/Skies-Lighting-and-Shaders

// the picture: a soft vignette towards the corners and a little more contrast
fn surface(input: SurfaceIn, base: Surface) -> Surface {
    var out = base;
    let d = input.uv - vec2<f32>(0.5);
    let vignette = 1.0 - 0.6 * dot(d, d);
    let c = base.color;
    out.color = (c + 0.15 * (c - vec3<f32>(0.5))) * vignette;
    return out;
}
```

### The UI family

```wgsl
fn surface(input: SurfaceIn, base: Surface, paint_texture: texture_2d<f32>, paint_sampler: sampler) -> Surface
```

Every fill of the menus and the HUD: shapes, gradients, pictures and text. The manifest names it; the strongest
client mod's wins:

```toml
[shaders]
files = ["shaders/*.wgsl"]
ui = "shaders/ice_ui.wgsl"
```

`SurfaceIn` is `{ pixel, size, paint_position, paint, time }` (`paint`: 0 solid, 1 linear, 2 radial, 3 focal
gradient, 4 picture, 5 repeating picture, 6 a 3-D model view, 7 text); `Surface` is `{ color }`, straight RGBA as the
screen holds it (text: white with its coverage as alpha).

### The ghost family

```wgsl
fn surface(input: SurfaceIn, base: Surface, normal_map: texture_2d<f32>, map_sampler: sampler) -> Surface
```

The rival ghosts' and the hologram racers' look. A ghost material (`family = "ghost"`, `effect = "player_ghost"`) in
the disc's place names only the `shader`:

```toml
# resource.toml
[override]
"ssx:material/ghost_character_mat" = "materials/ember_ghost.toml"
```

```toml
# materials/ember_ghost.toml
family = "ghost"
effect = "player_ghost"
shader = "shaders/ember.wgsl"
```

`SurfaceIn` is `{ uv, world_position, world_normal, to_eye, fresnel, stripe, tint, time }` (`stripe` 0.5 to 1, the
scan lines; `tint` the racer's colour with its fade as alpha); `Surface` is `{ color, alpha }`, the hologram's colour
(linear) and its alpha before the game's glitch, tint and fade.

### The geotag family

```wgsl
fn surface(input: SurfaceIn, base: Surface, diffuse: texture_2d<f32>, diffuse_sampler: sampler) -> Surface
```

The geotags' spheres. A geotag material (`family = "geotag"`, `effect = "object_geotag"`) in the place of
`geotag_placed_sphere_mat`, `geotag_tier1_sphere_mat`, `geotag_tier2_sphere_mat` or `geotag_tier3_sphere_mat` names
only the `shader`. `SurfaceIn` is `{ uv, world_position, world_normal, to_eye, texel, vertex_colour, pulse, time }`
(`texel` the spun texture's texel, `pulse` the sphere's pulse); `Surface` is `{ color, alpha }`, both 0 to 1, added to
the picture as colour × alpha.

### The ribbon family

```wgsl
fn surface(input: SurfaceIn, base: Surface) -> Surface
```

Every racer's trail. The trails have no material: the manifest names the hook, and the strongest client mod's wins:

```toml
[shaders]
files = ["shaders/*.wgsl"]
ribbon = "shaders/pulse_trail.wgsl"
```

`SurfaceIn` is `{ along, radial, world_position, to_eye, time }` (`along` 0 at the trail's oldest point, 1 at the
racer; `radial` the tube's outward direction); `Surface` is `{ color, alpha }`, the trail's colour (linear) and an alpha
the game multiplies with the trail's own fades.

### The globe family

```wgsl
fn surface(input: SurfaceIn, base: Surface, diffuse: texture_2d<f32>, relief: texture_2d<f32>,
           globe_sampler: sampler) -> Surface
```

The front end's earth and its halo. A globe material (`family = "globe"`, `effect = "globe_default"`) in
`fe_globe_earth_mat`'s or `fe_globe_halo_mat`'s place names only the `shader`. `SurfaceIn` is `{ uv, normal, to_eye,
technique, time }` (`technique` 0 the earth, 1 the halo; `uv` the earth's longitude and latitude); `Surface` is
`{ albedo, normal, sea, emission }`: the earth's colour (linear), its normal, `sea` 0 open sea to 1 land or cloud, and a
light added before the atmosphere.

**What the four keep.** Each of them runs before the rest of its family's effect: the ghost's glitch and fade, the
geotag's and the trail's additive blend, the atmosphere and the selection of the globe stay the game's. For the
ghost's, the geotag's and the trail's colour and alpha, the globe's `sea` and the halo's colour, a value your hook
returns unchanged is drawn exactly as without a hook and a changed one is clamped to 0 to 1. The earth's `albedo`,
`normal` and `emission` are lit as the terrain's are (below, *What the game keeps of your values*) and go through the
front end's tone map, so a bright emission also moves the front end's exposure and bloom a little around the globe. None
of them may `discard` or move a vertex: they change how the racers, the tags and the globe look, never where they are.

Each of these families has a template that works as made: `ssx-assets mod new my-look --template terrain-shader`
(or `midground-shader`, `particles-shader`, `post-shader`, `ui-shader`, `ghost-shader`, `geotag-shader`,
`ribbon-shader`, `globe-shader`) writes the package above with its hook, ready for `mod check`.

### What a hook may do

A hook is checked before the game uses it, at `mod check` and at load, and refused with its reason:

- valid WGSL, at most 64 KiB; no bindings, no entry points, no directives (`enable`, `requires`, `diagnostic`);
- it names nothing outside itself: no global, binding or function of the game's shader;
- loops only as counted `for` loops with constant bounds, at most 256 passes each; no recursion;
- at most 32 768 scalar operations, 64 texture reads and 2 048 bytes of function memory per run (`mod check` prints
  each function's worst case);
- the terrain, mid-ground, particles, post, UI, ghost, geotag, ribbon and globe hooks may not `discard`: they change
  what is drawn, never whether.

A hook refused at load leaves the family's own shader, with the reason in the log. A level starts once its hooks are
ready; one that is not ready within 60 s is refused the same way.

### What the game keeps of your values

Every family takes what your hook returns through the same rule, so a mistake in a hook cannot blank or flood the
picture:

- a value you return unchanged is drawn exactly as without a hook (`return base;` draws the game's picture);
- a value that is not a number (NaN) or infinite is replaced by the game's own value;
- any other value is kept within what the game's effect can draw: colours and texture values 0 to 1, an eccentricity
  0 to 127, a normal made unit length (the game's normal if yours has no length), a character's
  `specular_intensity` and `rim` 0 to 8 and glow colour 0 to 100, an emission 0 to 1 016 / globalLightingMult (the
  brightest colour the Xbox 360's HDR target holds: 31.875², about 145 on a night drop, 29 on a sunny one);
- a vertex offset that is not a number or infinite is no offset, and a finite one moves a vertex at most 8 000 m (the
  game's far plane).

The numbers your package feeds a hook are checked when it loads, and `mod check` names a bad one at its line: a
character material's `specularIntensity` and `rimMult` (0 to 8), `specularEccentricity` (0 to 127), `glowEnable` and
`glowColour` (0 to 1) and `glowIntensity` (0 to 100); every tile (`diffuseTile`, `normalTile`, …, within ±1 000 000);
a lighting preset's `dirLight_Direction` (it needs a length: the sun's direction).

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
