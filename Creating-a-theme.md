# Creating a theme

This page is for resource pack and modpack makers. A Hudscope theme is a folder in a resource pack with a `theme.json` and PNG files. You can make a whole theme of your own, or replace single graphics of a built-in one. No code and no mod are needed; Hudscope finds the theme when resources load, checks every file and tells you what is wrong.

How the themes look and how players choose them: [[Themes]]. A complete theme with animations, explained file by file: [Example: Steampunk](Example-Steampunk).

## Downloads

| What | Download |
|---|---|
| Templates: every graphic as a 1:1 template with a guide layer, an overview of all parts, the orb frame with its angles, a picture about offsets, a `theme.json` with the default values | [Hudscope-Theme-Templates.zip](https://github.com/Drehverschluss/Hudscope/raw/main/theme-kit/Hudscope-Theme-Templates.zip) |
| Example resource pack "Hudscope Example Theme": a theme of its own (Verdigris) and one replaced graphic of Forge | [Hudscope-Example-Theme.zip](https://github.com/Drehverschluss/Hudscope/raw/main/theme-kit/Hudscope-Example-Theme.zip) |
| Example resource pack "Hudscope Steampunk Theme" (*since 0.5.0*): a complete theme in high resolution and as pixel art, with animations, see [Example: Steampunk](Example-Steampunk) | [Hudscope-Steampunk-Theme.zip](https://github.com/Drehverschluss/Hudscope/raw/main/theme-kit/Hudscope-Steampunk-Theme.zip) |
| All of them to look at on GitHub | [theme-kit/](https://github.com/Drehverschluss/Hudscope/tree/main/theme-kit) |

The templates are the pixel-art graphics of Forge (the 1:1 look of the pack *Hudscope Pixel Themes*) at the exact size of their places; you can paint over them and they load as they are. Each has a `<name>_guides.png` of the same size to put on a layer above your drawing (hide it before you save). The colors of the guides are explained in the `README.txt` of the templates. For an orb frame in a higher resolution there is `orb_frame_guides_x4.png`. The templates and both example packs are under the MIT license: use them for your own themes as you like.

![All parts in 4x](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/theme-kit/templates/Hudscope-Theme-Overview.png)

## Quick start

1. Unzip `Hudscope-Example-Theme.zip` into your `resourcepacks` folder and turn it on (Options > Resource Packs).
2. Choose "Verdigris (Example)" in the Hudscope settings, section *Theme*.
3. Change a picture in `assets/hudscope_example/hudscope_themes/verdigris/`, press F3+T and look.
4. Run `/hudscope themes`: it lists your theme and every warning.
5. When it works, rename the namespace and the folder (see below) and make it yours.

## Folder and namespace

```
<your resource pack>/
  pack.mcmeta                       (pack_format 34 for Minecraft 1.21.1)
  assets/<namespace>/hudscope_themes/<id>/
    theme.json
    belt.png, orb_frame.png, ...    (the graphics, see "All files")
    overlays/...                    (optional, Cold Sweat)
```

- The theme id is `<namespace>:<id>`, for example `assets/mypack/hudscope_themes/ruins/` is `mypack:ruins`. Use a namespace of your own, not `hudscope`; namespace and folder are lower case (`a-z`, `0-9`, `_`, `-`, `.`).
- The folder must be directly in `hudscope_themes/`. A `theme.json` deeper down is ignored with a warning.
- Every graphic is one PNG, drawn at **one picture pixel per GUI pixel** (like the vanilla GUI textures). Hudscope draws them without any smoothing. *Since 0.4.0* a picture may also have a higher resolution, with a small `.png.mcmeta` next to it, see [Higher resolution](#higher-resolution-since-040).
- A file you leave out comes from the fallback theme (Forge unless you name another one). *Since 0.4.1* Forge is in high resolution, so these parts are HD; if you want the pixel look everywhere, add the templates of the parts you did not draw. A theme can be just a `theme.json` and one picture.
- A higher resource pack replaces single files of a lower one, as with any resource. That is also how you replace a graphic of a built-in theme (see below).

## theme.json

```json
{
  "format": 1,
  "name": "Verdigris (Example)",
  "author": "Drehverschluss",
  "belt": { "x": 0, "y": -8 },
  "beltFlat": { "x": 0, "y": -8 },
  "orbFrame": { "x": 0, "y": -6, "right": "mirror" },
  "offsets": {
    "castbar": { "x": -4, "y": -6 },
    "xp_divider_engraved": { "x": 0, "y": -2 },
    "armor_shield": { "x": 0, "y": -4 },
    "armor_shield_tough": { "x": 0, "y": -4 }
  },
  "groove": { "from": 55, "to": 175 },
  "colors": { "grooveEmpty": "#10201E", "keyText": "#CFE8DC", "effectLevelText": "#9FF5D8" },
  "fallback": "hudscope:forge"
}
```

| Key | Type | Default | Meaning |
|---|---|---|---|
| `format` | number | required | Must be `1`. Otherwise the theme is not loaded |
| `name` | text | the folder name | Shown in the config screen and in `/hudscope themes`. It may also be a translation key from your pack's lang files, for example `"theme.mypack.ruins"` with `"theme.mypack.ruins": "Ruins"` in `assets/mypack/lang/en_us.json`; without a translation the text is shown as it is |
| `author` | text | empty | Shown in `/hudscope themes` |
| `belt` | object `x`, `y` | place in the middle of the picture | Where the place of the belt (332 x 67) is in `belt.png`, see "offsets" |
| `beltFlat` | object `x`, `y` | the value of `belt` | The same for `belt_flat.png` (332 x 44) |
| `orbFrame` | object `x`, `y`, `right` | place in the middle, `"mirror"` | Where the place of the frame (81 x 81) is in `orb_frame.png`. `right`: `"mirror"` (the right orb gets the left frame mirrored) or the file name of a right frame of its own, for example `"orb_frame_right"` |
| `offsets` | object | empty | For every other graphic: `"<file name>": { "x": ..., "y": ... }`, the file name without `.png` |
| `sprites` | object | empty | *Since 0.4.1:* a GUI sprite of the game, a mod or a resource pack as the armor shield, see [Sprites](#sprites-since-041) |
| `layers` | object | empty | *Since 0.5.0:* which part of the HUD lies in front of which, see [Layers](#layers-since-050) |
| `overhangFront` | list | empty | *Since 0.5.0:* `"xp_divider"` and `"hotbar_selection"`: what they have beyond their place lies in front of the skill frames, see [Overhang in front](#overhang-in-front-overhangfront) |
| `animations` | list | empty | *Since 0.5.0:* parts that move, see [Animations](#animations-since-050) |
| `groove` | object `from`, `to` | `55`, `175` | Where the groove of your orb frame is open, in degrees (0 = straight down, 180 = straight up, measured on the outer side), also with decimals. The hunger and stamina bars fill from `from` to `to`. It belongs to the `orb_frame.png` of your theme; a theme without one gets the frame and its groove from the fallback |
| `colors` | object | the fallback's colors | Colors of the code that belong to the look, see "Colors" |
| `fallback` | theme id | `hudscope:forge` | Where missing or broken graphics and missing colors come from. Its own fallback is used next, Forge at the end |
| `scale` | number | `1` | *Since 0.4.0:* a whole number from 1 to 8, the scale of the pictures of this theme from the same resource pack that have no `.png.mcmeta` of their own, see [Higher resolution](#higher-resolution-since-040). Any other value and the theme is not loaded. Up to 0.3.1 only `1` was allowed: an older Hudscope does not load a theme with a higher `scale` |
| `_comment` | anything | | Ignored, for your notes (also inside the other objects, but not inside `offsets` and `colors`, where it gives a warning) |

- Unknown keys give a warning (also inside `belt`, `orbFrame`, `groove` and `offsets`), the theme loads anyway.
- **The format stays.** `format` stays `1`: later versions of Hudscope only add new, optional keys. An older Hudscope warns about keys it does not know and loads the theme anyway.

## All files

Sizes in GUI pixels (1 picture pixel = 1 GUI pixel). "Place" is the box the HUD reserves; a picture may be larger (see offsets). Positions are relative to the top left corner of the belt box (the belt box itself starts 166 px left of the middle of the screen, at its bottom edge).

| File | Place | Kind | Where | What the code draws on it | Tinted | Must stay transparent | Group | If it is broken |
|---|---|---|---|---|---|---|---|---|
| `belt.png` | 332 x 67 | canvas | screen x cx-166, bottom edge of the screen | drawn first; on it: skill icons, items, XP fill, roll charges, attack indicator (see "Places on the belt") | no | nothing is checked; keep the slot insides plain | - | from the fallback |
| `belt_flat.png` | 332 x 44 | canvas | the same, 44 high (without Spell Engine skills) | as belt.png without the skill row: the belt with its rows 8 to 30 cut out | no | nothing is checked | - | from the fallback |
| `orb_frame.png` | 81 x 81 | canvas | -69,-14; left orb; the right one at x 320 is its mirror image (or orbFrame.right) | drawn over the liquid, the groove fill and the belt ends; numbers and steam on top | no | glass and groove (see "Orb frame") | - | from the fallback |
| `castbar.png` | 122 x 9 | part | 105,-12; cx-61, 3 px above the belt | frame only while casting; the fill 116 x 3 at 3,3 on top, in the color of the spell school | no | - | - | from the fallback |
| `xp_divider_engraved.png` | 230 x 7 | part | 51,31; over the XP groove (full belt, xp.style = MEDALLION) | over the XP groove; config xp.divider = ENGRAVED (default) | no | - | - | from the fallback |
| `xp_divider_bronze.png` | 230 x 7 | part | 51,31; over the XP groove (full belt, xp.style = MEDALLION) | the same, xp.divider = BRONZE | no | - | - | from the fallback |
| `xp_divider_plain.png` | 230 x 7 | part | flat belt 51,8; flat belt only (no skill row) | the same on the flat belt (no line, the groove is right below the edge) | no | - | - | from the fallback |
| `skill_frame.png` | 24 x 23 | part | 54,8 (+25 per slot); over each of the 9 skill slots (full belt) | over a slot with a spell: icon 18 x 16 at 3,4 below, cooldown and key on top | yes, by origin of the spell | inside 18 x 16 at 3,4 (checked) | - | from the fallback |
| `skill_frame_empty.png` | 24 x 23 | part | 54,8 (+25 per slot); over each of the 9 skill slots (full belt) | over a slot without a spell | no | inside 18 x 16 at 3,4 (checked) | - | from the fallback |
| `hotbar_selection.png` | 26 x 26 | part | 53,37 (+25 per slot); around the selected hotbar slot | over the selected socket, below the item | no | window 18 x 18 at 4,4 (checked) | - | from the fallback |
| `hotbar_socket_corners.png` | 24 x 24 | part | 54,38 (+25 per slot); on each filled hotbar socket and the offhand socket (at 21,38), only with RarityCore | over the rarity background (18 x 18 inside the socket), below the item | no | inside 18 x 18 at 3,3 (checked) | - | from the fallback |
| `armor_shield.png` | 26 x 29 | part | 19,7; same place over the flat belt: y -16, above its upper edge; not in Creative | the number on top (9 px from the top of the place, centred); may be a [sprite](#sprites-since-041) instead | no | - | `armor_shield`, `armor_shield_tough` | the whole group from the fallback |
| `armor_shield_tough.png` | 26 x 29 | part | 19,7; same place over the flat belt: y -16, above its upper edge; not in Creative | its rows from the bottom over the shield, as many as the armor toughness fills (all rows at toughnessFull); not needed with a [sprite](#sprites-since-041) | no | - | `armor_shield`, `armor_shield_tough` | the whole group from the fallback |
| `level_medallion.png` | 26 x 26 | part | 290,6; flat belt: y 6; not in Creative | ring or fill and the level (9 px from the top) on top | no | - | `level_medallion`, `level_medallion_ring`, `level_medallion_fill`, `level_medallion_fill_top` | the whole group from the fallback |
| `level_medallion_ring.png` | 26 x 26 | part | 290,6; flat belt: y 6; not in Creative | not drawn as a picture: its pixels appear one by one, clockwise from the top (xp.medallion = RING) | no | - | `level_medallion`, `level_medallion_ring`, `level_medallion_fill`, `level_medallion_fill_top` | the whole group from the fallback |
| `level_medallion_fill.png` | 26 x 26 | part | 290,6; flat belt: y 6; not in Creative | not drawn as a picture: its pixels in rows 5 to 20 appear from the bottom (xp.medallion = FILL, default) | no | - | `level_medallion`, `level_medallion_ring`, `level_medallion_fill`, `level_medallion_fill_top` | the whole group from the fallback |
| `level_medallion_fill_top.png` | 26 x 26 | part | 290,6; flat belt: y 6; not in Creative | not drawn as a picture: the row at the top of the fill comes from here | no | - | `level_medallion`, `level_medallion_ring`, `level_medallion_fill`, `level_medallion_fill_top` | the whole group from the fallback |
| `effect_frame.png` | 24 x 24 | part | around each effect icon (18 x 18 at 3,3) | below the effect icon; with effects.time = BAR the bar 16 x 2 at 4,19 on top | no | - | `effect_frame`, `effect_frame_tint` | the whole group from the fallback |
| `effect_frame_tint.png` | 24 x 24 | part | the same place | over the effect icon, tinted | yes: good, bad, neutral | inside 18 x 18 at 3,3 (checked) | `effect_frame`, `effect_frame_tint` | the whole group from the fallback |

Missing file: quietly from the fallback theme. Broken file (not a PNG, smaller than its place, its place not fully inside the picture, glass or groove covered): one warning, then from the fallback theme. Covering a checked area: one warning, used anyway; 3 x 3 pixels in each corner of a checked area may be covered (rivets, corner pieces).

### Places on the belt

What the code draws on `belt.png` (box 332 x 67). Not checked, but these areas should be plain: items, icons and numbers are drawn on them. Players can move or hide the shield, the medallion and the roll charges, so the belt should also look good without them.

| What | x, y | Size |
|---|---|---|
| skill slot 1 (then every 25 px) | 54,8 | 24 x 23 |
| skill icon 1 (then every 25 px) | 57,12 | 18 x 16 |
| hotbar socket 1 (then every 25 px) | 54,38 | 24 x 24 |
| hotbar inside 1 (then every 25 px) | 57,41 | 18 x 18 |
| offhand socket | 21,38 | 24 x 24 |
| offhand inside | 24,41 | 18 x 18 |
| XP groove (xp.style = BAR; jump bar while riding) | 54,33 | 224 x 3 |
| armor shield | 19,7 | 26 x 29 |
| level medallion | 290,6 | 26 x 26 |
| XP divider | 51,31 | 230 x 7 |
| Combat Roll charges (key cap above them) | 281,43 | 39 x 15 |
| attack indicator (without Combat Roll, *since 0.5.0* also when the player moved the roll charges away or hid them) | 294,41 | 18 x 18 |

`belt_flat.png` (box 332 x 44) is the belt without its rows 8 to 30 (the skill row). Lower part as on the full belt, 23 rows higher:

| What | x, y | Size |
|---|---|---|
| hotbar socket 1 (then every 25 px) | 54,15 | 24 x 24 |
| hotbar inside 1 (then every 25 px) | 57,18 | 18 x 18 |
| offhand socket | 21,15 | 24 x 24 |
| offhand inside | 24,18 | 18 x 18 |
| XP divider (plain) | 51,8 | 230 x 7 |
| level medallion | 290,6 | 26 x 26 |
| armor shield (rises above the flat belt) | 19,-16 | 26 x 29 |

## The canvases: belt, flat belt, orb frame

### Belt

`belt.png` is drawn first; everything else lies on it. Keep the insides of the slots plain: items, spell icons, cooldowns and keys are drawn there. The ends of the belt (12 px on each side) lie under the orb frames. The belt may reach beyond its place on every side: above it is a crown (see "offsets"), at the sides it disappears under the frames, below it is cut off by the screen edge. In Creative mode there are no orbs, so the belt is cut at the width of its place (the crown stays).

### Flat belt

Without Spell Engine there is no skill row, and the HUD uses `belt_flat.png`: the belt without its rows 8 to 30. Cut the rows out of your `belt.png`, so the sides look the same above and below. A theme with its own `belt.png` should always have its own `belt_flat.png` too; otherwise the flat belt comes from the fallback and does not match.

### Orb frame

![The orb frame: glass, claw zone and groove angles](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/theme-kit/templates/Hudscope-Orb-Frame-Angles.png)

- Box 81 x 81; the middle of the orb is the middle of pixel 40,40 of the box. Distances from there to pixel middles.
- Glass: r < 27.5 must be fully transparent above the claw zone; the claw zone starts 5 rows below the middle (box rows 45 and lower), claws may reach into the glass there.
- Groove: r 31.5 to 35.5 on the outer side (left frame: left; 0 degrees = straight down, 90 = outwards, 180 = straight up) must be fully transparent between `groove.from` and `groove.to`. Default 55 to 175, as in the template. (The built-in Forge has 46.7 to 177.9 *since 0.4.1*.)
- Belt box relative to the frame box: the frame box is at -69,-14 of the belt box (left), 320,-14 (right); the frames cover the belt ends.

- The liquid, the bubbles, the frost in the glass, the steam and the fill of the groove are drawn by the code under the frame. Everything that must show through has to be **fully** transparent: one half-transparent pixel in the glass is enough for a warning. For frames in a higher resolution the rule is softer at the edges, see [Orb frames: smooth edges](#orb-frames-smooth-edges-since-041).
- The claws may reach into the glass from 5 rows below the middle on (the lower part of the glass).
- The groove may be covered by decorations at its ends. Set `groove.from` and `groove.to` to the visible part: the bar then fills exactly between the visible ends. Read the angles from the picture above (the template `Hudscope-Orb-Frame-Angles.png` is in 8x; the white, yellow and green circles are for frames in a higher resolution).
- *Since 0.4.0* ornaments may also lie in front of the groove in the middle of it, for example a gem or a banner: name those angles in `grooveCovered`, see [Ornaments in front of the groove](#ornaments-in-front-of-the-groove-groovecovered).
- **Right frame:** by default the left frame mirrored. A right frame of its own: `"orbFrame": { "right": "orb_frame_right" }` and `orb_frame_right.png` with the same size; it sits where the mirror image would be, and the groove is checked on its right side. The built-in Vanilla themes do that, so the light comes from the upper left on both orbs.

## offsets and pictures larger than their place

![Pictures larger than their place](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/theme-kit/templates/Hudscope-Theme-Offsets.png)

Every graphic has a fixed **place** in the HUD (the sizes in "All files"). The picture may be larger, for decorations: gems on the shield, a crown on the cast bar, horns, lanterns. The offset says where the place is in the picture: `x` and `y` are 0 or less, the top left corner of the place is `-x` pixels right of and `-y` pixels below the top left corner of the picture, and the whole place must be inside the picture. Without an offset the place is in the middle of the picture (with an odd difference one pixel more to the left or top).

**What lies behind and what in front.** Everything of a picture that is outside its place is drawn right after the belt, behind everything else on it. So a decoration never covers an item, an icon, a cooldown, a number or a key, also not those of the neighbouring place. The places themselves are drawn where they always were. Effect frames are drawn with the effects, in one piece.

*Since 0.5.0* there are two exceptions: [`overhangFront`](#overhang-in-front-overhangfront) puts the overhang of the divider or the selection in front of the skill frames, and a part with a [layer](#layers-since-050) of its own is drawn in one piece with its overhang.

**What moves.**

- **Item name and action bar:** they stay 10 GUI pixels above the highest crown. Counted as crown: `belt.png` above the belt, and what the divider, the skill frames, the selection, the socket corners, the shield and the medallion have above the top of the belt (the shield and the medallion not in Creative). The crown of the cast bar always counts, also when you are not casting, so the item name never jumps. With Forge the item name is 26 GUI pixels above the belt, so a crown of up to 16 pixels on the belt (or 4 pixels on the cast bar) changes nothing. Messages while casting move up with it.
- **Beside the cast bar:** the artifacts on cooldown (with the attack indicator and the Cold Sweat readout on their line) move out by what the cast bar has on the left, the class resources by what it has on the right, each at most 20 pixels; the rest overlaps.
- **Effects above the orbs** start one pixel above the frame and its decoration.
- **Effects beside the orbs** move out by what the frame has on its outer side, as far as the screen allows.
- **Effect frames:** the block of effects grows with the frame. Gap between two places = 24 + what the frame has on the left + on the right, row = 24 + above + below. The block is 3 places wide. Effects beside the orbs need 2 x (239 + block width + 1) GUI pixels of screen width, otherwise they go above the orbs. With Forge's frames (block 72) that is 624: beside the orbs at GUI 2 and 3 on a 1920 screen, above them at GUI 4. Frames with 6 pixels more on each side make the block 108 wide and need 696: then the effects are above the orbs already at GUI 3 (640).
- **The chat** moves up with the effects when it would cover them.
- Shield, medallion, divider, selection, skill frames and socket corners never move; only the texts above the belt do.

**Decorations off.** With *Decorations* off in the config (`theme.decorations: false`) every picture is cut to its place: no crown, no overhang, and nothing moves. Your theme should still look good like that. Animations are cut the same way.

## Sprites (since 0.4.1)

Instead of its own pictures a theme can show a **GUI sprite of the game, of a mod or of a resource pack** as its armor shield. The sprite is read from the installed game, so nothing of it is in your pack, and a resource pack that changes the sprite changes the HUD too. The built-in Vanilla themes show the armor icon of the game like this:

```json
"sprites": {
  "armor_shield": { "sprite": "minecraft:hud/armor_full", "width": 27, "height": 27, "x": -1, "y": 1, "toughTint": "#6B666F" }
}
```

| Key | Default | Meaning |
|---|---|---|
| `sprite` | required | The id of a GUI sprite: `<namespace>:<path>` is the file `assets/<namespace>/textures/gui/sprites/<path>.png` |
| `width`, `height` | required | Size in the HUD, whole GUI pixels from 1 to 64. The sprite is scaled to it; a whole multiple of its own size looks best (the armor icon has 9 x 9, so 27 x 27) |
| `x`, `y` | in the middle | The top left corner of the sprite on the place of the shield (26 x 29), whole GUI pixels, also below 0 |
| `toughTint` | `#6B666F` | The color multiplied with the part that shows the armor toughness |

- **Only `armor_shield` can be a sprite.** The one entry stands for both graphics, `armor_shield` and `armor_shield_tough`: the toughness is the same sprite in the color `toughTint`, filled from below. So the two always fit together.
- **Pictures go first.** If the theme also has an `armor_shield.png` or `armor_shield_tough.png`, for example from a resource pack above it, the picture is used. Both in the same pack give a warning.
- **A missing sprite:** the shield comes from the fallback theme, with a warning.
- The sprite is drawn whole, also with *Decorations* off, and never moves anything. The armor value is in its middle.
- `/hudscope themes` shows the line "game sprites: armor_shield = minecraft:hud/armor_full, 27 x 27 (vanilla)", in brackets the pack the sprite comes from.
- `format` stays `1`. A Hudscope older than 0.4.1 warns about the unknown key and shows the shield of the fallback theme.

## Groups and checked areas

**Groups** are pictures drawn on top of each other. They must have the same size and the same offset:

- `armor_shield` and `armor_shield_tough`
- `effect_frame` and `effect_frame_tint`
- `level_medallion`, `level_medallion_ring`, `level_medallion_fill` and `level_medallion_fill_top`

If one of them differs, the **whole group** comes from the fallback, with a warning. That also happens if you leave one out and the one of the fallback does not fit: a large shield needs its own toughness picture too.

**Checked areas** are where the code draws under or into a picture: the skill icon under `skill_frame` and `skill_frame_empty`, the item in the window of `hotbar_selection`, the rarity background under `hotbar_socket_corners`, the effect icon under `effect_frame_tint`. Pixels there give a warning, the picture is used anyway. 3 x 3 pixels in each corner of such an area may be covered (rivets, corner pieces). The cast bar, the medallion and `effect_frame` are not checked: the code draws on top of them.

**Fallback chain.** A missing graphic comes from the fallback theme; if that one does not have it either, from its fallback, and at the end from Forge. A fallback that is not loaded, or fallbacks that go round in a circle, end at Forge with a warning. Colors you do not set come along the same chain.

## Tints and colors

The code tints some graphics: it multiplies every pixel with a color, so white becomes the color, grey a darker shade of it and black stays black. **Draw tinted parts in greyscale** with a light rim.

- `skill_frame`: by where the spell comes from (weapon, spell book, relic, armor). `skill_frame_empty` is not tinted.
- `effect_frame_tint`: good, harmful or neutral; for effects of beacons and conduits paler. `effect_frame` below it is not tinted.
- Medallion: `level_medallion_ring`, `_fill` and `_fill_top` are not drawn as pictures. Their pixels appear one by one (the ring clockwise from the top, the fill from the bottom in rows 5 to 20). Each pixel is drawn fully opaque in its own color, so use opaque pixels only. XP is green in every built-in theme.

| Where | Color |
|---|---|
| skill_frame: class | `#B478FF` |
| skill_frame: weapon | `#6EA5FF` |
| skill_frame: relic | `#F0C864` |
| skill_frame: armor | `#D7DCE6` |
| skill_frame: unknown | `#B4AA9C` |
| effect_frame_tint: good | `#7ED957` |
| effect_frame_tint: bad | `#FF6A5A` |
| effect_frame_tint: neutral | `#B4B8C0` |
| effect_frame_tint: beacon/conduit | the color above mixed 55 % with #5F5B64 |
| overlays glow | #FF8A2A, towards #FF3A1E when hurt by heat |
| overlays lava | white (own colors), towards #FF7060 when hurt by heat |

A tint multiplies: white becomes the tint color, grey a darker shade of it, black stays black. Draw tinted parts in greyscale.

### Colors

A key the theme does not set takes the value of its fallback theme (and its fallback ...), at the end the one of Forge.

| Key | Forge | What |
|---|---|---|
| `grooveEmpty` | `#221915` | empty groove around the orbs |
| `armorText` | `#FFFFFF` | number in the armor shield |
| `levelText` | `#80FF20` | level in the medallion (`xp.medallion = RING` and `xp.style = BAR`) |
| `levelTextFilled` | `#FFFFFF` | level on the green fill of the medallion |
| `levelOutlineFilled` | `#0C080A` | its outline |
| `textOutline` | `#0E080E` | outline of all other numbers on the belt and of the pixel font |
| `keyText` | `#E6DCC8` | keys of the spells, remaining time of class resources |
| `smallText` | `#FFFFFF` | small numbers: "+N", remaining time of effects, key for rolling |
| `effectLevelText` | `#FFE08A` | level of an effect |
| `cooldownVeil` | `#98080410` | veil over a skill or an artifact on cooldown (with alpha) |
| `effectBarEmpty` | `#0E080E` | empty part of the time bar of an effect |

The colors of the liquids, of XP, of the skill origins and of good and harmful effects carry a meaning and are the same in every theme.

## Cold Sweat overlays

With [Cold Sweat](https://www.curseforge.com/minecraft/mc-mods/cold-sweat), frost, icicles, soot, glow and lava creep over the frames and the belt. These effects are pictures in the folder `overlays/` of the theme. **They are optional:** without them the frames and the belt show nothing, there is no warning, and the inside of the orbs (rime, ice crystals, the ice lid, boiling and steam) still reacts to cold and heat.

| File | Size | Stages | Tinted | Drawn |
|---|---|---|---|---|
| `overlays/orb_frame_frost.png` | as wide as `orb_frame.png`, as high | 1 | no | over the frame (the right frame: mirrored, or `overlays/<right>_frost.png`) |
| `overlays/orb_frame_icicles.png` | as wide as `orb_frame.png`, as high | 1 | no | over the frame (the right frame: mirrored, or `overlays/<right>_icicles.png`) |
| `overlays/orb_frame_soot.png` | as wide as `orb_frame.png`, as high | 1 | no | over the frame (the right frame: mirrored, or `overlays/<right>_soot.png`) |
| `overlays/orb_frame_glow.png` | as wide as `orb_frame.png`, as high | 1 | yes: greyscale, tinted #FF8A2A, towards #FF3A1E when hurt by heat | over the frame (the right frame: mirrored, or `overlays/<right>_glow.png`) |
| `overlays/orb_frame_lava.png` | as wide as `orb_frame.png`, as high | 1 | lightly: white (own colors), towards #FF7060 when hurt by heat | over the frame (the right frame: mirrored, or `overlays/<right>_lava.png`) |
| `overlays/belt_frost.png` | as wide as `belt.png`, 10 times as high | 10 | no | over the belt; left half after the left orb, right half after the right orb |
| `overlays/belt_soot.png` | as wide as `belt.png`, 10 times as high | 10 | no | over the belt; left half after the left orb, right half after the right orb |
| `overlays/belt_glow.png` | as wide as `belt.png`, 10 times as high | 10 | yes: greyscale, tinted #FF8A2A, towards #FF3A1E when hurt by heat | over the belt; left half after the left orb, right half after the right orb |
| `overlays/belt_lava.png` | as wide as `belt.png`, 10 times as high | 10 | lightly: white (own colors), towards #FF7060 when hurt by heat | over the belt; left half after the left orb, right half after the right orb |
| `overlays/belt_icicles.png` | as wide as `belt.png`, 10 times as high | 10 | no | over the belt; left half after the left orb, right half after the right orb |
| `overlays/belt_flat_frost.png` | as wide as `belt_flat.png`, 10 times as high | 10 | no | over the belt; left half after the left orb, right half after the right orb |
| `overlays/belt_flat_soot.png` | as wide as `belt_flat.png`, 10 times as high | 10 | no | over the belt; left half after the left orb, right half after the right orb |
| `overlays/belt_flat_glow.png` | as wide as `belt_flat.png`, 10 times as high | 10 | yes: greyscale, tinted #FF8A2A, towards #FF3A1E when hurt by heat | over the belt; left half after the left orb, right half after the right orb |
| `overlays/belt_flat_lava.png` | as wide as `belt_flat.png`, 10 times as high | 10 | lightly: white (own colors), towards #FF7060 when hurt by heat | over the belt; left half after the left orb, right half after the right orb |
| `overlays/belt_flat_icicles.png` | as wide as `belt_flat.png`, 10 times as high | 10 | no | over the belt; left half after the left orb, right half after the right orb |

Order of the frame overlays: soot, glow, lava, frost, icicles. Order on the belt: frost, soot, glow, lava, icicles. An overlay lies exactly on its canvas picture (same size, same offset). The 10 stages of a belt overlay are one below the other, each as high as the belt picture; stage 1 is the weakest, the HUD fades from one to the next. Overlays always come from the theme of their canvas and from the same resource pack as the canvas picture, never from a fallback; missing ones mean no effect there, without a warning. So a pack that replaces only the belt or the orb frame of a theme shows no Cold Sweat effects on it unless it brings the matching overlays too. The inside of the orbs (frost, ice lid, boiling, steam) is drawn by the code in every theme.

- *Since 0.5.0* the overlays lie on top of the [animations](#animations-since-050): soot dims a lantern. They do not move, so draw them without the parts that turn, and keep a gauge free.
- The templates contain the overlays of Forge with guides (one box per stage, the middle of the belt marked).
- A stage does not have to reach further than the one before: in the built-in themes the lava stops where the stone ends.
- **Overlays only count if they come from the same resource pack as the picture they lie on.** If a pack replaces only the belt of a theme, the overlays of that theme are not used on it (see "Common mistakes").

## Higher resolution (since 0.4.0)

![Forge as pixel art and in high resolution](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/theme-hd-comparison.png)

A picture may have more pixels than its size in GUI pixels: at **scale** s, s x s pixels of the picture make one GUI pixel. The HUD keeps its layout; only the picture gets finer. That is how the built-in themes are drawn (see [[Themes]]).

**Hudscope up to 0.3.1 does not know this.** It draws an HD picture with one picture pixel per GUI pixel, so the HUD becomes huge (four times as large at scale 4). Write "Needs Hudscope 0.4.0 or later" into the description of your pack.

### Giving a picture a scale

Put a file `<picture>.png.mcmeta` next to the picture, in the same resource pack:

```
assets/mypack/hudscope_themes/ruins/belt.png          1328 x 268 (332 x 67 GUI pixels at scale 4)
assets/mypack/hudscope_themes/ruins/belt.png.mcmeta
```

```json
{ "hudscope": { "scale": 4 } }
```

- `scale` is a whole number from 1 to 8. The section `hudscope` does not bother Minecraft; the same file may hold other sections.
- Minecraft reads the `.png.mcmeta` of a picture from the resource pack of the picture or from a pack above it, never from a pack below it. So the `.png.mcmeta` next to a built-in HD picture does not count for your 1:1 picture with the same name: without a `.png.mcmeta` of its own it has scale 1. Turn your pack off, and picture and scale are gone together.
- **The `scale` of the `theme.json`** is the default for every picture of the theme that comes from the same resource pack as the `theme.json` and has no `.png.mcmeta`. A theme drawn completely at scale 4 needs one line, `"scale": 4`. A `.png.mcmeta` always wins, also with `"scale": 1`.
- A pack that only replaces graphics of a built-in theme (no `theme.json` of its own) gives each HD picture its `.png.mcmeta`; 1:1 pictures need none.
- Pictures from other packs or from the fallback theme keep their own scale. 1:1 and HD pictures can be mixed in one theme.

### Sizes

**Size of the picture = size in GUI pixels x scale.** All sizes, places, offsets and checks on this page stay in GUI pixels.

| | GUI pixels | at scale 4 |
|---|---|---|
| belt, just its place | 332 x 67 | 1328 x 268 |
| belt with a crown, offset `x -19, y -5` | 369 x 72 | 1476 x 288 |
| orb frame, just its place | 81 x 81 | 324 x 324 |
| armor shield | 26 x 29 | 104 x 116 |

- Width and height must be whole multiples of the scale, otherwise the picture comes from the fallback with a warning.
- Offsets in the `theme.json` stay in GUI pixels.

### What is checked, in GUI pixels

Every check works on GUI pixels; a pixel of the picture counts for the GUI pixel it lies in.

- **Glass and groove of the orb frame:** their core must be fully transparent, the edge may be cut smoothly, see the next section. (In 0.4.0 they had to be cut as a stair of whole GUI pixels. Such frames still load.)
- **Checked areas** (skill icon, item window of the selection, rarity background, effect icon): as before, in GUI pixels; each picture pixel counts by its middle.
- **Reach of crowns and overhangs** is measured in whole GUI pixels.

### Orb frames: smooth edges (since 0.4.1)

![The orb frame of Archwood in 0.4.0 and 0.4.1](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/themes-smooth-edges.png)

The liquid and the bars are drawn in whole GUI pixels, but under a frame in a higher resolution they reach a little under it. So you only see the edge of your picture, as round as you draw it. All radii in GUI pixels from the middle of the orb (times 4 at scale 4):

| | Glass | Groove |
|---|---|---|
| Cut the hole here | r 27.5 | r 31.5 to 35.5, between `groove.from` and `groove.to` |
| Must be fully transparent (checked at the middle of every picture pixel) | r below 27, above the claw zone | r 32 to 35, from `from` + 0.5 to `to` - 0.5 degrees |
| Keep the frame fully opaque, so the liquid can reach under it | from the hole to r 29.7 | around the hole from r 29.8 to 37.2, and 2.5 degrees beyond both ends |

- Between the hole and the core the edge may be soft (half-transparent), for example from scaling down.
- The circles are in `Hudscope-Orb-Frame-Angles.png`, and `orb_frame_guides_x4.png` is a guide layer for a frame at scale 4 (324 x 324).
- **`/hudscope themes` tells you whether it worked:** "edges: orb_frame.png: glass and groove at the resolution of the picture". If it says "in whole GUI pixels (see-through at ... of the picture)", the frame is not opaque next to the hole at that pixel; it still works, but liquid and bars end in steps.
- **Ends of the groove:** they look best right at an ornament: set `from` and `to` to the edge of the ornament, so the bar disappears under it.
- This is only for pictures with a scale above 1. 1:1 frames are cut in whole GUI pixels as always.

### Drawing

- Pictures with a scale above 1 are drawn smoothly: scaled down with mipmaps, so they stay sharp when the GUI scale has fewer screen pixels per GUI pixel than the picture. Pictures with scale 1 are drawn pixel by pixel as before.
- Hudscope moves the colors of the edges into the transparent pixels around them, so soft edges get no dark or light seams. You do not have to do anything for that.
- **Recommended: scale 4.** At GUI scale 4 one picture pixel is one screen pixel, at GUI scale 2 exactly two picture pixels make one screen pixel, and at no usual GUI scale is a picture enlarged. Scale 2 or 3 looks the same at GUI scale 2, but gets soft at GUI scale 4 (1440p and 4K screens). Above 4 the pictures only cost more memory.
- **Memory:** a picture needs width x height x 4 bytes of graphics memory, and a third more for its mipmaps. It is made the first time its theme is drawn and kept until resources are reloaded, so switching between themes costs nothing. The built-in HD Archwood (belt, flat belt, orb frame, shield, toughness and medallion at scale 4) needs about 4.8 MB. Scale 8 needs four times as much as scale 4.

### Parts with rules of their own

- **Ring and fill of the level medallion** (`level_medallion_ring`, `_fill`, `_fill_top`) are not drawn as pictures: their pixels appear one by one. They must have **scale 1**, otherwise that picture comes from the fallback (and the whole medallion group, if the fallback's picture does not fit the others). `level_medallion.png` itself may have a higher scale. As a group, all four must have the same size in GUI pixels and the same offset. If your `theme.json` has `"scale": 4`, give these three a `.png.mcmeta` with `"scale": 1`.
- **Cold Sweat overlays** may have a scale of their own. They must be exactly as large as their canvas in GUI pixels (as wide, 10 times as high on the belt). An HD canvas can take 1:1 overlays; the built-in themes do that on the belt and for the icicles. HD overlays of the belt are very large (10 stages), and 1:1 is fine for frost and lava. *Since 0.4.1* the overlays frost, soot, glow and lava of the built-in orb frames have scale 4, because a 1:1 overlay does not fit exactly on a smooth edge.

### Ornaments in front of the groove: grooveCovered

Some frames have a gem, a banner or a claw lying over the groove. The groove has to be transparent between `groove.from` and `groove.to`, so such an ornament would give a warning. `grooveCovered` in the `.png.mcmeta` of the orb frame names the angles where the ornament covers the groove on purpose:

```json
{ "hudscope": { "scale": 4, "grooveCovered": [[35, 55]] } }
```

- A list of ranges `[from, to]` in degrees, measured like `groove` (0 = straight down, 90 = outwards, 180 = straight up, around the middle of the orb).
- Inside these ranges the check leaves the groove out. The bar does not change: it fills between `groove.from` and `groove.to` as always and runs on under the ornament, so the ornament must cover the groove completely there. It also works for ornaments at the ends of the groove.
- **Reading the angles:** lay your frame over `Hudscope-Orb-Frame-Angles.png` from the templates (the frame box in 8x, a long line every 10 degrees and a short one every 2; at scale 4 make your frame twice as large first, at scale 1 eight times) and read where the ornament starts and ends on the groove. Add 1 degree on each side: the check works on whole GUI pixels, your ornament on picture pixels.
- It looks best if the fill dives under the ornament: a soft shadow on the last few degrees of the groove before it, drawn on your picture.
- It works at every scale, also for 1:1 frames, and for a right frame of its own (`orbFrame.right`, angles on its right side).
- A broken entry gives a warning and is left out; then the groove is checked there, and the frame usually comes from the fallback.

## Layers (since 0.5.0)

With `layers` a theme says which part of the HUD lies in front of which. The belt is at 0, a higher number is further in front:

```json
"layers": { "leftOrb": -10, "rightOrb": -10 }
```

Here the orbs lie behind the ends of the belt instead of in front of them.

| Part | Default | Part | Default |
|---|---|---|---|
| `belt` | 0 | `artifacts` | 50 |
| `leftOrb` | 10 | `temperature` | 60 |
| `rightOrb` | 11 | `castBar` | 70 |
| `shield` | 20 | `classResources` | 80 |
| `medallion` | 30 | `goodEffects` | 90 |
| `rollCharges` | 40 | `badEffects` | 100 |

- Whole numbers from -1000 to 1000. Name only the parts you want to change.
- **The player goes first.** What a player sets in the layout editor counts before your theme, see [Layout](Layout#in-front-and-behind-since-050).
- **Not from the fallback.** `layers` belongs to your pictures; a theme that uses yours as its fallback does not get them.
- The belt never covers the number of the armor, the level and the numbers of the orbs.
- A part with a layer of its own is drawn in one piece with its overhang. That is also so if you write the default number, so leave out what you do not need: a crown of the shield would then lie on the belt instead of behind the things on it.
- If the belt hides a part nearly completely at its usual place, you get a warning.

**A pocket in the belt.** A shield at its usual place lies in the middle of the belt, so behind it you would not see it. If you want it to stick in a pocket:

1. `belt.png`: cut an opening where the shield is (19,7, 26 x 29) and leave the lower part of the belt standing with an edge. The number of the armor is at row 9 of the shield, so let the edge begin at row 17 or lower.
2. `armor_shield.png`: draw the dark back of the pocket around the shield, a little larger than the opening, otherwise you see the world beside the shield.
3. `theme.json`: `"layers": { "shield": -10 }`. Without the opening you would get the warning that the belt hides the shield.

Keep the opening free in the Cold Sweat overlays of the belt too. The flat belt needs no pocket, the shield stands out above it anyway. The armor toughness fills the shield from below, so a little of it stays hidden in the pocket.

### Overhang in front: overhangFront

Everything of the XP divider beyond its place lies behind the skill frames. A gear or a gem in its middle is cut off there. With `overhangFront` it lies in front of them, still behind cooldowns, keys and items:

```json
"overhangFront": ["xp_divider"]
```

- `"xp_divider"` stands for all three dividers, `"hotbar_selection"` for the selection frame. Others cannot be named.
- Unlike `layers` it goes with the picture: a theme that takes the divider from yours as its fallback gets it in front too.
- It needs a picture of your own for it, otherwise there is a warning.
- With *Decorations* off there is no overhang, so it does nothing.

## Animations (since 0.5.0)

`animations` is a list of small pictures that move on top of a picture of your theme: steam, the light of a lantern, a gear, the needle of a gauge.

```json
"animations": [
  { "file": "steam", "on": "orb_frame", "x": 20, "y": -44, "frames": 16, "time": 1600 },
  { "file": "lantern_glow", "on": "orb_frame", "x": -10, "y": 20, "pulse": "flicker", "from": 0.6, "to": 1.0, "time": 3200 }
]
```

There are three kinds: a **strip** of pictures (`frames` with `time`), a **pulse** of one picture (`pulse` with `time`) and a **gauge** (`frames` with `value`).

| Key | For | Default | Meaning |
|---|---|---|---|
| `file` | all | required | The picture in the folder of the theme, without `.png`. Several entries may use the same file |
| `on` | all | required | The picture it lies on: `belt`, `belt_flat`, `orb_frame`, the file name of your right orb frame, `xp_divider_engraved`, `xp_divider_bronze` or `xp_divider_plain` |
| `x`, `y` | all | required | Where its top left corner is, in whole GUI pixels from the top left corner of the **place** of that picture (not of the picture itself), -512 to 512. Above and to the left of the place they are below 0 |
| `frames` | strip, gauge | | How many pictures the strip has, 2 to 64. They are one below the other, all of the same height |
| `pulse` | pulse | | `"wave"`: calmly up and down once per loop. `"flicker"`: unsteady like a flame |
| `from`, `to` | pulse | `0`, `1` | Lowest and highest opacity, 0 to 1 |
| `time` | strip, pulse | required | How long one loop takes, in milliseconds. A strip needs at least 50 ms per picture, a pulse at least 500 ms, at most 600000 |
| `start` | strip, pulse | `0` | Starts this much later, in milliseconds (0 to 600000), so two lanterns do not flicker the same |
| `mirror` | all | `false` | Flips the picture from left to right. Its place stays the same |
| `reverse` | strip | `false` | The strip runs backwards |
| `speed` | strip, pulse | steady | Faster and slower, see [Follow the player](#follow-the-player-speed) |
| `link` | strip, pulse | | A name: entries with the same name share one clock, see [Gears that mesh](#gears-that-mesh-link) |
| `value` | gauge | | The picture follows a value of the player, see [Gauges](#gauges-value) |

- **Where they lie:** right on their picture, below the numbers, icons and items, and below the Cold Sweat overlays. On an orb frame they lie over the glass, so keep the glass and the groove free. If an animation covers them, you get a warning, and it is used anyway.
- **The right orb:** without a right frame of its own it shows the animations of the left one mirrored. With a right frame of its own (`orbFrame.right`) it needs entries of its own. The same file works there with `"mirror": true`.
- **Higher resolution:** a strip gets its scale like every other picture, from a `.png.mcmeta` or the `scale` of the `theme.json`. Width and height of each picture must be whole multiples of it. Hudscope cuts the strip into single textures, so there need not be a gap between the pictures.
- **What moves away from them:** the reach of an animation counts like a crown, over all its pictures. Effects and chat stay still while the steam rises.
- **Same resource pack:** an animation must come from the same pack as the picture it lies on. If another pack replaces only your orb frame, its animations are gone.
- **Fallback:** a theme that takes the belt from its fallback gets the animations of that belt too.
- **Animations off** (`theme.animations: false`): a strip stands on its first picture, a pulse on its highest opacity. Choose a first picture that looks good standing still. A gauge keeps following its value.
- **Older versions:** Hudscope 0.4.1 warns about the unknown key and shows only the still picture. Write "Needs Hudscope 0.5.0 or later" into the description of your pack.

### Follow the player: speed

```json
"speed": { "by": "movement", "still": 0.6, "sneak": 0.8, "walk": 1.0, "sprint": 2.0, "wobble": 0.2 }
```

| Key | Default | Meaning |
|---|---|---|
| `by` | | `"movement"`: the four levels below count. Without it only `wobble` works |
| `still` | `0.6` | Standing, floating, sinking, falling |
| `sneak` | `0.8` | Sneaking and crawling |
| `walk` | `1` | Everything else that moves: walking, climbing, wading, flying in creative mode |
| `sprint` | `2` | Sprinting, fast swimming, gliding with an elytra |
| `wobble` | `0` | The speed calmly changes by itself by up to this share, 0 to 0.9. It never runs backwards |

- The numbers are factors on the speed that `time` gives, 0 to 4. With 0 it stands still.
- On a mount, in a boat or a minecart it is `walk` up to the speed of a sprinting player and `sprint` above.
- The speed changes smoothly, within about one and a half seconds.
- No picture is shown for less than 50 ms. If `time` and the highest level would go below that, the speed is capped, with a warning. Example: 16 pictures in 1600 ms are 100 ms each, so 2 is the highest speed.

### Gears that mesh: link

Two gears that mesh must turn at the same speed all the time, also while the speed changes. Give them the same `link`:

```json
{ "file": "gear_chimney", "on": "orb_frame_right", "x": 21, "y": -17, "frames": 24, "time": 2160, "reverse": true, "link": "crown",
  "speed": { "by": "movement", "still": 0.65, "sneak": 0.8, "walk": 1.0, "sprint": 1.8, "wobble": 0.2 } },
{ "file": "gear_crown", "on": "orb_frame_right", "x": 4, "y": -15, "frames": 24, "time": 2160, "link": "crown" }
```

- Only one of them has the `speed`, it counts for all of them.
- They share the **time**, not the place in the loop: each keeps its own `time`. A gear with 8 teeth next to one with 16 needs half the time for a whole turn.
- `reverse` turns one of them the other way. **`mirror` does that by itself,** because a flipped picture turns the other way; do not use both for that.
- `start` moves one of them by a part of a tooth, so the teeth fit into each other.

### Gauges: value

```json
{ "file": "gauge_needle", "on": "orb_frame", "x": 60, "y": -11, "frames": 49,
  "value": { "by": "temperature", "from": -150, "to": 150, "shake": { "below": -100, "above": 100 } } }
```

The first picture is shown at `from`, the last one at `to`, the others evenly between them. `from` may be the higher number.

| `by` | Range | Not there |
|---|---|---|
| `temperature` | body temperature of Cold Sweat, -150 to 150 | without Cold Sweat, or with `temperature.enabled` off |
| `health` | percent of the maximum, 0 to 100, without absorption | |
| `mana` | percent, 0 to 100 | without a mana mod |
| `hunger` | percent, 0 to 100 | |
| `air` | percent, 0 to 100, on land 100 | |

- If nothing delivers the value, the picture in the middle is shown. Use an odd number of pictures, so there is a real middle.
- `shake` lets the picture tremble by one picture from `below` downwards and from `above` upwards. One of the two is enough.
- The needle follows smoothly, within about three quarters of a second.
- A gauge has no `time`, `start`, `speed`, `link` or `reverse`.

### Tips

**Lanterns and steam**

- Paint the lamp in the still picture a little darker, otherwise you hardly see the light that pulses over it.
- Do not let a flame go down to 0. A range of 0.6 to 1 looks calm.
- Leave the steam out of the still picture; it shows through between the pictures of the strip.

**Gears**

- **Length of the strip:** only until the gear looks the same again. That is 360 degrees divided by the greatest common divisor of teeth and spokes. 12 teeth and 8 spokes: 360 / 4 = 90 degrees, that is 3 teeth. 8 teeth and 8 spokes: one tooth.
- **Pictures:** about 12 per tooth, and none for longer than about 100 ms. Fewer look like the ticking of a clock.
- **Only teeth and spokes** belong in the strip. Hub and rim stay in the still picture, and light and shadow do not turn with the gear.
- Paint behind the teeth what one sees between them. Over the groove put an opaque dark plate into the still picture, then there is no warning about the covered groove.
- Cut the strip close to the gear, and let equal gears share a file: that saves graphics memory. Each picture needs width x height x 4 bytes, and a third more for its mipmaps in a higher resolution.

## Replacing a graphic of a built-in theme

A resource pack can replace single graphics of a built-in theme: put a file with the same name in `assets/hudscope/hudscope_themes/<theme>/`, for example `assets/hudscope/hudscope_themes/forge/hotbar_selection.png` (the example pack does that). Every theme that takes that graphic from Forge gets yours too.

- **Only the orb frame replaced:** the grooves of the built-in themes are longer *since 0.4.1* (for example Forge 46.7 to 177.9 degrees instead of 55 to 175, Archwood 12.8 to 174 instead of 12 to 170). Also copy the `theme.json` of that theme into your pack and set `groove` to the angles of your frame, for a frame made from the template `"groove": { "from": 55, "to": 175 }`. Otherwise your frame covers the ends of the groove and is not used: you get a warning, and the next resource pack below or the fallback gives the frame.
- Same size as the original (in GUI pixels): nothing else to do. Another size: also copy the `theme.json` of that theme into your pack and set the offset.
- **The built-in themes are HD:** the seven by The Floofy Poofy *since 0.4.0*, Forge *since 0.4.1* (Vanilla: only the orb frames and the medallion). Their belt, flat belt, orb frame, shield, toughness and medallion are pictures at scale 4 with a `.png.mcmeta`. You can replace them with 1:1 pictures (no `.png.mcmeta` needed, see [Giving a picture a scale](#giving-a-picture-a-scale)) or with HD pictures of your own (with a `.png.mcmeta`). The built-in resource pack "Hudscope Pixel Themes" does exactly that with its 1:1 pictures.
- **Groups of the seven themes by The Floofy Poofy:** their shield and toughness pictures are 28 x 33 GUI pixels, their medallion with ring and fills 30 x 30 (Archwood 34 x 34), larger than the places (26 x 29 and 26 x 26) of the templates. Replace the shield together with `armor_shield_tough`, and the medallion together with `level_medallion_ring`, `level_medallion_fill` and `level_medallion_fill_top`, otherwise the group does not fit and comes from the fallback.
- The Cold Sweat overlays of the theme are not used on a canvas you replace (they belong to the old picture). Copy the matching overlays from the templates into your pack, or draw new ones, if you want to keep them. *Since 0.5.0* the same is true for the animations of a theme from a resource pack (the built-in themes have none).
- **Resource packs for Hudscope before 0.3.0** replaced files in `assets/hudscope/textures/gui/hud/` or `textures/gui/sprites/hud/`. These folders are no longer used: move the files to `assets/hudscope/hudscope_themes/forge/` with the same names (the overlays to `overlays/`).

## Testing

1. Turn your pack on and choose your theme in the config screen. F3+T reads changed pictures and the `theme.json` again at once.
2. `/hudscope themes`: your theme in green without warnings is fine; in gold with its warnings; in red if it could not be loaded. *Since 0.4.0* a turquoise line "higher resolution (x4): belt.png, orb_frame.png, ..." lists the pictures with a scale above 1 and, if they come from another resource pack than the `theme.json`, that pack: check that every HD picture is there. *Since 0.4.1* "edges: ..." tells how the glass and the groove meet each HD orb frame, and "game sprites: ..." names the sprites. *Since 0.5.0* "layers: ...", "overhang in front: ..." and "animations: ..." list what the theme has of these.
3. Look at it at GUI scale 2, 3 and 4, with and without Spell Engine (flat belt), in Creative mode, with *Decorations* off, while casting, with effects beside and above the orbs (the *Example Effects* button of the config screen helps), and with Cold Sweat at `/temp set @s -120` and `120` if you made overlays. With animations: stand, walk, sneak and sprint, move an orb away in the layout editor, so you see the whole end of the belt, and turn *Animations* off.

### Messages in the log

Every message starts with `Hudscope theme <id>:` in `logs/latest.log` and is listed under the theme in `/hudscope themes`.

| Message | What to do |
|---|---|
| `theme.json cannot be read (...), the theme is not loaded` | The file is no valid JSON: a comma too many or too few, quotes missing |
| `theme.json is not a JSON object, the theme is not loaded` | The file must start with `{` |
| `theme.json has "format": ..., this Hudscope knows only 1; the theme is not loaded` | Set `"format": 1` |
| `theme.json has "scale": ..., which must be a whole number from 1 to 8; the theme is not loaded` (*since 0.4.0*; up to 0.3.1: `... this Hudscope only draws themes with scale 1 ...`) | Fix `scale`, or remove it for 1:1 pictures |
| `theme.json: unknown keys [...]` | A typo in a key, or a key of a newer Hudscope. The theme loads |
| `theme.json: "belt" has unknown keys [...] (known: x, y)` | A typo inside an object (`belt`, `beltFlat`, `orbFrame`, `groove`, an entry of `offsets`) |
| `theme.json: "...": ... needs whole numbers "x" and "y"` | Offsets are whole numbers |
| `theme.json: "...": ... is not a text` | `name`, `author`, `fallback` and `orbFrame.right` are texts in quotes |
| `theme.json: "groove": ... needs "from" and "to" in degrees, 0 <= from < to <= 180; using 55 to 175` | Fix the angles |
| `theme.json: "fallback": ... is not a theme id, using hudscope:forge` | Write it as `namespace:id` |
| `theme.json: orbFrame.right = "..." is neither "mirror" nor a file name, using the mirror image` | `"mirror"` or a file name in lower case |
| `theme.json: "offsets" has "...", which is no graphic of a theme; ignored` | A typo in a file name (see "All files") |
| `theme.json: "offsets" has "belt": belt, flat belt and orb frame take their offset from "belt", "beltFlat" and "orbFrame"; ignored` | Use these keys instead |
| `theme.json: "offsets" has "...", but the theme has no ....png; that offset is not used` | The picture is missing or has another name |
| `theme.json: colors.... = ... is not a colour (#RRGGBB or #AARRGGBB)` / `unknown colours [...]` / `"colors" is not an object` | Fix the colors (see "Colors") |
| `....png is ... x ..., smaller than its place of ... x ...; using the one of ...` | The picture must be at least as large as its place |
| `....png is ... x ... with its place at ...,... (...); the whole place of ... x ... must be inside the picture; using the one of ...` | Fix the offset, or give one (without it the place is in the middle) |
| `orb_frame.png covers the liquid: ... pixel(s) in the glass above the claws ..., first at ...; ... pixel(s) in the groove (r 31.5 to 35.5, ... to ... degrees), first at ... (box coordinates); they must be fully transparent; using the one of ...` | Make the glass and the groove fully transparent (the first pixel is given in coordinates of the 81 x 81 place), or narrow `groove` |
| `....png covers the skill icon: ... pixel(s) in the 18 x 16 at 3,4 of its place (only 3 x 3 in each corner may be covered), first at ...; used anyway` | Likewise for the item in the selection, the rarity background and the effect icon: clear that area |
| `....png ..., ....png ... are drawn on top of each other and must have the same size and the same place; using all of them from ...` | Give every picture of the group the same size and offset |
| `....png cannot be read (...); using the one of ...` | Not a PNG, or a broken one |
| `overlays/....png is ... x ..., must be ... x ... (as wide as its graphic, ... times as high); no ... effect` | The overlay must match its canvas picture exactly |
| `overlays/....png cannot be read (...); no ... effect` | Not a PNG, or a broken one |
| `....png (orbFrame.right) is missing, using the mirror image` | The right frame named in `orbFrame.right` is not there |
| *Since 0.4.0:* `....png is ... x ..., which is no whole multiple of its scale ... (one GUI pixel is ... x ... pixels of the picture); using the one of ...` | Width and height must be whole multiples of the scale, see [Sizes](#sizes) |
| *Since 0.4.0:* `....png has "scale": ... in its .png.mcmeta, which must be a whole number from 1 to 8; using the one of ...` | Fix the scale in the `.png.mcmeta` |
| *Since 0.4.0:* `....png has a ....png.mcmeta that cannot be read (...); using the one of ...` | The `.png.mcmeta` is no valid JSON |
| *Since 0.4.0:* `level_medallion_ring.png has scale ..., but the code draws it pixel by pixel; it must have scale 1; using the one of ...` (also `_fill`, `_fill_top`) | Ring and fill of the medallion stay 1:1; with a `scale` in the `theme.json` give them a `.png.mcmeta` with `"scale": 1` |
| *Since 0.4.0:* `"....png.mcmeta, section hudscope" has unknown keys [...] (known: scale)` (for the orb frame `scale, grooveCovered`) | A typo in the `.png.mcmeta`. The picture is used |
| *Since 0.4.0:* `orb_frame.png.mcmeta: "grooveCovered": ... needs a list of [from, to] in degrees; ignored` / `"grooveCovered" has ..., which is no [from, to] with 0 <= from < to <= 180; ignored` | Write it as `[[from, to], ...]` |
| `its fallback ... is not loaded, using hudscope:forge` | The fallback theme is missing (its pack is off?) |
| `the fallbacks go round in a circle (... -> ...), using hudscope:forge` | Two themes name each other as fallback |
| *Since 0.4.1:* `theme.json: "sprites": ... needs an object, ...` / `"sprites.armor_shield": ... needs "sprite" (the id of a GUI sprite) and "width" and "height" in whole GUI pixels from 1 to 64; ignored` | Fix the entry, see [Sprites](#sprites-since-041) |
| *Since 0.4.1:* `"sprites.armor_shield": "x" and "y" must be whole numbers from -64 to 64; the sprite is in the middle` / `sprites.armor_shield.toughTint = ... is not a colour (#RRGGBB)` | Fix the value |
| *Since 0.4.1:* `theme.json: "sprites" has "armor_shield", but the theme also has ....png; the sprite is not used` | Remove the picture or the entry |
| *Since 0.4.1:* `armor_shield: the sprite ... is missing (no ...); using the shield of ...` / `... cannot be read (...)` | A typo in the id, or the mod or pack with the sprite is not there |
| *Since 0.5.0:* `theme.json: "layers": ... needs an object with one part of the HUD per key, e.g. "shield": -10` / `"layers" has "...", which is no part of the HUD (known: ...); ignored` / `layers.... = ... is no whole number from -1000 to 1000; ignored` | Fix the entry, see [Layers](#layers-since-050) |
| *Since 0.5.0:* `....png: ... % of it are behind belt.png (layers: shield -10, belt 0)` (or `belt_flat.png`) | The belt hides the part nearly completely. Cut an opening into the belt or remove the layer |
| *Since 0.5.0:* `theme.json: "overhangFront": ... needs a list of names (known: xp_divider, hotbar_selection)` / `"overhangFront" has ..., which cannot be in front (known: ...); ignored` | Write it as `["xp_divider"]` |
| *Since 0.5.0:* `theme.json: "overhangFront" has "...", but the theme has no picture of its own for it; that entry is not used` | Add the picture or remove the entry |
| *Since 0.5.0:* `theme.json: "animations": ... needs a list of entries, e.g. ...` / `animation 1: ... needs an object with "file", "on", "x", "y", "time" and "frames" or "pulse"; left out` | Write it as `[ { ... }, { ... } ]` |
| *Since 0.5.0:* `animation 1 (steam) needs either "frames" or "pulse"; left out` (or `..., not both`) | Every entry has one of them. The number counts the entries of the list, in brackets is the file |
| *Since 0.5.0:* `animation 1 (...): "file": ... is no file name of a picture in the theme folder; left out` / `the theme has no ....png; left out` | A typo, upper case, or the picture is missing |
| *Since 0.5.0:* `animation 1 (...): "on": ... is no picture an animation can lie on (known: ...); left out` | Use one of the file names in the message |
| *Since 0.5.0:* `animation 1 (...) lies on ..., but the theme has no picture of its own for it; left out` | That picture comes from the fallback. Add it to your theme |
| *Since 0.5.0:* `animation 1 (...) needs "x" and "y" in whole GUI pixels from -512 to 512, from the place of ... on; left out` | Whole numbers, in GUI pixels also for HD pictures |
| *Since 0.5.0:* `"frames": ... must be a whole number from 2 to 64` / `"pulse": ... must be "wave" or "flicker"` / `"from" ... and "to" ... must be opacities with 0 <= from <= to <= 1` (each `; left out`) | Fix the value |
| *Since 0.5.0:* `"time": ... must be the ms of one loop, from 800 (16 frames of at least 50 ms) to 600000; left out` | Too short for so many pictures: a longer `time` or fewer pictures |
| *Since 0.5.0:* `"start": ... must be whole ms from 0 to 600000; starting at 0` / `"mirror": ... must be true or false; not mirrored` / `"reverse": ... must be true or false; not reversed` / `"link": ... must be a name; it runs alone` | Fix the value. The animation runs without it |
| *Since 0.5.0:* `"animation 1 (...)" has unknown keys [...] (known: ...)` | A typo, or a key that does not fit, for example `time` together with `value` or `reverse` with `pulse` |
| *Since 0.5.0:* `....png is ... pixels high, which cannot be divided into ... frames of the same height; left out` / `has frames of ... x ..., which is no whole multiple of its scale ...; left out` | Fix the height of the strip or `frames` |
| *Since 0.5.0:* `animation 1 (...): ....png covers the liquid: ...; used anyway` | It lies over the glass or the groove. Move it, or put an opaque plate below it into the orb frame |
| *Since 0.5.0:* `"speed": ... needs an object, e.g. ...; it runs steadily` / `"speed" by ... is not known (known: movement); its speed does not change by it` / `"speed" sprint 5 must be a number from 0 to 4; using 2` | Fix the value, see [Follow the player](#follow-the-player-speed) |
| *Since 0.5.0:* `at speed 2 its pictures would change faster than every 50 ms; it runs at most at 1.5` (for a pulse `its loop would take less than 500 ms`) | A longer `time`, fewer pictures or a lower level. The animation runs, only slower |
| *Since 0.5.0:* `"link" "..." already has the "speed" of animation 1 (...); this one is not used` | Only one entry of a `link` has a `speed` |
| *Since 0.5.0:* `"value": ... needs "by" and two different numbers "from" (first picture) and "to" (last picture); left out` / `"value" by ... is not known (known: ...); it shows the picture in the middle` / `"shake": ... needs a number "below" or "above" or both; ...` | Fix the value, see [Gauges](#gauges-value) |

*Since 0.4.0* the messages about sizes give pictures with a higher scale in GUI pixels and in picture pixels, for example `is 330 x 66 GUI pixels (1320 x 264 at scale 4), smaller than its place of 332 x 67`. The message about the glass and the groove then gives its coordinates in GUI pixels and, for a frame with `grooveCovered`, counts only the pixels outside it.

Not about a single theme:

- `Hudscope: ... is not in a folder assets/<namespace>/hudscope_themes/<id>/ directly, ignored` – the `theme.json` is too deep in the folders.
- `Hudscope config ...: the theme ... is not loaded (...), showing Forge`, and a yellow line in the chat – the config names a theme that does not exist: a typo in the id, or the pack is off.

## Common mistakes

- **Only the belt or the orb frame of a built-in theme replaced, for example recolored: the Cold Sweat effects on it are gone.** That is on purpose: the frost and lava of the old picture would sit at the wrong places. To keep them, copy the matching overlays from the templates (for Forge) into your pack, next to your picture.
- **Half-transparent pixels in the glass or the groove**, often from soft brushes or scaling down: they cover the liquid. Use hard pixels at 1x.
- **A larger picture without an offset:** the place is then in the middle of the picture. That is right for a frame with gems all around, but not for a crown on top.
- **A colored skill frame or effect tint:** the code multiplies it with its color, the result is muddy. Draw them in greyscale.
- **Shield or medallion with a decoration, but not its partners:** the group does not fit, and all of it comes from the fallback.
- **A theme with its own belt but without `belt_flat.png`:** the flat belt (without Spell Engine) comes from the fallback and does not match.
- **Decorations that only look good with the crown:** check your theme with *Decorations* off.
- **The namespace `hudscope`** for your own theme: it works, but another pack can overwrite it. Use your own.
- **HD pictures with a Hudscope older than 0.4.0:** the HUD is huge, because the old version draws every picture pixel as one GUI pixel. Say in your pack's description which Hudscope it needs.
- **An HD orb frame that is see-through right next to the glass or the groove:** then the liquid cannot reach under it and ends in steps. Keep the frame opaque there (see [Orb frames: smooth edges](#orb-frames-smooth-edges-since-041)).
- **A smooth round cut-out and Hudscope 0.4.0:** that version needs stairs of whole GUI pixels and uses the fallback. Write "Needs Hudscope 0.4.1 or later" into the description of your pack.
- **`"scale": 4` in the `theme.json` and 1:1 ring and fill of the medallion without a `.png.mcmeta`:** they get scale 4 too and come from the fallback, with a warning.

- **An animation on `"xp_divider"`:** `on` needs the file name, for example `"xp_divider_engraved"`. Only `overhangFront` uses the short name. If your theme has several dividers, each needs an entry of its own.
- **`time` in an entry with `value`:** a gauge follows the value, it has no time of its own.
- **A second `speed` in a `link` group:** one entry sets it for all of them.
- **The height of a strip cannot be divided by `frames`:** usually a row too many or a wrong number of pictures.
- **`x` and `y` measured from the corner of the picture:** they count from the corner of its place. If your orb frame has the offset `y -44`, something at the top edge of the picture is at `y -44`, not at 0.
- **Animations and a Hudscope older than 0.5.0:** it shows the still picture only, so a gauge has no needle. Say in your pack's description which Hudscope it needs.

## Using a theme in a modpack

Put the theme in a resource pack that is on by default, and set it as the default in your `config/hudscope/client.json`, or give it to one dimension:

```json
{ "theme": { "default": "mypack:ruins", "dimensions": { "minecraft:the_nether": "hudscope:nether_fortress", "minecraft:the_end": "hudscope:end", "mypack:dungeon": "mypack:ruins" } } }
```

See also [For pack makers](For-Pack-Makers).
