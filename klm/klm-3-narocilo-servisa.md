# KLM ocena: Testni scenarij 3 – Naročilo popravila in preverjanje stanja

| Podatek | Vrednost |
|---|---|
| **Avtor** | Matic Peterlin ([@Matic547](https://github.com/Matic547)) |
| **Ocenjeni scenarij** | [TS-03](../testni-scenariji/scenarij-3-narocilo-servisa.md) |
| **Metoda** | Keystroke-Level Model (KLM) |

## Predpostavke

- Uporabnik je izkušen z računalnikom in pozna potek naloge; tipka brez napak.
- Na začetku je odprta stran Servis, roka je na miški. Med polji se uporabnik premika z miško (ne s tipko Tab).
- Klik z miško je zapisan kot 2B (pritisk in spust gumba).
- Pred vsakim novim ciljem ali odločitvijo je miselna priprava M.

| Operator | Pomen | Čas |
|---|---|---|
| K | pritisk tipke | 0,28 s |
| P | premik miške na cilj | 1,10 s |
| B | pritisk ali spust gumba miške (klik = 2B = 0,20 s) | 0,10 s |
| H | premik roke med miško in tipkovnico | 0,40 s |
| M | miselna priprava | 1,35 s |
| R | odziv sistema | izmerjeno (glej spodaj) |

Čase **R** smo izmerili 21. 12. 2026 na objavljeni strani <https://maticbas.github.io/mb-teech/> v brskalniku Chromium (Navigation Timing API, čas do konca dogodka `load`), ob prvem obisku brez predpomnilnika. Ponovni obiski iz predpomnilnika so trajali manj kot 0,1 s. Oddaja obrazca se izvede brez strežnika (stran se le ponovno naloži z oznako `#poslano` oziroma `#stanje`), zato traja približno 0,02 s. Kdor želi meritev ponoviti, v brskalniku odpre orodja za razvijalce (Safari: Razvijalec → Pokaži spletni pregledovalnik → Omrežje) in prebere čas »Load«.

## Tabela ocene

| Korak | Opis | Operatorji | Čas (s) |
|---|---|---|---|
| 1 | Klik polja **Ime in priimek**, vpis `Marko Horvat` (12 znakov + 2× Shift) | M + P + 2B + H + 14K | 6,97 |
| 2 | Roka na miško, klik polja **E-pošta**, vpis `marko.horvat@primer.si` (22 znakov + 1 modifikator za @) | H + M + P + 2B + H + 23K | 9,89 |
| 3 | Roka na miško, odpiranje seznama **Vrsta naprave** in izbira `iPhone` | H + M + P + 2B + M + P + 2B | 5,70 |
| 4 | Klik polja **Opis težave**, vpis `Zaslon je počen` (15 znakov + 1× Shift) | M + P + 2B + H + 16K | 7,53 |
| 5 | Roka na miško, klik potrditvenega polja **Strinjam se s pogoji servisa** | H + M + P + 2B | 3,05 |
| 6 | Klik **Pošlji naročilo**; ponovno nalaganje strani | M + P + 2B + R(0,02) | 2,67 |
| 7 | Branje številke naloga v obvestilu | M | 1,35 |
| 8 | Klik polja **Številka servisnega naloga**, vpis `MB-2026-0142` (12 znakov + 2× Shift) | M + P + 2B + H + 14K | 6,97 |
| 9 | Roka na miško, klik **Preveri stanje**; ponovno nalaganje strani | H + M + P + 2B + R(0,02) | 3,07 |
| 10 | Branje stanja popravila | M | 1,35 |
| | **Skupaj** | | **48,55** |

## Skupni predvideni čas

Izkušen uporabnik po oceni KLM izvede scenarij TS-03 v približno **48,55 s**.

## Komentar

**Kaj vzame največ časa:** vpis e-poštnega naslova v 2. koraku (9,89 s), sledijo vpis opisa težave (7,53 s) ter vpis imena in vpis številke naloga (vsak 6,97 s). Vpis podatkov s tipkovnico (koraki 1, 2, 4 in 8) skupaj vzame 31,36 s (65 % časa). Odvečno je predvsem ponovno tipkanje številke naloga, ki jo stran pokaže tik pred tem.

**Predlog izboljšave:** v potrditvenem obvestilu po oddaji naročila dodamo gumb »Preveri stanje naloga MB-2026-0142«, ki odpre stanje s številko že izpolnjeno. Koraka 8 in 9 (10,04 s) se zamenjata z enim klikom (M + P + 2B + R ≈ 2,67 s), skupni čas pa se zmanjša s 48,55 s na približno 41,18 s. Uporabnik tako tudi ne more narediti napake pri prepisovanju številke.
