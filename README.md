# ASEARKServerManager

A Windows server manager for **ARK: Survival Evolved** dedicated servers: profiles, settings, mods, backups, automatic
updates with a shutdown countdown, RCON, ArkApi support, a web dashboard and more. It is my ASE fork of the open-source
ARK Server Manager, brought up to date with the features of my ASA manager.

## Download

Get the newest `ASEARKServerManager-Setup-Release.exe` from the
[Releases](https://github.com/jamakenjelly/ASEARKServerManager/releases/latest) page and run it. It asks for an install folder and
makes the shortcuts. Start the manager as administrator (the shortcut does this).

The manager runs on .NET 8. It is included in the download and in the upgrade (about 68 MB), so there is nothing else to install.

The manager checks this page for a newer version by itself and shows a green bar with an Upgrade now button when there is one.

## What is in it

- Server profiles as tabs, PVE / PVP views, Task Status for Auto Backup and Auto Update, Server Monitor
- Auto Update into one shared cache, then copied to each server (mods included), with a shutdown countdown
- Backups of the map's save folder, SaveGames and the Game.ini / GameUserSettings.ini / Engine.ini files
- Player profile backup (a copy when a player connects and when they disconnect)
- ArkApi: install, update or remove it from the manager, plugins and plugin config sync
- Exclude Item Indices tick list, map spawner overrides per map, game data made from the servers' own files and mods
- Web dashboard and Discord control panel
- Default and Light looks

## Recent changes

- **Server window icons:** each server's own window shows ASE (square) or ASA (round), green for PVE and orange for PVP, so the servers can be told apart on the taskbar.
- **Profile edits stay until you save:** change settings in one profile, look at other profiles, come back and the changes are still there. They are written when you click Save or start the server.
- **Custom maps:** maps added with + Map stay in the map list for every profile, and each map is listed once.

## Screenshots

The ArkApi picture is from the ASE manager; the others are from the ASA manager, and the ASE manager has the same layout.

**The manager** - all server profiles as tabs, Task Status for Auto Backup / Auto Update (PVE and PVP), Server Monitor, a Check for manager updates button, Default and Light themes.

![The manager](docs/screenshots/manager-main.png)

**ArkApi** - Install / Update ArkApi and Remove ArkApi with a status line, then open the plugins folder, add or remove a plugin and sync the plugin config.

![ArkApi Plugins](docs/screenshots/arkapi-plugins.png)

**Web dashboard** - status, players, CPU and RAM of every server in a browser; Start / Stop / Restart / Update, Save World, Message and Players.

![Web dashboard](docs/screenshots/web-dashboard.png)

Set up in Global Settings: port, a login for each admin and an optional Discord login.

![Web dashboard settings](docs/screenshots/web-dashboard-settings.png)

**Player profile backup** - each player profile is saved when a player connects and again when they disconnect; restore or delete a backup from the list.

![Player profile backup](docs/screenshots/player-profile-backup.png)

## Notes

- Your settings, server profiles and servers stay in your own data folder and are not touched by an install or an upgrade.
- Not an official Studio Wildcard product. ARK: Survival Evolved must be obtained separately.
- The source of the version before the ASA features were merged in is public: https://github.com/jamakenjelly/ServerManagers-source-ase-original

## Credits

This manager is built on the open-source ARK Server Manager project by its original authors and contributors:
https://github.com/Bletch1971/ServerManagers - thank you.



