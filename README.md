# Rift Weight

A client-side Fabric mod for **Minecraft 26.3** that shows every player's **Rift Weight rank** on Hypixel SkyBlock — right in their nametag and in chat — and lets you look anyone up with `/riftweight`.

```
MelonKingDe [ф 1]          <- nametag / chat tag (top 3 in gold)
```

## Features

- **Nametag tag** – appends `[ф <rank>]` to the end of a player's nametag (after other mods' tags).
- **Chat tag** – adds the same tag to chat messages, right before the colon.
- **"Not in database" HUD** – lists everyone in your lobby who has no rank yet, so you can check them.
- **Auto check** – every few minutes, checks one random player from that HUD list automatically.
- **Discord Rich Presence** – shows your own rank in Discord (needs the Discord desktop app).
- **`/riftweight` command** – full Rift Weight breakdown for any player or profile.

The leaderboard is downloaded every 2 minutes and looked up locally, so tags appear instantly and the game never waits on the network.

## Requirements

| | Version |
|---|---|
| Minecraft | 26.3 |
| Fabric Loader | 0.20.1 or newer |
| Fabric API | 0.170.0+26.3 or newer |
| Java | 25 |

## Installation

1. Install [Fabric Loader](https://fabricmc.net/use/installer/) for Minecraft 26.3.
2. Download [Fabric API](https://modrinth.com/mod/fabric-api) for 26.3.
3. Download `riftweight-<version>.jar` from the [Releases](../../releases) page.
4. Put both jars into your `.minecraft/mods` folder and start the game with the Fabric profile.

## Commands

| Command | What it does |
|---|---|
| `/riftweight` | Your own Rift Weight |
| `/riftweight <name>` | A player's Rift Weight (selected profile) |
| `/riftweight <name> <profile>` | A specific profile |
| `/riftweight hud` | Show / hide the "not in database" HUD |
| `/riftweight hud <x> <y>` | Move the HUD (`x < 0` = distance from the right edge) |
| `/riftweight auto` | Turn the automatic check on / off |
| `/riftweight discord` | Status of the Discord Rich Presence |
| `/riftweight chatdebug` | Shows how the chat tag detected the last senders |

## Config

`config/riftweight.json` is created on first start:

| Key | Default | Meaning |
|---|---|---|
| `icon` | `ф` | Symbol in the tag |
| `format` | `[{icon} {rank}]` | Tag template (`{icon}`, `{rank}`) |
| `nametag` | `true` | Tag above players' heads |
| `chat` | `true` | Tag in chat messages |
| `hud` | `true` | "Not in database" HUD |
| `hudX` / `hudY` | `-4` / `70` | HUD position in GUI pixels (negative X = from the right) |
| `discord` | `true` | Discord Rich Presence |
| `autoCheck` | `true` | Automatic check of HUD-list players |
| `autoCheckMinutes` | `3` | Minutes between automatic checks (min. 1) |

Changes in the file apply on the next game start; the in-game commands save immediately.

## Building

```bash
gradle build
```

Needs JDK 25 and Gradle 9.6. The mod jar ends up in `build/libs/`.

Every push to `main` is built by GitHub Actions. When `mod_version` in `gradle.properties` is raised and pushed to `main`, the workflow creates a release `v<version>` with the jar attached (pushing a `v*` tag works too).

## Changelog

- **1.1.0** – Updated to Minecraft 26.3 (Fabric Loader 0.20.1, Fabric API 0.170.0+26.3).
- **1.0.0** – First release for Minecraft 26.2.

## License

MIT
