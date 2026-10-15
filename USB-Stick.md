*[Slovenská verzia →](Programy-z-USB-kľúča)*

The machine can run G-code from a USB stick in the GIGA's **USB-A** port,
started on the display. No PC is needed. A sender on USB-C can still watch,
pause and resume.

![FILE page](https://github.com/karol-zalezak/GRBL_GIGA_R1/raw/main/docs/display_file.png)

## The stick

* **File system:** FAT32 or exFAT (FAT16 works too), with an MBR or GPT
  partition table. NTFS is not supported: the display shows it in red, and
  FORMAT fixes it.
* **Files:** only the **root directory** is read, and only G-code
  extensions: `.nc .ngc .gcode .gc .tap .txt .cnc`.
  * At most 40 files are listed, sorted by name.
  * Names can be up to 47 characters. Accented letters show without their
    accents.
* The stick can stay in the GIGA for good. Files go onto it from the PC
  (below).

## Running a program from the display

1. Plug the stick in. The top bar shows `Stick FAT32` or `Stick exFAT` in
   green.
2. Open the **FILE** page and select the file with prev/next.
3. **Hold START for 1 s.**
   * A file that has not run before (by name, size and date) first goes
     through a **check pass**. Grbl parses the whole file in check mode
     (`$C`), counts its lines and finds its X/Y/Z range. Nothing moves.
   * If the check finds an error, the program does not start. The page shows
     the line and the error.
4. The page then shows the progress, the line, and the elapsed and remaining
   time.
5. To control the run:
   * `M0`/`M1` pause, and START resumes.
   * `M6` pauses for a manual tool change: open the collet with COLLET on
     the I/O page, change the tool, close it, then START.
   * **STOP** (hold 0.5 s) stops the program and **keeps the position**:
     no `ALARM:3`.
   * HOLD in the right column pauses, and START resumes.

The display starts a program only in Idle, with no STOP active, and after the
PC has been quiet for a second.

## Running a program from the PC

| Command | What it does |
|---|---|
| `$F` | stick state, file system, free space, the files, and the last job |
| `$F=name` | runs the file. The name is taken as typed, spaces included, and matched without case. |
| `$FS` | STOP: holds and keeps the position |
| `$FR` | reads the directory again |

While a program runs:

* G-code from the PC is refused with `error:48`. Only the read-only `$`
  commands and `$FS` are accepted.
* The status report carries `|SD:<percent>,<file>`.

## Copying files from the PC

`tools/usbfiles.py` needs Python 3 and pyserial (`pip install pyserial`).
The stick stays in the GIGA, and no sender may have the port open.

```bash
python tools/usbfiles.py ls
python tools/usbfiles.py put part.nc "Front panel.nc"
python tools/usbfiles.py sync D:\CNC\programs
python tools/usbfiles.py sync D:\CNC\programs --delete
python tools/usbfiles.py rm old.nc
python tools/usbfiles.py format
```

* The port is found automatically. Use `--port COM5` to choose it.
* `sync` copies the files that are new or changed (by size and date). With
  `--delete` it also removes files the folder no longer has. `--dry-run`
  shows what would happen.
* Every copy is read back on the GIGA and checked with CRC-32.
* Speed is about 135 kB/s: a 2 MB file takes 15 s.
* Names lose their accents, and `!`, `~` and `?` become `_`.

## Formatting

On the FILE page, the **FORMAT** button next to the stick status must be
held for 3 s. From the PC, use `$FF=ERASE` or `usbfiles.py format`.

* The stick gets FAT32 up to 32 GB and exFAT above.
* The layout is one partition with an MBR like the one Windows writes.
* An 8 GB stick takes 10 s for FAT32, or 5 s for exFAT.
* **Everything on the stick is lost.**

## Troubleshooting

| Symptom | Cause, remedy |
|---|---|
| `No USB stick` | Not plugged in, or not detected. Plug it in again, or try another stick. |
| `Stick NTFS` (red) | NTFS is not supported. FORMAT it (hold 3 s). |
| `Stick error` (red) | The stick cannot be mounted. `$F` shows the error number. FORMAT it if its contents are not needed. |
| The file is not listed | It is not in the root directory, or its extension is not a G-code one. |
| `error:46` | No stick, or the M4 program is not running. |
| `error:47` | The file cannot be read. The `[MSG:USB stick: …]` line says why. |
| `error:49` | The PC is sending. Stop the sender's stream. |
| The stick was pulled out during a run | The program stops at once and the position is kept. Plug it back in and start again. |
| Windows does not give the stick a drive letter | Windows' own record of the device is the problem, not the format. Format it once with diskpart as administrator, then format it again on the GIGA. |
