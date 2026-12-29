<div align="center">

# 🧭 MultiPocket

### Your Minecraft economy, homes & spawners — all in one inventory menu.

A feature-packed utility mod for **Minecraft Java Edition 1.21.11**, built with **Fabric** and designed for **single-player worlds**.

<p>
  <a href="https://github.com/mirrorx07-git/MultiPocket-1.0-Fabric-1.21.11/releases/download/MultiPocket/MultiPocket-1.0-Fabric-1.21.11.zip"><img src="https://img.shields.io/badge/⬇_Download-Latest_Release-45A049?style=for-the-badge" alt="Download latest release"></a>
  <a href="https://www.minecraft.net/en-us"><img src="https://img.shields.io/badge/Minecraft-1.21.11-3C8527?style=for-the-badge&logo=minecraft&logoColor=white" alt="Minecraft 1.21.11"></a>
  <a href="https://www.curseforge.com/minecraft/mc-mods/fabric-api/download/10034493"><img src="https://img.shields.io/badge/Mod_Loader-Fabric-DBD0B4?style=for-the-badge&logo=fabric&logoColor=black" alt="Fabric"></a>
  <a href="https://github.com/mirrorx07-git/MultiPocket-1.0-Fabric-1.21.11"><img src="https://img.shields.io/badge/Release-1.0-blue?style=for-the-badge" alt="Version 1.0"></a>
  <a href="https://adoptium.net/en-GB/temurin/releases?version=21&os=any&arch=any"><img src="https://img.shields.io/badge/Java-21%2B-orange?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 21+"></a>
</p>

<p>
  <a href="#-features">Features</a> ·
  <a href="#-installation">Installation</a> ·
  <a href="#-commands--controls">Commands & Controls</a> ·
  <a href="#-spawner-system">Spawner System</a> ·
  <a href="#-compatibility">Compatibility</a> ·
  <a href="#-troubleshooting">Troubleshooting</a>
</p>

</div>

---

## 🌌 Overview

**MultiPocket** brings a complete collection of economy and world utilities into one convenient inventory interface.

Manage your dollar balance, shop for items, sell loot, save home locations, teleport across the Overworld, and build a customizable virtual spawner system — without leaving the game to manage separate menus.

> **One menu. More control. A better Minecraft experience.**

<details>
<summary><strong>📌 Project information</strong></summary>

| Detail | Information |
|---|---|
| Current Release | **1.0** |
| Minecraft | **Java Edition 1.21.11** |
| Mod Loader | **Fabric** |
| Java Requirement | **Java 21 or newer** |
| Intended Environment | **Single-player** |
| Multiplayer |  **Support** |
| Forge / NeoForge | **Planned** |

</details>

## ✨ Features

<table>
<tr>
<td width="50%">

### 🛒 Economy & Shop
Browse item categories, check buy and sell prices, and purchase items using your in-game dollar balance.

### 💰 Sell Inventory
Sell items through a **54-slot chest menu**. Click Sell repeatedly to complete multiple sales without closing the interface.

### 📊 Sell Info
Explore item selling prices in a read-only inventory menu before deciding what to sell.

### 🏠 Homes
Save, visit, replace, and delete up to **8 home points**. Keep your favorite locations close at hand.

### 🌍 Random Teleport
Travel to a random destination in the **Overworld** and discover somewhere new.

</td>
<td width="50%">

### 🧱 Virtual Spawners
Stack spawners, customize individual drop filters, collect or sell stored items, and claim stored XP.

### 📥 Auto Hopper
Place a hopper directly beneath a spawner and enable **Auto Hopper** to automatically route drops into it.

### ✨ Mending XP
Collected spawner XP repairs damaged **Mending** gear in your inventory before any remaining XP is added to your XP bar.

### ⚙️ Custom Settings
Toggle hostile mob spawning, Full Bright, Fog Clear, and an always-visible money display.

### 🔊 Interactive Sounds
Enjoy different sound effects for purchases, sales, teleports, home actions, and setting changes.

### 📝 Activity Logs
Keep daily, timestamped records of supported menu actions directly in your world folder.

</td>
</tr>
</table>

## 🎮 A Cleaner HUD & Chat

MultiPocket offers convenient balance visibility and lightweight in-game feedback.

| Setting / Control | Behavior |
|---|---|
| **Always Show Money — ON** | Keep your balance displayed at the top of the screen. |
| **Always Show Money — OFF** | Reveal your balance while holding `Tab`. |
| **Action notices** | Supported actions display a private, chat-style notice for 3 seconds. |

## 📦 Installation

### Requirements

- Minecraft **Java Edition 1.21.11**
- **Fabric Loader** for Minecraft 1.21.11
- **Fabric API** for Minecraft 1.21.11
- **Java 21 or newer**

The release ZIP includes the MultiPocket mod, Fabric API, the world datapack, and a setup guide.

### Quick setup

1. Download **`MultiPocket-1.0-Fabric-1.21.11.zip`** from [Latest Releases](../../releases/latest).
2. Extract the downloaded ZIP.
3. Copy both JAR files from the included `mods/` folder into your Fabric 1.21.11 instance's `mods/` folder.
4. Copy `datapacks/MultiPocket-1.21.11.zip` into your selected world's `datapacks/` folder.
5. Remove older Waypoint or MultiPocket versions. Keep only one Fabric API version and one MultiPocket JAR.
6. Launch Minecraft with Fabric 1.21.11 and open your world.
7. Open the MultiPocket menu with:

   ```mcfunction
   /open multipocket
   ```

**Important:** Keep the datapack ZIP compressed. Do not extract it inside the world's `datapacks/` folder.

For launcher-specific installation steps, refer to **`Setup Guide.txt`**, included in the release ZIP.

### 📁 Folder layout

```text
Minecraft instance/
├── mods/
│   ├── MultiPocket-1.0.jar
│   └── fabric-api-0.141.7+1.21.11.jar
│
└── saves/
    └── <world>/
        └── datapacks/
            └── MultiPocket-1.21.11.zip
```

## ⌨️ Commands & Controls

| Command / Key | Action |
|---|---|
| `/open multipocket` | Open the main MultiPocket inventory menu. |
| `G` | Open the menu if you have configured a G-key shortcut. |
| `Tab` | Reveal your balance when Always Show Money is OFF. |
| `Esc` | Close the current inventory menu. |

## 🧱 Spawner System

Build your own configurable spawner setup with MultiPocket's virtual spawner features.

### Getting started

1. Purchase a spawner through the **Shop** menu.
2. Place it in your world and right-click it to open its storage interface.
3. Use the drop filter to choose which items it produces.
4. Sneak and right-click with a matching spawner to stack it.
5. Place a hopper directly underneath and enable **Auto Hopper** for automatic drop output.
6. Collect or sell stored drops and claim the spawner's XP when needed.

### Spawner recovery

- Iron, diamond, and netherite pickaxes can recover a MultiPocket spawner with its stored contents.
- **Silk Touch is not required.**

> ⚠️ **Performance note:** Placed spawners can keep chunks loaded. More loaded chunks consume additional CPU and memory. For best performance, keep your spawner setup within your system's capabilities.

## 📝 Activity Logs

MultiPocket creates daily logs after supported menu actions.

**Log directory:**

```text
saves/<world>/datapacks/MultiPocket-logs/YYYY-MM-DD.txt
```

### Logged actions

- Shop purchases and sales
- Home actions
- Teleport requests and observed destinations
- Settings changes

Dates and times use your computer's local clock. Home saves and setting changes record the requested action. Commands entered outside MultiPocket menus are not currently logged.

## 🧩 Compatibility

| Minecraft Version | Fabric | Forge | NeoForge |
|---|---|---|---|
| **1.21.11** | 🟢 Available | 🟡 Planned | 🟡 Planned |
| **26.3** | 🟡 Planned | 🟡 Planned | 🟡 Planned |
| **26.4** | 🟡 Planned | 🟡 Planned | 🟡 Planned |

**Current build:** Fabric 1.21.11, single-player.

Additional Minecraft versions and loaders are planned. Each requires a separate port and testing; release dates will be announced when builds are ready.

**Multiplayer, Forge, and NeoForge are not supported by the current release.**

## 🛠️ Troubleshooting

<details>
<summary><strong>❌ Minecraft won't launch</strong></summary>

- Verify Minecraft is **1.21.11**.
- Check Fabric Loader and Fabric API compatibility.
- Ensure Java **21 or newer** is installed.
- Remove duplicate MultiPocket or Fabric API JARs.
</details>

<details>
<summary><strong>📂 The menu won't open</strong></summary>

- Confirm the datapack is inside the correct world's `datapacks/` folder.
- Run `/datapack list` and check that MultiPocket is enabled.
- Try `/open multipocket` again.
</details>

<details>
<summary><strong>📝 Activity logs aren't appearing</strong></summary>

- Perform a supported menu action to trigger logging.
- Check `saves/<world>/datapacks/MultiPocket-logs/`.
- Verify the game has permission to write to the world folder.
</details>

<details>
<summary><strong>🐌 Minecraft performance is low</strong></summary>

- Review render distance and simulation distance.
- Reduce the number of spawner chunks being kept loaded.
- Avoid running more spawners than your system can comfortably handle.
</details>

## 🐛 Reporting Issues

Found a bug, unexpected behavior, or a problem with installation?

**[Open a GitHub Issue](../../issues)** and include:

- Minecraft version
- Fabric Loader version
- MultiPocket version
- Steps to reproduce the issue
- Relevant excerpts from `logs/latest.log` or a crash report

Please remove private information before sharing logs.

---

<div align="center">

## 🧭 MultiPocket

**Your economy. Your world. Your way.**

<a href="../../releases/latest"><strong>⬇ Download Latest Release</strong></a> ·
<a href="../../issues"><strong>🐛 Report an Issue</strong></a>

<sub>MultiPocket 1.0 · Minecraft Java Edition 1.21.11 · Fabric</sub>

</div>
