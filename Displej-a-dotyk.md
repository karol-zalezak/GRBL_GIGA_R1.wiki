*[English version →](Display-and-Touch)*

GIGA Display Shield (800 × 480, dotykový) obsluhuje jadro M4. Grbl nikdy
nespomaľuje: M7 zverejní snímku svojho stavu 25-krát za sekundu a M4 z nej
kreslí.

## Vždy na obrazovke

* **Horná lišta:**
  * stav stroja ako farebný štítok;
  * aktívne režimy G-kódu;
  * USB kábel do PC;
  * USB kľúč alebo priebeh programu, ktorý z neho beží.
* **Pravý stĺpec:**
  * **HOLD** a **START**. START sa rozsvieti, keď je čo obnoviť.
  * **RESET** a **UNLOCK**. UNLOCK je aktívny len v alarme.
* **Riadok správ:** text alarmu, posledná chyba (na 10 s) alebo rada po
  dotyku, ktorý nič neurobil.
* **Šesť záložiek:** DRO, JOG, OVR, I/O, `$$`, FILE.

## Stránky

| | |
|---|---|
| ![DRO](https://github.com/karol-zalezak/GRBL_GIGA_R1/raw/main/docs/display.png) | **DRO.** Pracovná poloha veľkými číslicami, vedľa nej strojová poloha. Tlačidlá **X=0 … A=0** vynulujú jednu os (`G10 L20 P0`). Posuv a otáčky s ich korekciami; s meničom cez RS485 (`$33`) začína riadok vretena skutočnými otáčkami z meniča, napr. `8879 / 12000 CW` počas rozbehu. |
| ![JOG](https://github.com/karol-zalezak/GRBL_GIGA_R1/raw/main/docs/display_jog.png) | **JOG.** Krok 0,01 / 0,1 / 1 / 10 mm alebo **CONT**. Rýchlosť 5–100 % z `$11x`. Tlačidlá X Y Z A, **HOME** (`$H`) a **ALL=0**. So zapnutým `$96` aj os a krok kolieska. |
| ![OVR](https://github.com/karol-zalezak/GRBL_GIGA_R1/raw/main/docs/display_override.png) | **OVR.** Korekcia posuvu −10 / −1 / 100 % / +1 / +10 (tlačidlá sa pri podržaní opakujú). Rýchloposuv 25 / 50 / 100 %. Otáčky −10 / 100 % / +10. Počas feed hold STOP vreteno zastaví a START (podržať 0,5 s) ho znova spustí; popis medzitým ukazuje OFF a aj START cyklu ho pred pokračovaním znova spustí. V Idle START (podržať 0,5 s) spustí `M3` (`M4`, ak bol posledný M4) s naprogramovaným S, pri S0 na polovici `$31`–`$30`; STOP je `M5`. FLOOD a MIST. Potenciometre panela obsluhy (`$44`/`$45`) nastavujú tie isté korekcie, keď nimi otočíš. |
| ![I/O](https://github.com/karol-zalezak/GRBL_GIGA_R1/raw/main/docs/display_io.png) | **I/O.** IN1–IN20 a OUT1–OUT14, každý so svojou funkciou (OUT13 ukazuje PWM, kým je `$38` > 0). STOP, drivery, PWR, brzda, klieština. Tlačidlá AUX0–AUX5, **COLLET** (podržať na otvorenie, ťuknúť na zatvorenie) a impulzy resetu SERVO a VFD. |
| ![$$](https://github.com/karol-zalezak/GRBL_GIGA_R1/raw/main/docs/display_settings.png) | **`$$`.** Všetkých 101 nastavení s nápovedou a hodnotou. Ťuknutie otvorí editor s úplným vysvetlením: klávesnica pre čísla, prepínače pre masky, voľby pre režimy. SAVE pošle `$n=hodnota`. |
| ![FILE](https://github.com/karol-zalezak/GRBL_GIGA_R1/raw/main/docs/display_file.png) | **FILE.** Programy z USB kľúča: zoznam, výsledok posledného behu, START (podržať 1 s), STOP a FORMAT. Pozri [Programy z USB kľúča](Programy-z-USB-kľúča). |

Po STOP prekryje stránku červený pruh **E-STOP**, až kým nepríde reset:

![E-STOP](https://github.com/karol-zalezak/GRBL_GIGA_R1/raw/main/docs/display_estop.png)

## Úvodná obrazovka

Po zapnutí displej ukáže:

* logo Grbl a „GIGA R1“;
* pruh priebehu a jeden riadok stavu: „Starting Grbl on the M7 core...“,
  „Waiting for the USB stick...“, „Ready“;
* dátum firmvéru a verziu nastavení v rohoch.

Zostane aspoň 2 s. Dotyky sa medzitým ignorujú. Tá istá obrazovka bez pruhu
sa objaví vždy, keď M7 na 3 s stíchne.

## Ako používať tlačidlá

| Tlačidlo | Podržať |
|---|---|
| HOME, ALL=0 | 1 s |
| X=0 … A=0 | 0,8 s |
| UNLOCK, AUX0–AUX5, otvorenie COLLET, START vretena | 0,5 s |
| START na stránke FILE | 1 s |
| STOP na stránke FILE | 0,5 s |
| FORMAT | 3 s |

* Počas držania sa plní pruh.
* Sivé tlačidlá v aktuálnom stave nerobia nič. Napríklad posuv funguje len
  v stave Idle alebo Jog a nulovanie len v stave Idle.
* **Plynulý posuv (CONT)** beží, kým prst zostáva na tlačidle, a zastaví
  sa, keď ho zdvihneš alebo zosunieš.

## RGB dióda

| Farba | Stav |
|---|---|
| zelená | Idle |
| modrá | Run |
| jantárová | Hold |
| azúrová | Jog |
| fialová | Homing |
| oranžová | Door |
| sivá | Check |
| červená, bliká | Alarm |
| červená, bliká rýchlo | po STOP |
| nesvieti | žiaden stav z Grbl |

## Snímky obrazovky

`python tools/screenshot.py [--port COM5] out.png` uloží obsah displeja ako
PNG. Používa príkaz `$SCREEN` a potrebuje pyserial a Pillow.
