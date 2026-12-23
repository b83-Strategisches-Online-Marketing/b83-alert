# Changelog

## 1.5.0 – 2026-12-23

### Neu
- Einstellung „Schließen-Button unten“: nur bei Warnung und Alarm (Standard) oder immer

### Geändert
- Pop-ups der Art „Information“ zeigen unten keinen Button „Verstanden“ mehr, geschlossen wird über das X. Wer den Button dort weiter braucht, stellt in den Einstellungen auf „Immer“.

## 1.4.1 – 2026-11-06

### Behoben
- Dashboard: Die Überschrift des Widgets neben der Mitteilung (z. B. „Kundeninformation“) hatte keinen Innenabstand und war zu groß

## 1.4.0 – 2026-11-06

### Neu
- Dashboard: Die Kundeninformation aus b83 White Label steht links neben der Mitteilung (große Bildschirme 1 : 3, Laptops 1 : 2, schmal untereinander). Fehlt das Widget oder ist es ausgeblendet, nimmt die Mitteilung die ganze Breite ein.
- Einstellung „Neben der Mitteilung“: beliebiges Dashboard-Widget der Website oder keines
- Filter `b83_alert_dashboard_side`

### Geändert
- Pop-up und Laufschrift stehen im Dashboard nur dann nebeneinander, wenn die Mitteilung breit genug ist

## 1.3.0 – 2026-11-06

### Neu
- Mitteilung im Dashboard über die volle Breite oberhalb der Widgets: Pop-up links, Laufschrift rechts, einklappbar (wird gemerkt)
- Einstellung „Mitteilung im Dashboard“: volle Breite (Standard) oder normales Widget wie bisher
- Seite „Alert“ ebenfalls zweispaltig

### Geändert
- Nur noch ein Menüpunkt „Alert“ im b83-Menü, mit den Reitern „Mitteilung“ und „Einstellungen“ (Einstellungen nur für Administratoren). Alte Links auf „Alert-Einstellungen“ werden weitergeleitet.
- Verständlicherer Hinweis zu Überschriften im Pop-up-Text

## 1.2.1 – 2026-11-01

### Behoben
- b83-Übersicht: Plugin-Icons erschienen als defekte Bilder
- Icons von Pro-Versionen fehlten im b83-Menü (b83-Menü Version 3)

## 1.2.0 – 2026-11-01

### Neu
- b83-Menü (Version 2): Übersicht und Menüpunkte zeigen das Icon jedes b83-Plugins

## 1.1.0 – 2026-11-01

### Neu
- Eigenes Icon und Banner im b83-Stil: erscheinen in der Update-Liste und unter „Details ansehen“
- „Details ansehen“ zeigt jetzt eine Beschreibung des Plugins

## 1.0.0 – 2026-10-30

- Erste Version
- Pop-up mit formatiertem Text (Überschriften, Fett, Listen, Links, Bilder), drei Arten: Information, Warnung, Alarm
- Laufschrift (Ticker) mit einer Zeile Text und optionalem Link
- Zeitsteuerung „anzeigen ab / bis“, auch auf gecachten Seiten pünktlich
- Eingabe für Kunden im Dashboard-Widget „Mitteilung“ und unter b83 → Alert (ab Redakteur)
- Alert-Einstellungen für Administratoren: Startseite, alle Seiten, ausgewählte Seiten oder Shortcode; Häufigkeit, Verzögerung; Design mit Live-Vorschau (Hintergrund, Textfarbe, Schatten, Ecken, Breite, Abdunklung); Laufschrift-Position, Tempo, Schriftgröße, Farben
- Shortcodes `[b83_alert_popup]`, `[b83_alert_ticker]`, `[b83_alert_box]`
- Vorschau-Link für Redakteure, Cache-Leerung, Updates über GitHub
