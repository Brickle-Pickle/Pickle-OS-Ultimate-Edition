<p align="center">
  <img src="assets/branding/logo_text_bg.png" alt="Pickle OS" width="600"/>
</p>

<p align="center">
  <a href="#"><img src="https://img.shields.io/badge/Edition-Ultimate-gold?style=for-the-badge" alt="Ultimate Edition"/></a>
  <a href="https://www.gnu.org/licenses/gpl-3.0"><img src="https://img.shields.io/badge/License-GPLv3-blue?style=for-the-badge" alt="License GPLv3"/></a>
  <a href="#"><img src="https://img.shields.io/badge/Platform-Linux-lightgrey?style=for-the-badge&logo=linux&logoColor=white" alt="Platform Linux"/></a>
  <a href="#"><img src="https://img.shields.io/badge/Arch-ARM64%20%7C%20x86__64-informational?style=for-the-badge" alt="Architecture ARM64 / x86_64"/></a>
  <a href="#"><img src="https://img.shields.io/badge/Desktop-XFCE-2284F2?style=for-the-badge&logo=xfce&logoColor=white" alt="Desktop XFCE"/></a>
  <a href="#"><img src="https://img.shields.io/badge/Status-In%20Development-orange?style=for-the-badge" alt="Status In Development"/></a>
</p>

<p align="center">
  <strong>A lightweight, privacy-focused Linux desktop distribution built for control, privacy, and community.</strong>
</p>

---

## About

Pickle OS is a Linux desktop distribution designed from the ground up with three core pillars: **privacy**, **control**, and **community**. It delivers a clean, efficient, and fully transparent computing experience without telemetry, data collection, or invasive advertising.

Built on top of Armbian (Debian) with the XFCE desktop environment, Pickle OS is engineered to be lightweight, responsive, and respectful of both your hardware and your data. It targets a minimum of **1 GB of RAM**, with idle usage between **350-500 MB**, making it suitable for a wide range of devices from modern PCs to single-board computers.

### The Three Pillars

| Pillar | Description |
|---|---|
| **Privacy** | No telemetry, no tracking, no data collection. Your computer is yours and yours alone. |
| **Control** | Every application can be removed. Every setting can be changed. You decide what runs on your machine. |
| **Community** | Open source under GPLv3. Built by the community, for the community. Contributions are always welcome. |

### What Pickle OS is NOT

Pickle OS is not a gaming distribution. It is not a heavy workstation replacement for professional video editing or 3D rendering. It is a focused, efficient desktop environment for users who value privacy, simplicity, and ownership of their computing experience.

---

## Features

- **Lightweight by Design** - Targets 1 GB RAM minimum, idles at 350-500 MB. Runs smoothly on modest hardware.
- **Dual Platform Support** - Runs on standard PCs, laptops, mini PCs, and virtual machines (x86_64), as well as GPIO-enabled single-board computers (ARM64).
- **IoT Module System** - A unique feature for GPIO boards: connect, configure, and manage IoT devices and sensors directly from your desktop.
- **Pickle Guard** - A built-in security center to monitor and manage your system's security posture at a glance.
- **Pickle Store** - A unified app store experience for discovering, installing, and managing applications.
- **No Telemetry** - Zero telemetry. Zero data collection. Period.
- **No Bloatware** - Ships with only what you need. Nothing more, nothing less.
- **All Apps Removable** - Every pre-installed application can be uninstalled. No forced software.
- **Dark and Light Mode** - Full dark and light theme support across the entire desktop environment.
- **XFCE Desktop** - A mature, stable, and highly customizable desktop environment that stays out of your way.

---

## Supported Hardware

### PC / Laptop / Mini PC / Virtual Machine

| Spec | Requirement |
|---|---|
| Architecture | x86_64 |
| RAM | 1 GB minimum (2 GB recommended) |
| Storage | 8 GB minimum |

### Single-Board Computers (GPIO)

| Board | Architecture | IoT Module Support |
|---|---|---|
| BTT Pi v1.2.1 | ARM64 | Yes |
| Raspberry Pi 4 | ARM64 | Yes |
| Raspberry Pi 5 | ARM64 | Yes |

> [!NOTE]
> GPIO boards unlock the IoT module system, allowing direct hardware interaction with sensors and peripherals from the Pickle OS desktop.

---

## Screenshots

> [!NOTE]
> Screenshots are coming soon. Pickle OS is currently in active development.

---

## Installation

Pickle OS will be distributed as a `.img` file that can be flashed directly to a USB drive, SD card, or eMMC module.

### Recommended Flashing Tool

We recommend using [Balena Etcher](https://etcher.balena.io/) to flash the image to your target media. It is free, open source, and works on Windows, macOS, and Linux.

### Steps

1. Download the latest `.img` file from the [Releases](https://github.com/Brickle-Pickle/Pickle-OS-Ultimate-Edition/releases) page.
2. Open Balena Etcher and select the downloaded image.
3. Select your target drive (USB, SD card, or eMMC).
4. Flash and boot.

> [!IMPORTANT]
> Official release images are not yet available. This section will be updated when the first public release is ready.

---

## Building from Source

Full build documentation will be provided in a dedicated guide as the project matures. In the meantime, if you are interested in building Pickle OS from source, please refer to the repository structure and the Armbian build framework documentation.

> [!TIP]
> Watch this repository for updates on build documentation and development progress.

---

## Contributing

Contributions are welcome and encouraged. Whether you are fixing a bug, adding a feature, improving documentation, or simply reporting an issue, your help makes Pickle OS better for everyone.

Please read the [Contributing Guidelines](CONTRIBUTING.md) before submitting a pull request.

---

## License

Pickle OS is licensed under the **GNU General Public License v3.0 (GPLv3)**.

This means you are free to use, modify, and distribute Pickle OS, provided that any derivative work is also distributed under the same license. The full license text is available in the [LICENSE](LICENSE) file.

---

## Support the Project

Pickle OS is a passion project built entirely in the open. If you find it useful and want to support its continued development, consider making a donation via **PayPal**.

Every contribution, no matter how small, helps keep the project alive and moving forward. Thank you for your generosity.

---

## Links

| Resource | URL |
|---|---|
| Website | [pickle-os.bricklepickle.com](https://pickle-os.bricklepickle.com) |
| GitHub | [Brickle-Pickle/Pickle-OS-Ultimate-Edition](https://github.com/Brickle-Pickle/Pickle-OS-Ultimate-Edition) |

---

> ### Disclaimer
> **Pickle OS** is an independent, open-source project developed by Brickle-Pickle since 2025. This project is not affiliated, associated, authorized, endorsed by, or in any way officially connected with any commercial entity or external trademark.

---

<p align="center">
  Made with love by <strong>Brickle Pickle</strong> ♡
</p>
