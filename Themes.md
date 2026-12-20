# Themes

A theme changes how the HUD looks: the belt, the orb frames, the slots, the frames of skills and effects, the cast bar and the dividers. Everything stays in its place, so you never have to learn the HUD again. Hudscope comes with ten themes, switches them by dimension if you like, and resource packs can add more. One of them is [Steampunk](#steampunk), a theme with steam and turning gears that you can download.

![The ten built-in themes](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/themes-overview.png)

## The ten themes

| Theme | Id | Used by default |
|---|---|---|
| Forge | `hudscope:forge` | everywhere (the look of Hudscope before 0.3.0) |
| Nether Fortress | `hudscope:nether_fortress` | in the Nether |
| Archwood | `hudscope:archwood` | |
| Arcane Purple-Gold | `hudscope:arcane` | |
| Deepslate with Diamond | `hudscope:deepslate_diamond` | |
| Deepslate with Ores | `hudscope:deepslate_ores` | |
| Geode | `hudscope:geode` | |
| End | `hudscope:end` | in the End |
| Vanilla (*since 0.4.1*) | `hudscope:vanilla` | |
| Vanilla (Riveted) (*since 0.4.1*) | `hudscope:vanilla_riveted` | |

The seven themes from Nether Fortress to End are made from the HUD designs by The Floofy Poofy (see [[Credits]]). They are drawn in high resolution *since 0.4.0*, Forge *since 0.4.1*; the pictures below show them like that.

### Forge

![Forge](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/theme-forge.png)

### Nether Fortress

![Nether Fortress](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/theme-nether-fortress.png)

### Archwood

![Archwood](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/theme-archwood.png)

### Arcane Purple-Gold

![Arcane Purple-Gold](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/theme-arcane.png)

### Deepslate with Diamond

![Deepslate with Diamond](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/theme-deepslate-diamond.png)

### Deepslate with Ores

![Deepslate with Ores](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/theme-deepslate-ores.png)

### Geode

![Geode](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/theme-geode.png)

### End

![End](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/theme-end.png)

### Vanilla and Vanilla (Riveted)

![Vanilla and Vanilla (Riveted)](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/themes-vanilla.png)

*Since 0.4.1.* The look of the normal Minecraft interface, for everyone who does not want a fantasy look: light stone, slots like in the inventory, and narrow strips behind the slots instead of a wide belt. Vanilla has smooth rings around the orbs, Vanilla (Riveted) four rivets on each ring.

Your armor is shown by the armor icon of the game, with the number on it; it gets darker from below with your armor toughness. The icon is read from the game, so a resource pack that changes it changes the HUD too.

## Steampunk

*Since 0.5.0.* Steampunk is not part of the mod. It is a resource pack with two themes, "Steampunk" in high resolution and "Steampunk (Pixel)" as pixel art, and the example for [everything a theme can do](Example-Steampunk).

![Steampunk while standing, walking and sprinting](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/steampunk.gif)

- Steam and gears follow you: calm while you stand, faster while you walk, fastest while you sprint. The lanterns flicker.
- The gauge at the health orb shows your body temperature (with Cold Sweat) from -150 to +150. From 100 on, where cold and heat hurt, its needle trembles.

**How to get it:**

1. Download [Hudscope-Steampunk-Theme.zip](https://github.com/Drehverschluss/Hudscope/raw/main/theme-kit/Hudscope-Steampunk-Theme.zip) and put it into the `resourcepacks` folder of your game. It needs Hudscope 0.5.0 or later.
2. *Options → Resource Packs*: switch on *Hudscope Steampunk Theme*.
3. In the Hudscope settings, section *Theme*, click the button next to *Theme* until it shows *Steampunk* or *Steampunk (Pixel)*. Or give it to one dimension, for example `minecraft:the_nether = hudscope_steampunk:steampunk`.

![Steampunk in high resolution and as pixel art](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/steampunk-hd-pixel.png)

The look is based on a design by The Floofy Poofy (see [[Credits]]). The pack is under the MIT license.

## High resolution and the classic pixel look (since 0.4.0)

![The themes as pixel art (built-in pack) and in high resolution](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/themes-pixel-vs-hd.png)

The themes are built in at a higher resolution: belt, flat belt, orb frames, armor shield and level medallion come in four times the resolution and are drawn smoothly scaled down, so they are sharp at every GUI scale. *Since 0.4.1* that includes Forge. The small parts (selection, skill and effect frames, cast bar, dividers) stay pixel art; in the two Vanilla themes only the orb frames and the medallion are in high resolution, because the straight parts look right as pixel art.

*Since 0.4.1* the glass and the grooves have smooth edges too, and ornaments over a groove stay whole:

![The orb frame of Archwood in 0.4.0 and 0.4.1](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/themes-smooth-edges.png)

**If you prefer the classic pixel look** of Hudscope 0.3, switch on the built-in resource pack **Hudscope Pixel Themes**:

1. *Options → Resource Packs*.
2. Click *Hudscope Pixel Themes* in the list on the left ("The classic pixel look of Hudscope (built-in)"), so it moves to the right, above "Mod Resources".
3. *Done*. All ten themes are pixel art now, the layout stays the same. (In 0.4.0 the pack had the seven themes by The Floofy Poofy; Forge was pixel art anyway.)

![The built-in pack Hudscope Pixel Themes in the resource pack list](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/pixel-pack-list.png)

- It comes with the mod, like Programmer Art comes with Minecraft: no download. Switch it off the same way.
- Other resource packs can lie above it; their pictures win.
- `/hudscope themes` shows a turquoise line "higher resolution: ..." under each theme drawn in high resolution; with the pixel pack on, these lines are gone.

![Forge as pixel art and in high resolution](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/theme-hd-comparison.png)

## Choosing a theme

In the config screen (see [[Configuration]]), section *Theme*, click the button next to *Theme* until it shows the theme you want. It switches through every theme that is loaded, the built-in ones and those of your resource packs, and you see it on your HUD at once. *Done* saves it.

![The theme settings in the config screen](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/config-themes.png)

In `config/hudscope/client.json` it is `theme.default`:

```json
{ "theme": { "default": "hudscope:geode" } }
```

## A theme for each dimension

![The HUD switches its theme by dimension](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/themes-by-dimension.png)

With *Theme by Dimension* on (the default), the HUD shows the theme of the dimension you are in and the default theme everywhere else. It switches the moment you change dimension: through a portal, when you respawn and when you join a world.

*Themes of Dimensions* holds the pairs, separated by commas:

```
minecraft:the_nether = hudscope:nether_fortress, minecraft:the_end = hudscope:end
```

- Dimensions of other mods work the same way, for example `twilightforest:twilight_forest = hudscope:archwood`. In a world, the field suggests the dimensions of that world and the loaded themes; Tab takes the suggestion.
- The id of the dimension you are in is shown on the F3 screen.
- A dimension or theme that is not known is shown in yellow but kept, so a pair for a mod you add later already works.
- While the config screen is open, a new *Theme* also shows in a dimension that has a theme of its own, so you can compare.
- *Theme by Dimension* off: always the default theme.

In `client.json`:

```json
{
  "theme": {
    "byDimension": true,
    "dimensions": {
      "minecraft:the_nether": "hudscope:nether_fortress",
      "minecraft:the_end": "hudscope:end"
    }
  }
}
```

## Decorations

Some themes have decorations beyond the belt and the orbs: battlements, lanterns, crystals, a crown on the cast bar. They are always behind your items, icons and numbers; a theme may only put the decoration of the XP divider and the selection in front of the skill frames (*since 0.5.0*). Where a decoration would cover something, that thing moves: the item name and the action bar move up, the effects above the orbs move up, the effects beside the orbs move out, and the artifacts and class resources next to the cast bar move aside a little.

*Decorations* off (`theme.decorations: false`) cuts every graphic to its place: no crowns, nothing reaches beyond the belt and the orbs, and nothing moves.

## Animations (since 0.5.0)

A theme can have parts that move. The built-in themes have none; [Steampunk](#steampunk) shows what is possible. *Animations* off (`theme.animations: false`) lets everything stand still. Only gauges keep showing their value, because a needle that stands still would show something wrong.

Animations never flash: every picture stays for at least a twentieth of a second.

## /hudscope themes

![/hudscope themes](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/hudscope-themes-command.png)

The command lists every theme Hudscope found, with its id, name, author and the resource pack it comes from (`mod/hudscope` for the built-in ones, `file/...` for resource packs), and the warnings of the last resource load. A theme in red could not be loaded, with the reason. The same lines are written to `logs/latest.log`. The picture shows the end of the list. Turquoise lines tell more about a theme:

- "higher resolution (x4): belt.png, ..." (*since 0.4.0*): its pictures with a higher resolution, and the resource pack they come from if it is another one than that of the theme.
- "edges: ..." (*since 0.4.1*): how the glass and the groove meet each HD orb frame, "at the resolution of the picture" (smooth) or "in whole GUI pixels".
- "game sprites: ..." (*since 0.4.1*): sprites of the game, a mod or a resource pack the theme shows, such as the armor icon in the Vanilla themes, and the pack they come from.
- "layers: ..." (*since 0.5.0*): which parts the theme puts further to the front or to the back.
- "overhang in front: ..." (*since 0.5.0*): decorations that lie in front of the skill frames.
- "animations: ..." (*since 0.5.0*): every animation with its length, its speed and the picture it lies on.

The entry of Steampunk has the last two:

![/hudscope themes: the entry of Steampunk](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/hudscope-themes-steampunk.png)

## When something is wrong with a theme

- **A theme that is not loaded** (a typo in the id, or its resource pack is off): the HUD shows Forge, one yellow line in the chat tells you once per game, and the log has the details.
- **A broken graphic in a theme** (wrong size, the glass of the orb covered, not a PNG): that one graphic comes from the theme's fallback, usually Forge, with a warning in the log. The rest of the theme works.
- **Missing graphics** come from the fallback without a warning. That is how a theme can change only a few parts.
- Nothing of this can crash the game. After fixing a resource pack, press F3+T.

Making your own theme: [Creating a theme](Creating-a-theme). A complete one, file by file: [Example: Steampunk](Example-Steampunk).
