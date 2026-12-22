# K9 Mod: server plugin

The server plugin for [K9 Mod](https://steamcommunity.com/sharedfiles/filedetails/?id=3835481202) on the Steam Workshop. The dog needs it: without the plugin the leash does nothing.

**[Download K9-Mod-Plugin.zip](../../releases/latest/download/K9-Mod-Plugin.zip)**

By downloading, you agree to the [UVantage Terms of Service](https://uvantage.net/terms).

Only the server installs this. Players just need the Workshop mod.

## Install

You need an Unturned server with RocketMod.

1. Unzip the download into `Servers/<YourServer>/`, so the files land in its `Rocket` folder:
   - `Rocket/Plugins/AtomicK9.dll`
   - `Rocket/Plugins/AtomicK9/` (settings and contraband list)
   - `Rocket/Libraries/0Harmony.dll`
2. Add `3835481202` to `File_IDs` in `Servers/<YourServer>/WorkshopDownloadConfig.json`.
3. Give your police group the permission in `Rocket/Permissions.config.xml`:
   ```xml
   <Permission Cooldown="0">atomick9.allow</Permission>
   ```
4. Restart the server. The log should say `Preflight OK`.

**Updating?** Keep your own `Rocket/Plugins/AtomicK9/` folder, or the zip will replace your settings and contraband list.

## Use

Get the leash with `/give 30091`, hold it and left-click for the command wheel. `/k9` works too.

## Set what the dog searches for

The list starts empty. Open `Rocket/Plugins/AtomicK9/Contraband.dat` and add one item per line, for example `Item 1234`. Changes apply on the next search.

Other settings are in `AtomicK9.configuration.xml`. Restart after editing it.

`0Harmony.dll` is [Harmony](https://github.com/pardeike/Harmony) 2.2.2 by Andreas Pardeike, under the MIT License. Its notice is in `THIRD_PARTY_NOTICES.txt`.

## Other UVantage downloads

- [Batman Modpack BatBike eject plugin](https://github.com/theatomiclogic/Batman-Modpack-Plugin)
- [Companion Dog singleplayer module](https://github.com/theatomiclogic/Companion-Dog-Module)

## Help

Questions or bugs: open an issue here, or ask in the [UVantage Discord](https://discord.gg/NuktZyWCWX). You don't need Discord to download anything.

## Terms

Free to use. By using this you agree to the [UVantage Terms of Service](https://uvantage.net/terms).
