<h1 align="center">ziro-caelestia</h1>

<div align="center">

A customized Quickshell desktop shell for **Arch Linux + Hyprland**, built on top of [cykler01/cykler-caelestia](https://github.com) and [caelestia-dots/shell](https://github.com).

![GitHub last commit](https://shields.io)
![GitHub issues](https://shields.io)
![GitHub repo size](https://shields.io)
![GitHub license](https://shields.io)

</div>

---

## Overview

`ziro-caelestia` is a personal desktop shell fork tailored for daily Arch Linux + Hyprland workflows, featuring custom improvements for screenshot handling, audio visualization, screen-aware configs, and Nix/Arch build hygiene.

## Highlights in `ziro-caelestia`

- **Screenshots:** Configurable save paths and queued auto-save pipeline (*Nexus → Services → Screenshots*).
- **Visualizer:** Renamed and unified *Floor equalizer* into **Visualizer** (*Nexus → Panels → Visualizer*).
- **Runtime & Stability:** Screen-aware token bindings for clean Quickshell startups and fixed multi-backend lyrics (`lyrics.cpp`).
- **Installation & Build:** Arch Linux installer script, CMake/Ninja build support, and Nix Flake integration.

## Installation & Usage

```sh
git clone https://github.com/Zirosaur/ziro-caelestia.git
cd ziro-caelestia
./install.sh
caelestia shell -d
```

For full documentation, configuration options, and upstream credits, please refer to the repository files.
