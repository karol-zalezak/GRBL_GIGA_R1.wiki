*[English version →](Development)*

## Dve jadrá, jeden sketch

`Grbl_Giga_R1.ino` sa kompiluje raz pre každé jadro:

| Jadro | Kód | Čo robí |
|---|---|---|
| **M7**, 480 MHz | `src/*.c`, `src/hal/` (`CORE_CM7`) | Grbl: parser, planner, krokovanie, nastavenia, USB CDC do PC |
| **M4**, 240 MHz | `src/m4/` (`CORE_CM4`) | displej, dotyk, RGB dióda, USB kľúč (host stack + FatFs) |

Jadrá zdieľajú len blok popísaný v `src/grbl_shm.h`, ktorý leží v SRAM4.

* **M7 → M4:** M7 zapisuje svoj stav pod počítadlom sekvencie, 25-krát za
  sekundu.
* **M4 → M7:** M4 zapisuje späť:
  * heartbeat;
  * kruhový buffer bajtov v reálnom čase z dotykovej obrazovky (hold, start,
    reset, korekcie);
  * schránku pre dotykové príkazy (posuv, homing, odblokovanie, nulovanie).
* **Programy z kľúča** idú cez samostatný 8 kB kruhový buffer riadkov
  (`src/grbl_job.h`).

### Časovače a priority na M7

| Časovač / prerušenie | Úloha | Priorita NVIC |
|---|---|---|
| TIM6, režim jedného impulzu | ukončí každý krokový impulz | 0 |
| EXTI4 (D49) | centrálne STOP | 0 |
| TIM7 | prerušenie krokovania | 1 |
| TIM17, 10 kHz | skenovanie vstupov a odrušenie | 2 |
| všetko z mbed vrátane USB | | pod nimi |

Kritické sekcie mbed sú nahradené verziou, ktorá maskuje podľa priority
(BASEPRI), takže prevádzka na USB nemôže oneskoriť krokový impulz.
Vysvetľuje to časť README *Ako to funguje na GIGA* a sú tam aj dve pasce
v práci mbed s flash a MPU.

## Build

* **Úplný build oboch jadier** (Git Bash): `./build.sh`. S COM portom aj
  nahrá, napríklad `./build.sh COM5`.
* **Rýchlejšie prekompilovanie pri vývoji:**
  1. Raz spusti úplný podrobný build a ulož jeho log:

     ```bash
     arduino-cli compile -v -b arduino:mbed_giga:giga:target_core=cm7,split=75_25 --build-path build/bp7 --output-dir build/m7 . > build/m7_log.txt
     ```

  2. Potom `python tools/fastbuild.py m7` (alebo `m4`) prekompiluje len
     zmenené súbory a zlinkuje.

  Po pridaní alebo odobratí zdrojového súboru spusti znova úplný build.
* **Generované súbory:**
  * `src/m4/fonts.h` vytvára `tools/gen_fonts.py` (DejaVu Sans Mono);
  * `src/m4/logo.h` vytvára `tools/make_logo.py` z `docs/Grbl Logo.svg`.

## Testy

Skripty v `tests/` bežia proti doske cez USB. Potrebujú Python 3 a pyserial,
stroj nie. Port sa nájde automaticky podľa USB ID; `--port COM5` ho zvolí
ručne.

> **Testy prepisujú nastavenia** (mierku krokov, limity, priradenie I/O…)
> a nevracajú ich. Najprv si ulož `$$` a `$#` a nikdy ich nespúšťaj na stroji
> so zapnutými drivermi.

| Skript | Čo testuje |
|---|---|
| `test_comm.py` | linku: úvodný riadok, latenciu, príkazy v reálnom čase, priepustnosť, dlhodobý beh |
| `test_steprate.py` | presnosť rýchlosti krokov do 200 kHz, zlúčené impulzy, pokrytie skenovania |
| `test_stream.py` | posielanie G-kódu počas pohybu, feed hold |
| `test_axes.py` | režimy osi A, impulzy podriadeného motora, výstupy, M62–M65, alarm serva |
| `test_io.py` | priradenie I/O, koncáky, homing, STOP, relé vretena, klieštinu, M6, brzdu, `$56`, napájanie driverov (`--only` pre jednu skupinu) |
| `test_corexy.py` | impulzy remeňových motorov CoreXY, posuv, `$41` |
| `test_touch.py` | každé dotykové tlačidlo a editor `$$` cez `$TOUCH`. `--shots` uloží snímky obrazovky. |
| `test_mpg.py` | ručné koliesko cez `$TMPG`/`$TMPW` |
| `test_job.py` | programy z USB kľúča. Potrebuje v GIGA kľúč s FAT32/exFAT. |
| `scope_step.py`, `scope_dir.py` | časovanie STEP/DIR na osciloskope Tektronix MDO3034 |

Vstupy sa simulujú cez `$TIN`/`$TSW`, ktoré sťahujú skutočné piny, takže
odrušenie aj prerušenie STOP idú svojou normálnou cestou.

## Príspevky

Issues aj pull requesty sú vítané. Kód je pod GPLv3, ako Grbl.

* Píš v štýle okolitého kódu.
* Spusti testy, ktoré sa týkajú toho, čo si zmenil.
* Uveď, čo si nameral.
