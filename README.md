# Starfield‑Trainer

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0891b2?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-1d4ed8?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-7c3aed?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-db2777?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-4f46e5?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a>
</div>

---

## Overview

**Starfield‑Trainer** is a fully open‑source, community‑driven utility designed to give players of *Starfield* fine‑grained, real‑time control over a wide variety of in‑game parameters. The project is written in modern C++ and leverages the latest Windows APIs to interact safely with the game process, offering a clean and extensible interface for both casual gamers and developers who wish to experiment with the underlying mechanics.

The repository contains the full source code, build scripts, configuration templates, and comprehensive documentation. All contributions are welcomed under the permissive MIT license, and the codebase follows strict coding standards to ensure maintainability, readability, and security.

Whether you want to adjust resource quantities, toggle gameplay modifiers, or simply explore the game world with additional convenience features, **Starfield‑Trainer** provides a reliable and user‑friendly solution that integrates seamlessly with the official game client.

---

## Key Features

- **Dynamic Parameter Adjustment**
 - Modify ship fuel, credits, inventory capacity, and other core resources while the game is running.
 - Changes are applied instantly without requiring a restart or reload of the save file.

- **Modular Architecture**
 - Each tweak is implemented as an independent module that can be enabled or disabled at runtime.
 - New modules can be added by extending the well‑documented `ITrainerModule` interface.

- **Safe Process Interaction**
 - Utilises Windows’ `ReadProcessMemory` / `WriteProcessMemory` in a controlled manner, with built‑in validation to avoid corrupting the game state.
 - Includes a watchdog that detects unexpected changes and automatically reverts them if needed.

- **Graphical User Interface (GUI)**
 - Built with Dear ImGui, the UI is lightweight, responsive, and fully customizable.
 - Supports hot‑key bindings, theming, and multi‑monitor layouts.

- **Configuration‑Driven**
 - All settings are stored in human‑readable JSON files, allowing users to script complex scenarios or share presets.
 - The `config/` directory contains example files for common use cases.

- **Extensive Logging & Diagnostics**
 - Detailed log files (`logs/`) capture every operation, error, and warning, facilitating rapid troubleshooting.
 - A built‑in diagnostics panel visualizes memory addresses, value ranges, and update frequencies.

- **Cross‑Version Compatibility**
 - Detects the version of the game executable at launch and loads the appropriate memory layout automatically.
 - Supports both the Steam and Microsoft Store editions of *Starfield*.

- **Open‑Source & Community Focused**
 - Licensed under MIT, enabling anyone to fork, modify, or redistribute the code.
 - A dedicated Discord server and GitHub Discussions forum provide support, feature requests, and collaboration opportunities.

---

## Configuration

All runtime options are defined in JSON files located in the `config/` folder. The primary configuration file is `trainer_config.json`. Below is a brief overview of its structure:

```json
{
 "general": {
    "enable_logging": true,
    "log_level": "info",
    "language": "en-US"
 },
 "ui": {
    "theme": "dark",
    "font_scale": 1.0,
    "hotkeys": {
      "toggle_trainer": "F12",
      "open_settings": "Ctrl+Shift+S"
    }
 },
 "modules": {
    "credits": {
      "enabled": true,
      "default_value": 1000000,
      "max_value": 999999999
    },
    "fuel": {
      "enabled": true,
      "default_value": 5000,
      "max_value": 99999
    },
    "inventory_capacity": {
      "enabled": false,
      "default_value": 200,
      "max_value": 1000
    }
 }
}
```

### Editing the Configuration

1. **Open the file** with any plain‑text editor (e.g., VS Code, Notepad++).
2. **Modify values** according to the desired behaviour. Numerical fields accept only integers; boolean fields accept `true` or `false`.
3. **Save** the file and restart the trainer for changes to take effect.

### Advanced Options

- **`memory_overrides`** – Allows you to specify custom address offsets for experimental builds.
- **`profile_presets`** – Store multiple named configurations and switch between them from the UI without editing JSON manually.

All configuration keys are validated at startup; any malformed entry will be reported in the log with a clear error message.

---

## Usage Steps

### 1. Prerequisites

- Windows 10 (1809) or later – the trainer relies on modern Windows APIs.
- A legal copy of *Starfield* installed via Steam or Microsoft Store.
- Visual Studio 2022 (or later) with the “Desktop development with C++” workload, **or** the pre‑compiled binaries provided in the `release/` folder.

### 2. Building from Source (Optional)

```bash
# Clone the repository
git clone https://github.com/yourusername/Starfield-Trainer.git
cd Starfield-Trainer

# Initialize submodules (Dear ImGui, JSON for Modern C++)
git submodule update --init --recursive

# Create a build directory
mkdir build && cd build

# Configure the project with CMake
cmake .. -DCMAKE_BUILD_TYPE=Release

# Build the solution
cmake --build . --config Release
```

The resulting executable will be placed in `build/Release/StarfieldTrainer.exe`.

### 3. Launching the Trainer

1. **Start *Starfield*** and let the main menu load completely.
2. **Run `StarfieldTrainer.exe`** as an administrator (required for memory access).
3. The trainer UI will appear on top of the game window. Press the hot‑key defined in `trainer_config.json` (default **F12**) to toggle visibility.

### 4. Adjusting Values

- Navigate to the **Modules** tab.
- Locate the parameter you wish to change (e.g., *Credits*).
- Use the slider or type a specific number into the input box.
- Press **Enter** or click **Apply** to write the new value into the game’s memory.

All changes are reflected instantly; you can verify them by checking the HUD or the in‑game menus.

### 5. Saving Presets

- Click the **Presets** button in the top‑right corner.
- Choose **Save Current** and give the preset a meaningful name (e.g., “Exploration‑Mode”).
- Later, you can load this preset with a single click, restoring all previously adjusted values.

---

## Troubleshooting

| Symptom | Possible Cause | Solution |
|---------|----------------|----------|
| Trainer fails to attach to the game process. | Not running as administrator. | Right‑click `StarfieldTrainer.exe` → **Run as administrator**. |
| UI does not appear over the game. | UI hidden or disabled in configuration. | Open `trainer_config.json` → ensure `"ui": { "enabled": true }`. |
| Values revert after a few seconds. | Watchdog detected an unexpected change. | Verify that the selected module is compatible with your game version; update the `memory_overrides` if you are on a newer patch. |
| Log file shows “Invalid memory address”. | Game executable version mismatch. | Run the trainer’s **Version Detector** (found under **Tools → Detect Version**) and let it download the matching layout file. |
| Application crashes on startup. | Missing Visual C++ Redistributable. | Install the latest **Microsoft Visual C++ 2015‑2022 Redistributable** from the official Microsoft website. |
| Hot‑key does not work. | Conflict with another program. | Edit the `hotkeys` section in `trainer_config.json` to use a different key combination. |
| UI scaling looks incorrect on high‑DPI monitors. | DPI awareness not set. | Add `"dpi_aware": true` to the `ui` section and restart the trainer. |

If none of the above resolves the issue, consult the **logs** (`logs/trainer.log`). The file contains timestamps, error codes, and stack traces that are invaluable for diagnosing deeper problems.

---
