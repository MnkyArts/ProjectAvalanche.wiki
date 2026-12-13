# Mod Tools

The mod tools make, check, pack and install packages, list the game's content ids, and export a piece of your own
copy of the game as a starting point. They are one command-line program, `ssx-assets`, with three helpers beside it:
`ssx-script-check` for scripts, `ssx-map-check` for maps and `ssx-shader-check` for shaders.

All four are in the game's download, beside the launcher; keep them together, as `ssx-assets` runs the helpers from
its own folder (and, to check a movie, the game's movie decoder `avalanche-movie` beside them). They have no window:
open a terminal in that folder and run them there.

```text
.\ssx-assets.exe --help        (Windows)
./ssx-assets --help             (Linux)
```

The pages write `ssx-assets` for either.

## Before you start

- **The game data.** `mod check`, `content ids` and `content export` read your copy of the game, the folder the
  launcher's setup made, and find it as the launcher does: the folder you chose in the launcher, else `GameData` in
  your Project Avalanche folder (`%LOCALAPPDATA%\Project Avalanche\GameData` on Windows,
  `~/.local/share/project-avalanche/GameData` on Linux). `--data` names another:

  ```text
  ssx-assets mod check my-mod --data "D:\Games\SSX data"
  ```

- **The Project Avalanche folder** is where `mod install` installs (`Mods/`) and where `content export` records what
  it exported. The tools find it as the game does; set `PROJECT_AVALANCHE_HOME` to use another.

## `content ids`: what you can replace

```text
ssx-assets content ids [--kind KIND] [--grep TEXT] [--data DIR] [--dlc DIR] [--out FILE]
```

Lists the game's content ids, one per line: `id`, kind and where it comes from, separated by tabs.

```text
ssx-assets content ids --kind texture --grep board_b0
```

```text
id	kind	source
ssx:texture/character/textures/custom_0000_board_b0_diffuse	texture	cache8/data/xenon/gameexplorer/character/textures/custom_0000_board_b0_diffuse.xpr
ssx:texture/character/textures/custom_0001_board_b0_diffuse	texture	cache8/data/xenon/gameexplorer/character/textures/custom_0001_board_b0_diffuse.xpr
ssx:texture/character/textures/custom_0002_board_b0_diffuse	texture	cache8/data/xenon/gameexplorer/character/textures/custom_0002_board_b0_diffuse.xpr
…
ssx:texture/character/textures/custom_0078_board_b0_diffuse	texture	cache8/data/xenon/gameexplorer/character/textures/custom_0078_board_b0_diffuse.xpr
```

79 ids in all. The count, the time and the ids per kind go to the error stream, so `--out FILE` or a pipe gets only
the table; `--detail` adds how each part of the game was read.

**DLC.** The DLC packages in your Project Avalanche folder's `DLC` folder (the one the game reads) are mounted as the
game mounts them; `--dlc DIR` names another folder (an empty one lists the disc alone). With the two DLC mountains
installed the list holds their tracks (`ssx:track/japan1101`, `ssx:track/rockies0706`) and the models, textures and
records their packages bring.

## `content export`: a starting point

```text
ssx-assets content export <id> [--out DIR] [--data DIR] [--dlc DIR] [--blocks]
ssx-assets content export ssx:character/<rider> --wear <gear or board id>,… [--clips <anim id>,…]
```

Writes one piece of your copy of the game in an open format, for your own work:

| Kind | Files |
|---|---|
| `texture` | a PNG (a DDS for normal maps and cube maps, or with `--blocks` the GPU blocks as they are) |
| `model` | a `.glb` with the materials the game's objects draw it with, and their `material.toml`s |
| `object` | a `.glb`, `object.toml` and its `material.toml`s |
| `material` | `material.toml` |
| `lighting`, `postfx` | `lighting.toml`; `postfx.toml` and its colour cube as a PNG strip |
| `particles` | `particles.toml` |
| `sound` | the sound's samples (WAV) and `sounds.toml` |
| `music` | a WAV and `music.toml` |
| `ui` | the screen's movie (`.gfx`) |
| `string` | the strings of an id prefix (`ssx:string/txt_main_menu`) as `strings/<language>.toml` |
| `tuning`, `scoring`, `camera`, `event`, `drop`, `peak`, `range`, `store` | `<kind>/<path>.toml` with each field's type and range |
| `anim` | a `.glb` and `anim.toml` |
| `character`, `gear`, `board` | the rider (or the item on its rider) as one skinned `.glb` on the whole skeleton, `character.toml` (the record and which `material.toml` each glTF material is), the `material.toml`s, and `weights.toml`: per part the joints it uses, its vertices by number of influences, the vertices whose weights do not sum to 1. With `--wear` the rider dressed in the disc's gear and boards as a ride dresses the player (an item of another rider takes this rider's look of it, a jacket brings its pants), and `outfit.toml` (the items, the looks, each part with its material id); `--clips` adds body animations to the same file (at most 8) |
| `track` | two glTF files, `<name>.glb` (the terrain as the game draws it near the rider, the trigger volumes, the start slots) and `<name>.objects.glb` (every placed object), in one frame, and `<name>.toml` (the drops, events, objects, volumes, materials and lighting by id; the same summary `track-objects` prints), plus a `material.toml` per material. Every track is split the same way, so each file stays within what the model reader takes |
| `script` | one of the game's own Lua scripts, `<name>.lua` (not the front end's) |

**Exports are for you, not for sharing.** Every exported file is recorded in your Project Avalanche folder's
`exports.tsv`, and `mod check`, `mod pack` and the install refuse a package that contains one, or any file of the
game. Paint over an exported texture as a guide, then ship your own picture.

## `content sim-id`: what your mods change in a ride

```text
ssx-assets content sim-id <track> <drop> [--data DIR] [--policy any|presentation|none] [--no-mods] [--rows]
```

Loads the mods you switched on in the launcher the way the game does, and prints the **sim content id** of a ride on
`<drop>` of `<track>` (`all` for every drop of the track): the fingerprint a server compares to know two riders ride
the same rules. Lines starting with `content:` say which records your mods patch and which the game refuses, with the
reason ([Data Patches](Data-Patches)). `--no-mods` prints the base game's id; `--policy` applies a server's rule on
client mods ([Client Mods on Servers](Client-Mods-on-Servers)); `--rows` lists every input with its layer. Changes to
what a player sees of the course (a night's or a whiteout's lighting, a post-FX cube or hook, a material's glow:
[Client Mods on Servers](Client-Mods-on-Servers#what-changes-what-you-see)) are rows of class `view`.

With the [Data Patches](Data-Patches) example switched on, and without mods:

```text
ssx-assets content sim-id alps0101 exp_alps_vorassay_drop_1
mounted data-patch
51a68a87b389851783f69327f5e9a60aff80807259c0e69d5aedaf7b684376c7	alps0101	exp_alps_vorassay_drop_1	policy Any	506 rows
1 drops
content: ssx:event/exp_antarctica_craddock_drop_7_survive: from ssx, patched by data-patch

ssx-assets content sim-id alps0101 exp_alps_vorassay_drop_1 --no-mods
9bfd5a60f30d63b8715d304e03210e82955375fb0b87c77415c18fd40ede4648	alps0101	exp_alps_vorassay_drop_1	policy Any	504 rows
1 drops
```

The ids differ: the tuck and combo patches change every ride.

## `mod new`: a package to start from

```text
ssx-assets mod new <name> [--template TEMPLATE] [--out DIR] [--data DIR] [--drop DROP]
ssx-assets mod new --list [--format human|json]
```

Makes `<out>/<name>/` with a commented `resource.toml` and the template's files. The name is the package's
namespace: lower case `a-z`, `0-9`, `_`, `.`, `-`, not `ssx` or `ava`.

| Template | What it makes | Page |
|---|---|---|
| `texture-pack` (default) | an empty `[override]` and `textures/textures.toml` | [Textures and Models](Textures-and-Models) |
| `prop` | an object of your own placed on a track | [Textures and Models](Textures-and-Models) |
| `sky`, `lighting` | a sky; a lighting preset | [Skies, Lighting and Shaders](Skies-Lighting-and-Shaders) |
| `shader` | a shader hook | [Skies, Lighting and Shaders](Skies-Lighting-and-Shaders) |
| `sound`, `music` | a sound; a song with a playlist entry | [Sounds](Sounds), [Adding Music](Adding-Music) |
| `character`, `gear`, `board` | a rider, a piece of gear, a board on the riders' skeleton (needs `--data`) | [Riders, Gear and Boards](Riders-Gear-and-Boards) |
| `ui`, `strings`, `font` | a replaced main menu; string tables; a font | [Screens, Strings and Fonts](Screens-Strings-and-Fonts) |
| `movie` | a movie in place of the boot movie (needs FFmpeg) | [Movies](Movies) |
| `script` | a client script (`client/init.luau`) with a gate course and the API's definitions | [Scripting Overview](Scripting-Overview) |
| `menu` | a client script at API level 2: a menu page of its own, its settings on the Mods page, an action the player binds, the speed over the ride, and the level-2 definitions | [Native Menus](Native-Menus), [Actions](Actions) |
| `data` | a tuning, a scoring and an event patch | [Data Patches](Data-Patches) |
| `game-script` | an override of one of the game's own Lua scripts: an objective of its own in every level (the rider falls once, 50 m down the course) | [Overriding Game Scripts](Overriding-Game-Scripts) |
| `map`, `layout`, `gamemode` | a map; a layout on a game drop (`--drop`); a gamemode | [Making a Map](Making-a-Map), [Making a Gamemode](Making-a-Gamemode) |
| `anim`, `trick` | a clip of the riders' body; an added trick | [Animations and Tricks](Animations-and-Tricks) |
| `scoreboard` | a server resource with client and server scripts | [Server Resources](Server-Resources) |

The templates but `menu` start at API level 1; set `api = 2` to use the level-2 libraries
([Client API Libraries](Client-API-Libraries)), then `mod defs` writes the level-2 definitions.

`mod new --list` lists the templates this version has, in order, with what each makes and what it needs (`--data`,
`--drop`, a program such as `ffmpeg`), and makes nothing. With `--format json` the list is one JSON document for a
program that offers the templates (an editor, a modding studio):

```json
{
  "default": "texture-pack",
  "templates": [
    {"data": false, "description": "Texture overrides.", "drop": false, "name": "texture-pack", "programs": []},
    …
    {"data": false, "description": "A movie of the template's own (a test card and a tone, encoded by FFmpeg:
     libaom-av1, libvorbis) in place of the boot movie.", "drop": false, "name": "movie", "programs": ["ffmpeg"]},
    …
    {"data": true, "description": "A layout on a disc drop (--drop): the drop's start slots as the map's spawns, its
     world kept.", "drop": true, "name": "layout", "programs": []},
    …
  ],
  "version": 1
}
```

(three of the 29 templates, each on one line here; the tool writes one key a line). `data`: the template reads your game data (`--data`, else the folder the launcher set
up); `drop`: it needs `--drop`; `programs`: what it runs while it makes the package. The command's own choices come
from the same list, so a template the list shows is one `--template` takes.

## `mod check`: before you share

```text
ssx-assets mod check <folder or .zip> [--data DIR] [--with DIR]... [--max-texture-side N]
    [--script-check FILE] [--map-check FILE] [--shader-check FILE] [--format human|json]
```

Checks everything the game will check, and more:

- `resource.toml`: every key known, every value in its range;
- every file an entry names: present, its extension one of its kind's, decoded as the game decodes it, within the
  [limits](Mod-Limits);
- every id against the game's and the packages you require (`--with` adds one that is not installed);
- every texture that replaces one of the game's against each place the game uses it, as
  [`texture check`](#texture-check-will-the-game-take-my-texture) does: an error when every use refuses your file, a
  warning per use that refuses it when others take it;
- no file of the game and no exported file (compared by their hashes);
- scripts compiled and their `require`s resolved, and a `bindKey` / `unbindKey` of a key scripts may not bind
  reported (`ssx-script-check`);
- each map loaded under each of its modes, as a ride and as a server would (`ssx-map-check`);
- shader hooks composed and validated (`ssx-shader-check`).

The helpers are found beside `ssx-assets`; without one, its check is skipped with a note. `--max-texture-side` checks
against a smaller texture cap than the game's 4 096.

Each finding is one line, then a summary; the exit code is 1 when there is an error:

```text
<file>:<line>:<column>: error|warning|note: <message>
check: <n> errors, <n> warnings, <n> notes; <n> files compared with the disc's and the exports' hashes (<n> below <n> bytes not compared)
```

Every finding and what to do about it: [Mod Troubleshooting](Mod-Troubleshooting).

For a program that runs the check (an editor, a build script), `--format json` writes the same findings as one JSON
document instead of the lines; the exit code is the same. The `prop` template with its material misspelled:

```json
{
  "compared": {"files": 5, "min_bytes": 64, "short": 0},
  "counts": {"error": 1, "note": 1, "warning": 0},
  "findings": [
    {"column": 0, "file": "models/prop.glb", "id": "my-mod:model/prop", "line": 0,
     "message": "LOD 0: 1 parts, 24 vertices, 12 triangles; collision 12 triangles in 1 clusters", "severity": "note"},
    {"column": 11, "file": "objects/prop.toml", "id": "my-mod:object/prop", "line": 16,
     "message": "material my-mod:material/prob: this package's [add] has no such id", "severity": "error"}
  ],
  "package": "my-mod",
  "version": 1
}
```

`file` is relative to the package (empty: the package as a whole), `line` and `column` start at 1 (0: no position),
`message` is the line's text, and `id` names the content the finding belongs to (`null` when it is about the package
as a whole). The findings come in the same order as the lines. `version` changes only when a key changes meaning or
goes away.

**Checking the `.zip` you share.** Give `mod check` the archive `mod pack` made (or any `.zip` of a package) and it
reads it as `mod install` will: the same limits, the package at the archive's root or in its one top folder, and the
content index (`package-index.tsv`) compared with every file. Then every check runs on what is inside, and each
finding names its path inside the archive. The `prop` package packed, then its `objects/prop.toml` changed inside
the archive (its material misspelled):

```text
my-mod changed.zip/models/prop.glb: note: LOD 0: 1 parts, 24 vertices, 12 triangles; collision 12 triangles in 1 clusters
my-mod changed.zip/objects/prop.toml: error: its size or BLAKE3 differs from package-index.tsv's
my-mod changed.zip/objects/prop.toml:16:11: error: material my-mod:material/prob: this package's [add] has no such id
archive: 5 files, 7298 bytes at its root; content index: differs
check: 2 errors, 0 warnings, 1 notes; 5 files compared with the disc's and the exports' hashes (0 below 64 bytes not compared)
```

A file that changed after packing, or that the index does not list, is an error at that file; an archive without an
index gets a note (it still installs). With `--format json` the document has an `archive` object: `prefix` (the
folder the package sits in inside the archive, `""` at its root), `index` (`absent`, `matches` or `differs`), `files`
and `bytes`; it is `null` for a folder.

## `mod tree`: what the game reads of your package

```text
ssx-assets mod tree <folder or .zip> [the check's options] [--format human|json]
```

Lists every file and folder of the package as the game reads it: what each file is read as, the id it is the file
of, and what names it — a line of `resource.toml`, a record (a `.gltf`'s buffers, a sound's audio, a map's scene), a
pattern such as `[scripts] client`, or a rule of the format (`resource.toml` itself, `textures.toml`,
`strings/<language>.toml`, a `README`). A file nothing names says so: the game never reads it. A link is listed as
a link, and a name a package cannot use, a file over the size cap or a name in two spellings as refused, each with the
reason. The package is checked as `mod check` checks it, and the exit code is the check's. The `.zip` from the
`mod check` example above, whose `objects/prop.toml` changed after packing:

```text
materials [folder]
materials/prop.toml [file] material my-mod:material/prop (entry resource.toml:21), 1230 bytes
models [folder]
models/prop.glb [file] model my-mod:model/prop (entry resource.toml:19), 2732 bytes
objects [folder]
objects/prop.toml [file] object my-mod:object/prop (entry resource.toml:23), 1392 bytes: its size or BLAKE3 differs from package-index.tsv's
package-index.tsv [file] index (rule), 457 bytes
resource.toml [file] manifest (rule), 1614 bytes
textures [folder]
textures/textures.toml [file] texture-settings (rule), 330 bytes
archive: 5 files, 7298 bytes at its root; content index: differs
check: 2 errors, 0 warnings, 1 notes; 5 files compared with the disc's and the exports' hashes (0 below 64 bytes not compared)
```

With `--format json` the list is one document for a program (an editor, a modding studio). The `prop` template's
package, packed:

```json
{
  "archive": {"bytes": 7298, "files": 5, "index": "matches", "prefix": ""},
  "counts": {"error": 0, "note": 1, "warning": 0},
  "entries": [
    …
    {"bytes": 2732, "id": "my-mod:model/prop", "id_source": "resource.toml:19", "kind": "model",
     "named_by": [{"id": "my-mod:model/prop", "id_source": "resource.toml:19", "kind": "model", "part_of": null,
                   "role": "entry"}],
     "part_of": null, "path": "models/prop.glb", "problem": null, "role": "entry", "state": "file"},
    …
    {"bytes": 457, "id": null, "id_source": "rule", "kind": "index",
     "named_by": [{"id": null, "id_source": "rule", "kind": "index", "part_of": null, "role": "rule"}],
     "part_of": null, "path": "package-index.tsv", "problem": null, "role": "rule", "state": "file"},
    …
  ],
  "more_refused": 0,
  "namespace": "my-mod",
  "package": "my-mod-0.1.0.zip",
  "version": 1
}
```

`kind` is what the file is read as (`texture`, `board`, …; for a file no id names, the pattern group or the rule:
`files.include`, `manifest`, `string-table`, …), `id` the id whose file it is (`null` for a file a record names, which
has `part_of` instead), `id_source` where it is named (`resource.toml:<line>`, the naming file, or `rule`), `state`
one of `file`, `folder`, `link`, `other`, `refused`, `problem` why the game refuses or ignores it (`null` when it does
not), `bytes` a file's size. `named_by` lists every naming when more than one names a file. For a `.zip` every path is
inside the archive and `package-index.tsv` is listed too.

## `texture decode`: a texture as the game sees it

```text
ssx-assets texture decode <file or id> --out <folder> [--kind color|normal|data] [--format human|json]
```

Writes a texture as the game decodes it: one PNG per mip level (and per face of a cube, or per slice of the colour
cube) into `--out`, which must be new or empty. Give it your own file (`.png`, `.jpg`, `.ktx2`, `.dds`; the
`textures.toml` beside it says its kind) to see the levels the game makes of it, or an id from `content ids` to see
the game's own texture, every level as the disc stores it. The PNGs are plain 8-bit RGBA without colour profiles: the
values are the texels the shaders read (a normal map has X in red, Y in green). A file the game refuses is reported
and nothing is written. An id's decode:

```text
plane/0000.png: plane level 0 256×512 (file)
plane/0001.png: plane level 1 128×256 (file)
…
plane xpr, kind color (disc: k_DXT1), stored as BC1
```

With `--format json` you get one document for a program (`"format": "ssx-texture-decode/1"`: the source, the kind and
where it came from, the shape, every level with its PNG and whether the file holds it or the game made it, the block
format the source stores). The post-FX colour cube is a volume: its 32 slices are the faces `slice00` … `slice31`.

## `texture check`: will the game take my texture

```text
ssx-assets texture check <file> --as <id> [--format human|json]
```

Checks your file against every place the game uses the texture it replaces: the materials that name it (by effect
and parameter), the lighting presets, the board designs, the lights, the particles, the front end. For each use it
says whether the game takes your file or why not — the shape, a `kind` that contradicts how the game reads it, a snow
layer of the terrain that does not stack with the other five (it needs their size and all their levels) — and the GPU
format it would be uploaded as. What only a level or a script decides is said too. A snow layer half the size:

```text
error: ssx:texture/worlds/textures/snow_powder_normal as terrain_layer (terrain (snow layer array)): ssx:texture/worlds/textures/snow_powder_normal from a mod is 512×512, without the 1024×1024 level its array stacks at: the disc's is used
coverage: vault references read (attribdb, ge_attribdb, mounted deltas): 43 box light projections, 121 lighting preset textures, 5538 material parameters, 193 particle effect textures, 1120 texture pack items
…
1 errors, 0 warnings, 0 notes
```

The exit code is 1 when a use refuses the file. With `--format json` the document (`"format": "ssx-texture-check/1"`)
lists each use with `accepts`, `reason`, `gpu_format` and `stack_size`, the disc's texture, and the findings in
`mod check`'s shape.

## `model info`: a model as the game reads it

```text
ssx-assets model info <file.glb or .gltf> [--use static|object|character|gear|board|map] [--format human|json]
```

Reads one model with the game's own reader, the way the game reads it for one use, and says what it found: every
node with its path, what the game makes of it (a mesh, a LOD, collision, a joint), its LOD and its place in the
world; every primitive with its counts; the LODs; the collision with its surfaces, groups and the clusters the game
builds of them; the materials; each limit of the reader with what your file measures against it; and the findings
`mod check` gives the file for that use. The file is read in its package (the nearest folder above it with a
`resource.toml`), so a `.gltf`'s buffers and images are found as the game finds them.

| `--use` | The file read as |
|---|---|
| `static` (default) | a `model` entry |
| `object` | a game object's model, fitted to every `object.toml` of the package that names it (its LODs, its `[materials]`, its collision) |
| `character`, `gear`, `board` | a rider's skinned model, bound to the riders' skeleton from your game data; `gear` needs `--gear-type` (the `slot` of its `gear.toml`), `--face <character>` binds to that rider's face |
| `map` | a map's scene, read with every `map.toml` of the package that names it |

The chalet from the `content export` example, in a package with its `object.toml`:

```text
ssx-assets model info models/chalet_wood_b_gameobject.glb --use object

models/chalet_wood_b_gameobject.glb: note: LOD 0: 1 parts, 849 vertices, 557 triangles; LOD 1: 1 parts, 674 vertices, 374 triangles; LOD 2: 1 parts, 650 vertices, 342 triangles; LOD 3: 1 parts, 410 vertices, 226 triangles; collision 123 triangles in 1 clusters
LOD 0: 1 parts, 849 vertices, 557 triangles (chalet_wood_b_gameobject)
LOD 1: 1 parts, 674 vertices, 374 triangles (chalet_wood_b_gameobject_lod1)
…
cap held_bytes: 156816 of 268435456 (true)
cap json_bytes: 4976 of 16777216 (true)
…
cap vertices: 2952 of 4194304 (true)
0 errors, 0 warnings, 1 notes
```

With `--format json` you get one document for a program (`"version": 1`: `nodes`, `primitives`, `lod`, `collision`,
`clusters`, `materials`, `caps`, and the findings and counts in `mod check`'s shape). The exit code is 1 when a
finding is an error. The game's reader stops at the first thing it refuses, so a refused file shows that one error
and what was measured up to it.

## The preview server: your model as the game draws it

```text
asset-viewer --preview-server --package <your package folder> --out-dir <a folder for the pictures> [--data DIR]
```

For tools such as a material editor. The asset viewer (beside the launcher) stays running without a window and draws
one model of your package into a PNG for each request it reads on its standard input, as the game draws it: the
game's shaders, your materials and shader hooks, a lighting of the game or a neutral `studio` light. Before each
request it looks at your package folder, and when you saved a change it reads the package again, so the next picture
shows the saved files (a save that does not load is refused with the reasons until you fix it). Wait for its first
line (`"ready": true`), then send one JSON request a line:

```json
{"id": 1, "model": "boards/my_board.glb", "use": "board", "camera": {"yaw": 30, "pitch": 25, "distance": "fit"},
 "lighting": "ssx:lighting/day_sunny_lighting", "size": [960, 540], "out": "previews/board.png"}
```

It answers with one JSON line:

```json
{"version": 1, "id": 1, "ok": true, "out": "/…/previews/board.png", "ms": 210, "drawn": {…}, "findings": [], "counts": {…}}
```

- `use` is `model info`'s: `static`, `object`, `character`, `gear`, `board` or `map`. The model must be drawn by an
  entry of your package (a `model` entry, an `object.toml`, a character, gear or board entry, a map), and it is drawn
  as that entry: an object with its `[materials]`, a board or a suit on its rider's rig. A map draws one prop: name its
  node, e.g. `"node": "course/chalet"`.
- `lod` picks a LOD (default 0), `camera` orbits the model (`"fit"` frames it), `lighting` is a lighting id of the game
  or `"studio"`.
- `out` is a path inside `--out-dir`; nothing is ever written anywhere else.
- The findings are `mod check`'s for that file and use. `ok` is false when one is an error, and then no picture is
  written.
- A picture is at most 2048 pixels a side and 1920 × 1080 in all. One request at a time; one takes at most 60 s
  (`--preview-timeout`). The first picture after a new shader hook waits for the hook (a few seconds); a later one
  takes well under a second.
- Send `{"quit": true}` or close its input to end it.

## `content schema`: every field of a kind

```text
ssx-assets content schema <kind> [--data DIR] [--format human|json]
ssx-assets content schema --list
```

Lists every field a kind's file may have, as the game's readers take it: its type, whether the game's simulation
reads it (`simulation`), only draws or plays it (`presentation`), or shows it in a way that matters to play (`view`),
its range and allowed values, and the section of the documentation. The ranges are the readers' own; where the game
checks none, the range is empty (`null`). `--list` lists the kinds: the data records (`tuning`, `scoring`, `camera`,
`event`, `drop`, `store`, `peak`, `range`), `material`, `object`, `lighting`, `postfx`, `particles`, `sky`,
`character`, `gear`, `board`, `marker`, `map`, `anim`, `trick`, `gamemode`, `textures` (`textures.toml`),
`music-control` (`music.toml`'s `[control]`) and `shader-hooks` (what a shader hook gets and returns). The data
records, `lighting` and `postfx` are read from your game data.

`music.toml`'s `[control]`, one action per control level:

```text
ssx-assets content schema music-control

music-control (content.md#16.3)
  music.toml [control]: an action
    fade: a number 0 … 60 (presentation, optional) — seconds
    hold: true or false (presentation, optional) — remembers the section it leaves
    layers: a table of at most 8 entries (a text of at most 64 bytes = a number 0 … 1) (presentation, optional) — a layer of the score = its level
    pitch: a number 0 … 4 (presentation, optional)
    section: a text of at most 64 bytes (presentation, optional) — a section of the score, or "@held"
    …
```

With `--format json` you get one document for a program (`"version": 1`, the kind, its section and its schemas:
one per material family, per Lynx class, per hook family or per group of the game's records that are alike, each
with its fields: `name` (the dotted path), `type`, `min`, `max`, `oneOf`, `class`, `optional` and more).

## `mod pack`: the `.zip` to share

```text
ssx-assets mod pack <folder> [--out FILE] [the check's options]
```

Checks the package as `mod check` does and, when it passes, writes `<name>-<version>.zip` beside the folder: the same
bytes for the same files every time, with a content index the install checks.

## `mod install`

```text
ssx-assets mod install <folder or .zip> [--replace] [--disabled]
```

Installs into your Project Avalanche folder's `Mods/` and switches it on (`--disabled`: off), as the launcher's Mods
page does. `--replace` replaces an installed package of the same name.

## `mod defs`: your package's definitions

```text
ssx-assets mod defs <folder> [--side client|server]... [--script-check FILE]
```

Writes the [Luau definitions](Luau-Definitions) of exactly what your package's scripts can call, at its API level and
with what its `[permissions]` open, into `<folder>/types/ssx-api<level>-<side>.d.luau`: one file for each side its
`[scripts]` name (`shared` is both), or the sides `--side` names. Run it again after you change `api` or
`[permissions]`. The game never reads the files; your editor does. They come from `ssx-script-check`, beside
`ssx-assets`.

## `mod rival`

```text
ssx-assets mod rival <folder> <event> --save FILE --name NAME --character RIDER [--catchup CURVE] [--start N]
    [--row N] [--force]
```

Turns one of your own runs of an event your package adds into a rival of that event: [Adding Events](Adding-Events).

## Trying a package without installing it

```text
avalanche-game --mod-dev path/to/my-mod
```

The game loads the folder as your last mod and loads it again within a second when you save a file:
[Making a Mod](Making-a-Mod#6-try-it-while-you-work).

An override of one of the game's own scripts is checked when you save it for its size, its text and whether it
compiles; whether it stays within the limits shows when the game runs it. Watch the game's log: a script that breaks
a limit is refused there with a line that names your package, the script and the limit (`script: my-mod's override
of … broke its call work limit and is refused …`, [Overriding Game Scripts](Overriding-Game-Scripts)). `mod check`
runs each override alone under the same limits before you pack.

## Checking scripts in your editor

Scripts are Luau. With the [Luau language server](https://github.com/JohnnyMorganz/luau-lsp) and your package's
definitions (`mod defs`, [Luau Definitions](Luau-Definitions)) your editor knows every function, and a terminal can
check a whole package:

```text
luau-lsp analyze --platform=standard --definitions=@ssx=types/ssx-api2-client.d.luau client/init.luau
```
