# Mod Limits

Every package is treated as untrusted input: the game, the launcher and servers check it against these limits before
using it, and refuse it with the reason. The same limits apply to a mod, a map, a gamemode and a server resource.

## A package

| What | At most |
|---|---|
| one file | 512 MiB |
| the whole package | 2 GiB |
| files and folders | 65 536 |
| folder depth | 32 |
| a path | 512 bytes |
| `resource.toml` | 256 KiB |
| entries in `[add]`, `[override]`, `[patch]` | 16 384 each |
| patterns in a `[scripts]` or `[files]` list; names in `authors`, `require`, `request` | 1 024 |
| a data record or patch file (`.toml`) | 4 MiB |
| TOML nesting | 32 |

Names use `A-Z a-z 0-9 _ . + -` only. Links, devices, pipes, Windows reparse points, Windows device names (`con`,
`aux`, `nul`, `com1` …), a name ending in `.` and two spellings of one path (`Textures/` beside `textures/`) are
refused. Packages carry your own work, never the game's files.

## A `.zip`

Plain zip archives, stored or deflated, as any zip tool makes them. The package is at the archive's root or in its
only top folder.

| What | Refused |
|---|---|
| entries | more than 65 534 (65 535 marks a ZIP64 archive) |
| expansion | an entry above 1 MiB that expands more than 100 times |
| encryption, ZIP64, BZIP2, LZMA, Zstandard … | always |
| paths that leave the folder (`../`), absolute paths, drive letters, `\` | always |
| links, special files, a self-extractor's prefix, bytes between or after the entries, spanned archives | always |

## Files

| Kind | Limit |
|---|---|
| textures | a file 256 MiB; at most 4 096 × 4 096; 256 MiB decoded with its mip levels |
| models (`.glb`, `.gltf`) | a file 256 MiB; 4 194 304 vertices and as many triangles (all LODs and the collision); 8 LODs; 4 096 meshes, nodes, materials …; images at most 4 096 × 4 096 |
| the packages' objects placed on one track, together | 4 194 304 vertices and as many triangles |
| the terrain a level draws (an added event's drop, a layout's track) | 4 194 304 triangles at the game's refinement (the largest track the game ships draws 1 875 056) |
| fonts | a file 32 MiB; 65 535 glyphs; 16 384 characters mapped |
| strings | 16 384 a table; a key 128 bytes; a text 4 096 bytes and 64 lines |
| scripts | 256 files a side, 1 MiB each, 4 MiB in all ([Scripting Overview](Scripting-Overview)) |
| maps | see [Making a Map](Making-a-Map) |
| gamemodes | 256 maps |
| sounds | [Sounds](Sounds#replacing-a-sound) |
| music | [Adding Music](Adding-Music) |
| skies, lighting, post-FX, particles, shader hooks | [Skies, Lighting and Shaders](Skies-Lighting-and-Shaders) |
| riders, gear, boards | [Riders, Gear and Boards](Riders-Gear-and-Boards) |
| movies (WebM) | a file 512 MiB; 30 minutes; 1 920 × 1 080; 60 pictures a second ([Movies](Movies)) |
| Flash screens | a file 8 MiB; the sandbox's caps ([Screens, Strings and Fonts](Screens-Strings-and-Fonts#screens)) |
| menu flow (`.json`) | [Menu Flow](Menu-Flow) |
| clips | 60 s; 3 601 keys a track; a glTF file 64 MiB ([Animations and Tricks](Animations-and-Tricks)) |
| added tricks | 3 over all packages, one an input |
| added ranges, peaks, events | 32, 128 and 512 a package ([Adding Events](Adding-Events)) |
| run-time overrides (`content.override`) | 256 a package ([Player Files and Images](Player-Files-and-Images)) |
| render recipes | their textures count with `[override]`'s 16 384; a side 1 to 1 024; the cache 256 MiB ([Rendered Textures](Rendered-Textures)) |
| actions | 32 a package; 64 presses and releases waiting for one frame of the scripts ([Actions](Actions)) |
| front-end and HUD reads | 64 equipment and 64 HUD reads a frame a package; lists 8 192 ids, a HUD string 4 096 bytes, a HUD list 1 024 entries ([Front End and HUD Reads](Front-End-and-HUD-Reads)) |
| disc screens' anchors | 32 watched and 16 placements a package, 4 of them taking the wheel and drags ([Disc Screens from Scripts](Disc-Screens-from-Scripts)) |
| placed in the world | 64 effects, 4 lights, 64 models, 32 objects' looks a package; 128 effects, 8 lights and 256 models for all packages; 32 made a second ([Placing in the World](Placing-in-the-World)) |
| hint popups, movies on anchors | one popup queued or shown a package; one movie a package, two in all, 4 started a second ([Placing in the World](Placing-in-the-World)) |

## On a server

A server runs at most 256 resources with 65 536 files and 8 GiB in all, and refuses a resource with shaders or Flash
movies ([Server Resources](Server-Resources)). Players choose how much one server may make them download (2 GiB by
default).
