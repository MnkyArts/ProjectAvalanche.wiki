# Hidden Game Screens

The game has screens that its own menus never open: **QuickTrack** (pick any track, a rider and a board, and ride),
the **Explore awards** and the **error screens**. They are complete in the game's data and code; the console simply has
no button that leads to them. A client script opens them with `screen.open`. Without a mod they stay hidden, as on the
console.

`screen.open` needs API level 2 and no permission. It is client code: a server never runs it, and the game refuses it
during a network session.

## The screens

| Screen | Event | Opens from | Its way out |
|---|---|---|---|
| QuickTrack (`QuickTrackFlow`) | `go_to_quicktrack` | the main menu | your back event, else the game's `go_to_menu` (the main menu) |
| Error screen, front end (`FEErrorScreen`) | `go_to_error_screen` | the main menu and the other globe screens | your back event, else `go_to_menu` |
| Error screen, in a level (`BEErrorScreen`) | `go_to_error_screen` | a ride, the results, the death screen, the unlocks | **your back event** (required) |
| Explore awards (`ExploreAwards`) | `go_to_explore_awards` | the Explore results | its own A ("Go To Race Results") |

**QuickTrack** lists every Explore drop and one track for every drop of the game (`TXT_NM_DRP_…`: the console shows
these rows as raw text keys too; the list is the developers' debug list). A picks a track, then a rider, then a board,
and the ride starts. After the ride, quitting returns to QuickTrack, as on the console. On the track list, B takes your
back event (or the main menu); on the rider and board lists, B goes back one list.

The **error screen** shows "An Error Occurred", your message and "Quit". Pass the message as `message` (at most 256
characters are shown; control characters are dropped). B takes your back event. In a level the screen has no way out
of its own, so `screen.open` is refused there without a `back`.

The **awards** screen has two rows; A on "Go To Race Results" goes back to the results.

## The function

| Function | Returns | What |
|---|---|---|
| `screen.open(event, options?)` | an id, or `nil` and why | asks the game to raise `event` before its next frame |
| `onClientScreenOpened(id, ok, reason?)` | | the game's answer a frame later, to your package alone |

`options` is `{ back = "<package>:<event>", message = "…" }`. The game opens the screen only when:

- the screen shown takes `event` (the main menu takes `go_to_quicktrack`; the Explore results take
  `go_to_explore_awards` …), and it leads to one of the four screens above;
- no network session runs, no level is loading or unloading, and no screen is changing;
- `back` is an event of your own package (`<package>:<name>`) and a transition of your
  [nav fragment](Menu-Flow#nav-fragments) leads out of the screen with it.

`event` is the game's event or one of your own: your fragment can add a transition of your own event into one of the
screens. One `screen.open` a frame.

## Example: QuickTrack from the main menu

The package opens QuickTrack when the player comes to the main menu, with a way back of its own; in a ride it shows
the level's error screen once, which B leaves back to the ride; on the Explore results it opens the awards.

```text
qtflow/
  resource.toml
  ui/nav.json
  client/main.luau
```

<!-- file: qtflow/resource.toml -->
```toml
[resource]
name = "qtflow"
version = "0.1.0"
title = "QuickTrack Flow"
description = "Opens the disc's QuickTrack screens, error screens and Explore awards."
api = 2
type = "mod"

[add]
"ui/nav/qtflow" = "ui/nav.json"

[scripts]
client = ["client/main.luau"]
```

The fragment gives the two ways back: `qtflow:leave` from the track list to the main menu, `qtflow:resume` from the
level's error screen to the ride's HUD.

<!-- file: qtflow/ui/nav.json -->
```json
{"format": 1,
 "transitions": [
  {"state": "QuickTrackTracks", "transition": {"event": "qtflow:leave", "targets": ["MainMenu"]}},
  {"state": "BEErrorScreen", "transition": {"event": "qtflow:resume", "targets": ["HUD"]}}
 ]}
```

<!-- file: qtflow/client/main.luau -->
```lua
local menus, rides, results = 0, 0, 0

local function open(event, options)
    local id, why = screen.open(event, options)
    print('screen.open', event, id, why)
end

addEventHandler('onClientScreenOpened', root, function(id, ok, why)
    print('opened', id, ok, why)
end)

addEventHandler('onClientStateChange', root, function(state, old)
    if state == 'main_menu' and old == 'menu' then
        menus = menus + 1
        if menus == 1 then
            open('go_to_quicktrack', { back = 'qtflow:leave' })
        elseif menus == 2 then
            open('go_to_error_screen', { message = 'QuickTrack Flow: an error the package raised' })
        end
    elseif state == 'ride' then
        rides = rides + 1
        if rides == 1 then
            setTimer(function()
                open('go_to_error_screen', { back = 'qtflow:resume', message = 'A level error from the package' })
            end, 4000, 1)
        end
    elseif state == 'results' then
        results = results + 1
        if results == 1 then
            setTimer(function() open('go_to_explore_awards') end, 3000, 1)
        end
    end
end)
```

What the game's log shows with `Mods/qtflow` enabled (Singleplayer; a track, a rider and a board; B on the level's
error screen; the drop; the results and the awards; Back to Globe; B on the track list; B on the error screen):

```text
[qtflow] screen.open    go_to_quicktrack        1       nil
fe [  28.17] qtflow opens QuickTrackFlow (go_to_quicktrack)
[qtflow] opened 1       true    nil
[qtflow] screen.open    go_to_error_screen      2       nil
fe [  47.67] qtflow opens BEErrorScreen (go_to_error_screen)
[qtflow] opened 2       true    nil
fe [  52.63] A_AvaScreenBack: qtflow:resume out of BEErrorScreen (qtflow)
[qtflow] screen.open    go_to_explore_awards    3       nil
fe [  71.57] qtflow opens ExploreAwards (go_to_explore_awards)
[qtflow] opened 3       true    nil
fe [  96.63] A_AvaScreenBack: qtflow:leave out of QuickTrackFlow (qtflow)
[qtflow] screen.open    go_to_error_screen      4       nil
fe [  96.80] qtflow opens FEErrorScreen (go_to_error_screen)
[qtflow] opened 4       true    nil
fe [ 102.63] A_AvaScreenBack: go_to_menu out of FEErrorScreen (qtflow)
```

Back to Globe after the ride returns to the track list (the console's own way back from a QuickTrack ride); the
awards' A goes back to the results.

## Next

- [Menu Flow](Menu-Flow): nav fragments, your own events and screens.
- [Disc Screens from Scripts](Disc-Screens-from-Scripts): anchors and the movie bridge.
