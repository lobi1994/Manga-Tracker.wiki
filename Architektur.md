# Architektur

```
Web-App (GitHub Pages) ------+
Overlay in Safari (optional) +--> Google Apps Script --> Google-Tabelle
Kurzbefehl "Manga merken" ---+          |
                                        +-- AniList, MangaUpdates, WEBTOON-Feed
                                        +-- Drive (Cover, Texterkennung, Sicherungen)
                                        +-- E-Mail an dich selbst
```

## Die Teile

1. **Web-App** (`index.html`): die Oberfläche, für alle Nutzer gleich. Gebaut wird sie aus den Quelldateien mit einem Python-Skript.
2. **Apps Script**: das Backend in der eigenen Tabelle. Es prüft bei jedem Aufruf den Schlüssel, liest und schreibt die Daten und erledigt die geplanten Aufgaben.
3. **Google-Tabelle**: die Datenbank.
4. **Overlay**: optionales Zusatzskript für Safari.
5. **Kurzbefehl**: schickt geteilte Instagram-Beiträge an das Skript.

## Ablauf bei einer Instagram-Idee

1. Beitrag teilen, der Kurzbefehl sendet Link und Schlüssel an das Skript.
2. Der Link landet im Blatt „Inbox“.
3. Das Skript liest Beschreibung und Bildtexte und sucht passende Titel.
4. Die App zeigt die Treffer zur Auswahl.
