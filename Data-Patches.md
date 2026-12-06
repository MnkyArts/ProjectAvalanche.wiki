# Data Patches

The game's rules are data: the riders' physics and tricks (**tuning**), the scoring (**scoring**), each event's rules
and rivals (**event**) and where it is ridden (**drop**), the store's tables (**store**), the globe's peaks and ranges
(**peak**, **range**). A package changes them with a **patch**: a small TOML file that names only the fields it
changes. No script is needed.

## Records

Each record has an id; `ssx-assets content ids --kind <kind>` lists them:

| Kind | Ids | What | Class |
|---|---|---|---|
| `tuning` | `ssx:tuning/<class>/<name>` (220) | riders, tricks, the camera, the snow | simulation |
| `scoring` | `ssx:scoring/<class>/<name>` (21) | points, combos, multipliers | simulation |
| `event` | `ssx:event/<name>` (265) | an event's rules, rivals, medals, rewards, texts | mostly simulation |
| `drop` | `ssx:drop/<name>` (265) | the level, the drop type | simulation |
| `store` | `ssx:store/info`, `ssx:store/template/<name>` (56) | levels, prices, rarities, the item templates | presentation |
| `peak`, `range` | `ssx:peak/<name>` (38), `ssx:range/<name>` (11) | the globe's places | presentation |

To see a record whole, with each field's type, range and class:

```text
ssx-assets content export ssx:tuning/characterpropertiesasset/cp_max --out exported
```

The export is for you to read; ship only your patch.

## `[patch]`, `[override]` and `[add]`

```toml
[patch]
"ssx:tuning/characterpropertiesasset/cp_max" = "data/tuck.toml"
```

| Entry | The file holds | Use |
|---|---|---|
| `[patch]` | any fields of the record | change a few values; several packages can patch one record |
| `[override]` | the whole record | replace it; the winner of the [load order](Load-Order-and-Priorities) takes all |
| `[add]` | a whole new record | new `event` + `drop`, `peak` and `range` ([Adding Events](Adding-Events)); tuning, scoring and the store's records are changed, never added |

How patches combine: fields are set one by one; a **list is replaced whole** (name every element); a **table is
merged** field by field (so `[rivals.1] score = …` changes one rival's score and keeps the rest). Patches of several
packages apply in the load order, and after all of them the record is checked whole again: two patches that are each
fine cannot together leave a record out of range.

**Field names** are the game's own (`TuckedVelocityMultiplier`) where it has them, else the key as written in the
export (`0x06671ad9`). An unknown name is an error that suggests the nearest known one.

## Checks and ranges

`mod check` checks every field against the record's schema and names the file, line and column of each problem:

- every number finite (`nan`, `inf` refused) and within its range; a 32-bit field must fit one (`1e39` does not);
- integers within their range or one of the values the game uses there;
- texts within their length, no control characters; ids of the right kind;
- the rules no single field states (the two jump records keep equal values: change both alike).

The ranges come from the game: a tuning or scoring number may go from a quarter of the smallest to four times the
largest value the game uses for that field, keeping its sign (a value that is never zero stays non-zero); an integer
is one of the game's own values; a list at most twice the longest. The export prints each field's range.

At load the game checks the same, and checks that the riders' physics still reads the patched records. A record that
fails keeps the game's, with the reason in the log (here `tuck.toml` with `TuckedVelocityMultiplier = 9.0`):

```text
content: ssx:tuning/characterpropertiesasset/cp_max not used (TuckedVelocityMultiplier: 9 is out of range: a number 0.2875 … 4.6); the disc's asset is
```

`ssx-assets content sim-id <track> all` loads your enabled mods the way the game does and prints the same lines
without starting the game ([Mod Tools](Mod-Tools)).

## Simulation and servers

Tuning, scoring, drops and an event's rules change the ride itself (**simulation**); the store, peaks and ranges and an
event's texts and pictures only change what you see (**presentation**).

- In single player every patch applies. A result ridden with simulation patches carries the session's **sim content
  id**, which differs from the game's own (`ssx-assets content sim-id <track> <drop>` prints it).
- On a server, the server's policy decides: `[mods] client_mods = "presentation"` (the default) switches simulation
  patches off for its sessions, `"none"` all client mods ([Client Mods on Servers](Client-Mods-on-Servers)).
- With `--mod-dev`, a changed record takes effect at the next ride: a ride reads its rules once, when it starts.

## Example: faster tucks, longer combos, nearer medals, a better sell price

`ssx-assets mod new my-data --template data` makes the first three patches (and a README); the store patch is added
by hand.

```text
data-patch/
  resource.toml
  data/tuck.toml
  data/combo.toml
  data/medals.toml
  store/info.toml
```

<!-- file: data-patch/resource.toml -->
```toml
[resource]
name = "data-patch"
version = "1.0.0"
title = "Data Patch"
authors = ["Your Name"]
description = "Faster tucks, longer combos, nearer medal distances on Headshot and a better sell price."
api = 1
type = "mod"

# A patch names only the fields it changes. Tuning, scoring, events and drops are changed, never added.
[patch]
"ssx:tuning/characterpropertiesasset/cp_max" = "data/tuck.toml"
"ssx:scoring/scoringsceneopasset/scoringsceneop" = "data/combo.toml"
"ssx:event/exp_antarctica_craddock_drop_7_survive" = "data/medals.toml"
"ssx:store/info" = "store/info.toml"
```

<!-- file: data-patch/data/tuck.toml -->
```toml
# A patch of ssx:tuning/characterpropertiesasset/cp_max: the riders' properties at the top of their stats (each
# rider's value lies between CP_Min's and CP_Max's by the rider's stat). Simulation: a ride with it is not the base
# game's, and a server's sim content id tells.
# The disc's value is 1.15 (`ssx-assets content export ssx:tuning/characterpropertiesasset/cp_max` shows every field
# with its type and range).
TuckedVelocityMultiplier = 1.25
```

<!-- file: data-patch/data/combo.toml -->
```toml
# A patch of ssx:scoring/scoringsceneopasset/scoringsceneop: the scoring's rules. TrickComboLinkTime is how long (in
# ticks, 60 a second) a landed trick waits for the next one to join the combo; the disc's is 240.
TrickComboLinkTime = 300
```

<!-- file: data-patch/data/medals.toml -->
```toml
# A patch of an event's rivals: `ghostdb.csv`'s rows of this ui_drop, by their row (0 first). `score` is the
# rival's value: the time in milliseconds on a race, the points on a trick event, the distance descended in
# millimetres on a survive event. Mount Craddock's "Headshot" is a survive event: the run's descent is ranked against
# the three scores (beat one for bronze, two for silver, all three for gold), and the drop screen's medal targets show
# them. The disc's are 3620851 (row 0, silver), 2068391 (row 1, bronze) and 5382051 (row 2, gold); these put the
# medals at 1 km, 250 m and 2.5 km, so a run that ends early still earns bronze. Only the rows and columns named here
# change; `ssx-assets content export ssx:event/exp_antarctica_craddock_drop_7_survive` shows the event whole.
[rivals.0]
score = 1000000

[rivals.1]
score = 250000

[rivals.2]
score = 2500000
```

<!-- file: data-patch/store/info.toml -->
```toml
# A patch of ssx:store/info, the store's tables. Fields are named by their keys where the game has no name for them;
# `ssx-assets content export ssx:store/info` shows every field with what it is, its type and its range.
# The sell price in percent of the cost (the game's: 22).
0x06671ad9 = 50
```

**What you see.** Riders at the top of their stats tuck faster; tricks link into a combo for 5 seconds instead of 4;
on Mount Craddock's Headshot (Antarctica) the drop screen's medal targets read 250 m, 1 km and 2.5 km; the store buys
items back at half their price. The game's log names each patch when it is used: the event and the store at the
start, the tuning and the scoring when a ride loads (here a ride on Headshot):

```text
content: ssx:event/exp_antarctica_craddock_drop_7_survive: from ssx, patched by data-patch
content: ssx:store/info: 0x06671ad9 from ssx, patched by data-patch
content: the session's sim content id ac0456667aac53b7bfb21631bdefbf2222954340c22c45348c981af920be0eab (508 rows)
content: ssx:scoring/scoringsceneopasset/scoringsceneop: from ssx, patched by data-patch
content: ssx:tuning/characterpropertiesasset/cp_max: from ssx, patched by data-patch
```

`ssx-assets mod check data-patch` prints:

```text
check: 0 errors, 0 warnings, 0 notes; 5 files compared with the disc's and the exports' hashes (0 below 64 bytes not compared)
```

### Variations

- **Rarer items in the store:** the rarity weights are a list of five (out of 1 000): name all five, e.g.
  `0x98af33f3 = [100, 0, 400, 300, 200]` in `store/info.toml`.
- **An item template's price:** patch `ssx:store/template/<name>` (each template's fields are in its export).
- **One rival slower:** `[rivals.1] score = …` on a race event is that rival's time in milliseconds.
- **Everything at once:** `[override]` with an exported record edited whole.

## Next

- [Adding Events](Adding-Events): events, peaks and ranges of your own.
- [Run-Time Items](Run-Time-Items): items made by a script, rolled with the store's templates.
- [Resource Packages](Resource-Packages).
