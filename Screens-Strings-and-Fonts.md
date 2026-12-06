# Screens, Strings and Fonts

The game's menus and HUD are Flash movies with ActionScript 2. A package can replace a screen with a movie of its own,
translate or reword the game's texts, add texts of its own, and add fonts for characters the game's fonts lack.

## Ids

| Kind | Ids | |
|---|---|---|
| `ui` | `ssx:ui/views/mainmenu`, `ssx:ui/components/dockfe` … (263) | the game's screens and components (`content ids --kind ui`) |
| | `ava:ui/views/<view>` | the port's own screens (`ava_hub`, `ava_options`, `ava_maps`, `ava_browser`, `ava_players`, `ava_chat` …) |
| | `<package>:ui/<path>` | a movie of yours, by `[add]` |
| `string` | `ssx:string/<key>` | the game's texts (4 788 keys, `TXT_…`) |
| | `ava:string/txt_ava_…` | the port's texts |
| | `<package>:string/<key>` | a text of yours |
| `font` | `ssx:font/na/din_mittelschrift_std` … | the game's font library (`na` and `jp`) |
| | `<package>:font/<name>` | a font of yours |

## Screens

```toml
[override]
"ssx:ui/views/mainmenu" = "ui/mainmenu.swf"

# Every movie is a program: declare each one.
[actionscript]
files = ["ui/*.swf"]
```

- A movie is `.swf` or `.gfx` (uncompressed or zlib-compressed; LZMA is refused), Flash 7 to 10, **ActionScript 2
  only** (an ActionScript 3 movie is refused).
- `content export ssx:ui/views/<screen>` writes a screen from your copy of the game, to open in a SWF editor and learn
  from. A replacement is usually a view of the game's framework class (`ux.view.View`) that answers the same calls.
- Undeclared movies are an error. The launcher's Mods page says the package "contains ActionScript"; servers do not
  run packages' movies.
- `ssx-assets mod new my-menu --template ui` makes a working main menu of its own (`ui/mainmenu.swf`) with a README.

**The sandbox.** Your movie runs in the same player as the game's, inside caps. Past any of them it is **stopped** and
the game's own screen comes back where it stood, with the reason in the log:

| Cap | Value |
|---|---|
| a movie file | 8 MiB, and 8 MiB inflated |
| work in one frame (actions, and the work of the functions it calls) | 1 000 000 |
| calls into the game in one frame | 1 024 |
| call depth | 255 |
| a string; an array's length; an object's properties | 1 MiB; 1 048 576; 65 536 |
| instances it makes | 16 384 |
| the bridge to your Luau scripts | 64 values and 64 KiB a call, 1 MiB a frame, 256 callbacks a movie |

The bridge (`flash.external.ExternalInterface`) is on [Disc Screens from Scripts](Disc-Screens-from-Scripts#the-movie-bridge).
For pictures and movies in the menus' background, see [Movies](Movies) and
[Player Files and Images](Player-Files-and-Images).

## Strings

A package's texts are the files `strings/<lang>.toml`, one per language: `en`, `fr`, `de`, `es`, `it`, `ja`. No
manifest entry names them.

| Key | What |
|---|---|
| `TXT_…` (any case) | replaces the game's text of that key |
| `TXT_AVA_…` | replaces the port's text |
| `"<other package>:string/<key>"` (quoted) | translates another package's text into this file's language |
| anything else (`greeting`, `rider_name`) | a text of your own: `<package>:string/<key>` |

**Which text shows.** For the language played: the strongest package that has the key in that language, else the
strongest that has it in English, else the game's. A text of your own without an English one is a warning.

**Placeholders and buttons.** The game fills `%1d`, `%2s` … into its texts and draws `^A^`, `^RT^` … as button
icons. A replacement must keep the base text's placeholders (the same numbers, each with the same letter) and its button
tokens; `mod check` compares them with the game's text in that language. Your own texts carry none.

**Markup.** `<p>`, `<br>`, `<b>`, `<i>`, `<u>`, `<font>` and `<textformat>` with their usual attributes; at most 64
tags, nested 16 deep, closed in order. A `<` not followed by a letter or `/` is text.

**Caps.** 16 384 texts a file; a key 128 bytes; a text 4 096 bytes and 64 lines; no control characters but line
feed, carriage return and tab.

## Fonts

```toml
[add]
"font/demo" = "fonts/demo.ttf"                                 # a fallback for characters the game's fonts lack
[override]
"ssx:font/na/din_mittelschrift_std" = "fonts/my_font.otf"      # every screen naming that font draws with yours
```

- TrueType or OpenType (`.ttf`, `.otf`), one font a file (a collection is refused); at most 32 MiB.
- An added font is a fallback: a character no font of a text has is drawn with the first package font that has it,
  in package order, then with the fonts the port ships. Names and chat draw with them too.
- Right-to-left text and scripts that need shaping are shaped with your font.
- The font must be yours to share (its licence). `mod new my-font --template font` makes a small font of a few Greek,
  Cyrillic and Polish capitals.

## Example: new words for the main menu, in English and German

`ssx-assets mod new my-words --template strings` makes these two tables.

```text
my-words/
  resource.toml
  strings/en.toml
  strings/de.toml
```

<!-- file: my-words/resource.toml -->
```toml
[resource]
name = "my-words"
version = "1.0.0"
title = "My Words"
authors = ["Your Name"]
description = "Explore becomes Free Ride, in English and German."
api = 1
type = "mod"

# The string tables are the files strings/<language>.toml: no entry names them.
```

<!-- file: my-words/strings/en.toml -->
```toml
# The package's strings in English (a key of the game's: `TXT_…`, any case; any other key is the package's own,
# looked up by its id "<package>:string/<key>"). A language without a key falls back to English, then to the game's.
# Keep a game's string's placeholders (%1s, %2d …) and button tokens (^A^ …): mod check compares them.
TXT_M_GLOBE_EXPLORE = "FREE RIDE"
TXT_MAIN_MENU_EXPLORE_PROGRESS = "Medals on %1d of %2d drops"
TXT_HUD_TRICK_COMBO_DEPOSIT = "%1s COMBO BANKED"
TXT_REMAINING = "to go"
greeting = "Hello from a package"
```

<!-- file: my-words/strings/de.toml -->
```toml
# The package's strings in German (strings/de.toml); the game's languages: en fr de es it ja.
TXT_M_GLOBE_EXPLORE = "FREIE FAHRT"
TXT_HUD_TRICK_COMBO_DEPOSIT = "%1s KOMBO GESICHERT"
TXT_REMAINING = "übrig"
```

**What you see.** On **SSX HOME** the second entry reads **FREE RIDE** with "Medals on 0 of 153 drops" under it: the
game's `EXPLORE` and its progress line, from your English table, the placeholders filled in with your profile's
numbers.

`ssx-assets mod check my-words` prints:

```text
check: 0 errors, 0 warnings, 0 notes; 3 files compared with the disc's and the exports' hashes (0 below 64 bytes not compared)
```

### Variations

- **A whole translation:** one `strings/<lang>.toml` with every key you translate; keep each placeholder.
- **Translate another mod:** `"sam-rider:string/bio" = "…"` in your `strings/fr.toml`.
- **A name in another script:** add a font that has its characters, and names and chat draw them.

## Next

- [Disc Screens from Scripts](Disc-Screens-from-Scripts): draw on the game's screens without replacing them.
- [Menu Flow](Menu-Flow): popups, view models and navigation.
- [Native Menus](Native-Menus): menus from a script, without Flash.
