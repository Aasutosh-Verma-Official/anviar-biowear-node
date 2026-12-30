# Third-party content

The Biowear Node design is original work by Aasutosh Verma, Anviar Technologies. A few parts of the KiCad files come from third-party libraries, listed below.

## KiCad standard libraries

The board and schematic files embed footprints and symbols from the [KiCad standard libraries](https://gitlab.com/kicad/libraries), for example the JST connector, resistor, capacitor, SOT-23, TO-220 and test point footprints. The footprint `Anviar_Biowear:C_Disc_MLCC_L4.0mm_W2.5mm_P2.50mm` in the THT project is a modified copy of a KiCad footprint-generator footprint.

- License: [Creative Commons Attribution-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-sa/4.0/) with the [KiCad library exception](https://www.kicad.org/libraries/license/). The exception allows these libraries to be used in designs, and the design files that contain them to be distributed, without the design itself becoming CC BY-SA.
- The 3D models referenced through `${KICAD10_3DMODEL_DIR}` are part of the KiCad 3D model library and are not included in this repository.

## Project-specific footprints and 3D models

The XIAO ESP32-S3 footprints (`Seeed_XIAO_ESP32S3_SMD`, `Seeed_XIAO_ESP32S3_THT`), the Anviar logo footprint, and the 3D models in each `3dmodels/` folder (the XIAO ESP32-S3, the JST-PH SMD horizontal connectors and the dipped radial MLCC) were drawn for this project. They are covered by this repository's Apache-2.0 license. No Seeed Studio design files are included.

Seeed and XIAO are trademarks of Seeed Technology Co., Ltd. This project is not affiliated with Seeed Studio.
