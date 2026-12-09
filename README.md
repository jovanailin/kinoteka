# Kinoteka · repertoar

Pregledniji prikaz [mesečnog programa Jugoslovenske kinoteke](https://www.kinoteka.org.rs/repertoar-programi/):
kalendar, IMDb posteri i ocene, pretraga, latinica/ćirilica i email obaveštenje kad se traženi film pojavi
na repertoaru. Sve radi besplatno, bez servera i API ključeva.

## Kako radi

- **Scraper** (`scraper/update.py`) radi kroz GitHub Actions svaka 3 sata: nalazi najnoviji mesečni PDF,
  preuzima ga, parsira, dodaje IMDb podatke i upisuje `site/data/*.json`. Stari meseci ostaju u arhivi.
- **Parser** (`scraper/kinoteka_pdf.py`) čita PDF red po red: salu, dan, ciklus, termin
  (`16.00 НАСЛОВ (ЗЕМЉА, ГОДИНА)`), originalni naslov, uloge/režiju i napomene. Spaja prelomljene redove
  i ispravlja očiglednu grešku u datumu pomoću dana u nedelji.
- **IMDb** (`scraper/imdb.py`): pretraga preko javnog IMDb autocomplete-a (originalni naslov + godina),
  kandidat se bira po godini, sličnosti naslova i poklapanju glumaca iz PDF-a. Ocene dolaze iz zvaničnog
  IMDb dataseta. Pronađe ~90% filmova. Pogrešno poklapanje se ispravlja u
  [`scraper/imdb_overrides.json`](scraper/imdb_overrides.json): `"НАСЛОВ ИЗ PDF-а": "tt1234567"` (ili `null`).
- **Obaveštenja** (`apps-script/Code.gs`, Google Apps Script): prijave se čuvaju u Google tabeli, provera
  ide jednom na sat. Film se traži po srpskom, originalnom ili IMDb naslovu, bez obzira na pismo i
  dijakritike, uz toleranciju na greške u kucanju. Za svaku projekciju stiže najviše jedan email.
- **Sajt** (`site/`) je statična stranica na GitHub Pages (HTML/CSS/JS, bez build koraka).

## Pokretanje

**GitHub Pages.** U repozitorijumu: **Settings → Pages → Source: GitHub Actions**. Workflow „Ažuriranje
programa” objavljuje sajt na `https://<korisnik>.github.io/<ime-repozitorijuma>/`. Ručno pokretanje:
**Actions → Ažuriranje programa → Run workflow**. Ako parser ne prepozna novi PDF, Action se završi
greškom, a sajt i dalje prikazuje poslednji ispravan program.

**Email obaveštenja.**

1. Nova Google tabela → **Extensions → Apps Script**, nalepi [`apps-script/Code.gs`](apps-script/Code.gs)
   i u `SITE_URL` upiši adresu sajta.
2. Pokreni funkciju **`setup`**: napravi list „Pretplate” i zakaže proveru svakog sata.
3. **Deploy → New deployment → Web app** (*Execute as:* Me, *Who has access:* Anyone).
4. Web app URL (završava se sa `/exec`) upiši kao `notifyUrl` u [`site/config.js`](site/config.js) i pošalji izmenu.

Posle izmene `Code.gs`: **Deploy → Manage deployments → Version: New version** (URL ostaje isti).
Ako emailovi idu u spam: **Report not spam** i Gmail filter **Never send it to Spam** za adresu pošiljaoca.

**Lokalno.**

```sh
python3 -m venv .venv && .venv/bin/pip install -r scraper/requirements.txt
.venv/bin/python scraper/update.py                 # isto što radi GitHub Action
.venv/bin/python scraper/update.py --pdf URL.pdf   # uvoz konkretnog (npr. starijeg) PDF-a
python3 -m http.server -d site 8000                # pregled na http://localhost:8000
```

## Struktura

```
.github/workflows/update.yml   scraper svaka 3 sata i objava sajta
scraper/                       update.py, kinoteka_pdf.py (parser), imdb.py, imdb_overrides.json
  cache/                       keš IMDb podataka i stanje poslednjeg preuzimanja
apps-script/Code.gs            prijave i slanje emailova
site/                          index.html, app.js, style.css, config.js
  data/                        generisani JSON: programi po mesecima i projekcije
```

## Podaci

Program © Jugoslovenska kinoteka; posteri i ocene © IMDb, koriste se za ličnu i nekomercijalnu upotrebu.
Ovo je nezvaničan prikaz i nije povezan sa Jugoslovenskom kinotekom.
