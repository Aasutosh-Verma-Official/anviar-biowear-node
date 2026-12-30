<div align="center">

# Anviar Biowear Node v0.1

**An open-source wearable sensor node built around the Seeed XIAO ESP32-S3, designed to read IMU, pressure-insole, EMG and temperature sensors and to sync multiple nodes over ESP-NOW.**

[![License](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)
[![KiCad](https://img.shields.io/badge/KiCad-10-314CB0.svg)](https://www.kicad.org/)
[![MCU](https://img.shields.io/badge/MCU-XIAO%20ESP32--S3-E7352C.svg)](https://www.seeedstudio.com/XIAO-ESP32S3-p-5627.html)
[![Wireless](https://img.shields.io/badge/Wireless-ESP--NOW-00979D.svg)](#how-it-fits-together)
[![Open Hardware](https://img.shields.io/badge/Open-Hardware-2E7D32.svg)](#license)
[![Status](https://img.shields.io/badge/Status-Design%20Complete-orange.svg)](#status-and-limitations)

Made by Aasutosh Verma, Anviar Technologies

<img src="docs/images/smd_vs_tht.jpg" alt="Anviar Biowear Node v0.1, SMD version next to THT version" width="900">

</div>

The Biowear Node is a small 2-layer board meant to sit on a shin or ankle strap. It does not carry the sensors itself. Instead it breaks out seven connectors for external sensor modules and an insole, powers them from a single-cell LiPo battery, and leaves the data streaming and node-to-node sync to the ESP32-S3 firmware. The same circuit comes in two versions: an **SMD** board for compact, machine-assembled builds, and a **THT** board that can be soldered by hand.

> **Status in one line:** the design is complete and checked in KiCad, but neither version has been fabricated or tested on hardware yet, and no firmware is included.

Provided as is, without warranty. Use at your own risk; see [Disclaimer](#disclaimer).

## Contents

- [The two versions](#the-two-versions)
- [At a glance](#at-a-glance)
- [Features](#features)
- [Which version should I pick?](#which-version-should-i-pick)
- [How it fits together](#how-it-fits-together)
- [Connector pinouts](#connector-pinouts)
- [XIAO ESP32-S3 pin map](#xiao-esp32-s3-pin-map)
- [Power](#power)
- [Repository layout](#repository-layout)
- [How to open and fabricate](#how-to-open-and-fabricate)
- [Design checks](#design-checks)
- [Status and limitations](#status-and-limitations)
- [Contributing](#contributing)
- [Disclaimer](#disclaimer)
- [License](#license)

## The two versions

<table>
  <tr>
    <td align="center" width="50%"><img src="docs/images/smd_3d.jpg" alt="SMD version, 3D view" width="440"></td>
    <td align="center" width="50%"><img src="docs/images/tht_3d.jpg" alt="THT version, 3D view" width="440"></td>
  </tr>
  <tr>
    <td align="center"><b>SMD version</b><br>56 x 48 mm, XIAO soldered flat on castellated pads, low-profile JST connectors</td>
    <td align="center"><b>THT version</b><br>64 x 54 mm, XIAO plugged into sockets, vertical JST-PH connectors and test loops</td>
  </tr>
</table>

<div align="center">
<img src="docs/images/smd_front.jpg" alt="SMD version, top view with connector and test pad labels" width="620">
<br><sub>SMD version from above. The connector names and pin labels are printed on the silkscreen.</sub>
</div>

## At a glance

| | SMD version | THT version |
|---|---|---|
| **Board size** | 56 x 48 mm | 64 x 54 mm |
| **Layers** | 2 | 2 |
| **Parts** | 37 BOM parts + 11 SMD test pads | 37 BOM parts + 11 THT test loops |
| **XIAO mounting** | Soldered flat (castellated pads) | Plugged into 2x 1x7 female headers, removable |
| **I2C1, I2C2, UART connectors** | JST-SH 4-pin, 1.0 mm (Qwiic / STEMMA QT) | JST-PH 4-pin, 2.0 mm vertical |
| **BATT, ANALOG1, ANALOG2, INSOLE** | JST-PH, horizontal SMD | JST-PH, vertical THT |
| **Reverse-battery MOSFET (Q1)** | AO3401A (SOT-23) | NDP6020P (TO-220, mounted flat) |
| **Assembly** | Designed for JLCPCB assembly | Hand-solderable |
| **Best for** | Wearing during walking trials, building several identical units | Lab prototyping, hand soldering, debugging, swapping the XIAO |

Both versions use the same pin map, so a sensor cable wired for one version carries the same signals on the other. Only the connector family on I2C1, I2C2 and UART changes.

## Features

- **Sensor ports for biomechanics work.** Two I2C ports (I2C1, I2C2), one UART receive port, two analog inputs (ANALOG1, ANALOG2) and a 6-pin INSOLE port with three mux select lines (S0, S1, S2) for a multiplexed pressure insole.
- **Wireless by design.** The XIAO ESP32-S3 has Wi-Fi and Bluetooth LE on board. ESP-NOW, Espressif's connectionless peer-to-peer protocol, is the planned link for syncing several nodes and sending data to a receiver. This needs firmware, which is not part of this release.
- **Analog inputs on ADC1.** All three analog signals go to ADC1 pins, which still work while Wi-Fi is active. Each of ANALOG1 and ANALOG2 has a 100 ohm + 100 nF RC filter.
- **Quiet analog rail.** A ferrite bead (FB1) separates the analog supply (+3V3_A) from the digital 3.3 V rail, so switching noise from the radio is less likely to reach the EMG and insole signals.
- **Battery protection.** A P-channel MOSFET (Q1) sits in the battery path and blocks the supply if the LiPo is plugged in backwards.
- **Local decoupling.** Every port has its own 10 uF + 100 nF pair, and the 3.3 V rail has a bulk capacitor bank at the XIAO.
- **Debug access.** 11 labelled test points (pads on SMD, loops on THT) for the power rails and sensor signals.
- **Antenna keep-out.** A marked keep-out area next to the XIAO antenna, plus two strap slots for a band.

## Which version should I pick?

- **Pick SMD** if the node will be worn during walking or gait trials and size and weight matter, or if you plan to order several assembled boards from JLCPCB. Its I2C and UART ports accept Qwiic / STEMMA QT cables directly.
- **Pick THT** if you want to build the board yourself with a soldering iron, probe signals easily, or pull the XIAO out to swap or reflash it. Note that its I2C1, I2C2 and UART ports are JST-PH 2.0 mm, not Qwiic, so Qwiic breakouts need a JST-PH-4 to Qwiic adapter cable. The pin order is the same.

## How it fits together

```mermaid
flowchart LR
    IMU["IMU<br/>(I2C or UART)"] --> X
    EMG["EMG sensors<br/>(ANALOG1 / ANALOG2)"] --> X
    INSOLE["Pressure insole<br/>(INSOLE, mux S0-S2)"] --> X
    TEMP["Temperature sensor<br/>(I2C)"] --> X
    X["Biowear Node<br/>XIAO ESP32-S3"] -- "ESP-NOW" --> N2["Other Biowear nodes"]
    N2 -- "ESP-NOW" --> X
    X -- "ESP-NOW / Wi-Fi / BLE" --> RX["Receiver<br/>(PC, phone or gateway node)"]
```

The sensors on the left are external modules connected by cable. They are not part of the board, and the links on the right depend on firmware.

## Connector pinouts

Pin numbers follow the connector pin 1 mark (triangle) on the silkscreen. The pin order is the same on both versions.

| Port | Ref | Connector (SMD / THT) | Pin 1 | Pin 2 | Pin 3 | Pin 4 | Pin 5 | Pin 6 |
|---|---|---|---|---|---|---|---|---|
| **BATT** | J1 | JST-PH 2P | BAT- (GND) | BAT+ | | | | |
| **I2C1** | J2 | JST-SH 4P / JST-PH 4P | GND | 3V3 | SDA | SCL | | |
| **I2C2** | J3 | JST-SH 4P / JST-PH 4P | GND | 3V3 | SDA | SCL | | |
| **UART** | J4 | JST-SH 4P / JST-PH 4P | GND | 3V3 | RX | NC | | |
| **ANALOG1** | J5 | JST-PH 3P | 3V3_A | GND | SIG | | | |
| **ANALOG2** | J6 | JST-PH 3P | 3V3_A | GND | SIG | | | |
| **INSOLE** | J7 | JST-PH 6P | GND (G) | 3V3_A (3V) | SIG (S) | S0 | S1 | S2 |

- **BATT:** check polarity before plugging in. Pin 1 is negative, pin 2 is positive, as marked on the board.
- **UART:** this port only brings out the XIAO receive pin (RX), which suits a transmit-only sensor such as a BNO085 in UART-RVC mode. Pin 4 is not connected.
- **INSOLE:** S0 to S2 are the address lines for an external analog multiplexer, for example a 74HC4051 that switches between up to 8 pressure sensors.

## XIAO ESP32-S3 pin map

| XIAO pin | GPIO | Used for |
|---|---|---|
| D0 | GPIO1 (ADC1) | INSOLE signal |
| D1 | GPIO2 (ADC1) | ANALOG1, after the RC filter |
| D2 | GPIO3 | Not connected (strapping pin) |
| D3 | GPIO4 (ADC1) | ANALOG2, after the RC filter |
| D4 | GPIO5 | I2C SDA (I2C1 and I2C2) |
| D5 | GPIO6 | I2C SCL (I2C1 and I2C2) |
| D6 | GPIO43 | Not connected (UART0 TX, boot log) |
| D7 | GPIO44 | UART RX |
| D8 | GPIO7 | INSOLE mux S0 |
| D9 | GPIO8 | INSOLE mux S1 |
| D10 | GPIO9 | INSOLE mux S2 |
| 3V3 | | Digital 3.3 V rail |
| GND | | Ground |
| 5V | | Not connected |
| BAT+ | | Battery after Q1 (VBAT_PROT) |
| BAT- | | Ground |

On the THT version the XIAO sits in sockets, but its BAT+ and BAT- pads are on the underside of the module. Two short wires connect them to the labelled BAT+ and BAT- through-hole pads next to the XIAO.

## Power

```mermaid
flowchart LR
    B["LiPo 1S<br/>BATT (J1)"] --> Q["Q1 P-MOSFET<br/>reverse-battery protection"]
    Q --> X["XIAO ESP32-S3<br/>battery charger and 3.3 V regulator"]
    X --> D["+3V3 digital rail<br/>I2C1, I2C2, UART"]
    D --> FB["FB1 ferrite bead"]
    FB --> A["+3V3_A analog rail<br/>ANALOG1, ANALOG2, INSOLE"]
```

The XIAO ESP32-S3 charges the LiPo over its own USB-C port and regulates 3.3 V. Q1 conducts in both directions, so charging through the XIAO still works.

## Repository layout

```text
anviar-biowear-node/
|-- hardware/
|   |-- smd/                     KiCad 10 project for the SMD version
|   |   |-- biowear_node_smd.kicad_pro / .kicad_sch / .kicad_pcb
|   |   |-- fp-lib-table
|   |   |-- Anviar_Biowear.pretty/   project footprints (XIAO SMD, logo)
|   |   +-- 3dmodels/                project 3D models
|   +-- tht/                     KiCad 10 project for the THT version
|       |-- biowear_node_tht.kicad_pro / .kicad_sch / .kicad_pcb
|       |-- fp-lib-table
|       |-- Anviar_Biowear.pretty/   project footprints (XIAO THT, MLCC, logo)
|       +-- 3dmodels/
|-- fabrication/
|   |-- smd/                     Gerbers, drill file, Gerber zip, BOM, JLCPCB BOM and CPL
|   +-- tht/                     Gerbers, drill file, Gerber zip, BOM
|-- docs/
|   |-- images/                  renders used in this README
|   |-- biowear_node_smd_schematic.pdf
|   +-- biowear_node_tht_schematic.pdf
|-- THIRD_PARTY.md
|-- NOTICE
|-- LICENSE
+-- README.md
```

## How to open and fabricate

1. Install [KiCad 10](https://www.kicad.org/download/).
2. Clone this repository:
   ```bash
   git clone https://github.com/Aasutosh-Verma-Official/anviar-biowear-node.git
   ```
3. Open `hardware/smd/biowear_node_smd.kicad_pro` or `hardware/tht/biowear_node_tht.kicad_pro`. The custom footprints and 3D models are referenced relative to each project folder (`\${KIPRJMOD}`), so keep each version's folder together. The other 3D models come from the standard KiCad 3D library.

**Ordering boards**

| Version | Gerbers and drill | Ready-made zip | BOM | Pick and place |
|---|---|---|---|---|
| SMD | [fabrication/smd/gerbers/](fabrication/smd/gerbers/) | [biowear_node_smd_gerbers_jlc.zip](fabrication/smd/biowear_node_smd_gerbers_jlc.zip) | [BOM_biowear_node_smd.csv](fabrication/smd/BOM_biowear_node_smd.csv), [BOM_jlc_biowear_node_smd.csv](fabrication/smd/BOM_jlc_biowear_node_smd.csv) | [CPL_jlc_biowear_node_smd.csv](fabrication/smd/CPL_jlc_biowear_node_smd.csv) |
| THT | [fabrication/tht/gerbers/](fabrication/tht/gerbers/) | [biowear_node_tht_gerbers_jlc.zip](fabrication/tht/biowear_node_tht_gerbers_jlc.zip) | [BOM_biowear_node_tht.csv](fabrication/tht/BOM_biowear_node_tht.csv) | Not needed (hand assembly) |

The SMD JLCPCB BOM and CPL do not include the XIAO module (U1), which is meant to be fitted separately. The THT BOM lists hand-purchasable parts, including the 11 test loops.

Schematics as PDF: [SMD](docs/biowear_node_smd_schematic.pdf) and [THT](docs/biowear_node_tht_schematic.pdf).

## Design checks

Both projects were re-checked with the KiCad 10.0.4 command-line tools (`kicad-cli`) before release:

| Check | SMD | THT |
|---|---|---|
| ERC errors | 0 | 0 |
| ERC warnings (dangling wire ends, embedded symbol library notices) | 4 | 4 |
| DRC violations | 0 | 0 |
| Unconnected items | 0 | 0 |
| Schematic-PCB parity errors | 0 | 0 |
| Schematic-PCB parity warnings | 116 | 4 |

What the warnings are:

- **ERC (both versions):** 2 dangling ends on short wire stubs, and 2 notices that the `Anviar_Biowear` symbol library is not in the global library table. The symbols are stored inside each schematic, so this does not affect the design. When `kicad-cli` runs without the standard KiCad footprint libraries configured, it also reports one "footprint library not found" warning per symbol (47 on SMD, 37 on THT). Those come from the tool setup, not the design.
- **SMD parity:** 57 pads whose net name differs from the schematic only by a leading `/` (for example `VBAT_PROT` and `/VBAT_PROT`), 48 footprints without the `LCSC` field that the symbols carry, and 11 test pads whose "exclude from BOM" setting differs from their symbol.
- **THT parity:** 4 pads that are intentionally left unconnected (J4 pin 4, and XIAO D2, D6 and 5V).

These are naming, metadata and tool-setup differences, not wiring errors, but they are listed here so anyone re-running the checks knows what to expect.

## Status and limitations

- The design is complete in both versions and has passed the KiCad checks above.
- **Neither version has been fabricated, assembled or tested on hardware.** There are no measurements from a real board.
- **No firmware is included yet.** Sensor streaming, ESP-NOW sync and data logging are planned functions that still need firmware.
- The power budget and part choices come from datasheets and design calculations, not from bench tests.
- On the THT version, Q1 is an NDP6020P mounted flat. Common TO-220 P-MOSFETs such as the IRF9540 need a higher gate voltage and will not turn on properly from a 1S LiPo.

## Contributing

Issues and pull requests are welcome, especially build reports, measurements and firmware once boards exist. Please say which version (SMD or THT) a report refers to, and keep the two project folders separate.

## Disclaimer

- **No warranty.** The design files in this repository are provided "as is", without warranty of any kind, express or implied, including any warranty of fitness for a particular purpose.
- **Untested design.** This design has not been fabricated or tested on hardware. Anyone who builds, modifies or uses it does so entirely at their own risk and is responsible for checking that it is safe and suitable for their intended use.
- **No liability.** The author, Aasutosh Verma, and Anviar Technologies accept no liability for any damage, injury, data loss or other loss caused by using these files or any hardware made from them.
- **Research use only.** This board is intended for research and prototyping. It is not a certified medical device and must not be used for diagnosis or treatment. Take care when handling and connecting LiPo batteries, and when placing electrodes on skin.
- **License terms.** This disclaimer is in addition to Sections 7 and 8 of the [Apache License 2.0](LICENSE), which cover warranty and limitation of liability.

## License

The hardware design files, documentation and images in this repository are licensed under the [Apache License 2.0](LICENSE). See [THIRD_PARTY.md](THIRD_PARTY.md) for third-party library content.

Seeed and XIAO are trademarks of Seeed Technology Co., Ltd. This project is not affiliated with Seeed Studio.

---

<div align="center">
<b>Made by Aasutosh Verma, Anviar Technologies</b>
</div>
