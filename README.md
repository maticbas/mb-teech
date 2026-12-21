# MB Tech – spletna stran trgovine in servisa

Statična spletna stran izmišljenega podjetja **MB Tech**, trgovine z računalniško opremo in servisa iz Maribora. Obiskovalec si na strani ogleda ponudbo (MacBook, iPhone, dodatna oprema), pošlje povpraševanje, naroči popravilo naprave in preveri stanje popravila. Projekt je nastal pri predmetu Informatika in tehnologije komuniciranja (UM FERI).

**Objavljena stran:** <https://maticbas.github.io/mb-teech/>

## Namestitev in zagon

Stran je napisana samo v HTML in CSS, zato ne potrebuje strežnika, baze ali namestitve paketov.

### Možnost A: brez namestitve

Odprite <https://maticbas.github.io/mb-teech/> v kateremkoli sodobnem brskalniku (Safari, Chrome, Firefox, Edge).

### Možnost B: lokalno na svojem računalniku

Potrebujete [Git](https://git-scm.com/downloads) in brskalnik.

```bash
git clone https://github.com/maticbas/mb-teech.git
cd mb-teech
open index.html        # macOS
start index.html       # Windows (Git Bash ali ukazna vrstica)
xdg-open index.html    # Linux
```

Lahko pa v raziskovalcu datotek dvokliknete `index.html`. Če stran urejate v VS Code, jo lahko odprete z razširitvijo **Live Server** (desni klik na `index.html` → *Open with Live Server*), da se ob shranjevanju sama osveži.

### Objava na GitHub Pages

Ob vsakem pushu sprememb HTML, CSS ali slik na vejo `main` GitHub Action [`.github/workflows/objava-strani.yml`](.github/workflows/objava-strani.yml) stran samodejno objavi. Potek objave je viden v zavihku **Actions**. Če projekt prevzamete v svoj repozitorij, v **Settings → Pages** pod *Source* izberite **GitHub Actions**.

## Glavne funkcionalnosti

| Stran | Datoteka | Kaj omogoča |
|---|---|---|
| Domov | `index.html` | izpostavljena ponudba (MacBook Air M5), priljubljeni izdelki, prednosti nakupa, povezave na storitve |
| Izdelki | `izdelki.html` | katalog 6 izdelkov s cenami in popusti, filtri (kategorija, znamka, cena), razvrščanje, gumb »Povprašaj« |
| Servis | `servis.html` | obrazec za naročilo popravila s potrditvijo in številko naloga, cenik storitev, sledenje popravilu |
| O nas | `o-nas.html` | vizija, ponudba, zgodovina podjetja in številke |
| Kontakt | `kontakt.html` | kontaktni obrazec s potrditvijo, zemljevid, naslov in delovni čas |

Vse strani imajo enako glavo (logotip, iskalno polje, košarica, glavni meni z označeno trenutno stranjo) in nogo. Oblikovanje je v eni skupni datoteki `css/style.css` in se prilagodi tudi ozkim zaslonom (telefon).

## Znane pomanjkljivosti

Stran nima JavaScripta ali strežnika, zato nekateri deli delujejo le kot prikaz:

- **Iskanje, filtri in razvrščanje** na strani Izdelki ne delujejo: po kliku na »Išči« ali »Uporabi filtre« se vedno prikaže vseh 6 izdelkov.
- **Košarica** je samo napis »Košarica (0)«; nakupa ni mogoče opraviti.
- **Obrazci podatkov nikamor ne pošljejo.** Po oddaji se stran ponovno naloži in prikaže potrditveno obvestilo (s CSS `:target`). Vpisani podatki se pri tem pojavijo v naslovni vrstici brskalnika (metoda GET).
- Številka servisnega naloga je vedno **MB-2026-0142**, »Sledi popravilu« pa ne glede na vpisano številko pokaže stanje »v popravilu«.
- Gumb **»Povprašaj«** odpre stran Kontakt, vendar izdelka ne prenese v obrazec.
- Izdelki so prikazani z ilustracijami (SVG) namesto s fotografijami, zemljevid je statična slika.
- Podjetje, cene in podatki so izmišljeni za namen šolskega projekta.

## Testiranje

Testni scenariji so v mapi [`testni-scenariji/`](testni-scenariji/), ocene uporabnosti po metodi KLM pa v mapi [`klm/`](klm/).

| ID | Scenarij | Avtor | KLM ocena | Predvideni čas |
|---|---|---|---|---|
| TS-01 | [Ogled ponudbe in premikanje med stranmi](testni-scenariji/scenarij-1-ogled-ponudbe.md) | Luka Petrović | [klm-1](klm/klm-1-ogled-ponudbe.md) | 24,75 s |
| TS-02 | [Povpraševanje o izdelku prek kontaktnega obrazca](testni-scenariji/scenarij-2-povprasevanje.md) | Matic Bas | [klm-2](klm/klm-2-povprasevanje.md) | 36,54 s |
| TS-03 | [Naročilo popravila in preverjanje stanja](testni-scenariji/scenarij-3-narocilo-servisa.md) | Matic Peterlin | [klm-3](klm/klm-3-narocilo-servisa.md) | 48,55 s |

Vsak scenarij ima predpogoje, testne podatke in oštevilčene korake s pričakovanimi odzivi, zato ga lahko izvede tudi nekdo, ki projekta ne pozna. Rezultat izvedbe tester vpiše v tabelo na koncu scenarija.

## Člani skupine

| Član | GitHub | Vloga |
|---|---|---|
| **Matic Bas** | [@maticbas](https://github.com/maticbas) | **vodja skupine**, lastnik repozitorija; strani Izdelki in O nas |
| Luka Petrović | [@Peko-ai](https://github.com/Peko-ai) | domača stran in skupni CSS |
| Matic Peterlin | [@Matic547](https://github.com/Matic547) | strani Servis in Kontakt, objava na GitHub Pages, dokumentacija |

## Sodelovanje

Veja `main` je zaščitena. Spremembe pripravite na svoji veji in odprete *pull request* v `main`. Pred združitvijo ga mora odobriti vodja (@maticbas), ki je kot lastnik kode določen v datoteki [`.github/CODEOWNERS`](.github/CODEOWNERS).

## Struktura repozitorija

```text
mb-teech/
├── index.html, izdelki.html, servis.html, o-nas.html, kontakt.html   # strani
├── css/style.css                 # skupno oblikovanje
├── slike/                        # logotip, ikone in ilustracije
├── testni-scenariji/             # testni scenariji (Naloga 8)
├── klm/                          # ocene uporabnosti po metodi KLM (Naloga 8)
├── dokumentacija/                # dokumentacija v LaTeXu (.tex, .pdf, posnetki zaslona)
├── .github/
│   ├── workflows/objava-strani.yml   # samodejna objava na GitHub Pages
│   └── CODEOWNERS                    # lastnik kode (vodja)
├── FUNKCIONALNOSTI.md, wireframe/    # funkcionalnosti in žični modeli (Naloga 6)
├── pregled_obstojecih_resitev.*      # pregled obstoječih rešitev (Naloga 6)
├── bigbang.png, komponentko.png, mimovrste.png   # slike za pregled rešitev
└── .gitignore
```
