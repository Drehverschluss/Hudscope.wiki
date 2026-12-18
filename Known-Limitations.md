# Known limitations

- **Parts can be moved, but not resized** (see [[Layout]]). The roll charges stay in the belt.
- **No scale of its own.** The HUD follows Minecraft's GUI scale. In a narrow GUI it is drawn one step smaller; in the small default window (854 × 480) that makes it very small.
- **Little testing with shader packs and on multiplayer servers.**
- **HUD parts of mods Hudscope does not know** may overlap. Hide them with `hiddenLayers` (see [For pack makers](For-Pack-Makers#hiding-hud-parts-of-other-mods)) or move them in their own config.
- **Mana only from RunelessRPG.** Other mana systems have no orb of their own.
- **Skills only from Spell Engine.** Abilities of mods with their own system, such as Relics by SSKirillSS, are not in the skill row.
- **Nine skills at most,** like Spell Engine itself.
- **Open chat at 1080p with GUI scale 4 and in small windows:** there is not enough height to lift the open chat completely, so it covers a part of the effects when they are above the orbs.
- **Very little health** (below about 5 %) is hard to see behind the claws of the orb frame. The number and the pulse still show it.
- **Long subtitles** can cover the top row of effects above the orbs at 1080p with GUI scale 3 or 4.
- **No skins for single parts.** The config chooses a whole theme; single textures are changed with a resource pack.
