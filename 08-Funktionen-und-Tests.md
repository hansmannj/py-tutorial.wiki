# Funktionen und Tests

Wie ein Skript als Ganzes dazu dient, wiederkehrende Aufgaben zu automatisieren, dienen Funktionen dazu, wiederkehrende Anweisungsfolgen innerhalb des Skripts zu bündeln.

## Syntax

Die **Syntax**, das heisst die Grammatik der Programmiersprache, sieht allgemein so aus:

```text
objekt.funktion(parameter)
```

Ein konkretes Beispiel:

```python
"hello world".replace("l", "")
```

Das Objekt ist in diesem Fall der String `"hello world"`, die Funktion heisst `replace()` und benötigt zwei Parameter.

## Built-ins

Für die verschiedensten Objektarten bietet Python zahlreiche vorgefertigte Funktionen (**built-in**) an, z.B. `.sum()`, `.upper()`, `.open()`, `.append()` u.v.m.

Wenn eine Funktion keine Parameter benötigt, müssen die Klammern trotzdem geschrieben werden.

## Eigene Funktionen

Häufig kommt es vor, dass für ein ganz spezifisches Problem noch keine Funktion zur Verfügung steht. Mit Python können wir massgeschneiderte Funktionen selber programmieren.

```python
def addition(zahl1: float, zahl2: float) -> float:
    summe = zahl1 + zahl2
    return summe

result = addition(4, 9)
print(result)
```

- Eine Funktion wird immer mit dem Befehl `def`, gefolgt vom Namen und den benötigten Parametern in Klammern definiert.
- Eine Funktion hat meistens einen Rückgabewert, der hinter dem Befehl `return` steht.
- Die Funktion muss im Skript immer definiert werden, _bevor_ sie aufgerufen wird.
- Die **Typ-Hinweise** (`zahl1: float`, `-> float`) sind optional, machen den Code aber lesbarer und helfen der IDE bei der Autovervollständigung.

Ein geo-relevantes Beispiel: eine Funktion berechnet die 2D-Distanz zwischen zwei LV95-Punkten.

```python
import math

def distanz(ost1: float, nord1: float, ost2: float, nord2: float) -> float:
    return math.sqrt((ost2 - ost1) ** 2 + (nord2 - nord1) ** 2)

d = distanz(2600000, 1200000, 2601500, 1201200)
print(f"Distanz: {d:.1f} m")
```

***
_Wenn Funktionen ein komplexeres mathematisches Problem sehr effizient lösen, spricht man häufig von einem **Algorithmus**._
***

## Fehlerbehandlung

Um zu verhindern, dass ein Skript abstürzt - weil der Benutzer eine falsche Eingabe gemacht hat oder weil ein unerwarteter Zustand auftritt - gibt es das Konstrukt der **Fehlerbehandlung**.

```python
try:
    1 / 0
except ZeroDivisionError:
    print("Division durch null ist verboten!")
except Exception as e:
    print("Ein unbekannter Fehler ist aufgetreten:", e)
finally:
    print("Ich werde auf jeden Fall ausgeführt.")
```

- Im `try`-Block steht der Code, der einen Fehler verursachen könnte.
- `except` fängt einen bestimmten Fehlertyp ab. Mit `Exception` fängt man alle Fehler auf.
- `finally` wird immer ausgeführt - egal ob ein Fehler aufgetreten ist oder nicht.

Typisches Anwendungsbeispiel: Benutzereingabe validieren.

```python
def eingabe_als_zahl(aufforderung: str) -> float:
    while True:
        wert = input(aufforderung)
        try:
            return float(wert)
        except ValueError:
            print(f"'{wert}' ist keine gültige Zahl. Bitte erneut eingeben.")
```

> **Übung: Funktion**
> `kreis_funktion.py`
>
> 1. Kopiere das Skript `kreis.py` und speichere es unter `kreis_funktion.py`.
> 2. Erstelle für die Berechnung von Fläche, Umfang und Durchmesser je eine Funktion mit Typ-Hinweisen.
> 3. Schreibe eine Funktion `eingabe_radius()`, die den Benutzer nach einem positiven Radius fragt und die Eingabe mit `try`/`except` auf Gültigkeit prüft.
>
> _Tipp:_
> Nutze für die Gültigkeitsprüfung das Casting (`float()`) und fange `ValueError` ab. Prüfe zusätzlich, ob der Wert positiv ist.

## Tests mit pytest

Wenn wir eigene Funktionen schreiben, wollen wir sicherstellen, dass sie korrekt funktionieren - auch nach späteren Änderungen. Ein Test, der fehlschlägt, ist dabei keine Katastrophe. Er ist eine Erkenntnis. Die Katastrophe war vorher, als der Fehler unentdeckt war.

Dafür gibt es **automatisierte Tests**.

Das beliebteste Test-Werkzeug für Python ist **pytest**. Es ist nicht im Standardpaket enthalten und muss zuerst installiert werden:

```bash
pip install pytest
```

Ein Test ist einfach eine Funktion, deren Name mit `test_` beginnt. pytest findet und führt sie automatisch aus.

```python
# Datei: test_kreis.py
import math
import pytest
from kreis_funktion import calc_diameter, circumference, calc_area

def test_durchmesser():
    assert calc_diameter(5) == 10

def test_umfang():
    assert circumference(1) == pytest.approx(2 * math.pi)

def test_flaeche():
    assert calc_area(2) == pytest.approx(4 * math.pi)
```

Ausführen im Terminal (im selben Ordner wie die Dateien):

```bash
pytest test_kreis.py
```

pytest zeigt für jeden Test, ob er bestanden hat (`.`) oder fehlgeschlagen ist (`F`). Bei einem Fehler wird genau angezeigt, welcher Wert erwartet wurde und welcher tatsächlich zurückgekommen ist.

***
_`assert` ist Pythons eingebaute Prüfung: Wenn der Ausdruck dahinter `False` ergibt, wird ein Fehler ausgelöst. Tests lesen sich fast wie Sätze: „Stelle sicher, dass der Durchmesser bei Radius 5 gleich 10 ist."_

_Bei **Fliesskommazahlen** nie mit `==` vergleichen - `0.1 + 0.2` ergibt intern `0.30000000000000004`, nicht `0.3`. Für floats deshalb `pytest.approx()` verwenden. Bei ganzen Zahlen (`int`) und Strings ist `==` problemlos._
***

> **Übung: Tests schreiben**
> `test_kreis.py`
>
> 1. Stelle sicher, dass `kreis_funktion.py` vorhanden ist.
> 2. Erstelle eine neue Datei `test_kreis.py`.
> 3. Schreibe mindestens drei Testfunktionen für `calc_diameter`, `circumference` und `calc_area`.
> 4. Führe die Tests mit `pytest test_kreis.py` aus.
> 5. Verändere eine Funktion in `kreis_funktion.py` absichtlich falsch - und prüfe, ob pytest den Fehler erkennt.

***

> **Übung: Lottosimulation**
> `lotto.py`
>
> Wie gross ist die Wahrscheinlichkeit, im Schweizer Zahlenlotto 6 Richtige zu haben?
>
> _Tipps:_
>
> - Definiere eine Funktion, die eine Lottoziehung (6 aus 42) simulieren kann.
> - `random.randint(1, 42)` liefert eine Zufallszahl zwischen 1 und 42. (Es braucht ein `import random`.)
> - Denk daran, dass eine Zahl nur einmal gezogen werden kann. Erinnerst Du Dich an `set()`?
> - Erstelle eine einfache Benutzereingabe für die Abgabe der 6 Tipps.
> - Führe Deine Funktion in einer `while`-Schleife solange aus, bis die sechs Zufallszahlen mit den Tipps übereinstimmen.
> - Zähle die Durchläufe.
