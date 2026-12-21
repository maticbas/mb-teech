# Testni scenarij 1: Ogled ponudbe in premikanje med stranmi

| Podatek | Vrednost |
|---|---|
| **ID testa** | TS-01 |
| **Avtor** | Luka Petrović ([@Peko-ai](https://github.com/Peko-ai)) |
| **Funkcionalnost** | domača stran, glavni meni, ogled izdelkov |
| **Prioriteta** | visoka |
| **Datum priprave** | 21. 12. 2026 |

## Namen

Preverjamo, ali uporabnik z domače strani pride do ponudbe izdelkov in se lahko prek glavnega menija ter logotipa premika med stranmi. Vsaka povezava mora odpreti pravo stran, v meniju pa mora biti označena stran, na kateri je uporabnik.

## Predpogoji

1. Računalnik z internetno povezavo in sodobnim brskalnikom (Safari, Chrome, Firefox ali Edge).
2. Spletna stran je objavljena na naslovu <https://maticbas.github.io/mb-teech/>. Če objava ne deluje, stran odprite lokalno (glejte [README](../README.md#namestitev-in-zagon)) in v 1. koraku namesto vpisa naslova dvokliknite datoteko `index.html`.
3. Okno brskalnika je široko vsaj 900 px, da je meni prikazan v eni vrstici.
4. Testni podatki niso potrebni.

## Koraki

| # | Dejanje | Pričakovani odziv |
|---|---|---|
| 1 | Odprite brskalnik, kliknite v naslovno vrstico, vpišite `maticbas.github.io/mb-teech` in pritisnite Enter. | Odpre se domača stran MB Tech. Velik naslov se glasi **»MacBook Air z M5 je prispel«**. V meniju pod glavo (Domov, Izdelki, Servis, O nas, Kontakt) je modro podčrtana točka **Domov**. |
| 2 | V uvodnem delu kliknite modri gumb **Oglej si ponudbo**. | Odpre se stran z naslovom **»Izdelki«**. Levo so filtri, desno 6 kartic izdelkov. V meniju je podčrtana točka **Izdelki**. |
| 3 | Na prvi kartici **Apple MacBook Air 13″ (M5)** preberite ceno. | Cena je **1.249,00 €**, poleg nje je prečrtana stara cena 1.299,00 €. Na kartici je slika prenosnika in gumb **Povprašaj**. |
| 4 | V meniju kliknite **Servis**. | Odpre se stran **»Servis in popravila«** z razdelki »Naroči popravilo«, »Cenik storitev« in »Sledi popravilu«. V meniju je podčrtana točka **Servis**. |
| 5 | V meniju kliknite **O nas**. | Odpre se stran **»O nas«** z razdelki »Naša vizija«, »Kaj ponujamo« in »Naša zgodba«. V meniju je podčrtana točka **O nas**. |
| 6 | Kliknite logotip **MB Tech** levo zgoraj. | Ponovno se odpre domača stran z naslovom »MacBook Air z M5 je prispel«. |

## Pričakovani rezultat

Vse povezave v scenariju delujejo in vsaka odpre pravo stran brez napake 404. Na vsaki strani je v meniju označena trenutna stran, slike in ikone se naložijo, glava in noga pa sta na vseh straneh enaki. Cena izdelka MacBook Air 13″ (M5) je 1.249,00 €.

## Rezultat izvedbe (izpolni tester)

| Datum | Tester | Brskalnik | Dejanski rezultat | Status (uspešno / neuspešno) |
|---|---|---|---|---|
| | | | | |
