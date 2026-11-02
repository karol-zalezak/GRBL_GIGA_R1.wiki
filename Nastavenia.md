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
| `$30` | max. otáčky vretena, ot./min (3,3 V na A12; 100 % PWM s `$38`) | 1000 |
| `$31` | min. otáčky vretena, ot./min | 0 |
| `$32` | laserový režim (potrebuje PWM, `$38`) | 0 |
| `$100`–`$103` | kroky na mm, X Y Z A (A: na stupeň, keď je rotačná) | 250, 250, 250, 8.889 |
| `$110`–`$113` | max. rýchlosť, mm/min (A: °/min) | 500, 500, 500, 3600 |
| `$120`–`$123` | zrýchlenie, mm/s² (A: °/s²) | 10, 10, 10, 360 |
| `$130`–`$133` | max. dráha, mm (A: stupne) | 200, 200, 200, 360 |

## Nastavenia, ktoré pridáva tento port

| Nastavenie | Význam | Predvolene |
|---|---|---|
| `$33` | menič vretena cez RS485: 0 žiaden, 1 Delta | 0 |
| `$34` | adresa meniča na Modbuse (1–247) | 1 |
| `$35` | rýchlosť RS485 (1200–115200) | 9600 |
| `$36` | rámec RS485: 0 8N1, 1 8N2, 2 8E1, 3 8O1, 4 8E2, 5 8O2 | 1 |
| `$37` | frekvencia meniča pri S = `$30`, Hz | 400 |
| `$38` | PWM vretena na OUT7 (D6): 0 vyp., 1 zap., 2 obrátené | 0 |
| `$39` | tlačidlá panela obsluhy START / HOLD / STOP (A4–A6) | 1 |
| `$40` | kinematika: 0 karteziánska, 1 CoreXY | 0 |
| `$41` | CoreXY: `$110`/`$120` obmedzujú 0 každý motor, 1 osi hlavy | 0 |
| `$42` | os A: 0 rotačná, 1 lineárna, 2 druhý motor X, 3 druhý motor Y | 0 |
| `$43` | referovať samostatnú os A v `$H` | 0 |
| `$44`, `$45` | potenciometer panela A0 / A1: 0 nič, 1 korekcia posuvu, 2 otáčok, 3 rýchloposuvu | 0, 0 |
| `$46` | výstupy AUX, ktoré idú s vretenom (AUX0 = 1 … AUX5 = 32) | 1 |
| `$48` | brzda Z: drivery zap. → brzda uvoľnená, ms | 200 |
| `$49` | brzda Z: brzda uvoľnená → prvý krok, ms | 100 |
| `$50` | brzda Z: zabrzdená → drivery vyp., ms | 200 |
| `$51` | dobeh vretena, kým sa smie otvoriť klieština, ms | 5000 |
| `$52` | čakať na relé otáčok (alebo menič) najviac, ms (0 = nečakať); aj pred pokračovaním po hold alebo zatvorených dverách so znova spusteným vretenom | 0 |
| `$53` | strata otáčok počas rezania: 0 ignorovať, 1 feed hold, 2 alarm | 2 |
| `$54` | pevné čakanie po `M3`/`M4` bez relé, ms; aj pred takýmto pokračovaním | 0 |
| `$55` | impulz resetu serv / meniča, ms | 500 |
| `$56` | zmena smeru → ďalší krok, µs (do 1000) | 0 |
| `$57` | centrálne STOP: 0 vyp., 1 STOP (D49), 2 STOP + STOP1 (D23) | 0 |
| `$58` | `M6`: 0 chyba (ako pôvodné Grbl), 1 pauza na ručnú výmenu nástroja | 1 |
| `$59` | brzda Z: 0 ju riadi driver, 1 výstup BRAKE | 1 |
| `$60`–`$67` | vstupný kanál koncákov X−, X+, Y−, Y+, Z−, Z+, A−, A+ | 1–8 |
| `$68`–`$71` | vstupný kanál alarmov serv X, Y, Z, A | 17–20 |
| `$72` | vstupný kanál sondy | 9 |
| `$73`–`$76` | vstupný kanál tlačidiel reset, feed hold, cycle start a dverí | 13, 14, 15, 10 |
| `$77` | vstupný kanál relé „otáčky dosiahnuté“ | 11 |
| `$78` | vstupný kanál relé poruchy vretena | 12 |
| `$79` | NC vstupy: bit n−1 = IN*n*, bit 20 = STOP, bit 21 = DRV PWR, bit 22 = STOP1 | 0 |
| `$80`, `$81` | výstupný kanál vretena FWD, REV | 1, 2 |
| `$82`, `$83` | výstupný kanál chladenia flood, mist | 3, 4 |
| `$84`–`$89` | výstupný kanál AUX0–AUX5 | 5, 6, 7, 8, 12, 14 |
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
fungujú ako dva spínače v sérii. Použiť sa dajú OUT1–OUT14; OUT7 len pri
`$38=0`.

Predvolené vstupy sú tie zo shieldu v4, s alarmami serv na IN17–IN20.
Platia pre nové nastavenia (`$RST=$`): aktualizácia firmvéru ponechá
priradenie, ktoré doska už má.

## Menič vretena cez RS485 (`$33`–`$37`)

S `$33=1` Grbl riadi menič vretena aj cez RS485 ako **Modbus RTU** master
(piny na stránke [Zapojenie](Zapojenie)); výstupy FWD/REV a 0–10 V fungujú
ďalej. `M3`/`M4` spustia dopredu / dozadu, `M5` a `S0` zastavia, frekvencia
je S / `$30` × `$37` (S obmedzené na `$31`–`$30`, so zarátanou korekciou).
Každých 100 ms Grbl prečíta stav meniča: jeho výstupná frekvencia je
„otáčky dosiahnuté“ pre `$52`/`$53` (namiesto relé), jeho kód poruchy je
porucha meniča (`ALARM:19`). Menič, ktorý neodpovedá, kým vreteno má alebo
môže bežať, odmietne povel, neposlúcha alebo zastaví sám (STOP na jeho
klávesnici), je `ALARM:23`.

Prvý profil je **Delta** (MS300, C2000, VFD-E). Nastavenie meniča — VFD-E
niektoré parametre čísluje inak:

| | MS300 / C2000 | VFD-E |
|---|---|---|
| zdroj frekvencie RS485 | `00-20`=1 | `02-00`=3 |
| zdroj povelu na chod RS485 | `00-21`=2 | `02-01`=3 (nechá STOP na klávesnici) |
| adresa = `$34` | `09-00` | `09-00` |
| rýchlosť = `$35` | `09-01` v kbps (9,6) | `09-01`: 0 4800, 1 9600, 2 19200, 3 38400 |
| pri strate komunikácie: dobeh rampou alebo voľným dobehom | `09-02`=1 alebo 2 | `09-02`=1 alebo 2 (3, výrobné nastavenie, beží ďalej) |
| časový limit komunikácie | `09-03`=3,0 s | `09-03`=3,0 s |
| rámec RTU = `$36` | `09-04` = 12 + `$36` (13 = 8N2) | `09-04`: 6 8N1, 3 8N2, 4 8E1, 5 8O1, 7 8E2, 8 8O2 (výrobné 0 je ASCII) |
| najvyššia frekvencia, aspoň `$37` | `01-00` | `01-00` |

Pri VFD-E je RS485 na jeho zásuvke RJ-45: pin 5 SG+ na A, pin 4 SG− na B,
pin 3 GND (nie pri modeloch VFD\*E\*C).

`$VFD` ukáže spojenie, čo Grbl chce a čo hlási menič; `$VFD=R2100,4` číta
a `$VFD=W2000,12` zapisuje registre meniča (šestnástkovo). Nie v laserovom
režime.

## PWM na OUT7 (`$38`)

Otáčky vretena sú vždy na A12 (0–3,3 V). PWM (1 kHz) na D6 treba zapnúť
nastavením `$38`: **0** vypnuté, D6 je výstup OUT7 (predvolené); **1** PWM;
**2** PWM obrátené na pine, pre vstup PWM s TTL úrovňou za výstupom, ktorý
spína proti 0 V. Kým je PWM zapnuté, na OUT7 sa nedá dať žiadna funkcia
(`error:42`). Laserový režim (`$32`) potrebuje PWM (`error:17`).

## Panel obsluhy (`$39`, `$44`, `$45`)

* `$39=1` (predvolené): tlačidlá panela **START** a **HOLD** (A4, A5) sú cycle
  start a feed hold. **STOP** (A6) ukončí program riadeným zastavením: feed
  hold, potom reset so zachovanou polohou a bez alarmu, vreteno vypnuté,
  `[MSG:Panel STOP]`. Nie je to bezpečnostné STOP na D49.
* `$44` / `$45`: čo nastavuje potenciometer na A0 / A1, keď ním otočíš —
  0 nič (predvolené), 1 korekcia posuvu, 2 korekcia otáčok, 3 korekcia
  rýchloposuvu. Zvyčajne `$44=1`, `$45=2`. 10–100 % na ľavej polovici,
  100 % okolo stredu, do 200 % na pravej (rýchloposuv: 25 / 50 / 100 %). PC
  a dotyková obrazovka môžu korekciu meniť, kým gombíkom znova neotočíš.


## Príkazy

Fungujú všetky štandardné príkazy Grbl: `$$ $# $G $I $N $x=val $Nx=line
$J=line $SLP $C $X $H $HX $HY $HZ $HA`, plus príkazy v reálnom čase `~ ! ?`
a Ctrl-X. Tento port pridáva:

| Príkaz | Čo robí |
|---|---|
| `$I` | informácie o builde a diagnostika: vstupy, výstupy, `estop=`, `drv=`, `mpg=`, `vfd=`, `pnl=`, `pwm=`, `d6=`, `motor=`, `touch=`, `rgb=`, … (odpovedá v každom stave) |
| `$VFD`, `$VFD=R<reg>[,n]`, `$VFD=W<reg>,<hodnota>` | menič vretena cez RS485: jeho stav; čítanie / zápis jeho registrov (šestnástkovo, Idle alebo Alarm) |
| `$COLLET=1` / `$COLLET=0` | otvorí / zatvorí klieštinu |
| `$F`, `$F=meno`, `$FS`, `$FR` | USB kľúč: zoznam, spustenie súboru, STOP, nové načítanie (pozri [Programy z USB kľúča](Programy-z-USB-kľúča)) |
| `$FT=`, `$FW=`, `$FD=`, `$FF=ERASE`, `$FX=` | USB kľúč: test čítania, zápis, mazanie, formátovanie, výpis sektora |
| `$SCREEN` | pošle framebuffer displeja (používa ho `tools/screenshot.py`) |
| `$TOUCH=x,y[,ms[,delay]]` | stlačí dotykovú obrazovku, na testy |
| `$TIN=n,v[,ms]`, `$TSW=n,X+5` | testovacie háčiky: stiahnutie vstupu, virtuálny koncový spínač |
| `$TMPG=os,krok`, `$TMPW=n[,rýchlosť]` | testovacie háčiky: prepínače kolieska, otočenie kolieskom |
| `$TVFD=režim[,kód]` | testovací háčik: simulovaný menič Delta namiesto portu RS485 (1 zdravý, 2 porucha, 3 nemý, 4 pokazené odpovede, 5 klávesnica, 6 raz STOP na jeho klávesnici, 0 vyp.) |
| `$TPNL=maska[,ms]`, `$TPOT=n,hodnota` | testovacie háčiky: stlačenie tlačidiel panela (1 START, 2 HOLD, 4 STOP), hodnota potenciometra (0–4095, −1 = pin) |
| `$SPLASH[=ms]` | znova ukáže úvodnú obrazovku |

Žiaden testovací háčik neprežije vypnutie napájania.

## Verzie nastavení

| Verzia | Čo sa zmenilo |
|---|---|
| 21 | I/O kanály. Prvý štart tohto firmvéru obnovil predvolené hodnoty. |
| 22 | pribudli `$94`, `$95` (napájanie driverov). Verzia 21 sa prevezme. |
| 23 | pribudli `$96`–`$98` (ručné koliesko). Verzie 21 a 22 sa prevezmú. |
| 24 | pribudli `$33`–`$37` (menič vretena cez RS485). Verzie 21–23 sa prevezmú. |
| 25 | pribudli `$38` (PWM na D6), `$39`, `$44`, `$45` (panel obsluhy). Verzie 21–24 sa prevezmú; so zapnutým laserovým režimom bude `$38` 1. |
| 26 | výstupy očíslované v poradí svoriek shieldu v4: D6 OUT13 → OUT7, D5 D4 D3 D2 D14 D15 OUT7–OUT12 → OUT8–OUT13. Verzie 21–25 sa prevezmú s každou funkciou (`$80`–`$92`) aj inverziou (`$93`) na svojom pine. |

Displej ukazuje verziu nastavení na úvodnej obrazovke.
