# Getting started

## Install

1. NeoForge 21.1.265 or newer for Minecraft 1.21.1.
2. The Hudscope jar into the `mods` folder of your client. Servers don't need it.
3. Optional: any of the mods on the page [[Integrations]]. Hudscope finds them by itself, there is nothing to set up.

If you use Miki's Fantasy HUD, remove it: both mods replace the same HUD.

## The first look

![The HUD](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/hud.png)

| Part | What it shows |
|---|---|
| Left orb | Health. Around it the groove for hunger, with saturation as a yellow line |
| Right orb | Mana (with RunelessRPG), otherwise hunger. Around it the ring for stamina or air |
| Shield | Armor; the darker it is from below, the more armor toughness you have |
| Upper row | Your spells (Spell Engine) with their keys and cooldowns |
| Lower row | Offhand and hotbar |
| Medallion | Your level; it fills up from below until the next level |
| Arrows | Roll charges (Combat Roll), with the key above |
| Above the belt | Cast bar, class resources to its right, artifacts on cooldown to its left |
| Beside the orbs | Good effects on the left, harmful and neutral ones on the right |

Every part is explained on the page [The HUD](The-HUD).

## Without other mods

With NeoForge only, you get the health orb, a hunger orb and a lower belt without the skill row:

![Hudscope without Spell Engine and without a mana mod](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/without-spell-engine.png)

## Make it yours

Open the settings from the mod list, with `/hudscope config`, or bind *Open settings* under *Options → Controls → Hudscope*. In a world you see every change on your HUD at once. See [[Configuration]].

To move parts of the HUD, open the layout editor: the *Edit Layout* button in the settings or `/hudscope layout`. See [[Layout]].

Prefer the look of the normal Minecraft interface? Choose the theme *Vanilla* in the settings. Prefer the pixel look of the themes? Switch on *Hudscope Pixel Themes* under *Options → Resource Packs*. See [[Themes]].

## Back to the vanilla HUD

Turn off *Hudscope HUD* in the settings. The vanilla HUD and the displays of the other mods are back at once.
