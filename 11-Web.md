# Web

## Dienste

Im Internet finden sich unendlich viele Daten und Dienste, die wir downloaden oder anzapfen können, um eine bestimmte Anforderung zu lösen.  

In der GIS-Welt müssen z.B. häufig Koordinaten von einem System in ein anderes umgerechnet werden. Den Algorithmus zur Transformation müssen wir nicht selber entwickeln, sondern können dazu einen Dienst im Internet nutzen.  

## Requests

Die swisstopo stellt z.B. einen Dienst (Service) zur Verfügung, mit dem solche Koordinatentransformationen vorgenommen werden können.
https://www.swisstopo.admin.ch/de/karten-daten-online/calculation-services/m2m.html  

Auf der Webseite heisst es sinngemäss (Details siehe [Dokumentations-PDF](https://www.swisstopo.admin.ch/content/swisstopo-internet/de/online/calculation-services/m2m/_jcr_content/contentPar/tabs/items/dokumente_und_publik/tabPar/downloadlist/downloadItems/54_1489059076274.download/Report16-03.pdf)), dass wir über eine bestimmte URL mit der Übergabe der Parameter `easting` und `northig` die umgerechneten Koordinaten erhalten.  

Anhand des aufgeführten Beispiels wissen wir, dass unsere URL so aussehen muss:  
https://geodesy.geo.admin.ch/reframe/wgs84tolv03?easting=7.452&northing=46.928&format=json  

Im Browserfenster sehen wir nun das Resultat  
`{"easting": "601017.990423179", "northing": "197433.9052806796"}`

Nun gilt es das, was wir im Internetbrowser können, mit Python nachzustellen. 
Wir basteln die URL mit den Parametern zusammen zusammen und verwenden Variablen für die Koordinaten.

***
_Für die Kommunikation mit dem Internet ist das Modul `requests` bestens geeignet.  
Dieses ist nicht im Standardpaket von Python enthalten und muss zuerst installiert werden._  

Glücklicherweise befinden sich in unserem Github-Repository eine [Konfigurationsdatei](https://github.com/hansmannj/py-tutorial/blob/master/Pipfile) für eine _virtuelle Umgebung_.
Eine _virtuelle Umgebung_ bietet uns die Möglichkeit, für unser Python-Projekt alle Details und benötigten Pakete zu installieren, die wir brauchen.
Das ist praktisch, wenn man an vielen verschiedenen Python-Projekten arbeitet, in denen man z.B. unterschiedliche Python-Versionen oder verschiedene Pakete benötigt. Man kann dann für jedes einzelne Projekt eine separate _virtuelle Umgebung_ erstellen.
Wer mehr dazu wissen möchte, kann z.B. hier nachschauen: https://pipenv.pypa.io/en/latest/.

In der Konfigurationsdatei sind alle Pakete, die wir im Laufe unseres Kurses benötigen, bereits aufgelistet.
Mit `pipenv install --dev` können wir sie in einem Schritt installieren. Es kann sein, dass wir zuvor noch `pipenv` selbst installieren müssten.
Das würde mit `pip install pipenv` funktionieren.

_Innerhalb des Bundesnetzes erscheinen u.U. Fehlermeldungen, und/oder das Package kann gar nicht installiert werden._  
_Falls das so ist, bitte bei mir melden. Dann können wir das gemeinsam lösen._

***

```python
import requests

e = 2600000
n = 1200000

service = "https://geodesy.geo.admin.ch/reframe/lv95towgs84"

parameter = {"easting": e,
             "northing": n,
             "format": "json"}

response = requests.get(url=service, params=parameter, verify=False)
result = response.json()

print(result["easting"])
print(result["northing"])
```

***
_Auch beim Ausführen des Skriptes kann es innerhalb des Bundesnetzes zu Problemen kommen._  
_Die Übungsleitung kann euch auch hier gerne helfen._
***

> **Übung: Koordinatentransformation**  
> `koordinaten.py`
>
> Das Gebäude von swisstopo hat die WGS84-Koordinaten 46.928°N 7.452°E. Unser Schulungsgebäude liegt bei der LV03-Koordinate 600050m 198760m.
>
> - Wie weit sind die beiden Gebäude (Luftlinie) voneinander entfernt?
> - Runde das Resultat auf 10m genau
>
> _Tipps:_
>
> - gehe schrittweise vor
> - programmiere zuerst die Transformation
> - berechne danach die Distanz (Pythagoras)
>
***
> **Übung: Webdienste BGDI**  
> `adresse.py`
>
> 1. Studiere die Dokumentation zu den Webdiensten der Bundes-Geodateninfrastruktur.  
> https://api3.geo.admin.ch/services/sdiservices.html#search  
> 2. Versuche zu einer beliebigen Adresse die Koordinaten zu erhalten.  
> https://api3.geo.admin.ch/rest/services/api/SearchServer?searchText=wabern&type=locations