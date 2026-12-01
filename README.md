# ASMedia ASM3242 community CAD library

Unofficial, independently reconstructed schematic symbol, QFN-88 exposed-pad footprint, 3D STEP model and pinout reference for the ASMedia ASM3242 PCIe 3.0 x4 to USB 3.2 Gen 2x2 (20 Gbps) host controller. Intended for KiCad and EasyEDA Pro users. JLCPCB assembly identifier investigated: `C9900202471` (not a verified conventional LCSC catalog entry).

**Release v0.1.1 — experimental, not approved for fabrication.** This is not an ASMedia datasheet or a manufacturer-qualified library. No assembled board has been electrically tested.

## Pinout (all 89 pins)

![ASM3242 top-view pinout](reference/ASM3242_pinout.svg)

[View the complete searchable pin table](reference/PINOUT.md) · [Download the machine-readable CSV](reference/ASM3242_pinout.csv)

## Contents
- `cad/ASM3242_R02.kicad_sym` — 89 numbered pins, including exposed pad.
- `cad/ASM3242_R02.pretty/` — reconstructed copper and mask footprint.
- `cad/ASM3242_QFN88_Lite_R02.step` — lightweight single-body visualization model; individual terminals omitted, height estimated.
- `reference/ASM3242_pinout.csv` — pin names and second-source net presence flag. This flag indicates presence of a net record, not independent validation of the exact signal function.
- `reference/ASM3242_land_pattern.csv` — normalized pad positions and geometry in millimeters.
- `reference/PINOUT.md` and `reference/ASM3242_pinout.svg` — browser-readable numbered pin table and original top-view diagram.
- `reference/VALIDATION.md` — source provenance and limitations.

## EasyEDA Pro
1. Import the KiCad symbol and footprint using File > Import > KiCad.
2. Import the STEP model using File > New > 3D Model, with millimeter units.
3. Edit the imported device in your personal library and associate the footprint and 3D model. The symbol's footprint property is intentionally unassigned in the distributed KiCad library.
4. Create a temporary schematic and PCB, place the device, check all pin-to-pad mappings, dimensions, pin 1 orientation, mask and paste layers, and verify 3D alignment.

For KiCad, add the symbol and footprint libraries through the respective library managers and associate the footprint and STEP model manually. Native KiCad import has not been tested.

## Contributions
Corrections, independent measurements, manufacturer-approved package information and hardware test reports are welcome. Please identify source, component marking/revision, evidence, and specific affected pins or pads. Do not upload third-party confidential or copyrighted documents without permission.

## License
The release owner must select and add a license before publication. Any license should apply only to material the owner has rights to license; third-party source documents are not included.
