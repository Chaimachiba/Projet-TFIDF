# Projet-TFIDF
# Classification thématique des livres en arabe avec TF-IDF

## 1. Présentation du projet

Ce projet consiste à classifier automatiquement des livres en langue arabe selon leurs thèmes en utilisant la méthode TF-IDF (Term Frequency–Inverse Document Frequency).

## 2. Corpus utilisé

Le corpus est composé de 50 livres arabes :

- 25 livres du thème Histoire.
- 25 livres du thème Sciences.

Les livres proviennent des plateformes Safahat et Hindawi.

## 3. Prétraitement des textes

Les étapes réalisées sont :

- Extraction du texte à partir des fichiers EPUB.
- Nettoyage du texte.
- Normalisation de l'écriture arabe.
- Suppression des mots vides (Stop Words).
- Découpage des livres en extraits (chunks).

## 4. Représentation TF-IDF

La méthode TF-IDF transforme les textes en vecteurs numériques.

Paramètres utilisés :

- `max_features = 10000`
- `ngram_range = (1, 2)`
- `sublinear_tf = True`
- `norm = 'l2'`

## 5. Algorithmes de classification

Les cinq algorithmes étudiés sont :

- Linear SVM
- Decision Tree
- Random Forest
- K-Nearest Neighbors (KNN)
- Logistic Regression

## 6. Évaluation

L'évaluation utilise une validation croisée en 5 plis (StratifiedGroupKFold).

Les métriques utilisées sont :

- Accuracy
- F1-score

Les extraits d'un même livre sont conservés dans le même pli pour éviter les fuites de données.

## 7. Fichiers du projet

- `collect_all.py` : collecte et extraction des livres.
- `tfidf_pipeline.py` : prétraitement, vectorisation TF-IDF et classification.
- `résultats/` : résultats et graphiques des expériences.

## 8. Technologies utilisées

- Python
- Scikit-learn
- Pandas
- NumPy
- PyMuPDF
