---
name: Go Live Checklist
about: Aufgaben vor dem Launch – den nicht zutreffenden CMS-Abschnitt löschen
labels: go-live
---
## Allgemein

### Funktion

- [ ] Formulare getestet
- [ ] Formularempfänger richtig gesetzt

### Sicherheit

- [ ] Projektspezifisches Admin-Passwort ist gesetzt

### Backend

- [ ] Pflichtfelder sind gesetzt
- [ ] Alle Asset Field Layouts haben ein Feld für einen Alt-Tag

### Redaktion

- [ ] Slugs aller Einträge entsprechen dem Seitennamen
- [ ] Bilder werden angezeigt

### Code Qualität

- [ ] HTML Validierung ist durchgeführt
- [ ] Das HTML ist semantisch korrekt (nav, header, footer, section, article, aside, …)

### Frontend

- [ ] Logo verlinkt auf Startseite

### Seitenqualität

- [ ] Jede Seite hat die korrekte Sprache, zum Beispiel `lang="de-CH"`
- [ ] Jede Seite hat eine Meta Description
- [ ] Jede Seite hat einen sinnvollen Titel als `h1`
- [ ] Alle Bilder haben Alt-Tags
- [ ] Alle Seiten haben sinnvolle und SEO-freundliche URLs

### Social Media und strukturierte Daten

- [ ] Jede Seite hat Open Graph Angaben
- [ ] Jede Seite hat Twitter Cards
- [ ] Strukturierte Daten sind angelegt

### Hosting

- [ ] SSL eingerichtet und 301 redirect von non-SSL auf SSL
- [ ] 301 redirect von www auf non-www
- [ ] HSTS ist aktiviert
- [ ] OSCP-Anheftung ist aktiviert
- [ ] PHP memory limit ist `1024M` oder höher
- [ ] Umgebung ist von dev auf production umgestellt (`.env`)

### SEO

- [ ] Canonical Tags zwischen Sprachen sind angelegt
- [ ] `ddev npm run pagespeed -- production` (mobile und `--desktop`) ohne Warnung, Befunde als Issues angelegt
- [ ] Google Page Speed issues sind umgesetzt
- [ ] Sitemap ist eingerichtet
- [ ] robots.txt ist angelegt

### Sonstiges

- [ ] Favicon ist mit Realfavicon Generator angelegt
- [ ] 404-Seite ist angelegt
- [ ] Sicherheits-Header kommen an: `curl -s -D - -o /dev/null https://domain.tld/` (GET, nicht `-I` – HEAD geht an Blitz vorbei durch PHP)

### Suchmaschinen und Sichtbarkeit

- [ ] Alte Adressen haben neue Seite oder sind redirected
- [ ] Website ist in Google Search Console eingerichtet
- [ ] Sitemap ist in Google Search Console angegeben
- [ ] robots.txt ist in Google Search Console im Status index
- [ ] Google Analytics ist eingerichtet
- [ ] Onlinestatus-Check ist eingerichtet

## Craft CMS

### Erstinbetriebnahme auf staging/production

- [ ] Composer update auf neuste Version
- [ ] Asset Index ist bereinigt
- [ ] Ordner storage auf Hosting gelöscht
- [ ] Caches sind gelöscht
- [ ] Cronjobs sind angelegt

## Kirby CMS

- [ ] Kirby-spezifischer Task
