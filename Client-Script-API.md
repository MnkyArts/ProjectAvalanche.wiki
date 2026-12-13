# Client Script API

Every function a client script has at API level 1. A package with `api = 2` has all of them too, plus the libraries
on [Client API Libraries](Client-API-Libraries) (`game`, `ui`, `input`, `music`, `view`, `image`, `content`, `look`,
`screen`, `career`, `equipment`, `hud`, `place`, `hint`, `movie` and, with a declaration, `files`, `rules`, `items`) and the globals `getScreen()`
and `getCursor()`. The
definitions files for your editor are on [Luau Definitions](Luau-Definitions). Client scripts run in the player's game: a mod's in single player,
a server resource's on that server (when the server allows client scripts and the player's **Servers' Scripts**
option is on). They see the game a frame late and can never change the ride itself. A server's scripts can (their
orders and scene, [Server Script API](Server-Script-API#riders-rounds-and-instances-orders)): a client script sees
the outcome — the rider's new place, a freeze, a launch with another rider, the level's new lighting — like any
other change of the game.

The resource, timer, command, settings, JSON, storage, element and event functions are the same as on the server
([Server Script API](Server-Script-API)), with these differences:

- No `setElementDataClientWritable`, no element data subscribers, no `setElementOwner`.
- `addCommandHandler` names may also contain `-`; a handler gets `(command, ...args)`. A client takes commands from
  its own player only.
- Data written on an element the server made is a request: the server applies it only if it opened that key for this
  player, and otherwise sends its own value back.
- `client` does not exist; `localPlayer` is the player's own element on a server and in a gamemode played alone,
  `nil` for a mod's script in single player.
- Events go to the server with `triggerServerEvent(name, source, ...)` and
  `triggerLatentServerEvent(name, bandwidth, source, ...)`. The `source` must be the player's own element or one it
  owns.

## The game

| Function | What |
|---|---|
| `getLocalRider(): Element?` | the player's rider, or `nil` with no level up |
| `getRiders(): {Element}` | the local rider, then the race's other riders (its computer riders and Explore's rival ghosts, each once), a server's riders |
| `getRiderState(rider): RiderState?` | `name`, `position` and `isLocal` for every rider; for the local rider also `velocity` and `speed` (m/s), `air`, `grind`, `trick` (the running trick's name), `score`, `health` (0 to 1) and `finished`. Another rider's state is `nil` while the game does not show that rider (see below), unless the package declares `view` |
| `getInstance(): Instance?` | `{mode, drop, state, clock}`: the event type, `ssx:drop/<name>`, countdown / running / results, the event clock in ms |
| `getStandings(): {Standing}` | the HUD leaderboard's rows: `{rider?, name, place, value, finished}` |
| `getContent(id): ContentInfo?` | `{id, kind, source, layer}`: which package (or the disc) provides an id |
| `listContent(kind): {string}` | every id of a kind the scripts can name (see below for the riders, gear and boards) |
| `preloadContent(id): boolean` | starts decoding a texture, sound or marker ahead of use (64 a frame) |
| `getGroundHeight(x, z): number?` | the height of the highest surface below that point on the level's collision. **API level 2 with `[permissions] view = true`** ([Mod Permissions](Mod-Permissions)): it reads the course where the game hides it |

**Riders the game does not show.** The game draws another rider, its trail and its name over its head only while the
rider is shown: not a rival ghost before the start's ready gate, not any rider while the game draws no world or in a
scene it is not in, not the own ghost right on the player, and on a server with more than four riders not a rider
drawn as a rival ghost beyond about 100 m or off screen for 2 s. Offline a race's rivals are drawn at any distance.
While a rider is not shown, `getRiderState` gives `nil` for it and `setCameraTarget` refuses it; a package that
declares `view` reads and follows every rider.

**The disc's riders, gear and boards** are in `listContent("character")`, `("gear")` and `("board")` from the
scripts' start, at every API level, with the packages' own ids. So are **the disc's game objects, particle systems and
movies** (`listContent("object")`, `("particles")`, `("movie")`), whether or not a package adds any.

## Drawing

Drawing works only inside an `onClientRender` handler, on a 1280 × 720 stage scaled to the window like the HUD.
Draws are kept until the next frame's.

| Function | What |
|---|---|
| `draw.text(text, x, y, color?, options?): boolean` | plain text, at most 256 bytes; `options`: `size` (6 to 128), `align` (`"left"`, `"center"`, `"right"`), `shadow`. A character the font lacks is drawn as `?` |
| `draw.rect(x, y, w, h, color): boolean` | a filled rectangle |
| `draw.image(x, y, w, h, texture, color?): boolean` | a texture id, tinted by `color`; drawn once decoded |
| `tocolor(r, g, b, a?): number` | a colour from 0–255 parts (`a` 255 by default) |

Per frame at most 1 024 draw calls for all scripts and 512 per package, 2 048 glyphs, and rectangles and images
covering 16 stages' area. Images: at most 2 048 pixels a side, 32 held.

At API level 2, `draw.text` also cuts a line to a band (`clipX`, `clipW`) and `draw.toFront()` draws your package
over the others: [Drawing at level 2](Client-API-Libraries#drawing-at-level-2).

## Sound, music, camera, messages

| Function | What |
|---|---|
| `playSound(id, position?): boolean` | a sound id, at a point in the world if given. 32 a frame for all scripts, 8 per package; at most 8 positioned sounds and 32 package sounds at once |
| `playMusic(id): boolean` | plays a song in place of the level's licensed music (once a second per package); refused on a Deadly Descent |
| `setCameraTarget(rider?): boolean` | the camera follows another rider of `getRiders`; `nil` gives the player's own camera back. `false` for a rider the game does not show (see [The game](#the-game)), and the camera comes back to the player when the rider it follows stops being shown, unless the package declares `view` |
| `fadeCamera(fadeIn, seconds?, color?): boolean` | fades the screen to a colour (`fadeIn = false`) or back (0 to 60 s) |
| `showHudMessage(title, text, seconds?): boolean` | the HUD's message panel for 0.5 to 30 s (title 256 bytes, text 1 024); once a second per package; `false` while the game's own message is up |

## Keys

| Function | What |
|---|---|
| `bindKey(key, state, handler): boolean` | calls `handler(key, state)` when the key goes `"down"`, `"up"` or `"both"` |
| `unbindKey(key, state?, handler?): boolean` | |

Only keys the game never reads can be bound: F2–F8, F10–F12, the digits, the number pad but 2, 4, 5, 6, 8 and its
Enter, `b` `m` `o` `p` `u`, `,` `.` `/` `;` `'` `[` `]` `-` `=` `` ` `` `\`, Insert, Pause and Scroll Lock. In the API
they are named `"f2"`, `"0"`, `"num_0"`, `"num_add"`, `"num_sub"`, `"num_mul"`, `"num_div"`, `"num_dec"`, `"b"`, `","`,
`"insert"`, `"pause"`, `"scroll"` and so on. No key reaches a script while the chat or the on-screen keyboard is open.
At most 64 binds per package.

**Changed in 0.4.3:** Num 8, Num 4, Num 6, Num 2 and Num 5 (`"num_8"`, `"num_4"`, `"num_6"`, `"num_2"`, `"num_5"`)
are no longer bindable: the game reads them in a ride, as the right stick and its click. `bindKey` and `unbindKey`
refuse them with the reason (`"num_8" is not a key scripts may bind: the game reads Numpad 8 as the right stick (up) in
a ride`), `onClientKey` never gets them, and `mod check` reports a call that names one. Bind another key, or declare an
[action](Actions) the player binds.

For controls that the player chooses (any key, and a pad button), in a ride and on the game's screens, declare
[actions](Actions) instead (API level 2): the player binds them on a Controls page in your package's menu.

At API level 2 a script also gets the menus' keys, the pads' buttons and the mouse, and can hold the menu keys from the
game's menus for a menu it draws itself (`captureMenuKeys`): [Keys at level 2](Client-API-Libraries#keys-at-level-2).
Level 1's list above stays as it is.

## Markers

| Function | What |
|---|---|
| `createMarker(id, position, options?): Element` | a marker of a `marker` id in the level that is up: `options` `heading` (degrees), `size` (0.1 to 100 m), `color`, `visible`. **API level 2 with `[permissions] view = true`** |
| `setMarkerPosition(marker, position): boolean` | moves your own marker. **API level 2 with `[permissions] view = true`** |
| `getMarkerPosition`, `setMarkerColor`, `setMarkerVisible` | read or change your own markers (and read a server's) |

A package's own markers are drawn unlit and through the fog, so in the dark or a whiteout they can show where the
course is: they need `view` ([Mod Permissions](Mod-Permissions)), and a server lets a player's mod have them only
where its `client_mods` policy is `"any"`. A server's own markers (the [Server Script API](Server-Script-API)'s
`createMarker`) need nothing: every player on it sees them alike.

The local rider hitting a marker raises `onClientMarkerHit(rider, forward)` on it: a sphere or cylinder when entered,
a ring or gate at each crossing (`forward` along its heading). At most 256 markers per package and 1 024 per level;
a new level removes the last level's markers.

### Marker files

A `marker` id is a `marker.toml` of your package (`[add] "marker/gate" = "markers/gate.toml"`) or a built-in shape
(`ava:marker/ring`, `cylinder`, `arrow`, `chevron`, `beam`, `gate`). Its keys, all optional but the look:

| Key | Value | Default |
|---|---|---|
| `shape` | `ring`, `cylinder`, `arrow`, `chevron`, `beam` or `gate` (a built-in mesh, 1 m, scaled by `size`) | one of `shape` and `model` |
| `model` | a `model` id (its first level of detail is drawn) | |
| `size` | 0.1 to 100 (metres; also the size of the hit) | 4 |
| `color` | `"#RRGGBB"`, `"#RRGGBBAA"`, or `[r, g, b]` / `[r, g, b, a]` of 0 to 255 | white |
| `glow` | 0 to 8: how far above full brightness the colour is lit | 0 |
| `facing` | `world` (its heading in the world) or `camera` (turned towards the camera about the up axis) | `world` |
| `draw_distance` | 1 to 5 000 (metres from the camera) | 500 |
| `icon` | a `texture` id, drawn on the HUD over the marker | none |
| `sound` | a `sound` id, played when the rider passes it | none |
| `hit` | `none`, `sphere`, `cylinder`, `ring` or `gate` | `ring` for a ring, `gate` for a gate, `cylinder` for a cylinder, else `sphere` |
| `[animation]` `spin` | −720 to 720 (degrees a second about the up axis) | 0 |
| `[animation]` `bob`, `bob_period` | 0 to 10 (metres up and down); 0.1 to 60 (seconds) | 0; 2 |
| `[animation]` `pulse`, `pulse_period` | 0 to 1 (its size ± that share); 0.1 to 60 (seconds) | 0; 1 |

A key it does not know, or a value out of its range, is an error at its line in `mod check`.

## Types

```lua
type RiderState = { name: string, position: Vec3, velocity: Vec3?, speed: number?, air: boolean?,
    grind: boolean?, trick: string?, score: number?, health: number?, finished: boolean?, isLocal: boolean }
type Instance = { mode: string, drop: string, state: "lobby" | "countdown" | "running" | "results", clock: number }
type Standing = { rider: Element?, name: string, place: number, value: number, finished: boolean }
type ContentInfo = { id: string, kind: string, source: string, layer: string }
type MarkerOptions = { heading: number?, size: number?, color: number?, visible: boolean? }
type TextOptions = { size: number?, align: ("left" | "center" | "right")?, shadow: boolean? }
```
