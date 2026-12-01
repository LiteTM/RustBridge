<div align="center">

# - RustBridge for PocketMine-MP -







[![PHP](https://img.shields.io/badge/PHP-8-ff8700?logo=php&logoColor=white)](https://www.php.net/)
[![PocketMine-MP](https://img.shields.io/badge/PocketMine--MP-5-ff8700)](https://github.com/pmmp/PocketMine-MP)
[![Platforms](https://img.shields.io/badge/platform-Windows%20%7C%20Linux-ff8700)](#install)
[![RustCL](https://img.shields.io/badge/RustCL-1.0.1-3fb950)](https://github.com/)
[![Version](https://img.shields.io/badge/version-1.0.0-555)](plugin.yml)

</div>

RustBridge is the **PocketMine-MP plugin for [RustCL](https://github.com/)**, the cloud system written in Rust. It
connects every server RustCL starts back to the cloud and replaces PocketCloud's CloudBridge. It has no
dependencies and works on Windows and Linux.

- **Live stats**: TPS, memory and CPU are sent to the cloud every second
- **Player tracking**: joins, quits and kicks show up in the web panel and the cloud console
- **Remote control**: kick players, send them text, and run console commands from the web panel
- **`/cloud`** in-game command to list, start, stop and save servers

## Install

You don't need to install it. RustCL has this plugin built in and copies it into
`templates/global/server/plugins/` on every start, replacing the file if it changed.

To build the phar yourself:

```
php -d phar.readonly=0 -r '$p = new Phar("RustBridge.phar"); $p->buildFromDirectory("."); $p->setStub("<?php __HALT_COMPILER();");'
```

Run it from a copy of this folder without the old `RustBridge.phar` in it.

## Settings

RustBridge has no config file. RustCL writes these keys into each server's `server.properties` before it starts:

| Key | What |
|---|---|
| `server-name` | The server's cloud name. If it is missing the plugin stays idle (the server was not started by RustCL) |
| `template` | Template name, used for the maintenance check |
| `cloud-address`, `cloud-port` | Where RustCL listens (default `127.0.0.1:3656`) |
| `auth-key` | Key every packet must carry |
| `network-encryption` | zlib-compress packets |
| `packet-size-limit` | Largest packet accepted, in bytes |
| `server-timeout` | Seconds without a packet before the server gives up (minimum 5) |

## What it does

- Handshakes with RustCL on enable, and shuts the server down if the cloud denies it.
- Sends a keepalive every 20 ticks with TPS, average TPS, memory, peak memory, memory limit and CPU load.
- Shuts the server down when the connection drops or RustCL stops responding, so no server is left running without the cloud.
- Keeps the cloud's server, template and player lists in sync, along with the maintenance list and who gets notifications.
- Kicks players who aren't on the maintenance list from a template in maintenance, unless they have `rustbridge.maintenance.bypass`.
- Reports its status: `ONLINE`, `FULL` when the server is full, or `IN_GAME` when a plugin marks it.
- Shows cloud notifications in-game to players on the notification list.
- Runs commands sent from the web panel and returns their output.
- Text from the cloud can be sent as a message, popup, tip, title, action bar or toast notification.

## Commands and permissions

| Command | What |
|---|---|
| `/cloud list` | Servers in the cloud with their status and players |
| `/cloud start <template> [count]` | Start servers of a template |
| `/cloud stop <server\|template>` | Stop a server or every server of a template |
| `/cloud save [server]` | Save worlds back into the template |
| `/cloud notify` | Turn cloud notifications on or off for you |

| Permission | Default | What |
|---|---|---|
| `rustbridge.command` | op | Use `/cloud` |
| `rustbridge.maintenance.bypass` | op | Join while the template is in maintenance |

## API

Other plugins can use the running bridge:

```php
use rustcl\bridge\RustBridge;

$bridge = RustBridge::getInstance();
$bridge?->setInGame(true);                 // hide this server from lobby selection
$bridge?->playerCount("Lobby-1");          // players on a server or proxy
$bridge?->getServerName();                 // this server's cloud name
$bridge?->request("ServerStartRequestPacket", ["Lobby", 1], function(array $fields) : void{
    // response fields from RustCL
});
```

`$bridge->servers`, `$bridge->templates` and `$bridge->players` hold the cloud's current lists, keyed by name.

## Not supported

- Moving a player to another server without a proxy. Use WaterdogPE with the RustBridge `.jar`.
- Running alongside CloudBridge. Remove CloudBridge from your templates.
