# Music Player

A client script can play songs wherever the game plays its licensed music: in the menus and in rides. It can pause,
resume, seek, set the volume, read where the song is and hear when it ends. The game's own music comes back when the
script stops its song, when the song ends, or when the package stops. Playlists and queues are your script's own logic.

The `music` library needs API level 2 and no permission. To add songs to the game itself (the music menu, playlists,
Deadly Descent scores), see [Adding Music](Adding-Music); to play a song the player gave your package, see
[Player Files and Images](Player-Files-and-Images).

## What it plays

| Id | What |
|---|---|
| `ssx:music/licensed/<n>` | a song of the game's licensed soundtrack (or the package file that replaces it) |
| `<package>:music/<path>` | a song a package adds ([Adding Music](Adding-Music)) |
| `<playlist>/<n>` | the n-th song of a playlist, by its switch id |
| `<your package>:user/audio/<name>` | a song the player gave your package (needs `files = ["audio"]`) |

`listContent("music")` lists the music ids the game knows. An id no source provides, an id of another kind, or a user
song that is not in your folder raises an error at the call, for example
`music.play: ssx:music/licensed/999: no source provides it`; use `pcall` when the id comes from the player.

Songs may be OGG Vorbis, FLAC, WAV, MP3 (MPEG Layer III) and M4A with one AAC-LC track (no HE-AAC, no ALAC). Other
formats (Opus, WMA) must be converted first.

## Where it plays

- On the bus of the game's music: the front end's music in the menus, a ride's licensed song in a ride. A song
  started in a menu plays on into the ride (through the loading screen) and back.
- The game's own music is faded out under it (over `fade` seconds), not stopped, and comes back where it is.
- A Deadly Descent's score is never replaced: while it plays, your song is **held** (silent, its place kept,
  `held = true`) and goes on when the score ends.
- Only the package that started the song controls it. Another package's `music.play` replaces it (your
  `onClientSongEnd` is not raised for a replaced song).
- A song that opens the ride ([Adding Music](Adding-Music#a-song-that-opens-the-ride), a map's `music_play`) never
  starts while your song holds the music. While yours covers the game's music, the ride's first pick waits, and the
  opener plays when your song gives the music back. If yours is still fading in at the first pick, the game picks as
  usual and the opener waits for a later ride.

## The `music` library

| Function | Returns | What |
|---|---|---|
| `music.play(id, options?)` | `true` | plays the song. `options`: `from` (seconds into the song, 0 by default), `fade` (seconds, 0 to 10) |
| `music.pause()` | `boolean` | pauses your song; `false` when the song playing is not your package's |
| `music.resume()` | `boolean` | resumes it; `false` as above |
| `music.stop(fade?)` | `boolean` | stops it; the game's music comes back over `fade` seconds (0 to 10); `false` as above |
| `music.seek(seconds)` | `boolean` | jumps to that place; `false` as above |
| `music.setVolume(volume)` | `boolean` | 0 to 1; `false` as above |
| `music.getState()` | `MusicState?` | the song that plays, or `nil` |
| `music.hideGameCard(on)` | `true` | `true` keeps the game's own "now playing" card from coming while your package says so and runs; `false` lets it come again |

```lua
type MusicOptions = { from: number?, fade: number? }
type MusicState = { id: string, position: number, length: number, playing: boolean, volume: number, held: boolean }
```

`position` and `length` are in seconds. The state is read a frame behind.

**Limits, per package and second:** 4 plays, 10 seeks and 30 controls (pause, resume, stop, volume). A call past a limit
raises an error with the numbers, and so does a number that is not finite or out of its range
(`music.play: fade 12: a number from 0 to 10`).

**Loading.** A song opens on a loader thread and starts sample-exact at `from` (a 4-minute song takes about 30 ms to
190 ms by format). One song loads at a time: a call while one loads changes what opens next, and the last call wins.
A seek opens the song again at the new place.

**Event:** `onClientSongEnd(id)` when your song played to its end.

## The game's own card

When the game's music starts a song, the game shows its own **now playing** card (the artist and the title) half a
second later. A package that shows its own card can keep the game's away:

```lua
music.hideGameCard(true)   -- the game's card does not come while your package runs
```

It holds while any running package says so; when the last one says `false` or stops, the card of the song then
playing comes within half a second. The music itself does not change.

## The menus' sounds

At API level 2, `playSound` also takes the menus' own sounds by name: `"move"`, `"select"` and `"back"` (the sounds of
moving the highlight, choosing and going back). Use them for screens of your own so they sound like the game's.

```lua
playSound("select")
```

## Example: a jukebox

A [native menu](Native-Menus) that plays the game's songs in order, with a song list, pause, seek, volume and the
next song, and a card over the ride with the song playing.

```text
jukebox/
  resource.toml
  client/main.luau
```

<!-- file: jukebox/resource.toml -->
```toml
[resource]
name = "jukebox"
version = "1.0.0"
title = "Jukebox"
authors = ["Your Name"]
description = "Plays the game's songs in order, in the menus and in rides."
api = 2
type = "mod"

[scripts]
client = ["client/main.luau"]
```

<!-- file: jukebox/client/main.luau -->
```lua
--!strict
-- Jukebox: the game's licensed songs in a native menu, played in order in the menus and in rides,
-- with a "now playing" card over the ride.

-- The menu's rows are tables of different kinds: one list type for the strict checker.
type Row = { [string]: any }

local songs: { string } = {}
for _, id in listContent("music") do
    if string.match(id, "^ssx:music/licensed/%d+$") then
        table.insert(songs, id)
    end
end
table.sort(songs, function(a, b)
    return (tonumber(string.match(a, "%d+$")) or 0) < (tonumber(string.match(b, "%d+$")) or 0)
end)

local current = 0 -- the index in songs of the song the jukebox started, 0 for none

local function label(id: string): string
    return "Song " .. (string.match(id, "%d+$") or id)
end

local function clock(seconds: number): string
    local s = math.floor(seconds)
    return string.format("%d:%02d", s // 60, s % 60)
end

local function play(index: number)
    local id = songs[index]
    if not id then
        return
    end
    local ok, err = pcall(music.play, id, { fade = 1 })
    if ok then
        current = index
        print(`jukebox: playing {id}`)
    else
        print(`jukebox: {err}`)
    end
end

addEventHandler("onClientSongEnd", root, function(id)
    print(`jukebox: {id} ended`)
    play(if current < #songs then current + 1 else 1)
end)

local items: { { id: string, label: string } } = {}
for i, id in songs do
    table.insert(items, { id = tostring(i), label = label(id) })
end

ui.menu({
    title = "Jukebox",
    description = "The game's songs, in order, wherever music plays.",
    pages = {
        {
            id = "main",
            title = "JUKEBOX",
            subtitle = `{#songs} songs`,
            rows = {
                {
                    id = "now",
                    kind = "label",
                    label = "Now playing",
                    get = function()
                        local s = music.getState()
                        if not s then
                            return "-"
                        end
                        local held = if s.held then " (held)" else ""
                        return `{label(s.id)} {clock(s.position)} / {clock(s.length)}{held}`
                    end,
                },
                {
                    id = "pause",
                    kind = "action",
                    label = "Pause / resume",
                    run = function()
                        local s = music.getState()
                        if s and s.playing then
                            music.pause()
                        else
                            music.resume()
                        end
                    end,
                },
                {
                    id = "back",
                    kind = "action",
                    label = "Back 10 seconds",
                    run = function()
                        local s = music.getState()
                        if s then
                            music.seek(math.max(0, s.position - 10))
                        end
                    end,
                },
                {
                    id = "next",
                    kind = "action",
                    label = "Next song",
                    run = function()
                        play(if current < #songs then current + 1 else 1)
                    end,
                },
                {
                    id = "volume",
                    kind = "slider",
                    label = "Volume",
                    min = 0,
                    max = 1,
                    step = 0.1,
                    get = function()
                        local s = music.getState()
                        local v = if s then s.volume else 1
                        return v, `{math.floor(v * 100 + 0.5)} %`
                    end,
                    set = function(v: number)
                        music.setVolume(v)
                    end,
                },
                {
                    id = "stop",
                    kind = "action",
                    label = "Stop: the game's music again",
                    run = function()
                        music.stop(2)
                        current = 0
                    end,
                },
                {
                    id = "songs",
                    kind = "list",
                    label = "Songs",
                    search = true,
                    items = items,
                    pick = function(_tab: string, item: string)
                        play(tonumber(item) or 1)
                    end,
                },
            } :: { Row },
        },
    },
})

-- The card over a ride.
addEventHandler("onClientRender", root, function()
    if game.getState().state ~= "ride" then
        return
    end
    local s = music.getState()
    if not s or not s.playing or current == 0 then
        return
    end
    draw.rect(24, 640, 300, 56, tocolor(0, 0, 0, 160))
    draw.text("NOW PLAYING", 36, 646, tocolor(255, 200, 60), { size = 14 })
    draw.text(`{label(s.id)}  {clock(s.position)}`, 36, 664, tocolor(255, 255, 255), { size = 20 })
end)

print(`jukebox: {#songs} songs`)
```

**What you see.** **Options → Mods → Jukebox** ("36 songs") shows **Now playing** (`-` until you pick a song) and
the controls, then **Songs** (`36 items`), which opens the list (`Song 145`, `Song 146` …, with **Search**). Pick a
song: the menu music fades into it, and **Now playing** counts its time. Start a ride: the song goes on and the card
**NOW PLAYING** shows in the bottom left (`Song 145  0:25`). When it ends, the next song starts. **Stop** brings the
game's music back.

```text
scripts: [jukebox] jukebox: 36 songs
scripts: [jukebox] jukebox: playing ssx:music/licensed/145
scripts: [jukebox] music: ssx:music/licensed/145 plays
```

### Variations

- **Shuffle:** pick `math.random(1, #songs)` in `onClientSongEnd`.
- **Only in rides:** call `music.stop()` in `onClientStateChange` when the state becomes `main_menu` or `menu`, and
  `music.play` when it becomes `ride`.
- **The player's own songs:** declare `files = ["audio"]`, let the player pick songs with `files.pick`, and list
  `files.list("audio")` instead of the game's songs ([Player Files and Images](Player-Files-and-Images)).
- **A scrub bar:** a slider from 0 to `length` whose `set` calls `music.seek`; keep within 10 seeks a second.

## Level 1's `playMusic`

`playMusic(id)` (API level 1) still plays one song in place of a ride's licensed music, at most once a second, and is
refused on a Deadly Descent. New packages should use `music.play`.

## Next

- [Adding Music](Adding-Music): songs and playlists of your own in the game's music menu.
- [Client API Libraries](Client-API-Libraries#music): the reference.
