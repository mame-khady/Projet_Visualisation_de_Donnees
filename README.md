##Membres du groupe :
- ** Chaima Bouti**
- ** Mame Khady Mbacke LEYE**
- **Luiz Eduardo Akazawa Nora** 


# Projet de Visualisation de Données

Dans notre cours de visualisation des données, nous avons choisi de répondre à la question :

## Comment l'adoption de l'intelligence artificielle dans les entreprises évolue-t-elle parallèlement aux besoins de recrutement dans les métiers du numérique ?

## Reformulation de l'étude

Les données disponibles ne permettent pas d'établir un lien de causalité : les séries d'adoption de l'IA couvrent 2023-2025, celles du recrutement 2011-2023, et ne se recouvrent qu'en 2023. L'étude compare donc trois dimensions :

1. **Qui adopte l'IA** (par secteur, taille d'entreprise et pays) ;
2. **Qui recrute** dans le numérique (projets de recrutement, tensions du marché) ;
3. **Ce qui bloque des deux côtés** (manque d'expertise, manque de candidatures).

Résultats principaux :

- En France, la part des entreprises utilisant l'IA passe de 6 % (2023) à 10 % (2024) puis 18 % (2025), contre 20 % pour l'Union européenne en 2025.
- La taille des entreprises est le point commun : à 250 salariés ou plus, 58 % utilisent l'IA et 52 % recrutent des spécialistes TIC, contre 15 % et 5 % à 10-49 salariés.
- Les mêmes freins reviennent : le manque d'expertise (54 % des entreprises non utilisatrices) et le manque de candidatures (86 % des entreprises en difficulté de recrutement).
- Avoir plus de 15 % d'ingénieurs et cadres techniques multiplie par 1,8 les chances d'utiliser l'IA (odds ratio).
- Les métiers de l'analyse de données et de l'IA ne représentent que 3 % des 1,46 million de professionnels du numérique.

## Contenu du dépôt

| Fichier | Description |
|---|---|
| `ia-emploi-numerique.html` | Page web interactive (fichier unique, D3.js 7.8.5 via cdnjs) |
| `IP2120.xlsx` | Insee Première n° 2120 : technologies d'IA dans les entreprises (2023-2025) |
| `NUM25-F3.xlsx` | Tensions et projets de recrutement dans l'informatique, difficultés de recrutement TIC |
| `marc-empl-carac-numer.xlsx` | Caractéristiques des personnes en emploi dans les professions du numérique (Insee, enquête Emploi) |

## Données utilisées

| Source | Feuilles | Usage dans la page |
|---|---|---|
| `IP2120.xlsx` | Figures 1 à 4, tableaux complémentaires 2, 3, 4, 5, 6 | Adoption par secteur, taille et pays ; technologies ; freins ; nombre de technologies ; groupes d'usages ; odds ratios |
| `NUM25-F3.xlsx` | Figures 1, 2, 3 | Projets de recrutement et tensions 2011-2023 ; recrutement par taille ; difficultés de recrutement |
| `marc-empl-carac-numer.xlsx` | Données | Répartition par famille de métiers, par sexe |

Non utilisés : les données de la figure 3 de `IP2120.xlsx` (finalités d'usage de l'IA), le tableau complémentaire 1 (en % des effectifs) et les autres caractéristiques de `marc-empl-carac-numer.xlsx` (âge, ancienneté, contrat).

## Visualisations de la page

1. **Hero** : 100 points qui s'allument selon l'année (2023 / 2024 / 2025) et compteur animé.
2. **Secteurs** : barres horizontales triées qui se réordonnent par année, avec lecture automatique.
3. **Pays européens** : diagramme en haltères 2024 → 2025, France et UE mises en évidence.
4. **Technologies d'IA** : barres horizontales, bascule 2023 / 2024 / 2025.
5. **Recrutement** : courbes animées avec info-bulle au survol ; bascule entre projets de recrutement et tension du marché.
6. **Taille d'entreprise** : barres comparant adoption, recrutement et difficultés ; odds ratios.
7. **Freins** : raisons de non-utilisation de l'IA (par taille) et difficultés de recrutement.
8. **Métiers du numérique** : répartition par famille de métiers (ensemble, femmes, hommes).
9. **Diagramme circulaire (donut)** : nombre de technologies utilisées, 2024 / 2025.
10. **Barres empilées à 100 %** : groupes d'entreprises selon leurs usages, en parts d'entreprises et de salariés.
11. **Histogramme** : adoption 2025 par taille d'entreprise, France et UE.

## Lien avec le cours

| Variable | Nature / échelle | Variable visuelle |
|---|---|---|
| Part d'entreprises (%) | Quantitatif, rapport | Longueur, position |
| Année | Quantitatif, intervalle | Position x, boutons ordonnés |
| Secteur, pays, technologie, métier | Qualitatif, nominal | Position (tri), teinte pour la mise en évidence |
| Taille d'entreprise | Qualitatif, ordinal | Position ordonnée |
| Nombre de technologies utilisées | Qualitatif, ordinal | Opacité croissante (donut, barres empilées) |
| Indicateur de tension | Quantitatif, intervalle | Position y avec ligne de zéro |
| Projets de recrutement | Quantitatif, rapport | Position y, aire |

Principes appliqués (classement de Mackinlay) : position et longueur pour les variables quantitatives, teinte réservée aux variables nominales, une seule couleur vive pour attirer l'attention de façon préattentive.

## Utilisation

Ouvrir `ia-emploi-numerique.html` dans un navigateur récent (connexion internet nécessaire pour charger D3.js et la police Google Fonts). Aucune installation n'est requise. La page est en thème clair (fond blanc) et respecte la préférence « réduire les animations » du système.

## Limites

- Pas de causalité démontrée : les périodes des séries d'adoption et de recrutement ne se recouvrent qu'en 2023.
- Le champ est celui des entreprises de 10 salariés ou plus des secteurs principalement marchands, hors secteurs agricole, financier et d'assurance.
- Certaines valeurs sont exprimées en % des effectifs salariés et non en % des entreprises (technologies, finalités) ; les légendes le précisent.
- En 2025, le nombre de technologies d'IA considérées passe de 7 à 8, ce qui limite la comparaison avec 2024 (tableau complémentaire 4).

## Sources

Insee (enquêtes TIC entreprises 2023-2025, enquête Emploi), Eurostat, Dares et France Travail (base métiers en tension).
