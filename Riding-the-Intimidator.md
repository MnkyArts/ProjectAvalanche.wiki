# Riding the Intimidator

The game ships a track it never lets you ride: the **Intimidator** (the track folder `intimidator`). Its ten pieces
of terrain are on the disc, but its drop, `ssx:ge_drop/intimidator_1_1_drop`, lists none of them, so the game has no
ground to build there and no event of the game rides it. This page builds a package that gives the drop its ground
and adds a race on it, lit by a day of the Rockies, with your own run as its rival once you have one.

## The package

```text
intimidator/
  resource.toml
  data/ground.toml        the drop's ground: a patch of the game's drop record
  records/drop.toml       where the race is listed
  records/event.toml      the race
  strings/en.toml         its name and text
```

<!-- file: intimidator/resource.toml -->
```toml
[resource]
name = "intimidator"
version = "1.0.0"
title = "The Intimidator"
authors = ["Project Avalanche"]
description = "The game's hidden Intimidator track as a race on the Rockies' first peak: its ground, and a rival of its own."
api = 2
type = "mod"

[add]
"drop/race" = "records/drop.toml"
"event/race" = "records/event.toml"

[patch]
# the Intimidator's drop: the disc's has no Meshes list, so no ground; these are its track's ten terrain records
"ssx:ge_drop/intimidator_1_1_drop" = "data/ground.toml"
```

<!-- file: intimidator/data/ground.toml -->
```toml
# the ten terrain records of intimidator_track.vlt, in file order
Meshes = [
  "ge_meshsubd/intimidator_terrain000_mesh", "ge_meshsubd/intimidator_terrain001_mesh",
  "ge_meshsubd/intimidator_terrain002_mesh", "ge_meshsubd/intimidator_terrain003_mesh",
  "ge_meshsubd/intimidator_terrain004_mesh", "ge_meshsubd/intimidator_terrain005_mesh",
  "ge_meshsubd/intimidator_terrain006_mesh", "ge_meshsubd/intimidator_terrain007_mesh",
  "ge_meshsubd/intimidator_terrain008_mesh", "ge_meshsubd/intimidator_terrain009_mesh",
]
```

<!-- file: intimidator/records/drop.toml -->
```toml
# where the race is ridden: the Intimidator's drop, shown on the Rockies' first peak
0x45b5f74a = [0.0, 0.0, 0.0]
0xb9c2cfc5 = "ge_drop/intimidator_1_1_drop"
0xc8b48ed3 = "bottom_race"
0xe5fa2b74 = "ssx_explore"
0xf2c43d5f = "rockies"
DropTimeOfDay = 2
DropType = 0
DropWarning = 0
0x8296da5a = "peak/rockies_peak_1"
0x5a0bdb1e = [640.0, 300.0]
```

<!-- file: intimidator/records/event.toml -->
```toml
# a race: its title, its goal, the race's scripts (those of the game's races)
title = "intimidator:string/race"
0x0e24143e = ["common/track_environment/drop_event_type.lua", "eventtype_race.lua", "outro_standard_celebration.lua"]
0x12bccfb5 = 32767
0x2a38bb0c = false
0x4375dfca = "intimidator:string/race_body"
0x6225684a = 0
0x63180fcc = true
0x89d02fa4 = false
0xafd5ef64 = "intimidator:string/race"
0xb6939ded = 0
0xf1fac946 = 1
EventType = 6
# its light: the day of the Rockies' first drop (the disc's Intimidator drop names dusk_purple_lighting)
lighting = "ssx:lighting/day_sunny_lighting"
```

<!-- file: intimidator/strings/en.toml -->
```toml
race = "The Intimidator"
race_body = "The track the game never let you ride. Beat your own run to the bottom."
```

**The ground.** `data/ground.toml` changes one field of the game's drop record, `Meshes`: the terrain records the
level builds its ground and its collision from. The ten are the records of the Intimidator's own track
(`ssx-assets content export ssx:ge_drop/intimidator_1_1_drop` shows the drop; the records are named after their
files). A list may only name records of the drop's own track, each once, 1 to 12 of them, and the ground they make
must fit a level's budget of 4 194 304 triangles; the Intimidator's ten make 607 448.

**The start.** The Intimidator has a start place of its own, so the event gives none; a `start` is only taken on a
drop that has none ([Adding Events](Adding-Events#start-lighting-and-seams)).

**The light.** `lighting` names one of the game's presets; the race is lit by it, while the drop's colour grading
stays. Without the line the race is ridden at the dusk the disc names for the drop.

## Check and install

```text
ssx-assets mod check intimidator
check: 0 errors, 0 warnings, 0 notes; 5 files compared with the disc's and the exports' hashes (0 below 64 bytes not compared)

ssx-assets mod install intimidator
installed intimidator 1.0.0 into …/Mods/intimidator (5 files, 2069 bytes; content index absent)
```

When the game loads the package, its log says what it took:

```text
content: ssx:ge_drop/intimidator_1_1_drop: from ssx, patched by intimidator
content: intimidator:event/race: added
terrain: drop 0x2596d667 draws 10 of 10 files
```

## Riding it

The drop record puts the race on the Rockies' first peak (`peak/rockies_peak_1`). It starts like any race of
the game: the helicopter (the pilot Wizard) flies you in, the ready loop, GO. The finish lies 1 594 m below the
start; the HUD counts the metres left (1,498 eleven seconds in).

The ground is the disc's own, and it is unfinished: the developers never stitched many of its pieces together, so
the course shows openings between them (2 033 of 10 cm or more, most of them wider than a metre). They are the data
as the disc has it; `seams = true` closes only cracks under 10 cm and leaves these open, since closing them would
make up ground the game never had.

The course is a narrow channel that winds down the mountain, with basins a rider has to jump or push out of. Nobody
has ridden it to the finish in the port yet: the port's test riders stop in its basins (the farthest about 430 m down,
a quarter of the way). If you finish it, your run can become its rival (below).

## Your run as its rival

A finished run of an added event is kept beside your save. `mod rival` turns it into a replay of your package and a
row of the race's rivals ([Mod Tools](Mod-Tools#mod-rival)):

```text
ssx-assets mod rival intimidator intimidator:event/race --save <your save file> --name my_run --character griff
```

It writes `ghosts/my_run.bin`, adds `"ghost/my_run"` to the package and a `[rivals.0]` row to `records/event.toml`,
and keeps the change only when `mod check` still passes. Install the package again and the race has its rival, on
the HUD's leaderboard beside you, and its time becomes the gold medal's. Its run must start within 33.18 m of the
start place its row names, as the game's own rivals do.

These steps were tried on an added race on a game drop the port's test rider does finish (the Alps' Vorassay ground):
the run kept, exported as a rival, checked, and raced again against it.

## What changes play

`Meshes`, `lighting` and the rivals are simulation fields ([Data Patches](Data-Patches#simulation-and-servers)):
where a policy switches simulation patches off, the drop has no ground again. The Intimidator is no track of the
game's member list, so a session on it has no sim content id (the game's log says so).

## Next

- [Adding Events](Adding-Events): an event's start, lighting, seams and rivals.
- [Data Patches](Data-Patches#a-drops-ground): a drop's ground.
- [Mod Tools](Mod-Tools#mod-rival): `mod rival`.
