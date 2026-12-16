# NevresNesting

**True-shape 2D sheet metal nesting for laser, plasma and CNC shops.**
Works as an **AutoCAD 2020–2027 plugin** and as a **standalone Windows app (Studio)**. One installer, one license.

> 15-day free trial, no credit card. Pro license is a one-time \$99 payment, no subscription.
> Download / buy: https://mustafanevra.gumroad.com/

![Honeycomb nesting of hex nuts on a 2000 mm sheet](honeycomb-nesting.jpg)

*Hex parts with holes, nested on a 2000 mm wide sheet in NevresNesting Studio.*

![Part-in-Hole nesting with usable remnant highlighted](part-in-hole-remnant.jpg)

*Round parts placed inside the holes of the hex parts (manual placement in Studio). The green area is the usable remnant (offcut), which can be saved to stock for later jobs.*

## Download

[![Download Nevres Nesting v1.0.7](https://img.shields.io/badge/DOWNLOAD_NEVRES_NESTING-v1.0.7_(Windows_Setup)-238636?style=for-the-badge&logo=windows&logoColor=white)](https://nevres-license.nevres-license-server.workers.dev/NevresNesting_Setup_1.0.7.zip?src=readme)

## Features

- **True-shape nesting (NFP):** parts are placed by their real geometry, not bounding boxes.
- **Part-in-Hole:** small parts are placed automatically inside holes of larger parts.
- **Common-line cutting:** shared edges between straight-edged parts to reduce cut time and gas use.
- **AutoCAD plugin (2020–2027):** pick parts in your drawing, nest from the ribbon, get the result back in the drawing.
- **Standalone Studio:** open DXF/DWG without AutoCAD, drag & drop parts, manual editing (rotate, snap to contact, duplicate, move between sheets).
- **Multi-material and multi-sheet:** groups by material and thickness, mixed sheet sizes, remnant (offcut) stock reused in later jobs.
- **Reports:** vector PDF work order with sheet weight, net part weight, scrap and yield, plus CSV BOM import.
- **10 UI languages:** TR, EN, DE, FR, ES, IT, PL, HU, SQ, RU.
- **Licensing:** online activation, PC-to-PC transfer, offline license for shops without internet.

## Requirements

- Windows 10 or newer (x64)
- AutoCAD 2020–2027 is only needed for the plugin; Studio runs without it.

## Feedback wanted

This is a young product and I'm actively improving it. If you run a laser/plasma/CNC shop, I'd love to hear:

- which of your real DXF/DWG files nest badly,
- what's missing in your workflow (machine post-processors, labeling, etc.).

Open an issue here or write to **mustafanevres@gmail.com**.

## Links

- Product & download: https://mustafanevra.gumroad.com
- Author: Mustafa Nevres

> Note: this repository holds documentation, release notes and installers only. The source code is closed.




