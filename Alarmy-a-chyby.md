*[English version →](Alarms-and-Errors)*

**Alarm** (`ALARM:n`) zastaví stroj a zablokuje G-kód, kým sa nezruší:

* Niektoré alarmy sú **kritické**: displej píše „Reset to continue“. Tie
  najprv potrebujú reset (Ctrl-X, tlačidlo RESET alebo vstup reset), potom
  `$X` alebo `$H`.
* Ostatným stačí `$X` (odblokovanie) alebo `$H` (homing).

**Chyba** (`error:n`) len odmietne jeden riadok. Nič iné sa nezmení.

Displej ukazuje text alarmu alebo chyby v riadku správ.

## Alarmy

| Alarm | Význam | Čo robiť |
|---|---|---|
| `ALARM:1` | **Hardvérový limit**: zopol koncový spínač. `[MSG:Limit X-]` povie os a koniec. | Poloha je pravdepodobne stratená. Reset, `$X`, posuň os **preč** od spínača (smie len preč) a znova homing. |
| `ALARM:2` | **Softvérový limit**: cieľ je mimo dráhy. Poloha zostáva. | Skontroluj program a pracovné offsety (`$#`). |
| `ALARM:3` | **Reset počas pohybu.** Poloha môže byť stratená. | Znova homing. Program z USB kľúča zastav radšej jeho STOP, ktoré polohu zachová. |
| `ALARM:4` | **Sonda**: sonda bola zopnutá už pred `G38.x`. | Skontroluj zapojenie sondy a jej bit NC/NO v `$79`. |
| `ALARM:5` | **Sonda**: žiaden dotyk v naprogramovanej vzdialenosti. | Prejdi bližšie alebo zväčši vzdialenosť. |
| `ALARM:6` | **Homing** ukončený resetom. | Spusti `$H` znova. |
| `ALARM:7` | **Homing**: otvorili sa bezpečnostné dvere. | Zatvor dvere, potom `$H`. |
| `ALARM:8` | **Homing**: odsun nestačil na uvoľnenie spínača. | Zväčši `$27` a skontroluj spínač. |
| `ALARM:9` | **Homing**: spínač sa nenašiel v dráhe hľadania. | Skontroluj zapojenie spínača, jeho kanál (`$60`–`$67`) a smer (`$23`). |
| `ALARM:10` | **Homing s dvoma motormi** (`$42=2/3`): druhý spínač nezopol do 5 % dráhy. | Portál je skrivený alebo je spínač chybný. Skontroluj ho pred ďalším homingom. |
| `ALARM:14` | **Vreteno nedosiahlo otáčky** do `$52` ms, alebo „otáčky dosiahnuté“ odpadli počas rezania (`$53=2`). | Skontroluj menič a jeho relé na `$77` — cez RS485 (`$33`) jeho výstupnú frekvenciu voči `$37` a jeho limity (`01-00`). |
| `ALARM:17` | **Alarm serva**: vstup alarmu drivera (`$68`–`$71`) je aktívny. | Nájdi príčinu na driveri. Reset pošle impulz `$55` ms na výstup resetu serv. |
| `ALARM:18` | **Centrálne STOP** (D49, alebo STOP1 na D23 pri `$57=2`). | Uvoľni STOP, daj reset, potom `$X` alebo `$H`. Reset s ešte aktívnym STOP alarm ponechá. |
| `ALARM:19` | **Porucha meniča**: relé poruchy (`$78`) alebo kód poruchy meniča cez RS485 (`$33`, `$VFD` ukáže `err=`). FWD/REV hneď vypnuté. | Odstráň príčinu. `$X` dá impulz na výstup resetu meniča a cez RS485 pošle meniču reset poruchy. Kým porucha trvá, `$X` vráti `error:43`. |
| `ALARM:20` | **Homing narazil na vzdialený spínač**, na nesprávnom konci. | Oprav `$23`, alebo sú vodiče dvoch spínačov prehodené. |
| `ALARM:21` | **Program z USB kľúča zastavený chybou G-kódu.** | `$F` alebo stránka FILE ukáže riadok a chybu. Oprav súbor. |
| `ALARM:22` | **Drivery stratili napájanie** (D53, `$94=1`). Poloha je stratená. | Obnov napájanie a počkaj `$95` ms (dovtedy `$H`/`$X` vracajú `error:50`). Potom homing `$H`. |
| `ALARM:23` | **Meniču cez RS485** (`$33`) sa nedá zveriť vreteno: neodpovedá, kým vreteno má alebo ešte môže bežať, odmietol povel, alebo sa 1 s nerozbehne, nezastaví či neprevezme frekvenciu, alebo bežal podľa povelu a potom zastavil sám (STOP na jeho klávesnici: Grbl ho znova nerozbehne). Stroj zastal riadene, poloha zostala. | `$VFD` ukáže prečo (`link=`, `trouble=` 1 nemý, 2 odmietol, 3 neposlúcha, 4 zastavil sám, `remote=`). Skontroluj zapojenie, `$34`–`$36` voči `09-00`/`09-01`/`09-04` meniča a zdroje frekvencie a chodu = RS485 (`00-20`/`00-21`, pri VFD-E `02-00`/`02-01`). Kým menič znova neodpovie, `$X`/`$H` vracajú `error:51`. |

## Chyby, ktoré pridáva tento port

| Chyba | Význam |
|---|---|
| `error:39` | `M3`/`M4` odmietnuté: klieština je otvorená. |
| `error:40` | Odmietnuté, kým je centrálne STOP aktívne, alebo po ňom až do resetu. |
| `error:41` | Posuv smerom ku koncovému spínaču, ktorý je zopnutý. Posuň os opačne. |
| `error:42` | Tento I/O kanál už nesie inú funkciu — alebo je to OUT7, kým je PWM vretena (`$38`). |
| `error:43` | Odmietnuté, kým je vstup poruchy meniča aktívny. |
| `error:44` | Klieština sa teraz nesmie otvoriť: vreteno beží alebo dobieha (`$51`), stroj sa hýbe, alebo je STOP aktívne. |
| `error:45` | `$H`: os nemá koncový spínač na konci, na ktorý ju posiela `$23`. |
| `error:46` | Žiaden USB kľúč, alebo jadro displeja (M4) nebeží. |
| `error:47` | Súbor sa nedá prečítať alebo zapísať. Riadok `[MSG:USB stick: …]` povie prečo. |
| `error:48` | Beží program z USB kľúča. Prijmú sa len príkazy `$` na čítanie a `$FS`. |
| `error:49` | Displej nemôže spustiť program, kým PC posiela riadky. |
| `error:50` | `$H`/`$X` odmietnuté: drivery nemajú napájanie, alebo ešte nie je späť `$95` ms. |
| `error:51` | Menič cez RS485 neodpovedá, odmieta, neposlúcha alebo zastavil sám (pozri `ALARM:23`); aj keď `$VFD=R`/`W` nedostane odpoveď. |
| `error:52` | `$VFD=R`/`W`: menič odpovedal výnimkou Modbus (`[MSG:VFD exception n]`: 1 funkcia, 2 register, 3 hodnota). |

## Chyby z pôvodného Grbl

| Chyba | Význam |
|---|---|
| 1 | Slovo G-kódu nemá písmeno. |
| 2 | Chýba číslo alebo má zlý formát. |
| 3 | Neznámy príkaz `$`. |
| 4 | Záporná hodnota tam, kde musí byť kladná. |
| 5 | Nastavenie je vypnuté alebo je v rozpore s iným (napríklad `$40=1` spolu s druhým motorom A, alebo laserový režim spolu s meničom, `$33`). |
| 6 | Krokový impulz kratší ako 3 µs. |
| 7 | Čítanie nastavení zlyhalo. Obnovili sa predvolené hodnoty. |
| 8 | Príkaz `$` vyžaduje, aby bol Grbl v pokoji. Vracia sa aj za dotykový príkaz, ktorý sa nedal vykonať do 0,5 s, a za `$33`–`$36`, kým vreteno beží. |
| 9 | G-kód je zablokovaný počas alarmu alebo posuvu. |
| 10 | Softvérové limity vyžadujú zapnutý homing. |
| 11 | Príliš dlhý riadok. |
| 12 | Nastavenie by prekročilo maximálnu rýchlosť krokov. |
| 13 | Bezpečnostné dvere sú otvorené. |
| 14 | Príliš dlhý štartovací riadok alebo údaje o builde. |
| 15 | Cieľ posuvu je mimo dráhy. |
| 16 | Neplatný príkaz posuvu. |
| 17 | Laserový režim vyžaduje PWM (`$38` > 0). |
| 20 | Nepodporovaný príkaz G-kódu. |
| 21 | Dva príkazy jednej modálnej skupiny v jednom bloku. |
| 22 | Posuv nie je nastavený. |
| 23 | Príkaz vyžaduje celé číslo. |
| 24 | Dva príkazy v jednom bloku potrebujú slová osí. |
| 25 | Slovo sa v bloku opakuje. |
| 26 | Chýbajú slová osí, ktoré príkaz potrebuje. |
| 27 | Neplatné číslo riadka. |
| 28 | Chýba povinné slovo s hodnotou. |
| 29 | G59.x nie je podporované. |
| 30 | G53 je povolené len s G0 a G1. |
| 31 | Slová osí tam, kde ich žiaden príkaz nepoužije. |
| 32 | Oblúk nemá slovo osi vo svojej rovine. |
| 33 | Neplatný cieľ pohybu. |
| 34 | Neplatný polomer oblúka. |
| 35 | Oblúk nemá slovo offsetu vo svojej rovine. |
| 36 | Nepoužité slová s hodnotou v bloku. |
| 37 | G43.1 nie je na osi dĺžky nástroja. |
| 38 | Príliš vysoké číslo nástroja. |

## Časté situácie

* **Displej píše „Waiting for Grbl on the M7 core...“.** M7 už 3 s
  nezverejnilo svoj stav. Skontroluj napájanie z USB a nahraj program pre M7
  znova.
* **Nič sa nehýbe a hneď po zapnutí je stav Alarm.**
  * `ALARM:18`: STOP je aktívne.
  * `ALARM:22`: drivery nemajú napájanie a `$94=1`.
  * Homing je zapnutý (`$22=1`): Grbl pred akýmkoľvek pohybom chce `$H`.
* **`[MSG:Panel STOP]` a úvodná správa Grbl.** Tlačidlo STOP na paneli
  obsluhy ukončilo program: riadené zastavenie a reset, poloha zostala,
  bez alarmu.
* **Vreteno sa cez RS485 nerozbehne a `$VFD` píše `remote=0`.** Menič berie
  frekvenciu alebo povel na chod z klávesnice: nastav `00-20` a `00-21` na
  RS485 (pri VFD-E `02-00`=3 a `02-01`=3).
* **Dotykové tlačidlo nič nerobí.**
  * Možno ho treba podržať: HOME a ALL=0 1 s, X=0 … A=0 0,8 s, UNLOCK a AUX
    0,5 s. Riadok správ ukáže radu.
  * Možno je v aktuálnom stave sivé.
