*[English version →](Safety)*

> Firmvér nie je bezpečnostná funkcia. Núdzové zastavenie je **bezpečnostné
> relé**, ktoré odpojí napájanie driverov, meniča, brzdy a ventilov
> nezávisle od akéhokoľvek softvéru. Firmvér ho len čo najrýchlejšie
> nasleduje, aby proti relé nepracoval.

## Centrálne STOP (D49, D23, `$57`)

Signálny kontakt bezpečnostného relé ide na D49, na vlastné prerušenie
s najvyššou prioritou. Keď STOP vypne:

1. Krokové časovače sa zastavia. Po vypnutí nevyjde ani jeden krok.
2. Brzda Z zabrzdí a drivery sa vypnú.
3. Všetky výstupy sa vypnú: vreteno, PWM, analógové otáčky, chladenie, AUX,
   klieština.
4. Grbl prejde do `ALARM:18` a displej ukáže červený pruh E-STOP.

Trvá to asi 11 µs podľa vlastného merania firmvéru; ešte to treba potvrdiť
osciloskopom na shielde.

Ako pokračovať:

1. Uvoľni STOP.
2. Daj reset (Ctrl-X, RESET na displeji alebo vstup reset).
3. Pošli `$X` alebo `$H`.

`$X` a `$H` sa až do resetu odmietajú (`error:40`). Bit 20 v `$79` určuje, či
je kontakt NC alebo NO. Vstup je vypnutý, kým nie je `$57=1`.

### Druhý kontakt: STOP1 (D23, `$57=2`)

Bezpečnostné relé s dvoma signálnymi kontaktmi môže druhý priviesť na D23,
cez vlastný optočlen ako pri STOP. Bit 22 v `$79` preň určuje NC alebo NO.

* Vypne ktorýkoľvek kontakt, tou istou rutinou. STOP1 nemá vlastné
  prerušenie; skenovanie vstupov ho nájde do 100 µs. Rýchla cesta ostáva D49.
* Reset ukončí alarm, až keď sú uvoľnené **oba** aspoň 100 ms.
* Oba kontakty sa rozopínajú a zopínajú naraz. Keď sa líšia dlhšie ako
  **200 ms** (prerušený vodič, zlepený kontakt, chybný optočlen), Grbl vypíše
  `[MSG:STOP channels disagree]`, započíta to v `$I` a pruh E-STOP to hlási.
  Kontakt, ktorý už nerozopína, sa prezradí pri najbližšom STOP.

Je to len diagnostika, bezpečnostnú funkciu robí relé. Na shielde v4 má STOP1
spoločnú 6-pólovú svorku STOP / DRV PWR: STOP+, STOP−, STOP1+, STOP1−, DRV+,
DRV−.

## Napájanie driverov (D53, `$94`, `$95`)

GIGA beží z USB ďalej, aj keď drivery stratia napájanie, ale motory potom
už nedržia polohu, ktorej GIGA verí. S `$94=1` a napájaním snímaným na D53:

* **Napájanie preč na 2 ms:**
  * brzda Z zabrzdí a drivery sa vypnú;
  * Grbl prejde do `ALARM:22`, v akomkoľvek stave, aj počas homingu
    a v inom alarme.
* **Kým je napájanie vypnuté** a kým nie je späť `$95` ms: `$H` a `$X`
  vracajú `error:50`.
* **Bez napájania pri zapnutí** Grbl štartuje v `ALARM:22`.

Po `ALARM:22` treba znova homing. Poloha je stratená.

## Brzda Z

* Alarm hneď zabrzdí a drivery vypne o `$50` ms neskôr.
* STOP vypne oboje naraz.
* S `$59=1` sa brzda uvoľní až `$48` ms po zapnutí driverov. Prvý krok
  počká ďalších `$49` ms.

## Koncové spínače a homing

* Odporúčajú sa rozpínacie (NC) spínače (bity v `$79`): prerušený vodič
  potom vypne rovnako ako zopnutý spínač.
* S dvoma spínačmi na os Grbl vie, ktorý koniec bol zasiahnutý, a od
  zopnutého spínača dovolí len pohyb preč.
* Spínač na vzdialenom konci, ktorý zopne počas homingu, ho zastaví
  (`ALARM:20`), takže zlé `$23` nevyženie os za jej koniec.
* Druhý motor na A vyrovná portál a zastaví s `ALARM:10`, ak jeho spínač
  nezopne do 5 % dráhy.

## Dotyková obrazovka

* **Podržať na vykonanie.** Čokoľvek, čo hýbe strojom alebo mení offsety,
  treba podržať: HOME a ALL=0 1 s, X=0 … A=0 0,8 s, UNLOCK a AUX 0,5 s.
  Letmý dotyk prsta nerobí nič.
* **Plynulý posuv** beží len, kým prst zostáva na tlačidle. M7 navyše posuv
  zastaví samo, ak displej na 300 ms prestane potvrdzovať prst, a každý
  plynulý posuv je obmedzený na 30 s.
* Dotyky sa ignorujú, kým displej nemá čerstvý stav z Grbl, a počas úvodnej
  obrazovky.
* Príkaz z dotyku nikdy nerozdelí riadok, ktorý posiela sender.

## Ručné koliesko

Hýbe strojom len v stave Idle alebo počas vlastného posuvu. OFF alebo iná
os jeho posuv hneď zrušia. Točenie rýchlejšie, než os stihne, sa zahodí,
nehromadí sa, takže os zastaví do zhruba 100 ms po koliesku.

## Programy z USB kľúča

* Nový alebo zmenený súbor najprv prejde kontrolou (`$C`), takže chyba
  G-kódu sa nájde skôr, než sa niečo pohne.
* STOP na stránke FILE stroj zastaví a polohu zachová.
* Vytiahnutie kľúča program hneď zastaví.

## Zatiaľ neodskúšané na stroji

STOP, koncové spínače, brzda a napájanie driverov sa testovali háčikmi,
ktoré ovládajú samotné piny, nie so skutočnými spínačmi, relé a drivermi.
Pred ostrou prácou na svojom stroji:

* Vypni STOP počas pohybu.
* Zasiahni každý koncový spínač.
* Zmeraj časy brzdy.
* Vypni napájanie driverov na zreferovanom stroji.
