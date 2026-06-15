# Benutzereingaben

Ihr habt eure ersten eigenständig laufenden Programme geschrieben. Es ist aber – mit Verlaub – noch sehr langweilig, da es im Ablauf sehr starr ist und der Benutzer keine Möglichkeit hat, mit der Software zu interagieren.  

Ein Skript beginnt meistens mit der Variablendeklaration und -initialisierung. Häufig möchten die Variablenwerte nicht fix als Konstanten ins Skript integriert, sondern dynamisch vom Benutzer eingegeben werden. Diese so genannten Parameter können auf zwei Arten dem Skript übergeben werden:

1. Der Benutzer kennt die benötigten Parameter und gibt die Werte an, _bevor_ er das Skript startet  
2. Das Skript fordert den Benutzer _zur Laufzeit_ auf, eine Eingabe zu tätigen

```python
import sys
user_param = sys.argv[1]
print(f"Deine Eingabe war: {user_param}")
```

```python
user_param = input("Bitte eine Zahl eingeben: ")
print(f"Deine Eingabe war: {user_param}")
```

- Mit dem Befehl `import` können wir die Standardfunktionalität von Python beliebig erweitern. Das Modul `sys` beinhaltet z.B. viele Funktionen des Betriebssystems, um mit diesem kommunizieren zu können.
- Wird das Skript in der Windows Kommandozeile gestartet, werden alle Benutzereingaben in der Liste `sys.argv` gespeichert. Der erste Eintrag (an der nullten Indexposition) ist immer der Dateiname des Skripts selbst. Ab dem zweiten Eintrag (ab Index 1) folgen die Parameter. Wenn es mehrere Parameter gibt, werden diese bei der Eingabe auf der Kommandozeile mit einem Leerschlag getrennt. Enthält der Parameter selber Leerschläge, gehören Anführungszeichen drum.
- [f-strings](https://docs.python.org/3/tutorial/inputoutput.html#formatted-string-literals), wie in `print(f"Deine Eingabe war: {}")` sind eine Möglichkeit, in Strings einen Platzhalter `{}` durch deinen Variablenwert zu ersetzen.
- Der Userinput wird von Python immer als String interpretiert, auch wenn eine Zahl eingegeben wird. Der Input muss also gegebenenfalls zuerst in den richtigen Datentyp gecastet werden.

> **Übung: Benutzereingaben**
> `kreis.py`
>
> Schreibe ein Skript, das folgendes kann:
>
> - Der Benutzer soll einen Radius als Parameter eingeben
> - Das Skript berechnet Durchmesser, Umfang und Fläche des Kreises
>
> _Tipps_:
>
> - Entscheide selber, ob du `input()` oder `sys.argv[]` einsetzen möchtest.
> - Importiere das Modul `math` und nutze die Konstante `pi` für die Kreiszahl.

***

> **Übung: Koordinateneingabe**
> `koordinaten_input.py`
>
> Schreibe ein Skript, das den Benutzer nach LV95-Koordinaten (Ostwert und Nordwert) fragt und diese dann formatiert ausgibt.
>
> - Gib die Koordinaten im Format `E 2'600'000 / N 1'200'000` aus.
> - Gib zusätzlich aus, ob der Punkt grob innerhalb der Schweiz liegt (LV95: ca. E 2'480'000–2'840'000, N 1'070'000–1'300'000).
>
> _Tipps:_
>
> - Der Userinput ist immer ein String — denke an `float()` oder `int()` zum Umwandeln.
> - Zahlen lassen sich mit f-strings und dem Format-Code `:,.0f` mit Tausendertrennzeichen ausgeben:
>   `f"{wert:,.0f}"` — ersetze das Komma bei Bedarf mit einem Apostroph über `str.replace()`.
