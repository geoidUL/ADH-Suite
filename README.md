# ADH Suite — All Distro Hardware

Native Linux utilities (PyQt6) designed without background daemons, telemetry, or unnecessary complexity, focusing on safe inspection and explicit user control.

## Included Projects

- **ADHinfo (v5.2)** — Real-time hardware monitor (CPU, Intel/AMD/NVIDIA GPU, RAM, temperatures, clocks, power draw in W) with a horizontal Overlay bar.
- **ADHdisk (v1.3.0)** — SSD/HDD/NVMe/USB health monitor (S.M.A.R.T., temperature, TBW) and Classic Matrix speed test (`fio` or native Python).
- **ADHcleaner (v1.0.2)** — Universal uninstaller and safe system cleaner (pacman/AUR, apt, dnf, zypper, Flatpak, Snap, AppImage) with Polkit batching and critical package protection.
- **ADHplayer (v1.4)** — Lightweight media player supporting `mpv`, `libVLC`, and `QtMultimedia` backends, with customizable subtitles (visibility, size, position, color), stream resolution limit, zoom, aspect ratio, deinterlace, video EQ, hardware acceleration, and 6 languages.

## Repository Layout

```text
.
├── adhinfo/        # ADHinfo source and assets
├── adhdisk/        # ADHdisk source and assets
├── adhcleaner/     # ADHcleaner source and assets
├── ADHplayer/      # ADHplayer source and assets
├── LICENSE
├── .gitignore
└── SECURITY.md
```

## Requirements & Quick Install

Core requirement for all utilities: **Python 3** + **PyQt6**.

For **ADHplayer**, `mpv` is recommended (with optional `yt-dlp` for online streams or `vlc` as an alternative backend).

### Arch / CachyOS / Manjaro
```bash
sudo pacman -S python-pyqt6 smartmontools fio mpv yt-dlp
```

### Fedora
```bash
sudo dnf install python3-pyqt6 smartmontools fio mpv yt-dlp
```

### Ubuntu / Debian / Mint / Pop!_OS
```bash
sudo apt install python3-pyqt6 smartmontools fio mpv yt-dlp
```

## Usage

Open the target utility directory (`adhinfo/`, `adhdisk/`, `adhcleaner/`, or `ADHplayer/`), follow `start.sh` / `install.sh` / `install_desktop.sh` where applicable, or run the main Python script.

## Security & Transparency

- No telemetry or background network calls.
- See [SECURITY.md](SECURITY.md) for details.

## License

Licensed under the MIT License. See [LICENSE](LICENSE).