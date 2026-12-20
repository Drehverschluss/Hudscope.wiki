# For pack makers

## Pack defaults

Ship these files with your pack:

| File | Content |
|---|---|
| `config/hudscope/client.json` | all settings, see [[Configuration]] |
| `config/hudscope/class_resources.json` | the list of class resources |

The easiest way: set everything in the config screen, then copy the files. A file with only the options you change works too; Hudscope adds the rest with their defaults:

```json
{
  "xp": { "style": "BAR" },
  "effects": { "goodPosition": "SCREEN_CORNER", "badPosition": "SCREEN_CORNER" }
}
```

Players can change the settings in game. If a pack update should not overwrite their choice, ship the files with a mod that copies default configs only once.

## Layout

*Since 0.4.0.* Arrange the HUD in the layout editor (`/hudscope layout`), close it with *Done*, and ship the section `layout` of `client.json` with your defaults. It lists only what differs from the default layout and is the same for every theme. *Since 0.5.0* that includes the roll charges and the layers of the parts (what lies in front of what). Keys and anchors: [Layout](Layout#the-section-layout-in-clientjson).

```json
{
  "layout": {
    "leftOrb": { "anchor": "BOTTOM_LEFT", "x": 16, "y": 0 },
    "rightOrb": { "anchor": "BOTTOM_RIGHT", "x": -16, "y": 0 }
  }
}
```

- Detached parts keep their distance to their screen edge at every window size and GUI scale, so one layout fits all screens.
- Keep the belt attached in the middle if your players use GUI scale 3 or 4: moved far to the side, it makes the HUD smaller on narrow screens (see [Layout](Layout#when-the-hud-gets-smaller)).

## Themes

- **The pixel look by default:** the built-in themes are HD, *since 0.4.1* also Forge; their pixel-art versions are the built-in resource pack *Hudscope Pixel Themes*. To switch it on for your players, add its id to `resourcePacks` in your default `options.txt`, at the end of the list (= on top):

```
resourcePacks:["vanilla","mod_resources","mod/hudscope:resourcepacks/hudscope_pixel_themes"]
```

- **Choose the theme of your pack:** set `theme.default` in your default `client.json`, and the themes of dimensions in `theme.dimensions`, also for dimensions of other mods. See [[Themes]].
- **Your own theme:** put it in a resource pack that is on by default. Every file, the `theme.json`, templates and an example pack: [Creating a theme](Creating-a-theme).
- **Steampunk in your pack** (*since 0.5.0*): the resource pack [Hudscope-Steampunk-Theme.zip](https://github.com/Drehverschluss/Hudscope/raw/main/theme-kit/Hudscope-Steampunk-Theme.zip) is under the MIT license, so you may ship it. Switch it on in your default `options.txt` and set `theme.default` to `hudscope_steampunk:steampunk` or `hudscope_steampunk:steampunk_pixel`, or give it to one dimension.
- **Themes without movement:** `theme.animations: false` lets the animations of every theme stand still.
- **Check it:** `/hudscope themes` lists every theme with the warnings of the last resource load.

```json
{ "theme": { "default": "mypack:ruins", "dimensions": { "minecraft:the_nether": "hudscope:nether_fortress", "minecraft:the_end": "hudscope:end" } } }
```

## Class resources

A class resource is a status effect whose level counts stacks. Hudscope shows it next to the cast bar with its icon and the stacks, and takes it out of the other effects.

```json
{
  "classResources": {
    "entries": [
      { "effect": "wizards:arcane_charge", "maxStacks": 3, "showDuration": false },
      { "effect": "berserker_rpg:rage", "maxStacks": 10, "showDuration": true },
      { "effect": "examplemod:combo_points", "maxStacks": 5, "showDuration": false }
    ]
  }
}
```

| Field | Meaning |
|---|---|
| `effect` | id of the status effect. Effects of mods that are not installed are skipped |
| `maxStacks` | from this many stacks on the number is gold (1 to 100). It does not limit the number |
| `showDuration` | `true` shows the remaining seconds next to the icon |

- The order in the file is the order on the screen.
- **The list is complete:** entries you leave out are not shown as class resources. Keep the default entries you need.
- There is room for four resources without or two with remaining time. The others are shown with the normal effects.
- An empty list (`"entries": []`) turns class resources off.
- To get the default list back, delete the file and run `/hudscope reload`.

## Hiding HUD parts of other mods

Hudscope hides the displays it replaces by itself (see [[Integrations]]). For any other HUD part that is in the way:

1. Join a world once.
2. Look in `logs/latest.log` for the line `Hudscope: HUD layers in drawing order`. It lists the ids of all HUD layers.
3. Add the id to `client.json`:

```json
{ "layers": { "hiddenLayers": ["examplemod:stamina_bar"] } }
```

The config screen has the same list as a text field, with suggestions you complete with Tab.

- The layers are hidden only while the Hudscope HUD is on.
- If no installed mod registers an id, the log says so once.
- Mods that draw without a HUD layer are not in the list. Turn their display off in their own config.

## Hiding effects

`effects.hiddenEffects` keeps single effects out of the HUD, for example permanent ones from armor. It also applies to class resources.

```json
{ "effects": { "hiddenEffects": ["minecraft:night_vision"] } }
```

## Chat width

With Minecraft's default chat width, the chat would cover the left orb at common resolutions, so Hudscope lifts it. If you want the chat to stay at the bottom, make it narrower in your default `options.txt`. At 1920 pixels with GUI scale 2, `chatWidth:0.7` is narrow enough. At 1920 pixels with GUI scale 3 or 4 it is lifted even then, unless you set `chat.lift` to `NEVER`.

## Other mods in your pack

- **Miki's Fantasy HUD:** remove it, both replace the same HUD.
- **Inventory HUD+:** its effect display is not needed any more.
- **Position of other displays:** Hudscope raises Minecraft's `leftHeight` and `rightHeight`. Mods that follow these values, such as Artifacts (flamingo charge), Immersive Aircraft (aircraft health) and Quark (elytra icon), move above the HUD by themselves.
- **Quark's usage ticker** and other displays at fixed places next to the vanilla hotbar may overlap. Move them or turn them off in their own config.

## Checking your pack

1. Look at the HUD with GUI scale 2, 3 and 4.
2. Ride a horse, glide, dive, cast and roll once.
3. Search `logs/latest.log` for "Hudscope": the line `Hudscope integrations:` lists the mods it found, and corrected config values and unknown parts of `layout` are logged there too.
4. Run `/hudscope themes`: every theme of your pack is listed with "no warnings".
