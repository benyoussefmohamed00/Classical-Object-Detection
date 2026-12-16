# Détection classique d'objets : Haar Cascade et HOG + SVM

**Groupe G7** : Benyoussef Mohamed Abdelhakim bouazama, Mohamed Reda Outamarte

## Objectif
Illustrer deux détecteurs d'avant le Deep Learning avec OpenCV : visages (Haar Cascade + AdaBoost) et piétons (HOG + SVM), en variant les paramètres et en analysant résultats et limites.

## Contenu (notebooks Jupyter)
- `haar_face_detection.ipynb` : expérience A (visages), 3 configurations, images faciles et difficiles.
- `hog_pedestrian_detection.ipynb` : expérience B (piétons), 3 configurations, plusieurs images.
- `experiments.ipynb` : toutes les configurations, images annotées dans `results/`, tableau `results/resultats.csv`.
- `application.ipynb` : application interactive (choix de la méthode, curseurs, photo téléversée).
- `figures_et_calculs.ipynb` : schémas de la présentation et vérification des calculs numériques.

## Installation
```bash
pip install -r requirements.txt
jupyter notebook
```
Ouvrir un notebook depuis ce dossier et exécuter les cellules de haut en bas (Shift + Entrée). Les classifieurs XML sont dans `models/`.

## Images
astronaut.jpg (NASA, via scikit-image) ; basketball1/2.png, messi5.jpg (échantillons OpenCV) ; bus.jpg, zidane.jpg (dépôt YOLOv5) ; class57.png, karen_rob.png (dépôt opencv_extra) ; astronaut_contrejour_simule.jpg (contre-jour simulé par traitement d'image). 

## Résultats
Voir `results/`. Les nombres de détections sont reproductibles ; les temps dépendent de la machine.

## Références
Viola et Jones (2001), *Rapid Object Detection using a Boosted Cascade of Simple Features*, CVPR. Dalal et Triggs (2005), *Histograms of Oriented Gradients for Human Detection*, CVPR. Documentation OpenCV : CascadeClassifier, HOGDescriptor.
