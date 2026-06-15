# KI-gestützte Entwicklung mit Claude Code

## Was ist Claude Code?

Claude Code ist ein KI-Assistent, der direkt im Terminal läuft und beim Programmieren hilft. Er kann Code erklären, Fehler suchen, neue Funktionen schreiben und Fragen beantworten — alles im Kontext eures Projekts.

***
_Claude Code ist kein Autopilot. Er ist ein sehr fähiger Assistent, aber **du** bist die Geomatikerin / der Geomatiker. Du kennst den fachlichen Kontext, du trägst die Verantwortung für den Code, und du entscheidest, ob das Resultat korrekt ist._
***

## Installation

Claude Code läuft als Kommandozeilenwerkzeug. Voraussetzung: [Node.js](https://nodejs.org) (Version 18 oder neuer).

```bash
npm install -g @anthropic/claude-code
```

Dann im Projektordner starten:

```bash
claude
```

Beim ersten Start wird nach einem API-Key gefragt. Dieser kann auf [console.anthropic.com](https://console.anthropic.com) erstellt werden.

## Wie funktioniert es?

Claude Code liest die Dateien in deinem Projektordner und versteht so den Kontext deines Projekts. Du stellst ihm Fragen oder gibst Aufgaben auf Deutsch oder Englisch.

Einfache Beispiele:

```text
> Erkläre mir, was die Funktion calc_area in kreis_funktion.py macht.

> Ich bekomme einen TypeError in koordinaten.py. Kannst du dir die Datei anschauen?

> Schreibe eine Funktion, die die Distanz zwischen zwei LV95-Koordinaten berechnet.

> Füge zu test_kreis.py einen Test für negative Radien hinzu.
```

## Geo-Beispiel: Eine Funktion lassen schreiben

Stell dir vor, du möchtest eine Funktion, die prüft, ob ein Punkt innerhalb der Schweiz liegt (grobe Bounding Box in LV95):

```text
> Schreibe eine Python-Funktion is_in_switzerland(ost, nord), die True zurückgibt,
  wenn die LV95-Koordinaten innerhalb der groben Landesgrenzen der Schweiz liegen.
  Schreibe auch gleich einen pytest-Test dazu.
```

Claude Code erstellt die Funktion und den Test. **Dann aber:** selber lesen, verstehen, prüfen. Stimmen die Koordinatengrenzen? Macht die Logik Sinn? Passt es zu eurem Projekt?

## Gute Prompts schreiben

Je klarer die Aufgabe, desto besser das Ergebnis:

| Weniger gut | Besser |
| :--- | :--- |
| `Hilf mir mit Python` | `Erkläre mir, wie readlines() in meiner namen.py funktioniert` |
| `Mach das besser` | `Refaktoriere koordinaten.py so, dass die URL-Zusammensetzung in einer eigenen Funktion ist` |
| `Schreib einen Test` | `Schreib pytest-Tests für die Funktion calc_diameter mit Grenzwerten (0, negative Zahlen, sehr grosse Zahlen)` |

## Was Claude Code kann — und was nicht

**Gut geeignet für:**

- Code erklären lassen ("Was macht diese Funktion?")
- Fehler suchen ("Warum gibt es hier einen KeyError?")
- Boilerplate-Code schreiben ("Erstelle ein Skript, das eine CSV-Datei einliest")
- Tests ergänzen
- Dokumentation schreiben

**Vorsicht bei:**

- Fachlicher Korrektheit: Claude kennt Python, aber du kennst die Geomatik. Koordinatensysteme, Toleranzen, Genauigkeitsanforderungen — das musst du selber beurteilen.
- Aktuellen APIs: Claude weiss nicht immer, ob ein Webdienst noch verfügbar ist oder sich geändert hat. Immer mit der offiziellen Dokumentation vergleichen.
- Sicherheit: Zugangsdaten, API-Keys und Passwörter nie in Prompts eingeben.

## Wichtige Befehle

| Befehl | Bedeutung |
| :--- | :--- |
| `claude` | Claude Code starten |
| `/help` | Hilfe anzeigen |
| `/clear` | Konversation zurücksetzen |
| `Ctrl+C` | Aktuelle Aktion abbrechen |
| `exit` | Claude Code beenden |

> **Übung: Erste Schritte mit Claude Code**
>
> 1. Installiere Claude Code und starte es in deinem Übungsordner.
> 2. Lass dir `kreis_funktion.py` erklären.
> 3. Bitte Claude Code, eine neue Funktion `kreisbogen(radius, winkel_grad)` hinzuzufügen, die die Bogenlänge berechnet.
> 4. Lies den generierten Code durch: Verstehst du ihn? Ist die Formel korrekt?
> 5. Bitte Claude Code, einen pytest-Test für die neue Funktion zu schreiben.
> 6. Führe die Tests aus: `pytest test_kreis.py`
>
> _Reflexion_: Was hat Claude Code gut gemacht? Wo musstest du eingreifen oder korrigieren?

## Wie weiter mit KI-Tools?

Claude Code ist eines von vielen KI-Werkzeugen, die in der Entwicklung Einzug halten. GitHub Copilot, Cursor und andere Editoren integrieren ähnliche Funktionen direkt in die IDE.

Das Wichtigste bleibt: **Programmieren verstehen**. KI-Tools beschleunigen die Arbeit, aber sie ersetzen das Verständnis nicht. Wer nicht weiss, was eine Schleife ist oder wie ein Dictionary funktioniert, kann auch keinen KI-generierten Code beurteilen.

Die Grundlagen aus diesem Kurs sind genau dafür da.
