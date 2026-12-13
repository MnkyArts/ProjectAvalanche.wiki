# Content IDs and Kinds

Everything a mod can add or replace has a **content id**: `<namespace>:<kind>/<path>`, lower case, parts of
`a-z 0-9 _ . -` separated by `/`.

| Namespace | Whose |
|---|---|
| `ssx` | the game's disc |
| `ava` | Project Avalanche's own content (markers, skies, the menu's files) |
| a package's name | that package's additions |

For example `ssx:texture/character/textures/alex_board_00_diffuse` is a board texture of the disc, and
`neon-pack:texture/neon_board` a texture the package `neon-pack` adds.

## Finding ids

- `ssx-assets content ids --kind <kind>` lists the game's ids of one kind; `content export <id> --out <folder>`
  writes one in the format a package supplies, to start from ([Mod Tools](Mod-Tools)).
- In the game, a client script can list them: `listContent("texture")`, `getContent(id)`
  ([Client Script API](Client-Script-API#the-game)).
- With `--mod-dev`, the game's overlay lists your package's overrides and conflicts ([Making a Mod](Making-a-Mod)).
- The ids of the disc follow its file and record names: a texture's id is its path below the disc's folders without
  the extension, a drop's is the drop's name (`ssx:drop/exp_alps_grandgolliat_drop_1_race`).

## Kinds

| Kind | Example id | Files a package supplies | Patch |
|---|---|---|---|
| `texture` | `ssx:texture/character/textures/alex_board_00_diffuse` | `.png` `.jpg` `.jpeg` `.ktx2` `.dds` | |
| `model` | `ssx:model/worlds/geometry/flag_pole_prayer_blua_lod0_geo` | `.glb` `.gltf` | |
| `object` | `ssx:object/flag_pole_prayer_blua_gameobject` | `object.toml` (names its model) | |
| `material` | `ssx:material/rock_basalt_mat` | `.toml` | |
| `character` | `ssx:character/elise` | `.glb` `.gltf` `.toml` | yes |
| `gear` | `ssx:gear/jacket/suit_default_elise` | `.glb` `.gltf` `.toml` | yes |
| `board` | `ssx:board/board_elise_default` | `.glb` `.gltf` `.toml` | yes |
| `anim` | `ssx:anim/anim_all/carv_regular_lean` | `anim.toml` (names its glTF), or a `.glb` / `.gltf` | |
| `trick` | `<package>:trick/<name>` | `trick.toml` | |
| `drop` | `ssx:drop/exp_alps_grandgolliat_drop_1_race` | `.toml` | yes |
| `event` | `ssx:event/exp_antarctica_craddock_drop_7_survive` | `.toml` | yes |
| `ge_drop` | `ssx:ge_drop/intimidator_1_1_drop` | `.toml` (its `Meshes` only) | yes |
| `range` | `ssx:range/alps` | `.toml` | yes |
| `peak` | `ssx:peak/alps_peak_1` | `.toml` | yes |
| `ghost` | `<package>:ghost/<name>` | `.bin` (the game's replay file; `mod rival` makes one from your own ghost) | |
| `store` | `ssx:store/info`, `ssx:store/template/<name>` | `.toml` | yes |
| `map` | `<package>:map/<name>` | `map.toml`, `.glb` `.gltf` | yes |
| `gamemode` | `<package>:gamemode/<name>` | `gamemode.toml` | |
| `lighting` | `ssx:lighting/day_sunny_lighting` | `.toml` | yes |
| `sky` | `ava:sky/scattering` | `.toml`, `.ktx2` `.dds` `.png` `.hdr` `.exr` | |
| `postfx` | `ssx:postfx/<preset>` | `.toml`, `.png` | yes |
| `particles` | `ssx:particles/fx/lynx/fx_airburst` | `.toml`, `.png` `.dds` `.ktx2` | yes |
| `sound` | `ssx:sound/sfx/boardsfx/jump` | `.ogg` `.flac` `.wav` `.mp3` `.m4a`, `sounds.toml` | |
| `music` | `ssx:music/licensed/145` | `.ogg` `.flac` `.wav` `.mp3` `.m4a`, `music.toml` | |
| `movie` | `ssx:movie/<name>` | `.webm` (AV1 video, Vorbis sound) | |
| `ui` | `ssx:ui/views/mainmenu` | `.swf` `.gfx`, `.json` | |
| `font` | `ssx:font/na/din_engschrift_std` | `.ttf` `.otf` | |
| `string` | `ssx:string/txt_main_menu_campaign_desc` | string tables `strings/<language>.toml` | |
| `tuning` | `ssx:tuning/characterpropertiesasset/cp_max` | `.toml` | yes |
| `scoring` | `ssx:scoring/scoringasset/scoring_air_trick_time` | `.toml` | yes |
| `camera` | `ssx:camera/floatasset/flt_cameradistance` | `.toml` | yes |
| `marker` | `ava:marker/ring` | `marker.toml`, `.glb` `.gltf` | yes |
| `track` | `ssx:track/alps0101` | `.toml` | (not read yet, below) |
| `script` | `ssx:script/scripts/eventtype_race` | `.lua` (an `[override]` of the game's own script, [Overriding Game Scripts](Overriding-Game-Scripts)) | |

The extension of each file in an `[add]` or `[override]` entry must be one of its kind's. **Patch** marks the data
records a `[patch]` can change field by field ([Resource Packages](Resource-Packages)).

## Kinds that change the ride

Some kinds change how the game plays, not only how it looks or sounds: `tuning`, `scoring`, `event`, `drop`,
`ge_drop`, `lighting`, `object`, `model`, `character`, `gear`, `board`, `anim`, `trick` and `ghost` (a rival's run).
A server can switch these off for its players' own mods ([Client Mods on Servers](Client-Mods-on-Servers)), and with
them the looks that decide what you can see of the course: the night's and the whiteout's lighting, a post-FX cube or
hook, a material's glow, the `camera` presets that move the view
([what changes what you see](Client-Mods-on-Servers#what-changes-what-you-see)).

## Where each kind is explained

| Kinds | Page |
|---|---|
| `texture`, `model`, `material`, `object` | [Textures and Models](Textures-and-Models) |
| `character`, `gear`, `board`, `store` | [Riders, Gear and Boards](Riders-Gear-and-Boards) |
| `sky`, `lighting`, `postfx`, `particles` | [Skies, Lighting and Shaders](Skies-Lighting-and-Shaders) |
| `sound` | [Sounds](Sounds) |
| `music` | [Adding Music](Adding-Music) |
| `movie` | [Movies](Movies) |
| `ui`, `string`, `font` | [Screens, Strings and Fonts](Screens-Strings-and-Fonts), [Menu Flow](Menu-Flow) |
| `tuning`, `scoring`, `camera`, `drop`, `event`, `ge_drop` (changes) | [Data Patches](Data-Patches), [Riding the Intimidator](Riding-the-Intimidator) |
| `range`, `peak`, `event`, `drop`, `ghost` (added) | [Adding Events](Adding-Events) |
| `anim`, `trick` | [Animations and Tricks](Animations-and-Tricks) |
| `map`, `marker` | [Making a Map](Making-a-Map) |
| `gamemode` | [Making a Gamemode](Making-a-Gamemode) |

## Not yet

- `track` entries (a disc track's terrain and objects, `ssx:track/alps0101`) are accepted in a package, but the game
  does not read them from packages yet: they have no effect. A map shows a disc track's distant mountains with its
  `midground` key instead ([Making a Map](Making-a-Map)).
- `script`: the game reads only overrides of its own scripts (`ssx:script/<path>`, a `.lua` file; [Overriding Game
  Scripts](Overriding-Game-Scripts)). Luau scripts of your own go in `[scripts]`, not in `[add]`.
