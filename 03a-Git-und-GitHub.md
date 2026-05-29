# Git und GitHub

## Warum Versionskontrolle?

Stell dir vor, du arbeitest an einem Python-Skript und nach einem halben Tag merkst du, dass eine frühere Version besser war. Oder du arbeitest im Team und jemand hat denselben Code an einer anderen Stelle verändert.

Genau dafür gibt es **Git**: ein Werkzeug, das alle Änderungen an deinem Code aufzeichnet — wie ein detailliertes Logbuch. Du kannst jederzeit nachschauen, was sich wann verändert hat, und bei Bedarf eine ältere Version wiederherstellen.

**GitHub** ist eine Plattform im Internet, auf der du dein Git-Repository speichern und mit anderen teilen kannst.

***
_Git und GitHub sind heute in der Softwareentwicklung Standard. Auch in der Geoinformatik werden Skripte, Konfigurationen und Dokumentationen zunehmend in Git verwaltet._
***

## Installation und Einrichtung

Git ist auf den meisten Systemen bereits installiert. Im Terminal prüfen:

```bash
git --version
```

Falls nicht installiert: [git-scm.com](https://git-scm.com)

Einmalig Name und E-Mail setzen (diese erscheinen im Logbuch):

```bash
git config --global user.name "Dein Name"
git config --global user.email "deine@email.ch"
```

## Die wichtigsten Begriffe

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
_Ein guter Commit-Kommentar beschreibt **was** geändert wurde und **warum** — nicht **wie**. Statt `"Code geändert"` lieber `"Höhendifferenz wird jetzt korrekt berechnet"`._
***

## Repository auf GitHub veröffentlichen

1. Auf [github.com](https://github.com) ein neues Repository anlegen (grüner «New»-Button)
2. Den Anweisungen auf GitHub folgen, um dein lokales Repo zu verknüpfen:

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

## Täglicher Workflow — die drei Schritte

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

> **Übung: Erstes Repository**
>
> 1. Erstelle auf GitHub einen Account (falls noch nicht vorhanden).
> 2. Lege ein neues Repository `py-tutorial-uebungen` an.
> 3. Klone es auf deinen Computer.
> 4. Kopiere deine bisherigen Übungsskripte in den Ordner.
> 5. Füge sie mit `git add`, `git commit` und `git push` dem Repository hinzu.
> 6. Prüfe auf GitHub, ob die Dateien erscheinen.
>
> _Tipp_: Mit `git add .` kannst du alle veränderten Dateien auf einmal vormerken. Bei grossen Projekten ist es aber besser, Dateien einzeln hinzuzufügen, damit keine sensiblen Daten (Passwörter, grosse Binärdaten) versehentlich hochgeladen werden.

## .gitignore — Was Git ignorieren soll

Nicht alles soll ins Repository: virtuelle Umgebungen, temporäre Dateien, Passwörter. Dafür gibt es die Datei `.gitignore` im Projektordner:

```text
# Virtuelle Umgebung
.venv/

# VS Code Einstellungen
.vscode/

# Python Cache
__pycache__/
*.pyc

# Sensible Daten — NIEMALS einchecken!
passwort.txt
config_lokal.py
```

***
_Dateien, die einmal in Git eingecheckt wurden, bleiben im Verlauf gespeichert — auch wenn man sie später löscht. Deshalb: Passwörter und Zugangsdaten **von Anfang an** aus dem Repository fernhalten._
***
