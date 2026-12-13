# Actions

A package can give the player controls of its own for a ride: **actions**. You name them in `resource.toml`; the
player binds each one to a key and a pad button on a **Controls** page the game adds to your package's menu; your client
scripts hear them while the player rides and on the game's screens. The game reads its own controls as it always does:
an action never takes a press away from the ride or the screens, and the player sees on the Controls page what else a
key or button does. On the game's screens, the press of an action the player bound lets your script take the menu keys
([below](#on-the-games-screens)).

Actions need API level 2 (`api = 2`) and no permission. For a key that only opens your menu, see the menu key on
[Native Menus](Native-Menus#where-the-player-finds-it); for the free keyboard keys without the player's choice,
`bindKey` ([Client Script API](Client-Script-API#keys)).

## Declaring actions

```toml
[actions.mark]                        # the id your scripts use
title = "Mark a spot"                 # the row's label on the Controls page
description = "Counts one spot."      # optional: shown while the row has the focus
key = "num_7"                         # optional: a key you suggest
```

| Key | Required | What |
|---|---|---|
| (the table's name) | yes | the id: 1 to 64 of `a-z 0-9 _ . -`, not starting with `_` |
| `title` | yes | 1 to 64 characters on one line |
| `description` | no | at most 256 characters in 4 lines |
| `key` | no | a key you suggest, by its id (below); no two actions may suggest the same key |

At most 32 actions; the Controls page lists them in the file's order. `mod check` and the game name the line and column
of a mistake: an unknown key, a missing title, a bad id, a text too long, `api = 1`, a key the game reads, a menu input
(below), a key two actions suggest.

**The keys you can suggest** are the keys the game never reads, by the ids the game keeps them under: `f2` … `f8`,
`f10` … `f12`, `0` … `9`, `num_0`, `num_1`, `num_3`, `num_7`, `num_9`, `num_add`, `num_sub`, `num_mul`, `num_div`,
`num_dec`, `b`, `m`, `o`, `p`, `u`, `comma`, `period`, `slash`, `semicolon`, `quote`, `bracket_left`, `bracket_right`,
`minus`, `equal`, `backquote`, `backslash`, `insert`, `pause`, `scroll_lock`. (These are `bindKey`'s keys; `bindKey`
names a few by their character: `","` is `comma` here, `"scroll"` is `scroll_lock`. Num 8, Num 4, Num 6, Num 2 and Num
5 are the ride's right stick and its click.)

**You cannot suggest a pad button or a menu input.** Which buttons a ride leaves free depends on the player's controls
(standard or classic), and every pad button and the keys the game's screens read (Enter, Space, Backspace, X, Y, the
arrows, Q, E, Z, C, Page Up, Page Down, V, W, A, S, D, F) are the menus' own: only the player binds one of them, on the
Controls page. Suggesting one is refused at its place:
`resource.toml:15:7: [actions] "hold": key "pad:rs" is a pad button, which the game's screens read; a package suggests
no menu input: only the player binds one, on the Controls page`.

A suggested key is bound until the player binds or clears that action's key, unless something holds it already: a key
the player bound, an earlier package's suggestion (packages in the order they started), or a menu key. Then the action
has no key until the player gives it one, and the Controls page says what holds the key you suggested.

## What the player does

- In the Mods list (**Options → Mods**, or **Mods** in the pause menu), your package's menu has a **Controls** row at
  the end of its first page, after **Settings** (with a [settings page](Settings-Pages) alone: at the end of that
  page). A package with actions and neither a menu nor a settings page has the Controls page as its menu.
- Each action is a row: its title, its key and its pad button's glyph, or "Not bound". A `*` marks a key or button that
  also does something else now.
- On a row, **Y** (or **A**) reads the next key or pad button pressed; **Escape** or the pad's **B** cancels, after
  10 s it gives up. **X** clears the key or the button, whichever device pressed X.
- Any key or button can be taken except Escape, the pad's B, the guide button and the extra C and Z buttons some pads
  have. A key or button that already does something is never refused: the details say what else it does (for a pad
  button, what it does in a ride with the player's controls first, then with the other controls; L3 also opens the
  quick chat in a multiplayer session).
- The bindings are kept for the installation, for every profile (`actions.bin` in your package's storage folder), and
  survive updates of the package. An action you remove drops its binding.

## In your scripts

| | What |
|---|---|
| `onClientAction(action, down)` | an event: one of your actions pressed (`down = true`) or released (`false`) |
| `input.isDown(action): boolean` | whether the action is held now |
| `input.getBinding(action): ActionBinding` | `{ key?, keyName?, pad?, padName? }`: what it is bound to now, by id (`"num_7"`, `"pad:ls"`) and as the player reads it (`"Num 7"`, `"Pad Left Stick Click"`) |

- An action is heard **in a ride, while the ride reads its controls**, and **on the game's screens** (the main menu,
  Explore, the equipment …): not in the pause, the Mods screens, a popup or a tutorial hint, not while a text field,
  the chat or a movie is up, not while a session holds the controls. When it stops being heard, or moves between the
  ride and the screens, every held action is released (`onClientAction(action, false)`); a key still held counts
  from its next press.
- An action is down from the first press of its key or button until both are released.
- Only your package hears its actions. Naming an action you do not declare is an error.
- `getBinding` changes when the player binds; read it when you show it. Your script's top level runs before the game
  has bound your actions, so the first answer there is empty.
- At most 64 presses and releases wait for one frame of the scripts; past that the oldest are dropped.
- A server's resource may declare actions too: the player binds them from the pause menu's **Mods** list on that server.

## On the game's screens

The player may bind an action to anything, the menus' own inputs too: R3, a D-pad direction, a letter the menus read.
On the game's screens the screen still gets that input as before, and your script hears the action. Its press there
answers the player, so `onClientAction` may take the menu keys for your own menu or overlay:

```lua
addEventHandler('onClientAction', root, function(action, down)
    if action == 'hold' and down then
        local ok, why = captureMenuKeys(true)   -- the game's screens get no menu input until Start or Escape
        print('capture', ok, why)
    end
end)
```

- Only the press of **your own action**, handed to your `onClientAction`, lets your package take the keys: another
  package's handler you reach from there (`triggerEvent`) is refused, and so is a call from a timer or `onClientRender`.
- The pad's **Start** bound to an action is heard but never takes the keys: Start, like Escape, always lets every
  package's hold go. The Controls page says so in the details.
- The rest of `captureMenuKeys`' rules hold (see [Keys at level 2](Client-API-Libraries#keys-at-level-2)): no hold in a
  ride, the pause, the Mods screens, a popup, a tutorial hint, a text field or a movie; your stop lets it go.

## Example: marking spots on a run

`spot-marker` counts the spots the player marks on a run and shows the count while a second action is held. The
prompt on the screen names the player's own key and button.

<!-- file: spot-marker/resource.toml -->
```toml
[resource]
name = "spot-marker"
version = "1.0.0"
title = "Spot Marker"
authors = ["Your Name"]
description = "Marks spots on a run; shows how many while a button is held."
api = 2
type = "mod"

[scripts]
client = ["client/main.luau"]

[actions.mark]
title = "Mark a spot"
description = "Counts one spot and says so on the HUD."
key = "num_7"

[actions.peek]
title = "Show the count"
description = "Shows how many spots you marked while you hold it."
```

<!-- file: spot-marker/client/main.luau -->
```lua
--!strict
-- Spot Marker: the player marks spots on a run with one action and sees the count while holding another.

local marked = 0

-- What an action is bound to, as the player reads it ("Num 7 / Pad Left Stick Click").
local function boundTo(action: string): string?
    local b: ActionBinding = input.getBinding(action)
    if b.keyName and b.padName then
        return `{b.keyName} / {b.padName}`
    end
    return b.keyName or b.padName
end

addEventHandler("onClientAction", root, function(action, down)
    print(`spot-marker: {action} {if down then "pressed" else "released"}`)
    if action == "mark" and down then
        marked += 1
        showHudMessage("Spot Marker", `Spot {marked} marked`, 2)
    end
end)

-- A new ride starts a new count.
addEventHandler("onClientStateChange", root, function(state, old)
    if state == "loading" then
        marked = 0
    end
end)

addEventHandler("onClientRender", root, function()
    if not getLocalRider() then
        return
    end
    local white = tocolor(255, 255, 255)
    local mark = boundTo("mark")
    if mark then
        draw.text(`{mark}: mark a spot`, 1240, 610, white, { size = 20, align = "right", shadow = true })
    else
        draw.text("Mark a spot: bind it in Mods, Spot Marker, Controls", 1240, 610, white,
            { size = 20, align = "right", shadow = true })
    end
    if input.isDown("peek") then
        draw.text(`Spots: {marked}`, 640, 200, white, { size = 40, align = "center", shadow = true })
    end
end)
```

`mod check` says:

```text
resource.toml:13:2: note: [actions]: 2 actions the player binds on the Controls page (keys suggested: num_7)
check: 0 errors, 0 warnings, 5 notes; …
```

In the game, **Options → Mods → Spot Marker** opens the Controls page: **Mark a spot** shows `Num 7`, **Show the
count** `Not bound`. With **Mark a spot** bound to Num 3 and the pad's L3 and **Show the count** to Num 9, a ride
shows the prompt `Num 3 / Pad Left Stick Click: mark a spot` at the bottom right; Num 3 or L3 marks a spot (the HUD
says `Spot 2 marked` for the second), holding Num 9 shows `Spots: 2`, and in the pause menu nothing is heard. The
game's log:

```text
scripts: [spot-marker] spot-marker: mark pressed
scripts: [spot-marker] spot-marker: mark released
scripts: [spot-marker] spot-marker: peek pressed
scripts: [spot-marker] spot-marker: peek released
```

### Variations

- **A key the game reads** as the suggestion (`key = "k"`) is refused:
  `resource.toml:13:10: error: [actions] "mark": key "k" is not a key the game leaves free (f2, f3, …)`; a menu input
  (`key = "up"`) says so: `… key "up" is a menu input (the game's screens read it); a package suggests no menu input:
  only the player binds one, on the Controls page`.
- **Without a client script**, `mod check` warns: `[actions]: no client script hears them`.
- **Bound to a button the ride uses** (the pad's A on **Show the count**): the row shows `Num 9 *`, and the details
  say `Standard controls: jump, pre-wind, a grab in the air.` and `Classic controls: jump, the wingsuit.` Both still
  work: the rider jumps, and your script hears the action.

## Next

- [Native Menus](Native-Menus): your package's menu, where the Controls page sits.
- [Client API Libraries](Client-API-Libraries#input): `input` in the reference.
- [Mod Limits](Mod-Limits): the caps.
