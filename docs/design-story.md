# Sheet metal PC case

I designed a PC case around a simple idea: let the sheet metal do more of the work. The sides become feet, handles and vents; a single dark wrap ties the body together.

Status: Designed and simulated, first build is next

Focus: Product form, mechanical layout, component integration and reference documentation

![Front three-quarter view of the almond and charcoal case](../media/pc-case-01-cover-light.webp)

Fig. 1. A complete digital enclosure, built around a small family of folded parts.

The design is digitally checked; physical prototype validation is the next stage.

## One panel, several jobs

I wanted the case to have a recognisable silhouette without relying on extra trim. The almond sides extend below the body to form feet and above it to form the handle openings. The charcoal wrap brings the front, roof and floor together.

![Side view showing integral feet, forward handle and capsule vent](../media/pc-case-02-side-view-light.webp)

Fig. 2. The feet, handle opening and vent belong to the same side plate.

The lower step is formed into the metal, not attached afterwards. It changes how the light catches the side and makes the transition to the feet feel deliberate. The vent follows the same idea: repeated round holes, interrupted by solid capsule bands.

![Almond side panel with round vent holes and warm external backlighting](../media/pc-case-03-capsule-vent-light.webp)

Fig. 3. Round holes and solid bands give the vent its capsule pattern.

<details>
<summary>A closer look at the sides</summary>

- Each side has 546 round holes, 3.5 mm across. The pattern is a design for ventilation, not evidence of measured cooling performance.
- The warm glow in the close view comes from external studio illumination. There are no installed lights in the model.
- The integrated handles are not load rated. Use them only for an empty case until physically load tested.

</details>

## Make room for more than the parts

A motherboard outline is only the beginning. Cables need room to turn, plugs need room to enter, and fasteners still need to be reached. I worked around those spaces as well as the component bodies.

![One side removed to show simplified computer component envelopes](../media/pc-case-07-inside-light.webp)

Fig. 7. One side removed; the computer parts are simplified layout references.

The interior view shows that layout rather than a particular branded computer. Keeping the reference parts simple makes the important relationships easier to see: board to rear panel, graphics card to front, power supply to cable space.

<details>
<summary>Component targets and space reservations</summary>

- The layout targets ATX, microATX and Mini ITX boards. Confirm the chosen board’s mounting holes, connector positions and rear interfaces; do not install unused standoffs.
- Graphics card envelope: 340 × 150 × 65 mm, plus a separate 35 mm connector reserve. Cooler height target: 170 mm. Actual cable bends and neighbouring components still need checking.
- ATX power supply depth: 140 to 180 mm, with 60 mm reserved for cables. Bottom and rear fan targets are 140 mm; the optional side fan is 120 mm. These are not guaranteed component combinations.
- Main outline: 302 × 410 × 520 mm. Allow 306.8 × 422 × 520 mm including screw heads and the rear rail. E-ATX boards and radiators are not claimed configurations.
- The interior picture hides one side and the optional side fan and its bridge. The other computer shapes are dimensional references, not detailed manufacturer models.

</details>

## A simple strip with a lot behind it

Power, four USB ports and stereo audio sit in one vertical panel. The visible arrangement is simple. Behind it, each connector has its own mounting, clearance and cable requirements.

![Isolated vertical fascia with power, two USB C ports, two USB A ports and stereo audio](../media/pc-case-04-front-io-light.webp)

Fig. 4. A quiet front face, with the connection details kept behind it.

The USB modules share a concealed carrier rather than relying on the thin face panel alone. The design also accounts for plug access, screw engagement and cable restraint. Those small details are what turn a row of openings into a connection layout.

<details>
<summary>Connections and their limits</summary>

- Each USB C socket uses a separate Newnex U4S5C01C08-010 cable and Delock 67234 adapter to an independent supported Type E host. If only one host is available, develop the documented single C configuration rather than using a splitter.
- The two USB A sockets use Newnex USR2-AA-1M leads and one Delock 82941 adapter to a two port 19 pin header.
- The FRONTX P0902_036 audio lead extends a rear stereo output. It is not a microphone input, a motherboard audio header connection or an amplifier.
- Use standard 5 V host operation. Complete chain speed, certification, PD, alternate display functions, USB4 and Thunderbolt capability are not claimed. Test enumeration, current, plug orientations and hot plugging on the complete connected chain.
- The image isolates the fascia and simplified connector allocations. The carrier, surrounding shell and some fixings are hidden. [Read the I/O notes](../engineering/IO-ASSEMBLY.md) for actual mounting stacks, finish allowances, plug limits and cable support.

</details>

## Design for the bend and the screwdriver

The model contains 19 main sheet pieces from 18 designs, including three optional support pieces. Most of the shape comes from the folds and the way those pieces meet, rather than from additional decorative parts.

![Development illustration of nineteen main sheet pieces at one common scale](../media/pc-case-05-flat-parts-light.webp)

Fig. 5. A study of the 19 main pieces before forming, not a cutting file or nest.

I worked through the joints as part of the design: screw lengths, washer clearance, the rear card rail and access for assembly. A clean outside is only useful if the inside can be put together and serviced.

![Main enclosure panels separated to show their relationships](../media/pc-case-06-exploded-view-light.webp)

Fig. 6. The main sheet groups, with optional supports and most loose hardware omitted.

<details>
<summary>Manufacturing reference, not cutting instructions</summary>

- The sides are 1.5 mm aluminium and the fascia is 1 mm aluminium. The wrap, rear and tray use 1 mm steel; the nutstrip and optional graphics card support use 3 mm steel. The sheet BOM identifies the smaller parts.
- The provisional wrap development is about 1,238 mm long. A fabricator must confirm brake capacity, segmented tool access, material, bend allowances, springback and finish before making a full set.
- The release contains formed STEP geometry and reference drawings. Flat cutting files and automatic unfolding are not supplied. A fabricator must develop and qualify their own cutting patterns; do not trace the illustration or scale PDF artwork for cutting.
- The guide includes reference alternatives and test coupon dimensions. These are not additional STEP parts. Choose the required configuration rather than counting every alternative as another installed piece.
- Deburr handles, vents and cable passages. Protect bare steel from corrosion, allow for coating thickness and keep specified bonding faces and connector seats clear.

</details>

## See how the shell is organised

The main panel groups separate and return in this short design animation. It is a quick way to see how the side plates, wrap, tray and rear frame relate.

[Watch the eight second design animation](../media/pc-case-design-animation.mp4)

![Animation poster](../media/pc-case-animation-poster.webp)

The motion is illustrative, not a validated assembly path or a physics simulation. Computer reference parts, optional supports and most loose hardware are omitted so the main structure stays readable.

## Evidence, not just an image

The result is more than an exterior model. It includes the formed parts, selected connection hardware, assembly notes, purchasing references and a drawing set. The exported geometry has been reopened and checked; the documentation keeps the remaining physical questions explicit.

- Two valid STEP exports: the reference inclusive assembly and the 19 formed sheet instances.
- Coordinated mounting and connection details, including a concealed USB carrier and documented cable space.
- A 41 page A3 guide covering reference dimensions, bends, interfaces and the qualification plan.

One small rear interface discrepancy is deliberately left visible in the notes. More decimal places would not settle it. A real bracket, card and slot cover in a physical gauge will.

<details>
<summary>What the digital checks do and do not establish</summary>

- Fresh STEP imports contain 290 valid solids in the assembly and 19 in the sheet file. The assembly includes hardware and component reference envelopes, so its total volume is not enclosure material volume or mass.
- Earlier assembly, clearance and cable routing records are retained with their original scope. They are not new physical tests, and they do not establish universal hardware compatibility.
- The documented PCI bracket setback difference is 0.4572 mm. Qualify the rear interfaces with a physical gauge, real brackets, cards and slot covers before final metalwork.
- The first prototype must establish forming accuracy, finished component and connector fit, electrical operation, bonding continuity, temperatures under load and structural capacity. Powder coating is insulating, so measure continuity on the finished assembly.
- Preserve the power supply’s protective earth. Never open, drill or modify the supply or improvise mains wiring. Get qualified electrical help where needed. The handles remain unrated and limited to empty case handling until tested.

</details>

## Explore the design

I am sharing the formed geometry and the reference material so you can inspect the layout, understand the decisions and adapt the design. This is a planning reference release, not a complete fabrication kit.

[Download the engineering reference package (ZIP, 5.8 MB)](https://varghese-alen.github.io/downloads/sheet-metal-pc-case-reference.zip)

- [Reference drawings and build guide (PDF)](../engineering/Sheet%20Metal%20PC%20Case%20Drawings%20and%20Build%20Guide.pdf)
- [Sheet parts list](../engineering/sheet-parts-bom.csv) and [hardware list](../engineering/hardware-bom.csv)
- [Project files on GitHub](https://github.com/Varghese-Alen/sheet-metal-pc-case) and [getting started](../Getting%20Started.md)

The two STEP files contain solid geometry in assembled or formed positions. They do not carry the original feature tree, sketch constraints or an automatic link to flat patterns. Cutting files are not included; manufacturing development and shop qualification remain part of the next stage.

## The next useful step

The most useful decisions in this project were often the small ones: where a screw can be reached, what sits behind a port, and how much room a cable needs after the connector has fitted.

The next step is a first physical prototype, beginning with forming tests and the rear interface gauge. That is where the digital assumptions meet a workshop’s tools and real hardware.

Most of what I design ends up on a client’s drive. I wanted this project to be something people could explore and learn from. If you adapt it, [tell me what you changed](https://varghese-alen.github.io/#/contact) and what you found.

## Licence

The design is shared under the [CERN Open Hardware Licence Version 2, Permissive](../LICENSE.txt) (CERN-OHL-P-2.0). You may build, adapt, share and sell it under the licence terms. Keep the [required notices](../NOTICE.md), identify modifications and preserve the qualification information. There is no warranty.

Supplier documents, product names and specifications remain their owners’ material and are not relicensed here.
