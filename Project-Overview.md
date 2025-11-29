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
# Anforderungen Website

# **1. Stakeholder**

- **SH-01**: Hauptnutzer ist Landwirt *Leon Ranscht*
- **SH-02**: Weitere Nutzer sind Familienmitglieder oder Mitarbeiter des Betriebs
- **SH-03**: Systemadministrator (intern, z. B. Projektteam) für Wartung/Model-Updates

---

# **2. Systemkontext & Schnittstellen**

- **SC-01**: Das System verarbeitet Bildmaterial (TIFF, JPG, PNG), das durch Drohnen (z. B. DJI) erzeugt wurde
- **SC-02**: Optionaler Datenabruf über API-Schnittstelle zu DJI oder anderen Farm-Management-Systemen (John Deere)
- **SC-03**: System erhält Shapes/Geokoordinaten über Metadaten der hochgeladenen Bilder
- **SC-04**: Ausgabe umfasst Detektion von Mäuseschäden, Metadaten, Koordinaten, Zeitreihen und Statusindikatoren (Ampellogik)

---

# **3. Funktionale Anforderungen**

---

## **3.1 Bildimport**

**REQ-01** Das System MUSS ermöglichen, dass Nutzer Bilddateien manuell hochladen können.

**REQ-02** Das System KANN Bilddateien optional über eine externe API (DJI o. Ä.) abrufen

**REQ-03** Das System MUSS nach dem Upload die Metadaten der Bilddateien extrahieren (Zeitpunkt, GPS-Koordinaten, Format, Auflösung)

**REQ-04** Das System MUSS anhand der GPS-Koordinaten ein Bild eindeutig einem Feld/Schlag zuordnen

**REQ-05** Das System MUSS anhand der Feldzuordnung die zugehörige Kulturpflanze (Weizen, Gerste, Raps, Zuckerrüben) bestimmen

---

## **3.2 Analyseprozess**

**REQ-06** Das System MUSS ermöglichen, dass der Nutzer den Analyseprozess manuell starten kann

**REQ-07** Das System SOLL optional automatisch die Analyse starten, sobald ein Bild vollständig hochgeladen oder importiert wurde

**REQ-08** Das System MUSS die Bildteile mit dem ML-Modell analysieren und Mäuseschäden erkennen

**REQ-09** Das System MUSS die Anzahl der erkannten Schäden pro Bild berechnen

**REQ-10** Das System MUSS die Ergebnisse je Kulturpflanze speichern und zeitlich versionieren

**REQ-11** Das System MUSS die Ergebnisse der Analyse in strukturierten Datensätzen erfassen (z. B. Tabelleneintrag mit Zeitstempel)

---

## **3.3 Dashboard – Landingpage**

**REQ-12** Das Dashboard MUSS eine Landingpage mit vier Kulturpflanzen-Tiles darstellen (Weizen, Gerste, Raps, Zuckerrüben).

**REQ-13** Jedes Tile MUSS mindestens folgende Informationen enthalten:

- **Anzahl der aktuellen Mäuseschäden** (aggregiert über alle zugehörigen Bilder)
- **Zeitstempel des letzten Bild-Uploads**
- **Ampelindikator** für den Handlungsbedarf

**REQ-14** Durch Klick auf ein Tile MUSS die Detailseite der jeweiligen Kulturpflanze geöffnet werden

**REQ-15** Auf der Landingpage MUSS ein Bereich existieren, um manuell Bilder für die Analyse hochzuladen

**REQ-16** Der Upload MUSS die Bilder automatisch der korrekten Kulturpflanze zuordnen oder der Nutzer MUSS eine Kulturpflanze auswählen können (abhängig von Metadaten)

---

## **3.4 Detailseite pro Kulturpflanze**

**REQ-17** Das System MUSS alle Analyseergebnisse zu einer Kulturpflanze chronologisch darstellen (z. B. Tabelle oder Verlauf)

**REQ 17.1** Das System MUSS dem Nutzer ermöglichen, einen Konfidenzschwellenwert für die Ausgabe des ML-Modells festzulegen, sodass nur Detektionen angezeigt werden, deren Konfidenzwert den eingestellten Schwellenwert erreicht oder überschreitet

**REQ-18** Die Tabelle MUSS mindestens enthalten:

- Upload-Datum
- Bild-ID
- Anzahl erkannter Schäden
- Schlagnummer/Feldbezeichnung
- Ampelstatus
    
    **REQ-19** Die Detailseite MUSS eine Karten-/Shape-Darstellung anzeigen, in der erkannte Mäuseschäden verortet sind
    
    **REQ-20** Shapes mit hohen/mittleren/keinen Ausbreitungen der Schäden MÜSSEN farblich entsprechend der Ampellogik hervorgehoben werden
    
    **REQ-21** Shapes mit „rot“ (kritisch) MÜSSEN priorisiert oben angezeigt werden
    
    **REQ-22** Der Nutzer SOLL die Möglichkeit haben, einzelne Bilder oder Analysen erneut einzusehen
    

---

# **4. Business Rules (BR)**

**BR-01** Die Ampellogik basiert auf definierten Schwellenwerten (Toleranzgrenzen), die kulturpflanzenspezifisch sind

(Beispiel – noch festzulegen:

- Rot: > X% Vergrößerung des Schadens q
- Gelb: X–Y% Vergrößerung des Schadens q
- Grün: < Y% Vergrößerung des Schadens q

**BR-02** Die Berechnung der Schadensflächen MUSS über Zeit aggregierbar sein, um Veränderungen zu identifizieren

---

# **5. Datenanforderungen**

**DAT-01** Das System MUSS folgende Daten speichern:

- Bilder (oder Referenzen/URLs)
- Metadaten (GPS, Timestamp, Auflösung)
- Schlagnummer / Shape-Zuordnung
- Kulturpflanzenkategorie
- Analyseergebnisse (Bounding Boxes, Segmente, Flächenangaben)
- Ampelstatus je Analyse
- Historie pro Feld/Kulturpflanze

**DAT-02** Die Historie MUSS persistent gespeichert sein, um wöchentliche Reports zu ermöglichen.