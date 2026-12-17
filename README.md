# FpsPing

A small, movable box showing your FPS and latency (ms), built for **World of Warcraft: Forever** (interface `16001`). Values are color-coded green, yellow or red.

## Titan Panel / LibDataBroker

FpsPing also registers a LibDataBroker data source, so it shows up as a plugin in Titan Panel (and other LDB displays such as ChocolateBar or Bazooka). In Titan, right-click the bar → **Plugins** → **FpsPing** to add it. Hovering shows FPS plus home and world latency; clicking toggles the floating box. The needed libraries are bundled, so FpsPing still works on its own without Titan.

## Installation

Drop the `FpsPing` folder into:

```
World of Warcraft/_forever_/Interface/AddOns/
```

Then `/reload` or relaunch the client.

## Commands

| Command | Effect |
|---|---|
| `/fpsping` | Show the command list |
| `/fpsping lock` | Stop the box from being dragged |
| `/fpsping unlock` | Allow dragging again |
| `/fpsping reset` | Move the box back to its default position |
| `/fpsping show` | Show the box (remembered across reloads) |
| `/fpsping hide` | Hide the box (remembered across reloads) |

## License

MIT — see [LICENSE](LICENSE).
