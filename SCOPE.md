# Scope

This document defines the boundaries of the Pickle OS project. It serves as a reference for contributors, users, and anyone evaluating the distribution to understand what Pickle OS aims to be and, equally important, what it does not.

---

## What Pickle OS Is

- **A lightweight Linux desktop distribution.** Pickle OS is a desktop-oriented operating system built for everyday use on modest hardware.
- **Built on Armbian (Debian) with XFCE.** The system inherits the stability of Debian and pairs it with the XFCE desktop environment for a fast, familiar interface.
- **Designed for 1GB RAM devices.** The target idle memory usage is 350-500MB, making it suitable for low-resource machines, older laptops, and single-board computers.
- **Privacy-first.** There is no telemetry, no data collection, and no invasive advertising. The user's data belongs to the user.
- **Community-driven.** Pickle OS is open source under the GPLv3 license. Public contributions are welcome via pull requests on [GitHub](https://github.com/Brickle-Pickle/Pickle-OS-Ultimate-Edition).
- **Dual platform.** The same experience is delivered on PC/laptop/VM (x86_64) and on GPIO boards such as BTT Pi and Raspberry Pi 4/5 (ARM64).
- **Modular IoT system.** On supported GPIO boards, Pickle OS provides a unique hardware module system for IoT devices and peripherals.
- **Minimal bloat.** The distribution ships with few integrated applications, and all of them are removable. Nothing is forced on the user.
- **Versioned releases.** Updates are distributed through three channels: Stable, Beta, and Snapshot.

## What Pickle OS Is NOT

- **Not a gaming operating system.** There is no bundled Wine, Proton, or GPU optimization layer. Users can install gaming tools manually, but gaming is not a project goal.
- **Not a professional workstation.** Pickle OS does not ship with office suites, video editing software, or heavy IDEs. It is a lightweight desktop, not a productivity powerhouse.
- **Not a server distribution.** The project targets desktop and IoT use cases. Server workloads are outside the scope.
- **Not a mobile operating system.** Pickle OS runs on PCs, laptops, VMs, and GPIO boards. Phones and tablets are not supported.
- **Not a replacement for enterprise Linux distributions.** There is no enterprise support, no compliance certification, and no large-scale deployment tooling.
- **Not designed for multi-monitor setups initially.** Multi-monitor support may come in the future, but it is not a priority during early development.
- **Not a ricing distribution.** Some personalization options are available, but extreme visual customization is not a design goal.

## Design Principles

| Principle | Description |
|---|---|
| **Stability over novelty** | Proven, reliable software is preferred over cutting-edge packages. |
| **Privacy by default** | No opt-out required. Privacy is the default state, not an option. |
| **Simplicity over feature count** | A focused set of well-integrated features beats a long list of half-finished ones. |
| **Performance on modest hardware** | Every decision is evaluated against the 1GB RAM target. |
| **User-friendly and intuitive** | The system should be approachable for users of all experience levels. |
| **Open and transparent development** | Decisions, roadmaps, and discussions happen in public. |

## Target Audience

- **Lightweight desktop users.** People who want a simple, private, and fast desktop operating system without unnecessary overhead.
- **Makers and hobbyists.** Users working with single-board computers and GPIO peripherals who need an OS with built-in IoT module support.
- **Privacy-conscious users.** Anyone who is tired of bloatware, telemetry, and data collection baked into their operating system.
- **Community contributors.** Developers, testers, writers, and designers who want to participate in building an open source OS project from the ground up.

---

> For more information, visit [pickle-os.bricklepickle.com](https://pickle-os.bricklepickle.com) or explore the repository on [GitHub](https://github.com/Brickle-Pickle/Pickle-OS-Ultimate-Edition).
