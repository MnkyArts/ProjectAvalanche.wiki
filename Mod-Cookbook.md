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

## Replacing a custom build

Some mods shipped as a changed build of the game, because a package could not reach the game's own screens. These
pages show what a package does instead. Each snippet below is part of a package that `ssx-assets mod check` passes;
the page named with it explains the calls in full.

**The equipment screen's state** ([Front-End and HUD Reads](Front-End-and-HUD-Reads)): the item a rider wears in a
slot, to compare the hovered item with it.

```lua
-- the id the rider wears in the open kind's slot, or nil
local function worn(rider: string, kind: number, slot: number): string?
    for _, l in equipment.getLoadouts() do
        if l.rider == rider then
            for _, w in l.worn do
                if w.kind == kind and w.slot == slot then return w.id end
            end
        end
    end
    return nil
end
```

**Sharper icons drawn from the models** ([Rendered Textures](Rendered-Textures)): every equipment icon rendered at
four times the disc's width and height, the boards seen from below.

```toml
[override."ssx:texture/fe/assets/equipmenticons/*_board_*".render]
camera = { pitch = -89, distance = 1.9 }
width = 336
height = 192

[override."ssx:texture/fe/assets/equipmenticons/*".render]
camera = { yaw = 30, pitch = 10 }
width = 336
height = 192
```

**A menu background of the player's** ([Player Files and Images](Player-Files-and-Images)): a picked picture behind
the globe, drawn as it is when the package's `graded` setting is off.

```lua
local BG = "ssx:texture/frontend/textures/fe_background"

local function pickPicture()
    files.pick({ kind = "image", title = "A menu background" }, function(id: string?, why: string?)
        if not id then return end
        content.override(BG, id)
        content.setGraded(BG, get("graded") ~= false)  -- false: drawn as it is, the globe's atmosphere over it
    end)
end
```

**A shop that sells any design** ([Run-Time Items](Run-Time-Items)): the store's own generator makes a design with the
stats asked for; the new offer shows on the store's list.

```lua
local steps = {}                                       -- a write's id -> what comes next
local before = {}                                      -- the store's offers before a restock

local function sellDesign(kind: number, design: string, rarity: number, stat: number, value: number)
    local st = equipment.getState()
    before = {}
    if st then for _, id in st.store do before[id] = true end end
    local id = items.restock({ { kind = kind, base = design, rarity = rarity,
        stats = { { stat = stat, value = value } } } })
    if id then steps[id] = { next = "restocked" } end
end
```

**A board whose rails glow** ([Item Looks](Item-Looks)): a part mask the package ships
(`"texture/masks/board_rails"` in its `[add]` table) names the rails, and the glow goes on that part.

```lua
local PKG = getResourceName()
local BOARD_DIFFUSE = "ssx:texture/character/textures/custom_0026_board_c0_diffuse"  -- board_elise_default's

items.create({ name = "glow-elise", base = "ssx:board/board_elise_default", title = "Elise Glow", rarity = 3,
    look = {
        masks = { { texture = BOARD_DIFFUSE, image = PKG .. ":texture/masks/board_rails" } },
        parts = { { glow = { colour = 0x33CCFF, intensity = 20, always = true } } },
    } })
```

**A 3-D rider on the rider card, turned and zoomed** ([Disc Screens from Scripts](Disc-Screens-from-Scripts)): a
placement that takes the pointer gets the wheel and drags over what it draws.

```lua
local EQUIP = "ssx:ui/views/equipment"
local CARD = "mView.mcEquipmentRoot.mcRiderMenu.@focus"
local cam = { yaw = 200, pitch = 5, distance = 3 }
local rider = view.new({ rider = "ssx:character/elise", camera = cam })

local placed = screen.place(EQUIP, CARD, function(w: number, h: number, anchor)
    draw.image(0, 0, w, h, rider:image())
end, { input = true })

addEventHandler("onClientPlacementInput", root, function(id: number, dx: number, dy: number, kind, button)
    if id ~= placed then return end
    if kind == "drag" then
        cam.yaw += dx * 0.5
        cam.pitch = math.clamp(cam.pitch - dy * 0.25, -89, 89)
    else                                             -- "wheel": dy notches, positive away from the player
        cam.distance = math.clamp(cam.distance * 0.9 ^ dy, 0.5, 20)
    end
    rider:set({ camera = cam })                      -- camera alone: the rest kept
end)
```

**The main menu without Live Events and RiderNet** ([Menu Flow](Menu-Flow)):

```toml
[add]
"ui/menus/main" = "ui/main.json"
```

```json
{"hide": ["global_events", "ridernet"]}
```

**An event on a drop without a start of the game's** ([Adding Events](Adding-Events)): the added event names its
start, and its own lighting preset, in its record.

```toml
lighting = "ssx:lighting/day_sunny_lighting"

[start]
position = [2.0, 0.5, -3.0]
heading = [0.0, 0.0, 1.0]
```

**A cheat menu** ([Career and Rules](Career-and-Rules)): rule switches and a rider's level, lowered too
(`[permissions] career = true`, `rules = true`).

```lua
local function run(row: number)
    if row == 1 then rules.set("credits.neverSpent", true)   -- the balance checks pass too, the bank stays
    elseif row == 2 then
        rules.set("rewinds.unlimited", true)
        rules.set("rewinds.history", 600)            -- whole seconds, 15 ... 600
        rules.set("rewinds.heldSpeed", 4)            -- 0.25 ... 40
    elseif row == 3 then rules.set("store.rarityFloor", 4)
    elseif row == 4 then career.setRiderLevel("ssx:character/elise", 3)   -- lowering
    elseif row == 5 then career.setRiderLevel("ssx:character/elise", 15)
    end
end
```

**Opening it from any button** ([Actions](Actions)): the player binds the action on the Controls page (a pad
button or a key, the menus' own included); its press may take the menu keys while the menu is open.

```toml
[actions.cheats]
title = "Open the Cheat Menu"
```

```lua
local open = false

local function toggle()
    open = not open
    local held, why = captureMenuKeys(open)          -- from the press's own handler: allowed
    if open and not held then open = false; showHudMessage("Cheats", why or "", 3) end
end

addEventHandler("onClientAction", root, function(action: string, down: boolean)
    if action == "cheats" and down then toggle() end
end)
```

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
