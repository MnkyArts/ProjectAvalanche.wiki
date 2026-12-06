# What Mods Cannot Do Yet

These are planned and not in this version. A package that tries them gets an error or nothing happens; nothing
here is a hidden switch.

| Not yet | What works today |
|---|---|
| **Moving the camera** from a script (its position, angle, a camera of your own in a ride) | `setCameraTarget` follows another rider; `fadeCamera` fades the screen ([Client Script API](Client-Script-API)) |
| **Replacing the game's own Lua** (its objective and controller scripts) or a whole track of the game | add your own [maps](Making-a-Map), [gamemodes](Making-a-Gamemode) and [events](Adding-Events); patch the game's records ([Data Patches](Data-Patches)) |
| **Orders to the player's own rider** from a script (steer it, make it jump or trick), and the second set of server functions | read the rider with `getRiderState`; a server's gamemode runs its rounds ([Server Script API](Server-Script-API)) |
| **Shader hooks for the terrain, the distant mountains, particles, post-processing and the menus' drawing** | hooks for objects and skies ([Skies, Lighting and Shaders](Skies-Lighting-and-Shaders)) and for the riders' worn items (the `hook` of a [look](Item-Looks)) |

If your mod needs one of these, say so on the project's issue tracker with what you want to make: it helps decide
what comes first.
