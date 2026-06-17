# Web

## Dienste

Im Internet finden sich unendlich viele Daten und Dienste, die wir downloaden oder anzapfen können, um eine bestimmte Anforderung zu lösen.  

In der GIS-Welt müssen z.B. häufig Koordinaten von einem System in ein anderes umgerechnet werden. Den Algorithmus zur Transformation müssen wir nicht selber entwickeln, sondern können dazu einen Dienst im Internet nutzen.  

## Requests

Die swisstopo stellt z.B. einen Dienst (Service) zur Verfügung, mit dem solche Koordinatentransformationen vorgenommen werden können.
[siehe hier](https://backend.swisstopo.admin.ch/fileservice/sdweb-docs-prod-swisstopoch-files/files/2023/11/14/92c9a7d7-25b3-4f83-89d1-beac4d04ea9b.pdf).

Auf der Webseite heisst es sinngemäss (Details siehe [Dokumentations-PDF](https://backend.swisstopo.admin.ch/fileservice/sdweb-docs-prod-swisstopoch-files/files/2023/11/14/92c9a7d7-25b3-4f83-89d1-beac4d04ea9b.pdf)), dass wir über eine bestimmte URL mit der Übergabe der Parameter `easting` und `northig` die umgerechneten Koordinaten erhalten.  

Anhand des aufgeführten Beispiels wissen wir, dass unsere URL so aussehen muss:

[https://geodesy.geo.admin.ch/reframe/wgs84tolv95?easting=7.452&northing=46.928&format=json](https://geodesy.geo.admin.ch/reframe/wgs84tolv95?easting=7.452&northing=46.928&format=json)

Im Browserfenster sehen wir nun das Resultat:
`{"easting": "2601018.021312031", "northing": "1197433.9399404076"}`

Nun gilt es das, was wir im Internetbrowser können, mit Python nachzustellen.
Wir basteln die URL mit den Parametern zusammen zusammen und verwenden Variablen für die Koordinaten.

***
_Für die Kommunikation mit dem Internet ist das Modul `requests` bestens geeignet.
Dieses ist nicht im Standardpaket von Python enthalten und muss zuerst installiert werden._

### Virtuelle Umgebung mit uv

Eine **virtuelle Umgebung** hält alle installierten Pakete eines Projekts sauber getrennt voneinander. So kann man für jedes Projekt eigene Pakete und Versionen haben, ohne dass sie sich gegenseitig in die Quere kommen.

Wir nutzen dafür **uv** - ein modernes, sehr schnelles Werkzeug (ersetzt das ältere `pipenv` / `virtualenv`).

**Installation von uv** (einmalig):

```bash
pip install uv
```

**Virtuelle Umgebung anlegen und Pakete installieren:**

```bash
# Virtuelle Umgebung erstellen (erstellt einen Ordner .venv im Projektordner)
uv venv

# Umgebung aktivieren
# Windows (PowerShell):
.venv\Scripts\activate
# macOS / Linux:
source .venv/bin/activate

# Paket installieren
uv pip install requests

# Zum Feierabend: Umgebung deaktivieren
deactivate
```

***
_Falls das Aktivierungsscript unter Windows aus Sicherheitsgründen blockiert wird, im VSCode-Terminal eingeben:_

```bash
Set-ExecutionPolicy Unrestricted -Scope Process
```

_Dann erneut `.venv\Scripts\activate` ausführen._
***

***
_**Innerhalb des Bundesnetzes** (Bundesnetz) kann es sein, dass uv den Proxy nicht automatisch erkennt und die Installation fehlschlägt. In diesem Fall die Proxy-Einstellung einmalig im Terminal setzen, bevor `uv pip install` aufgerufen wird:_

```bash
# Windows (PowerShell)
$env:UV_HTTP_PROXY = "http://proxy-bvcol.admin.ch:8080"
$env:UV_HTTPS_PROXY = "http://proxy-bvcol.admin.ch:8080"

# Linux / macOS
export UV_HTTP_PROXY=http://proxy-bvcol.admin.ch:8080
export UV_HTTPS_PROXY=http://proxy-bvcol.admin.ch:8080
```

_Alternativ liegt im Kursrepository unter `resources/pip.ini` eine Konfigurationsdatei für `pip`, falls Pakete direkt mit `pip install` installiert werden._
***

Wer ohne virtuelle Umgebung arbeiten möchte, kann Pakete auch direkt installieren:

```bash
pip install requests
```

Dann in VS Code sicherstellen, dass der richtige Python-Interpreter ausgewählt ist (unten links in der Statusleiste).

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
> Das Gebäude von swisstopo hat die WGS84-Koordinaten 46.928°N 7.452°E. Unser Schulungsgebäude liegt bei der LV95-Koordinate 259971 6m 1198800m.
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
> 1. Studiere die [Dokumentation zu den Webdiensten der Bundes-Geodateninfrastruktur](https://api3.geo.admin.ch/services/sdiservices.html#search).
> 2. Versuche zu einer beliebigen Adresse die Koordinaten zu erhalten.
>    Beispiel-URL: [SearchServer?searchText=wabern&type=locations](https://api3.geo.admin.ch/rest/services/api/SearchServer?searchText=wabern&type=locations)
