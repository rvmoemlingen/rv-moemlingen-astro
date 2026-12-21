# RV Einigkeit 04 Mömlingen – Website

Die Website des RV Einigkeit 04 Mömlingen: **https://rvmoemlingen.de/**

Statische Website mit **Astro**, gehostet auf **GitHub Pages**. Änderungen an `main` werden über GitHub Actions automatisch veröffentlicht. Kein eigener Server, keine Datenbank und kein separates CMS nötig.

Repository: https://github.com/rvmoemlingen/rv-moemlingen-astro

## Inhalte pflegen

Du kannst Dateien direkt auf GitHub bearbeiten (Datei öffnen → Stiftsymbol → **Commit changes**) oder lokal mit VS Code. Nach einem Commit auf `main` baut und veröffentlicht GitHub Actions die Website automatisch.

### Nachrichten hinzufügen

Neue Markdown-Datei unter `src/content/news/` erstellen, z. B. `turnierbericht.md`:

```md
---
title: "Turnierbericht"
date: 2027-03-14
category: "Radball"
description: "Kurze Zusammenfassung für die Übersichtsseite."
# image: "/images/news/turnier.jpg"  # optional
draft: false
---

Hier steht der vollständige Artikel. **Markdown** wird unterstützt.
```

- `date`: Datum im Format `JJJJ-MM-TT`.
- `description`: Kurztext für Startseite und Nachrichtenübersicht.
- `image`: optional; Bild zuvor in `public/images/news/` ablegen. Pfad bei Nutzung einer Repository-Unteradresse ggf. über die Astro-Basispfad-Konfiguration prüfen.
- `draft: true`: Artikel bleibt unveröffentlicht.
- Veröffentlichte Artikel erhalten eine Detailseite unter `/aktuelles/<dateiname>/` (ohne `.md`). Deshalb Dateinamen kurz, eindeutig und möglichst ohne Umlaute wählen. Umbenennen ändert die URL.
- Die neuesten drei veröffentlichten Nachrichten erscheinen auf der Startseite.

### Termine hinzufügen

Neue Markdown-Datei unter `src/content/events/` erstellen, z. B. `heimspieltag.md`:

```md
---
title: "Radball-Heimspieltag"
date: 2027-04-18
time: "10:00"
location: "Ludwig-Ritter-Halle, Mömlingen"
description: "Heimspieltag unserer Mannschaften."
featured: false
draft: false
---

Optionale zusätzliche Informationen zum Termin.
```

- `date` ist erforderlich; `time` und `location` sind optional.
- `description` ist erforderlich.
- `draft: true` blendet den Termin aus.
- `featured` wird derzeit im Datenschema geführt, aber nicht besonders dargestellt.
- Die nächsten drei Termine erscheinen auf der Startseite; alle kommenden Termine auf `/aktuelles/`. Vergangene Termine erscheinen dort im aufklappbaren Archiv.
- **Wichtig:** Die Einteilung in kommende/vergangene Termine erfolgt beim Build, nicht live im Browser. Der geplante tägliche GitHub-Actions-Build aktualisiert sie; geplante Läufe können sich verzögern. Bei Bedarf Workflow manuell starten.

**Beispiele:** `src/content/news/willkommen.md` und `src/content/events/test-heimspieltag.md` sind als `draft: true` markiert. Nicht als echte Meldungen veröffentlichen.

### PDFs bereitstellen

PDF in `public/downloads/` kopieren, z. B. `Vereinsbeitritt.pdf`, und committen. Die Komponente `src/components/Downloads.astro` erzeugt die Downloadliste auf der Vereinsseite automatisch aus den dort vorhandenen PDF-Dateien.

- Verständliche Dateinamen verwenden; Bindestriche und Unterstriche werden in der Anzeige zu Leerzeichen.
- Beim Ersetzen einer Datei möglichst denselben Namen beibehalten, damit bestehende Links weiter funktionieren.
- **Nur öffentlich freigegebene Dokumente** dort ablegen. Keine personenbezogenen Formulare mit ausgefüllten Daten, Zugangsdaten oder AV-Verträge veröffentlichen.

### Bestehende Seiten bearbeiten

| Bereich | Datei |
|---|---|
| Startseite | `src/pages/index.astro` |
| Radball / Trainingszeiten | `src/pages/Radball/index.astro` |
| Verein / Geschichte | `src/pages/Verein/index.astro` |
| Aktuelles & Termine | `src/pages/aktuelles/index.astro` |
| Nachrichten-Detailseite | `src/pages/aktuelles/[id].astro` |
| Kontakt | `src/pages/Kontakt/index.astro` |
| Impressum | `src/pages/impressum/index.astro` |
| Datenschutz | `src/pages/datenschutz/index.astro` |
| Header, Footer, Seitentitel | `src/layouts/MainLayout.astro` |
| Farben, Abstände, Design | `src/styles/global.css` |
| Downloadliste | `src/components/Downloads.astro` |
| Datenfelder für News/Termine | `src/content.config.ts` |

Die Trainingszeiten und Vereinsangaben bei Änderungen aktuell halten. Impressum und Datenschutz bei Anbieter-, Adress- oder E-Mail-Änderungen prüfen.

## Lokal entwickeln (WSL + VS Code)

```bash
cd ~/projects/rv-moemlingen
npm ci
npm run dev
```

Bei eigener Domain und `base: "/"` ist die lokale Vorschau normalerweise unter `http://localhost:4321/` erreichbar.

Vor dem Veröffentlichen:

```bash
npm run build
git status --short
git add -A
git commit -m "Update website content"
git push origin main
```

`npm ci` ist nach einem frischen Checkout oder Änderungen am Lockfile nötig, nicht bei jeder Inhaltsänderung. Keine globalen Astro-Pakete nötig. Die Node-Version sollte mit der für das Projekt unterstützten Astro-Version kompatibel sein.

## Deployment und Domain

- Workflow: `.github/workflows/deploy.yml`
- Repository: https://github.com/rvmoemlingen/rv-moemlingen-astro
- Status: GitHub → Repository → **Actions** → letzter Lauf von **Deploy Astro to GitHub Pages**.
- GitHub Pages: **Settings → Pages**; Custom Domain `rvmoemlingen.de`, HTTPS aktiviert.
- Astro-Konfiguration: `astro.config.mjs` mit `site: "https://rvmoemlingen.de"` und `base: "/"`.
- `src/utils/paths.ts` stellt interne Links passend zum konfigurierten Basispfad zusammen.
- Der Hero-Hintergrund liegt in `public/images/hero-radball.webp`; `MainLayout.astro` setzt dessen URL zentral über die CSS-Variable `--hero-image`.
- Die DNS-Verwaltung liegt bei INWX. **DNS-Einträge nicht für normale Inhaltsupdates ändern.**
- Das alte Repository `rvmoemlingen/rvmoemlingen.github.io` zunächst als Rückfalloption behalten. Ein älterer Git-Tag `pre-domain-migration` sichert den Stand vor dem Domainwechsel, ist aber **kein** vollständiger Rollback der Domainzuordnung.

## Kontaktformular

- Kontaktformular auf `/Kontakt/` sendet an **form.taxi** (`https://form.taxi/s/cxcmwjnr`).
- Empfänger, Spam-Schutz und erlaubte Domain `rvmoemlingen.de` werden im Form.taxi-Konto gepflegt.
- Bei einem Domainwechsel die Domainfreigabe und eine echte Testnachricht prüfen.
- Form.taxi-AV-Vertrag gehört in die **nicht öffentlichen** Vereinsunterlagen, nicht ins Repository.
- Aktuelle öffentliche E-Mail-Adresse: `rvmoemlingen@gmail.com`. Bei Umstellung auf eine Adresse mit eigener Domain Impressum, Datenschutz und Form.taxi-Empfänger aktualisieren.

## Wichtige Hinweise

- Das Repository und die Website sind öffentlich. Vor jedem Push prüfen, ob neue Dateien öffentlich sein dürfen.
- Keine Passwörter, API-Schlüssel oder privaten Unterlagen committen.
- Rechtliche Texte sind an die Website angepasst, sollten bei Änderungen der Datenverarbeitung erneut geprüft werden.
- Für ein neues Vereinslogo oder offizielle Farben müssen hauptsächlich `public/favicon.*`, `MainLayout.astro` und `src/styles/global.css` angepasst werden.
- Die alte React-Anwendung wird für den Betrieb der Astro-Website nicht benötigt.
