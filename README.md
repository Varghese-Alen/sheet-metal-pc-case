# Sheet Metal PC Case

A sheet metal enclosure that makes its structure part of its appearance. The almond sides become feet, handles and vents. A charcoal wrap joins the front, roof and floor, with ordinary fasteners holding the chassis together.

**[Project page](https://varghese-alen.github.io/#/project/sheet-metal-pc-case) · [Getting started](Getting%20Started.md) · [Drawings and build guide](engineering/Sheet%20Metal%20PC%20Case%20Drawings%20and%20Build%20Guide.pdf) · [Download](https://github.com/Varghese-Alen/sheet-metal-pc-case/archive/refs/heads/main.zip)**

**Status: designed and simulated, first build is next.** The fit is checked in CAD, and the airflow and heat in simulation.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/pc-case-01-cover-dark.webp">
  <img src="media/pc-case-01-cover-light.webp" alt="Front three-quarter view of the almond and charcoal sheet metal PC case">
</picture>

## What the project demonstrates

- **Product form with a mechanical purpose.** The side silhouette, capsule vents and lower step are part of the sheet geometry, not added trim.
- **A resolved digital layout.** The design accounts for motherboard mounting, component envelopes, the rear card interfaces, selected front connectors and space for cables and tools.
- **Detail beyond the exterior.** A concealed carrier supports the USB modules. The documentation covers mounting stacks, screw access, finish allowances and the checks needed before making a full case.

[Read the illustrated design story](docs/design-story.md) or [watch the eight second design animation](media/pc-case-design-animation.mp4). It shows how the panels fit around each other.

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

**What you get:** the bent shape of every sheet part in STEP, 41 pages of drawings and the build guide. **What your fabricator adds:** flat cutting patterns, made for their own machines from these shapes and dimensions. Please do not cut from the pictures or from a scaled PDF.

## Design scope

The main outline is 302 × 410 × 520 mm. Allow 306.8 × 422 × 520 mm including screw heads and the rear rail. The 19 main sheet instances represent 18 designs; the side fan bridge and two graphics card support pieces are optional.

The layout targets ATX, microATX and Mini ITX boards. Compare the mounting holes, rear connectors and cables with your own parts before you order. The default front panel has two USB C ports, two USB A ports, power and stereo audio. Each C port requires its own supported Type E host connection. Audio extends a rear stereo output, not a microphone input or a motherboard audio header.

## What is checked, and what is next

| Checked in CAD | Next, on the first case |
| --- | --- |
| Both STEP files open as valid solids: 290 in the assembly, 19 in the sheet file | Bending and the finished fit |
| Fit, clearances and cable routes | Connectors, electrical bonding, temperatures and loads |
| Rear card position, with a known 0.4572 mm PCI setback difference | Compare it with a real rear interface gauge |

## Safety

Use the handles only to lift the empty case until they have been load tested. Keep the protective earth of the power supply. Never modify the power supply or improvise mains wiring. The build guide has the full test plan.

## Pictures

The pictures are renders of the design, with simplified computer parts inside. The light in the vents is studio light. The flat view is an illustration, not a cutting file. The exploded views and the animation leave out the computer parts, the optional supports and most loose hardware.

## Licence

The project is shared under the [CERN Open Hardware Licence Version 2, Permissive](LICENSE.txt), identified as CERN-OHL-P-2.0. Commercial use is allowed under its terms. Keep the [required notices](NOTICE.md), identify changes and preserve the qualification information. There is no warranty.

Supplier documents, product names and specifications remain their owners' material and are not relicensed here.

## Author

Designed by [Alen Mammen Varghese](https://varghese-alen.github.io). Read the full write up on [my site](https://varghese-alen.github.io/#/project/sheet-metal-pc-case), or write to me at [alen@gimli.works](mailto:alen@gimli.works).
