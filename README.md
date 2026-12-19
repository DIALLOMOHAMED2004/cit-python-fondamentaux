# cit-python-fondamentaux

Notebooks du module 1 — Formation Intensive en IA.

Ce dépôt regroupe les exercices pratiques réalisés pour apprendre les fondamentaux de Python.

## Contenu

- [Chapitre 1 — Convertisseur GNF/USD](chapitre1_convertisseur.ipynb) : conversion entre le franc guinéen et le dollar américain, saisie avec `input()`, conditions et boucle `while`.

## Utilisation en local

1. Télécharger le notebook et l’ouvrir dans Jupyter ou VS Code avec les extensions Python et Jupyter.
2. Choisir un noyau Python 3 et exécuter les cellules dans l’ordre.
3. Saisir les valeurs demandées. Dans chaque boucle, taper `q` pour quitter et passer à la suite.

Le notebook utilise uniquement les fonctions intégrées de Python. Les résultats des essais sont enregistrés dans le fichier.

## Exemples

Le taux est fixé à **1 USD = 8 650 GNF** pour cet exercice.

| Conversion | Montant de départ | Résultat |
| --- | --- | --- |
| GNF vers USD | 86 500 GNF | 10 USD |
| USD vers GNF | 10 USD | 86 500 GNF |

## Vérifications

Les cinq cellules de code ont été exécutées dans l’ordre avec des saisies simulées, sans erreur.

- Conversion de 86 500 GNF en 10 USD et de 10 USD en 86 500 GNF.
- Dans la dernière version, refus d’un choix invalide et des montants négatifs ou nuls.
- Sortie de chacune des deux boucles avec `q`.
