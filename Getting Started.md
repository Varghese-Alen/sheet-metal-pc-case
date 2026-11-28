# Getting started with Sheet Metal PC Case

## 1. Decide what you want to do

**Explore the design:** read the [illustrated story](docs/design-story.md), open the [reference guide](engineering/Sheet%20Metal%20PC%20Case%20Drawings%20and%20Build%20Guide.pdf), then inspect the STEP files in a compatible viewer.

**Plan an adaptation or prototype:** work through the checks below with your fabricator and the real computer parts. This release is a digital reference, not a qualified fabrication kit.


## 2. Understand the two models

- [Assembly STEP](engineering/CAD/Sheet%20Metal%20PC%20Case%20Assembly.step): 290 valid solids including nominal fasteners and simplified component envelopes. Computer shapes are space reservations, not parts to manufacture. The assembly volume is not the case's material volume or mass.
- [Sheet Parts STEP](engineering/CAD/Sheet%20Metal%20PC%20Case%20Sheet%20Parts.step): 19 main sheet instances in their formed positions, representing 18 designs. Three support pieces are optional. The file is not a collection of flat blanks.

Units are millimetres. Front is −Y, rear +Y, up +Z and component access is from +X. The main outline is 302 × 410 × 520 mm; screw heads and the rear rail extend the complete envelope to 306.8 × 422 × 520 mm.

STEP carries solid geometry, not the original sketches, constraints, feature tree or automatic flat pattern links. No STL is necessary for this release. The reference drawings and illustration are not cutting instructions. Alternative fascias and process coupons are reference configurations rather than additional supplied STEP parts.

## 3. Read the documents before buying parts

Start with [engineering/README.md](engineering/README.md), the guide, [assembly notes](engineering/ASSEMBLY-NOTES.md) and [I/O notes](engineering/IO-ASSEMBLY.md). Then review:

- sheet-parts-bom.csv for part families, materials and gauges.
- hardware-bom.csv and purchased-components.csv for planned hardware and purchased components. Do not count overlapping purchasing entries twice.
- bend-schedule.csv and joint-schedule.csv for nominal bends and joint stacks.
- validation-summary.json and export-validation.json for the scope of the digital checks.

All these files are in engineering/. Their archive copy is the [reference ZIP](https://varghese-alen.github.io/downloads/sheet-metal-pc-case-reference.zip) on my site. The nested archive contains exactly the same 24 files under a single Sheet Metal PC Case folder. Do not combine this release with an older download and assume the records still agree.

## 4. Choose a configuration around actual hardware

The board targets are ATX, microATX and Mini ITX. Install only the standoffs required by your chosen board. Check the real rear shield, card brackets and slot covers. **The 0.4572 mm PCI bracket setback discrepancy requires a physical rear interface gauge before final metalwork.**

Confirm the graphics card and its cable bends, cooler, power supply and cables, fan positions and drive fasteners. The specified envelopes are design targets, not a universal compatibility promise. Eight screw/reference-envelope intrusions are recorded for the SSD and power supply; check actual penetration and screw lengths. Do not blindly shorten the required thread engagement or drive screws into protected internals.

For the default front panel, each USB C port requires a separate supported Type E host connection. One available host calls for the documented single C configuration, not a splitter. The USB A pair uses one two port 19 pin header. The audio lead extends a rear stereo output, not a microphone input or motherboard audio header. Test complete connected chains in standard 5 V operation; do not assume end to end speed, certification, PD or alternate display support from a connector shape.

## 5. Develop the manufacturing information with the shop

Give the fabricator the formed geometry, reference guide, materials, finish intent and the chosen configuration. Ask them to develop their own cutting patterns and forming sequence using the actual stock and tooling. Cutting files and automatic unfolding are not supplied. Do not scale or trace PDF pages or the flat illustration for cutting.

Confirm bend allowances, radii, springback, grain direction, kerf and coating thickness on test coupons before a full case. The provisional wrap development is about 1,238 mm long, so confirm brake capacity and segmented tool access early. The reference coupon and alternate fascia dimensions need shop development; they are not a separate ready to cut set.

Coordinate any change across the formed geometry, shop patterns, interfaces, dimensions, BOMs and checks. Preserve the required notices and document modifications when sharing an adaptation.

## 6. Qualify the first physical build

Use the guide's checklist to plan and record:

- Forming accuracy, joints, tool access, finished holes, edge treatment and coating gaps.
- Actual board, rear shield, card, cooler, drive, power supply and cable fit.
- Connector seating, thread engagement, plug clearance, cable restraint and complete electrical operation.
- Bonding continuity after finishing. Paint and powder coating can insulate intended contacts.
- Temperatures with the real system under load and suitable fan arrangements.
- Structural integrity and handling loads. Handles remain unrated; empty case use only until tested.

Preserve the power supply's protective earth. Never open, drill or modify the supply or improvise mains wiring. Use qualified electrical help where appropriate. Digital checks and images do not replace these tests.

## Licence and sharing

Read [LICENSE.txt](LICENSE.txt) and [NOTICE.md](NOTICE.md). The design uses CERN-OHL-P-2.0. It is supplied without warranty. Keep notices, identify changes and retain the qualification information. Supplier specifications are linked references, not material relicensed by this project.
