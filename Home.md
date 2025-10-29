Welcome to the Data-Science/AI-Mauseloecher wiki!

## Project requirements
Core set of “expected/recommended” methods and tools (for computer vision projects)

**Overview of “expected/recommended” methods:**
1. Collecting images by hand (camera) or from public sources (relevant for option 1 and 2)
2. Data cleaning and preparation (e.g., cropping, re-scaling, filtering, data augmentation, etc.) 
3. Descriptive data analysis for data exploration & data understanding (e.g., image properties, class distributions, irregularities, outliers, etc.) -> **Wie relevant für uns?**
4. Image classification (e.g., binary classification or multi-class classification) based on
> *Convolutional neural network (CNN) from scratch
> *Pre-trained CNN via transfer learning (e.g., VGG, ResNet, EfficientNet, etc.)
5. Object detection or image segmentation based on existing frameworks/pre-trained models (e.g., Faster R-CNN, Mask R-CNN, etc.)
6. Model evaluation and model diagnosis 
> * Predictive performance via standard metrics
> Qualitative model assessment (e.g., false positives/negatives, application of XAI methods)

_**Optional tasks/ further perspectives (for computer vision projects)**_
* Systematic comparison of results for different models
> * One model vs. multiple models (e.g., multi-class vs. binary classifier)
> * Pre-trained models vs. “from-scratch” models
> * Complex models vs. simple models
> * Comparison of object detection / segmentation models
* Development of an object detector from scratch without pre-trained models
* Comparison of deep neural networks with methods using manual feature engineering
* Experimentation with different data preparation approaches (e.g., image subsections, data augmentation, label improvement, etc.) --> highly recommended for model improvement
* Application of advanced model diagnosis/XAI methods for improved transparency and better acceptance --> highly recommended for model debugging and model improvement
* Development of an advanced software application for the deployment of the models/results

## Plan:
<img width="576" height="438" alt="image" src="https://github.com/user-attachments/assets/eb938bf9-58ef-4805-b39d-1ec18ed3e85f" />

### 1. Business Understanding
- Automatisierte Erkennung und Quantifizierung von durch Nagetiere verursachten Fraßschäden.
- Output: Schadenskarte (Bounding Box, Segmentierung), Bericht pro Schlag (= ein Stück angebaute Fläche mit selber Kulturpflanze)
- Stakeholder: Landwirte, Agrarberater, Pflanzenschutzdienste
- Erfolgskriterien
  - Detection Performance: mAP, Precision/Recall > definierte Schwellen.
  - Praktische Nutzbarkeit: Verarbeitung eines Schlages innerhalb realistischer Rechenzeit.
  - Kosten/Nutzen-Überlegung: UAV (Unmanned Aerial Vehicle)-Datenaufnahme vs. Mehrwert durch gezielte Bekämpfung
- Wird am Freitag nochmal finalisiert durch@Khanh

### 2. Data Understanding
- Primär: Drohnenflug mit RGB (ggf. zusätzlich Multispektral)

- Explorative Analyse („Descriptive Data Analysis“)
- Bildstatistiken: Auflösung, GSD, Helligkeits- und Farbverteilungen.
- Visuelle Inspektion: Typische Muster vs. Verwechslungsquellen (Lager, Schatten, Fahrspuren)

### 3. Data Preparation

Preprocessing:
- cropping, re-scaling, filtering, augmentation
- Orthomosaik → Tiling 2028x2048 px mit Überlappung
- Normalisierung (Helligkeit, Kontrast), Farb-Korrektur gegen Schatten
- Rotationen, Flip, Farbvariationen, leichte Perspektivänderungen

Labeling:
- Annotation in Bounding Boxes
- Hard-Negative-Examples explizit markieren (?)

 ### 4. Modeling:
- Object Detection & Image Segmentation
- Pretrained CNN (ResNet, EfficientNet, VGG) → Transfer Learning.
- Training from scratch nur, wenn genug Daten vorhanden.
- YOLOv8/YOLOv11
- Hyperparameter-Optimierung (z. B. NMS, IoU, LR-Schedule). (?)
- Hard Negative Mining für Lager/Schatten. (?)

Vergleich:
- Pretrained vs. From-scratch.
- YOLO vs. Mask R-CNN.
- Bounding Box Detektion vs. Pixelgenaue Segmentierung (❓ **müssen hierfür die Bilder anders gelabelled und aufbereitet werden?)**.

### 5. Evaluation:

Explainable AI:
- Visualisierung von False Positives / False Negatives pro Objektgröße, pro Schlag.
- Grad-CAM/Score-CAM für Klassifikator-Vorstufe.
- Visualisierung der Confidence-Heatmaps der Detektoren.

Grundidee:

Ein Modell erkennt Objekte und gibt Bounding Boxes aus.
Man vergleicht diese mit den tatsächlichen (Ground Truth) Boxen.
Die Übereinstimmung misst man mit IoU (Intersection over Union): 
> (**❓Müssen da die Bounding Boxes nicht perfekt den Schaden eingrenzen, damit ein nahezu 100% IoU ein starkes Ergebnis ist? Wie gehen wir sonst damit um❓**)

- mAP@0.5 bedeutet, dass eine erkannte Box als korrekt gilt, wenn IoU ≥ 0.5.
- mAP@[0.5:0.95] bedeutet: nicht nur ein einzelner Wert wird benutzt, sondern 10 Schwellenwerte
0.50, 0.55, 0.60, …, 0.95
Für jeden dieser IoU-Werte berechnet man die AP und mittelt sie.

Quantitative Bewertung:
- Detection Performance
  - mAP@0.5, mAP@[0.5:0.95], Precision, Recall, F1
  - AP für Small/Medium/Large Objects → wichtig bei kleinen Fraßstellen.

Qualitative Bewertung („Model diagnosis“):
Systematisches Durchgehen von:
- Häufige FP-Kategorien: Schattenkante, Lager, Bodenunterschiede.
- Häufige FN-Kategorien: Zu kleine Objekte, diffuse Muster.

### 6. Deployment:
- Export Modell
- Web-Dashboard mit Kartenansicht, Konfidenz-Schieber, Exportfunktion (?) Wird am Freitag erörtert @Khanh




## Wichtige Termine
Consulting Möglichkeiten: 11.12. / 18.12. / 08.01. / 15.01. / 22.01 ! The consultation sessions are not open by default. If you would like to make an appointment for a session, please contact me two days in advance.

Presentation preliminary results: 27.11. / 04.12.

Submission Deadline Project: 05.02.26 (bis 23:59)

Final presentation: 29.01. / 05.02.