# 🏙️ Les Plus Beaux Logis de Paris

## Analyse du marché immobilier parisien, prédiction et valorisation d'un portefeuille

## 1. Présentation du projet

Projet réalisé dans le cadre de ma formation **Data Analyst chez OpenClassrooms**.

L'objectif est d'analyser le marché immobilier parisien, d'étudier l'évolution des prix, de construire un modèle de prédiction et d'estimer la valeur d'un portefeuille immobilier au 31 décembre 2022.

## 2. Objectifs

- Analyser les transactions immobilières à Paris entre 2017 et 2021.
- Étudier l'évolution des prix au m².
- Identifier les différences de prix entre les arrondissements.
- Construire un modèle de régression linéaire.
- Estimer la valeur d'un portefeuille immobilier.
- Classifier des biens immobiliers avec l'algorithme K-Means.

## 3. Données utilisées

- **26 196 transactions immobilières** réalisées à Paris entre 2017 et 2021.
- **275 biens immobiliers** composant le portefeuille à valoriser.
- **40 biens immobiliers** à classifier.

Les données permettent d'étudier les prix de vente, les surfaces, les dates de transaction, les arrondissements et les types de biens.

## 4. Analyse du marché immobilier

### Évolution des prix

Entre 2017 et 2021, le prix moyen au m² des appartements parisiens a augmenté d'environ **10,1 %**.

- 2017 : 9 493 €/m².
- 2021 : 10 456 €/m².

Une hausse est observée jusqu'en 2020, suivie d'un léger recul en 2021.

### Différences de prix entre les arrondissements

L'analyse révèle des écarts importants entre les arrondissements parisiens.

En 2021 :

- **6ᵉ arrondissement : 13 795 €/m²** — le plus cher.
- **1er arrondissement : 13 379 €/m²**.
- **4ᵉ arrondissement : 12 937 €/m²**.
- **19ᵉ arrondissement : 8 829 €/m²** — le moins cher.
- **20ᵉ arrondissement : 9 114 €/m²**.

L'écart entre le 6ᵉ et le 19ᵉ arrondissement atteint environ **5 000 €/m²**.

Plusieurs facteurs peuvent contribuer à ces différences :

- La proximité des commerces, restaurants et services.
- L'accès aux transports en commun.
- La présence d'écoles et d'établissements réputés.
- La proximité des espaces verts.
- Le calme, l'environnement et l'attractivité du quartier.
- La qualité du logement, son état, son étage et sa vue.

Ces éléments sont des explications possibles. L'analyse met en évidence les écarts de prix entre les arrondissements, mais ne mesure pas directement l'effet individuel de chacun de ces facteurs.

## 5. Modélisation prédictive

Un modèle de **régression linéaire** est développé pour prédire la valeur foncière des biens à partir de plusieurs variables :

- Surface du bien.
- Date de mutation.
- Arrondissement.
- Type de bien.

Résultats du modèle :

- Erreur moyenne (MAPE) de **8,93 %** sur le jeu de test aléatoire.
- Erreur de **16,29 %** lors du test chronologique.
- Une approche complémentaire basée sur la prédiction du prix au m² obtient une erreur de **2,61 %** sur le test aléatoire et de **8,47 %** sur le test chronologique.

## 6. Valorisation du portefeuille immobilier

Le modèle est utilisé pour estimer la valeur des 275 biens du portefeuille au 31 décembre 2022.

La valorisation obtenue avec le modèle principal est de **169,56 millions d'euros**.

| Segment | Valeur estimée |
|---|---:|
| Particuliers | 71,24 M€ |
| Corporate | 98,32 M€ |
| **Total** | **169,56 M€** |

Cette estimation permet d'identifier le segment corporate comme celui qui représente la plus grande part de la valeur du portefeuille.

## 7. Classification avec K-Means

L'algorithme **K-Means** est utilisé pour classifier automatiquement les 40 biens dont le type est inconnu.

Deux groupes sont identifiés :

| Catégorie | Nombre de biens | Prix moyen au m² |
|---|---:|---:|
| Appartements | 20 | 7 408,78 € |
| Locaux commerciaux ou assimilés | 20 | 9 806,92 € |

Cette méthode permet de proposer une catégorie pour chaque bien à partir de son prix au m².

## 8. Outils et technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- SciPy
- Scikit-learn
- OpenPyXL

## 9. Installation et utilisation

Installer les bibliothèques nécessaires :

```bash
pip install pandas numpy matplotlib scipy scikit-learn openpyxl jupyter
```

Lancer Jupyter Notebook :

```bash
jupyter notebook
```

Ouvrir ensuite le notebook `BOUDINahla_notebook(1).ipynb` et exécuter les cellules dans l'ordre.

Les fichiers Excel utilisés dans le projet doivent être présents dans le dépôt ou accessibles depuis les chemins indiqués dans le notebook.

## 10. Compétences développées

- Nettoyage et préparation des données.
- Analyse exploratoire et visualisation.
- Analyse statistique et corrélations.
- Régression linéaire.
- Évaluation des performances d'un modèle.
- Valorisation immobilière.
- Classification non supervisée avec K-Means.
- Interprétation des résultats et communication métier.


