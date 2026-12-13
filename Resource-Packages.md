# Resource Packages

Mods, maps, gamemodes and server resources are all **packages**: a folder (or a `.zip` of one) with a
`resource.toml` at its root and the files it names. The same package can be installed as a mod in a player's game and
run as a resource on a server.

## `resource.toml`

The file is read strictly: an unknown table or key is an error with its line and column, and the file may be at most
256 KiB.

```toml
[resource]
name = "neon-pack"            # also the namespace of everything it adds: neon-pack:board/neon
version = "1.0.0"
title = "Neon boards"
authors = ["Your Name"]
description = "Glowing boards and an aurora sky"
api = 1                       # the script API level it needs
type = "mod"                  # mod | map | gamemode | script | library
priority = 0                  # among a player's mods: higher wins on the same id
replaces = []                 # older packages it succeeds: their data moves on the player's yes

[add]                         # new content, in this package's namespace
"texture/neon_board" = "textures/neon_board.png"

[override]                    # replace existing content, any namespace
"ssx:texture/character/textures/alex_board_00_diffuse" = "textures/neon_board.png"

[patch]                       # change fields of a data record
"ssx:tuning/characterpropertiesasset/cp_max" = "data/tuck.toml"

[scripts]
client = ["client/*.luau"]
server = ["server/*.luau"]
shared = ["shared/*.luau"]

[shaders]                     # GPU code (WGSL hooks): client mods only
files = ["shaders/*.wgsl"]

[actionscript]                # Flash screens: every movie is a program
files = ["ui/*.swf"]

[files]
include = ["ui/*.png"]        # sent to players before the client scripts start
lazy = []                     # sent when a script asks for them
server_only = ["server/data/**"]   # never sent to players

[dependencies]
require = ["scores >= 1.0, < 2"]
provide = []

[permissions]
request = ["function.kickPlayer"]   # a server's rights
files = ["image"]                   # level 2: the player's own files
career = true                       # level 2: profile writes

[settings]
countdown_s = 5

[actions.horn]                # level 2: a control the player binds to a key and a pad button
title = "Horn"
key = "num_7"                 # a key it suggests, of those the game never reads
```

### `[resource]`

| Key | Required | Rule |
|---|---|---|
| `name` | yes | `a-z 0-9 _ . -`, 1 to 64 characters; not `ssx` or `ava`. It is the package's namespace and, on a server, the folder or zip name |
| `version` | yes | `MAJOR.MINOR.PATCH`, numbers without leading zeros |
| `api` | yes | 1 or more: the script API level the package needs. This release offers 1 and 2; a package that needs more is not loaded (`needs API level 3; this game offers 2`). Level 2 adds the [client libraries](Client-API-Libraries), `[permissions]` declarations, `[settings.ui]` and `[actions]` |
| `title` | no | one line, at most 256 bytes |
| `authors` | no | at most 1 024 names, each one line of 1 to 256 bytes |
| `description` | no | at most 4 096 bytes; line breaks and tabs allowed |
| `type` | no | `mod` (default), `map`, `gamemode`, `script` or `library` |
| `priority` | no | an integer, 0 by default: among a player's mods, a higher priority wins on the same id ([Load Order and Priorities](Load-Order-and-Priorities)) |
| `replaces` | no | at most 8 package names (the `name` rule), not this package's, each once: the older packages it succeeds ([below](#succeeding-older-packages)) |

### `[add]`, `[override]`, `[patch]`

Each line maps a [content id](Content-IDs-and-Kinds) to a file of the package (a path from the package root):

- **`[add]`** keys are `<kind>/<path>` without a namespace: the package's name is put in front
  (`"texture/neon_board"` adds `neon-pack:texture/neon_board`).
- **`[override]`** keys are full ids of content that exists: the disc's (`ssx:`), the game's own (`ava:`) or another
  package's. The package's own content goes in `[add]`.
- **`[patch]`** keys are full ids of data records; the file is a `.toml` whose tables merge into the record field by
  field (tables merge, numbers, strings and arrays are replaced). Patches of several packages to the same record all
  apply, in load order.
- An entry may name one file, or files by role: `"board/neon" = { model = "models/neon.glb", data = "data/neon.toml" }`.
- A file's extension must be one of the kind's formats ([Content IDs and Kinds](Content-IDs-and-Kinds)).
- At most 16 384 entries in each of the three tables.

### `[scripts]` and `[files]`

Lists of path patterns (at most 1 024 each): `*` any characters within a folder name, `**` as a whole segment any
number of folders, `?` one character, `[abc]` or `[a-z]` one of a set. Script patterns must end in `.luau`.

| Key | What |
|---|---|
| `[scripts] server` | server scripts; never sent to players |
| `[scripts] client` | client scripts |
| `[scripts] shared` | both sides, loaded first |
| `[files] include` | files the client scripts need; sent before they start |
| `[files] lazy` | files sent only when a script asks for them |
| `[files] server_only` | files never sent to players |

A server sends players every file of the package except `[scripts] server` and `[files] server_only`.

### `[dependencies]`

| Key | What |
|---|---|
| `require` | packages that must be present and start first: `"name"` or `"name <range>"`, a range being comparisons joined by `,`: `>=`, `>`, `<=`, `<`, `=` (`"scores >= 1.0, < 2"`, `"lib =1.2.3"`) |
| `provide` | other names this package stands in for. A `require` without a range is met by a package that provides the name; a require with a range needs the real name |

A requirement that is missing or out of range, a name provided by two packages, or a cycle keeps the package from
loading, with the reason.

### `[shaders]` and `[actionscript]`

`files`: patterns (at most 1 024) naming every shader (`.wgsl`) and every Flash movie (`.swf`, `.gfx`) of the package.
Both are code the player's machine runs, so they are declared: the launcher's Mods page says the package "contains GPU
code" or "contains ActionScript", an undeclared shader or movie is an error, and servers refuse packages with either.
See [Skies, Lighting and Shaders](Skies-Lighting-and-Shaders#shader-hooks) and
[Screens, Strings and Fonts](Screens-Strings-and-Fonts#screens).

### `[permissions]`

| Key | Level | Type | What |
|---|---|---|---|
| `request` | 1 | list of names | the server rights the package's server scripts ask for: at most 1 024 names of `A-Z a-z 0-9 _ . -`, 1 to 128 bytes ([Script Permissions](Script-Permissions)) |
| `files` | 2 | list of `"image"`, `"audio"`, `"movie"` | the kinds of the player's own files the scripts may be given, each once |
| `career` | 2 | boolean | profile writes: credits, riders' XP and levels, items (single player) |
| `rules` | 2 | boolean | rule switches in single player (its runs are marked as modded) |
| `textures` | 2 | boolean | reading the pixels of the game's and other mods' textures |

A level-2 key in a package that states `api = 1` is an error (`[permissions] career: a declaration of API level 2
(this package states api = 1)`). What each one unlocks and what the player is told: [Mod Permissions](Mod-Permissions).

### `[settings]`

Any TOML values (nested at most 32 deep), read by scripts with `get(name)`. At API level 2, `[settings.ui]` is not a
setting but the settings page the game makes from the others ([Settings Pages](Settings-Pages)).

### `[actions]`

Level 2. Named controls the player binds to a key and a pad button; your client scripts hear them in a ride. One table
per action, in the order the Controls page lists them; at most 32.

| Key | Required | What |
|---|---|---|
| (the table's name) | yes | the id scripts name it by: 1 to 64 of `a-z 0-9 _ . -`, not starting with `_` |
| `title` | yes | the row's label: 1 to 64 characters on one line |
| `description` | no | shown while the row has the focus: at most 256 characters in 4 lines |
| `key` | no | a key it suggests, by its id: only a key the game never reads, and no two actions the same |

Details and the key ids: [Actions](Actions).

## Succeeding older packages

A package that merges or renames older ones lists them in `replaces`. A package's stored values, profile values, the
player's files and its entries in the profile are its own by name, so without it the new package would start empty.
Listing a package is a request, not a right:

- The player is asked on the Mods screen (Options → Mods) once a session, when your package is on and one of the listed
  packages is installed beside it and is on, or has data to move. The question names both packages and what moves:
  stored values, this profile's values and entries, the player's files. What your package's limits cannot take (1 024
  stored keys and 1 MiB, 1 024 files of a kind) is named and stays with the old package. No is the default.
- No: nothing moves; both run as before.
- Yes: the old packages are switched off, and at the next start of the game their data moves to your package, renamed
  into its namespace (`old-a:board/neon` becomes `your-pack:board/neon`).
- If a file name, a stored key or an entry would be there twice after the renaming, nothing moves and the player is
  told why. Make the names unique across the packages you replace (rename in one of them first).
- Only installed packages take part. A server's resources never take over a player's package. A package's settings
  and its actions' bindings do not move: your package declares its own.

## Paths

Package paths are relative, use `/`, and each part is made of `A-Z a-z 0-9 _ . + -`; no `.` or `..` part, no part
ending in `.`, no Windows device name (`con`, `nul`, `com1` …), at most 512 bytes. Two paths that differ only in case
are refused (they are one file on Windows). Links, devices and other special files are refused.

## Package types

| Type | Is | Where it is used |
|---|---|---|
| `mod` | content and client scripts for the player's game | the launcher's CONTENT page, Mods; a server can also send one |
| `map` | a map ([Making a Map](Making-a-Map)) | the game's Maps page; a server's `[game] map` |
| `gamemode` | rules and scripts for maps ([Making a Gamemode](Making-a-Gamemode)) | the Maps page; a server's `[game] gamemode` |
| `script` | scripts, usually for a server | a server's resources |
| `library` | code or content other packages require | as a requirement |

## Limits of a package

See [Mod Limits](Mod-Limits).
