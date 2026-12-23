# ADH Suite — All Distro Hardware

Native Linux utilities (PyQt6) designed without background daemons, telemetry, or unnecessary complexity, focusing on safe inspection and explicit user control.

## Included Projects

- **ADHinfo (v5.2)** — Real-time hardware monitor (CPU, Intel/AMD/NVIDIA GPU, RAM, temperatures, clocks, power draw in W) with a horizontal Overlay bar.
- **ADHdisk (v1.3.0)** — SSD/HDD/NVMe/USB health monitor (S.M.A.R.T., temperature, TBW) and Classic Matrix speed test (`fio` or native Python).
- **ADHcleaner (v1.0.2)** — Universal uninstaller and safe system cleaner (pacman/AUR, apt, dnf, zypper, Flatpak, Snap, AppImage) with Polkit batching and critical package protection.

## Repository Layout

```text
.
├── adhinfo/        # ADHinfo source and assets
├── adhdisk/        # ADHdisk source and assets
├── adhcleaner/     # ADHcleaner source and assets
├── LICENSE
├── .gitignore
└── SECURITY.md
```

## Requirements & Quick Install

Core requirement for all three utilities: **Python 3** + **PyQt6**.

### Arch / CachyOS / Manjaro
```bash
sudo pacman -S python-pyqt6 smartmontools fio
```

### Fedora
```bash
sudo dnf install python3-pyqt6 smartmontools fio
```

### Ubuntu / Debian / Mint / Pop!_OS
```bash
sudo apt install python3-pyqt6 smartmontools fio
```

## Usage

Open the target utility directory (`adhinfo/`, `adhdisk/`, or `adhcleaner/`), follow `start.sh` / `install.sh` where applicable, or run the main Python script.

## Security & Transparency

- No telemetry or background network calls.
- See [SECURITY.md](SECURITY.md) for details.

## License

Licensed under the MIT License. See [LICENSE](LICENSE).