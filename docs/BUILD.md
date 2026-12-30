# Building a Transmitter

The parts are listed in [`hardware/BOM.md`](../hardware/BOM.md), which also has the
[cable list](../hardware/BOM.md#cable-list) with every wire. The steps are the same for both
variants; where they differ, both are given.

<p align="center">
  <img src="images/assembly/1-joy-inside.jpg" width="40%" alt="One-joystick variant, opened: battery on its holder over the board, joystick, four toggle switches and the rotary power switch" />
  <img src="images/assembly/2-joy-inside.jpg" width="55%" alt="Two-joystick variant, opened: board and battery in the middle, a joystick on each side, switches and the rocker along the bottom" />
</p>

The order matters in two places: the cables are soldered to the switches and joysticks **before**
these go into the housing, and the whole electronics are **tested on the bench** before anything
is screwed in or glued.

## 1. Get the board

Have the board assembled (Gerbers, `bom.csv` and the pick-and-place file), or solder it yourself
with a stencil and a hotplate. See [Board](../hardware/BOM.md#board) for both routes and for the
positions that need a note.

Before you connect anything, check the rails. Power the board from USB, bridge pins 3 and 4 of the
ON/OFF connector (VIN to LDO_EN, which is what the power switch does), and measure at the test
points: **VIN** (TP400) about 5 V, **+3V3** (TP401) 3.3 V, **VBAT** (TP402) up to 4.2 V. A short or
a wrong voltage is far easier to find now than with the display and battery attached.

## 2. Print the parts

Top and bottom shell, the inlay(s), the light pipe and the battery holder: see
[Printed parts](../hardware/BOM.md#printed-parts). The inlays are printed face-down on a textured
build plate with a carbon-fibre pattern; that surface becomes the front.

## 3. Prepare the top shell

1. Press the **8 heat-set inserts** into the top shell with a soldering iron: 4 for the board, 4 in
   the posts for the housing screws.
2. Glue the **inlay(s)** into the front with superglue.
3. Glue the **light pipe** into its hole next to the USB opening, also with superglue. It carries
   the charge LED to the outside.

## 4. Prepare the display

1. Remove the display's **metal frame**. Without it, the display sits closer to the front.
2. Solder the **9-pin male header** (5.9 mm plastic body) into the display's SPI row, pins pointing
   to the back. The body height sets the distance to the board, so use this one and not a
   standard 2.5 mm header.

## 5. Make the cables

Do this **outside the housing**: the wires are soldered to the switch lugs and the joystick
potentiometers, which is awkward once the parts are mounted. Every cable is in the
[cable list](../hardware/BOM.md#cable-list): pin order, wire colours, lengths.

1. **Toggle switches** (4×): bridge LED − to C, then solder GND, +5V and NO. 14 cm, 3-pin plug.
2. **Power switch**: the rotary switch with four wires, or the rocker with two (VIN to the middle
   pin, LDO_EN to the outer pin that closes in position "I"; check with a multimeter). 10 cm,
   4-pin plug.
3. **Joystick(s)**: daisy-chain GND and +3V3 between the potentiometers, add the twist
   potentiometer's and the button's own wires, and crimp everything into the 6-pin plug.
   **The plug carries two black wires**: pin 1 is GND, pin 5 is the twist axis.
4. **Battery**: crimp the 2-pin plug onto the battery's leads. **Match the "+ BAT −" marking on
   the board**: a reversed battery damages the charger and the fuel gauge.

Strip 2 mm for the crimp contacts and 7 mm at the switch lugs. Red is power, black is GND.

<p align="center">
  <img src="images/assembly/joystick-xy-pot.jpg" width="45%" alt="Joystick X potentiometer: GND (black), wiper (blue) and 3V3 (red) on its three lugs; twist potentiometer wires next to it" />
  <img src="images/assembly/joystick-twist-pot.jpg" width="35%" alt="Twist potentiometer with its own red, white and black wires, and the button's two yellow wires" />
  <br/>
  <img src="images/assembly/joystick-wiring.jpg" width="35%" alt="Joystick wiring at the potentiometers, seen from the side" />
  <img src="images/assembly/connectors.jpg" width="35%" alt="Plugs at the board: a 6-pin joystick plug with yellow, black, blue, green, red and black wires, and two switch plugs" />
</p>

## 6. Test on the bench

Flash the firmware first: [Getting Started](../README.md#getting-started) and
[Board settings](../README.md#board-settings) in the README. Then plug the display onto the board,
connect the controls and the battery, and check:

- The display shows the start screen.
- Each toggle switch shows on the screen when you flip it, and its LED ring lights up.
- Each joystick moves its sliders on the main screen, on all three axes, and its button responds.
- A switch flip makes a click from the speaker.
- The battery level shows, and the charge LED lights up when USB is connected.
- The power switch turns the transmitter on and off on battery.

On a two-joystick build, select the variant first (see step 12), or the right joystick stays
inactive.

## 7. Mount the display

Screw the display into the top shell with 4 × M3 × 3 button heads, straight into the plastic.
The header points to the same side as in the photo below.

<p align="center">
  <img src="images/assembly/1-joy-inside-board-removed.jpg" width="70%" alt="Top shell with the display screwed in, header at the top edge; the board folded aside shows its 9-pin socket and the connector row" />
</p>

## 8. Mount the controls

1. **Joystick(s)**: from the front, with the four screws that come with the joystick.
   **Turn it as in the photos**: rotated by 90° or 180°, X and Y swap or reverse.
2. **Toggle switches** and the **power switch**: from the front, nut from behind. Fit all toggle
   switches the same way round, as in the photos, so that "on" is the same lever position for all
   four.
3. Put a drop of **hot glue** on each switch nut so it cannot work loose.

## 9. Fit the board and battery

1. Lay the board over the display so its 9-pin socket slides onto the display's header.
2. Put the battery holder on top and screw both down with 4 × M3 × 16 button heads into the inserts.
3. Strap the battery to the holder with two cable ties.

## 10. Connect and route the cables

Plug every cable into its connector (labelled on the board: JOY LEFT, SWITCH 1–4, ON/OFF,
JOY RIGHT, + BAT −). Run the cables along the walls and fix them with hot glue and small cable
ties, clear of the screw posts and of the joystick's travel.

Before closing, switch on and check on the main screen that each joystick moves the right way
(push forward: Y up; push right: X right) and that each switch shows "on" in the same lever
position. This is the last easy chance to turn a joystick or switch.

## 11. Close the housing

Put the bottom shell on and screw it down with 4 × M3 × 32 countersunk Torx screws.

## 12. Set up and calibrate

The menu opens with **SWITCH 1**; the joystick moves through it and its button selects.

1. **Device Type Configuration**: choose one or two joysticks. The transmitter restarts.
2. **Joystick Calibration**: release each stick six times as the screen shows (up, down, left,
   right, twist either way, twist the other way), then sweep every axis to its end stops.
3. **IMU Calibration**: place the transmitter on a flat surface and keep it still.

All three are stored on the transmitter and survive a restart and a firmware update.

## If uploading gets stuck

The board switches into its download mode by itself when you upload. If that ever fails, for
example because a firmware crashes and restarts too quickly, short the solder jumper **J300**
(BOOT) with tweezers while you press **RESET**, then upload again. J300 pulls GPIO 0 low at reset,
which starts the ESP32's serial bootloader. Leave it open in normal use.
