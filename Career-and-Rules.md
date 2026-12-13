# Career and Rules

A client script can read the player's profile at any time. With a declared permission it can also change it (credits,
riders' XP and levels, items) and switch the game's rules (buying for free, gear that never wears out, unlimited
rewinds, a longer rewind). Everything goes through the game's own code paths, the same ones the store, the results and
the level-up use, so the save stays one the game itself could have written.

Writes and switches need API level 2 and a declaration in `resource.toml`; they work **in single player only**:

```toml
[permissions]
career = true   # career.setCredits … career.sell, career.buyLevel, and the items library
rules = true    # rules.set, rules.get
```

Without the declaration the functions do not exist in your script (`career.setCredits` is `nil`), so a package can never
reach them by accident. The player is not asked; they are told what the package can do ("It also can change your
profile (credits, riders' XP and levels, items)." and "It also can change the game's rules in single player (its runs
are marked as modded).") on the launcher's Mods page and once on the game's first menu
([Mod Permissions](Mod-Permissions)). A server's resource never gets either declaration.

## Reading the profile (no permission)

`career.getProfile()` returns a copy of the player's profile, or `nil` outside the menus and for a moment after the
game starts (while it builds its index of the disc's riders and items):

```lua
type Profile = { credits: number, riders: { RiderProfile }, items: { string } }
type RiderProfile = { id: string, name: string, xp: number, level: number }
```

`riders` are the riders the player has, by content id (`ssx:character/elise`, a package's riders by theirs), with their
XP and level (1 and up); `items` are the ids of the items the player owns. At most 256 riders and 8 192 items.

## Changing the profile (`career = true`)

| Function | Arguments | Does |
|---|---|---|
| `career.setCredits(credits)` | 0 to 2 147 483 647 | sets the balance |
| `career.addCredits(amount)` | −2 147 483 648 to 2 147 483 647 | moves the balance |
| `career.setRiderXp(rider, xp)` | a `ssx:character/…` id or `nil` (the equipped rider); 0 to 2 147 483 647 | sets the rider's XP; below the rider's XP the rider is lowered (see below) |
| `career.setRiderLevel(rider, level)` | a rider id or `nil`; 1 to 15 | gives the rider that level's XP, lower or higher; 11 to 15 only with the title update's data |
| `career.buyLevel(rider)` | a rider id or `nil` | buys the rider's next level, as the game sells levels 11 to 15 |
| `career.grantItem(id)` | a rider, gear or board id | gives it to the player |
| `career.removeItem(id)` | a rider, gear or board id | takes it away without a refund (not while it is worn) |
| `career.equip(id, slot)` | an owned item or a rider; a slot 0 to 15 (0 when left out) | equips it as the equipment screen does |
| `career.buy(id)` | an item or rider the store offers now | buys it at the store's price |
| `career.sell(id)` | an owned item | sells it as the store does |

**Lowering a rider.** A lower XP or level starts the rider again from nothing and brings them up to it the way the
game levels a rider: the store offers that level's items from its next restock, the rider list and the equipment
screen show the new level, and riding raises it again as usual. What the player owns stays owned (items bought at a
higher level too), and so do the badges for the levels reached. Levels 11 to 15 the player bought are kept up to the
new level and the one after it; a bought level above that is given up and not paid back.

`buy`, `equip` and `removeItem` also take an item a package made ([Run-Time Items](Run-Time-Items)).

**Each call is a request.** It returns at once either the request's id (a whole number from 1) or `nil` and the reason:

| Reason | When |
|---|---|
| `the profile is not changed in a network session` | you are on a server |
| `the profile is changed only in the menus (the game is in ride)` | the game is not in a menu (`game.getState().state` is not `main_menu` or `menu`) |
| `at most 20 profile writes a second per package` | more than 20 writes in one second |
| `… is not a rider, gear or board id` | the id is of another kind |

A wrong argument (a negative credit balance, level 16, a text where a number belongs) raises an error, as every API
call does.

The game carries the requests out after the frame, in the order you made them, and tells you the outcome a frame or two
later with **`onClientCareerResult(id, ok, value, reason)`**, raised to your package alone:

| | |
|---|---|
| `id` | the request's id |
| `ok` | whether the game did it |
| `value` | the balance after a credits write; the rider's XP after an XP or level write; the price of a purchase or sale; `nil` for the others |
| `reason` | why the game refused it, for example that the store does not offer the item now, the balance is too low, the item is owned already or worn, or a table is full |

The writes reach the save at the game's next save point (leaving the equipment screen for a ride, the results, the
settings). Before your package's first write in a run of the game, the game keeps a copy of the save as it was beside
it, `<save>.keep`, and records which packages wrote in `<save>.packages.toml`. To undo everything a package did, put
the `.keep` copy back in place of the save while the game is closed.

## Switching rules (`rules = true`)

`rules.set(name, value)` returns `true`, or `false` and the reason (a network session, a value of the wrong kind or
range such as `store.rarityFloor takes an integer from 0 to 4`, or `at most 20 rule changes a second per package`). `rules.get(name)` returns the switch's value. An unknown name raises an
error.

| Name | Value | The game's | Does | Changes the ride |
|---|---|---|---|---|
| `credits.neverSpent` | boolean | `false` | buying costs nothing: anything can be bought, the balance stays as it is | no |
| `mods.kept` | boolean | `false` | the game's own Mods (the equipment you take on a run) are not used up by a run | no |
| `store.rarityFloor` | whole number 0 to 4 | 0 | the lowest rarity the store's new stock has | no |
| `gear.neverWears` | boolean | `false` | gear is never worn out or used up | yes |
| `rewinds.unlimited` | boolean | `false` | rewinds are never used up | yes |
| `rewinds.history` | whole seconds, 15 to 600 | 15 | how far back a rewind can go | yes |
| `rewinds.heldSpeed` | a number, 0.25 to 40 | 1 | how fast a held rewind goes back | yes |

- A switch is held by the package that set it. It goes back to the game's value when that package stops, and every
  switch is off while you are on a server.
- A ride takes the switches as they are at its start. A switch that **changes the ride** marks the run as modded: its
  content id (the fingerprint a run is recorded with) names the switch and the package, so such a run is never
  compared with runs of the unchanged game.
- `rewinds.history` costs memory: about 0.25 MB a second of history (600 s is about 152 MB). When the memory is not
  there, the ride starts with the game's 15 s and says so in the log.

## Example: a cheat menu

A [native menu](Native-Menus) with the balance, three profile writes and the switches; the outcome of each change
shows on the first row.

```text
cheat-menu/
  resource.toml
  client/main.luau
```

<!-- file: cheat-menu/resource.toml -->
```toml
[resource]
name = "cheat-menu"
version = "1.0.0"
title = "Cheat Menu"
authors = ["Your Name"]
description = "Credits, rider levels and rule switches for single player."
api = 2
type = "mod"

[scripts]
client = ["client/main.luau"]

[permissions]
career = true
rules = true
```

<!-- file: cheat-menu/client/main.luau -->
```lua
--!strict
-- Cheat Menu: credits, rider levels and the rule switches from a native menu.
-- Profile writes need [permissions] career = true, the switches rules = true; both work in single player only.

-- The menu's rows are tables of different kinds: one list type for the strict checker.
type Row = { [string]: any }

local last = "nothing yet"

-- What each write was, by the id career.* returned, until its outcome comes back.
local asked: { [number]: string } = {}

local function write(what: string, id: number?, why: string?)
    if id then
        asked[id] = what
        last = `{what}: asked`
    else
        last = `{what}: refused ({why or "?"})`
    end
    print(`cheat-menu: {last}`)
    ui.refresh()
end

addEventHandler("onClientCareerResult", root, function(id, ok, value, reason)
    local what = asked[id] or `write {id}`
    asked[id] = nil
    if ok then
        last = if value then `{what}: done ({value})` else `{what}: done`
    else
        last = `{what}: refused ({reason or "?"})`
    end
    print(`cheat-menu: {last}`)
    ui.refresh()
end)

local function credits(): string
    local profile = career.getProfile()
    return if profile then tostring(profile.credits) else "-"
end

local function switch(name: "credits.neverSpent" | "mods.kept" | "gear.neverWears" | "rewinds.unlimited", label: string)
    return {
        id = string.lower((string.gsub(name, "%.", "_"))),
        kind = "toggle",
        label = label,
        get = function()
            return rules.get(name) == true
        end,
        set = function(on: boolean)
            local ok, why = rules.set(name, on)
            last = if ok then `{name} {on}` else `{name}: {why or "?"}`
            print(`cheat-menu: {last}`)
        end,
    }
end

ui.menu({
    title = "Cheat Menu",
    description = "Credits, levels and rule switches. Single player only.",
    pages = {
        {
            id = "main",
            title = "CHEAT MENU",
            subtitle = "Changes your profile and the game's rules",
            rows = {
                {
                    id = "last",
                    kind = "label",
                    label = "Last change",
                    get = function()
                        return last
                    end,
                },
                { id = "profile", kind = "header", label = "Profile" },
                { id = "credits", kind = "label", label = "Credits", get = credits },
                {
                    id = "add",
                    kind = "action",
                    label = "Add 10 000 credits",
                    run = function()
                        write("add 10 000 credits", career.addCredits(10000))
                    end,
                },
                {
                    id = "million",
                    kind = "action",
                    label = "Set credits to 1 000 000",
                    confirm = "Set your credits to 1 000 000?",
                    run = function()
                        write("credits 1 000 000", career.setCredits(1000000))
                    end,
                },
                {
                    id = "level",
                    kind = "action",
                    label = "Equipped rider to level 10",
                    run = function()
                        write("level 10", career.setRiderLevel(nil, 10))
                    end,
                },
                { id = "rules", kind = "header", label = "Rules" },
                switch("credits.neverSpent", "Buying costs nothing"),
                switch("gear.neverWears", "Gear never wears out"),
                switch("rewinds.unlimited", "Unlimited rewinds"),
                switch("mods.kept", "Keep the game's Mods after a run"),
                {
                    id = "rarity",
                    kind = "choice",
                    label = "Store's lowest rarity",
                    values = { "0", "1", "2", "3", "4" },
                    get = function()
                        return (rules.get("store.rarityFloor") :: number) + 1
                    end,
                    set = function(index: number)
                        local ok, why = rules.set("store.rarityFloor", index - 1)
                        last = if ok then `store.rarityFloor {index - 1}` else `store.rarityFloor: {why or "?"}`
                    end,
                },
                {
                    id = "history",
                    kind = "slider",
                    label = "Rewind history",
                    min = 15,
                    max = 600,
                    step = 15,
                    get = function()
                        local s = rules.get("rewinds.history") :: number
                        return s, `{s} s`
                    end,
                    set = function(seconds: number)
                        local ok, why = rules.set("rewinds.history", seconds)
                        last = if ok then `rewinds.history {seconds}` else `rewinds.history: {why or "?"}`
                    end,
                },
            } :: { Row },
        },
    },
})

print(`cheat-menu: started, credits {credits()}`)
```

**What you see.** **Options → Mods → Cheat Menu**: **Credits** shows the balance. **Add 10 000 credits** changes it a
frame later, and so does the balance under your name; **Last change** reads `add 10 000 credits: done (24000)` (your
balance plus 10 000). The switches change the rules at once (**Buying costs nothing** → `credits.neverSpent true`). In a ride the pause menu's **Mods** opens the same page: the switches still work there (they take
effect at the next ride), the profile writes are refused (`the profile is changed only in the menus (the game is in
paused)`).

The log:

```text
scripts: [cheat-menu] cheat-menu: started, credits -
scripts: [cheat-menu] cheat-menu: add 10 000 credits: asked
scripts: [cheat-menu] cheat-menu: add 10 000 credits: done (24000)
scripts: [cheat-menu] cheat-menu: credits.neverSpent true
```

`credits -` at the start: the scripts start before the profile is read, so `career.getProfile()` is `nil` then. Read
it when you need it (here: when the row is drawn), not once at the top of the script.

### Variations

- **Level up every rider:** loop over `career.getProfile().riders` and call `career.setRiderLevel(r.id, 10)` for each;
  mind the 20 writes a second (spread them with `setTimer`).
- **A shop of your own:** combine `career.buy` with a [list of pictures](Native-Menus) and
  [model views](Model-Views) of the items.
- **Starting money for a new profile:** in `onClientStateChange`, when the state becomes `main_menu` and
  `career.getProfile().credits` is 0, `career.setCredits(5000)` once (remember it in
  [the profile's storage](Player-Files-and-Images#values-per-profile-storagegetprofile)).

## Next

- [Run-Time Items](Run-Time-Items): items the package makes, offers and equips.
- [Mod Permissions](Mod-Permissions): every declaration and what the player is told.
