# Item Looks

A client script can change how the player's worn items look while it runs: a colour over a jacket, a shinier
finish on the board, a glow, different colours on different parts of a piece (with a part mask), even a shader of
your own for the part. It can also read the pixels of the game's textures, change them and show the result.

| Library | API level | Permission | Where |
|---|---|---|---|
| `look.set`, `look.clear`, `look.get` | 2 | none | single player, menus and rides |
| `image.fromTexture` | 2 | `textures = true` | anywhere |

A look is for the player's own eyes: it is never sent to other players, and a network session refuses `look.set` and
takes every look down when it starts. A look lasts while your package runs; to keep a look with an item, give it to a
[run-time item](Run-Time-Items) (`items.create{ …, look = … }`).

## Slots

A look is set on a **slot** of the player's rider. Every part worn on the slot draws it: the rider in a ride and the
riders of the menus' [3-D views](Model-Views).

`head`, `hair`, `eyes`, `headgear`, `jackets`, `pants`, `gloves`, `boots`, `goggles`, `headlamp`, `protection`,
`thermal`, `oxygentank`, `iceaxe`, `wingsuit`, `snowboard`

| Function | Returns | What |
|---|---|---|
| `look.set(slot, look)` | `true`, or `false` and the reason | sets the look on the slot, replacing the slot's look (whichever package set it) |
| `look.clear(slot)` | `true`, or `false` and the reason | takes your package's look off the slot |
| `look.get(slot)` | the look, or `nil` | your package's look on the slot, as `look.set` takes it |

A package sets or clears at most 8 looks a second. A refusal is never an error: check the second value.

## The look table

Every field is optional; any other key is refused.

| Field | Type | What |
|---|---|---|
| `colour` | `0xRRGGBB` | the whole material's colour: the texture's brightness in your colour |
| `finish` | `{ specular, eccentricity, rim }` | the whole material's shine; all three numbers are required |
| `glow` | `{ colour?, intensity, always? }` | the whole material's glow |
| `parts` | up to 8 `{ colour?, finish?, glow? }` | the same per part (part 1 to 8, see the masks) |
| `masks` | up to 8 `{ texture, image }` | which texels belong to which part |
| `hook` | a `.wgsl` path | a shader hook of your package for the part ([Skies, Lighting and Shaders](Skies-Lighting-and-Shaders)) |

| Number | Range | What |
|---|---|---|
| `finish.specular` | 0 to 8 | how strong the highlight is (the game's own materials use up to 4) |
| `finish.eccentricity` | 0 to 127 | how sharp the highlight is (the game's own use 1 to 80) |
| `finish.rim` | 0 to 8 | the rim light around the edge (1 is the usual) |
| `glow.intensity` | 0 to 100 | how bright the glow is (the game's glowing suits use 40 or 50) |
| a colour | `0x000000` to `0xFFFFFF` | whole numbers only |

A glow without `colour` glows in the texture's own colours. `always = true` shows the glow at all times; without it
the glow shows only while the game makes the worn gear glow, as its own glowing suits do.

A wrong value is refused with its path, for example `parts[2].finish.rim: 9 (a number in 0..8)`,
`look.parts: 9 (at most 8)` or `glow has no field "color" (its fields: colour, intensity, always)` (note the
British spelling `colour`). A look table is at most 16 KiB.

## Part masks

A mask picks out the parts of a material. `texture` names the material by its diffuse texture (the
`ssx:texture/…` id of the texture the part is painted with); `image` is a picture of the same layout whose **red
channel** names the part of each texel: 0 none, 32 part 1, 64 part 2, … 224 part 7, 255 part 8 (the nearest of
these counts). The image is
your package's texture, one of its generated images ([Player Files and Images](Player-Files-and-Images)), or a user
picture (with `files = ["image"]`). Masks are at most 2 048 a side and 64 MiB a package.

```lua
-- The left half of the jacket is part 1, the right half part 2.
local mask = image.new(256, 256)
local px = buffer.create(256 * 256 * 4)
for y = 0, 255 do
    for x = 0, 255 do
        buffer.writeu8(px, (y * 256 + x) * 4, if x < 128 then 32 else 64)
        buffer.writeu8(px, (y * 256 + x) * 4 + 3, 255)
    end
end
mask:setPixels(px)
look.set("jackets", {
    masks = { { texture = "ssx:texture/character/textures/zoe_jacket_00_diffuse", image = mask:publish("halves") } },
    parts = { { colour = 0xD02030 }, { colour = 0x2040D0 } },
})
```

## Reading a texture (`image.fromTexture`)

```lua
image.fromTexture(id, function(pixels: buffer?, width, height) ... end) -> (boolean, string?)
```

With `[permissions] textures = true`, the function hands you the pixels of a texture the game has (its own, or a
package's): `done(pixels, width, height)` in a later frame, `pixels` a buffer of RGBA, 8 bits each, straight alpha,
rows from the top, at most 2 048 a side (the largest level that fits). On a failure `done(nil, reason)`. The call
returns `true` when the read started, else `false` and the reason (`… not a texture id`, `… no source provides it`,
the rates).

At most 2 reads under way and 4 started a second per package, and 32 MiB of pixels a second. The pixels count against
your script's memory (64 MiB); pixels that do not fit come as `nil` and the reason.

The player is told the package "can read the pixels of the game's and other mods' textures". A server's resource
never gets it.

## Example: a glowing suit

The player's jacket and board take a colour the player picks on the package's settings page; F6 turns a glow on and
off in a ride.

```text
glow-suit/
  resource.toml
  client/main.luau
```

<!-- file: glow-suit/resource.toml -->
```toml
[resource]
name = "glow-suit"
version = "1.0.0"
title = "Glow Suit"
authors = ["Your Name"]
description = "Your jacket and board in a colour of your choice, glowing on F6."
api = 2
type = "mod"

[scripts]
client = ["client/main.luau"]

[settings]
colour = "Teal"

[settings.ui]
colour = { label = "Colour", kind = "choice", choices = ["Red", "Teal", "Gold", "Violet"] }
```

<!-- file: glow-suit/client/main.luau -->
```lua
--!strict
-- Glow Suit: the player's jacket and board in a colour of the settings page, glowing on F6 during a ride.

local COLOURS: { [string]: number } = { Red = 0xE0283C, Teal = 0x18C8B4, Gold = 0xF0B428, Violet = 0x8C3CDC }
local glowing = false

local function apply()
    local colour = COLOURS[get("colour") :: string] or 0xFFFFFF
    local style = {
        colour = colour,
        finish = { specular = 2, eccentricity = 40, rim = 1 },
        glow = if glowing then { colour = colour, intensity = 6 } else nil,
    }
    for _, slot in { "jackets", "snowboard" } do
        local ok, why = look.set(slot :: "jackets" | "snowboard", style)
        if not ok then
            print(`glow-suit: {slot}: {why or "?"}`)
        end
    end
    print(string.format("glow-suit: #%06X, glow %s", colour, tostring(glowing)))
end

addEventHandler("onClientSettingChange", root, function(name, value)
    apply()
end)

bindKey("f6", "down", function()
    glowing = not glowing
    apply()
end)

apply()
```

**What you see.** In a ride (and in the menus' 3-D views) the jacket and the board are teal and shinier.
**Options → Mods → Glow Suit** is the settings page with **Colour** `< Teal >`; right makes it `< Gold >`, the script
sets both looks again at once, and the next ride shows a gold jacket on a gold board. In a ride F6 makes them glow; F6
again stops it.

```text
scripts: [glow-suit] glow-suit: #18C8B4, glow false
scripts: [glow-suit] glow-suit: #F0B428, glow false
```

## Example: a tinted board texture

The package reads the default board's design, turns it blue a few rows at a time, and puts the result on the board
with a [run-time override](Player-Files-and-Images#run-time-overrides-content).

```text
texture-tint/
  resource.toml
  client/main.luau
```

<!-- file: texture-tint/resource.toml -->
```toml
[resource]
name = "texture-tint"
version = "1.0.0"
title = "Texture Tint"
authors = ["Your Name"]
description = "The default board's design in a cold blue."
api = 2
type = "mod"

[scripts]
client = ["client/main.luau"]

[permissions]
textures = true
```

<!-- file: texture-tint/client/main.luau -->
```lua
--!strict
-- Texture Tint: reads the pixels of the default board's design, tints them blue and shows the result on the board
-- while the package runs. Needs [permissions] textures = true.

local BOARD = "ssx:texture/character/textures/custom_0064_board_b0_diffuse"

local function finish(pixels: buffer, width: number, height: number)
    local picture = image.new(width, height)
    picture:setPixels(pixels)
    local id = picture:publish("board_blue")
    content.override(BOARD, id)
    print(`texture-tint: {width}x{height} tinted, {BOARD} shows {id}`)
end

local started, why = image.fromTexture(BOARD, function(pixels: buffer?, width: any, height: any)
    if not pixels then
        print(`texture-tint: no pixels: {width}`) -- on a failure the second value is the reason
        return
    end
    local w, h = width :: number, height :: number
    -- About 16 000 pixels a tick: the whole texture in one call would run past a tick's budget.
    local rows = math.max(1, 16384 // w)
    local row = 0
    local timer: Timer
    timer = setTimer(function()
        for y = row, math.min(row + rows, h) - 1 do
            for x = 0, w - 1 do
                -- Keep each pixel's brightness, in a cold blue.
                local at = (y * w + x) * 4
                local luma = 0.2126 * buffer.readu8(pixels, at) + 0.7152 * buffer.readu8(pixels, at + 1)
                    + 0.0722 * buffer.readu8(pixels, at + 2)
                buffer.writeu8(pixels, at, math.floor(luma * 0.35))
                buffer.writeu8(pixels, at + 1, math.floor(luma * 0.75))
                buffer.writeu8(pixels, at + 2, math.floor(math.min(255, luma * 1.2)))
            end
        end
        row += rows
        if row >= h then
            killTimer(timer)
            finish(pixels, w, h)
        end
    end, 50, 0)
end)
if not started then
    print(`texture-tint: refused: {why}`)
end
```

**What you see.** Within a second of the start the board design is blue wherever the game draws it, in the menus'
views and in rides (in the helicopter, under Zoe's feet). The game's log:

```text
scripts: [texture-tint] texture-tint: 256x512 tinted, ssx:texture/character/textures/custom_0064_board_b0_diffuse shows texture-tint:generated/board_blue
scripts: texture-tint: 1 run-time overrides
```

### Variations

- **Glow always:** `glow = { colour = colour, intensity = 6, always = true }`.
- **Two-coloured jacket:** a part mask as above, with the jacket's own texture read by `image.fromTexture` to draw the
  mask along its seams.
- **A look that stays:** make a [run-time item](Run-Time-Items) with `look = …` and the player keeps it, with no
  script running.
- **Your own shader:** `hook = "shaders/pulse.wgsl"`, declared under `[shaders] files`
  ([Skies, Lighting and Shaders](Skies-Lighting-and-Shaders)).

## Next

- [Run-Time Items](Run-Time-Items)
- [Model Views](Model-Views)
- [Mod Permissions](Mod-Permissions)
