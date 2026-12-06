# Mod Tools

The mod tools make, check, pack and install packages, list the game's content ids, and export a piece of your own
copy of the game as a starting point. They are one command-line program, `ssx-assets`, with three helpers beside it:
`ssx-script-check` for scripts, `ssx-map-check` for maps and `ssx-shader-check` for shaders.

All four are in the game's download, beside the launcher; keep them together, as `ssx-assets` runs the helpers from
its own folder (and, to check a movie, the game's movie decoder `avalanche-movie` beside them). They have no window:
open a terminal in that folder and run them there.

```text
.\ssx-assets.exe --help        (Windows)
./ssx-assets --help             (Linux)
```

The pages write `ssx-assets` for either.

## Before you start

- **The game data.** `mod check`, `content ids` and `content export` read your copy of the game, the folder the
  launcher's setup made, and find it as the launcher does: the folder you chose in the launcher, else `GameData` in
  your Project Avalanche folder (`%LOCALAPPDATA%\Project Avalanche\GameData` on Windows,
  `~/.local/share/project-avalanche/GameData` on Linux). `--data` names another:

  ```text
  ssx-assets mod check my-mod --data "D:\Games\SSX data"
  ```

- **The Project Avalanche folder** is where `mod install` installs (`Mods/`) and where `content export` records what
  it exported. The tools find it as the game does; set `PROJECT_AVALANCHE_HOME` to use another.

## `content ids`: what you can replace

```text
ssx-assets content ids [--kind KIND] [--grep TEXT] [--data DIR] [--out FILE]
```

Lists the game's content ids, one per line: `id`, kind and where it comes from, separated by tabs.

```text
ssx-assets content ids --kind texture --grep board_b0
```

```text
id	kind	source
ssx:texture/character/textures/custom_0000_board_b0_diffuse	texture	cache8/data/xenon/gameexplorer/character/textures/custom_0000_board_b0_diffuse.xpr
ssx:texture/character/textures/custom_0001_board_b0_diffuse	texture	cache8/data/xenon/gameexplorer/character/textures/custom_0001_board_b0_diffuse.xpr
ssx:texture/character/textures/custom_0002_board_b0_diffuse	texture	cache8/data/xenon/gameexplorer/character/textures/custom_0002_board_b0_diffuse.xpr
…
ssx:texture/character/textures/custom_0078_board_b0_diffuse	texture	cache8/data/xenon/gameexplorer/character/textures/custom_0078_board_b0_diffuse.xpr
```

79 ids in all. The count, the time and the ids per kind go to the error stream, so `--out FILE` or a pipe gets only
the table; `--detail` adds how each part of the game was read.

## `content export`: a starting point

```text
ssx-assets content export <id> [--out DIR] [--data DIR] [--blocks]
```

Writes one piece of your copy of the game in an open format, for your own work:

| Kind | Files |
|---|---|
| `texture` | a PNG (a DDS for normal maps and cube maps, or with `--blocks` the GPU blocks as they are) |
| `model` | a `.glb` |
| `object` | a `.glb`, `object.toml` and its `material.toml`s |
| `material` | `material.toml` |
| `lighting`, `postfx` | `lighting.toml`; `postfx.toml` and its colour cube as a PNG strip |
| `particles` | `particles.toml` |
| `sound` | the sound's samples (WAV) and `sounds.toml` |
| `music` | a WAV and `music.toml` |
| `ui` | the screen's movie (`.gfx`) |
| `string` | the strings of an id prefix (`ssx:string/txt_main_menu`) as `strings/<language>.toml` |
| `tuning`, `scoring`, `event`, `drop`, `peak`, `range`, `store` | `<kind>/<path>.toml` with each field's type and range |
| `anim` | a `.glb` and `anim.toml` |

**Exports are for you, not for sharing.** Every exported file is recorded in your Project Avalanche folder's
`exports.tsv`, and `mod check`, `mod pack` and the install refuse a package that contains one, or any file of the
game. Paint over an exported texture as a guide, then ship your own picture.

## `content sim-id`: what your mods change in a ride

```text
ssx-assets content sim-id <track> <drop> [--data DIR] [--policy any|presentation|none] [--no-mods] [--rows]
```

Loads the mods you switched on in the launcher the way the game does, and prints the **sim content id** of a ride on
`<drop>` of `<track>` (`all` for every drop of the track): the fingerprint a server compares to know two riders ride
the same rules. Lines starting with `content:` say which records your mods patch and which the game refuses, with the
reason ([Data Patches](Data-Patches)). `--no-mods` prints the base game's id; `--policy` applies a server's rule on
client mods ([Client Mods on Servers](Client-Mods-on-Servers)); `--rows` lists every input with its layer.

With the [Data Patches](Data-Patches) example switched on, and without mods:

```text
ssx-assets content sim-id alps0101 exp_alps_vorassay_drop_1
mounted data-patch
51a68a87b389851783f69327f5e9a60aff80807259c0e69d5aedaf7b684376c7	alps0101	exp_alps_vorassay_drop_1	policy Any	506 rows
1 drops
content: ssx:event/exp_antarctica_craddock_drop_7_survive: from ssx, patched by data-patch

ssx-assets content sim-id alps0101 exp_alps_vorassay_drop_1 --no-mods
9bfd5a60f30d63b8715d304e03210e82955375fb0b87c77415c18fd40ede4648	alps0101	exp_alps_vorassay_drop_1	policy Any	504 rows
1 drops
```

The ids differ: the tuck and combo patches change every ride.

## `mod new`: a package to start from

```text
ssx-assets mod new <name> [--template TEMPLATE] [--out DIR] [--data DIR] [--drop DROP]
```

Makes `<out>/<name>/` with a commented `resource.toml` and the template's files. The name is the package's
namespace: lower case `a-z`, `0-9`, `_`, `.`, `-`, not `ssx` or `ava`.

| Template | What it makes | Page |
|---|---|---|
| `texture-pack` (default) | an empty `[override]` and `textures/textures.toml` | [Textures and Models](Textures-and-Models) |
| `prop` | an object of your own placed on a track | [Textures and Models](Textures-and-Models) |
| `sky`, `lighting` | a sky; a lighting preset | [Skies, Lighting and Shaders](Skies-Lighting-and-Shaders) |
| `shader` | a shader hook | [Skies, Lighting and Shaders](Skies-Lighting-and-Shaders) |
| `sound`, `music` | a sound; a song with a playlist entry | [Sounds](Sounds), [Adding Music](Adding-Music) |
| `character`, `gear`, `board` | a rider, a piece of gear, a board on the riders' skeleton (needs `--data`) | [Riders, Gear and Boards](Riders-Gear-and-Boards) |
| `ui`, `strings`, `font` | a replaced main menu; string tables; a font | [Screens, Strings and Fonts](Screens-Strings-and-Fonts) |
| `movie` | a movie in place of the boot movie (needs FFmpeg) | [Movies](Movies) |
| `script` | a client script (`client/init.luau`) with a gate course and the API's definitions | [Scripting Overview](Scripting-Overview) |
| `menu` | a client script at API level 2: a menu page of its own, its settings on the Mods page, an action the player binds, the speed over the ride, and the level-2 definitions | [Native Menus](Native-Menus), [Actions](Actions) |
| `data` | a tuning, a scoring and an event patch | [Data Patches](Data-Patches) |
| `map`, `layout`, `gamemode` | a map; a layout on a game drop (`--drop`); a gamemode | [Making a Map](Making-a-Map), [Making a Gamemode](Making-a-Gamemode) |
| `anim`, `trick` | a clip of the riders' body; an added trick | [Animations and Tricks](Animations-and-Tricks) |
| `scoreboard` | a server resource with client and server scripts | [Server Resources](Server-Resources) |

The templates but `menu` start at API level 1; set `api = 2` to use the level-2 libraries
([Client API Libraries](Client-API-Libraries)), then `mod defs` writes the level-2 definitions.

## `mod check`: before you share

```text
ssx-assets mod check <folder> [--data DIR] [--with DIR]... [--max-texture-side N]
    [--script-check FILE] [--map-check FILE] [--shader-check FILE]
```

Checks everything the game will check, and more:

- `resource.toml`: every key known, every value in its range;
- every file an entry names: present, its extension one of its kind's, decoded as the game decodes it, within the
  [limits](Mod-Limits);
- every id against the game's and the packages you require (`--with` adds one that is not installed);
- no file of the game and no exported file (compared by their hashes);
- scripts compiled and their `require`s resolved, and a `bindKey` / `unbindKey` of a key scripts may not bind
  reported (`ssx-script-check`);
- each map loaded under each of its modes, as a ride and as a server would (`ssx-map-check`);
- shader hooks composed and validated (`ssx-shader-check`).

The helpers are found beside `ssx-assets`; without one, its check is skipped with a note. `--max-texture-side` checks
against a smaller texture cap than the game's 4 096.

Each finding is one line, then a summary; the exit code is 1 when there is an error:

```text
<file>:<line>:<column>: error|warning|note: <message>
check: <n> errors, <n> warnings, <n> notes; <n> files compared with the disc's and the exports' hashes (<n> below <n> bytes not compared)
```

Every finding and what to do about it: [Mod Troubleshooting](Mod-Troubleshooting).

## `mod pack`: the `.zip` to share

```text
ssx-assets mod pack <folder> [--out FILE] [the check's options]
```

Checks the package as `mod check` does and, when it passes, writes `<name>-<version>.zip` beside the folder: the same
bytes for the same files every time, with a content index the install checks.

## `mod install`

```text
ssx-assets mod install <folder or .zip> [--replace] [--disabled]
```

Installs into your Project Avalanche folder's `Mods/` and switches it on (`--disabled`: off), as the launcher's Mods
page does. `--replace` replaces an installed package of the same name.

## `mod defs`: your package's definitions

```text
ssx-assets mod defs <folder> [--side client|server]... [--script-check FILE]
```

Writes the [Luau definitions](Luau-Definitions) of exactly what your package's scripts can call, at its API level and
with what its `[permissions]` open, into `<folder>/types/ssx-api<level>-<side>.d.luau`: one file for each side its
`[scripts]` name (`shared` is both), or the sides `--side` names. Run it again after you change `api` or
`[permissions]`. The game never reads the files; your editor does. They come from `ssx-script-check`, beside
`ssx-assets`.

## `mod rival`

```text
ssx-assets mod rival <folder> <event> --save FILE --name NAME --character RIDER [--catchup CURVE] [--start N]
    [--row N] [--force]
```

Turns one of your own runs of an event your package adds into a rival of that event: [Adding Events](Adding-Events).

## Trying a package without installing it

```text
avalanche-game --mod-dev path/to/my-mod
```

The game loads the folder as your last mod and loads it again within a second when you save a file:
[Making a Mod](Making-a-Mod#6-try-it-while-you-work).

## Checking scripts in your editor

Scripts are Luau. With the [Luau language server](https://github.com/JohnnyMorganz/luau-lsp) and your package's
definitions (`mod defs`, [Luau Definitions](Luau-Definitions)) your editor knows every function, and a terminal can
check a whole package:

```text
luau-lsp analyze --platform=standard --definitions=@ssx=types/ssx-api2-client.d.luau client/init.luau
```
