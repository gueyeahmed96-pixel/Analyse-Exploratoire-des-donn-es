# Analyse Exploratoire de Données sur les Films (TMDb)

Ce projet réalise une analyse exploratoire de données (EDA) sur un jeu de données de films provenant de The Movie Database (TMDb). Le but est de nettoyer les données, d'explorer les relations entre différentes variables et de répondre à des questions spécifiques concernant la rentabilité et les caractéristiques des films.

L'analyse est menée dans le notebook Jupyter `EDA_1.ipynb`.

## 📂 Structure du projet

- `EDA_1.ipynb`: Le notebook Jupyter contenant toute l'analyse, du nettoyage à la visualisation.
- `tmdb_movies_data.csv`: Le jeu de données utilisé pour l'analyse.
- `README.md`: Ce fichier, qui documente le projet.

## 📈 Démarche de l'analyse

Le notebook suit une méthodologie structurée en plusieurs étapes :

### 1. Chargement et Inspection des Données

- **Importation des bibliothèques** : `pandas`, `numpy`, `matplotlib`, `seaborn` et `plotly` sont importés pour la manipulation et la visualisation des données.
- **Chargement des données** : Le fichier `tmdb_movies_data.csv` est chargé dans un DataFrame pandas.
- **Inspection initiale** : Les fonctions `.head()`, `.shape`, `.info()` et `.describe()` sont utilisées pour avoir un premier aperçu des données (dimensions, types de données, statistiques descriptives, valeurs manquantes).

### 2. Nettoyage des Données

Cette étape cruciale prépare les données pour l'analyse :

- **Gestion des doublons** : Les lignes dupliquées sont identifiées et supprimées.
- **Suppression de colonnes non pertinentes** : Des colonnes jugées inutiles pour cette analyse sont supprimées (ex: `id`, `imdb_id`, `homepage`, `overview`, etc.).
- **Gestion des valeurs manquantes** : Les lignes contenant des valeurs nulles, notamment dans la colonne `genres`, sont supprimées pour garantir la qualité de l'analyse.

### 3. Ingénierie de Caractéristiques (Feature Engineering)

- **Création de la colonne `genre_adj`** : Pour simplifier l'analyse des genres, une nouvelle colonne `genre_adj` est créée. Elle contient uniquement le premier genre listé pour chaque film, offrant une catégorisation plus simple.

### 4. Analyse Exploratoire (EDA)

#### Analyse Univariée

- Analyse de la distribution des variables clés (`vote_average`, `budget_adj`, `revenue_adj`) à l'aide d'histogrammes pour comprendre leur répartition.
- Exploration des genres les plus fréquents avec `.value_counts()`.

#### Analyse Bivariée

- **Matrice de corrélation** : Une heatmap est générée pour visualiser les corrélations entre les variables numériques (budget, revenu, popularité, etc.).
- **Nuages de points** : Plusieurs relations sont explorées :
  - Revenu en fonction du budget (`revenue_adj` vs `budget_adj`).
  - Revenu en fonction du nombre de votes (`revenue_adj` vs `vote_count`).
- **Analyse par genre** :
  - Le revenu moyen et le budget moyen sont calculés pour chaque genre.
  - Des graphiques à barres sont créés pour visualiser et comparer ces métriques.

### 5. Question d'analyse principale

Le notebook cherche à répondre à la question : **"Comment le budget et le revenu varient-ils en fonction du genre ?"**

Pour ce faire, un graphique à barres groupées est créé, affichant côte à côte le budget moyen et le revenu moyen pour chaque genre de film. Cela permet une comparaison directe et visuelle de la rentabilité relative des différents genres.

## 🛠️ Comment utiliser ce projet

1.  **Prérequis** : Assurez-vous d'avoir Python et les bibliothèques suivantes installées :
    ```bash
    pip install pandas numpy matplotlib seaborn plotly
    ```
2.  **Lancer le notebook** : Ouvrez et exécutez les cellules du fichier `EDA_1.ipynb` dans un environnement Jupyter (comme VS Code, Jupyter Lab ou Jupyter Notebook).

3.  **Données** : Le fichier `tmdb_movies_data.csv` doit se trouver dans le même répertoire que le notebook.
