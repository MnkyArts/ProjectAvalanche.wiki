# Menu Flow

How the game's menus lead from one screen to the next is data, not code: a **statechart** (the nav), **view
models** (which screen a state loads and which data it gets), **popups** and **data definitions**. A package can add
states and screens to it, add buttons to the game's screens, and change where a button leads, without replacing the
game's movies. Everything here is presentation: none of it changes a ride.

## Ids

| Id | File | What you can do |
|---|---|---|
| `ssx:ui/popups/<name>` (56), `ava:ui/popups/ava_*` | a popup | replace it; add your own `<package>:ui/popups/<name>` |
| `ssx:ui/viewmodels/<name>` (73), `ava:ui/viewmodels/ava*` | a view model | replace it; add your own |
| `ssx:ui/viewmodels/datadefinitions/<name>` (50) | a data definition | replace it (only with what the game's code serves) |
| `ssx:ui/ssxgame` | the whole statechart | replace it (one package only: use fragments instead) |
| `<package>:ui/nav/<name>` | a nav fragment | add states, transitions, enter and exit actions; replace a transition |
| `<package>:ui/views/<name>` | a layout (JSON) or a movie | a screen of your own |

`ssx-assets content ids --kind ui` lists them; `content export ssx:ui/popups/<name>` writes one as strict JSON, a
start for your own.

**Every file is strict JSON**: no comments, no trailing commas, only the members the game's files of that kind have.

| Kind | Bytes | Nesting | Values | Other caps |
|---|---|---|---|---|
| nav fragment | 64 KiB | 32 | 4 096 | 64 changes |
| whole nav | 1 MiB | 32 | 20 000 | 512 states, 24 deep, 64 children a state |
| view model | 4 KiB | 4 | 64 | 32 providers |
| data definition | 64 KiB | 8 | 2 048 | |
| popup | 4 KiB | 4 | 64 | 8 buttons |
| layout | 256 KiB | 16 | 20 000 | 32 imports, 64 symbols, 32 inputs |

**Names.** States, events, views and view models of the game are `[A-Za-z0-9_]`; yours are `<package>:<name>`, so
they never meet the game's or another package's.

## Nav fragments

```json
{"format": 1,
 "states": [{"parent": "<a state>", "state": {"name": "<pkg>:<State>", "type": "state",
   "onEnter": [["loadView", ["<pkg>:<view>"]]], "onExit": [["unloadView", ["<pkg>:<view>"]]],
   "transitions": [{"event": "<pkg>:<event>", "targets": ["<a state>"]}]}}],
 "transitions": [{"state": "<a state>", "transition": {"event": "<pkg>:<event>", "targets": ["<pkg>:<State>"]}}],
 "onEnter": [{"state": "<a state>", "actions": [["loadView", ["<pkg>:<view>"]]]}],
 "onExit": [{"state": "<a state>", "actions": [["unloadView", ["<pkg>:<view>"]]]}],
 "replace": [{"state": "<a state>", "event": "<an event>", "actions": [["<action>", []]]}]}
```

| Member | What |
|---|---|
| `states` | new states under a parent: the game's, the port's or your own |
| `transitions` | a transition on your own event, on any state |
| `onEnter`, `onExit` | actions when a state is entered or left (here: show your view on a game screen) |
| `replace` | a transition of the game's or the port's: new `targets` or new `actions` |

Every fragment of every package applies, so two packages that each add a button to one screen both work. A fragment
that fails a check, or conflicts with one applied before it, is left out whole with its reason.

**The checks.** Every target exists. Every state you add has a way back out, and a transition you replace keeps one.
No cycle of internal events. Every action is one the game's statechart runs (`loadView`, `unloadView`, `pushPopup`,
`popPopup`, `invoke` …), and what it names exists.

## Layouts: screens of your own

A layout is the port's JSON description of a screen, built into a movie when the game loads it. It places the game's
own components (panels, callout bars, menus) and texts.

| Member | What |
|---|---|
| `format` | `1` |
| `view` | `<package>:<name>`, the id's name |
| `layer` | `screen`, `popup`, `hud`, `background`, `dimmer`, `activityfeed`, `dock`, `hint`, `tutorial` … |
| `stage`, `frame_rate` | `[1280, 720]`, `30` |
| `imports` | the game's component movies: `{name, url: "components/<x>.swf", symbol}` |
| `symbols` | sprites: `{name, export, children}`; exported names start with `Mod_<package>_` (`-` and `.` as `_`) |
| `children` | `{instance, symbol, x, y}` places an import or symbol; `{instance, x, y, text: {font, size, color, width, height, text}}` a text; scales, rotation, alpha, visible |
| `view_symbol` | `{symbol}`: the symbol shown as the view |
| `logic` | what the view does, below |

`logic`:

| Member | What |
|---|---|
| `input_priority` | `default`, `medium`, `high`, `tutorial`, `popup` |
| `consume_unmapped` | `true`: a modal view that takes every other input |
| `panels` | `{target, width, height, dimmer}` sizes a placed `Panel` |
| `callouts` | `{target, buttons: [{icon, label}]}`: `icon` a `CALLOUT_*` (`CALLOUT_BACK`, `CALLOUT_ADVANCE`, `CALLOUT_FACE_BUTTON_TERTIARY` …), `label` a `TXT_…` key |
| `inputs` | `{key, …}` with one of `event` (your own nav event), `call` (your Luau, with an optional `param` number), `menu` (move one of the view's menus) or `take`; optional `sound` and `lock_ms` (1 to 5 000) |
| `menus`, `texts`, `data` | menus of the game's components, and texts bound to data its providers publish |

A package's view cannot post the game's own actions (`action`), page the inventory (`paging`) or raise the
framework's events on entering (`on_enter.event`): it raises its own nav events or calls its Luau.

Input keys: `ADVANCE` (A), `BACK` (B), `START`, `SELECT`, `DIGITAL_ONE` to `DIGITAL_FOUR` (the face buttons),
`LEFT_TRIGGER`, `RIGHT_TRIGGER`, `LEFT_BUMPER`, `RIGHT_BUMPER`, `DPAD_UP` … `DPAD_RIGHT`, `LAS_UP` … `LAS_RIGHT`,
`RAS`. Sounds: `menu_highlight`, `menu_select`, `menu_back`, `menu_unselectable`, `button_press_advance`,
`button_press_back` …

A `call` input arrives in your package's client scripts as `onClientMovieCall(movie, name, param)`, with `movie` the
view's id (`<package>:ui/views/<name>`): [Disc Screens from Scripts](Disc-Screens-from-Scripts#the-movie-bridge).

## Example: a notes screen on the equipment screen

Y on the equipment screen opens a screen of the package's own; A there tells the package's script, B goes back.

```text
gear-notes/
  resource.toml
  ui/nav.json
  ui/hint.json
  ui/hint_vm.json
  ui/notes.json
  ui/notes_vm.json
  client/main.luau
```

<!-- file: gear-notes/resource.toml -->
```toml
[resource]
name = "gear-notes"
version = "1.0.0"
title = "Gear Notes"
authors = ["Your Name"]
description = "Y on the equipment screen opens your own notes."
api = 2
type = "mod"

[add]
"ui/nav/notes" = "ui/nav.json"
"ui/views/hint" = "ui/hint.json"
"ui/viewmodels/hint" = "ui/hint_vm.json"
"ui/views/notes" = "ui/notes.json"
"ui/viewmodels/notes" = "ui/notes_vm.json"

[scripts]
client = ["client/main.luau"]
```

The fragment adds a state `gear-notes:Notes` under the equipment screen, a transition into it on the package's own
event, and shows the hint view while the equipment screen is up:

<!-- file: gear-notes/ui/nav.json -->
```json
{
  "format": 1,
  "states": [
    {"parent": "Equipment", "state": {
      "name": "gear-notes:Notes",
      "type": "state",
      "onEnter": [["loadView", ["gear-notes:notes"]]],
      "onExit": [["unloadView", ["gear-notes:notes"]]],
      "transitions": [{"event": "gear-notes:close_notes", "targets": ["EquipmentUser"]}]
    }}
  ],
  "transitions": [
    {"state": "EquipmentUser", "transition": {"event": "gear-notes:open_notes", "targets": ["gear-notes:Notes"]}}
  ],
  "onEnter": [{"state": "EquipmentUser", "actions": [["loadView", ["gear-notes:hint"]]]}],
  "onExit": [{"state": "EquipmentUser", "actions": [["unloadView", ["gear-notes:hint"]]]}]
}
```

The view models name the views:

<!-- file: gear-notes/ui/hint_vm.json -->
```json
{"view": "gear-notes:hint", "dataproviders": []}
```

<!-- file: gear-notes/ui/notes_vm.json -->
```json
{"view": "gear-notes:notes", "dataproviders": []}
```

The hint is a small panel on the popup layer that raises `gear-notes:open_notes` on Y and lets every other input
through:

<!-- file: gear-notes/ui/hint.json -->
```json
{
  "format": 1,
  "view": "gear-notes:hint",
  "layer": "popup",
  "stage": [1280, 720],
  "frame_rate": 30,
  "imports": [
    {"name": "Panel", "url": "components/Panel.swf", "symbol": "components.Panel"}
  ],
  "symbols": [
    {"name": "Mod_gear_notes_Hint", "export": true, "children": [
      {"instance": "mcPanel", "symbol": "Panel", "x": 900, "y": 96},
      {"instance": "txtLabel", "x": 914, "y": 106, "text": {"font": "DIN Mittelschrift Std", "size": 20,
        "color": "#ffffff", "width": 320, "height": 30, "text": "Y: MY NOTES"}}
    ]}
  ],
  "view_symbol": {"symbol": "Mod_gear_notes_Hint"},
  "logic": {
    "input_priority": "high",
    "consume_unmapped": false,
    "data": [],
    "panels": [{"target": "mcPanel", "width": 340, "height": 50, "dimmer": 0}],
    "inputs": [
      {"key": "DIGITAL_THREE", "event": "gear-notes:open_notes", "sound": "menu_select"}
    ]
  }
}
```

The notes screen is modal: A calls the script, B raises the way back.

<!-- file: gear-notes/ui/notes.json -->
```json
{
  "format": 1,
  "view": "gear-notes:notes",
  "layer": "screen",
  "stage": [1280, 720],
  "frame_rate": 30,
  "imports": [
    {"name": "Panel", "url": "components/Panel.swf", "symbol": "components.Panel"},
    {"name": "Callouts", "url": "components/ButtonCalloutBar.swf", "symbol": "components.ButtonCalloutBar"}
  ],
  "symbols": [
    {"name": "Mod_gear_notes_Notes", "export": true, "children": [
      {"instance": "mcPanel", "symbol": "Panel", "x": 340, "y": 200},
      {"instance": "txtTitle", "x": 362, "y": 216, "text": {"font": "DIN Engschrift Std", "size": 30,
        "color": "#ffd27f", "width": 560, "height": 40, "text": "MY NOTES"}},
      {"instance": "txtBody", "x": 362, "y": 270, "text": {"font": "DIN Mittelschrift Std", "size": 20,
        "color": "#ffffff", "width": 560, "height": 120,
        "text": "Wingsuit for the long drops. Ice axe for the steep ones. A to tell the script, B to go back."}},
      {"instance": "mcCallouts", "symbol": "Callouts", "x": 340, "y": 470}
    ]}
  ],
  "view_symbol": {"symbol": "Mod_gear_notes_Notes"},
  "logic": {
    "input_priority": "high",
    "consume_unmapped": true,
    "data": [],
    "panels": [{"target": "mcPanel", "width": 600, "height": 260, "dimmer": 70}],
    "callouts": {"target": "mcCallouts", "buttons": [{"icon": "CALLOUT_BACK", "label": "TXT_BACK"}]},
    "inputs": [
      {"key": "ADVANCE", "call": "read", "sound": "menu_select"},
      {"key": "BACK", "event": "gear-notes:close_notes", "sound": "menu_back"}
    ]
  }
}
```

<!-- file: gear-notes/client/main.luau -->
```lua
--!strict
-- Gear Notes: the notes screen's A calls this package's Luau.
local reads = 0

addEventHandler("onClientMovieCall", root, function(movie: string, name: string)
    if movie == "gear-notes:ui/views/notes" and name == "read" then
        reads += 1
        print(`gear-notes: notes read {reads} time(s)`)
    end
end)
```

**What you see.** Pick a drop and go on to its equipment screen (the riders' cards): a small panel in the top right corner reads
**Y: MY NOTES**. Y opens the panel **MY NOTES** with your text and **B Back**; A tells the script, B goes back to the
riders.

```text
scripts: gear-notes started (1 client scripts)
fe [   0.03] content: gear-notes:ui/views/hint from gear-notes (L2 client mods) taken
fe [   0.03] content: gear-notes:ui/views/notes from gear-notes (L2 client mods) taken
fe [   0.03] content: gear-notes:ui/viewmodels/hint from gear-notes (L2 client mods) taken
fe [   0.03] content: gear-notes:ui/viewmodels/notes from gear-notes (L2 client mods) taken
fe [   0.03] content: gear-notes:ui/nav/notes from gear-notes (L2 client mods) taken
fe [   0.03] flow: view gear-notes:hint registered (mods/gear-notes/views/hint.swf)
fe [   0.03] flow: view gear-notes:notes registered (mods/gear-notes/views/notes.swf)
scripts: [gear-notes] gear-notes: notes read 1 time(s)
```

### Variations

- **No low-survival warning:** a fragment of one `replace`:
  `{"format": 1, "replace": [{"state": "EquipmentUser", "event": "go_to_low_survive_popup", "actions": [["advance_to_game_confirmed", []]]}]}`
  makes Start Run go straight to the drop.
- **Reword a popup:** export it, change its texts (`TXT_…` keys or your own `<package>:string/<key>`), add it under
  `[override]`.
- **A second button:** `{"key": "DIGITAL_FOUR", "call": "other", "param": 2}` calls the script with a number.

## Next

- [Screens, Strings and Fonts](Screens-Strings-and-Fonts): movies of your own.
- [Native Menus](Native-Menus): menus built by a script.
