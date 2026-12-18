# Edgar Rhythm V2

![Version](https://img.shields.io/badge/Version-V2-10b981?style=flat-square)
![UI](https://img.shields.io/badge/UI-VisionOSLib-38bdf8?style=flat-square)
![Status](https://img.shields.io/badge/Status-Live-22c55e?style=flat-square)

A humanized Roblox rhythm AutoPlay script built with a **VisionOSLib** glassmorphism interface, Dynamic Island status pill, live session tracking, and background engine re-hooking.

---

## Loadstring

```lua
loadstring(game:HttpGet("[https://raw.githubusercontent.com/Edgarr1804/EdgarRhytm/refs/heads/main/RhytmMain](https://raw.githubusercontent.com/Edgarr1804/EdgarRhytm/refs/heads/main/RhytmMain)"))()
```

---

## Features

* **VisionOS Glass UI:** Clean floating window with a Dynamic Island pill (`LIVE • XX%`), customizable Accent Color (`emerald`, `blue`, `cyan`, `rose`), Glass Preset (`clear`, `balanced`, `deep`), and Dock Position (`top`, `left`).
* **3x2 Quick Preset Grid:** Switch between 6 accuracy profiles on the fly with bell-curve timing distribution.
* **Live Session Monitor:** Real-time song progress bar (`%`), active instrument tag, and live `Hits`, `Skip`, `Miss`, and `Left` counters.
* **Timing Calibration:** Adjust Global Timing Offset (`-80ms` to `+80ms`), Late Grace Window (`100ms` to `350ms`), and toggle Humanize Hold Release.
* **Zero-Stutter Auto Re-hook:** Background engine scanner runs off `RenderStepped` to avoid frame drops between songs, with a toggle in Settings and a manual re-hook button.
* **Live Changelog Tab:** Automatically syncs patch notes directly from the repository's [Changelog](./Changelog).

---

## Accuracy Presets

| Preset | Target Accuracy | Behavior |
| :--- | :--- | :--- |
| **OK** | `~70%` | Casual human play with frequent Greats/Goods and ~20% skips |
| **Normal** | `~85%` | Balanced default preset with natural timing spread |
| **Good** | `~92%` | High accuracy with occasional early/late hits |
| **Pro** | `~98%` | Tight timing with rare misses (~1%) |
| **HumanFC** | `99% FC` | Full Combo profile with realistic human variance (0% miss) |
| **Perfect** | `100% FC` | Centered Perfect hits with minimal variance |

---

## Default Keybinds

| Action | Default Key | Configurable In |
| :--- | :--- | :--- |
| Toggle UI | `End` | Settings > UI Toggle Key |
| Toggle AutoPlay | `F2` | Settings > AutoPlay Hotkey |

---

## Changelog

See the latest updates in [Changelog](./Changelog) or inside the **Changelog** tab in-game.

---

## Author & Contact

Created by **Edgarr1804**
* Discord: [Profile](https://discord.com/users/640119921392746502)
