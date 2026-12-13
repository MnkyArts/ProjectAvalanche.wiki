# Model Views

A client script can show the game's 3-D models in its menus and over the screen: a **view** is a live picture of a
rider in a suit with a board, an item, a model or a game object, with a camera the script (or the player) turns; a
**render** is such a picture made once into an image, for icons. The game draws them with its own character materials
and lighting, off the screen, and hands your script an image id to draw.

Views need API level 2 and no permission.

## Views

| Function | Returns | What |
|---|---|---|
| `view.new(options)` | a `View` | opens a view |
| `v:set(options)` | `true` | changes it: `camera` alone turns the camera and keeps the rest; any other field replaces what the view shows (and keeps the camera unless you give one) |
| `v:image()` | the id | the view's live image id, `<package>:view/<n>` |
| `v:state()` | the state, a reason | `"loading"`, `"shown"`, `"failed"` and why, or `"closed"` |
| `v:close()` | `boolean` | closes it; `false` when it was closed already |

Draw the view with its image id wherever an image id is taken: `draw.image(x, y, w, h, v:image())` over the ride or in a
menu's [canvas](Native-Menus), or `picture = v:image()` on a menu row or list item. A view lives until you close it or
your package stops; a handle you drop does not close it.

### What a view shows

The options are one table; every field is optional, but a view shows exactly one subject:

| Field | Type | What |
|---|---|---|
| `rider` | a `character` id | a rider; dress it with `suit`, `board` and `gear` |
| `suit` | a `gear` id | the rider's suit |
| `board` | a `board` id (or an item of your package) | the rider's board |
| `gear` | a list of up to 16 `gear` ids | more gear on the rider |
| `item` | a `gear` or `board` id (or an item of your package) | the item alone, or on `rider`'s rig when `rider` is given |
| `model` | a `model` id | a model; with `material` (a `material` id) |
| `object` | an `object` id | a game object |
| `anim` | an `anim` id (`<ns>:anim/<bundle>/<clip>`) | a clip played in a loop on the rider's or item's rig; a rider is posed as in a ride (the forearm twists, sleeves, fingers, pack and hair follow) |
| `hold` | seconds | holds `anim` at that time instead of looping |
| `lighting` | a `lighting` id | the light (`ssx:lighting/default_lighting` by default; `ssx:lighting/day_sunny_lighting` shows an item as on the mountain) |
| `camera` | `{ yaw?, pitch?, distance?, target? }` | `yaw` in degrees turns the subject under the light, `pitch` ±89°, `distance` 0 to 1 000 m, `target` a point within 1 000 m; distance and target follow the subject's size when left out |

`listContent("character")`, `("gear")` and `("board")` list the disc's riders, gear and boards from the scripts'
start, with the packages' own ([Client Script API](Client-Script-API#the-game)).

Two subjects, a suit without a rider, `hold` without `anim`, an id of the wrong kind, an unknown field or a number that
is not finite is an error that names the field. An id the game does not have opens the view and fails it:
`v:state()` returns `"failed", "ssx:character/nobody: no such record on the disc"`.

A change waits while the view's last load runs (the latest change wins; camera turns apply at once), and the view keeps
its last picture until the new one is ready.

## Renders

| Function | Returns | What |
|---|---|---|
| `image.renderModel(options)` | the id | renders once into `<package>:generated/<name>`; a render of a name you rendered before replaces its picture when it is done |
| `image.state(id)` | the state, a reason | `"loading"`, `"ready"`, `"failed"` and why, or `"none"` |
| `image.remove(id)` | `boolean` | removes one of your generated images |

The options are a view's (one subject, `anim`, `hold`, `lighting`, `camera`) plus `name` (the image's name), `width`
and `height` (1 to 1 024).

A picture that should replace a texture at every start, without a script, is a recipe:
[Rendered Textures](Rendered-Textures) (rendered once, kept on disk, rendered again only when what it shows changes).

## Limits

| What | At most |
|---|---|
| views open, all packages together | 2 |
| views opened a second, a package | 4 |
| a view's size | 2 048 a side and 1 920 × 1 080 pixels (drawn larger, it is scaled) |
| renders started a second, a package; not yet done | 2; 4 |
| a package's generated images (renders and pixels) | 256 and 64 MiB |
| GPU memory of all views and renders | 512 MiB |
| a subject | a million triangles, 256 MiB of textures |

A call past a limit is an error with the numbers; a subject past the engine's limits fails with them.

## Example: a rider viewer

A [native menu](Native-Menus) with a rider you pick, shown in a canvas that the right stick or a drag turns, and a
portrait rendered once as the row's picture.

```text
rider-viewer/
  resource.toml
  client/main.luau
```

<!-- file: rider-viewer/resource.toml -->
```toml
[resource]
name = "rider-viewer"
version = "1.0.0"
title = "Rider Viewer"
authors = ["Your Name"]
description = "The game's riders in 3-D, turned with the right stick."
api = 2
type = "mod"

[scripts]
client = ["client/main.luau"]
```

<!-- file: rider-viewer/client/main.luau -->
```lua
--!strict
-- Rider Viewer: a 3-D rider in a menu, turned with the pointer or the right stick, and a portrait rendered once.

-- The menu's rows are tables of different kinds: one list type for the strict checker.
type Row = { [string]: any }

local riders: { string } = {} -- the disc's riders, by id
local names: { string } = {}
local chosen = 1
local yaw, pitch = 20, 5
local live: View? = nil -- the view, open while the menu is
local portrait: string? = nil -- the first rider's portrait, rendered once

-- The disc's riders, looked up once (the game lists them before the scripts start).
local function findRiders(): boolean
    if #riders == 0 then
        for _, id in listContent("character") do
            if string.sub(id, 1, 4) == "ssx:" then
                table.insert(riders, id)
            end
        end
        table.sort(riders)
        for i, id in riders do
            names[i] = string.match(id, "[^/]+$") or id
        end
    end
    return #riders > 0
end

local function turn()
    if live then
        live:set({ camera = { yaw = yaw, pitch = pitch } })
    end
end

local function riderRows(): { Row }
    return {
        {
            id = "rider",
            kind = "choice",
            label = "Rider",
            values = names,
            picture = portrait,
            get = function()
                return chosen
            end,
            set = function(index: number)
                chosen = index
                if live then
                    live:set({ rider = riders[chosen] })
                end
                print(`rider-viewer: {riders[chosen]}`)
            end,
        },
        {
            id = "state",
            kind = "label",
            label = "View",
            get = function()
                if not live then
                    return "closed"
                end
                local state, why = live:state()
                return if why then `{state}: {why}` else state
            end,
        },
        {
            id = "stage",
            kind = "canvas",
            label = "Rider",
            rows = 6,
            draw = function(width, height, focused)
                draw.rect(0, 0, width, height, tocolor(12, 16, 24, 255))
                if live then
                    draw.image(0, 0, width, height, live:image())
                end
            end,
            run = function(key)
                if key == "left" then
                    yaw -= 15
                elseif key == "right" then
                    yaw += 15
                end
                turn()
            end,
        },
    }
end

-- Without a rider of the disc to show, the page has one line that says so.
local function build()
    local rows: { Row } = if findRiders()
        then riderRows()
        else { { id = "wait", kind = "label", label = "Riders", get = function()
            return "none listed"
        end } }
    return {
        title = "Rider Viewer",
        pages = {
            {
                id = "main",
                title = "RIDER VIEWER",
                subtitle = "Turn the rider with the right stick or a drag",
                rows = rows,
            },
        },
    }
end

ui.menu(build())

-- The view is opened with the menu and closed with it: views are few (two for all packages together).
addEventHandler("onClientMenuOpen", root, function(page: string)
    if live or not findRiders() then
        return
    end
    local opened = view.new({ rider = riders[chosen], camera = { yaw = yaw, pitch = pitch } })
    live = opened
    if not portrait then
        portrait = image.renderModel({ name = "portrait", width = 256, height = 256, rider = riders[1] })
    end
    ui.menu(build())
    print(`rider-viewer: {#riders} riders, view {opened:image()}, portrait {portrait or "-"}`)
end)

addEventHandler("onClientMenuClose", root, function()
    if live then
        live:close()
        live = nil
    end
end)

addEventHandler("onClientMenuRowInput", root, function(page: string, row: string, dx: number, dy: number, kind: string)
    if row ~= "stage" then
        return
    end
    local scale = if kind == "stick" then 4 else 0.5
    yaw += dx * scale
    pitch = math.clamp(pitch + dy * scale, -60, 60)
    turn()
end)
```

**What you see.** **Options → Mods → Rider Viewer**: the **Rider** row reads `< alex >` (the twelve riders by
id) with the rendered portrait as its picture; left and right switch the rider. **View** reads `loading` and then
`shown`, and the canvas below shows the rider standing in the menu's light. Move down to the canvas: the right stick or
a drag turns the rider, left and right by 15°. Leave the menu and the view is closed; open it again and it opens anew.

```text
scripts: [rider-viewer] rider-viewer: 12 riders, view rider-viewer:view/1, portrait rider-viewer:generated/portrait
scripts: [rider-viewer] rider-viewer: ssx:character/eddie
scripts: [rider-viewer] rider-viewer: ssx:character/elise
scripts: [rider-viewer] rider-viewer: ssx:character/griff
```

### Variations

- **Dress the rider:** `live:set({ rider = "ssx:character/elise", suit = "ssx:gear/jacket/suit_default_elise",
  board = "ssx:board/board_elise_default" })`; gear and board ids are on [Content IDs and Kinds](Content-IDs-and-Kinds)
  (`listContent("gear")`, `listContent("board")`).
- **A board alone:** `view.new({ item = "ssx:board/board_mac_default", camera = { yaw = 90 } })`.
- **A turntable:** `setTimer(function() yaw += 3; live:set({ camera = { yaw = yaw } }) end, 50, 0)`.
- **Icons for a list:** render one image per item (two a second at most: start them from a timer) and give each list
  item `picture = "<package>:generated/<name>"`; a picture shows as soon as its render is ready.
- **Over the ride:** `draw.image` of a view in `onClientRender` shows the 3-D picture on the HUD.

## Next

- [Run-Time Items](Run-Time-Items): items your package makes, shown in views.
- [Item Looks](Item-Looks): colours, masks and glow on a worn item.
