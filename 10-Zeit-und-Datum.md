# Zeit und Datum

Zeit und Datum bilden eigene Datentypen, mit denen wir ganz spezifische Berechnungen anstellen können.  
Dazu wird die Standardfunktionalität von Python mit dem Modul `time` erweitert.  

***
_Python enthält weitere Module für Datum und Zeit, wie `datetime` oder `calendar`. Für uns reicht aber vorerst `time`._
***

## The Epoch

Berechnungen mit Zeit und Datum können sehr kompliziert sein. In vielen Programmiersprachen hat man sich deshalb darauf geeinigt, einen Zeitpunkt anhand der verstrichenen Sekunden seit dem 1. Januar 1970 (**since the Epoch**) anzugeben.  
Auf diese Weise lassen sich verschiedene Zeiten und Zeitdifferenzen am einfachsten berechnen.  

## Zeit-Tupel

In Python gibt es zudem das Zeit-Tupel, das immer aus den folgenden neun Elementen besteht:

- die ersten drei Elemente (0 bis 2) liefern Jahr, Monat und Tag
- die nächsten drei Elemente (3 bis 5) liefern Stunde, Minute und Sekunde
- das nächste Element (6) stellt den Wochentag von 0 bis 6 bereit.
- die laufende Nummer des Tages innerhalb eines Jahres wird von Element 7 geliefert.
- Informationen über den Status der Sommerzeit liefert das letzte Element 8.

## Berechnungen

Wenn wir die Konvertierung zwischen Zeit-Tupel und Sekunden seit 1970 beherrschen, können wir umfangreiche Zeitberechnungen vornehmen.  
Dank spezieller Funktionen können wir Zeiten auch von und nach Text konvertieren.

```python
import time

# Aktuelle Zeit in Sekunden seit 'the Epoch'
print(time.time())

# Aktuelle Zeit als Tupel, und einzelne Elemente daraus
print(time.localtime())
print(time.localtime().tm_mon)  # Monat
print(time.localtime().tm_mday)  # Tag

# Umwandlung von Sekunden seit 'the Epoch' in Zeit-Tupel
print(time.localtime(100000))

# Umwandlung von Text, das einem bestimmten Muster entspricht, in Zeit-Tupel
print(time.strptime("02.05.2016", "%d.%m.%Y"))

# Umwandlung eines Zeit-Tupels in Sekunden
print(time.mktime((2016, 4, 29, 0, 0, 0, 4, 120, -1)))

# Umwandlung von Text in Sekunden seit 'the Epoch'
print(time.mktime(time.strptime("29.04.2016", "%d.%m.%Y")))
```

In der Funktion `strptime()` werden für das Datumsformat Platzhalter verwendet.  
Auch für die individuelle Ausgabe am Bildschirm können diese Platzhalter zusammen mit der Funktion `strftime()` eingesetzt werden.  
Aus einem Zeit-Tupel können wir ein bestimmtes Element über den Index oder über das Schlüsselwort ansprechen.   

Ausführliche Übersicht: https://docs.python.org/3/library/time.html

> **Übung: Geburtstag**  
> `geburtstag.py`
>
> Schreibe ein Programm mit interaktiver Benutzereingabe, das folgende Fragen beantwortet:
>
> - An welchem Wochentag wurdest du geboren?
> - An welchem Wochentag feierst du deinen 30. Geburtstag?
