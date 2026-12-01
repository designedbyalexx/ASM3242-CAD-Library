# Validation and source provenance

## Sources
- Clevo X170SM service manual, July 2020, schematic B-35, PDF page 92 in the ManualsLib download, U39. Source listing: https://www.manualslib.com/manual/4640123/Clevo-X170sm.html?page=91
- MSI MS-7D89 revision 1.2 GenCAD BoardView, U21, device `asm3242-rh-1`, footprint `QFN88_TSMDQ213`. Extracted CAD SHA-256: `c11fb44f896c04699f09542c811af8cb33fb86b7efdd6e27931c791f4806940c`. Source identification: https://www.repairlap.com/threads/msi-mpg-z790-carbon-wifi-ms-7d89-boardview.25905/ . No raw BoardView, OEM schematic, screenshots of those documents, or copied netlist records are distributed here.
- ASMedia public product specifications: https://www.asmedia.com.tw/ (ASM3242). Full manufacturer datasheet and exact mechanical tolerances not available to this project.

## Validation
- Release packaging rechecked that the symbol has 89 unique pin numbers, that all pin names match the reconstructed pinout CSV, and that the footprint has pads 1–89 exactly once. These are consistency checks, not fresh independent validation of the physical chip.
- Prior source comparison identified 84 of 89 pins with MSI net records. Pins 17, 18, 19, 43 and 44 have no exported net node. Exact functions, pin types and required connections are not established for every pin.
- Nominal body 10 x 10 mm; pitch about 0.400 mm; peripheral copper 0.7874 x 0.2032 mm; exposed copper pad 5.4102 mm square; solder mask expansion 0.0508 mm per edge. These are reconstructed PCB lands, not physical chip terminal dimensions or manufacturer tolerances.
- Original BoardView unit interpretation: 1000 units/inch; local coordinates normalized to top-view pin 1 upper left. Normalized x = source y * 0.0254 mm, normalized y = source x * 0.0254 mm. Nominal mask web about 0.0952 mm; verify fabrication limits.
- EasyEDA Pro native import visually demonstrated by the project owner: symbol placement, PCB footprint placement and lightweight STEP rendering. Exact imported dimensions, mask/paste and every symbol-to-pad mapping were not independently measured in the editor. Native KiCad import not tested.
- Electrical pin types unspecified; ERC cannot establish electrical correctness. Firmware, power sequencing, strapping, decoupling, thermal performance, electrical limits and signal integrity remain unverified. Exposed-pad solder paste omitted intentionally; thermal vias and stencil pattern must be designed separately.
- STEP model is approximate, with estimated 0.85 mm body height, and is not intended for precise mechanical qualification.

No claim of ASMedia endorsement, manufacturing approval, or successful USB operation is made.
