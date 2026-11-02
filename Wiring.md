*[Slovenská verzia →](Zapojenie)*

> **The GIGA R1 is a 3.3 V board.** None of its pins tolerates 5 V or 24 V
> signals. Machine signals belong behind optocouplers: the peripheral
> [Shield](Shield), or your own interface.

## Electrical rules

* **Inputs** have internal pull-ups and are **active low**. On a bare board,
  a switch to GND or an open-collector output to GND makes an input active.
  On the shield, a conducting optocoupler does the same.
  * Every input can be made **NC** (active while open) with a bit in `$79`.
* **Outputs** drive 3.3 V logic levels. Use them only to drive an optocoupler
  LED or a buffer, never a load.
* **Step, direction and enable** are 3.3 V push-pull outputs. Drives with
  differential inputs need a line driver, such as the AM26C31 the shield
  uses. For drives with 5 V optocoupler inputs, check that 3.3 V is enough to
  switch them, or use a buffer.

## Main header 2×18 (D22–D53)

The functions in brackets are the defaults. The 20 inputs and 14 outputs are
universal channels, so a function can be moved to another channel in `$$`
without rewiring (see [Settings](Settings)). The defaults have the servo
alarms on IN17–IN20; a firmware update keeps the assignment a board already
has, `$RST=$` applies the defaults.

| Pin | Function | | Pin | Function |
|---|---|---|---|---|
| D23 | **STOP1** — second contact of the safety relay (`$57=2`) | | D22 | **IN1** (X− limit) |
| D25 | **X step** | | D24 | **IN2** (X+ limit) |
| D27 | **X dir** | | D26 | **IN3** (Y− limit) |
| D29 | **Y step** | | D28 | **IN4** (Y+ limit) |
| D31 | **Y dir** | | D30 | **IN5** (Z− limit) |
| D33 | **Z step** | | D32 | **IN6** (Z+ limit) |
| D35 | **Z dir** | | D34 | **IN7** (A− limit) |
| D37 | **A step** | | D36 | **IN8** (A+ limit) |
| D39 | **A dir** | | D38 | **IN9** (probe) |
| D41 | **drive enable** | | D40 | **IN10** (safety door) |
| D43 | **IN17** (X servo alarm) | | D42 | **IN11** (spindle at speed) |
| D45 | **IN18** (Y servo alarm) | | D44 | **IN12** (spindle fault) |
| D47 | **IN19** (Z servo alarm) | | D46 | **IN13** (reset button) |
| D49 | **STOP**: safety relay contact (fixed) | | D48 | **IN14** (feed hold button) |
| D51 | **IN20** (A servo alarm) | | D50 | **IN15** (cycle start button) |
| D53 | **DRV PWR**: drive supply present (fixed) | | D52 | **IN16** (free) |

## Top header and analog

| Pin | Function | | Pin | Function |
|---|---|---|---|---|
| D13 | **OUT1** (spindle FWD, `M3`) | | D5 | **OUT8** (AUX2) |
| D12 | **OUT2** (spindle REV, `M4`) | | D4 | **OUT9** (AUX3) |
| D11 | **OUT3** (flood, `M8`) | | D3 | **OUT10** (collet) |
| D10 | **OUT4** (mist, `M7`) | | D2 | **OUT11** (servo alarm reset) |
| D9 | **OUT5** (AUX0, dust extraction) | | D14 | **OUT12** (VFD fault reset) |
| D8 | **OUT6** (AUX1) | | D15 | **OUT13** (AUX4) |
| D6 | **OUT7**, or the spindle **PWM** (1 kHz) with `$38` | | D16 | **BRAKE**: Z brake (fixed) |
| A2 | **OUT14** (AUX5) | | D7 | spare (input only) |
| A12 (DAC0) | spindle speed **0–3.3 V** | | | |

The spindle speed is on A12 as an analog level: 0 V at S0 and 3.3 V at the
`$30` speed. The shield turns it into an isolated 0–10 V signal for the VFD.
With `$38` > 0 it is also a PWM on D6, which is then not available as OUT7.

The output numbers follow shield v4's terminals: J19 = OUT1–OUT7, J20 =
OUT8–OUT14. Until settings version 26 D6 was OUT13 and D5–D15 were
OUT7–OUT12; an update moves every function and inversion along, so each
stays on its pin.

## RS485 to the spindle VFD (D17–D19)

For `$33` (see [Settings](Settings)). Half duplex, through an RS485
transceiver — preferably an isolated one — whose driver enable and receiver
enable (DE and ~RE, tied together) come from D17:

| Signal | Pin |
|---|---|
| TX | D18 (Serial2) |
| RX | D19 (Serial2) |
| DE + ~RE | D17: high = transmit, low = receive |

* Give DE a pull-down (10 k), so that the transceiver receives while the
  GIGA boots.
* A 120 Ω terminating resistor between A and B at both ends of the line;
  connect the drive's A, B and signal ground.
* Grbl switches the USART's receiver off while it sends, so a transceiver
  that echoes does no harm.

## Operator panel (A0, A1, A4–A6)

Straight to the GIGA, not isolated: short wires only.

| Signal | Pin | Wiring |
|---|---|---|
| potentiometer 1 | A0 | 10 k potentiometer from +3.3 V (through 100 Ω) to GND, wiper through 1 k, 100 nF at the pin |
| potentiometer 2 | A1 | as potentiometer 1 |
| START | A4 | button to GND; 10 k pull-up, 1 k + 100 nF |
| HOLD | A5 | as START |
| STOP | A6 | as START |

The buttons are active low, with the pins' own pull-ups on as well. What
the potentiometers set is `$44`/`$45`.

## Handwheel pendant (camera pins D54–D63)

The Display Shield's camera socket **J3** passes the GIGA's pins D54–D67
through, and no camera is used. The pendant comes in on them:

| Signal | Pin | | Signal | Pin |
|---|---|---|---|---|
| wheel A | D54 | | step x1 | D60 |
| wheel B | D59 | | step x10 | D61 |
| axis X / Y / Z | D55 / D56 / D57 | | step x100 | D62 |
| axis 4 (A) | D58 | | LED (output) | D63 |

The pendant runs on 24 V, so it also needs optocouplers. See
[Handwheel](Handwheel) for the DB15 pinout of the EHDW-BG6L.

## Pins to leave alone

| Pins | Why |
|---|---|
| D68–D75 | used by the display connector |
| SDA1 / SCL1 next to AREF | the touch controller and the RGB LED |
| J3 pins 17/18 | the same bus (SCL1/SDA1) |
| D0 / D1, D20 / D21, A3, A7, D64–D67 | free, unused by the firmware |

## Drives

* All four step pins are on one GPIO port, so the steps of every axis go out
  in the same instant.
* The step pulse is `$0` µs long (3 µs minimum). The highest step rate is
  200 kHz, or one step every `$0` + 2 µs, whichever is lower.
* Drives that need time between a direction change and the next step, such
  as the Nanotec C5 (35 µs), use `$56`.
* The drive enable output D41 works as in upstream Grbl: it is low while
  the drives are enabled and high while they are disabled. `$4=1` inverts
  it, so that it is high while enabled.

The full pin table of the shield, with the reasons for the layout, is in
[PINOUT.md](https://github.com/karol-zalezak/GRBL_GIGA_R1/blob/main/PINOUT.md)
(in Slovak). Every pin can be moved in `src/cpu_map.h`.
