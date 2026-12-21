# Testni scenarij 2: Povpraševanje o izdelku prek kontaktnega obrazca

| Podatek | Vrednost |
|---|---|
| **ID testa** | TS-02 |
| **Avtor** | Matic Bas ([@maticbas](https://github.com/maticbas)) |
| **Funkcionalnost** | gumb »Povprašaj« na strani Izdelki, kontaktni obrazec |
| **Prioriteta** | visoka |
| **Datum priprave** | 21. 12. 2026 |

## Namen

Preverjamo, ali uporabnik s kartice izdelka pride do kontaktnega obrazca in pošlje vprašanje o izdelku. Po oddaji mora stran prikazati potrditev, da je bilo sporočilo poslano.

## Predpogoji

1. Računalnik z internetno povezavo in sodobnim brskalnikom (Safari, Chrome, Firefox ali Edge).
2. V brskalniku je odprta stran **Izdelki**: <https://maticbas.github.io/mb-teech/izdelki.html>. Lokalno odprite datoteko `izdelki.html` (glejte [README](../README.md#namestitev-in-zagon)).
3. Testni podatki:

| Polje | Vrednost |
|---|---|
| Ime in priimek | `Ana Novak` |
| E-pošta | `ana.novak@primer.si` |
| Zadeva | `Vprašanje o izdelku` |
| Sporočilo | `Ali imate iPhone 17 na zalogi?` |

## Koraki

| # | Dejanje | Pričakovani odziv |
|---|---|---|
| 1 | Na kartici **Apple iPhone 17, 256 GB** (tretja kartica) kliknite gumb **Povprašaj**. | Odpre se stran **»Kontakt«** z obrazcem **»Pišite nam«**. Desno sta zemljevid in naslov trgovine. |
| 2 | Kliknite polje **Ime in priimek** in vpišite `Ana Novak`. | Besedilo se izpiše v polju. |
| 3 | Kliknite polje **E-pošta** in vpišite `ana.novak@primer.si`. | Besedilo se izpiše v polju. |
| 4 | Preverite spustni seznam **Zadeva**. | Izbrana je možnost **Vprašanje o izdelku** (privzeta vrednost). Če ni, jo izberite. |
| 5 | Kliknite polje **Sporočilo** in vpišite `Ali imate iPhone 17 na zalogi?`. | Besedilo se izpiše v polju. |
| 6 | Kliknite modri gumb **Pošlji sporočilo**. | Stran se ponovno naloži. Nad naslovom »Pišite nam« se prikaže zeleno obvestilo **»Hvala za sporočilo! Odgovorili vam bomo v enem delovnem dnevu.«** |

## Pričakovani rezultat

Gumb »Povprašaj« odpre stran Kontakt, obrazec sprejme vse testne podatke in se brez napake odda. Po oddaji je na strani vidno obvestilo »Hvala za sporočilo! Odgovorili vam bomo v enem delovnem dnevu.«

Dodatno preverjanje (neobvezno): če polje **E-pošta** pustite prazno ali vpišete `ana.novak` brez afne, brskalnik obrazca ne odda in pri polju prikaže opozorilo.

## Rezultat izvedbe (izpolni tester)

| Datum | Tester | Brskalnik | Dejanski rezultat | Status (uspešno / neuspešno) |
|---|---|---|---|---|
| | | | | |
