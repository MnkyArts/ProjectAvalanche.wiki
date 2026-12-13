# Overriding Game Scripts

The game decides much of what happens in a level with its own Lua 5.1 scripts: the objectives of the events and
drops (when the helicopter leaves, the intro, the tutorial's steps, the stats and badges), the controllers of the
objects on the slopes (particles, triggers, the weather), the badges. A package can replace any of them with its own
file. This is not the [Luau scripting](Scripting-Overview) of packages: a game script runs where the game runs it,
with the game's own functions (`BeginObjective`, `WAIT_Time`, `DO_PlayNis` …), and has no package API.

## An example

```text
ssx-assets mod new fall-at-fifty --template game-script --out .
```

makes a package of this shape (with more comments and a README). This one, as it is shipped:

```text
fall-at-fifty/
  resource.toml
  scripts/default_global_objectives.lua
```

<!-- file: fall-at-fifty/resource.toml -->
```toml
[resource]
name = "fall-at-fifty"
version = "1.0.0"
title = "Fall at Fifty"
authors = ["Your Name"]
description = "The rider falls once, 50 metres down the course of every level."
api = 1
type = "mod"

# The game's own scripts replaced by id; the file replaces the whole script.
[override]
"ssx:script/scripts/default_global_objectives" = "scripts/default_global_objectives.lua"
```

<!-- file: fall-at-fifty/scripts/default_global_objectives.lua -->
```lua
-- Replaces the game's scripts/default_global_objectives.lua, which every level runs at its start with the game's
-- other objective scripts. The game's own file holds only comments, so no objective of the game's is lost.
BeginObjective("FallAtFifty")
	WAIT_GameStateValue("Player1", FLT_Descent, GreaterThan, 50)
	DO_SetGameStateValue("Player1", BLN_TriggerDeathByDeathPlane, true)
EndObjective()
```

An objective is a list of steps run in order: a `WAIT_` step waits until something is so, a `DO_` step does
something. This one waits until the rider is 50 metres down the course, then sets the flag a death plane sets: the
rider falls once (a flag set before the ride has started is dropped, so the wait is for the ride, not for time).
Check it with `ssx-assets mod check fall-at-fifty`, install it ([Installing Mods](Installing-Mods)) and ride any drop.

## Which scripts

```text
ssx-assets content ids --kind script
ssx-assets content export ssx:script/scripts/eventtype_race --out exported
```

The ids are `ssx:script/<path>` with the path below the game's data folder, in lower case, without `.lua`:

| Ids | What |
|---|---|
| `ssx:script/scripts/default_*`, `scripts/global_tutorial_objectives`, `scripts/stats/*` | every level's objectives, the stats, the badges' progress |
| `ssx:script/scripts/eventtype_*` | each event type's objectives (race, trick, survive, the Deadly Descents) |
| `ssx:script/scripts/<track>/…`, `scripts/tutorial*/…` | a drop's own objectives |
| `ssx:script/scripts/*_script`, `scripts/active_particle_*` | the controllers of the objects on the slopes |
| `ssx:script/scripts/init_badges`, `scripts/world_entity_*`, `scripts/default_scene` | the badges, the state sets and schemas, the scene |

`content export` writes the game's script from your own disc as a starting point. Your file replaces the whole
script, so keep what you do not change. The exported file itself may not be shipped: `mod check` and `mod pack`
refuse it, as they refuse every file of the disc.

The front end's scripts (`ssx:script/fe/lua/…`) are overridable too: see [The menus' own Lua](#the-menus-own-lua)
below.

## The sandbox

A game script from a package runs under limits; the game's own scripts use a small part of each.

| Limit | Value | The game's own scripts use at most |
|---|---|---|
| work in one run of a script from the game (each step of the script, and the work of the functions it calls) | 1 048 576 units | 12 820 |
| work of all the scripts of one batch (the scripts the game runs together, such as a level's objectives) | 4 194 304 units | 12 821 |
| memory of the script's Lua state | 16 MiB | 121 362 bytes |
| the file's size | 1 MiB | 123 307 bytes |
| game functions called in one batch | 65 536 | 2 783 |
| objectives in one batch, steps in one objective | 4 096 each | 281, 282 |
| `AND` / `OR` / `NOT` nested | 64 | 12 |
| conditions of the objects' controllers in one batch; tests in one; tests in all | 4 096; 256; 4 096 | 147; 6; ≤ 882 |
| sub-transitions nested | 16 | 2 |

The scripts have Lua 5.1's `string`, `table` and `math` libraries, `print`, `pcall`, `error` and the like; `os`,
`io`, `debug`, `load`, `loadstring`, `dofile`, `require`, `setfenv`, `getfenv`, `collectgarbage`, `coroutine` and
`string.dump` are not there. `math.random` starts from the same seed in every batch.

**A script that breaks a limit is refused.** No `pcall` can catch it. The game runs the batch again from its start
with its own script in the refused one's place, so nothing the refused script did is kept, and the log says which
package, which script and which limit:

```text
script: my-scripts's override of ssx:script/scripts/default_global_objectives broke its call work limit and is refused (the disc's script runs); the package's other script overrides are off from the next level
```

The package's other script overrides stay for the level that is running and are off from the next level on, until
the mods are mounted again (the next start of the game).

If the computer has no thread left for a batch (it is out of threads or memory), that batch runs the game's own
scripts and the log says `script: my-scripts's override of … did not run: no thread for its batch could be had (the
disc's script ran in that batch)`. Nothing is held against the package: the next batch runs its scripts again.

## Results and servers

The scripts decide the objectives, so an overridden script is simulation content: in single player it applies, and a
result ridden with it carries the session's sim content id like any mod that changes the ride. A server's own
resources may override scripts for its sessions; a player's own mods do so only on a server whose policy is
`client_mods = "any"` ([Client Mods on Servers](Client-Mods-on-Servers)).

## Checking and testing

`ssx-assets mod check <folder>` checks that the game has the script, that the file is UTF-8 within 1 MiB, that it
compiles, and runs it once alone under the limits as the game's batch would: a broken limit is an error, a script
error the game's own script does not have is a warning. With `--mod-dev <folder>` the game reads a changed script at
the next level start; one that does not compile keeps the last good version, one that breaks a limit is refused there
as in play.

## The menus' own Lua

The game's menus move between their screens by a statechart (`ssxgame.nav`), and the game runs that chart with Lua
scripts of its own: `ssx:script/fe/lua/nav/harelnav`, which makes the nav object, and the packages it requires
(`fe/lua/packages/nav`, `harel`, `hareltableparser`, `harelintrospection`, `cps`, `tableutil`, `remotetable`,
`serializer`). The port normally runs the chart with its own copy of that interpreter. When an enabled mod overrides
one of these nine scripts, the game runs the scripts themselves, with your file in the game's file's place, as the
console does.

A small example: the main menu's World Tour opens the Explore range instead. `harelnav.lua` of the mod:

```lua
require "nav"
require "remotetable"

local n = nav:new()
n.remote = remotetable:new("tool.pc", "UXNav")
n.remote:expose("nav", n)

local event = n.event
function n:event(done, e, data)
	if e == "go_to_campaignrange" then
		e = "go_to_explorerange"
	end
	return event(self, done, e, data)
end

return n
```

```toml
[override]
"ssx:script/fe/lua/nav/harelnav" = "lua/harelnav.lua"
```

The scripts have the game's front-end functions: `loadfile`, `dofile`, `loadjsonfile` (the menu chart, with your mods'
screens in it), `require` of the packages above, `luastopwatch`; `print` and `logtelemetry` do nothing, and
`luagametalk` sends and receives nothing. They read only these scripts and the chart.

The other eight front-end scripts (`json`, `lua2json`, `navtester`, `navpathfinder`, `harelpathfinding`,
`osdkeventhandler`, `adaptorenums`, `navmessages`) are not run by the menus. An override of one is accepted only when
an override in the same mod names it by a literal `require "…"`, `dofile "…"` or `loadfile "…"`.

**Limits.** The menus' Lua state lives as long as the game: 1 048 576 work units in one call from the game (an event,
an action's continuation), 16 MiB. A script error or a broken limit stops it: the log names the mod and its scripts,
those overrides are refused, and the game's own copy of the interpreter takes over from the last screen the scripts
rested on (an event under way then is run again). On the console the same error would end the game.

**Servers.** Front-end scripts are client code: they change your menus, not your rides. A server's resources may not
carry them (the server refuses such a package), and the Mods page marks a mod with them `Contains front-end Lua`.

**Checking.** `mod check` compiles each one (a syntax error names its file, line and column), applies the rule for the
eight, and starts the menus' nav with your scripts on the game's chart: an error or a broken limit there is an error.
`content export ssx:script/fe/lua/packages/nav` writes the game's file from your own disc as a starting point.

