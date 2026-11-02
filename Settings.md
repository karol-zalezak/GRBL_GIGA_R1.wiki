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
| `$30` | spindle max speed, rpm (3.3 V on A12; 100 % PWM with `$38`) | 1000 |
| `$31` | spindle min speed, rpm | 0 |
| `$32` | laser mode (needs the PWM, `$38`) | 0 |
| `$100`–`$103` | steps per mm, X Y Z A (A: per degree when rotary) | 250, 250, 250, 8.889 |
| `$110`–`$113` | max rate, mm/min (A: deg/min) | 500, 500, 500, 3600 |
| `$120`–`$123` | acceleration, mm/s² (A: deg/s²) | 10, 10, 10, 360 |
| `$130`–`$133` | max travel, mm (A: degrees) | 200, 200, 200, 360 |

## Settings this port adds

| Setting | Meaning | Default |
|---|---|---|
| `$33` | spindle VFD over RS485: 0 none, 1 Delta | 0 |
| `$34` | VFD Modbus address (1–247) | 1 |
| `$35` | VFD baud rate (1200–115200) | 9600 |
| `$36` | VFD frame: 0 8N1, 1 8N2, 2 8E1, 3 8O1, 4 8E2, 5 8O2 | 1 |
| `$37` | VFD frequency at S = `$30`, Hz | 400 |
| `$38` | spindle PWM on OUT7 (D6): 0 off, 1 on, 2 inverted | 0 |
| `$39` | operator panel buttons START / HOLD / STOP (A4–A6) | 1 |
| `$40` | kinematics: 0 Cartesian, 1 CoreXY | 0 |
| `$41` | CoreXY: `$110`/`$120` limit 0 each motor, 1 the head's axes | 0 |
| `$42` | A axis: 0 rotary, 1 linear, 2 second X motor, 3 second Y motor | 0 |
| `$43` | home an independent A axis in `$H` | 0 |
| `$44`, `$45` | operator panel potentiometer A0 / A1: 0 none, 1 feed, 2 spindle, 3 rapid override | 0, 0 |
| `$46` | AUX outputs that run with the spindle (AUX0 = 1 … AUX5 = 32) | 1 |
| `$48` | Z brake: drives on → brake released, ms | 200 |
| `$49` | Z brake: brake released → first step, ms | 100 |
| `$50` | Z brake: brake on → drives off, ms | 200 |
| `$51` | spindle run-down before the collet may open, ms | 5000 |
| `$52` | wait for the at-speed relay (or the VFD) at most, ms (0 = do not wait); also before a hold or a closed door resumes with the spindle restarted | 0 |
| `$53` | at-speed lost while cutting: 0 ignore, 1 feed hold, 2 alarm | 2 |
| `$54` | fixed wait after `M3`/`M4` without the relay, ms; also before such a resume | 0 |
| `$55` | servo / VFD reset pulse, ms | 500 |
| `$56` | direction change → next step, µs (up to 1000) | 0 |
| `$57` | central STOP: 0 off, 1 STOP (D49), 2 STOP + STOP1 (D23) | 0 |
| `$58` | `M6`: 0 error (upstream), 1 pause for a manual tool change | 1 |
| `$59` | Z brake: 0 the drive works it, 1 the BRAKE output | 1 |
| `$60`–`$67` | input channel of limit X−, X+, Y−, Y+, Z−, Z+, A−, A+ | 1–8 |
| `$68`–`$71` | input channel of servo alarm X, Y, Z, A | 17–20 |
| `$72` | input channel of the probe | 9 |
| `$73`–`$76` | input channel of the reset, feed hold, cycle start and door buttons | 13, 14, 15, 10 |
| `$77` | input channel of the spindle at-speed relay | 11 |
| `$78` | input channel of the spindle fault relay | 12 |
| `$79` | NC inputs: bit n−1 = IN*n*, bit 20 = STOP, bit 21 = DRV PWR, bit 22 = STOP1 | 0 |
| `$80`, `$81` | output channel of spindle FWD, REV | 1, 2 |
| `$82`, `$83` | output channel of flood, mist | 3, 4 |
| `$84`–`$89` | output channel of AUX0–AUX5 | 5, 6, 7, 8, 12, 14 |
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
as two switches in series. OUT1–OUT14 can be used; OUT7 only while `$38=0`.

The default inputs are those of shield v4, with the servo alarms on
IN17–IN20. They apply to new settings (`$RST=$`): a firmware update keeps
the assignment a board already has.

## Spindle VFD over RS485 (`$33`–`$37`)

With `$33=1` Grbl also runs the spindle VFD over RS485 as a **Modbus RTU**
master (pins on [Wiring](Wiring)); the FWD/REV outputs and the 0–10 V keep
working. `M3`/`M4` run forward / reverse, `M5` and `S0` stop, the frequency
is S / `$30` × `$37` (S limited to `$31`–`$30`, scaled by the override).
Every 100 ms Grbl reads the drive's status: its output frequency is "at
speed" for `$52`/`$53` (instead of the relay), its error code is a VFD fault
(`ALARM:19`). A drive that does not answer while the spindle should or may
run, refuses a command, does not follow it or stops by itself (its keypad
STOP) is `ALARM:23`.

The first profile is **Delta** (MS300, C2000, VFD-E). Set the drive — the
VFD-E numbers some parameters differently:

| | MS300 / C2000 | VFD-E |
|---|---|---|
| frequency source RS485 | `00-20`=1 | `02-00`=3 |
| run command source RS485 | `00-21`=2 | `02-01`=3 (keeps the keypad STOP) |
| address = `$34` | `09-00` | `09-00` |
| baud rate = `$35` | `09-01` in kbps (9.6) | `09-01`: 0 4800, 1 9600, 2 19200, 3 38400 |
| on a communication loss: ramp or coast to a stop | `09-02`=1 or 2 | `09-02`=1 or 2 (3, the factory setting, keeps running) |
| communication timeout | `09-03`=3.0 s | `09-03`=3.0 s |
| RTU frame = `$36` | `09-04` = 12 + `$36` (13 = 8N2) | `09-04`: 6 8N1, 3 8N2, 4 8E1, 5 8O1, 7 8E2, 8 8O2 (factory 0 is ASCII) |
| highest frequency, at least `$37` | `01-00` | `01-00` |

On the VFD-E the RS485 is its RJ-45 socket: pin 5 SG+ to A, pin 4 SG− to B,
pin 3 GND (not on the VFD\*E\*C models).

`$VFD` shows the link, what Grbl wants and what the drive reports;
`$VFD=R2100,4` reads and `$VFD=W2000,12` writes drive registers
(hexadecimal). Not with laser mode.

## PWM on OUT7 (`$38`)

The spindle speed is always on A12 (0–3.3 V). A PWM carrier (1 kHz) on D6
needs `$38`: **0** off, D6 is the output OUT7 (default); **1** PWM; **2**
PWM inverted at the pin, for a TTL PWM input behind an output that sinks to
0 V. While the PWM is on, no function can be put on OUT7 (`error:42`).
Laser mode (`$32`) needs the PWM (`error:17`).

## Operator panel (`$39`, `$44`, `$45`)

* `$39=1` (default): the panel's **START** and **HOLD** buttons (A4, A5) are
  cycle start and feed hold. **STOP** (A6) ends the program with a controlled
  stop: feed hold, then a reset with the position kept and no alarm, the
  spindle off, `[MSG:Panel STOP]`. It is not the safety STOP on D49.
* `$44` / `$45`: what the potentiometer on A0 / A1 sets when it is turned —
  0 nothing (default), 1 feed override, 2 spindle override, 3 rapid
  override. Usually `$44=1`, `$45=2`. 10–100 % on the left half, 100 %
  around the middle, up to 200 % on the right (rapid: 25 / 50 / 100 %). The
  PC and the touch screen can still change the override until the knob is
  turned again.


## Commands

The standard Grbl commands all work: `$$ $# $G $I $N $x=val $Nx=line $J=line
$SLP $C $X $H $HX $HY $HZ $HA`, plus the real-time commands `~ ! ?` and
Ctrl-X. This port adds:

| Command | What it does |
|---|---|
| `$I` | build info plus diagnostics: inputs, outputs, `estop=`, `drv=`, `mpg=`, `vfd=`, `pnl=`, `pwm=`, `d6=`, `motor=`, `touch=`, `rgb=`, … (answered in every state) |
| `$VFD`, `$VFD=R<reg>[,n]`, `$VFD=W<reg>,<value>` | the spindle VFD over RS485: its state; read / write its registers (hexadecimal, Idle or Alarm) |
| `$COLLET=1` / `$COLLET=0` | open / close the collet |
| `$F`, `$F=name`, `$FS`, `$FR` | USB stick: list, run a file, STOP, re-read (see [USB stick](USB-Stick)) |
| `$FT=`, `$FW=`, `$FD=`, `$FF=ERASE`, `$FX=` | USB stick: read test, write, delete, format, sector dump |
| `$SCREEN` | sends the display's framebuffer (used by `tools/screenshot.py`) |
| `$TOUCH=x,y[,ms[,delay]]` | presses the touch screen, for tests |
| `$TIN=n,v[,ms]`, `$TSW=n,X+5` | test hooks: pull an input, or make a virtual limit switch |
| `$TMPG=axis,step`, `$TMPW=n[,rate]` | test hooks: set the handwheel's selectors, turn its wheel |
| `$TVFD=mode[,code]` | test hook: a simulated Delta drive instead of the RS485 port (1 healthy, 2 fault, 3 silent, 4 broken answers, 5 keypad, 6 its keypad STOP once, 0 off) |
| `$TPNL=mask[,ms]`, `$TPOT=n,value` | test hooks: press the panel buttons (1 START, 2 HOLD, 4 STOP), set a potentiometer's reading (0–4095, −1 = the pin) |
| `$SPLASH[=ms]` | shows the splash screen again |

None of the test hooks survives a power cycle.

## Settings versions

| Version | What changed |
|---|---|
| 21 | I/O channels. The first start of this firmware restored the defaults. |
| 22 | added `$94`, `$95` (driver power). Version 21 is taken over. |
| 23 | added `$96`–`$98` (handwheel). Versions 21 and 22 are taken over. |
| 24 | added `$33`–`$37` (spindle VFD over RS485). Versions 21–23 are taken over. |
| 25 | added `$38` (PWM on D6), `$39`, `$44`, `$45` (operator panel). Versions 21–24 are taken over; with laser mode on, `$38` becomes 1. |
| 26 | the outputs numbered in shield v4's terminal order: D6 OUT13 → OUT7, D5 D4 D3 D2 D14 D15 OUT7–OUT12 → OUT8–OUT13. Versions 21–25 are taken over with every function (`$80`–`$92`) and inversion (`$93`) on its pin. |

The display shows the settings version on the splash screen.
