*[Slovenská verzia →](Alarmy-a-chyby)*

An **alarm** (`ALARM:n`) stops the machine and locks out G-code until it is
cleared:

* Some alarms are **critical**: the display says "Reset to continue". These
  first need a reset (Ctrl-X, the RESET button or the reset input), then
  `$X` or `$H`.
* The others need only `$X` (unlock) or `$H` (home).

An **error** (`error:n`) only refuses one line. Nothing else changes.

The display shows the text of the alarm or error on its message line.

## Alarms

| Alarm | Meaning | What to do |
|---|---|---|
| `ALARM:1` | **Hard limit**: a limit switch closed. `[MSG:Limit X-]` names the axis and the end. | The position is probably lost. Reset, `$X`, jog **away** from the switch (only away is allowed), then home again. |
| `ALARM:2` | **Soft limit**: the target lies outside the travel. The position is kept. | Check the program and the work offsets (`$#`). |
| `ALARM:3` | **Reset during motion.** The position may be lost. | Home again. To stop a program from the USB stick without losing the position, use its STOP instead. |
| `ALARM:4` | **Probe**: the probe was already triggered before `G38.x`. | Check the probe wiring and its NC/NO bit in `$79`. |
| `ALARM:5` | **Probe**: no contact within the programmed distance. | Move closer or increase the distance. |
| `ALARM:6` | **Homing** ended by a reset. | Start `$H` again. |
| `ALARM:7` | **Homing**: the safety door opened. | Close the door, then `$H`. |
| `ALARM:8` | **Homing**: the pull-off did not clear the switch. | Increase `$27`, and check the switch. |
| `ALARM:9` | **Homing**: no switch found within the search distance. | Check the switch wiring, its channel (`$60`–`$67`) and the direction (`$23`). |
| `ALARM:10` | **Homing with two motors** (`$42=2/3`): the second switch did not close within 5 % of the travel. | The gantry is racked, or a switch is faulty. Check it before homing again. |
| `ALARM:14` | **Spindle not at speed** within `$52` ms, or "at speed" was lost while cutting (`$53=2`). | Check the VFD and its relay on `$77` — over RS485 (`$33`), its output frequency against `$37` and its limits (`01-00`). |
| `ALARM:17` | **Servo alarm**: a drive's alarm input (`$68`–`$71`) is active. | Find the cause on the drive. The reset sends a `$55` ms pulse on the servo reset output. |
| `ALARM:18` | **Central STOP** (D49, or STOP1 on D23 with `$57=2`). | Release the STOP, reset, then `$X` or `$H`. A reset while STOP is still active keeps the alarm. |
| `ALARM:19` | **VFD fault**: the fault relay (`$78`), or the drive's error code over RS485 (`$33`, `$VFD` shows `err=`). FWD/REV were dropped at once. | Remove the cause. `$X` pulses the VFD reset output and, over RS485, sends the drive's fault reset. While the fault lasts, `$X` gives `error:43`. |
| `ALARM:20` | **Homing hit the far switch**, the one at the wrong end. | Fix `$23`, or the wires of the two switches are swapped. |
| `ALARM:21` | **USB program stopped on a G-code error.** | `$F` or the FILE page shows the line and the error. Fix the file. |
| `ALARM:22` | **The drives lost their supply** (D53, `$94=1`). The position is lost. | Restore the supply and wait `$95` ms (until then `$H`/`$X` give `error:50`). Then home with `$H`. |
| `ALARM:23` | **The VFD over RS485** (`$33`) cannot be trusted with the spindle: it does not answer while the spindle should or may still run, it refused a command, or it does not run, stop or take the frequency as told for 1 s, or it ran as told and then stopped by itself (its keypad STOP: Grbl does not start it again). The machine stopped under control; the position is kept. | `$VFD` shows why (`link=`, `trouble=` 1 silent, 2 refused, 3 not following, 4 stopped by itself, `remote=`). Check the wiring, `$34`–`$36` against the drive's `09-00`/`09-01`/`09-04`, and the frequency and run sources = RS485 (`00-20`/`00-21`, on the VFD-E `02-00`/`02-01`). Until the drive answers again, `$X`/`$H` give `error:51`. |

## Errors this port adds

| Error | Meaning |
|---|---|
| `error:39` | `M3`/`M4` refused: the collet is open. |
| `error:40` | Refused while the central STOP is active, or after it until a reset. |
| `error:41` | A jog towards a limit switch that is closed. Jog the other way. |
| `error:42` | That I/O channel already carries another function — or it is OUT7 while it is the spindle PWM (`$38`). |
| `error:43` | Refused while the VFD fault input is active. |
| `error:44` | The collet may not open now: the spindle is running or running down (`$51`), the machine is moving, or STOP is active. |
| `error:45` | `$H`: an axis has no limit switch at the end that `$23` homes it to. |
| `error:46` | No USB stick, or the display core (M4) is not running. |
| `error:47` | The file cannot be read or written. A `[MSG:USB stick: …]` line says why. |
| `error:48` | A program from the USB stick is running. Only read-only `$` commands and `$FS` are accepted. |
| `error:49` | The display cannot start a program while the PC is sending lines. |
| `error:50` | `$H`/`$X` refused: the drives have no supply, or the supply has not been back for `$95` ms yet. |
| `error:51` | The VFD over RS485 does not answer, refuses, does not follow or stopped by itself (see `ALARM:23`); also when `$VFD=R`/`W` gets no answer. |
| `error:52` | `$VFD=R`/`W`: the drive answered with a Modbus exception (`[MSG:VFD exception n]`: 1 function, 2 register, 3 value). |

## Upstream Grbl errors

| Error | Meaning |
|---|---|
| 1 | A G-code word has no letter. |
| 2 | A number is missing or badly formatted. |
| 3 | Unknown `$` command. |
| 4 | Negative value where a positive one is required. |
| 5 | The setting is disabled, or conflicts with another one (for example `$40=1` together with a second A motor, or laser mode together with the VFD, `$33`). |
| 6 | Step pulse below 3 µs. |
| 7 | Settings read failed. The defaults were restored. |
| 8 | The `$` command needs Grbl to be idle. Also given for a touch command that could not run within 0.5 s, and for `$33`–`$36` while the spindle runs. |
| 9 | G-code is locked out during an alarm or a jog. |
| 10 | Soft limits need homing enabled. |
| 11 | Line too long. |
| 12 | The setting would exceed the maximum step rate. |
| 13 | The safety door is open. |
| 14 | Startup line or build info too long. |
| 15 | The jog target exceeds the travel. |
| 16 | Invalid jog command. |
| 17 | Laser mode needs the PWM (`$38` > 0). |
| 20 | Unsupported G-code command. |
| 21 | Two commands of one modal group in one block. |
| 22 | Feed rate not set. |
| 23 | The command needs an integer value. |
| 24 | Two commands in one block need axis words. |
| 25 | A word is repeated in the block. |
| 26 | No axis words where the command needs them. |
| 27 | Invalid line number. |
| 28 | A required value word is missing. |
| 29 | G59.x is not supported. |
| 30 | G53 is allowed only with G0 and G1. |
| 31 | Axis words where no command uses them. |
| 32 | The arc has no axis word in its plane. |
| 33 | Invalid motion target. |
| 34 | Invalid arc radius. |
| 35 | The arc has no offset word in its plane. |
| 36 | Unused value words in the block. |
| 37 | G43.1 is not on the tool length axis. |
| 38 | Tool number too high. |

## Common situations

* **The display says "Waiting for Grbl on the M7 core...".** The M7 has not
  published its state for 3 s. Check the USB power, and upload the M7
  program again.
* **Nothing moves, and the state is Alarm right after power-up.**
  * `ALARM:18`: the STOP is active.
  * `ALARM:22`: the drives have no supply, and `$94=1`.
  * Homing is on (`$22=1`): Grbl asks for `$H` before any motion.
* **`[MSG:Panel STOP]` and Grbl's start message.** The operator panel's
  STOP button ended the program: a controlled stop and a reset, the
  position kept, no alarm.
* **The spindle does not start over RS485 and `$VFD` says `remote=0`.** The
  drive takes its frequency or run command from its keypad: set `00-20`
  and `00-21` to RS485 (on the VFD-E `02-00`=3 and `02-01`=3).
* **A touch button does nothing.**
  * It may need to be held: HOME and ALL=0 for 1 s, X=0 … A=0 for 0.8 s,
    UNLOCK and AUX for 0.5 s. The message line gives a hint.
  * It may be greyed out in the current state.
