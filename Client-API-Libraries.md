# Client API Libraries

Every library a client script gets at **API level 2**, function by function. Level 1's functions (elements, events,
timers, drawing, keys, markers …) are on [Client Script API](Client-Script-API) and stay the same at level 2, with the
additions under [Drawing at level 2](#drawing-at-level-2) and [Keys at level 2](#keys-at-level-2).

Read the tables like this:

- **Needs**: the declaration in `[permissions]` the function needs ([Mod Permissions](Mod-Permissions)). Without it the
  function does not exist in your script.
- **Errors**: a wrong argument (a wrong type, a number out of its range, an unknown id or field) is a Luau error with
  the function's name: `music.play: ssx:music/nothing: no source provides it`. Catch it with `pcall` where an id comes
  from the player. A **refusal** (the game cannot do it now) is not an error: the function returns `false` (or `nil`)
  and the reason.
- **Where**: every function here is client side only. A server's resources never get the declared ones, and the
  functions that change the profile, the rules or a look refuse in a multiplayer session.

All level-2 functions answer from the frame before: the game is always one frame ahead of the script.

## Getting the definitions

`ssx-assets mod defs <your package folder>` writes the type definitions of your package's level and declarations as
`types/ssx-api2-client.d.luau` ([Mod Tools](Mod-Tools)); [Luau Definitions](Luau-Definitions) prints them in full.
Point your editor's Luau language server at them:

```json
{
    "luau-lsp.platform.type": "standard",
    "luau-lsp.types.definitionFiles": { "@ssx": "types/ssx-api2-client.d.luau" }
}
```

Or check from a terminal: `luau-lsp analyze --platform=standard --definitions=@ssx=types/ssx-api2-client.d.luau
client/init.luau`.

## `game`, the screen and the cursor

| Function | Returns | What |
|---|---|---|
| `game.getState()` | `GameState` | where the game is (below) |
| `getScreen()` | `Screen?` | the window in pixels and the 1 280 × 720 stage in it: `{ width, height, stageX, stageY, stageWidth, stageHeight }`; `nil` before the window exists |
| `getCursor()` | `Point?` | the pointer on the stage, `{ x, y }`; `nil` while it is hidden or off the window |

`GameState` = `{ state, view?, session, event? }`:

| `state` | When |
|---|---|
| `boot` | the start-up: movies, the boot screens |
| `main_menu` | the game's main menu (Singleplayer) |
| `menu` | any other menu; the Project Avalanche menu is `menu` with `view = "avahub"` |
| `loading` | the loading screen |
| `ride` | a level is up |
| `paused` | the pause menu |
| `results` | the results |

`view` names the menu (`avahub`, `avaoptions`, `avamods`, `world_tour`, `explore` …). `session` is `true` in a
multiplayer session. `event` is the ride's event type in `ride`, `paused` and `results`: `race`, `race_bots`,
`race_ghosts`, `trick`, `trick_bots`, `trick_ghosts`, `survive`, `survive_to_death`, `freeride`.

On a 21:9 window of 2 552 × 1 080 `getScreen()` returns the stage at 316, 0, 1 920 × 1 080: `draw.*` draws on the
centred 16:9 part. Use `stageX` and `stageWidth` to reach the window's edges.

## `career`

| Function | Needs | Returns | What |
|---|---|---|---|
| `career.getProfile()` | | `Profile?` | `{ credits, riders = { { id, name, xp, level } }, items = { id } }`; `nil` outside the menus' profile |
| `career.setCredits(credits)` | `career` | id, or `nil` and why | 0 to 2 147 483 647 |
| `career.addCredits(amount)` | `career` | id, or `nil` and why | ± 2 147 483 647 |
| `career.setRiderXp(rider?, xp)` | `career` | id, or `nil` and why | `rider` a `character` id, `nil` the equipped rider; below the rider's XP lowers it |
| `career.setRiderLevel(rider?, level)` | `career` | id, or `nil` and why | 1 to 15; below the rider's level lowers it |
| `career.buyLevel(rider?)` | `career` | id, or `nil` and why | as the equipment screen's level purchase |
| `career.grantItem(id)` | `career` | id, or `nil` and why | an item of the game (`ssx:board/…`, `ssx:gear/…`) |
| `career.removeItem(id)` | `career` | id, or `nil` and why | |
| `career.equip(id, slot?)` | `career` | id, or `nil` and why | an item or a rider (`ssx:character/…`); `slot` 0 to 15 |
| `career.buy(id)` | `career` | id, or `nil` and why | as the store, at its price |
| `career.sell(id)` | `career` | id, or `nil` and why | as the store |

The outcome of each write comes later as `onClientCareerResult(id, ok, value?, reason?)`. Single player, in the menus,
at most 20 writes a second. Details: [Career and Rules](Career-and-Rules).

## `rules`

| Function | Needs | Returns | What |
|---|---|---|---|
| `rules.set(name, value)` | `rules` | `true`, or `false` and why | switches a rule; `nil` gives the game's value back |
| `rules.get(name)` | `rules` | the value | `nil` when the game's |

Names: `credits.neverSpent`, `mods.kept`, `store.rarityFloor`, `gear.neverWears`, `rewinds.unlimited`,
`rewinds.history`, `rewinds.heldSpeed`. Single player; 20 changes a second. Details:
[Career and Rules](Career-and-Rules#switching-rules-rules--true).

## `music`

| Function | Returns | What |
|---|---|---|
| `music.play(id, options?)` | `boolean` | plays a song of yours or of the game (`music` id, or your user audio file) in place of the licensed music; `options`: `from` (seconds), `fade` (0 to 10 s) |
| `music.pause()`, `music.resume()` | `boolean` | `false` when your package does not own the song |
| `music.stop(fade?)` | `boolean` | gives the game's music back |
| `music.seek(seconds)` | `boolean` | |
| `music.setVolume(volume)` | `boolean` | 0 to 1 |
| `music.getState()` | `MusicState?` | `{ id, position, length, playing, volume, held }` of your song |
| `music.hideGameCard(on)` | `true` | `true`: the game's own "now playing" card does not come while your package says so and runs (for a package that shows its own card); `false` lets it come again |

Per package and second: 4 plays, 10 seeks, 30 other controls. An unknown id is an error. Details:
[Music Player](Music-Player).

## `ui`

| Function | Returns | What |
|---|---|---|
| `ui.menu(spec)` | `boolean` | gives the package its menu (replaces the earlier one) |
| `ui.open(page?)` | `boolean` | while a page of yours is shown: shows another of your pages over it |
| `ui.close()` | `boolean` | while a page of yours is shown: back to the Mods list |
| `ui.refresh()` | `boolean` | reads the shown page's `get`s again next frame |
| `ui.getPad()` | `PadState` | `{ input = "keyboard" | "pad", kind = "none" | "xbox" | "playstation" | "nintendo" | "other", sticks?, triggers? }`: the input used last; on a menu screen also the pad's sticks (`{ left = { x, y }, right = { x, y } }`, -1 to 1, y up) and triggers (`{ left, right }`, 0 to 1), not for a server's resource |
| `ui.getGlobe()` | string? | the globe's zoom while it is shown: `world`, `range`, `peak`, `drop` |
| `ui.provider(name, handlers?)` | `true` or `nil, reason` | serves your data definition `<package>:ui/viewmodels/datadefinitions/<name>`: `handlers` = `{ action = f(action, value, datum), activate = f(viewModel), deactivate = f(viewModel) }` |
| `ui.publish(name, dp, value)` | `true` or `nil, reason` | sets a data object of your provider; the screens bound to it show it |
| `ui.raise(name, event)` | `true` or `nil, reason` | raises your own nav event while a screen of the provider is loaded |

Details: [Native Menus](Native-Menus), [Settings Pages](Settings-Pages), [Menu Flow](Menu-Flow#a-provider-of-your-own).

## `input`

Your package's [actions](Actions), declared in `[actions]` in `resource.toml` and bound by the player.

| Function | Returns | What |
|---|---|---|
| `input.isDown(action)` | `boolean` | whether one of the action's key and pad button is held in a ride (as the frame before read it); `false` outside a ride, in the pause or a menu |
| `input.getBinding(action)` | `ActionBinding` | `{ key?, keyName?, pad?, padName? }`: what the action is bound to now, by id (`"num_7"`, `"pad:ls"`) and as the player reads it (`"Num 7"`) |

An action your package does not declare is an error. Details: [Actions](Actions).

## `view` and `image`

| Function | Needs | Returns | What |
|---|---|---|---|
| `view.new(options)` | | `View` | a live 3-D view ([Model Views](Model-Views)) |
| `v:set(options)`, `v:image()`, `v:state()`, `v:close()` | | | |
| `image.renderModel(options)` | | the image id | a 3-D picture rendered once |
| `image.new(width, height)` | | `Image` | a picture you fill ([Player Files and Images](Player-Files-and-Images)) |
| `img:setPixels(pixels)`, `img:publish(name)` | | | |
| `image.state(id)` | | state, reason? | `loading`, `ready`, `failed`, `none` (a view's: `shown`, `closed`) |
| `image.remove(id)` | | `boolean` | |
| `image.fromTexture(id, done)` | `textures` | `true`, or `false` and why | a texture's pixels to `done(pixels, width, height)` ([Item Looks](Item-Looks)) |

## `files`, `content`, `storage`

| Function | Needs | Returns | What |
|---|---|---|---|
| `files.pick(options, done)` | `files` | `boolean` | the system's file dialog; `done(id)` or `done(nil, why)` |
| `files.list(kind)` | `files` | `{UserFile}` | `{ id, name, bytes }` |
| `files.rename(id, name)` | `files` | the new id | |
| `files.remove(id)` | `files` | `boolean` | |
| `files.openFolder(kind?)` | `files` | `boolean` | the package's folder in the file manager |
| `content.override(id, source)` | | `boolean` | a texture, sound, song or movie replaced while you run |
| `content.clearOverride(id)` | | `boolean` | |
| `content.setMoviePaused(id, paused)` | | `boolean` | the menus' background movie |
| `storage.getProfile(key)`, `storage.setProfile(key, value)` | | | values per profile |
| `storage.get(key)`, `storage.set(key, value)` | | | values of the package (level 1) |

Details: [Player Files and Images](Player-Files-and-Images).

## `items` and `look`

| Function | Needs | Returns | What |
|---|---|---|---|
| `items.create(item)` | `career` | id, or `nil` and why | an item of your own ([Run-Time Items](Run-Time-Items)) |
| `items.update(change)` | `career` | id, or `nil` and why | |
| `items.remove(id)` | `career` | id, or `nil` and why | |
| `items.offer(id)` | `career` | id, or `nil` and why | in the store |
| `items.restock(requests)` | `career` | id, or `nil` and why | a request may name a design (`base`) and its `stats` |
| `items.list()` | `career` | `{ItemInfo}` | |
| `look.set(slot, look)` | | `true`, or `false` and why | a look on a worn slot ([Item Looks](Item-Looks)) |
| `look.clear(slot)` | | `true`, or `false` and why | |
| `look.get(slot)` | | the look, or `nil` | |

## `screen`

| Function | Returns | What |
|---|---|---|
| `screen.anchor(movie, path)` | `ScreenAnchor?`, why? | a named clip of a screen ([Disc Screens from Scripts](Disc-Screens-from-Scripts)) |
| `screen.forget(movie, path)` | `boolean` | |
| `screen.place(movie, path, draw, options?)` | id?, why? | draws on the clip; `{ input = true }`: takes the wheel and drags over what it draws ([The wheel and drags](Disc-Screens-from-Scripts#the-wheel-and-drags)) |
| `screen.unplace(id)` | `boolean` | |
| `screen.call(movie, name, ...)` | id?, why? | calls a callback of your movie |
| `screen.open(event, options?)` | id?, why? | opens a hidden screen of the game ([Hidden Game Screens](Hidden-Game-Screens)) |

## `place`, `hint` and `movie`

The game's effects, lights and models placed in the running level, its hint popup, a movie on a screen's anchor ([Placing in the World](Placing-in-the-World), [Movies on an anchor](Disc-Screens-from-Scripts#movies-on-an-anchor)). `place.effect`, `place.light` and `place.model` need `view = true` ([Mod Permissions](Mod-Permissions)): they can show what the game keeps dark or hidden in a whiteout. The rest needs no permission; a look's state is the same whether the level has the object there or not.

| Function | Returns | What |
|---|---|---|
| `place.effect(options)` | `Placed?`, why? | a particle effect at a point, on your rider or on a level object (`view = true`) |
| `place.light(options)` | `Placed?`, why? | a point, spot or box light (`view = true`) |
| `place.model(options)` | `Placed?`, why? | a game object drawn without collision (`view = true`) |
| `place.objectLook(options)` | `Placed?`, why? | the level's placements of an object hidden or darkened |
| `p:set(options)`, `p:start()`, `p:stop()`, `p:finish()` | `boolean`, why? | changed, switched on, off, off with its particles living out |
| `p:remove()` | `boolean` | |
| `p:state()` | state, why? | `loading`, `shown`, `stopped`, `finishing`, `finished`, `failed`, `removed` |
| `hint.popup(text)` | id?, why? | the game's tutorial popup with your text; pauses the ride until A |
| `hint.state(id)` | state | `queued`, `shown`, `closed`, `none` |
| `movie.play(options)` | id?, why? | `{ movie, screen, anchor, loop?, paused? }`: a movie, silent, on the anchor |
| `movie.pause(id)`, `movie.resume(id)`, `movie.stop(id)` | `boolean` | |
| `movie.state(id)` | state, why? | `loading`, `playing`, `paused`, `ended`, `failed`, `stopped`, `none` |

## `equipment` and `hud`

What the equipment screen shows and the HUD's values, read by id and by name ([Front End and HUD Reads](Front-End-and-HUD-Reads)).
Each call is a copy of the last frame, at most 64 equipment and 64 HUD reads a frame.

| Function | Returns | What |
|---|---|---|
| `equipment.getState()` | `EquipmentState?` | the equipment screen: its step, rider, kind and slot, its lists as ids, the focused entry, the event; `nil` while it is not shown |
| `equipment.getLoadouts()` | `{Loadout}` | each rider's worn items by id |
| `equipment.getItem(id)` | `ItemRecord?` | an item's record (as `items.list` gives one) while the menus have it in view |
| `hud.getValue(name)` | value or `nil` | a value of the game's UI table by its name (`HUD_Score`, `HUD_TrickGrabName`, …) |
| `hud.getObject(name)` | value or `nil` | `hud_message`, `hud_message_rival`, `tutorial_hud`, `dp_race_results_data`, `dp_race_results_campaign_data` |

A server's resource has no `equipment` and reads only the HUD's values. What a player typed and other players' names
are never read.

## Drawing at level 2

Level 1's `draw` library ([Client Script API](Client-Script-API#drawing)) with two additions:

| Function | Returns | What |
|---|---|---|
| `draw.text(text, x, y, color?, options?)` | `boolean` | as at level 1; `options` also takes `clipX` and `clipW`: the line is drawn only between `clipX` and `clipX + clipW` (stage pixels, over the whole height). Give both or neither; a width of 0 draws nothing |
| `draw.toFront()` | `true` | your package's draws are drawn over every other package's, from this frame on, until another package calls it or yours stops |

```lua
-- A ticker that scrolls inside a box: the text is cut at the box's edges.
local x = 0
addEventHandler("onClientRender", root, function()
    draw.toFront()
    draw.rect(440, 40, 400, 36, tocolor(0, 0, 0, 160))
    x = (x + 2) % 900
    draw.text("Welcome to the server. Be nice, ride fast.", 840 - x, 46, tocolor(255, 255, 255),
        { size = 20, clipX = 440, clipW = 400 })
end)
```

## Keys at level 2

At level 2, `bindKey`, `unbindKey` and `onClientKey` take more keys than level 1's
([Client Script API](Client-Script-API#keys)), for menus a script draws itself:

- the keyboard: `"del"`, `"f1"`, `"up"`, `"down"`, `"left"`, `"right"`, `"enter"` (both Enters), `"bksp"`,
  `"space"` and the letters `a c d e f g h i j k l n q r s t v w x y z`;
- a pad: `"dp_up"`, `"dp_down"`, `"dp_left"`, `"dp_right"` (the left stick pushed past 0.4 counts as the D-pad),
  `"pad_a"`, `"pad_b"`, `"pad_x"`, `"pad_y"`, `"pad_lb"`, `"pad_rb"`, `"pad_view"`, `"pad_menu"` (Start),
  `"pad_ls"`, `"pad_rs"` (the sticks' clicks);
- the mouse: `"mouse1"`, `"mouse2"`, `"mouse3"` (left, right, middle), `"wheel_up"`, `"wheel_dn"` (each notch is a
  press and its release).

A held key is one press (no repeat), and every press you get is followed by its release, also when the chat opens or
the window loses the focus. The game reads these keys too: on the game's menus they move the game's menu as well,
unless you hold them (below). In a ride you get no press of a key the ride reads (its keyboard keys, every pad
button); the mouse, Delete, F1 and the letters it leaves still come.

| Function | Returns | What |
|---|---|---|
| `captureMenuKeys(on)` | `boolean, string?` | `true`: the game's menus get none of the menu keys, pad buttons, sticks or the mouse while you hold them; you still get every key. Returns whether you hold them, and why not when you asked and don't. `false` gives them back |

You can only take the keys **in answer to the player**: from the bind or `onClientKey` of a key the game's menus don't
read (level 1's keys, Delete, F1, `g h i j k l n r t`), or from your `onClientAction` when the player presses an
[action](Actions#on-the-games-screens) of yours they bound to any input (not Start), on the game's menus — never from
another package's handler your action reaches. The game takes them back, and so does your next `captureMenuKeys(true)`
until the player presses such a key again:

- when the player presses **Escape** or a pad's **Start** (you never hold those, and you don't hear Escape);
- when a ride starts, the pause menu, the Mods screens, a popup, a tutorial hint, a text field or a movie comes up, or
  the window loses the focus;
- when your package stops.

So the player can always get out, and a server's scripts cannot hold a joining player's menus.

```lua
--!strict
-- A menu of your own on the game's menus: G opens it, the arrows or the D-pad move, Enter or A picks,
-- Backspace, B or G closes it. Escape or Start always closes it: the game takes the keys back.
local items = { "Say hello", "Count", "Close" }
local open, sel, count = false, 1, 0

local function close()
    open = false
    captureMenuKeys(false)
end

addEventHandler("onClientKey", root, function(key: string, down: boolean)
    if not down then
        return
    end
    if not open then
        if key == "g" then
            local held, why = captureMenuKeys(true)
            open = held
            print(if held then "menu: open" else `menu: not now ({why})`)
        end
        return
    end
    if key == "up" or key == "dp_up" then
        sel = (sel - 2) % #items + 1
    elseif key == "down" or key == "dp_down" then
        sel = sel % #items + 1
    elseif key == "enter" or key == "pad_a" then
        if sel == 1 then
            print("menu: hello")
        elseif sel == 2 then
            count += 1
        else
            close()
        end
    elseif key == "bksp" or key == "pad_b" or key == "g" then
        close()
    end
end)

addEventHandler("onClientRender", root, function()
    if not open then
        return
    end
    -- still held? false once the player pressed Escape or Start, or a popup or the pause menu came up
    if not captureMenuKeys(true) then
        open = false
        print("menu: closed by the game")
        return
    end
    draw.toFront()
    draw.rect(480, 220, 320, 40 + 36 * #items, tocolor(0, 0, 0, 200))
    for i, label in items do
        local c = if i == sel then tocolor(255, 200, 60) else tocolor(255, 255, 255)
        draw.text(if i == 2 then `{label} ({count})` else label, 500, 236 + 36 * (i - 1), c, { size = 22 })
    end
end)
```

## Sounds at level 2

`playSound(id, position?)` also takes the menus' own sounds by name: `"move"`, `"select"`, `"back"`.

## Events

Raised to every level-2 package that has a handler (`addEventHandler(name, root, handler)`).

| Event | Arguments | When |
|---|---|---|
| `onClientStateChange` | `new, old` | `game.getState()`'s `state` or `view` changed; `new` and `old` are the states, the same when only the view changed (`menu -> menu`) |
| `onClientAction` | `action, down` | one of your actions was pressed (`true`) or released (`false`) in a ride or on the game's screens; to your package alone |
| `onClientMenuOpen` | `page` | one of your pages is shown |
| `onClientMenuClose` | | your pages were left |
| `onClientMenuRowInput` | `page, row, dx, dy, kind` | a drag (`"drag"`) or the right stick (`"stick"`) on a canvas row |
| `onClientSettingChange` | `name, value` | the player changed a value on your settings page |
| `onClientSongEnd` | `id` | your song played to its end |
| `onClientCareerResult` | `id, ok, value?, reason?` | a `career` or `items` write was carried out or refused |
| `onClientMovieCall` | `movie, name, ...` | your movie called `ExternalInterface.call` |
| `onClientMovieResult` | `id, ok, value, reason?` | a `screen.call` came back |
| `onClientAnchorChange` | `movie, path, anchor?, reason?` | a watched anchor changed |
| `onClientPlacementInput` | `id, dx, dy, kind, button?` | the wheel (`"wheel"`, notches in `dy`) or a drag (`"drag"`, stage pixels) over a placement that takes them; to your package alone |
| `onClientScreenOpened` | `id, ok, reason?` | a `screen.open` was carried out or refused |
| `onClientTrickUpdate` | `name, tier, points, combo` | the running trick on the HUD changed (at most once a frame); source the local rider |
| `onClientComboEnd` | `success, trickPoints, bonusPoints, totalPoints, combo` | a combo ended; source the local rider |
| `onClientHintClosed` | `id` | your hint popup was closed (A) or taken down (the ride ended) |
| `onClientMovieEnd` | `id, reason?` | your movie that does not loop played to its end, or failed (`reason`) |

## Types

```lua
type GameState = { state: "boot" | "main_menu" | "menu" | "loading" | "ride" | "paused" | "results",
    view: string?, session: boolean, event: string? }
type Screen = { width: number, height: number, stageX: number, stageY: number, stageWidth: number,
    stageHeight: number }
type Point = { x: number, y: number }
type RiderProfile = { id: string, name: string, xp: number, level: number }
type Profile = { credits: number, riders: { RiderProfile }, items: { string } }
type MusicOptions = { from: number?, fade: number? }
type MusicState = { id: string, position: number, length: number, playing: boolean, volume: number, held: boolean }
type TextOptions = { size: number?, align: ("left" | "center" | "right")?, shadow: boolean?, clipX: number?,
    clipW: number? }
type PadState = { input: "keyboard" | "pad", kind: "none" | "xbox" | "playstation" | "nintendo" | "other",
    sticks: { left: { x: number, y: number }, right: { x: number, y: number } }?,
    triggers: { left: number, right: number }? }
type ActionBinding = { key: string?, keyName: string?, pad: string?, padName: string? }
type UserFile = { id: string, name: string, bytes: number }
type PickOptions = { kind: "image" | "audio" | "movie", title: string? }
type ViewCamera = { yaw: number?, pitch: number?, distance: number?, target: Vec3? }
type ScreenRect = { x: number, y: number, width: number, height: number }
type ItemTexture = { material: string, param: "diffuseTexture" | "normalTexture" | "specularTexture"
    | "ambOcclusionTexture", image: string }
type ItemStat = { stat: number, value: number }
type RestockRequest = { kind: number, rarity: number?, level: number?, slot: number?, rider: string?, base: string?,
    stats: { ItemStat }? }
```

The others (`ViewOptions`, `RenderOptions`, `ScreenAnchor`, `ItemSpec`, `ItemUpdate`, `ItemInfo`, `EquipmentState`,
`Loadout`, `ItemRecord`) are on their pages.

These names are exported by the definitions file: luau-lsp checks your calls against them, and a script can write them
in an annotation (`local p: Profile? = career.getProfile()`, `local b: ActionBinding = input.getBinding("mark")`).
