# PinePhone Flex Breakout Board

Flex PCB breakout board for the PinePhone from Pine64.

![Board Top](/pictures/paper_1to1.JPG)
![Board Outside View](/pictures/paper_outside.JPG)

## Overview

The PinePhone is an **smartphone** that supports major Linux for mobile distributions. [Pine64 - PinePhone](https://www.pine64.org/pinephone/)

### Get It from Pine64 Store

Pine64 has released an awesome kit that includes the flex board and screws to secure it onto the PinePhone. You can order this at: [PinePhone Breakout Flex Board](https://pine64.com/product/pinephone-flex-break-out-board/?v=0446c16e2e66)

## Expansion Port

The PinePhone exposes power, an interrupt pin, and I²C port on the back of it. This flex board was designed to expose these pins outside of the PinePhone even with the back cover on.

![Paper PCB 1:1 Scale](/pictures/paper_1to1.JPG)
![Paper PCB Outside View](/pictures/paper_outside.JPG)

### Design Approach

As far as I know, there are no CAD files available for the original board. I had to measure directly on the PinePhone to create this prototype, then use the method of printing the PCB in 1:1 scale for measurements.

## Pogo Pins

The PinePhone exposes power, interrupt, and I²C port via a set of 6 pogo pins that stick out on the back.

![Pogo Pins](/pictures/pogopins.JPG)

### Pinout Status

The schematic from Pine64 is not very clear and does not state which I²C pin is which, so this is still to be confirmed. Once I know which pin is DATA and which is CLK, I will update the design with proper labeling.

![Pogo Pins Layout](/pictures/layout.jpg)

## Prototype Information

### Revision 1 (Flex Board)

The prototype is meant to be mounted with screws using the ones already available in the PinePhone, but longer screws are needed for better attachment.

![Flex Boards](/pictures/flex_boards.JPG)
![Positioning on Back](/pictures/flex_positioning.JPG)
![Board Sticking Out](/pictures/flex_outside.JPG)
![Dimensions](/pictures/measurements.JPG)

### Revision 2 (V2 with Pinout)

Updated board file (`breakout_board_flex_v2.dip`) and gerbers (`breakout_board_flex_gerber_v2.zip`) will be added to the project.

![Pinout on Silkscreen](/pictures/pinout_name_silkscreen.jpg)

## Next Steps

This is only 1 part of the prototype. The other part of the system consists of sensor boards that will attach to this breakout board and communicate using the I²C protocol.

![Prototype System](/pictures/prototype.JPG)

## EDA Tools

The design was created using [DipTrace](https://diptrace.com).

## Order from OSH Park

You can order the flex board from OSH Park using this direct link to order the project. [Order from OSH Park](https://oshpark.com/shared_projects/iJymtIab)

![OSH Park Badge](https://oshpark.com/packs/media/images/badge-5f4e3bf4bf68f72ff88bd92e0089e9cf.png)

**Remember to order it as a Flex Board!**

## Design Tools

- **DipTrace** — Designed and exported using DipTrace open-source EDA suite

## License

Released under the Creative Commons Attribution 3.0 Unported License: https://creativecommons.org/licenses/by/3.0/
