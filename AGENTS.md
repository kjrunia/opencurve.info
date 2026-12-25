# AGENTS.md — OpenCurve.info

Instructies voor coding agents die aan deze repository werken.

## Wat dit project is

opencurve.info is een blog over wiskunde en natuurkunde ("A bit of maths and
physics for everyone"), gebouwd met **Quarto** (statische sitegenerator) en
gehost via **GitHub Pages** op het custom domein opencurve.info. De artikelen
zijn in het Engels; de repository is van de auteur (kjrunia).

## Repository-structuur

- `_quarto.yml` — projectconfiguratie: website-type, output-dir `_site/`,
  navbar, theme (cosmo + brand), `styles.css`, MathJax, lightbox en
  `site-url: https://opencurve.info` (nodig zodat Quarto `sitemap.xml` en
  `robots.txt` genereert).
- `index.qmd` — landingspagina met één **featured article** bovenaan en
  daaronder een grid-listing van alle artikelen.
- `physics.qmd`, `mathematics.qmd` — categoriepagina's met listings.
- `posts/<slug>/index.qmd` — één map per artikel, met YAML-frontmatter:
  `title`, `description`, `date`, `categories`, `lang`, `draft`, `aliases`
  (redirects) en optioneel `image:` (thumbnail voor listings). De
  afbeeldingen van een artikel staan in dezelfde map.
- `author-sidebar.qmd` — auteurssidebar die in artikelen wordt geïnclude.
- `styles.css` — eigen styles, o.a. de `.featured-story` styles voor de
  feature-block op de landingspagina.

## Featured article op de landingspagina

Eén artikel wordt gefeature via een include in `index.qmd`:

    {{< include /posts/<slug>/_lead.qmd >}}

Het betreffende artikel wordt tegelijk uit het grid uitgesloten met
`!posts/<slug>/**` in de listing-`contents`. Het `_lead.qmd`-bestand in de
artikelmap bevat de feature-block (`.featured-story` markup met titel, badge,
beschrijving, publicatiedatum, afbeelding, lead-in en een
"Read full article"-knop). Bij het wisselen van feature: zet de include én de
exclusion in `index.qmd` om en werk de datum in `_lead.qmd` bij.

## Aandachtspunten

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
