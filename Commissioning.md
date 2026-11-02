*[Slovenská verzia →](Uvedenie-do-prevádzky)*

This page takes the firmware from a fresh upload to a homed machine. Do the
steps in order: each one relies on the ones before.

> **Before you start:** keep a hand on the emergency stop. Start with the
> motors uncoupled or the axes far from their ends. The firmware has not been
> tested on a real machine yet.

Settings are entered as `$n=value` from a sender, or on the display's `$$`
page. The page explains every setting.

* Axis masks: X = 1, Y = 2, Z = 4, A = 8. Add the values together, so X and
  Z = 5.
* Input masks: IN*n* = 2<sup>n−1</sup>, so IN1 = 1, IN2 = 2, IN3 = 4,
  IN8 = 128.

## 1. Save what is there

Send `$$` and `$#` and keep their output. This lets you go back.

## 2. Axes: scale, speed, acceleration

| Setting | X | Y | Z | A | Default |
|---|---|---|---|---|---|
| steps per mm (per degree for a rotary A) | `$100` | `$101` | `$102` | `$103` | 250 (A 8.889) |
| max rate, mm/min | `$110` | `$111` | `$112` | `$113` | 500 (A 3600) |
| acceleration, mm/s² | `$120` | `$121` | `$122` | `$123` | 10 (A 360) |
| travel, mm | `$130` | `$131` | `$132` | `$133` | 200 (A 360) |

* **Step pulse `$0`** (µs, at least 3) must be at least as long as your
  drives need. It also sets the highest step rate: one step every `$0` + 2 µs.
  With the default `$0=10` that is 83 kHz; with `$0=3` it is 200 kHz.
* **Direction setup `$56`** (µs) is for drives that need time between a
  direction change and the next step, such as the Nanotec C5 (35 µs).
* **Fourth axis `$42`:** 0 rotary, 1 linear, 2 second motor of X, 3 second
  motor of Y. See README → *The fourth axis*.
* **CoreXY `$40=1`:** see README → *CoreXY*.

## 3. Directions

Jog each axis by a small distance and watch which way it moves:

```
$J=G91 G21 X5 F300
```

If an axis moves the wrong way, set its bit in **`$3`**. For example,
`$3=6` inverts Y and Z.

## 4. Drive enable and the Z brake

* **`$4`** inverts the enable pin (D41).
* **`$1`** is how long the drives stay enabled after a motion, in ms. 255
  keeps them enabled all the time.
* The Z brake has two modes in **`$59`**:
  * `$59=1`: the shield's BRAKE output (D16) releases the brake.
  * `$59=0`: the drive works its own brake.
* **`$48` / `$49` / `$50`** (default 200 / 100 / 200 ms) are the brake times.
  They are, in order:
  1. from drives on to brake released;
  2. from brake released to the first step;
  3. from brake engaged to drives off.

  Measure your brake and set them. Until then, keep them on the long side.

## 5. Inputs

1. Open the **I/O** page on the display. It shows IN1–IN20 with the function
   on each. `?` in a sender shows the active ones as `Pn:` letters.
2. Work every switch by hand and check that the right indicator reacts.
3. Assign the functions in **`$60`–`$78`**. 0 means not used. Two functions
   on one channel are refused (`error:42`), except the two limits of one
   axis.
4. For **NC contacts** (normally closed), set their bits in **`$79`**. NC is
   recommended for limits and STOP, because a broken wire then trips too.
   Examples:
   * All eight limit switches NC on IN1–IN8: `$79=255`.
   * Add STOP NC: + 1048576 (bit 20).
   * Add the driver power input inverted: + 2097152 (bit 21).
   * Add STOP1 NC: + 4194304 (bit 22).

## 6. Central STOP and driver power

* **STOP (D49):** wire the signal contact of the safety relay. Then set
  `$57=1` and press the emergency stop. Grbl must answer `ALARM:18` and the
  display must show the red E-STOP banner. Release the stop, reset (Ctrl-X
  or RESET), then `$X`. With the relay's second contact on D23 (STOP1), set
  `$57=2` and check that each contact alone trips too. Details are on the
  [Safety](Safety) page.
* **Driver power (D53):** wire the drive supply sensing. Then set `$94=1`,
  and set `$95` to the boot time of your drives (default 1000 ms). Switch the
  drive supply off: Grbl must answer `ALARM:22`.

## 7. Hard limits

1. Set `$21=1`.
2. Jog slowly towards each switch, or close it by hand. Grbl must stop with
   `ALARM:1` followed by `[MSG:Limit X-]` (or the axis and side you hit).
3. Reset and `$X`. While the switch is still closed, the axis may only move
   **away** from it.

## 8. Homing

| Setting | Meaning | Default |
|---|---|---|
| `$22` | homing on | 0 |
| `$23` | homing direction: a set bit homes that axis to its **minus** end | 0 |
| `$24` | locate (slow) feed, mm/min | 25 |
| `$25` | search (fast) feed, mm/min | 500 |
| `$26` | switch debounce, ms | 250 |
| `$27` | pull-off from the switch, mm | 1 |
| `$43` | also home an independent A axis | 0 |

1. Set `$22=1` and `$23`.
2. Send `$H` and keep your hand on the stop. The order is Z, then X, then Y
   (set in `config.h`).
3. If an axis heads for the wrong end and closes the switch at the far end,
   homing stops with `ALARM:20`. Fix `$23` or the wiring.
4. `error:45` means the end that `$23` chose has no switch assigned.

With a second motor on A (`$42=2` or `3`), each motor stops on its own switch
(A−/A+ for the second one). This squares the gantry.

## 9. Soft limits

Once homing works, set the travel `$130`–`$133`, then `$20=1`. Jogs from
the display and the handwheel then stop at the limits instead of being
refused.

## 10. Spindle, coolant, collet

| What | Settings |
|---|---|
| speed range | `$30` max rpm, `$31` min rpm. The 0–3.3 V on A12 scales to `$30`, and so does the PWM on OUT7 (D6) when `$38` turns it on (1, or 2 inverted). |
| VFD over RS485 instead of the relays | `$33`–`$37`, see [Settings](Settings) |
| FWD / REV outputs | `$80`, `$81` |
| wait for the VFD's at-speed relay | `$77` (input), `$52` timeout, `$53` what happens when the relay drops during a cut |
| fixed wait without the relay | `$54` |
| VFD fault relay | `$78` (input), `$92` (reset output), `$55` (pulse length) |
| pneumatic collet | `$90` (output), `$51` (spindle run-down before it may open) |
| `M6` as a manual tool change pause | `$58=1` |
| coolant | `$82` flood, `$83` mist |
| AUX0–AUX5 (`M62`–`M65`) | `$84`–`$89` |
| AUX outputs that run with the spindle | `$46` |

## 11. Handwheel

See [Handwheel](Handwheel): `$96=1`, then `$97` and `$98`.

## 12. Save the result

Send `$$` and `$#` again and keep their output with the machine's
documents.
