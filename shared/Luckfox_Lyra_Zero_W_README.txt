Luckfox Lyra Zero W - single-solid rough model
============================================
File: Luckfox_Lyra_Zero_W.SLDPRT
SolidWorks 2025 SP5.0. Updated 2026-12-05.

One solid body, zero surface bodies, one imported geometry feature.
Preserves the source PCB outline, mounting holes and coordinate system.
Major connectors, chips and buttons are simplified to bounding blocks
and joined to the PCB. Small components and connector internal details
are omitted. Intended for enclosure layout, not connector manufacture.

GPIO: 2x20 male pins, 2.54 mm pitch; 2.4 mm insulator, 5.5 mm exposed
pins, 0.5 mm square section, matching the repository RaspberryPiZeroWH
reference geometry. All pins and the insulator are united with the PCB.

Validation: saved and reopened with zero errors/warnings; 1 solid,
0 surfaces. Physical fit has not been tested.

Based on LuckfoxTECH/Luckfox-Lyra-docs official model:
https://github.com/LuckfoxTECH/Luckfox-Lyra-docs
Revision: 323469ae311b79d6b6624a7ce3e805c3147b2a2c
Hardware/3D-Models/Lucfox-Lyra-step.zip
Entry: Lucfox-Lyra-step/Luckfox Lyra Zero W.step
Third-party source license terms apply.

Detailed STEP and generated component/assembly files were removed from
this repository. This standalone SLDPRT needs no external component files.

Port/button refinement (2026-12-05):
Added rounded USB-C openings and simplified tongues, FPC and TF slot
recesses, and two side-facing button caps directed outward toward the board edge. These are
approximate visual details within the rough component envelopes, not
manufacturer connector geometry. The model remains one connected solid.
Body validity check passed; save/reopen errors and warnings are zero.


Type-C outer shells also use rounded capsule cross-sections, not rectangular
blocks. Both button axes point along +Y, parallel to the PCB, toward the
same board edge as the USB-C openings. Reopened and validated: 1 solid,
0 surfaces, valid body, zero save/open errors and warnings.

PCB edge correction: removed material outside the original PCB XY bounds
within the PCB thickness (-1.6441 to 0 mm). Connector and button bodies
above the PCB retain their outward projection; no added PCB support tabs.
Validated after reopen: one valid solid, zero surface bodies, no errors.
