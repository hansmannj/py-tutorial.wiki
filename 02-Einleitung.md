# Einleitung

## Python

Python ist eine einfach zu lernende, aber mächtige Programmiersprache mit einer eleganten Syntax. Als **interpretierte Sprache** ist sie sowohl für Skripte als auch für die Erweiterung von anpassbaren Applikationen hervorragend geeignet.
Die aktuelle Version für Windows findet man hier: [https://www.python.org/downloads/windows/](https://www.python.org/downloads/windows/) (für den Kurs verwenden wir die neuste "Stable Release", dort auf "Download Windows Installer (64-bit)" klicken).
ACHTUNG: Bitte bei der Installation die entsprechenden Optionen auswählen, dass `pip` mit installiert wird und dass die Option `Add Python to environment variables` ausgewählt ist. Das erspart uns im Laufe des Kurses einige Probleme ;-)

***
_Dieses Tutorial behandelt Python in der Version 3.9. Einzelne Beispiele, insbesondere jene aus Kapitel Grafische Benutzeroberflächen sind nicht mit älteren Versionen (2.7.x) kompatibel._
***

## Prozesse

Programmieren ist nichts anderes, als einen Arbeitsablauf (**Prozess**) aufzuschreiben. Ein Prozess ist eine Menge an Schritten, denen Du folgen musst, um eine Aufgabe auszuführen.
Ohne einen Ablaufplan können Computer keine Aufgaben ausführen. Als Programmierer musst Du dem Computer sagen, welche Schritte er ausführen soll, in welcher Reihenfolge und wie oft er sie ausführen soll, und Du musst ihn auf alle Ausnahmen, die auftreten und zu einem Fehler führen können, vorbereiten. Alle diese Informationen sind in einem Programm (Software, Skript, App, Anwendung) beschrieben.

***
_Ein Programm ist ein festgeschriebener Arbeitsablauf, den Du verwendest, um dem Computer zu sagen, was er machen soll, wann er es machen soll und wie er es machen soll.
Legen wir los und sagen unserem Computer, was er zu tun hat._
***

## Die Kommandozeile

In der Einleitung stand, dass Python eine interpretierte Sprache ist. Dies bedeutet, dass der geschriebene Programmcode nicht zuerst in unleserlichen binären Computercode (`001011001010`) übersetzt (kompiliert) werden muss, sondern dass der menschenlesbare Code direkt ausgeführt (interpretiert) wird. Python unterscheidet sich dadurch von anderen Programmiersprachen wie z.B. Java oder C#.

> **Übung: Erste Schritte**  
>
> Suche im Windows-Startmenu nach _Python command line_ und starte die Kommandozeile.  
> ![startmenu](https://github.com/hansmannj/py-tutorial/blob/master/screenshots/startmenu.png)
> ![commandline](https://github.com/hansmannj/py-tutorial/blob/master/screenshots/commandline.png)
>
> Nun können wir unsere Anweisungen in Textform eingeben.
> Tippe nacheinander folgende Befehle ein, bestätige jeweils mit Enter.
>
> `'hello world'`  
> `1234`  
> `1 + 2 + 3 + 4`  
> `'1' + '2' + '3' + '4'`  
> `1 + 2 + '3' + '4'`  
> `text1 = 'hello'`  
> `text2 = 'world'`  
> `text1 + text2`  
> `zahl1 = 123`  
> `zahl2 = 987.654`  
> `zahl1 – zahl2`  
> `zahl1 + text1`  
> `print(text1)`  
> `str(zahl2) + text1.upper()`  
> `text1.replace('o', 'OO')`  
> `text1.replace('o', 'O'*zahl1)`  
> `round(zahl2, 0)`  
> `int(zahl2) #hello world`  
> `text2[2]`  
> `TEXT2`  
> `(text1 + text2)[3:-3]`  
> `3/2`  
> `3//2`  
> `3/2.0`  
> `3/0`  
> Mit dem Befehl `exit()` kannst Du die Kommandozeile schliessen.
