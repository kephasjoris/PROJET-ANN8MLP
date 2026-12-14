# Étude expérimentale des réseaux de neurones artificiels (ANN & MLP)

## 1. Présentation du projet

Ce projet porte sur l'implémentation, l'entraînement et l'évaluation de réseaux de neurones artificiels (**ANN**) et de perceptrons multicouches (**MLP**) à partir du dataset Iris.

L'objectif est d'étudier l'influence des fonctions d'activation, des méthodes d'initialisation, des architectures et des hyperparamètres sur l'apprentissage et la capacité de généralisation des modèles.

Le projet est réalisé dans le cadre du devoir individuel de réseaux de neurones artificiels, Master IDIA.

## 2. Objectifs

- Comprendre le fonctionnement des neurones artificiels, des poids et des biais.
- Implémenter un ANN sans couche cachée.
- Comparer cinq fonctions d'activation : Sigmoïde, Tanh, ReLU, Leaky ReLU et ELU.
- Étudier différentes méthodes d'initialisation : zéro, aléatoire, Xavier et He.
- Comparer plusieurs architectures MLP.
- Étudier l'influence du learning rate, du nombre d'époques, du batch size et des optimiseurs.
- Identifier l'underfitting, le bon ajustement et l'overfitting.
- Évaluer les modèles à l'aide de métriques de classification et de visualisations.

## 3. Dataset

Le projet utilise le dataset **Iris**, disponible directement dans la bibliothèque scikit-learn.

Il contient :
- 150 observations ;
- 4 variables explicatives ;
- 3 classes : Setosa, Versicolor et Virginica.

Les variables explicatives sont :
- Sepal length ;
- Sepal width ;
- Petal length ;
- Petal width.

La variable cible correspond à l'espèce de la fleur.

Aucun téléchargement manuel du dataset n'est nécessaire.

## 4. Organisation du notebook

Le notebook `ANN_MLP_Iris_notebook_code(2).ipynb` est organisé en dix parties :

| Partie | Contenu |
|---|---|
| 1 | Bibliothèques et configuration |
| 2 | Chargement et exploration des données |
| 3 | Prétraitement et séparation train/validation/test |
| 4 | Fonctions d'activation et dérivées |
| 5 | Entraînement ANN et métriques |
| 6 | Comparaison des activations |
| 7 | Initialisations et fonction MLP |
| 8 | Architectures MLP et expérience XOR |
| 9 | Underfitting, bon ajustement et overfitting |
| 10 | Évaluation finale et interprétation |

## 5. Technologies utilisées

- Python 3
- NumPy : calcul numérique
- Pandas : manipulation des données
- Matplotlib : visualisation
- scikit-learn : dataset Iris, prétraitement et métriques
- Jupyter Notebook : environnement d'exécution

## 6. Installation

Il est recommandé d'utiliser un environnement virtuel.

### Windows (PowerShell)

```bash
python -m venv .venv
```

Activation :

```bash
.venv\Scripts\Activate.ps1
```

### Linux / macOS

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### Installation des dépendances

```bash
python -m pip install --upgrade pip
pip install numpy pandas matplotlib scikit-learn jupyter
```

## 7. Exécution du projet

Placer le terminal dans le dossier du projet, activer l'environnement virtuel, puis lancer :

```bash
jupyter notebook
```

Ouvrir ensuite :

```text
ANN_MLP_Iris_notebook_code(2).ipynb
```

Dans Jupyter, exécuter les cellules dans l'ordre :

**Kernel → Restart Kernel and Run All Cells**

Le notebook charge automatiquement le dataset Iris depuis scikit-learn.

## 8. Résultats générés

À l'exécution, le notebook crée automatiquement un dossier `resultats/`.

Il contient notamment :

- les statistiques descriptives ;
- les corrélations ;
- les métriques d'apprentissage et de validation ;
- les évaluations finales sur le test ;
- les résultats des expériences MLP ;
- les résultats de l'expérience XOR ;
- les matrices de confusion ;
- les courbes ROC et Precision-Recall ;
- les figures des fonctions d'activation ;
- les graphiques d'ajustement.

Les résultats sont enregistrés au format CSV et les graphiques au format PNG.

## 9. Évaluation des modèles

Les principales métriques utilisées sont :

- Accuracy ;
- Precision ;
- Recall ;
- F1-score ;
- AUC.

Les visualisations comprennent les matrices de confusion, les courbes ROC, les courbes Precision-Recall et les courbes de perte d'apprentissage et de validation.

## 10. Reproductibilité

Le notebook utilise une graine aléatoire fixée à `42` pour le découpage principal.

Les expériences MLP sont répétées sur cinq graines.

Les résultats peuvent néanmoins varier selon les versions des bibliothèques et l'environnement d'exécution.

Pour garantir la reproductibilité, il est conseillé de conserver les versions des dépendances utilisées et d'exécuter le notebook depuis le début.

## 11. Sources

- Fisher, R. A. (1936). *The use of multiple measurements in taxonomic problems*.
- Documentation scikit-learn : https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_iris.html
- Documentation NumPy : https://numpy.org/doc/
- Documentation Matplotlib : https://matplotlib.org/stable/
- Documentation Pandas : https://pandas.pydata.org/docs/

## 12. Auteur et cadre académique

**Formation :** Master IDIA  
**Module :** Réseaux de neurones artificiels — ANN et MLP  
**Enseignant :** Prof. Mostafa EZZIYYANI  
**Année universitaire :** 2026–2027
