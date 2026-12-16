# Analyse exploratoire — [nom du projet]

> **État :** squelette en attente du catalogue. Les valeurs et conclusions ci-dessous
> doivent être remplacées par les résultats calculés à partir des données.

## Question étudiée

[Formuler ici la question précise à laquelle l’analyse répond.]

## Jeu de données

- **Source et description :** [à renseigner à partir des fiches du catalogue]
- **Jeux analysés :** [noms des jeux parmi les huit disponibles]
- **Période et unité d’observation :** [à renseigner]
- **Préparation :** [filtres, valeurs manquantes et transformations appliqués]

Les jeux et leurs fiches sont conservés dans `catalogue/` et ne doivent pas être
modifiés. Citer ici les fichiers effectivement utilisés.

## Reproduire l’analyse

Prérequis : Python 3 et Jupyter.

Après l’ajout de l’analyse et des jeux de données :

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace notebooks/analyse.ipynb
```

L’analyse devra lire les données depuis `catalogue/`, enregistrer les figures
dans `figures/` et conserver ses sorties exécutées dans
`notebooks/analyse.ipynb`.

## Résultats clés

| Résultat chiffré | Valeur et unité | Interprétation |
|---|---:|---|
| [Indicateur 1] | [à calculer] | [à interpréter] |
| [Indicateur 2] | [à calculer] | [à interpréter] |
| [Indicateur 3] | [à calculer] | [à interpréter] |

**Figure de synthèse :** à produire depuis le notebook et à enregistrer sous
`figures/resultats-cles.png`, puis à intégrer ici.

## Limites

- [Limite liée à la couverture ou à la qualité des données.]
- [Limite liée aux choix de méthode ou aux indicateurs.]
- [Préciser ce que les résultats ne permettent pas de conclure.]

## Répartition du travail

| Membre | Contributions |
|---|---|
| [Nom] | [Données, analyse, visualisations ou rédaction] |
| [Nom] | [Données, analyse, visualisations ou rédaction] |

## Usage de l’IA

[Indiquer les outils d’IA utilisés, les tâches concernées et la façon dont les
résultats générés ont été vérifiés. Si aucune IA n’a été utilisée, le préciser.]
