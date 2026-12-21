# Testni scenarij 3: Naročilo popravila in preverjanje stanja

| Podatek | Vrednost |
|---|---|
| **ID testa** | TS-03 |
| **Avtor** | Matic Peterlin ([@Matic547](https://github.com/Matic547)) |
| **Funkcionalnost** | obrazec »Naroči popravilo« in »Sledi popravilu« na strani Servis |
| **Prioriteta** | visoka |
| **Datum priprave** | 21. 12. 2026 |

## Namen

Preverjamo, ali uporabnik prek obrazca naroči popravilo naprave in dobi številko servisnega naloga, nato pa s to številko v razdelku »Sledi popravilu« preveri stanje popravila.

## Predpogoji

1. Računalnik z internetno povezavo in sodobnim brskalnikom (Safari, Chrome, Firefox ali Edge).
2. V brskalniku je odprta stran **Servis**: <https://maticbas.github.io/mb-teech/servis.html>. Lokalno odprite datoteko `servis.html` (glejte [README](../README.md#namestitev-in-zagon)).
3. Testni podatki:

| Polje | Vrednost |
|---|---|
| Ime in priimek | `Marko Horvat` |
| E-pošta | `marko.horvat@primer.si` |
| Telefon | pustite prazno (neobvezno polje) |
| Vrsta naprave | `iPhone` |
| Opis težave | `Zaslon je počen` |
| Želeni datum prevzema | pustite prazno (neobvezno polje) |
| Številka servisnega naloga | `MB-2026-0142` |

## Koraki

| # | Dejanje | Pričakovani odziv |
|---|---|---|
| 1 | V razdelku **Naroči popravilo** kliknite polje **Ime in priimek** in vpišite `Marko Horvat`. | Besedilo se izpiše v polju. |
| 2 | Kliknite polje **E-pošta** in vpišite `marko.horvat@primer.si`. | Besedilo se izpiše v polju. |
| 3 | Kliknite spustni seznam **Vrsta naprave** in izberite `iPhone`. | V seznamu je izbrano »iPhone«. |
| 4 | Kliknite polje **Opis težave** in vpišite `Zaslon je počen`. | Besedilo se izpiše v polju. |
| 5 | Obkljukajte polje **Strinjam se s pogoji servisa**. | Polje je obkljukano. |
| 6 | Kliknite modri gumb **Pošlji naročilo**. | Stran se ponovno naloži. Nad naslovom »Naroči popravilo« se prikaže zeleno obvestilo **»Hvala, vaše naročilo smo prejeli. Številka servisnega naloga: MB-2026-0142. …«** |
| 7 | Preberite številko servisnega naloga v obvestilu. | Številka je **MB-2026-0142**. |
| 8 | V razdelku **Sledi popravilu** (desno ob obrazcu; na ozkem zaslonu pod njim) kliknite polje **Številka servisnega naloga** in vpišite `MB-2026-0142`. | Besedilo se izpiše v polju. |
| 9 | Kliknite gumb **Preveri stanje**. | Stran se ponovno naloži. Nad naslovom »Sledi popravilu« se prikaže zeleno obvestilo **»Nalog MB-2026-0142: v popravilu. Predviden zaključek v 2 delovnih dneh.«** |

## Pričakovani rezultat

Obrazec za naročilo popravila se z veljavnimi podatki brez napake odda, prikaže se potrditev s številko naloga **MB-2026-0142**. Z vpisom te številke v »Sledi popravilu« se prikaže stanje **»v popravilu«** s predvidenim zaključkom v 2 delovnih dneh.

Dodatno preverjanje (neobvezno): če polje **Strinjam se s pogoji servisa** ni obkljukano, brskalnik obrazca ne odda in pri polju prikaže opozorilo.

## Rezultat izvedbe (izpolni tester)

| Datum | Tester | Brskalnik | Dejanski rezultat | Status (uspešno / neuspešno) |
|---|---|---|---|---|
| | | | | |
