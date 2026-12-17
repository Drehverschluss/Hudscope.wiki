# Layout

*Since 0.4.0* you can move every part of the HUD, detach it from the belt or hide it. The layout editor shows your real HUD; what you see is what you get. Without changes the HUD keeps its default layout, exactly as before 0.4.0.

![The layout editor with example data](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/layout-editor.png)

## Opening the editor

- the *Edit Layout* button in the config screen, section *Layout* (only in a world, with the Hudscope HUD on)
- the command `/hudscope layout`
- the key *Edit layout* (*Options → Controls → Hudscope*, not bound by default)

In single player the game pauses while the editor is open. The world is darkened, and every part has a frame with its name.

## The parts

| Part | Hangs on (attached) | Can be hidden |
|---|---|---|
| Belt (with hotbar, offhand, skill row, XP, roll charges) | the middle of the lower edge of the screen | no |
| Health Orb, Mana Orb | the lower edge of the belt | no |
| Shield | the lower edge of the belt | yes |
| Medallion | the upper edge of the belt | yes |
| Cast Bar (with Spell Engine's messages) | the middle of the upper edge of the belt | no |
| Artifacts | the cast bar | yes |
| Class Resources | the cast bar | yes |
| Temperature (Cold Sweat) | the artifacts | yes |
| Good Effects, Harmful Effects | their orb | yes |

The item name and the action bar are drawn by Minecraft; they move above the parts in the middle of the screen by themselves.

## Moving parts

![Dragging the health orb: it snaps to the edge of the screen and back home](https://raw.githubusercontent.com/Drehverschluss/Hudscope/main/docs/images/layout-drag.gif)

- **Drag** a part with the left mouse button. An attached part stays attached and is moved away from its default place; the parts attached to it come along. A thin line shows the point it hangs on.
- **Snapping:** within 4 pixels a part snaps to the edges and the middle of the screen, to the edges and middles of the other parts, and to its **home**, its default place: there it is attached again. A yellow line across the screen shows where it snaps; while you drag, the home is a pale yellow frame.
- **Shift** while dragging: no snapping, no grid.
- **Grid** (button): 2, 4 or 8 pixels. Where a part does not snap, it lands on a multiple of the grid. Off by default.
- **Arrow keys** move the selected part by 1 pixel, with Shift by 10.
- When several parts are under the mouse, the smaller one is picked.

## The menu (right click)

| Entry | What it does |
|---|---|
| Detach | the part hangs on the screen instead of its parent: on one of nine anchors (corners, edge middles, middle of the screen), chosen by the third of the screen it is in. It keeps its distance to that edge at every window size and GUI scale, and the parts attached to it stay on it |
| Attach | back on its parent, at its default place |
| Reset | the default: attached, at its default place, shown |
| Hide / Show | only for the parts in the table above that can be hidden |

## Buttons and keys

| Button / key | What it does |
|---|---|
| Done, Esc | saves and closes (Esc first closes an open menu) |
| Cancel | closes and puts every part back where it was when you opened the editor |
| Example Data | on by default: shows every part with examples (half a cast bar, two artifacts on cooldown, a class resource, the temperature, effects), so you can place them even when you have none right now. They are only for looking |
| Undo, Ctrl+Z | takes back the last change, up to 100 steps. One drag or a row of arrow keys on the same part is one step |
| Reset Part | the selected part back to its default |
| Reset All | every part back to the default layout. Click twice ("Really reset?") |
| Grid | 2, 4, 8 pixels or off |

## What the editor shows

- **Hidden parts** are drawn faded, with "hidden" after their name, so you can click them and show them again. Outside the editor they are not drawn and take no room.
- **Parts of mods you don't have** are grey with a hint: the cast bar "needs Spell Engine", the artifacts "needs Artifacts", the temperature "needs Cold Sweat", the class resources "needs a class mod".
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
    "temperature": { "hidden": true }
  }
}
```

| Key | Meaning |
|---|---|
| part | `belt`, `leftOrb`, `rightOrb`, `shield`, `medallion`, `castBar`, `artifacts`, `classResources`, `temperature`, `goodEffects`, `badEffects` |
| `anchor` | missing: the part is attached, `x`/`y` move it from its default place. One of `TOP_LEFT`, `TOP_CENTER`, `TOP_RIGHT`, `CENTER_LEFT`, `CENTER`, `CENTER_RIGHT`, `BOTTOM_LEFT`, `BOTTOM_CENTER`, `BOTTOM_RIGHT`: the part is detached, `x`/`y` count from that edge of the screen |
| `x`, `y` | GUI pixels, positive to the right and down |
| `hidden` | `true` hides the part (not the belt, the orbs or the cast bar) |

- A detached block of effects is free by itself (its position shows *Free (Editor)*). `FREE` in the section `effects` without a detached block means beside the orb.
- Unknown parts or values give a warning in the log. An empty section (`"layout": {}`) is the default layout; *Defaults* in the config screen resets it too.
- A part is always kept on the screen, whatever the numbers say.
- After editing the file by hand: `/hudscope reload` or F3+T.
