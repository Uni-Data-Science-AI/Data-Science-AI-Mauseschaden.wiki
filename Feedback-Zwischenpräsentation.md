- Wie schlimm ist das Ausmaß des Mäuseschadens beim Landwirten?
--> 1/3 Umsatzeinbruch aller Populationsjahre - sonst schwankend
- Wie monitoren die Landwirte momentan?
--> laufen selbst händisch ab und per Drohne 1x pro Woche manuell 
- Integration in das Farming-System evtl. ansprechen
- Business Understanding: Warum Behörden als Stakeholder
--> Behörden, profitieren von aggregierten Schadensübersichten und Trends, beispielsweise zur Beurteilung der Wirksamkeit gesetzlicher Regulierungen oder ökologischer Auflagen

- detailliertere Erklärung zur Bildaufnahme (aus welcher Perspektive, von welcher Höhe etc.)
- Metadaten der Bilder evtl. auch im Training berücksichtigen
- Schritt für Schritt erklären - Wie haben wir gelabeled, was soll das Modell damit machen?
- Evaluation detaillierter erklären - Welche Metriken verwenden wir? Was erhoffen wir uns? 
- Paper lesen!!!
- Methodisches Vorgehen präzise erklären, so dass es für Laien verständlich ist
- Hopf nochmal das Feedback schriftlich senden lassen(Was soll raus, was rein, Feedback) 
- Konsultationen mit Hopf einplanen
---

- Fokus auf ersten Satz des Vortrags, hier ausdrücken, was wir konkret machen
- Evaluation mit aufnehmen
- gleich am Anfang definieren, was wir erreichen wollen
- "bei 12min Vortrag braucht es keine Agenda Folie"
---
Gegebenenfalls Effekt von XAI im Projekt und Zeigen/Beweisen, dass wenn Modell nur so gut wie labeler sind, das es trz ein gutes Modell ist --> zb Anteil Labeling Landwirt/Prognose über Kosten-Nutzing oder andere Verbesserungseffekte

## Für die anderen Gruppen:
**Finanz-Bot:**
- gute Begründung, warum Modelle/Methoden verwendet wurden
- Folien wurden strak kritisiert, da Schriftart nicht gut, kein "Darkmode" also dunkler Hintergrund mit weißer Schrift
- Denglisch reduzieren
- Evaluation - Gütemetriken, was ist die Varianz der Fehler? Statistisch siginifikant?
- Accuracy ist keine gute Metrik
- was sind die Vorhersagezeiträume

**Predicition of kWh-consumption**
- Fokus stärken
- Ergebnisse einordnen anhand von ähnlichen Papern
- Dashboard: Alert-Funktionalität einbauen, Ergebnisauswertung

**Filme**
- starker Einstieg
-LIME schwächer als SHAP
- Begründung, warum welche Methode und welche Schwächen haben evtl. auch die Modelle?

***

Feedback Endpräsi andere Gruppen (nur aus Fragen abgeleitet, weil hat kein Feedback danach gegeben:

- Klar machen, für wen ist Output und wo kann für Service-Empfänger Lösung unterstützen (wofür kann er den nutzen) bzw welchen Output kriegt er da raus 
- Gütemetrikenvergleich: Auf welche Metriken schauen wir, zur Bestimmung des besten Modells -> Welche Metrik ist für uns die wichtigste um zu sagen, dass das Modell am besten ist und wieso ist das die wichtigste Metrik
- Kehrseite: Was wäre problematisch an der Nutzung am besten Modell  
- Welche Parameter wurden gewählt und wieso
- Immer wieder Frage von Dennis: Welche Daten haben wir genutzt und woher kommen diese Daten
- Man muss halt verstehen wovon man redet 
- Wieso hat man Parameter / Schwellenwerte von x%/0,xx gewählt
- wie wurden Daten aufbereitet 
- Wieso wurden verschiedene Modelle (bei uns YOLO) gewählt, warum diese Versionen usw. -> Modellentscheidungen basierend auf Referenzierten wie Literatur, Tests, Erfahrungswerten vergleichen (zb YOLO war bei Test besser als ...)
- 