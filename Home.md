<p align="center">
  <img src="https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/common/src/main/resources/hudscope.png" alt="Hudscope" width="160">
</p>

# Hudscope - Combined RPG HUD

Hudscope replaces the vanilla HUD with one layout inspired by Diablo: a health orb on the left, a mana orb on the right and a belt between them with the hotbar, nine skill slots, armor and level. Mana, spells, cooldowns, roll charges, stamina, class resources and status effects all have their place in that one HUD, and a layout editor lets you move every part. Ten themes change its look, by dimension if you like, and resource packs can add their own. Minecraft 1.21.1, NeoForge, client only.

I built it mainly for my modpack [ImmersiveRPG & MineColonies](https://www.curseforge.com/minecraft/modpacks/immersiverpg-minecolonies), but it works in any pack and on its own.

![The whole HUD while casting a fireball](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/hudscope-title.png)

## At a glance

- **Orbs with moving liquid** for health and mana, with hunger, stamina and air in the grooves around them. See [The HUD](The-HUD).
- **Nine skill slots** for Spell Engine right above the hotbar, with keys, cooldowns and a cast bar.
- **Body temperature** with Cold Sweat: ice and heat in the orbs, on the frames and the belt, frozen health as a lid of ice.
- **Layout editor:** drag every part of the HUD where you want it, detach it from the belt or hide it. See [[Layout]].
- **Ten themes** in high resolution, from stone and bronze to geode and End, and two in the look of the normal Minecraft interface, switching by dimension. The classic pixel look comes as a built-in resource pack. See [[Themes]].
- **Your own themes** in a resource pack, with templates and two example packs. *Since 0.5.0* they can move: steam, turning gears, gauges. See [Creating a theme](Creating-a-theme).
- **Status effects** with three positions, optional frames and three ways to show the remaining time.
- **Every integration is optional.** What you don't have installed simply isn't there. See [[Integrations]].
- **Config screen** with your real HUD as a preview. See [[Configuration]].
- **Made for modpacks:** plain JSON files in `config/hudscope/`. See [For pack makers](For-Pack-Makers).
- **Read only:** Hudscope only shows values. It changes nothing in your world and sends nothing to the server.

## Quick start

1. Install NeoForge 21.1.265 or newer for Minecraft 1.21.1.
2. Put the Hudscope jar into the `mods` folder of your **client**. A server does not need it.
3. Join a world. See [Getting started](Getting-Started).

## Pages

| Page | Content |
|---|---|
| [Getting started](Getting-Started) | Installation and a first look at every part |
| [The HUD](The-HUD) | Orbs, belt, XP, skills, effects and special cases such as riding or creative mode |
| [[Integrations]] | What Hudscope shows for each mod, what it hides, what happens if an integration fails |
| [[Configuration]] | The config screen and all options of `client.json` |
| [[Layout]] | The layout editor: moving, detaching and hiding parts, what lies in front, the section `layout` |
| [[Themes]] | The ten themes, the pixel look, Steampunk to download, choosing one, themes by dimension, decorations and animations, `/hudscope themes` |
| [Creating a theme](Creating-a-theme) | Your own theme in a resource pack: every file, `theme.json`, layers, animations, templates, example pack |
| [Example: Steampunk](Example-Steampunk) | A complete theme with animations, explained file by file |
| [For pack makers](For-Pack-Makers) | Pack defaults, layout, class resources, hiding layers and effects, chat width |
| [[Compatibility]] | Versions, other HUD mods, shaders, servers |
| [Known limitations](Known-Limitations) | What Hudscope cannot do |
| [[FAQ]] | Common questions |
| [[Credits]] | Mods, inspiration, license |
