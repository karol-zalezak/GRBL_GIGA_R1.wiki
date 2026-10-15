*[English version →](Getting-Started)*

Táto stránka popisuje inštaláciu jadra dosky, nahranie firmvéru do dosky
a prvé pripojenie. Potom pokračuj stránkami [Zapojenie](Zapojenie)
a [Uvedenie do prevádzky](Uvedenie-do-prevádzky).

## 1. Kód do priečinka s menom `Grbl_Giga_R1`

Arduino chce, aby sa priečinok sketchu volal rovnako ako súbor `.ino` v ňom,
`Grbl_Giga_R1`, ale repozitár sa volá `GRBL_GIGA_R1`. Naklonuj ho pod
správnym menom:

```bash
git clone https://github.com/karol-zalezak/GRBL_GIGA_R1.git Grbl_Giga_R1
```

Alebo si stiahni ZIP z GitHubu (Code → Download ZIP), rozbaľ ho
a priečinok `GRBL_GIGA_R1-main` premenuj na `Grbl_Giga_R1`.

Nič iné netreba inštalovať. USB host stack, FatFs aj písma sú v `src/`.

## 2. Inštalácia jadra dosky

* **Arduino IDE 2.x:** v Boards Manageri nainštaluj **Arduino Mbed OS GIGA
  Boards**.
* **arduino-cli:**

  ```bash
  arduino-cli core install arduino:mbed_giga
  ```

Firmvér bol zostavený a otestovaný s jadrom verzie 4.6.0.

### Windows: ovládač DFU

Nahrávanie ide cez DFU bootloader dosky, ktorý potrebuje ovládač WinUSB.
Arduino IDE ho nainštaluje spolu s jadrom a pýta si pritom práva správcu.
Ak používaš len `arduino-cli`, spusti raz v PowerShelli **ako správca**:

```bash
pnputil /add-driver "$env:LOCALAPPDATA\Arduino15\packages\arduino\hardware\mbed_giga\4.6.0\drivers\giga.inf" /install
```

## 3. Nahraj sketch dvakrát, raz pre každé jadro

Ten istý sketch obsahuje oba programy. Každý build musí mať rovnaké
rozdelenie flash, **„1.5MB M7 + 0.5MB M4“**.

### V Arduino IDE

1. Otvor `Grbl_Giga_R1.ino`.
2. Vyber **Tools → Board → Arduino GIGA R1**.
3. Vyber **Tools → Flash split → 1.5MB M7 + 0.5MB M4**.
4. Vyber **Tools → Target core → Main Core**, potom **Upload**. Tým sa
   nahrá Grbl na M7.
5. Vyber **Tools → Target core → M4 Co-processor**, potom znova **Upload**.
   Tým sa nahrá program displeja na M4.

### Z príkazového riadka

V Git Bash tento príkaz zostaví oba programy a nahrá ich, najprv M7:

```bash
./build.sh COM5
```

`./build.sh COM5 m7` alebo `./build.sh COM5 m4` nahrá len jeden z nich. FQBN
sú:

```
arduino:mbed_giga:giga:target_core=cm7,split=75_25
arduino:mbed_giga:giga:target_core=cm4,split=75_25
```

Prvý štart po prvom nahraní dosku raz sám resetuje. Je to normálne: Grbl
vypne voľbu z výroby, ktorá spúšťa M4 samostatne, aby o štarte M4
rozhodovalo M7.

## 4. Prvé pripojenie

1. Pripoj sender (UGS, bCNC, Candle, ioSender, LaserGRBL…) alebo ľubovoľný
   sériový terminál na COM port dosky. Doska používa natívne USB, takže na
   prenosovej rýchlosti nezáleží.
2. Skontroluj, že doska odpovie:

   ```
   Grbl 1.1h ['$' for help]
   [MSG:GIGA-R1/STM32H747 A=rotary nvs=1 display=1]
   ```

   * `nvs=1`: flash s nastaveniami funguje.
   * `display=1`: program na M4 beží.
3. Pozri sa na displej. Ukáže úvodnú obrazovku a potom stránku DRO.
4. Pošli `$I`. Vypíše build a stav každého vstupu, výstupu a podsystému.
   Hodí sa to, keď žiadaš o pomoc.

Bez Display Shieldu alebo bez programu pre M4 beží Grbl úplne rovnako
a hlási `display=0`.

## Aktualizácia firmvéru

* Nahraj obe jadrá znova ako vyššie. Nahrávanie sa nedotkne sektorov
  s nastaveniami, takže nastavenia zostanú.
* Ak nová verzia zmení formát nastavení, Grbl obnoví predvolené hodnoty
  vrátane offsetov G54–G59. Verzie 21 → 22 → 23 len pridávajú nastavenia
  a staré hodnoty ponechajú.
* **Pred každou aktualizáciou si ulož výpis `$$` a `$#`.**

## Ďalej

* [Zapojenie](Zapojenie): čo kam pripojiť.
* [Uvedenie do prevádzky](Uvedenie-do-prevádzky): nastavenie osí, vstupov,
  koncových spínačov a homingu.
