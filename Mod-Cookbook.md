# Mod Cookbook

Short recipes for what mods usually do. The scripts below are one package, `cookbook`, so you can install it whole
and take out what you need; each recipe is one file. The bigger jobs have pages of their own (the table at the end).

Installed whole, in a ride the time since the start shows in the top left corner (`0:20.9`), a thin blue bar marks
the right edge of the screen, and a long jump ends with **BIG AIR** on the HUD. In the game's menus (SSX HOME and on)
your credits show in the bottom right corner (`14000 credits`). F7 hides these extras and shows them again.

```text
cookbook/
  resource.toml
  lib/state.luau
  ride_timer.luau
  big_air.luau
  extras_key.luau
  credits_corner.luau
  wide_screen.luau
  state_log.luau
```

<!-- file: cookbook/resource.toml -->
```toml
[resource]
name = "cookbook"
version = "1.0.0"
title = "Cookbook"
authors = ["Your Name"]
description = "Small recipes: a ride timer, big air messages, credits in the menus and more."
api = 2
type = "mod"

[scripts]
client = ["*.luau"]

# Modules the client scripts require: a client receives only what [scripts] and [files] name.
[files]
include = ["lib/*.luau"]
```

## Share state between scripts

Every script has its own globals: a global one script sets is not seen by another. Share through a module:
`require` runs it once and hands every script the same table.

The game finds a module from the package's root (`require("lib/state")` is `lib/state.luau`); luau-lsp looks from the
requiring file's folder. The recipes sit at the package's root, where the two agree.

<!-- file: cookbook/lib/state.luau -->
```lua
--!strict
-- Shared by the cookbook's scripts: each script has its own globals, a module is run once and shared.
local state = {
    rideStart = 0, -- os.clock() when the ride began
    extras = true, -- F7 shows and hides the extras
}
return state
```

## A ride timer

`onClientStateChange` tells you when a ride starts; `os.clock` measures it.

<!-- file: cookbook/ride_timer.luau -->
```lua
--!strict
-- Recipe: a ride timer in the top left corner.
local state = require("lib/state")

addEventHandler("onClientStateChange", root, function(new, old)
    if new == "ride" and old == "loading" then
        state.rideStart = os.clock()
    end
end)

addEventHandler("onClientRender", root, function()
    if not state.extras or game.getState().state ~= "ride" then
        return
    end
    local t = os.clock() - state.rideStart
    draw.text(string.format("%d:%04.1f", t // 60, t % 60), 24, 24, tocolor(255, 255, 255), { size = 22, shadow = true })
end)
```

## A message after a long jump

`onClientRiderLand(airTime, bail)` comes at every landing; `showHudMessage` uses the HUD's own message panel (once a
second at most, and not while the game shows its own).

<!-- file: cookbook/big_air.luau -->
```lua
--!strict
-- Recipe: a message on the HUD after a long jump.
local MIN_AIR = 2.0 -- seconds

addEventHandler("onClientRiderLand", root, function(airTime: number, bail: boolean)
    if airTime >= MIN_AIR and not bail then
        local shown = showHudMessage("BIG AIR", string.format("%.1f seconds in the air", airTime), 2)
        print(string.format("cookbook: big air, %.1f s (%s)", airTime, if shown then "shown" else "the game's message is up"))
    end
end)
```

A trick drop ridden for a minute had 23 landings, three of them after more than 2 seconds in the air; each showed the
HUD's panel **BIG AIR** with `2.1 seconds in the air`:

```text
scripts: [cookbook] cookbook: big air, 2.1 s (shown)
scripts: [cookbook] cookbook: big air, 2.3 s (shown)
scripts: [cookbook] cookbook: big air, 2.1 s (shown)
```

## A key of your own

`bindKey` takes the keys the game never reads (F2 to F8, F10 to F12, the digits, most of the number pad and a few more:
[Client Script API](Client-Script-API#keys)). `playSound("select")` plays the menus' own select sound.

<!-- file: cookbook/extras_key.luau -->
```lua
--!strict
-- Recipe: a key that shows and hides the cookbook's extras (F7; the free keys: Client Script API).
local state = require("lib/state")

bindKey("f7", "down", function()
    state.extras = not state.extras
    playSound("select")
    print(`cookbook: extras {if state.extras then "on" else "off"}`)
end)
```

## The credits in the menus

`career.getProfile()` reads the profile without any permission; only changing it needs `career = true`
([Career and Rules](Career-and-Rules)).

<!-- file: cookbook/credits_corner.luau -->
```lua
--!strict
-- Recipe: the profile's credits in a corner of the menus (reading the profile needs no permission).
local state = require("lib/state")

addEventHandler("onClientRender", root, function()
    local where = game.getState().state
    if not state.extras or (where ~= "menu" and where ~= "main_menu") then
        return
    end
    local profile = career.getProfile()
    if profile then
        draw.text(`{profile.credits} credits`, 1256, 690, tocolor(255, 220, 60), { size = 18, align = "right", shadow = true })
    end
end)
```

## Drawing at the edge of a wide screen

`draw.*` draws on the 1 280 × 720 stage, centred in the window. On a window wider than 16:9 the stage does not reach
the sides; `getScreen()` tells you where they are.

<!-- file: cookbook/wide_screen.luau -->
```lua
--!strict
-- Recipe: drawing at the window's own edges on a wide screen (draw.* draws on the 1280 x 720 stage).
local state = require("lib/state")

addEventHandler("onClientRender", root, function()
    local screen = getScreen()
    if not state.extras or not screen or game.getState().state ~= "ride" then
        return
    end
    -- The window's right edge in stage units: the stage is stageWidth pixels wide for its 1280 units.
    local scale = screen.stageWidth / 1280
    local right = (screen.width - screen.stageX) / scale
    draw.rect(right - 8, 0, 8, 720, tocolor(60, 180, 255, 160))
end)
```

## Where the game is

Print the state, view and event names as you play, then use them in your own checks.

<!-- file: cookbook/state_log.luau -->
```lua
--!strict
-- Recipe: where the game is, in the log (helps to find the state and view names for your own checks).
addEventHandler("onClientStateChange", root, function(new, old)
    local s = game.getState()
    print(`cookbook: {old} -> {new} (view {s.view or "-"}, event {s.event or "-"}, session {tostring(s.session)})`)
end)
```

```text
scripts: [cookbook] cookbook: boot -> menu (view avahub, event -, session false)
scripts: [cookbook] cookbook: menu -> menu (view avamodsnotice, event -, session false)
scripts: [cookbook] cookbook: menu -> loading (view -, event -, session false)
scripts: [cookbook] cookbook: loading -> ride (view -, event race_ghosts, session false)
scripts: [cookbook] cookbook: ride -> menu (view avamodsnotice, event -, session false)
```

`menu -> menu` is a change of the view alone: the event comes when the state or the view changes.

## More recipes

| You want to | Page |
|---|---|
| replace a texture, a board design | [Making a Mod](Making-a-Mod), [Textures and Models](Textures-and-Models) |
| add songs to the game's playlists | [Adding Music](Adding-Music) |
| play your own songs from a menu | [Music Player](Music-Player) |
| a menu of your own | [Native Menus](Native-Menus) |
| a settings page without a script | [Settings Pages](Settings-Pages) |
| show the player's own picture or movie | [Player Files and Images](Player-Files-and-Images) |
| a 3-D rider in a menu | [Model Views](Model-Views) |
| give credits, unlock items, switch rules | [Career and Rules](Career-and-Rules) |
| a board or suit of your own at run time | [Run-Time Items](Run-Time-Items) |
| recolour the rider's jacket, make it glow | [Item Looks](Item-Looks) |
| draw on a card of the game's screens | [Disc Screens from Scripts](Disc-Screens-from-Scripts) |
| translate the game | [Screens, Strings and Fonts](Screens-Strings-and-Fonts) |
| change the physics or the scoring | [Data Patches](Data-Patches) |
| an event of your own with rivals | [Adding Events](Adding-Events) |
| a map or a gamemode | [Making a Map](Making-a-Map), [Making a Gamemode](Making-a-Gamemode) |
