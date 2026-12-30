# Bill of materials

Everything a Transmitter needs, for both variants. The parts *on* the board are listed in
[`bom.csv`](bom.csv) with LCSC part numbers; this file covers the board as one item and everything
around it. The build itself is described in [`docs/BUILD.md`](../docs/BUILD.md).

## Board

| Item | Notes |
|---|---|
| PCB, revision R2 | 4 layers, 99.5 × 96.0 mm. Gerbers: [`gerber/Gerber_RemotePCB_R2_2026-08-06.zip`](gerber/) |
| Board parts | [`bom.csv`](bom.csv), 50 lines with LCSC part numbers |
| Pick-and-place file | `CPL_RemotePCB_R2_2026-08-06.csv`, for having the board assembled |

There are two ways to get a populated board:

- **Have it assembled**, e.g. by JLCPCB: upload the Gerber archive, `bom.csv` and the
  pick-and-place file.
- **Solder it yourself**, as the boards in the photos were: solder paste through a stencil and a
  hotplate. Several parts are fine-pitch QFN and DFN packages (CP2102N, MPU-6050, MAX98357,
  MAX17048, the regulators), which is not a job for a soldering iron alone.

Notes on single positions in `bom.csv`:

| Ref | Note |
|---|---|
| R500 | Stays empty. It is part of the gain selection of the audio amplifier (MAX98357) |
| J300 | Solder jumper on GPIO 0 (BOOT). Leave it open; see [If uploading gets stuck](../docs/BUILD.md#if-uploading-gets-stuck) |
| R404 | 10 kΩ from LDO_EN to GND. It keeps the transmitter off while the power switch is open |
| LED400, LED401 | No part number in `bom.csv`: any LED in the footprint. LED401 is the charge LED behind the light pipe, green in the photos |
| U700–U707 | JST PH 2.0 connectors. On the one-joystick variant, U702 (JOY RIGHT) can be left out |
| H700 | 9-pin female header, 2.54 mm, standard 8.4 mm body. The display plugs into it |

## Parts around the board

| Part | 1 joystick | 2 joysticks | Notes |
|---|---:|---:|---|
| Display, 3.5" TFT, 320 × 480, ST7796S, SPI, without touch | 1 | 1 | [AliExpress](https://de.aliexpress.com/item/1005006176358299.html), variant 3.5" without touch. The module comes with a metal frame, which is removed |
| Pin header 1 × 9, 2.54 mm, male, 5.9 mm plastic body | 1 | 1 | Not included with the display. Soldered to the display; the body height sets the distance to the board |
| Joystick JH-D400B-M4 (X, Y, twist, button) | 1 | 2 | [AliExpress](https://de.aliexpress.com/item/1005005220920270.html), variant with cables for the twist axis and the button. Its four mounting screws are included |
| Toggle switch LANBOO, 16 mm, 1NO1NC, LED ring 5–24 V | 4 | 4 | e.g. [AliExpress](https://de.aliexpress.com/item/1005012307911387.html) |
| Rotary switch LANBOO LB19, 19 mm, 1NO1NC, green LED 5–24 V, 2 positions **latching**, black handle | 1 | – | [AliExpress](https://de.aliexpress.com/item/1005011946187457.html). The listing also offers spring-return and 3-position versions; neither works as a power switch |
| Rocker switch, round, 15 mm, ON-OFF, 3 pins | – | 1 | [AliExpress](https://de.aliexpress.com/item/4001190014176.html) |
| LiPo 1S 3.7 V, 4000 mAh, 60 × 90 × 5 mm, with protection circuit | 1 | 1 | [AliExpress](https://de.aliexpress.com/item/1005007333102374.html). Comes with bare leads; the connector is crimped on |

The board charges at about 500 mA (set by R402), so a full charge of the 4000 mAh cell takes about
8–9 hours. A cell with protection circuit is required: the board stops charging at 4.2 V, but it
does not protect against deep discharge.

## Fasteners and consumables

| Part | Qty | Used for |
|---|---:|---|
| Heat-set insert M3, Ø 4.2 mm outside, 5.5 mm long | 8 | Top shell: 4 for the board, 4 for the housing screws |
| Screw M3 × 3, hex socket button head (ISO 7380) | 4 | Display, screwed straight into the plastic |
| Screw M3 × 16, hex socket button head (ISO 7380) | 4 | Battery holder and board, into the inserts |
| Screw M3 × 32, Torx countersunk (ISO 14581) | 4 | Closing the housing, into the inserts |
| JST PH 2.0 housing, 2 / 3 / 4 / 6 pins | 1 / 4 / 1 / 1 (1 joystick) <br/> 1 / 4 / 1 / 2 (2 joysticks) | Cable ends at the board |
| JST PH 2.0 crimp contact | 24 (1 joystick) <br/> 28 (2 joysticks) | Plus a few spares |
| Silicone wire 26 AWG, red, black, green, blue, yellow | | Lengths: see the [cable list](#cable-list) |
| Cable ties, small | 2 + a few | 2 hold the battery; the others bundle cables |
| Hot glue | | Secures the switch nuts and fixes the cables to the housing walls |
| Superglue | | Glues the inlays and the light pipe into the top shell |

Tools beyond the usual: a crimping tool for JST PH contacts (the IWISS IWS-2820 and IWS-2412 were
used here) and a soldering iron with a tip for heat-set inserts.

## Printed parts

Every part is in [`mechanics/stl/`](../mechanics/stl/); most also have a Bambu Studio project in
[`mechanics/print-profiles/`](../mechanics/print-profiles/), set up for a Bambu Lab H2D (the
two-joystick inlay: X1 Carbon). Settings and materials: [`mechanics/README.md`](../mechanics/README.md).

| Part | 1 joystick | 2 joysticks | Material in the photos |
|---|---|---|---|
| Top shell | `1-joystick-top` | `2-joystick-top` | ABS-GF |
| Bottom shell | `1-joystick-bottom` | `2-joystick-bottom` | PLA-GF; ABS-GF, PETG-CF or PLA-CF |
| Inlay with carbon look | `1-joystick-inlay-display`, `1-joystick-inlay-controls` | `2-joystick-inlay` | Black PLA |
| Light pipe for the charge LED | `1-joystick-light-pipe` | `2-joystick-light-pipe` | Clear PETG |
| Battery holder | `1-joystick-battery-holder` | `2-joystick-battery-holder` (identical file) | As the shells |

The inlays are printed face-down on the Bambu Lab textured build plate with a carbon-fibre
pattern, which gives the front its carbon look.

## Cable list

All cables are 26 AWG silicone wire, red for power and black for GND. Strip 2 mm at the crimp
contact and 7 mm at a switch lug. Lengths are from the switch to the connector; trim the joystick
cables to fit.

### Toggle switch → U704–U707 (SWITCH 1–4), 14 cm

| Pin | Signal | Wire | Switch lug |
|---|---|---|---|
| 1 | GND | black | LED −, bridged to C |
| 2 | +5V | red | LED + |
| 3 | Sx_NO | blue | NO |

NC stays free. The switch closes to GND; the firmware reads it with the ESP32's internal pull-up.

### Power switch → U703 (ON/OFF), 10 cm

**One joystick, rotary switch:**

| Pin | Signal | Wire | Switch lug |
|---|---|---|---|
| 1 | GND | black | NC and LED − |
| 2 | +5V | red | LED + |
| 3 | VIN | yellow | NO |
| 4 | LDO_EN | green | C |

Off, C connects LDO_EN to GND through NC; on, to VIN.

**Two joysticks, rocker switch:**

| Pin | Signal | Wire | Switch pin |
|---|---|---|---|
| 1 | – | – | – |
| 2 | – | – | – |
| 3 | VIN | red | middle pin |
| 4 | LDO_EN | blue | the outer pin that connects to the middle pin in position "I" (check with a multimeter) |

The rocker has no LED; R404 on the board holds LDO_EN low while it is open.

### Joystick → U701 (JOY LEFT) and U702 (JOY RIGHT), 10 cm

| Pin | Signal | Wire | At the joystick |
|---|---|---|---|
| 1 | GND | black | GND lug of the X and Y potentiometers, **white** wire of the twist potentiometer, one **yellow** button wire |
| 2 | +3V3 | red | 3V3 lug of the X and Y potentiometers, **red** wire of the twist potentiometer |
| 3 | X | green | Wiper (middle lug) of the X potentiometer |
| 4 | Y | blue | Wiper (middle lug) of the Y potentiometer |
| 5 | Z | black | **Black** wire of the twist potentiometer (its wiper) |
| 6 | BTN | yellow | The other **yellow** button wire |

GND and +3V3 run from potentiometer to potentiometer. **The plug carries two black wires**: pin 1
is GND, pin 5 is the twist axis. Swapping them, or the twist potentiometer's red and white wires,
reverses or breaks the axis. The button closes to GND.

### Battery → U700 (+ BAT −)

| Pin | Signal | Wire |
|---|---|---|
| 1 | VBAT (+) | red |
| 2 | GND (−) | black |

**Check the polarity against the "+ BAT −" marking on the board before you plug it in.** The
cable is crimped onto the battery's own leads, and a reversed battery damages the charger and the
fuel gauge.

### Display → H700

No cable: the board's female header plugs straight onto the pin header soldered to the display.

| Pin | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|
| Display | GND | VCC | SCL | SDA | RST | DC | CS | BL | SDA-O |
| Board | GND | +3V3 | SCK | MOSI | RESET | DC | CS | BL | – |

SDA-O (the display's MISO) is not used; the firmware only writes to the display.
