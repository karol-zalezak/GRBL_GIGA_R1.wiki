*[Slovenská verzia →](Domov)*

<p align="center">
  <img src="https://github.com/karol-zalezak/GRBL_GIGA_R1/raw/main/docs/photo_display.jpg" alt="The GIGA Display Shield showing the DRO page" width="49%">
  <img src="https://github.com/karol-zalezak/GRBL_GIGA_R1/raw/main/docs/photo_board.jpg" alt="The GIGA R1 on the back of the Display Shield" width="49%">
</p>

**Grbl GIGA R1** is a port of [Grbl 1.1h](https://github.com/gnea/grbl) to the
**Arduino GIGA R1 WiFi**. Grbl runs on the Cortex-M7 at 480 MHz; the
Cortex-M4 drives the **GIGA Display Shield** as a full machine display and
touch panel. The machine can run without a PC: programs come from a USB
stick, a handwheel pendant moves the axes, and every setting can be edited
on the screen.

![Splash screen](https://github.com/karol-zalezak/GRBL_GIGA_R1/raw/main/docs/splash_a.png)

## What it does

* **Four axes X Y Z A.** A is a rotary axis, a linear axis or a second motor
  of X or Y that squares the gantry while homing.
* **200 kHz step rate** on all four axes at once, verified with an
  oscilloscope.
* **Twenty inputs and fourteen outputs.** Each function (limit switch, servo
  alarm, probe, button, spindle relay, coolant, AUX, collet, …) is a setting
  that names its channel. Every input can be NC or NO, and every output can
  be inverted.
* **Safety inputs:**
  * a central STOP on its own interrupt;
  * a driver power watch: the GIGA notices when the drives lose their supply;
  * Z brake sequencing.
* **Spindle:**
  * FWD/REV outputs, with the speed as a 0–3.3 V analog level and, with
    `$38`, as PWM on OUT13 (D6);
  * the VFD's at-speed and fault relays, or the VFD over RS485 (Modbus RTU,
    Delta first);
  * a pneumatic collet, and `M6` as a pause for a manual tool change.
* **G-code from a USB stick** (FAT32/exFAT, MBR/GPT), with a check pass before
  the first run. Files are copied from the PC over the same USB link.
* **Handwheel pendant (MPG)** counted by a hardware timer.
* **CoreXY** as a setting.
* **Touch display** with six pages: DRO, JOG, OVR, I/O, `$$` (a settings
  editor) and FILE.

## What you need

* Arduino **GIGA R1 WiFi** (ABX00063).
* **GIGA Display Shield** (ASX00039). It is optional: Grbl runs the same
  without it.
* Drives with step/direction inputs.
* A Grbl sender (UGS, bCNC, Candle, ioSender, LaserGRBL, …), or a USB stick.
* For 24 V machine signals, the peripheral shield (in design, see
  [Shield](Shield)) or your own optocoupler interface. **The GIGA's pins are
  3.3 V only.**

## Guides

| Page | What is in it |
|---|---|
| [Getting started](Getting-Started) | install the core, upload both programs, the first connection |
| [Wiring](Wiring) | pin table, electrical limits, what goes where |
| [Commissioning](Commissioning) | from a bare board to a homed machine, step by step |
| [Settings](Settings) | every `$` setting with its default value, and the extra commands |
| [Alarms and errors](Alarms-and-Errors) | what each `ALARM:` and `error:` means and what to do |
| [Safety](Safety) | STOP, driver power, brake, and the rules of the touch screen |
| [USB stick](USB-Stick) | running programs without a PC, copying files from the PC |
| [Display and touch](Display-and-Touch) | the pages, buttons and the RGB LED |
| [Handwheel](Handwheel) | wiring and settings of the MPG pendant |
| [Shield](Shield) | the peripheral board: requirements, mechanics, status |
| [Development](Development) | building, tests, how the two cores work together |

## Status (October 2026)

* **Firmware:** complete. It is verified on the bench on a GIGA R1 with the
  Display Shield, without a machine. Inputs were driven through test hooks
  that work the pins themselves.
* **Shield:** concept stage.
* **On a real machine:** not tested yet. Check the limits, the STOP and the
  brake carefully on yours.

The README is the complete reference, including all the measurements:
[English](https://github.com/karol-zalezak/GRBL_GIGA_R1/blob/main/README.md),
[Slovensky](https://github.com/karol-zalezak/GRBL_GIGA_R1/blob/main/README.sk.md).
