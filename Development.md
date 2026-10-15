*[Slovenská verzia →](Vývoj)*

## Two cores, one sketch

`Grbl_Giga_R1.ino` is compiled once per core:

| Core | Code | What it does |
|---|---|---|
| **M7**, 480 MHz | `src/*.c`, `src/hal/` (`CORE_CM7`) | Grbl: parser, planner, stepper, settings, USB CDC to the PC |
| **M4**, 240 MHz | `src/m4/` (`CORE_CM4`) | display, touch, RGB LED, the USB stick (host stack + FatFs) |

The cores share only the block described in `src/grbl_shm.h`, which lives in
SRAM4.

* **M7 → M4:** the M7 writes its state under a sequence counter, 25 times a
  second.
* **M4 → M7:** the M4 writes back:
  * a heartbeat;
  * a ring of real-time bytes from the touch screen (hold, start, reset,
    overrides);
  * a mailbox for the touch commands (jog, home, unlock, zero).
* **Programs from the stick** go through a separate 8 kB line ring
  (`src/grbl_job.h`).

### Timers and priorities on the M7

| Timer / interrupt | Job | NVIC priority |
|---|---|---|
| TIM6, one-pulse mode | ends each step pulse | 0 |
| EXTI4 (D49) | central STOP | 0 |
| TIM7 | stepper interrupt | 1 |
| TIM17, 10 kHz | input scan and debouncing | 2 |
| everything of mbed, USB included | | below these |

mbed's critical sections are replaced by a version that masks by priority
(BASEPRI), so USB traffic cannot delay a step pulse. The README section
*How it works on the GIGA* explains this, and the two traps in mbed's flash
and MPU handling.

## Building

* **Full build of both cores** (Git Bash): `./build.sh`. Add the COM port to
  upload as well, for example `./build.sh COM5`.
* **Faster rebuilds during development:**
  1. Run one full verbose build and save its log:

     ```bash
     arduino-cli compile -v -b arduino:mbed_giga:giga:target_core=cm7,split=75_25 --build-path build/bp7 --output-dir build/m7 . > build/m7_log.txt
     ```

  2. After that, `python tools/fastbuild.py m7` (or `m4`) recompiles only the
     changed files and links.

  After adding or removing a source file, run the full build again.
* **Generated files:**
  * `src/m4/fonts.h` comes from `tools/gen_fonts.py` (DejaVu Sans Mono);
  * `src/m4/logo.h` comes from `tools/make_logo.py`, made from
    `docs/Grbl Logo.svg`.

## Tests

The scripts in `tests/` run against the board over USB. They need Python 3
and pyserial, and no machine. The port is found automatically by its USB ID;
`--port COM5` chooses it.

> **The tests rewrite the settings** (step scale, limits, I/O assignment…)
> and do not restore them. Save `$$` and `$#` first, and never run them with
> drives powered on a machine.

| Script | What it tests |
|---|---|
| `test_comm.py` | the link: banner, latency, real-time commands, throughput, soak |
| `test_steprate.py` | step rate accuracy up to 200 kHz, merged pulses, scan coverage |
| `test_stream.py` | G-code streaming under motion, feed hold |
| `test_axes.py` | A axis modes, slave pulses, outputs, M62–M65, servo alarm |
| `test_io.py` | I/O assignment, limits, homing, STOP, spindle relays, collet, M6, brake, `$56`, driver power (`--only` for one group) |
| `test_corexy.py` | CoreXY belt motor pulses, feed rate, `$41` |
| `test_touch.py` | every touch button and the `$$` editor through `$TOUCH`. `--shots` saves screenshots. |
| `test_mpg.py` | the handwheel through `$TMPG`/`$TMPW` |
| `test_job.py` | programs from the USB stick. It needs a FAT32/exFAT stick in the GIGA. |
| `scope_step.py`, `scope_dir.py` | STEP/DIR timing on a Tektronix MDO3034 |

The inputs are simulated with `$TIN`/`$TSW`, which pull the real pins, so
debouncing and the STOP interrupt take their normal path.

## Contributing

Issues and pull requests are welcome. The code is GPLv3, like Grbl.

* Match the style of the surrounding code.
* Run the tests that touch what you changed.
* Mention what you measured.
