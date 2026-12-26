# AGENTS.md — OpenCurve.info

Instructies voor coding agents die aan deze repository werken.

**Dit bestand is de single point of truth voor dit project.** De
Vibe-desktopapp en de VS Code-extensie lezen het allebei automatisch.
Wie via één van beide omgevingen wijzigingen aanbrengt, werkt dit bestand
bij, zodat de andere omgeving op de hoogte is zonder dat de gebruiker dat
in iedere prompt hoeft over te brengen. Werkwijze: pull en lees het bestand
opnieuw vóór je het aanpast (om elkaar niet te overschrijven), en werk het
bij na het afronden van eigen wijzigingen (wat is gedaan, nieuwe stand,
open punten).

Afkortingen van de gebruiker: **VE** = de Vibe-extensie in VS Code,
**VD** = de Vibe-desktopapp.

## Wat dit project is

opencurve.info is een blog over wiskunde en natuurkunde ("A bit of maths and
physics for everyone"), gebouwd met **Quarto** (statische sitegenerator) en
gehost via **GitHub Pages** op het custom domein opencurve.info. De artikelen
zijn in het Engels; de repository is van de auteur (kjrunia).

## Repository-structuur

- `_quarto.yml` — projectconfiguratie: website-type, output-dir `_site/`,
  navbar, theme (cosmo + brand), `styles.css`, MathJax, lightbox en
  `site-url: https://opencurve.info` (nodig zodat Quarto `sitemap.xml` en
  `robots.txt` genereert). Bevat ook het taalwisselaar-script
  (`include-after-body`, zie "Nederlandstalige sectie").
- `slug-map.json` — koppeling tussen NL- en EN-URL's voor de taalwisselaar
  in de navbar (zie "Nederlandstalige sectie").
- `flags/` — SVG-vlaggen voor de taalwisselaar (`nl.svg`, `gb.svg`; van
  Wikimedia Commons, public domain), getoond als `<img class="nav-flag">`
  in de navbar; styling in `styles.css`. Beide bestanden staan op hetzelfde
  3:2-canvas (900×600): `nl.svg` is van nature 3:2, `gb.svg` is via een
  geneste `<svg>` gecentreerd op een 3:2-canvas gezet (ontwerp ongemoeid,
  geen vervorming; de overflow van het kruis wordt door de geneste svg
  afgekapt). Grootte: `.nav-flag` in em-eenheden (nu `height: 0.8em`), zodat
  de vlag meeschaalt met de navbar-tekst.
- `index.qmd` — landingspagina met één **featured article** bovenaan en
  daaronder een grid-listing van alle artikelen.
- `physics.qmd`, `mathematics.qmd` — categoriepagina's met listings.
- `posts/<slug>/index.qmd` — één map per artikel, met YAML-frontmatter:
  `title`, `description`, `date`, `categories`, `lang`, `draft`, `aliases`
  (redirects) en optioneel `image:` (thumbnail voor listings). De
  afbeeldingen van een artikel staan in dezelfde map.
- `nl/` — Nederlandstalige sectie (zie "Nederlandstalige sectie" hieronder).
- `author-sidebar.qmd` — auteurssidebar die in artikelen wordt geïnclude.
- `styles.css` — eigen styles, o.a. de `.featured-story` styles voor de
  feature-block op de landingspagina.

## Nederlandstalige sectie (nl/)

Stand: 26 december 2026 — **gepubliceerd** op https://opencurve.info
(main `a08c98d`, gh-pages `49e8316`).

### Doel en aanpak

Een Nederlandse versie van de artikelen naast de bestaande Engelstalige
site, zonder illustraties en andere bestanden te dupliceren. De Nederlandse
inhoud krijgt de URL-structuur `/nl/...`, gespiegeld aan de Engelse posts
onder `/posts/...`.

Quarto heeft geen ingebouwde "vertaalknop": UI-labels zijn wel te vertalen,
maar de artikelen zelf bestaan als aparte `.qmd`-bestanden. Daarom is gekozen
voor een aparte NL-sectie in de map `nl/`, met per artikel een eigen submap.

**Slugs**: Engelse pagina's houden Engelse slugs; Nederlandse pagina's
krijgen Nederlandstalige slugs die de werkelijke titel zo goed mogelijk
representeren (kleine letters, woorden gescheiden door koppeltekens). De
URL's zijn dus niet gespiegeld maar taal-eigen:

```
nl/zwarte-gaten-als-een-verhaaltje-voor-het-slapengaan/   (NL)
posts/black-holes-as-a-bedtime-story/                     (EN)
```

De koppeling tussen NL- en EN-tegenhangers loopt via **`slug-map.json`** in
de projectroot (beide richtingen, genormaliseerde paden met trailing slash).
Het taalwisselaar-script in `_quarto.yml` (`include-after-body`, op alle
pagina's) leest deze map: op NL-pagina's wordt de navbarlink (vlag
`flags/nl.svg` + "NL") een link met vlag `flags/gb.svg` + "EN" naar de
Engelse tegenhanger; op EN-pagina's wijst de NL-link naar de Nederlandse
tegenrehanger. Zonder mapping-entry valt de link terug op de homepage van
de andere taal. Let op: het script zoekt de link op de menutext ("NL"/"EN"
— de `<img>` telt niet mee in `textContent`) en zet bij het wisselen de
volledige `innerHTML` (vlag + label) om; de navbar-HTML in `_quarto.yml`
en het script moeten synchroon blijven.

Illustraties worden niet gekopieerd naar `nl/`, maar blijven uitsluitend in de
map van het Engelse artikel liggen. De NL-versies verwijzen ernaar met een
pad vanaf de site-root (voorloop-schrap):

```markdown
![](/posts/black-holes-as-a-bedtime-story/eso2208-eht-mwh.webp)
```

Deze root-notatie werkt overal op de site, ongeacht hoe diep het NL-bestand
ligt, en is dus robuuster dan relatieve paden met `../`. Quarto kopieert bij
het renderen automatisch elke aangevraagde afbeelding mee naar `_site`.

### Bestanden in de NL-sectie

1. **`nl/_metadata.yml`** met `lang: nl`. Quarto past dit toe op alle pagina's
   in de map `nl/`: het HTML-`lang`-attribuut klopt dan en ingebouwde
   UI-labels verschijnen in het Nederlands.
2. **`nl/index.qmd`** — Nederlandse landingspagina, gebaseerd op de Engelse
   homepage. Dezelfde grid-listing-instellingen, maar met
   `contents: */*.qmd` (relatief aan de map `nl/`; een pad als `nl/*/*.qmd`
   zou vanuit deze map naar `nl/nl/*/*.qmd` wijzen en niets matchen) in
   plaats van `posts/*/*.qmd`, en een Nederlandse welkomsttekst
   ("Welkom bij OpenCurve — Een beetje wiskunde en natuurkunde voor
   iedereen"). Geen `aliases` nodig: de pagina ís al /nl/.
3. **`nl/author-sidebar-nl.qmd`** — Nederlandse vertaling van de auteursbalk,
   via `{{< include /nl/author-sidebar-nl.qmd >}}` in NL-artikelen
   geïnclude. De link in de auteursbalk wijst naar de Nederlandse
   `nl/about.html` (voorheen naar de Engelstalige about-pagina).
4. **`nl/zwarte-gaten-als-een-verhaaltje-voor-het-slapengaan/index.qmd`** — volledige vertaling
   van "Black holes as a bedtime story" (25 december 2026), als proefpost.
   Alle afbeeldingsverwijzingen gebruiken root-paden naar
   `posts/black-holes-as-a-bedtime-story/`. Frontmatter: `lang: nl` en
   categorie `natuurkunde` (zie open punten).

### Vertaalde artikelen (NL-sectie, nieuwste eerst)

| NL-slug (`nl/<slug>/`) | EN-slug (`posts/<slug>/`) | Datum |
|---|---|---|
| zwarte-gaten-als-een-verhaaltje-voor-het-slapengaan | black-holes-as-a-bedtime-story | 2026-12-25 |
| gravity-assist-de-slinger-rond-een-planeet | gravity-assist | 2021-12-26 |
| waarom-is-glas-transparant | why-is-glass-transparent | 2020-09-22 |
| de-kopenhaagse-interpretatie | the-copenhagen-interpretation | 2020-07-25 |
| ruimten-en-dimensies | spaces-and-dimensions | 2020-07-18 |
| kwantummechanica-in-tien-ideeen-voor-mensen-onderweg | quantum-mechanics-in-ten-ideas-for-people-on-the-move | 2020-07-12 |
| complexe-getallen-een-introductie | complex-numbers-an-introduction | 2020-07-05 |
| het-onzekerheidsprincipe-van-heisenberg | heisenbergs-uncertainty-principle | 2020-06-27 |
| kwantumverstrengeling-de-epr-paradox-en-de-stelling-van-bell | quantum-entanglement-the-epr-paradox-and-bells-theorem | 2020-06-10 |
| kwantumverstrengeling-niet-lokaliteit-en-de-toestand-van-een-tweedeeltjessysteem | quantum-entanglement-non-locality-and-the-state-of-a-two-particle-system | 2020-05-24 |
| laboratoriumcentrifuges-en-priemgetallen | lab-centrifuges-and-prime-numbers | 2020-05-07 |
| het-dubbelspleetexperiment | the-double-slit-experiment | 2020-05-02 |
| het-vermoeden-van-collatz | the-collatz-conjecture | 2020-04-27 |
| dit-is-geen-atoom | this-is-not-an-atom | 2020-02-20 |
| bewijs-dat-wortel-2-irrationaal-is | proof-that-the-square-root-of-2-is-irrational | 2019-09-14 |
| de-betekenis-van-e-mc2 | the-meaning-of-e-mc2 | 2019-09-06 |
| regenbogen-de-band-van-alexander | rainbows-alexanders-band | 2019-08-13 |
| een-radioactief-rokend-pistool | a-radioactive-smoking-gun | 2019-08-09 |
| even-een-minuutje-hoe-werken-gepolariseerde-zonnebrillen | how-do-polarised-sunglasses-work | 2019-08-02 |
| is-straling-van-magnetrons-schadelijk-voor-de-gezondheid | is-microwave-oven-radiation-unhealthy | 2019-07-07 |
| waarom-veroorzaken-glas-en-vloeistoffen-lichtbreking | why-exactly-do-glass-and-liquids-refract-light | 2019-06-30 |
| de-normaalkracht-bij-een-versnelde-rotatie-in-een-vlak-met-polaire-coordinaten | finding-the-normal-force-in-planar-non-uniform-circular-motion-using-polar-coordinates | 2019-06-28 |
| waarom-droogt-natte-kleding | why-do-wet-clothes-dry | 2019-06-20 |
| de-afleiding-van-het-volume-van-een-bol-met-gebruikmaking-van-bolcoordinaten | deriving-the-volume-of-the-inside-of-a-sphere-using-spherical-coordinates | 2019-05-30 |
| eenvoudige-probleemstellingen-over-relativistische-energie-en-impuls | simple-problems-on-relativistic-energy-and-momentum | 2019-03-28 |
| maar-even-tussendoor-hoe-groot-is-het-universum | how-big-is-the-universe | 2019-03-23 |
| happy-birthday-mr-einstein-happy-pi-day-to-you | happy-birthday-dear-albert-happy-pi-day-to-you | 2019-03-14 |
| de-formule-waar-albert-einstein-de-nobelprijs-mee-won | the-formula-that-got-albert-einstein-the-nobel-prize | 2019-03-10 |
| maar-even-tussendoor-waarom-zinken-grote-zware-schepen-niet | why-do-large-and-heavy-ships-not-sink | 2019-03-05 |
| spiegeltje-spiegeltje-hoe-zit-dat-met-je-spiegelschrift | mirror-mirror-whats-up-with-the-mirror-writing | 2019-03-03 |
| waarom-heeft-jouw-koffie-geen-getij | why-your-coffee-does-not-have-tides | 2019-03-02 |
| min-en-min-en-min-keer-min | minus-minus-and-negative-times-negative | 2019-02-25 |
| energie-is-niet-fundamenteel-en-niet-behouden | energy-is-neither-fundamental-nor-conserved | 2019-02-02 |

Alle paren staan ook in `slug-map.json` (beide richtingen). Let op: de
NL-slug van de Kopenhaagse post was al als `/nl/`-alias op de Engelse post
gebruikt; die aliases zijn uit de frontmatter van de Engelse post
verwijderd en de echte NL-pagina claimt die URL's nu. Inmiddels gold hetzelfde voor álle NL-posts die een bestaande `/nl/`-alias-slug hergebruiken (bewijs-dat-wortel-2-irrationaal-is t/m happy-birthday-mr-einstein-happy-pi-day-to-you); bij elk van die artikelen zijn de `/nl/`-aliases uit de Engelse frontmatter verwijderd.

**Status (26-12-2026): ALLE artikelen zijn vertaald én gepubliceerd.**
Alle 40 NL-posts bestaan; `slug-map.json` bevat 44 paren / 88 entries
(40 artikelen + homepages + about + 2 categoriepagina's, beide richtingen). Let op: de
EN-bron `posts/the-formula-that-got-albert-einstein-the-nobel-prize/`
heeft een `index.md` (gewone Markdown) in plaats van `index.qmd`; Quarto
rendert die EN-post dus niet op de site. De NL-versie is een gewone
`index.qmd` en rendert wél. Als de EN-post ook gepubliceerd moet worden,
moet `index.md` naar `index.qmd` worden hernoemd (en de relatieve
afbeeldingspaden gecontroleerd).

**Update (26-12-2026, later):** op verzoek van de gebruiker is
`index.md` daadwerkelijk hernoemd naar `index.qmd` (relatieve
afbeeldingspaden in de EN-post zijn geldig en laten we staan, want binnen
dezelfde map). Aan zowel de EN- als de NL-frontmatter is een expliciet
`image:`-veld toegevoegd (de eerste afbeelding is een raw HTML `<img>`).
### Gewijzigde bestanden voor de NL-sectie

5. **`_quarto.yml`** — in de navbar toegevoegd (rechts, vóór het
   zoek-icoon): een taalwisselaar-link naar `/nl/index.html` met SVG-vlag
   (`flags/nl.svg` + "NL"; op NL-pagina's zet het script `flags/gb.svg` +
   "EN" via `innerHTML`). Styling: `.nav-flag` in `styles.css`; de map
   `flags/` staat in `resources`.
6. **`index.qmd` (Engelse homepage)** — de aliases `/nl/`, `/nl/index.html`
   en `/nl/posts/` zijn verwijderd. Reden: een alias mag niet dezelfde URL
   claimen als een echte pagina; zodra `nl/index.qmd` bestaat zou dat
   botsen. De aliases `/en/`, `/en/index.html` en `/en/posts/` zijn
   gehandhaafd.
7. **`nl/wiskunde.qmd` en `nl/natuurkunde.qmd`** (nieuw, 26-12-2026) —
   Nederlandse categoriepagina's (`/nl/wiskunde.html`, `/nl/natuurkunde.html`)
   met listings die filteren op `wiskunde` resp. `natuurkunde` (spiegelen
   `mathematics.qmd`/`physics.qmd`).
8. **`_quarto.yml`** (script uitgebreid, 26-12-2026) — op NL-pagina's worden
   de vier linker navbar-items vertaald én omgeleid via de `NL_NAV`-tabel in
   het script: Articles → Artikelen (`/nl/`), Mathematics → Wiskunde
   (`/nl/wiskunde.html`), Physics → Natuurkunde (`/nl/natuurkunde.html`),
   About / Privacy Policy → Over mij / privacyverklaring (`/nl/about.html`).
   De vier categorie-paren zijn ook aan `slug-map.json` toegevoegd (keys met
   slash, waarden zonder) voor hreflang en de taalwisselaar.

### Werkwijze bij nieuwe NL-artikelen

Er bestaat een Vibe-skill `opencurve-nl-vertaalwerk` die deze volledige
werkflow vastlegt (volgorde op datum, slug-keuze, root-paden, slug-map,
AGENTS.md-bijwerking, niet stoppen voor bevestiging). Gebruik die bij
verzoek tot vertaalwerk of het voortzetten van de vertaalslag.

De afspraak is: schrijf de Engelse post, vertaal die direct naar een
Nederlandse post, en publiceer pas als beide versies klaar zijn.

Een nieuw NL-artikel gaat als volgt:

1. Kies een Nederlandstalige slug die de Nederlandse titel zo goed mogelijk
   representeert. Bestaat er al een `/nl/<slug>/`-alias op de Engelse post
   (redirect naar het Engelse artikel)? Hergebruik die slug dan en
   verwijder de alias uit de frontmatter van de Engelse post — anders
   claimen twee pagina's dezelfde URL.
2. Maak `nl/<nederlandse-slug>/index.qmd`.
3. Frontmatter: Nederlandse `title` en `description`, dezelfde `date` als de
   Engelse versie, `lang: nl`, en de passende categorie.
4. Include de NL-auteursbalk: `{{< include /nl/author-sidebar-nl.qmd >}}`.
5. Verwijs naar afbeeldingen met root-paden naar de Engelse postmap.
6. Voeg beide richtingen toe aan `slug-map.json` (NL-URL ↔ EN-URL), zodat de
   taalwisselaar in de navbar naar de tegenhanger kan linken.
7. De NL-landingspagina pakt het artikel automatisch op via de listing
   `*/*.qmd`; sortering op `date desc`.

### Open punten / gemaakte keuzes

- **Categorie-taal**: NL-artikelen gebruiken Nederlandse categorieën
  (`natuurkunde`, `wiskunde`). Sinds 26-12-2026 bestaan er NL-categoriepagina's
  (`nl/wiskunde.qmd`, `nl/natuurkunde.qmd`) die daarop filteren; de Engelse
  overzichtspagina's filteren op de Engelse namen. NL-artikelen draaien bewust
  niet mee op de EN-pagina's.
- **Feature-article**: de Engelse homepage sluit "Black holes as a bedtime
  story" uit van het grid (feature-article met `_lead.qmd`). Sinds 26-12-2026
  heeft de NL-index hetzelfde onderscheid: `nl/index.qmd` sluit
  `zwarte-gaten-als-een-verhaaltje-voor-het-slapengaan/**` uit van het
  grid en include `nl/zwarte-gaten-als-een-verhaaltje-voor-het-slapengaan/
  _lead.qmd` (NL-featureblock) boven de kop "Alle artikelen".
- **About-pagina**: Nederlandse about/privacy-pagina bestaat sinds
  26-12-2026: `nl/about.qmd` (URL `/nl/about.html`). De taalwisselaar
  koppelt hem via `slug-map.json` aan de Engelse `/about.html`. Let op bij
  `.html`-pagina's: de **keys** krijgen een trailing slash van `norm()`
  (`/about.html/`, `/nl/about.html/`), maar de **waarden** mogen die slash
  níet hebben (`/about.html`, `/nl/about.html`) — een bestand-URL met
  trailing slash gives een 500. Het script strippt die slash bovendien
  defensief (`cleanTarget`).
- **SEO**: `hreflang` is sinds 26-12-2026 ingesteld via hetzelfde
  `include-after-body`-script in `_quarto.yml` als de taalwisselaar: het
  script haalt `slug-map.json` op en injecteert `<link rel="alternate">
  hreflang>`-tags voor de pagina zelf, de tegenhanger en (op EN-pagina's)
  `x-default`. Opzet is JS-gebaseerd (Google rendert JS); een statische
  post-render-oplossing kan later. De homepage's zijn gekoppeld via de
  keys `"/"` ↔ `"/nl/"` in `slug-map.json`.
- **Vertaling zelf**: de voorbeeldvertaling is een eerste concept in
  sprookjesstijl; toon en terminologie (bijv. "spaghettificatie",
  "gebeurtenishorizon") verdienen een eigen correctieronde.

### Verificatie

Lokaal testen met `quarto preview` in de projectmap. Controleer:
- `/nl/` toont de landingspagina met het artikel in het grid;
- afbeeldingen laden op de NL-artikelpagina;
- de navbar-link "NL" werkt vanaf elke pagina;
- de Engelse homepage rendert nog gewoon (aliases gewijzigd).

## Featured article op de landingspagina

Eén artikel wordt gefeature via een include in `index.qmd`:

    {{< include /posts/<slug>/_lead.qmd >}}

Het betreffende artikel wordt tegelijk uit het grid uitgesloten met
`!posts/<slug>/**` in de listing-`contents`. Het `_lead.qmd`-bestand in de
artikelmap bevat de feature-block (`.featured-story` markup met titel, badge,
beschrijving, publicatiedatum, afbeelding, lead-in en een
"Read full article"-knop). Bij het wisselen van feature: zet de include én de
exclusion in `index.qmd` om en werk de datum in `_lead.qmd` bij. Let op:
het feature-artikel wijkt af per taal, maar de NL-variant
(`nl/index.qmd` + `nl/<slug>/_lead.qmd`) volgt dezelfde stappen.

## Aandachtspunten

- **Afbeeldingspaden gecontroleerd (26-12-2026)**: case-gevoelige check op
  alle mediaverwijzingen in posts/ en nl/. Gevonden en gefixt: (1) EN
  Collatz-post verwees naar `10000-progression-log-reversed.png`, bestand
  is `.PNG` (werkte lokaal op hoofdletter-ongevoelig APFS, maar 404 op
  GitHub Pages); (2) EN `the-meaning-of-e-mc2` verwees naar
  `First-Emc2-perhaps.jpeg`, bestand is `.JPEG` (ook in de NL-post
  gefixt); (3) vier NL-posts (complexe-getallen, dit-is-geen-atoom,
  het-dubbelspleetexperiment, kwantumverstrengeling-niet-lokaliteit)
  verwezen naar `/nl/<nl-slug>/...` voor afbeeldingen die in de EN-map
  liggen, alle 27 refs (incl. één .m4a) herleid naar
  `/posts/<en-slug>/...`. Vals alarm bij unicode-bestandsnamen
  (Göttingen, ceci-n'est) en `%20`-encodings van bestandsnamen met
  spaties: die zijn correct. De map met dubbele punt in de naam is
  inmiddels hernoemd, zie het volgende punt.
- **Dubbele punt uit happy-birthday-mapnaam verwijderd (26-12-2026)**: de
  EN-map heette `posts/happy-birthday-dear-albert-happy-pi-day-to-you:`
  (met dubbele punt, en dus ook de URL); hernoemd naar
  `posts/happy-birthday-dear-albert-happy-pi-day-to-you`. De 6
  afbeeldingsverwijzingen in de NL-post en de twee entries in
  `slug-map.json` zijn meegenomen. De oude URL's (met dubbele punt) zijn
  op verzoek van de gebruiker níet als alias afgedekt.
- **Audio-editie verwijderd uit NL-dubbelspleetpost (26-12-2026)**: de
  callout met de audio-player (`The-double-slit-experiment.m4a`) is uit
  `nl/het-dubbelspleetexperiment/index.qmd` verwijderd; de audio is een
  Engelse voorlezing (stem van KJ) en hoort dus niet op de NL-pagina. De
  EN-post houdt zijn audio-player.
- **Cite-artefacten opgeschoond (26-12-2026)**: kapotte `[cite: x]`-markeerstukken
  zijn verwijderd uit de EN-posts happy-birthday-dear-albert (38×) en
  deriving-the-lorentz-transformations (1×). NL-posts bevatten ze nooit.
- **EN authorsidebar-link gefixt (26-12-2026)**: `author-sidebar.qmd` linkte
  op de auteursnaam naar `/en/about.html` (404); gecorrigeerd naar
  `/about.html`. Let op: de quarto preview-watcher pikt wijzigingen in
  geïncludeerde bestanden (zoals de sidebars) niet automatisch op —
  herstart de preview om zo'n wijziging te zien.
- **About-entries in slug-map.json gefixt (26-12-2026)**: de waarden voor
  de about-pagina's eindigden op `.html/` (trailing slash), waardoor klikken
  op EN/NL bij de about-pagina een 500 gaf (`stat .../about.html/`: not a
  directory). Waarden zijn gecorrigeerd; het script strippt defensief een
  trailing slash na `.html` (`cleanTarget`). Regel: keys krijgen de slash
  van `norm()`, waarden van `.html`-pagina's nooit.
- **Navbar-vertaling zit in het script** (26-12-2026): de `NL_NAV`-tabel in
  `_quarto.yml` zet op NL-pagina's de labels én hrefs van de vier linker
  menu-items om. De EN-labels in de navbar van `_quarto.yml` en de keys van
  `NL_NAV` moeten synchroon blijven.
- **Navbar-afbeeldingen worden ge-overrided door een pré-existente regel**
  (26-12-2026): `styles.css` bevat `nav.navbar img { height: auto !important;
  width: auto !important; max-width: 100% !important; display: block
  !important; margin: 0 !important; }` (bedoeld voor het logo). Die regel
  overridet gewone CSS voor álle navbar-`<img>`'s — zo rendeerde de
  taalwisselaar-vlag groot en gestapeld boven de tekst. Oplossing: `.nav-flag`
  gebruikt hogere specificiteit (`.navbar .nav-link .nav-flag`) plus eigen
  `!important`. Bij nieuwe navbar-afbeeldingen: rekening houden met deze regel.
- Zet bij een artikel een expliciet `image:`-veld in de YAML als de eerste
  afbeelding een raw HTML `<img>` is; Quarto detecteert die niet automatisch
  als listing-thumbnail en pikt dan de afbeelding van een ander artikel.
- `draft: true` in de YAML sluit een artikel uit van de build.
- Bestanden die met `_` beginnen (zoals `_lead.qmd`) negeert Quarto in
  listings.
- `AGENTS.md` is alleen documentatie voor agents; de Quarto-build
  negeert het bestand (het wordt niet gerenderd en niet meegekopieerd
  naar `_site/`).

## Bouwen en deployen

1. Lokaal bouwen: `quarto render` (output in `_site/`).
2. Commit de bronwijzigingen naar de `main` branch en push naar
   `https://github.com/kjrunia/opencurve.info.git`.
3. Deploy: zet de **inhoud van `_site/`** (plus het bestaande
   `.nojekyll`-bestand) op de root van de `gh-pages` branch, commit met als
   bericht "Built site for gh-pages" en push die branch. GitHub Pages
   publiceert daarna automatisch op https://opencurve.info (het CNAME-bestand
   staat in de repo en wordt meegekopieerd naar `_site/`).
