# Getting Started

Taking a badge from blank hardware to a registered, working badge.

## 1. Flash the firmware

Get a `firmware.uf2` — either from a release or by following [Building Firmware](Building-Firmware).

**UF2 (preferred):** double-tap reset to enter the bootloader. The badge mounts as a USB drive; drag `firmware.uf2` onto it. It reboots automatically.

**BIN (fallback):** flash `firmware.bin` with `esptool`.

After flashing, the badge mounts as a **`CIRCUITPY`** drive.

## 2. Deploy the code

Copy the *contents* of [`src/`](https://github.com/Cisco-Offensive-Summit/badge-2026/tree/main/src) onto the `CIRCUITPY` drive — `boot.py` and `code.py` must land at the drive root, not inside a `src/` folder.

The badge auto-reloads on file change unless `autoreload` is disabled in code.

## 3. Configure secrets

Edit `secrets.py` on the drive with your WiFi network and server URL. `UNIQUE_ID` is populated automatically during provisioning — leave it alone.

Default server: `https://badger.becomingahacker.com/`

## 4. First boot (provisioning)

On first boot the badge will:

1. Connect to the WiFi network from `secrets.py`
2. POST its MAC address to `/badge/gen_token` to request a `UNIQUE_ID`
3. Display **"nobody"** on the E-Ink screen

"nobody" is expected — it means provisioning succeeded but no user account is linked yet.

> `/badge/gen_token` is **locked until the conference starts**. Provisioning will fail against a locked server; this is a server-side gate, not a badge fault.

## 5. Register to an account

1. Open the **Badge Registration** app — it renders a QR code on the LCD
2. Scan it with a phone to open the registration page
3. Create an account and enter the **6-character code** shown on the badge
4. The badge is now linked; the **Name Badge** app will show the real name

## 6. Drive the badge

| Button | Action |
|---|---|
| S4 | Next app in launcher |
| S7 | Launch selected app |
| S6 | Exit / reset back to launcher |

The LCD shows the launcher (icons + scrolling names). The E-Ink shows button labels and static info, and persists without power.

## Recovery

Held during reboot:

| Combination | Action |
|---|---|
| S7 + S4 | Safe mode — skips `code.py`, leaves the drive writable |
| S7 + S6 | OTA firmware update from the server |

Safe mode is the way out of a boot loop caused by bad code: enter it, fix or delete the offending file, reboot.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| No `CIRCUITPY` drive | Firmware not flashed, or data-only USB cable |
| Stuck at "nobody" | Not yet registered, or `gen_token` still locked server-side |
| WiFi never connects | Wrong creds in `secrets.py`; badge is 2.4 GHz only |
| Boot loop | Enter safe mode (S7+S4), then fix the last file you edited |
| Code edits do nothing | Files copied into a `src/` subfolder instead of the drive root |

Serial console over USB is the fastest way to see tracebacks.
