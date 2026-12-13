# What Mods Cannot Do Yet

These are planned and not in this version. A package that tries them gets an error or nothing happens; nothing
here is a hidden switch.

| Not yet | What works today |
|---|---|
| **Moving the camera** from a script (its position, angle, a camera of your own in a ride) | `setCameraTarget` follows another rider; `fadeCamera` fades the screen ([Client Script API](Client-Script-API)); the game's camera presets (distance, pitch, FOV, shake…) change with a package's records ([Data Patches](Data-Patches#the-camera)) |
| **Replacing a whole track of the game** | add your own [maps](Making-a-Map), [gamemodes](Making-a-Gamemode) and [events](Adding-Events); change the terrain a drop is built of ([Riding the Intimidator](Riding-the-Intimidator), [Data Patches](Data-Patches#a-drops-ground)); patch the game's records ([Data Patches](Data-Patches)); replace its objective and controller scripts ([Overriding Game Scripts](Overriding-Game-Scripts)) |
| **Props with collision** placed by a script while a level runs | effects, lights, models without collision and the level objects' looks ([Placing in the World](Placing-in-the-World)); a map's own props ([Making a Map](Making-a-Map)) |
| **Orders that ride for the player** from a script (steer the rider, make it jump or trick) | read the rider with `getRiderState` ([Client Script API](Client-Script-API)); a server script places a rider, restarts its ride, freezes it or gives it another rider ([Server Script API](Server-Script-API#riders-rounds-and-instances-orders)) |
| **Starting an event from a script** | `startCountdown` starts a server round now ([Server Script API](Server-Script-API#riders-rounds-and-instances-orders)); a gamemode runs its rounds ([Making a Gamemode](Making-a-Gamemode)); added events start from the globe ([Adding Events](Adding-Events)) |

If your mod needs one of these, say so on the project's issue tracker with what you want to make: it helps decide
what comes first.
