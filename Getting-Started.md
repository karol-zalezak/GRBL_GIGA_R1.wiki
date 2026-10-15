*[Slovenská verzia →](Začíname)*

This page covers installing the board core, putting the firmware on the
board, and the first connection. Then continue with [Wiring](Wiring) and
[Commissioning](Commissioning).

## 1. Get the code into a folder named `Grbl_Giga_R1`

Arduino wants the sketch folder to have the name of the `.ino` file inside
it, `Grbl_Giga_R1`, but the repository is called `GRBL_GIGA_R1`. Clone it
under the right name:

```bash
git clone https://github.com/karol-zalezak/GRBL_GIGA_R1.git Grbl_Giga_R1
```

Or download the ZIP from GitHub (Code → Download ZIP), unpack it, and rename
the folder `GRBL_GIGA_R1-main` to `Grbl_Giga_R1`.

Nothing else needs installing. The USB host stack, FatFs and the fonts are
all in `src/`.

## 2. Install the board core

* **Arduino IDE 2.x:** in Boards Manager, install **Arduino Mbed OS GIGA
  Boards**.
* **arduino-cli:**

  ```bash
  arduino-cli core install arduino:mbed_giga
  ```

The firmware was built and tested with core version 4.6.0.

### Windows: the DFU driver

Uploads go through the board's DFU bootloader, which needs a WinUSB driver.
The Arduino IDE installs it together with the core and asks for
administrator rights. If you only use `arduino-cli`, run this once in an
**administrator** PowerShell:

```bash
pnputil /add-driver "$env:LOCALAPPDATA\Arduino15\packages\arduino\hardware\mbed_giga\4.6.0\drivers\giga.inf" /install
```

## 3. Upload the sketch twice, once per core

The same sketch holds both programs. Every build must use the same flash
split, **"1.5MB M7 + 0.5MB M4"**.

### In the Arduino IDE

1. Open `Grbl_Giga_R1.ino`.
2. Select **Tools → Board → Arduino GIGA R1**.
3. Select **Tools → Flash split → 1.5MB M7 + 0.5MB M4**.
4. Select **Tools → Target core → Main Core**, then **Upload**. This puts
   Grbl on the M7.
5. Select **Tools → Target core → M4 Co-processor**, then **Upload** again.
   This puts the display program on the M4.

### From the command line

In Git Bash, this builds both programs and uploads them, the M7 first:

```bash
./build.sh COM5
```

`./build.sh COM5 m7` or `./build.sh COM5 m4` uploads only one of them. The
FQBNs are:

```
arduino:mbed_giga:giga:target_core=cm7,split=75_25
arduino:mbed_giga:giga:target_core=cm4,split=75_25
```

The first start after the first upload resets the board once by itself.
That is normal: Grbl turns off the factory option that starts the M4 on its
own, so that the M7 decides when the M4 starts.

## 4. First connection

1. Connect a sender (UGS, bCNC, Candle, ioSender, LaserGRBL…) or any serial
   terminal to the board's COM port. The board uses native USB, so the baud
   rate does not matter.
2. Check that the board answers with:

   ```
   Grbl 1.1h ['$' for help]
   [MSG:GIGA-R1/STM32H747 A=rotary nvs=1 display=1]
   ```

   * `nvs=1`: the settings flash works.
   * `display=1`: the M4 program runs.
3. Check the display. It shows the splash screen, then the DRO page.
4. Run `$I`. It lists the build and the state of every input, output and
   subsystem. This is useful when you ask for help.

Without the Display Shield, or without the M4 program, Grbl runs exactly the
same and reports `display=0`.

## Updating the firmware

* Upload both cores again as above. Uploads do not touch the settings
  sectors, so the settings stay.
* If a new version changes the settings format, Grbl restores the defaults,
  including the G54–G59 offsets. Versions 21 → 22 → 23 only add settings and
  keep the old values.
* **Before every update, save the output of `$$` and `$#`.**

## Next

* [Wiring](Wiring): what to connect where.
* [Commissioning](Commissioning): set up the axes, inputs, limits and homing.
