# Configuration

## The config screen

![Config screen](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/config-screen.png)

Open it in one of three ways:

- the *Config* button in the mod list
- the command `/hudscope config`
- the key *Open settings* (*Options → Controls → Hudscope*, not bound by default)

In a world, every change shows on your real HUD at once. *Done* or Esc saves, *Cancel* takes everything back.

| Button | What it does |
|---|---|
| Example Effects | shows 15 example effects instead of your own, so you can try positions and looks. They do nothing and are gone when you close the screen |
| Edit Layout | in the section *Layout*: opens the layout editor (only in a world), see [[Layout]]. *Cancel* in the config screen keeps what you saved in the editor |
| Show Only the HUD | hides the settings until you click or press a key |
| Defaults | sets everything to its default; click twice to confirm |
| Open class_resources.json | opens the list of class resources in your text editor |
| Reload | reads both files again; changes that are not saved are lost |

Settings that do nothing at the moment are greyed out, and their tooltip tells you why.

## The file

`config/hudscope/client.json` has the same options with comments. After editing it by hand, run `/hudscope reload` or press F3+T. Missing options get their default and unknown ones are removed. If a value is out of range or the file is not valid JSON, the old file is kept as `client.json.bak`.

### hud

| Option | Default | Meaning |
|---|---|---|
| `enabled` | `true` | Hudscope replaces the vanilla HUD. `false`: the HUD is as without Hudscope |

### orbs

| Option | Default | Meaning |
|---|---|---|
| `showNumbers` | `true` | Current and maximum value in the middle of the orbs |
| `lowHealthPulse` | `0.25` | The health orb pulses at or below this share of your health. `0` turns it off |
| `damageTrail` | `true` | Lost health and spent mana stay bright for a moment |
| `slosh` | `true` | The liquid sloshes. `false`: only calm waves |

### belt

| Option | Default | Meaning |
|---|---|---|
| `toughnessFull` | `12` | Armor toughness at which the shield is completely dark (1 to 1000; the slider goes up to 40) |

### theme

How the themes look and how they switch: [[Themes]].

| Option | Default | Meaning |
|---|---|---|
| `default` | `hudscope:forge` | The theme of the HUD, as a theme id. Built in: `hudscope:forge`, `hudscope:nether_fortress`, `hudscope:archwood`, `hudscope:arcane`, `hudscope:deepslate_diamond`, `hudscope:deepslate_ores`, `hudscope:geode`, `hudscope:end`, `hudscope:vanilla`, `hudscope:vanilla_riveted`; resource packs can add more. A theme that is not loaded shows Forge |
| `byDimension` | `true` | In a dimension listed in `dimensions` the HUD shows its theme, elsewhere the default one. `false`: always the default theme |
| `dimensions` | Nether: `hudscope:nether_fortress`, End: `hudscope:end` | Pairs `"dimension id": "theme id"`, also for dimensions of other mods. Unknown dimensions and themes are kept |
| `decorations` | `true` | Decorations of a theme beyond the belt and the orbs (battlements, lanterns, crowns). `false`: every graphic is cut to its place |
| `animations` | `true` | *Since 0.5.0:* parts of a theme may move, for example steam, gears or flickering lanterns. `false`: they stand still, only gauges keep showing their value. Only some themes have animations; the built-in ones do not |

In the config screen *Theme* is a button that switches through the loaded themes, and *Themes of Dimensions* is a text field with the pairs `dimension = theme`, separated by commas; Tab completes a dimension or a theme.

### layout

*Since 0.4.0.* Where the parts of the HUD are, written by the layout editor; only the parts that differ from the default are listed. *Since 0.5.0* it also holds the `layer` of a part: what lies in front of what. The config screen has no rows for it, only the *Edit Layout* button. The keys, the anchors and an example: [Layout](Layout#the-section-layout-in-clientjson).

### xp

| Option | Default | Meaning |
|---|---|---|
| `style` | `MEDALLION` | `MEDALLION`: progress in the level medallion. `BAR`: a bar between skills and hotbar |
| `medallion` | `FILL` | `FILL` from below or `RING`, only with `MEDALLION` |
| `divider` | `ENGRAVED` | Line between skills and hotbar: `ENGRAVED` or `BRONZE`, only with `MEDALLION` and Spell Engine |

### skills

| Option | Default | Meaning |
|---|---|---|
| `showKeys` | `true` | Key on every skill slot |
| `showCooldownNumbers` | `true` | Remaining cooldown as a number. `false`: the slot is only dark |

### effects

| Option | Default | Meaning |
|---|---|---|
| `goodPosition` | `BESIDE_ORB` | Left side: `BESIDE_ORB`, `ABOVE_ORB`, `SCREEN_CORNER` or `FREE`. `FREE` (*Free (Editor)*, since 0.4.0) is where the layout editor put the block; choosing another value puts it back on its orb |
| `badPosition` | `BESIDE_ORB` | The same for the right side |
| `frame` | `COLORED` | `COLORED` (3 effects per row) or `NONE` (4 per row) |
| `time` | `BAR` | Remaining time: `BAR`, `TEXT` (number) or `NONE` |
| `maxRows` | `3` | Rows per side, 1 to 8. Beside the orbs and with frames at most 3; above the orbs as many as the height of the screen allows |
| `neutralEffectsSide` | `RIGHT` | `RIGHT`: with the harmful effects. `LEFT`: with the good ones |
| `showHiddenEffects` | `true` | Also shows effects without an icon in the vanilla HUD, for example from many worn items |
| `hiddenEffects` | `[]` | Effects that are never shown, for example `["minecraft:night_vision"]` |

### temperature

Only with Cold Sweat; without it the options are greyed out in the config screen.

| Option | Default | Meaning |
|---|---|---|
| `enabled` | `true` | Hudscope shows your body temperature and hides Cold Sweat's temperature icons at the hotbar. `false`: Cold Sweat's own displays stay, the HUD is as without Cold Sweat |
| `orbEffects` | `BOTH` | Ice and heat in the glass and on the frames: `BOTH` orbs, only the `HEALTH` orb, or `OFF`. The ice lid and the flash on damage are always in the health orb only |
| `beltEffects` | `true` | Frost, icicles, soot, glow and lava lines creep from the orbs onto the belt; the colder or hotter, the further. Each half follows its orb. Does nothing with `orbEffects` `OFF` |
| `indicator` | `true` | The temperature readout to the left above the belt. Cold Sweat's switches for its icon, readout and gauge apply as well |

### chat

| Option | Default | Meaning |
|---|---|---|
| `lift` | `AUTO` | Draws the chat above the left orb. `AUTO`: only if it would cover the orb, and never with ChatDeck. `ALWAYS` or `NEVER` |

### layers

| Option | Default | Meaning |
|---|---|---|
| `hiddenLayers` | `[]` | Further HUD layers of other mods to hide, see [For pack makers](For-Pack-Makers#hiding-hud-parts-of-other-mods) |

## Commands

| Command | What it does |
|---|---|
| `/hudscope config` | opens the config screen |
| `/hudscope layout` | opens the layout editor (*since 0.4.0*) |
| `/hudscope reload` | reads `client.json` and `class_resources.json` again |
| `/hudscope themes` | lists every theme found with its author, the resource pack it comes from and the warnings of the last resource load (also in the log); *since 0.4.0* also its pictures with a higher resolution ("higher resolution: ..."), *since 0.4.1* how glass and groove meet its orb frames ("edges: ...") and the sprites of the game it uses ("game sprites: ..."), *since 0.5.0* its layers ("layers: ..."), what lies in front of the skill frames ("overhang in front: ...") and its animations ("animations: ..."), see [[Themes]] |

**Keys** (*Options → Controls → Hudscope*, none bound by default): *Open settings* opens the config screen, *Edit layout* (*since 0.4.0*) the layout editor.

All of them run on your client only, so they work on servers without Hudscope too.
