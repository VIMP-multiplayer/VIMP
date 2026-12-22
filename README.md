<p align="center">
  <img src="design/screenshots/banner.png" alt="VI:MP multiplayer: dedicated servers, FiveM-style resources" width="820">
</p>

<p align="center">
  <b>Multiplayer for GTA VI, in the spirit of FiveM and alt:V.</b>
</p>

VI:MP lets you play GTA VI (Xbox Series 1.0.2.1, running on PC under larp or a similar game layer) with other
people on dedicated servers. Servers run **resources** shaped like FiveM's (`fxmanifest.lua`, `server.cfg`, Lua,
events, exports, state bags), so moving a FiveM server over takes as little work as possible.

> **Early and experimental.** Expect bugs and back up your saves. VI:MP is a fan project, not affiliated with
> Rockstar Games or Take-Two Interactive. It contains no game files: you need your own copy of the game.

## Contents

- [What works today](#what-works-today)
- [Install](#install)
- [For players](#for-players)
- [For server owners](#for-server-owners)
- [License](#license)

## What works today

```text
  [x] Other players walk, drive, aim and shoot in your game; shared NPCs near each player
  [x] Name tags, player list (F3), text chat (Enter), voice chat (hold N, or an open microphone): each on
      while the server runs its resource (chat, playerlist, playernames, voice...)
  [x] Cars: drive, get in as a passenger (G), cars made by resources; PvP rules, dropped weapons
  [x] Lua, JavaScript and C# resources, FiveM-style server.cfg, ACE permissions, kick and ban
  [x] A launcher with public, saved and local servers, Host server, and self-update (Stable / Beta)
  [ ] Most of FiveM's natives and resources: see docs/FIVEM-COMPAT.md
```

The notes of every release are kept in the docs/releases folder. The latest version is always on the
Releases page of the project.

<p align="center">
  <img src="design/screenshots/ingame.png" alt="In the game: other players with their name tags, the player list and the connection badge" width="820"><br>
  <sub>In the game: other players with name tags, the player list (F3) and the connection badge.</sub>
</p>

## Install

**You need** Windows 10 or 11 (64-bit), your own GTA VI 1.0.2.1 and a game layer that already starts it
(larp is the tested one; VIctory, Raptor and Darner should work too).

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [`VI-MP-windows-x64.7z`](../../releases) | Run installer → launch VI:MP |
| **Linux x64** | [`VI-MP-Linux-x64.run`](../../releases) | `chmod +x` → run installer |

The Windows installer needs no admin rights.

## For players

1. Open **VI:MP**. The first time, a quick setup asks for your game layer, its folder and your player name.
2. Pick a server (Public, Favorites, Local...) or type `IP:port` in *Direct connect*, then press **Connect**.
   The launcher installs the client into the game for you and starts it in freeroam.

| Key | In the game |
|---|---|
| `Enter` | Text chat |
| `N` (hold) | Talk (or turn on *Open microphone* in F2) |
| `G` | Get in a car as a passenger |
| `F2` | Settings menu |
| `F3` | Player list |
| `F8` | Console |

<p align="center">
  <img src="design/screenshots/launcher.png" alt="The VI:MP launcher: the server list and the selected server's details with Connect" width="820"><br>
  <sub>The launcher: the server list and the selected server's details with Connect (sample servers).</sub>
</p>

VI:MP updates itself. Stable is the default channel; pick **Beta** in *Settings > Updates* to test new versions
first. What VI:MP does on your PC and why an antivirus may warn is explained in its security notes.

## For server owners

- **Easiest:** press **Host server** in the launcher. It writes a `server.cfg` and runs the server while the window
  is open.
- **Always on:** run `vimp-server --bind 0.0.0.0:7788 --cfg server.cfg` on a PC, a VPS or a panel
  (Pterodactyl).
- Open port **7788**, both **UDP** and **TCP**.

The full guide, from the first start to the launcher's Public tab (ports, `server.cfg`, admins, bans, resources,
backups), is in the project's hosting documentation. Every setting is in `packaging/server.cfg.example`. The default
resources (chat, player list, name tags, blips, admin...) live in the server-data repository.

## License

VI:MP is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as
published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version. It
comes with no warranty; see the LICENSE file for the full text. Releases published before this change were under
the MIT license and stay under it.

VI:MP builds on ViceHook, CfxLua, the GTA VI NativeDB, FiveM, SixM, gecko-vimp, ReVIved-MP, viper, Kerosene, Modmee
Character Editor, **KLVS and Z-ROX** (the body controls of `SetPedBodyShape`) and others; every notice is in
THIRD_PARTY.md. No game files are included. Grand Theft Auto and Rockstar
Games are trademarks of Take-Two Interactive.
