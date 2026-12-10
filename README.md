# Kanupolo - Spielstandanzeige
# Index.html ist die Mistral ersion
# sportanzeige.beta1 ist von claude erstellt

Eigenständige HTML-Anwendung (keine Installation, kein Internet nötig).

## Start
1. `index.html` per Doppelklick im Browser öffnen (Chrome/Edge/Firefox) – das ist die **Steuerung**.
2. Dort auf **„Externes Anzeigefenster öffnen"** klicken – das ist die **Anzeige** für den zweiten Bildschirm/Beamer (Fenster dorthin ziehen, Vollbild mit Taste **F**).
   - Falls der Browser das Fenster blockiert: Diese Seite einfach in einem zweiten Tab/Fenster öffnen und dort **„Diesen Tab zur Anzeige machen"** klicken.
   - Zeigt ein Fenster versehentlich die Steuerung: Dort **Escape** drücken → wechselt in den Anzeige-Modus.

## Funktionen
- **Tore** pro Mannschaft (+/− TOR)
- **Spielzeit** frei einstellbar (Minuten/Sekunden), Start/Pause, Reset, ±1s Feinkorrektur
- **Shotclock 60 s** – läuft nur, wenn die Spielzeit läuft; **Reset auf 60** setzt zurück und sie läuft sofort weiter; nach Ablauf bleibt sie auf 0, bis zurückgesetzt wird
- **Halbzeit** (1./2. Halbzeit) und **Halbzeitpause**-Einblendung
- **Mannschaftsnamen** frei editierbar
- **Anzeige-Editor**: Button „Bearbeitungsmodus" → Elemente in der Anzeige per Maus verschieben, Größe mit dem Mausrad ändern (wird dauerhaft gespeichert); Elemente ein-/ausblendbar
- **Schriftarten** zur Auswahl
- **Warntöne**: eigene lokale Audiodateien wählbar für ① Spielzeitende, ② Shotclock abgelaufen, ③ Shotclock-Warnung (Schwelle frei einstellbar, Standard 10 s) – ohne Datei ertönt ein Signalton; Test-Buttons vorhanden

## Tastatur (Steuerung)
| Taste | Funktion |
|---|---|
| Leertaste | Spielzeit Start/Pause |
| R | Shotclock-Reset auf 60 |
| H | Halbzeitpause ein/aus |

## Tastatur (Anzeige)
| Taste | Funktion |
|---|---|
| F | Vollbild |
| E | Bearbeitungsmodus beenden |

Töne werden im Steuerungsfenster abgespielt (z. B. Zeitnehmer-Laptop). Beide Fenster müssen geöffnet bleiben.
