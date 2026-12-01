# Psicoterapia Lidia Simonetta Biacchi — sito web

Sito vetrina per la Dott.ssa Lidia Simonetta Biacchi, psicoterapeuta a
orientamento sistemico-relazionale (studio a Monza, MB).

## Stack tecnico

Sito statico puro: HTML + CSS + JS vanilla, **nessuna build, nessuna
dipendenza npm**. Si pubblica così com'è su qualsiasi hosting statico
(GitHub Pages, Netlify, Cloudflare Pages, ecc.).

Per vedere il sito in locale basta apririe `index.html` nel browser, oppure:

```bash
python3 -m http.server 8000
```

## Struttura

```
index.html              → homepage in italiano (lingua principale)
en/index.html           → homepage in inglese (stessa struttura, contenuti tradotti)
informazioni-legali.html → pagina con i dati legali/professionali completi (IT)
en/legal-notice.html     → equivalente in inglese della pagina legale
assets/css/style.css    → unico foglio di stile, condiviso da tutte le pagine
assets/css/fonts.css    → @font-face dei font self-hosted
assets/fonts/           → file .woff2 di Fraunces e Mulish (subset latin/latin-ext)
assets/js/main.js       → menu mobile, animazioni di apparizione, anno footer,
                          banner cookie e caricamento della mappa con consenso
assets/img/             → icone e illustrazioni SVG (vedi sotto)
CNAME                   → dominio personalizzato di GitHub Pages
                          (lidiasimonettapsicoterapeuta.it, DNS gestito su Aruba)
```

Le due pagine (`index.html` e `en/index.html`) hanno **la stessa struttura
e gli stessi id di sezione** (`#about`, `#services`, `#how-it-works`,
`#safe-space`, `#location`, `#contact`). Se modifichi una sezione in una
lingua, replica la modifica (struttura/stile, non necessariamente il testo)
nell'altra pagina.

## Design system (in `assets/css/style.css`, sezione `:root`)

Palette calda e accogliente:

- `--cream` / `--cream-soft` — sfondi
- `--terracotta` / `--terracotta-dark` — colore primario (CTA, link, accenti)
- `--sage` / `--sage-light` — colore secondario
- `--brown` / `--brown-light` — testo
- `--gold` — accenti decorativi

Tipografia: **Fraunces** (titoli, serif caldo) + **Mulish** (testo, sans
pulito), **ospitati sul sito** (`assets/fonts/` + `assets/css/fonts.css`),
non caricati da Google Fonts: così l'IP dei visitatori non viene trasmesso a
Google (GDPR). Non reintrodurre link a `fonts.googleapis.com`.

## Foto reali

La sezione "Chi sono" (hero/about) usa il ritratto reale di Lidia
(`assets/img/ritratto-lidia.jpg`), mostrato con `<img class="photo" ...>`
(la classe `.photo` applica angoli arrotondati, ombra e `object-fit: cover`
in un riquadro 4:5 coerenti col design).

L'hero usa una foto di Lidia nel suo studio
(`assets/img/hero-lidia-studio.jpg`), un ritaglio ~600:520 della panoramica
`assets/img/foto_lidia_office.png` (file sorgente, non referenziato dalle
pagine). Se rigeneri il ritaglio, mantieni proporzioni simili: l'immagine
è mostrata dentro `.hero-art` sopra il "blob" decorativo.

La sezione "Dove sono" (studio) usa ancora la mappa come unico elemento
visivo. Per aggiungere foto dello studio:

1. Aggiungi il file in `assets/img/` (consigliato: `studio-1.jpg`,
   `studio-2.jpg` — foto dello studio, 1200×900px).
2. Usa `.photo-placeholder` (in `style.css`) come riferimento per il
   markup di un riquadro foto, oppure direttamente `<img src="assets/img/studio-1.jpg"
   alt="..." class="photo">`.
3. Ripeti la modifica in entrambe le pagine (IT e EN), aggiornando l'`alt`
   nella lingua corretta.

## Immagine di anteprima social (Open Graph)

`assets/img/og-image.jpg` (1200×630px) è l'immagine usata per le anteprime
quando il link viene condiviso (WhatsApp, Facebook, ecc.), referenziata nei
tag `og:image` / `twitter:image` di entrambe le pagine con URL assoluto
`https://lidiasimonettapsicoterapeuta.it/assets/img/og-image.jpg` (senza
parametro di versione). Se il sito viene pubblicato su un altro domino,
aggiorna questi URL assoluti (tag `og:url`, `og:image`, `twitter:image`) in
entrambe le pagine.

Quando sostituisci `og-image.jpg` dopo che il sito è già stato condiviso,
aggiungi (o incrementa) un parametro `?v=N` negli URL `og:image` /
`twitter:image` di entrambe le pagine: WhatsApp e Facebook mettono in cache
l'anteprima per URL, quindi senza un URL nuovo continuano a mostrare
l'immagine vecchia.

## SEO

- `robots.txt` e `sitemap.xml` nella root (URL assoluti sul dominio). La
  sitemap elenca solo le due homepage (le pagine legali sono `noindex`).
  Se aggiungi una pagina indicizzabile, aggiungila alla sitemap.
- Nelle homepage: `<link rel="canonical">` e `hreflang` (`it`, `en`,
  `x-default`) con URL **assoluti** (`/` e `/en/`), più un blocco JSON-LD
  `MedicalBusiness` con nome, indirizzo, telefono e P.IVA: se cambiano i
  dati di contatto, aggiorna anche questo blocco in entrambe le pagine.
- Search Console e Google Business Profile vanno gestiti da Lidia (fuori dal
  codice).

## Icone/illustrazioni SVG

In `assets/img/`: icone lineari nei colori della palette (cuore, persone,
famiglia, valigetta, scudo, foglia). Sono file SVG
statici con colori hardcoded coerenti con la palette — se cambi la palette
in CSS, aggiorna anche i colori `fill`/`stroke` in questi SVG.

## Dati di contatto (fonte di verità)

- Nome: Dott.ssa Lidia Simonetta Biacchi
- Telefono / WhatsApp: +39 338 119 4532
- Email: lalidiasimonetta@hotmail.com
- Indirizzo studio: Via Gaetano Casati, 7/A, 20900 Monza (MB), Italia
- Partita IVA: 04301050136
- Iscrizione Albo degli Psicologi della Lombardia: n. 5070 del 02/03/1999

Se questi dati cambiano, aggiornali in **tutte** le pagine (header
contatti, sezione `#contact`, footer, link mappa/WhatsApp, e la pagina
delle informazioni legali).

## Informazioni legali (Partita IVA / Albo)

Per i professionisti italiani con sito web, la normativa (art. 35, comma 1
del DPR n. 633/1972) richiede che la Partita IVA sia indicata nella
**home page** del sito, non solo in una sottopagina. Per questo:

- Footer di `index.html` / `en/index.html`: contiene già P.IVA e numero di
  iscrizione all'Albo (sia nella colonna "Informazioni legali" del
  `footer-grid`, sia nella riga di copyright in `footer-bottom`).
- `informazioni-legali.html` (IT) e `en/legal-notice.html` (EN): pagine di
  riepilogo con tutti i dati legali/professionali (titolare, iscrizione
  Albo, P.IVA, sede, contatti). Sono pagine satellite (non hanno gli `id`
  di sezione della homepage); i link di navigazione puntano alle ancore
  della homepage (es. `index.html#about`).

Se cambia il numero di iscrizione all'Albo o la P.IVA, aggiorna tutti e
quattro i file: `index.html`, `en/index.html`, `informazioni-legali.html`,
`en/legal-notice.html`.

## Cookie e privacy (GDPR)

Il sito non usa cookie di profilazione né analytics. L'unico contenuto di
terze parti è la mappa di Google Maps nella sezione `#location`, che viene
caricata **solo dopo il consenso**:

- Nelle homepage la mappa è un segnaposto
  `<div class="map-frame map-consent" data-map-src="..." data-map-title="...">`
  con il pulsante "Carica la mappa" e un link esterno a Google Maps; `main.js`
  sostituisce il segnaposto con l'`<iframe>` solo dopo il consenso.
- Tutte e quattro le pagine hanno il banner (`[data-cookie-banner]`, prima
  dello script) con "Rifiuta" / "Accetta" e, nel footer, il pulsante
  "Preferenze cookie" (`[data-cookie-settings]`) per cambiare la scelta.
- La scelta è salvata in `localStorage` (chiave `cookie-consent`, valori
  `accepted` / `rejected`).
- L'informativa è nella sezione `#cookie` di `informazioni-legali.html` e
  `en/legal-notice.html`.

Se aggiungi altri servizi esterni (video, analytics, widget), vanno
bloccati allo stesso modo fino al consenso e descritti nell'informativa.

## Note di contenuto

- Tono: caldo, accogliente, rassicurante, professionale — mai clinico o
  freddo.
- La sezione "Uno spazio sicuro" richiama la riservatezza e il segreto
  professionale: è la sezione "trust & safety" del sito, da non rimuovere.
- Nessun modulo di contatto con backend: i contatti avvengono via
  telefono, WhatsApp ed email (link diretti `tel:`, `https://wa.me/...`,
  `mailto:`).
