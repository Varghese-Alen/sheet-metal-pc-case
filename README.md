# Sheet Metal PC Case

A sheet metal enclosure that makes its structure part of its appearance. The almond sides become feet, handles and vents. A charcoal wrap joins the front, roof and floor, with ordinary fasteners holding the chassis together.

**Status: digital prototype.** The geometry is checked; a physical prototype is the next stage.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/pc-case-01-cover-dark.webp">
  <img src="media/pc-case-01-cover-light.webp" alt="Front three-quarter view of the almond and charcoal sheet metal PC case">
</picture>

## What the project demonstrates

- **Product form with a mechanical purpose.** The side silhouette, capsule vents and lower step are part of the sheet geometry, not added trim.
- **A resolved digital layout.** The design accounts for motherboard mounting, component envelopes, the rear card interfaces, selected front connectors and space for cables and tools.
- **Detail beyond the exterior.** A concealed carrier supports the USB modules. The documentation covers mounting stacks, screw access, finish allowances and the checks needed before making a full case.

[Read the illustrated design story](docs/design-story.md) or [watch the eight second design animation](media/pc-case-design-animation.mp4). The animation explains panel relationships; it is not a physical assembly test or a simulation result.

## Start with the right files

[Getting Started.md](Getting%20Started.md) explains what each file is for and how to approach a first prototype.

| File | Use it for |
| --- | --- |
| [Assembly STEP](engineering/CAD/Sheet%20Metal%20PC%20Case%20Assembly.step) | Inspect the assembled layout, nominal hardware and simplified computer component envelopes. |
| [Sheet Parts STEP](engineering/CAD/Sheet%20Metal%20PC%20Case%20Sheet%20Parts.step) | Inspect the 19 main sheet instances in their formed assembly positions, including optional supports. |
| [Drawings and Build Guide](engineering/Sheet%20Metal%20PC%20Case%20Drawings%20and%20Build%20Guide.pdf) | Study 41 A3 pages of reference developments, dimensions, bends, assembly and qualification notes. |
| [Front I/O notes](engineering/IO-ASSEMBLY.md) | Review selected connectors, mounting, routing and complete chain tests. |
| [Sheet BOM](engineering/sheet-parts-bom.csv) and [hardware BOM](engineering/hardware-bom.csv) | Review planning quantities, materials and purchased hardware. |
| [Engineering reference ZIP](https://varghese-alen.github.io/downloads/sheet-metal-pc-case-reference.zip) | Download the same 24 files as engineering/ in one 5.8 MB archive. |

This is a **formed geometry and reference documentation release**, not a complete fabrication kit. STEP is the only supplied design format. Cutting files, automatic unfolding and the original feature tree are not included. A fabricator must develop and qualify their own patterns using the formed geometry and controlling dimensions. Do not trace pictures or scale PDF artwork for cutting.

## Design scope

The main outline is 302 × 410 × 520 mm. Allow 306.8 × 422 × 520 mm including screw heads and the rear rail. The 19 main sheet instances represent 18 designs; the side fan bridge and two graphics card support pieces are optional.

The layout targets ATX, microATX and Mini ITX boards. These are not guaranteed combinations: real mounting holes, rear interfaces, components and cables need checking. The default front panel has two USB C ports, two USB A ports, power and stereo audio. Each C port requires its own supported Type E host connection. Audio extends a rear stereo output, not a microphone input or a motherboard audio header.

## Evidence and the next prototype

Both STEP files reopen as valid solids: 290 solids in the reference inclusive assembly and 19 in the sheet file. Existing assembly, clearance and routing records remain available with their original digital scope. They are not new physical tests.

The next build must qualify bending, finished fit, connector operation, electrical bonding, temperatures and loads. The documented 0.4572 mm PCI setback discrepancy needs a real rear interface gauge. Handles remain unrated and limited to an empty case until physically load tested. Preserve the power supply's protective earth and never modify the supply or improvise mains wiring. The guide contains the detailed qualification plan.

## Pictures and motion

Seven views of the design are in media/. The short animation explains how the panels relate.

The pictures show the digital design, not a built case. Vent glow is external studio illumination. Interior components are simplified reference shapes. The flat view is a development illustration, not a cutting nest or download. Exploded views and motion omit computer references, optional supports and most loose hardware; group movements are not validated assembly paths.

## Licence

The project is shared under the [CERN Open Hardware Licence Version 2, Permissive](LICENSE.txt), identified as CERN-OHL-P-2.0. Commercial use is allowed under its terms. Keep the [required notices](NOTICE.md), identify changes and preserve the qualification information. There is no warranty.

Supplier documents, product names and specifications remain their owners' material and are not relicensed here.

## Author

Designed by [Alen Mammen Varghese](https://varghese-alen.github.io). Read the full write up on [my site](https://varghese-alen.github.io/#/project/sheet-metal-pc-case), or write to me at [alen@gimli.works](mailto:alen@gimli.works).
