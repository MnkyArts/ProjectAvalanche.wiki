# Native Menus

A package's client script can give the player a menu of its own: pages of option rows, lists of pictures, colour
pickers and areas the script draws into. The game builds the menu with its own screens, so it looks like the game's
options, works with the pad, the keyboard and the mouse, scales with the window and follows the game's sounds and
button prompts. You never draw a menu by hand and never take keys from the game.

Menus need API level 2 (`api = 2`) and no permission. Servers' resources can have menus too.

## Where the player finds it

- **Options → Mods** in the Project Avalanche menu lists every enabled package with a menu or a
  [settings page](Settings-Pages): its title, version, authors and description, and the key the player gave it.
- **Mods** in the pause menu opens the same list during a ride.
- On the list, **A** opens the package's first page, **Y** assigns a key to it (the next key or pad button pressed;
  Escape or the pad's **B** cancels, after 10 s it gives up) and **X** clears the key. A key that the game also uses is shown with what it
  also does, never refused. In a single-player ride the key pauses the ride as the pause menu does and opens the
  package's first page; in a multiplayer session the pause menu opens with the page.
- **B** goes back one page, and from the first page back to the list. The game keeps up to 16 places to go back to.

A script never opens its menu by itself: the player does. Once one of your pages is shown, the script can move to
another page (`ui.open`) or leave (`ui.close`).

The Mods screens always get the player's input: a package that holds the menu keys for a menu it draws itself
(`captureMenuKeys`, [Keys at level 2](Client-API-Libraries#keys-at-level-2)) loses them as the Mods list opens.

## The `ui` library

| Function | Returns | What |
|---|---|---|
| `ui.menu(spec)` | `true` | gives the package its menu, replacing the one it had. The spec is checked whole: a fault raises an error that names its place (`pages[1].rows[4]: no field "lable"`) and nothing changes |
| `ui.open(page?)` | `boolean` | while one of the package's pages is shown, shows its page `page` (its first page without one); `false` when none of its pages is shown or there is no such page |
| `ui.close()` | `boolean` | while one of the package's pages is shown, goes back to the Mods list; `false` when none is shown |
| `ui.refresh()` | `boolean` | reads the shown page's `get`s (its lists' too) again in the next frame; `false` when the package has no menu |
| `ui.getPad()` | `PadState` | `{ input, kind, sticks?, triggers? }`: the input the player used last (`"keyboard"` or `"pad"`) and the pad's kind (`"xbox"`, `"playstation"`, `"nintendo"`, `"other"`, `"none"`), for prompts you draw yourself; on a menu screen also the pad's sticks and triggers ([Front End and HUD Reads](Front-End-and-HUD-Reads#the-pad-in-the-menus)) |
| `ui.getGlobe()` | `string?` | while the front end's globe is shown, its zoom: `"world"`, `"range"`, `"peak"` or `"drop"`; `nil` elsewhere (in a ride there is no globe) |

The game shows a new menu at most every 0.25 s; call `ui.menu` again whenever the menu's shape changes (a page or row
added or removed). Values that change are read through the rows' `get` callbacks, so you do not need a new menu for
them.

## The spec

```lua
ui.menu({
    title = "My Mod",              -- optional: the list's title (the package's name without it), 64 characters
    description = "What it does",  -- optional: 256 characters, at most 4 lines
    pages = {                      -- 1 to 31 pages
        { id = "main", title = "MY MOD", subtitle = "optional, 128 characters", rows = { ... } },
    },
})
```

A page has `id` (required), `title` (required) and `rows` (required, at most 128; 127 on the first page, which keeps one
for the **Settings** row, 126 when the package declares [actions](Actions), which keeps one more for the **Controls**
row), and an optional `subtitle`. The first page is the one the list opens.

**In `--!strict` scripts** a list of rows of different kinds does not type-check as written: Luau takes the first row's
shape for the whole list. Give the list one type, as the examples below do:

```lua
type Row = { [string]: any }
-- …
rows = { { id = "a", kind = "toggle", … }, { id = "b", kind = "label", … } } :: { Row },
```

Every row has an `id` and a `kind`, and may have:

| Field | Type | Default | What |
|---|---|---|---|
| `id` | string | required | unique on its page; 1 to 64 of `a-z A-Z 0-9 _ . -`. Ids starting with `_` are the game's |
| `kind` | string | required | one of the kinds below |
| `label` | string | the id | the row's text, 64 characters |
| `description` | string | none | shown when the row has the focus, 256 characters, 4 lines |
| `enabled` | boolean | `true` | `false` shows the row greyed out; it cannot be changed or run |
| `picture` | string | none | an image id shown on the row (below) |
| `input` | boolean | `false` | the row hears the pointer's drags and the right stick while it has the focus (`onClientMenuRowInput`) |

### The row kinds

| `kind` | Fields | Callbacks | The player |
|---|---|---|---|
| `header` | | | a heading between rows |
| `label` | `value` (64 characters) | `get() -> string` | reads a value |
| `action` | `confirm` (a question, 256 characters) | `run()` | presses A; with `confirm`, answers Yes or No in the game's popup first |
| `toggle` | `value` (boolean) | `get() -> boolean`, `set(on)` | steps it left or right |
| `choice` | `values` (1 to 64 strings), `value` (1-based index) | `get() -> index`, `set(index)` | steps through the values |
| `slider` | `min` (0), `max` (1), `step` ((max − min) / 20), `value` | `get() -> number, text?`, `set(number)` | steps it left or right; `get`'s second result is the text shown for the value |
| `number` | `min` (0), `max` (1), `step` (1), `decimals` (0 to 6, 0), `value` | `get() -> number`, `set(number)` | steps it, or presses A and types it on the on-screen keyboard |
| `text` | `value`, `maxLength` (1 to 256, 256) | `get() -> string`, `set(text)` | presses A and types on the on-screen keyboard |
| `page` | `target` (a page id) | | presses A to open that page |
| `list` | `tabs` or `items`, `search`, `tiles` | `get() -> tabs or items`, `pick(tab, item)` | picks an item; LB / RB change the tab; F or the right stick's click searches |
| `color` | `value` (`0xRRGGBB`), `swatches` (up to 32 colours), `wheel` (`true`) | `get() -> colour`, `set(colour)` | steps through the swatches and the colours picked last, or opens the colour editor (a wheel of hue and saturation with a brightness bar) |
| `canvas` | `rows` (1 to 6, 1) | `draw(width, height, focused)`, `run(key)` | sees what the script draws; with the focus, left, right and A reach `run` as `"left"`, `"right"` and `"accept"` |

A row may only have the callbacks of its kind: a `set` on a `label` is an error. Callbacks are optional; a row
without `get` shows the value the spec gave.

**Lists.** A list has either `items` (one tab) or `tabs`, each `{ id, title, items }` (at most 8 tabs). An item is
`{ id, label?, value?, picture? }`: `id` (1 to 64 of `a-z A-Z 0-9 _ . -`, as a tab's and a page's; a content id or a
file's id has `:` and `/`, so give the item a key of your own), `label` (64 characters, the id without it), `value` (a
second column, 64 characters) and `picture`. A list holds at most 10 000 items in all. `search = true` lets the player search it;
`tiles = true` shows it as a grid of tiles (5 × 3 at a time) instead of rows (12 at a time). Its `get` may return the
tabs (`{ { id, title, items }, … }`) or, for a list of one tab, just the items. `pick(tab, item)` gets the tab's id
and the item's id.

**Pictures.** A `picture` is any image id `draw.image` takes: a texture of the game or of a package
(`"ssx:texture/…"`, `"mymod:texture/icon"`), or a live image of your own package: a model view
(`"mymod:view/1"`, [Model Views](Model-Views)), a generated image (`"mymod:generated/badge"`) or a picture of the
player's (`"mymod:user/image/photo"`, [Player Files and Images](Player-Files-and-Images)). A live image need not exist
yet: it is drawn once it is there, and again as it changes. The picture is fitted into its place with its aspect kept.

**Canvases.** `draw(width, height, focused)` draws with `draw.text`, `draw.rect` and `draw.image` in the canvas's own
place: `0, 0` is its top left corner, `width × height` its size in stage pixels, and anything outside is cut off. The
draws count against your package's [drawing limits](Client-Script-API#drawing).

### Limits

| What | At most |
|---|---|
| menus (all packages) | 128 |
| pages; rows a page | 31, 30 with [actions](Actions) (the settings and controls pages are kept); 128 (127 on the first page, 126 with actions) |
| choices; tabs; items in a list | 64; 8; 10 000 |
| titles and labels; values; subtitles; descriptions | 64; 64; 128; 256 characters (4 lines) |
| decimals; steps from `min` to `max` | 6; 1 000 000 |
| `min`, `max` | ±2^53 |
| swatches | 32 |
| fields in one table of the spec | 32 |

Strings are counted in characters. Every number must be finite. The spec must be plain tables: a table with a
metatable, an unknown field or a value of the wrong type is refused.

## When the callbacks run

The callbacks run once a frame, after `onClientRender`, each under your package's time budget
([Scripting Overview](Scripting-Overview#budgets)):

1. the player's changes: `set`, `run` and `pick` of what the player did, and the menu events;
2. the shown page's `get`s, a share of them each frame (all of them after the page opens or after `ui.refresh()`);
3. the shown canvases' `draw`.

The menu shows the values of the last frame the script answered: a script runs a frame behind the game, which a menu
never notices. An answer of the wrong type (a `get` of a toggle that returns a number), or past a limit, is refused and
told once in your package's output; so is a `get` or `draw` that raises an error (again only after it worked in
between). A callback that runs past its budget stops the whole package, as any call does, and its menu leaves the list.

## Events

| Event | Arguments | When |
|---|---|---|
| `onClientMenuOpen` | `page` | one of your pages is shown (the first one when the player opens your menu) |
| `onClientMenuClose` | | the player left your menu |
| `onClientMenuRowInput` | `page, row, dx, dy, kind` | a row with `input = true` (and every canvas) that has the focus: `kind = "drag"` for the pointer's drags in stage pixels, `kind = "stick"` for the right stick, −1 to 1 with y up |

## Example: every row kind

The package shows one menu with every kind of row, each wired to a value of the script, and prints what the player
does.

```text
menu-tour/
  resource.toml
  client/main.luau
  textures/star.png
```

`textures/star.png` is a small picture of your own (here a 64 × 64 star); it is the picture of the list's items.

<!-- file: menu-tour/resource.toml -->
```toml
[resource]
name = "menu-tour"
version = "1.0.0"
title = "Menu Tour"
authors = ["Your Name"]
description = "Every kind of row a package's menu can have."
api = 2
type = "mod"

[add]
"texture/star" = "textures/star.png"

[scripts]
client = ["client/main.luau"]
```

<!-- file: menu-tour/client/main.luau -->
```lua
--!strict
-- Menu Tour: one menu with every kind of row, each wired to a value of the script.

-- The menu's rows are tables of different kinds: one list type for the strict checker.
type Row = { [string]: any }

local fast = false
local mode = 1
local volume = 0.5
local count = 3
local name = "Rider"
local tint = 0x33AAFF
local picked = "nothing yet"
local dot = 0

local MODES = { "Calm", "Busy", "Wild" }

local function star(id: string, label: string, value: string)
    return { id = id, label = label, value = value, picture = "menu-tour:texture/star" }
end

local function reset()
    fast, mode, volume, count, name, tint = false, 1, 0.5, 3, "Rider", 0x33AAFF
    ui.refresh()
    print("menu-tour: every value reset")
end

local function chosen(tab: string, item: string)
    picked = `{tab}/{item}`
    print(`menu-tour: picked {picked}`)
    ui.open("main")
end

ui.menu({
    title = "Menu Tour",
    description = "Every kind of row a package's menu can have.",
    pages = {
        {
            id = "main",
            title = "MENU TOUR",
            subtitle = "Every row kind, wired to the script",
            rows = {
                { id = "values", kind = "header", label = "Values" },
                {
                    id = "status",
                    kind = "label",
                    label = "Last pick",
                    get = function()
                        return picked
                    end,
                },
                {
                    id = "fast",
                    kind = "toggle",
                    label = "Fast mode",
                    description = "Left and right switch it.",
                    get = function()
                        return fast
                    end,
                    set = function(on)
                        fast = on
                        print(`menu-tour: fast {fast}`)
                    end,
                },
                {
                    id = "mode",
                    kind = "choice",
                    label = "Mode",
                    values = MODES,
                    get = function()
                        return mode
                    end,
                    set = function(index)
                        mode = index
                        print(`menu-tour: mode {MODES[mode]}`)
                    end,
                },
                {
                    id = "volume",
                    kind = "slider",
                    label = "Volume",
                    min = 0,
                    max = 1,
                    step = 0.05,
                    get = function()
                        return volume, `{math.floor(volume * 100 + 0.5)} %`
                    end,
                    set = function(v)
                        volume = v
                        print(`menu-tour: volume {volume}`)
                    end,
                },
                {
                    id = "count",
                    kind = "number",
                    label = "Count",
                    min = 0,
                    max = 99,
                    step = 1,
                    get = function()
                        return count
                    end,
                    set = function(n)
                        count = n
                        print(`menu-tour: count {count}`)
                    end,
                },
                {
                    id = "name",
                    kind = "text",
                    label = "Name",
                    maxLength = 16,
                    get = function()
                        return name
                    end,
                    set = function(text)
                        name = text
                        print(`menu-tour: name {name}`)
                    end,
                },
                {
                    id = "tint",
                    kind = "color",
                    label = "Tint",
                    swatches = { 0xFF3B30, 0xFFCC00, 0x34C759, 0x33AAFF, 0xFFFFFF },
                    get = function()
                        return tint
                    end,
                    set = function(colour)
                        tint = colour
                        print(string.format("menu-tour: tint #%06X", tint))
                    end,
                },
                { id = "actions", kind = "header", label = "Actions" },
                {
                    id = "reset",
                    kind = "action",
                    label = "Reset every value",
                    confirm = "Reset every value of this page?",
                    run = reset,
                },
                { id = "later", kind = "action", label = "Not ready yet", enabled = false },
                { id = "more", kind = "page", label = "Lists and drawing", target = "lists" },
            } :: { Row },
        },
        {
            id = "lists",
            title = "LISTS AND DRAWING",
            subtitle = "Two lists and a canvas",
            rows = {
                {
                    id = "stars",
                    kind = "list",
                    label = "Stars",
                    search = true,
                    tabs = {
                        { id = "bright", title = "Bright", items = { star("sirius", "Sirius", "-1.46"), star("vega", "Vega", "0.03") } },
                        { id = "red", title = "Red", items = { star("betelgeuse", "Betelgeuse", "0.50"), star("antares", "Antares", "0.96") } },
                    },
                    pick = chosen,
                },
                {
                    id = "grid",
                    kind = "list",
                    label = "Tiles",
                    tiles = true,
                    items = { star("one", "One", ""), star("two", "Two", ""), star("three", "Three", "") },
                    pick = chosen,
                },
                {
                    id = "canvas",
                    kind = "canvas",
                    label = "Canvas",
                    rows = 3,
                    draw = function(width, height, focused)
                        draw.rect(0, 0, width, height, tocolor(20, 24, 32, 200))
                        local x = (width - 40) * dot
                        draw.rect(x, height / 2 - 20, 40, 40, if focused then 0xFF000000 + tint else tocolor(128, 128, 128))
                    end,
                    run = function(key)
                        if key == "left" then
                            dot = math.max(0, dot - 0.1)
                        elseif key == "right" then
                            dot = math.min(1, dot + 0.1)
                        else
                            print(`menu-tour: canvas at {dot}`)
                        end
                    end,
                },
            } :: { Row },
        },
    },
})

addEventHandler("onClientMenuOpen", root, function(page)
    print(`menu-tour: page {page} opened`)
end)

addEventHandler("onClientMenuClose", root, function()
    print("menu-tour: menu closed")
end)
```

**What you see.** **Options → Mods** lists **Menu Tour**, its description on the right. A opens the page **MENU
TOUR** ("Every row kind, wired to the script"):

- **Last pick** reads `nothing yet`, and the star you pick later (`bright/sirius`);
- **Fast mode**, **Mode**, **Volume** (shown as `50 %`), **Count**, **Name** and **Tint** change with left and right;
  A on **Count** or **Name** opens the on-screen keyboard; A on **Tint** opens the colour editor;
- **Reset every value** asks "Reset every value of this page?" first;
- **Not ready yet** is greyed out and does nothing;
- **Lists and drawing** opens the second page, **LISTS AND DRAWING**: **Stars** (`4 items`) opens a list with the tabs
  **Bright** and **Red** (LB and RB), the star picture on each item and **Search**; A on a star picks it and goes back
  to the first page. **Tiles** (`3 items`) opens the grid; the **Canvas** below them draws the square.

Every change prints a line to the game's log:

```text
scripts: [menu-tour] menu-tour: page main opened
scripts: [menu-tour] menu-tour: fast true
scripts: [menu-tour] menu-tour: mode Busy
scripts: [menu-tour] menu-tour: volume 0.55
scripts: [menu-tour] menu-tour: picked bright/sirius
```

### Variations

- **A value that changes on its own** (a score, the song playing): give the row a `get`; the page reads it every few
  frames while it is shown. Call `ui.refresh()` after a change you make in a `set` or `run` to read every row at once.
- **Rows that come and go:** build the spec in a function and call `ui.menu(build())` again; the game takes the new
  menu at most every 0.25 s.
- **A list filled at run time:** give the list a `get` that returns the items; the list is read after it opens and
  after `ui.refresh()`.
- **A rider you can turn:** a canvas with a [model view](Model-Views) drawn in `draw`, turned in
  `onClientMenuRowInput` (the example on that page).
- **Settings only:** without code, use a [settings page](Settings-Pages).

## Next

- [Settings Pages](Settings-Pages): a page from `resource.toml` alone.
- [Actions](Actions): your package's own controls in a ride, bound by the player on a Controls page in your menu.
- [Music Player](Music-Player): a menu that plays songs.
- [Career and Rules](Career-and-Rules): a cheat menu.
- [Client API Libraries](Client-API-Libraries#ui): the `ui` library in the reference.
