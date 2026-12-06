# Making a Mod

A mod is a [package](Resource-Packages): a folder with a `resource.toml` and your files. This page makes one from
start to finish: a board design of your own, a trick counter on the screen, and a switch for it on the mod's own
settings page. You will make the package, check it, try it in the game while you work, pack it into a `.zip` and
install it.

You need a copy of the game set up by the launcher, a text editor and a paint program that saves PNG. The commands
below use the [mod tools](Mod-Tools), which come with the game: run them in a terminal in the game's folder.

## 1. Make the package

```text
ssx-assets mod new first-mod
```

```text
./first-mod: a texture pack; add files to textures/ and name them in resource.toml
```

The tool made a folder with two files:

```text
first-mod/
  resource.toml
  textures/textures.toml
```

`resource.toml` is the package's manifest; every line is explained in its comments. `textures/textures.toml` holds
optional settings for the pictures in `textures/` and can stay as it is:

<!-- file: first-mod/textures/textures.toml -->
```toml
# Settings for the image files of this folder, one table per file name (optional).
# kind = "color" | "normal" | "data": undeclared, a texture is sampled as the game samples the one it replaces
# (two-channel normal maps where the game's texture is one, raw colour channels elsewhere).
#
# ["rock_basalt_n.dds"]
# kind = "normal"
```

## 2. Name it

Open `resource.toml` and fill in the `[resource]` table: the title and description show on the launcher's Mods page.
Set `api = 2`: this mod uses the level-2 libraries (the game state and a settings page).

```toml
[resource]
name = "first-mod"
version = "1.0.0"
title = "My First Mod"
authors = ["Your Name"]
description = "A board design of my own and a trick counter."
api = 2
type = "mod"
priority = 0
```

`name` is also the package's namespace: everything it adds is `first-mod:<kind>/<path>`. `version` is
`MAJOR.MINOR.PATCH`. Every key: [Resource Packages](Resource-Packages).

## 3. Replace a texture

Find the id of the texture you want to replace. Zoe's first board is painted with
`ssx:texture/character/textures/custom_0064_board_b0_diffuse`; the others are listed by

```text
ssx-assets content ids --kind texture --grep board
```

To paint over the original, export it as a guide (it stays on your computer: a package with an exported file is
refused):

```text
ssx-assets content export ssx:texture/character/textures/custom_0064_board_b0_diffuse --out guide
```

Paint your design in the same layout and save it as `textures/my_board.png`. A replacement keeps the game's mapping
of the board, so the picture's shape should match the original; its size may differ (at most 4 096 a side). Then name
it in `[override]`:

```toml
[override]
"ssx:texture/character/textures/custom_0064_board_b0_diffuse" = "textures/my_board.png"
```

## 4. Add a script

Make a folder `client` with `main.luau`:

<!-- file: first-mod/client/main.luau -->
```lua
--!strict
-- My First Mod: counts your tricks in a ride and shows the count at the top of the screen.

local tricks = 0
local best = 0

addEventHandler("onClientTrick", root, function(name: string, points: number)
    tricks += 1
    local whole = math.floor(points + 0.5) -- a trick's points can have decimals
    best = math.max(best, whole)
    print(`first-mod: {name} for {whole} points ({tricks} tricks)`)
end)

addEventHandler("onClientStateChange", root, function(state, old)
    if state == "ride" and old == "loading" then
        tricks, best = 0, 0 -- a new ride
    end
end)

addEventHandler("onClientRender", root, function()
    if get("show_counter") ~= true or game.getState().state ~= "ride" then
        return
    end
    draw.text(`{tricks} tricks, best {best}`, 640, 24, tocolor(255, 220, 60), { size = 24, align = "center", shadow = true })
end)

print("first-mod: running")
```

and list it, with the setting it reads and the switch for it on the mod's settings page:

```toml
[scripts]
client = ["client/main.luau"]

[settings]
show_counter = true

[settings.ui]
show_counter = { label = "Show the trick counter", kind = "toggle" }
```

`get("show_counter")` reads the player's choice; the page is **Options → Mods → My First Mod**
([Settings Pages](Settings-Pages)). `onClientTrick`, `onClientRender` and `draw.text` are level 1's
([Client Script API](Client-Script-API)); `game.getState` and `onClientStateChange` level 2's
([Client API Libraries](Client-API-Libraries)).

The whole manifest now:

<!-- file: first-mod/resource.toml -->
```toml
# The manifest of the package "first-mod" (Project Avalanche).

[resource]
# The package's name: also the namespace of everything it adds ("first-mod:<kind>/<path>").
name = "first-mod"
# MAJOR.MINOR.PATCH
version = "1.0.0"
# One line each, shown on the launcher's Mods page.
title = "My First Mod"
authors = ["Your Name"]
description = "A board design of my own and a trick counter."
# The game's API level the package needs.
api = 2
type = "mod"
# Among installed mods the higher priority wins on the same id; on equal priority, the later on the Mods page.
priority = 0

[override]
"ssx:texture/character/textures/custom_0064_board_b0_diffuse" = "textures/my_board.png"

[scripts]
client = ["client/main.luau"]

[settings]
show_counter = true

[settings.ui]
show_counter = { label = "Show the trick counter", kind = "toggle" }
```

## 5. Check it

```text
ssx-assets mod check first-mod
```

```text
first-mod: note: script: client side: 1 scripts, 1 modules, 898 bytes (at most 256 files and 4194304 bytes)
first-mod: note: script: server side: 0 scripts, 1 modules, 898 bytes (at most 256 files and 4194304 bytes)
first-mod/resource.toml: note: [settings.ui]: a settings page of 1 controls
first-mod/resource.toml:21:1: note: scripts: each side's Luau files are compiled and their `require`s resolved when the scripts are loaded
first-mod/resource.toml:21:1: note: abilities without a declaration (the player is told): its own menus, music, sounds, drawing over the screen and changes to the look
check: 0 errors, 0 warnings, 5 notes; 4 files compared with the disc's and the exports' hashes (0 below 64 bytes not compared)
```

No errors: the package is good to load. A mistake shows with its file, line and column, for example a misspelt key:

```text
first-mod/resource.toml:9:1: error: unknown field `titel`, expected one of `name`, `version`, `title`, `authors`, `description`, `api`, `type`, `priority`
check: 1 errors, 0 warnings, 0 notes; 4 files compared with the disc's and the exports' hashes (0 below 64 bytes not compared)
Error: first-mod: 1 errors
```

Every message and what to do: [Mod Troubleshooting](Mod-Troubleshooting).

## 6. Try it while you work

Start the game with your folder mounted:

```text
avalanche-game --mod-dev path/to/first-mod
```

On Windows run it from the game's folder: `.\avalanche-game.exe --mod-dev C:\Mods\first-mod`.

- The folder is loaded as the last of your mods (in place of an installed copy of the same name).
- The game watches it. What you see and hear is loaded again within a second of a save, while you play: textures,
  sounds and music, skies, lighting, post-FX, particles, menu screens, strings, fonts and the rider's look; scripts
  restart. What changes the ride (tuning, scoring, events, collision) takes effect at the next level.
- An edit that breaks the package (a manifest error, a texture that does not decode) is refused and the last good
  state stays; the overlay in the bottom right corner says why.
- The overlay also lists your mods, what each replaces, and conflicts with their winner:

  ```text
  MOD-DEV  first-mod 1.0.0  (…/first-mod)
  reload 1: 35 s ago 1 id changed in 0.01 s
  mods (weakest first, * in development): first-mod*
  overrides of the game: first-mod 1
  conflicts: 0
  ```

- The scripts' monitor (F9; shown from the start with `--mod-dev`) gives each package's time, errors and stops.
- `print` goes to the game's log, `scripts: [first-mod] …`: the terminal you started the game from, or `game.log` in
  your Project Avalanche folder when the launcher started it.

Ride any drop as Zoe: your board design is under her feet, and the counter at the top counts your tricks.

```text
mod-dev: first-mod mounted from …/first-mod, watched
scripts: first-mod started (1 client scripts)
scripts: [first-mod] first-mod: running
scripts: [first-mod] first-mod: Pieces of Flare for 1000 points (1 tricks)
scripts: [first-mod] first-mod: FS 900 Switch Rocket for 1050 points (2 tricks)
scripts: [first-mod] first-mod: FS 900 Switch Rocket for 263 points (3 tricks)
scripts: [first-mod] first-mod: BS 1,080 Rocket for 1350 points (4 tricks)
scripts: [first-mod] first-mod: FS 180 Rocket for 150 points (5 tricks)
```

## 7. Pack it

```text
ssx-assets mod pack first-mod
```

```text
first-mod: note: script: client side: 1 scripts, 1 modules, 898 bytes (at most 256 files and 4194304 bytes)
first-mod: note: script: server side: 0 scripts, 1 modules, 898 bytes (at most 256 files and 4194304 bytes)
first-mod/resource.toml: note: [settings.ui]: a settings page of 1 controls
first-mod/resource.toml:21:1: note: scripts: each side's Luau files are compiled and their `require`s resolved when the scripts are loaded
first-mod/resource.toml:21:1: note: abilities without a declaration (the player is told): its own menus, music, sounds, drawing over the screen and changes to the look
check: 0 errors, 0 warnings, 5 notes; 4 files compared with the disc's and the exports' hashes (0 below 64 bytes not compared)
…/first-mod-1.0.0.zip: 4 files, 7683 bytes packed into 2439 bytes, BLAKE3 847e39c6f5d8d67028bc29239e84984c567b2ca8dc588517a79507ab03e07a63
```

`first-mod-1.0.0.zip` is the file you share: the same bytes every time for the same files, with an index the install
checks. Without the tools, zip the folder with any zip tool; the package may be at the zip's root or in its only top
folder (`first-mod/resource.toml` …).

## 8. Install it

Others install it on the launcher's **Mods** page ([Installing Mods](Installing-Mods)), or with

```text
ssx-assets mod install first-mod-1.0.0.zip
```

The launcher says what the mod can do: "What it can do: Without asking, it has its own menus, music, sounds, drawing
over the screen and changes to the look." ([Mod Permissions](Mod-Permissions)).

## What the install checks

- The tree: no links or special files, names every system spells the same, the [limits](Mod-Limits).
- `resource.toml`: every key known, every value in its range ([Resource Packages](Resource-Packages)).
- Every file an entry names: present, its extension one of its kind's, and decoded as the game would (a texture that
  does not decode or a glTF that breaks the rules of its kind is an error), with the file and line of each problem.

What only `mod check` or the game finds:

- an override of an id that does not exist (`mod check` with `--data`; the launcher's What the game will mount lists
  it under **Ids nothing below them has**);
- a script's compile error or a `require` that does not resolve (`mod check` with its script helper; the game's log
  and the scripts' monitor, F9).

Ship your own work only, never files of the game.

## Next

- [Mod Cookbook](Mod-Cookbook): short recipes for what mods usually do.
- [Native Menus](Native-Menus), [Music Player](Music-Player), [Model Views](Model-Views).
- [Making a Map](Making-a-Map), [Making a Gamemode](Making-a-Gamemode).
- [Load Order and Priorities](Load-Order-and-Priorities).
