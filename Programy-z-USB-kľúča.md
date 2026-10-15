*[English version →](USB-Stick)*

Stroj vie spúšťať G-kód z USB kľúča v porte **USB-A** na GIGA, štartovaný
z displeja. PC netreba. Sender na USB-C môže aj tak sledovať, pozastaviť
a pokračovať.

![Stránka FILE](https://github.com/karol-zalezak/GRBL_GIGA_R1/raw/main/docs/display_file.png)

## Kľúč

* **Súborový systém:** FAT32 alebo exFAT (funguje aj FAT16), s tabuľkou
  oddielov MBR alebo GPT. NTFS nie je podporovaný: displej ho ukáže
  načerveno a FORMAT to vyrieši.
* **Súbory:** číta sa len **koreňový priečinok** a len prípony G-kódu:
  `.nc .ngc .gcode .gc .tap .txt .cnc`.
  * Vypíše sa najviac 40 súborov, zoradených podľa mena.
  * Mená môžu mať do 47 znakov. Písmená s diakritikou sa zobrazia bez nej.
* Kľúč môže v GIGA zostať natrvalo. Súbory sa naň dostanú z PC (nižšie).

## Spustenie programu z displeja

1. Zastrč kľúč. Horná lišta ukáže zelené `Stick FAT32` alebo `Stick exFAT`.
2. Otvor stránku **FILE** a vyber súbor tlačidlami prev/next.
3. **Podrž START 1 s.**
   * Súbor, ktorý ešte nebežal (podľa mena, veľkosti a dátumu), najprv
     prejde **kontrolou**. Grbl prejde celý súbor v režime kontroly (`$C`),
     spočíta jeho riadky a nájde jeho rozsah X/Y/Z. Nič sa nehýbe.
   * Ak kontrola nájde chybu, program sa nespustí. Stránka ukáže riadok
     a chybu.
4. Stránka potom ukazuje priebeh, riadok, uplynulý a zostávajúci čas.
5. Ovládanie behu:
   * `M0`/`M1` pozastavia a START pokračuje.
   * `M6` pozastaví na ručnú výmenu nástroja: otvor klieštinu tlačidlom
     COLLET na stránke I/O, vymeň nástroj, zatvor ju a daj START.
   * **STOP** (podržať 0,5 s) program zastaví a **polohu zachová**: žiaden
     `ALARM:3`.
   * HOLD v pravom stĺpci pozastaví a START pokračuje.

Displej spustí program len v stave Idle, bez aktívneho STOP a keď bolo PC
sekundu ticho.

## Spustenie programu z PC

| Príkaz | Čo robí |
|---|---|
| `$F` | stav kľúča, súborový systém, voľné miesto, súbory a posledná úloha |
| `$F=meno` | spustí súbor. Meno sa berie, ako je napísané, aj s medzerami, a na veľkosti písmen nezáleží. |
| `$FS` | STOP: zastaví a zachová polohu |
| `$FR` | znova načíta priečinok |

Kým program beží:

* G-kód z PC sa odmietne s `error:48`. Prijmú sa len príkazy `$` na čítanie
  a `$FS`.
* Stavové hlásenie nesie `|SD:<percentá>,<súbor>`.

## Kopírovanie súborov z PC

`tools/usbfiles.py` potrebuje Python 3 a pyserial (`pip install pyserial`).
Kľúč zostáva v GIGA a žiaden sender nesmie mať port otvorený.

```bash
python tools/usbfiles.py ls
python tools/usbfiles.py put part.nc "Front panel.nc"
python tools/usbfiles.py sync D:\CNC\programs
python tools/usbfiles.py sync D:\CNC\programs --delete
python tools/usbfiles.py rm old.nc
python tools/usbfiles.py format
```

* Port sa nájde automaticky. `--port COM5` ho zvolí ručne.
* `sync` skopíruje súbory, ktoré sú nové alebo zmenené (podľa veľkosti
  a dátumu). S `--delete` zmaže aj tie, ktoré priečinok už nemá. `--dry-run`
  len ukáže, čo by sa stalo.
* Každá kópia sa na GIGA spätne prečíta a overí cez CRC-32.
* Rýchlosť je asi 135 kB/s: 2 MB súbor trvá 15 s.
* Mená stratia diakritiku a `!`, `~` a `?` sa zmenia na `_`.

## Formátovanie

Na stránke FILE treba tlačidlo **FORMAT** vedľa stavu kľúča podržať 3 s.
Z PC slúži `$FF=ERASE` alebo `usbfiles.py format`.

* Kľúč dostane FAT32 do 32 GB a exFAT nad tým.
* Rozloženie je jeden oddiel s MBR takým, aký zapisuje Windows.
* 8 GB kľúč trvá 10 s pri FAT32 alebo 5 s pri exFAT.
* **Všetko na kľúči sa stratí.**

## Riešenie problémov

| Príznak | Príčina, náprava |
|---|---|
| `No USB stick` | Kľúč nie je zastrčený alebo sa nerozpoznal. Zastrč ho znova alebo skús iný kľúč. |
| `Stick NTFS` (červené) | NTFS nie je podporovaný. Naformátuj ho (FORMAT, podržať 3 s). |
| `Stick error` (červené) | Kľúč sa nedá pripojiť. `$F` ukáže číslo chyby. Ak obsah netreba, naformátuj ho. |
| Súbor nie je v zozname | Nie je v koreňovom priečinku, alebo jeho prípona nie je prípona G-kódu. |
| `error:46` | Žiaden kľúč, alebo program na M4 nebeží. |
| `error:47` | Súbor sa nedá prečítať. Riadok `[MSG:USB stick: …]` povie prečo. |
| `error:49` | PC posiela. Zastav posielanie v senderi. |
| Kľúč sa vytiahol počas behu | Program sa hneď zastaví a poloha zostane. Zastrč ho späť a spusti znova. |
| Windows nepridelí kľúču písmeno jednotky | Problém je v zázname Windows o zariadení, nie vo formáte. Raz ho naformátuj cez diskpart ako správca, potom znova na GIGA. |
