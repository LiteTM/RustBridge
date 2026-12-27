<div align="center">

# - RustBridge for PocketMine-MP -







[![PHP](https://img.shields.io/badge/PHP-8-ff8700?logo=php&logoColor=white)](https://www.php.net/)
[![PocketMine-MP](https://img.shields.io/badge/PocketMine--MP-5-ff8700)](https://github.com/pmmp/PocketMine-MP)
[![Platforms](https://img.shields.io/badge/platform-Windows%20%7C%20Linux-ff8700)](#install)
[![RustCL](https://img.shields.io/badge/RustCL-1.0.5%2B-3fb950)](https://github.com/LiteTM/RustCL)
[![Version](https://img.shields.io/badge/version-1.2.0-555)](RustBridge/plugin.yml)

</div>

RustBridge is the **PocketMine-MP plugin for [RustCL](https://github.com/LiteTM/RustCL)**, the cloud system written in Rust. It
connects every server RustCL starts back to the cloud and replaces PocketCloud's CloudBridge. It has no
dependencies and works on Windows and Linux.

- **In-game control panel**: `/cloud` opens forms for servers, templates, players and modules
- **Server controls**: start, stop (with force) and save servers from the game or the console
- **Player controls**: transfer, inspect, kick and message players across the network
- **Notifications**: `/cloudnotify` for server start/stop/crash and player join/leave/kick/switch events
- **Hub routing**: `/hub` and `/lobby` send players to the emptiest lobby server
- **Server signs**: `[RustCloud]` signs that show a free server of a template and connect players to it
- **Template worlds**: every world in the server's `worlds/` folder is loaded on start
- **API for plugins**: cloud lists, transfers, server control, cross-server messages and events, through [RustAPI](https://github.com/LiteTM/RustAPI)
- **Live stats**: TPS, memory and CPU are sent to the cloud every second

Needs RustCL 1.0.5 or newer. RustCL 1.0.5 and every version after it have RustBridge 1.2.0 built in.

## Install

You don't need to install it. RustCL has the plugin built in and copies it into `templates/global/server/plugins/`
before a server starts. It comes in two builds of the same code:

| File | Installed when | Difference |
|---|---|---|
| `RustBridge.phar` | `hub_command_module` is on | Registers `/hub` and `/lobby` |
| `RustBridgeLBF.phar` | `hub_command_module` is off | No `/hub` or `/lobby` |

`RustBridge.jar` is the bridge for the WaterdogPE proxy. RustCL installs that one by itself too; its source is in
`RustBridge-Waterdog/`.

Switch the module in the web panel, in the RustCL console with `module hub_command_module true|false`, or from
`/cloud` → Modules. RustCL swaps the file on the next server start, so restart running servers to switch them.

To build both phars yourself, run `bridge/build.sh <Waterdog.jar> [php]` in the RustCL source. It builds
`RustBridge.phar`, then the same folder renamed `RustBridgeLBF` in `plugin.yml`.

## Commands

| Command | What |
|---|---|
| `/cloud` | Opens the control panel (players). In the console it prints the help |
| `/cloud list [servers\|templates\|modules\|players\|groups]` | Lists what the cloud runs; servers by default |
| `/cloud start <template> [count]` | Starts one or more servers of a template |
| `/cloud stop <server\|template\|group> [force]` | Stops a server, every server of a template, or a group; `force` kills right away |
| `/cloud save [server]` | Saves a server's worlds into its template; this server by default |
| `/cloudnotify` | Turns cloud notifications on or off for you |
| `/hub`, `/lobby` | Moves you to a lobby server (RustBridge only, not RustBridgeLBF) |

## Control panel

`/cloud` opens these forms:

- **Servers**: every server with its status and players. Open one to see its template, port, TPS, memory and CPU,
  then join it, save it, stop it or force-stop it.
- **Templates**: type, lobby, maintenance, static and server counts. Start servers of it, list its servers, or stop
  them all.
- **Players**: where each player is, their proxy, address and XUID. Join their server, bring them to yours, transfer
  them to any server, send them a message, popup, tip, title, action bar or toast, or kick them.
- **Modules**: switch `hub_command_module` on or off for the whole cloud.
- **This server**: the same page as Servers, for the server you are on.
- **Message the cloud console**: the text shows up in the RustCL console as `[server] player: message`.

Lists show 8 entries per page with next/previous buttons. **Filter...** narrows a list by name, and by status
(servers), type (templates) or server (players).

## Server signs

Signs are always on. Place a sign with:

```
[RustCloud]
<template>
```

The sign now shows a free server of that template, with the orange `[RustCloud]` on top and glowing text on both
sides:

```
[RustCloud]          [RustCloud]          [RustCloud]
  Game-1               Game-2                Game
0/20 online          20/20 online          Searching
Click to join          Full                 . . .
```

Players join with a right or left click; staff with `rustbridge.sign` keep left click for breaking it. Each sign
gets its own server while there are enough. When every server is taken or full, or the template is in maintenance,
the sign says so. The sign is waxed, so nobody can edit its text.

RustCL stores each sign with its block (wood type, wall or standing, facing), keyed by the template of the server it
stands on. Every server of that template shows it, and a server whose world copy doesn't have the sign (a second
server, or a restart without `/cloud save`) places it again, as long as that spot is empty. Breaking a cloud sign
removes it everywhere.

The layout lives in `plugin_data/RustBridge/config.yml`. Every state (`online`, `full`, `maintenance`,
`searching`) is a list of 4-line frames, with the placeholders `{server}`, `{template}`, `{players}`, `{max}` and
`{status}`; `glowing: false` turns the glow off. Servers start from their template, so put your copy in
`templates/global/server/plugin_data/RustBridge/config.yml` to use it everywhere.

## Managers

RustCL keeps a list of managers (web panel or `manager add|remove <player>` in the RustCL console). RustBridge makes
each of them OP when they log in, before the maintenance check, so they can also join a template in maintenance.
Taking someone off the list removes their OP on every running server.

## Moving players

With a WaterdogPE proxy, transfers go through the proxy. Without one, RustBridge sends the player to
`transfer-address` and the target server's port. `transfer-address` is `127.0.0.1` by default, which only works
for players on the same machine; set it in `templates/global/server/server.properties` to the address your players
connect to, and open the server ports.

## Permissions

| Permission | Default | What |
|---|---|---|
| `rustbridge.command` | op | Use `/cloud` and its control panel |
| `rustbridge.notify` | op | Use `/cloudnotify` and receive notifications |
| `rustbridge.sign` | op | Create and break `[RustCloud]` signs |
| `rustbridge.hub` | everyone | Use `/hub` and `/lobby` |
| `rustbridge.maintenance.bypass` | op | Join while the template is in maintenance |

## Settings

RustCL writes these keys into each server's `server.properties` before it starts:

| Key | What |
|---|---|
| `server-name` | The server's cloud name. If it is missing the plugin stays idle (the server was not started by RustCL) |
| `template` | Template name, used for the maintenance check and signs |
| `cloud-address`, `cloud-port` | Where RustCL listens (default `127.0.0.1:3656`) |
| `auth-key` | Key every packet must carry |
| `network-encryption` | zlib-compress packets |
| `packet-size-limit` | Largest packet accepted, in bytes |
| `server-timeout` | Seconds without a packet before the server gives up (minimum 5) |
| `transfer-address` | Address used to move players between servers without a proxy (default `127.0.0.1`) |

## API

For a plugin of your own, use the [RustAPI](https://github.com/LiteTM/RustAPI) virion: it does nothing when RustBridge
is missing, so the same plugin runs anywhere. Plugins can also use the running bridge directly:

```php
use rustcl\bridge\RustBridge;

$bridge = RustBridge::getInstance();
$bridge?->setInGame(true);                 // hide this server from lobby selection and signs
$bridge?->playerCount("Lobby-1");          // players on a server or proxy
$bridge?->lobbyServer();                   // emptiest online lobby server, or null
$bridge?->transfer("Steve", "Lobby-1");    // move a player anywhere in the network
$bridge?->moduleOn("hub_command_module");  // whether a cloud module is on
$bridge?->request("ServerStartRequestPacket", ["Lobby", 1], function(array $fields) : void{
    // response fields from RustCL
});
```

`$bridge->servers`, `$bridge->templates`, `$bridge->players`, `$bridge->groups` and `$bridge->modules` hold the
cloud's current lists, keyed by name.

## Changes in 1.2.0

- API for plugins (`rustcl\bridge\api`): lists of servers, templates, groups and players; transfer, kick and message
  players anywhere; start, stop and save servers; run console commands on other servers and read their output.
- Cross-server messages: send JSON data on a channel to one server or to all of them.
- Events: server start, stop and status change; player join, quit and server switch; connect, disconnect and message.

## Changes in 1.1.0

- Control panel forms behind `/cloud`, with filters and pages.
- `/cloud list` takes `servers`, `templates`, `modules`, `players` or `groups`; `/cloud stop` takes `force`.
- `/cloudnotify` replaces `/cloud notify` and has its own permission.
- `/hub` and `/lobby`, plus the RustBridgeLBF build without them.
- `[RustCloud]` server signs: always on, glowing text on both sides, restored on every server of the template.
- Moving players between servers without a proxy.
- Managers from RustCL are made OP on every join.
- Every world in `worlds/` (from the template) is loaded on start.
- Fixed: replies after `/cloud save` threw an error instead of showing the server name.

## Not supported

- Running alongside CloudBridge. Remove CloudBridge from your templates.
