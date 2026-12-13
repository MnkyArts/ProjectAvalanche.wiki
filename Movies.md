# Movies

A package can replace the game's movies (the boot movie, the intros, the range movies, the World Tour's endings),
fill the port's slot behind the menu globe with a looping movie, and add movies of its own for its scripts.

## Ids

| Id | What |
|---|---|
| `ssx:movie/<name>` | the game's 37 movies (`ssx-assets content ids --kind movie`): `boot_movie_eng`, `campaignwin` … |
| `ava:movie/fe_background` | the port's slot behind the globe: empty unless a package fills it |
| `<package>:movie/<path>` | a movie of yours, by `[add]` |

`content export ssx:movie/<name>` writes one of the game's movies as WebM from your copy of the game, for your own use:
exported files may not be shipped.

## The format: WebM with AV1 and Vorbis

| | |
|---|---|
| Container | WebM (`.webm`) |
| Video | one AV1 track: Main profile, 8-bit 4:2:0, one operating point, no film grain; 16 × 16 to 1920 × 1080; at most 60 pictures a second |
| Sound | at most one Vorbis track: 1, 2 or 6 channels, 8 000 to 192 000 Hz |
| Length | stated in the file (a movie written to a pipe states none), at most 30 minutes |
| File | at most 512 MiB |

Anything else is refused, and the message says what the file is instead: a movie in the disc's own VP6 format
renamed to `.webm`, an MP4, another codec (`a video track of codec "V_VP9"`). Encrypted blocks, attachments and alpha
are refused too.

**Making one with FFmpeg** (any source FFmpeg reads):

```text
ffmpeg -i my_movie.mov -c:v libaom-av1 -cpu-used 6 -row-mt 1 -tiles 2x2 -crf 30 -b:v 0 -g 150 -pix_fmt yuv420p -colorspace bt709 -color_primaries bt709 -color_trc bt709 -color_range tv -c:a libvorbis -q:a 5 -ac 2 movies/intro.webm
```

`mod check` reads the movie and decodes it to its end, and tells how fast it decodes on your machine. A movie that
decodes slower than real time is a warning: the game then drops pictures to keep the sound's time. A smaller picture
or fewer pictures a second decode faster.

**Where it is decoded.** The game decodes a package's movie in a separate process of its own (`avalanche-movie`,
shipped beside the game). Without it, packages' movies are refused and the game's play.

## Where your movie plays

| Entry | Plays |
|---|---|
| `[override] "ssx:movie/<name>"` | wherever the game plays that movie |
| `[override] "ava:movie/fe_background"` | behind the globe while it shows, in place of the backdrop picture: covering the screen at its own aspect (centred, the edges cut), looping, silent |
| `[add] "movie/<path>"` | where a script names it: `content.override("ava:movie/fe_background", "<package>:movie/<path>")` (level 2, [Player Files and Images](Player-Files-and-Images)) |
| any movie id, yours or the game's | on an anchor of a screen, silent: `movie.play` (level 2, [Movies on an anchor](Disc-Screens-from-Scripts#movies-on-an-anchor)) |

## Example: your own boot movie, and a backdrop behind the globe

`ssx-assets mod new my-movie --template movie` makes `movies/intro.webm` (a 6-second test card the tool draws and
encodes with FFmpeg, which you install; without FFmpeg's `libaom-av1` and `libvorbis` it says so and makes nothing).

```text
my-movie/
  resource.toml
  movies/intro.webm      (the template's test card, or your own)
```

<!-- file: my-movie/resource.toml -->
```toml
[resource]
name = "my-movie"
version = "1.0.0"
title = "My Movie"
authors = ["Your Name"]
description = "A boot movie of my own, and the same movie looping behind the globe."
api = 1
type = "mod"

# WebM: AV1 video with Vorbis sound.
[override]
"ssx:movie/boot_movie_eng" = "movies/intro.webm"
"ava:movie/fe_background" = "movies/intro.webm"
```

**What you see.** The game starts with your movie in place of its intro: the test card, a teal-to-violet gradient with three moving
balls, with its sound. On the globe (here Free Ride's) the same movie loops behind the globe, without sound. The
game's log:

```text
shell: movie boot_movie_eng (ssx:movie/boot_movie_eng of my-movie: AV1 1280 × 720, 6.003 s, Vorbis 2 ch 48000 Hz)
content: ssx:movie/boot_movie_eng plays movies/intro.webm of my-movie: AV1 1280 × 720, 6.003 s, Vorbis 2 channels at 48000 Hz
content: ava:movie/fe_background plays movies/intro.webm of my-movie: AV1 1280 × 720, 6.003 s, Vorbis 2 channels at 48000 Hz
shell: the globe's backdrop plays ava:movie/fe_background of my-movie: AV1 1280 × 720, 6.003 s, Vorbis 2 ch 48000 Hz (looping, without its sound)
```

`ssx-assets mod check my-movie` prints:

```text
my-movie/movies/intro.webm: note: ava:movie/fe_background: WebM: AV1 1280 × 720, 6.003 s, 180 pictures (2 key frames; the largest unit 96626 bytes); Vorbis, 2 channels at 48000 Hz, 354 packets
my-movie/movies/intro.webm: note: ssx:movie/boot_movie_eng: WebM: AV1 1280 × 720, 6.003 s, 180 pictures (2 key frames; the largest unit 96626 bytes); Vorbis, 2 channels at 48000 Hz, 354 packets
my-movie/movies/intro.webm: note: ava:movie/fe_background: decoded to its end: 180 pictures, 288000 sound frames in 0.63 s (285.0 pictures a second, 9.50× real time; a picture's time p50 3.15 ms, p99 7.49 ms)
my-movie/movies/intro.webm: note: ssx:movie/boot_movie_eng: decoded to its end: 180 pictures, 288000 sound frames in 0.66 s (273.7 pictures a second, 9.13× real time; a picture's time p50 3.23 ms, p99 4.69 ms)
my-movie/resource.toml:13:1: note: [override] ava:movie/fe_background: the port's movie slot behind the globe: the movie plays on the front end in place of the disc's backdrop picture (frontend/textures/fe_background) while the globe shows, covering the frame at its own aspect, looping, without its sound
check: 0 errors, 0 warnings, 5 notes; 2 files compared with the disc's and the exports' hashes (0 below 64 bytes not compared)
```

### Variations

- **Replace an intro:** `content ids --kind movie` lists them; the name says where it plays.
- **A movie the player picks:** with `[permissions] files = ["movie"]` a script lets the player give their own `.webm`
  ([Player Files and Images](Player-Files-and-Images)).
- **Pause the backdrop:** `content.setMoviePaused("ava:movie/fe_background", true)` from the package whose run-time
  override fills the slot (level 2).

## Next

- [Screens, Strings and Fonts](Screens-Strings-and-Fonts)
- [Mod Limits](Mod-Limits)
