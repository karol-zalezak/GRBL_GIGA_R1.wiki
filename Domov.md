*[English version →](Home)*

<p align="center">
  <img src="https://github.com/karol-zalezak/GRBL_GIGA_R1/raw/main/docs/photo_display.jpg" alt="GIGA Display Shield so stránkou DRO" width="49%">
  <img src="https://github.com/karol-zalezak/GRBL_GIGA_R1/raw/main/docs/photo_board.jpg" alt="GIGA R1 na zadnej strane Display Shieldu" width="49%">
</p>

**Grbl GIGA R1** je port [Grbl 1.1h](https://github.com/gnea/grbl) na
**Arduino GIGA R1 WiFi**. Grbl beží na jadre Cortex-M7 s 480 MHz; jadro
Cortex-M4 obsluhuje **GIGA Display Shield** ako plnohodnotný displej stroja
s dotykovým ovládaním. Stroj môže bežať bez PC: programy idú z USB kľúča, osi
posúva ručné koliesko a každé nastavenie sa dá upraviť na obrazovke.

![Úvodná obrazovka](https://github.com/karol-zalezak/GRBL_GIGA_R1/raw/main/docs/splash_a.png)

## Čo vie

* **Štyri osi X Y Z A.** A je rotačná os, lineárna os alebo druhý motor X či
  Y, ktorý pri homingu vyrovná portál.
* **Krokovanie 200 kHz** na všetkých štyroch osiach naraz, overené
  osciloskopom.
* **Dvadsať vstupov a štrnásť výstupov.** Každá funkcia (koncák, alarm
  serva, sonda, tlačidlo, relé vretena, chladenie, AUX, klieština, …) je
  nastavenie, ktoré určuje jej kanál. Každý vstup môže byť NC alebo NO
  a každý výstup sa dá invertovať.
* **Bezpečnostné vstupy:**
  * centrálne STOP na vlastnom prerušení;
  * stráženie napájania driverov: GIGA zistí, keď drivery stratia napájanie;
  * postupnosť brzdy Z.
* **Vreteno:**
  * výstupy FWD/REV, otáčky ako analógová úroveň 0–3,3 V a s `$38` aj ako
    PWM na OUT13 (D6);
  * relé meniča „otáčky dosiahnuté“ a „porucha“, alebo menič cez RS485
    (Modbus RTU, zatiaľ Delta);
  * pneumatická klieština a `M6` ako pauza na ručnú výmenu nástroja.
* **G-kód z USB kľúča** (FAT32/exFAT, MBR/GPT), s kontrolou pred prvým
  spustením. Súbory sa kopírujú z PC po tej istej USB linke.
* **Ručné koliesko (MPG)**, ktoré počíta hardvérový časovač.
* **CoreXY** ako nastavenie.
* **Dotykový displej** so šiestimi stránkami: DRO, JOG, OVR, I/O, `$$`
  (editor nastavení) a FILE.

## Čo potrebuješ

* Arduino **GIGA R1 WiFi** (ABX00063).
* **GIGA Display Shield** (ASX00039). Je voliteľný: Grbl bez neho beží
  rovnako.
* Drivery so vstupmi krok/smer.
* Grbl sender (UGS, bCNC, Candle, ioSender, LaserGRBL, …) alebo USB kľúč.
* Pre 24 V signály stroja shield periférií (vo vývoji, pozri
  [Doska periférií](Doska-periférií)) alebo vlastné rozhranie s optočlenmi.
  **Piny GIGA sú len 3,3 V.**

## Návody

| Stránka | Čo je v nej |
|---|---|
| [Začíname](Začíname) | inštalácia jadra, nahranie oboch programov, prvé pripojenie |
| [Zapojenie](Zapojenie) | tabuľka pinov, elektrické obmedzenia, čo kam patrí |
| [Uvedenie do prevádzky](Uvedenie-do-prevádzky) | od holej dosky po zreferovaný stroj, krok za krokom |
| [Nastavenia](Nastavenia) | každé nastavenie `$` s predvolenou hodnotou a ďalšie príkazy |
| [Alarmy a chyby](Alarmy-a-chyby) | čo znamená každý `ALARM:` a `error:` a čo robiť |
| [Bezpečnosť](Bezpečnosť) | STOP, napájanie driverov, brzda a pravidlá dotykovej obrazovky |
| [Programy z USB kľúča](Programy-z-USB-kľúča) | beh programov bez PC, kopírovanie súborov z PC |
| [Displej a dotyk](Displej-a-dotyk) | stránky, tlačidlá a RGB dióda |
| [Ručné koliesko](Ručné-koliesko) | zapojenie a nastavenia MPG pendantu |
| [Doska periférií](Doska-periférií) | shield: požiadavky, mechanika, stav |
| [Vývoj](Vývoj) | build, testy, ako spolupracujú dve jadrá |

## Stav (október 2026)

* **Firmvér:** hotový. Je overený na stole na GIGA R1 s Display Shieldom,
  bez stroja. Vstupy sa ovládali testovacími háčikmi, ktoré ovládajú samotné
  piny.
* **Shield:** vo fáze konceptu.
* **Na skutočnom stroji:** zatiaľ neodskúšané. Na svojom stroji dôkladne
  preskúšaj koncové spínače, STOP a brzdu.

Úplná referencia vrátane všetkých meraní je v README:
[Slovensky](https://github.com/karol-zalezak/GRBL_GIGA_R1/blob/main/README.sk.md),
[English](https://github.com/karol-zalezak/GRBL_GIGA_R1/blob/main/README.md).
