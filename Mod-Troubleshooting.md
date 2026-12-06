# Mod Troubleshooting

When a mod does not do what you expect, three tools tell you why: `mod check` before you share it, the game's log
while it runs, and the overlay of `--mod-dev`. This page shows what each says and what to do about it.

## Reading `mod check`

```text
ssx-assets mod check my-mod
```

Every finding is one line: the file (or the package folder for the package as a whole), its line and column when it
has one, its severity and the message. The last line counts them.

```text
oops/resource.toml:4:1: error: unknown field `titel`, expected one of `name`, `version`, `title`, `authors`, `description`, `api`, `type`, `priority`
check: 1 errors, 0 warnings, 0 notes; 2 files compared with the disc's and the exports' hashes (2 below 64 bytes not compared)
Error: oops: 1 errors
```

| Severity | Means | `mod pack` |
|---|---|---|
| `error` | the game would refuse the package or this part of it | `mod pack` stops (`Error: oops: 1 errors: not packed`) |
| `warning` | it loads, but probably not as you meant | packs it |
| `note` | a fact about what loads: sizes, what a record binds to, what the player is told | packs it |

`mod check` exits with an error when it found errors, so a script can stop on it. `mod pack` runs the same check
first.

## Errors

These are real outputs of small broken packages: the package `oops` (one texture, one client script, one string
table) with one mistake each. The notes are left out; the next section shows them. The fix follows each.

### A misspelt key

```toml
titel = "Oops"
```

```text
oops/resource.toml:4:1: error: unknown field `titel`, expected one of `name`, `version`, `title`, `authors`, `description`, `api`, `type`, `priority`
check: 1 errors, 0 warnings, 0 notes; 2 files compared with the disc's and the exports' hashes (2 below 64 bytes not compared)
Error: oops: 1 errors
```

**Fix.** Spell the key as the message lists it. The same message names the keys of every table: `[resource]` takes
`name`, `version`, `title`, `authors`, `description`, `api`, `type` and `priority`.

### A name with capitals or spaces

```toml
name = "My Oops"
```

```text
oops/resource.toml:2:8: error: bad package name "My Oops" (lower case `[a-z0-9_.-]`)
oops/resource.toml:11:1: error: [add] "texture/star": bad namespace "My Oops" (lower case `[a-z0-9_.-]`) (keys are `<kind>/<path>`)
check: 2 errors, 0 warnings, 0 notes; 2 files compared with the disc's and the exports' hashes (2 below 64 bytes not compared)
Error: oops: 2 errors
```

**Fix.** A package name is lower case letters, digits, `_`, `.` and `-`: `name = "my-oops"`. The name is also your
namespace, so every `[add]` entry fails with it; one fix clears both.

### A version with two numbers

```toml
version = "1.0"
```

```text
oops/resource.toml:3:11: error: bad version "1.0" (expected MAJOR.MINOR.PATCH, digits only)
check: 1 errors, 0 warnings, 0 notes; 2 files compared with the disc's and the exports' hashes (2 below 64 bytes not compared)
Error: oops: 1 errors
```

**Fix.** Write three numbers: `version = "1.0.0"`.

### An API level this game does not have

```toml
api = 3
```

```text
oops/resource.toml: error: script: the package needs API level 3; this build has 2
check: 1 errors, 0 warnings, 4 notes; 2 files compared with the disc's and the exports' hashes (2 below 64 bytes not compared)
Error: oops: 1 errors
```

**Fix.** Write the level you use (`api = 1` or `api = 2`). A player whose game is older than your package sees it
refused with "needs API level 3; this game offers 2".

### A level-2 declaration in a level-1 package

```toml
api = 1

[permissions]
career = true
```

```text
oops/resource.toml:14:10: error: [permissions] career: a declaration of API level 2 (this package states api = 1)
check: 1 errors, 0 warnings, 0 notes; 2 files compared with the disc's and the exports' hashes (2 below 64 bytes not compared)
Error: oops: 1 errors
```

**Fix.** Raise the package to `api = 2`, or take the declaration out ([Mod Permissions](Mod-Permissions)).

### A file name the package does not have

```toml
"texture/star" = "textures/stars.png"
```

```text
oops/resource.toml:11:1: error: oops:texture/star: names "textures/stars.png", which the package does not have (names are case-sensitive)
oops/textures/star.png: warning: named by no entry, pattern or textures.toml (packed anyway)
check: 1 errors, 1 warnings, 4 notes; 2 files compared with the disc's and the exports' hashes (2 below 64 bytes not compared)
Error: oops: 1 errors
```

**Fix.** Name the file as it is on the disk, with the same capitals. The file you meant is now named by nothing, so it
is also a warning.

### A file of the wrong kind

```toml
"texture/star" = "client/main.luau"
```

```text
oops/resource.toml:11:18: error: oops:texture/star: "client/main.luau" is not a texture file (.png .jpg .jpeg .ktx2 .dds)
check: 1 errors, 0 warnings, 0 notes; 2 files compared with the disc's and the exports' hashes (2 below 64 bytes not compared)
Error: oops: 1 errors
```

**Fix.** A texture is a `.png`, `.jpg`, `.jpeg`, `.ktx2` or `.dds` file; each kind's page lists its formats ([Content
IDs and Kinds](Content-IDs-and-Kinds)).

### A picture that is not one

`textures/star.png` holds something else under the PNG name.

```text
oops/resource.toml:11:1: error: oops:texture/star: textures/star.png: PNG: the file is damaged: its first chunk is real, not the header (IHDR)
check: 1 errors, 0 warnings, 4 notes; 1 files compared with the disc's and the exports' hashes (3 below 64 bytes not compared)
Error: oops: 1 errors
```

The file starts as a PNG and then holds text, so its "first chunk" is four letters of that text. A picture of another
kind under the PNG name is named (`PNG: a JPEG picture under a PNG name: name it .jpg, or save it as PNG`), and a file
cut short says where it ends.

**Fix.** Open the picture in your paint program and save it again as PNG.

### Two spellings of one folder

`textures/star.png` and `Textures/star.png`: on Windows and macOS these are one folder.

```text
oops/Textures/star.png: warning: named by no entry, pattern or textures.toml (packed anyway)
oops/textures: error: "textures" and "Textures" differ only in case: one folder or file on Windows and macOS (`mod pack` refuses it); give them one spelling
check: 1 errors, 1 warnings, 4 notes; 3 files compared with the disc's and the exports' hashes (2 below 64 bytes not compared)
Error: oops: 1 errors
```

The game reads such a folder on Linux, but the package's `.zip` cannot hold both spellings, so `mod pack` stops
(`Error: oops: 1 errors: not packed`).

**Fix.** Spell every folder one way (lower case is safest).

### An override of an id the game does not have

```toml
[override]
"ssx:texture/no/such/texture" = "textures/star.png"
```

```text
oops/resource.toml:14:1: error: [override] ssx:texture/no/such/texture: the base game has no such id (`ssx-assets content ids` lists them)
check: 1 errors, 0 warnings, 4 notes; 2 files compared with the disc's and the exports' hashes (2 below 64 bytes not compared)
Error: oops: 1 errors
```

**Fix.** Look the id up: `ssx-assets content ids --kind texture --grep <part of the name>` ([Mod Tools](Mod-Tools)).

### An override without a namespace

```toml
[override]
"texture/star" = "textures/star.png"
```

```text
oops/resource.toml:11:1: error: [override] "texture/star": no `<namespace>:` before the kind
check: 1 errors, 0 warnings, 0 notes; 2 files compared with the disc's and the exports' hashes (2 below 64 bytes not compared)
Error: oops: 1 errors
```

**Fix.** `[override]` replaces something that exists, so it names the owner: `"ssx:texture/…"` for the game's,
`"<package>:texture/…"` for another package's. Something new of yours goes in `[add]`.

### A copy of the game's content

You exported the peak `ssx:peak/alps_peak_1` with `content export` and copied the file into the package unchanged, as
`peaks/top.toml`.

```text
oops/peaks/top.toml: error: the same bytes as your export of ssx:peak/alps_peak_1 (exported/peak/alps_peak_1.toml, exports.tsv): a mod may name the game's content by id, never contain it or an export of it
oops/peaks/top.toml: warning: named by no entry, pattern or textures.toml (packed anyway)
check: 1 errors, 1 warnings, 4 notes; 3 files compared with the disc's and the exports' hashes (2 below 64 bytes not compared)
Error: oops: 1 errors
```

**Fix.** A package names the game's things by id and holds only your own work. Change what you exported the file for (an
export is a starting point), or leave the file out and use the game's id. Files of 64 bytes or more are compared with
every file of the game and every export you made.

### A Luau syntax error

```lua
print("oops is running"
```

```text
oops/client/main.luau:3:0: error: script: Expected ')' (to close '(' at line 2), got <eof>
check: 1 errors, 0 warnings, 4 notes; 2 files compared with the disc's and the exports' hashes (2 below 64 bytes not compared)
Error: oops: 1 errors
```

**Fix.** Close the bracket. The line and column are those of the script; luau-lsp shows the same mistake in your editor
([Luau Definitions](Luau-Definitions)).

### A `require` of a module the package does not have

```lua
local state = require("lib/state")
```

```text
oops/client/main.luau:2:0: error: script: client side: require("lib/state"): no such module in the package
oops/client/main.luau:2:0: error: script: server side: require("lib/state"): no such module in the package
check: 2 errors, 0 warnings, 4 notes; 3 files compared with the disc's and the exports' hashes (1 below 64 bytes not compared)
Error: oops: 2 errors
```

**Fix.** Add `lib/state.luau`, or fix the path. The path is from the package's root, without `.luau`. The finding shows
once for each side the script could run on.

### A shader file the manifest does not list

`shaders/glow.wgsl` is in the package, but no `[shaders] files` names it.

```text
oops/shaders/glow.wgsl: error: GPU code the manifest does not declare: list it in [shaders] files (the Mods page says "contains GPU code", servers refuse such packages)
oops/shaders/glow.wgsl: warning: named by no entry, pattern or textures.toml (packed anyway)
check: 1 errors, 1 warnings, 4 notes; 2 files compared with the disc's and the exports' hashes (3 below 64 bytes not compared)
Error: oops: 1 errors
```

**Fix.** List it: `[shaders]` `files = ["shaders/glow.wgsl"]`, or take the file out. The package is then a client mod
that servers refuse ([Skies, Lighting and Shaders](Skies-Lighting-and-Shaders)).

### A string with other placeholders than the game's

```toml
TXT_MAIN_MENU_EXPLORE_PROGRESS = "Medals on %1d drops"
```

```text
oops/strings/en.toml:2:1: error: "TXT_MAIN_MENU_EXPLORE_PROGRESS": its placeholders %1d are not the base string's %1d %2d
check: 1 errors, 0 warnings, 4 notes; 3 files compared with the disc's and the exports' hashes (1 below 64 bytes not compared)
Error: oops: 1 errors
```

**Fix.** Keep every placeholder of the game's string, in any order: `"Medals on %1d of %2d drops"` ([Screens, Strings
and Fonts](Screens-Strings-and-Fonts)).

### A settings control that does not fit its value

```toml
[settings]
volume = 0.5

[settings.ui]
volume = { label = "Volume", kind = "toggle" }
```

```text
oops/resource.toml:17:1: error: [settings.ui] "volume": its value in [settings]: true or false expected
check: 1 errors, 0 warnings, 0 notes; 2 files compared with the disc's and the exports' hashes (2 below 64 bytes not compared)
Error: oops: 1 errors
```

**Fix.** A toggle holds `true` or `false`. For a number, use a `slider` or a `number` with `min` and `max` ([Settings
Pages](Settings-Pages)).

## Warnings and notes

### A file nothing names

An extra `textures/unused.png` that no entry names.

```text
oops/textures/unused.png: warning: named by no entry, pattern or textures.toml (packed anyway)
check: 0 errors, 1 warnings, 4 notes; 3 files compared with the disc's and the exports' hashes (2 below 64 bytes not compared)
```

**Fix.** Name it in an entry, or take it out: it is packed anyway and makes the download larger.

### A script pattern that matches nothing

`client = ["scripts/*.luau"]` while the script is `client/main.luau`.

```text
oops/client/main.luau: warning: named by no entry, pattern or textures.toml (packed anyway)
oops/resource.toml:13:1: warning: [scripts.client] "scripts/*.luau" matches no file
check: 0 errors, 2 warnings, 4 notes; 2 files compared with the disc's and the exports' hashes (2 below 64 bytes not compared)
```

**Fix.** Fix the pattern. No script runs, so this warning is usually the reason "my script does nothing".

### A range Explore never opens

An added range and a peak on it, without an event: the `north-range` example ([Adding Events](Adding-Events)) with
its drop and event taken out.

```text
north-range/resource.toml:12:1: warning: north-range:range/north: no event of this package is an Explore drop (type 0) on a peak of it, and Explore's globe opens a range by its Explore drops: it is never chosen there (add a peak of it and an event of type 0 on that peak)
check: 0 errors, 1 warnings, 0 notes; 4 files compared with the disc's and the exports' hashes (0 below 64 bytes not compared)
```

**Fix.** Add an event on one of the range's peaks whose drop is an Explore drop (`DropType = 0`), as the example
does.

### The notes of a good package

The package `oops` without a mistake:

```text
oops: note: script: client side: 1 scripts, 1 modules, 35 bytes (at most 256 files and 4194304 bytes)
oops: note: script: server side: 0 scripts, 1 modules, 35 bytes (at most 256 files and 4194304 bytes)
oops/resource.toml:13:1: note: scripts: each side's Luau files are compiled and their `require`s resolved when the scripts are loaded
oops/resource.toml:13:1: note: abilities without a declaration (the player is told): its own menus, music, sounds, drawing over the screen and changes to the look
check: 0 errors, 0 warnings, 4 notes; 2 files compared with the disc's and the exports' hashes (2 below 64 bytes not compared)
```

The two `script:` notes count each side's scripts and modules against their limits. "Compiled when the scripts are
loaded" says the check compiled them now as the game will. "Abilities without a declaration" is what the launcher tells
the player before your scripts run ([Mod Permissions](Mod-Permissions)). The last line counts the files compared with
the game's files and your exports (a copy of one is an error, above); files under 64 bytes are not compared.

## Findings of each kind

Each content page lists the checks of its kind with their limits; the messages name the field and the rule:

| Kind | Page |
|---|---|
| textures, models, materials, objects | [Textures and Models](Textures-and-Models) |
| riders, gear, boards | [Riders, Gear and Boards](Riders-Gear-and-Boards) |
| skies, lighting, post-FX, particles, shaders | [Skies, Lighting and Shaders](Skies-Lighting-and-Shaders) |
| sounds, music | [Sounds](Sounds), [Adding Music](Adding-Music#when-your-music-does-not-play) |
| movies | [Movies](Movies) |
| Flash screens, strings, fonts | [Screens, Strings and Fonts](Screens-Strings-and-Fonts) |
| menu flow | [Menu Flow](Menu-Flow) |
| data patches, added events | [Data Patches](Data-Patches), [Adding Events](Adding-Events) |
| clips, tricks | [Animations and Tricks](Animations-and-Tricks) |
| maps, gamemodes | [Making a Map](Making-a-Map), [Making a Gamemode](Making-a-Gamemode) |

## The game's log

The game writes what it loads and what it refuses to its log: the terminal you started it from, or `game.log` in
your Project Avalanche folder when the launcher started it. Search it for your package's name.

Two packages that add a range and change strings (the [Adding Events](Adding-Events) and [Screens, Strings and
Fonts](Screens-Strings-and-Fonts) examples):

```text
2026-12-05T21:35:03.033466Z  INFO ssx_bevy::shell::game_mode: mods: 2 mounted (north-range, my-words)
2026-12-05T21:35:03.033481Z  INFO ssx_bevy::shell::game_mode: mods: north-range (north-range/, priority 0): drop ×1, event ×1, peak ×1, range ×1
2026-12-05T21:35:03.033484Z  INFO ssx_bevy::shell::game_mode: mods: my-words (my-words/, priority 0):
2026-12-05T21:35:03.033485Z  INFO ssx_bevy::shell::game_mode: mods: my-words overrides 4 ids of lower layers
2026-12-05T21:35:03.118740Z  INFO ssx_bevy::shell::level: content: north-range:peak/top: added
2026-12-05T21:35:03.118767Z  INFO ssx_bevy::shell::level: content: north-range:range/north: added
2026-12-05T21:35:03.118772Z  INFO ssx_bevy::shell::level: content: north-range:event/first: added
```

A package with a menu (the [Native Menus](Native-Menus) example), opened and changed:

```text
2026-12-05T21:06:18.107524Z  INFO ssx_bevy::shell::game_mode: mods: menu-tour: client scripts (1 [scripts] patterns), run by the game's script host
2026-12-05T21:06:18.369336Z  INFO ssx_bevy::script: scripts: menu-tour started (1 client scripts)
2026-12-05T21:06:18.430654Z  INFO ssx_bevy::script::level2::ui: mods: the Mods list holds 1 packages' menus (menu-tour)
2026-12-05T21:06:41.325831Z  INFO ssx_bevy::script: scripts: [menu-tour] menu-tour: page main opened
2026-12-05T21:06:44.409410Z  INFO ssx_bevy::script: scripts: [menu-tour] menu-tour: fast true
```

After the time, the level and the part of the game that wrote it, each line's message begins with:

| Message begins with | What |
|---|---|
| `mods:` | the mods mounted at the start, what each provides and replaces, the Mods page's menus and settings |
| `content:` | added records (`added`), packages' content used or passed over, a server's policy |
| `scripts: [<package>]` | your scripts' `print`, errors with their traceback, and why a package was stopped |

## In the game: `--mod-dev`

`avalanche-game --mod-dev <your package folder>` loads the folder as the last of your mods and reads it again
when you save a file. The overlay in the bottom right corner lists your mods, the game's ids each replaces and
the conflicts with their winner; an edit that breaks the package is refused there with its reason, and the last good
state stays. The scripts' monitor (F9) shows each package's time, errors and stops ([Making a Mod](Making-a-Mod)).

## Common problems

| You see | Look at |
|---|---|
| nothing changes in the game | the launcher's **Mods** page: is the mod switched on? **What the game will mount**: is it skipped, or does another mod win the id? |
| "Ids nothing below them has" lists your override | a typo in the id: `ssx-assets content ids --kind <kind> --grep <part>` |
| your texture is used, but stretched or blurry | the picture's shape differs from the original's: keep its aspect |
| a script does nothing | the log's `scripts: [<package>]` lines; a script pattern that matches no file is a warning of `mod check` |
| `attempt to call a nil value` on `career.setCredits` or `files.pick` | a function of a declaration you did not make ([Mod Permissions](Mod-Permissions)) |
| your mod's ride changes are gone on a server | the server's `client_mods` ([Client Mods on Servers](Client-Mods-on-Servers)) |
| the game will not start after installing a mod | `avalanche-game --no-mods`, then switch the mod off on the Mods page |

## Next

- [Mod Tools](Mod-Tools)
- [Mod Limits](Mod-Limits)
- [Load Order and Priorities](Load-Order-and-Priorities)
