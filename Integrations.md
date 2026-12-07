# Integrations

All integrations are optional and work without any setup. The displays Hudscope replaces are hidden **only while its HUD is on**; turn it off and they are back.

| Mod | What Hudscope shows | What it hides |
|---|---|---|
| [Spell Engine](https://www.curseforge.com/minecraft/mc-mods/spell-engine) | skill slots, keys, cooldowns, cast bar, messages, the target name if you turned it on in Spell Engine | its spell hotbar and cast bar |
| [RunelessRPG](https://www.curseforge.com/minecraft/mc-mods/runelessrpg) | mana orb, mana debt, blinking without enough mana | its mana bar |
| [Combat Roll](https://www.curseforge.com/minecraft/mc-mods/combat-roll) | roll charges and the key for rolling | its roll display |
| Paraglider | stamina in the right ring, red while exhausted | the stamina wheel |
| Icarus | stamina of the wings in the right ring while flying | its stamina bar |
| AppleSkin | the food in your hand blinks in the hunger groove (or hunger orb) and in the health orb | its overlays on the vanilla bars |
| Artifacts | worn artifacts on cooldown, left of the cast bar | its cooldown display |
| Farmer's Delight | Nourishment and Comfort with the other effects | its overlays on the vanilla bars |
| More RPG Library | dark green health orb with Fatal Poison | – |
| JourneyMap | effects in the upper corner move beside or below the minimap | – |
| RarityCore | its rarity backgrounds fill the hotbar and offhand slots, behind the bronze corners | its smaller backgrounds (16 x 16) in these slots |
| Inventory HUD+ | – | its effect display, because Hudscope shows the same |

## Settings of the other mods that still count

- **Spell Engine:** keys, key fallback to the hotbar, bypass key and sneaking option, target name.
- **Combat Roll:** arrow color, background opacity, show when full, show in creative, show the key. The position of the key label does not apply.
- **AppleSkin:** the switches for the food preview (also for the offhand) and the health preview, and the strength of the blinking. Saturation is always shown.
- **Artifacts:** `enableCooldownOverlay`. Its offset does not apply.
- **RarityCore:** everything about its backgrounds: on or off, color or texture, colors per rarity, items without a rarity. Inventories and tooltips are not touched.

## Class resources

Some classes build up stacks of a status effect. Hudscope shows these effects next to the cast bar instead of among the other effects:

| Mod | Effect | Gold from |
|---|---|---|
| Wizards | Arcane Charge | 3 |
| Berserker | Rage (with remaining time) | 10 |
| Forcemaster | Arcane Overflow | 10 |
| Rogues & Warriors | Slice & Dice (with remaining time) | 10 |
| [Stormcaller](https://www.curseforge.com/minecraft/mc-mods/stormcaller-rpg-series-plus) | Stored Charge | 5 |
| Paladins & Priests | Blessed Strikes | 6 |

The number always shows your real stacks, even above these values. You can add any other effect, see [For pack makers](For-Pack-Makers#class-resources).

## If an integration fails

An update of another mod can break an integration. Then only that integration is switched off until you restart the game. A yellow chat line tells you which one, and the log has the details. The rest of the HUD keeps working:

| Integration | What you see then |
|---|---|
| Spell Engine, Combat Roll | their own displays again; they may cover parts of the orbs |
| RunelessRPG | the right orb shows hunger, RunelessRPG's own bar is on again but may be behind the HUD |
| Paraglider | the stamina wheel again |
| Icarus | the ring shows Paraglider's stamina |
| AppleSkin | no food preview |
| Artifacts | its own cooldown display, which may be behind the belt |
| RarityCore | its own smaller backgrounds (16 x 16) in the slots |

Please [report it](https://github.com/Drehverschluss/Hudscope/issues) with your log and the version of the other mod.
