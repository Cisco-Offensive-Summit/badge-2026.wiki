# Offensive Summit Badge 2026

Custom **ESP32-S3** conference badge firmware, built on CircuitPython. The badge talks to the Offensive Summit badge server over WiFi for registration, app downloads, schedule, leaderboards, and RPG combat.

> **Where docs live:** this wiki holds *orientation and task guides*. Deep technical references live in [`docs/`](https://github.com/Cisco-Offensive-Summit/badge-2026/tree/main/docs) next to the code they describe, so they stay accurate. Links below point there — see [Documentation Map](#documentation-map).

## I want to…

| Goal | Go here |
|---|---|
| Get a badge booting from scratch | [Getting Started](Getting-Started) |
| Build the firmware image | [Building Firmware](Building-Firmware) |
| Know what's on the badge | [Apps](Apps) |
| Debug a dead badge or a broken EPD | [Hardware Troubleshooting](Hardware-Troubleshooting) |
| Look up a part, net, or the schematic | [Hardware](Hardware) |
| Write my own app | [Writing Your First App](Writing-Your-First-App) |
| Look up an app API in detail | [App Development](https://github.com/Cisco-Offensive-Summit/badge-2026/blob/main/docs/APP_DEVELOPMENT.md) |
| Understand the hardware/software design | [Badge Architecture](https://github.com/Cisco-Offensive-Summit/badge-2026/blob/main/docs/BADGE_ARCHITECTURE.md) |
| Call the server | [Server API](Server-API) |

## Hardware at a glance

| Component | Specification |
|---|---|
| Module | ESP32-S3-WROOM-1-N16R8 |
| MCU | ESP32-S3, dual-core Xtensa LX7 @ 240 MHz |
| Flash / PSRAM | 16 MB / 8 MB |
| LCD | 128×128 ST7735R TFT, color, auto-refresh |
| E-Ink | 264×176 Pervasive Displays E2271KS0C1 2.71", monochrome, manual refresh |
| Buttons | 4 tactile (S4–S7), active-low |
| LEDs | 4× WS2812 NeoPixels (GPIO5) |
| I2C | 5× STEMMA QT (SCL 3 / SDA 4) |
| Wireless | WiFi 2.4 GHz + ESP-NOW |
| USB | Programming + serial console |

Both displays share one SPI bus (MOSI GPIO11, CLK GPIO12) with separate CS/DC/RST. Full pin map, schematic, and BOM: **[Hardware](Hardware)**.

Hand-soldering a badge? See [Hardware Troubleshooting](Hardware-Troubleshooting) — the `S1` power switch and the fragile `R10` resistor account for most bring-up failures.

## Buttons

| Button | GPIO | Role in launcher |
|---|---|---|
| S4 | 17 | Next app |
| S5 | 16 | — |
| S6 | 15 | Exit / reset to launcher |
| S7 | 7 | Launch selected app |

Boot combos (held during reboot, handled in [`boot.py`](https://github.com/Cisco-Offensive-Summit/badge-2026/blob/main/src/boot.py)):

| Combination | Action |
|---|---|
| S7 + S4 | Enter safe mode |
| S7 + S6 | OTA firmware update |

## Repository layout

```
firmware/offsummit_2026/   CircuitPython board definition (source of truth)
src/                       Badge code, copied to CIRCUITPY
├── boot.py                Safe mode, OTA, provisioning
├── code.py                Entry point → launcher
├── secrets.py             WiFi creds, server URL, UNIQUE_ID
├── badge/                 Hardware abstraction (screens, buttons, wifi, …)
├── apps/                  Badge applications
├── lib/                   Libraries frozen into firmware
├── font/  img/            Fonts and system images
docker/                    Build container
docs/                      Technical reference docs
```

## Documentation Map

Canonical technical docs, all in the main repo:

- **[BADGE_ARCHITECTURE.md](https://github.com/Cisco-Offensive-Summit/badge-2026/blob/main/docs/BADGE_ARCHITECTURE.md)** — hardware + software architecture, pin map, boot sequence
- **[APP_DEVELOPMENT.md](https://github.com/Cisco-Offensive-Summit/badge-2026/blob/main/docs/APP_DEVELOPMENT.md)** — how to write badge apps
- **[BADGE_MODULES.md](https://github.com/Cisco-Offensive-Summit/badge-2026/blob/main/docs/BADGE_MODULES.md)** — API reference for every `src/badge/` module
- **[LIB_MODULES.md](https://github.com/Cisco-Offensive-Summit/badge-2026/blob/main/docs/LIB_MODULES.md)** — API reference for non-Adafruit `src/lib/` modules
- **[AGENTS.md](https://github.com/Cisco-Offensive-Summit/badge-2026/blob/main/AGENTS.md)** — guide for AI agents; **must stay in the repo root** (tooling reads it from the working tree)

## Contact

- **Primary developer:** phimckni
- **Server repository:** badge-website
