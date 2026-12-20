# Example: Steampunk

*Since 0.5.0.* The resource pack "Hudscope Steampunk Theme" is a complete theme with everything Hudscope can do: animations that follow the player, a gauge, a right orb frame of its own, pictures in high resolution and Cold Sweat overlays. This page goes through it file by file. Every key is explained in [Creating a theme](Creating-a-theme), above all in [Animations](Creating-a-theme#animations-since-050).

![Steampunk while standing, walking and sprinting](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/steampunk.gif)

- [The pack](#the-pack)
- [theme.json](#themejson)
- [The parts that move](#the-parts-that-move)
- [Steam](#steam)
- [Lanterns](#lanterns)
- [Glass tubes](#glass-tubes)
- [Gears](#gears)
- [The gauge](#the-gauge)
- [The gear on the XP divider](#the-gear-on-the-xp-divider)
- [The orb frames](#the-orb-frames)
- [High resolution](#high-resolution)
- [Cold Sweat overlays](#cold-sweat-overlays)
- [Make it yours](#make-it-yours)

## The pack

| What | Where |
|---|---|
| Download | [Hudscope-Steampunk-Theme.zip](https://github.com/Drehverschluss/Hudscope/raw/main/theme-kit/Hudscope-Steampunk-Theme.zip), into your `resourcepacks` folder. Needs Hudscope 0.5.0 |
| The same files on GitHub | [theme-kit/steampunk/](https://github.com/Drehverschluss/Hudscope/tree/main/theme-kit/steampunk) |

```
assets/hudscope_steampunk/hudscope_themes/
  steampunk/            "Steampunk": high resolution, 4 x 4 picture pixels per GUI pixel
  steampunk_pixel/      "Steampunk (Pixel)": the same look as pixel art, 1:1
```

Each folder is a whole theme with a `theme.json`, its pictures and the folder `overlays/`. If you want to learn from it, start with `steampunk_pixel`: the files are small, and one picture pixel is one GUI pixel.

The pack is under the MIT license: use its files for your own themes as you like. The look is based on a design by The Floofy Poofy (see [[Credits]]).

## theme.json

The part without the animations:

```json
{
  "format": 1,
  "name": "Steampunk",
  "author": "The Floofy Poofy",
  "belt": { "x": -32, "y": -7 },
  "beltFlat": { "x": -32, "y": -7 },
  "orbFrame": { "x": -10, "y": -44, "right": "orb_frame_right" },
  "offsets": {
    "xp_divider_engraved": { "x": 0, "y": -4 },
    "xp_divider_bronze": { "x": 0, "y": -4 },
    "armor_shield": { "x": -1, "y": -2 },
    "armor_shield_tough": { "x": -1, "y": -2 }
  },
  "overhangFront": ["xp_divider"],
  "groove": { "from": 9.0, "to": 172.2 },
  "fallback": "hudscope:forge"
}
```

- The orb frame reaches 44 GUI pixels above its place: the chimney. The belt reaches 32 pixels beyond its place on both sides: the gears and pipes at its ends, which you see when an orb is moved away or in creative mode.
- It also sets a few `colors`, so numbers and empty grooves fit the brass.
- "Steampunk (Pixel)" names `hudscope_steampunk:steampunk` as its `fallback`.

## The parts that move

![The parts of Steampunk with the names of their files, and the first pictures of steam.png](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/steampunk-parts.png)

The examples below are from `steampunk`. In `steampunk_pixel` a few numbers differ, for example the needle has 13 pictures instead of 49.

## Steam

```json
{ "file": "steam", "on": "orb_frame", "x": 20, "y": -44, "frames": 16, "time": 1600,
  "speed": { "by": "movement", "still": 0.6, "sneak": 0.8, "walk": 1.0, "sprint": 2.0 } },
{ "file": "steam", "on": "orb_frame_right", "x": 15, "y": -44, "frames": 16, "time": 1600, "start": 700, "mirror": true,
  "speed": { "by": "movement", "still": 0.6, "sneak": 0.8, "walk": 1.0, "sprint": 2.0 } }
```

- `steam.png` has 16 pictures of 46 x 28 GUI pixels, one below the other.
- Both chimneys use the same file. The right one is flipped (`mirror`) and 0.7 seconds later (`start`), so they do not puff at the same time.
- 1600 ms for 16 pictures are 100 ms each. While you sprint it runs twice as fast, 50 ms each: that is the limit.
- The chimney in `orb_frame.png` is drawn without steam.

## Lanterns

```json
{ "file": "lantern_glow", "on": "orb_frame", "x": -10, "y": 20, "pulse": "flicker", "from": 0.6, "to": 1.0, "time": 3200 },
{ "file": "lantern_glow", "on": "orb_frame_right", "x": 74, "y": 20, "pulse": "flicker", "from": 0.6, "to": 1.0, "time": 3200, "start": 1100, "mirror": true }
```

- `lantern_glow.png` is one picture of the burning lamp. The lamp in the orb frame itself is painted darker.
- The opacity goes from 0.6 to 1, so the lantern never goes out.
- The belt has lanterns at its ends too (`lantern_glow_belt_left` and so on). Each has another `start`, so no two flicker together.

## Glass tubes

```json
{ "file": "tube_glow_belt_left", "on": "belt", "x": 8, "y": 36, "pulse": "wave", "from": 0.0, "to": 0.75, "time": 6400, "start": 0 },
{ "file": "tube_glow_belt_right", "on": "belt", "x": 311, "y": 36, "pulse": "wave", "from": 0.0, "to": 0.75, "time": 6400, "start": 2000 }
```

The blue tubes at both ends of the belt glow with a slow `wave`. Here `from` may be 0, because the tube in the belt is already painted blue.

## Gears

22 gears turn. A single one needs one entry:

```json
{ "file": "gear_frame", "on": "orb_frame", "x": 5, "y": 53, "frames": 36, "time": 3240,
  "speed": { "by": "movement", "still": 0.65, "sneak": 0.8, "walk": 1.0, "sprint": 1.8, "wobble": 0.2 } }
```

- **How long the strip is:** this gear has 12 teeth and 8 spokes. It looks the same again after 3 teeth, so the strip has 3 x 12 = 36 pictures of 90 ms. A gear with 16 teeth and 8 spokes needs 2 teeth (24 pictures).
- **What is in the strip:** only the teeth and the spokes. Rim and hub are painted in `orb_frame.png`, so the light on them stands still.
- **Over the groove:** this gear covers a part of the groove of the orb. Behind its teeth, `orb_frame.png` has an opaque dark plate.
- **`wobble` 0.2** lets every gear run a little unevenly, so they do not look like clockwork.

Two gears that mesh, on top of the right orb:

```json
{ "file": "gear_chimney", "on": "orb_frame_right", "x": 21, "y": -17, "frames": 24, "time": 2160, "reverse": true, "link": "crown",
  "speed": { "by": "movement", "still": 0.65, "sneak": 0.8, "walk": 1.0, "sprint": 1.8, "wobble": 0.2 } },
{ "file": "gear_crown", "on": "orb_frame_right", "x": 4, "y": -15, "frames": 24, "time": 2160, "link": "crown" }
```

- The same `link` gives them one clock, also with the `wobble`. `reverse` turns one of them the other way.
- Three gears at each end of the belt work the same way. The two small ones share `gear_small.png`; `start` moves one of them by half a tooth, so the teeth fit.
- Equal gears share a file: all eight small ones use `gear_small.png`. Single gears that mesh with none, like `gear_frame`, have no `link`.
- The right `gear_frame` has `mirror` and no `reverse`: a flipped gear turns the other way by itself.

## The gauge

![The gauge from cold to hot and back](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/steampunk-gauge.gif)

```json
{ "file": "gauge_needle", "on": "orb_frame", "x": 60, "y": -11, "frames": 49,
  "value": { "by": "temperature", "from": -150, "to": 150, "shake": { "below": -100, "above": 100 } } }
```

- `gauge_needle.png` has 49 pictures of the needle, from the lower left over the top to the lower right (270 degrees). The dial with its blue and red marks is painted in `orb_frame.png`.
- 49 is an odd number, so there is a picture exactly in the middle, for 0 and for players without Cold Sweat. The pixel version has 13.
- From 100 on, where cold and heat hurt, the needle trembles.
- `health`, `mana`, `hunger` or `air` with `"from": 0, "to": 100` would make it a gauge for those.

## The gear on the XP divider

```json
"overhangFront": ["xp_divider"],
"animations": [
  { "file": "gear_divider", "on": "xp_divider_engraved", "x": 108, "y": -5, "frames": 12, "time": 1080,
    "speed": { "by": "movement", "still": 0.65, "sneak": 0.8, "walk": 1.0, "sprint": 1.8, "wobble": 0.2 } },
  { "file": "gear_divider_copper", "on": "xp_divider_bronze", "x": 108, "y": -5, "frames": 12, "time": 1080,
    "speed": { "by": "movement", "still": 0.65, "sneak": 0.8, "walk": 1.0, "sprint": 1.8, "wobble": 0.2 } }
]
```

- The gear is higher than the divider, so it reaches over the skill frames. `overhangFront` puts it in front of them, and its animation comes along.
- The player can choose the engraved or the bronze divider, so each has an entry and a file of its own. The plain divider of the flat belt has no gear.
- 8 teeth and 8 spokes: one tooth is enough, 12 pictures.

## The orb frames

- The right frame is a picture of its own (`orb_frame_right.png`), because only the left one has the gauge. That is why every animation of the orbs is there twice, once with `"on": "orb_frame"` and once with `"on": "orb_frame_right"`.
- The groove runs from clamp to clamp, 9 to 172.2 degrees. The clamps and the gear lie over it. `orb_frame.png.mcmeta` says so, otherwise the check would find the groove covered:

```json
{ "hudscope": { "scale": 4, "grooveCovered": [[168.3, 172.2], [9, 13.6], [15.3, 66.8]] } }
```

More about it: [Ornaments in front of the groove](Creating-a-theme#ornaments-in-front-of-the-groove-groovecovered).

## High resolution

- Almost every picture in `steampunk/` has a `.png.mcmeta` with `"scale": 4`, the strips too. `steam.png` is 184 x 1792 pixels: 46 x 28 GUI pixels, times 4, times 16 pictures.
- Ring and fill of the level medallion stay 1:1 and have none, as [Creating a theme](Creating-a-theme#parts-with-rules-of-their-own) explains.
- `x` and `y` in the `theme.json` are GUI pixels in both themes.
- Animations in high resolution need graphics memory: the whole theme about 13 MB, the pixel version less than 1 MB.

## Cold Sweat overlays

- `overlays/` has frost, icicles, soot, glow and lava for the belt, the flat belt and both orb frames. Those of the frames have scale 4, the icicles and those of the belt are 1:1.
- Overlays lie on top of the animations. They are drawn without the teeth of the gears, because those move on below them, and they leave the dial of the gauge free, so you can read it in every weather.

## Make it yours

1. Unzip the pack and rename the folder `hudscope_steampunk` to a namespace of your own. In the `theme.json` of the pixel theme change the `fallback` too, or remove it.
2. Keep only one of the two theme folders. `steampunk_pixel` is easier to paint.
3. Try small changes first: `"time": 3200` for calmer steam, `"by": "health"` with `"from": 0, "to": 100` for the gauge.
4. Press F3+T after every change and look at `/hudscope themes`: it lists every animation and tells you what is wrong.
5. Remove what you do not need: delete its entry in `animations`. A gear without its entry has no teeth, so paint them into the still picture.
