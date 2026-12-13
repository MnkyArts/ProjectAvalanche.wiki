# Rendered Textures

A package can replace a texture with a picture the game **renders** of a 3-D subject instead of a picture file: every
equipment icon drawn from the item's own model, a portrait drawn from a rider. You write a **recipe**; the game renders
it the first time the texture is drawn, keeps the picture on disk, and draws the kept picture at every later start
until something the picture was made of changes.

Recipes need API level 2 (`api = 2` in `[resource]`) and no permission. The renderer is the one of
[Model Views](Model-Views): a recipe takes the same fields as a script's view options and follows the same rules.

## A recipe

A recipe is an `[override]` entry whose value is a table `render`:

<!-- file: iconpack/resource.toml -->
```toml
[resource]
name = "iconpack"
version = "1.0.0"
api = 2
description = "Every equipment icon drawn from the item's own model."

# the 910 board icons: from below (the base's art), close enough to fill the width
[override."ssx:texture/fe/assets/equipmenticons/*_board_*".render]
camera = { pitch = -89, distance = 1.9 }
width = 84
height = 48

# the 384 suit icons, tops and bottoms: the waist, close, as the disc's (the store draws a suit's top over its
# bottom, so both take one camera); the target is a point in the riders' space, 1 m above the feet
[override."ssx:texture/fe/assets/equipmenticons/*_top_*".render]
camera = { pitch = 5, target = [0, 1.0, 0], distance = 0.6 }
width = 84
height = 48

[override."ssx:texture/fe/assets/equipmenticons/*_bottom_*".render]
camera = { pitch = 5, target = [0, 1.0, 0], distance = 0.6 }
width = 84
height = 48

# the rest: the gear
[override."ssx:texture/fe/assets/equipmenticons/*".render]
width = 84
height = 48
```

The key names the texture it replaces: a texture id, or a pattern of texture ids (`*` within a folder name, `**` for
any number of folders, `?` one character, `[a-z]` one of a set). A pattern must match at least one texture. Recipes
are taken in the order you write them: a texture two of your recipes match is the first one's, so write a narrower
pattern above a wider one (above, the boards and the suits get their own cameras before `*` takes the rest: with
the default camera, level with the subject, a board lies flat and shows as a line, and a suit's top or bottom alone is
fitted whole, small in the icon).

A camera's `target` is a point in the subject's own space (a rider's: metres, the feet at 0). The disc's suit icons
frame each rider's own waist, and the waists are not at one height: the target that frames a rider as the disc does
runs from about 0.9 m (Mac, Tane) to 1.15 m (Elise). One shared target frames some riders a little high or low; to
match each rider, write that rider's recipes above the shared ones, such as `"…/equipmenticons/elise_top_*"` and
`"…/equipmenticons/elise_bottom_*"` with `target = [0, 1.15, 0]`.

| Field | Type | What |
|---|---|---|
| `width`, `height` | 1 to 1 024 | the picture's size in pixels (required) |
| `rider`, `suit`, `board`, `gear`, `item`, `model`, `material`, `object` | ids | what the picture shows, as in a [view](Model-Views#what-a-view-shows) |
| `anim`, `hold` | an `anim` id, seconds | the pose: the clip held at `hold` seconds (else its first frame) |
| `lighting` | a `lighting` id | the light (`ssx:lighting/default_lighting` by default) |
| `camera` | `{ yaw?, pitch?, distance?, target? }` | the camera, as a view's |
| `wearer` | a `character` id | with no subject: who wears a pictured item |

**No subject:** a recipe without subject fields renders what the game pictures with the texture. Today that is the
equipment icons (`ssx:texture/fe/assets/equipmenticons/<name>`): each icon shows the look whose equipment record names
it, worn alone by its own rider, else by `wearer`, else by Alex. Boosts, smoke and geotags have no model, nor have
Tane's and Eddie's armor (the disc has a protection model for the ten other riders only); their icons keep their own
picture, and the log says why. The six `pulsegoggles<N>` and five `headlamp_<colour>` icons render alike: each rider
wears one goggles model and one lamp model for every colour, and the game colours them only in a ride (the goggles'
screen effect, the lamp's light), never on the model. A wingsuit draws folded (the pack and the handles): the game
shows its fabric only while the rider flies. Any other texture needs subject fields:

```toml
[override."ssx:texture/fe/assets/riderportraitslarge/locked/elise".render]
rider = "ssx:character/elise"
anim = "ssx:anim/elise/neut_outro_sc01_snow_elise_p00"
hold = 3
camera = { yaw = 20, pitch = 5, target = [0, 1.15, 0], distance = 2.6 }
width = 88
height = 256
```

That is Elise's card on an Explore drop's rider select while she is not yours: standing (her neutral outro clip held
at 3 s), head to shins, as the disc's cards are. Without `anim` a rider stands in its bind pose, arms held out, and
without `distance` the camera fits the whole figure into the picture's narrow side, small in an 88 × 256 card.

A recipe replaces a texture of the game or of another package, never one of your own (`[add]` is for files). A
texture your package also replaces with a file stays the file's.

## When it renders

- The first time the texture is drawn, the game looks for a kept picture. While none is ready the texture below is
  drawn (the disc's), and the picture renders in the background: one at a time, at most two a second.
- Kept pictures live in `<app folder>/Cache/Renders/`, at most 256 MiB; the least recently drawn go first.
- A kept picture is drawn again without rendering while the recipe, the game's version, the data folder and every
  piece of content the render read (the models, textures, materials, records) are unchanged. Change one item's model
  and only the pictures that read it render again. A damaged cache file is thrown away and rendered again.
- With `--mod-dev`, saving a package's file renders the pictures that read it again while the game runs.

## Limits

| What | Limit |
|---|---|
| a picture's side | 1 to 1 024 pixels |
| renders | one at a time, two started a second |
| a subject | the [Model Views](Model-Views) caps (triangles, mesh and texture memory); past them the picture is not rendered, the log names the numbers, and the texture below stays |
| textures a package replaces | 16 384, files and recipe textures together |
| the cache | 256 MiB |

A picture made of content a script changes while it runs is drawn but rendered again at the next start.

## Checks

`ssx-assets mod check` (see [Mod Tools](Mod-Tools)) and the game refuse each of these, naming the line and column:

- a subject id nothing provides, or of the wrong kind (`item = "ssx:model/x"`)
- a texture id nothing provides, or a pattern that matches no texture
- a side past 1 024, a missing `width` or `height`, an unknown field
- a package whose file overrides and recipe textures pass 16 384
- `render` beside a file, in `[add]`, or for your own namespace

For a recipe without a subject `mod check` also says how many of its textures picture a look, and names those that
picture none and those whose look has no model (on the disc `tane_armor_0` and `eddie_armor_0`, by their look's id).

## Online

Rendered textures follow the **view** rules on a server: under `client_mods = "presentation"` or `"none"` your
rendered textures are switched off for the session (the chat names them) and the textures below are drawn; under
`"any"` they stay. A server's own resources can carry recipes; every player renders them. Rendered textures are not
part of the simulation id: an offline result ridden with an icon pack is not marked as modded.
