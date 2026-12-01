<div align="center">

# PCB Logbook

**A centralized, version-controlled archive of custom PCB designs — schematics, board layouts, and fabrication-ready outputs.**

![KiCad](https://img.shields.io/badge/EDA-KiCad%2010-314CB0?logo=kicad&logoColor=white)
![Projects](https://img.shields.io/badge/projects-3-2ea44f)
![Focus](https://img.shields.io/badge/focus-power%20electronics-orange)
![Status](https://img.shields.io/badge/status-active-brightgreen)

</div>

---

## Overview

This repository documents my hardware design work end to end. Each project is self-contained and includes the full KiCad source (schematic, PCB layout, project file) along with a Gerber package ready to send to a PCB manufacturer.

The collection focuses on **power modules and supply systems**, with a growing set of small embedded and lighting circuits.

## Projects

| Project | Description | Key Components | Output |
|---|---|---|---|
| [**AC to DC Converter**](./AC%20to%20DC%20converter) | Rectifier-based AC-to-DC conversion stage with filtering and status LEDs | 1N4007 bridge/diodes, 1000 µF bulk capacitor, screw terminals | Schematic · Layout · Gerbers |
| [**Transformerless Power Supply**](./Transformeless%20power%20supply) | Capacitive-dropper supply with Zener regulation and LM7805 regulated rail | X-rated 2.2 µF dropper, Zener diodes, 2× LM7805, 1N4007 rectifier | Schematic · Layout · Gerbers |
| [**LED Light Project**](./LED%20Light%20Project) | Multi-LED lighting board with current-limiting resistors and header connectors | 4× LED, 220 Ω resistors, 1×04 headers | Schematic · Layout · Gerbers |

## Repository Structure

```text
PCB-logbook/
├── AC to DC converter/
│   ├── ACtoDCconverter.kicad_pro        # KiCad project
│   ├── ACtoDCconverter.kicad_sch        # Schematic
│   ├── ACtoDCconverter.kicad_pcb        # Board layout
│   └── AC_to_DC_converter_Gerbers.zip   # Manufacturing files
├── LED Light Project/
│   └── …                                # Same layout as above
├── Transformeless power supply/
│   └── …                                # Same layout as above
├── .gitignore                           # KiCad-aware ignore rules
└── README.md
```

## Getting Started

### Requirements

- [KiCad 10.0](https://www.kicad.org/download/) or newer (files were created with KiCad 10.0)

### Open a design

```bash
git clone https://github.com/<your-username>/PCB-logbook.git
cd PCB-logbook
```

Then open the project's `.kicad_pro` file in KiCad. From there you can edit the schematic, update the PCB, run ERC/DRC, and generate a 3D view.

### Order a board

Each project folder contains a `*_Gerbers.zip`. Upload it directly to your fabricator of choice (JLCPCB, PCBWay, OSH Park, etc.). The boards use a standard **1.6 mm** FR-4 stackup.

> Tip: always re-run DRC and review the Gerber output in a viewer before ordering, especially after making edits.

## Safety Notice

> ⚠️ **Mains-connected designs can be lethal.**
> The AC-to-DC converter and the transformerless supply are designed to interface with mains voltage. The transformerless design in particular is **non-isolated** — the entire circuit, including its output, can be at line potential.
>
> - Do **not** touch the circuit while it is powered.
> - Use proper enclosures, fusing, and creepage/clearance for your region's mains voltage.
> - Test using an isolation transformer.
> - Only build these if you are experienced and comfortable working with mains electricity.
>
> These designs are provided for educational purposes, without warranty.

## Design Workflow

1. **Capture** — schematic entry and ERC in KiCad
2. **Layout** — component placement, routing, and DRC
3. **Export** — Gerber and drill files packaged per project
4. **Validate** — bring-up, measurements, and revision notes

## Roadmap

- [ ] Add rendered schematic and 3D board previews to each project
- [ ] Include a BOM (CSV) and per-project README with specs and test results
- [ ] Document revision history and lessons learned per board
- [ ] Add bring-up measurements (ripple, regulation, efficiency)

## Contributing

This is a personal logbook, but feedback is welcome. If you spot a design issue or have a suggestion, please open an issue or pull request.

## License

No license has been specified yet. Until one is added, all rights are reserved by the author. Consider adding a hardware-friendly license such as [CERN-OHL](https://ohwr.org/cern_ohl_s_v2.txt) or [MIT](https://opensource.org/licenses/MIT) to define how others may reuse these designs.

---

<div align="center">

Designed by **MZ Tech Solutions**

</div>
