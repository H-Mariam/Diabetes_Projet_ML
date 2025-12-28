# 🩺 Prédiction du diabète par Machine Learning

## 📌 Description du projet
Ce projet vise à prédire la présence du diabète à partir de données médicales en utilisant des modèles
de machine learning supervisé.  
Plusieurs modèles ont été entraînés, optimisés et comparés en mettant l’accent sur des métriques
critiques en contexte médical telles que le **Recall**, le **F1-score** et le **ROC-AUC**.

---

## 📂 Structure du projet
diabetes-ml-project/
│
├── diabetes_classification.ipynb
├── data/
│ └── diabetes.csv
├── figures/
│ ├── eda/
│ ├── roc_curves/
│ └── feature_importance/
├── README.md
└── requirements.txt


---

## 🧠 Méthodologie

- **Exploration des données (EDA)**  
  Analyse de la cible, statistiques descriptives, distributions, matrice de corrélation.

- **Nettoyage des données**  
  Traitement des valeurs physiologiquement impossibles, gestion des outliers.

- **Préprocessing**  
  Pipelines avec séparation train/test et standardisation (prévention du data leakage).

- **Feature Selection SelectKBest**  
  Étude de k et Comparaison performances AVANT / APRÈS sélection 

- **Modèles simples**  
  - KNN
  - Decision Tree
  - Cross Validation

- **Modélisation**
  - Logistic Regression (GridSearchCV)
  - Random Forest (RandomizedSearchCV)
  - XGBoost (Optimisation bayésienne avec Optuna)

- **Évaluation**
  - Courbes ROC
  - ROC-AUC
  - Precision, Recall, F1-score
  - Matrices de confusion
  - Importance des variables

---

## 📊 Résultats
Les modèles ont été comparés sur le jeu de test à l’aide de métriques adaptées au contexte médical.
Le modèle final a été sélectionné en privilégiant un bon compromis entre **performance**, **stabilité**
et **réduction des faux négatifs**.

---

## ⚠️ Limites
- Taille limitée du dataset  
- Déséquilibre des classes  
- Absence de validation externe  

---

## 🛠️ Technologies utilisées
Python, Scikit-learn, Pandas, NumPy, Matplotlib

