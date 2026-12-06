# Mod Permissions

A mod's scripts get the game, never the computer: no paths, no processes, no network, no native code, no other
package's data. Inside that boundary a client package at API level 2 has some abilities by default and can declare
four more in `resource.toml`. The player is **told** what a mod can do and is **never asked**: installing a mod is
the player's choice.

## What every client mod can do

At API level 2, without declaring anything: its own [menus](Native-Menus) and [settings page](Settings-Pages),
[music](Music-Player) and sounds, drawing over the screen, [3-D views](Model-Views), [generated images](Player-Files-and-Images#generated-images-imagenew),
[run-time overrides](Player-Files-and-Images#run-time-overrides-content) of its own files, [looks](Item-Looks) on the
worn items, the [game's screens](Disc-Screens-from-Scripts), and [values per profile](Player-Files-and-Images#values-per-profile-storagegetprofile).

At API level 1: music, sounds and drawing over the screen.

## What a mod declares

```toml
[permissions]
files = ["image", "audio", "movie"]   # the player's own files of these kinds
career = true                         # change the profile
rules = true                          # change the game's rules in single player
textures = true                       # read the pixels of textures
```

| Key | Type | Gives | Where |
|---|---|---|---|
| `files` | a list of `"image"`, `"audio"`, `"movie"`, each once | the `files` library for those kinds ([Player Files and Images](Player-Files-and-Images)) | single player |
| `career` | boolean | `career.set*`, `add*`, `grantItem`, `removeItem`, `equip`, `buy`, `sell`, `buyLevel`, the `items` library ([Career and Rules](Career-and-Rules), [Run-Time Items](Run-Time-Items)) | single player, in the menus |
| `rules` | boolean | `rules.set`, `rules.get` ([Career and Rules](Career-and-Rules#switching-rules-rules--true)) | single player |
| `textures` | boolean | `image.fromTexture` ([Item Looks](Item-Looks#reading-a-texture-imagefromtexture)) | anywhere |

All four need `api = 2`; at level 1 they are an error of `mod check` and of the install. A declared ability that
the package does not use does no harm, but the player is told about it all the same: declare only what you use.

**Absent, not refused.** A function your package did not declare does not exist in its scripts: `career.setCredits`
is `nil`, the `files` table is `nil`. Calling it is the usual Luau error `attempt to call a nil value`.

**Servers' resources never get them**, whatever they declare: joining a server asks the player nothing new.

`request` (the list of server functions a resource asks the server's admin for) is a separate thing and works as
before: [Script Permissions](Script-Permissions).

## What the player sees

The game builds one sentence from your declarations:

| You declare | The player reads |
|---|---|
| nothing (API level 2) | "Without asking, it has its own menus, music, sounds, drawing over the screen and changes to the look." |
| nothing (API level 1) | "Without asking, it has music, sounds and drawing over the screen." |
| `files = ["image", "movie"]` | "It also uses pictures and movies you give it." |
| `files = ["audio"]` | "It also uses songs and sounds you give it." |
| `career = true` | "It also can change your profile (credits, riders' XP and levels, items)." |
| `rules = true` | "It also can change the game's rules in single player (its runs are marked as modded)." |
| `textures = true` | "It also can read the pixels of the game's and other mods' textures." |

Several declarations are joined into one sentence: "It also uses pictures you give it, can change your profile
(credits, riders' XP and levels, items) and can change the game's rules in single player (its runs are marked as
modded)."

**Where.**

- The launcher's install prints it: "What it can do: …".
- The launcher's Mods page shows it for every package at all times.
- A package that arrived in the `Mods` folder another way (copied by hand), or whose update changed what it
  declares, gets a one-time notice on the Project Avalanche menu: "My Mod is active. Without asking, …". One press of
  OK dismisses it; the menu goes on behind it, and the game does not show it again for that declaration.

A package with no client scripts (only textures, sounds, data) has no sentence and no notice.

## Next

- [Resource Packages](Resource-Packages): every key of `resource.toml`.
- [Client API Libraries](Client-API-Libraries): which function needs which declaration.
