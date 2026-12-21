# KLM ocena: Testni scenarij 2 – Povpraševanje o izdelku prek kontaktnega obrazca

| Podatek | Vrednost |
|---|---|
| **Avtor** | Matic Bas ([@maticbas](https://github.com/maticbas)) |
| **Ocenjeni scenarij** | [TS-02](../testni-scenariji/scenarij-2-povprasevanje.md) |
| **Metoda** | Keystroke-Level Model (KLM) |

## Predpostavke

- Uporabnik je izkušen z računalnikom in pozna potek naloge; tipka brez napak.
- Na začetku je odprta stran Izdelki, roka je na miški. Med polji se uporabnik premika z miško (ne s tipko Tab).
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
| 1 | Klik **Povprašaj** na kartici iPhone 17; nalaganje strani Kontakt | M + P + 2B + R(0,25) | 2,90 |
| 2 | Klik polja **Ime in priimek**, vpis `Ana Novak` (9 znakov + 2× Shift) | M + P + 2B + H + 11K | 6,13 |
| 3 | Roka na miško, klik polja **E-pošta**, vpis `ana.novak@primer.si` (19 znakov + 1 modifikator za @) | H + M + P + 2B + H + 20K | 9,05 |
| 4 | Preverjanje izbrane **Zadeve** | M | 1,35 |
| 5 | Roka na miško, klik polja **Sporočilo**, vpis `Ali imate iPhone 17 na zalogi?` (30 znakov + 3× Shift) | H + M + P + 2B + H + 33K | 12,69 |
| 6 | Roka na miško, klik **Pošlji sporočilo**; ponovno nalaganje strani | H + M + P + 2B + R(0,02) | 3,07 |
| 7 | Branje potrditvenega obvestila | M | 1,35 |
| | **Skupaj** | | **36,54** |

## Skupni predvideni čas

Izkušen uporabnik po oceni KLM izvede scenarij TS-02 v približno **36,54 s**.

## Komentar

**Kaj vzame največ časa:** ročni vpis podatkov v obrazec. Koraki 2, 3 in 5 skupaj trajajo 27,87 s (76 % časa), najdaljši je vpis sporočila (12,69 s). Precej časa vzame tudi prenašanje roke med miško in tipkovnico pri vsakem polju (operator H se ponovi 5-krat).

**Predlog izboljšave:** poljem dodamo atributa `autocomplete="name"` in `autocomplete="email"`. Brskalnik ob kliku v polje Ime ponudi shranjene podatke in z izbiro predloga hkrati izpolni ime in e-pošto (M + P + 2B + P + 2B ≈ 3,95 s). Koraka 2 in 3 se tako skrajšata s 15,18 s na približno 3,95 s, odpade tudi en prenos roke (H), skupni čas pa se zmanjša s 36,54 s na približno 24,91 s. Dodatno bi gumb »Povprašaj« lahko na stran Kontakt prenesel ime izdelka in z njim vnaprej izpolnil sporočilo, kar bi skrajšalo še 5. korak.
