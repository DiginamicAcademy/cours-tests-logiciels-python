<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/Logo-diginamic-color-blk.png">
    <img src="assets/Logo-diginamic-color.svg" alt="Diginamic Formation" width="358">
  </picture>
</p>

# Tests logiciels avec Python

Module de 3 jours du parcours API Python, pour le titre de Concepteur
développeur d'applications (CDA, RNCP37873).

## Objectifs

À l'issue de ce module, vous serez capable de :

- **décider** ce qui mérite un test, à partir d'une analyse de risque et non d'une intuition ;
- **écrire** des scénarios qui couvrent les cas limites, puis les traduire en tests pytest ;
- **isoler** une dépendance par une doublure et **choisir** le niveau de test qui prouve ce qu'on avance ;
- **mesurer** une couverture et en lire les angles morts sans se raconter d'histoires ;
- **organiser** une suite de tests lisible, déterministe et rapide, et la brancher sur une intégration continue.

## Sommaire

| # | Chapitre | # | Chapitre |
| --- | --- | --- | --- |
| 01 | [Stratégie de test et analyse de risques](01-strategie-test.md) | 07 | [Tests d'intégration et base de test](07-tests-integration.md) |
| 02 | [Scénarios, cas limites et tables de décision](02-scenarios-cas-limites.md) | 08 | [Tests d'API et vérification des contrats](08-tests-api.md) |
| 03 | [Pyramide des tests et niveaux de recette](03-pyramide-tests.md) | 09 | [Couverture de code](09-couverture.md) |
| 04 | [pytest : assertions, organisation et paramétrage](04-pytest.md) | 10 | [Recette, critères d'acceptation et non-régression](10-recette.md) |
| 05 | [Fixtures et fabriques de données](05-fixtures.md) | 11 | [Organiser et fiabiliser une suite de tests](11-organiser-fiabiliser-suite.md) |
| 06 | [Doublures de test](06-doublures.md) | A | [Glossaire et ressources](A-Glossaire-et-ressources.md) |

### Et après les chapitres

|  | Support |
| --- | --- |
| 🔴 | [TP-02 - Suite de tests de l'API de réservation](12-TP-02-suite-tests.md) |
| 🟢 | [TP-02 - Corrigé](13-TP-02-corrige.md) |

## Organisation

- Durée : 3 jours.
- Modalité : mixte (présentiel ou distanciel).
- Encadrement : formateur.
- Auteur : Robin Hotton (robinhotton).

## Prérequis

Le module Python pour les API, ou un niveau équivalent, est nécessaire : savoir
écrire une API REST avec FastAPI, la brancher sur une base SQLite avec SQLModel
et lire un contrat OpenAPI. Le TP-01 du module précédent fournit le socle de
code sur lequel ce module travaille.

Une différence à connaître avant d'ouvrir le premier chapitre : ce socle portait
un créneau, c'est-à-dire une plage ouverte dans une salle et désignée ensuite par
la réservation. La version retenue ici supprime le créneau, la réservation porte
ses propres bornes, et le contrat tient en deux ressources et six routes. Le
TP-02 énonce la bascule en détail et dit quoi faire de l'ancien code.

- **Python 3.12 ou plus récent.** Les exemples du cours sont écrits pour cette version.
- **Droits d'installation de logiciels** sur la machine, pour `pip`.
- **Un terminal** et un éditeur de texte ; aucun environnement de développement
  imposé, Docker reste facultatif et hors du périmètre des exercices.
