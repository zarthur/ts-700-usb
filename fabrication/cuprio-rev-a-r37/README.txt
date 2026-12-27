ARCHIVE NOTE (December 27, 2026): The statement below about the October 2026
standard process is vendor-generated and dated. The current JLCPCB quote
showed epoxy-filled and capped vias temporarily unavailable on four-layer
PCBs; copper paste fill, impedance control and the other options substantially
increase cost. No manufacturing order was placed; physical validation is
not complete. See the design overview in the repository before any future order.

Signed off by its owner in Cuprio. Check pin functions, ratings and the factory's rules before ordering.
TS-700SP USB interface — Rev A r37: manufacturing files for JLCPCB
Made with Cuprio on 2026-12-27.

100 x 78 mm, 4 layers, 1.6 mm, HASL, green mask.

How to order
  Upload the Gerber zip on the quote page. For assembly, add the BOM and the pick-and-place (CPL) file when asked.
  https://cart.jlcpcb.com/quote

The board fits JLCPCB's standard process (JLCPCB's PCB capabilities page, October 2026).

Fabrication/  What makes the bare board.
  TS-700SP-USB-interface-Rev-A-r37-gerbers.zip      Gerber X2 and Excellon drills, as JLCPCB takes them (start here)
  TS-700SP-USB-interface-Rev-A-r37-ipc2581.xml      IPC-2581 rev C: the whole board in one file, stack-up, copper, drills, parts and netlist
  TS-700SP-USB-interface-Rev-A-r37-odb.tgz          ODB++ v8.1 job, for CAM tools that read it
  TS-700SP-USB-interface-Rev-A-r37-netlist.ipc      IPC-D-356A netlist, for the fab's electrical test
  TS-700SP-USB-interface-Rev-A-r37-fabrication.pdf  Fabrication drawing: dimensions, drill table, stack-up, notes
  TS-700SP-USB-interface-Rev-A-r37-stackup.txt      Stack-up: layers, copper, dielectrics, finish, impedance
  TS-700SP-USB-interface-Rev-A-r37-outline.dxf      Outline and mounting holes (DXF R12), for the enclosure

Assembly/  What puts the parts on.
  TS-700SP-USB-interface-Rev-A-r37-BOM.csv         BOM in JLCPCB's columns, with LCSC part numbers (start here)
  TS-700SP-USB-interface-Rev-A-r37-CPL.csv         Pick-and-place in JLCPCB's format, rotations matched to their library
  TS-700SP-USB-interface-Rev-A-r37-ibom.html       Interactive BOM: find each part on the board, tick it off as placed
  TS-700SP-USB-interface-Rev-A-r37-assembly.pdf    Assembly drawings, a page per side
  TS-700SP-USB-interface-Rev-A-r37-stencil.txt     Stencil: thickness, apertures, what prints poorly, fiducials
  TS-700SP-USB-interface-Rev-A-r37-testpoints.csv  Test points and probe targets, net by net, with sides
  TS-700SP-USB-interface-Rev-A-r37-testpoints.txt  Test point report: coverage and what nothing reaches

Documentation/  What describes it.
  TS-700SP-USB-interface-Rev-A-r37-layers.pdf      Every layer as its Gerber draws it, and a drill map
  TS-700SP-USB-interface-Rev-A-r37-statistics.txt  Board statistics: size, parts, pads, vias, smallest features
  TS-700SP-USB-interface-Rev-A-r37-drc.txt         Design rule check: the rules, and every finding

Positions in every file are in mm from the board's bottom-left corner, y up, as in the Gerbers.
