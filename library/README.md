# LabiSat KiCad library

Symbols, footprints and 3D models for payload boards of the **LabiSat** PocketQube platform, made by
Labi Space. Every part here has been used on boards that Labi Space has built. The files are in
KiCad 10 format.

| Folder / file          | Contents        |
|------------------------|-----------------|
| `LabiSat.kicad_sym`    | symbols         |
| `LabiSat.pretty/`      | footprints      |
| `LabiSat.3dshapes/`    | 3D models (STEP) |

## Using the library in your project

1. Copy this `library` folder into your KiCad project folder.
2. Add it to the project's library tables (*Preferences → Manage Symbol / Footprint Libraries →
   Project Specific Libraries*):
   - symbol library `LabiSat`: `${KIPRJMOD}/library/LabiSat.kicad_sym`
   - footprint library `LabiSat`: `${KIPRJMOD}/library/LabiSat.pretty`

   You can also copy `sym-lib-table` and `fp-lib-table` from the root of this repository, which
   already contain these two lines.
3. Keep `LabiSat.pretty` and `LabiSat.3dshapes` next to each other: the footprints point to their
   3D models with a path relative to `LabiSat.pretty` (`../LabiSat.3dshapes/…`). Models of standard
   packages come from KiCad's own 3D library (`${KICAD10_3DMODEL_DIR}`), which is installed with KiCad.

The payload board in this repository (`payoad_board.kicad_pro`) uses the library this way.

## Symbols

| Symbol                    | Footprint                                                  | Part |
|---------------------------|------------------------------------------------------------|------|
| `LabiSpace_MCU_board_127` | `LabiSat:LabiSpace_MCU_board_127`                          | Labi Space RP2040 MCU board (castellated module, 13.05 × 22.35 mm) |
| `PQ_bus`                  | `LabiSat:PQ_bus_PinHeader_2x08_P2.54mm_PCB_edge`           | LabiSat payload bus connector, see the pinout in the repository README |
| `AS7331`                  | `LabiSat:ams_AS7331_OQFN-16`                               | ams OSRAM UVA/UVB/UVC sensor |
| `VEML6031X00`             | `LabiSat:Vishay_VEML6031X00`                               | Vishay ambient light sensor |
| `MMC5983MA`               | `LabiSat:MMC5983MA_LGA-16_3x3mm_P0.5mm_ExtendedPads`       | MEMSIC 3-axis magnetometer |
| `PCA9546ABS`              | `Package_DFN_QFN:NXP_VQFN-16-1EP_4x4mm_P0.65mm_EP2.1x2.1mm` (KiCad) | NXP 4-channel I²C switch |
| `FXMAR2102UMX`            | `LabiSat:onsemi_UMLP-8_1.4x1.2mm_P0.4mm`                    | onsemi 2-bit I²C level translator |

## Footprints

| Footprint                                         | Use |
|---------------------------------------------------|-----|
| `LabiSpace_MCU_board_127`                         | RP2040 MCU board, 2 × 16 castellated pads, 1.27 mm pitch |
| `PQ_bus_PinHeader_2x08_P2.54mm_PCB_edge`          | 2 × 8 pin header (Samtec TSW-108-05-G-D) straddling the board edge |
| `CastellatedPad_1.05mm_Drill0.6mm`                | castellated pad for 1.27 mm pitch module edges |
| `SolderJumper-2_P0.7mm_Open_RoundedPad0.6x0.5mm`  | small 2-pad solder jumper |
| `SolderJumper-3_P0.75mm_Open_Pad0.5x0.3mm`        | small 3-pad solder jumper |
| `SOT-23-8_NarrowPad0.4mm`                         | SOT-23-8 with 0.4 mm pads for 0.15 mm design rules (TCAN332 on the MCU board) |
| `MMC5983MA_LGA-16_3x3mm_P0.5mm_ExtendedPads`      | MMC5983MA, pads extended outwards for inspection and rework |
| `ams_AS7331_OQFN-16`                              | AS7331 |
| `Vishay_VEML6031X00`                              | VEML6031X00 |
| `onsemi_UMLP-8_1.4x1.2mm_P0.4mm`                  | FXMAR2102UMX |
| `LabiSpace_Logo_3mm`, `_5mm`, `_10mm`, `_20mm`    | Labi Space logo in gold (copper with a solder mask opening) |
| `LabiSpace_Text_Wide_6mm`, `LabiSpace_Text_Tall_2.5mm` | "LABI SPACE" text in gold |

## Parts to take from the KiCad library

These parts are also used on Labi Space boards, but KiCad's own library already has them, so they are
not repeated here.

| Part | Symbol | Footprint |
|------|--------|-----------|
| TCAN332 CAN transceiver | `Interface_CAN_LIN:TCAN332` | `Package_TO_SOT_SMD:SOT-23-8`, or `LabiSat:SOT-23-8_NarrowPad0.4mm` for 0.15 mm rules |
| RP2040 | `MCU_RaspberryPi:RP2040` | `Package_DFN_QFN:QFN-56-1EP_7x7mm_P0.4mm_EP3.2x3.2mm` |
| W25Q SPI flash | `Memory_Flash:W25Q32JVZP` | `Package_SON:Winbond_USON-8-1EP_3x2mm_P0.5mm_EP0.2x1.6mm` for USON parts |
| APS6404L / APS1604M PSRAM | `Memory_RAM:APS6404L-3SQRx-ZR` (USON-8), `APS6404L-3SQRx-SN` (SOIC-8) | as in the symbol |
| BME280 | `Sensor:BME280` | as in the symbol |
| ICM-20948 | `Sensor_Motion:ICM-20948` | as in the symbol |
| LSM6DSL | `Sensor_Motion:LSM6DSL` | as in the symbol |
| INA219 (SOT-23-8) | `Sensor_Energy:INA219AxDCN` | as in the symbol |
| STS4x / SHT4x | `Sensor_Humidity:SHT4x` | `Sensor_Humidity:Sensirion_DFN-4_1.5x1.5mm_P0.8mm_SHT4x_NoCentralPad` |
| Dual N-MOSFET, SOT-363 | `Transistor_FET:Q_Dual_NMOS_S1G1D2S2G2D1` | `Package_TO_SOT_SMD:SOT-363_SC-70-6` |
| 3225 crystal, 4 pads | `Device:Crystal_GND24` | `Crystal:Crystal_SMD_3225-4Pin_3.2x2.5mm` |
| Schottky diode, SOD-923 | `Device:D_Schottky` | `Diode_SMD:D_SOD-923` |
| Molex PicoBlade 53261 | `Connector_Generic:Conn_01xNN` | `Connector_Molex:Molex_PicoBlade_53261-…_Horizontal` |
| TE 1734839 FFC connector | `Connector_Generic:Conn_01xNN` | `Connector_FFC-FPC:TE_0-1734839-…_Horizontal` |

## 3D models

| Model | Source | Licence |
|-------|--------|---------|
| `LabiSpace_MCU_board_127.step` | exported from the MCU board design by Labi Space; all component models in it are from the KiCad library | same as this library |
| `TSW-108-05-G-D.stp` | Samtec, via CADENAS PARTcommunity | CC BY-ND 4.0, included unmodified |

There is no model here for the AS7331, the VEML6031X00 and the onsemi UMLP-8 package, because the
manufacturers' terms do not clearly allow passing their models on. Download them from the manufacturer if you need them,
put them in `LabiSat.3dshapes` and add them to the footprint (*Footprint Properties → 3D Models*).

## Licence

The symbols, footprints and `LabiSpace_MCU_board_127.step` are licensed under the
[Creative Commons Attribution-ShareAlike 4.0 International licence](https://creativecommons.org/licenses/by-sa/4.0/)
with the same exception as the KiCad libraries, so using them in your own designs does not put your
designs under this licence. Some footprints are modified KiCad library footprints. See
[LICENSE.md](LICENSE.md).

`TSW-108-05-G-D.stp` is Samtec's model under its own licence (CC BY-ND 4.0).

The Labi Space name and logo are not licensed as trademarks by this licence.
