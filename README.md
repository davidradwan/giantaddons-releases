# GiantAddons

A client-side [Fabric](https://fabricmc.net/) mod for Hypixel SkyBlock. It only reads what the game and the Hypixel Mod API already tell it: no automation, no macros, no packet manipulation and no unfair advantage. This repository holds the downloads and release notes.

## Install

1. Install Fabric Loader 0.20.1 or newer for Minecraft 26.3 or 26.2 with Java 25 or newer.
2. Put these in your `mods` folder: [Fabric API](https://modrinth.com/mod/fabric-api), the [Hypixel Mod API](https://modrinth.com/mod/hypixel-mod-api), and the newest GiantAddons from the [latest release](../../releases/latest): `GiantAddons-x.y.z.jar` for Minecraft 26.3, `GiantAddons-mc26.2-x.y.z.jar` for Minecraft 26.2.
3. In game, open the menu with `/gda`.

## What it has

- A modules menu: Player Scale, Levels (level colours, shimmer and level-up banners), Chat colours and Nametag, each with its own on/off switch and a master switch.
- Themes, glass look, and a movable rail and top bar.
- Friends sync (optional, off until you turn it on) to show each other's nametags and sizes.

## Updates

GiantAddons checks this page for a newer version a few seconds after the game starts. If there is one, a card appears in the menu with an **Update** button. Pressing it downloads the new jar for your Minecraft version from this repository's releases, checks its SHA-256 against `latest.json`, and puts it in your `mods` folder when you close the game. Then just start the game again.

Privacy: the check is one plain request for `latest.json` on `raw.githubusercontent.com`. Nothing about you, your account or your game is sent. You can turn it off in **Settings > Appearance > Check for updates**. Nothing is ever downloaded unless you press Update.

## Not affiliated

GiantAddons is a fan-made mod. It is not affiliated with or endorsed by Hypixel Inc., Mojang or Microsoft.