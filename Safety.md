*[Slovenská verzia →](Bezpečnosť)*

> The firmware is not a safety function. The emergency stop is a **safety
> relay** that cuts the power of the drives, the VFD, the brake and the
> valves, independently of any software. The firmware only follows it, as
> fast as it can, so that it does not fight the relay.

## Central STOP (D49, D23, `$57`)

The safety relay's signal contact goes to D49, on an interrupt of its own
with the highest priority. When STOP trips:

1. The step timers stop. Not one step goes out after the trip.
2. The Z brake engages and the drives are disabled.
3. Every output switches off: spindle, PWM, analog speed, coolant, AUX,
   collet.
4. Grbl goes to `ALARM:18` and the display shows a red E-STOP banner.

This takes about 11 µs, measured by the firmware itself; it still has to be
confirmed with an oscilloscope on the shield.

To continue:

1. Release the STOP.
2. Reset (Ctrl-X, RESET on the display, or the reset input).
3. Send `$X` or `$H`.

`$X` and `$H` are refused (`error:40`) until the reset. `$79` bit 20 chooses
whether the contact is NC or NO. The input is off until `$57=1`.

### Second contact: STOP1 (D23, `$57=2`)

A safety relay with two signal contacts can bring the second one in on
D23, through an optocoupler of its own like STOP. `$79` bit 22 chooses NC or
NO for it.

* Either contact trips, with the same routine. STOP1 has no interrupt of
  its own; the input scan finds it within 100 µs. D49 stays the fast path.
* A reset ends the alarm only when **both** have been released for 100 ms.
* The two contacts open and close together. When they differ for **200 ms**
  (a broken wire, a stuck contact, a dead optocoupler), Grbl prints
  `[MSG:STOP channels disagree]`, counts it in `$I` and the E-STOP banner
  says so. A contact that no longer opens shows up at the next STOP.

This is a diagnosis only; the safety function is the relay's. On shield v4
STOP1 shares the 6-pole STOP / DRV PWR terminal: STOP+, STOP−, STOP1+,
STOP1−, DRV+, DRV−.

## Driver power (D53, `$94`, `$95`)

The GIGA keeps running from USB when the drives lose their supply, but then
the motors no longer hold the position it believes in. With `$94=1` and the
supply sensed on D53:

* **Supply lost for 2 ms:**
  * the Z brake engages and the drives are disabled;
  * Grbl goes to `ALARM:22`, in any state, including during homing and in
    another alarm.
* **While the supply is off,** and until it has been back for `$95` ms:
  `$H` and `$X` give `error:50`.
* **Without supply at power-up,** Grbl starts in `ALARM:22`.

Home again after `ALARM:22`. The position is lost.

## Z brake

* An alarm engages the brake at once and disables the drives `$50` ms
  later.
* STOP drops both at once.
* With `$59=1`, the brake is released only `$48` ms after the drives are
  enabled. The first step waits another `$49` ms.

## Limits and homing

* NC switches are recommended (bits in `$79`): a broken wire then trips like
  a closed switch.
* With two switches per axis, Grbl knows which end was hit, and allows only
  motion away from a closed switch.
* A switch at the far end closing during homing stops it (`ALARM:20`), so a
  wrong `$23` cannot drive an axis through its end.
* A second motor on A squares the gantry, and stops with `ALARM:10` if its
  switch does not come within 5 % of the travel.

## The touch screen

* **Hold to act.** Anything that moves the machine or changes offsets has
  to be held: HOME and ALL=0 for 1 s, X=0 … A=0 for 0.8 s, UNLOCK and AUX
  for 0.5 s. A brushing finger does nothing.
* **Continuous jog** runs only while the finger stays on the button. The M7
  also stops the jog by itself if the display stops confirming the finger
  for 300 ms, and every continuous jog is limited to 30 s.
* Touches are ignored while the display has no fresh state from Grbl, and
  during the splash screen.
* A touch command never splits a line that a sender is streaming.

## The handwheel

It moves the machine only in Idle or during its own jog. OFF, or another
axis, cancels its jog at once. Turning faster than the axis can follow is
dropped, not stored up, so the axis stops within about 100 ms of the wheel.

## Programs from the USB stick

* A new or changed file first runs through a check pass (`$C`), so a G-code
  error is found before anything moves.
* STOP on the FILE page holds the machine and keeps the position.
* Pulling the stick out stops the program at once.

## Not yet tested on a machine

The STOP, limits, brake and driver power were tested with test hooks that
drive the pins themselves, not with real switches, relays and drives.
Before production work on your machine:

* Trip the STOP during motion.
* Hit each limit switch.
* Measure the brake times.
* Switch the drive supply off while homed.
