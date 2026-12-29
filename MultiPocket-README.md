<div align="center">

# 🧭 MultiPocket

### Your Minecraft world. Your economy. Your utilities. All in one pocket.

**An inventory-based economy and utility mod for Minecraft Java Edition 1.21.11 — powered by Fabric.**

<p>
  <img src="https://img.shields.io/badge/Minecraft-Java%201.21.11-3C8527?style=for-the-badge&logo=minecraft&logoColor=white" alt="Minecraft Java 1.21.11">
  <img src="https://img.shields.io/badge/Mod%20Loader-Fabric-DBD0B4?style=for-the-badge&logo=fabric&logoColor=black" alt="Fabric">
  <img src="https://img.shields.io/badge/Status-Release%201.0-blue?style=for-the-badge" alt="Release 1.0">
  <img src="https://img.shields.io/badge/Java-21%2B-orange?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 21 or newer">
</p>

<p>
  <a href="#-features">Features</a> •
  <a href="#-download--installation">Installation</a> •
  <a href="#-compatibility">Compatibility</a> •
  <a href="#-troubleshooting">Troubleshooting</a> •
  <a href="#-reporting-issues">Issues</a>
</p>

</div>

---

## ✨ About

**MultiPocket** brings useful world utilities and an inventory-based economy together in one compact menu for your Minecraft single-player world.

Buy items, sell your loot, save home locations, teleport to random destinations, customize settings, and manage virtual spawners — all without juggling multiple separate systems.

> 🎮 Designed for Minecraft Java Edition **1.21.11** with **Fabric**.

## 🚀 Features

| Feature | What it does |
|---|---|
| 🛒 **Shop** | Browse item categories and purchase items using your in-game dollar balance. |
| 💰 **Sell** | Deposit items into a large selling chest and click Sell to earn money. Keep the menu open for more sales or press `Esc` to close it. |
| 📊 **Sell Info** | Check item selling prices before making a sale. |
| 🏠 **Homes** | Save, visit, replace, and delete up to **8 home points**. |
| 🌍 **Random Teleport** | Discover a random destination in the Overworld. |
| ⚙️ **Settings** | Toggle natural hostile mob spawning, Full Bright, and Fog Clear. |
| 🧱 **Virtual Spawners** | Buy and stack spawners, filter drops, collect or sell stored items, and claim XP. |
| ⛏️ **Spawner Recovery** | Mine a spawner with an iron, diamond, or netherite pickaxe to recover it and its contents. |
| 📥 **Auto Hopper** | Place a hopper directly below a spawner and enable Auto Hopper to route drops into it. |
| 📝 **Activity Logs** | Record supported menu purchases, sales, home actions, teleports, and setting changes with player names and local timestamps. |
| 🎒 **Inventory Menus** | Navigate a compact interface with click sounds. |

## 📦 Download & Installation

### Download

Get **`MultiPocket-1.0-Fabric-1.21.11.zip`** from the repository's **[Releases](../../releases)** page.

The release ZIP includes:
- MultiPocket mod JAR
- Fabric API JAR
- MultiPocket world datapack
- Installation instructions

### Requirements

- Minecraft Java Edition **1.21.11**
- Fabric Loader for Minecraft **1.21.11**
- Fabric API for **1.21.11** *(included in the release ZIP)*
- Java **21 or newer**
- A **single-player world**

### Install

1. Create or install a Minecraft **Fabric 1.21.11** instance in your launcher.
2. Download and extract the MultiPocket release ZIP.
3. Copy the JAR files from its `mods/` folder into your instance's `mods/` folder.
   - Keep only **one MultiPocket JAR**.
   - Keep only **one Fabric API JAR**.
4. Copy `datapacks/MultiPocket-1.21.11.zip` into your selected world's `datapacks/` folder.
5. Remove older Waypoint or MultiPocket datapacks from that world, and old MultiPocket or Waypoint mod JARs from the instance.
6. Launch Minecraft using Fabric and open your world.
7. Open the menu using:

   ```mcfunction
   /open multipocket
   ```

   If you use a G-key shortcut, configure it to run this command.

### 📁 Example folder structure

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

## 📝 Activity Logs

MultiPocket automatically creates daily logs when a supported menu action is recorded.

**Log location:**

```text
saves/<world>/datapacks/MultiPocket-logs/YYYY-MM-DD.txt
```

### What gets logged?

- Menu purchases and sales, including transaction details
- Teleports, including origin and observed destination
- Home saves
- Setting changes
- Player names and timestamps

Logs are UTF-8 text files organized by day. Dates and times use your computer's local clock.

**Note:** Commands performed outside MultiPocket menus are currently excluded from logging.

## ⚡ Performance Notes

Spawner chunks can remain loaded to allow production to continue when no player is nearby.

⚠️ **Performance consideration:** A large number of forced chunks may increase CPU and memory usage. Use only as many spawners as your computer can comfortably handle.

## 🧩 Compatibility

| Minecraft Version | Fabric | Forge | NeoForge |
|---|---|---|---|
| **1.21.11** | ✅ Available | 🛠️ Planned | 🛠️ Planned |
| **26.3** | 🛠️ Planned | 🛠️ Planned | 🛠️ Planned |
| **26.4** | 🛠️ Planned | 🛠️ Planned | 🛠️ Planned |

> **Coming soon:** Additional Fabric, Forge, and NeoForge ports are planned. Each port requires its own implementation and testing. Release dates will be announced when builds are ready.

## 🛠️ Troubleshooting

<details>
<summary><strong>❌ Minecraft won't launch</strong></summary>

- Confirm you're using Minecraft **1.21.11**.
- Check your Fabric Loader and Fabric API versions.
- Make sure Java **21 or newer** is installed.
- Remove duplicate MultiPocket or Fabric API JARs.
</details>

<details>
<summary><strong>📂 The MultiPocket menu won't open</strong></summary>

- Confirm the datapack is inside the correct world's `datapacks/` folder.
- Run `/datapack list` to verify it is loaded.
- Try `/open multipocket` again.
</details>

<details>
<summary><strong>📝 Activity log is missing</strong></summary>

- Check the active world's `datapacks/MultiPocket-logs/` folder.
- Perform a supported menu action to trigger logging.
- Check the game log for file permission errors.
</details>

<details>
<summary><strong>🐌 Performance is low</strong></summary>

- Reduce render distance and simulation distance.
- Review how many spawner chunks are being kept loaded.
- Avoid using more spawners than your system can handle.
</details>

## 🐛 Reporting Issues

Found a bug or something not working as expected?

Please **[open a GitHub issue](../../issues)** and include:

- Minecraft version
- Fabric Loader version
- MultiPocket version
- Steps to reproduce the issue
- Relevant game log or crash report

Please remove private information before sharing logs.

## 📌 Project Status

- **Current release:** MultiPocket 1.0
- **Target:** Minecraft Java Edition 1.21.11
- **Loader:** Fabric
- **Supported environment:** Single-player
- **Multiplayer support:** Not currently verified
- **Other loaders:** Planned, not currently verified

For launcher-specific setup instructions, see **`Setup Guide.txt`**.

---

<div align="center">

### 🧭 MultiPocket — More utility. Less hassle.

**Made for your Minecraft world.**

</div>
