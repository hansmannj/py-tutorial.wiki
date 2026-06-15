# Grundlagen

## Datentypen und Operatoren

Jede Eingabe wird von Python einem **Datentyp** zugeordnet. Es gibt Texte (_strings_) und Zahlen (_integers_ und _floats_). Daneben gibt es noch eine ganze Reihe weiterer Datentypen, von denen wir später noch einige kennen lernen werden.  
Jeder Datentyp hat bestimmte Eigenschaften und lässt nur gewisse **Operationen** zu.

### Mathematische Grundoperatoren

Mit Zahlen können wir rechnen, sie runden oder eine Fliesskommazahl in eine Ganzzahl umwandeln.

```python
2 * 3 + 4 - (5 / 6)
2 * (3 + 4) - 5 / 6
2 ** 2  # Potenz
5 / 3  # Dezimaldivision
5 // 3  # Ganzzahldivision
5 % 3  # Modulo, liefert den Rest einer Division
int(3.414)  # Fliesskommazahl nach Integer casten
```

### Textoperatoren

Texte (immer mit Hochkommata gekennzeichnet) können wir mit `+` zusammenfügen (_concatenate_), mit `*` vervielfachen, in Grossbuchstaben umwandeln, Buchstaben austauschen oder einen Auszug (_substring_) davon anzeigen u.v.m.

```python
"text1"*4 + "text2"[1:3] + "text3".upper()

text = "123456"
zahl = 123456
text + str(zahl)
```

## Variablen

Alle Datentypen können wir in eine **Variable** zwischenspeichern. Dazu wählen wir einen beliebigen Variablennamen (**deklarieren**, z.B. `text1`), und weisen einen Wert zu (**initialisieren**).  
Wir können diesen Wert zu einem beliebigen Zeitpunkt wieder aufgreifen, indem wir ihn über seinen Variablennamen aufrufen.

Als Geomatiker:in begegnen uns Koordinaten ständig. Hier ein konkretes Beispiel mit LV95-Koordinaten und einer Höhenangabe:

```python
ost = 2600000.0      # LV95 Ostwert in Meter
nord = 1200000.0     # LV95 Nordwert in Meter
hoehe = 534.2        # Höhe über Meer in Meter
punktname = "Bern"   # string

print(punktname + " liegt auf " + str(hoehe) + " m.ü.M.")
print(f"{punktname} liegt auf {hoehe} m.ü.M.")  # modernere Schreibweise mit f-string
```

Beachte: `ost` und `nord` sind `float`-Werte (Dezimalzahlen), `hoehe` ebenfalls, `punktname` ist ein `string`. Für eine Textausgabe braucht es `str()`, um Zahlen in Text umzuwandeln – oder besser: einen **f-string** (mit `f` vor den Anführungszeichen), der das automatisch erledigt.
***

- _Python ist **case sensitive**. Also immer aufpassen mit Gross- und Kleinschreibung_
- _Bei Operationen mit verschiedenen Datentypen ist Vorsicht geboten. Manchmal ist eine Typenumwandlung (casting) notwendig._
- _Mit `#` können wir Kommentare einfügen, die von Python ignoriert werden._

***
Ein für den Ablauf eines Programms unentbehrlicher Datentyp ist der _Boolean_. Dieser Datentyp kann nur zwei verschiedene Werte annehmen, nämlich `True` und `False`. Insbesondere bei Verzweigungen haben Boolesche Werte grosse Bedeutung.

## Programmierparadigmen

Wir haben gelernt, dass ein Programm eine Menge an Schritten ist, die ein Computer auszuführen hat, um eine bestimmte Aufgabe zu erledigen. Abgesehen davon, dass wir mit dem Computer in einer für ihn verständlichen Sprache kommunizieren müssen (in unserem Fall Python), ist es uns weitgehend freigestellt, nach welchem Paradigma (Denkmuster) wir das tun möchten.  

Am eingängigsten für Programmier-Newbies und daher auch erste Wahl in diesem Kurs ist sicherlich die **Imperative Programmierung**: Die Befehlsabfolge eines Skripts wird gradlinig – mit grösseren oder kleineren Umwegen – von oben nach unten abgearbeitet.  

Im Kapitel zu den Grafischen Benutzeroberflächen werden wir einen kleinen Einblick ins Paradigma der **Objektorientierten Programmierung** (OOP) erhalten. Vorweg werden jetzt schon einmal ein paar wichtige Begriffe eingeführt, die uns immer wieder begegnen:
Eine Variable eines bestimmten Typs ist immer ein **Objekt**. Dieses hat spezifische **Eigenschaften** und **Fähigkeiten**. Ein Objekt wird immer nach einer exakten Bauanleitung erstellt. Diese Anleitung nennt man **Klasse** (``class``), die Erstellung **Instanziierung**.
In der realen Welt wäre also ein Schokoladenkuchen (=Objekt) ein nach einem bestimmten Rezept (=Klasse) zubereitetes (=instanziiertes) Gebäck.
