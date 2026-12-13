# Adding Events

A package can add **ranges** (the mountain ranges on the globe), **peaks** in them and **events** (drops) on those
peaks, with rivals to beat and medals to win, the way the game's own downloadable ranges did. Changing the game's own
events is on [Data Patches](Data-Patches).

## The records

| Kind | Added as | Holds itself | Rules |
|---|---|---|---|
| `range` | `[add] "range/<name>"` | the globe, its place, its name, selectable | longitude −180 to 180, latitude −90 to 90; the rest comes from the game's default range |
| `peak` | `[add] "peak/<name>"` | all 18 fields of its layout | its range is a range on the globe (yours or the game's) |
| `event` + `drop` | `[add] "event/<name>"` and `"drop/<name>"` (the same name) | the 18 layout fields, the drop screen's point, its peak | drop type 0 (Explore: the only type the game both opens and lists on a menu's globe); a track drop (`ge_drop`) of the game or your map; its peak on a range on the globe; each rival's ghost exists |

- References name a game record as the export writes it (`"peak/alps_peak_1"`) or one of yours by id
  (`"my-pack:peak/top"`).
- Every record is in your namespace; its key must be no game record's and no other package's.
- **Caps:** 32 ranges, 128 peaks and 512 events a package.
- A record that fails a rule is left out with its reason, and so is everything that names it.

**Start from an export.** `ssx-assets content export ssx:event/<name>` (and `ssx:drop/…`, `ssx:peak/…`,
`ssx:range/…`) writes a game record whole, with each field's type and range. Copy it into your package, change what
makes it yours, and add it. Fields the game has no name for are written by their key (`0x8296da5a`); keep them so.

## Fields you will change

| Record | Field | What |
|---|---|---|
| range | `0x49635fff` | `"globe/earth"`: the range is on the globe |
| range | `0x5a70806e` | `[longitude, latitude]` |
| range | `0x4a5473b5` | its name, a string id of your package |
| range, peak | `0x0e5407b9` | selectable |
| peak | `0xab6b2547` | its range |
| peak | `0x4785ff31`, `0x31baf20e` | its name and its line of information, string ids |
| peak | `0xc181c790` | its picture on the drop screen: one of the game's peak pictures or a texture of your package (PNG or JPEG) |
| drop | `0x8296da5a` | its peak |
| drop | `0x5a0bdb1e` | its point on the drop screen, `[x, y]`; not `[0, 0]` |
| drop | `DropType` | 0 (Explore); any other type is refused |
| drop | `0xb9c2cfc5` | the track drop it rides (`"ge_drop/…"`) |
| event | `title` | its name: a string id of your package (below) |
| event | `0xafd5ef64`, `0x4375dfca` | the name and text the HUD, loading screen and results show |
| event | `[rivals.N]` | the rivals: `score`, `ghostid`, `characterid` … ([Data Patches](Data-Patches#example-faster-tucks-longer-combos-nearer-medals-a-better-sell-price)) |
| event | `start`, `lighting`, `seams` | where its drop starts, the light it is ridden in, its terrain's cracks closed ([below](#start-lighting-and-seams)) |

**The event's title.** The globe, the drop panel and the drop list show `title`. It is a string of your own package
that your English table has (other languages fall back to it): one line of plain text, 1 to 64 characters within 256
bytes, no control or invisible characters, no markup. A game event cannot be given a `title`; it keeps its own name.

## Start, lighting and seams

Three fields an added event on one of the game's track drops may hold (none of them on a game event):

```toml
# event_first.toml: the event's own fields as above, then
lighting = "ssx:lighting/day_sunny_lighting"     # the light its drop is ridden in
seams = true                                     # the drawn cracks under 10 cm closed

[start]                                          # only on a drop the game starts at the origin
position = [2.0, 0.5, -3.0]                      # on test_scene's drop, over its ground
heading = [0.0, 0.0, 1.0]
```

- **`lighting`**: one of the game's 39 time-of-day presets (`ssx-assets content ids --kind lighting`). It lights this
  event's drop alone; the other events on the same track drop and the menus keep theirs. To change a preset itself,
  patch it ([Skies, Lighting and Shaders](Skies-Lighting-and-Shaders)).
- **`start`**: a position and a heading. The game starts a drop from the start places its track has; a drop that
  reaches none starts at the origin (on the disc only `test_scene`'s). Only such a drop takes a `start`; on any other
  it is refused. The position stands on the drop's ground (at most 152.374 m above it and 0.387 m in it, the game's
  own starts' range), strictly inside the track's bounds; the heading is of length 1 and level (y within ±0.015).
  Every event on that drop then starts there; two events giving it different starts: the second is refused.
- **`seams`**: the developers' test tracks left some patches of their ground unstitched, and their edges open into
  cracks. `seams = true` closes the cracks **under 10 cm** between patches the game's data marks as neighbours, in the
  drawn ground only (the ride keeps the game's surface). Wider openings are the data as the disc has it and stay
  open: a package that wants that ground whole brings its own ([Making a Map](Making-a-Map)). It is view content: a
  result ridden with it is marked as ridden with mods that change play.

**Rivals on a game drop.** The `[rivals.N]` of an added event on a game drop may name a replay of your package
(`ghostid = "my-pack:ghost/fast"`, [Mod Tools](Mod-Tools#mod-rival)) beside the drop's own rivals. Its run must start
within 33.18 m of the start place its row names (`startingidx`; the game's own rivals start 1.37–33.18 m from
theirs). On a drop that starts at the origin, an event with your own replays must give a `start`.

## Progress and ghosts

Your events' medals, scores and purchases, your peaks' and ranges' progress and your own best runs' ghosts are kept
beside the save (`<save>.mods.toml` and `<save>.mods.ghosts`), never in the game's own save. A package you remove
leaves its entries there; installed again, the progress is back.

## Example: a range, a peak and an event of your own

A range shows on the globe in Free Ride once it holds an event, and in Explore once one of its peaks holds an Explore
drop (`DropType = 0`): the globe of Explore opens a range by its Explore drops. So this package adds all four records:
the range in the far north, a peak on it and a race on that peak, an Explore drop. `mod check` warns of an added range
no Explore drop of the package opens. The peak and the drop start from exports of the game's records
(`content export ssx:peak/alps_peak_1`, `ssx:drop/exp_alps_vorassay_drop_1`) with the lines marked `# changed`; the
event holds only the fields an added event must hold.

```text
north-range/
  resource.toml
  records/range_north.toml
  records/peak_top.toml
  records/drop_first.toml
  records/event_first.toml
  strings/en.toml
```

<!-- file: north-range/resource.toml -->
```toml
[resource]
name = "north-range"
version = "1.0.0"
title = "The North"
authors = ["Your Name"]
description = "A new range on the globe, in the far north, with a peak and a race."
api = 2
type = "mod"

# A drop and its event share one name.
[add]
"range/north" = "records/range_north.toml"
"peak/top" = "records/peak_top.toml"
"drop/first" = "records/drop_first.toml"
"event/first" = "records/event_first.toml"
```

<!-- file: north-range/records/range_north.toml -->
```toml
# An added range: the four fields a range holds itself. Everything else (its scene, its lighting, its helicopter)
# comes from the game's default range.
0x49635fff = "globe/earth"          # on the globe: without it the range has no node
0x5a70806e = [25.0, 69.0]           # where: longitude -180 to 180, latitude -90 to 90 (here northern Norway)
0x4a5473b5 = "north-range:string/north"   # its name, a string of this package
0x0e5407b9 = true                   # selectable on the globe
```

<!-- file: north-range/records/peak_top.toml -->
```toml
# A peak: the export of ssx:peak/alps_peak_1, its range, name and line of information changed.
0x0e5407b9 = true
0x1b2b75b8 = false
0x31baf20e = "north-range:string/top_info"    # changed
0x4785ff31 = "north-range:string/top"         # changed
0x630f3bf4 = [0.19, 1198.65, -77.84]
0x8ecdeeea = [12.94, 1215.35, -95.38]
0x970e8ceb = 53.0
0x974639e4 = [12.85, 1215.52, -96.36]
0x9ec42b55 = 29.3
0x9ef14ab2 = [-0.39, 1198.64, -78.65]
0xab6b2547 = "north-range:range/north"        # changed
0xbad1aea6 = [3.8, 1216.35, -98.65]
0xbd23c427 = 90.0
0xbd4656e0 = [3.44, 1216.53, -99.57]
0xc181c790 = "assets/peak/alps_1.dds"
0xc1ff08ad = "audio_game_info/alps_peak_1"
CampaignPeakType = 1
position = [25700.67, 4544.159, -31474.42]
```

<!-- file: north-range/records/drop_first.toml -->
```toml
# A drop: the export of ssx:drop/exp_alps_vorassay_drop_1 (it rides that drop's course), with its peak and its point.
0x45b5f74a = [0.0, 0.0, 0.0]
0xb9c2cfc5 = "ge_drop/0xded6aa57"
0xc8b48ed3 = "topleft_race"
0xe5fa2b74 = "ssx_explore"
0xf2c43d5f = "alps_vorassay"
DropTimeOfDay = 2
DropType = 0                          # Explore: open from the start
DropWarning = 0
0x8296da5a = "north-range:peak/top"   # changed: its peak
0x5a0bdb1e = [640.0, 300.0]           # changed: its point on the drop screen
```

<!-- file: north-range/records/event_first.toml -->
```toml
# An event: its name on the globe, the drop panel and the drop list (title), and the fields an added event must hold.
title = "north-range:string/first"
0x12bccfb5 = 32767
0x2a38bb0c = false
0x4375dfca = "north-range:string/first_body"   # the HUD's and loading screen's text
0x6225684a = 0
0x63180fcc = true
0x89d02fa4 = false
0xafd5ef64 = "north-range:string/first"        # the HUD's and loading screen's name
0xb6939ded = 0
0xf1fac946 = 2
EventType = 6
```

<!-- file: north-range/strings/en.toml -->
```toml
# The package's own strings in English.
north = "The North"
top = "North Top"
top_info = "A peak of the north."
first = "First Light"
first_body = "Ride it your way."
```

**What you see.** In **Free Ride** the globe has a new label, **The North**, above Scandinavia; the stick moves the selection to it as
to any range. A opens it: the drop panel's **Event Peak** names **North Top** with "A peak of the north." and the
picture of the game's peak it was exported from. A again shows the drop **First Light: RACE IT!** with its medal
targets, and A once more goes to the equipment screen to ride it. The range's backdrop is the default range's plain
mountain until you give it a scene (below).

`ssx-assets mod check north-range` prints:

```text
check: 0 errors, 0 warnings, 0 notes; 6 files compared with the disc's and the exports' hashes (0 below 64 bytes not compared)
```

A record without a field it must hold is refused by name: `north-range:event/first: the record lacks 2 field(s):
0xf1fac946, EventType`.

### Variations

- **The range's own scene:** copy the scene fields of a game range's export (`content export ssx:range/alps`:
  `0xe18829b5` the scene, `0xe423d1bb` and `0xfae6ca59` the camera, `helicopter`, `postfx` …) into
  `range_north.toml`; the peak's camera fields fit the scene they were exported with.
- **A picture of your own** for the peak: add a texture (`"texture/peaks/top" = "textures/top.png"`) and name it in
  `0xc181c790`.
- **Rivals:** copy the `[rivals.N]` tables of a race's export into the event; each `ghostid` must name a replay that
  exists ([Mod Tools](Mod-Tools#mod-rival) makes one from your own run).

## Next

- [Data Patches](Data-Patches): change the game's own events.
- [Making a Map](Making-a-Map): an event on a map of your own.
- [Riding the Intimidator](Riding-the-Intimidator): a game drop given its ground, an event in a light of its own and
  a rival of your own.
