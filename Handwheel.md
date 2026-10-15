*[Slovenská verzia →](Ručné-koliesko)*

A handwheel pendant (MPG) moves one axis at a time and follows the speed of
the wheel. The firmware is written for pendants such as the
**EHDW-BG6L(-IM)**, which have:

* a quadrature wheel with 100 detents a turn;
* an axis selector OFF / X / Y / Z / 4 / 5 / 6;
* a step selector x1 / x10 / x100;
* an LED.

![JOG page with the handwheel](https://github.com/karol-zalezak/GRBL_GIGA_R1/raw/main/docs/mpg_jog_ready.png)

## Pins

The pendant uses the camera pins D54–D63, which the Display Shield passes
through its camera socket J3:

| Signal | GIGA pin | | Signal | GIGA pin |
|---|---|---|---|---|
| wheel A | D54 (TIM8_CH1) | | step x1 | D60 |
| wheel B | D59 (TIM8_CH2) | | step x10 | D61 |
| axis X | D55 | | step x100 | D62 |
| axis Y | D56 | | LED (output) | D63 |
| axis Z | D57 | | | |
| axis 4 (= A) | D58 | | | |

* All inputs are active low: a selector contact, or the shield's
  optocoupler, pulls the pin to GND.
* The wheel is counted by the hardware timer TIM8, which costs no
  interrupt.
* Selector positions 5, 6 and OFF select nothing.

## EHDW-BG6L-IM, DB15 pinout

The pendant runs on 24 V and switches everything to its 0 V (NPN). **Do not
connect it directly to the GIGA.** Every signal goes through an optocoupler
on the shield, and the LED needs an NPN output.

| DB15 | Wire | Signal | On the shield | GIGA |
|---|---|---|---|---|
| 11 | BN (+ WHBU) | +24 V, LED+ | field +24 V through a fuse | — |
| 10, 12 | WHYE, RD | 0 V, selector common | 24V0 | — |
| 8 | YE | wheel A | fast isolated input | D54 |
| 9 | PK | wheel B | fast isolated input | D59 |
| 1 | GN | axis X | isolated input | D55 |
| 2 | BU | axis Y | isolated input | D56 |
| 3 | VT | axis Z | isolated input | D57 |
| 4 | GY | axis 4 (U) = A | isolated input | D58 |
| 13, 14 | WHGN, GNBK | axis 5, 6 | not connected | — |
| 5 | GYBN | x1 | isolated input | D60 |
| 6 | WHRD | x10 | isolated input | D61 |
| 7 | RDBK | x100 | isolated input | D62 |
| 15 | GYBK | LED− | isolated NPN output (~10 mA) | D63 |
| shell | GNYE | PE | shield to PE | — |

The wheel inputs need fast optocouplers (6N137, TLP2361), because a quickly
turned wheel gives up to about 2 kHz.

## Settings

| Setting | Meaning | Default |
|---|---|---|
| `$96` | 0 off, 1 on, 2 on with the direction reversed | 0 |
| `$97` | distance of one detent at x1, in mm (degrees for a rotary A). x10 and x100 are 10× and 100×. | 0.001 |
| `$98` | highest feed the wheel moves an axis at, mm/min. Never above the axis's `$11x`. | 3000 |

If the axis moves the wrong way for the wheel, set `$96=2`.

## How it behaves

* Every 20 ms, the detents turned become one short jog at the speed that
  covers them in those 20 ms, so the axis follows the wheel.
* Turning faster than the axis can follow is **dropped, not stored up**. The
  axis stops within about 100 ms of the wheel, even at full speed.
* The wheel moves the machine only in **Idle** or during its own jog. It
  does nothing during a program, a hold, an alarm, check mode, or a jog from
  the PC or the touch screen.
* **Switching the axis or OFF stops the jog at once.**
* With soft limits on, the axis stops at the limit.

## LED and display

| LED | Meaning |
|---|---|
| on | the wheel can move the selected axis |
| blinking | an axis is selected, but the machine cannot jog now |
| off | OFF |

The JOG page shows the axis and the step, or "blocked".

## Testing without a pendant

* `$TMPG=1,10` selects X with x10. `$TMPG=0,0` releases the selectors.
* `$TMPW=100` turns the wheel 100 detents at 100 detents a second.
  `$TMPW=-50,20` turns it 50 detents back, at 20 a second.
* `$I` reports `mpg=<state>/<axis>/<step>/<TIM8 count>/<selector inputs>/<LED>`.
