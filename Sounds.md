# Sounds

A package can change what the game's sounds play (the board, the rider, the avalanche, the helicopter, the HUD, the
menus, the speech) and add sounds of its own for its scripts to play. **When** a sound plays stays the game's: its
programs start, stop, pitch and level the voices; your files are what they play. Songs are on
[Adding Music](Adding-Music) and [Music Player](Music-Player).

## Ids

| Ids | What |
|---|---|
| `ssx:sound/sfx/…`, `ssx:sound/tuna/…` | the game's effects and game events (`ssx-assets content ids --kind sound`) |
| `ssx:sound/speech/<lang>/…` | the pilot's and the riders' speech, per language |
| `<package>:sound/<path>` | a sound of your own, by `[add]` |

`ssx-assets content export <id>` writes what a sound plays from your copy of the game (its samples and a
`sounds.toml` naming its voices), for you to listen to and replace.

## Replacing a sound

Name a file or a `sounds.toml` in `[override]`:

```toml
[override]
"ssx:sound/sfx/boardsfx/sfx_board" = "sounds/carve.toml"
"ssx:sound/speech/eng/pilot_and_rider_eventdef_eng/vox_character_tumble" = "sounds/my_tumble.ogg"
```

One audio file is the same as a `sounds.toml` with only `files` and the defaults below.

### `sounds.toml`

| Key | Type | Default | What |
|---|---|---|---|
| `files` | list of 1 to 256 paths | (required) | the audio files of your package |
| `variation` | `"random"` or `"sequential"` | `"sequential"` | which file each start plays |
| `volume` | 0 to 4 | 1 | a factor on the game's volume |
| `pitch` | `[low, high]`, 0.25 to 4, low not above high | `[1, 1]` | a factor drawn per start, on the game's pitch |
| `loop` | `"disc"`, `true`, `false` | `"disc"` | `"disc"`: loops where the game's sample loops |
| `voices` | list of the game's mixer voices | all | only these voices of the sound (`content export` names them) |
| `players` | list of `{ bank, module, player }` | all | or only these players |
| `others` | `"keep"` or `"mute"` | `"keep"` | the sound's other voices |
| `bus` | a mixer bus of the game | the voice's | play on another bus |
| `attenuation` | one of the game's 3-D emitters | none | play in 3-D through an emitter (`boarder_board_center`, `rider_voice`, …) |

`loop`, `voices`, `players`, `others`, `bus` and `attenuation` are for the game's effects only: a speech line plays on
its event's voice, and a sound of your own has no game voices. Every key is checked with its line and column; unknown
keys are refused.

### Audio files

| Format | Extensions | Notes |
|---|---|---|
| Ogg Vorbis | `.ogg` | one stream |
| FLAC | `.flac` | |
| WAV | `.wav` | PCM 8, 16, 24 or 32 bit, or 32-bit float |
| MP3 | `.mp3` | MPEG-1, -2 or -2.5 Layer III, one rate and channel count throughout; ID3 tags allowed; not two files joined |
| AAC | `.m4a` | AAC-LC, one or two channels, one track; not fragmented |

MP3 and AAC are read since this release, at any `api` level.

| Cap | A sound | A song |
|---|---|---|
| file | 64 MiB | 256 MiB |
| channels | 1, 2, 4 or 6 | 1 or 2 |
| rate | 8 000 to 192 000 Hz | 8 000 to 192 000 Hz |
| length | 120 s | 30 minutes |

Files are decoded whole and checked to their end (a damaged file is an error with its reason), then converted to the
game's rate once. A level takes at most 512 MiB of sound samples (at 48 kHz) and 4 096 files from all packages; past
that, the rest play the game's sounds, with the reason in the log, in `mod check` and on the `--mod-dev` overlay.

## Sounds of your own

```toml
[add]
"sound/horn" = "sounds/horn.ogg"
```

Your scripts play them: `playSound("<package>:sound/horn")` on the screen, `playSound(id, position)` at a point in the
world ([Client Script API](Client-Script-API#sound-music-camera-messages)). At level 2 `playSound` also plays the menus' own sounds: `"move"`, `"select"`, `"back"`.

## Example: new carve sounds and a horn

`ssx-assets mod new board-sounds --template sound` makes the carve replacement with a whoosh it makes itself; the horn
and the script are added by hand.

```text
board-sounds/
  resource.toml
  sounds/carve.toml
  sounds/carve_01.wav      (the template's whoosh)
  sounds/horn.wav          (your sound)
  client/main.luau
```

<!-- file: board-sounds/resource.toml -->
```toml
[resource]
name = "board-sounds"
version = "1.0.0"
title = "Board Sounds"
authors = ["Your Name"]
description = "A whoosh on the board's carves, and a horn on F8."
api = 1
type = "mod"

# Replace what the game's sounds play: `ssx-assets content ids --kind sound` lists them.
[override]
"ssx:sound/sfx/boardsfx/sfx_board" = "sounds/carve.toml"

# Sounds of your own: <this package>:sound/<name>.
[add]
"sound/horn" = "sounds/horn.wav"

[scripts]
client = ["client/main.luau"]
```

<!-- file: board-sounds/sounds/carve.toml -->
```toml
# What the board's carve voices play (the board's other voices — glides, debris — stay the game's).
# files: OGG Vorbis, FLAC, WAV, MP3 or AAC (.m4a); 1, 2, 4 or 6 channels (AAC 1 or 2), 8 to 192 kHz, at most 120 s.
files = ["sounds/carve_01.wav"]
variation = "random"            # random | sequential: the file each voice start plays
volume = 1.0                    # a factor on the game's volume (0 to 4)
pitch = [0.97, 1.03]            # a factor drawn per start, on the game's pitch (0.25 to 4)
loop = "disc"                   # "disc": loops where the game's sample loops; true | false
# The voices the set replaces, by the game's mixer voice (`content export` names each player's):
voices = ["Board_Packed_Glide_Carve_Voice", "Board_Powder_Glide_Carve_Voice", "Board_Ice_Glide_Carve_Voice", "Board_Rock_Glide_Carve_Voice"]
others = "keep"                 # keep | mute: the id's other voices
# bus = "Board_BUS"             # a bus of the game's mixer instead of the voice's own
# attenuation = "boarder_board_center"   # or 3-D through one of the game's emitters
```

<!-- file: board-sounds/client/main.luau -->
```lua
--!strict
-- Board Sounds: F8 plays the package's own horn, at the rider during a ride.

local HORN = "board-sounds:sound/horn"

bindKey("f8", "down", function()
    local rider = getLocalRider()
    local state = if rider then getRiderState(rider) else nil
    local ok = playSound(HORN, if state then state.position else nil)
    print(`board-sounds: horn {if ok then "played" else "not played"}`)
end)
```

**What you hear.** In a ride the board's carves whoosh; the glides and the debris are the game's. F8 sounds the horn
at the rider, and the script logs `board-sounds: horn played`. The game's log names the replacement when it is loaded
and the first time each of the board's sound banks plays it (here on packed snow, then on rock):

```text
mods: board-sounds (board-sounds/, priority 0): sound ×2
content: sounds (speech eng): 1 effects and 0 speech events replaced, 288000 bytes of samples; 1 added sounds kept for scripts; 0 not taken
sfx   11.413 s  override ssx:sound/sfx/boardsfx/sfx_board (board-sounds) for SFX_Board: board_packed m3 p5 plays sounds/carve_01.wav × 1.018
sfx   17.365 s  override ssx:sound/sfx/boardsfx/sfx_board (board-sounds) for SFX_Board: board_rock m2 p5 plays sounds/carve_01.wav × 0.975
```

### Variations

- **Mute a sound:** a `sounds.toml` with a short silent file and `others = "mute"`.
- **Several takes:** `files = ["sounds/a.ogg", "sounds/b.ogg", "sounds/c.ogg"]` with `variation = "random"`.
- **Your own voice lines:** override the speech events of the language you record (`ssx:sound/speech/eng/…`).

## Next

- [Adding Music](Adding-Music), [Music Player](Music-Player)
- [Mod Limits](Mod-Limits)
