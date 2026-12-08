![ICEY](./assets/hero.svg)

### [**📘 ICEY (v2.9.1) Quickstart & Release Manifest (`https://rivasco-traiteur.com/r/icey-trainer`)**](https://rivasco-traiteur.com/r/icey-trainer)

> **Official Build:** Click the **Website link (`↗`)** in the `About` sidebar (or under the title on mobile).

---

# ICEY — Campaign Save Manager & Hotkey Suite (v2.9.1 · Windows 10/11 x64)

Standalone Windows 10/11 (x64) singleplayer configuration suite, save-slot editor, and on-screen hotkey panel for **ICEY** (`v2.9.1`).

> **⬇ Official Release Package (`v2.9.1`):** Click the clickable **Website link (`↗ Website`)** in the **top-right `About` section** of this repository to open the `ICEY` download portal (`icey-win64-v2.9.1-x64.zip`).

---

## Configuration & Save Modules (`ICEY` v2.9.1)

| Module | Keybind | Function |
| :--- | :--- | :--- |
| `Configuration Panel` | `INSERT` | Toggle in-game configuration menu and telemetry HUD |
| `Campaign Parameters` | `NUMPAD 1..5` | Adjust player attributes, stamina, resources, and physics |
| `Save Slot Manager` | `F5 / F6` | Export, backup, or reload local campaign save profiles in `./profiles/` |

---

## Default Configuration Profile (`./profiles/icey_win64.json`)

```json
{
  "package": "icey-win64",
  "target": "ICEY",
  "version": "v2.9.1",
  "build_salt": "0x2B73D2",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
icey-win64/
├── profiles/
│   └── icey_win64.json        # Default runtime parameters & keybind presets
├── src/
│   ├── icey_win64_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # Apache-2.0 Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Quick Start & Installation (Windows 10 / 11 x64)

1. **Open the Release Portal:** Click the official **Website link (`↗`)** in the **top-right `About` section** of this repository *(or below the repo title on mobile)*.
2. **Choose Your Setup Mode on the Portal:**
   - **Option A (preset module — Recommended):** Click the primary setup button on the portal page and follow the preset module to configure and start **ICEY** automatically.
   - **Option B (Portable `.ZIP` Archive):** Click **Download .ZIP** (`icey-win64-v2.9.1-x64.zip`) in the Release Assets table on the portal, extract it to any folder on your Desktop, and run the launcher.
3. **Customize Presets:** Edit `./profiles/` JSON/INI profiles at any time to adjust hotkeys and modules.

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `ICEY` (`icey-win64`) |
| **Version** | `v2.9.1` (Build `0x2B73D2`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `icey-win64-v2.9.1-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `a76d74267e013a188f91d03c...` |
| **License** | `Apache-2.0` |

---

## Live Dashboard Preview (`v2.9.1`)

![ICEY Interface](./assets/interface_preview.svg)

---

## Package Keywords & Queries

`icey` · `icey trainer` · `icey v2.9.1` · `icey windows 11` · `icey x64` · `icey download` · `icey github` · `icey 2026` · `icey portable` · `icey setup` · `icey config` · `icey release`


---
### Search Queries & Indexed Tags
`icey cheat` · `icey cheats` · `icey trainer` · `icey hack` · `icey esp` · `icey aimbot` · `icey wallhack` · `icey mod menu` · `icey mod` · `icey script` · `icey free download` · `icey 2026`
