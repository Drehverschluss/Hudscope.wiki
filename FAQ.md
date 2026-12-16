# FAQ

**Does the server need Hudscope?**
No. It is client only and you can join servers without it.

**Do I need RunelessRPG or Spell Engine?**
No. Without a mana mod the right orb shows your hunger, and without Spell Engine the belt is lower and has no skill row.

**Where is my hunger?**
In the groove on the outside of the health orb, or in the right orb if you have no mana mod. The yellow line is your saturation.

**Where is my XP bar?**
The medallion with your level fills up from below. If you prefer a bar, set *XP Display* to *Bar* in the settings.

**Can I move the HUD or make it smaller?**
No, the layout is fixed and follows Minecraft's GUI scale. You can choose where the status effects are.

**Why are my effects above the orbs although I chose "Beside the Orb"?**
The screen is too narrow at this GUI scale, for example at 1080p with GUI scale 4.

**What do the colors of the skill slots mean?**
Blue is your weapon, purple your spell book, gold a relic or trinket, silver armor or a set bonus, and grey anything else.

**Why does my skill row turn dark?**
Your keys go to the hotbar at that moment: you are holding Spell Engine's bypass key (left Alt by default) or sneaking with that option turned on in Spell Engine.

**Why is a spell there twice?**
Two of your items give the same spell, for example your staff and your spell book. Spell Engine lists it twice as well.

**Where did the stamina wheel, the roll display or the mana bar go?**
Hudscope shows these values itself and hides the originals. Turn off its HUD and they are back.

**Something of another mod overlaps the HUD.**
Hide it with *Hide These Displays* in the settings or move it in its own config. See [For pack makers](For-Pack-Makers#hiding-hud-parts-of-other-mods).

**A yellow chat line says that an integration failed.**
The other mod probably changed with an update. Only this integration is off, the rest works. Please [report it](https://github.com/Drehverschluss/Hudscope/issues) with your log.

**NeoForge says a mod is too old.**
Hudscope needs at least the versions on the page [[Compatibility]]. Update that mod.

**Can I use it together with Miki's Fantasy HUD?**
No, both replace the same HUD. Remove one of them.

**The moving liquid distracts me.**
Turn off the sloshing in the settings; then there are only calm waves.

**Does Hudscope cost FPS?**
Very little. With nine spells and many effects, drawing the whole HUD took about 0.7 ms of CPU time per frame on my PC, and less than 0.5 ms with ImmediatelyFast.

**Why is there ice or soot on my orbs?**
You have Cold Sweat installed, and the orbs show your body temperature. See [Integrations](Integrations#cold-sweat). You can switch it off for one orb, both orbs or the belt in the section `temperature` of the settings.

**Why does my health orb have a lid of ice?**
In the cold Cold Sweat freezes part of your health, and it does not heal until you warm up. The lid shows exactly that part.

**Where is Cold Sweat's temperature icon?**
To the left above the belt. With a thermometer in your hotbar you also see the numbers.

**How do I change the look of the HUD?**
Choose one of the eight themes in the settings, section *Theme*. See [[Themes]].

**Why does my HUD look different in the Nether or the End?**
By default the HUD shows Nether Fortress in the Nether and End in the End. Turn off *Theme by Dimension* or change the pairs in *Themes of Dimensions*.

**A yellow chat line says that a theme is not loaded.**
The config names a theme that does not exist, for example because its resource pack is off or the id has a typo. The HUD shows Forge until you fix it; `/hudscope themes` lists the themes that are there.

**Something sticks out over my HUD in some themes.**
Those are the decorations of the theme. They never cover items or numbers; turn off *Decorations* if you prefer the HUD without them.

**The HUD is huge after I turned on the HD pack.**
Your Hudscope is older than 0.4.0 and does not know the HD pictures yet. Update Hudscope to 0.4.0 or later, or turn the HD pack off. See [Themes](Themes#hd-pack-since-040).

**Can I make my own theme?**
Yes, in a resource pack. See [Creating a theme](Creating-a-theme).

**My old resource pack for Hudscope does not work any more.**
Since 0.3.0 the graphics are in `assets/hudscope/hudscope_themes/forge/`. Move the files there with the same names, see [Creating a theme](Creating-a-theme#replacing-a-graphic-of-a-built-in-theme).

**Can I use it in my modpack?**
Yes. See [For pack makers](For-Pack-Makers).

**Is there a Forge or Fabric version?**
No, only NeoForge 1.21.1.
