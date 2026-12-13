# de-vale-innovatic.github.io

Webseite von De Vale Innovatic mit der Datenschutzerklärung für die App „Comic Kitchen“.
Adresse: https://de-vale-innovatic.github.io/

## Woher die Texte kommen

Einzige Quelle für Aufbau und Texte ist das Repository `marcuslabohm-svg/comic-kitchen`,
Datei `docs/Webseite_und_Datenschutz.md` (Entscheidungen ADR 0054 und 0055).
Kurzbeschreibungen der Spielseite: dort `docs/Store_Eintrag.md` §2 und §3.
**Änderungen zuerst dort, dann hier.**

## Aufbau

Gebaut wird von GitHub Pages mit dem eingebauten Jekyll (Settings → Pages: „Deploy from a branch“, `main`, `/ (root)`).
Beim Besucher kommt nur statisches HTML und CSS an: kein JavaScript, keine Cookies, keine fremden Server.

| Datei | Adresse | Inhalt |
|---|---|---|
| `index.html` | `/` | Sprachwahl |
| `<sprache>/index.html` | `/<sprache>/` | Startseite |
| `<sprache>/comic-kitchen/index.html` | `/<sprache>/comic-kitchen/` | Spielseite |
| `<sprache>/comic-kitchen/privacy/index.html` | `/<sprache>/comic-kitchen/privacy/` | Datenschutzerklärung |
| `_layouts/seite.html` | – | gemeinsame Vorlage: Kopf, Sprachleiste, Fußzeile |
| `_data/sprachen.yml` | – | Liste der Sprachen und kurze Beschriftungen |
| `assets/css/stil.css` | – | Aussehen |
| `assets/fonts/` | – | Grandstander Bold und Rammetto One mit OFL-Lizenz, unverändert |
| `assets/img/` | – | App-Symbol und Titelgrafik, verkleinert |

Sprachen: `de`, `en`. Link für die Play Console: https://de-vale-innovatic.github.io/de/comic-kitchen/privacy/

## Neue Sprache hinzufügen

1. Ordner `en/` kopieren, z. B. nach `fr/`.
2. In jeder Datei im Kopf `lang: fr` setzen und die Texte übersetzen (Links auf `/fr/…` anpassen).
3. In `_data/sprachen.yml` einen Eintrag für `fr` ergänzen.

Die Sprachleiste auf allen Seiten bekommt den neuen Knopf dann von selbst.
