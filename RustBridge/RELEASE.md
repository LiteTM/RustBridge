# RustBridge 1.2.0

RustCL 1.0.5 and newer have this version built in and install it by themselves. You only need these files to install it
by hand.

## Download

| File | What |
|---|---|
| `RustBridge.phar` | PocketMine-MP 5 plugin |
| `RustBridgeLBF.phar` | The same plugin without `/hub` and `/lobby` |
| `RustBridge.jar` | WaterdogPE plugin |

## New in 1.2.0

- **API for plugins.** With the [RustAPI](https://github.com/LiteTM/RustAPI) virion, any PocketMine-MP 5 plugin can list
  servers, templates, groups and players, move, kick and message players anywhere, start, stop and save servers, and run
  console commands on other servers.
- **Cross-server messages.** Send JSON data on a channel to one server or to all of them.
- **Events** for servers starting, stopping and changing status, and for players joining, quitting and switching server.

## New in 1.1.0

- **Control panel.** `/cloud` opens forms for servers, templates, players and modules.
- **`/hub` and `/lobby`** send players to the emptiest lobby server.
- **`[RustCloud]` signs** show a free server of a template and connect players to it.
- **Moving players without a proxy**, managers who are OP on every server, and every world in `worlds/` loaded on start.

Needs RustCL 1.0.5 or newer.
