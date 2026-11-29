<p align="center">
  <img src="docs/media/hero-banner.png" alt="Open Chamber Banner" width="100%">
</p>

<h1 align="center">Open Chamber</h1>

<p align="center">
  <em>"7 Days to Cultivate. 7 Nights to Survive."</em>
</p>

<p align="center">
  <a href="https://godotengine.org/"><img src="https://img.shields.io/badge/Godot-4.7%20(.NET)-478CBF?style=for-the-badge&logo=godotengine&logoColor=white" alt="Godot 4.7 (.NET)"></a>
  <a href="https://dotnet.microsoft.com/"><img src="https://img.shields.io/badge/C%23-.NET%208.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt="C# .NET 8.0"></a>
  <a href="https://github.com/jrouwe/JoltPhysics"><img src="https://img.shields.io/badge/Physics-Jolt-2D3748?style=for-the-badge" alt="Jolt Physics"></a>
  <a href="https://www.sqlite.org/"><img src="https://img.shields.io/badge/Database-SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge" alt="License: MIT"></a>
</p>

| Genre | Engine | Physics & Storage | Platform | Mode | License |
| --- | --- | --- | --- | --- | --- |
| First-Person Survival Horror · Farming | Godot 4.7 (.NET / C#) | Jolt Physics · SQLite (`Microsoft.Data.Sqlite`) | Windows (D3D12 / OpenGL) · Linux (Vulkan / OpenGL) | Single-Player (+ Local Leaderboard) | [MIT](LICENSE) |

---

<p align="center">
  <img src="docs/media/trailer.gif" alt="Open Chamber Gameplay Trailer" width="85%">
</p>

<details>
<summary>More screenshots &amp; gameplay</summary>

<p>
  <img src="docs/media/feature-farming.gif" width="49%" alt="Chessboard Flower Cultivation and Merging">
  <img src="docs/media/feature-cctv.gif" width="49%" alt="CCTV Night Vision Surveillance">
</p>
<p>
  <img src="docs/media/screenshot-tower.png" width="49%" alt="Transmission Tower Safehouse and Power Stations">
  <img src="docs/media/screenshot-menu.png" width="49%" alt="Main Menu, Survivor Leaderboard and Dossier">
</p>
<p>
  <img src="docs/media/feature-merchant.png" width="49%" alt="Scavenger Merchant Hot Air Balloon">
  <img src="docs/media/screenshot-shop.jpg" width="49%" alt="Flower and Defense Shop">
</p>
<p>
  <img src="docs/media/screenshot-growing.jpg" width="49%" alt="Growing Tier 1 Flower Bud">
  <img src="docs/media/screenshot-bloomed.jpg" width="49%" alt="Bloomed Flowers and Transmission Tower">
</p>
<p>
  <img src="docs/media/screenshot-merge.jpg" width="49%" alt="Combinatorial Flower Merging">
  <img src="docs/media/screenshot-interior.jpg" width="49%" alt="Safehouse Interior Workstations">
</p>
<p>
  <img src="docs/media/screenshot-pause.jpg" width="49%" alt="In-Game Pause Menu and Settings">
  <img src="docs/media/screenshot-cctv-day.jpg" width="49%" alt="CAM 01 Daylight CCTV Feed">
</p>
<p>
  <img src="assets/ui/cctv/cam1.png" width="49%" alt="CAM 01 - North Perimeter Night Vision CCTV Feed">
  <img src="assets/ui/cctv/cam2.png" width="49%" alt="CAM 02 - East Perimeter CCTV Feed">
</p>
<p>
  <img src="assets/ui/cctv/cam3.png" width="49%" alt="CAM 03 - South Porch and Door CCTV Feed">
  <img src="assets/ui/cctv/cam4.png" width="49%" alt="CAM 04 - West Boundary CCTV Feed">
</p>

</details>

---

## 🎮 About This Game

Ten years ago, the **Weeping Plague** began to choke humanity. You didn't descend into **Carabao Island's** sunken canyon to be a hero—you came for the payout.

By day, cultivate fragile, glowing **Waling-Waling** blooms across an 8×8 chessboard field, merge identical strains into higher-tier cures, and haul your harvest to the **Scavenger Merchant's** hot-air balloon. When dusk falls, climb the ladder up into your rotting safehouse bolted atop a colossal transmission tower. Ration your **Spark-Cell** batteries, watch four perimeter CCTV feeds through CRT night vision, and drive back whatever hunts in the dark until dawn.

---

## 🌟 Key Gameplay Systems & Features

### 1. Cultivate & Graft the Cure *(Daytime)*

<p align="center">
  <img src="docs/media/feature-farming.gif" alt="Planting and Merging Waling-Waling Flowers" width="75%">
</p>

- **7-Day / 7-Night Escalating Cycle**: Survive seven full days and nights (~30.5 minutes total), shifting from `150s` days / `90s` nights down to `60s` days / `330s` nights by Day 7.
- **8×8 Chessboard Cultivation & Merging**: Plant Level 1 seeds (`100` coins) on empty tiles, graft identical mature blooms together to evolve higher-tier strains, and harvest flowers before their freshness timer decays.

### 2. Trade with the Scavenger Merchant *(Economy & Power)*

<p align="center">
  <img src="docs/media/feature-merchant.png" alt="Scavenger Merchant Hot Air Balloon Shop" width="75%">
</p>

- **Balloon Trader Monopoly**: Sell harvested flowers (`F` / `Right Click` quick-sell or `E` / `Left Click` shop menu) and earn `10` coins per survived night.
- **Spark-Cell Car Batteries**: Purchase batteries (`15` coins) to power your tower's CCTV terminal, roof siren, and perimeter floodlights. Daily shop battery stock scales progressively (`Days 1–2`: 1/day, `Days 3–4`: 2/day, `Days 5+`: 3/day).

### 3. Nighttime CCTV Surveillance & Dual Threats *(Nighttime)*

<p align="center">
  <img src="docs/media/feature-cctv.gif" alt="CCTV Surveillance and Monster Defense" width="75%">
</p>

- **4-Way CRT Security Feeds**: Switch between `CAM 01` (North), `CAM 02` (East), `CAM 03` (South Porch & Door), and `CAM 04` (West) with optional green-phosphor Night Vision (`V`) and Battery Transfer management.
- **The Ani-Ani**: Stalks toward tower openings through three progressive stages (*Distant*, *Approaching*, *Imminent*) without automated warning prompts—spot it manually on CCTV, exit the desk, and trigger the physical cabin **Siren** switch (`50%` power) before it breaches.
- **The Crop Devourer**: Awakens from Night 2 onward to target your highest-tier flowers on the farming grid; blind and repel it with exterior **Halogen Floodlights**.

### 4. Interactive Tutorial, SQLite Persistence & Performance Modes

- **5-Step Guided Tutorial**: Dedicated training scene (`scenes/tutorial_level.tscn`) with an onboarding briefing, toggleable quest objective card (`H`), and 3D waypoint arrow.
- **SQLite Survivor Dossier & Leaderboard**: Local relational SQLite database (`user://open_chamber.db` with automatic migration from legacy `illusion_of_choice.db` / `save_data.json`) supporting 4-digit PIN survivor profiles, ranked match history, SQL callsign filtering (`LIKE`), and career dossiers.
- **Configurable Display & Lite Preset**: Tabbed Audio, Display, and Controls settings including FOV, 3D render scale, upscaling filter, FPS cap, rendering backend switcher, and a one-click **Lite Preset** (`720p` / OpenGL Compatibility) for low-end hardware.

---

## 🎯 Controls

| Input | Action |
| --- | --- |
| `W` `A` `S` `D` / Arrow Keys | Move first-person character |
| `Shift` | Sprint |
| `Mouse` | Look around |
| `E` / `Left Click` | Primary interact (plant seeds, merge flowers, open shop/CCTV desk, toggle switches, climb ladder) |
| `F` / `Right Click` | Secondary action (harvest flower, quick-sell at balloon) |
| `Space` | Pick up / drop targeted 3D item |
| `Q` | Drop currently held item |
| `Scroll Wheel` / `1`–`3` | Cycle 3-slot carried inventory |
| `A` / `D` / `Tab` / `Left Click` *(in CCTV)* | Cycle CCTV camera feeds (`North`, `East`, `South`, `West`) |
| `1`–`4` *(in CCTV)* | Jump directly to `CAM 01`–`CAM 04` |
| `V` *(in CCTV)* | Toggle Night Vision & IR spotlight |
| `E` / `Esc` / `Right Click` *(in CCTV)* | Exit CCTV monitor desk |
| `H` | Toggle tutorial objective card |
| `Esc` | Pause menu / modal back-navigation |

---

## ⚙️ System Configuration & Build Specs

| | Lite Preset (Lower-End Hardware) | Standard / Recommended |
| --- | --- | --- |
| **Rendering Backend** | OpenGL Compatibility | Forward Plus (`Direct3D 12` on Windows / Vulkan) |
| **Target Resolution** | `1280×720` (`60%` Bilinear render scale) | `1920×1080` (`100%` render scale) |
| **Runtime / SDK** | Godot 4.7 (.NET) + .NET 8.0 | Godot 4.7 (.NET) + .NET 8.0 (`net9.0` for Android export) |
| **Physics & Storage** | Jolt Physics + local SQLite (`open_chamber.db`) | Jolt Physics + local SQLite (`open_chamber.db`) |

---

## 📋 Getting Started (Build & Run from Source)

### Prerequisites

- **Godot Engine 4.7 (.NET edition)** (`Godot.NET.Sdk/4.7.2`)
- **.NET 8.0 SDK** (plus **.NET 9.0 SDK** if building for Android)

### Running Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/Airless-KV/OpenChamber.git
   cd OpenChamber
   ```
2. Open `project.godot` in **Godot 4.7 (.NET)**.
3. Build the C# project (`Build` button in Godot, or `dotnet build IllusionOfChoice.sln`).
4. Press **Play (`F5`)** to launch `scenes/ui/main_menu.tscn`.

---

## 🛠️ Project Structure

```text
OpenChamber/
├── project.godot               # Godot 4.7 config (Forward+, Jolt Physics, autoloads)
├── IllusionOfChoice.sln        # .NET solution file
├── IllusionOfChoice.csproj     # Godot.NET.Sdk/4.7.2 + Microsoft.Data.Sqlite 10.0.14
├── docs/media/                 # README banner, gameplay GIFs & screenshots
├── scenes/
│   ├── game.tscn               # Main 7-day survival scene
│   ├── tutorial_level.tscn     # Interactive training grounds
│   ├── house.tscn              # Elevated transmission tower safehouse
│   ├── farm_plot.tscn          # 8x8 farming chessboard
│   ├── environment/            # Foliage, terrain props, ambient creatures
│   ├── interaction/            # Balloon shop, CCTV station, floodlights, battery machines
│   ├── security/               # Ani-Ani, Crop Devourer, CCTV overlay, roof siren
│   └── ui/                     # Main menu, HUD, pause, victory & jumpscare screens
├── scripts/
│   ├── audio/                  # AudioManager & volume binding
│   ├── camera/                 # CameraPivot & NighttCamera CCTV rigs
│   ├── core/                   # GameManager & ShopCatalog
│   ├── environment/            # AtmosphereManager, foliage & ambient logic
│   ├── farming/                # Chessboard grid, growth, merging & scoring
│   ├── interaction/            # Raycaster & interactable stations
│   ├── player/                 # PlayerController & 3-slot CarriedInventory
│   ├── save/                   # DatabaseManager (SQLite) & SaveManager
│   ├── security/               # BreachManager, ThreatAlert, Ani-Ani & Crop Devourer AI
│   ├── tutorial/               # TutorialManager & 3D waypoint indicator
│   └── ui/                     # MainMenu, HUD, settings, leaderboard & dossier UI
└── assets/                     # 3D models, textures, shaders, fonts, audio & UI
```

---

## 👥 Contributors

- **Sebastian Kahrd D. Viriña (`air`)** — [@Airless-KV](https://github.com/Airless-KV)
- **Anjilyn A. Ferrer (`anjivv`)** — [@cquakerrowd-xx](https://github.com/cquakerrowd-xx)
- **Robin Andrew D. Velasco (`rbn-wq`)** — [@rbn-wq](https://github.com/rbn-wq)

---

## 🎓 Academic Background & Documentation

**Open Chamber** was developed as an academic project for **Laguna State Polytechnic University (LSPU) — College of Computer Studies (BS Computer Science - 2B)**. It was created to demonstrate **Object-Oriented Programming (OOP)**, **Data Structures & Algorithms (DSA)**, **Relational Database Design** (3NF SQLite schema with ACID transactions), and **3D game development** in **Godot 4.7 (.NET / C#)**.

### Group Members (Proponents)

- **Khurt Zairhon S. Crusim**
- **Anjilyn A. Ferrer**
- **Robin Andrew D. Velasco**
- **Sebastian Kahrd D. Viriña**

### Documentation

<p>
  <a href="https://drive.google.com/file/d/1EJacOFoo_8pP0niFLIq5-wUdGnx_GICr/view?usp=drivesdk"><img src="https://img.shields.io/badge/OOP%20%26%20Database%20Documentation-4285F4?style=for-the-badge&logo=googledocs&logoColor=white" alt="OOP &amp; Database Documentation"></a>
  <a href="https://drive.google.com/file/d/1WuMsgNdcML6CqNgpHBauKqBPsVhqD3Zl/view?usp=drivesdk"><img src="https://img.shields.io/badge/DSA%20Documentation-4285F4?style=for-the-badge&logo=googledocs&logoColor=white" alt="DSA Documentation"></a>
  <a href="https://drive.google.com/file/d/1ehuLRPthsakxMwQVVj89b0MgYYqvIf2p/view?usp=drivesdk"><img src="https://img.shields.io/badge/User%20Manual-4285F4?style=for-the-badge&logo=googledocs&logoColor=white" alt="User Manual"></a>
</p>

---

## 📄 License

Licensed under the [MIT License](LICENSE).
