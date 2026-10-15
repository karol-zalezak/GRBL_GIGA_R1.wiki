*[English version →](Handwheel)*

Ručné koliesko (MPG pendant) posúva naraz jednu os a nasleduje rýchlosť
kolieska. Firmvér je napísaný pre pendanty ako **EHDW-BG6L(-IM)**, ktoré
majú:

* kvadratúrne koliesko so 100 dielikmi na otáčku;
* prepínač osi OFF / X / Y / Z / 4 / 5 / 6;
* prepínač kroku x1 / x10 / x100;
* LED.

![Stránka JOG s kolieskom](https://github.com/karol-zalezak/GRBL_GIGA_R1/raw/main/docs/mpg_jog_ready.png)

## Piny

Pendant používa piny kamery D54–D63, ktoré Display Shield prepúšťa cez svoj
konektor kamery J3:

| Signál | Pin GIGA | | Signál | Pin GIGA |
|---|---|---|---|---|
| koliesko A | D54 (TIM8_CH1) | | krok x1 | D60 |
| koliesko B | D59 (TIM8_CH2) | | krok x10 | D61 |
| os X | D55 | | krok x100 | D62 |
| os Y | D56 | | LED (výstup) | D63 |
| os Z | D57 | | | |
| os 4 (= A) | D58 | | | |

* Všetky vstupy sú aktívne v nule: kontakt prepínača alebo optočlen shieldu
  stiahne pin na GND.
* Koliesko počíta hardvérový časovač TIM8, ktorý nestojí žiadne prerušenie.
* Polohy prepínača 5, 6 a OFF nevyberajú nič.

## EHDW-BG6L-IM, zapojenie DB15

Pendant beží na 24 V a všetko spína proti svojej 0 V (NPN). **Nepripájaj ho
priamo na GIGA.** Každý signál ide cez optočlen na shielde a LED potrebuje
výstup NPN.

| DB15 | Vodič | Signál | Na shielde | GIGA |
|---|---|---|---|---|
| 11 | BN (+ WHBU) | +24 V, LED+ | poľné +24 V cez poistku | — |
| 10, 12 | WHYE, RD | 0 V, spoločný vodič prepínačov | 24V0 | — |
| 8 | YE | koliesko A | rýchly izolovaný vstup | D54 |
| 9 | PK | koliesko B | rýchly izolovaný vstup | D59 |
| 1 | GN | os X | izolovaný vstup | D55 |
| 2 | BU | os Y | izolovaný vstup | D56 |
| 3 | VT | os Z | izolovaný vstup | D57 |
| 4 | GY | os 4 (U) = A | izolovaný vstup | D58 |
| 13, 14 | WHGN, GNBK | os 5, 6 | nezapájať | — |
| 5 | GYBN | x1 | izolovaný vstup | D60 |
| 6 | WHRD | x10 | izolovaný vstup | D61 |
| 7 | RDBK | x100 | izolovaný vstup | D62 |
| 15 | GYBK | LED− | izolovaný výstup NPN (~10 mA) | D63 |
| plášť | GNYE | PE | tienenie na PE | — |

Vstupy kolieska potrebujú rýchle optočleny (6N137, TLP2361), lebo rýchlo
otáčané koliesko dáva až zhruba 2 kHz.

## Nastavenia

| Nastavenie | Význam | Predvolene |
|---|---|---|
| `$96` | 0 vypnuté, 1 zapnuté, 2 zapnuté s opačným smerom | 0 |
| `$97` | dráha jedného dielika pri x1, v mm (stupne pri rotačnej A). x10 a x100 sú 10× a 100×. | 0.001 |
| `$98` | najvyšší posuv, ktorým koliesko hýbe osou, mm/min. Nikdy nad `$11x` osi. | 3000 |

Ak os ide voči koliesku opačne, nastav `$96=2`.

## Ako sa správa

* Každých 20 ms sa otočené dieliky zmenia na jeden krátky posuv rýchlosťou,
  ktorá ich prejde za tých 20 ms, takže os nasleduje koliesko.
* Točenie rýchlejšie, než os stihne, sa **zahodí, nehromadí sa**. Os
  zastaví do zhruba 100 ms po koliesku aj pri plnej rýchlosti.
* Koliesko hýbe strojom len v stave **Idle** alebo počas vlastného posuvu.
  Nerobí nič počas programu, pozastavenia, alarmu, režimu kontroly ani počas
  posuvu z PC alebo z dotykovej obrazovky.
* **Prepnutie osi alebo OFF posuv hneď zastaví.**
* So zapnutými softvérovými limitmi sa os zastaví na limite.

## LED a displej

| LED | Význam |
|---|---|
| svieti | koliesko môže hýbať vybranou osou |
| bliká | os je vybraná, ale stroj sa teraz nemôže posúvať |
| nesvieti | OFF |

Stránka JOG ukazuje os a krok, alebo „blocked“.

## Skúška bez pendantu

* `$TMPG=1,10` vyberie X s x10. `$TMPG=0,0` prepínače uvoľní.
* `$TMPW=100` otočí koliesko o 100 dielikov rýchlosťou 100 dielikov za
  sekundu. `$TMPW=-50,20` ho otočí o 50 dielikov späť, 20 za sekundu.
* `$I` hlási `mpg=<stav>/<os>/<krok>/<počítadlo TIM8>/<vstupy prepínačov>/<LED>`.
