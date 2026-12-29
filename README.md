# de-vale-innovatic.github.io

Webseite von De Vale Innovatic: je Spiel eine Seite und eine Datenschutzerklärung für alle Spiele.
Adresse: https://de-vale-innovatic.github.io/

Einzige Quelle für Aufbau und Texte ist dieses Repository.

## Aufbau

Gebaut wird von GitHub Pages mit dem eingebauten Jekyll (Settings → Pages: „Deploy from a branch“, `main`, `/ (root)`).
Beim Besucher kommt nur statisches HTML und CSS an: kein JavaScript, keine Cookies, keine fremden Server.

| Datei | Adresse | Inhalt |
|---|---|---|
| `index.html` | `/` | Sprachwahl |
| `<sprache>/index.html` | `/<sprache>/` | Startseite mit einer Kachel je Spiel |
| `<sprache>/<spiel>/index.html` | `/<sprache>/<spiel>/` | Spielseite: nur Name und ein Satz im Kopf der Datei |
| `<sprache>/privacy/index.html` | `/<sprache>/privacy/` | Datenschutzerklärung für alle Spiele |
| `<sprache>/comic-kitchen/privacy/index.html` | `/<sprache>/comic-kitchen/privacy/` | dieselbe Erklärung unter der alten Adresse, die in der Play Console steht |
| `_includes/datenschutz_<sprache>.html` | – | Text der Datenschutzerklärung |
| `_includes/kacheln.html` | – | Kacheln der Startseite |
| `_layouts/seite.html` | – | gemeinsame Vorlage: Kopf, Sprachleiste, Fußzeile |
| `_layouts/spiel.html` | – | Vorlage der Spielseiten |
| `_data/sprachen.yml` | – | Liste der Sprachen und kurze Beschriftungen |
| `_data/spiele.yml` | – | Liste der Spiele |
| `assets/css/stil.css` | – | Aussehen |
| `assets/fonts/` | – | Grandstander Bold und Rammetto One mit OFL-Lizenz, unverändert |
| `assets/img/` | – | je Spiel App-Symbol und Titelgrafik, verkleinert |

Sprachen: `de`, `en`. Link für die Play Console: https://de-vale-innovatic.github.io/de/privacy/

## Neues Spiel hinzufügen

1. In `_data/spiele.yml` einen Eintrag ergänzen. Kachel und Name in der Datenschutzerklärung entstehen daraus.
2. `<ordner>-symbol.jpg` (256 × 256) und `<ordner>-titel.jpg` (800 × 391) nach `assets/img/` legen.
3. Je Sprache einen Ordner einer Spielseite kopieren und im Kopf `spiel`, `title` und `description` anpassen.
4. Prüfen, ob die Datenschutzerklärung für das Spiel stimmt. Sie sagt: keine Daten, keine Werbung, keine Käufe, und je Spiel, ob es eine Internet-Berechtigung hat (Abschnitt 1).

## Neue Sprache hinzufügen

1. Ordner `en/` kopieren, z. B. nach `fr/`, dazu `_includes/datenschutz_en.html` nach `_includes/datenschutz_fr.html`.
2. In jeder Datei im Kopf `lang: fr` setzen, die Texte übersetzen und auf den Seiten unter `privacy/` die neue Datei einbinden.
3. In `_data/sprachen.yml` einen Eintrag für `fr` ergänzen.

Die Sprachleiste auf allen Seiten bekommt den neuen Knopf dann von selbst.

## Persönliche Angaben

Nur wie in der Datenschutzerklärung: kein voller Nachname, keine Anschrift, keine Telefonnummer, keine private E-Mail-Adresse.
