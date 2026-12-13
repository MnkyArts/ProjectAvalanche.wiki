# Installing Mods

Mods are installed and managed on the launcher's **CONTENT** page, section **Mods**. The game loads the switched-on mods
at its start.

## Install

1. Open the launcher's **CONTENT** page, section **Mods**.
2. **Install .zip…** for a mod you downloaded, or **Install folder…** for a mod folder.
3. The launcher checks the whole package ("Installing and checking…"): its files, its `resource.toml`, and every
   file an entry names, decoded within the [limits](Mod-Limits). If it passes, the package is copied into your mods
   folder, listed last and switched on ("Installed Neon board 1.0.0 (3 files) and switched it on."). The check's notes
   and warnings follow that line: the first three in the message, and when there are more, the first 40 of them
   under **Remarks of the install** below it (with the count of the rest). If it does not pass, nothing is installed and every problem is shown with its
   file and line:

   ```text
   …: the package does not pass its check:
   resource.toml:4:1: error: unknown field `titel`, expected one of `name`, `version`, `title`, `authors`, `description`, `api`, `type`, `priority`
   ```

   A mod with scripts also says what it can do, right under the install line: "What it can do: Without asking, it has
   its own menus, music, sounds, drawing over the screen and changes to the look. It also can change your profile
   (credits, riders' XP and levels, items)." The game does not tell it again ([Mod Permissions](Mod-Permissions)).

4. If a package of the same name is installed, the launcher asks first ("Replace neon-board 1.0.0?"). **Replace**
   moves the installed version to the system's trash (where there is none, it is deleted) and puts the new one in its
   place on the list.

## From the mod index (Browse)

The launcher shows the project's mod index as the website's browser does, so you do not have to find a download
yourself:

1. On **CONTENT**, section **Mods**, choose **Browse the mod index** (or open an **Open in launcher** link from the
   website, `avalanche://mod/<name>`, which opens that mod's page). The page takes the whole window while you browse;
   **Back** (Esc, or a pad's B) leaves it, a mod's page first to the list and the list to your installed mods.
2. The **list** has a tab per kind (All, Maps, Gamemodes, Scripts, Libraries) with the number of mods in each, and the
   filters at the left: what a mod **contains**, how it behaves **on servers** (looks only, or changes the ride), what
   to **leave out** (client scripts, shader code, ActionScript menus), its **category** and whether its **licence is
   open**. Each shows how many mods it would leave; **Clear all** undoes them. **Search** looks in the titles, names,
   authors, summaries, categories and contents; **Sort** switches between relevance, downloads, recently updated and
   newest; **List / Gallery** switches the rows for cards. Each row shows the icon, title, author, a summary, the tags
   and the downloads and date; a mod you installed from the index says **INSTALLED**, or **UPDATE** when a newer
   version is listed. A page shows 20 mods. A keyboard and a pad work the whole page: the arrows move between the
   controls (the filter column and the results are its two columns) and the page follows the one you are on, **Enter**
   or the pad's **A** presses it (a mod's row opens its page), **Esc** or **B** goes back a level, **Q / E** (the pad's
   **LB / RB**) turn the tabs, and **Left / Right** turn the sort. Every control the keys are on shows the launcher's
   focus frame.
3. Choose a mod to open its **page**: its summary, downloads and date, what it is tagged with, and on the right
   **Install v<version>** (or **Update to**, when you have an older one; **Beta** when a newer beta exists) with the
   size. **Overview** is the author's README, with how the launcher installs it and the file's SHA-256; **Gallery**
   shows the author's pictures (choose one to see it large: the arrow keys step through them); **Versions** lists every version with its size, and an
   install button in the table's last column where it can be installed (a version that needs a newer script API level
   than this game has says so there); **Changelog** has what changed in each version. The sidebar has the facts: the API level, the checker's
   warnings, whether it changes the ride, what it needs, how many of the game's ids it replaces, what it depends on
   (a dependency's name opens its page), the author's links, and where the mod comes from.
4. **Install** says what the install brings — the package's size, what it contains, what it needs, whether it replaces
   an installed version, and every package it needs with it — and downloads nothing until you agree. It downloads from
   GitHub, checks every file against the size and SHA-256 the index pins, checks the whole set, and installs it in
   dependency order through the same check as **Install .zip…**. If anything does not match, nothing is installed.
5. The index is signed, and the launcher checks the signature before it shows anything: an index it cannot check is
   not shown at all. It is fetched when you open Browse and on **Refresh**, and never kept on disk.

Once a mod came from the index, its row on the Mods list and its page offer **Update to <version>** when the index has
a newer version on the channel it follows (release, or beta — the page switches it); it goes through the same checks and
asks first. The launcher remembers where a folder came from in `mods-origins.toml` beside `mods.toml`; the game never
reads that file, and a folder it does not know (or one you installed by hand over it) never gets an update offer. A mod
you remove takes its record with it.

## The Mods section

**Installed** lists the mods in their load order, one row each with its switch, title and version; the panel at the
right shows the facts of the mod you are on (version, authors, type, priority, folder, what it contains, its patches)
and, for a mod with scripts, what it can do. With a pad: the D-pad moves
between the rows, A switches the mod on or off.

| Control | Does |
|---|---|
| the switch (a click on it, or Enter / A on the row) | switches a mod on or off |
| **Move up** / **Move down** | moves the mod you are on in the load order ([Load Order and Priorities](Load-Order-and-Priorities)) |
| **Reset progress…** | forgets what the active profile keeps of the mod ([below](#reset-a-mods-progress)) |
| **Remove…** | moves the mod's folder to the system's trash and takes it off the list (where there is no trash, it asks to delete it for good). Its check **Also reset its progress in every profile** forgets the mod's progress in every profile first |
| **Forget** | takes a listed mod whose folder is gone off the list |
| **Install .zip…**, **Install folder…** | install, as above |
| **Browse the mod index** | lists the project's mods index and installs from it (above) |
| **Update to \<version\>** | on a mod that came from the index: installs the index's newer version |
| **Open the mods folder** | opens the folder in your file manager |

A mod with GPU code (shader hooks) or ActionScript (menu screens) says so on its row; servers refuse both.

**What the game will mount** works out what the game will load at its start, as the game does (**Back to the
installed mods** returns to the list):

| Section | Lists |
|---|---|
| Skipped at the start | mods the game will not load, with the reason (a missing requirement, a newer API level, a broken file, a blocked file) |
| Blocklists followed | the blocklists the mods were checked against |
| Conflicts (one id from several mods) | each id several mods supply, with the winner |
| Ids nothing below them has | overrides of ids that do not exist: "A typo, or an id of another version: the game uses these files nowhere." |
| Patches of ids nobody provides | patches with nothing to change |
| Replaced in the game | per mod, how many of the game's ids it replaces |
| No effect yet | entries of kinds the game does not read from mods yet |

### Reset a mod's progress

A mod's scores, unlocks and items are kept in `<profile>.mods.toml` beside the profile's save, not in the save
itself. **Reset progress…** on a mod clears them in the **active profile**, without touching other mods. The question
names the profile and has two groups:

| Group | Default | Clears |
|---|---|---|
| **Progress** | on | the mod's events', drops', peaks' and ranges' scores, medals, attempts and visits; its maps' records; its songs' opener marks; what its scripts saved for the profile |
| **Unlocks and items** | off | its riders' unlocks and stats, its items you own, one of its items a game rider wears (that rider gets the game's own back), the items its scripts made |

Credits you spent on the mod's items are not returned, and the game's own save is not changed. Your music menu
switches for its songs stay. The reset is refused while the game plays the profile: close the game first. The file
before the reset is kept beside it as `<profile>.mods.toml.before-reset1` (then `2`, `3`: the newest three are kept),
so you can put it back by hand.

From a terminal: `ssx-assets mod reset <mod> --profile active` (`--items` for the second group, `--dry-run` to only
list what it would clear).

## Where mods live

| | Folder |
|---|---|
| Windows | `%LOCALAPPDATA%\Project Avalanche\Mods\` |
| Linux | `~/.local/share/project-avalanche/Mods/` (`$XDG_DATA_HOME/project-avalanche/Mods/`) |

The list of mods and their order is `mods.toml` in the folder above `Mods`:

```toml
format = 1

[[mods]]
folder = "neon-board"
enabled = true

[[mods]]
folder = "bots"
enabled = true
```

A folder copied into `Mods` by hand shows at the end of the list, switched off, until you switch it on; it has not
been through the install's check, so prefer **Install folder…**. When `mods.toml` cannot be read, the game loads no
mod and the page says why; a change on the page writes it again.

## Starting without mods

`avalanche-game --no-mods` starts the game without the client mods of the list, for when a mod keeps the game from
starting.

## Mods and servers

On a server, the server decides what your mods may do ([Client Mods on Servers](Client-Mods-on-Servers)). The game
puts your mods back when you leave.

## Blocked mods

The game follows the project's blocklist: a mod that holds a blocked file is skipped at the start, with the reason
under **Skipped at the start**.
