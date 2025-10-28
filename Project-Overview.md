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

# Project Timeline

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


