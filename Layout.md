# Layout

*Since 0.4.0* you can move every part of the HUD, detach it from the belt or hide it, and *since 0.5.0* also decide which part lies in front of which. The layout editor shows your real HUD; what you see is what you get. Without changes the HUD keeps its default layout, exactly as before 0.4.0.

![The layout editor with example data](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/layout-editor.png)

## Opening the editor

- the *Edit Layout* button in the config screen, section *Layout* (only in a world, with the Hudscope HUD on)
- the command `/hudscope layout`
- the key *Edit layout* (*Options → Controls → Hudscope*, not bound by default)

In single player the game pauses while the editor is open. The world is darkened, and every part has a frame with its name.

## The parts

| Part | Hangs on (attached) | Can be hidden |
|---|---|---|
| Belt (with hotbar, offhand, skill row, XP) | the middle of the lower edge of the screen | no |
| Health Orb, Mana Orb | the lower edge of the belt | no |
| Shield | the lower edge of the belt | yes |
| Medallion | the upper edge of the belt | yes |
| Roll Charges (Combat Roll, *since 0.5.0*) | the lower edge of the belt | yes |
| Cast Bar (with Spell Engine's messages) | the middle of the upper edge of the belt | no |
| Artifacts | the cast bar | yes |
| Class Resources | the cast bar | yes |
| Temperature (Cold Sweat) | the artifacts | yes |
| Good Effects, Harmful Effects | their orb | yes |

The item name and the action bar are drawn by Minecraft; they move above the parts in the middle of the screen by themselves. Over the roll charges they only move if they would lie on them, so charges below the crosshair leave them where they are.

## Moving parts

![Dragging the health orb: it snaps to the edge of the screen and back home](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/layout-drag.gif)

- **Drag** a part with the left mouse button. An attached part stays attached and is moved away from its default place; the parts attached to it come along. A thin line shows the point it hangs on.
- **Snapping:** within 4 pixels a part snaps to the edges and the middle of the screen, to the edges and middles of the other parts, and to its **home**, its default place: there it is attached again. A yellow line across the screen shows where it snaps; while you drag, the home is a pale yellow frame.
- **Shift** while dragging: no snapping, no grid.
- **Grid** (button): 2, 4 or 8 pixels. Where a part does not snap, it lands on a multiple of the grid. Off by default.
- **Arrow keys** move the selected part by 1 pixel, with Shift by 10.
- When several parts are under the mouse, the smaller one is picked. *Since 0.5.0* a right click inside the selected part always opens the menu of that part, also where a smaller one lies on it.

## The menu (right click)

| Entry | What it does |
|---|---|
| Detach | the part hangs on the screen instead of its parent: on one of nine anchors (corners, edge middles, middle of the screen), chosen by the third of the screen it is in. It keeps its distance to that edge at every window size and GUI scale, and the parts attached to it stay on it |
| Attach | back on its parent, at its default place |
| Bring forward / Send backward | *since 0.5.0:* one step to the front or to the back, past the next part that lies on this one. Grey when there is no such part in that direction. See [In front and behind](#in-front-and-behind-since-050) |
| Reset | the default: attached, at its default place and layer, shown |
| Hide / Show | only for the parts in the table above that can be hidden |

## In front and behind (since 0.5.0)

Every part lies on a **layer**. Where two parts lie on each other, the one with the higher number is in front. *Bring forward* and *Send backward* in the menu, or Page Up and Page Down, move the selected part past the next part that lies on it, so one step always changes something you can see. Parts that are hidden or belong to a mod you don't have are skipped.

A part with a layer of its own shows it behind its name, for example "Shield · Layer −1". *Reset Part*, *Reset All* and *Undo* take the layer back too. If a step brings a part back to where it lies anyway, its own layer is gone again.

| Part | Default layer |
|---|---|
| Belt | 0 |
| Health Orb | 10 |
| Mana Orb | 11 |
| Shield | 20 |
| Medallion | 30 |
| Roll Charges | 40 |
| Artifacts | 50 |
| Temperature | 60 |
| Cast Bar | 70 |
| Class Resources | 80 |
| Good Effects | 90 |
| Harmful Effects | 100 |

- **Numbers stay readable:** the belt never covers the armor, the level and the numbers of the orbs, also when their part lies behind it.
- **A part over the hotbar** lies in front of the items.
- **The belt is one part:** hotbar, skill slots, XP and the selection are drawn into it and keep their order.
- Themes can bring layers of their own. What you set in the editor goes first, then the theme, then the default.

### Shield half behind the belt

![The shield at its usual place and half behind the belt](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/layer-shield.png)

1. If you use Cold Sweat, drag *Temperature* away first (or hide it): it stands exactly where the shield goes.
2. Drag the *Shield* up by about 24 pixels, or select it and press Shift and the up arrow twice and the up arrow four times.
3. Right click it and choose *Send backward*. The belt now covers the lower half, and the number stays visible.

- **Without Spell Engine** the belt is flat and the shield stands out above it anyway. There *Send backward* is enough, without dragging it up.
- **Armor toughness** darkens the shield from below, so with a little toughness you don't see it behind the belt.

### Roll charges below the crosshair

![The roll charges of Combat Roll below the crosshair](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/roll-charges.png)

Right click *Roll Charges*, choose *Detach* and drag them below the crosshair. The key for rolling stands above the arrows. In the belt, the place they had shows the stone of the theme, or the attack indicator if you set it to *Hotbar* in the video settings.

With the flat belt, attached roll charges stand above the belt with the key to their left; detached ones always have the key above the arrows.

## Buttons and keys

| Button / key | What it does |
|---|---|
| Done, Esc | saves and closes (Esc first closes an open menu) |
| Cancel | closes and puts every part back where it was when you opened the editor |
| Example Data | on by default: shows every part with examples (half a cast bar, two artifacts on cooldown, a class resource, the temperature, effects), so you can place them even when you have none right now. They are only for looking |
| Page Up, Page Down | *since 0.5.0:* brings the selected part forward or sends it backward |
| Undo, Ctrl+Z | takes back the last change, up to 100 steps. One drag or a row of arrow keys on the same part is one step |
| Reset Part | the selected part back to its default |
| Reset All | every part back to the default layout. Click twice ("Really reset?") |
| Grid | 2, 4, 8 pixels or off |

## What the editor shows

- **Hidden parts** are drawn faded, with "hidden" after their name, so you can click them and show them again. Outside the editor they are not drawn and take no room.
- **Parts of mods you don't have** are grey with a hint: the cast bar "needs Spell Engine", the artifacts "needs Artifacts", the temperature "needs Cold Sweat", the roll charges "needs Combat Roll", the class resources "needs a class mod".
- **In creative mode** there are no orbs, shield and medallion. The editor shows their frames ("not in creative"), so you can still place them.
- **The ends of the belt:** where an orb is moved away or detached, the end of the belt below it shows in full, with all the decorations of the theme. Put the orb back home and the end lies under its frame again, as in the default layout. Only the places of the parts are kept on the screen; decorations may be cut off at the edge of the screen.

## When the HUD gets smaller

The belt with everything attached to it must fit on the screen. If you move the attached belt so far to the side that it no longer fits, the HUD is drawn one GUI scale smaller, as on a narrow screen. While that happens the editor shows a yellow line: "The belt and the parts on it no longer fit on the screen, so the HUD is drawn a size smaller. Detach the belt to move it further."

How far the attached belt goes to the side without that, at 1920 pixels width:

| GUI scale | GUI width | Belt to the side |
|---|---|---|
| 2 | 960 | up to 243 pixels |
| 3 | 640 | up to 83 pixels |
| 4 | 480 | up to 3 pixels |

At 1366 × 768 with GUI scale 2 it is up to 104 pixels. **Detach the belt** to move it further: a detached belt only needs room for itself and its attached parts. Detached orbs, effects and the other parts never make the HUD smaller; they are only kept on the screen.

## Status effects

The effect position in the config (*Beside the Orb*, *Above the Orb*, *Screen Corner*) is the default of each block. Dragging a block in the editor frees it: its position becomes **Free (Editor)**. Snapping it to its home attaches it beside its orb again, and choosing another position in the config screen does the same. A free block grows away from its anchor.

![Three own layouts: orbs in the corners, the whole HUD in the lower left, effects in the upper corners](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/layouts.png)

## The section layout in client.json

The editor writes the section `layout` of `config/hudscope/client.json`. It lists only the parts that differ from the default, and it is the same for every theme. A modpack can ship it with its default config (see [For pack makers](For-Pack-Makers)).

```json
{
  "layout": {
    "leftOrb": { "anchor": "BOTTOM_LEFT", "x": 16, "y": 0 },
    "rightOrb": { "anchor": "BOTTOM_RIGHT", "x": -16, "y": 0 },
    "castBar": { "x": 0, "y": -40 },
    "rollCharges": { "anchor": "CENTER", "x": 0, "y": 26 },
    "shield": { "x": 0, "y": -24, "layer": -1 },
    "temperature": { "hidden": true }
  }
}
```

| Key | Meaning |
|---|---|
| part | `belt`, `leftOrb`, `rightOrb`, `shield`, `medallion`, `rollCharges` (*since 0.5.0*), `castBar`, `artifacts`, `classResources`, `temperature`, `goodEffects`, `badEffects` |
| `anchor` | missing: the part is attached, `x`/`y` move it from its default place. One of `TOP_LEFT`, `TOP_CENTER`, `TOP_RIGHT`, `CENTER_LEFT`, `CENTER`, `CENTER_RIGHT`, `BOTTOM_LEFT`, `BOTTOM_CENTER`, `BOTTOM_RIGHT`: the part is detached, `x`/`y` count from that edge of the screen |
| `x`, `y` | GUI pixels, positive to the right and down |
| `hidden` | `true` hides the part (not the belt, the orbs or the cast bar) |
| `layer` | *since 0.5.0:* what lies in front of what, a whole number from -1000 to 1000, higher is further in front. Missing: the layer of the theme or the default one, see [In front and behind](#in-front-and-behind-since-050) |

- A detached block of effects is free by itself (its position shows *Free (Editor)*). `FREE` in the section `effects` without a detached block means beside the orb.
- Unknown parts or values give a warning in the log. An empty section (`"layout": {}`) is the default layout; *Defaults* in the config screen resets it too.
- A part is always kept on the screen, whatever the numbers say. A layer beyond the limits is set to the nearest allowed one, with a warning.
- A Hudscope older than 0.5.0 does not know `rollCharges` and `layer`: it warns in the log and removes them from the file.
- After editing the file by hand: `/hudscope reload` or F3+T.
