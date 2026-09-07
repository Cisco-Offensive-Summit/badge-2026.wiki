# Hardware Troubleshooting

Debug notes for badge hardware problems, focused on **hand-assembled and hand-soldered boards**. Most issues below were found while bringing up self-soldered badges across REV0 and REV1.

Symptoms here are almost always **assembly or schematic issues, not firmware bugs**. Before debugging code, work through the triage table.

## Quick triage

| Symptom | Most likely cause | Section |
|---|---|---|
| Badge completely dead, no USB enumeration | **S1 power switch not populated** | [No Power](#no-power--badge-does-not-boot) |
| `esptool`: `No serial data received` | S1 missing, or insufficient adapter power | [No Power](#no-power--badge-does-not-boot) |
| EPD never updates, `TIMEOUT waiting BUSY HIGH` | **R10 (0.47Ω)** broken joint | [Slow / No Update](#epd--slow--no-screen-update) |
| OTP read returns `0xFF/0xFF` | Bad joint on EPD `BS` pin (not pulled to GND) | [Cannot Read OTP](#epd--cannot-read-otp--psr-data) |
| EPD refreshes to all black / all white | Charge-pump capacitor joints | [All Black or White](#epd--image-all-black-or-all-white) |
| EPD works but each refresh takes ~60 s | BUSY line loading near R10 | [BUSY Never HIGH](#epd--busy-never-goes-high-during-refresh-post-r10-repair) |

---

## No Power — Badge Does Not Boot

**Symptom:** Badge shows no signs of life. No USB enumeration, no `CIRCUITPY` drive, no serial. When flashing through a USB-serial adapter (CP2102 or similar), `esptool` reports:

```
No serial data received
```

…even with a correct BOOT+RST sequence.

**Root cause:** **The power switch `S1` is not soldered in.**

`S1` is an **SW-SPDT** in the *Power Option (Battery / USB)* block, and it sits **in series in the power path** feeding the 3.3 V regulator `U1` (TC1262-3.3V, 3.3 V @ 500 mA, Vin 4.5–3.0 V). With `S1` unpopulated the power circuit is simply open — `VIN` never reaches `U1`, the 3.3 V rail never comes up, and the ESP32-S3 gets no power at all.

This is easy to miss when hand-assembling, because the badge *looks* fully populated and USB-C is physically connected. The switch is not optional.

**Fix:**
- Solder `S1` and confirm both throw positions make contact
- Verify **3.3 V** at `U1` `VOUT` (and that `VIN` is present at `U1` `VIN`)
- Check `S1` is actually switched **on** — an unswitched SPDT looks identical to a dead board

**Secondary cause (only once S1 is populated):** if powering *solely* through a USB-serial adapter, the adapter may not supply enough current for the ESP32-S3 to boot. Power the badge separately over USB-C and use the adapter for **TX / RX / GND only — do not connect the adapter's VCC.**

---

## EPD — Slow / No Screen Update

**Symptom:** EPD does not update, or firmware times out waiting for the screen to be ready:

```
TIMEOUT waiting BUSY HIGH (after 0x04 (DC/DC up))
```

BUSY never goes HIGH after the Power ON command (`0x04`).

**Root cause:** **R10 (0.47 Ω)** in the VDHR / boost-converter supply path is broken or has a bad solder joint. Without it the boost converter cannot power up and `0x04` never completes.

R10 is fragile and prone to breaking — **check it first whenever EPD behaviour is abnormal.**

**Fix:**
- Inspect R10 under magnification; reflow or replace if damaged
- Confirm the replacement value is **0.47 Ω**
- Inspect solder joints on the boost-converter passives (`L1`, `D3`/`D4`, `C5`–`C14`) — a cold joint on any of these produces the same symptom

---

## EPD — Cannot Read OTP / PSR Data

**Symptom:** OTP read returns `0xFF/0xFF` instead of the expected `(0xCF, 0x8D)`. The screen does not respond to any SPI commands.

**Root cause:** the EPD's **`BS` pin** (EPD connector pin 8) is not actually reaching **GND**. `BS` selects 4-wire SPI mode and must be tied LOW — if it floats, the EPD ignores every SPI command and reads back as `0xFF`.

On **REV1 this is wired to GND in the schematic**, so a floating `BS` is an **assembly fault, not a design fault**. The usual culprits:

- **Cold or cracked solder joint** on the `BS` pin at the EPD connector
- Insufficient solder / poor wetting on that pad — visually "connected" but electrically open
- Lifted or damaged pad, or a broken GND trace to the pin
- Partially seated EPD flex connector, so `BS` never makes contact

**Fix:**

1. **Continuity-check `BS` to GND** with a multimeter. This is the decisive test — it should read a dead short. Probe the connector pin itself, not a nearby GND pad, so a bad joint isn't bypassed.
2. If open, reflow the `BS` joint with fresh solder and flux, then re-check continuity.
3. If the joint looks good but still reads open, trace the GND connection for damage and bodge `BS` → GND if needed.
4. Reseat the EPD flex connector and confirm it is fully home.


**Other causes, once `BS`–GND continuity is confirmed good:**
- R10 broken (see above) — an unpowered VDHR makes OTP reads unreliable
- **`TFT_CS` (GPIO10) floating LOW** during the OTP read. The LCD shares MOSI and loads the line when selected — hold `TFT_CS` HIGH before starting the OTP bit-bang sequence.
- Partially seated EPD flex connector

Background on the PSR bytes read from OTP: [Badge Architecture → Displays](https://github.com/Cisco-Offensive-Summit/badge-2026/blob/main/docs/BADGE_ARCHITECTURE.md#displays).

---

## EPD — Image All Black or All White

**Symptom:** The EPD accepts commands and BUSY cycles correctly, but a refresh produces a fully black or fully white screen instead of the intended image.

**Root cause:** charge-pump output capacitors with bad solder joints, or missing entirely. When the VGH, VGL, VDH, VDL, or VCOM rails are out of spec, pixel drive voltages are wrong and the image saturates.

**Fix:** inspect and reflow **C6–C10 and C14**. Check for tombstoned or missing caps against a known-good board.

---

## EPD — BUSY Never Goes HIGH During Refresh (Post R10 Repair)

**Symptom:** After repairing R10 the display updates correctly, but BUSY still times out after `0x04` and `0x12`. BUSY only goes HIGH after `0x02` (DC/DC off). The display works, because EPD operations complete during the timeout window — the waits are just unnecessarily long (**~60 s per refresh**).

**Observed pattern:**

```
BUSY=HIGH  before 0x04                        ← correct
TIMEOUT waiting BUSY HIGH (after 0x04)        ← BUSY stays LOW
TIMEOUT waiting BUSY HIGH (refresh complete)  ← BUSY stays LOW
BUSY=HIGH  after 0x02 (DC/DC off)             ← correct
```

**Likely cause:** trace damage or pad contamination near R10 from the repair creates a weak load on the BUSY line, preventing it from pulling HIGH during intermediate states. The EPD's internal driver is only strong enough to overcome the loading during full power-down.

**Fix:** inspect the BUSY signal trace and pads near R10 under magnification for solder bridges, lifted pads, and flux contamination.

---

## Buttons — Unpopulated Pull-Up Resistors Are Normal

**Not a fault.** The external button pull-ups **R3, R4, R5 and R7 are marked DNP** (do-not-populate) on the REV1 schematic. Do **not** add them while hand-assembling.

The buttons rely on the ESP32-S3's **internal** pull-ups, which the firmware enables explicitly (`digitalio.Pull.UP` in `boot.py`). Buttons are **active-low** — pressed reads `False`.

## Reference — key designators

| Designator | Part | Role |
|---|---|---|
| `S1` | SW-SPDT | **Power switch, in series in the power path** — must be populated |
| `U1` | TC1262-3.3V | 3.3 V / 500 mA LDO, Vin 4.5–3.0 V |
| `R10` | 0.47 Ω | EPD boost-converter / VDHR path — fragile, check first |
| `L1`, `D3`, `D4`, `C5`–`C14` | — | EPD boost converter passives |
| `C6`–`C10`, `C14` | — | EPD charge-pump output caps |
| `R3`, `R4`, `R5`, `R7` | DNP | Button pull-ups — intentionally unpopulated |
| `S4`–`S7` | Tactile | User buttons (`S7`=BTN1, `S6`=BTN2, `S5`=BTN3, `S4`=BTN4) |

Full GPIO pin map: [Badge Architecture → GPIO Pin Map](https://github.com/Cisco-Offensive-Summit/badge-2026/blob/main/docs/BADGE_ARCHITECTURE.md#gpio-pin-map). Flashing and first-boot steps: [Getting Started](Getting-Started).
