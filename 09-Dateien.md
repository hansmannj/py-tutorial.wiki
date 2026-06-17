# Dateien

Bei den bisher geschriebenen Skripten ist das Resultat immer eine Ausgabe auf dem Bildschirm. In vielen Fällen ist es aber gewünscht, die Resultate z.B. in eine Datei zu schreiben.  
Wir sollten also das Schreiben und Lesen von Dateien mittels Python beherrschen.

```python
datei = r"D:\tutorial\textfile.txt"
with open(datei, "r") as lesezugriff:
    inhalt = lesezugriff.readlines()
print(inhalt)
```

- Das `with open` Statement mit dem Parameterwert `"r"` (*raw*) erlaubt es, einen Lesezugriff (**r**ead) auf eine Datei herzustellen. Im Beispiel heisst er sogar `lesezugriff`, die Benennung ist aber frei.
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
> 3. Versuche zuerst, die Namen aus der Datei `personen.txt` zu laden und nur die Nachnamen auf dem Bildschirm zu zeigen.
> 4. Wenn das klappt, schreibe die Nachnamen in alphabetischer Reihenfolge in die Datei `nachnamen_alphabetisch.txt`.
>
> _Tipps:_
>
 > - Schritt 1 und 2 kannst Du auch manuell ohne Programmieren machen, oder Du lädst die Datei [hier herunter](https://raw.githubusercontent.com/hansmannj/py-tutorial/master/resources/personen.txt).
 > - Nutze `.strip()` um Zeilenumbrüche zu eliminieren.
 > - Mit `.split(" ")` können Vor- und Nachname in eine Liste mit zwei Einträgen aufgeteilt werden, die nachher über ihren Index `[]` angesprochen werden können.
 > - `with open` mit dem Parameterwert `"w"` öffnet einen Schreibzugriff (**w**rite) auf eine Datei. Eine bestehende Datei wird überschrieben, eine neue automatisch angelegt.
 > - Verwende `write()` oder `writelines()` um die Zeilen in das Textfile zu schreiben. Denke an die Zeilenumbrüche `\n`.

***

> **Übung: CSV mit Koordinaten lesen und schreiben**
> `koordinaten_csv.py`
>
> In der Geomatik werden Koordinaten häufig als CSV-Dateien ausgetauscht. In dieser Übung liest Du eine solche Datei ein, berechnest die Höhendifferenz zwischen den Punkten und schreibst das Ergebnis in eine neue Datei.
>
> Lade die Datei `messpunkte.csv` herunter (oder lege sie manuell an):
>
> ```text
> name,ost,nord,hoehe
> Zimmerwald,2601729,1183388,897.7
> Bantiger,2613661,1202320,947.3
> Gurten,2599804,1186920,858.1
> Chasseral,2570400,1220440,1607.0
> Napf,2630600,1206070,1408.4
> ```
>
> 1. Lies die Datei `messpunkte.csv` zeilenweise ein.
> 2. Überspringe die Kopfzeile (`name,ost,nord,hoehe`).
> 3. Trenne jede Zeile mit `.split(",")` in ihre Bestandteile auf.
> 4. Berechne für jeden Punkt die Höhendifferenz zum tiefsten Punkt in der Liste.
> 5. Schreibe die Ergebnisse in eine neue Datei `hoehendifferenzen.csv` mit dem Format `name,hoehe,differenz`.
>
> _Tipps:_
>
> - Denke daran, die Höhe mit `float()` in eine Zahl umzuwandeln.
> - Um den tiefsten Punkt zu finden, kannst Du zuerst alle Höhen in eine Liste speichern und dann `min()` verwenden.
> - Runde die Differenz mit `round()` auf eine Dezimalstelle.
>
> _Die `messpunkte.csv` begegnet euch in Kapitel 12 wieder - dann laden wir sie mit zwei Zeilen GeoPandas und stellen alle Punkte auf einer interaktiven Karte dar. Lohnt sich also, die Datei zu behalten._
