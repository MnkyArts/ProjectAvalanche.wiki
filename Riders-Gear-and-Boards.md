# Riders, Gear and Boards

A package can change how a rider, a piece of gear or a board looks, change their records (name, price, stats), or add
riders, gear and boards of its own that the store sells and the save keeps. What drives a rider stays the game's: the
animations, the physics and the scenes play on the game's skeleton, and a look of yours is put on it.

For colours, finishes and glows set by a script at run time, see [Item Looks](Item-Looks); for boards and suits made
by a script, [Run-Time Items](Run-Time-Items).

## Ids

| Kind | Ids | |
|---|---|---|
| `character` | `ssx:character/<name>` | the 12 riders: alex, eddie, elise, griff, kaori, mac, moby, psymon, tane, travis, tyler, zoe |
| `gear` | `ssx:gear/<name>` | 29 items (wingsuits, ice axes, armour, suits …) |
| `board` | `ssx:board/<name>` | 24 boards |

`ssx-assets content ids --kind gear` lists them; `content export ssx:character/elise --out <dir>` writes Elise's model
(with the whole skeleton), her record and her materials from your copy of the game, as a reference to model against.
Exported files may not be shipped. An item whose look has no mesh in the game (Tane's armour) exports its record alone.

## An entry: a model, a record, or both

```toml
[override]
"ssx:character/elise" = { model = "characters/elise_new.glb" }       # a new look; her record stays the game's
[patch]
"ssx:board/<name>" = "boards/cheaper.toml"                           # some fields of the record
[add]
"character/sam" = { model = "characters/sam.glb", data = "characters/sam.toml" }   # an added rider needs both
```

## Models on the riders' skeleton

A rider, gear or board model is a glTF file skinned to the riders' skeleton (286 joints, by name). Export a rider to get
the skeleton, and keep its bind pose: a joint moved by more than 1 mm, or turned or scaled, is refused (a changed
skeleton would change the ride).

| Rule | |
|---|---|
| Joints | named as the game's; a name the skeleton lacks is refused |
| Weights | `JOINTS_0` / `WEIGHTS_0`; at most 4 influences a vertex; float weights within 0.001 of a sum of 1 |
| Parts | each mesh node is a part in a boarder slot: its `ava_slot` custom property, else its name |
| Slots | `head`, `hair`, `eyes`, `headgear`, `jackets`, `pants`, `gloves`, `boots`, `goggles`, `headlamp`, `protection`, `thermal`, `oxygentank`, `iceaxe`, `wingsuit`, and `snowboard` for a board |
| Caps | 64 skins a file; 256 joints a part; 2¹⁸ vertices a primitive, 2²⁰ vertices and triangles in all; LODs as `_lod1` … |

A character has no `snowboard` part. A gear item's parts are in its type's slots (a suit: `jackets` and `pants`). A
board is weighted to `Board` and the joints below it (the flex joints), or not skinned and then wholly on `Board`.

**Materials.** A glTF material bound in `[materials]` must be a `material.toml` of the character family:

| Key | Values |
|---|---|
| `effect` | `player_body.fx`, `player_hair.fx`, `player_eye.fx`, `player_apparel.fx`, `player_board.fx`, `player_wingsuit.fx`, `player_secondary.fx` |
| `[textures]` | `diffuseTexture`, `normalTexture`, `specularTexture`, `ambOcclusionTexture` |
| `[parameters]` | `specularIntensity`, `specularEccentricity`, `glowEnable`, `glowIntensity`, `glowColour`, `rimMult` |
| `shader` | a character-family hook ([Skies, Lighting and Shaders](Skies-Lighting-and-Shaders#the-character-family)) |

An unbound material is mapped by the part's slot (head `player_body`, hair `player_hair`, eyes `player_eye`, a board
`player_board`, the wingsuit `player_wingsuit`, the rest `player_apparel`), its base colour texture as
`diffuseTexture`.

## `character.toml`

| Key | Type | What |
|---|---|---|
| `stands_in_for` | a game rider's id | required of an added rider: where the game needs a rider by name, yours rides as this one |
| `face` | a game rider's id | whose face its skin binds to (default the stand-in) |
| `voice` | a game rider's id | whose speech it speaks (default the stand-in) |
| `default_board` | a board id | the board it starts with |
| `[voice_lines]` | speech event id = sound id | its own lines ([Sounds](Sounds)); at most 1 024 |
| `[outfit]` | slot = gear id or `"none"` | slots without an item: a package's gear look, or nothing (not `iceaxe`, `oxygentank`, `wingsuit`) |
| `[career]` | table | the rider record, below |
| `[materials]` | glTF material = material id | |

`[career]`:

| Key | Type | Default | What |
|---|---|---|---|
| `title` | a string id | (required) | the name shown ([strings](Screens-Strings-and-Fonts#strings)); without the string, `display_name` shows |
| `display_name` | 1 to 32 of `A–Z a–z 0–9 space . _ -`, a letter first | (required) | unique among riders |
| `description` | a string id | none | |
| `cost` | 0 to 100 000 000 | (required) | credits |
| `locked` | boolean | `false` | `true`: bought for its cost in the rider select; `false`: offered without a purchase |
| `default` | boolean | `false` | listed by the store while not owned |
| `stat_bonuses` | up to 16 `[stat, value]` | `[]` | stat 0 to 36 (−1 empty), value 0 to 255 |
| `portrait` | a texture id | none | the rider select and the store (the game's are 88 × 256) |
| `round_icon`, `icon` | texture ids | none | the globe's and HUD's round icon; the gamertag icon |

## `gear.toml` and `board.toml`

| Key | Type | Default | What |
|---|---|---|---|
| `slot` | `wingsuit`, `iceaxe`, `armour`, `thermal`, `oxygen`, `headlamp`, `pulsegoggles`, `jacket` (a suit), `pants` | (required in gear.toml) | a `board.toml` has none |
| `title` | a string id | (required) | |
| `rider` | a rider id | none | the rider it is for; none: every rider |
| `locked`, `default` | booleans | `false` | as a rider's |
| `level` | 0 to 9 | 0 | the rider level the store sorts by |
| `quality` | 0 to 4 | 0 | |
| `cost` | 0 to 100 000 000 | (required) | |
| `attributes` | up to 16 `[stat, value]` | `[]` | the item's stats |
| `icon` | a texture id | none | the equipment screen's icon |
| `[materials]` | glTF material = material id | | |

**The stats** (`stat` in `stat_bonuses` and `attributes`):

| | | | |
|---|---|---|---|
| 0 BoardSpeed | 1 BoardBoost | 2 BoardTricks | 3 BoardStability |
| 4 BoardCarving | 5 WingsuitLift | 6 WingsuitSpeed | 7 WingsuitDurability |
| 8 IceAxeDig | 9 IceAxeAdhesion | 10 IceAxeDragReduction | 11 ArmourDamageReduction |
| 12 ArmourHealthRegen | 13 ArmourDragReduction | 14 ThermalLossModifier | 15 ThermalGainModifier |
| 16 ThermalDragReduction | 17 OxygenLossModifier | 18 OxygenGainModifier | 19 OxygenDragReduction |
| 20 HeadLampConeAngle | 21 HeadLampLightDistance | 22 HeadLampIntensity | 23 PulseGogglesRange |
| 24 PulseGogglesProximity | 25 PulseGogglesIntensity | 26 AntiGravity | 27 UberTricks |
| 28 TrickPointBonus | 29 NightVision | 30 Glowing | 31 BoostBonus |
| 32 MaxRewindCountBonus | 33 TrickyBonus | 34 BigHead | 35 BigHands |
| 36 BigHeadAndHands | | | |

## In a session, and in the save

- **Stats change the ride.** Stat bonuses and item stats are simulation: on a server they count only when its policy
  allows client mods' simulation (`[mods] client_mods = "any"`); with the default, a session rides with the game's
  values ([Client Mods on Servers](Client-Mods-on-Servers)).
- **Other players see the stand-in.** An added rider is sent as its stand-in, so other players see the game's look of
  that rider.
- **The save stays the game's.** What the profile holds of your package (an added rider owned, a slot holding your
  item) is kept in a file beside the save, `<save>.mods.toml`. Removing the mod leaves its entries there untouched;
  installing it again brings them back.
- **Budget.** The riders' looks of a level share its model budget with the track; a look over it is drawn as the
  game's, with its numbers in the log and from `mod check`.

## Example: an added rider with a board of her own

`ssx-assets mod new sam-rider --template character` makes the rider's model (a mannequin of boxes along the bones,
skinned to the skeleton of your copy of the game), her portrait, her record and its strings (`strings/en.toml`: her
name and bio); `mod new <other> --template board` makes a board model skinned to the flex joints, copied in as
`boards/sam.glb`. The board's record and string and the changes below are written by hand.

```text
sam-rider/
  resource.toml
  characters/sam.glb              (the template's mannequin)
  characters/sam.toml
  boards/sam.glb                  (the board template's board)
  boards/sam.toml
  textures/portraits/sam.png      (the template's portrait)
  strings/en.toml
```

<!-- file: sam-rider/resource.toml -->
```toml
[resource]
name = "sam-rider"
version = "1.0.0"
title = "Sam the Rider"
authors = ["Your Name"]
description = "Sam, a rider of her own with her own board, for sale in the rider select."
api = 1
type = "mod"

[add]
"character/sam" = { model = "characters/sam.glb", data = "characters/sam.toml" }
"board/sam" = { model = "boards/sam.glb", data = "boards/sam.toml" }
"texture/portraits/sam" = "textures/portraits/sam.png"
```

<!-- file: sam-rider/characters/sam.toml -->
```toml
# Sam, a rider of this package. Where the game needs a rider by name (the physics, the scenes, the animations, other
# players' screens in a session) Sam rides as Elise; everywhere else Sam is Sam.
stands_in_for = "ssx:character/elise"
# Sam's skin binds to Elise's face, and Sam speaks with Elise's voice (both the stand-in's by default).
# face = "ssx:character/elise"
# voice = "ssx:character/elise"
# The board Sam starts with.
default_board = "sam-rider:board/sam"

# Slots Sam wears nothing on, without an item equipped there.
[outfit]
headgear = "none"

# The rider record: the rider select, the store and the save read it.
[career]
title = "sam-rider:string/name"
description = "sam-rider:string/bio"
display_name = "Sam"
cost = 1000
locked = true
default = true
stat_bonuses = []
portrait = "sam-rider:texture/portraits/sam"
```

<!-- file: sam-rider/boards/sam.toml -->
```toml
# Sam's board. A board.toml has no slot.
title = "sam-rider:string/board"
locked = false
level = 0
quality = 0
cost = 750
# [GearStat, value] pairs: BoardSpeed 0, BoardBoost 1, BoardTricks 2, BoardStability 3, BoardCarving 4. They change
# the ride; a server's policy decides whether they count there.
attributes = []
```

<!-- file: sam-rider/strings/en.toml -->
```toml
# The package's own strings in English: "<key>" is looked up as "sam-rider:string/<key>".
name = "Sam"
bio = "Sam learned to ride on a mannequin made of boxes. It shows."
board = "Sam's Board"
```

**What you see.** Pick a drop and go on to the equipment screen: the riders' row has a card **Sam** with your portrait (here
the template's blue placeholder). Its text is the bio, "Sam learned to ride on a mannequin made of boxes. It shows.",
the perks line is empty (`stat_bonuses = []`), and the price is **Purchase 1,000**. A buys Sam: the credits go down
by 1,000 and the card is Sam's to ride from then on. Pick Sam and **Start Run**: in the helicopter Sam is your model
(here the template's mannequin, with a box for a head) in the suit Sam wears as Elise's stand-in.

`ssx-assets mod check sam-rider` prints:

```text
sam-rider/boards/sam.glb: note: 1 LODs, 1 parts, 392 vertices, 196 triangles, 1 skins of [11] joints
sam-rider/boards/sam.glb: note: sam-rider:board/sam: binds to the riders' skeleton: 1 parts in 1 LODs, at most 11 joints a part
sam-rider/characters/sam.glb: note: 1 LODs, 5 parts, 504 vertices, 252 triangles, 5 skins of [4, 2, 2, 9, 4] joints
sam-rider/characters/sam.glb: note: sam-rider:character/sam: binds to the riders' skeleton: 5 parts in 1 LODs, at most 9 joints a part, 5 on elise's face offsets
sam-rider/resource.toml:11:1: note: sam-rider:character/sam: takes 756 vertices, 252 triangles, 21 joints, 32592 bytes held, 0 bytes of images of a level's budget
sam-rider/resource.toml:12:1: note: sam-rider:board/sam: takes 588 vertices, 196 triangles, 11 joints, 25008 bytes held, 0 bytes of images of a level's budget
check: 0 errors, 0 warnings, 6 notes; 7 files compared with the disc's and the exports' hashes (0 below 64 bytes not compared)
```

### Variations

- **A new look for a game rider:** `[override] "ssx:character/zoe" = { model = "characters/zoe_new.glb" }`, the model
  made from Zoe's export.
- **A free rider:** `locked = false`, and Sam is offered without a purchase.
- **Her own lines:** `[voice_lines] "ssx:sound/speech/eng/pilot_and_rider_eventdef_eng/vox_character_end_run_positive"
  = "sam-rider:sound/yes"` with `[add] "sound/yes" = "sounds/yes.ogg"`.
- **A suit:** `mod new my-suit --template gear` makes a jacket and pants on the skeleton with a `gear.toml` of
  `slot = "jacket"`.

## Next

- [Item Looks](Item-Looks): recolour what a rider wears from a script.
- [Run-Time Items](Run-Time-Items): boards and suits a script makes.
- [Screens, Strings and Fonts](Screens-Strings-and-Fonts).
