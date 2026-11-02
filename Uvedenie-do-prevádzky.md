*[English version →](Commissioning)*

Táto stránka prevedie firmvér od čerstvého nahrania po zreferovaný stroj.
Kroky rob v poradí: každý stavia na tých predchádzajúcich.

> **Skôr než začneš:** maj ruku na núdzovom zastavení. Začni s odpojenými
> motormi alebo s osami ďaleko od koncov. Firmvér ešte nebol odskúšaný na
> skutočnom stroji.

Nastavenia sa zadávajú ako `$n=hodnota` zo sendera alebo na stránke `$$`
displeja. Stránka každé nastavenie vysvetlí.

* Masky osí: X = 1, Y = 2, Z = 4, A = 8. Hodnoty sa sčítajú, takže X a Z
  = 5.
* Masky vstupov: IN*n* = 2<sup>n−1</sup>, takže IN1 = 1, IN2 = 2, IN3 = 4,
  IN8 = 128.

## 1. Ulož si, čo tam je

Pošli `$$` a `$#` a výpis si odlož. Budeš sa môcť vrátiť.

## 2. Osi: mierka, rýchlosť, zrýchlenie

| Nastavenie | X | Y | Z | A | Predvolene |
|---|---|---|---|---|---|
| kroky na mm (na stupeň pri rotačnej A) | `$100` | `$101` | `$102` | `$103` | 250 (A 8,889) |
| max. rýchlosť, mm/min | `$110` | `$111` | `$112` | `$113` | 500 (A 3600) |
| zrýchlenie, mm/s² | `$120` | `$121` | `$122` | `$123` | 10 (A 360) |
| dráha, mm | `$130` | `$131` | `$132` | `$133` | 200 (A 360) |

* **Krokový impulz `$0`** (µs, najmenej 3) musí byť aspoň taký dlhý, ako
  potrebujú tvoje drivery. Určuje aj najvyššiu rýchlosť krokov: jeden krok
  každých `$0` + 2 µs. Pri predvolenom `$0=10` je to 83 kHz, pri `$0=3`
  200 kHz.
* **Príprava smeru `$56`** (µs) je pre drivery, ktoré potrebujú čas medzi
  zmenou smeru a ďalším krokom, napríklad Nanotec C5 (35 µs).
* **Štvrtá os `$42`:** 0 rotačná, 1 lineárna, 2 druhý motor X, 3 druhý
  motor Y. Pozri README → *Štvrtá os*.
* **CoreXY `$40=1`:** pozri README → *CoreXY*.

## 3. Smery

Posuň každú os o malý kúsok a sleduj, kam ide:

```
$J=G91 G21 X5 F300
```

Ak os ide opačne, nastav jej bit v **`$3`**. Napríklad `$3=6` invertuje Y
a Z.

## 4. Enable driverov a brzda Z

* **`$4`** invertuje pin enable (D41).
* **`$1`** je čas v ms, ako dlho zostanú drivery zapnuté po pohybe. 255 ich
  necháva zapnuté stále.
* Brzda Z má v **`$59`** dva režimy:
  * `$59=1`: brzdu uvoľňuje výstup BRAKE shieldu (D16).
  * `$59=0`: brzdu riadi driver sám.
* **`$48` / `$49` / `$50`** (predvolene 200 / 100 / 200 ms) sú časy brzdy.
  V poradí sú to:
  1. od zapnutia driverov po uvoľnenie brzdy;
  2. od uvoľnenia brzdy po prvý krok;
  3. od zabrzdenia po vypnutie driverov.

  Brzdu zmeraj a časy nastav. Dovtedy ich nechaj skôr dlhšie.

## 5. Vstupy

1. Otvor stránku **I/O** na displeji. Ukazuje IN1–IN20 s funkciou na každom
   z nich. `?` v senderi ukáže aktívne vstupy ako písmená `Pn:`.
2. Ručne zopni každý spínač a skontroluj, že zareaguje správny indikátor.
3. Funkcie priraď v **`$60`–`$78`**. 0 znamená nepoužité. Dve funkcie na
   jednom kanáli sa odmietnu (`error:42`), okrem dvoch koncákov jednej osi.
4. Pre **rozpínacie kontakty (NC)** nastav ich bity v **`$79`**. NC sa
   odporúča pre koncáky a STOP, lebo potom vypne aj prerušený vodič.
   Príklady:
   * Všetkých osem koncákov NC na IN1–IN8: `$79=255`.
   * Pridať STOP NC: + 1048576 (bit 20).
   * Pridať invertovaný vstup napájania driverov: + 2097152 (bit 21).
   * Pridať STOP1 NC: + 4194304 (bit 22).

## 6. Centrálne STOP a napájanie driverov

* **STOP (D49):** zapoj signálny kontakt bezpečnostného relé. Potom nastav
  `$57=1` a stlač núdzové zastavenie. Grbl musí odpovedať `ALARM:18`
  a displej musí ukázať červený pruh E-STOP. Uvoľni STOP, daj reset (Ctrl-X
  alebo RESET) a potom `$X`. S druhým kontaktom relé na D23 (STOP1) nastav
  `$57=2` a over, že vypne aj každý kontakt sám. Podrobnosti sú na stránke
  [Bezpečnosť](Bezpečnosť).
* **Napájanie driverov (D53):** zapoj snímanie napájania driverov. Potom
  nastav `$94=1` a `$95` na čas štartu tvojich driverov (predvolene
  1000 ms). Vypni napájanie driverov: Grbl musí odpovedať `ALARM:22`.

## 7. Hardvérové limity

1. Nastav `$21=1`.
2. Pomaly prejdi ku každému spínaču alebo ho zopni rukou. Grbl musí zastaviť
   s `ALARM:1` a správou `[MSG:Limit X-]` (alebo s osou a stranou, ktorú si
   zasiahol).
3. Daj reset a `$X`. Kým je spínač ešte zopnutý, os sa smie pohnúť len
   **preč** od neho.

## 8. Homing

| Nastavenie | Význam | Predvolene |
|---|---|---|
| `$22` | homing zapnutý | 0 |
| `$23` | smer homingu: nastavený bit referuje os na jej **mínusovom** konci | 0 |
| `$24` | pomalý posuv pri dohľadaní, mm/min | 25 |
| `$25` | rýchly posuv pri hľadaní, mm/min | 500 |
| `$26` | odrušenie spínača, ms | 250 |
| `$27` | odsun od spínača, mm | 1 |
| `$43` | referovať aj samostatnú os A | 0 |

1. Nastav `$22=1` a `$23`.
2. Pošli `$H` a drž ruku na STOP. Poradie je Z, potom X, potom Y
   (nastavené v `config.h`).
3. Ak os ide k nesprávnemu koncu a zopne spínač na vzdialenom konci, homing
   skončí s `ALARM:20`. Oprav `$23` alebo zapojenie.
4. `error:45` znamená, že koniec, ktorý zvolilo `$23`, nemá priradený
   spínač.

S druhým motorom na A (`$42=2` alebo `3`) sa každý motor zastaví na vlastnom
spínači (druhý na A−/A+). Tým sa portál vyrovná.

## 9. Softvérové limity

Keď homing funguje, nastav dráhy `$130`–`$133` a potom `$20=1`. Posuvy
z displeja a z kolieska sa potom na limitoch zastavia, namiesto aby sa
odmietli.

## 10. Vreteno, chladenie, klieština

| Čo | Nastavenia |
|---|---|
| rozsah otáčok | `$30` max. ot./min, `$31` min. ot./min. Na `$30` sa škáluje 0–3,3 V na A12 a aj PWM na OUT7 (D6), keď ho zapne `$38` (1, alebo 2 obrátené). |
| menič cez RS485 namiesto relé | `$33`–`$37`, pozri [Nastavenia](Nastavenia) |
| výstupy FWD / REV | `$80`, `$81` |
| čakanie na relé meniča „otáčky dosiahnuté“ | `$77` (vstup), `$52` časový limit, `$53` čo sa stane, keď relé počas rezania odpadne |
| pevné čakanie bez relé | `$54` |
| relé poruchy meniča | `$78` (vstup), `$92` (výstup resetu), `$55` (dĺžka impulzu) |
| pneumatická klieština | `$90` (výstup), `$51` (dobeh vretena, kým sa smie otvoriť) |
| `M6` ako pauza na ručnú výmenu nástroja | `$58=1` |
| chladenie | `$82` flood, `$83` mist |
| AUX0–AUX5 (`M62`–`M65`) | `$84`–`$89` |
| výstupy AUX, ktoré idú s vretenom | `$46` |

## 11. Ručné koliesko

Pozri [Ručné koliesko](Ručné-koliesko): `$96=1`, potom `$97` a `$98`.

## 12. Ulož výsledok

Pošli znova `$$` a `$#` a výpis si odlož k dokumentácii stroja.
