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
| [Cold Sweat](https://www.curseforge.com/minecraft/mc-mods/cold-sweat) | body temperature in both orbs, their frames and the belt, frozen health as an ice lid, a temperature readout; see [below](#cold-sweat) | its temperature icons at the hotbar |
| Inventory HUD+ | – | its effect display, because Hudscope shows the same |

## Settings of the other mods that still count

- **Spell Engine:** keys, key fallback to the hotbar, bypass key and sneaking option, target name.
- **Combat Roll:** arrow color, background opacity, show when full, show in creative, show the key. The position of the key label does not apply. If you hide the roll charges in the layout editor (*since 0.5.0*), Combat Roll's own display stays hidden too.
- **AppleSkin:** the switches for the food preview (also for the offhand) and the health preview, and the strength of the blinking. Saturation is always shown.
- **Artifacts:** `enableCooldownOverlay`. Its offset does not apply.
- **Cold Sweat:** Show Frozen Health, Icon Bobbing (the icons of the readout), Show Body Temperature Icon, Show Body Temperature Readout, Show World Temperature Gauge, Celsius, Temperature Offset, High Contrast, Custom hotbar layout. Its offsets for the icons do not apply, because Hudscope draws the readout at its own place.
- **RarityCore:** everything about its backgrounds: on or off, color or texture, colors per rarity, items without a rarity. Inventories and tooltips are not touched.

## Cold Sweat

![The HUD from cold to hot and back](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/temperature-loop.gif)

![Both orbs in the cold and in the heat](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/temperature-cold-hot.png)

**What Hudscope shows**

| Body temperature | Glass of the orbs | Frames and belt |
|---|---|---|
| -33 to -50 | rime grows at the rim | - |
| from -50 | ice crystals grow inwards, as strong as Cold Sweat's frozen hearts; the liquid gets sluggish | frost, creeping onto the belt; from about -62 icicles on the belt |
| -95 to -100 and colder | the whole glass frosts over; from -100 the liquid stands still | icicles |
| +33 to +50 | a glowing rim, the liquid simmers | - |
| +50 to +100 | soot and flickering embers grow inwards, as strong as Cold Sweat's heat haze; the liquid boils with bigger bubbles and splashes, steam rises | soot and glowing edges, creeping onto the belt; from +75 the edges break open into cracks of lava, and lines of lava run over the belt |
| +95 to +100 and hotter | the glass is sooted with glowing cracks | red glowing edges |

- **Frozen health:** in the cold Cold Sweat freezes part of your health; it does not heal until you warm up. The health orb shows it as an **ice lid** at the top. Its lower edge is exactly where healing stops, absorption included. It follows Cold Sweat's *Show Frozen Health*.
- **Damage:** from -100 and +100 on the temperature hurts. The health orb flashes ice white or orange with every hit. In the cold the liquid in both orbs gets sluggish (fewer waves and bubbles), and from -100 on it stands completely still.
- **The further, the colder or hotter:** on the belt, frost and icicles or soot, glow and lava creep from both ends towards the middle; at -100 and +100 they nearly meet.
- **Both orbs:** the right orb (mana, or hunger without a mana mod) gets the same glass, with its own pattern, but no ice lid and no flash, because only your health freezes and takes the damage.
- **Readout** to the left above the belt:

![Temperature readout without and with a thermometer](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/temperature-readout.png)

| | Without a thermometer | With a thermometer |
|---|---|---|
| Shows | Cold Sweat's body icon in the frame of the coarse world temperature (the frame is empty while the surroundings are pleasant) | the body icon, your body temperature (0 to 100, blue when cold, orange when hot) and the temperature around you in °C or °F |

The thermometer counts in the hotbar, the offhand or the Curios slot *charm*, like in Cold Sweat. If the server does not require a thermometer, the numbers are always there. In **creative mode** Hudscope shows only the temperature around you, like Cold Sweat, which shows only its world gauge there. In spectator mode there is no readout.

**What Hudscope hides or moves**

- Cold Sweat's temperature icons at the hotbar (body icon, coarse gauge, world gauge) are hidden while the Hudscope HUD is on. Cold Sweat keeps computing its body temperature off screen, so its frozen hearts and screen effects (frost at the edges, heat haze, sway) work as before.
- Its food effects panel in the lower right corner moves up when it would be under the right orb or the effects beside it.
- *Since 0.5.0* a theme can show the body temperature as a gauge, like the theme [Steampunk](Themes#steampunk) does. The gauge follows your body temperature also when the readout is hidden or `temperature.orbEffects` is off, but not with `temperature.enabled` off.
- With Cold Sweat's *Custom hotbar layout* the item name stays at its place above the HUD.

All of this can be switched in the section `temperature` of the [[Configuration]].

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
| Cold Sweat | no temperature in the orbs and no readout; Cold Sweat's own icons at the hotbar are back |

Please [report it](https://github.com/Drehverschluss/Hudscope/issues) with your log and the version of the other mod.
