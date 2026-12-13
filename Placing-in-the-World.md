# Placing in the World

A client script can put the game's own presentation into the running level: its **particle effects**, **lights**,
**models** (without collision) and two run-time values of the level's **objects**, and it can raise the game's **hint
popup** with its own text. Everything here only changes what is drawn: the ride and its physics are the same with
and without it.

All of it needs API level 2. **Effects, lights and models also need `view = true`** in `[permissions]` of your
`resource.toml` ([Mod Permissions](Mod-Permissions)): they can show what the game keeps dark or hidden (a light or a
bright effect lights a night drop with the head lamp out; lights, and models stood on the ground, show the slope
through a whiteout), so they count as a change to the game. A run ridden with your mod then is marked as modded (its
results record it), and in a multiplayer session your mod keeps them only on a server that lets client mods change
the game; elsewhere they are switched off for that session (your script is started again without them) and the chat
says so. Without `view` the three functions are not there (`place.effect` is `nil`). Objects' looks, hint popups and
movies need no permission and are drawn on your own game alone.

```toml
[permissions]
view = true
```

A server's resource's client script has all of it without declaring anything (when the server allows client scripts
and the player's **Servers' Scripts** option is on): its lights, effects and models are the server's, so every player
of the session sees them alike. Its hint popups are refused in a session.

## Placements

| Function | Returns | What |
|---|---|---|
| `place.effect(options)` | a `Placed`, or `nil` and why | a particle effect of the game (`ssx:particles/…`) or of your package |
| `place.light(options)` | a `Placed`, or `nil` and why | a light: `point`, `spot` or `box` |
| `place.model(options)` | a `Placed`, or `nil` and why | a game object (its models, LODs and materials) without collision |
| `place.objectLook(options)` | a `Placed`, or `nil` and why | the level's own placements of an object hidden or darkened |
| `p:set(options)` | `true`, or `false` and why | changes the fields you give (not what it is: its id, its kind) |
| `p:start()`, `p:stop()` | `true`, or `false` and why | an effect switched on (from its start) or off at once (its particles gone); any other kind shown or hidden |
| `p:finish()` | `true`, or `false` and why | an effect switched off with its particles living out |
| `p:remove()` | `boolean` | gone; `false` when it was gone already |
| `p:state()` | the state, a reason | `loading`, `shown`, `stopped`, `finishing`, `finished`, `failed` (and why), `removed`; moving, turning, scaling, colouring or darkening it keeps its state |

Ids are the content's: the disc's (`listContent('particles')`, `listContent('object')` and `listContent('movie')` list
them, with or without a package that adds any) or a package's. An id nothing provides is refused (`nil` and why).

A placement belongs to **the level it was made in** and to your package: it goes when the level ends (a restart is a
new level), when your package stops, or when you remove it. Its handle then answers `removed`. Outside a ride every
`place.*` is refused (`no level runs`).

### Where: a place

Effects and lights take one of:

| Fields | Where |
|---|---|
| `at = { x, y, z }` | a point of the world, in metres (y is up) |
| `rider = getLocalRider()`, `joint?` | on your rider, following it: a joint of its rig by name (`Board` when not given) |
| `object = <object id>`, `near = { x, y, z }` | on the level's placement of that object nearest the point (following it when it moves) |

and then `position = { x, y, z }` and `rotation = { x, y, z }` (degrees) in that place, and for an effect `scale`. Only
your own rider can carry placements. A joint the rig does not have, or an object the level does not place, gives
`failed` with the reason.

### Effects

| Field | What |
|---|---|
| `particles` | the effect system's id (`ssx:particles/fx/lynx/fx_markersmoke_orange`, your package's `particles`) |
| `effect` | which of its effects (its first when not given) |
| `start` | `false`: placed switched off (`p:start()` later) |

An effect plays as the game's own: a burst ends by itself (and plays again on `p:start()`), a lasting one runs until
`p:stop()` or `p:finish()`. `finished` comes when a finishing effect's last particle is gone.

```lua
local smoke = place.effect({ particles = 'ssx:particles/fx/lynx/fx_markersmoke_green', rider = getLocalRider() })
setTimer(function() smoke:finish() end, 5000, 1)
```

### Lights

| Field | What |
|---|---|
| `kind` | `point`, `spot` or `box` |
| `colour` | `0xRRGGBB` |
| `diffuse`, `specular` | 0 to 100; `specularOn` switches the highlight |
| `inner`, `outer` | where the light starts to fade and where it ends: radii (point) or lengths along its direction (spot, box); 0 to 1 000 m |
| `falloff` | 0.05 to 64 |
| `cone`, `penumbra`, `dropoff` | a spot's cone (1 to 179°), its soft edge (0 to 90°) and its fall-off to the edge |
| `width`, `height`, `penumbra` | a box's size and soft edge |
| `projection` | a box's picture: a texture **the level's own lights project** (no other picture can be projected) |

A spot and a box shine along their −z: `rotation = { x = -90, y = 0, z = 0 }` points one down. Lights are drawn by the
game's local-light shader with the level's own. Effects, lights and models need `view = true` (above).

### Models

| Field | What |
|---|---|
| `object` | a game object (`ssx:object/chalet_wood_b_gameobject`, or your package's) |
| `at`, `rotation`, `size` | where, turned (degrees) and scaled per axis |
| `ao` | its darkening, 0 to 1 (1: as the level draws its own) |

A model is drawn as the level's props: its LODs by distance, its materials and its shadow. Nothing collides with it.
Its meshes and pictures load in the background (`loading`, then `shown`), once for every model of the same object, and
they count once against the level's drawing budget as a map's props do: past it the model `failed` with the reason.

### Objects' looks

| Field | What |
|---|---|
| `object` | an object of the running level |
| `near`, `radius` | only its placements within `radius` metres of `near` |
| `visible` | `false`: hidden |
| `ao` | darkened, 0 to 1 |

These are the only values the game itself changes on a placed object while a level runs. When the look goes, every
placement is as the level drew it again. Two looks on one placement: the later one counts while both live.

A look is `shown` once the level's placements are read, whether any placement took it or none did: its state never
tells your script where the level has the object (that would find objects in the dark). A look that matched nothing
is named in the player's log (`place.objectLook: <object>: no placement of it in this level …`), which no script
reads.

## The hint popup

| Function | Returns | What |
|---|---|---|
| `hint.popup(text)` | an id, or `nil` and why | the game's tutorial popup with your text (1 to 1 024 bytes) |
| `hint.state(id)` | `queued`, `shown`, `closed` or `none` | |
| event `onClientHintClosed(id)` | | the player closed it with A, or the game took it down (the ride ended) |

The popup is the game's own: queued after the game's popups, it pauses the ride until the player closes it with A.
Only in a ride, only in single player (the game holds its own popups back in a session too), and one at a time for a
package: the next only after the last one closed.

## Movies on a screen

`movie.play` plays a movie on an anchor of a screen; see
[Disc Screens from Scripts](Disc-Screens-from-Scripts#movies-on-an-anchor).

## Limits

| What | At most |
|---|---|
| effects | 64 a package, 128 for all packages together; the game binds 384 effects in all, the level's own first (past them `failed`) |
| lights | 4 a package, 8 for all packages together (kept for the level when it starts) |
| models | 64 a package, 256 for all packages together; the level's drawing budget |
| objects' looks | 32 a package |
| placements made | 32 a second a package |
| hint popups | one queued or shown a package |

A refusal is not an error: the function returns `nil` (or `false`) and the reason, among them an id nothing provides,
an id of another kind, a place that is missing or doubled, and in `p:set` a field of another kind. A wrong argument (a
value of the wrong type, a number out of its range, a field the function does not take) is a Luau error.
