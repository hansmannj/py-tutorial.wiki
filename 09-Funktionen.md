# Funktionen

Wie ein Skript als Ganzen dazu dient, wiederkehrende Aufgaben zu automatisieren, dienen Funktionen dazu wiederkehrende Anweisungsfolgen innerhalb des Skripts zu bündeln.  
Das tönt komplizierter als es ist, und wir sind bisher auch schon zahlreichen Funktionen begegnet.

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
# Definition
def addition(zahl1, zahl2):
    summe = zahl1 + zahl2
    return summe

# Aufruf
result = addition(4, 9)
print(result)
```

- Eine Funktion wird immer mit dem Befehl `def`, gefolgt vom Namen und den benötigten Parametern in Klammern definiert.
- Eine Methode hat meistens einen Rückgabewert, der hinter dem Befehl `return` steht.
- Die Methode muss im Skript immer definiert werden, _bevor_ sie aufgerufen wird.

Das Beispiel oben veranschaulicht zwar den Aufbau einer Funktion, sie ergibt aber wenig Sinn, da wir genauso schreiben könnten `print(4 + 9)`.

Das folgende Beispiel ist schon viel sinnvoller. Die Funktion prüft, ob eine Zahl eine Primzahl ist.

```python
def primzahl(zahl):
    if zahl < 2:
        return False
    else:
        for i in range(2, zahl):
            if zahl % i == 0:
                return False
    return True


print(primzahl(37))
```

- Der Operator `%` (modulo) liefert den Rest einer Division
- Wird innerhalb einer Funktion der Befehl `return` erreicht, endet die Funktion sofort (ähnlich `break` bei den Schleifen)

***
_Wenn Funktionen ein komplexeres mathematisches Problem sehr effizient lösen, spricht man häufig von einem **Algorithmus**._  
_Obiges Beispielskript zu den Primzahlen liefert zwar korrekte Resultate, ist aber wenig effizient. Sieht jemand, warum?_
***
> **Übung: Funktion**  
> `kreis_funktion.py`
>
> 1. Kopiere das Skript `kreis.py` und speichere es unter `kreis_funktion.py`
> 2. Erweitere das neue Skript, dass du für die Berechnung von Fläche, Umfang und Durchmesser je eine Funktion erstellst und dann aufrufst.
> 3. Schreibe zudem eine neue Funktion, die die Benutzereingabe auf Gültigkeit prüft (z.B. Zahlen und keine Buchstaben), bevor sie verarbeitet wird.
>
> _Tipp:_  
> Nutze für die Gültigkeitsprüfung das _Casting_ und das Konzept der Fehlerbehandlung `try`/`except`.
***

## Tests mit pytest

Wenn wir eigene Funktionen schreiben, wollen wir sicherstellen, dass sie korrekt funktionieren — auch nach späteren Änderungen. Dafür gibt es **automatisierte Tests**.

Das beliebteste Test-Werkzeug für Python ist **pytest**. Es ist nicht im Standardpaket enthalten und muss zuerst installiert werden:

```bash
pip install pytest
```

Ein Test ist einfach eine Funktion, deren Name mit `test_` beginnt. pytest findet und führt sie automatisch aus.

```python
# Datei: test_kreis.py
import math
from kreis_funktion import calc_diameter, circumference, calc_area

def test_durchmesser():
    assert calc_diameter(5) == 10

def test_umfang():
    assert round(circumference(1), 4) == round(2 * math.pi, 4)

def test_flaeche():
    assert round(calc_area(2), 4) == round(4 * math.pi, 4)
```

Ausführen im Terminal (im selben Ordner wie die Dateien):

```bash
pytest test_kreis.py
```

pytest zeigt für jeden Test, ob er bestanden hat (`.`) oder fehlgeschlagen ist (`F`). Bei einem Fehler wird genau angezeigt, welcher Wert erwartet wurde und welcher tatsächlich zurückgekommen ist.

***
_`assert` ist Pythons eingebaute Prüfung: Wenn der Ausdruck dahinter `False` ergibt, wird ein Fehler ausgelöst. Tests lesen sich fast wie Sätze: „Stelle sicher, dass der Durchmesser bei Radius 5 gleich 10 ist."_
***

> **Übung: Tests schreiben**
> `test_kreis.py`
>
> 1. Stelle sicher, dass `kreis_funktion.py` aus der vorherigen Übung vorhanden ist.
> 2. Erstelle eine neue Datei `test_kreis.py` im selben Ordner.
> 3. Schreibe mindestens drei Testfunktionen für `calc_diameter`, `circumference` und `calc_area`.
> 4. Führe die Tests mit `pytest test_kreis.py` aus.
> 5. Verändere eine Funktion in `kreis_funktion.py` absichtlich so, dass sie falsch rechnet — und prüfe, ob pytest den Fehler entdeckt.
>
> _Tipp_: Bei Fliesskommazahlen nie mit `==` vergleichen, sondern mit `round()` oder `pytest.approx()`:
>
> ```python
> assert circumference(1) == pytest.approx(2 * math.pi)
> ```

***
> **Übung: Lottosimulation**  
> `lotto.py`
>
> Wie gross ist die Wahrscheinlichkeit, im Schweizer Zahlenlotto 6 Richtige zu haben?
>
> _Tipps:_
>
> - Definiere eine Funktion, die eine Lottoziehung (6 aus 42) simulieren kann
> - `random.randint(1, 42)` liefert eine Zufallszahl zwischen 1 und 42. (Es braucht also ein `import random` im Script).
> - Denk daran, dass eine Zahl zur einmal gezogen werden kann. Erinnerst du dich an `set()`?
> - Erstelle eine einfache Benutzereingabe für die Abgabe der 6 Tipps. Alternativ kannst du die Tippabgabe auch duch den Zufallsgenerator simulieren
> - Führe deine Funktion in einer `while`-Schleife solange aus, bis die sechs Zufallszahlen mit den eingegebenen Tipps übereinstimmen
> - Zähle die Durchläufe
