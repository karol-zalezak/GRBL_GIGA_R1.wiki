*[English version →](Wiring)*

> **GIGA R1 je 3,3 V doska.** Žiaden jej pin neznesie signály 5 V ani 24 V.
> Signály stroja patria za optočleny: na shield periférií
> ([Doska periférií](Doska-periférií)) alebo do vlastného rozhrania.

## Elektrické pravidlá

* **Vstupy** majú interné pull-upy a sú **aktívne v nule**. Na holej doske
  vstup aktivuje spínač na GND alebo výstup s otvoreným kolektorom na GND.
  Na shielde to isté urobí vodivý optočlen.
  * Každý vstup sa dá nastaviť ako **NC** (aktívny, keď je rozopnutý)
    bitom v `$79`.
* **Výstupy** dávajú logické úrovne 3,3 V. Používaj ich len na budenie LED
  optočlena alebo budiča, nikdy priamo na záťaž.
* **Krok, smer a enable** sú 3,3 V výstupy push-pull. Drivery
  s diferenčnými vstupmi potrebujú budič linky, napríklad AM26C31, ktorý
  používa shield. Pri driveroch s 5 V optočlenmi na vstupe over, či im
  3,3 V stačí, alebo použi budič.

## Hlavný konektor 2×18 (D22–D53)

Funkcie v zátvorkách sú predvolené. 20 vstupov a 14 výstupov sú univerzálne
kanály, takže funkciu možno presunúť na iný kanál v `$$` bez prepájania
(pozri [Nastavenia](Nastavenia)). Predvolené hodnoty majú alarmy serv na
IN17–IN20; aktualizácia firmvéru ponechá priradenie, ktoré doska už má,
`$RST=$` nastaví predvolené.

| Pin | Funkcia | | Pin | Funkcia |
|---|---|---|---|---|
| D23 | **STOP1** — druhý kontakt bezpečnostného relé (`$57=2`) | | D22 | **IN1** (koncák X−) |
| D25 | **krok X** | | D24 | **IN2** (koncák X+) |
| D27 | **smer X** | | D26 | **IN3** (koncák Y−) |
| D29 | **krok Y** | | D28 | **IN4** (koncák Y+) |
| D31 | **smer Y** | | D30 | **IN5** (koncák Z−) |
| D33 | **krok Z** | | D32 | **IN6** (koncák Z+) |
| D35 | **smer Z** | | D34 | **IN7** (koncák A−) |
| D37 | **krok A** | | D36 | **IN8** (koncák A+) |
| D39 | **smer A** | | D38 | **IN9** (sonda) |
| D41 | **enable driverov** | | D40 | **IN10** (bezpečnostné dvere) |
| D43 | **IN17** (alarm serva X) | | D42 | **IN11** (otáčky vretena dosiahnuté) |
| D45 | **IN18** (alarm serva Y) | | D44 | **IN12** (porucha vretena) |
| D47 | **IN19** (alarm serva Z) | | D46 | **IN13** (tlačidlo reset) |
| D49 | **STOP**: kontakt bezpečnostného relé (pevné) | | D48 | **IN14** (tlačidlo feed hold) |
| D51 | **IN20** (alarm serva A) | | D50 | **IN15** (tlačidlo cycle start) |
| D53 | **DRV PWR**: napájanie driverov je (pevné) | | D52 | **IN16** (voľný) |

## Horný konektor a analóg

| Pin | Funkcia | | Pin | Funkcia |
|---|---|---|---|---|
| D13 | **OUT1** (vreteno FWD, `M3`) | | D5 | **OUT8** (AUX2) |
| D12 | **OUT2** (vreteno REV, `M4`) | | D4 | **OUT9** (AUX3) |
| D11 | **OUT3** (chladenie flood, `M8`) | | D3 | **OUT10** (klieština) |
| D10 | **OUT4** (chladenie mist, `M7`) | | D2 | **OUT11** (reset alarmu serv) |
| D9 | **OUT5** (AUX0, odsávanie) | | D14 | **OUT12** (reset poruchy meniča) |
| D8 | **OUT6** (AUX1) | | D15 | **OUT13** (AUX4) |
| D6 | **OUT7**, alebo **PWM** vretena (1 kHz) s `$38` | | D16 | **BRAKE**: brzda Z (pevné) |
| A2 | **OUT14** (AUX5) | | D7 | rezerva (len vstup) |
| A12 (DAC0) | otáčky vretena **0–3,3 V** | | | |

Otáčky vretena sú na A12 ako analógová úroveň: 0 V pri S0 a 3,3 V pri
otáčkach `$30`. Shield z nej spraví izolovaný signál 0–10 V pre menič. Pri
`$38` > 0 sú zároveň PWM na D6, ktorý potom nie je k dispozícii ako OUT7.

Čísla výstupov idú podľa svoriek shieldu v4: J19 = OUT1–OUT7, J20 =
OUT8–OUT14. Do verzie nastavení 26 bol D6 OUT13 a D5–D15 OUT7–OUT12;
aktualizácia presunie každú funkciu aj inverziu spolu s nimi, takže každá
zostane na svojom pine.

## RS485 k meniču vretena (D17–D19)

Pre `$33` (pozri [Nastavenia](Nastavenia)). Polovičný duplex cez budič
RS485 — najlepšie izolovaný —, ktorého povolenie budiča a prijímača (DE
a ~RE, spojené) ide z D17:

| Signál | Pin |
|---|---|
| TX | D18 (Serial2) |
| RX | D19 (Serial2) |
| DE + ~RE | D17: 1 = vysielanie, 0 = príjem |

* DE potrebuje pull-down (10 k), aby budič prijímal, kým GIGA štartuje.
* Zakončovací odpor 120 Ω medzi A a B na oboch koncoch vedenia; s meničom
  prepoj A, B a signálovú zem.
* Grbl počas vysielania vypína prijímač USART, takže budič s ozvenou
  neprekáža.

## Panel obsluhy (A0, A1, A4–A6)

Priamo na GIGA, bez izolácie: len krátke vodiče.

| Signál | Pin | Zapojenie |
|---|---|---|
| potenciometer 1 | A0 | potenciometer 10 k z +3,3 V (cez 100 Ω) na GND, bežec cez 1 k, 100 nF na pine |
| potenciometer 2 | A1 | ako potenciometer 1 |
| START | A4 | tlačidlo na GND; pull-up 10 k, 1 k + 100 nF |
| HOLD | A5 | ako START |
| STOP | A6 | ako START |

Tlačidlá sú aktívne v nule, zapnuté sú aj vlastné pull-upy pinov. Čo
nastavujú potenciometre, určuje `$44`/`$45`.

## Ručné koliesko (piny kamery D54–D63)

Konektor kamery **J3** na Display Shielde prepúšťa piny D54–D67 z GIGA
a kamera sa nepoužíva. Pendant sa pripája na ne:

| Signál | Pin | | Signál | Pin |
|---|---|---|---|---|
| koliesko A | D54 | | krok x1 | D60 |
| koliesko B | D59 | | krok x10 | D61 |
| os X / Y / Z | D55 / D56 / D57 | | krok x100 | D62 |
| os 4 (A) | D58 | | LED (výstup) | D63 |

Pendant beží na 24 V, takže aj on potrebuje optočleny. Zapojenie DB15
pendantu EHDW-BG6L je na stránke [Ručné koliesko](Ručné-koliesko).

## Piny, na ktoré nesiahať

| Piny | Prečo |
|---|---|
| D68–D75 | používa ich konektor displeja |
| SDA1 / SCL1 vedľa AREF | dotykový radič a RGB dióda |
| piny 17/18 konektora J3 | tá istá zbernica (SCL1/SDA1) |
| D0 / D1, D20 / D21, A3, A7, D64–D67 | voľné, firmvér ich nepoužíva |

## Drivery

* Všetky štyri krokové piny sú na jednom porte GPIO, takže kroky všetkých
  osí vychádzajú v tom istom okamihu.
* Krokový impulz trvá `$0` µs (najmenej 3 µs). Najvyššia rýchlosť krokov je
  200 kHz, alebo jeden krok každých `$0` + 2 µs, podľa toho, čo je nižšie.
* Drivery, ktoré potrebujú čas medzi zmenou smeru a ďalším krokom, napríklad
  Nanotec C5 (35 µs), používajú `$56`.
* Výstup enable D41 funguje ako v pôvodnom Grbl: je v nule, kým sú drivery
  zapnuté, a v jednotke, keď sú vypnuté. `$4=1` ho invertuje, takže je
  v jednotke, kým sú zapnuté.

Úplná tabuľka pinov shieldu aj s dôvodmi rozloženia je v
[PINOUT.md](https://github.com/karol-zalezak/GRBL_GIGA_R1/blob/main/PINOUT.md).
Každý pin sa dá presunúť v `src/cpu_map.h`.
