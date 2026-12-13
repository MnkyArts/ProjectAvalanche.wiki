# Adding Music

Your own songs go into the game with a mod: a [package](Resource-Packages) with a `resource.toml`, your audio files
and a small `music.toml`. A music mod can:

- add songs to the game's soundtrack, or play only yours;
- replace single songs of the soundtrack;
- replace the menu music;
- replace the Deadly Descent music with a looped file or with a score that follows the descent.

You install it like any other mod, on the launcher's **CONTENT** page under **Mods** ([Installing Mods](Installing-Mods)).

## Where the game plays which music

| Where | What plays | What a mod can do |
|---|---|---|
| Race It, Trick It and Survive It events | the soundtrack: the game picks a song 1 s after the ride starts, then a new one each time a song ends | add songs, play only yours, replace one song |
| Deadly Descents | the descent's own music, which follows what happens on the run (intro, danger, Tricky, death) | replace it with one file, or with an interactive score |
| the menus | the menu music, in two streams | replace one or both streams |

## 1. Prepare the files

The game reads **OGG Vorbis**, **FLAC**, **WAV**, **MP3** and **AAC** in an `.m4a` file. It does not read Opus, WMA or
other formats, so convert those first. OGG Vorbis, MP3 and AAC keep the files small.

| | Allowed |
|---|---|
| Format | OGG Vorbis (one audio stream, nothing else in the file), FLAC (with its MD5, which encoders write by default), WAV (8/16/24/32-bit PCM or 32-bit float), MP3 (Layer III, one file, not several joined), AAC-LC in `.m4a` (one track, not fragmented) |
| Channels | mono or stereo |
| Sample rate | 8 000 to 192 000 Hz; use 44 100 or 48 000 Hz |
| Length | up to 30 minutes (up to 29 minutes at 48 kHz stereo) |
| File size | up to 256 MiB |
| File names | `A-Z a-z 0-9 _ . + -` only: **no spaces**. Use `my_song.ogg`, not `My Song.ogg` |

An MP3 or M4A you already have can go in as it is: rename it so the name has no spaces. To convert anything else,
use [FFmpeg](https://ffmpeg.org/):

```text
ffmpeg -i "My Song.opus" -vn -ac 2 -c:a libvorbis -q:a 6 my_song.ogg
```

- `-vn` matters. Without it, FFmpeg copies a cover picture into the OGG file as a video stream, and the game refuses
  the file.
- `-ac 2` turns a 5.1 file into stereo.
- `-q:a 6` is about 190 kbit/s. Use 4 to 8 for a smaller or a better file.

For FLAC use `-c:a flac my_song.flac`; for WAV, `-c:a pcm_s16le my_song.wav`; for MP3, `-c:a libmp3lame -b:a 192k
my_song.mp3`; for AAC, `-c:a aac -b:a 160k my_song.m4a`.

`mod check` names what it read:

```text
my-music/music/my_song.mp3: note: MP3: 2 channels at 44100 Hz, 8.00 s; 2822400 bytes decoded at 44100 Hz
my-music/music/other_song.m4a: note: AAC (M4A): 2 channels at 48000 Hz, 8.02 s; 2829928 bytes decoded at 44100 Hz
```

## 2. Add songs to the soundtrack

The folder:

```text
my-music/
  resource.toml
  music/
    playlist.toml
    first_song.ogg
    second_song.flac
```

`resource.toml`:

```toml
[resource]
name = "my-music"
version = "1.0.0"
title = "My music"
authors = ["Your Name"]
description = "My own songs in the rides."
api = 1
type = "mod"

[add]
"music/playlist" = "music/playlist.toml"
```

`music/playlist.toml`:

```toml
type = "playlist"
replace = false          # true: only the songs of this playlist play, never the game's

[[song]]
file = "music/first_song.ogg"
Artist = "Your Name"
Title = "First Song"

[[song]]
file = "music/second_song.flac"
Artist = "Your Name"
Title = "Second Song"
RaceIt = true            # only in Race It events
TrickIt = false
SurviveIt = false
gain = 0.8
```

You can skip the `.toml` for a single song: `"music/my_song" = "music/my_song.ogg"` in `[add]` adds the file as a song
with the defaults below. Its title in the music menu is the file name without the extension.

### Song fields

The field names are case-sensitive: `Title`, not `title`.

| Field | Default | What |
|---|---|---|
| `file` | required | the audio file, a path from the package's root |
| `Title`, `Artist` | the file name; none | shown in the music menu, 1 to 256 bytes on one line |
| `RaceIt`, `TrickIt`, `SurviveIt` | `true` | the event types the song is meant for. A field you leave out counts as `true` |
| `gain` | `1.0` | the song's volume, 0 to 4, on top of the game's music volume |
| `loop` | none | `[start, end]` in seconds: only that part of the file plays, over and over, until the ride ends. Nothing before `start` is heard, and no other song comes up in that ride |
| `drops` | every drop | only on these drops: `["ssx:drop/exp_alps_vorassay_drop_3"]`, at most 1 024. A client script's `listContent("drop")` lists the drop ids |
| `menu` | `false` | the menus can also pick the song, from your first ride of a session on |
| `opener` | none | `"once"`, `"session"` or `"day"`: the song plays first in a ride, in place of the game's first pick ([below](#a-song-that-opens-the-ride)). Not with `loop` |

A playlist has `type = "playlist"`, `replace` (default `false`) and 1 to 1 024 `[[song]]` tables. An entry with
`type = "song"` and the fields above at the top level (no `[[song]]`) adds one song.

### How the game picks a song

Your songs join the game's own 35 (38 with the Mount Eddie pack). Each pick is random. A song made for the event's type counts 1 000 times more
than one that is not, and recently played songs are skipped. So if you add two songs to a Race It event, which has
18 songs of its own, about one pick in ten is yours.

To hear yours more often:

- set `replace = true` in the playlist, so the game's songs are left out while the mod is on;
- or switch the game's songs off in the music menu.

### A song that opens the ride

With `opener`, a song plays first instead of the game's first pick, then the game picks as usual:

| `opener` | The song opens |
|---|---|
| `"once"` | the first such ride ever, in each profile |
| `"session"` | the first such ride since the game started |
| `"day"` | the first such ride of the day (your PC's date) |

*Such a ride* is one the song is for: on its `drops` (or any drop without them) and in an event type it is made for
(`RaceIt`, `TrickIt`, `SurviveIt`). The song plays once (or until the ride ends), then the game's picks go on, and it
stays one of the songs the game can pick later. It does not open a ride when the player has switched it off in the
music menu, in a Deadly Descent, or when a client script's `music.play` holds the music at that moment.

```toml
type = "playlist"
[[song]]
file = "music/theme.ogg"
Title = "Theme"
opener = "day"
drops = ["ssx:drop/exp_alps_vorassay_drop_3"]
```

If several songs could open the same ride, one plays: the strongest mod's (higher `priority`, then the later row in
the Mods list), and within a mod the first in its playlist. The others wait for a later ride. The profile remembers
`once` and `day` in `<profile>.mods.toml` (`opener_played`, `opener_day`), from the moment the song starts; a ride you
quit before that does not count. The launcher's **Reset progress…** on the mod forgets them
([Installing Mods](Installing-Mods#reset-a-mods-progress)). The game's log names the opener:

```text
musicbox: opener my-music:music/playlist/1 (day) at 1.00 s → 0xf0000000 Your Name - Theme (in place of the first draw)
```

A map can open its rides with its own song the same way ([Making a Map](Making-a-Map#music)).

## 3. Try it and install it

- **While you work**, start the game with your folder mounted: `avalanche-game --mod-dev path/to/my-music`. On
  Windows, run `.\avalanche-game.exe --mod-dev C:\Mods\my-music` from the game's folder. When you save a song or a
  `music.toml`, it reloads within a second, and the next pick uses it. The overlay in the bottom right shows a line
  like `music (Level { drop: Some("exp_alps_vorassay_drop_3") }): 3 songs added, 0 licensed, 0 tracks, 0 scores; 0 on
  the disc's (see the log)`.
- **To share it**, zip the folder and install the zip on **CONTENT → Mods**. The install decodes every audio file and
  reads every `music.toml`, and it shows each problem with its file and line.
- **The game's log** (`game.log` in your Project Avalanche folder when the launcher started the game) says at each
  level's load what it took, and names each of your songs when it starts. From a ride with `replace = true` and a third
  song added without a `.toml`:

  ```text
  content: music for Level { drop: Some("exp_alps_vorassay_drop_3") }: 3 songs added (the disc's songs replaced), 0 licensed songs and 0 Pathfinder tracks replaced, 0 scores; 10829744 bytes held; 0 not taken
  music: licensed soundtrack (exp_alps_vorassay_drop_3 → RaceIt, 3 songs weighed; 0 switched off; seed 0x4806a1ee)
  musicbox: Your Name - Second Song: music/second_song.flac from my-music:music/playlist (my-music)
  musicbox: Your Name - First Song: music/first_song.ogg from my-music:music/playlist (my-music)
  musicbox: ? - third_song: music/third_song.wav from my-music:music/single (my-music)
  ```

  `0 not taken` means every entry was used. Otherwise each entry left out follows that line as
  `content: <id> from <mod> not used: <reason>`, and the game's music plays in its place.

## The music menu

**RiderNet → MUSIC → SSX Music** lists your songs after the game's, and you switch them on and off there like the
game's own. The switches are saved with your profile, in `<profile>.mods.toml` beside the save. A song in a playlist
keeps its switch by its place in the list (`my-music:music/playlist/1` is the first song). If you reorder the
playlist, the switches stay with the places, not the songs. If you remove the mod, its switches are kept for when you
install it again.

## Replace one of the game's songs

```toml
[override]
"ssx:music/licensed/145" = "music/my_song.ogg"
```

This plays your file in place of "Stay Gold". The song keeps its title, artist and event types in the music menu and
in the pick. To change them, point the entry at a `music.toml` instead:

```toml
type = "song"
file = "music/my_song.ogg"
Artist = "Your Name"
Title = "My Song"
```

`gain` and `loop` work here too; `drops` and `menu` only work for songs you add.

| Id | Artist | Title |
|---|---|---|
| `ssx:music/licensed/145` | The Big Pink | Stay Gold |
| `ssx:music/licensed/146` | Camo & Krooked | Breezeblock |
| `ssx:music/licensed/147` | Camo & Krooked | Portal |
| `ssx:music/licensed/149` | Dels | Capsize feat. Joe Goddard and Roots Manuva |
| `ssx:music/licensed/150` | Digitalism | Blitz |
| `ssx:music/licensed/152` | DJ Shadow | I Gotta Rock (Irn Mnky Swagger Mix) |
| `ssx:music/licensed/155` | Felguk feat. Example | Plastic Smile |
| `ssx:music/licensed/156` | Flux Pavilion | I Can't Stop |
| `ssx:music/licensed/157` | Foster The People | Houdini |
| `ssx:music/licensed/158` | Handsome Furs | Damage |
| `ssx:music/licensed/159` | The Herbaliser | What You Asked For |
| `ssx:music/licensed/160` | The Hives | 1000 Answers |
| `ssx:music/licensed/161` | Hyper | Accelerate |
| `ssx:music/licensed/162` | J Boogie's Dubtronic Science | Magik (Egyptian Lover Remix) |
| `ssx:music/licensed/164` | Kid Digital | Done With That feat. Profit |
| `ssx:music/licensed/165` | Lateef The Truthspeaker | Oakland |
| `ssx:music/licensed/166` | Nero | Scorpions |
| `ssx:music/licensed/167` | Noisia | Machine Gun |
| `ssx:music/licensed/168` | Pretty Lights | Hot Like Dimes |
| `ssx:music/licensed/169` | Run-DMC | It's Tricky (SSX Pretty Lights Remix): never picked, not in the menu |
| `ssx:music/licensed/170` | Raffertie | Twitch (It Grows And Grows SSX Version) |
| `ssx:music/licensed/171` | Skrillex | Scatta feat. Foreign Beggars & Bare Noize |
| `ssx:music/licensed/172` | Styrofoam Ones | Better |
| `ssx:music/licensed/173` | The Naked & Famous | Young Blood |
| `ssx:music/licensed/174` | The Qemists | Bones feat. Kellermensch |
| `ssx:music/licensed/175` | The Qemists | Lifeline |
| `ssx:music/licensed/176` | The Qemists | Stompbox |
| `ssx:music/licensed/177` | Theophilus London | I Stand Alone (Ocelot Mix) |
| `ssx:music/licensed/179` | TRS-80 | Mirage |
| `ssx:music/licensed/180` | Turbowolf | A Rose for the Crows |
| `ssx:music/licensed/181` | Two Door Cinema Club | Something Good Can Work (The Twelves Remix) |
| `ssx:music/licensed/182` | Wretch 32 | Traktor |
| `ssx:music/licensed/183` | Zion I and The Grouch | Drop It On the 1 |
| `ssx:music/licensed/186` | Noisia | Could This Be |
| `ssx:music/licensed/187` | The Prototypes | Your Future |
| `ssx:music/licensed/188` | Konrad Old Money | Big Error |

## Replace the menu music

```toml
[override]
"ssx:music/pathfinder/ssx_fe/0" = "music/menu.ogg"
"ssx:music/pathfinder/ssx_fe/1" = "music/menu.ogg"
```

The menu music has two streams, and the game cross-fades between them as you move through the menus. Stream `0`
plays at the start, in the welcome hub and on the equipment screens. Stream `1` plays in the other menus and while
a level loads. Each stream you replace plays your file on a loop. To have one song everywhere, point both at the same
file, as above.

## Replace the Deadly Descent music

The Deadly Descent music is `ssx:music/pathfinder/ssxdd/<track>`:

| Track | What |
|---|---|
| `0` | the main music of every descent (each chapter plays its own song from it) |
| `1` to `10` | each chapter's Tricky stinger: 1 Alaska, 2 Rockies, 3 Patagonia, 4 Antarctica, 5 Kilimanjaro, 6 Siberia, 7 Himalayas, 8 New Zealand, 9 Alps, 10 Lhotse |

### A looped file

`"ssx:music/pathfinder/ssxdd/0" = "music/descent.ogg"` plays your file on a loop in every descent. The game still
decides when the music starts, how loud it is, its fades, and the tape stop when you die. With a `music.toml` you can
also set the loop and the volume:

```toml
type = "track"
file = "music/descent.ogg"
loop = [0.0, 96.0]       # default: the whole file
gain = 1.0               # 0 to 4
```

A track can also be split into sections (`[[section]]` with a `node`), but that needs the node numbers of the game's
music graph, and no released tool lists them yet. Use a loop or the score below.

### An interactive score

An interactive score replaces the descent's whole score and only goes on track `0`. The game's music events switch
its sections, play its stingers and fade its layers:

```toml
"ssx:music/pathfinder/ssxdd/0" = "music/dd_score.toml"
```

`music/dd_score.toml`:

```toml
type = "interactive"
bpm = 120                # needed for when = "bar"
beats_per_bar = 4
start = "intro"

[[layer]]                # a stem played in step with its section
name = "drums"
level = 0.0

[[section]]
name = "intro"
file = "music/intro.ogg"

[[section]]
name = "main"
file = "music/main.ogg"
layers.drums = "music/main_drums.ogg"

[[section]]
name = "danger"
file = "music/danger.ogg"

[[section]]
name = "super"
file = "music/super.ogg"

[[stinger]]
name = "tricky"
file = "music/tricky.ogg"

[events]
Music_Intro = { section = "intro" }
Music_Start = { section = "main", when = "bar" }
Danger_Zone = { section = "danger", when = "bar" }
Tricky_A = { stinger = "tricky" }
Tricky_B = { section = "super", hold = true }
Music_Event_B = { section = "main", when = "bar" }
Music_WTF_REV = { section = "danger", hold = true }
Music_Return = { section = "@held" }
Outro_Win = { stop = 3.0 }
Outro_Death_fx = { pitch = 0.0, fade = 2.0, stop = 2.0 }
Music_Restart = { stop = 2.0 }

[control]
10 = { layers = { drums = 0.0 }, fade = 1.0 }
50 = { layers = { drums = 1.0 }, fade = 1.0 }
```

**The score:**

| Key | Default | What |
|---|---|---|
| `bpm` | none | 20 to 400; needed for `when = "bar"` |
| `beats_per_bar` | `4` | 1 to 16 |
| `start` | the first event's section | the section that plays first |
| `gain` | `1.0` | 0 to 4 |
| `[[layer]]` | | `name`, and `level` (0 to 1, default 1): a stem that plays in step with its section. At most 8 |
| `[[section]]` | | `name`, `file`; `layers.<layer> = "<file>"` (a stem as long as the section's file); `loop = [start, end]`; `repeat` (default `true`: the section loops); `next = "<section>"` (after a section with `repeat = false`). 1 to 64 |
| `[[stinger]]` | | `name`, `file`: a one-shot played over the music. At most 64 |

Names of sections, layers and stingers use `a-z 0-9 _`.

**What an event or a control level can do** (any combination):

| Key | What |
|---|---|
| `section` | switch to this section, or `"@held"` to go back to the section saved by `hold` |
| `when` | `"now"` (default), `"bar"` (at the next bar) or `"end"` (when the playing section ends) |
| `hold` | `true`: save the playing section first, for a later `"@held"` |
| `stinger` | play this stinger |
| `layers` | `{ drums = 1.0 }`: layer levels, 0 to 1, reached over `fade` |
| `fade` | seconds, 0 to 60 |
| `volume` | the score's volume, 0 to 1, over `fade` |
| `pitch` | the playback speed, 0 to 4, over `fade`. `0` is a tape stop |
| `stop` | fade out over these seconds and stop |

**`[control]`** reacts to the intensity the descent sets (0 to 127): the highest entry at or below the level the
game sends applies. The descents send 10, 50 and 100.

**The events the descents send:**

| When | Event |
|---|---|
| the run starts (the intro scene) | `DD_ID_01` … `DD_ID_10` (the chapter's song), `Music_Intro`, control 10 |
| the intro scene ends | `Music_Start` |
| the chapter's danger (rocks, wingsuit, cold, grinding, long airtime, low oxygen) rises or falls | control 50, 100 or 10 |
| no armour left (Alps) | `Danger_Zone` |
| Tricky | `Tricky_A` |
| Super Tricky | `Tricky_B` |
| Super Tricky ends | `Music_Event_B` |
| a rewind plays backwards | `Music_WTF_REV` |
| the rewind ends | `Music_Return` |
| oxygen almost gone (Himalayas) | `Music_WTF_B` |
| the finish | `Outro_Win` |
| the run failed | `Outro_Death_fx` (most chapters), `Outro_Death` (Patagonia), `Music_WTF_A` (Lhotse) |
| restart or quit | `Music_Restart` (most chapters), `Music_STOP` (Kilimanjaro), `Music_Fade_Out_B` (the foreshadow descent) |

`Music_Hover_Loop`, `Music_Event_A`, `Music_Event_C`, `Outro_Lose`, the `Intensity_*`, `Music_Vol_*`,
`Music_Fade_In_*`, `Music_Fade_Out_A` and `Music_Fade_Out_C` exist but no descent sends them. An event can also be
written as its value, `0x` and 8 hex digits.

A score's files are loaded whole when the level loads, so keep them short: sections of a few bars and stems of the
same length. Each minute of stereo audio takes about 20 MiB.

## Limits

| What | At most |
|---|---|
| a music file | see the table in step 1 |
| songs in a playlist | 1 024; `drops` 1 024 |
| one level's mod music | 1 GiB and 2 048 files. Songs count their file size; tracks and scores count decoded (about 20 MiB a minute). An entry that does not fit is left out, the game's music plays, and the log says why. If you have many songs, split them into several playlists: entries are taken in the order of their ids, so only the last ones are left out |
| a package | [Mod Limits](Mod-Limits): 2 GiB, 65 536 files |

## When your music does not play

| What you see | Why, and the fix |
|---|---|
| `"music/third.opus" is not a music file (.ogg .flac .wav .mp3 .m4a .toml)` | Opus, WMA and others are not read: convert the file (step 1) |
| `named MP3, but its content is AAC (M4A)` | the file's extension does not match what it holds: rename it (`.m4a` here) |
| `packet 1 is not the Vorbis identification header` | the `.ogg` holds Opus audio or a cover picture: convert it with `-vn -c:a libvorbis` |
| `6 channels (taken: [1, 2])` | surround audio: convert it with `-ac 2` |
| `contains ' ' (allowed: A-Z a-z 0-9 _ . + -)` | a space in the file name: rename the file |
| ``unknown field `title`, expected one of …`` | the field names are case-sensitive: `Title`, `Artist`, `RaceIt` … |
| `the MD5 of the audio is not stated` | a FLAC file without its checksum: convert it again with FFmpeg or `flac` |
| `loop: [start, end] in seconds, start from 0 and below end` | `start` must be below `end` |
| the id shows under **Ids nothing below them has** (launcher, What the game will mount) | a typo in an `[override]` id: check it against the table above |
| your songs rarely come up | they share the pick with the game's songs: `replace = true`, or switch the game's off in the music menu |
| no song of yours at all | the mod is switched off on **CONTENT → Mods**, the song is switched off in the music menu, its `drops` exclude the drop, or it is a Deadly Descent (those play their own music) |

## Rights

Only put music in a mod that you may share: your own songs, or music whose licence lets you pass it on. The game's
own songs belong to their owners: a mod may name them by id, but never contain them. A server that sends your mod to
its players shares the music too.

## See also

- [Making a Mod](Making-a-Mod): the first mod, `--mod-dev` and packing
- [Making a Map](Making-a-Map): a map's `music` key picks a song or a playlist for the map
- [Client Script API](Client-Script-API): `playMusic(id)` plays a song from a script
- [Load Order and Priorities](Load-Order-and-Priorities): two mods that replace the same song
