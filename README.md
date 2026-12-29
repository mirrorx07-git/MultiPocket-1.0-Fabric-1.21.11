<div align="center">

# MultiPocket 1.0

**Your Minecraft economy, homes and spawners in one inventory menu.**

`Minecraft Java 1.21.11` · `Fabric` · `Single-player`

**[Download the latest release](../../releases/latest)** ·
[Features](#features) · [Installation](#installation) · [Commands](#commands) · [Compatibility](#compatibility)

</div>

---

## Overview

MultiPocket brings a dollar economy, inventory-based shops, homes, random teleport and customizable virtual spawners to your Minecraft world. Open the menu, choose an action and get back to playing.

**Current release:** 1.0.6 for Fabric 1.21.11.

## Features

| Feature             | What you can do                                                                                               |
| ------------------- | ------------------------------------------------------------------------------------------------------------- |
| **Shop**            | Browse categories, see buy and sell prices, and purchase items with your balance.                             |
| **Sell**            | Deposit items in a 54-slot chest and click Sell repeatedly without closing the menu.                          |
| **Sell Info**       | Browse selling prices in a read-only inventory.                                                               |
| **Homes**           | Save, visit, replace and delete up to eight home points.                                                      |
| **Random Teleport** | Find a random destination in the Overworld.                                                                   |
| **Spawners**        | Stack spawners, filter individual drops, collect or sell stored items and claim XP.                           |
| **Hoppers**         | Place a hopper directly below a spawner for automatic drop output. Toggle Auto Hopper in the spawner menu.    |
| **Mending**         | Collected spawner XP repairs damaged Mending gear in your inventory before adding leftover XP to your XP bar. |
| **Settings**        | Toggle hostile spawning, Full Bright, Fog Clear and the always-visible money display.                         |
| **Sounds**          | Hear different effects for item purchases and sales, teleports, home actions and setting toggles.             |
| **Activity logs**   | Keep daily, timestamped records of supported menu actions in your world folder.                               |

### A cleaner HUD and chat

- **Always Show Money ON** keeps your balance at the top of the screen.
- **Always Show Money OFF** shows the balance while you hold Tab.
- Supported actions display a private, chat-style notice for three seconds.
- MultiPocket hides the `Triggered [wp_menu]` success messages from chat.

## Installation

### Requirements

- Minecraft **Java Edition 1.21.11**
- **Fabric Loader** for 1.21.11
- **Fabric API** for 1.21.11
- **Java 21 or newer**

The release ZIP includes Fabric API, the MultiPocket mod, the world datapack and a setup guide.

### Setup

1. Download `MultiPocket-1.0.6-Fabric-1.21.11.zip` from [Releases](../../releases/latest).
2. Extract the ZIP.
3. Copy both JAR files from `mods/` into the `mods/` folder of your Fabric 1.21.11 instance.
4. Copy `datapacks/MultiPocket-1.21.11.zip` into `saves/<world>/datapacks/`.
5. Remove older Waypoint or MultiPocket versions and keep only one Fabric API version.
6. Launch Fabric 1.21.11 and open your world.
7. Type `/open multipocket` in chat.

Keep the datapack ZIP compressed. For launcher-specific steps, read `SETUP-GUIDE.txt` included in the release.

### Folder layout

```text
Minecraft instance/
├── mods/
│   ├── MultiPocket-1.0.6.jar
│   └── fabric-api-0.141.7+1.21.11.jar
└── saves/
    └── <world>/
        └── datapacks/
            └── MultiPocket-1.21.11.zip
```

## Commands

| Command or key           | Action                                             |
| ------------------------ | -------------------------------------------------- |
| `/open multipocket`      | Open the main inventory menu.                      |
| `/trigger wp_menu set 8` | Open the main menu using the datapack trigger.     |
| **G**                    | Open the menu if you have configured a G shortcut. |
| **Tab**                  | Reveal the balance while Always Show Money is OFF. |
| **Esc**                  | Close the current inventory menu.                  |

## Using spawners

1. Buy a spawner in **Shop** and place it in your world.
2. Right-click it to open storage and view drops and XP.
3. Use the drop filter to choose which items it produces.
4. Sneak and right-click with a matching spawner to stack it.
5. Place a hopper directly below the spawner and enable **Auto Hopper** for automatic output.

Iron, diamond and netherite pickaxes recover a MultiPocket spawner with its stored contents. Silk Touch is not required.

> **Performance note:** Placed spawners can keep chunks loaded. More loaded chunks consume CPU and memory, so the number of spawners matters.

## Activity logs

Daily logs are created after supported menu actions.

```text
saves/<world>/datapacks/MultiPocket-logs/YYYY-MM-DD.txt
```

Dates and times use your computer's local clock. Logs include menu purchases, sales, home actions, teleport requests and observed destinations, and settings changes. Home saves and settings record the requested action. Commands entered outside the menus are not currently logged.

## Compatibility

| Minecraft | Fabric    | Forge   | NeoForge |
| --------- | --------- | ------- | -------- |
| 1.21.11   | Available | Planned | Planned  |
| 26.3      | Planned   | Planned | Planned  |
| 26.4      | Planned   | Planned | Planned  |

**Coming soon:** Additional loader and Minecraft versions are planned. Each needs its own port and testing. Release dates will be announced when builds are ready.

The current release targets single-player Fabric. Multiplayer, Forge and NeoForge are not supported by this build.

## Troubleshooting

- **Game does not start:** Check the Minecraft, Fabric Loader, Fabric API and Java versions. Remove duplicate mod JARs.
- **Menu does not open:** Run `/datapack list` in the world and confirm the MultiPocket datapack is enabled. Try `/open multipocket`.
- **No activity log:** Perform a supported menu action, then check the world's `datapacks/MultiPocket-logs/` folder and its write permissions.
- **Low performance:** Check render distance and the number of forced spawner chunks.

## Reporting issues

Open a GitHub issue with your Minecraft version, Fabric Loader version, MultiPocket version, steps to reproduce and relevant excerpts from `logs/latest.log`. Remove personal information before sharing logs.

---

<div align="center">

**MultiPocket 1.0** · Minecraft Java Edition

[Download](../../releases/latest) · [Report an issue](../../issues)

</div>
