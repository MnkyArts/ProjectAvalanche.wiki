# Client Mods on Servers

Your own mods ([Installing Mods](Installing-Mods)) come with you to a server. The server decides what they may do
there, in its `server.toml`:

```toml
[mods]
client_mods = "presentation"   # presentation | any | none
client_scripts = true          # whether players' own mods run their scripts here
```

| `client_mods` | Your mods on that server |
|---|---|
| `presentation` (the default) | they change how the game looks and sounds; their changes to the ride, and to what you can see of the course, are switched off for the session |
| `any` | they stay as they are, their changes to the ride too: they change your own ride, and the server still checks every rider |
| `none` | all of them are switched off for the session |

The browser shows each server's choice in its details: "client mods: their looks only", "all" or "none", and
"their scripts: on" or "off".

## What changes the ride

These kinds change how the game plays, so `presentation` switches them off: `tuning`, `scoring`, `event`, `drop`,
`lighting`, `object`, `model`, `character`, `gear`, `board`, `anim`, `trick` and `ghost`, and overrides of the game's
own scripts ([Overriding Game Scripts](Overriding-Game-Scripts)). Everything else (textures,
sounds, music, skies, post-FX, particles, menus, strings, fonts, markers …) stays. For `lighting` only the fields the
ride reads are switched off (the sun's direction and offset, the night flag, the head lamp's scale); its looks stay.
See [Content IDs and Kinds](Content-IDs-and-Kinds).

## What changes what you see

Some looks decide what you can see of the course: the darkness of a night drop, a whiteout, the fog. A mod that
brightens the night or lifts the whiteout would show the course where the game hides it, so these changes count like
changes to the ride: `presentation` and `none` switch them off, `any` keeps them. They are:

- on the night presets and the presets the whiteouts and the survive fog switch to: a `lighting` preset's light,
  exposure, tone mapping, shadows, bloom, fog and aerial perspective
  ([Skies, Lighting and Shaders](Skies-Lighting-and-Shaders#lighting-presets-lightingtoml));
- a `postfx` preset's colour cube, shader hook, layer and the pulse goggles' grid;
- a `material`'s glow (`glowColour`, `glowEnable`, `glowIntensity`) and the shader hooks of the terrain and the
  objects, and a rider's hook that moves the rider's vertices (`vertex_offset`);
- a `camera` preset that moves where the chase camera is, where it looks or how wide it sees: its distances, heights,
  pitch, look-ahead, fields of view and planes ([Data Patches](Data-Patches#the-camera)).

The rest of these mods stays: a day preset's lighting, a post-FX preset's vignette and blur, a material's textures, the
sky's, the riders' (`surface` only), the mountains', the particles', the menus', the ghosts', the geotags', the
trails' and the globe's hooks, the camera's shake and sway. Alone,
everything is drawn; a result ridden with these changes is recorded as one ridden with mods that change the ride
([Installing Mods](Installing-Mods)).

## Level-2 mods

A mod with `api = 2` keeps its menus, music and views on a server. What changes the profile, the rules or a rider's
look refuses there (while `game.getState().session` is `true`): career writes, rule switches and run-time looks
([Mod Permissions](Mod-Permissions), [Client API Libraries](Client-API-Libraries)).

## What you see

Once the level shows the chat, a notice names the mods the server switched off (at most three names, then "N more").
With a mod `mydata` that patches the tuning, the scoring and an event, on a `presentation` server:

```text
This server switches your mods' simulation and view changes off: mydata
```

A mod that only changes what you see of the course (above) is named the same way.

Under `none` it reads "This server switches your mods off: …".

The notice comes again after the server's resources change during your session. When you leave, your mods are back
as they were.

## Why a join is refused

Before you join, the game works out every level the server runs with the server's resources, your mods' changes to
the ride left aside (under every choice: under `any` they still change your own ride once you are in), and compares
them with the server's. Your mods cause no refusal here. What does is another copy of the game whose files differ from
the server's, or the server's resources changing while you join. The join is then refused with the levels and where
each difference comes from (at most eight, then "and N more"), for example:

```text
could not join <server>: content differs from the server's: <level>: the disc files differ from the server's
could not join <server>: content differs from the server's: <level>: "<id>" differs (yours from the game's disc, patched by the server's resource <name>)
```

Join again once the server's resources have settled; a copy of the game other than the server's cannot join it.

## Scripts

- `client_scripts = true` lets your own mods' client scripts run on the server, as they do alone. `false` stops them
  for the session.
- While you join, the game reads the server's choice first. Your mods' scripts that already run go on, but they see
  nothing of the server (its riders, its content, its messages) and nothing they send reaches it. Then they see the
  session, or they stop with the server's reason (the script monitor, F9, shows it). A game started with a join
  starts them only once the server allows them. A server that sends no resource list states no choice: they stay
  stopped for that session. After the session they start again, once.
- The server's own client scripts (its resources') run in your game only if you allow them: **Options → Multiplayer
  → Servers' Scripts**.
- Either way scripts stay in their sandbox: they see only what the API gives and cannot change the ride
  ([Scripting Overview](Scripting-Overview)).

## For server owners

- `presentation` lets players keep their textures, boards' looks and sounds while everyone rides by the same rules.
- `any` lets players ride with their own changes to the ride (fun servers): each player's mods change only that
  player's ride, and the server's checks of riders still apply.
- `none` makes everyone see the game as the server's resources make it.
- What a server checks of riders does not depend on this setting: a modified game is still held to the server's
  checks.
