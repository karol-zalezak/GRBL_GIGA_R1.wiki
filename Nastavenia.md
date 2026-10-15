*[English version →](Settings)*

Nastavenia sa menia príkazom `$n=hodnota` zo sendera alebo na stránke `$$`
displeja, len keď je Grbl v pokoji alebo v alarme. Ukladajú sa do vnútornej
flash STM32 a prežijú vypnutie aj nahranie firmvéru.

* Masky osí: X = 1, Y = 2, Z = 4, A = 8.
* Masky vstupov: bit n−1 = IN*n*.
* Masky výstupov: bit n−1 = OUT*n*.

## Nastavenia z pôvodného Grbl

`$5` a `$6`, inverzia koncákov a sondy v pôvodnom Grbl, sú zrušené. Každý
vstup má namiesto toho vlastný bit v `$79`.

| Nastavenie | Význam | Predvolene |
|---|---|---|
| `$0` | krokový impulz, µs (najmenej 3) | 10 |
| `$1` | ako dlho zostanú drivery zapnuté po pohybe, ms (255 = stále) | 25 |
| `$2` | inverzia krokového impulzu, maska osí | 0 |
| `$3` | inverzia smeru, maska osí | 0 |
| `$4` | inverzia pinu enable | 0 |
| `$10` | stavové hlásenie: 1 = MPos, 2 = buffer | 1 |
| `$11` | odchýlka v rohoch (junction deviation), mm | 0.010 |
| `$12` | tolerancia oblúkov, mm | 0.002 |
| `$13` | hlásenia v palcoch | 0 |
| `$20` | softvérové limity (vyžadujú homing) | 0 |
| `$21` | hardvérové limity | 0 |
| `$22` | homing | 0 |
| `$23` | smer homingu, maska osí (bit nastavený = mínusový koniec) | 0 |
| `$24` | pomalý posuv homingu, mm/min | 25 |
| `$25` | rýchly posuv homingu, mm/min | 500 |
| `$26` | odrušenie spínača pri homingu, ms | 250 |
| `$27` | odsun od spínača po homingu, mm | 1 |
| `$30` | max. otáčky vretena, ot./min (100 % PWM, 3,3 V na A12) | 1000 |
| `$31` | min. otáčky vretena, ot./min | 0 |
| `$32` | laserový režim | 0 |
| `$100`–`$103` | kroky na mm, X Y Z A (A: na stupeň, keď je rotačná) | 250, 250, 250, 8.889 |
| `$110`–`$113` | max. rýchlosť, mm/min (A: °/min) | 500, 500, 500, 3600 |
| `$120`–`$123` | zrýchlenie, mm/s² (A: °/s²) | 10, 10, 10, 360 |
| `$130`–`$133` | max. dráha, mm (A: stupne) | 200, 200, 200, 360 |

## Nastavenia, ktoré pridáva tento port

| Nastavenie | Význam | Predvolene |
|---|---|---|
| `$40` | kinematika: 0 karteziánska, 1 CoreXY | 0 |
| `$41` | CoreXY: `$110`/`$120` obmedzujú 0 každý motor, 1 osi hlavy | 0 |
| `$42` | os A: 0 rotačná, 1 lineárna, 2 druhý motor X, 3 druhý motor Y | 0 |
| `$43` | referovať samostatnú os A v `$H` | 0 |
| `$46` | výstupy AUX, ktoré idú s vretenom (AUX0 = 1 … AUX5 = 32) | 1 |
| `$48` | brzda Z: drivery zap. → brzda uvoľnená, ms | 200 |
| `$49` | brzda Z: brzda uvoľnená → prvý krok, ms | 100 |
| `$50` | brzda Z: zabrzdená → drivery vyp., ms | 200 |
| `$51` | dobeh vretena, kým sa smie otvoriť klieština, ms | 5000 |
| `$52` | čakať na relé otáčok najviac, ms (0 = nečakať) | 0 |
| `$53` | strata otáčok počas rezania: 0 ignorovať, 1 feed hold, 2 alarm | 2 |
| `$54` | pevné čakanie po `M3`/`M4` bez relé, ms | 0 |
| `$55` | impulz resetu serv / meniča, ms | 500 |
| `$56` | zmena smeru → ďalší krok, µs (do 1000) | 0 |
| `$57` | vstup centrálneho STOP (D49) sa používa | 0 |
| `$58` | `M6`: 0 chyba (ako pôvodné Grbl), 1 pauza na ručnú výmenu nástroja | 1 |
| `$59` | brzda Z: 0 ju riadi driver, 1 výstup BRAKE | 1 |
| `$60`–`$67` | vstupný kanál koncákov X−, X+, Y−, Y+, Z−, Z+, A−, A+ | 1–8 |
| `$68`–`$71` | vstupný kanál alarmov serv X, Y, Z, A | 9–12 |
| `$72` | vstupný kanál sondy | 13 |
| `$73`–`$76` | vstupný kanál tlačidiel reset, feed hold, cycle start a dverí | 14–17 |
| `$77` | vstupný kanál relé „otáčky dosiahnuté“ | 18 |
| `$78` | vstupný kanál relé poruchy vretena | 19 |
| `$79` | NC vstupy: bit n−1 = IN*n*, bit 20 = STOP, bit 21 = DRV PWR | 0 |
| `$80`, `$81` | výstupný kanál vretena FWD, REV | 1, 2 |
| `$82`, `$83` | výstupný kanál chladenia flood, mist | 3, 4 |
| `$84`–`$89` | výstupný kanál AUX0–AUX5 | 5, 6, 7, 8, 12, 0 |
| `$90` | výstupný kanál klieštiny | 9 |
| `$91` | výstupný kanál resetu alarmu serv | 10 |
| `$92` | výstupný kanál resetu poruchy meniča | 11 |
| `$93` | invertované výstupy: bit n−1 = OUT*n* | 0 |
| `$94` | strážiť vstup napájania driverov (D53) | 0 |
| `$95` | ako dlho musí byť napájanie driverov späť pred `$H`/`$X`, ms | 1000 |
| `$96` | ručné koliesko: 0 vyp., 1 zap., 2 zap. s opačným smerom | 0 |
| `$97` | krok kolieska pri x1, mm (stupne pri rotačnej A) | 0.001 |
| `$98` | najvyšší posuv kolieska, mm/min | 3000 |

Kanál 0 znamená „nepoužité“. Ten istý kanál nemôže niesť dve funkcie
(`error:42`), okrem mínusového a plusového koncáka jednej osi, ktoré potom
fungujú ako dva spínače v sérii.

## Príkazy

Fungujú všetky štandardné príkazy Grbl: `$$ $# $G $I $N $x=val $Nx=line
$J=line $SLP $C $X $H $HX $HY $HZ $HA`, plus príkazy v reálnom čase `~ ! ?`
a Ctrl-X. Tento port pridáva:

| Príkaz | Čo robí |
|---|---|
| `$I` | informácie o builde a diagnostika: vstupy, výstupy, `estop=`, `drv=`, `mpg=`, `motor=`, `touch=`, `rgb=`, … (odpovedá v každom stave) |
| `$COLLET=1` / `$COLLET=0` | otvorí / zatvorí klieštinu |
| `$F`, `$F=meno`, `$FS`, `$FR` | USB kľúč: zoznam, spustenie súboru, STOP, nové načítanie (pozri [Programy z USB kľúča](Programy-z-USB-kľúča)) |
| `$FT=`, `$FW=`, `$FD=`, `$FF=ERASE`, `$FX=` | USB kľúč: test čítania, zápis, mazanie, formátovanie, výpis sektora |
| `$SCREEN` | pošle framebuffer displeja (používa ho `tools/screenshot.py`) |
| `$TOUCH=x,y[,ms[,delay]]` | stlačí dotykovú obrazovku, na testy |
| `$TIN=n,v[,ms]`, `$TSW=n,X+5` | testovacie háčiky: stiahnutie vstupu, virtuálny koncový spínač |
| `$TMPG=os,krok`, `$TMPW=n[,rýchlosť]` | testovacie háčiky: prepínače kolieska, otočenie kolieskom |
| `$SPLASH[=ms]` | znova ukáže úvodnú obrazovku |

Žiaden testovací háčik neprežije vypnutie napájania.

## Verzie nastavení

| Verzia | Čo sa zmenilo |
|---|---|
| 21 | I/O kanály. Prvý štart tohto firmvéru obnovil predvolené hodnoty. |
| 22 | pribudli `$94`, `$95` (napájanie driverov). Verzia 21 sa prevezme. |
| 23 | pribudli `$96`–`$98` (ručné koliesko). Verzie 21 a 22 sa prevezmú. |

Displej ukazuje verziu nastavení na úvodnej obrazovke.
