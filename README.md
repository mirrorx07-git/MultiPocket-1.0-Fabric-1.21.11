# MultiPocket 1.0

An inventory-based economy and utility mod for **Minecraft Java Edition 1.21.11**, using **Fabric**.

MultiPocket brings a shop, selling chest, homes, random teleport, settings and virtual spawners into one single-player world.

## Features

- **Shop** — Browse categories and buy items with your in-game dollar balance.
- **Sell** — Deposit items in a large chest and click Sell to receive money. Keep the screen open for more sales, or press Esc to close it.
- **Sell Info** — Browse item selling prices.
- **Homes** — Save, visit, replace and delete up to eight home points.
- **Random teleport** — Find a random Overworld destination.
- **Settings** — Toggle natural hostile spawning, Full Bright and Fog Clear.
- **Spawners** — Buy and stack virtual spawners, filter item drops, collect or sell stored drops and claim XP. Mine with an iron, diamond or netherite pickaxe to recover the spawner and its contents.
- **Hoppers** — Place a hopper directly below a spawner and enable Auto Hopper to send drops into it.
- **Daily detailed activity logs** — Record menu purchases, sales, home and teleport actions, and setting changes with player names and local timestamps.
- **Inventory menus** — Click sounds and a compact interface make navigation straightforward.

## Download

Download **MultiPocket-1.0-Fabric-1.21.11.zip** from this repository's **Releases** page. The release ZIP contains the MultiPocket mod, Fabric API, the world datapack and installation instructions.

## Requirements

- Minecraft Java Edition **1.21.11**
- Fabric Loader for Minecraft **1.21.11**
- Fabric API for **1.21.11** (included in the release ZIP)
- Java **21 or newer**
- A single-player world

## Installation

1. Install a Fabric 1.21.11 instance in your launcher.
2. Extract the release ZIP.
3. Copy the JAR files from `mods/` into your instance's `mods/` folder. Keep only one MultiPocket JAR and one Fabric API JAR.
4. Copy `datapacks/MultiPocket-1.21.11.zip` into `saves/<world>/datapacks/`.
5. Remove older Waypoint or MultiPocket datapacks from that world and old MultiPocket or Waypoint mod JARs from the instance.
6. Launch Minecraft with Fabric and open the world.
7. Open the menu with `/open multipocket`. If you use a G shortcut, configure it to run that command.

### Example folder layout

```text
Minecraft instance/
  mods/
    MultiPocket-1.0.jar
    fabric-api-0.141.7+1.21.11.jar
  saves/
    <world>/
      datapacks/
        MultiPocket-1.21.11.zip
```

## Activity logs

Logs are created automatically when a supported menu action is recorded.

```text
saves/<world>/datapacks/MultiPocket-logs/YYYY-MM-DD.txt
```

The date and time come from your computer's local clock. Each day has a separate UTF-8 text file. Menu purchases and sales include transaction details. Teleports record the origin and observed destination. Home saves and settings record the requested action. Commands entered outside the MultiPocket menus are currently excluded from logging.

## Performance

Spawner chunks can remain loaded so production continues without a nearby player. Large numbers of forced chunks can increase CPU and memory usage. Use only as many spawners as your computer can handle.

## Compatibility

| Minecraft | Fabric    | Forge   | NeoForge |
| --------- | --------- | ------- | -------- |
| 1.21.11   | Available | Planned | Planned  |
| 26.3      | Planned   | Planned | Planned  |
| 26.4      | Planned   | Planned | Planned  |

> **Coming soon:** Additional Fabric, Forge and NeoForge ports are planned for the versions above. Each port needs its own implementation and testing. Release dates will be announced when builds are ready.

## Troubleshooting

- **The game will not start:** Check the Minecraft version, Fabric Loader, Fabric API and Java version. Remove duplicate mod JARs.
- **The menu does not open:** Confirm the datapack is in the correct world's `datapacks/` folder. Use `/datapack list` and try `/trigger wp_menu set 8`.
- **A log file is missing:** Look in the active world's `datapacks/MultiPocket-logs/` folder after using a supported menu action. Check the game log for file permission errors.
- **Performance is low:** Check render and simulation distance and the number of forced spawner chunks.

## Reporting issues

Open a GitHub issue with your Minecraft version, loader version, MultiPocket version, steps to reproduce and the relevant game log. Remove private information before sharing logs.

## Project status

The downloadable release targets Fabric 1.21.11 single-player. Multiplayer support and other loaders are not currently verified.

See Setup Guide.txt for launcher-specific setup instructions.
