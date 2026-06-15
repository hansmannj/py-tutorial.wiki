# Git und GitHub

## Warum Versionskontrolle?

Stell Dir vor, Du arbeitest an einem Python-Skript und nach einem halben Tag merkst Du, dass eine frühere Version besser war. Oder Du arbeitest im Team und jemand verwendet für die gleichen Aufgaben denselben Code, hat ihn aber an einigen Stellen verändert, vielleicht sogar verbessert.

Genau dafür gibt es **Git**: ein Werkzeug, das alle Änderungen an Deinem Code aufzeichnet - wie ein detailliertes Logbuch. Du kannst jederzeit nachschauen, was sich wann verändert hat, und bei Bedarf eine ältere Version wiederherstellen. Ausserdem könnt Ihr im Team denselben Code kollaborativ (weiter-)entwickeln.

**GitHub** ist eine Plattform im Internet, auf der Du Dein Git-Repository speichern und mit anderen teilen kannst.

***
_Git und GitHub sind heute in der Softwareentwicklung Standard. Auch in der Geoinformatik werden Skripte, Konfigurationen und Dokumentationen zunehmend in Git verwaltet._
***

## Markdown - Notizen formatieren

GitHub rendert `.md`-Dateien (**Markdown**) automatisch als formatierten Text. Markdown ist eine einfache Auszeichnungssprache: normaler Text mit ein paar Sonderzeichen, die Überschriften, fetten Text, Listen und Codeblöcke erzeugen - kein HTML, kein Word, kein Aufwand.

**Warum gleich am Anfang?** Damit kannst Du Deine Kursnotizen von der ersten Stunde an in Git verwalten. Eine `.md`-Datei committen und pushen - und sie erscheint auf GitHub automatisch schön formatiert.

### Syntax-Übersicht

```markdown
# Überschrift 1
## Überschrift 2
### Überschrift 3

Normaler Text. **Fett**, *kursiv*, ~~durchgestrichen~~.

- Aufzählungspunkt
- noch einer
  - eingerückt (zwei Leerzeichen Einzug)

1. Nummerierte Liste
2. zweiter Punkt

- [ ] Aufgabe noch offen
- [x] Aufgabe erledigt

> Blockzitat - gut für wichtige Hinweise oder Definitionen

`inline code` - für Variablennamen, Befehle, Dateipfade

    # Codeblock: vier Leerzeichen Einzug
    punkte = [1, 2, 3]

[Linktext](https://example.com)

| Spalte 1 | Spalte 2 |
| :---     | :---     |
| Wert A   | Wert B   |
```

Das sind alle Elemente, die man für gute Kursnotizen braucht.

Vollständige Referenz: [GitHub Markdown Dokumentation](https://docs.github.com/de/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)

***
_Tipp: VS Code zeigt eine Vorschau des gerenderten Markdowns mit `Ctrl+Shift+V`. So sieht man sofort, wie die Notizen auf GitHub aussehen werden - ohne pushen zu müssen._
***

## GitHub Account erstellen

Bevor wir Git installieren, brauchen wir einen GitHub-Account - den können wir gleich im Browser anlegen:

1. Auf [github.com](https://github.com) registrieren
2. E-Mail bestätigen
3. Neues Repository anlegen: grüner **«New»**-Button → Name z.B. `py-kurs-notizen`

Ein Repository kann **Public** (öffentlich sichtbar) oder **Private** (nur für Dich) sein. Für Kursnotizen reicht Public.

## Installation und Einrichtung

### Windows

Git ist auf Windows nicht vorinstalliert. **Git for Windows** herunterladen und installieren: [git-scm.com](https://git-scm.com)

Während der Installation alle Standardeinstellungen belassen. Git for Windows integriert sich automatisch in VS Code - danach funktionieren `git`-Befehle direkt im VS Code Terminal (PowerShell).

### Linux

Git ist auf den meisten Linux-Distributionen bereits installiert. Falls nicht:

```bash
sudo apt install git      # Ubuntu / Debian
```

### Prüfen

In beiden Fällen im VS Code Terminal verifizieren:

```bash
git --version
```

### Einmalige Konfiguration

Name und E-Mail setzen - diese erscheinen im Commit-Logbuch:

```bash
git config --global user.name "Dein Name"
git config --global user.email "deine@email.ch"
```

## Die wichtigsten Begriffe

Siehe auch [GitHub Glossary](https://docs.github.com/de/get-started/learning-about-github/github-glossary)

| Begriff | Bedeutung |
| :--- | :--- |
| **Repository (Repo)** | Ein Ordner, der von Git überwacht wird |
| **Commit** | Ein gespeicherter Stand des Projekts (wie ein Foto) |
| **Branch** | Ein paralleler Entwicklungszweig |
| **Remote** | Eine Kopie des Repos auf einem Server (z.B. GitHub) |
| **Push** | Lokale Commits auf GitHub hochladen |
| **Pull** | Neueste Änderungen von GitHub herunterladen |

## Workflow: Vom Code zum Commit

```bash
git init                        # Repository anlegen (einmalig pro Projekt)
git status                      # Zeigt, welche Dateien verändert wurden
git add mein_skript.py          # Datei zum nächsten Commit vormerken
git commit -m "Koordinaten-Funktion hinzugefügt"  # Commit erstellen
```

***
_Ein guter Commit-Kommentar beschreibt **was** geändert wurde und **warum** - nicht **wie**. Statt `"Code geändert"` lieber `"Höhendifferenz wird jetzt korrekt berechnet"`._
***

## Repository auf GitHub veröffentlichen

1. Auf [github.com](https://github.com) ein neues Repository anlegen (grüner «New»-Button)
2. Den Anweisungen auf GitHub folgen, um Dein lokales Repo zu verknüpfen:

```bash
git remote add origin https://github.com/deinname/dein-repo.git
git branch -M main
git push -u origin main
```

Ab jetzt reicht für jeden weiteren Push:

```bash
git push
```

## Fremdes Repository klonen

Um ein bestehendes Repository (z.B. dieses Tutorial) herunterzuladen:

```bash
git clone https://github.com/hansmannj/py-tutorial.git
```

## Täglicher Workflow - die vier Schritte

```bash
# 1. Was hat sich verändert?
git status

# 2. Änderungen vormerken
git add koordinaten.py

# 3. Commit erstellen
git commit -m "Distanzberechnung mit Pythagoras ergänzt"

# 4. Auf GitHub hochladen
git push
```

## .gitignore - Was Git ignorieren soll

Nicht alles soll ins Repository: virtuelle Umgebungen, temporäre Dateien, Passwörter. Dafür gibt es die Datei `.gitignore` im Projektordner:

```text
# Virtuelle Umgebung
.venv/

# VS Code Einstellungen
.vscode/

# Python Cache
__pycache__/
*.pyc

# Sensible Daten - NIEMALS einchecken!
passwort.txt
config_lokal.py
```

***
_Dateien, die einmal in Git eingecheckt wurden, bleiben im Verlauf gespeichert - auch wenn man sie später löscht. Deshalb: Passwörter und Zugangsdaten **von Anfang an** aus dem Repository fernhalten._
***

> **Übung: Erstes Repository und Kursnotizen**
> `notizen.md`
>
> 1. Erstelle auf GitHub einen Account (falls noch nicht vorhanden).
> 2. Lege ein neues Repository `py-kurs-notizen` an.
> 3. Klone es auf Deinen Computer.
> 4. Lege darin eine Datei `notizen.md` an.
> 5. Schreibe eine kurze Zusammenfassung der bisherigen Kapitel - mit Überschriften, Aufzählungen und mindestens einem Codeblock.
> 6. Füge sie mit `git add`, `git commit` und `git push` dem Repository hinzu.
> 7. Öffne das Repository auf GitHub und prüfe, ob die Datei formatiert angezeigt wird.
>
> _Tipp_: Mit `git add .` kannst Du alle veränderten Dateien auf einmal vormerken. Bei grösseren Projekten lieber einzeln - damit keine Passwörter oder riesige Binärdateien versehentlich hochgeladen werden.
