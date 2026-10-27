*[Slovenská verzia →](Displej-a-dotyk)*

The GIGA Display Shield (800 × 480, touch) is driven by the M4 core. It never
slows Grbl down: the M7 publishes a snapshot of its state 25 times a second,
and the M4 draws from it.

## Always on screen

* **Top bar:**
  * the machine state as a coloured badge;
  * the active G-code modes;
  * the USB cable to the PC;
  * the USB stick, or the progress of the program running from it.
* **Right column:**
  * **HOLD** and **START**. START lights up when there is something to
    resume.
  * **RESET** and **UNLOCK**. UNLOCK is live only in alarm.
* **Message line:** the alarm text, the last error (for 10 s), or a hint
  after a touch that did nothing.
* **Six tabs:** DRO, JOG, OVR, I/O, `$$`, FILE.

## The pages

| | |
|---|---|
| ![DRO](https://github.com/karol-zalezak/GRBL_GIGA_R1/raw/main/docs/display.png) | **DRO.** Work position in large digits, with the machine position beside it. The **X=0 … A=0** buttons zero one axis (`G10 L20 P0`). Feed and spindle with their overrides; with the VFD over RS485 (`$33`) the spindle line starts with the actual speed from the drive, e.g. `8879 / 12000 CW` while it spins up. |
| ![JOG](https://github.com/karol-zalezak/GRBL_GIGA_R1/raw/main/docs/display_jog.png) | **JOG.** Step 0.01 / 0.1 / 1 / 10 mm, or **CONT**. Speed 5–100 % of `$11x`. The X Y Z A buttons, **HOME** (`$H`) and **ALL=0**. With `$96` on, also the handwheel's axis and step. |
| ![OVR](https://github.com/karol-zalezak/GRBL_GIGA_R1/raw/main/docs/display_override.png) | **OVR.** Feed override −10 / −1 / 100 % / +1 / +10 (the buttons repeat while held). Rapid 25 / 50 / 100 %. Spindle −10 / 100 % / +10. In a feed hold, spindle STOP stops the spindle and START (held 0.5 s) runs it again; the label says OFF meanwhile, and the cycle START also restarts it before resuming. While idle, START (held 0.5 s) runs `M3` (`M4` if the last one was M4) with the programmed S, with S0 at the middle of `$31`–`$30`; STOP is `M5`. FLOOD and MIST. The operator panel's potentiometers (`$44`/`$45`) set the same overrides when they are turned. |
| ![I/O](https://github.com/karol-zalezak/GRBL_GIGA_R1/raw/main/docs/display_io.png) | **I/O.** IN1–IN20 and OUT1–OUT14, each with its function (OUT13 reads PWM while `$38` > 0). STOP, drives, PWR, brake, collet. AUX0–AUX5 buttons, **COLLET** (hold to open, tap to close), and the SERVO and VFD reset pulses. |
| ![$$](https://github.com/karol-zalezak/GRBL_GIGA_R1/raw/main/docs/display_settings.png) | **`$$`.** All 101 settings with a hint and their value. A tap opens an editor with a full explanation: a keypad for numbers, switches for masks, choices for modes. SAVE sends `$n=value`. |
| ![FILE](https://github.com/karol-zalezak/GRBL_GIGA_R1/raw/main/docs/display_file.png) | **FILE.** Programs from the USB stick: the list, the result of the last run, START (hold 1 s), STOP and FORMAT. See [USB stick](USB-Stick). |

After a STOP, a red **E-STOP** banner covers the page until the reset:

![E-STOP](https://github.com/karol-zalezak/GRBL_GIGA_R1/raw/main/docs/display_estop.png)

## Splash screen

After power-up the display shows:

* the Grbl logo and "GIGA R1";
* a progress bar and one status line: "Starting Grbl on the M7 core...",
  "Waiting for the USB stick...", "Ready";
* the firmware date and the settings version in the corners.

It stays for at least 2 s. Touches are ignored meanwhile. The same screen
without the bar appears whenever the M7 goes silent for 3 s.

## How to use the buttons

| Button | Hold for |
|---|---|
| HOME, ALL=0 | 1 s |
| X=0 … A=0 | 0.8 s |
| UNLOCK, AUX0–AUX5, COLLET open, spindle START | 0.5 s |
| START on the FILE page | 1 s |
| STOP on the FILE page | 0.5 s |
| FORMAT | 3 s |

* A bar fills while you hold.
* Greyed-out buttons do nothing in the current state. For example, jog works
  only in Idle or Jog, and zeroing only in Idle.
* **Continuous jog (CONT)** runs while the finger stays on the button, and
  stops when it lifts or slides off.

## RGB LED

| Colour | State |
|---|---|
| green | Idle |
| blue | Run |
| amber | Hold |
| cyan | Jog |
| violet | Homing |
| orange | Door |
| grey | Check |
| red, blinking | Alarm |
| red, blinking fast | after a STOP |
| off | no state from Grbl |

## Screenshots

`python tools/screenshot.py [--port COM5] out.png` saves what the display
shows as a PNG. It uses the `$SCREEN` command and needs pyserial and Pillow.
