# ASM3242 pinout reference

**Experimental reconstruction — not an official datasheet.** The following names are transcribed from the Clevo X170SM U39 schematic. The MSI MS-7D89 U21 BoardView provides a second-source net record for 84 pins; presence is not proof of the exact signal function or electrical characteristics. Pins 17, 18, 19, 43 and 44 have no second-source net record.

![ASM3242 top-view pinout](ASM3242_pinout.svg)

The diagram is a top view of the PCB land pattern (not a bottom view of the chip). Pin 89 is the exposed ground pad. See [validation and source provenance](VALIDATION.md) for limits and [land coordinates](ASM3242_land_pattern.csv) for precise reconstructed copper geometry.

| Pin | Signal name | MSI net record present |
| ---: | --- | --- |
| 1 | `VDD105_1` | Yes |
| 2 | `SMI#` | Yes |
| 3 | `PECLKREQ#` | Yes |
| 4 | `GND_1` | Yes |
| 5 | `GND_2` | Yes |
| 6 | `SPI_CLK` | Yes |
| 7 | `SPI_DO` | Yes |
| 8 | `SPI_CS#` | Yes |
| 9 | `SPI_DI` | Yes |
| 10 | `VCCH_VCC33` | Yes |
| 11 | `VDD105_2` | Yes |
| 12 | `GND_3` | Yes |
| 13 | `GND_4` | Yes |
| 14 | `PORST#` | Yes |
| 15 | `UART_RX` | Yes |
| 16 | `UART_TX` | Yes |
| 17 | `GPIO0` | No |
| 18 | `GPIO1` | No |
| 19 | `GPIO2` | No |
| 20 | `VDD105_3` | Yes |
| 21 | `VCCHSUSIN` | Yes |
| 22 | `VDDSUSO` | Yes |
| 23 | `VCCHSUS_VSUS33_1` | Yes |
| 24 | `UDP` | Yes |
| 25 | `UDM` | Yes |
| 26 | `VCCL_VCC25U_1` | Yes |
| 27 | `VDDSUS_VSUS105_1` | Yes |
| 28 | `VDDSUS_VSUS105_2` | Yes |
| 29 | `PE_WAKE#` | Yes |
| 30 | `PRON` | Yes |
| 31 | `GND_5` | Yes |
| 32 | `VCCHSUS_VSUS33_2` | Yes |
| 33 | `OCI_#` | Yes |
| 34 | `GND_6` | Yes |
| 35 | `PE_RST#` | Yes |
| 36 | `TEST_EN` | Yes |
| 37 | `GPIO3` | Yes |
| 38 | `GPIO4` | Yes |
| 39 | `GPIO5` | Yes |
| 40 | `VDD105_4` | Yes |
| 41 | `GND_7` | Yes |
| 42 | `VCCH_VCC33_2` | Yes |
| 43 | `GPIO6` | No |
| 44 | `GPIO7` | No |
| 45 | `VDD105_5` | Yes |
| 46 | `VDDSUS_VSUS105_3` | Yes |
| 47 | `VDD105U_1` | Yes |
| 48 | `URXP0` | Yes |
| 49 | `URXN0` | Yes |
| 50 | `VCCLU_VCC25U_2` | Yes |
| 51 | `UTXP0` | Yes |
| 52 | `UTXN0` | Yes |
| 53 | `VDD105U_2` | Yes |
| 54 | `UTXN1` | Yes |
| 55 | `UTXP1` | Yes |
| 56 | `VCCLU_VCC25U_3` | Yes |
| 57 | `URXN1` | Yes |
| 58 | `URXP1` | Yes |
| 59 | `VDD105U_3` | Yes |
| 60 | `REXT` | Yes |
| 61 | `VCCLCK_VCC25CK` | Yes |
| 62 | `XI` | Yes |
| 63 | `XO` | Yes |
| 64 | `PECLKP` | Yes |
| 65 | `PECLKN` | Yes |
| 66 | `VDD105_6` | Yes |
| 67 | `PERX0P` | Yes |
| 68 | `PERX0N` | Yes |
| 69 | `VCCLP_VCC25P_2` | Yes |
| 70 | `PETX0P` | Yes |
| 71 | `PETX0N` | Yes |
| 72 | `VDD105P_1` | Yes |
| 73 | `PETX1P` | Yes |
| 74 | `PETX1N` | Yes |
| 75 | `VCCLP_VCC25P_3` | Yes |
| 76 | `PERX1P` | Yes |
| 77 | `PERX1N` | Yes |
| 78 | `PERX2P` | Yes |
| 79 | `PERX2N` | Yes |
| 80 | `VCCLP_VCC25P_4` | Yes |
| 81 | `PETX2P` | Yes |
| 82 | `PETX2N` | Yes |
| 83 | `VDD105P_2` | Yes |
| 84 | `PETX3P` | Yes |
| 85 | `PETX3N` | Yes |
| 86 | `VCCLP_VCC25P_5` | Yes |
| 87 | `PERX3P` | Yes |
| 88 | `PERX3N` | Yes |
| 89 | `GND` | Yes |

Pin directions, voltage tolerances, required bias, and electrical limits are not established by this table. Do not interpret an absent MSI net record as a manufacturer designation of NC.
