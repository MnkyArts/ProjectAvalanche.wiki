# Settings Pages

A package can give the player a settings page in the game without writing any menu code: you describe the controls in
`resource.toml`, the game builds the page, keeps the player's values and hands them to your scripts. The page sits in
the game's **Mods** list (**Options → Mods** in the Project Avalanche menu, and **Mods** in the pause menu), drawn with
the game's own option rows, so it works with the pad, the keyboard and the mouse.

Settings pages need API level 2 (`api = 2`). For menus with your own logic, see [Native Menus](Native-Menus).

## How it works

- `[settings]` holds your settings and their default values (any TOML values).
- `[settings.ui]` puts some of them on the page: one control per setting, in the order of the file.
- The player's values are kept by the game in your package's own storage (`settings.bin`) and survive restarts and
  updates of the package. Your scripts never write them; only the page does.
- `get(name)` returns the player's value, or the default from `[settings]` when the player has not changed it.
- When the player changes a value, `onClientSettingChange(name, value)` is raised in your client scripts.
- A package with `[settings.ui]` and no script still gets its page. A package with a menu of its own
  ([Native Menus](Native-Menus)) gets the settings page as its last page, behind a **Settings** row at the end of its
  first page.

## The controls

Each control is a line `name = { label = …, kind = …, … }` in `[settings.ui]`. `name` must also be a key of
`[settings]`: its value there is the control's default and must fit the control.

| Kind | Value in `[settings]` | Keys | Rules |
|---|---|---|---|
| `toggle` | `true` or `false` | `label` | no other key |
| `choice` | one of the choices (a string) | `label`, `choices` | 2 to 32 different choices, each 1 to 64 bytes on one line |
| `slider` | a number | `label`, `min`, `max`, `step` | `min` below `max`, both finite and within ±2^53; `step` above 0 and at most 10 000 steps from `min` to `max`; the value on a step from `min` |
| `number` | a number | `label`, `min`, `max`, `step` (optional) | as `slider`; without `step` any number in the range; the player types it on the on-screen keyboard |
| `text` | a string | `label`, `max` (optional) | `max` is the most characters, 1 to 256 (64 when left out); one line, no control characters |

- `label` is required: 1 to 64 bytes on one line.
- A setting is named with 1 to 128 of `A-Z a-z 0-9 _ . -`.
- At most 64 controls.
- When the default in `[settings]` is a whole number (`size = 28`), the value stays a whole number: the player can
  only pick whole numbers. Write `size = 28.0` for a number with decimals.
- A key a kind does not take (`min` on a toggle, `choices` on a slider) is an error.

Every rule is checked when the package is read (`mod check`, the launcher's install, the game's start). A control that
breaks one is reported with its line and column, and the package is refused, for example:

```text
resource.toml:17:1: error: [settings.ui] "size": its value in [settings]: a number on a step of 4 from 16 expected
```

## Example: a speedometer with settings

The package draws your speed in a corner of the screen while you ride. The player picks the units, the text size, the
corner and whether the top speed of the ride is shown.

```text
speedo/
  resource.toml
  client/main.luau
```

<!-- file: speedo/resource.toml -->
```toml
[resource]
name = "speedo"
version = "1.0.0"
title = "Speedometer"
authors = ["Your Name"]
description = "Your speed on the screen while you ride, in the units you choose."
api = 2
type = "mod"

[scripts]
client = ["client/main.luau"]

[settings]
units = "km/h"
size = 28
corner = "bottom right"
show_top = true

[settings.ui]
units = { label = "Units", kind = "choice", choices = ["km/h", "mph", "m/s"] }
size = { label = "Text size", kind = "slider", min = 16, max = 64, step = 4 }
corner = { label = "Corner", kind = "choice", choices = ["bottom right", "bottom left", "top right", "top left"] }
show_top = { label = "Show the top speed", kind = "toggle" }
```

<!-- file: speedo/client/main.luau -->
```lua
--!strict
-- Speedometer: the local rider's speed in a corner of the screen, in the units the player picked.

local FACTORS: { [string]: number } = { ["km/h"] = 3.6, ["mph"] = 2.2369363, ["m/s"] = 1 }

local units = get("units") :: string
local size = get("size") :: number
local corner = get("corner") :: string
local showTop = get("show_top") :: boolean
local top = 0

print(`speedo: {units}, size {size}, {corner}, top speed shown: {showTop}`)

addEventHandler("onClientSettingChange", root, function(name, value)
    if name == "units" then
        units = value :: string
    elseif name == "size" then
        size = value :: number
    elseif name == "corner" then
        corner = value :: string
    elseif name == "show_top" then
        showTop = value :: boolean
    end
    print(`speedo: {name} is now {tostring(value)}`)
end)

-- A new ride starts with a new top speed.
addEventHandler("onClientStateChange", root, function(state, old)
    if state == "loading" then
        top = 0
    end
end)

addEventHandler("onClientRender", root, function()
    local rider = getLocalRider()
    if not rider then
        return
    end
    local state = getRiderState(rider)
    if not state or not state.speed then
        return
    end
    top = math.max(top, state.speed)
    local factor = FACTORS[units] or 3.6
    local text = string.format("%d %s", math.floor(state.speed * factor + 0.5), units)
    if showTop then
        text ..= string.format("   top %d", math.floor(top * factor + 0.5))
    end
    local right = string.find(corner, "right", 1, true) ~= nil
    local bottom = string.find(corner, "bottom", 1, true) ~= nil
    local align: "left" | "right" = if right then "right" else "left"
    local x = if right then 1250 else 30
    local y = if bottom then 690 - size else 30
    draw.text(text, x, y, tocolor(255, 255, 255), { size = size, align = align, shadow = true })
end)
```

**What you see.** Start a ride: the speed shows in the bottom right corner, for example `97 km/h   top 186`. Open
**Options → Mods** (or **Mods** in the pause menu): the list holds **Speedometer**, and A opens its page with the four
controls in the order of the file: **Units** `< km/h >`, **Text size** `28`, **Corner** `bottom right`, **Show the top
speed** `On`. Right on **Units** makes it `< mph >`; the script hears it at once and the next ride reads `0 mph   top 0`
at the start. The game's log:

```text
scripts: [speedo] speedo: km/h, size 28, bottom right, top speed shown: true
scripts: [speedo] speedo: units is now mph
```

The value is in `ScriptData/local/speedo/settings.bin` as soon as you change it: quit and start again, and the page
and the speedometer still use `mph`.

### Variations

- **Read a setting once.** If a value only matters at the start, read it with `get` at the top of the script and leave
  out `onClientSettingChange`.
- **A setting the player does not see.** Keys of `[settings]` without a control are plain settings: `get` returns them,
  the player cannot change them.
- **A name to show.** A `text` control with `max = 20` gives the player a field on the on-screen keyboard:
  `tag = { label = "Your tag", kind = "text", max = 20 }` with `tag = "Rider"` in `[settings]`.
- **A typed number.** `kind = "number"` without `step` takes any number in its range, typed on the keyboard:
  `delay = { label = "Delay (s)", kind = "number", min = 0, max = 10 }` with `delay = 1.5`.

## Where the values are kept

| Where | File |
|---|---|
| a mod in single player | `ScriptData/local/<package>/settings.bin` in your Project Avalanche folder |

The file holds at most 64 values and 96 KiB. Delete it to give the player the defaults again. A change the page refuses
(a value that no longer fits the control after an update of the package) is logged and the control shows the value
kept.

## At API level 1

At `api = 1`, `ui` in `[settings]` is an ordinary setting named `ui`, and the game builds no page. Declare `api = 2` to
get the page.

## Next

- [Native Menus](Native-Menus): pages, lists, pictures and actions with your own code.
- [Resource Packages](Resource-Packages): every key of `resource.toml`.
