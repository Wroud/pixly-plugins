# Pixly

[Pixly](https://pixly.gg) hosts Minecraft servers. This plugin lets Claude, ChatGPT and Codex manage the servers in your Pixly account: list them, create a server in the region your players need, start or stop it, change its settings, mods and plugins, read the console, back up and restore worlds, and show your balance and this month's spending. Servers sleep when nobody is playing and wake when a player joins.

## Install in Claude Code

```
/plugin install pixly --marketplace Wroud/pixly-plugins
```

## What it connects to

The plugin adds one remote MCP server, `https://pixly.gg/api/mcp`, and a skill that explains how Pixly servers behave. It runs no local code. The first time a tool needs your account, you sign in to Pixly in your browser and approve access; every action then runs as you, on your own servers only. You can sign out by removing the connector.

## What the tools can change

- **Player access.** Your assistant can change the whitelist, ban or unban players and IP addresses, and grant or revoke operator privileges.
- **Publishing.** Your assistant can make your server’s hub public so anyone can see player names and stats on its leaderboards. It can also restrict hub access and edit messages players see in the server list or while the server sleeps.
- **Files and backups.** Your assistant can send worlds, mods, plugins, datapacks, resource packs and modpacks to Pixly, replace installed files, create backups and generate download links for exported backups.
- **Deletion.** Your assistant can delete installed files, modpacks, backups and exports. It can reset a world or overwrite it by restoring a backup. Deleting a server permanently removes its world, settings, backups and exports.
- **Running costs.** Your assistant can create, resize, start, stop, restart and keep servers awake. Running time uses your Pixly balance, including when a player wakes a server with automatic startup enabled. The tools cannot add funds, take payments or change plans.

## Privacy and support

Pixly receives the requests the tools make and stores your servers' data as described in the [privacy policy](https://pixly.gg/legal/privacy/). Questions and problems: [pixly.gg/legal/contact](https://pixly.gg/legal/contact/).
