# legal-site — Öffentliches Hosting der Datenschutzerklärung (GitHub Pages)

Dieser Ordner ist eine **fertige, statische Website** mit der Datenschutzerklärung der
Stammtisch-App. Sie ist dafür gedacht, in einem **eigenen, öffentlichen** GitHub-Repo zu
liegen und kostenlos über GitHub Pages ausgeliefert zu werden.

> **Warum ein separates Repo?** GitHub Pages liefert Seiten aus *privaten* Repos nur mit
> einem kostenpflichtigen Plan aus. Das App-Repo bleibt privat — die Rechtstexte kommen in
> ein eigenes, öffentliches Repo (enthält ohnehin nur Inhalte, die öffentlich sein müssen).

GitHub baut die Seite automatisch mit Jekyll (Markdown → HTML). Du musst **nichts lokal
bauen oder installieren**.

## Inhalt

| Datei | Zweck |
|---|---|
| `index.md` | Übersichtsseite mit Link zur Datenschutzerklärung |
| `datenschutz.md` | Die Datenschutzerklärung (Markdown, wird zu `datenschutz.html`) |
| `_config.yml` | Jekyll-Konfiguration (Theme, Sprache) |

## Schritt-für-Schritt: veröffentlichen

1. **Neues öffentliches Repo** auf GitHub anlegen, z. B. `stammtisch-legal`
   (Sichtbarkeit: **Public**).

2. **Diesen Ordner-Inhalt hineinkopieren und pushen.** Im Terminal:
   ```sh
   cd /Users/nickdibello/Desktop/APPS/Stammtisch/legal-site
   git init
   git add .
   git commit -m "Add Stammtisch privacy policy site"
   git branch -M main
   git remote add origin https://github.com/<github-username>/stammtisch-legal.git
   git push -u origin main
   ```
   (`<github-username>` durch deinen GitHub-Namen ersetzen.)

3. **GitHub Pages aktivieren:** im neuen Repo → **Settings → Pages** →
   *Build and deployment* → **Source: Deploy from a branch** → Branch **main** / Ordner
   **/ (root)** → **Save**.

4. Nach ~1 Minute ist die Seite live unter:
   ```
   https://<github-username>.github.io/stammtisch-legal/
   https://<github-username>.github.io/stammtisch-legal/datenschutz.html
   ```
   HTTPS ist automatisch aktiv.

5. **In App Store Connect eintragen:** App → *App-Datenschutz* → *Datenschutzrichtlinien-URL*
   → die `…/datenschutz.html`-URL hinterlegen.

## Aktualisieren

Wenn sich `docs/legal/datenschutz.md` im App-Repo ändert: die Datei hierher kopieren
(Jekyll-Front-Matter oben in `datenschutz.md` behalten) und erneut committen + pushen.
GitHub baut die Seite automatisch neu.

## Optional: eigene Domain

Später kann eine eigene Domain (z. B. eine Unterseite von `ndb-creative.com`) per
**Settings → Pages → Custom domain** davorgeschaltet werden — ohne die App neu einzureichen,
solange die finale URL in App Store Connect aktuell gehalten wird.
