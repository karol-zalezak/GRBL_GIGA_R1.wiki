*[English version →](Shield)*

**Stav (október 2026): koncept.** Je hotová tabuľka pinov, zoznam
požiadaviek a koncept mechanického rozloženia, schéma zatiaľ nie. Kým shield
nie je, signály stroja potrebujú vlastné rozhranie s optočlenmi.

## Na čo je shield

Piny GIGA sú 3,3 V. Stroj má 24 V spínače, relé, ventily a brzdu, k tomu
diferenčné vstupy driverov a menič so vstupom 0–10 V. Shield sedí na
konektoroch GIGA a dáva toto všetko za izoláciu, v dvoch doménach:

| Doména | Čo do nej patrí |
|---|---|
| **Logická, neizolovaná** | GIGA, budiče liniek STEP/DIR/ENABLE, USB linka do PC |
| **Poľná 24 V, izolovaná** | vstupy IN1–IN20, STOP, STOP1, DRV PWR, výstupy OUT1–OUT12, BRAKE, 0–10 V, pendant |

* **Napájanie:** jeden zdroj 24 V. Logika dostáva 5 V z izolovaného DC/DC
  meniča.
* **Vstupy:** 4-kanálové optočleny so striedavým vstupom, 4,7 kΩ, 12–30 V,
  pre snímače NPN.
* **Výstupy:** izolované výstupy NPN, 500 mA pri 24 V, s nulovými diódami.
* **BRAKE:** MOSFET aspoň na 5 A.
* **Drivery:** STEP/DIR/ENABLE cez budiče AM26C31 (diferenčne 5 V), jeden
  konektor na os so vstupom alarmu serva. Hodí sa pre Nanotec C5-01 alebo
  Delta ASDA-A2.
* **Vstup napájania driverov:** vlastný optočlen a svorky, 12–60 V.
* **0–10 V:** izolačný zosilňovač a operačný zosilňovač za DAC.
* **Ručné koliesko:** konektor DB15 zapojený ako na pôvodnom stroji pendantu
  EHDW-BG6L. Pozri [Ručné koliesko](Ručné-koliesko).

## Mechanika

Čísla pochádzajú z CAD súborov Arduina (ABX00063 GIGA R1, ASX00039 Display
Shield).

* **Zostava spredu dozadu:** displej → GIGA → shield.
* **Rozmer shieldu:** výška 80 mm ako displej.
  * Pravý okraj je zarovno s displejom, na strane konektorov USB-C a USB-A.
  * Presahuje doľava. Koncept má 210 × 80 mm.
* **Spojenie dosiek:** stĺpiky M3 v rohoch displeja, od displeja po shield
  zhruba 25 mm.
* **Signály pendantu:** dlhé kolíky zo shieldu siahajú do konektora kamery
  J3 na displeji, pre D54–D63.
* **Zakryté tlačidlá:** tlačidlá RESET a BOOT na GIGA sú pod shieldom, preto
  má shield vlastné tlačidlo RESET.

![Koncept rozloženia](https://github.com/karol-zalezak/GRBL_GIGA_R1/raw/main/hardware/Grbl_Giga_Shield/docs/layout_sim.png)

**Treba zmerať na skutočnej zostave:** medzeru medzi displejom a GIGA. Zo
STEP modelu vychádza asi 12,6 mm a od nej závisí dĺžka stĺpikov aj dĺžka
kolíkov do J3.

## Dokumenty

* [PLAN.md, časť 5](https://github.com/karol-zalezak/GRBL_GIGA_R1/blob/main/PLAN.md):
  všetky požiadavky podrobne.
* [PINOUT.md](https://github.com/karol-zalezak/GRBL_GIGA_R1/blob/main/PINOUT.md):
  schválená tabuľka pinov.
* [hardware/Grbl_Giga_Shield](https://github.com/karol-zalezak/GRBL_GIGA_R1/tree/main/hardware/Grbl_Giga_Shield):
  skript mechaniky (`mech.py`) a koncept rozloženia.
