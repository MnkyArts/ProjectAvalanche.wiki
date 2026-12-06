# Client API Libraries

Every library a client script gets at **API level 2**, function by function. Level 1's functions (elements, events,
timers, drawing, keys, markers …) are on [Client Script API](Client-Script-API) and stay the same at level 2.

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
| `career.setRiderXp(rider?, xp)` | `career` | id, or `nil` and why | `rider` a `character` id, `nil` the equipped rider |
| `career.setRiderLevel(rider?, level)` | `career` | id, or `nil` and why | 1 to 15 |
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

Per package and second: 4 plays, 10 seeks, 30 other controls. An unknown id is an error. Details:
[Music Player](Music-Player).

## `ui`

| Function | Returns | What |
|---|---|---|
| `ui.menu(spec)` | `boolean` | gives the package its menu (replaces the earlier one) |
| `ui.open(page?)` | `boolean` | while a page of yours is shown: shows another of your pages over it |
| `ui.close()` | `boolean` | while a page of yours is shown: back to the Mods list |
| `ui.refresh()` | `boolean` | reads the shown page's `get`s again next frame |
| `ui.getPad()` | `PadState` | `{ input = "keyboard" | "pad", kind = "none" | "xbox" | "playstation" | "nintendo" | "other" }`: the input used last |
| `ui.getGlobe()` | string? | the globe's zoom while it is shown: `world`, `range`, `peak`, `drop` |

Details: [Native Menus](Native-Menus), [Settings Pages](Settings-Pages).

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
| `items.restock(requests)` | `career` | id, or `nil` and why | |
| `items.list()` | `career` | `{ItemInfo}` | |
| `look.set(slot, look)` | | `true`, or `false` and why | a look on a worn slot ([Item Looks](Item-Looks)) |
| `look.clear(slot)` | | `true`, or `false` and why | |
| `look.get(slot)` | | the look, or `nil` | |

## `screen`

| Function | Returns | What |
|---|---|---|
| `screen.anchor(movie, path)` | `ScreenAnchor?`, why? | a named clip of a screen ([Disc Screens from Scripts](Disc-Screens-from-Scripts)) |
| `screen.forget(movie, path)` | `boolean` | |
| `screen.place(movie, path, draw)` | id?, why? | draws on the clip |
| `screen.unplace(id)` | `boolean` | |
| `screen.call(movie, name, ...)` | id?, why? | calls a callback of your movie |

## Sounds at level 2

`playSound(id, position?)` also takes the menus' own sounds by name: `"move"`, `"select"`, `"back"`.

## Events

Raised to every level-2 package that has a handler (`addEventHandler(name, root, handler)`).

| Event | Arguments | When |
|---|---|---|
| `onClientStateChange` | `new, old` | `game.getState()`'s `state` or `view` changed; `new` and `old` are the states, the same when only the view changed (`menu -> menu`) |
| `onClientAction` | `action, down` | one of your actions was pressed (`true`) or released (`false`) in a ride; to your package alone |
| `onClientMenuOpen` | `page` | one of your pages is shown |
| `onClientMenuClose` | | your pages were left |
| `onClientMenuRowInput` | `page, row, dx, dy, kind` | a drag (`"drag"`) or the right stick (`"stick"`) on a canvas row |
| `onClientSettingChange` | `name, value` | the player changed a value on your settings page |
| `onClientSongEnd` | `id` | your song played to its end |
| `onClientCareerResult` | `id, ok, value?, reason?` | a `career` or `items` write was carried out or refused |
| `onClientMovieCall` | `movie, name, ...` | your movie called `ExternalInterface.call` |
| `onClientMovieResult` | `id, ok, value, reason?` | a `screen.call` came back |
| `onClientAnchorChange` | `movie, path, anchor?, reason?` | a watched anchor changed |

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
type PadState = { input: "keyboard" | "pad", kind: "none" | "xbox" | "playstation" | "nintendo" | "other" }
type ActionBinding = { key: string?, keyName: string?, pad: string?, padName: string? }
type UserFile = { id: string, name: string, bytes: number }
type PickOptions = { kind: "image" | "audio" | "movie", title: string? }
type ViewCamera = { yaw: number?, pitch: number?, distance: number?, target: Vec3? }
type ScreenRect = { x: number, y: number, width: number, height: number }
type ItemTexture = { material: string, param: "diffuseTexture" | "normalTexture" | "specularTexture"
    | "ambOcclusionTexture", image: string }
type ItemStat = { stat: number, value: number }
type RestockRequest = { kind: number, rarity: number?, level: number?, slot: number?, rider: string? }
```

The others (`ViewOptions`, `RenderOptions`, `ScreenAnchor`, `ItemSpec`, `ItemUpdate`, `ItemInfo`) are on their pages.

These names are exported by the definitions file: luau-lsp checks your calls against them, and a script can write them
in an annotation (`local p: Profile? = career.getProfile()`, `local b: ActionBinding = input.getBinding("mark")`).
