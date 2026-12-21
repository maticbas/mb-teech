# KLM ocena: Testni scenarij 1 – Ogled ponudbe in premikanje med stranmi

| Podatek | Vrednost |
|---|---|
| **Avtor** | Luka Petrović ([@Peko-ai](https://github.com/Peko-ai)) |
| **Ocenjeni scenarij** | [TS-01](../testni-scenariji/scenarij-1-ogled-ponudbe.md) |
| **Metoda** | Keystroke-Level Model (KLM) |

## Predpostavke

- Uporabnik je izkušen z računalnikom in pozna potek naloge; tipka brez napak.
- Na začetku je brskalnik odprt s praznim zavihkom, roka je na miški.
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
| 1 | Klik v naslovno vrstico, vpis `maticbas.github.io/mb-teech` (27 znakov) in Enter; nalaganje domače strani | M + P + 2B + H + 28K + R(0,66) | 11,55 |
| 2 | Roka nazaj na miško, klik gumba **Oglej si ponudbo**; nalaganje strani Izdelki | H + M + P + 2B + R(0,35) | 3,40 |
| 3 | Iskanje kartice MacBook Air in branje cene | M | 1,35 |
| 4 | Klik **Servis** v meniju; nalaganje strani Servis | M + P + 2B + R(0,29) | 2,94 |
| 5 | Klik **O nas** v meniju; nalaganje strani O nas | M + P + 2B + R(0,17) | 2,82 |
| 6 | Klik logotipa **MB Tech**; nalaganje domače strani (iz predpomnilnika) | M + P + 2B + R(0,04) | 2,69 |
| | **Skupaj** | | **24,75** |

## Skupni predvideni čas

Izkušen uporabnik po oceni KLM izvede scenarij TS-01 v približno **24,75 s**.

## Komentar

**Kaj vzame največ časa:** 1. korak, vpis spletnega naslova (11,55 s, 47 % celotnega časa). Samo 28 pritiskov tipk vzame 7,84 s, k temu pa se prištejejo še klik v naslovno vrstico in prenos roke na tipkovnico. Premiki med stranmi so hitri, ker so strani majhne in se naložijo v manj kot 0,4 s.

**Predlog izboljšave:** naslov objavljene strani dodamo kot povezavo na vidno mesto (opis repozitorija na GitHubu v polju *Website* in začetek README), na daljši rok pa stran objavimo pod kratko domeno (npr. `mbtech.si`). Uporabnik jo tako odpre s klikom namesto s tipkanjem: 1. korak se skrajša na M + P + 2B + R ≈ 3,31 s, odpade pa tudi prenos roke nazaj na miško v 2. koraku. Skupni čas bi se zmanjšal s 24,75 s na približno 16,11 s.
