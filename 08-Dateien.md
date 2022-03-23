Bei den bisher geschriebenen Skripten ist das Resultat immer eine Ausgabe auf dem Bildschirm. In vielen Fällen ist es aber gewünscht, die Resultate z.B. in eine Datei zu schreiben.  
Wir sollten also das Schreiben und Lesen von Dateien mittels Python beherrschen.
```python
datei = r"D:\tutorial\textfile.txt"
with open(datei, "r") as lesezugriff:
    inhalt = lesezugriff.readlines()
print(inhalt)

```
- Das `with open` Statement mit dem Parameterwert `"r"` erlaubt es, einen Lesezugriff (**r**ead) auf eine Datei herzustellen. Im Beispiel heisst er sogar `lesezugriff`, die Benennung ist aber frei.
- Die Funktion `readlines()` liefert eine Liste mit je einem Element pro Zeile
- Der Zeilenumbruch wird als \n ebenfalls gelesen.
***
_In einem String können **Backslashes** vor bestimmten Buchstaben eine besondere Bedeutung haben (`\n` für new line, `\t` für tabulator etc.). Wenn dies nicht gewünscht ist, kann ein kleines `r` direkt vor den String gesetzt werden. Dann ist ein Backslash einfach ein Backslash._
```python
print("das ist ein \text")
print(r"das ist ein \text")
```


***
_**Sonderzeichen und Umlaute** führen beim Programmieren immer wieder zu Problemen. In Variablennamen sind sie sogar verboten._  
_Am besten wäre es, ganz darauf zu verzichten, aber da wir als Programmierer nicht immer die Kontrolle darüber haben (Dateipfade oder -inhalte von Dritten), müssen wir einen Trick anwenden (der meistens, aber leider nicht immer) funktioniert:_  

_In die allererste Zeile des Scripts exakt folgende Zeile einfügen:_
```python
# -*- coding: utf-8 -*-
```
***

> **Übung: Textfile lesen und schreiben**  
> `namen.py`
> 
> 1. Erzeuge eine neue Textdatei mit dem Namen `personen.txt`.
> 2. Schreibe einige Personen in die Liste im Format _Vorname_ _Nachname_.
> 4. Versuche zuerst, die Namen aus der Datei `personen.txt` zu laden und nur die Nachnamen auf dem Bildschirm zu zeigen
> 5. Wenn das klappt, schreibe die Nachnamen in alphabetischer Reihenfolge in die Datei `nachnamen_alphabetisch.txt` zu schreiben.
> 
> _Tipps:_
> - Schritt 1 und 2 kannst du auch manuell ohne Programmieren machen, oder du lädst die Datei hier herunter:  https://raw.githubusercontent.com/hansmannj/py-tutorial/master/resources/personen.txt
> - Nutze `.strip()` um Zeilenumbrüche zu eliminieren.
> - Mit `.split(" ")` können Vor- und Nachname in eine Liste mit zwei Einträgen aufgeteilt werden, die nachher über ihren Index `[]` angesprochen werden können.
>- `with open` mit dem Parameterwert `"w"` öffnet einen Schreibzugriff (**w**rite) auf eine Datei. Eine bestehende Datei wird überschrieben, eine neue automatisch angelegt.
> - Verwende `write()` oder `writelines()` um die Zeilen in das Textfile zu schreiben. Denke an die Zeilenumbrüche `\n`.

# Exkurs: Daten aus Excel oder aus .csv-Files importieren
In Eurem Arbeitsalltag werdet Ihr sicher öfter in die Situation kommen, Daten z.B. aus Excel-Tabellen oder .csv-Files in ein Python-Script importieren, analysieren oder bearbeiten zu wollen. Hierzu (und zu sehr vielen anderen Aufgaben auch!) stellt das Tool [pandas](https://pandas.pydata.org) ein paar nützliche Dinge bereit.
Das Einlesen von Daten aus einer Excel-Tabelle (z.B. `Koordinaten.xlsx`) ist sehr einfach:
```python
import pandas as pd

df = pd.read_excel("Koordinaten.xlsx")
```
Im obigen Beispiel kann man `import ... as ...` verwenden, damit man nicht jedesmal den vollen Modulnamen im Code tippen muss, sondern die abgekürzte Variante (sozusagen ein alias), die man hinter dem `as` frei definieren kann.
Das `df` in dem Beispiel oben ist ein [pandas.DataFrame](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.html), der die Daten aus der eingelesenen Excel-Tabelle enthält. Mit diesen können wir jetzt in Python weiterarbeiten und sie sogar wieder in ein Excel-File schreiben:
```python
df.to_excel('Koordinaten_bearbeitet.xlsx')
```
Das Einlesen aus einer .csv-Datei und auch das Schreiben von Daten in eine .csv-Datei geht ganz ähnlich:
```python
df = pd.read_csv('data.csv') # einlesen
df.to_csv('data_bearbeitet.csv') # schreiben
```

(weitere Details/Beispiele/Aufgaben zum Arbeiten mit diesen DataFrames folgen bald)