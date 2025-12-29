# 1. Presentation

* A preliminary presentation (∼ 12-15 min) should reveal the different ways of experimentation and the challenges the group is facing to have a vivid discussion with all groups (∼ 5-8 min)
* The final presentation (∼ 12-15 min) should reveal the most promising results, the applied practices to get there, and a lessons learned for an open discussion (∼ 5-8 min)
* Submission of the project report, presentation files, scripts, visualizations, project files, literature sources, etc. via storage devices (e.g., USB stick, SD card) or file-sharing platforms


***


# 2. Written report

### 2.1 Requirements
* Each group must submit one single PDF file via moodle no later than February 6, 2026 (23:55)
* Pages should have usual margins 2-2,5cm and the text should have at least 11pt in a reasonable font (Arial, Times New Roman Aptos,
Computer Modern, …)
* Minimum 15, maximum 20 pages (longer series of screenshots and explanations can be organized in an appendix)
* Including…
> * Title-page with the course, group number, full names of the student including the student-ID (=Matrikelnummer), table of contents (everything on one page!)


Excluding…
> * Declaration (see Studien/Prüfungsordnung) that the work was independently produced by the team members and no other sources/aids have been used than stated
> * Declaration on the use of generative AI during programming and writing 
> * References (use correct citations using APA style or MISQ)

### 2.2 Content

Kapitelauflistung analog Miro & minimal Requirements vom Prof

1. Introduction 
> Motivation of the topic, background and goals of the project worked on (especially: why is this topic/question relevant to solve?)
> Which data have you used / gathered and how? (briefly)
2. Business Understanding
> * Description of the goal and the output of the model
> * For which Stakeholders 
> * What are the success factors for the model
3. Methodik
> * Description of your approach and, if necessary, adjustments of the approach after feedback in the sprint meetings
> * Selection of suitable tools and programming frameworks for the implementation
> * Concepts of your group and for your subtasks (Project Management View)
3.1. Data Understanding
> * Collecting images by hand (camera) or from public sources (relevant for option 1 and 2)
> * Descriptive data analysis for data exploration & data understanding (e.g., image properties, class distributions, irregularities, outliers, etc.) 
> * Intercoder Reliability (Krippendorfs Alpha Kennzahl)
3.2 Data preparation
> * Data cleaning and preparation (e.g., cropping, re-scaling, filtering, data augmentation, etc.) 
> * Description of the data processing and implementations; highlight the practical benefits of your approach and for the use case at hand

> * optional: 
> * Measurable impact on data distribution/quality (before and after preparation)
> * Experimentation with different data preparation approaches (e.g., image subsections, data augmentation, label improvement, etc.) --> highly recommended for model improvement
3.3. Modeling
> Image classification (e.g., binary classification or multi-class classification) based on 
> * Convolutional neural network (CNN) from scratch 
> * Pre-trained CNN via transfer learning (e.g., VGG, ResNet, EfficientNet, etc.)
> Object detection or image segmentation based on existing frameworks/pre-trained models (e.g., Faster R-CNN, Mask R-CNN, etc.)

> optional content:
> development of:
>  * Pretrained Models with less parameters (leichtgewichtig, wie resnet50) - Pretrained Models with more parameters (schwergewichtig, wie EfficientNetB7)
> * Model from scratch (eigene Architektur entwickeln)
> * Object Detection Model
> * Segmentation Model
7. Model Evaluation
> Predictive performance via standard metrics Qualitative model assessment (e.g., false positives/negatives, application of XAI methods)
> Model evaluation and model diagnosis
> Optional tasks/ further perspectives (for computer vision projects)
> optional: Robustness/Generalization: Domain shift, light/visibility conditions, edge performance; fair splits, no leakage

Primäre Modellmetriken

- AP@[0.5:0.95]
- AP@0.5
- AP@0.75

Maskenqualität (sekundär)
- Dice Score
- Boundary F1

Anwendungsmetriken (Landwirt)
- Absolute & relative Zählabweichung
- Absolute & relative Flächenabweichung
- Area Ratio

XAI Vertrauenswürdigkeit
- 

> optional content: 
> Systematic comparison of results for different models
> * One model vs. multiple models (e.g., multi-class vs. binary classifier)
> * Pre-trained models vs. “from-scratch” models
> * Complex models vs. simple models
> * Comparison of object detection / segmentation models
> Application of advanced model diagnosis/XAI methods for improved transparency and better acceptance --> highly recommended for model debugging and model improvement

3.4. Model Deployment
> * Development of an advanced software application for the deployment of the models/results

9. Praxisrelevanz des Models und Feedback des Landwirts
> * it's always positive to explain the practical relevant of the model for the real world 
> * also the feedback of the client is important to show the progress and the chances/problems/changes over the project duration
10. Fazit
> Put emphasis on the focus: what did you achieve beyond the minimal viable project?
11. Diskussion
> please add a discussion on how your concept have been implemented and name possible limitations
12. individuelle Arbeit der Gruppenmitglieder 
> The last section of the report: write a paragraph with your explicit contribution to the group work (i.e., focus on coding, wiki etc.)
> It's fine to write a table and declare which group member has done which practical part of the report or to write lead developer, lead report etc

1.  Declaration of individual contribution & AI Use
2.  References
***

