# Ustni trener

Spletna aplikacija (PWA) za ustno učenje predmetov MAT III, KS (Komunikacijski sistemi) in Meritve,
2. letnik FE. Teče v brskalniku **brez Claude računa**; vprašanja, odgovori in ocene so na zasebnem
strežniku StudyLock (glej »Shranjevanje napredka«), sama koda aplikacije je statična.

## Kaj dela

- **Vmesnik**: enak prvotni različici — dnevni cilj, oznaka "za danes/slabe/označene",
  kartice po predmetih, bralni način (preberi izrezek → skrij → vprašanje).
- **Izrezki iz dnevnega PDF-ja**: uvoz prek JSON polja ali `.json` datoteke (Več → Uvoz).
  Struktura vprašanja je ostala enaka kot prej (`id`, `subject`, `pdfRef`, `excerptText`,
  `excerptImageUrl`, `question`, `criteria`, `kind`).
- **Ponavljanje**: isti razmik ponavljanja (spaced repetition) kot prej — 0/1/3/7/16/35 dni,
  glede na oceno in uporabo namiga.
- **Shranjevanje napredka (od 29. 11. 2026)**: vse (vprašanja, poskusi, ocene, urnik ponovitev, dnevni izbor) je na
  zasebnem strežniku (Cloudflare Workers + D1, del StudyLocka). Prijava z geslom StudyLock. Brez povezave se odgovori
  shranijo na napravi in pošljejo, ko je povezava spet na voljo. Telefon, tablica, računalnik in ChatGPT vidijo iste podatke.
- **Dnevni izbor**: začetni zaslon pokaže samo vprašanja, ki jih je za danes določil ChatGPT (MCP `set_daily_plan`,
  sicer samodejno iz objavljenega `daily-cards.json`). Aplikacija te datoteke ne bere sama: vsakih 20 minut jo
  prebere strežnik StudyLock in vprašanja pošlje aplikaciji s sinhronizacijo. Vsa vprašanja: Več → Vsa vprašanja.
- **Odgovor**: z govorom, tipkanjem, pisalom na tabli, fotografijo (Slikaj, do 3 slike) ali prilepljeno sliko.
  Slike se pred pošiljanjem pomanjšajo (širina in višina). Ocena se shrani tudi, če med čakanjem nanjo odpreš
  drugo kartico.
- **Narekovanje**: prek vgrajenega prepoznavanja govora v brskalniku (Web Speech API,
  najbolje deluje v Chrome). Brez Claude računa, a potrebuje dovoljenje za mikrofon in
  (pri Chrome) povezavo z internetom.
- **AI ocenjevanje odgovorov**: ker aplikacija ne teče več znotraj Claude.ai, nima več
  brezplačnega dostopa do modela prek Claude artifact zmogljivosti. Namesto tega v
  **Več → Nastavitve** izbereš ponudnika in vneseš svoj lasten API ključ — aplikacija
  nato kliče ponudnika neposredno iz brskalnika:
  - **Anthropic (Claude)** — ključ na [console.anthropic.com](https://console.anthropic.com/settings/keys).
  - **Google Gemini** — ključ na [aistudio.google.com/apikey](https://aistudio.google.com/apikey)
    (ima brezplačno kvoto).

  Ključ se shrani v zasebne nastavitve na strežniku (ne v ta javni repozitorij), da ga dobijo vse
  tvoje naprave; klic za oceno gre neposredno k izbranemu ponudniku. Model (API ime) je prav tako nastavljiv, če se
  privzeti spremeni ali umakne.
  Brez ključa aplikacija deluje naprej — kartice lahko oceniš ročno z gumbi 1–10
  (shrani se kot lastna ocena), ponavljanje in urnik delujeta enako.
  Gumb **Preizkus AI** (Več → Preizkus AI) preveri, da klic in ocenjevanje delujeta
  za trenutno izbranega ponudnika.

## Struktura

```
index.html              # cela aplikacija (HTML + CSS + JS), brez gradnje/odvisnosti
manifest.webmanifest     # PWA manifest (ime, ikone, standalone način)
sw.js                    # service worker (osnovno predpomnjenje za delo brez interneta)
icons/                   # ikoni za domačo zaslonsko bližnjico
daily-cards.json         # objavljeni dnevni paket vprašanj; bere ga strežnik StudyLock, ne aplikacija
crop.py                  # pomožno orodje: iz PDF-ja izreže slike izrezkov za paket (potrebuje requirements.txt)
```

Ob vsaki spremembi `index.html` dvigni različico predpomnilnika v `sw.js` (`CACHE`), sicer naprave ostanejo na stari.

Ni potrebe po `npm install` ali gradnji — gre za statične datoteke, ki jih lahko odpreš
kar lokalno (`index.html`) ali postrežeš s katerim koli statičnim gostovanjem.

## Namestitev na telefon

Odpri objavljeno povezavo aplikacije v Chrome (Android) ali Safari (iPhone) in izberi
**"Dodaj na začetni zaslon" / "Add to Home Screen"**. Aplikacija se odpre v celozaslonskem
načinu kot prava aplikacija, ikono ima nastavljeno.

## Zasebnost podatkov

Koda aplikacije je javna (GitHub Pages), podatki pa ne: odgovori, ocene in AI ključ so na strežniku in dostopni samo
s prijavo (geslo StudyLock) oziroma ChatGPT-ju prek OAuth. Strežnik, MCP orodja in testi: repozitorij Poni-9/studylock,
`src/ut.js` in `docs/USTNI-TRENER.md`.

`daily-cards.json` mora biti čist JSON (brez besedila pred `{`). Strežnik smeti sicer preskoči, stara različica aplikacije pa ne.
