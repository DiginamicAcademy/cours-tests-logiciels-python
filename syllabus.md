# Syllabus - Tests logiciels avec Python

## Fiche signalétique

| Élément | Valeur |
| --- | --- |
| Intitulé | Tests logiciels avec Python |
| Titre RNCP visé | TP - Concepteur développeur d'applications (RNCP37873), niveau 6 |
| Certificateur | Ministère du Travail et des Solidarités |
| Bloc travaillé | RNCP37873BC03 - Préparer le déploiement d'une application sécurisée |
| Durée | 3 jours, soit 21 heures |
| Mode de déroulement | mixte : présentiel, distanciel ou combinaison des deux |
| Encadrement | formateur ou formatrice |

## Public visé

Personnes inscrites à une formation préparant le titre professionnel TP - Concepteur développeur d'applications (RNCP37873, niveau 6). Le module s'adresse aux apprenants de ce titre. Il travaille deux compétences du bloc RNCP37873BC03.

## Prérequis

- Avoir suivi le module Python pour les API ou justifier d'un niveau équivalent : savoir écrire une API REST avec FastAPI, la brancher sur une base SQLite avec SQLModel et lire un contrat OpenAPI.
- Disposer du socle de code du TP-01 du module précédent, sur lequel le TP-02 s'appuie. Le socle retenu supprime le créneau : la réservation porte ses propres bornes, et le contrat tient en deux ressources et six routes.
- Utiliser Python 3.12 ou une version plus récente.
- Disposer des droits d'installation de logiciels avec pip.
- Disposer d'un terminal et d'un éditeur de texte. Docker reste facultatif et hors du périmètre des exercices.

## Objectifs pédagogiques

À l'issue de ce module, vous serez capable de :

1. décider ce qui mérite un test, à partir d'une analyse de risque et non d'une intuition ;
2. écrire des scénarios qui couvrent les cas limites, puis les traduire en tests pytest ;
3. isoler une dépendance par une doublure et choisir le niveau de test qui prouve ce qu'on avance ;
4. mesurer une couverture et en lire les angles morts sans se raconter d'histoires ;
5. organiser une suite de tests lisible, déterministe et rapide, et la brancher sur une intégration continue.

## Contribution au bloc

Le module travaille deux compétences du bloc RNCP37873BC03 - Préparer le déploiement d'une application sécurisée :

- **Préparer et exécuter les plans de tests d'une application** : de l'analyse de risque au plan de test, des scénarios aux tests pytest, de la mesure de couverture au procès-verbal de recette.
- **Contribuer à la mise en production dans une démarche DevOps** : organisation de la suite, déterminisme des campagnes et branchement sur une chaîne d'intégration continue.

## Programme minuté

### Journée 1

| Horaire | Phase | Contenu |
| --- | --- | --- |
| 9h00-9h30 | Accueil | Présentation du module, des objectifs et du déroulement. |
| 9h30-10h45 | Chapitre 01 | Stratégie de test et analyse de risques, avec l'exercice 1. |
| 10h45-11h00 | Pause | Pause. |
| 11h00-12h30 | Chapitre 02 | Scénarios, cas limites et tables de décision : scénarios, classes d'équivalence et valeurs limites. |
| 12h30-13h30 | Déjeuner | Déjeuner. |
| 13h30-14h30 | Chapitre 02 | Tables de décision et cas d'abus, avec les exercices 2 à 4. |
| 14h30-14h45 | Pause | Pause. |
| 14h45-15h45 | Chapitre 03 | Pyramide des tests et niveaux de recette, avec l'exercice 5. |
| 15h45-17h00 | Chapitre 04 | pytest : assertions, organisation et paramétrage, avec les exercices 6 à 8. |

### Journée 2

| Horaire | Phase | Contenu |
| --- | --- | --- |
| 9h00-10h15 | Chapitre 05 | Fixtures et fabriques de données, avec les exercices 9 et 10. |
| 10h15-10h30 | Pause | Pause. |
| 10h30-12h30 | Chapitre 06 | Doublures de test, avec les exercices 11 et 12. |
| 12h30-13h30 | Déjeuner | Déjeuner. |
| 13h30-14h45 | Chapitre 07 | Tests d'intégration et base de test, avec les exercices 13 et 14. |
| 14h45-15h00 | Pause | Pause. |
| 15h00-17h00 | Chapitre 08 | Tests d'API et vérification des contrats, avec les exercices 15 à 17. |

### Journée 3

| Horaire | Phase | Contenu |
| --- | --- | --- |
| 9h00-10h00 | Chapitre 09 | Couverture de code, avec les exercices 18 et 19. |
| 10h00-11h00 | Chapitre 10 | Recette, critères d'acceptation et non-régression, avec les exercices 20 et 21. |
| 11h00-11h15 | Pause | Pause. |
| 11h15-12h30 | Chapitre 11 | Organiser et fiabiliser une suite de tests, avec les exercices 22 et 23. |
| 12h30-13h30 | Déjeuner | Déjeuner. |
| 13h30-16h30 | TP-02 | Suite de tests de l'API de réservation : plan de test, suite, rapport de couverture, cahier de recette, note des tests non écrits et chaîne d'intégration continue. |
| 16h30-17h00 | QCM et bilan | QCM formatif de 20 questions et retour sur les objectifs du module. |

## Méthodes pédagogiques

Le module alterne des apports théoriques courts, des démonstrations commentées et des exercices guidés sur l'API de réservation. Les 23 exercices des chapitres préparent le TP-02, qui demande de réunir une suite de tests, un plan de test, un rapport de couverture commenté, un cahier de recette, une note sur les tests non écrits et un branchement sur un service d'intégration continue. Un formateur ou une formatrice anime les séances, corrige les exercices et ajuste le rythme ; en mode mixte, l'intervention peut se faire en présentiel ou à distance.

## Moyens

- Une salle équipée ou une connexion en visioconférence, selon le mode retenu.
- Un formateur ou une formatrice pour animer les séances, corriger les exercices et accompagner le TP-02.
- Un poste de travail avec Python 3.12 ou une version plus récente, pip, un terminal et un éditeur de texte.
- L'accès au dépôt du cours, aux chapitres, aux diapositives et au socle de l'API de réservation.
- Un outil d'évaluation en ligne / LMS pour le QCM.
- Un service d'intégration continue pour le chapitre 11 et le TP-02.

## Modalités d'évaluation

L'évaluation du module s'appuie sur deux éléments.

- Un QCM formatif de 20 questions à choix unique, organisé par journée et proposé sur l'outil d'évaluation en ligne / LMS. Les tentatives sont illimitées, le temps n'est pas limité et le QCM ne porte pas de note.
- Le TP-02, relu selon des critères explicites : pertinence des scénarios, couverture des règles métier et des bornes, isolation de la base et de l'horloge, déterminisme de la suite, commentaire du rapport de couverture et premier passage vert de la chaîne d'intégration continue. Le rendu comporte la suite de tests, un plan de test d'une page, un rapport de couverture commenté, un cahier de recette d'au moins cinq critères tranchables, une note sur les tests non écrits et un branchement sur un service d'intégration continue qui installe les dépendances et lance la suite.

## Accessibilité

Le mode mixte permet de suivre la formation en présentiel, à distance ou selon une combinaison des deux. Les supports sont fournis sous forme de chapitres et de diapositives ; les exercices et le TP se réalisent sur un poste équipé. Les personnes en situation de handicap peuvent demander une adaptation des modalités et des supports, examinée avec l'organisme de formation.

## Ressources

Les chapitres, le TP et son corrigé ci-dessous composent le support du module. Chaque entrée indique ce qu'elle apporte et les objectifs pédagogiques qu'elle sert.

### Chapitres

- **01 - Stratégie de test et analyse de risques.** Ce chapitre distingue ce qu'un test prouve de ce qu'il suppose, situe le coût d'un défaut détecté tard et classe les risques en risque produit et risque projet. Il fait remplir un plan de test à six colonnes. Portée : objectif 1, décider ce qui mérite un test à partir d'une analyse de risque.
- **02 - Scénarios, cas limites et tables de décision.** Il organise un comportement en scénarios nominal, alternatifs et d'erreur, découpe un domaine en classes d'équivalence, place les valeurs limites, construit puis réduit une table de décision et éprouve les cas d'abus. Portée : objectif 2, écrire des scénarios qui couvrent les cas limites.
- **03 - Pyramide des tests et niveaux de recette.** Il nomme cinq cibles de test, montre ce que chacune met en jeu et aide à choisir le niveau le plus bas qui couvre le risque. Il distingue recette métier, recette utilisateur et non-régression, et délimite ce qui ne s'automatise pas. Portée : objectif 3, pour le choix du niveau de test, et objectif 1, pour la décision de ne pas automatiser.
- **04 - pytest : assertions, organisation et paramétrage.** Il couvre la découverte des tests, la formulation d'assertions lisibles, l'organisation des fichiers et la configuration du projet, puis le paramétrage et les marqueurs. Portée : objectif 2, pour la traduction des scénarios en tests pytest, et objectif 5, pour une suite lisible.
- **05 - Fixtures et fabriques de données.** Il transforme les préparations répétées en fixtures, choisit leur portée, décide ce qui se partage dans conftest.py, écrit des fabriques surchargeables et garantit le nettoyage après chaque test. Portée : objectifs 2 et 5, pour des tests préparés sans recopie, lisibles et indépendants.
- **06 - Doublures de test.** Il nomme cinq doublures et l'intention de chacune, emploie patch et monkeypatch, remplace une horloge, un envoi de courriel et un appel HTTP, puis mesure ce que la doublure retire à la preuve. Portée : objectif 3, isoler une dépendance par une doublure.
- **07 - Tests d'intégration et base de test.** Il situe la frontière entre test unitaire et test d'intégration, choisit une base SQLite en mémoire ou un fichier, branche une session par dependency_overrides et garantit qu'aucun test ne dépend de l'ordre d'exécution. Portée : objectif 3, choisir le niveau de test qui prouve ce qu'on avance.
- **08 - Tests d'API et vérification des contrats.** Il lit une route comme un contrat, affirme le statut, les en-têtes et la forme du corps, distingue le refus de validation du refus métier, et éprouve pagination, idempotence et réponse tierce malformée. Portée : objectif 3, pour le niveau d'API, et objectif 2, pour les cas de refus.
- **09 - Couverture de code : mesurer sans se raconter d'histoires.** Il distingue la couverture de lignes de la couverture de branches, produit un rapport avec coverage et pytest-cov, relie les lignes manquantes aux scénarios du plan de test et discute le seuil utile. Portée : objectif 4, mesurer une couverture et lire ses angles morts.
- **10 - Recette, critères d'acceptation et non-régression.** Il distingue recette métier, recette utilisateur et non-régression, fait écrire des critères d'acceptation tranchables, donne la forme étant donné, quand, alors, construit un jeu de données et un procès-verbal, et consigne les anomalies. Portée : objectifs 1 et 2, pour décider ce qui mérite un test et formuler les cas, et objectif 5, pour la non-régression.
- **11 - Organiser et fiabiliser une suite de tests.** Il organise l'arborescence par niveau, tient une liste close de marqueurs, rend la suite indépendante de l'ordre, de la date et de l'aléatoire, traite les tests instables et écrit une première chaîne d'intégration continue. Portée : objectif 5, organiser une suite lisible, déterministe et rapide, et la brancher sur une intégration continue.

### Travaux pratiques

- **TP-02 - Suite de tests de l'API de réservation.** Il transforme deux tests de fumée en une suite qui couvre les règles et les bornes de l'API de réservation, rangée par niveau et accompagnée d'un plan de test, d'un rapport de couverture commenté, d'un cahier de recette, d'une note sur les tests non écrits et d'un branchement sur un service d'intégration continue. Portée : objectifs 1 à 5, réunis dans un rendu unique.
- **TP-02 - Corrigé.** Il donne la suite de tests complète, fichier par fichier, dans l'ordre où elle se construit, et précise ce que chaque test prouve et ce qu'il ne prouve pas. Portée : objectifs 1 à 5, comme modèle de relecture et de comparaison avec votre propre rendu.

### Annexe

- **A - Glossaire et ressources.** Cette annexe définit le vocabulaire du module et rassemble les références officielles de pytest, de FastAPI, du glossaire ISTQB et de l'intégration continue. Portée : elle soutient la compréhension des objectifs 1 à 5 tout au long du module.

## Mise à jour

- Dernière mise à jour du syllabus : 11 décembre 2026.
- Version du cours : v0.1.5.
- Référentiel RNCP consulté le 11 décembre 2026 : https://www.francecompetences.fr/recherche/rncp/37873/
