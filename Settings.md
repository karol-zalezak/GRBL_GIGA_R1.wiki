*[Slovenská verzia →](Nastavenia)*

Settings are changed with `$n=value` from a sender, or on the display's `$$`
page, only while Grbl is idle or in alarm. They are stored in the
STM32's internal flash and survive power cycles and firmware uploads.

* Axis masks: X = 1, Y = 2, Z = 4, A = 8.
* Input masks: bit n−1 = IN*n*.
* Output masks: bit n−1 = OUT*n*.

## Settings from upstream Grbl

`$5` and `$6`, upstream's limit and probe inversion, are gone. Every input
has its own bit in `$79` instead.

| Setting | Meaning | Default |
|---|---|---|
| `$0` | step pulse, µs (at least 3) | 10 |
| `$1` | drives stay enabled after motion, ms (255 = always) | 25 |
| `$2` | step pulse invert, axis mask | 0 |
| `$3` | direction invert, axis mask | 0 |
| `$4` | invert the enable pin | 0 |
| `$10` | status report: 1 = MPos, 2 = buffer | 1 |
| `$11` | junction deviation, mm | 0.010 |
| `$12` | arc tolerance, mm | 0.002 |
| `$13` | report in inches | 0 |
| `$20` | soft limits (homing must be on) | 0 |
| `$21` | hard limits | 0 |
| `$22` | homing | 0 |
| `$23` | homing direction, axis mask (bit set = minus end) | 0 |
| `$24` | homing locate feed, mm/min | 25 |
| `$25` | homing search feed, mm/min | 500 |
| `$26` | homing switch debounce, ms | 250 |
| `$27` | homing pull-off, mm | 1 |
| `$30` | spindle max speed, rpm (100 % PWM, 3.3 V on A12) | 1000 |
| `$31` | spindle min speed, rpm | 0 |
| `$32` | laser mode | 0 |
| `$100`–`$103` | steps per mm, X Y Z A (A: per degree when rotary) | 250, 250, 250, 8.889 |
| `$110`–`$113` | max rate, mm/min (A: deg/min) | 500, 500, 500, 3600 |
| `$120`–`$123` | acceleration, mm/s² (A: deg/s²) | 10, 10, 10, 360 |
| `$130`–`$133` | max travel, mm (A: degrees) | 200, 200, 200, 360 |

## Settings this port adds

| Setting | Meaning | Default |
|---|---|---|
| `$40` | kinematics: 0 Cartesian, 1 CoreXY | 0 |
| `$41` | CoreXY: `$110`/`$120` limit 0 each motor, 1 the head's axes | 0 |
| `$42` | A axis: 0 rotary, 1 linear, 2 second X motor, 3 second Y motor | 0 |
| `$43` | home an independent A axis in `$H` | 0 |
| `$46` | AUX outputs that run with the spindle (AUX0 = 1 … AUX5 = 32) | 1 |
| `$48` | Z brake: drives on → brake released, ms | 200 |
| `$49` | Z brake: brake released → first step, ms | 100 |
| `$50` | Z brake: brake on → drives off, ms | 200 |
| `$51` | spindle run-down before the collet may open, ms | 5000 |
| `$52` | wait for the at-speed relay at most, ms (0 = do not wait) | 0 |
| `$53` | at-speed lost while cutting: 0 ignore, 1 feed hold, 2 alarm | 2 |
| `$54` | fixed wait after `M3`/`M4` without the relay, ms | 0 |
| `$55` | servo / VFD reset pulse, ms | 500 |
| `$56` | direction change → next step, µs (up to 1000) | 0 |
| `$57` | central STOP input (D49) in use | 0 |
| `$58` | `M6`: 0 error (upstream), 1 pause for a manual tool change | 1 |
| `$59` | Z brake: 0 the drive works it, 1 the BRAKE output | 1 |
| `$60`–`$67` | input channel of limit X−, X+, Y−, Y+, Z−, Z+, A−, A+ | 1–8 |
| `$68`–`$71` | input channel of servo alarm X, Y, Z, A | 9–12 |
| `$72` | input channel of the probe | 13 |
| `$73`–`$76` | input channel of the reset, feed hold, cycle start and door buttons | 14–17 |
| `$77` | input channel of the spindle at-speed relay | 18 |
| `$78` | input channel of the spindle fault relay | 19 |
| `$79` | NC inputs: bit n−1 = IN*n*, bit 20 = STOP, bit 21 = DRV PWR | 0 |
| `$80`, `$81` | output channel of spindle FWD, REV | 1, 2 |
| `$82`, `$83` | output channel of flood, mist | 3, 4 |
| `$84`–`$89` | output channel of AUX0–AUX5 | 5, 6, 7, 8, 12, 0 |
| `$90` | output channel of the collet | 9 |
| `$91` | output channel of the servo alarm reset | 10 |
| `$92` | output channel of the VFD fault reset | 11 |
| `$93` | inverted outputs: bit n−1 = OUT*n* | 0 |
| `$94` | watch the driver power input (D53) | 0 |
| `$95` | the drive supply must be back this long before `$H`/`$X`, ms | 1000 |
| `$96` | handwheel: 0 off, 1 on, 2 on with the direction reversed | 0 |
| `$97` | handwheel step at x1, mm (degrees for a rotary A) | 0.001 |
| `$98` | highest handwheel feed, mm/min | 3000 |

Channel 0 means "not used". The same channel cannot carry two functions
(`error:42`), except the minus and plus limits of one axis, which then work
as two switches in series.

## Commands

The standard Grbl commands all work: `$$ $# $G $I $N $x=val $Nx=line $J=line
$SLP $C $X $H $HX $HY $HZ $HA`, plus the real-time commands `~ ! ?` and
Ctrl-X. This port adds:

| Command | What it does |
|---|---|
| `$I` | build info plus diagnostics: inputs, outputs, `estop=`, `drv=`, `mpg=`, `motor=`, `touch=`, `rgb=`, … (answered in every state) |
| `$COLLET=1` / `$COLLET=0` | open / close the collet |
| `$F`, `$F=name`, `$FS`, `$FR` | USB stick: list, run a file, STOP, re-read (see [USB stick](USB-Stick)) |
| `$FT=`, `$FW=`, `$FD=`, `$FF=ERASE`, `$FX=` | USB stick: read test, write, delete, format, sector dump |
| `$SCREEN` | sends the display's framebuffer (used by `tools/screenshot.py`) |
| `$TOUCH=x,y[,ms[,delay]]` | presses the touch screen, for tests |
| `$TIN=n,v[,ms]`, `$TSW=n,X+5` | test hooks: pull an input, or make a virtual limit switch |
| `$TMPG=axis,step`, `$TMPW=n[,rate]` | test hooks: set the handwheel's selectors, turn its wheel |
| `$SPLASH[=ms]` | shows the splash screen again |

None of the test hooks survives a power cycle.

## Settings versions

| Version | What changed |
|---|---|
| 21 | I/O channels. The first start of this firmware restored the defaults. |
| 22 | added `$94`, `$95` (driver power). Version 21 is taken over. |
| 23 | added `$96`–`$98` (handwheel). Versions 21 and 22 are taken over. |

The display shows the settings version on the splash screen.
