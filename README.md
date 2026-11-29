# 🏠 Immobilier_Mini-Projet

Mini-projet d'analyse de données sur les prix de l'immobilier en Californie, réalisé avec **Python**, **pandas** et **matplotlib**.

> **Groupe 8** · Département Génie Informatique · Filière Informatique Décisionnelle et Intelligence Artificielle · Année universitaire 2025/2026

![Python](https://img.shields.io/badge/Python-3.x-blue)
![pandas](https://img.shields.io/badge/pandas-analyse-150458)
![matplotlib](https://img.shields.io/badge/matplotlib-visualisation-orange)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626)
![Licence](https://img.shields.io/badge/Licence-Apache%202.0-green)

---

## 📑 Table des matières

1. [Présentation](#-présentation)
2. [Jeu de données](#-jeu-de-données)
3. [Structure du dépôt](#-structure-du-dépôt)
4. [Guide d'installation](#-guide-dinstallation)
5. [Contenu du notebook](#-contenu-du-notebook)
6. [Variables créées](#-variables-créées)
7. [Auteurs](#-auteurs)
8. [Licence](#-licence)

---

## 📌 Présentation

Le projet se place dans le cadre d'une agence immobilière californienne dont la direction souhaite comprendre ce qui fait varier le prix des logements d'un quartier à l'autre.

Le dépôt contient un notebook Jupyter qui charge les données, les nettoie, calcule des statistiques descriptives et produit des visualisations pour explorer les facteurs liés au prix.

## 📊 Jeu de données

**California Housing Prices**, disponible sur [Kaggle](https://www.kaggle.com/datasets/camnugent/california-housing-prices) et issu du recensement californien de 1990.

- Fichier : [`housing.csv`](housing.csv)
- **20 640 lignes** (un quartier par ligne) et **10 colonnes**

| Colonne | Type | Description |
|---------|------|-------------|
| `longitude` | numérique | Longitude du quartier |
| `latitude` | numérique | Latitude du quartier |
| `housing_median_age` | numérique | Âge médian des logements |
| `total_rooms` | numérique | Nombre total de pièces |
| `total_bedrooms` | numérique | Nombre total de chambres (207 valeurs manquantes) |
| `population` | numérique | Population du quartier |
| `households` | numérique | Nombre de ménages |
| `median_income` | numérique | Revenu médian (en dizaines de milliers de $) |
| `median_house_value` | numérique | Prix médian des logements (en $) |
| `ocean_proximity` | catégorielle | Proximité de l'océan : `<1H OCEAN`, `INLAND`, `NEAR OCEAN`, `NEAR BAY`, `ISLAND` |

## 📁 Structure du dépôt

```
Immobilier_Mini-Projet/
├── projet_groupe8.ipynb   # Notebook : nettoyage, analyse et graphiques
├── housing.csv            # Jeu de données (California Housing Prices)
├── requirements.txt       # Dépendances Python
├── .gitignore             # Fichiers exclus du dépôt
├── LICENSE                # Licence Apache 2.0
└── README.md              # Documentation du projet
```

## 🛠 Guide d'installation

### 1. Prérequis

| Outil | Version | Vérification |
|-------|---------|--------------|
| [Python](https://www.python.org/downloads/) | 3.9 ou plus | `python --version` |
| [pip](https://pip.pypa.io/) | inclus avec Python | `pip --version` |
| [Git](https://git-scm.com/downloads) | n'importe laquelle | `git --version` |

> 💡 Sous Linux et macOS, utilisez `python3` et `pip3` si `python` et `pip` ne sont pas reconnus.
> Sous Windows, cochez **« Add Python to PATH »** lors de l'installation de Python.

### 2. Récupérer le projet

```bash
git clone <URL_DU_DEPOT>
cd Immobilier_Mini-Projet
```

Sans Git, vous pouvez aussi cliquer sur **Code → Download ZIP** sur la page GitHub du dépôt, puis décompresser l'archive.

### 3. Créer un environnement virtuel (recommandé)

Un environnement virtuel isole les bibliothèques du projet du reste de votre ordinateur.

```bash
python -m venv venv
```

Activez-le :

| Système | Commande |
|---------|----------|
| Windows (PowerShell) | `venv\Scripts\Activate.ps1` |
| Windows (cmd) | `venv\Scripts\activate.bat` |
| Linux / macOS | `source venv/bin/activate` |

Le nom `(venv)` doit apparaître au début de votre ligne de commande.

### 4. Installer les dépendances

```bash
pip install -r requirements.txt
```

Cette commande installe `pandas`, `matplotlib` et `jupyter`.

### 5. Lancer le notebook

```bash
jupyter notebook projet_groupe8.ipynb
```

Votre navigateur s'ouvre avec le notebook. Cliquez sur **Run → Run All Cells** (ou **Kernel → Restart & Run All**) pour tout exécuter.

> 💡 Vous pouvez aussi ouvrir `projet_groupe8.ipynb` dans **VS Code** (avec l'extension *Jupyter*) ou dans **JupyterLab**.

### 6. Résolution des problèmes

| Problème | Solution |
|----------|----------|
| `python` : commande introuvable | Essayez `python3`, ou réinstallez Python en cochant *Add Python to PATH* |
| `jupyter` : commande introuvable | Vérifiez que l'environnement virtuel est activé, puis relancez `pip install -r requirements.txt` |
| `FileNotFoundError: housing.csv` | Lancez Jupyter depuis le dossier du projet : `housing.csv` doit être à côté du notebook |
| `ModuleNotFoundError: pandas` | Les dépendances ne sont pas installées dans l'environnement actif : relancez l'étape 4 |
| Scripts désactivés sous PowerShell | Exécutez `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`, ou utilisez `cmd` |
| Aucun graphique ne s'affiche | Vérifiez que `matplotlib` est installé et que la cellule a bien été exécutée |

### 7. Désactiver l'environnement

```bash
deactivate
```

## 📓 Contenu du notebook

Le notebook `projet_groupe8.ipynb` est organisé en quatre parties.

### 1. Chargement
Importation de `pandas` et `matplotlib`, puis lecture de `housing.csv` dans un `DataFrame`.

### 2. Exploration et nettoyage
- Inspection de la structure du jeu de données (`df.info()`), comptage des valeurs manquantes et des doublons.
- Remplacement des valeurs manquantes de `total_bedrooms` par la **médiane**.
- Suppression des lignes dont le prix est égal au plafond de la base (**500 001 $**), qui ne correspond pas à un prix réel.
- Création de la variable `rooms_per_hh`, puis suppression des lignes avec **15 pièces ou plus par ménage** (valeurs irréalistes).

### 3. Statistiques descriptives
- Résumé statistique de toutes les variables numériques (`df.describe()`).
- Répartition des quartiers par catégorie `ocean_proximity`.
- Nombre, moyenne, médiane et écart-type du prix par catégorie.

### 4. Analyse et visualisations

| Étape | Description | Graphique |
|-------|-------------|-----------|
| Distribution du prix | Répartition du prix médian des quartiers | Histogramme |
| Corrélations | Corrélation de chaque variable numérique avec le prix | Barres horizontales |
| Localisation | Prix médian par proximité de l'océan | Barres |
| Carte des prix | Positionnement des quartiers par longitude et latitude, colorés selon le prix | Nuage de points |
| Revenu et prix | Lien entre revenu médian et prix, avec découpage en 4 groupes de revenu | Nuage de points |
| Rapport prix/revenu | Calcul d'un indicateur d'accessibilité et sélection de quartiers selon des critères combinés | Tableaux |

Le notebook se termine par une cellule de conclusion.

## 🧮 Variables créées

| Variable | Formule / méthode | Rôle |
|----------|-------------------|------|
| `rooms_per_hh` | `total_rooms / households` | Nombre de pièces par ménage (taille des logements) |
| `groupe_revenu` | `pd.qcut(median_income, 4)` | Quatre groupes de revenu de taille égale : *Bas*, *Moyen-bas*, *Moyen-haut*, *Haut* |
| `ratio` | `median_house_value / (median_income × 10 000)` | Rapport prix/revenu annuel : nombre d'années de revenu médian nécessaires pour acheter |

## 👥 Auteurs

**Groupe 8**

- EL BASRI Mohammed Amine
- EL BAGHDADI Saad

## 📜 Licence

Ce projet est distribué sous licence **Apache 2.0**. Voir le fichier [LICENSE](LICENSE) pour plus de détails.
