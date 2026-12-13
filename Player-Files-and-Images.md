# Player Files and Images

Pictures, songs and movies can reach a package while it runs, without the package ever touching a file of the
computer:

- **the player's own files**: a picture, song or movie the player picks in the system's file dialog, or puts in the
  package's folder, reaches the script as an id;
- **run-time overrides**: a texture, sound, song or movie of the game replaced while the package runs, for example
  the picture behind the menus;
- **generated images**: a picture the script makes pixel by pixel;
- **values per profile**: data the package keeps with each of the player's profiles.

All of this needs API level 2. Only the player's files need a declaration.

## Ids made while a package runs

| Id | What | Made by |
|---|---|---|
| `<package>:user/<kind>/<name>` | a file of the player's in the package's folder (`kind` is `image`, `audio` or `movie`) | `files.pick`, or the player's own copy |
| `<package>:generated/<name>` | a picture the package made | `img:publish(name)`, `image.renderModel` ([Model Views](Model-Views)) |
| `<package>:view/<n>` | a live 3-D view | `view.new` ([Model Views](Model-Views)) |

A name of a generated image is made of `[a-z0-9_.-]` segments separated by `/`. These ids work wherever an id of their
kind does: `draw.image` and the menus' pictures take every image id (a user movie's id draws the movie's first
picture), `music.play` a user song,
`content.override` a user file or a generated image as its source.

## The player's files (`files`)

Declare the kinds you want in `resource.toml`:

```toml
[permissions]
files = ["image", "audio", "movie"]   # any of the three, each once
```

The player is told what the package can do with the kinds you declared, for example "It also uses pictures and
movies you give it." for `files = ["image", "movie"]` ([Mod Permissions](Mod-Permissions)). A kind you do not declare
is refused, and without the declaration the `files` library does not exist. Servers' resources never get it.

**The user folder.** Each package has one, outside the package (an update of the package keeps it):

| | Folder |
|---|---|
| Windows | `%LOCALAPPDATA%\Project Avalanche\ModFiles\<package>\<kind>\` |
| Linux | `~/.local/share/project-avalanche/ModFiles/<package>/<kind>/` |

A file is `<name>.<extension>`: the name `[a-z0-9][a-z0-9_-]` up to 64 characters and not a Windows device name
(`con`, `nul`, `com1` …); the extension `png`, `jpg` or `jpeg` for pictures, `ogg`, `flac`, `wav`, `mp3` or `m4a` for
audio, `webm` for movies. Anything else in the folder (other names, links, folders) is passed over. The player may copy
files in by hand; the script sees them at its next `files.list`.

| Function | Returns | What |
|---|---|---|
| `files.pick(options, done)` | `true` | opens the system's file dialog, titled `<package>: <title>`. `options`: `kind` (required), `title` (128 bytes). Later `done(id, nil)` with the new file's id, or `done(nil, why)` |
| `files.list(kind)` | `{UserFile}` | the files of that kind, sorted by name: `{ id, name, bytes, title?, artist? }`; at most 1 024. A song's `title` is its tag's title, else its name; `artist` its tag's artist, else `nil` |
| `files.rename(id, name)` | the new id | refused when the name is taken or the file is in use by an override |
| `files.remove(id)` | `true` | deletes the file; refused while an override uses it |
| `files.openFolder(kind?)` | `true` | shows the package's folder (or the kind's) in the system's file manager |

**Songs' tags.** The game reads a song's title and artist from its tags: ID3v2 (MP3), the iTunes items (M4A), Vorbis
comments (Ogg) and FLAC's comment block; a WAV keeps its name. At most 1 MiB of a file is read for them; a text is
kept when it is one line of 1 to 256 bytes without control or direction characters. A text that breaks the rule, or a
damaged tag, leaves the file's name as its title and puts the reason in your package's output:
`files: c.mp3: its title tag is not used (a title holds the control or format character U+0007 at byte 3)`. One listing
reads the tags of at most 128 new or changed songs; a bigger folder gets its titles over the next listings.

**A pick.** The game copies the picked file into the folder and checks the copy as the game would use it: a picture
decoded whole (at most 4 096 × 4 096, 256 MiB; a larger one up to 16 384 a side and 256 MiB as pixels is **scaled
down** to 4 096 on its longer side and kept as a PNG, the player's own file untouched), a sound decoded to its end (at most 30 minutes, 192 kHz, 256 MiB), a
movie decoded to its end in the sandboxed movie decoder (AV1 and Vorbis in WebM, at most 1 920 × 1 080, 30 minutes,
512 MiB). Only then is it named after the picked file (`Sunset Picture.png` becomes `sunset_picture`, a taken name
`sunset_picture-2`). A refusal says why: `not a file of the kind image (.png, .jpg, .jpeg)`,
`4097×16 is larger than 4096×4096`. A cancelled dialog is `the player chose no file`.

**Rates.** One dialog at a time over all packages; a pick or a folder shown at most every 2 seconds a package; a listing
read again at most once a second.

## Run-time overrides (`content`)

| Function | Returns | What |
|---|---|---|
| `content.override(id, source)` | `true` | replaces `id` with `source` while the package runs |
| `content.clearOverride(id)` | `boolean` | gives `id` back; `false` when the package held no override of it |
| `content.setMoviePaused(id, paused)` | `true` | holds the movie in the menus' background slot on its picture, or lets it play |
| `content.setGraded(id, graded)` | `true` | `false`: the menus' background drawn as it is, without the menus' colour grading; `true`: graded again |

`id` is a **presentation id**: a texture, a sound, a song, a movie, or the menus' background slot
`ava:movie/fe_background`. Ids the ride reads (models, objects, records) are refused (`not presentation`).

| Target | Source |
|---|---|
| a texture | a texture of your package, a user picture or a generated image |
| a sound | a sound or song of your package, or a user audio file |
| a song | a sound or song of your package, or a user audio file |
| a movie | a movie of your package or a user movie |
| `ava:movie/fe_background` | a movie or texture of your package, a user movie or picture, or a generated image (pictures are shown still) |

The source must be your package's own: another package's id, a path or a file that is not listed is an error. At most
256 overrides a package. They take part in the load order as one source right above your package
([Load Order and Priorities](Load-Order-and-Priorities)), and all of them are released when the package stops. On a
server whose policy keeps client mods off they are refused, with a note in your package's output.

`content.setMoviePaused` works only on `ava:movie/fe_background` and only for the package whose override fills it.

`content.setGraded` works on `ava:movie/fe_background` and `ssx:texture/frontend/textures/fe_background`, only for the
package whose override fills it, and ends with that override. The menus grade their whole picture (exposure, bloom,
tone map, colour cube); with `false` the player's picture keeps its own colours (a pixel on screen is the picture's
pixel), while the globe, its atmosphere, the mountains and the clouds are still graded and drawn over it. The disc's
own background is always graded.

## Generated images (`image.new`)

| Function | Returns | What |
|---|---|---|
| `image.new(width, height)` | an `Image` | 1 to 2 048 each; the picture starts transparent black |
| `img:setPixels(pixels)` | `true` | a `buffer` of exactly `width × height × 4` bytes: RGBA, 8 bits each, straight alpha, rows from the top |
| `img:publish(name)` | the id | publishes it as `<package>:generated/<name>`, replacing a picture of that name |
| `image.state(id)` | the state, a reason | `"loading"`, `"ready"`, `"failed"` and why, or `"none"` |
| `image.remove(id)` | `boolean` | removes one of your generated images (refused while an override uses it) |

The picture lives in your script's memory until you publish it (it counts against the 64 MiB a package may use). A
package's generated images hold at most 64 MiB and 256 names; at most ten publishes and 32 MiB a second. Pixels only:
no shader, no GPU access.

## Values per profile (`storage.getProfile`)

`storage.get` and `storage.set` keep a package's values for every profile alike. `storage.getProfile(key)` and
`storage.setProfile(key, value)` keep them **per profile**, beside the profile's save (`<save>.scripts/<package>/`),
so each profile has its own (a choice in your menu, progress of your own). Keys are 1 to 64 characters of
`A-Z a-z 0-9 _ . -`; a value is any value that can cross ([Scripting Overview](Scripting-Overview#values-that-cross));
1 024 keys and 1 MiB a package. Writes reach the disk at most once a second and when the package stops.

## Example: your own menu background

The package lets the player pick a picture or a movie for the menus, lists what they picked before, pauses a movie,
and remembers the choice per profile.

```text
my-background/
  resource.toml
  client/main.luau
```

<!-- file: my-background/resource.toml -->
```toml
[resource]
name = "my-background"
version = "1.0.0"
title = "My Background"
authors = ["Your Name"]
description = "Your own picture or movie behind the menus."
api = 2
type = "mod"

[scripts]
client = ["client/main.luau"]

[permissions]
files = ["image", "movie"]
```

<!-- file: my-background/client/main.luau -->
```lua
--!strict
-- My Background: a picture or a movie the player picks, behind the menus' globe, remembered per profile.
-- Needs [permissions] files = ["image", "movie"].

-- The menu's rows are tables of different kinds: one list type for the strict checker.
type Row = { [string]: any }

local SLOT = "ava:movie/fe_background"
local shown: string? = nil -- the user id in the slot
local paused = false

local function use(id: string?)
    if id then
        content.override(SLOT, id)
    elseif shown then
        content.clearOverride(SLOT)
    end
    shown = id
    paused = false
    storage.setProfile("background", id)
    print(`my-background: {id or "the game's background"}`)
    ui.refresh()
end

local function picked(id: string?, why: string?)
    if id then
        use(id)
    else
        print(`my-background: nothing picked ({why or "?"})`)
    end
end

-- The player's files of both kinds, for the list. A list item's id is 1 to 64 of a-z A-Z 0-9 _ . - (a file's id has
-- ":" and "/"), so each item gets a key and `files` finds the file's id again.
local byKey: { [string]: string } = {}

local function backgrounds()
    local items: { { id: string, label: string, value: string, picture: string? } } = {}
    table.clear(byKey)
    for _, kind in { "image", "movie" } do
        for i, f in files.list(kind :: "image" | "movie") do
            local key = `{kind}-{i}`
            byKey[key] = f.id
            local picture = if kind == "image" then f.id else nil
            table.insert(items, { id = key, label = f.name, value = `{kind}, {f.bytes // 1024} KiB`, picture = picture })
        end
    end
    return items
end

-- The last background of this profile, if its file is still there.
local saved = storage.getProfile("background")
if type(saved) == "string" then
    backgrounds()
    for _, id in byKey do
        if id == saved then
            use(saved)
        end
    end
end

ui.menu({
    title = "My Background",
    description = "Your own picture or movie behind the menus.",
    pages = {
        {
            id = "main",
            title = "MY BACKGROUND",
            rows = {
                {
                    id = "now",
                    kind = "label",
                    label = "Shown",
                    get = function()
                        return shown or "the game's background"
                    end,
                },
                {
                    id = "image",
                    kind = "action",
                    label = "Pick a picture...",
                    run = function()
                        files.pick({ kind = "image", title = "A picture for the menus" }, picked)
                    end,
                },
                {
                    id = "movie",
                    kind = "action",
                    label = "Pick a movie...",
                    description = "A WebM file with AV1 video, such as FFmpeg makes.",
                    run = function()
                        files.pick({ kind = "movie", title = "A movie for the menus" }, picked)
                    end,
                },
                {
                    id = "pause",
                    kind = "toggle",
                    label = "Pause the movie",
                    get = function()
                        return paused
                    end,
                    set = function(on: boolean)
                        if shown and string.find(shown, ":user/movie/", 1, true) then
                            content.setMoviePaused(SLOT, on)
                            paused = on
                        end
                    end,
                },
                {
                    id = "mine",
                    kind = "list",
                    label = "Your backgrounds",
                    get = backgrounds,
                    pick = function(_tab: string, key: string)
                        local id = byKey[key]
                        if id then
                            use(id)
                        end
                    end,
                },
                {
                    id = "folder",
                    kind = "action",
                    label = "Open the folder",
                    description = "Put pictures (PNG, JPEG) and movies (WebM) here yourself.",
                    run = function()
                        files.openFolder()
                    end,
                },
                {
                    id = "game",
                    kind = "action",
                    label = "The game's background",
                    run = function()
                        use(nil)
                    end,
                },
            } :: { Row },
        },
    },
})
```

**What you see.** **Options → Mods → My Background → Pick a picture...** opens the system's file dialog. Pick a
photo: behind the globe the menus show it, and **Your backgrounds** lists it with its picture. Files you copy into the
folder yourself show there too: with `sunset.png` in `ModFiles/my-background/image/`, the list reads **sunset**
`image, 4 KiB`; A on it sets **Shown** to `my-background:user/image/sunset`, and the menus' globe stands in front of
your picture. Quit and start again: the same profile shows your picture from the start. **Open the folder** shows
`ModFiles/my-background/` in your file manager.

```text
scripts: [my-background] my-background: my-background:user/image/sunset
shell: the globe's backdrop shows a picture of my-background (at run time) (640 × 360)
```

## Example: a picture made by the script

The package draws a round badge pixel by pixel and shows it in the top right corner during rides.

```text
pixel-badge/
  resource.toml
  client/main.luau
```

<!-- file: pixel-badge/resource.toml -->
```toml
[resource]
name = "pixel-badge"
version = "1.0.0"
title = "Pixel Badge"
authors = ["Your Name"]
description = "A badge drawn pixel by pixel."
api = 2
type = "mod"

[scripts]
client = ["client/main.luau"]
```

<!-- file: pixel-badge/client/main.luau -->
```lua
--!strict
-- Pixel Badge: a picture made pixel by pixel, published as a generated image, drawn over the ride.

local SIZE = 64

-- A round badge: a gradient from blue to orange, transparent outside the circle.
local function badge(): buffer
    local pixels = buffer.create(SIZE * SIZE * 4)
    local r2 = (SIZE / 2) ^ 2
    for y = 0, SIZE - 1 do
        for x = 0, SIZE - 1 do
            local dx, dy = x - SIZE / 2 + 0.5, y - SIZE / 2 + 0.5
            local inside = dx * dx + dy * dy <= r2
            local t = y / (SIZE - 1)
            local at = (y * SIZE + x) * 4
            buffer.writeu8(pixels, at, math.floor(40 + 215 * t))
            buffer.writeu8(pixels, at + 1, math.floor(120 + 40 * t))
            buffer.writeu8(pixels, at + 2, math.floor(255 - 215 * t))
            buffer.writeu8(pixels, at + 3, if inside then 255 else 0)
        end
    end
    return pixels
end

local picture = image.new(SIZE, SIZE)
picture:setPixels(badge())
local id = picture:publish("badge")
print(`pixel-badge: published {id}`)

addEventHandler("onClientRender", root, function()
    if game.getState().state == "ride" then
        draw.image(1200, 16, SIZE, SIZE, id)
    end
end)
```

**What you see.** In a ride, from the helicopter on, the badge sits in the top right corner: a disc that runs from
blue at the top to orange at the bottom, with the ride showing around it.

```text
scripts: [pixel-badge] pixel-badge: published pixel-badge:generated/badge
```

### Variations

- **Recolour a board:** `content.override("ssx:texture/character/textures/custom_0064_board_b0_diffuse", id)`
  with your generated image as the source draws it wherever the game draws that board design, while the package runs
  (paint it in the layout of the original). Publish again and the board follows.
- **A picture from the game's texture:** with `textures = true`, `image.fromTexture` hands you a texture's pixels to
  change ([Item Looks](Item-Looks)).
- **A picture in a menu:** give a row or a list item `picture = id`.

## Next

- [Model Views](Model-Views): pictures of riders, boards and objects.
- [Music Player](Music-Player): playing a user song.
- [Mod Permissions](Mod-Permissions).
