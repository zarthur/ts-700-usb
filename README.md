# TS-700SP USB interface — Rev A

## Integrated USB-audio prototype (December 2026)

![Cuprio Rev A PCB 3D rendering](docs/images/cuprio-rev-a-r37/pcb-3d.png)

![Cuprio Rev A routed PCB](docs/images/cuprio-rev-a-r37/pcb-top.png)

![Cuprio Rev A PETG enclosure](docs/images/cuprio-rev-a-r37/enclosure.png)

The latest design is a separate, owner-reviewed Cuprio prototype with integrated USB audio, USB serial/isolated PTT, transformer-isolated adjustable TX/RX, RF filtering, separate 3.5 mm audio connectors and RCA PTT. It is a 100 × 78 mm four-layer PCB with all 344 connections routed and a modeled screw-down enclosure.

- [Design overview, board images and reference snapshot](design/cuprio-rev-a-r37/README.md)
- [Signed-off r37 fabrication and assembly archive](fabrication/cuprio-rev-a-r37/README.txt)

**Status:** Design review is complete; hardware validation has not been performed. No manufacturing order was placed. Fabrication is deferred because quotes exceeded the intended budget.

## Original external-sound-card project (historical baseline)

Work in progress: original requirements and evidence baseline; no validated circuit or production release.

The interface retains an external USB sound card, adds USB-C serial/PTT control, and uses adjustable transformer-coupled TX/RX audio. Radio frequency and mode remain manual. TRRS radio cables must be connected and disconnected with the radio off.

Start with [design requirements](DESIGN.md), the [implementation playbook](docs/implementation-plan.md), [task status](docs/status.md), and the original [plan](PLAN.md). [Research](docs/research-solutions.md) contains source-linked proposals, not fresh bench measurements.

## Toolchain

See [repository automation](docs/repository-automation.md) for the PR governance and merge workflow.

KiCad 10.0.6 was observed on September 12, 2026. Run `python3 scripts/check-toolchain.py` to locate KiCad and inspect required CLI capabilities. Set `KICAD_CLI` to an executable path if automatic discovery fails. The macOS fallback is `/Applications/KiCad/KiCad.app/Contents/MacOS/kicad-cli`; this is discovery documentation, not a CAD library reference.

Standard symbols, footprints and 3D models are bundled in the app's `Contents/SharedSupport` on this installation. Future project library/model paths must use project-relative paths or KiCad's versioned library variables.

## Current gates

Actual radio/cable and sound-card measurements, exact connector selection, timeout policy and manufacturing-provider inputs remain unresolved. Documentation/provisional models can progress; dependent freezes cannot. CAD consistency is not proof of analog behavior or RF immunity.
