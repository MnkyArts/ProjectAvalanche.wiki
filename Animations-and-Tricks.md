# Animations and Tricks

A package can replace the clips the riders' bodies play (a carve, a grab, a bail, an intro) and add up to three new
grabs on the inputs the game leaves free. Both change the ride itself: they are **simulation** content
([Data Patches](Data-Patches#simulation-and-servers)).

## Clips: the `anim` kind

`ssx:anim/<bundle>/<clip>` names the game's clips (`ssx-assets content ids --kind anim`). `content export
ssx:anim/anim_all/1_trick_air_indy --out exported` writes one as glTF (the skeleton and its keys), a start for your own.
The game stores most rotation keys slightly off unit length, so a rotation track of such keys comes out as a glTF cubic
spline (`CUBICSPLINE`) of unit keys that moves exactly as the game blends the stored ones; the other tracks are linear.

```toml
[override]
"ssx:anim/anim_all/carv_regular_noise" = "anims/carve_sway.toml"   # or a .glb alone
```

One override replaces the clip in every graph and scene that plays it (all twelve riders at once).

### `anim.toml`

| Key | Type | Default | What |
|---|---|---|---|
| `[anim] gltf` | path | none (float tracks only) | the `.glb` or `.gltf` with the joints' tracks |
| `animation` | string | the file's only animation | the glTF animation's name |
| `additive` | boolean | `false` | keys are offsets from the pose below; must be the replaced clip's |
| `[[anim.float]]` | tables | none | a float track: `dof`, `interpolation` (`step`, `linear`, `cubic`), `times`, `values` |

**The glTF animation.** One animation; each channel on a node named as a joint of the riders' skeleton (its parent the
skeleton's), a path of `rotation`, `translation` or `scale` (not `weights`), each joint and path once; `STEP`,
`LINEAR` or `CUBICSPLINE`. Meshes, skins and the nodes' rest transforms are not read: the rest pose is the game's.

| Cap | Value |
|---|---|
| a clip's last key | 60 s |
| keys of one track | 3 601 |
| joint tracks; float tracks | 858; 128 |
| a translation or float value | ±4 096 |
| a scale | 2⁻¹⁰ to 2¹⁰ |
| the glTF file; `anim.toml` | 64 MiB; 4 MiB |

Every refusal names its place: `animations[0].channels[0] (Spine2 rotation): key 2 at 0.05 s is not after the key
before it (times strictly increase)`, `joint "Tail" rotation: no DOF of the riders' rig is a joint of that name`,
`additive = false: the clip it replaces (…) is additive`. A clip that does not bind falls back to the next package's,
then the game's, with the reason in the log.

## Tricks: the `trick` kind

An added trick plays in the places of one of the game's grabs (its sequences, timing, blends and landing windows) with
your clips, on an input the game leaves free.

### `trick.toml`

| Key | Type | What |
|---|---|---|
| `base` | `flyingsquirrel`, `indy`, `melon`, `mute`, `nose`, `rocket`, `seatbelt`, `stalefish`, `stiffy`, `tail`, `truckdriver`, `wheelman` | the grab whose places it plays in |
| `input` | `up-up`, `left-left`, `right-right` | Y Y, X X or B B (or the right stick twice); the goofy stance mirrors it |
| `hand` | `rear`, `front`, `both` | optional; the base's without it |
| `points` | 1 to 2 400 | its points (the Indy's are 1 000, a signature trick's 2 400) |
| `name`, `name_uber`, `name_super_uber` | string ids of your package | the HUD's three forms of its name |
| `[trick.clips]` | the 12 places = anim ids of your package | `enter`, `loop`, `tweak`, `tweak_loop`, `uber`, `uber_loop`, `uber_tweak`, `uber_tweak_loop`, `super_uber`, `super_uber_loop`, `super_uber_tweak`, `super_uber_tweak_loop` |

**One trick an input, three in all.** When two packages add a trick on one input, the stronger package's wins
([Load Order and Priorities](Load-Order-and-Priorities)) and the other is left out with a notice. A trick's counts are
kept beside the save in `<save>.mods.toml`.

## Example: the Air Walk on up-up

`ssx-assets mod new air-walk --template trick` makes this package: the trick, its clip (made by the tool, six joints
swinging over one second) and its names.

```text
air-walk/
  resource.toml
  anims/air_walk.glb       (the template's clip)
  anims/air_walk.toml
  tricks/air_walk.toml
  strings/en.toml
```

<!-- file: air-walk/resource.toml -->
```toml
[resource]
name = "air-walk"
version = "1.0.0"
title = "Air Walk"
authors = ["Your Name"]
description = "An added trick: the Air Walk on up-up."
api = 1
type = "mod"

# The trick and its clip: a trick plays the clips of its own package.
[add]
"trick/air_walk" = "tricks/air_walk.toml"
"anim/air_walk" = "anims/air_walk.toml"
```

<!-- file: air-walk/tricks/air_walk.toml -->
```toml
# An added trick: it plays in the places of the disc grab `base` (its sequences, timing, blends and landing windows),
# with your clips in the base's 12 clip places (the same clip may fill several). `input` is one the disc leaves
# free: up-up, left-left or right-right (Y Y, X X, B B or the right stick twice; the goofy stance's is the mirror).
# `points` are its TRICK_POINTS (1 to 2400; the Indy's are 1000); the names are string ids (strings/en.toml).
[trick]
base = "indy"
input = "up-up"
hand = "both"
points = 1300
name = "air-walk:string/air_walk"
name_uber = "air-walk:string/air_walk_uber"
name_super_uber = "air-walk:string/air_walk_super_uber"

[trick.clips]
enter = "air-walk:anim/air_walk"
loop = "air-walk:anim/air_walk"
tweak = "air-walk:anim/air_walk"
tweak_loop = "air-walk:anim/air_walk"
uber = "air-walk:anim/air_walk"
uber_loop = "air-walk:anim/air_walk"
uber_tweak = "air-walk:anim/air_walk"
uber_tweak_loop = "air-walk:anim/air_walk"
super_uber = "air-walk:anim/air_walk"
super_uber_loop = "air-walk:anim/air_walk"
super_uber_tweak = "air-walk:anim/air_walk"
super_uber_tweak_loop = "air-walk:anim/air_walk"
```

<!-- file: air-walk/anims/air_walk.toml -->
```toml
# The trick's clip: the joint tracks of the animation `air_walk` of anims/air_walk.glb (bound by the joints' names).
# Not additive: it stands in the Indy's clips, which are not.
[anim]
gltf = "anims/air_walk.glb"
animation = "air_walk"
```

<!-- file: air-walk/strings/en.toml -->
```toml
# The package's own strings, looked up by their ids "<package>:string/<key>".
air_walk = "Air Walk"
air_walk_uber = "Über Air Walk"
air_walk_super_uber = "Super Über Air Walk"
```

**What you see.** In the air, press Y twice (up-up): the rider plays your clip in the Indy's places (the template's clip spreads
the arms and swings them) and the trick feed names it **Air Walk**, with the game's prefixes like any trick: **Switch
Air Walk** when you ride switch, **BS 360 Air Walk** or **FS 900 Switch Air Walk** with a spin. It scores like the
game's tricks: the points of a trick counter script ([Making a Mod](Making-a-Mod)) in one ride were
`Switch Air Walk for 130 points`, `Air Walk for 65 points`, `BS 1,260 Air Walk for 1723 points`.

`ssx-assets mod check air-walk` prints:

```text
air-walk/anims/air_walk.toml: note: air-walk:anim/air_walk: 6 joint tracks, 0 float tracks, 1.000 s (60 ticks)
air-walk/tricks/air_walk.toml: warning: air-walk:trick/air_walk: its clips leave 84 of the up to 90 DOFs the indy's clips drive: AITrajectory.height, AITrajectory.q, AITrajectory.t, Board.q, Board.t, Ground.q, Ground.t, Hips.q, Hips.t, LeftAnkleEffectorAux.q, LeftAnkleEffectorAux.t, LeftArm_Wing.q and 72 more; the pose of the layers below shows through on them
air-walk/tricks/air_walk.toml: note: air-walk:trick/air_walk: GSENUM_TrickType 32 on up-up (goofy up-up), in the places of the disc's indy; both hand, 1300 points
air-walk/tricks/air_walk.toml: note: air-walk:trick/air_walk: clip lengths against their controllers' (the graph's timing; a shorter clip holds its last pose, a longer one is cut): uber_loop 1.000 s / 2.000 s, super_uber 1.000 s / 1.250 s, super_uber_tweak 1.000 s / 1.250 s
air-walk/tricks/air_walk.toml: note: air-walk:trick/air_walk: its 12 clips bound to the riders' rig in the indy's places; simulation content: the sim content id of a session changes with it
check: 0 errors, 1 warnings, 4 notes; 5 files compared with the disc's and the exports' hashes (0 below 64 bytes not compared)
```

### Variations

- **A finished trick:** a clip of its own for each of the 12 places, started from the base's exported clips
  (`ssx:anim/anim_all/1_trick_air_indy`, `…_loop`, `…_tweak` …).
- **Another input:** `input = "left-left"`.

## Example: a stronger carve sway

`ssx-assets mod new carve-sway --template anim` replaces the additive sway the riders layer on a carve with a stronger
one (the spine, neck, head and arms, over 3 s).

```text
carve-sway/
  resource.toml
  anims/carve_sway.glb     (the template's clip)
  anims/carve_sway.toml
```

<!-- file: carve-sway/resource.toml -->
```toml
[resource]
name = "carve-sway"
version = "1.0.0"
title = "Carve Sway"
authors = ["Your Name"]
description = "A stronger sway of the spine, neck, head and arms while carving."
api = 1
type = "mod"

[override]
"ssx:anim/anim_all/carv_regular_noise" = "anims/carve_sway.toml"
```

<!-- file: carve-sway/anims/carve_sway.toml -->
```toml
# A clip of the riders' skeleton (`ssx:anim/…`): it replaces the disc clip its id in resource.toml names, in every
# graph that plays it. `gltf` names the file whose animation gives the joints' tracks (bound by the joints' names);
# `additive` says its keys are offsets from the pose it is layered on (it must match the clip it replaces: the carve
# noise is additive). Float DOFs (fingers, face, the trajectory's height) go in [[anim.float]] tables:
#   [[anim.float]]
#   dof = "TrajectoryVelocityRig.AITrajectory.height"
#   interpolation = "linear"    # step, linear or cubic
#   times = [0.0, 3.0]           # seconds, strictly increasing
#   values = [0.0, 0.0]
[anim]
gltf = "anims/carve_sway.glb"
animation = "carve_sway"
additive = true
```

**What you see.** In a carve the rider's upper body sways more; nothing else changes.

`ssx-assets mod check carve-sway` prints:

```text
carve-sway/anims/carve_sway.toml: note: ssx:anim/anim_all/carv_regular_noise: 5 joint tracks, 0 float tracks, 3.000 s (180 ticks), additive
carve-sway/anims/carve_sway.toml: note: ssx:anim/anim_all/carv_regular_noise: drives 5 of the 90 DOFs the disc clip drives; not Spine.q, Spine1.q, Spine3.q, LeftShoulder.q, LeftForeArm.q, RightShoulder.q, RightForeArm.q, Neck1.q, LeftWing.q, LeftShoulder_Wing.q, LeftArm_Wing.q, LeftForeArm_Wing.q and 73 more: an additive clip adds nothing to them
carve-sway/anims/carve_sway.toml: note: ssx:anim/anim_all/carv_regular_noise: bound to the riders' rig (5 channels); simulation content: the sim content id of a session changes with it
check: 0 errors, 0 warnings, 3 notes; 3 files compared with the disc's and the exports' hashes (0 below 64 bytes not compared)
```

## Next

- [Riders, Gear and Boards](Riders-Gear-and-Boards)
- [Data Patches](Data-Patches): points and combos.
