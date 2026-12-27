<div align="center">

# 🌌 ADH Suite

### **All Distro Hardware**

*Four native Linux utilities built with PyQt6.*  
*Zero background daemons. Zero telemetry. 100% explicit user control.*

<br />

![Platform](https://img.shields.io/badge/Platform-Linux-1793D1?style=for-the-badge&logo=linux&logoColor=white)
![UI](https://img.shields.io/badge/UI-PyQt6-41CD52?style=for-the-badge&logo=qt&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Telemetry](https://img.shields.io/badge/Telemetry-Zero-success?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

<br />

[The Suite](#-the-suite) • [Why ADH](#-why-adh-suite) • [Quick Install](#-quick-install) • [Usage](#-usage) • [Layout](#-repository-layout) • [Security](#-security--transparency)

</div>

---

> [!TIP]
> **One toolbox, no bloat.** Every utility in ADH Suite launches on demand, respects your system, and stays out of your way when closed — no resident services, no hidden network calls, no clutter.

<!--
💡 Optional showcase: drop screenshots into docs/ and uncomment this block!
<div align="center">
  <img src="docs/adhinfo.png" alt="ADHinfo" width="48%" />
  <img src="docs/adhdisk.png" alt="ADHdisk" width="48%" />
</div>
-->

## ✨ Why ADH Suite?

- **No background daemons** — tools only run while you are using them.
- **No telemetry or hidden requests** — zero background network calls.
- **Native PyQt6 interface** — lightweight desktop experience across major Linux distributions.
- **Explicit user control** — safe inspection first, with protection around critical system actions.

---

## 🧰 The Suite

| Utility | Version | Focus | Standout Feature |
| :--- | :---: | :--- | :--- |
| **ADHinfo** | `v5.2` | Hardware Monitor | Real-time CPU/GPU/RAM telemetry + horizontal Overlay bar |
| **ADHdisk** | `v1.3.0` | Storage Health & Speed | S.M.A.R.T. monitoring + Classic Matrix benchmark (`fio` / Python) |
| **ADHcleaner** | `v1.1.1` | Cleanup & Uninstall | Multi-manager uninstall, **Deep Delete** leftover removal & package protection |
| **ADHplayer** | `v1.4` | Media Player | `mpv` / `libVLC` / `QtMultimedia` backends, custom subtitles, 6 languages |

<details>
<summary><b>📊 ADHinfo (v5.2)</b> — Real-time hardware monitor & overlay</summary>
<br />

- Tracks **CPU**, **GPU** (Intel / AMD / NVIDIA), and **RAM** in real time.
- Displays **temperatures**, **clocks**, and **power draw (W)**.
- Includes a **horizontal Overlay bar** for quick on-screen glances.
- Entry point: `adhinfo/start.sh` or `adhinfo/install_desktop.sh`.

</details>

<details>
<summary><b>💾 ADHdisk (v1.3.0)</b> — Drive health & benchmark</summary>
<br />

- Monitors **SSD, HDD, NVMe, and USB** drives.
- Reads **S.M.A.R.T.** health data, **temperature**, and **TBW**.
- Features a **Classic Matrix speed test** powered by `fio` or native Python fallback.
- Entry point: `adhdisk/install.sh` or `python3 adhdisk/adhdisk.py`.

</details>

<details>
<summary><b>🧹 ADHcleaner (v1.1.1)</b> — Universal uninstaller & safe cleaner</summary>
<br />

- Unified cleanup and uninstall across **pacman / AUR**, **apt**, **dnf**, **zypper**, **Flatpak**, **Snap**, and **AppImage**.
- Uses **Polkit batching** to minimize repeated password prompts.
- Built-in **critical package protection** to help prevent accidental removal of essential system packages.
- **Deep Delete** tab: pick files or folders (or type the name of an already removed app) and review what they left behind in your home folder: launchers, shortcuts, thumbnails, config and cache folders.
- **Leftover scan after uninstall**, run automatically when an uninstall succeeds.
- Deep Delete moves items to the **Trash**; guesses based only on a matching name stay **unchecked** until you approve them.
- Entry point: `adhcleaner/start.sh`, `adhcleaner/install.sh`, or build an AppImage with `adhcleaner/build_appimage.sh`.

</details>

<details>
<summary><b>🎬 ADHplayer (v1.4)</b> — Lightweight multi-backend media player</summary>
<br />

- Supports **`mpv`** (recommended), **`libVLC`**, and **`QtMultimedia`** backends.
- Customizable **subtitles** (visibility, size, position, and color).
- Playback controls including **stream resolution limit**, **zoom**, **aspect ratio**, **deinterlace**, **video EQ**, and **hardware acceleration**.
- Optional **`yt-dlp`** support for online streams.
- Localized in **6 languages**.
- Entry point: `ADHplayer/start.sh`, `ADHplayer/install_desktop.sh` (`uninstall_desktop.sh` included).

</details>

---

## 📦 Quick Install

Core requirement for every utility: **Python 3** + **PyQt6**.  
For **ADHplayer**, `mpv` is recommended, with `yt-dlp` optional for online streams and `vlc` available as an alternative backend.

<details open>
<summary><b>Arch / CachyOS / Manjaro</b></summary>

```bash
sudo pacman -S python-pyqt6 smartmontools fio mpv yt-dlp
```

</details>

<details>
<summary><b>Fedora</b></summary>

```bash
sudo dnf install python3-pyqt6 smartmontools fio mpv yt-dlp
```

</details>

<details>
<summary><b>Ubuntu / Debian / Mint / Pop!_OS</b></summary>

```bash
sudo apt install python3-pyqt6 smartmontools fio mpv yt-dlp
```

</details>

---

## 🚀 Usage

1. Clone the repository:
   ```bash
   git clone https://github.com/geoidUL/<repo-name>.git
   cd <repo-name>
   ```
2. Open the directory of the tool you want to use:
   - `adhinfo/` → run `start.sh`, `install_desktop.sh`, or `adhinfo.py`
   - `adhdisk/` → run `install.sh` or `adhdisk.py`
   - `adhcleaner/` → run `start.sh`, `install.sh`, `build_appimage.sh`, or `adhcleaner.py`
   - `ADHplayer/` → run `start.sh`, `install_desktop.sh`, or `adhplayer.py`

> [!NOTE]
> Swap `<repo-name>` above with the actual GitHub repository slug before publishing.

---

## 🗂️ Repository Layout

```text
.
├── adhinfo/        # Real-time hardware monitor (source & assets)
├── adhdisk/        # Drive health & Classic Matrix speed test (source & assets)
├── adhcleaner/     # Universal uninstaller & safe cleaner (source & assets)
├── ADHplayer/      # Multi-backend media player (source, tests & assets)
├── LICENSE         # MIT License
├── .gitignore
└── SECURITY.md     # Security notes & transparency details
```

---

## 🛡️ Security & Transparency

- **Zero telemetry** and **no background network calls**.
- No hidden services running outside the active app window.
- Read [SECURITY.md](SECURITY.md) for full details.

---

## 📄 License

Distributed under the **MIT License**. See [LICENSE](LICENSE) for details.

<div align="center">
<sub>Made for Linux users who like knowing what runs on their machine.</sub>
</div>
