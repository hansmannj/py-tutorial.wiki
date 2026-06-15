# Hilfreiche Tools

In Kapitel 12 habt ihr pandas bereits im Einsatz gesehen: `pd.read_csv()` zum Laden von `messpunkte.csv`, `df["ost"]` zum Zugriff auf eine Spalte, und als Grundlage für den GeoDataFrame. Jetzt schauen wir pandas selbst genauer an - denn es kann noch viel mehr, und es ist eines der meistgenutzten Werkzeuge im Python-Ökosystem.

## pandas

Das [pandas-Projekt](https://pandas.pydata.org/) hilft beim Einlesen, Analysieren und Bearbeiten von tabellarischen Daten - Excel, CSV, und vieles mehr. Als Geomatiker:in begegnet es einem ständig: Attributtabellen, Messdaten, Koordinatenlisten, Exportdateien aus Totalstationen.

### Daten einlesen

```python
import pandas as pd

df_excel = pd.read_excel("Koordinaten.xlsx")
df_csv = pd.read_csv("messpunkte.csv")  # kennen wir schon aus Kapitel 8 und 12
```

`import ... as ...` erlaubt es, dem Modul einen kürzeren Alias zu geben. `df` steht für _DataFrame_ - die zentrale Datenstruktur in pandas. Ein GeoDataFrame aus Kapitel 12 ist übrigens ein spezieller DataFrame - mit Geometriespalte obendrauf.

### Daten bearbeiten

```python
# Neue Spalte berechnen: Höhe in Fuss
df_csv["hoehe_ft"] = df_csv["hoehe"] * 3.28084

# Filtern: nur Punkte über 1000 m
hochpunkte = df_csv[df_csv["hoehe"] > 1000]

# Ergebnis speichern
hochpunkte.to_csv("hochpunkte.csv", index=False)
```

Mit einer einzigen Anweisung wird die Operation für alle Zeilen gleichzeitig ausgeführt - keine Schleife nötig.

***

> **Übung: Excel-Filter**
> `DataFrameFilter.py`
>
> 1. Lies die Datei [`Zufallskoordinaten_WGS84.xlsx`](https://raw.githubusercontent.com/hansmannj/py-tutorial/master/resources/Zufallskoordinaten_WGS84.xlsx) ein.
> 2. Filtere alle Koordinaten heraus, deren Z-Wert zwischen 1000 und 2000 liegt.
> 3. Speichere die Teilmenge in `Koordinaten_gefiltert.xlsx`.
> 4. Gib aus, wie viel Prozent der ursprünglichen Daten innerhalb des Intervalls liegen.
>
> _Tipp:_ Mit `df.shape[0]` erhältst Du die Anzahl Zeilen eines DataFrames. Im [pandas-Tutorial](https://pandas.pydata.org/docs/getting_started/intro_tutorials/index.html) findest Du Lösungsansätze für ähnliche Fragestellungen.

## Jupyter Notebooks

In [Jupyter Notebooks](https://jupyter.org/) kann man Python-Code in einzelnen, ausführbaren Zellen schreiben und direkt mit Erklärungstext mischen. Das ist ideal, um Analysen zu dokumentieren, Zwischenergebnisse schnell zu prüfen und Ergebnisse zu präsentieren.

```bash
pip install jupyter
jupyter notebook
```

Es öffnet sich ein Browserfenster. Dort kannst Du ein neues Notebook anlegen. Einzelne Zellen führst Du mit `Shift + Enter` aus.


## Profillinie - alles kombiniert

> **Übung: Profillinie von Bern nach Locarno**
> `profillinie.py`
>
> In dieser Übung kannst Du alles einsetzen, was Du in den letzten Tagen gelernt hast: Funktionen, Webdienste, pandas, folium und matplotlib.
>
> Erstelle ein Höhenprofil auf einer Linie zwischen Bern (`2598633, 1200386`) und Locarno (`2711536, 1113566`) in LV95:
>
> 1. Schreibe eine Funktion, die `n` gleichmässig verteilte Punkte auf der Linie berechnet und für jeden Punkt die Höhe über den [swisstopo Höhendienst](https://api3.geo.admin.ch/services/sdiservices.html) abfragt. Die Funktion soll einen pandas DataFrame mit X, Y, Z zurückgeben. (Bitte `n` klein halten - max. 20 Punkte.)
> 2. Plotte das Höhenprofil mit matplotlib und speichere es als Bild.
> 3. Stelle die Profillinie auf einer folium-Karte dar. Müssen die Koordinaten dafür umgewandelt werden?
