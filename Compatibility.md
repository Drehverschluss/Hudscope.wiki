# Compatibility

Hudscope needs only NeoForge 21.1.265 or newer for Minecraft 1.21.1.

## Versions of the optional mods

| Mod | Lowest version |
|---|---|
| Spell Engine | 1.10.9 |
| RunelessRPG | 0.4.2 (0.4.3 or newer recommended) |
| Combat Roll | 2.0.6 |
| Paraglider | 21.1.5 |
| Icarus | 4.8.1 |
| AppleSkin | 3.0.9 |
| Artifacts | 13.2.5 |
| JourneyMap | 1.21.1-6.0.10 |
| RarityCore | 1211.14.9 |
| Cold Sweat | 2.4.5 |

These are the versions I tested. With an older version of one of these mods, NeoForge shows an error and does not start the game; update the mod in that case.

Also tested: Farmer's Delight 1.3.4, More RPG Library 2.8.4, Wizards 3.1.3, Rogues & Warriors 3.1.3, Paladins & Priests 3.1.3, Berserker 3.2.1, Forcemaster 3.2.1, Stormcaller 0.5.0, Curios 9.5.1 and Accessories 1.1.0-beta.54 (with and without its Curios compat layer).

## Other HUD mods

| Mod | Result |
|---|---|
| Miki's Fantasy HUD | Replaces the same HUD. Hudscope's is shown and the log has a warning. Remove one of the two |
| Inventory HUD+ | Its effect display is hidden |
| ChatDeck | The automatic chat lift stays off |
| Quark | The elytra icon is above the HUD; a very long item name can touch it. The usage ticker stays at the vanilla hotbar, turn it off or move it |
| Immersive Aircraft | The aircraft health is above the HUD. The engine display at the vanilla hotbar is not visible |

## Temperature mods

Cold Sweat 2.4.5 is supported, see [[Integrations]]. Its screen effects (frost at the edges, heat haze) are not part of the HUD and stay as they are. Data packs that change Cold Sweat's temperature effects are followed: the ice crystals use the range of its frozen hearts, the soot the range of its heat haze. Its cold and heat damage is recognised by Cold Sweat's own damage types; other damage types added by data packs do not make the orb flash. Other temperature mods are not supported.

## Performance mods and shaders

- **ImmediatelyFast** works and makes the HUD cheaper to draw.
- **Iris with Complementary Unbound + Euphoria Patches** was tested: the orbs look the same as without shaders. Other shader packs are not tested.
- If the orb shader cannot be loaded, Hudscope draws the same picture without it and writes a line to the log.

## Servers

Hudscope is client only. You can join servers without it, and on a server it does nothing. If the jar is in the `mods` folder of a server, that server needs NeoForge 21.1.265 or newer as well, so it is best to leave it out there. Most testing was done in single player.

## Not supported

Forge, Fabric and Minecraft versions other than 1.21.1.
