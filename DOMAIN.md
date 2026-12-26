# Umzug auf bruni-app.de

Alles liegt fertig im Branch `domain`. Live geht es erst, wenn `domain` in `main` übernommen wird.

## Was der Branch ändert
- `CNAME` mit `bruni-app.de`: GitHub Pages liefert die Seite dann unter der Domain aus.
- `datenschutz/index.html`: die Datenschutzerklärung samt Impressum, erreichbar unter `bruni-app.de/datenschutz/`.
- Footer-Links „Impressum“ und „Datenschutz“ zeigen auf `/datenschutz/`.
- `canonical` und `og:url` zeigen auf `https://bruni-app.de/`.

## Reihenfolge
1. Domain `bruni-app.de` kaufen.
2. Beim Anbieter diese DNS-Einträge setzen (vorhandene A-/AAAA-Einträge für `@` vorher löschen):

   | Typ | Name | Wert |
   |---|---|---|
   | A | @ | 185.199.108.153 |
   | A | @ | 185.199.109.153 |
   | A | @ | 185.199.110.153 |
   | A | @ | 185.199.111.153 |
   | AAAA | @ | 2606:50c0:8000::153 |
   | AAAA | @ | 2606:50c0:8001::153 |
   | AAAA | @ | 2606:50c0:8002::153 |
   | AAAA | @ | 2606:50c0:8003::153 |
   | CNAME | www | straussmedien.github.io |

3. Empfohlen: auf GitHub unter Profil › Settings › Pages › „Verified domains“ die Domain bestätigen (TXT-Eintrag, den GitHub anzeigt). So kann niemand sonst die Domain auf GitHub Pages benutzen.
4. Claude Bescheid geben: Branch `domain` wird in `main` übernommen.
5. Repo `bruni-app` › Settings › Pages: warten, bis der DNS-Check grün ist, dann „Enforce HTTPS“ anhaken (das Zertifikat kann bis zu 24 Std. dauern).
6. Play Console › App-Inhalte › Datenschutzerklärung: `https://bruni-app.de/datenschutz/` eintragen. Außerdem im Store-Eintrag die Website `https://bruni-app.de` eintragen.
7. Die alte Seite `straussmedien.github.io/bruni-datenschutz/` bleibt online.

Die App selbst braucht kein Update: Sie zeigt die Datenschutzerklärung eingebaut an, ohne Link.

## Pflege
Ändert sich etwas an der Datenschutzerklärung: `src/data/legal.ts` im App-Repo anpassen, `npx tsx scripts/gen-privacy.ts` ausführen, dann `store/datenschutz.html` in beide Repos kopieren (`bruni-datenschutz/index.html` und `bruni-app/datenschutz/index.html`).
