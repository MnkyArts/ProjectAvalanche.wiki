# Disc Screens from Scripts

A client script can reach the game's own screens in two ways:

- **anchors**: find a named clip of any screen (a card, a list, a panel), read where it is and whether it is shown,
  and draw on it, clipped to it and following it as it moves;
- **the movie bridge**: your package's movies (its own screens and its replacements of the game's) call your Luau,
  and your Luau calls functions of the movie.

Both need API level 2 and no permission. A movie of your package is declared under `[actionscript] files`
([Screens, Strings and Fonts](Screens-Strings-and-Fonts)).

## Anchors

A screen is a `ui` id (`ssx:ui/views/equipment`, `ssx:ui/views/mainmenu` …; your own `<package>:ui/<name>`). An
**anchor path** is the dotted instance names below the screen's root, and every path of a game screen starts with
`mView`. Write `.@focus` after a list or grid for its focused cell:

```text
mView.mcEquipmentRoot.mcRiderMenu.@focus
```

A path is at most 256 bytes and 16 names of up to 64 bytes each; another form is the call's error.

| Function | Returns | What |
|---|---|---|
| `screen.anchor(movie, path)` | a `ScreenAnchor`, or `nil` and why | the anchor's last state; it is watched from now on |
| `screen.forget(movie, path)` | `boolean` | stops watching; `true` when it was watched |
| `screen.place(movie, path, draw, options?)` | an id, or `nil` and why | calls `draw(width, height, anchor)` each frame the anchor is shown; `{ input = true }`: it takes the wheel and drags ([below](#the-wheel-and-drags)) |
| `screen.unplace(id)` | `boolean` | stops a placement; `true` when it was yours |

| Event | Arguments | When |
|---|---|---|
| `onClientAnchorChange` | `movie, path, anchor?, reason?` | a watched anchor's state changed (`nil` and the reason when it is gone), before `onClientRender` |
| `onClientPlacementInput` | `id, dx, dy, kind, button?` | the wheel or a drag over a placement that takes them ([below](#the-wheel-and-drags)) |

```lua
type ScreenRect = { x: number, y: number, width: number, height: number }
type ScreenAnchor = { stage: ScreenRect, window: ScreenRect?, visible: boolean, alpha: number,
    kind: "clip" | "list" | "grid" | "text" | "shape" | "bitmap", transition: "entering" | "shown" | "leaving",
    item: number?, cell: ScreenRect? }
```

| Field | What |
|---|---|
| `stage` | what the clip draws, on the 1 280 × 720 stage |
| `window` | the same in the window's pixels |
| `visible` | the clip and every clip above it are visible |
| `alpha` | its opacity, 0 to 1, as drawn |
| `kind` | what the clip is |
| `transition` | the screen's: `entering` while it comes in, `leaving` while it goes, else `shown` |
| `item`, `cell` | for a list or grid: the focused cell's index (from 0) and rectangle |

A text field's text is never read, and while a text field has the keyboard nothing is read at all: a script never
learns what the player types.

**Placing.** What `draw` draws (`draw.*`, a [model view](Model-Views) by its image id) is in the anchor's own place:
(0, 0) is its top left, `width` × `height` its size. The game draws it at the anchor's opacity and **clipped to it**,
and it follows the anchor through the screen's transitions. A placement whose screen is gone is not drawn; it draws
again when the screen comes back.

**Limits.** 32 anchors watched and 16 placements a package, 4 of them taking the wheel and drags; 64 `screen.anchor`
reads a frame.

## The wheel and drags

`screen.place(movie, path, draw, { input = true })` makes a placement that takes the mouse wheel and drags over what it
draws: a 3-D rider you zoom with the wheel and turn by dragging, a map you pan. While the pointer is over what the
placement draws and shows, the wheel's notches go to your package instead of the screen, and so does a drag begun by
a press on it:

| `onClientPlacementInput(id, dx, dy, kind, button?)` | |
|---|---|
| `id` | the placement's id (`screen.place`'s answer) |
| `kind` | `"wheel"`: `dy` is the notches, positive away from the player, `dx` is 0; `"drag"`: `dx`, `dy` in stage pixels (y down) |
| `button` | for a drag: `"left"`, `"right"` or `"middle"` |

- **What the placement takes:** the rectangles of its draws (a rectangle's, an image's or a model view's, a text's
  lines), each cut to the anchor, and only draws you can see (a colour with no alpha takes nothing). Off them the
  screen keeps the pointer: its lists still scroll with the wheel. Where placements overlap, the one placed last takes
  it.
- **A click stays the screen's:** a press released without moving (4 pixels or less) is handed to the screen as a
  click. Moved further, it is your drag until the button is let go; the screen gets neither the moves nor the release.
- **Summed, once a frame:** the notches and the movement of a frame come as one event a placement, a frame later (a
  drag first; notches in the same frame come the next).
- **Never the pad or the keys:** only the mouse's wheel and drags. Not while a popup, a tutorial hint (it takes the
  screen's input, and your placement may still be drawn over it), the pause menu, the Mods screens, a text field or a
  movie is up, not in a ride, not while a package holds the menu keys; when one comes up, a drag ends. Unplacing, the
  anchor hidden or your package stopped gives the pointer back at once.
- At most 4 such placements a package (a fifth is refused: `more than 4 placements that take the pointer of one
  package`); the deltas are at most ±10 000.

```lua
local MOVIE = 'ssx:ui/views/equipment'
local CARD = 'mView.mcEquipmentRoot.mcRiderMenu.@focus'
local cam = { yaw = 0, pitch = 5, distance = 3 }
local rider = view.new({ rider = 'ssx:character/elise', camera = cam })

local id = screen.place(MOVIE, CARD, function(w, h)
    draw.image(0, 0, w, h, rider:image())
end, { input = true })

addEventHandler('onClientPlacementInput', root, function(placed, dx, dy, kind)
    if placed ~= id then return end
    if kind == 'wheel' then
        cam.distance = math.clamp(cam.distance - dy * 0.25, 1, 8)   -- zoom
    else
        cam.yaw = cam.yaw + dx * 0.5                                 -- turn
    end
    rider:set({ rider = 'ssx:character/elise', camera = cam })
end)
```

### Anchors you will want

The lists and grids of the game's screens (`.@focus` follows their focused cell):

| Screen (`ssx:ui/views/…`) | Path | What |
|---|---|---|
| `equipment` | `mView.mcEquipmentRoot.mcRiderMenu` | the rider cards |
| `equipment` | `mView.mcEquipmentRoot.mcSlots.mcCategoryMenu` | the gear categories |
| `equipment` | `mView.mcEquipmentRoot.mcSelectionPanelContainer.mcSelectionPanel.mcGearMenus.mcGearMenu` | the owned gear |
| `equipment` | `mView.mcEquipmentRoot.mcSelectionPanelContainer.mcSelectionPanel.mcGearMenus.mcStoreMenu` | the store |
| `equipmentinventory` | `mView.mcInventory.mcGrid.mcInventoryMenu` | the inventory |
| `mainmenu`, `pausemenu`, `settingsmenu`, `explorepostmenu` | `mView.mcMenu` | the menu |
| `globaldrop` | `mView.mcCustomEvents.mcMenu` | the events |
| `tutorialpausemenu` | `mView.mcTutorialPopup.mcUnblurred.mcCallout.mcListAnim.mcList` | the menu |

Other clips:

| Screen | Path | What |
|---|---|---|
| `equipment` | `mView.mcEquipmentRoot.mcSelectedRider.mcCell` | the chosen rider's card |
| `equipment` | `mView.mcEquipmentRoot.mcSlots.mcAdvance` | the advance button |
| `equipment` | `mView.mcEquipmentRoot.mcSelectionPanelContainer.mcSelectionPanel` | the gear panel |
| `equipment` | `mView.mcEquipmentRoot.mcBioTop` | the rider's perks |
| `equipment` | `mView.mcEquipmentRoot.mcSurvival` | the survival odds |
| `hud` | `mView.mcHudFrame` | the HUD's frame |
| `hud` | `mView.mcScoring.mcMultiplier`, `mView.mcScoring.mcBoostFill`, `mView.mcScoring.mcRewinds` | the score's parts |
| `exploredrop` | `mView.mcInfoPanel`, `mView.mcInfoPanel.mcRivalPanel` | the drop's panel, its rivals |
| `exploreresults`, `raceresults` | `mView.mcBonusPanel` | the results' bonuses |

To find other names, export a screen with `ssx-assets content export ssx:ui/views/<screen>` ([Mod Tools](Mod-Tools))
and open it in a SWF editor: the instance names are the path's names.

## Example: a label on the rider cards

On the equipment screen the focused rider card gets a number and a strip of colour, drawn in the card's place and
clipped to it; it follows the cards as you move between them.

```text
card-label/
  resource.toml
  client/main.luau
```

<!-- file: card-label/resource.toml -->
```toml
[resource]
name = "card-label"
version = "1.0.0"
title = "Card Label"
authors = ["Your Name"]
description = "A number on the focused rider card."
api = 2
type = "mod"

[scripts]
client = ["client/main.luau"]
```

<!-- file: card-label/client/main.luau -->
```lua
--!strict
-- Card Label: on the equipment screen, a number and a strip of colour on the rider card that has the focus, drawn
-- in the card's own place, clipped to it, following it as the cards move.

local MOVIE = "ssx:ui/views/equipment"
local MENU = "mView.mcEquipmentRoot.mcRiderMenu"
local CARD = MENU .. ".@focus"
local COLOURS = { 0xFF33CCFF, 0xFFFF8040, 0xFF80FF40, 0xFFE040E0 }

local focused = 0 -- the focused card, from 0

local menu, why = screen.anchor(MOVIE, MENU)
print(`card-label: watching the rider menu ({if menu then "on the screen" else why})`)

local placed, refused = screen.place(MOVIE, CARD, function(width: number, height: number)
    local colour = COLOURS[focused % #COLOURS + 1]
    draw.rect(0, height - 48, width, 48, tocolor(0, 0, 0, 160))
    draw.rect(0, height - 6, width, 6, colour)
    draw.text(`#{focused + 1}`, width / 2, height - 42, colour, { size = 28, align = "center", shadow = true })
end)
if not placed then
    print(`card-label: not placed: {refused}`)
end

addEventHandler("onClientAnchorChange", root, function(movie, path, anchor, reason)
    if path ~= MENU then
        return
    end
    if anchor and anchor.item then
        focused = anchor.item
        local x = if anchor.cell then math.floor(anchor.cell.x) else -1
        print(`card-label: card {focused + 1} at x {x}, {anchor.transition}`)
    elseif not anchor then
        print(`card-label: the rider menu is gone ({reason or "?"})`)
    end
end)
```

**What you see.** Pick a drop and go to its equipment: the focused rider card shows `#1` on a dark strip at its
bottom with a blue line; move right and the label follows to the next card, `#2` in orange. Leave the screen and the
label goes with it.

```text
scripts: [card-label] card-label: watching the rider menu (not read yet: its state comes with onClientAnchorChange)
scripts: [card-label] card-label: the rider menu is gone (the movie is not loaded)
scripts: [card-label] card-label: card 1 at x 109, shown
scripts: [card-label] card-label: card 1 at x 96, shown
scripts: [card-label] card-label: the rider menu is gone (the screen is not on the display list)
scripts: [card-label] card-label: card 1 at x 96, shown
scripts: [card-label] card-label: card 2 at x 206, shown
scripts: [card-label] card-label: card 3 at x 316, shown
scripts: [card-label] card-label: card 8 at x 866, shown
scripts: [card-label] card-label: card 8 at x 844, shown
```

At the start the rider menu's movie is not loaded yet. On the equipment screen the card is first at x 109 while it
slides in, then at 96; "gone" is the screen leaving (here for the notes of [Menu Flow](Menu-Flow)). Moving right
brings a line for each card; at the right edge the cards scroll, and the line comes again for each step of the
slide (x 866, 844 …). The event can repeat with the same values: keep your handler cheap.

### Variations

- **A 3-D rider in the card:** draw a [model view](Model-Views) in the placement:
  `draw.image(0, 0, width, height, live:image())`, and `live:set({ rider = … })` when `item` changes.
- **A badge on the HUD:** place on `ssx:ui/views/hud` `mView.mcHudFrame`; the badge follows the HUD's frame.
- **Know when a screen opens:** watch any anchor of it; `onClientAnchorChange` brings `entering`, then `shown`.

## The movie bridge

Your package's movies use ActionScript 2's own `flash.external.ExternalInterface`:

```actionscript
import flash.external.ExternalInterface;

// Call your Luau: raised as onClientMovieCall(movie, "pressed", count) to your package alone, a frame later.
ExternalInterface.call("pressed", count);

// Let your Luau call the movie: screen.call(movie, "setStatus", text) runs this before the next frame is drawn.
ExternalInterface.addCallback("setStatus", this, function(text) {
    txtStatus.text = text;
    return "shown: " + text;
});
```

| Function / event | Arguments | Returns |
|---|---|---|
| `screen.call(movie, name, ...)` | your movie's `ui` id (or the game screen it replaces), the callback's name (1 to 128 bytes), values | an id, or `nil` and why |
| `onClientMovieCall` | `movie, name, ...` (the movie's values) | |
| `onClientMovieResult` | `id, ok, value, reason?` (the callback's return value) | |

```lua
addEventHandler("onClientMovieCall", root, function(movie, name, count)
    if name == "pressed" then
        screen.call(movie, "setStatus", `Luau saw press {count}`)
    end
end)

addEventHandler("onClientMovieResult", root, function(id, ok, value, reason)
    print(if ok then `the movie answered {value}` else `the call failed: {reason}`)
end)
```

`ExternalInterface.call` returns `undefined` in the movie: the answer comes back through a callback. Only your own
movies on the screen are reachable; the game's own movies never reach the bridge.

**Values** cross copied: `nil`, booleans, numbers, strings, a table keyed 1 … n as an `Array`, a table keyed by
strings as an `Object`, and back. Functions, clips and text fields never cross. A movie's `undefined` members are left
out of the Luau table.

**Limits.** A callback name 1 to 128 bytes, 256 callbacks a movie; 64 values and 64 KiB a call, 1 MiB of calls a frame
a movie, strings of 64 KiB, tables nested 16 deep with 4 096 entries; 64 `screen.call`s a frame a package. Past a limit
the call is refused, and the game's log says `mods: <package> (<movie>): ExternalInterface refused <name>: <why>`. A
movie that floods the game is stopped, and the game's own screen takes its place at once.

## Movies on an anchor

A movie id (the game's, or one of your package's) plays on an anchor: over the clip's rectangle, covering it at the movie's own aspect (centred, what lies past the clip cut), at the clip's alpha, under your own placements. Its sound is not played.

| Function | Returns | What |
|---|---|---|
| `movie.play({ movie, screen, anchor, loop?, paused? })` | id, or `nil` and why | starts it |
| `movie.pause(id)`, `movie.resume(id)` | `boolean` | holds the picture / plays on |
| `movie.stop(id)` | `boolean` | stops it; the clip shows as the game draws it again |
| `movie.state(id)` | the state, a reason | `loading`, `playing`, `paused`, `ended`, `failed`, `stopped`, `none` |
| event `onClientMovieEnd(id, reason?)` | | a movie that does not loop ended, or failed |

```lua
-- the stinger on the focused rider card, looping, while the equipment screen is up
local id = movie.play({ movie = 'ssx:movie/alps_stinger', screen = 'ssx:ui/views/equipment',
    anchor = 'mView.mcEquipmentRoot.mcRiderMenu.@focus', loop = true })
```

One movie a package and two in all, one on an anchor; a movie is drawn every frame its clip is on the screen and shown, in the menus and on the HUD alike, and it keeps playing across a ride's start and end until you stop it or your package stops. A package's movie keeps every limit of [Movies](Movies).

## Next

- [Screens, Strings and Fonts](Screens-Strings-and-Fonts): your own movies and replaced screens.
- [Native Menus](Native-Menus): menus with no movie at all.
