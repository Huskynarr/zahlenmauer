# Zahlenmauer – Mathematik interaktiv

Jeder Stein ist die Summe der beiden darunter: 9 Level von „Plus bis 20“ über negative Zahlen bis zu Mauern mit x, bei denen man die Gleichung aufstellt und löst.

*Number wall* – Each brick is the sum of the two below: 9 levels from adding up to 20 via negative numbers to walls with x, where you set up and solve the equation.

Lernspiel der Abteilung **Didaktik der Mathematik** für die Spiele-Seite des Mathematischen Instituts
(Universität Freiburg), eingebettet unter `https://gloredhel.mathematik.privat/spiele/#zahlenmauer`.

## Screenshot
![Vorschau](screenshot.png)

## Funktionen
- 9 Level bis zu Variablen
- Fehlerhinweise statt nur „falsch“ (subtrahiert statt addiert, Vorzeichen, Übertrag …)
- Zufallsgenerator mit eindeutig lösbaren Mauern
- Deutsch und Englisch (`?lang=de|en`, sonst Browsersprache), Dark Mode, reduzierte Bewegung
- Abschnitt „Die Mathematik dahinter“ direkt im Spiel

## Mathematische Konzepte
- Addition und Umkehroperation
- Lineare Gleichungen aufstellen und lösen
- Binomialkoeffizienten (Pascal-Dreieck); Hinweise für den Unterricht

## Projektstruktur

- `index.html`: komplette Anwendung (HTML, CSS, JavaScript in einer Datei, keine externen Ressourcen).
- `show.py`: Python-GTK3/WebKit2-Wrapper für die Vollbildanzeige (X, ESC oder Q schließt).
- `start-zahlenmauer`: Startskript für den Galadriel-Kiosk.
- `screenshot.png`: Vorschaukachel für die Spiele-Übersicht (960×600, `index.html?demo=1`).

## Starten der Anwendung

### Standalone (lokaler Browser)
`index.html` in einem modernen Webbrowser öffnen. `?demo=1` zeigt einen festen Demo-Zustand.

### Standalone (Vollbild-Fenster)
```bash
python3 show.py
```
Benötigt `python3-gi` und `gir1.2-webkit2-4.1` (Ubuntu 24.04).

### Spiele-Seite
Das Bau-Skript `tools/spiele-bauen.sh` im Repo `math-it/mathematik-startseite` übernimmt
`index.html` und `screenshot.png` in das Spiele-Paket.

## Repository und Spiegel

- Hauptrepo: `git@elrond.mathematik.privat:math-it/zahlenmauer.git` (gitlab.mathematik.privat) – hier entwickeln.
- Spiegel (automatisch, nur lesen): https://gitlab.uni-freiburg.de/math-it/zahlenmauer und
  https://github.com/Huskynarr/zahlenmauer

## Lizenz
MIT, siehe [LICENSE](LICENSE).
