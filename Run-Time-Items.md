# Run-Time Items

A client script can make boards, suits and gear of its own while it runs: an item based on one of the game's, with
your name, title, rarity, stats and textures (your package's pictures, the player's or generated ones). The game keeps
the item in the player's profile, sells it in the store, lets the player equip it and draws it in the menus' 3-D views
and in rides, exactly as the items the game generates itself.

The `items` library needs API level 2 and `[permissions] career = true`, like the profile writes of
[Career and Rules](Career-and-Rules): single player only, in the menus only.

## An item

An item's id is `<package>:item/<name>`; only your package can make, change or remove items of its namespace.

`items.create(item)` takes an `ItemSpec`:

| Field | Type | Required | What |
|---|---|---|---|
| `name` | string | yes | the id's name: `[a-z0-9][a-z0-9_-]`, up to 64 characters |
| `base` | a `board` or `gear` id | yes | the game's item it is made from: its kind, its slot and its look (`listContent("board")`, `listContent("gear")`) |
| `title` | string | yes | the name the game shows, up to 64 characters (256 bytes), one line |
| `rarity` | 0 to 4 | yes | its rarity |
| `level` | 1 to 15 | no | its level |
| `stats` | up to 6 `{ stat, value }` | no | stat types 0 to 36, values 1 to 255; left out, the store's generator rolls them |
| `rider` | a `character` id | no | the rider it is locked to (a suit is always its base's rider's) |
| `textures` | up to 8 `{ material, param, image }` | no | pictures in place of the base's: `material` a material of the base's look, `param` one of `"diffuseTexture"`, `"normalTexture"`, `"specularTexture"`, `"ambOcclusionTexture"`, `image` a texture of your package, a user picture or a generated image |
| `look` | a look table | no | colours, masks, a finish and a glow ([Item Looks](Item-Looks)) |

The game rolls the item through the store's own generator at your rarity and level, so it is an item the game could
have made itself (its price, its stats where you give none).

**Material names.** A wrong material is refused with the names the base's look has, for example
`textures[1]: wheel is not a material of ssx:board/board_elise_default's look (common_board_mat)`. A board has one
material (`common_board_mat`); a suit has one for the jacket and one for the pants.

**Pictures** are read once, when the item is made or changed, and copied into the profile: changing or deleting your
picture later does not change the item.

**Locks.** An item made from a rider's own board or suit is locked to that rider: the store offers it while that rider
is equipped, and only that rider can wear it.

## The library

| Function | Arguments | Does |
|---|---|---|
| `items.create(item)` | an `ItemSpec` | makes the item in the profile; it is not owned yet: offer it and buy it |
| `items.update(change)` | `{ id, title?, textures?, look? }` | changes your item; `look = {}` takes the look off |
| `items.remove(id)` | your item | removes it (not while it is equipped) |
| `items.offer(id)` | your item, not owned and not on offer | puts it in the store's stock |
| `items.restock(requests)` | up to 4 requests per kind: `{ kind, rarity?, level?, slot?, rider?, base?, stats? }` | restocks the store as the game does, with items generated for your requests first; the outcome's value is how many requests made an item |
| `items.list()` | | your items as `ItemInfo`s |
| `career.buy(id)`, `career.equip(id, slot?)`, `career.removeItem(id)` | your item | as for the game's items |

`kind` in a restock request is the store's kind of item: 0 suits, 1 boards, 2 gear, 3 boosts, 4 geotags. An item of
your own is one of the first three, and `items.list()` reports it as its `kind` (the Neon Deck below is `1`). A request
no template fits makes nothing.

**A design in the store.** A restock request with a `base` (a board, suit or gear id of the game) asks the store for
that design: the store makes it as it makes its own items, with the base's look, the `rarity` you ask (0 when left
out), your `level` or the rider's, and your `stats` (up to six `{ stat, value }`, as `items.create` takes them) or
rolled ones. It is an ordinary store item, not one of your 256 items: bought, it is the player's like any item the
store sells, and it stays when your package is gone. The whole call is refused with the reason, before the store
changes, when a request names a base that is not the game's, a `kind` or `slot` other than the base's, another rider
than the one a suit's look is for, `stats` without a `base`, or stats the store cannot give that design at that level
and rarity. Ask for a design of the equipped rider's look (or one for every rider): the store treats a design of
another rider's look as it treats its own such items. A store preview that is open while you restock shows the new
items at once, as it does after the player buys something.

```lua
type ItemInfo = { id: string, title: string, base: string, kind: number, slot: number, level: number, rarity: number,
    cost: number, stats: { { stat: number, value: number } }, rider: string?, owned: boolean, equipped: boolean,
    offered: boolean }
```

Each write returns the request's id, or `nil` and the reason, and its outcome comes as `onClientCareerResult` as for
[the profile writes](Career-and-Rules#changing-the-profile-career--true). A wrong argument (rarity 9, a control
character in a title, a stat that is not a number) is refused with the field's name.

**Kept.** Items live in the profile (`<save>.mods.toml` beside the save, the pictures copied beside it). They stay when
your package is switched off or removed: the player keeps what they bought and keeps riding in it. An offer lasts until
the game is closed (the game does not save its stock); offer it again after a restart.

**Limits.** 256 items a package in one profile, 8 textures an item, 4 items made or changed a second a package, 4
restock requests a kind.

## Example: a board of your own

The package draws a striped picture, makes a deck from Zoe's board with it, puts it in the store, buys it and equips
it, step by step from a menu.

```text
board-maker/
  resource.toml
  client/main.luau
```

<!-- file: board-maker/resource.toml -->
```toml
[resource]
name = "board-maker"
version = "1.0.0"
title = "Board Maker"
authors = ["Your Name"]
description = "A neon deck of your own, made at run time."
api = 2
type = "mod"

[scripts]
client = ["client/main.luau"]

[permissions]
career = true
```

<!-- file: board-maker/client/main.luau -->
```lua
--!strict
-- Board Maker: a board of the package's own, made from Zoe's board with a generated picture, offered in the store,
-- bought and equipped. Needs [permissions] career = true (single player, in the menus).

-- The menu's rows are tables of different kinds: one list type for the strict checker.
type Row = { [string]: any }

local DECK = "board-maker:item/neon_deck"
local BASE = "ssx:board/board_zoe_default" -- a rider's own board: the deck is locked to that rider
local status = "not made yet"
local asked: { [number]: string } = {}

-- The deck's picture: diagonal neon stripes, 256 × 256.
local function stripes(): string
    local size = 256
    local pixels = buffer.create(size * size * 4)
    for y = 0, size - 1 do
        for x = 0, size - 1 do
            local on = ((x + y) // 32) % 2 == 0
            local at = (y * size + x) * 4
            buffer.writeu8(pixels, at, if on then 20 else 230)
            buffer.writeu8(pixels, at + 1, if on then 255 else 30)
            buffer.writeu8(pixels, at + 2, if on then 180 else 200)
            buffer.writeu8(pixels, at + 3, 255)
        end
    end
    local picture = image.new(size, size)
    picture:setPixels(pixels)
    return picture:publish("neon_deck")
end

local art = stripes()

-- A label's value is at most 64 characters: the row shows the step, the log the reason.
local function ask(what: string, id: number?, why: string?)
    if id then
        asked[id] = what
    else
        status = `{what}: refused`
        print(`board-maker: {status} ({why or "?"})`)
    end
end

addEventHandler("onClientCareerResult", root, function(id, ok, value, reason)
    local what = asked[id]
    if not what then
        return
    end
    asked[id] = nil
    status = if ok then `{what}: done` else `{what}: refused`
    print(`board-maker: {status}{if ok then "" else ` ({reason or "?"})`}`)
    ui.refresh()
end)

local function mine()
    local found = nil
    for _, item in items.list() do
        if item.id == DECK then
            found = item
            break
        end
    end
    return found
end

ui.menu({
    title = "Board Maker",
    pages = {
        {
            id = "main",
            title = "BOARD MAKER",
            subtitle = "A neon deck of your own",
            rows = {
                {
                    id = "status",
                    kind = "label",
                    label = "Last step",
                    get = function()
                        return status
                    end,
                },
                {
                    id = "deck",
                    kind = "label",
                    label = "The deck",
                    picture = art,
                    get = function()
                        local item = mine()
                        if not item then
                            return "not made"
                        end
                        local where = if item.equipped then "worn" elseif item.owned then "owned" elseif item.offered then "in the store" else "made"
                        return `{item.title}, kind {item.kind}, rarity {item.rarity}, {item.cost} credits, {where}`
                    end,
                },
                {
                    id = "make",
                    kind = "action",
                    label = "Make the deck",
                    run = function()
                        ask("make", items.create({
                            name = "neon_deck",
                            base = BASE,
                            title = "Neon Deck",
                            rarity = 3,
                            textures = { { material = "common_board_mat", param = "diffuseTexture", image = art } },
                        }))
                    end,
                },
                {
                    id = "zoe",
                    kind = "action",
                    label = "Ride as Zoe",
                    description = "The deck is Zoe's: the store offers it to her alone.",
                    run = function()
                        ask("ride as Zoe", career.equip("ssx:character/zoe"))
                    end,
                },
                {
                    id = "offer",
                    kind = "action",
                    label = "Put it in the store",
                    run = function()
                        ask("offer", items.offer(DECK))
                    end,
                },
                {
                    id = "buy",
                    kind = "action",
                    label = "Buy it",
                    run = function()
                        ask("buy", career.buy(DECK))
                    end,
                },
                {
                    id = "equip",
                    kind = "action",
                    label = "Equip it",
                    run = function()
                        ask("equip", career.equip(DECK))
                    end,
                },
                {
                    id = "remove",
                    kind = "action",
                    label = "Remove it",
                    confirm = "Remove the Neon Deck from your profile?",
                    run = function()
                        ask("remove", items.remove(DECK))
                    end,
                },
            } :: { Row },
        },
    },
})

print(`board-maker: picture {art}`)
```

**What you see.** **Options → Mods → Board Maker** shows the striped picture beside **The deck** (`not made`).
**Make the deck**: **Last step** reads `make: done` and the deck's row `Neon Deck, kind 1, rarity 3, 8700 credits,
made`. **Ride as Zoe** makes Zoe the rider when the profile owns her; a profile that does not is refused
(`ride as Zoe: refused`, the reason in the log). **Put it in the store**, **Buy it** (your credits go down by 8,700)
and **Equip it**: the row ends in `worn`. In the next ride as Zoe the board under her feet has your stripes.

```text
scripts: [board-maker] board-maker: picture board-maker:generated/neon_deck
scripts: [board-maker] board-maker: make: done
scripts: [board-maker] board-maker: offer: done
scripts: [board-maker] board-maker: buy: done
scripts: [board-maker] board-maker: equip: done
```

### Variations

- **The player's photo on a board:** declare `files = ["image"]` too, let the player pick a picture and use its id as
  the texture's `image`.
- **A shop of your own:** list your items with [model views](Model-Views) of them (`view.new({ item = id })`) and buy
  with `career.buy`.
- **A glowing board:** give the item a `look` with a glow ([Item Looks](Item-Looks)).
- **A store full of rare boards:** `items.restock({ { kind = 1, rarity = 4 }, { kind = 1, rarity = 4 } })`.
- **Zoe's board, the best of it:** `items.restock({ { kind = 1, base = "ssx:board/board_zoe_default", rarity = 4,
  stats = { { stat = 0, value = 90 } } } })`.

## Next

- [Item Looks](Item-Looks): colours, masks and glow.
- [Data Patches](Data-Patches): the store's tables and templates as records.
