# Building Firmware

Firmware is built in a **Podman container** — no local ESP-IDF toolchain setup needed.

The board definition in [`firmware/offsummit_2026/`](https://github.com/Cisco-Offensive-Summit/badge-2026/tree/main/firmware/offsummit_2026) is the **source of truth**. It is copied into the `circuitpython` submodule at build time, so edit it there and never inside the submodule.

## Prerequisites

Podman at `/opt/podman/bin/podman`, and a started machine:

```bash
export PATH="/opt/podman/bin:$PATH"
podman machine list
podman machine start        # if not already running
```

Populate the CircuitPython submodule:

```bash
git submodule update --init --recursive
```

## Build the image

Only needed once, or after changes to `docker/`:

```bash
podman build -t badge-2026-builder -f docker/Dockerfile docker/
```

## Run the build

```bash
podman run --rm -v "$(pwd)":/work badge-2026-builder
```

## Output

```
build/build-offsummit_2026/
├── firmware.bin    ← flash via esptool  (the supported path)
└── firmware.uf2    ← byproduct, NOT usable on this badge
```

Verify:

```bash
ls -lh build/build-offsummit_2026/firmware.bin
```

> **`firmware.uf2` cannot be used on this badge.** `UF2_BOOTLOADER = 0` in the
> espressif port config, the 256 KB `uf2`/factory partition at `0x410000` is never
> written by this build, and requesting `microcontroller.RunMode.UF2` just reboots
> into CircuitPython without presenting a UF2 drive. Flash the `.bin` with esptool.

`firmware.bin` is a **merged image starting at `0x0`** (bootloader `0x0`, partition
table `0x8000`, otadata `0xe000`, app `0x10000`). It ends well before `user_fs`
at `0x450000`, so flashing it **preserves the CIRCUITPY filesystem**.

> After flashing, the badge needs a **physical reset (S2)**. esptool's RTS reset
> and `--after hard_reset run` both leave it in download mode (`303a:1001`).

Flashing instructions: [Getting Started](Getting-Started).

## Build the libraries

Our own libraries live as plaintext in `badgelibs/` and are compiled to `.mpy`
that ship in `src/lib/`. This needs only `mpy-cross`, not the ESP-IDF toolchain.

```bash
podman run --rm -v "$(pwd)":/work --entrypoint bash \
  badge-2026-builder /work/docker/tools/build-badgelibs.sh
```

Then copy the output into place and commit both the `.py` and the `.mpy`:

```bash
cp build/badgelibs/*.mpy src/lib/
cp build/badgelibs/*.mpy ../badge-website/downloads/src/lib/
```

**Edit `badgelibs/`, never `src/lib/`** — the latter is build output. `src/badge/`
and `src/apps/` stay plaintext so users can read them on the badge.

## Build a release image

Produces one flashable image with the firmware, a preloaded filesystem, and a
`secrets.py` generated from per-campus credentials. Requires `firmware.bin` to
exist already.

```bash
podman run --rm -v "$(pwd)":/work \
  --env-file ~/badge-secrets/india.env \
  -e BADGE_OUTPUT_NAME=firmware-india \
  --entrypoint bash badge-2026-builder /work/docker/tools/build-release.sh
```

- What ships is listed in `firmware/release.toml` (committed).
- WiFi credentials come from `--env-file`, read host-side, kept **outside** the
  repo. `env/` and `*.env` are gitignored.
- The generated `secrets.py` deliberately has **no `UNIQUE_ID`** — each badge
  provisions its own via `get_token()` on first boot. A shared one would make
  every badge after the first fail registration with `409`.

Output is `build/release/<name>.bin` plus a `build-info.txt` recording version,
commit, host and file list (never the password).

> The release image **erases the whole flash**, including the filesystem,
> `secrets.py`/`UNIQUE_ID`, and NVM. Back up `secrets.py` from an already
> registered badge first.

A freshly flashed badge looks broken but is not: USB appears as `303a:1001`
instead of `05a6:07e8`, there is **no CIRCUITPY drive** (because `boot.py`
remounts root read-write while `UNIQUE_ID` is missing), and `boot.py` logs
`No config found (ValueError)` because NVM is blank. All three resolve once the
badge is provisioned.

## Full toolchain re-setup

The container reuses its ESP-IDF setup between runs. After submodule or toolchain changes, force a clean setup:

```bash
podman run --rm -e REUSE_SETUP=0 -v "$(pwd)":/work badge-2026-builder
```

## Troubleshooting

| Symptom | Fix |
|---|---|
| `cryptography` version conflict in the ESP-IDF venv | Re-run with `REUSE_SETUP=0` |
| Submodule / missing-source errors | `git submodule update --init --recursive`, then `REUSE_SETUP=0` |
| `podman` not found | `export PATH="/opt/podman/bin:$PATH"` |
| Cannot connect to Podman | `podman machine start` |
| Board-definition edits not taking effect | You edited inside `circuitpython/` — edit `firmware/offsummit_2026/` instead |

Authoritative details and more troubleshooting: [`.pi/skills/build-firmware/SKILL.md`](https://github.com/Cisco-Offensive-Summit/badge-2026/blob/main/.pi/skills/build-firmware/SKILL.md).
