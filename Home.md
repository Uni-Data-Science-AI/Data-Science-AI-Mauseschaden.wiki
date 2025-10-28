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
- Output: Schadenskarte (Bounding Box, Segmentierung), Bericht pro Schlag
- Stakeholder: Landwirte, Agrarberater, Pflanzenschutzdienste
- Erfolgskriterien
  - Detection Performance: mAP, Precision/Recall > definierter Schwellen.
  - Praktische Nutzbarkeit: Verarbeitung eines Schlages innerhalb realistischer Rechenzeit.
  - Kosten/Nutzen-Überlegung: UAV (Unmanned Aerial Vehicle)-Datenaufnahme vs. Mehrwert durch gezielte Bekämpfung
- Wird am Freitag nochmal finalisiert durch@Khanh

### 2. Data Understanding
- Primär: Drohnenflug mit RGB (ggf. zusätzlich Multispektral)

- Explorative Analyse („Descriptive Data Analysis“)
- Bildstatistiken: Auflösung, GSD, Helligkeits- und Farbverteilungen.
- Visuelle Inspektion: Typische Muster vs. Verwechslungsquellen (Lager, Schatten, Fahrspuren).


## Wichtige Termine
Consulting Möglichkeiten: 11.12. / 18.12. / 08.01. / 15.01. / 22.01 ! The consultation sessions are not open by default. If you would like to make an appointment for a session, please contact me two days in advance.

Presentation preliminary results: 27.11. / 04.12.

Submission Deadline Project: 05.02.26 (bis 23:59)

Final presentation: 29.01. / 05.02.