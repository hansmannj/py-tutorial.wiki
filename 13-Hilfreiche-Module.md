Für viele Aufgaben, die im Arbeitsalltag anfallen, gibt es bereits sehr hilfreiche Python-Werkzeuge, die viele Funktionen zur Verfügung stellen.

# pandas
Das [pandas-Projekt](https://pandas.pydata.org/) hilft beim Einlesen, Analysieren, Bearbeiten und Visualisieren von Daten in verschiedenen Formaten.

## Daten aus Excel oder aus .csv-Files importieren
Das Einlesen von Daten aus Excel-Tabellen oder .csv-Files in ein Python-Script geht mit pandas beispielsweise so:

```python
import pandas as pd

df = pd.read_excel("Koordinaten.xlsx")
df = pd.read_csv('data.csv')
```

Im obigen Beispiel kann man `import ... as ...` verwenden, damit man nicht jedesmal den vollen Modulnamen im Code tippen muss, sondern nur die abgekürzte Variante (sozusagen ein alias), die man hinter dem `as` frei definieren kann.
Das `df` in dem Beispiel oben ist ein [pandas.DataFrame](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.html), der die Daten aus der eingelesenen Excel-Tabelle oder .csv-Datei enthält. Mit diesen können wir jetzt in Python weiterarbeiten und sie dann wieder in ein Excel-File schreiben:

```python
df.to_excel('Koordinaten_bearbeitet.xlsx')
df.to_csv('data_bearbeitet.csv')
```

## Eingelesene Daten bearbeiten
Wir können jetzt mit dem pandas DataFrame `df` in unserem Python-Script arbeiten.
Beispielsweise können wir alle X-Koordinaten aus der Spalte `X` bearbeiten und dann die neuen Werte in eine neue Spalte `X neu` schreiben.
Falls wir beispielsweise, aus welchem Grund auch immer, alle X-Werte mit 2 multiplizieren möchten und anschliessen den Wert 1000 addieren möchten, und diese Werte dann in der neuen Spalte `X neu` speichern möchten, geht das mit nur einer Zeile:
Das geht dann einfach so:

```python
df['X neu'] = df['X'] * 2 + 1000
```

Damit wird mit nur einer einzelnen Anweisung die Multiplikation und Addition für alle X-Werte vorgenommen. Man braucht dazu also nicht mit einer Schleife über alle Werte zu iterieren.

> **Übung: Excel-File einlesen, bearbeiten und wieder speicherN**
> `DataFrameFilter.py`
> 1. Lies die Datei `../resources/Zufallskoordinaten_WGS84.xlsx` (https://raw.githubusercontent.com/hansmannj/py-tutorial/master/resources/Koordinaten.xlsx) ein.
> 2. Speichere dann in einer neuen Datei `Koordinaten_gefiltert.xlsx` nur eine Untermenge der Koordinaten ab. Beispielsweise kannst Du diejenigen Koordinaten herausfiltern, deren Z-Wert > 1000  und < 2000 ist.
> 3. Zeige dem User an, wieviele Prozent der ursprünglichen Daten innerhalb des von Dir gewählten Z-Werte Intervalls liegen
> 
> Tipp: Im [pandas-Tutorial](https://pandas.pydata.org/docs/getting_started/intro_tutorials/index.html) findest Du Lösungen zu einer ähnlichen Fragestellung, lasse Dich inspirieren. Auch ein Blick in den [User Guide](https://pandas.pydata.org/docs/user_guide/index.html) lohnt sich. Lasse Dich nicht entmutigen, `pandas` ist ein sehr umfangreiches Tool und wir brauchen hier nur einen Bruchteil davon. Viele der von `pandas` gelieferten Funktionen haben eine grosse Anzahl an möglichen Parametern. Meist sind aber nur wenige davon obligatorisch und die vielen Optionen, die es gibt, brauchen wir im Moment noch nicht.

