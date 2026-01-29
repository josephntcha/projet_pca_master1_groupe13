
#  Analyse en Composantes Principales (ACP) — Dataset Iris

##  Description du projet

Ce projet implémente une **Analyse en Composantes Principales (ACP / PCA)** sur le célèbre jeu de données **Iris** dans le but de réduire la dimension des données, visualiser leur structure interne et interpréter les relations entre les variables quantitatives.

Il est conçu dans un cadre **pédagogique (niveau Master 1)** et suit une démarche statistique complète : analyse descriptive, analyse bivariée, analyse multivariée et interprétation graphique.


## Objectifs

* Comprendre le fonctionnement mathématique et algorithmique de l’ACP
* Réduire la dimension des données tout en conservant un maximum d’information
* Visualiser la séparation des individus (fleurs) selon les composantes principales
* Interpréter les contributions et la qualité de représentation des variables


##  Contenu du dépôt

```
.
├── ACP_With_Iris.ipynb   # Notebook principal d’analyse
├── README.md            # Documentation du projet
└── data/               # (Optionnel) Dossier pour stocker le dataset si séparé
```


## Prérequis

* Python 3.8 ou plus
* Jupyter Notebook / JupyterLab / Anaconda

###  Bibliothèques nécessaires

```bash
pip install numpy pandas matplotlib seaborn scikit-learn scipy
```


## Lancer le projet

1. Cloner le dépôt :

```bash
git clone
cd 
```

2. Lancer Jupyter :

```bash
jupyter notebook
```

3. Ouvrir le fichier :

```
ACP_With_Iris.ipynb
```


##  Méthodologie

Le projet suit les étapes suivantes :

1. **Importation des données**
2. **Analyse descriptive univariée**
3. **Analyse bivariée (matrice de dispersion / pairplot)**
4. **Standardisation des variables**
5. **Calcul de l’ACP**
6. **Choix du nombre de composantes (Scree Plot)**
7. **Interprétation des axes**

   * Contributions des variables
   * Qualité de représentation (cos²)
8. **Visualisation**

   * Projection des individus
   * Cercle des corrélations


##  Rappel théorique

L’ACP consiste à projeter les données centrées et réduites sur de nouveaux axes orthogonaux maximisant la variance :

[
Z = \text{Standardisation}(X)
]

[
C = \frac{1}{n} Z^T Z
]

[
C v = \lambda v
]

où :

* ( X ) est la matrice des données
* ( Z ) est la matrice centrée-réduite
* ( C ) est la matrice de covariance
* ( \lambda ) sont les valeurs propres
* ( v ) sont les vecteurs propres (axes principaux)


## Résultats attendus

* Les deux premières composantes expliquent une grande partie de la variance totale
* Une séparation claire des espèces apparaît dans le plan factoriel
* Les variables liées à la longueur et largeur des pétales contribuent fortement au premier axe


##  Contexte académique

Ce projet a été réalisé dans le cadre d’un **cours d'introduction a l'intelligence artifficiel — Niveau Master 1**.


##  Auteur

**Laurence Agbessi**
Étudiant / Développeur & Data Enthusiast


## Licence

Ce projet est à usage **pédagogique et académique**.
Libre à être réutilisé avec mention de l’auteur.

---

Si tu veux, je peux aussi te faire une **version anglaise pour GitHub public** ou une version encore plus “research style” (avec citations et références bibliographiques).
