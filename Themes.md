# Themes

A theme changes how the HUD looks: the belt, the orb frames, the slots, the frames of skills and effects, the cast bar and the dividers. Everything stays in its place, so you never have to learn the HUD again. Hudscope comes with eight themes, switches them by dimension if you like, and resource packs can add more.

![The eight built-in themes](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/themes-overview.png)

## The eight themes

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

All themes except Forge are made from the HUD designs by The Floofy Poofy (see [[Credits]]).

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

## HD pack (since 0.4.0)

![Archwood built in and with the HD pack](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/theme-hd-comparison.png)

The resource pack **Hudscope HD Themes** draws the seven themes by The Floofy Poofy in a higher resolution: Nether Fortress, Archwood, Arcane Purple-Gold, Deepslate with Diamond, Deepslate with Ores, Geode and End. Belt, flat belt, orb frames, armor shield and level medallion come in four times the resolution, made from the original designs; the layout stays exactly the same. Forge stays pixel art, and so do the small parts (selection, skill and effect frames, cast bar, dividers).

- **Download:** **TODO – link to the HD pack, added with the release.**
- Put the zip into your `resourcepacks` folder and turn it on (Options > Resource Packs). Choose the theme as always; turn the pack off, and the themes are pixel art again.
- **Needs Hudscope 0.4.0 or later.** An older Hudscope draws the HD pictures four times too large.
- The HD pictures are drawn smoothly scaled down, so they are sharp at every GUI scale. They need a few MB of graphics memory, only for the theme you see.
- `/hudscope themes` shows a line "higher resolution: ..." under each theme the pack changes.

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

Some themes have decorations beyond the belt and the orbs: battlements, lanterns, crystals, a crown on the cast bar. They are always behind your items, icons and numbers. Where a decoration would cover something, that thing moves: the item name and the action bar move up, the effects above the orbs move up, the effects beside the orbs move out, and the artifacts and class resources next to the cast bar move aside a little.

*Decorations* off (`theme.decorations: false`) cuts every graphic to its place: no crowns, nothing reaches beyond the belt and the orbs, and nothing moves.

## /hudscope themes

![/hudscope themes](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/hudscope-themes-command.png)

The command lists every theme Hudscope found, with its id, name, author and the resource pack it comes from (`mod/hudscope` for the built-in ones, `file/...` for resource packs), and the warnings of the last resource load. A theme in red could not be loaded, with the reason. *Since 0.4.0* a turquoise line "higher resolution: belt.png x4 (file/Hudscope HD Themes), ..." lists the pictures of a theme that have a higher resolution and the resource pack they come from, for example with the HD pack. The same lines are written to `logs/latest.log`.

## When something is wrong with a theme

- **A theme that is not loaded** (a typo in the id, or its resource pack is off): the HUD shows Forge, one yellow line in the chat tells you once per game, and the log has the details.
- **A broken graphic in a theme** (wrong size, the glass of the orb covered, not a PNG): that one graphic comes from the theme's fallback, usually Forge, with a warning in the log. The rest of the theme works.
- **Missing graphics** come from the fallback without a warning. That is how a theme can change only a few parts.
- Nothing of this can crash the game. After fixing a resource pack, press F3+T.

Making your own theme: [Creating a theme](Creating-a-theme).
