# The HUD

The pictures on this page show the theme Forge. Nine more themes change how the belt, the orb frames and the slots look, but not where anything is: see [[Themes]]. You can move every part and decide which one lies in front: see [[Layout]].

- [Orbs](#orbs)
- [Belt](#belt)
- [Experience](#experience)
- [Skills](#skills)
- [Above the belt](#above-the-belt)
- [Status effects](#status-effects)
- [Special cases](#special-cases)

## Orbs

![Liquid in motion](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/liquid.gif)

The orbs are filled with liquid. It sloshes when a value changes, leans when you turn quickly and bounces when you jump or land. After a hit or a spell, the lost part stays bright for a moment and then drains away. Both can be turned off (`orbs.slosh`, `orbs.damageTrail`).

### Health orb (left)

![Health orb](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/orbs-health.png)

| Look | Meaning |
|---|---|
| Red | Health |
| Pulsing | Low health, by default a quarter or less (`orbs.lowHealthPulse`) |
| Golden layer, "+12" | Absorption |
| Green | Poison |
| Dark green | Fatal Poison from More RPG Library; unlike normal poison it can kill you |
| Dark grey | Wither |
| Icy blue | Freezing |

If several apply at once, the order is Fatal Poison, poison, wither, freezing.

The groove on the outside shows **hunger**, the yellow line in it **saturation**. While you ride, it shows the **health of your mount** in pink.

### Right orb

![Right orb](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/orbs-mana.png)

| Look | Meaning |
|---|---|
| Blue | Mana (RunelessRPG) |
| Red | Mana debt (Borrowed Power) |
| Blinking | Not enough mana for the spell |
| Orange | No mana mod: the orb shows hunger, with saturation as a yellow line |

The ring on the outside shows one thing at a time: **air** (white) under water, the stamina of your **Icarus wings** while flying, otherwise **Paraglider's stamina** (green). It pulses when stamina runs low and is red while you are exhausted.

## Belt

- **Hotbar and offhand** are always visible.
- **Armor** is the number on the shield. Armor toughness darkens the shield from below; at 12 (full netherite armor) it is completely dark (`belt.toughnessFull`).
- **Roll charges** (Combat Roll) are the arrows on the lower right. With more than four charges, "+N" counts the others. *Since 0.5.0* you can move them in the layout editor, for example below the crosshair, or hide them; see [Layout](Layout#roll-charges-below-the-crosshair).
- **Attack indicator:** if you set it to *Hotbar* in the video settings, it is in the right column of the belt. While the roll charges cover that place, and always with the flat belt, it is above the belt.

## Experience

![Fill, ring and bar](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/xp-styles.png)

The medallion shows your level and the progress to the next one, as a **fill** from below or as a **ring**. It lights up when you gain XP and flashes on a level up. If you prefer the classic way, choose the **bar** between skills and hotbar. The line between the two rows can be engraved or bronze.

## Skills

With [Spell Engine](https://www.curseforge.com/minecraft/mc-mods/spell-engine), the upper row shows your spells in Spell Engine's own order.

| Frame | The spell comes from |
|---|---|
| Blue | your weapon (main hand or offhand) |
| Purple | your spell book |
| Gold | a relic or another worn trinket |
| Silver | armor or a set bonus |
| Grey | anything else |
| Dashed | free slot |

- The small label on the lower right is the **key**; mouse buttons are shown as a mouse.
- **On cooldown** the slot is dark, with the remaining seconds (from 60 seconds on in minutes: "2M").
- The spell you are **casting** has a brighter frame.
- The whole row turns dark while your keys go to the hotbar instead: while you hold Spell Engine's bypass key (left Alt by default), or while sneaking if you turned on that option in Spell Engine.

## Above the belt

![Artifacts, cast bar and class resources](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/above-the-belt.png)

- **Cast bar** in the color of the spell school, only while casting. Messages such as "On Cooldown" or "Missing Mana" appear in the same place.
- **Class resources** on the right, such as Arcane Charge or Rage: the icon with its stacks, gold when it is full. Some also show the remaining seconds in small numbers.
- **Artifacts on cooldown** on the left. From four on, "+N" counts the rest.

## Status effects

Good effects are on the left, harmful ones on the right. Neutral effects are on the right too (`effects.neutralEffectsSide`).

| Beside the orbs (default) | Above the orbs | In the corners |
|---|---|---|
| ![Beside the orbs](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/effects-beside-orbs.png) | ![Above the orbs](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/effects-above-orbs.png) | ![In the corners](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/effects-corners.png) |

You can choose the position for each side separately. If the screen is too narrow for effects beside the orbs, they are shown above them. In the layout editor you can also drag each block anywhere; its position is then *Free (Editor)* (see [[Layout]]).

![Frames and remaining time](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/effects-looks.png)

- **Frame:** green for good, red for harmful, grey for neutral effects.
- **Remaining time** as a bar, a number or not at all. Infinite effects have no time.
- **Level** from II on in the upper right of the icon.
- Effects **blink** during their last 10 seconds. Effects from a beacon are paler and don't blink.
- Effects keep their place. After one ends, its place stays free for two seconds in case it comes back, then the others move up.
- **More effects than places:** "+N" counts the rest. A new effect always gets a place; it takes the one of an infinite or long effect.

## Temperature (Cold Sweat)

![Both orbs in the cold and in the heat](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/temperature-cold-hot.png)

With Cold Sweat both orbs show your body temperature: rime, ice crystals and frost in the cold, a glowing rim, soot, embers, boiling and steam in the heat. The frames get frost and icicles or soot and glowing edges that break open into cracks of lava, and frost, icicles, soot and lava creep onto the belt the further, the colder or hotter you are. The health orb shows your frozen health as a lid of ice and flashes on cold and heat damage. A readout with Cold Sweat's icons sits to the left above the belt. Details: [Integrations](Integrations#cold-sweat).

## Special cases

### Riding

![Riding a horse](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/riding.png)

The left groove shows the health of your mount. On mounts that can jump, the jump bar appears between skills and hotbar.

### Creative and spectator mode

![Creative mode](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/creative.png)

In creative mode there is only the belt, without orbs, armor and level; both ends of the belt are shown in full. With Cold Sweat the temperature around you is shown above its left end. Spectator mode shows the vanilla HUD, and F1 hides everything.

### Without a mana mod

![Without a mana mod](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/without-mana-mod.png)

The right orb shows hunger and the groove on the left stays empty.

### Without Spell Engine

![Without Spell Engine](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/without-spell-engine.png)

There is no skill row and the belt is lower.

### Small windows

The HUD needs 474 GUI pixels in width. If the GUI is narrower, for example at 1366 × 768 with GUI scale 3, the whole HUD is drawn one GUI scale smaller. It always fits and stays sharp. If you moved the belt sideways in the layout editor, it needs more width; see [Layout](Layout#when-the-hud-gets-smaller).
