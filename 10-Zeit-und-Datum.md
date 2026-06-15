# Zeit und Datum

Zeit und Datum bilden eigene Datentypen, mit denen wir ganz spezifische Berechnungen anstellen können. Dazu wird die Standardfunktionalität von Python mit dem Modul `time` erweitert.

In der Geoinformatik begegnen uns Zeitstempel ständig: Messungen haben Aufnahmedaten, GPS-Empfänger liefern Zeitstempel, Geodatensätze enthalten Metadaten mit Erstellungs- und Änderungsdaten.

## The Epoch

Berechnungen mit Zeit und Datum können sehr kompliziert sein. In vielen Programmiersprachen hat man sich deshalb darauf geeinigt, einen Zeitpunkt anhand der verstrichenen Sekunden seit dem 1. Januar 1970 (**since the Epoch**) anzugeben. Auf diese Weise lassen sich Zeitdifferenzen einfach berechnen.

## Zeit-Tupel

In Python gibt es das Zeit-Tupel, das immer aus neun Elementen besteht:

- Elemente 0–2: Jahr, Monat, Tag
- Elemente 3–5: Stunde, Minute, Sekunde
- Element 6: Wochentag (0 = Montag)
- Element 7: Laufende Nummer des Tages im Jahr
- Element 8: Sommerzeit-Status

## Berechnungen

```python
import time

# Aktuelle Zeit in Sekunden seit der Epoch
print(time.time())

# Aktuelle Zeit als Tupel
print(time.localtime())
print(time.localtime().tm_year)   # Jahr
print(time.localtime().tm_mon)    # Monat

# Text → Zeit-Tupel
aufnahme = time.strptime("15.03.2024 09:30", "%d.%m.%Y %H:%M")

# Zeit-Tupel → Sekunden
sekunden = time.mktime(aufnahme)

# Wie viele Tage ist diese Messung her?
jetzt = time.time()
tage = (jetzt - sekunden) / 86400
print(f"Messung ist {tage:.0f} Tage alt")

# Ausgabe formatieren
print(time.strftime("%A, %d. %B %Y", aufnahme))
```

***
_Ausführliche Übersicht aller Formatcodes: [Python time-Modul Dokumentation](https://docs.python.org/3/library/time.html)_
***

> **Übung: Geburtstag**
> `geburtstag.py`
>
> Schreibe ein Programm mit interaktiver Benutzereingabe, das folgende Fragen beantwortet:
>
> - An welchem Wochentag wurdest Du geboren?
> - An welchem Wochentag feierst Du Deinen 30. Geburtstag?

***

> **Übung: Datensatz-Alter**
> `datensatz_alter.py`
>
> In der Geomatik wird oft angegeben, wann ein Datensatz erstellt oder zuletzt aktualisiert wurde.
>
> Schreibe ein Skript, das:
>
> 1. Den Benutzer nach dem Aufnahmedatum eines Datensatzes fragt (Format: `TT.MM.JJJJ`).
> 2. Berechnet, wie viele Tage der Datensatz alt ist.
> 3. Eine Warnung ausgibt, falls der Datensatz älter als 365 Tage ist:
>    `"Achtung: Datensatz ist älter als 1 Jahr – bitte auf Aktualität prüfen."`
>
> _Tipp:_ Nutze `try`/`except` um ungültige Datumseingaben abzufangen.
