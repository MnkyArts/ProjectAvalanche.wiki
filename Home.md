# Project Avalanche Wiki

Project Avalanche is a native PC version of SSX (2012), played from your own copy of the game: the launcher reads
your disc image once and the game runs from that. This wiki is for people who host servers, write scripts and make
mods.

## Servers

| Page | What |
|---|---|
| [Hosting a Server](Hosting-a-Server) | the dedicated server: downloads, setup from your disc, the first start |
| [Server Configuration](Server-Configuration) | every `server.toml` key |
| [Ports and Firewalls](Ports-and-Firewalls) | the ports, firewall rules, port mapping |
| [Server Console](Server-Console) | the console's commands |
| [Operators and Remote Console](Operators-and-Remote-Console) | operator keys and `rcon` |
| [Access Control List](Access-Control-List) | who may do what |
| [Bans and Mutes](Bans-and-Mutes) | keeping players out or quiet |
| [The Server List](The-Server-List) | the project's public list, heartbeats, its blocklist |
| [Query and LAN Discovery](Query-and-LAN-Discovery) | the browser's ping and the LAN tab |
| [Server Resources](Server-Resources) | running packages and scripts on a server |
| [Blocklists](Blocklists) | refusing resource files |
| [Maps and Gamemodes on a Server](Maps-and-Gamemodes-on-a-Server) | custom maps and rules |
| [Logs and Metrics](Logs-and-Metrics) | the log, `/info`, Prometheus metrics |
| [Running as a Service](Running-as-a-Service) | systemd and Windows services |
| [Running in Docker](Running-in-Docker) | the container |
| [Joining a Server](Joining-a-Server) | what players see |

## Scripting

| Page | What |
|---|---|
| [Resource Packages](Resource-Packages) | `resource.toml`, every field |
| [Content IDs and Kinds](Content-IDs-and-Kinds) | naming the game's content |
| [Scripting Overview](Scripting-Overview) | Luau, the sandbox, budgets and limits |
| [Server Script API](Server-Script-API) | every server function |
| [Client Script API](Client-Script-API) | every client function |
| [Events and Messages](Events-and-Messages) | events, the server–client channel, element data, exports |
| [Script Permissions](Script-Permissions) | the rights scripts need |
| [Script Examples](Script-Examples) | complete, tested examples |

## Modding

New to modding? Start with [Making a Mod](Making-a-Mod): a first mod from `mod new` to the `.zip`, in eight steps.

| Page | What |
|---|---|
| [Making a Mod](Making-a-Mod) | your first mod: a board design and a trick counter, checked and packed |
| [Mod Tools](Mod-Tools) | `ssx-assets`: `mod new`, `mod check`, `mod pack`, `content ids`, `content export` |
| [Installing Mods](Installing-Mods) | the launcher's CONTENT page, Mods |
| [Load Order and Priorities](Load-Order-and-Priorities) | which mod wins |
| [Mod Cookbook](Mod-Cookbook) | short recipes |
| [Mod Troubleshooting](Mod-Troubleshooting) | every `mod check` finding, and the logs |

### Content

| Page | What |
|---|---|
| [Textures and Models](Textures-and-Models) | pictures, glTF models, materials, game objects |
| [Riders, Gear and Boards](Riders-Gear-and-Boards) | new looks, new riders, gear and boards for the store |
| [Skies, Lighting and Shaders](Skies-Lighting-and-Shaders) | skies, lighting and post-processing presets, particles, shader hooks |
| [Sounds](Sounds) | the game's sounds replaced, sounds of your own |
| [Adding Music](Adding-Music) | your own songs, the menu and Deadly Descent music |
| [Movies](Movies) | WebM movies, the backdrop behind the globe |
| [Screens, Strings and Fonts](Screens-Strings-and-Fonts) | Flash screens, translations, fonts |
| [Menu Flow](Menu-Flow) | screens of your own and where the menus lead |
| [Data Patches](Data-Patches) | physics, scoring, events and the store as data |
| [Camera](Data-Patches#the-camera) | the chase camera's distance, height, pitch and fields of view as data; scripts: `setCameraTarget`, `fadeCamera` ([Client Script API](Client-Script-API#sound-music-camera-messages)) |
| [Overriding Game Scripts](Overriding-Game-Scripts) | the game's own Lua: objectives, controllers, badges |
| [Adding Events](Adding-Events) | ranges, peaks and events of your own |
| [Riding the Intimidator](Riding-the-Intimidator) | a whole package: the game's hidden track given its ground, a race on it and your own run as its rival |
| [Animations and Tricks](Animations-and-Tricks) | the riders' clips, new grabs |
| [Making a Map](Making-a-Map) | courses of your own |
| [Making a Gamemode](Making-a-Gamemode) | rules and medals for maps |

### Mod scripts (API level 2)

| Page | What |
|---|---|
| [Client API Libraries](Client-API-Libraries) | every level-2 library and event |
| [Luau Definitions](Luau-Definitions) | the definitions files for luau-lsp |
| [Mod Permissions](Mod-Permissions) | what a mod declares and what the player is told |
| [Settings Pages](Settings-Pages) | a settings page without a script |
| [Native Menus](Native-Menus) | menus of your own, from a script |
| [Actions](Actions) | your own controls in a ride, on keys and pad buttons the player picks |
| [Music Player](Music-Player) | playing songs from a script |
| [Career and Rules](Career-and-Rules) | credits, levels, items, the rules |
| [Player Files and Images](Player-Files-and-Images) | the player's own pictures and movies, images made by a script |
| [Model Views](Model-Views) | 3-D riders and models in a menu |
| [Rendered Textures](Rendered-Textures) | a texture replaced by a picture the game renders and keeps: every equipment icon from its model |
| [Run-Time Items](Run-Time-Items) | boards and suits a script makes |
| [Item Looks](Item-Looks) | colours, finishes and glows on what a rider wears |
| [Front End and HUD Reads](Front-End-and-HUD-Reads) | the equipment screen, the loadouts, the HUD's values and the running trick |
| [Disc Screens from Scripts](Disc-Screens-from-Scripts) | drawing on the game's own screens |
| [Placing in the World](Placing-in-the-World) | effects, lights, models without collision, the objects' looks and the hint popup in a running level |
| [Hidden Game Screens](Hidden-Game-Screens) | QuickTrack, the awards and the error screens, opened by a mod |

### Mods and servers

| Page | What |
|---|---|
| [Client Mods on Servers](Client-Mods-on-Servers) | what servers let your mods do |
| [Mod Limits](Mod-Limits) | every limit a package must keep |
| [Not Yet](Not-Yet) | what mods cannot do in this version |

Game data never comes from this wiki or the project: everything is read from your own disc image.
