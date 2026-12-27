# Integrated USB interface — Cuprio Rev A, revision 37

**Prototype review archive, December 27, 2026. Not physically validated or approved for production use. No boards were ordered.**

This is the separate integrated-audio design that supersedes the original external-sound-card interface requirements for this candidate. The owner signed off on the design for prototype review in Cuprio (r37). The original KiCad scaffold in [hardware](../../hardware/) remains unchanged as historical work.

![Cuprio 3D PCB model](../../docs/images/cuprio-rev-a-r37/pcb-3d.png)

![Cuprio routed PCB](../../docs/images/cuprio-rev-a-r37/pcb-top.png)

## Interfaces and implementation

- One USB-C connection supplies power and carries USB 2.0 hub traffic to USB audio (PCM2900C) and CP2102N serial/RTS PTT. No custom firmware, CAT, or RF power circuitry.
- Radio TX microphone and RX external-speaker audio use separate mono 3.5 mm jacks: tip is audio, sleeve is its respective isolated return. Ring is not connected.
- PTT uses a separate RCA connector: center contact is PTT, shell is PTT return. The floating PhotoMOS closure includes default-off logic and an approximately 20-second nominal, non-retriggerable timeout. Verify radio PTT voltage (no more than 12 V for the RCA connector) and switching current before hookup.
- Adjustable transformer-coupled TX and RX, separate radio-side returns, ferrites at cable entries, differential RF shunts, USB ESD protection and fusing. Power is from USB only; marked test points are for probing, not power input.
- Four-layer 100 × 78 mm board, 1.6 mm thickness, 159 parts (54 unique BOM lines). 344/344 connections routed. Cuprio reports zero layout/schematic errors and one advisory: 0.52 mm aggregate USB-C fan-out length difference. The main differential run is closely length matched; the Cuprio routing estimate is approximately 89 Ω, while the generated nominal stack-up report estimates 104 Ω using the rule width of 0.18 mm, rather than the wider routed pair. These are different estimates, not measurements. The factory must verify the actual routed widths, clearances and 90 Ω differential target with its chosen stack-up, and both USB-C orientations must be verified on hardware.

## Mechanical candidate

![Cuprio enclosure render and assembly views](../../docs/images/cuprio-rev-a-r37/enclosure.png)

106.4 × 84.4 × 27.5 mm black PETG FDM case, 2.4 mm wall/floor/lid, M3 screws and heat-set inserts, stick-on feet, external connector labels, TX/RX trimmer access and PTT LED opening. Cuprio's model reports zero case-fit errors/warnings; inspect actual component and plug dimensions before printing. PETG is insulating, not an RF shield.

## Archive contents and limits

- [Design reference snapshot](design-snapshot.json): Cuprio's read-only component, pin, footprint, position, routing, via, board and case records at revision 37, plus the case modeling options and lettering edits. This is a reference snapshot, not a native editable KiCad or Cuprio project export. The authoritative editable design remains in Cuprio; its native KiCad and enclosure exports were not downloaded.
- [Manufacturing archive](../../fabrication/cuprio-rev-a-r37/README.txt): owner-downloaded JLCPCB fabrication and assembly output, including Gerbers, drill files, IPC-2581, ODB++, netlist, BOM/CPL and drawings. Outputs are generated artifacts, not replacements for editable CAD. The nonessential Cuprio release identifier was omitted from the vendor README for publication.
- [Checksums](../../fabrication/cuprio-rev-a-r37/SHA256SUMS) verify the archived manufacturing artifacts. BOM and CPL each enumerate 159 distinct matching placements on the top face; the Gerber archive contains four copper layers and plated/nonplated drill files.

## Unresolved and shelved

No physical bench, radio, RFI or enclosure-fit tests have been done. Cuprio's partial simulation cannot establish USB enumeration or PTT operation. In the design review the simplified audio model and idealized PTT state model were encouraging, but 30 parts were omitted by the simulator. The actual radio cable continuity, microphone/audio levels, PTT open-circuit voltage/current, reset/arming/timeout and USB enumeration must be checked on a future prototype.

The manufacturing quote revealed two via-in-pad locations requiring fill and cap. At the December 27, 2026 quote check, JLCPCB had temporarily suspended epoxy-filled vias for 4-layer boards; its copper-paste alternative added $337.28. JLCPCB quoted $388.02 for five bare boards with copper-paste-filled/capped vias and impedance control, before shipping and assembly; Seeed quoted $188.49 plus $30.30 estimated US shipping for five bare boards with resin plug and impedance options (copper cap and final engineering review unconfirmed). Both exceed the owner's $100 total budget. Assembly quotes were not finalized. No order was placed. Fabrication is shelved in favor of the already-working 2 m transverter setup. If resumed, consider moving the two vias out of pads, choosing compatible basic-library passives, omitting optional soldered test-post hardware, and quoting a small run.

The lower-cost changes were discussed but **not applied** to this signed-off revision.
