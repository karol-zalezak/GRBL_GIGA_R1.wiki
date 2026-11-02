*[Slovenská verzia →](Doska-periférií)*

**Status (October 2026): concept.** There is a pin table, a list of
requirements and a mechanical layout concept, but no schematic yet. Until
the shield exists, machine signals need your own optocoupler interface.

## What the shield is for

The GIGA's pins are 3.3 V. A machine has 24 V switches, relays, valves and
a brake, plus differential drive inputs and a VFD with a 0–10 V input. The
shield sits on the GIGA's headers and puts all of that behind isolation,
in two domains:

| Domain | What belongs to it |
|---|---|
| **Logic, not isolated** | GIGA, STEP/DIR/ENABLE line drivers, the USB link to the PC |
| **Field 24 V, isolated** | inputs IN1–IN20, STOP, STOP1, DRV PWR, outputs OUT1–OUT12, BRAKE, 0–10 V, the pendant |

* **Power:** one 24 V supply. The logic gets 5 V from an isolated DC/DC
  converter.
* **Inputs:** 4-channel AC-input optocouplers, 4.7 kΩ, 12–30 V, for NPN
  sensors.
* **Outputs:** isolated NPN outputs, 500 mA at 24 V, with flyback diodes.
* **BRAKE:** a MOSFET of at least 5 A.
* **Drives:** STEP/DIR/ENABLE through AM26C31 line drivers (differential
  5 V), one connector per axis with the servo alarm input. This suits the
  Nanotec C5-01 or the Delta ASDA-A2.
* **Driver power input:** its own optocoupler and terminals, 12–60 V.
* **0–10 V:** an isolation amplifier and an op-amp from the DAC.
* **Handwheel:** a DB15 socket wired like the EHDW-BG6L pendant's original
  machine. See [Handwheel](Handwheel).

## Mechanics

The numbers come from Arduino's CAD files (ABX00063 GIGA R1, ASX00039
Display Shield).

* **Stack, front to back:** display → GIGA → shield.
* **Shield size:** 80 mm high, like the display.
  * Its right edge is flush with the display, on the side of the USB-C and
    USB-A connectors.
  * It extends to the left. The concept is 210 × 80 mm.
* **Holding the boards together:** M3 standoffs in the display's corners,
  about 25 mm from the display to the shield.
* **Pendant signals:** long pins from the shield reach the camera socket J3
  on the display, for D54–D63.
* **Covered buttons:** the GIGA's RESET and BOOT buttons end up under the
  shield, so the shield gets its own RESET button.

![Layout concept](https://github.com/karol-zalezak/GRBL_GIGA_R1/raw/main/hardware/Grbl_Giga_Shield/docs/layout_sim.png)

**To measure on a real assembly:** the gap between the display and the GIGA.
It comes out at about 12.6 mm from the STEP model, and the standoff length
and the J3 pin length depend on it.

## Documents

* [PLAN.md, part 5](https://github.com/karol-zalezak/GRBL_GIGA_R1/blob/main/PLAN.md):
  every requirement in detail (in Slovak).
* [PINOUT.md](https://github.com/karol-zalezak/GRBL_GIGA_R1/blob/main/PINOUT.md):
  the approved pin table (in Slovak).
* [hardware/Grbl_Giga_Shield](https://github.com/karol-zalezak/GRBL_GIGA_R1/tree/main/hardware/Grbl_Giga_Shield):
  the mechanics script (`mech.py`) and the layout concept.
