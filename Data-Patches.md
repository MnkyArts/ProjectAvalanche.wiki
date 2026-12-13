# Data Patches

The game's rules are data: the riders' physics and tricks (**tuning**), the scoring (**scoring**), the chase camera's
presets (**camera**), each event's rules and rivals (**event**) and where it is ridden (**drop**), the store's tables
(**store**), the globe's peaks and ranges (**peak**, **range**), the ground a drop is ridden on (**ge_drop**), and nine classes of the game's attribute database: the loading
tips, the tutorial hints, the rivals' catch-up, Explore's rewards, the globe, the snow's ripple, the helicopters
and the audio infos. A package changes them with a **patch**: a small TOML
file that names only the fields it changes. No script is needed.

## Records

Each record has an id; `ssx-assets content ids --kind <kind>` lists them:

| Kind | Ids | What | Class |
|---|---|---|---|
| `tuning` | `ssx:tuning/<class>/<name>` (220) | riders, tricks, the camera, the snow | simulation |
| `scoring` | `ssx:scoring/<class>/<name>` (21) | points, combos, multipliers | simulation |
| `camera` | `ssx:camera/<class>/<name>` (97) | the chase camera's distances, heights, angles, fields of view, planes, its sway ([below](#the-camera)) | view (83), presentation (14) |
| `event` | `ssx:event/<name>` (265) | an event's rules, rivals, medals, rewards, texts | mostly simulation |
| `drop` | `ssx:drop/<name>` (265) | the level, the drop type | simulation |
| `store` | `ssx:store/info`, `ssx:store/template/<name>` (56) | levels, prices, rarities, the item templates | presentation |
| `peak`, `range` | `ssx:peak/<name>` (38), `ssx:range/<name>` (11) | the globe's places | presentation |
| `ge_drop` | `ssx:ge_drop/<name>` (205; most named by hash, `ssx:ge_drop/0x…`) | a drop's ground: its `Meshes`, the terrain records of its own track it is built of ([below](#a-drops-ground)); every other field stays the disc's | simulation |
| `loading_tip`, `loading_tip_choosers` | `ssx:loading_tip/<name>` (136), `ssx:loading_tip_choosers/<name>` (30) | the loading screen's tips (text, title, image, pro tip) and the lists a drop, mode or event type picks them from | presentation |
| `tutorial` | `ssx:tutorial/<name>` (48) | the front end's hints: title, pages, images, button, timer, panel place | presentation |
| `bot_catchup` | `ssx:bot_catchup/<name>` (6) | a rival bot's catch-up curve: its replay's speed factor over its lead ([below](#a-rivals-catch-up)) | simulation |
| `explorerewards` | `ssx:explorerewards/<name>` (5) | an Explore tier's credits (bronze, silver, gold, per place passed, the rival bonus) | presentation |
| `globe` | `ssx:globe/<name>` (2) | the front end's globe: radius, atmosphere, camera shots, post-FX | presentation |
| `ripple` | `ssx:ripple/default` (1) | the snow's landing ripple (amplitude, speed, decay …) | presentation |
| `helicopter` | `ssx:helicopter/<name>` (5) | a drop's helicopter: its name (picks the intro's animation banks), model, display name, sound | name: simulation; the rest presentation |
| `audio_game_info` | `ssx:audio_game_info/<name>` (297) | the sound banks and speech of riders, ranges and peaks | presentation |
| `audio_tuning` | `ssx:audio_tuning/<key>` (8) | the board's, speech's and music's timings and levels (delays, fades, the grind's material per surface, the front-end music's pick lists: 1 to 6554 pieces each) | presentation |
| `audio_3d_settings` | `ssx:audio_3d_settings/<name>` (23) | a 3D sound's emitter (level, rolloff, distances, delay, Doppler, position) and the listener's Doppler | presentation |
| `postfx_layers` | `ssx:postfx_layers/<name>` (10) | a post-FX layer's blend priority: which layer's preset shows over which (no two alike) | view |
| `weather` | `ssx:weather/<name>` (2) | the weather a level starts with (`default`: precipitation, wind direction and speed) | presentation |
| `fe_trickhud` | `ssx:fe_trickhud/<key>` (1) | how long before Tricky ends its warning shows (ticks) | presentation |

To see a record whole, with each field's type, range and class:

```text
ssx-assets content export ssx:tuning/characterpropertiesasset/cp_max --out exported
```

The export is for you to read; ship only your patch.

## `[patch]`, `[override]` and `[add]`

```toml
[patch]
"ssx:tuning/characterpropertiesasset/cp_max" = "data/tuck.toml"
```

| Entry | The file holds | Use |
|---|---|---|
| `[patch]` | any fields of the record | change a few values; several packages can patch one record |
| `[override]` | the whole record | replace it; the winner of the [load order](Load-Order-and-Priorities) takes all |
| `[add]` | a whole new record | new `event` + `drop`, `peak` and `range` ([Adding Events](Adding-Events)); tuning, scoring, camera, the store's, the `ge_drop` and the attribute database's records (`loading_tip` …
`fe_trickhud`) are changed, never added |

How patches combine: fields are set one by one; a **list is replaced whole** (name every element); a **table is
merged** field by field (so `[rivals.1] score = …` changes one rival's score and keeps the rest). Patches of several
packages apply in the load order, and after all of them the record is checked whole again: two patches that are each
fine cannot together leave a record out of range.

**Field names** are the game's own (`TuckedVelocityMultiplier`) where it has them, else the key as written in the
export (`0x06671ad9`). An unknown name is an error that suggests the nearest known one.

## Checks and ranges

`mod check` checks every field against the record's schema and names the file, line and column of each problem:

- every number finite (`nan`, `inf` refused) and within its range; a 32-bit field must fit one (`1e39` does not);
- integers within their range or one of the values the game uses there;
- texts within their length, no control characters; ids of the right kind;
- the rules no single field states (the two jump records keep equal values: change both alike).

The ranges come from the game: a tuning or scoring number may go from a quarter of the smallest to four times the
largest value the game uses for that field, keeping its sign (a value that is never zero stays non-zero); an integer
is one of the game's own values; a list at most twice the longest. The export prints each field's range.

At load the game checks the same, and checks that the riders' physics still reads the patched records. A record that
fails keeps the game's, with the reason in the log (here `tuck.toml` with `TuckedVelocityMultiplier = 9.0`):

```text
content: ssx:tuning/characterpropertiesasset/cp_max not used (TuckedVelocityMultiplier: 9 is out of range: a number 0.2875 … 4.6); the disc's asset is
```

`ssx-assets content sim-id <track> all` loads your enabled mods the way the game does and prints the same lines
without starting the game ([Mod Tools](Mod-Tools)).

## A drop's ground

A `ge_drop` is where a drop is ridden: its track, its start, its lighting, and `Meshes`, the list of its track's
terrain records the level builds the ground and the collision of. A package changes `Meshes` alone:

```toml
# data/ground.toml: a patch of ssx:ge_drop/intimidator_1_1_drop, the Intimidator's drop (the disc's has no list)
Meshes = [
  "ge_meshsubd/intimidator_terrain000_mesh", "ge_meshsubd/intimidator_terrain001_mesh",
  # … through intimidator_terrain009_mesh
]
```

The check (`mod check` and the load) holds the list to:
- 1 to 12 records, each of the drop's **own track's** vault (`ssx:ge_drop/<x>` names its track; the terrain of another
  track is refused), each once;
- their `.subd` files there and parsing;
- the terrain within a level's budget (4 194 304 triangles at the game's refinement; the largest world the game ships
  draws 1 875 056).

Every other field (the track, the start, the lighting, the post-FX, the titles) keeps the disc's value; a patch that
changes one is refused at its line. `ssx-assets content export ssx:ge_drop/<name>` shows the record. A changed `Meshes`
is a simulation field: a server's sim content id tells. [Riding the Intimidator](Riding-the-Intimidator) is a whole
package built on it.

## A rival's catch-up

A race's rivals ride their replays, faster or slower by how far they lead or trail you: the event's rival rows name a
`bot_catchup` curve (`ssx:bot_catchup/hard`, `medium`, `trick`, `tutorial`, `none`, `0x1f882d33`), the speed factor
over the lead. The curve is one field, `0xfc3d2d7f` (the export names it by its key), of eight points:

```toml
# data/catchup.toml: a patch of ssx:bot_catchup/none (the disc's: 1.0 everywhere, no catch-up)
["0xfc3d2d7f"]
count = 5                                   # the points used, 0 … 8; 0 is no catch-up (a factor of 1)
x = [-50.0, -25.0, 0.0, 25.0, 50.0, 50.0, 50.0, 50.0]   # the lead, eight values
y = [1.25, 1.25, 1.25, 1.25, 1.25, 1.25, 1.25, 1.25]    # the factor at each
```

A patch names only the members it changes (`count`, `x`, `y`); a list of `x` or `y` is all eight values, each a
finite number. Near the finish the factor is held between 0 and 1, as in the game. The curve is simulation: a
server's sim content id tells.

## Simulation and servers

Tuning, scoring, drops, an event's rules, a rival's catch-up curve and a helicopter's name (it picks the intro's
animations) change the ride itself (**simulation**); the store, peaks and ranges and an
event's texts and pictures only change what you see (**presentation**).

- In single player every patch applies. A result ridden with simulation patches (or with view content: a night's or
  a whiteout's lighting, a post-FX cube or hook, a material's glow; [Client Mods on
  Servers](Client-Mods-on-Servers#what-changes-what-you-see)) carries the session's **sim content id**, which differs
  from the game's own (`ssx-assets content sim-id <track> <drop>` prints it).
- On a server, the server's policy decides: `[mods] client_mods = "presentation"` (the default) switches simulation
  patches off for its sessions, `"none"` all client mods ([Client Mods on Servers](Client-Mods-on-Servers)).
- With `--mod-dev`, a changed record takes effect at the next ride: a ride reads its rules once, when it starts.

## The camera

The chase camera reads 97 named values of the game's data, its **presets**: how far behind the rider it sits
(`FLT_CameraDistance` 6 m, the far type's `FLT_CameraDistance_Far` 9.9 m, the 1.5P type's `FLT_Camera15PDistance`
4.75 m …), how high, how far ahead it looks, its pitch and how far it may tilt, the fields of view (90° to 105° with the
speed), the near and far planes, how the avalanche pushes it out, the skydive camera's values, and how the picture
sways. Each is a record with one field you change, `Default`:

```toml
[patch]
"ssx:camera/floatasset/flt_cameradistance" = "data/camera.toml"
```

```toml
# data/camera.toml: the normal camera 2 m farther back (the game's is 6.0)
Default = 8.0
```

`ssx-assets content ids --kind camera` lists them; `ssx-assets content export ssx:camera/floatasset/flt_cameradistance`
shows one with its range. The camera's own constants (its filter rates, the speeds of its FOV curve) are part of how
it is built and have no record.

**Ranges.** Every value is bounded by what the camera's code can take: fields of view above 0° and below 180°,
distances above 0 and below 8 000 m (the game's far plane), weights and rates from 0 to 1, pitch offsets from −1 to 1,
angles within ±π; `nan` and `inf` are refused (`data/distance.toml:1:1: error: Default: NaN is not a finite
number`). Some values are checked together, as the camera reads them: the lowest FOV not above the highest (and both
inside 0°…180° with the boost's widening), each near plane below the far plane, each minimum below its maximum, the
distances below the far plane. A group that breaks a rule is read as the game's, and `mod check` says which:

```text
resource.toml:12:1: error: camera presets: FLT_CameraFOVMinPreset 120 / FLT_CameraFOVMaxPreset 105 with FLT_CameraDistance 6 − FLT_CameraDistancePreset 6.4: the FOV range is not ordered or leaves (0°, 180°) (the game reads the disc's values of a group that breaks a rule)
```

**View.** Where the camera is and how wide it sees decides how much of the course you see ahead: 83 presets are view
content ([Client Mods on Servers](Client-Mods-on-Servers#what-changes-what-you-see)). On a server that allows only
your mods' looks they are switched off; alone, a result ridden with them is recorded as one ridden with mods that
change the ride, and `mod check` notes it. The other 14 — how the picture shakes and sways, the framing after the
finish — are looks and always apply. Scripts cannot set a preset.

## Example: faster tucks, longer combos, nearer medals, a better sell price

`ssx-assets mod new my-data --template data` makes the first three patches (and a README); the store patch is added
by hand.

```text
data-patch/
  resource.toml
  data/tuck.toml
  data/combo.toml
  data/medals.toml
  store/info.toml
```

<!-- file: data-patch/resource.toml -->
```toml
[resource]
name = "data-patch"
version = "1.0.0"
title = "Data Patch"
authors = ["Your Name"]
description = "Faster tucks, longer combos, nearer medal distances on Headshot and a better sell price."
api = 1
type = "mod"

# A patch names only the fields it changes. Tuning, scoring, events and drops are changed, never added.
[patch]
"ssx:tuning/characterpropertiesasset/cp_max" = "data/tuck.toml"
"ssx:scoring/scoringsceneopasset/scoringsceneop" = "data/combo.toml"
"ssx:event/exp_antarctica_craddock_drop_7_survive" = "data/medals.toml"
"ssx:store/info" = "store/info.toml"
```

<!-- file: data-patch/data/tuck.toml -->
```toml
# A patch of ssx:tuning/characterpropertiesasset/cp_max: the riders' properties at the top of their stats (each
# rider's value lies between CP_Min's and CP_Max's by the rider's stat). Simulation: a ride with it is not the base
# game's, and a server's sim content id tells.
# The disc's value is 1.15 (`ssx-assets content export ssx:tuning/characterpropertiesasset/cp_max` shows every field
# with its type and range).
TuckedVelocityMultiplier = 1.25
```

<!-- file: data-patch/data/combo.toml -->
```toml
# A patch of ssx:scoring/scoringsceneopasset/scoringsceneop: the scoring's rules. TrickComboLinkTime is how long (in
# ticks, 60 a second) a landed trick waits for the next one to join the combo; the disc's is 240.
TrickComboLinkTime = 300
```

<!-- file: data-patch/data/medals.toml -->
```toml
# A patch of an event's rivals: `ghostdb.csv`'s rows of this ui_drop, by their row (0 first). `score` is the
# rival's value: the time in milliseconds on a race, the points on a trick event, the distance descended in
# millimetres on a survive event. Mount Craddock's "Headshot" is a survive event: the run's descent is ranked against
# the three scores (beat one for bronze, two for silver, all three for gold), and the drop screen's medal targets show
# them. The disc's are 3620851 (row 0, silver), 2068391 (row 1, bronze) and 5382051 (row 2, gold); these put the
# medals at 1 km, 250 m and 2.5 km, so a run that ends early still earns bronze. Only the rows and columns named here
# change; `ssx-assets content export ssx:event/exp_antarctica_craddock_drop_7_survive` shows the event whole.
[rivals.0]
score = 1000000

[rivals.1]
score = 250000

[rivals.2]
score = 2500000
```

<!-- file: data-patch/store/info.toml -->
```toml
# A patch of ssx:store/info, the store's tables. Fields are named by their keys where the game has no name for them;
# `ssx-assets content export ssx:store/info` shows every field with what it is, its type and its range.
# The sell price in percent of the cost (the game's: 22).
0x06671ad9 = 50
```

**What you see.** Riders at the top of their stats tuck faster; tricks link into a combo for 5 seconds instead of 4;
on Mount Craddock's Headshot (Antarctica) the drop screen's medal targets read 250 m, 1 km and 2.5 km; the store buys
items back at half their price. The game's log names each patch when it is used: the event and the store at the
start, the tuning and the scoring when a ride loads (here a ride on Headshot):

```text
content: ssx:event/exp_antarctica_craddock_drop_7_survive: from ssx, patched by data-patch
content: ssx:store/info: 0x06671ad9 from ssx, patched by data-patch
content: the session's sim content id ac0456667aac53b7bfb21631bdefbf2222954340c22c45348c981af920be0eab (508 rows)
content: ssx:scoring/scoringsceneopasset/scoringsceneop: from ssx, patched by data-patch
content: ssx:tuning/characterpropertiesasset/cp_max: from ssx, patched by data-patch
```

`ssx-assets mod check data-patch` prints:

```text
check: 0 errors, 0 warnings, 0 notes; 5 files compared with the disc's and the exports' hashes (0 below 64 bytes not compared)
```

### Variations

- **Rarer items in the store:** the rarity weights are a list of five (out of 1 000): name all five, e.g.
  `0x98af33f3 = [100, 0, 400, 300, 200]` in `store/info.toml`.
- **An item template's price:** patch `ssx:store/template/<name>` (each template's fields are in its export).
- **One rival slower:** `[rivals.1] score = …` on a race event is that rival's time in milliseconds.
- **Everything at once:** `[override]` with an exported record edited whole.

## Next

- [Adding Events](Adding-Events): events, peaks and ranges of your own.
- [Run-Time Items](Run-Time-Items): items made by a script, rolled with the store's templates.
- [Resource Packages](Resource-Packages).
