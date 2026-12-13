# Front End and HUD Reads

A client script can read what the equipment screen shows (the step, the rider, the open kind, the lists, the focused
entry), what every rider wears, an item's record, the pad's sticks and triggers in the menus, and the game's HUD values
and the running trick in a ride. Everything is read, nothing is changed: to change the profile use
[Career and Rules](Career-and-Rules), to show something use [Model Views](Model-Views) and drawing.

The reads need API level 2 and no permission. A server's resource gets none of the equipment reads and only the HUD's
values (it runs on the player's machine, but the player's profile and menus are not its business).

## Ids

Every item and rider is named by its id, the same id `career.getProfile()` and `items.list()` give:

| What | Id |
|---|---|
| a rider | `ssx:character/zoe` |
| the game's boards, suits and gear | `ssx:board/…`, `ssx:gear/jacket/suit_default_zoe`, … |
| an item a package made ([Run-Time Items](Run-Time-Items)) | `<package>:item/<name>` |
| an item the store generated | `ssx:item/<number>` |
| a list's empty entry (the unequip choice) | `""` |

A generated item's number is the game's own: an item you own keeps its number in the save
(`ssx:item/12`), a store offer has a number from 1000000 up (`ssx:item/1000004`) until it is bought. `career.buy`
takes an offer's id, `career.sell`, `career.equip` and `career.removeItem` an owned item's, and `view.new` dresses a rider
in either.

## The equipment screen

| Function | Returns |
|---|---|
| `equipment.getState()` | `EquipmentState`, or `nil` while neither the equipment screen nor its inventory screen is shown |
| `equipment.getLoadouts()` | `{ Loadout }` |
| `equipment.getItem(id)` | `ItemRecord`, or `nil` for an item the menus do not have in view |

```lua
type EquipmentState = {
    step: "rider" | "gear" | "inventory" | "ready" | "advance" | "inventory_ready" | "movies" | "hint",
    rider: string?,            -- the equipped rider
    kind: number?,             -- 0 suit, 1 board, 2 gear, 3 boost, 4 geotag; nil in the riders' list
    slot: number,
    items: { string },         -- the list on screen: riders, or the kind's items
    store: { string },         -- the store's page
    inventory: { string },     -- the inventory's page
    focus: { list: "items" | "store" | "inventory", index: number, id: string }?,
    event: { id: string, drop: string, mode: string }?,   -- the event the screen is for
}
type Loadout = { rider: string, worn: { { kind: number, slot: number, id: string } } }
type ItemRecord = { id: string, title: string, kind: number, slot: number, level: number, rarity: number,
    cost: number, stats: { { stat: number, value: number } }, rider: string?, owned: boolean, equipped: boolean,
    offered: boolean }
```

`getLoadouts` gives the equipped rider's items as the screen has them and every other rider's as the profile keeps
them (no boosts: the game does not keep them per rider). An item is "in view" when it is owned, worn, offered by the
store or on one of the screen's lists.

## The pad in the menus

`ui.getPad()` has two more fields while a menu screen has the pad (not in a ride, not while typing):

```lua
local p = ui.getPad()
if p.sticks then
    print(p.sticks.right.x, p.triggers.left)   -- sticks -1 to 1 (y up), triggers 0 to 1
end
```

## The HUD

| Function | Returns |
|---|---|
| `hud.getValue(name)` | the value of the game's UI table by name, or `nil` while it is not set |
| `hud.getObject(name)` | `hud_message`, `hud_message_rival`, `tutorial_hud`, `dp_race_results_data`, `dp_race_results_campaign_data` |

The names are the game's own, for example `HUD_Score`, `HUD_PlayerSpeed`, `HUD_RaceTime`, `HUD_TrickGrabName`,
`HUD_ComboLevel`, `HUD_PlayerRank`, `RESULT_DeathBody`. A value is a boolean, a number, a string, a list or a table with
the field names the HUD's movies get. An unknown name is refused.

Never read: what the player typed (the on-screen keyboard, the profile's name, the login), other players' names
(ghosts, the leader, rivals, leaderboard rows' names), server names and network errors. Those names are refused, and
name fields are left out of the tables.

| Event | Arguments | When |
|---|---|---|
| `onClientTrickUpdate` | `name, tier, points, combo` | the trick the HUD shows changed (at most once a frame) |
| `onClientComboEnd` | `success, trickPoints, bonusPoints, totalPoints, combo` | a combo ended, landed or not |

Both have the local rider as `source`.

## Limits

- Each call is a copy of the last frame (the game reads after your frame), so a value is one frame old.
- At most 64 equipment reads (the pad's sticks count as one) and 64 HUD reads a frame per package; the 65th raises an
  error with the reason.
- Lists hold at most 8192 ids, a HUD string 4096 bytes, a HUD list 1024 entries.
- Every call builds a new table, and that is what a read costs: `getLoadouts` (every rider's worn items) is the
  heaviest, about as much as four `getState` calls or eight `getItem` calls; one number from `hud.getValue` is cheap.
  Read once a frame and keep the result in a local instead of calling again in a loop.

## Example: a rider that wears what is focused

```lua
local v, shown
addEventHandler("onClientRender", root, function()
    local s = equipment.getState()
    if not s or not s.rider then return end
    local opts = { rider = s.rider }
    local f = s.focus
    if f and f.id ~= "" and s.kind ~= nil then
        local r = equipment.getItem(f.id)
        if r and r.kind == 0 then opts.suit = f.id
        elseif r and r.kind == 1 then opts.board = f.id
        elseif r and r.kind == 2 then opts.gear = { f.id } end
    end
    local key = json.encode(opts)
    if key ~= shown then
        shown = key
        if v then v:set(opts) else v = view.new(opts) end
    end
    draw.image(900, 110, 340, 460, v:image())
end)
```

## Example: the tricks of a ride

```lua
addEventHandler("onClientTrickUpdate", root, function(name, tier, points, combo)
    if name ~= "" then print("trick", name, points, "x" .. combo) end
end)
addEventHandler("onClientComboEnd", root, function(ok, trick, bonus, total)
    print(ok and "landed" or "lost", total, "score now", hud.getValue("HUD_Score"))
end)
```
