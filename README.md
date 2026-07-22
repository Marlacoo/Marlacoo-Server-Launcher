<h1 align="center">Marlacoo Launcher</h1>
<p align="center">A Minecraft server manager for Windows.</p>

<p align="center">
  <a href="https://discord.gg/4QhWPxuJX7">
    <img src="https://img.shields.io/discord/633632434336038912?color=brightgreen&logo=discord">
  </a>
  <a href="https://github.com/Marlacoo/Marlacoo-Server-Launcher/releases">
    <img src="https://img.shields.io/github/v/release/Marlacoo/Marlacoo-Server-Launcher?color=brightgreen&include_prereleases">
  </a>
  <a href="https://github.com/Marlacoo/Marlacoo-Server-Launcher/blob/main/LICENSE">
    <img src="https://img.shields.io/github/license/Marlacoo/Marlacoo-Server-Launcher?color=brightgreen">
  </a>
</p>

<p align="center">
  <img src="screenshots/home.png" width="49%" />
  <img src="screenshots/create-server.png" width="49%" />
</p>

## Installation

- Download the latest release from the [Releases page](https://github.com/Marlacoo/Marlacoo-Server-Launcher/releases/latest)
- Run the launcher

## Features

**Server creation and management**
- Create Paper, Folia, Purpur, Fabric, Vanilla, and Snapshot servers
- Create Bedrock, PowerNukkitX, and Nukkit servers for Bedrock Edition
- Import an existing Paper, Purpur, Spigot, Vanilla, Snapshot, or Fabric server, with the server type automatically detected from its config files
- Import an existing Bedrock, PowerNukkitX, or Nukkit server too
- Create a server from an existing world folder instead of generating a new one
- Detect and switch between multiple worlds already present in a server's directory
- Rename, clone, or delete servers - deleting gives a choice between removing it from the list only or deleting its files entirely
- Custom server icons shown in the in-game multiplayer list
- Open a server's folder directly from the app

**Configuration**
- Full server.properties-style settings: gamemode, difficulty, level type, MOTD, view distance, spawn protection, PvP, whitelist, hardcore, online mode, and more
- Separate, dedicated settings for Bedrock (permission level, allow cheats, allow list, texture pack requirement) and Nukkit/PowerNukkitX (sub-MOTD, Xbox auth, Nether/End toggles) servers
- Per-server custom JVM startup parameters and a per-server Java executable override, plus a global default Java path
- Automatic resource-pack hashing - if a resource pack URL is set, its SHA-1 is downloaded and computed automatically
- Option to start a server automatically as soon as the launcher opens

**Java handling**
- Detects your Java installation on startup and warns if it's missing, 32-bit, or older than Java 17, with direct download links
- PowerNukkitX servers get the JVM flags they need auto-applied at creation

**Console and players**
- Real-time console with search and automatic throttling of repeated spam lines
- Player management - whitelist, ban/unban, op/deop, and kick, with a prompt to add a reason before confirming
- Scheduled restarts, with an optional warning message broadcast to players and a countdown before they're kicked

**Plugins**
- Browse, search, filter, and install plugins from Spigot's plugin repository
- Browse and install plugins from GitHub for Bedrock-family servers (PowerNukkitX/Nukkit), which aren't on Spigot
- Install a plugin from a local .jar file
- Enable or disable installed plugins without removing them
- Open a server's plugins folder directly

**Velocity networks**
- Create a Velocity proxy and manage its backend servers directly: add, remove, and reorder them, set up forced hosts, and link a backend directly to one of your own servers (auto-configuring its forwarding secret)
- Regenerate the forwarding secret and re-sync it to every linked backend in one action
- Full velocity.toml configuration exposed in the app - forwarding mode, compression, rate limiting, timeouts, query settings, and more
- Backend servers are shown grouped underneath their proxy in the sidebar, and return to the normal list if removed from the proxy

**Reliability**
- If the launcher is closed or crashes while a server is still running, reopening it automatically reattaches to that server instead of requiring a manual restart
- Confirmation prompt before closing if a server is still running, so it isn't closed by accident
- Minimize or close to the system tray instead of quitting, with a choice of when that happens

**Dashboard**
- System-wide and per-server CPU, RAM, and disk usage, with trend graphs
- Start, restart, or stop a server directly from its dashboard card
- Guided first-run screen for creating or importing your first server

**App settings**
- Move where servers are stored on disk, moving all existing servers automatically
- Tune console history size and how aggressively repeated console lines are throttled
- Switch between stable and beta update channels
- Open the app's log folder directly

**Discord integration**
- Optional Discord bot with slash commands to check server status, start/stop servers, list online players, and route notifications to a channel
- Discord Rich Presence support

**Other**
- Light and dark themes
- Automatic update checks against GitHub Releases

## Useful Links

- Discord: [Marlacoo Discord Server](https://discord.gg/4QhWPxuJX7)
- Support: [Ko-fi](https://ko-fi.com/marlacoo)
