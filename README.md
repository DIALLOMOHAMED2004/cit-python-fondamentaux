# Python — Fondamentaux (Module 1)

Ce dépôt regroupe mes travaux pratiques du premier module de la Formation Intensive en Intelligence Artificielle (CIT).
Les notebooks illustrent les fondamentaux de Python à travers des exemples liés à des situations du quotidien en Guinée.

## Contenu

| Chapitre | Notebook | Notions abordées |
| --- | --- | --- |
| 1 | [Convertisseur GNF/USD](chapitre1_convertisseur.ipynb) | Variables, saisie clavier, conditions et boucles |
| 2 | [Gestion de stock](chapitre2_gestion_stock.ipynb) | Dictionnaires, fonctions et calcul de la valeur du stock |
| 3 | [Carnet Mobile Money](chapitre3_transactions_mobile_money.ipynb) | Classes, héritage, commissions et fichiers CSV |

## Environnement

- Python 3.12 (ou une version compatible de Python 3)
- VS Code avec les extensions Python et Jupyter
- Un noyau Python avec `ipykernel` installé
- Git pour le suivi des versions

Les exemples utilisent uniquement les fonctionnalités intégrées de Python et sa bibliothèque standard.

## Exécution en local

1. Cloner le dépôt :

   ```bash
   git clone https://github.com/DIALLOMOHAMED2004/cit-python-fondamentaux.git
   cd cit-python-fondamentaux
   ```

2. Créer et activer un environnement virtuel (Linux) :

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   python -m pip install ipykernel
   ```

3. Ouvrir le dossier dans VS Code, sélectionner le noyau Python de l'environnement virtuel, puis exécuter les cellules de haut en bas.

Le chapitre 1 attend des saisies clavier : taper `q` pour quitter chaque boucle.
Le chapitre 3 génère `transactions.csv`, qui peut ensuite être ouvert dans un tableur.

## Exemples de résultats

- Chapitre 1 : 86 500 GNF = 10 USD (taux pédagogique de 8 650 GNF par USD).
- Chapitre 2 : ajout de produits, contrôle du stock et calcul de sa valeur.
- Chapitre 3 : 7 000 GNF de commissions et 1 100 000 GNF de dépôts dans l'exemple.

## Compétences acquises

- Manipulation des variables et des types de données.
- Utilisation des conditions et des boucles.
- Manipulation des listes et des dictionnaires.
- Création de fonctions réutilisables.
- Programmation orientée objet et héritage.
- Lecture et écriture de fichiers CSV.
- Gestion des versions avec Git et GitHub.


## Auteur

[DIALLOMOHAMED2004](https://github.com/DIALLOMOHAMED2004)