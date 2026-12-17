# Analyse exploratoire — Les infrastructures aéroportuaires selon les continents

Projet du cours *Statistiques exploratoires*, jeu de données `aeroports` (OurAirports).

## Question étudiée

Les infrastructures aéroportuaires (longueur de la piste principale, taille des aéroports)
diffèrent-elles selon les continents et les pays, et ces différences sont-elles importantes ou
seulement statistiquement significatives ?

Questions de départ :

1. La longueur de la piste principale diffère-t-elle selon le continent, et de combien ?
2. La répartition des aéroports entre petits, moyens et grands dépend-elle du continent ?
3. Les aéroports situés en altitude ont-ils des pistes plus longues ?

## Jeu de données

- **Source :** OurAirports, https://ourairports.com/data/ ; base participative alimentée par des
  bénévoles et des sources officielles (FAA, publications aéronautiques nationales). Licence :
  domaine public.
- **Fichiers utilisés :** `catalogue/airports.csv`, `catalogue/runways.csv`,
  `catalogue/countries.csv`.
- **Unité d'observation :** un aéroport (les pistes sont agrégées par aéroport).
- **Préparation :** on garde les aéroports pour avions (`small`, `medium`, `large_airport`) et on
  écarte les héliports, aérodromes fermés, hydrobases, balloonports et l'Antarctique ; on retire
  les pistes fermées ; les longueurs inférieures à 300 ft sont traitées comme des erreurs.
  86 551 aérodromes → **48 031 aéroports**, dont **30 247** avec une longueur de piste valide.

## Reproduire l'analyse

```bash
pip install -r requirements.txt
cd notebooks
jupyter nbconvert --to notebook --execute --inplace analyse.ipynb
```

Le notebook lit les données dans `catalogue/` (chemins relatifs) et enregistre ses figures dans
`figures/`. Sur Google Colab, suivre le mode d'emploi du modèle du cours.

## Résultats clés

| Résultat | Valeur | Interprétation |
|---|---:|---|
| Longueur médiane de la piste principale selon le continent | de 2 789 ft (Europe) à 7 500 ft (Asie) ; Kruskal-Wallis p < 0,001, η²(H) = 0,14 | Différence significative, d'ampleur moyenne à grande, mais qui se réduit fortement à type d'aéroport égal (grands aéroports : 8 947 à 10 499 ft) |
| Association type d'aéroport × continent | χ² = 3 535, p < 0,001, V de Cramér = 0,19 | Association faible à moyenne : 9,6 % de grands aéroports en Asie contre 0,9 % en Amérique du Nord et du Sud |
| Altitude × longueur | Spearman ρ = −0,03 au global, mais ρ = 0,18 chez les grands aéroports | À type d'aéroport égal, les pistes s'allongent avec l'altitude (grands aéroports : 9 843 ft en plaine, 12 275 ft au-dessus de 5 000 ft) ; le type masquait la relation (paradoxe de Simpson) |

![Longueur de la piste principale selon le continent](figures/resultats-cles.png)

## Limites

- **Biais de collecte :** les États-Unis représentent 33,6 % des aéroports, et la longueur manque
  pour environ 85 % des petits aéroports africains contre 26 % en Amérique du Nord ; les médianes
  de l'Afrique et de l'Asie sont probablement surestimées.
- **Variable confondante :** le type d'aéroport explique une grande partie des écarts entre
  continents ; nos résultats décrivent des associations, pas des causes.
- **Variables absentes :** trafic, taille des avions, climat.
- **Significatif n'est pas important :** avec des dizaines de milliers d'aéroports, tous les tests
  sont significatifs ; un écart de 5 % entre l'Europe et l'Amérique du Nord l'est aussi
  (p = 0,0002) sans avoir d'intérêt pratique.

## Répartition du travail

| Membre | Contributions |
|---|---|
| [Hugo Martins] | [croisements, tests, conclusion] |
| [Owen Lambert] | [fusion des fichiers, parties 0 à 3, README] |


## Usage de l'IA

Nous avons utilisé Claude (assistant IA) le jour 2. Il a relu notre premier notebook au regard
de la grille, puis l'a restructuré en sept parties : préparation, statistiques descriptives,
croisements et tests (code et première rédaction des interprétations), ainsi qu'un premier jet
de ce README. Nous avons réexécuté le notebook, vérifié les chiffres cités dans les sorties,
reformulé l'enchaînement des idées et les interprétations, et nous sommes en mesure d'expliquer
chaque choix.

## Sources

- OurAirports, *Open data downloads*, https://ourairports.com/data/ (domaine public).
- [Recopier ici la citation qui figure en bas de la fiche du jeu `aeroports` dans le modèle du cours.]