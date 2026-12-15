# Einrichtung

## Schritte

Du brauchst ein Google-Konto und etwa 15 Minuten.

1. Neue Google-Tabelle „Manga Tracker“ anlegen.
2. Unter **Erweiterungen → Apps Script** das Vorlagen-Skript (`MangaTracker-Vorlage.gs` aus dem Repository) einfügen und speichern.
3. Tabelle neu laden, **Manga Tracker → Einrichten** wählen und die Berechtigungen erteilen.
4. In Apps Script **als Web-App bereitstellen** (Ausführen als: Ich, Zugriff: Jeder).
5. **Manga Tracker → App-Link anzeigen**, den Einrichtungs-Link auf dem Gerät in Safari öffnen und **Zum Home-Bildschirm** wählen.

### Kurzbefehl „Manga merken“ (für Instagram-Ideen)

1. Neuen Kurzbefehl anlegen, im Share-Sheet anzeigen, Eingabe: URLs und Text.
2. Aktion **Inhalte von URL abrufen** mit deinem App-Link, Methode **POST**, Anfragetext **Formular**.
3. Felder: `fn` = `apiInboxNeu`, `key` = dein Schlüssel, `url` = Kurzbefehleingabe.
4. Die Antwort als Mitteilung anzeigen.

Für die Texterkennung in Apps Script den Dienst **Drive API** hinzufügen, einmal `ocrBerechtigen` ausführen und eine neue Version bereitstellen.

## Entwicklung

| Zeitraum (2026) | Schritt |
|---|---|
| 8. und 9. November | Erste Version auf GitHub (2.3) mit Vorlage, Sicherheits-Korrektur, Englisch |
| 10. November | Overlay (2.5) und Instagram-Ideen (2.6 bis 2.9) |
| 14. und 15. November | Schnellerer Start (2.10), Instagram-Auswertung direkt in der App (2.11) |
| 16. November | Erneut lesen (2.13) |
| 20. und 21. November | Aufgeräumte Oberfläche (2.14 und 2.15) |
| 2. bis 15. Dezember | Suche bei Empfehlungen, Instagram-Filter (2.16), Markierung „Seite gerade down“ (2.17) |
