## Hintergrund & allgemeine Infos
* Projektpartner: junger Landwirt
* Familie hat 200ha Land mit Weizen (Winter-, Sommerweizen etc.)
* möchte Übersicht erhalten -> nutzt dafür verschiedene Apps und Tools
* Problem: kein Tool, um herauszufinden wie man bestimmte Krankheiten, Schäden oder Trockenheiten erkennen kann
* hat bereits Drohnen (DGI) verwendet, um das Land zu analysieren statt zu scouten (=das Feld abzufahren)
* Leaf-Leet Anbindung zu der Map/Smart Farm-Anwendung 
* Infra-rot und RGB-Bilder aufgenommen mit Drohne
* Bilder als Tiff-Datei herunterladbar

Ziel: Schäden sollen automatisiert bspw. durch Segmentierung oder Object Detection erkannt werden + wie sehr breiten diese sich aus (über mehrere Tage und Wochen)

🎯Machine-Learning Pipeline zur Erkennung von Mäuseschäden

**Was ist bereits passiert?**
* preprocessing: Bilder croppen (nur relevante Teile der Map rausschneiden- !! hard gecoded)
* rasterio library zum croppen

* nach croppen kann man es in kleinere Region teilen
* tiles eingeteilt train, test, valid (Split 80:10:10)
* tiles in cvat reingeladen und annotiert
* pytorch verwendet
* dataloader (Export von CVAT ist in coco-Dateiformat -> pytorch muss es umwandeln, da bspw, Koordinaten anders dargestellt sind)
* verwenden GPU
* Training (Adam Optimizer, Zero Optimizer, nach 40 Epochen schon Sättigung erreicht)

**Next Steps:**
* weitere Evaluierung
* mehr Daten verwenden (Kriterien für Labelling definieren)

# Requirements Website
## 1. Stakeholder
* junger Landwirt (Hauptnutzer)
* evtl. Familienmitglieder/Mitarbeiter

## 2. Kontextgrenze
* Erfassung & Visualisierung landwirt. Felddaten (insbes. Weizen)
* Import & Verarbeitung von Bildmaterial (u.a. TIFFs aus Drohnen mit RGB)
* zukünftig: Verbindung zu externen Farmmanagement-System (wie John Deere)
* Analyse, Datenübersicht & Reporting der Ergebnisse

## 3. Funktionale Anforderungen
A1. Datenimport
* Benutzer kann Rohdaten aus Drohnen hochladen ODER eine ganze Map wird hochgeladen

A2. Feldübersicht und Navigation
* Visualisierung zunächst eines (oder 2?) Feldes als Prototyp
* erkannte Schäden werden durch eindeutig sichtbare Markierungen (bspw. Icons) angezeigt
* beim Hovern einer Markierung erscheinen zugehörige GPS-Koordinaten
* Anzeige der Ausbreitung über die Zeit (vergleich der Anzahl an Schäden sowie Größe)
* Zudem soll openStreetmap integriert werden, in der er Geodaten eingeben kann

A3. Metadatenabfrage
* relevante Metadaten sollten abrufbar sein (Zeitpunkt, Kamera, Koordinaten)

A4. Download der Daten
* Auswertungen können selektiv heruntergeladen werden (insbes. die Geodaten)

## 4. Nichtfunktionale Anforderungen
N1. Usability
* einfache Bedienbarkeit
* Responsive-Design

N2. Performance
* Bilder und Auswertungen sollen ohne merkliche Verzögerung geladen werden

N3. Erweiterbarkeit
* Webanwendung ist so konzipiert, dass bspw. weitere Felder oder zusätzliche Funktionen später einfach integriert werden können









