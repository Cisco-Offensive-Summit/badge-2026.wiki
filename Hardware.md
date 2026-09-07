# Hardware

Technical hardware reference for the Offensive Summit 2026 badge, **REV1**.

Everything on this page is verified against `2026-Badge-Schematic-REV1.pdf` and `2026-Badge-BOM-REV1.xls`. Where the schematic and the firmware docs disagree, **the schematic wins**.

For diagnosing a badge that doesn't work, see [Hardware Troubleshooting](Hardware-Troubleshooting).

## Schematic

[![REV1 schematic](img/schematic.png)](img/schematic.png)

*Click to view full size. Sheet title: `OS-2026-Badge-REV1`, size A3, dated 2026-02-23.*

## Specifications

| Component | Specification |
|---|---|
| Module | Espressif **ESP32-S3-WROOM-1-N16R8** (`U2`) |
| MCU | ESP32-S3, dual-core Xtensa LX7 @ 240 MHz |
| Flash | **16 MB** (`N16`) |
| PSRAM | **8 MB** (`R8`) |
| Wireless | WiFi 2.4 GHz 802.11 b/g/n, Bluetooth 5.0 / BLE, ESP-NOW |
| LCD | 128×128 ST7735 SPI full-colour TFT module (`P2`) |
| E-Ink | Pervasive Displays **E2271KS0C1** 2.71" ePaper, 264×176 mono (`P3`) |
| NeoPixels | 4× WS2812 addressable RGB (`D5`–`D8`) |
| Status LED | 1× orange SMD LED (`D1`) |
| User buttons | 4× tactile (`S4`–`S7`) |
| System buttons | Reset (`S2`), Bootloader Mode (`S3`) |
| Power switch | SPDT slide switch (`S1`) — **Battery / USB select** |
| Regulator | Microchip **TC1262-3.3V**, 3.3 V @ 500 mA, Vin 4.5–3.0 V (`U1`) |
| USB / charging | Adafruit Micro-Lipo (USB-C + LiPo charger) module (`P4`) |
| I2C | **5× STEMMA QT** JST SH 4-pin connectors (`P5`–`P9`) |
| Serial programming | 4-pin header (`P1`) — TXD/RXD |

> **Two things the firmware docs currently understate:** the module has **8 MB of PSRAM** (not mentioned anywhere in `docs/`), and there are **five** STEMMA QT connectors, not one.

## Functional blocks

### Power

USB-C power and LiPo charging come from the **Adafruit Micro-Lipo module** at `P4`, which also carries USB `DM`/`DP` to the ESP32.

`S1` (SPDT slide switch, labelled *Power Option — Battery / USB*) sits **in series in the power path** feeding `U1`'s `VIN`. `U1` is a TC1262-3.3V LDO producing the 3.3 V rail.

> ⚠️ **`S1` must be populated for the badge to power up at all.** With it missing the path to the regulator is open and the ESP32 gets no power — the single most common bring-up failure on hand-soldered boards. See [Hardware Troubleshooting → No Power](Hardware-Troubleshooting#no-power--badge-does-not-boot).

### MCU and system buttons

| Button | Net | Function |
|---|---|---|
| `S2` | `EN` | **Reset** |
| `S3` | `MODE` (GPIO0) | **Bootloader mode** — sampled on reset |
| `S4`–`S7` | `BTN4`–`BTN1` | User buttons |

`P1` is a 4-pin serial-programming header exposing `TXD-OUT` / `RXD-IN`.

### Displays

Both displays share one SPI bus (`MOSI-SDA` = GPIO11, `CLK-SCL` = GPIO12) with separate CS / DC / RST lines.

**LCD** — ST7735 module on 8-pin header `P2`. Backlight (`BL`, GPIO47) is driven through `R6` (330 Ω).

**E-Ink** — E2271KS0C1 on `P3`, a 24-position 0.5 mm FPC connector (Amphenol `10051922-2410EHLF`). The EPD needs its own boost converter and charge pump for the panel drive rails:

- `L1` 10 µH inductor, `D2`/`D3`/`D4` 40 V Schottky diodes, `Q1` (2N7002 N-FET)
- **`R10` (0.47 Ω)** in the VDHR path — fragile, and the first thing to check on any EPD fault
- Charge-pump output caps `C5`–`C12`, `C14` feeding VDH / VGH / VDL / VGL / VCOM
- **`BS` is tied to GND in REV1**, selecting 4-wire SPI mode (verified on the schematic). This was floating on REV0 and needed a bodge wire.

### NeoPixels

4× WS2812 in a chain on `NP-DATA` (GPIO5). Power is gated by `Q2` (DMP2045U **P-channel** MOSFET) driven from `NP-PWR` (GPIO48) with `R11` (47 kΩ) — a P-FET high-side switch is why **GPIO48 is active-low** (`NEOPIXEL_POWER_INVERTED` in the board definition).

### I2C — STEMMA QT

Five JST `SM04B-SRSS-TB` connectors (`P5`–`P9`) all wired in parallel to `I2C-SDA` (GPIO4) / `I2C-SCL` (GPIO3), with `R8`/`R9` (10 kΩ) bus pull-ups.

## GPIO pin map

Verified net-by-net against the schematic; matches `firmware/offsummit_2026/pins.c` exactly.

| Function | Net | GPIO |
|---|---|---|
| I2C SDA (STEMMA) | `I2C-SDA` | 4 |
| I2C SCL (STEMMA) | `I2C-SCL` | 3 |
| NeoPixel data | `NP-DATA` | 5 |
| NeoPixel power (inverted) | `NP-PWR` | 48 |
| Status LED | `LED1` | 6 |
| Button S7 | `BTN1` | 7 |
| Button S6 | `BTN2` | 15 |
| Button S5 | `BTN3` | 16 |
| Button S4 | `BTN4` | 17 |
| LCD reset | `RESET-D1` | 8 |
| LCD CS | `CS-D1` | 10 |
| LCD DC | `DC-D1` | 13 |
| LCD backlight | `BL` | 47 |
| Shared SPI MOSI | `MOSI-SDA` | 11 |
| Shared SPI CLK | `CLK-SCL` | 12 |
| E-Ink CS | `CSB-EPD` | 18 |
| E-Ink DC | `DC-EPD` | 21 |
| E-Ink RST | `RST_N-EPD` | 45 |
| E-Ink BUSY | `BUSY_N-EPD` | 38 |
| UART TX | `TXD-OUT` | 43 (`TXD0`) |
| UART RX | `RXD-IN` | 44 (`RXD0`) |
| USB D− | `DM` | 19 |
| USB D+ | `DP` | 20 |
| Bootloader mode | `MODE` | 0 |

**Unused / test-point only:** GPIO 1, 2, 9, 14, 35, 36, 37, 39, 40, 41, 42, 46.

Buttons are **active-low** (pressed = `False`) and rely on the ESP32-S3's **internal** pull-ups — the external pull-ups are DNP (see below).

## Bill of Materials — REV1

Populated parts. All distributor part numbers are DigiKey.

| Designator | Qty | Description | Manufacturer | Manufacturer P/N | DigiKey P/N |
|---|---|---|---|---|---|
| `U2` | 1 | WiFi/BT 5.0 module, 16 MB flash + 8 MB PSRAM | Espressif Systems | ESP32-S3-WROOM-1-N16R8 | 1965-ESP32-S3-WROOM-1-N16R8TR-ND |
| `U1` | 1 | IC REG LINEAR 3.3V 500mA SOT223-3 | Microchip Technology | TC1262-3.3VDBTR | TC1262-3.3VDBCT-ND |
| `S1` | 1 | **SWITCH SLIDE SPDT 200mA 30V** | E-Switch | EG1218 | EG1903-ND |
| `S2`, `S3`, `S4`, `S5`, `S6`, `S7` | 6 | Tactile switch SPST-NO, top actuated, through-hole | C&K | PTS636 SL43 LFS | CKN12301-ND |
| `D5`, `D6`, `D7`, `D8` | 1 | Addressable serial RGB LED (WS2812) | SparkFun | COM-12986 | 1568-1213-ND |
| `D1` | 1 | LED orange clear chip SMD | Kingbright | AOT1608SECK | 754-1120-1-ND |
| `D2`, `D3`, `D4` | 3 | Diode Schottky 40V 2A SOD123FL | Panjit International | SS2040FL_R1_00001 | 3757-SS2040FL_R1_00001CT-ND |
| `Q1` | 1 | MOSFET N-CH 60V 280mA SOT23-3 | Diotec Semiconductor | 2N7002 | 4878-2N7002CT-ND |
| `Q2` | 1 | P-channel power MOSFET | Diodes Incorporated | DMP2045U-7 | DMP2045U-7DICT-ND |
| `L1` | 1 | Fixed inductor 10 µH 900 mA 408 mΩ | Delta Electronics / Cyntec | SDET25201B-100MS | 2037-SDET25201B-100MSCT-ND |
| `P3` | 1 | CONN FPC bottom 24POS 0.5 mm R/A (E-Ink) | Amphenol ICC (FCI) | 10051922-2410EHLF | 609-6433-1-ND |
| `P5`, `P6`, `P7`, `P8`, `P9` | 5 | CONN header SMD R/A 4POS 1 mm (STEMMA QT) | JST Sales America | SM04B-SRSS-TB | 455-SM04B-SRSS-TBCT-ND |
| `P1` | 1 | Header, 4-pin (serial programming) | Wurth Elektronik | 61300411121 | 732-5317-ND |
| `P2`, `P4` | 13 | Socket pins for the LCD module and Micro-Lipo module | Mill-Max | 7406-0-15-15-18-27-10-0 | ED90446-ND |
| `R10` | 1 | **RES 0.47 Ω 5% 1/10W 0603** (EPD VDHR) | CTS Resistor Products | 73L2R47J | 60-73L2R47JCT-ND |
| `R1`, `R2` | 2 | RES SMD 1 kΩ 5% 1/10W 0603 | Yageo | RC0603JR-071KL | 311-1.0KGRCT-ND |
| `R6` | 1 | RES SMD 330 Ω 5% 1/10W 0603 (LCD backlight) | Yageo | RC0603JR-07330RL | 311-330GRCT-ND |
| `R8`, `R9` | 2 | RES SMD 10 kΩ 5% 1/10W 0603 (I2C pull-ups) | Yageo | RC0603JR-0710KL | 311-10KGRCT-ND |
| `R11` | 1 | RES SMD 47 kΩ 5% 1/10W 0603 (NeoPixel gate) | Yageo | RC0603JR-0747KL | 311-47KGRCT-ND |
| `C1`, `C2`, `C5`, `C6`, `C7`, `C8`, `C9`, `C10`, `C11`, `C12`, `C16` | 11 | CAP CER 1 µF 50V X5R 0603 | TDK Corporation | CGA3E3X5R1H105M080AB | 445-12510-1-ND |
| `C3`, `C15` | 2 | CAP CER 10 µF 10V X7T 0603 | Murata Electronics | GRM188D71A106KA73D | 490-14461-1-ND |
| `C4`, `C13` | 2 | CAP CER 0.1 µF 10V X7R 0603 | Wurth Electronics | 885012206020 | 732-7939-1-ND |
| `C14` | 1 | CAP CER 4.7 µF 10V X5R 0603 | Samsung Electro-Mechanics | CL10A475KP8NNNC | 1276-1044-1-ND |

### BOM notes

- **`D5`–`D8` quantity is 1, not 4** — DigiKey `1568-1213-ND` ships a strip of 5× `COM-12986`, enough for all four positions.
- **`U2`:** *"No solder paste on large GND pad."*
- **`P2`/`P4`:** this line item is **Mill-Max socket pins**, 13 total — *8 for `P2`* (LCD module) and *5 for `P4`* (Adafruit Micro-Lipo module). The modules themselves are **not** in the BOM and must be sourced separately.
- `S2`–`S7` are one line item of 6 identical tactile switches; only `S4`–`S7` are user buttons.

### Do Not Populate

**46 positions are marked DNP** and must be left unpopulated:

| Group | Designators |
|---|---|
| Button pull-ups | `R3`, `R4`, `R5`, `R7` |
| E-Ink | `U3` |
| Power test pads | `3.3V` ×2, `GND` ×2 |
| Test points | `TP0`–`TP24`, `TP35`–`TP42`, `TP45`–`TP48` |

> `R3`/`R4`/`R5`/`R7` are the button pull-ups. **Leaving them out is correct** — the firmware enables the ESP32-S3's internal pull-ups instead. Do not "fix" this while hand-assembling.

## Related

- [Hardware Troubleshooting](Hardware-Troubleshooting) — bring-up faults and repairs
- [Badge Architecture](https://github.com/Cisco-Offensive-Summit/badge-2026/blob/main/docs/BADGE_ARCHITECTURE.md) — software view of the hardware
- [Getting Started](Getting-Started) — flashing and first boot
