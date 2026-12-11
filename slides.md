---
marp: true
theme: default
style: |
  section {
    background: #121114;
    color: #ccc;
    font-size: 20px;
    padding: 60px;
    font-family: "Segoe UI", "Noto Sans", sans-serif;
  }
  h1, h2, h3 { color: #8393f0; }
  h1 { font-size: 50px; }
  h2 { font-size: 34px; }
  h3 { font-size: 26px; }
  strong { color: #e8e8ee; }
  table { font-size: 0.85em; }
  section img { max-height: 360px; }
  section pre { font-size: 0.9em; }
  section .glossaire { position: absolute; left: 150px; right: 90px; bottom: 31px; font-size: 0.6em; line-height: 1.2; color: #c8c4d0; text-align: center; }
  section tr, section td { background-color: transparent !important; }
  section th { background-color: #272133 !important; font-weight: bolder; }
  th { color: #8393f0; }
  pre { background: #17151a; color: #ccc; }
  pre code, pre code.hljs, .hljs { color: inherit !important; }
  blockquote { border-left: 4px solid #67b26f; padding-left: 16px; color: #b8b8c0; font-style: normal; }
  section.lead { justify-content: center; text-align: center; }
  section.lead h1 { font-size: 60px; }
  section.lead h2 { font-size: 26px; color: #9aa0b5; font-weight: normal; }
  section.statement { justify-content: center; }
  section.statement h1 { font-size: 44px; }
  section.section { justify-content: center; }
  section.exercise { border-top: 10px solid #4a90d9; }
  section.correction { border-top: 10px solid #67b26f; }
  section.synthese { border-top: 10px solid #8393f0; }
  .hljs-keyword, .hljs-built_in { color: #8261f1; }
  .hljs-string { color: #298b52; }
  .hljs-number { color: #d24e45; }
  .hljs-comment { color: #717c88; }
  .hljs-title, .hljs-function { color: #9d6d0e; }
  .hljs-type, .hljs-params { color: #118797; }
paginate: true
header: "Tests logiciels avec Python"
footer: "![height:20px](assets/Logo-diginamic-color-blk.png)"
---

<!-- _class: lead -->

# Tests logiciels avec Python

## Du risque au verdict

---

<!-- _class: statement -->

# Un test ne prouve pas que le code est juste.

Il prouve qu'un scénario précis produit le résultat attendu, et **rien de plus**.

---

## Le programme du module

- 01\. Stratégie de test et analyse de risques
- 02\. Scénarios, cas limites et tables de décision
- 03\. Pyramide des tests et niveaux de recette
- 04\. pytest : assertions, organisation et paramétrage
- 05\. Fixtures et fabriques de données
- 06\. Doublures de test
- 07\. Tests d'intégration et base de test
- 08\. Tests d'API et vérification des contrats
- 09\. Couverture de code : mesurer sans se raconter d'histoires
- 10\. Recette, critères d'acceptation et non-régression
- 11\. Organiser et fiabiliser une suite de tests
- TP-02 et QCM de fin de module

---

## D'où l'on part

Le module 3 a laissé une API de réservation qui fonctionne : deux ressources, des routes vérifiées, une base SQLite, et un client de test qui ne démarre aucun serveur.

- `POST /salles`, `GET /salles`
- `POST /reservations`, `GET /reservations/{reservation_id}`
- `GET /salles/{salle_id}/reservations`, `DELETE /reservations/{reservation_id}`

Ce module ne réécrit pas cette API. Il apprend à prouver qu'elle fait ce qu'elle dit.

---

## Où l'on va

À la fin du module, vous saurez répondre à trois questions sur une suite de tests, sans hésiter.

- **Qu'est-ce qui est couvert ?** Un risque nommé, un scénario écrit, une assertion qui peut échouer.
- **Combien ça coûte ?** Un niveau de test choisi par le risque, pas par habitude.
- **Est-ce que ça tient ?** Une suite lisible, stable, rejouable en intégration continue.

---

<!-- _class: section -->

# 01 - Stratégie de test et analyse de risques


---

## I. Une suite verte prouve des propriétés, pas le logiciel

Partir du risque et pas de l'outil : décider où passe l'effort, et l'écrire.

```python
from fastapi.testclient import TestClient

from app.main import app

client = TestClient(app)
```

---

## La même route, tenue par une assertion

```python
def test_reservation_acceptee_sur_une_plage_libre():
    reponse = client.post(
        "/reservations",
        json={
            "salle_id": 1,
            "debut": "2027-01-11T09:00:00+01:00",
            "fin": "2027-01-11T11:00:00+01:00",
            "demandeur": "Groupe A",
            "effectif": 6,
        },
    )
    assert reponse.status_code == 201
```

- Il affirme une chose : cette salle, cette plage, cet effectif, la route rend 201.
- Il n'affirme ni l'enregistrement, ni l'apparition dans `GET /salles/1/reservations`.

<!--
Dérouler le test comme une commande passée au guichet : un corps, une réponse,
un code lu.
Demander ce que ce test ne dit pas, et faire énumérer : ni l'enregistrement, ni
la liste des réservations, ni l'en-tête de localisation.
Faire remarquer que le corps de la requête est écrit en clair, et que trois
tests de ce genre recopieront le même dictionnaire.
Piège : la réussite ne prouve rien sur la persistance, une réponse peut être
fabriquée sans écriture.
-->

---

## II. Propriété, assertion, verdict

| Mot | Ce qu'il est | Ici |
| --- | --- | --- |
| propriété | ce que le test affirme du système, écrit en français avant d'être écrit en code | une salle libre sur la plage demandée accepte une réservation |
| assertion | la traduction de la propriété en une comparaison exécutable | `assert reponse.status_code == 201` |
| verdict | le résultat, binaire, sans état intermédiaire | le test tient ou il ne tient pas |

Qui ne formule pas la propriété sans nommer une variable surveille un détail d'implémentation.

---

## III. Ce qu'un test suppose

- Que le jeu de données est représentatif du réel.
- Que l'environnement ressemble à celui du client.
- Que la propriété vérifiée est celle qui compte pour ce service.

Ce qu'un test suppose est donc **plus large** que ce qu'il prouve.

---

## IV. Quatre formes de test qui ne peut pas échouer

| Forme | Ce qu'on voit |
| --- | --- |
| aucune assertion | le test appelle la route et se termine |
| assertion vraie par construction | la route ne sait rendre que 200, et le test le vérifie |
| tautologie | l'attendu est recalculé par le code testé, ou comparé à lui-même |
| échec avalé | un `try` qui attrape tout, un saut conditionnel passé inaperçu |

Vert au premier lancement, vert après la panne : il prête une crédibilité qu'il **n'a pas**.

---

## V. Le seul contrôle qui tranche : le faire échouer

```python
# dans la route de création, avant le sabotage
if effectif > salle.capacite:
    raise CapaciteDepassee(...)

# le sabotage, à rétablir aussitôt
if effectif > 1_000_000:
    raise CapaciteDepassee(...)
```

- Si le test de l'effectif trop grand reste vert, il **ne surveille pas** la capacité.
- La campagne rend alors `4 passed` : les tests qui ont tenu, pas les défauts évités.

<!--
Montrer la règle écrite, puis la ligne de sabotage qui la remplace, et annoncer
qu'on la rétablit aussitôt.
Faire remarquer que tant que le test reste vert avec le sabotage en place, on ne
sait pas ce qu'il surveille.
Demander au groupe de prévoir le résultat de la campagne avant de la lancer,
puis de le comparer : c'est la seule façon de découvrir un test qui ne mord pas.
Piège : le sabotage et son rétablissement vont dans le même commit, sinon il
part en production ; et 4 passed compte les tests tenus, pas les défauts évités.
-->

---

## VI. Un `>=` écrit à la place d'un `>`

| Condition écrite | Effectif 8, Atelier | Effectif 9 |
| --- | --- | --- |
| `effectif > salle.capacite` | accepté | refusé, 409 `capacite_depassee` |
| `effectif >= salle.capacite` | refusé | refusé |

Un caractère de trop : la salle de huit places refuse huit personnes.

---

## VII. Trois moments, trois porteurs du coût

![Le défaut est le même aux trois moments ; ce qui change est qui le paie et sur quel temps](assets/deck/m4c01-trois-moments.svg)

- Au poste, la ligne est encore sous les yeux : le rétablissement est une relecture.
- Dans la suite, retrouver le test, reconstituer l'intention, corriger le code et le test.
- En production, l'usager paie d'abord, puis l'équipe sur un horaire subi.

---

## VIII. Un défaut livré devient une fonctionnalité

- Un client qui a appris à contourner un défaut continue après la correction.
- Le corriger devient un changement de contrat, avec un avertissement et un délai.

> Un test rend le défaut visible au moment où il est encore **gratuit**.

---

## IX. Un risque : un dommage futur, incertain mais plausible

- Le nommer ne le fait pas disparaître, il le rend traitable.
- Un risque nommé reçoit une décision, et c'est la décision qui place l'effort de test.
- Deux familles, parce qu'elles n'ont pas le même bénéficiaire.

---

## X. Deux familles, deux bénéficiaires

| Famille | Ce qui casse | Qui paie |
| --- | --- | --- |
| produit | ce que subit l'usager de l'API : statut, champ, règle métier, donnée | le programme appelant, puis la personne qui attend une salle |
| projet | rien chez l'usager, mais la livraison bloque ou ralentit | l'équipe, sur un temps qu'elle n'a pas choisi |

Un risque produit passe en premier : aucun autre acteur ne le voit avant l'incident.
<div class="glossaire"><strong>API</strong> : Application Programming Interface, l'interface de programmation qu'un programme expose à un autre sous contrat.</div>

---

## XI. Risque produit : quatre formes

| Forme | Exemple sur le socle |
| --- | --- |
| code de statut faux | 201 sur une réservation non écrite, 500 au lieu du 409 attendu |
| champ absent, renommé ou d'un type inattendu | `capacite` disparu de la réponse de `POST /salles` |
| règle métier qui ne tient pas | deux réservations sur la même plage, neuf personnes dans huit places |
| donnée perdue ou corrompue | ce qui ne se rattrape pas en redéployant |

Gravité : qu'est-ce que l'usager perd, combien sont touchés, la perte est-elle réparable.

---

## XII. Risque projet : quatre formes

| Forme | Exemple sur le socle |
| --- | --- |
| contrat changé sans témoin | un champ renommé sur une route que trois clients consomment |
| suite que personne n'ose lancer | trop lente ou bruyante, donc une livraison qui part non vérifiée |
| test qui échoue au hasard | l'équipe apprend à relancer au lieu de lire |
| environnement non reproductible | vert au poste, rouge en intégration continue : fuseau, version de Python |

Un risque projet mal traité devient un risque produit : la suite qu'on ne lance plus laisse partir le défaut.

---

## XIII. Trois sorties, et il y en a toujours une

![Un risque nommé reçoit une décision : testé, surveillé, ou accepté avec sa condition de réexamen](assets/deck/m4c01-trois-sorties.svg)

- Testé : un test automatique, qui vit aussi longtemps que le code qu'il surveille.
- Surveillé : aucun test, mais un compteur, une alerte, une relecture régulière.
- Accepté : ni test ni surveillance, avec une raison écrite et une condition de réexamen.

---

## XIV. Une décision, pas un oubli

| Ce qu'on écrit | Ce que ça vaut |
| --- | --- |
| "On ne teste pas le quota par demandeur." | un oubli : la phrase ne dit pas si c'est un trou ou un choix |
| "Le quota n'est pas testé, parce qu'aucune limite n'est fixée au contrat ; à réexaminer dès qu'un quota est arbitré." | une décision : elle porte une raison, nomme ce qui la rendrait caduque, et survit à celui qui l'a prise |

---

## XV. Quand s'arrête-t-on

- La campagne suffit quand chaque risque de gravité haute porte une décision **explicite**.
- Elle suffit quand aucune décision n'est vide : ce qui est accepté est écrit, pas oublié.
- Charge, performance et intrusion restent dehors : autre environnement, autre outillage.

---

## XVI. Le plan de test tient sur une page

| Risque | Scénario | Niveau | Donnée | Attendu | Priorité |
| --- | --- | --- | --- | --- | --- |
| plage réservée deux fois | salle 2, deux demandeurs | API | deux corps, mêmes `salle_id`, `debut`, `fin` | 201 puis 409 `salle_indisponible` | haute |
| effectif au-delà de la capacité | neuf visent l'Atelier | API | `effectif` à 9 sur une salle de 8 | 409 `capacite_depassee` | haute |

La ligne **s'écrit avant le test**, et le résultat attendu avant de le lancer.

---

## XVII. Ce que le plan n'est pas

- La liste des tests : un risque peut en demander trois, un test peut en couvrir deux.
- Une priorité négociable à la baisse : un risque haut reste haut, il change de décision.
- Un document qu'on relit seul : un risque mal nommé ne se voit pas dans un fichier vert.

---

## XVIII. Du risque au verdict

![Un risque nommé devient un scénario, une assertion, puis un verdict ; le risque accepté sort avant le test](assets/deck/m4c01-risque-vers-verdict.svg)

- Le trajet se parcourt toujours dans le même ordre, et il s'écrit.
- La branche du risque accepté ou surveillé est une **sortie**, pas un abandon.

---

<!-- _class: exercise -->

## XIX. Exercices du chapitre 01

Énoncés et corrigés : [exercices 1](https://github.com/DiginamicAcademy/cours-tests-logiciels-python/blob/main/01-strategie-test.md#01-exercices).

- 1\. Classer cinq risques : famille, gravité, décision et raison pour chacun.

---

<!-- _class: section -->

# 02 - Scénarios, cas limites et tables de décision


---

## I. Trois familles de scénarios

![Un même besoin se déroule de trois façons prévues : le chemin nominal, une branche alternative, un refus annoncé](assets/deck/m4c02-trois-familles.svg)

- Nominal : le chemin prévu, sans détour, et il rend `201`.
- Alternatif : une autre branche prévue, qui réussit aussi.
- Erreur : ce que le service refuse, avec son code et son corps.
- Chaque famille se termine sur une autre attente, donc une autre assertion.

---

## II. Le refus annoncé n'est pas la panne

- Le refus annoncé est au contrat : il porte un code et un corps.
- Il se teste donc aussi finement que le chemin nominal.
- La panne, base injoignable ou disque plein, ne se dérive pas d'un besoin.
- Un test qui emprunte deux familles **n'affirme rien de net**.

---

## III. Un nom de test se lit dans un rapport d'échec

- Le rapport le cite en `fichier.py::nom_du_test`, des mois plus tard, sans contexte.
- Trois choses dans le nom : la règle, la situation qui la déclenche, l'attendu.
- `test_erreur` ne dit ni laquelle ni décidée par quoi ; `test_reservation_2` numérote.
- Un nom long est acceptable, un nom faux **fige la faute et la protège**.

```python
def test_refuse_une_reservation_qui_recouvre_une_autre(): ...
def test_accepte_une_reservation_qui_touche_la_precedente(): ...
def test_un_effectif_superieur_a_la_capacite_rend_409(): ...
```

---

## IV. Classes d'équivalence

![Trois classes de la durée, séparées par les seuils 0 et 480 minutes, et les quatre bornes 0, 1, 480 et 481 testées à part](assets/deck/m4c02-classes.svg)

- Deux valeurs sont équivalentes quand le code les traite de la même façon.
- On coupe le domaine à chaque seuil de la règle : chaque morceau est une classe.
- Une classe se teste une fois, par un représentant pris loin des bornes.
- Le socle ne borne pas la durée : la borne de huit heures vient de l'exercice.

---

## V. Un représentant par classe, et pas plus

- Une valeur posée sur une borne teste deux choses, sans dire laquelle a cédé.
- Une classe peut n'avoir aucun intérieur : celle de 1 à 2 heures n'a que ses bornes.
- Un second représentant suit le même chemin : un seul suffit.

---

## VI. L'effectif 20 révèle une classe

- La règle parle d'une classe : un effectif qui tient dans la capacité, de 1 à 20.
- L'effectif 5 est un représentant, pris à l'intérieur et loin de la borne.
- L'effectif 20 dit que la classe **n'en était pas une** : le code a ajouté une règle.

---

## VII. La borne appartient-elle à la classe ?

- Le défaut classique n'est pas la comparaison absente, c'est **le cran d'à côté**.
- Autour d'un seuil, trois valeurs suffisent : seuil moins un, seuil, seuil plus un.
- En Python, le `e` de `ge` et de `le` veut dire égal : la borne est incluse.

| Contrainte | Sens | 480 accepté ? | 481 accepté ? |
| --- | --- | --- | --- |
| `le=480` | au plus 480 | oui | non |
| `lt=480` | strictement moins de 480 | non | non |

---

## VIII. Ce qui est accepté, et ce qui se recouvre

- La salle de test fixe sa capacité à 20 et porte deux réservations le 3 février 2027.

| Envoi | Attente | Code | Ce qui décide | Envoi | Attente | Code | Ce qui décide |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 11:00 à 12:00, effectif 5 | accepté | 201 | aucune règle ne s'oppose | 09:00 à 10:00, effectif 5 | refusé | 409 | doublon exact |
| 10:00 à 11:00, effectif 5 | accepté | 201 | les plages se touchent, sans se recouvrir | 15:00 à 15:30, effectif 5 | refusé | 409 | plage incluse dans une autre |
| 09:30 à 11:00, effectif 5 | refusé | 409 | recouvrement d'une demi-heure |  |  |  |  |

---

## IX. Durée, capacité, existence

| Envoi | Attente | Code | Ce qui décide | Envoi | Attente | Code | Ce qui décide |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 12:00 à 12:00, effectif 5 | refusé | 422 | durée nulle | 11:00 à 12:00, effectif 21 | refusé | 409 | effectif au-delà de la capacité |
| 13:00 à 12:30, effectif 5 | refusé | 422 | fin antérieure au début | 11:00 à 12:00, salle 99 | refusé | 404 | l'identifiant 99 n'existe pas |
| 09:00 à 18:00, effectif 5 | refusé | 422 | au-delà des 8 heures ajoutées |  |  |  |  |

- Une capacité modifiée invalide deux lignes, et **rien ne le signale**.

---

## X. Trois codes, trois natures de refus

- `422` pour une charge utile invalide, que le client corrige.
- `404` pour une ressource visée qui n'existe pas.
- `409` pour une demande bien formée à laquelle l'état s'oppose.

---

## XI. Deux plages qui se touchent ne se recouvrent pas

![Une demande qui commence à la fin d'une réservation est acceptée ; celle qui empiète sur la précédente est refusée](assets/deck/m4c02-plages.svg)

- Plages semi-ouvertes : le début appartient à la plage, la fin à la suivante.
- C'est ce qui permet d'enchaîner deux réservations dans la même salle.

---

## XII. La condition, en une ligne

```python
def se_recouvrent(debut_a, fin_a, debut_b, fin_b) -> bool:
    """Deux plages [debut, fin) se recouvrent-elles ?"""
    return debut_a < fin_b and debut_b < fin_a
```

- Écrire `<=` au lieu de `<` refuse toute réservation contiguë.
- Aucun test qui ne place pas deux plages bord à bord ne le voit.

---

## XIII. La table de décision

- La prose raconte les cas qu'on a pensés, et se tait sur les autres.
- Une table les énumère tous : l'absence d'une ligne devient visible.
- n conditions binaires donnent 2 puissance n lignes : un point de départ.

---

## XIV. Huit combinaisons, cinq règles

- Le tarif : 24,00 euros l'heure, moitié de plus le week-end, moins 20 pour cent adhérent.
- Le tarif réduit plafonne à 15,00 euros l'heure.

| Règle | Adhérent | Tarif réduit | Week-end | Prix horaire | Règle | Adhérent | Tarif réduit | Week-end | Prix horaire |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R1 | non | non | non | 24,00 | R4 | oui | non | oui | 28,80 |
| R2 | non | non | oui | 36,00 | R5 | - | oui | - | 15,00 |
| R3 | oui | non | non | 19,20 |  |  |  |  |  |

- La fusion de R5 tient à un nombre, le plafond, **pas à l'élégance** de la table.

---

## XV. Ce qui rend une fusion illégitime

- Deux réductions licites : condition indifférente, combinaison impossible.
- Fusionner deux actions différentes fige une erreur de prix.
- Avec un plafond à 25,00, R5 éclaterait : sept lignes au lieu de cinq.
- Une table réduite se relit à l'envers : quelle combinaison y tombe ?

---

## XVI. Un corps qui ne ressemble pas au contrat

- Six situations, et aucune ne s'invente : chacune se lit dans le modèle déclaré.

| Envoi | Code | Ce que le client apprend | Envoi | Code | Ce que le client apprend |
| --- | --- | --- | --- | --- | --- |
| JSON illisible | 422 | échec de décodage, la route n'est pas appelée | type convertible | 201 | la chaîne "12" devient l'entier 12 en mode permissif |
| champ obligatoire absent | 422 | `["body", "salle_id"]`, l'emplacement du champ | `null` sur un champ obligatoire | 422 | refusé, pour une autre raison qu'une absence |
| champ en trop | 201 | Pydantic l'ignore : il disparaît sans un mot | chaîne trop longue | 422 | une borne de longueur, donc une classe d'équivalence |
<div class="glossaire"><strong>JSON</strong> : JavaScript Object Notation, format texte à six types de valeur que l'API échange.</div>

---

## XVII. Une valeur licite de forme, illicite de sens

![Le corps passe le modèle puis se heurte à la règle de gestion : deux niveaux, deux codes de refus](assets/deck/m4c02-deux-niveaux.svg)

- Un nom fait d'une espace : `min_length=1` compte un caractère, le schéma passe.
- Un début dans le passé : déclaré au champ, `422` ; contre l'horloge, `409`.
- Un effectif de `1000000000` est un entier positif : la capacité refuse, en `409`.
- Une apostrophe n'est pas un abus : la valeur est relue si la requête est paramétrée.

---

## XVIII. Deux niveaux, deux tests

- La forme appartient au modèle : elle se teste par le corps envoyé.
- Le sens appartient à la règle : il se teste par l'état du service.
- Un test qui vérifie les deux à la fois **ne dit jamais lequel a cédé**.

---

<!-- _class: exercise -->

## XIX. Exercices du chapitre 02

Énoncés et corrigés : [exercices 2 à 4](https://github.com/DiginamicAcademy/cours-tests-logiciels-python/blob/main/02-scenarios-cas-limites.md#02-exercices).

- 2\. Les classes d'un tarif dégressif, et la classe sans valeur intérieure.
- 3\. Les bornes d'une plage de réservation, un envoi par ligne.
- 4\. Une table de remise à construire, puis à réduire sans perdre un cas.

---

<!-- _class: section -->

# 03 - Pyramide des tests et niveaux de recette


---

## I. Les cinq cibles de test

Tous les tests ne se valent pas : choisir le niveau qui rend un échec lisible.

Deux réservations ne peuvent pas occuper la même plage dans la même salle. Cette règle n'existe à aucun niveau unique : il faut d'abord voir où elle est écrite.

```python
# app/services/reservations.py
from datetime import datetime


def chevauche(
    debut_a: datetime,
    fin_a: datetime,
    debut_b: datetime,
    fin_b: datetime,
) -> bool:
    """Deux plages se chevauchent si chacune commence avant que l'autre ne finisse."""
    return debut_a < fin_b and debut_b < fin_a
```

- Deux plages qui se touchent ne se chevauchent pas : la comparaison stricte le dit.
- Le nom de la fonction ne le dit pas, et c'est une décision de borne.
- Cette décision ne se relit qu'au test qui la fixe.

<!--
Montrer la fonction seule, sans route et sans base, et demander au groupe où la
règle de chevauchement est écrite dans le projet.
Faire remarquer que la comparaison est stricte : deux plages qui se touchent ne
se recouvrent pas, et c'est une décision de borne, pas un détail de syntaxe.
Demander quel test fixe cette décision, et pourquoi le nom de la fonction ne
suffit pas à la décrire.
Piège : déplacer cette fonction dans la route ferait passer la règle du côté du
transport, où elle ne se testerait plus au même prix.
-->

---

## II. Ce que chaque cible laisse réel

| Cible | Ce qui est réel | Ce qui est remplacé | Ce qu'un échec localise | Cible | Ce qui est réel | Ce qui est remplacé | Ce qu'un échec localise |
| --- | --- | --- | --- | --- | --- | --- | --- |
| unitaire | la fonction et ses types | base, réseau, horloge, client | la fonction, une branche | système | l'application déployée, sa configuration | l'utilisateur | le déploiement, le câblage, les migrations |
| intégration | le code et une base SQLite | le client, le réseau | la requête, la contrainte | bout en bout | toute la chaîne, le client compris | rien | le parcours, sans dire où |
| API | l'application, la validation, une base de test | le client extérieur | la route et son contrat |  |  |  |  |

Un niveau se définit par ce qu'il laisse réel, pas par ce qu'il vérifie. Unitaire, intégration et bout en bout comptent le réel engagé ; API et système disent ce que le test traverse.

Ces cinq noms sont des cibles du parcours, pas les niveaux d'ISTQB (International Software Testing Qualifications Board).
<div class="glossaire"><strong>SQLite</strong> : moteur SQL sans serveur : la base est un fichier.</div>

---

## III. L'unitaire affirme la comparaison

```python
# tests/unit/test_chevauchement.py
from datetime import datetime

from app.services.reservations import chevauche


def test_deux_plages_qui_se_touchent_ne_se_chevauchent_pas() -> None:
    assert not chevauche(
        datetime(2027, 3, 4, 9, 0),
        datetime(2027, 3, 4, 10, 0),
        datetime(2027, 3, 4, 10, 0),
        datetime(2027, 3, 4, 11, 0),
    )
```

- Il ne prépare rien et n'ouvre aucune ressource.
- Il échoue pour **une seule raison possible** : la comparaison a changé.
- Aucune base, aucune variable, aucun port ne peut en être la cause.

<!--
Montrer un test qui n'ouvre rien : ni base, ni client, ni variable de module.
Faire remarquer que l'échec ne peut venir que de la comparaison elle-même, ce
qui rend le diagnostic immédiat.
Demander au groupe ce que ce test ne dirait plus s'il fallait une fixture pour
l'écrire, et laisser constater le prix d'un niveau choisi trop haut.
Piège : la borne du milieu, dix heures contre dix heures, se lit mal ; faire
verbaliser que les deux plages se touchent exactement et que le strict tranche.
-->

---

## IV. L'intégration affirme la contrainte

```python
# tests/integration/test_reservations_base.py
from datetime import datetime

import pytest
from sqlalchemy.exc import IntegrityError

from app.models import Reservation, Salle


def test_la_base_refuse_deux_reservations_au_meme_debut(session) -> None:
    """session est une session ouverte sur une base SQLite de test, vide au départ."""
    salle = Salle(nom="Arago", capacite=8)
    session.add(salle)
    session.commit()
```

<!--
Montrer la mise en place avant la démonstration : une salle neuve, puis sa
validation, avant toute réservation.
Faire remarquer que la session arrive en paramètre et vient d'une fixture, jamais
d'un appel direct au moteur.
Demander pourquoi la salle est créée avant la réservation, et laisser répondre :
la clé étrangère exige une ligne qui existe déjà.
Piège : sur une base non vide, la première réservation peut déjà violer une
contrainte, et le test échoue pour une autre raison que celle qu'il annonce.
-->

---

## La première réservation, celle qui doit passer

```python
    session.add(
        Reservation(
            salle_id=salle.id,
            debut=datetime(2027, 3, 4, 9, 0),
            fin=datetime(2027, 3, 4, 10, 0),
            demandeur="Groupe A",
            effectif=6,
        )
    )
    session.commit()
```

<!--
Montrer la première réservation écrite avec la session de test, puis sa
validation.
Faire remarquer que la plage est choisie pour laisser la place à la seconde, et
que cet espacement est une intention, pas un hasard.
Demander ce qui se passerait si cette réservation échouait, et faire répondre :
le test n'atteindrait jamais le refus qu'il annonce.
Piège : une mise en place non vérifiée rend le test de refus muet sur ses propres
conditions.
-->

---

## La même plage, une autre fin, et le refus attendu

```python
    session.add(
        Reservation(
            salle_id=salle.id,
            debut=datetime(2027, 3, 4, 9, 0),
            fin=datetime(2027, 3, 4, 11, 0),
            demandeur="Groupe B",
            effectif=4,
        )
    )
    with pytest.raises(IntegrityError):
        session.commit()
```
<div class="glossaire"><strong>pytest</strong> : outil de test Python : il découvre les fichiers test_*.py et exécute leurs fonctions.</div>

<!--
Le formateur rejoue le même début de plage avec une autre fin, puis attend le
refus de la base.
Faire remarquer que ce n'est pas la route qui refuse mais la contrainte écrite
dans le schéma : le test situe le refus à son endroit.
Demander ce que prouverait ce test si la contrainte n'existait pas, et faire
constater que rien ne serait levé.
Piège : sans contrainte d'unicité posée explicitement, les deux lignes passent,
et le test reste vert pour une mauvaise raison.
-->

---

## V. Ce que la table ne voit pas

- La contrainte d'unicité sur (salle_id, debut) arrête le doublon exact.
- Une réservation de 9 h et une autre de 10 h pour la même salle passent.
- Le chevauchement partiel reste au code, et c'est la route qui le prouve.

---

## VI. L'API affirme le refus au client

Le test part de l'extérieur : il envoie un corps JSON (JavaScript Object Notation), lit un code de statut, et s'arrête là.

```python
# tests/api/test_reservations_route.py
def test_une_plage_deja_prise_rend_409(client) -> None:
    salle = client.post("/salles", json={"nom": "Arago", "capacite": 8}).json()
    corps = {
        "salle_id": salle["id"],
        "debut": "2027-03-04T09:00:00+01:00",
        "fin": "2027-03-04T10:00:00+01:00",
        "demandeur": "Groupe A",
        "effectif": 6,
    }
    assert client.post("/reservations", json=corps).status_code == 201

    reponse = client.post("/reservations", json=corps)

    assert reponse.status_code == 409
```

Le chevauchement partiel ne se prouve **qu'ici**, sur la route.

<!--
Dérouler le test comme un client extérieur : créer une salle, poser une
réservation, rejouer le même corps.
Faire remarquer que la seconde requête réutilise le dictionnaire de la première,
ce qui rend le recouvrement exact et non supposé.
Demander au groupe pourquoi ce test ne peut pas s'écrire en unitaire, et faire
répondre : le recouvrement naît du passage par la route et par la base.
Piège : si le premier appel n'est pas vérifié à 201, un échec du premier envoi
ferait passer le 409 pour la bonne raison.
-->

---

## VII. Trois tests, trois affirmations

| Niveau | Ce qu'il affirme | Ce qu'il ne dit pas |
| --- | --- | --- |
| unitaire | la comparaison, chevauchement partiel compris | que la route appelle bien cette fonction |
| intégration | la base refuse le doublon exact de début | que le refus est traduit en 409 |
| API | le refus arrive au client sous la forme d'un 409 | d'où vient le refus, ni les accès concurrents |

Remplacer la contrainte de la base par un contrôle en Python laisse l'API vert et l'intégration rouge : c'est exactement l'information qu'on veut.

---

## VIII. Le niveau le plus bas qui couvre le risque

![Un échec unitaire ne laisse qu'une cause possible, un échec de bout en bout laisse chercher dans toute la chaîne](assets/deck/m4c03-localisation.svg)

Le niveau bas ne rend pas le test plus juste, il rend l'échec plus **lisible**.

---

## IX. Trois questions, dans cet ordre

![Trois questions enchaînées : le risque et son code, le niveau le plus bas qui traverse ce code, ce qui reste non prouvé](assets/deck/m4c03-niveau-bas.svg)

La deuxième porte le mot important : sans le remplacer.

---

## X. Sans le remplacer

- Un test unitaire qui double la base prouve **le double, pas la base**.
- Si le risque est la contrainte d'unicité, le niveau bas est l'intégration.
- Un 409 prouve que le refus arrive au client, pas d'où il vient.
- Ce qui reste non prouvé se note, se couvre ailleurs ou s'accepte.

---

## XI. La pyramide et son coût

![Trois étages : les unitaires nombreux en bas, les tests d'API au milieu, quelques parcours de bout en bout en haut](assets/deck/m4c03-pyramide.svg)

- Attribuée à Mike Cohn, Succeeding with Agile, 2009 : Unit, Service, UI.
- Le découpage unitaire, intégration, bout en bout est une reformulation ultérieure.
- Un niveau haut coûte plus cher par test, d'où cette forme.

---

## XII. La forme découle du choix par risque

- Un bout en bout par règle de comparaison donne une suite lente et fragile.
- Que des unitaires donne une suite rapide, aveugle au câblage de l'application.
- Une suite ordonnée peut n'affirmer rien : la forme ne dit pas la pertinence.

---

## XIII. Une suite d'API prend une forme couchée

![Un client de test traverse la route, la validation, la session et la base sans ouvrir ni serveur ni port](assets/deck/m4c03-testclient.svg)

- Un test d'API coûte presque le même prix qu'un test unitaire.
- Il traverse d'un coup la route, la validation, la session et la base.
- Quand les deux coûtent le même prix, écrivez les deux : chacun garde son rôle.

---

## XIV. Un niveau haut se paie quatre fois

![Les quatre coûts d'un test de niveau haut : à l'écriture, à chaque exécution, à chaque échec, à chaque changement](assets/deck/m4c03-cout.svg)

---

## XV. Le cône de glace

- Beaucoup de bout en bout, peu d'unitaires : la suite devient lente.
- Elle tombe pour des raisons extérieures, et plus personne ne lit ses échecs.
- Une suite qu'on ne lit plus ne protège plus rien.

---

## XVI. Ce que seul le bout en bout voit

- Une variable d'environnement absente du déploiement.
- Une dépendance mal branchée entre deux processus.
- Une migration oubliée au démarrage.
- Une sérialisation qui diffère entre deux versions.

Il se choisit **sur des parcours, pas sur des règles** : leur rareté fait leur valeur.

---

## XVII. Recette métier, recette utilisateur, non-régression

Une campagne demande si le code fait ce qu'il annonce. Une recette, si c'est bien **ce qui était demandé**.

| Recette | Qui juge, et sur quoi | Quelle preuve | Quelle décision |
| --- | --- | --- | --- |
| métier | le commanditaire, sur le cahier des charges | les scénarios exécutés et leurs résultats | accepter, refuser, accepter avec réserve |
| utilisateur | les usagers, sur leurs usages réels | les anomalies observées en situation | adopter l'outil, ou exiger des corrections |
| non-régression | l'équipe technique, sur la version livrée | la suite automatisée et une campagne ciblée | livrer, ou ne pas livrer |

---

## XVIII. Trois traits, aucun technique

- Le juge : une personne qui ne lit pas le code et n'a pas à le lire.
- La preuve : un procès-verbal daté, avec scénarios, résultats et écarts.
- La décision : accepter, refuser, ou accepter en listant ce qui reste ouvert.

Un test vert dans un terminal informe l'équipe, pas le client.

---

## XIX. La recette utilisateur déplace le juge

- Les usagers, sur leurs données, dans leur environnement.
- Elle ne vérifie pas qu'une règle est respectée, mais qu'on peut travailler.
- Un formulaire conforme peut demander douze clics là où le métier en attend trois.
- Aucun test automatique ne le dira.

---

## XX. Un test de non-régression protège une règle

- Il ne protège pas le code, mais le comportement que le défaut violait.
- Il protège le retour du même défaut par une autre main.
- Deux pièges le vident : reproduire l'ancienne implémentation, le croire exhaustif.
- Ce qui n'a jamais été affirmé reste non protégé.

---

## XXI. Nommer la règle, pas l'incident

| Nom du test | Ce qu'il dit des mois plus tard |
| --- | --- |
| `test_une_reservation_qui_finit_a_dix_heures_laisse_la_plage_de_dix_heures` | la règle, et rien qu'elle |
| `test_bug_XXXX` | plus rien : le suivi est archivé |

C'est la mémoire de l'équipe, écrite dans l'endroit que personne n'oublie de consulter : la suite.

---

## XXII. La campagne n'est pas la suite

- La suite est permanente et couvre ce que l'équipe a déjà appris.
- La campagne se mène sur le périmètre de ce qui change, avant une livraison.
- Un défaut trouvé par campagne devient un test de suite.

---

## XXIII. Ce qu'on n'automatise pas

- Le jugement : un test dit qu'un message existe, pas qu'il est compréhensible.
- L'exploratoire : un script rejoue ce que quelqu'un a déjà imaginé.
- L'esthétique et l'ergonomie : aucune assertion ne tranche l'ordre des champs.

On vérifie autrement : relecture, essai, décision écrite.

---

## XXIV. Six contrôles d'API se lisent (I)

Six contrôles se lisent en séance, pas dans la suite.

- Les noms de champs : un `fin` ici, un `date_fin` dans l'API voisine.
- La lisibilité du message d'erreur pour l'humain qui le reçoit à l'écran.
- La cohérence entre la documentation publiée et l'usage qu'on en fait.

---

## XXV. Six contrôles d'API se lisent (II)

- Le temps de réponse perçu : une mesure de charge, hors du périmètre du module.
- Le choix d'un code de statut quand deux se défendent, 409 ou 422.
- L'accueil d'un premier appelant : comprend-il quoi envoyer sans poser la question ?

---

## XXVI. Le test qui coûte plus qu'il ne rapporte

- Il tombe à chaque renommage interne, sans qu'aucun comportement ne change.
- Il affirme sur un détail : un attribut privé, l'ordre des appels internes.
- Sa préparation est plus longue que ce qu'il vérifie.
- Il porte une marque d'instabilité depuis plus d'une livraison.

---

## XXVII. Changer le code, ou changer le test ?

- Si c'est toujours le test, il vérifie la forme et pas le comportement.
- Il se réécrit au niveau du contrat, ou il se supprime.
- Supprimer un mauvais test est un gain ; le garder est une dette.

Un test bruyant coûte **plus cher que son absence** : il use la confiance.

---

<!-- _class: exercise -->

## XXVIII. Exercices du chapitre 03

Énoncés et corrigés : [exercices 5](https://github.com/DiginamicAcademy/cours-tests-logiciels-python/blob/main/03-pyramide-tests.md#03-exercices).

- 5\. Répartir six scénarios entre les niveaux, et dire ce que chacun ne prouve pas.

---

<!-- _class: section -->

# 04 - pytest : assertions, organisation et paramétrage




---

## I. Aucun test trouvé, aucun rouge

| Ce qui est examiné | Forme retenue | Option qui la change |
| --- | --- | --- |
| fichiers | `test_*.py`, `*_test.py` | `python_files` |
| fonctions | nom commençant par `test` | `python_functions` |
| classes | nom commençant par `Test`, sans `__init__` | `python_classes` |

Le filtre porte sur le nom, jamais sur le contenu du fichier.

---

## II. Deux fonctions dans le fichier, une seule au rapport

```python
# tests/test_capacite.py
from app.models.salle import SalleCreate


def test_capacite_normale_acceptee():
    assert SalleCreate(nom="Atelier", capacite=12).capacite == 12


def verifie_capacite_nulle():
    """Jamais exécutée : le nom ne commence pas par test."""
    SalleCreate(nom="Atelier", capacite=0)
```

`python -m pytest` rend `1 passed`, avec deux fonctions dans le fichier.

<!--
Montrer le fichier, puis le résultat de la collecte : une seule fonction
retenue sur les deux écrites.
Faire remarquer le nom de la seconde, qui commence par vérifie, et rappeler que
pytest ne collecte que le préfixe test.
Demander au groupe comment détecter ce genre de trou dans une suite qui passe,
et mener vers la couverture plutôt que vers la relecture.
Piège : une fonction d'aide nommée test est collectée et exécutée ; le nom se
choisit en fonction de la collecte, pas du goût.
-->

---

## III. Ce qui est ignoré en silence

![La découverte écarte un fichier, une fonction ou une classe dont le nom ne convient pas, sans le dire et sans rien compter](assets/deck/m4c04-collecte.svg)

- Une fonction `verifie_...`, une classe `CapaciteTest` ou pourvue d'un constructeur.
- Un dossier hors de `testpaths`, ou une campagne lancée depuis un autre dossier.
- Le symptôme est constant : `no tests ran`, et le code de sortie 5.

---

## IV. Voir ce qui serait lancé

```bash
# depuis la racine du projet
python -m pytest --collect-only -q
```

- Énumère ce qu'une campagne exécuterait, **sans rien exécuter**.
- `--strict-markers` transforme un marqueur inconnu en erreur de collecte.
- Posé dans `addopts`, il vaut pour toute campagne du projet.

---

## V. Un test qui rend au lieu d'affirmer

```python
def test_capacite():
    return salle.capacite == 12  # la valeur rendue n'est lue par personne
```

- Un test n'affirme que par `assert` : cette valeur de retour est ignorée.
- `filterwarnings = ["error"]` transforme l'avertissement en échec.

---

## VI. Une propriété, une assertion

- Un nom qui annonce trois choses ment sur ce qu'il prouve.
- Le premier échec masque les deux autres.

```python
def test_creation_salle_rend_201():
    reponse = client.post("/salles", json={"nom": "Atelier", "capacite": 12})
    assert reponse.status_code == 201


def test_creation_salle_rend_la_salle_creee():
    reponse = client.post("/salles", json={"nom": "Atelier", "capacite": 12})
    corps = reponse.json()
    assert corps["nom"] == "Atelier"
    assert corps["capacite"] == 12
```

- Deux tests, deux créations : le prix, payé une fois dans une préparation partagée.

<!--
Montrer les deux tests côte à côte et demander combien de propriétés le premier
énonce.
Faire remarquer que le premier échec masque les suivants : un nom qui annonce
trois choses ne localise aucune des trois.
Demander ce que coûte la deuxième création de salle, et laisser constater deux
requêtes là où une préparation partagée suffirait.
Piège : le nom du test est le premier message d'échec qu'on lira ; un nom large
fabrique un diagnostic faux.
-->

---

## VII. Ce que l'échec affiche

![Le rapport remonte du nom du test à l'expression réécrite, mais la cause reste dans un corps qu'il n'affiche pas](assets/deck/m4c04-echec.svg)

- `assert 422 == 201` nomme la valeur obtenue, puis la valeur attendue.
- Le corps de la réponse **n'y est pas**.
- `assert reponse.status_code == 201, reponse.text` l'ajoute au rapport.

---

## VIII. Nommer la valeur attendue

| Écrit dans le test | Ce que l'échec établit |
| --- | --- |
| `assert corps["nom"]` | qu'une chaîne existe, vide comprise |
| `assert corps["nom"] == "Atelier"` | la valeur attendue, nommée |
| `assert reponse.status_code == 201` | le code, sans la cause du refus |
| le même, suivi de `f"corps rendu : {reponse.text}"` | le code, et le corps qui l'explique |

Une seconde propriété appelle un second test.

---

## IX. `pytest.raises` inverse le verdict

- Le test est vert quand l'exception est levée, rouge si rien ne lève.
- `raises` s'emploie sur une exception, **jamais sur un code de statut**.
- Une 404 s'observe par `reponse.status_code == 404`, sans exception.

```python
import pytest
from pydantic import ValidationError

from app.models.reservation import ReservationCreate

CORPS = {"salle_id": 1, "debut": "2027-01-11T10:00:00+01:00",
         "fin": "2027-01-11T09:00:00+01:00", "demandeur": "Camille", "effectif": 6}


def test_fin_avant_debut_refusee():
    with pytest.raises(ValidationError):
        ReservationCreate(**CORPS)
```

<!--
Montrer le renversement : le test passe quand l'exception tombe, et échoue quand
rien ne tombe.
Faire remarquer que ce mécanisme ne vaut que pour une exception levée par le
code appelé, jamais pour un code de statut rendu par une route.
Demander au groupe comment un 404 s'observe, et faire répondre par le code de
la réponse, lu et comparé.
Piège : écrire un raises autour d'un appel qui rend une réponse ne lève jamais ;
le test échoue alors pour une raison incompréhensible au premier abord.
-->

---

## X. `match` cherche un fragment

```python
# le même test, avec le filtre de message
def test_fin_avant_debut_refusee():
    with pytest.raises(ValidationError, match="postérieure au début"):
        ReservationCreate(**CORPS)
```

- `match` cherche le fragment dans le texte de l'exception, **il ne le compare pas**.
- Son argument est une expression régulière : un point vaut n'importe quel caractère.
- Une parenthèse dans le fragment s'échappe par `re.escape`.

---

## XI. Jusqu'où affirmer sur un message

| Ce qu'on affirme | Ce que cela coûte |
| --- | --- |
| la phrase entière du message | le test tombe à chaque reformulation, sans comportement changé |
| le fragment qui nomme la règle | le test suit les retouches de prose |
| un identifiant stable, quand le code en expose un | le message redevient libre |

---

## XII. `tests/` en miroir des domaines

![Les tests rangés par domaine et par niveau, avec un conftest.py à la racine de tests](assets/deck/m4c04-arborescence.svg)

- Un fichier par domaine, un sous-dossier par niveau séparé.
- Le miroir suit les domaines de l'application, pas les fichiers source.
- `conftest.py` à la racine de `tests/`.

---

## XIII. `conftest.py`, la fixture sans import

```python
# tests/conftest.py
import pytest
from fastapi.testclient import TestClient

from app.main import app


@pytest.fixture
def client() -> TestClient:
    return TestClient(app)
```

- Ce qu'il définit **n'a pas besoin d'être importé** : le nom devient un paramètre.
- `def test_liste_des_salles_vide(client):` l'obtient par son nom.
- Une fixture est appelée à chaque test.
- Un `client = TestClient(app)` en tête de fichier serait construit à l'import.
<div class="glossaire"><strong>fixture</strong> : préparation réutilisable qu'un test reçoit en paramètre ; pytest l'ouvre avant et la libère après.</div>

<!--
Montrer le fichier conftest et faire remarquer qu'aucun test ne l'importe.
Demander comment un test obtient le client, et faire nommer le paramètre :
l'injection se fait par le nom, pas par un import.
Faire remarquer que la fixture est appelée à chaque test, donc l'objet est neuf,
là où une construction en tête de fichier serait faite une fois pour toutes.
Piège : le conftest ne vaut que pour son dossier et ses sous-dossiers ; un test
placé ailleurs ne le voit pas et échoue sur un nom introuvable.
-->

---

## XIV. Ce qui monte, ce qui reste

| Monte dans `conftest.py` | Reste dans le fichier de test |
| --- | --- |
| ce dont deux fichiers ont besoin | ce qu'un seul fichier utilise |
| une préparation qui porte une décision unique : quelle application, quelle base | une donnée propre à un cas |

Le client ne porte pas d'état, la base en porte : sa préparation s'écrit une seule fois.

---

## XV. `pyproject.toml`, les règles une fois

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
pythonpath = ["."]
addopts = "-ra --strict-markers"
filterwarnings = ["error"]
markers = [
    "rapide: ne touche ni base de données ni réseau",
    "lent: demande une base, un fichier ou un service",
]
```

> Une option tapée à la main n'existe **que pour la personne qui l'a tapée**.

<!--
Montrer le fichier de réglage et faire nommer ce que chaque clé évite de
retaper.
Demander au groupe ce qui se passe pour un collègue qui clone le dépôt sans
connaître les options, et faire répondre : il obtient les mêmes règles.
Faire remarquer que transformer les avertissements en erreurs rend visible ce
qui était ignoré jusqu'ici, et que la première campagne peut rougir.
Piège : addopts s'applique à toute campagne lancée depuis ce dossier, y compris
en intégration continue ; une option ajoutée ici s'impose à tous.
-->

---

## XVI. Ce que chaque réglage change

| Réglage | Effet | Réglage | Effet |
| --- | --- | --- | --- |
| `testpaths` | la collecte démarre dans `tests/` ; ailleurs, plus rien n'est vu | `filterwarnings` | un avertissement devient un échec |
| `pythonpath` | la racine entre dans le chemin d'import, même lancé par un autre outil | `markers` | chaque marqueur déclaré et son sens |
| `addopts` | `-ra` et `--strict-markers` à chaque campagne |  |  |

Ces règles valent pour toute campagne lancée depuis ce dossier, y compris l'intégration continue.

---

## XVII. Quatre tests qui ne diffèrent que par une valeur

- La copie n'ajoute aucune couverture, elle ajoute des endroits à corriger.
- Un des quatre cas sera oublié à la première évolution.
- `parametrize` extrait la seule valeur qui bouge.

---

## XVIII. Un corps, quatre cas

```python
# une fonction, quatre cas
@pytest.mark.parametrize("capacite", [0, -1, 501, 2000])
def test_capacite_hors_bornes_refusee(capacite):
    with pytest.raises(ValidationError):
        SalleCreate(nom="Atelier", capacite=capacite)
```

- Le décorateur appelle la fonction une fois par valeur, chaque appel est un test.
- Le rapport rend `4 passed`, une ligne par cas, nommée d'après la valeur.
- Plusieurs paramètres se déclarent de la même façon, sous forme de tuples.

---

## XIX. Nommer chaque cas

```python
@pytest.mark.parametrize(
    "capacite",
    [
        pytest.param(0, id="capacite nulle"),
        pytest.param(-1, id="capacite negative"),
        pytest.param(501, id="un au-dessus du maximum"),
    ],
)
def test_capacite_refusee(capacite):
    with pytest.raises(ValidationError):
        SalleCreate(nom="Atelier", capacite=capacite)
```

- Sans nom, l'identifiant est la valeur convertie en texte, illisible sur un tuple.
- `pytest.param` nomme sur place, là où une liste `ids` se décale à l'insertion.
- Le rapport affiche `test_capacite_refusee[capacite nulle]`.
- `marks=` marque un seul cas, sans marquer les autres.

<!--
Montrer le décorateur, lancer la campagne, puis faire lire les identifiants
dans le rapport.
Demander ce que donnerait le même cas sans nom, et faire constater la valeur
brute entre crochets, illisible sur un tuple.
Faire remarquer que pytest.param nomme à côté de la valeur, là où une liste ids
se décale au premier ajout.
Piège : un identifiant en double, ou une liste ids plus courte que les valeurs,
corrompt la lecture du rapport sans produire d'erreur.
-->

---

## XX. Le paramétrage a une limite

- Le corps doit être identique partout, sinon il faut deux tests.
- Un `if` dans le corps cache deux comportements derrière un même verdict.
- Le rapport ne dit plus lequel est tombé.
- Un cas accepté n'y entre pas : il attend une valeur, pas une exception.

---

## XXI. Une étiquette, pas un rangement

```python
# tests/test_reservations.py
@pytest.mark.rapide
def test_deux_plages_qui_se_touchent_ne_se_chevauchent_pas():
    assert chevauche(DEBUT_A, FIN_A, DEBUT_B, FIN_B) is False


@pytest.mark.lent
def test_creation_puis_annulation_libere_la_plage(client):
    ...  # le corps demande une base de test
```

- Un marqueur **ne change pas l'exécution**, il rend le test sélectionnable.
- Le dossier range par niveau, le marqueur dit ce que le test coûte.
- Un marqueur vaut pour une fonction, une classe, ou un fichier par `pytestmark`.

<!--
Montrer les deux marqueurs et faire remarquer que rien ne change à l'exécution :
l'affichage est identique.
Demander ce qu'apporte l'étiquette si elle ne change pas le comportement, et
faire nommer la sélection : lancer les rapides avant de pousser.
Faire remarquer que le dossier range et que le marqueur dit ce que le test
coûte : deux informations différentes, sur deux plans différents.
Piège : un marqueur non déclaré passe sans bruit tant que la campagne ne le
sélectionne pas ; le mode strict est ce qui le rend visible.
-->

---

## XXII. Sélectionner une campagne

```bash
python -m pytest -m rapide
python -m pytest -m "not lent"
```

- `-m` filtre sur les marqueurs, `-k` sur les noms, avec `and`, `or` et `not`.
- `-m rapide` rend `1 passed, 1 deselected` : le compte dit ce qui est écarté.

---

## XXIII. La faute de frappe, et le silence qu'elle fait

- Un marqueur non déclaré ne casse rien : pytest **avertit et poursuit**.
- `@pytest.mark.rapid` ne sélectionne alors rien : `no tests ran`, code 5.
- `--strict-markers` en fait une erreur de collecte, nommée au premier lancement.

---

<!-- _class: exercise -->

## XXIV. Exercices du chapitre 04

Énoncés et corrigés : [exercices 6 à 8](https://github.com/DiginamicAcademy/cours-tests-logiciels-python/blob/main/04-pytest.md#04-exercices).

- 6\. Faire échouer un test exprès, et nommer le signe d'un test qui ne peut échouer.
- 7\. Quatre tests copiés-collés en un test paramétré, et le cas qui n'y entre pas.
- 8\. Deux marqueurs, deux campagnes rapides, et la faute de frappe qui passe inaperçue.

---

<!-- _class: section -->

# 05 - Fixtures et fabriques de données




---

## I. Trois tests recopiés, trois défauts

| Défaut | Ce qu'il produit |
| --- | --- |
| Le volume | onze lignes de préparation pour une qui décide |
| La divergence | une copie adaptée passe, rien ne la signale |
| Le prix du changement | un champ ajouté se corrige à trois endroits |

La cause n'est pas la répétition : **une précondition a été écrite comme un cas de test**.

---

## II. Une précondition n'est pas un cas de test

![Un corps de préparation recopié dans trois tests, puis déclaré une fois en fixture](assets/deck/m4c05-preparation-vs-cas.svg)

- Une précondition se factorise, un cas de test ne se factorise pas.
- La fixture sort la préparation du corps : le test ne garde que ce qu'il affirme.

---

## III. Une fixture est une fonction décorée qui rend un objet

```python
# tests/conftest.py
import pytest


@pytest.fixture
def salle(client):
    """Rend une salle enregistrée, que le test n'a pas créée lui-même."""
    reponse = client.post("/salles", json={"nom": "Arago", "capacite": 8})
    assert reponse.status_code == 201, reponse.json()
    return reponse.json()
```

`client` est la fixture du socle, branchée sur une base vide ; la section V la relit en entier.

<!--
Montrer la fixture comme une fonction ordinaire qui rend un objet, le
décorateur étant la seule différence.
Demander qui appelle cette fonction, et laisser constater que personne : c'est
pytest qui l'ouvre avant le test et la libère après.
Faire remarquer que la fixture demande client, donc les dépendances se
construisent dans l'ordre du graphe, pas dans l'ordre du fichier.
Piège : une assertion dans une fixture échoue comme une erreur de préparation et
non comme un échec de test ; le rapport se lit autrement.
-->

---

## IV. Ce que la fixture promet au test qui la nomme

- La salle existe dans la base au moment où le test s'exécute.
- Elle appartient à la base de ce test, pas à celle d'un autre.
- Elle est rendue sous la forme stockée, `id` compris.
- Nommer la fixture en paramètre est la demande : aucun import, aucun appel.

---

## V. Le test ne construit plus sa salle, il la demande

```python
# tests/test_reservations.py
def test_reservation_enregistree(client, salle):
    reponse = client.post(
        "/reservations",
        json={
            "salle_id": salle["id"],
            "demandeur": "Camille",
            "effectif": 4,
            "debut": "2027-01-11T09:00:00+01:00",
            "fin": "2027-01-11T12:00:00+01:00",
        },
    )
    assert reponse.status_code == 201
```

Une fixture peut en demander une autre : `salle` reçoit `client`, et la construction suit les dépendances.

<!--
Montrer le test débarrassé de la création de salle, et le comparer à celui du
chapitre précédent.
Faire remarquer que le nom salle arrive en paramètre au même titre que client,
sans aucun import.
Demander ce qui se passe si deux tests demandent la salle et qu'un seul la
modifie, et faire nommer la portée par défaut.
Piège : une fixture de portée par défaut rend un objet neuf à chaque test ; la
partager fait dépendre la suite de l'ordre d'exécution.
-->

---

## VI. Deux erreurs symétriques

| Erreur | Ce que fait pytest | Coût |
| --- | --- | --- |
| Un nom qu'aucune fixture ne fournit | il arrête le test et nomme la fixture | bruyant, sans danger |
| Un paramètre oublié | il ne construit rien et ne dit rien | silencieux, donc grave |

---

## VII. La portée dit combien de temps le contrat dure

| Portée | Appelée | Ce qui est reconstruit |
| --- | --- | --- |
| `function` | une fois par test | tout, à chaque test |
| `module` | une fois par fichier de test | au premier test du fichier seulement |
| `session` | une fois par campagne | une seule fois pour toute la suite |

Sans argument, la portée est `function` ; elle s'écrit `@pytest.fixture(scope="session")`.

---

## VIII. Ce que deux tests peuvent se voir

![La même campagne de quatre tests vue sous les portées function, module et session](assets/deck/m4c05-portees.svg)

---

## IX. Une portée large se paie en dépendance d'ordre

- Avec `module`, le premier test laisse ses lignes aux suivants.
- Un test qui affirme une liste vide dépend alors de son rang.
- Une portée large ne peut pas dépendre d'une portée étroite.
- Ici tout reste en `function` : **une décision, pas une paresse**.

---

## X. Coût de construction contre risque de fuite

| Ce que la fixture rend | Portée utile | Ce qu'elle risque |
| --- | --- | --- |
| un client et une base vide | `function` | rien : c'est le prix de l'indépendance |
| un schéma créé, un moteur | `session` | une écriture devient visible de tous |
| un jeu de référence en lecture | `session` | une fuite si un test le modifie |

Une base SQLite en mémoire coûte des millisecondes : la portée large ne gagne rien et risque.

---

## XI. conftest.py s'hérite, il ne s'importe pas

![L'arborescence des fichiers lus par pytest, et la visibilité descendante de leurs fixtures](assets/deck/m4c05-conftest-heritage.svg)

- pytest lit le `conftest.py` du dossier des tests, puis celui de chaque parent.
- Une fixture trouvée dans l'un de ces fichiers sert à tout ce qui est en dessous.

---

## XII. Trois questions décident du partage

- Deux fichiers au moins l'utilisent-elles ?
- Veut-elle dire la même chose dans les deux ?
- Son nom reste-t-il compris hors de son fichier ?
- `salle` monte, `salle_pleine` reste dans son fichier.

Il suffit **qu'une seule réponde non** pour que la fixture reste locale.

---

## XIII. Deux pièges de partage

- Jamais `from conftest import salle` : l'import casse et saute le nettoyage.
- `python -m pytest` plutôt que `pytest`, pour que `app` soit importable.

Un `conftest.py` n'est pas un module ordinaire : **le lire suffit, l'importer abîme**.

---

## XIV. Une fabrique rend un corps valide, surchargeable

```python
# tests/fabriques.py
def salle_valide(**surcharges: object) -> dict[str, object]:
    corps: dict[str, object] = {"nom": "Arago", "capacite": 8}
    corps.update(surcharges)
    return corps


def reservation_valide(salle_id: int, **surcharges: object) -> dict[str, object]:
    corps: dict[str, object] = {
        "salle_id": salle_id,
        "demandeur": "Camille",
        "effectif": 4,
        "debut": "2027-01-11T09:00:00+01:00",
        "fin": "2027-01-11T12:00:00+01:00",
    }
    corps.update(surcharges)
    return corps
```

La fixture sert ce qui est toujours identique, la fabrique ce qui varie d'un cas à l'autre.

<!--
Montrer la fabrique comme une fonction qui rend un corps valide, avec des
surcharges en argument.
Faire remarquer que le corps par défaut n'est écrit qu'une fois, et que chaque
test ne dit plus que ce qui l'intéresse.
Demander ce qui se passe quand le contrat gagne un champ obligatoire, et faire
constater que la fabrique est le seul endroit à corriger.
Piège : la surcharge accepte n'importe quel nom de champ, une faute de frappe
passe donc sans erreur ; faire relire les noms au moment du test.
-->

---

## XV. Ce qui dépend d'une autre ligne reste obligatoire

![La composition d'un corps de réservation : défauts valides, surcharge d'un champ, salle obligatoire](assets/deck/m4c05-fabrique-surcharge.svg)

- `salle_id` désigne une ligne que le test vient de créer : aucun défaut possible.
- Le figer obligerait à écrire un identifiant au hasard.
- `update` ajoute une clé absente : à tester seulement si le modèle l'interdit.

---

## XVI. Une fabrique branchée sur le client est une fixture

```python
# tests/conftest.py, à la suite de la fixture client
from tests.fabriques import salle_valide


@pytest.fixture
def creer_salle(client):
    """Rend une fonction qui crée une salle et vérifie qu'elle est acceptée."""

    def _creer(**surcharges: object) -> dict[str, object]:
        reponse = client.post("/salles", json=salle_valide(**surcharges))
        assert reponse.status_code == 201, reponse.json()
        return reponse.json()

    return _creer
```

La fixture rend une fonction : le test décide combien de fois il l'appelle et avec quoi.

<!--
Montrer la fixture qui ne rend pas une salle mais une fonction, et demander
pourquoi.
Faire remarquer que le test décide ainsi combien de salles il crée et avec
quelles surcharges.
Demander ce qui se passerait si la fixture créait la salle elle-même, et faire
constater qu'un test de refus n'aurait plus sa place.
Piège : l'assertion posée dans la fabrique fait échouer le test appelant, et
l'échec est attribué à ce test, pas à la fabrique.
-->

---

## XVII. Trois choix s'y lisent

| Choix | Ce qu'il garantit |
| --- | --- |
| La fixture rend une fonction | le test décide du nombre d'appels |
| Le nom est un verbe | `creer_salle` dit l'action, `salle` dit la chose |
| L'assertion est dans la fabrique | une préparation ratée est une erreur, pas un échec |

---

## XVIII. Des données minimales et lisibles

- N'envoyer que ce que le cas discute : le reste est du bruit.
- Choisir des valeurs que l'assertion peut nommer.
- Éviter le hasard : un échec doit pouvoir se rejouer.
- Garder le corps court : trois lignes se lisent d'un coup.

Une donnée trop complète ne fait pas échouer le test, **elle le rend muet**.

---

## XIX. Une donnée qui ne touche pas la borne ne prouve rien

| Donnée du cas | Comparaison écrite `>=` au lieu de `>` | Verdict |
| --- | --- | --- |
| six personnes sur huit places | la borne n'est pas touchée | reste vert, n'a rien prouvé |
| huit personnes sur huit places | la borne est touchée | tombe, comme il doit |

Huit et neuf, pas six et douze : la valeur se choisit pour que l'assertion la nomme.

---

## XX. Le yield sépare la mise en place du nettoyage

![Le cycle d'une fixture : préparation, corps du test, nettoyage exécuté quel que soit le verdict](assets/deck/m4c05-yield.svg)

- Ce qui précède le `yield` s'exécute avant le test, ce qui le suit après.
- Une fixture qui prépare sans nettoyer déplace le problème d'un test vers le suivant.

L'indépendance est une propriété que la fixture garantit, pas une discipline que chaque test observe.

---

## XXI. La fixture qui branche l'application sur la base de test

```python
# tests/conftest.py
import pytest
from fastapi.testclient import TestClient
from sqlalchemy.pool import StaticPool
from sqlmodel import Session, SQLModel, create_engine

import app.models  # noqa: F401 - charge les tables dans les métadonnées
from app.db.session import get_session
from app.main import app

MOTEUR = create_engine(
    "sqlite://",
    connect_args={"check_same_thread": False},
    poolclass=StaticPool,
)
```

Le moteur reste une seule connexion partagée : **sans `StaticPool`, une base en mémoire rouverte serait vide**.
<div class="glossaire"><strong>SQLModel</strong> : bibliothèque qui réunit modèle Pydantic et table SQLAlchemy.</div>

<!--
Montrer un moteur sqlite en mémoire, et faire nommer ce que la mémoire
implique : aucune trace sur disque, tout disparaît à la fin.
Demander pourquoi le pool statique est indispensable ici, et faire répondre :
sans lui, chaque connexion ouvre une base neuve, donc vide.
Faire remarquer que le réglage de fil est propre à sqlite, et n'est pas une
précaution générale à recopier partout.
Piège : une base en mémoire sans pool partagé donne des tables absentes et des
erreurs introuvables ; c'est le piège classique de ce montage.
-->

---

## La dépendance qui rend la session de test

```python
def _session_de_test():
    """Dépendance de session branchée sur la base de test."""
    with Session(MOTEUR) as session:
        yield session
```

---

## XXII. Ce que le client rend, et ce qu'il rend intact

```python
# tests/conftest.py, à la suite
@pytest.fixture
def client():
    """Rend un client branché sur une base de test vide, au schéma créé."""
    SQLModel.metadata.create_all(MOTEUR)
    app.dependency_overrides[get_session] = _session_de_test
    yield TestClient(app)
    app.dependency_overrides.clear()
    SQLModel.metadata.drop_all(MOTEUR)
```

`clear()` n'est pas décoratif : `app` est unique dans le processus, et le remplacement survivrait au test.

<!--
Montrer la fixture client en entier : création du schéma, remplacement de la
dépendance, yield, puis nettoyage.
Faire remarquer l'ordre : le remplacement est posé avant le yield, donc avant le
premier test qui s'en servira.
Demander ce qui resterait si le nettoyage du remplacement disparaissait, et
faire répondre : un remplacement qui survit à la fin du test, l'application
étant unique dans le processus.
Piège : l'ordre des deux nettoyages compte ; retirer les tables avant de rendre
la main laisse la suite sur une base vide sans le dire.
-->

---

## XXIII. Quatre propriétés qui évitent un try

- Le nettoyage s'exécute même quand une assertion échoue.
- Une préparation en échec avant le `yield` ne laisse rien à libérer.
- Le nettoyage suit l'ordre inverse de la construction.
- Le nettoyage ne s'écrit jamais dans le corps du test.

---

## XXIV. tmp_path rend un répertoire propre à ce test

```python
# tests/conftest.py, à la suite
@pytest.fixture
def moteur_sur_fichier(tmp_path):
    """Rend un moteur SQLite sur un fichier propre à ce test."""
    url = f"sqlite:///{tmp_path / 'test.db'}"
    moteur = create_engine(url, connect_args={"check_same_thread": False})
    SQLModel.metadata.create_all(moteur)
    yield moteur
```

Deux tests écrivent dans deux fichiers distincts, et le fichier reste là pour être inspecté après coup.

<!--
Montrer tmp_path arrive en paramètre comme une fixture ordinaire, sans aucun
import.
Demander ce que ce répertoire a de particulier, et faire répondre : un par test,
et il reste sur disque pour l'inspection après la campagne.
Faire remarquer que la base sur fichier ouvre ce que la base en mémoire
interdit : deux connexions, un verrou, une persistance.
Piège : une url sqlite construite à la main avec un chemin absolu casse sur un
autre système ; passer par l'objet de chemin évite le problème.
-->

---

## XXV. monkeypatch défait ce qu'il a posé

- `setenv` pose une variable, `setattr` remplace un attribut.
- Tout est défait à la fin du test, même s'il échoue.
- Il **ne défait pas** ce qui a déjà été lu à l'import.
- Un répertoire qui vit toute la campagne se demande à `tmp_path_factory`.

---

## XXVI. L'indépendance se vérifie, elle ne se suppose pas

```text
python -m pytest tests/test_reservations.py::<nom_du_test>
python -m pytest
```

Un test juste passe **seul et passe dans la suite** : les deux exécutions sont le contrôle.

---

<!-- _class: exercise -->

## XXVII. Exercices 9 et 10 : fixtures et fabriques

Énoncés et corrigés : [exercices 9 et 10](https://github.com/DiginamicAcademy/cours-tests-logiciels-python/blob/main/05-fixtures.md#05-exercices).

Deux fixtures de portée function à écrire, une fabrique surchargeable employée sur trois cas.

---

<!-- _class: section -->

# 06 - Doublures de test


---

## I. Cinq doublures, et ce que chacune rend au test

Isoler une dépendance lente, instable ou absente, et mesurer ce que le remplacement retire à la preuve.

Une doublure prend la place d'un collaborateur le temps d'un test. Ce qui les sépare est **ce qu'elles rendent au test**.

| Doublure | Ce qu'elle rend au test | Dans le socle | Doublure | Ce qu'elle rend au test | Dans le socle |
| --- | --- | --- | --- | --- | --- |
| bouchon factice | rien, elle remplit une place | une session jamais lue | espion | la trace des appels, puis l'original | un enrobage qui note |
| bouchon | une valeur fixée d'avance | une horloge figée à neuf heures | simulacre | un verdict sur l'interaction | `MagicMock` et ses assertions |
| faux | un comportement complet, en plus simple | `EnvoiEnregistre` |  |  |  |

---

## II. Le faux et le simulacre

- Un faux se comporte : il retient, le test l'interroge après coup.
- Un simulacre attend, et échoue dès que l'appel réel s'en écarte.
- Les affirmations interactionnelles se tiennent sur les deux.

> Choisir **la plus faible qui suffit** : un faux couvre la plupart des tests de route.

---

## III. Nommer la doublure qu'on emploie

- `Mock()` ne dit rien de ce qu'il remplace : le relecteur ouvre la production.
- `unittest.mock` fournit des mécanismes, pas les cinq intentions.
- Nommer par l'intention : `envoi_enregistre`, `horloge_figee`.
- Nommer la fabrique, et en tête du module ce qui n'est plus réel.

---

## IV. Où le remplacement porte

![Le routeur qui relit l'attribut à chaque appel reste remplaçable, celui qui importe le nom est figé au chargement](assets/deck/m4c06-emplacement-patch.svg)

- `patch` installe une doublure à la place d'un nom, et la retire à la sortie du bloc.
- `monkeypatch` défait tout à la fin du test, même s'il échoue.
- La cible est la référence lue **à l'appel**, pas l'endroit où la fonction est définie.

---

## V. Le piège silencieux

```python
# ce que le routeur écrit : l'attribut, relu à chaque appel
notification.service_par_defaut().envoyer_confirmation(demandeur, message)

# ce qui annule le remplacement : le nom est lié au chargement du module
from app.services.notification import service_par_defaut
```

- Le test passe, **et l'appel réel a eu lieu**.

---

## VI. Une règle datée, un test qui vieillit

![La plage de 09:00 à 11:00, l'horloge figée à 10:00, et les deux issues que la borne sépare](assets/deck/m4c06-borne-annulation.svg)

- Le contrat refuse d'annuler une réservation commencée : 409 `annulation_tardive`.
- Un test qui prend `datetime.now()` dit seulement que la règle tient aujourd'hui.
- Passé la date choisie, il bascule sans qu'une ligne ait changé.

---

## VII. Figer les deux côtés

```python
def test_annulation_refusee_apres_le_debut(client, salle, monkeypatch):
    reservation = reserver(client, salle, "2027-01-11T09:00:00+01:00",
                           "2027-01-11T11:00:00+01:00")
    monkeypatch.setattr(
        horloge, "maintenant",
        lambda: datetime.fromisoformat("2027-01-11T10:00:00+01:00"),
    )
    reponse = client.delete(f"/reservations/{reservation['id']}")

    assert reponse.status_code == 409
    assert reponse.json()["code"] == "annulation_tardive"
```

- Le temps se fige des deux côtés, la donnée et l'horloge.

<!--
Montrer les deux côtés figés : la donnée qui porte une heure, et l'horloge qui
en porte une autre.
Demander ce que le test dirait si seule la donnée était figée, et faire
constater qu'il dépendrait du jour où on le lance.
Faire remarquer que le remplacement vise la fonction dans son module d'origine,
et non le module appelant, ce qui est la source d'erreur habituelle.
Piège : un test vert le vendredi et rouge le lundi coûte plus cher qu'un test
absent ; figer l'horloge est la seule sortie.
-->

---

## VIII. Le décalage ne survit pas au stockage

![Ce qui est écrit avec son décalage, ce que SQLite en garde, et la comparaison qui échoue en bout de chaîne](assets/deck/m4c06-decalage-perdu.svg)

- Une date naïve, sans décalage, fait lever `TypeError` à la comparaison.
- SQLite n'a pas de type horodatage avec fuseau.
- `DateTime(timezone=True)` y range l'heure sans le décalage, et rend une date naïve.
- C'est **la valeur relue** que la comparaison reçoit, pas celle qu'on a écrite.

---

## IX. Une interface d'une seule méthode

![La route dépend de l'interface, le vrai service et le faux en sont deux implémentations](assets/deck/m4c06-interface-notification.svg)

- Envoyer n'est pas le sujet de la route : elle décide, d'autres savent envoyer.
- D'où `class ServiceNotification(Protocol)`, et sa seule méthode `envoyer_confirmation`.

---

## X. Écrire l'interface

```python
# app/services/notification.py
class ServiceNotification(Protocol):
    """Ce que la route attend d'un service d'envoi, et rien de plus."""

    def envoyer_confirmation(self, demandeur: str, message: str) -> None: ...


def service_par_defaut() -> ServiceNotification:
    """Rend le service configuré, lu à chaque appel."""
    return ServiceNotificationHttp(url=settings.url_notification())
```

- Le vrai service est une dataclass gelée : `httpx.post`, un délai, `raise_for_status()`.

<!--
Montrer le Protocol comme la liste de ce que la route attend, et rien de plus.
Faire remarquer que le service par défaut est une fonction et non un objet, ce
qui permet de remplacer le service au moment de l'appel.
Demander pourquoi l'interface ne mentionne ni adresse ni délai, et faire
répondre : ce sont des détails d'implémentation, pas de contrat.
Piège : élargir l'interface à tout ce que le vrai service sait faire ramène la
dépendance dans les tests.
-->

---

## XI. Le faux service

```python
# tests/doublures.py
class EnvoiEnregistre:
    """Faux service d'envoi : il retient les messages, et n'envoie rien."""

    def __init__(self) -> None:
        self.appels: list[tuple[str, str]] = []

    def envoyer_confirmation(self, demandeur: str, message: str) -> None:
        self.appels.append((demandeur, message))
```

- Il tient l'interface entière, et retient au lieu d'envoyer.

<!--
Montrer le faux service comme une classe courte qui tient la même interface.
Faire remarquer qu'il retient au lieu d'envoyer, et que c'est tout ce dont les
assertions ont besoin.
Demander ce que le test peut affirmer de plus, et faire nommer la liste des
appels avec leurs arguments.
Piège : un faux qui n'implémente pas toute l'interface casse au premier usage
d'une autre route, et l'erreur apparaît loin de sa cause.
-->

---

## XII. Où le faux s'arrête

![Le faux couvre la route jusqu'à l'appel de l'interface, le client HTTP reste hors de sa portée](assets/deck/m4c06-chemin-remplace.svg)

- Le chemin reste réel jusqu'au client HTTP : seul le transport est remplacé.
- L'adaptateur se teste plus bas, sur `patch("app.services.notification.httpx.post")`.
<div class="glossaire"><strong>HTTP</strong> : HyperText Transfer Protocol, protocole de requête et de réponse sans état où une méthode dit l'intention.</div>

---

## XIII. L'adaptateur, un cran plus bas

```python
# tests/unit/test_notifications.py
def test_adaptateur_http_envoie_le_corps_attendu():
    with patch("app.services.notification.httpx.post") as envoi:
        ServiceNotificationHttp(url="http://exemple.test/envoi").envoyer_confirmation(
            "Camille", "Réservation 12 enregistrée."
        )

    assert envoi.call_args.args[0] == "http://exemple.test/envoi"
    corps = envoi.call_args.kwargs["json"]
    assert corps == {"destinataire": "Camille", "message": "Réservation 12 enregistrée."}
```

- L'adresse visée et le corps envoyé sont ce qu'on vérifie, et rien ne sort sur le réseau.

<!--
Montrer le remplacement posé sur la fonction http dans le module de production,
pas dans le module de test.
Demander pourquoi la cible est nommée par son chemin complet, et faire répondre :
c'est l'emplacement où le nom est cherché qui compte, pas celui d'où il vient.
Faire remarquer que l'adresse et le corps sont vérifiés, et que rien ne sort sur
le réseau.
Piège : remplacer la fonction globalement réussit mais ne prouve rien sur le
module appelé ; la cible doit être celle que le code utilise.
-->

---

## XIV. Ce qu'on affirme d'un appel

| Du contrat | De la formulation |
| --- | --- |
| le nombre d'appels | la phrase du message |
| le destinataire | le format de date affiché |
| l'identifiant de la réservation dans le message | la forme, positionnelle ou nommée |

- Affirmer la phrase entière casse à quatre occasions sans rapport avec la règle.

---

## XV. Affirmer par propriétés

```python
# tests/api/test_reservations.py
CHARGE = {  # corps de réservation valide, privé de l'identifiant de salle
    "debut": "2027-01-11T09:00:00+01:00",
    "fin": "2027-01-11T11:00:00+01:00",
    "demandeur": "Camille",
    "effectif": 4,
}
```

<!--
Montrer le corps de référence, écrit une fois, et faire remarquer qu'il ne
porte pas d'identifiant de salle.
Demander pourquoi cet identifiant manque, et laisser répondre : c'est la fixture
qui le fournit, la salle n'existe qu'à l'exécution.
Faire remarquer que le même corps sert à plusieurs tests, ce qui évite trois
copies qui divergent.
Piège : ajouter un champ obligatoire au contrat sans toucher à ce corps fait
échouer tous les tests d'un coup, et c'est le comportement voulu.
-->

---

## Le même cas, du faux service à l'assertion

```python
def test_reservation_notifiee(client, salle, monkeypatch):
    envoi = EnvoiEnregistre()
    monkeypatch.setattr(notification, "service_par_defaut", lambda: envoi)
    reponse = client.post("/reservations", json={**CHARGE, "salle_id": salle["id"]})

    assert reponse.status_code == 201
    assert len(envoi.appels) == 1
    demandeur, message = envoi.appels[0]
    assert demandeur == "Camille"
    assert str(reponse.json()["id"]) in message
```

<!--
Montrer le test qui remplace le service, déclenche la route, puis affirme sur
les appels enregistrés.
Faire remarquer que le remplacement vise le nom dans son module, et que la
lambda rend un objet neuf à chaque appel.
Demander ce qui serait affirmé avec un simulacre à la place, et faire nommer la
différence : le simulacre affirme l'interaction, ici on affirme le contenu.
Piège : la longueur est affirmée avant le contenu ; l'échec de longueur masque
alors un contenu faux.
-->

---

## XVI. Le simulacre bavard

- Sans `autospec`, il enregistre l'appel tel qu'il arrive, quelle que soit la signature.
- `assert_called_once_with` compare forme et contenu, et refuse le moindre écart.
- La tolérance est dans l'enregistrement, pas dans l'assertion.

```python
fabrique.return_value.envoyer_confirmation.assert_called_once_with(
    "Camille",
    "Réservation 1 enregistrée le 11/01/2027 à 09:00.",
)
```

---

## XVII. Trois remèdes

- Affirmer par propriétés et décomposer `call_args`.
- Préférer un faux qui enregistre : il ignore la forme de l'appel.
- Poser `autospec`, qui **refuse les arguments absents de la signature**.

```python
doublure = create_autospec(ServiceNotificationHttp, instance=True)
doublure.envoyer_confirmation(destinataire="Camille")  # TypeError : signature
```

---

## XVIII. Ce qui reste prouvé

- Le code appelle ce qu'il doit appeler, avec ce qu'il doit transmettre.
- Le monde extérieur, lui, n'est pas convoqué.

---

## XIX. Ce qui n'est plus prouvé

- L'adaptateur n'a pas tourné : ni adresse visée, ni corps HTTP.
- Le faux ne lève jamais, donc aucune panne n'est simulée.
- Une doublure écrite à la main dérive dès que l'interface change.

Un test doublé **n'est pas une preuve d'intégration**.

---

<!-- _class: exercise -->

## XX. Exercices 11 et 12 : doublures et interactions

Énoncés et corrigés : [exercices 11 et 12](https://github.com/DiginamicAcademy/cours-tests-logiciels-python/blob/main/06-doublures.md#06-exercices).

Un faux service d'envoi à écrire, puis un simulacre bavard à remplacer par ce faux.

---

<!-- _class: section -->

# 07 - Tests d'intégration et base de test


---

## I. La frontière de l'intégration

Brancher la suite sur une vraie base, choisir son moteur, et rendre la place nette après la campagne.

![La même fonction, deux sessions : une doublure donne un test unitaire, une vraie session une intégration](assets/deck/m4c07-frontiere.svg)

- Le dossier `tests/` ne dit rien du niveau : ce qui décide, c'est ce qu'on laisse réel.
- Une doublure d'`exec` construit la requête sans toucher aucune table.
- Une vraie session fait partir la requête, la base répond, la contrainte s'applique.

Dès que la propriété vérifiée n'existe que dans l'autre système, c'est une intégration.

---

## II. La signature porte le choix

```python
from sqlmodel import Session, select

from app.models.reservation import Reservation


def reservations_de_la_salle(session: Session, salle_id: int) -> list[Reservation]:
    """Rend les réservations d'une salle, de la première à la dernière."""
    requete = select(Reservation).where(Reservation.salle_id == salle_id)
    return list(session.exec(requete.order_by(Reservation.debut)).all())
```

- La session arrive en paramètre : c'est elle qui décide du niveau du test.
- Une route ajoute la validation du corps et le code de statut, et se juge côté client.

<!--
Montrer la signature et faire remarquer qu'elle porte la session en paramètre.
Demander ce que cela change pour le test, et faire répondre : le test choisit la
base, donc il choisit le niveau réel engagé.
Faire remarquer que la fonction ne connaît ni route ni validation, ce qui la
rend testable sans client.
Piège : une fonction qui ouvre sa propre session rend le test dépendant de la
configuration, et le niveau annoncé devient flou.
-->

---

## III. Ce que la doublure laisse intact

| La doublure ignore | L'erreur qui passe |
| --- | --- |
| la requête | un `where` sur la mauvaise colonne, un `order_by` sur `id` |
| la contrainte de table | deux réservations identiques, refusées par la base |
| le cycle de vie de la session | un `commit` oublié, une transaction annulée par le `with` |
| la correspondance classe / table | `max_length=60` borne l'entrée de l'API, pas une écriture en base |

La contrainte attrape le doublon exact, **pas le chevauchement d'une minute** : ce refus reste au code.

---

## IV. Deux bases SQLite, deux usages

| Adresse | Ce qu'elle permet | Ce qu'elle coûte |
| --- | --- | --- |
| `sqlite://` avec `StaticPool` | presque toute la suite : service, routes, contraintes | une connexion unique, rien à observer de l'extérieur |
| `sqlite:///./test.db` | une seconde connexion, un état qui survit, un examen après échec | un fichier à supprimer et à ignorer dans Git |

---

## V. StaticPool, ou une base vide à chaque connexion

```python
from sqlalchemy.pool import StaticPool
from sqlmodel import create_engine

MOTEUR_TEST = create_engine("sqlite://", connect_args={"check_same_thread": False},
                            poolclass=StaticPool)
```

- `StaticPool` garde une connexion unique pour tous les usages de la suite.
- Sans lui, une autre connexion ouvre une base en mémoire neuve, donc vide.
- La mémoire par défaut, le fichier en exception motivée.
- Sur fichier, le schéma vient de `python -m app.db.init`, pas de `create_all`.

---

## VI. Une remise à zéro, ou une transaction par test

```python
# tests/conftest.py - extrait
@pytest.fixture
def session() -> Iterator[Session]:
    """Rend une session sur une base vide, refaite pour chaque test."""
    SQLModel.metadata.drop_all(MOTEUR_TEST)
    SQLModel.metadata.create_all(MOTEUR_TEST)
    with Session(MOTEUR_TEST) as session_de_test:
        yield session_de_test
```

- La remise à zéro reconstruit le schéma : lignes et identifiants disparaissent ensemble.
- Elle ne suppose rien du code traversé.
- Une seule stratégie pour toute la suite : deux familles qui cohabitent se contredisent.

<!--
Montrer la remise à zéro, puis faire nommer ce qu'elle coûte à chaque test.
Demander ce qui se passerait si un test laissait une ligne, et faire constater
que le suivant ne pourrait pas le voir.
Faire remarquer qu'une seule stratégie doit tenir pour toute la suite, sans quoi
deux familles se contredisent.
Piège : la reconstruction du schéma est lente sur une grosse suite ; la
transaction par test est l'autre voie, et les deux ne se mélangent pas.
-->

---

## VII. La transaction par test ne s'annule pas toute seule

| L'appel dans la route | Ce qu'il ne fait pas |
| --- | --- |
| `session.commit()` | achève la session, sans rien valider de la transaction de la connexion |
| `session.close()` | ne touche pas la transaction extérieure : le `rollback` revient au nettoyage |

- La session rejoint la transaction de la connexion, sans point de sauvegarde.
- Sans ce `rollback` explicite, **le test suivant lit les lignes du précédent**.

Supporter de vraies validations intermédiaires demande `join_transaction_mode="create_savepoint"`, hors du programme de ce cours.

---

## VIII. get_session et le cycle de vie d'une session

Une route ne voit pas la base : elle voit une session qu'une dépendance lui a passée. Remplacer cette dépendance suffit donc à changer la base.

```python
# app/db/session.py - extrait
from collections.abc import Iterator

from sqlmodel import Session


def get_session() -> Iterator[Session]:
    """Ouvre une session pour la durée d'une requête, et la ferme ensuite."""
    with Session(moteur) as session:
        yield session
```

- Le moteur porte `check_same_thread=False` : SQLite refuse sinon un objet d'un autre fil.

<!--
Montrer la dépendance comme un générateur, et faire remarquer que le bloc
contextuel porte la durée de vie.
Demander ce qui ferme la session, et faire répondre : la fin de la requête, pas
la fin du test.
Faire remarquer que ce point d'entrée unique est ce qui rend le remplacement
possible sans toucher au code des routes.
Piège : une session gardée pour plusieurs requêtes porte un état de cache, et le
test lit alors ce qu'une requête précédente a laissé.
-->

---

## IX. Ce que le with fait vraiment

![Le yield suspend la dépendance, la route travaille, puis le with ferme la session](assets/deck/m4c07-cycle-session.svg)

- FastAPI appelle la fonction à chaque requête et s'arrête au `yield`.
- Il reprend une fois la réponse construite : le `with` ferme alors la session.
- Une exception dans la route passe par le même `with` : ce qui n'est pas validé est annulé.
<div class="glossaire"><strong>FastAPI</strong> : cadre d'API web pour Python, bâti sur Starlette et Pydantic.</div>

---

## X. Ce que ce cycle impose

- Une session par requête, jamais une session partagée par l'application.
- Deux requêtes simultanées verraient sinon les mêmes objets.
- La dépendance ne valide rien : le `commit` appartient au code qui écrit.

---

## XI. dependency_overrides

`app.dependency_overrides` est un dictionnaire posé sur l'objet application : la clé est la dépendance d'origine, la valeur celle qui la remplace.

```python
# tests/conftest.py - extrait
@pytest.fixture
def client(session: Session) -> Iterator[TestClient]:
    """Rend un client dont les routes lisent la base de test."""

    def _session_de_test() -> Iterator[Session]:
        yield session

    app.dependency_overrides[get_session] = _session_de_test
    yield TestClient(app)
    app.dependency_overrides.clear()
```

<!--
Montrer le dictionnaire de remplacement : sa clé est l'objet d'origine, sa
valeur la nouvelle dépendance.
Demander ce que le nettoyage protège, et faire répondre : les tests suivants,
puisque l'application est unique dans le processus.
Faire remarquer que la fixture interne rend la session déjà ouverte, ce qui
permet d'affirmer sur la base après l'appel.
Piège : un remplacement posé sans nettoyage reste pour tous les tests suivants,
et l'ordre d'exécution devient significatif.
-->

---

## XII. Le remplacement vit le temps d'une fixture

![Le remplacement est posé au montage, sert au test, puis la fixture le retire](assets/deck/m4c07-override.svg)

- `app` est un objet unique, importé une fois par le processus.
- Le dictionnaire reste chargé pour tous les fichiers exécutés ensuite.
- `clear()` au démontage, **sinon le test suivant hérite du remplacement**.

---

## XIII. Le with change ce que le client exécute

- `TestClient(app)` **seul n'exécute pas le `lifespan`**.
- `with TestClient(app) as client` l'exécute, et le schéma est créé au démarrage.
- Si ce démarrage visait la production, les tests écrivent dans la base de développement.

---

## XIV. Ce qui doit exister avant le premier test

- Deux cas : un référentiel importé, une grille tarifaire livrée avec l'application.
- Le socle n'en a aucune : `salle` et `reservation` se remplissent par ses routes.
- Une campagne qui peut tout fabriquer n'a pas besoin de données de référence.

---

## XV. Des identifiants reçus, jamais écrits

- La base attribue les identifiants, **le test les reçoit**.
- `salle_id=1` parce que c'est la première suppose un ordre que rien ne garantit.
- Après `drop_all` et `create_all`, le compteur repart de zéro.
- Un `commit` expire les attributs : `session.refresh` les recharge.

---

## XVI. drop_all ne voit que ce qui est importé

```python
import app.models  # noqa: F401 - charge les tables dans les métadonnées
```

- `drop_all` et `create_all` ne travaillent que sur les classes importées.
- Un `conftest.py` qui importe `Reservation` sans `app.models` laisse `salle` absente.
- L'erreur qui suit parle de table manquante, **jamais d'import oublié**.

---

## XVII. Ce qui doit disparaître après le dernier

![Après la campagne, quatre choses doivent avoir disparu : le remplacement, la session, le fichier, la base de développement](assets/deck/m4c07-nettoyage.svg)

- Aucun de ces nettoyages **n'est une politesse**.
- Le remplacement tombe par `clear()`, la session se ferme par le `with`.
- Sur fichier, on retire le fichier ; la base de développement reste fermée.

---

## XVIII. Le contrôle qui désigne le test fautif

- Une fixture `autouse` affirme `dependency_overrides == {}` avant et après chaque test.
- Elle désigne le test fautif au lieu de faire échouer trois tests plus loin.
- En fin de campagne, `git status --short` ne montre rien de nouveau.

---

## XIX. Les cinq angles morts du moteur de test

| Hors de portée | Ce qui passe alors sans erreur | Hors de portée | Ce qui passe alors sans erreur |
| --- | --- | --- | --- |
| le schéma réel | `create_all` construit depuis les classes : une migration oubliée ne se voit pas | le fichier | ni verrou, ni écriture sur disque, ni perte au mauvais moment |
| les clés étrangères | sans `PRAGMA foreign_keys = ON`, une réservation orpheline passe | le changement de moteur | la suite reste verte pendant que le SQL, lui, ne passe plus |
| le verrou, l'accès concurrent | une connexion, un fil : deux écritures simultanées jamais jouées |  |  |

Le taire transforme une suite verte en **certificat qu'elle n'a pas signé**.
<div class="glossaire"><strong>PRAGMA</strong> : instruction SQLite qui règle un comportement du moteur pour la connexion.</div>

---

## XX. Où le dire : dans le conftest.py

```python
# tests/conftest.py - début du fichier
"""Fixtures communes à la suite de tests.

La base de test est une base SQLite en mémoire, construite depuis les classes
SQLModel. Elle ne prouve rien sur le schéma réel, qui vient de app.db.init ;
elle n'impose pas les clés étrangères, faute de PRAGMA foreign_keys = ON ;
elle ne connaît ni verrou, ni accès concurrent, ni deux connexions indépendantes.
"""
```

- Cinq lignes, que le prochain lecteur du `conftest.py` ouvrira en premier.
- Chacun sait alors ce qui a été vérifié, au lieu de croire que le schéma l'a été.

<!--
Montrer la docstring du conftest et faire lire ce qu'elle énumère : ce que la
base de test ne prouve pas.
Demander à qui ce texte s'adresse, et faire répondre : au prochain lecteur,
souvent soi-même six mois plus tard.
Faire remarquer que ces limites sont écrites une fois, là où elles seront lues
en premier.
Piège : une limite notée seulement dans un ticket se perd ; écrite en tête du
fichier, elle voyage avec le code.
-->

---

<!-- _class: exercise -->

## XXI. Exercices 13 et 14 : base isolée et ordre

Énoncés et corrigés : [exercices 13 et 14](https://github.com/DiginamicAcademy/cours-tests-logiciels-python/blob/main/07-tests-integration.md#07-exercices).

- 13\. Isoler la base d'un test de service, sans aucun identifiant écrit en dur.
- 14\. Reproduire une dépendance d'ordre, puis la supprimer.

---

<!-- _class: section -->

# 08 - Tests d'API et vérification des contrats


---

## I. Ce qu'un client peut attendre

Ce qu'un client a le droit d'attendre d'une route, affirmé depuis l'extérieur et non depuis le code.

- Deux ressources, six routes, aucune ressource intermédiaire.

| Méthode | Chemin | Succès | Refus | Méthode | Chemin | Succès | Refus |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `GET` | `/salles` | 200 | - | `POST` | `/reservations` | 201 + `Location` | 404, 409, 422 |
| `POST` | `/salles` | 201 + `Location` | 422 | `GET` | `/reservations/{reservation_id}` | 200 | 404 |
| `GET` | `/salles/{salle_id}/reservations` | 200 | 404 | `DELETE` | `/reservations/{reservation_id}` | 204 | 404, 409 |

- Une salle s'écrit `nom` et `capacite` ; une réservation, cinq champs.

---

## II. Ce qui tient au contrat, ce qui change

| Tient au contrat | Change sans prévenir | Tient au contrat | Change sans prévenir |
| --- | --- | --- | --- |
| la méthode et le chemin exacts | le nom de la fonction de route | le jeu de champs et le type de chacun | la formulation des messages |
| le code de statut et sa famille | l'ordre des clauses dans le code | le code métier d'un refus | l'ordre des lignes d'une collection |
| l'en-tête `Location` sur un 201 | l'identifiant attribué à la ressource |  |  |

- Un test de contrat affirme la colonne de gauche, **jamais celle de droite**.
- Sans tri promis, une assertion sur l'ordre casse au premier changement d'index.

---

## III. Une route est un contrat

```python
# tests/test_api_reservations.py
# Demande valide du socle ; salle_id est surcharge par la fixture quand le test cree la salle.
CHARGE = {
    "salle_id": 1,
    "debut": "2027-01-11T09:00:00+01:00",
    "fin": "2027-01-11T11:00:00+01:00",
    "demandeur": "Groupe A",
    "effectif": 6,
}


def test_reservation_creee_repond_201(client, salle):
    reponse = client.post("/reservations", json={**CHARGE, "salle_id": salle["id"]})
    assert reponse.status_code == 201
```

- Renommer `debut` dans la réponse le laisse vert : **il n'a jamais lu le corps**.

<!--
Montrer le corps de référence et le test minimal qui l'envoie.
Demander ce que ce test affirme, et faire nommer la seule chose : un code de
statut.
Faire remarquer que renommer un champ dans la réponse le laisse vert, puisque le
corps n'est jamais lu.
Piège : un test qui n'ouvre pas la réponse ne distingue pas une route correcte
d'une route qui rend un corps vide avec le bon code.
-->

---

## IV. Affirmer l'ensemble des clés

```python
def test_reservation_creee_rend_son_contrat(client, salle):
    reponse = client.post("/reservations", json={**CHARGE, "salle_id": salle["id"]})

    assert reponse.status_code == 201
    corps = reponse.json()
    assert set(corps) == {"id", "salle_id", "debut", "fin", "demandeur", "effectif"}
    assert reponse.headers["Location"].endswith(f"/reservations/{corps['id']}")
```

- L'égalité d'ensembles attrape le renommage, la disparition et l'apparition d'un champ.
- Un contrat qui s'élargit est une décision : elle se prend en modifiant l'assertion.

<!--
Montrer l'égalité d'ensembles et faire remarquer qu'elle attrape trois défauts
d'un coup : renommage, disparition, apparition.
Demander pourquoi un sous-ensemble ne suffirait pas, et faire répondre : un
champ en trop passerait sans bruit.
Faire remarquer que l'en-tête de localisation est vérifié en cohérence avec
l'identifiant rendu, pas contre une valeur fixe.
Piège : un contrat qui s'élargit est une décision ; l'assertion se modifie
exprès, elle ne se relâche jamais pour faire passer la suite.
-->

---

## V. L'ordre de lecture suit le contrat

![Un test de contrat affirme quatre niveaux dans l'ordre : le statut, les en-têtes, la forme du corps, puis les valeurs](assets/deck/m4c08-ordre-lecture.svg)

- La première assertion qui tombe nomme la couche fautive.
- Des valeurs affirmées sans la forme laissent passer un champ renommé.

---

## VI. Les codes de succès

| Code | Ce qu'il rend | Corps | L'assertion |
| --- | --- | --- | --- |
| 200 | la ressource lue, ou la collection | le document | le statut, puis la forme |
| 201 | la ressource créée, `id` compris | le document créé | le statut, les clés, `Location` |
| 204 | rien | aucun | le statut, et `content == b""` |

- `Location` porte l'adresse de ce qui vient d'être créé.

---

## VII. Un 204 ne rend rien

```python
def test_annulation_rend_204_sans_corps(client, salle):
    creation = client.post("/reservations", json={**CHARGE, "salle_id": salle["id"]})
    assert creation.status_code == 201

    reponse = client.delete(f"/reservations/{creation.json()['id']}")

    assert reponse.status_code == 204
    assert reponse.content == b""
```

- `reponse.content` est la réponse brute : un corps ajouté par confort échoue ici.
- Jamais de `.json()` sur un 204 : **le message parle de JSON, le défaut est le test**.

<!--
Montrer le 204 et faire remarquer que ce code signifie une absence de corps,
pas un corps vide par accident.
Demander ce qu'affirme le test quand il lit le contenu brut, et faire répondre
que rien n'a été ajouté pour faire joli.
Faire remarquer que l'ordre compte : l'annulation doit être possible, donc la
plage doit être à venir.
Piège : appeler la lecture json sur cette réponse lève une erreur de décodage
dont le message parle de JSON alors que le défaut est dans le test.
-->

---

## VIII. Trois refus, trois décisions

![Le contrat de forme est vérifié avant votre code, puis l'existence de la ressource, puis l'état du serveur](assets/deck/m4c08-chemin-du-refus.svg)

- `422` : la forme est refusée avant votre code, aucun état consulté.
- `409` : la requête est bien formée, c'est l'état du serveur qui s'y oppose.
- `404` : votre code a cherché et n'a pas trouvé.

---

## IX. Un 409 se construit

```python
def test_plage_deja_prise_rend_409(client, salle):
    premiere = {
        "salle_id": salle["id"],
        "debut": "2027-01-11T09:00:00+01:00",
        "fin": "2027-01-11T11:00:00+01:00",
        "demandeur": "Groupe A",
        "effectif": 6,
    }
    assert client.post("/reservations", json=premiere).status_code == 201

    reponse = client.post("/reservations", json={**premiere, "debut": "2027-01-11T10:00:00+01:00"})

    assert reponse.status_code == 409
    corps = reponse.json()
    assert corps["code"] == "salle_indisponible"
    assert corps["message"]
```

- Un test de `409` qui ne construit pas cet état **mesure autre chose que ce qu'il annonce**.

<!--
Montrer que le 409 se construit : une première réservation acceptée, puis une
seconde qui recouvre la première.
Demander ce qui manquerait si la première n'était pas vérifiée à 201, et faire
répondre : le refus pourrait venir d'autre chose, et le test mentirait.
Faire remarquer que le corps du refus est lu, code métier et message, et non
seulement le statut.
Piège : un test de 409 qui ne construit pas cet état mesure autre chose que ce
qu'il annonce ; l'échec le dira, mais tard.
-->

---

## X. Le code métier, jamais la phrase

- Le code métier se lit sous la clé `code` de l'enveloppe.
- Le message s'affirme non vide : il informe, il n'est pas promis.
- Un programme branche sur `code`, **personne ne branche sur une phrase**.
- Le `404` échappe à la règle faute de code : on s'arrête au statut.

---

## XI. Affirmer les champs, pas les phrases

| On affirme | Parce que | On n'affirme pas |
| --- | --- | --- |
| le code de statut | il est au contrat | - |
| le code métier d'un 409 | un programme branche dessus | la phrase du message |
| la présence et le type de chaque champ | le client les lit | la valeur d'un identifiant |
| le nombre de lignes d'une collection | il est vérifiable | l'ordre de ces lignes |

- Un message contient un identifiant, une date mise en forme, un point : tout cela changera.

---

## XII. Du `detail` à l'enveloppe du socle

```json
{"detail": [{"type": "greater_than_equal", "loc": ["body", "effectif"],
             "msg": "Input should be greater than or equal to 1", "input": 0}]}
```

```json
{"code": "validation",
 "message": "Le corps de la requête ne respecte pas le contrat.",
 "details": [{"champ": "effectif", "message": "Input should be greater than or equal to 1"}]}
```

- `loc` est un chemin pour un programme : la provenance, puis le champ.
- `msg` est une phrase de bibliothèque : elle change d'une version à l'autre.
- `champ` reprend le chemin de `loc` sans son premier segment.

---

## XIII. Le test du refus de forme

```python
def test_effectif_nul_signale_le_champ(client):
    reponse = client.post("/reservations", json={**CHARGE, "effectif": 0})

    assert reponse.status_code == 422
    assert "effectif" in reponse.text
```

- Le nom du champ se cherche dans le texte, et c'est un choix assumé.
- Un refus de validation **n'est pas un `400`** : exiger le `400` réécrit le contrat.
- `details[0]` suppose une erreur unique ; un corps vide en produit une par champ manquant.

---

## XIV. Une lecture en tranches

![Le découpage de la collection par salle : aucune ligne perdue, aucune ligne en double, un ordre qui ne dépend pas de la tranche](assets/deck/m4c08-tranches.svg)

- Une page manquante rend une liste plus courte : **ce défaut casse en silence**.
- L'ordre ne se vérifie pas en une passe : il faut comparer deux lectures identiques.
- Écrire les propriétés séparément dit s'il manque une ligne ou s'il y en a une de trop.
- Sans pagination, la salle parente tient la place du décalage.

---

## XV. Deux fois la même écriture

![Le rejeu d'une création rend un 409 et laisse une seule ligne ; le rejeu d'une annulation rend un 204 puis un 404](assets/deck/m4c08-ecriture-repetee.svg)

- Un client sans réponse renvoie sa requête : l'API ne crée pas deux ressources.
- Le test affirme les deux statuts, le code métier et le compte final, `len(liste) == 1`.
- Un test qui n'affirme que les statuts laisse passer la seconde ligne.

---

## XVI. Une annulation rend sa plage

- Après le `DELETE`, la même demande repart en `201`.
- Un code qui marque la plage prise sans la rendre passe tous les refus et échoue ici.
- Le second `DELETE` rend `404` : l'adresse ne mène plus nulle part.
- Un client qui réessaie son annulation doit traiter ce `404` comme un succès.

---

## XVII. Un test daté périme

> ⚠️ Le refus d'annulation tardive compare la date du début à l'horloge de la machine : une plage fixée au 11 janvier 2027 devient fausse sans qu'une ligne ait changé.

- Une horloge injectée rendrait le test indépendant du jour ; elle n'est pas au contrat.

---

## XVIII. Le contrat d'une réponse tierce

![La réponse du service tiers passe par le modèle de lecture : forme respectée elle devient un objet, sinon un refus métier de statut 502](assets/deck/m4c08-reponse-tierce.svg)

- L'API devient cliente : la réponse reçue n'est pas plus fiable que celle qu'elle rend.
- Une réponse tierce est une **donnée non fiable** : elle se valide à l'entrée.

---

## XIX. Refuser par une exception métier

```python
from app.erreurs import ErreurMetier


class ServiceIndisponible(ErreurMetier):
    """Le service tiers a repondu, mais pas selon son contrat."""

    statut = 502
    code = "service_indisponible"
```

- L'exception passe par `ErreurMetier` : le gestionnaire enregistré une fois rend le corps.
- Ce service ne sait rien du transport, et n'a pas à le savoir.

<!--
Montrer l'exception métier comme une classe courte, deux attributs et rien
d'autre.
Demander qui traduit le statut en réponse, et faire répondre : le gestionnaire
enregistré une fois, pas la route.
Faire remarquer que la classe ne connaît ni requête ni réponse, ce qui la rend
testable sans client.
Piège : hériter directement d'une exception du transport fait dépendre le
service de son cadre, et la même erreur ne se réutilise plus ailleurs.
-->

---

## XX. Pourquoi `502` et pas `500`

- `502` est une convention de ce parcours, pas une règle.
- La RFC 9110 le réserve à une passerelle, et ce service est appelé en direct.
- Elle sépare dans les journaux un amont fautif d'un défaut de votre code.
- Elle annonce au client qu'un nouvel essai a un sens.

---

## XXI. Valider avant d'utiliser

```python
from pydantic import BaseModel, ValidationError


class DisponibiliteSalle(BaseModel):
    """Forme attendue de la reponse d'un service de disponibilites."""

    salle_id: int
    debut: str
    fin: str
    libre: bool
```

- La validation tient en un appel, `DisponibiliteSalle.model_validate(charge)`.
- Un champ manquant lève une erreur avant que votre code ne lise quoi que ce soit.

<!--
Montrer le modèle comme une description de la forme attendue, sans aucun code
de traitement.
Demander ce qui se passe quand le service tiers rend un champ en moins, et faire
répondre : la construction lève, avant toute lecture.
Faire remarquer que la validation tient en un appel, après quoi le reste du code
peut supposer la forme.
Piège : valider après avoir lu les champs revient à ne pas valider ; l'ordre de
ces deux gestes est tout le sujet.
-->

---

## XXII. Nommer les champs fautifs

```python
def lire_disponibilite(charge: dict) -> DisponibiliteSalle:
    """Valide la charge recue, ou refuse par ServiceIndisponible."""
    try:
        return DisponibiliteSalle.model_validate(charge)
    except ValidationError as erreur:
        champs = ", ".join(
            ".".join(str(morceau) for morceau in detail["loc"])
            for detail in erreur.errors()
        )
        raise ServiceIndisponible(
            f"Le service de disponibilites a rendu une reponse incomplete : {champs}."
        ) from erreur
```

- Le message nomme les champs manquants : un refus exploitable, pas un refus décoratif.

<!--
Montrer la conversion de l'erreur de validation en exception métier, et faire
remarquer que le message nomme les champs fautifs.
Demander pourquoi ce message compte, et faire répondre : sans lui l'incident se
diagnostique à l'aveugle, chez le client.
Faire remarquer la clause qui conserve la cause dans la trace.
Piège : joindre les champs sans troncature produit un message énorme sur une
charge très fausse ; le message sert au diagnostic, pas au contrat.
-->

---

## XXIII. Le test porte sur l'adaptateur

```python
def test_charge_tronquee_est_refusee_en_502():
    with pytest.raises(ServiceIndisponible) as refus:
        lire_disponibilite(CHARGE_TRONQUEE)

    assert refus.value.statut == 502
    assert refus.value.code == "service_indisponible"
    assert "fin" in refus.value.message
```

- Aucune route du contrat ne l'appelle : on vérifie le contrat là où il est écrit.
- La phrase n'est pas affirmée : le message sert au diagnostic, pas au contrat.
- Sans base ni client : un test qui n'a besoin de rien ne casse pas ailleurs.

<!--
Montrer le test qui n'appelle aucune route et n'ouvre aucune base.
Demander ce que cela permet, et faire répondre : l'échec ne peut venir que de
l'adaptateur lui-même.
Faire remarquer que le message n'est pas affirmé en entier, seulement le nom du
champ manquant.
Piège : affirmer la phrase entière fait échouer le test au premier changement de
formulation, sans qu'aucun comportement n'ait bougé.
-->

---

<!-- _class: exercise -->

## XXIV. Exercices 15 à 17 : contrat de route

Énoncés et corrigés : [exercices 15 à 17](https://github.com/DiginamicAcademy/cours-tests-logiciels-python/blob/main/08-tests-api.md#08-exercices).

Les quatre codes d'une route de réservation, une collection lue en tranches, une réponse tierce refusée.

---

<!-- _class: section -->

# 09 - Couverture de code


---

## I. Lignes et branches

Ce que la suite a réellement exécuté, et ce que le taux ne dit pas.

![La même fonction mesurée deux fois : l'instruction jamais exécutée, puis l'issue de condition jamais prise](assets/deck/m4c09-deux-mesures.svg)

- L'outil compte des instructions, pas les lignes physiques du fichier.
- Une instruction exécutée ne prouve pas la valeur rendue : **l'assertion seule la juge**.
- Une branche est une issue possible d'une condition, prise ou non.

---

## II. La ligne jamais exécutée

```python
# app/services/reservations.py
def places_restantes(salle: dict, prises: int) -> int:
    """Nombre de places libres pour une salle, jamais négatif."""
    restantes = salle["capacite"] - prises
    if restantes < 0:
        restantes = 0
    return restantes


# tests/test_reservations.py
def test_places_restantes_sur_une_salle_a_moitie_pleine(salle):
    assert places_restantes(salle, 4) == 4
```

- La fixture `salle` du chapitre 05 vaut huit places.
- À quatre prises, la seconde affectation ne sert jamais.

<!--
Montrer la fonction, puis le rapport, et faire pointer la ligne du plafonnement.
Demander quel cas ferait exécuter cette ligne, et faire répondre : une salle plus
petite que le nombre de places prises.
Faire remarquer que le test présent est vert et que le trou ne se voit que dans
le rapport.
Piège : la couverture de lignes ne dit pas si la ligne manquante peut arriver ;
c'est la question à poser avant d'écrire le test.
-->

---

## III. La branche qu'aucun test n'a prise

```python
# app/services/reservations.py
def normaliser_demandeur(demandeur: str) -> str:
    """Rend le nom du demandeur débarrassé de ses espaces superflus."""
    nom = " ".join(demandeur.split())
    if not nom:
        nom = "anonyme"
    return nom


# tests/test_reservations.py
def test_normaliser_un_demandeur_entoure_d_espaces():
    assert normaliser_demandeur("  Robin Hotton  ") == "Robin Hotton"
```

- Le nom entouré d'espaces ne passe jamais par la garde : l'autre issue reste à prendre.
- Un `if` sans `else` peut être couvert en lignes et partiel en branches.
- La question n'est pas comment couvrir, mais **si l'issue non prise peut arriver**.

<!--
Montrer la garde et faire remarquer que le test actuel ne traverse jamais
l'issue du nom vide.
Demander ce que rendrait un demandeur fait uniquement d'espaces, et faire
répondre : le nom anonyme.
Faire remarquer qu'une condition sans alternative peut être couverte en lignes et
partielle en branches, ce qui explique les deux colonnes du rapport.
Piège : la question n'est pas de couvrir pour couvrir, mais de savoir si l'issue
non prise peut arriver en production.
-->

---

## IV. Produire le rapport

```bash
python -m pytest --cov=app --cov-branch --cov-report=term-missing
```

- `--cov=app` mesure le paquet livré ; mesurer `tests/` gonfle le chiffre sans rien dire.
- `--cov-branch` ajoute les issues de condition au décompte.
- `term-missing` nomme les lignes manquantes, fichier par fichier.

---

## V. Lire les colonnes

| Colonne | Ce qu'elle compte | Ce qu'on en fait | Colonne | Ce qu'elle compte | Ce qu'on en fait |
| --- | --- | --- | --- | --- | --- |
| `Name` | le fichier mesuré | trier par ce qui compte, pas par l'alphabet | `BrPart` | les conditions à issue incomplète | après les `Miss`, jamais avant |
| `Stmts` | les instructions du fichier | le dénominateur du taux de lignes | `Cover` | le taux, lignes seules ou avec branches | jamais lu seul |
| `Miss` | celles jamais exécutées | à confronter au plan de test | `Missing` | numéros de lignes, plages et flèches | la seule colonne qui dit où regarder |

On commence par `Missing` : une colonne nomme un endroit du code là où un pourcentage ne nomme rien.

---

## VI. Fixer la mesure une fois

```toml
[tool.coverage.run]
branch = true
source = ["app"]

[tool.coverage.report]
show_missing = true
fail_under = 80
exclude_also = [
    "raise NotImplementedError",
]
```

- `branch = true` pour toute campagne, `show_missing` pour les manques.
- `exclude_also` allonge les exclusions, `exclude_lines` les remplace.

<!--
Montrer le réglage et faire nommer ce qu'il fixe : où mesurer, comment
rapporter, quand échouer.
Demander ce qui se passe si le seuil n'existe que dans la ligne de commande, et
faire répondre : il dépend de la personne qui la tape.
Faire remarquer la différence entre la liste qui allonge les exclusions et celle
qui les remplace, souvent confondues.
Piège : exclure une ligne fait monter le chiffre sans rien tester ; toute
exclusion doit être écrite et datée.
-->

---

## VII. Le seuil se choisit après la mesure

- Posé **avant la première mesure**, un seuil n'est qu'une opinion.
- `--cov-fail-under=80` essaie un seuil sans toucher au fichier.
- `fail_under` fait échouer la campagne, et l'intégration continue voit un rouge.

---

## VIII. Les manques lus dans l'ordre du risque

![Quatre familles de manques, de la règle métier au code de confort, dans l'ordre où on les traite](assets/deck/m4c09-ordre-du-risque.svg)

- Un rapport énumère des manques, il ne les classe pas : l'ordre vient du plan de test.
- Une instruction manquante sans scénario signale un trou dans l'analyse du besoin.

---

## IX. Une instruction manquante sur une règle métier

```python
# app/services/reservations.py
from app.erreurs import ErreurMetier


class CapaciteDepassee(ErreurMetier):
    code = "capacite_depassee"


def verifier_effectif(salle: dict, effectif: int) -> None:
    """Refuse un effectif supérieur à ce que la salle accueille."""
    if effectif > salle["capacite"]:
        raise CapaciteDepassee(
            f"La salle {salle['nom']} accueille {salle['capacite']} personnes au "
            f"maximum, {effectif} demandées."
        )
```

- La levée de `CapaciteDepassee` est un refus 409 : **ce scénario est-il au plan ?**

<!--
Montrer la classe d'erreur et la levée, puis poser la question du plan de test
à haute voix.
Demander si le scénario est prévu, et faire constater qu'une instruction non
couverte est souvent une règle non testée.
Faire remarquer que le rapport pointe la ligne, pas le scénario manquant.
Piège : couvrir cette ligne par un test de circonstance protège la ligne sans
protéger la règle ; c'est le scénario qu'il faut écrire.
-->

---

## X. Le cas instructif : la chaîne d'espaces

| Saisie de `demandeur` | Le modèle | Le service |
| --- | --- | --- |
| `""` | refusée, un caractère au minimum | jamais atteint |
| `"   "` | acceptée, trois caractères | réduite à rien, la garde est atteinte |
| `"Robin Hotton"` | acceptée | rendue telle quelle |

Tester la garde et refuser ces chaînes au modèle se défendent tous deux ; les laisser sans décision écrite, non.

---

## XI. La branche partielle

```python
# app/services/reservations.py
from datetime import datetime

from app.erreurs import AnnulationTardive
from app.models import Reservation


def verifier_annulation(reservation: Reservation, maintenant: datetime) -> None:
    """Refuse l'annulation d'une réservation dont la plage a commencé."""
    if reservation.debut <= maintenant:
        raise AnnulationTardive(
            "Une réservation dont la plage a commencé ne peut plus être annulée."
        )
```

- Tous les tests annulent une plage à venir : la sortie silencieuse seule est exercée.
- La condition reste partielle, et la levée du refus apparaît dans les manques.

<!--
Montrer la condition et faire remarquer qu'une seule issue est exercée par la
suite actuelle.
Demander quel test produirait l'autre, et faire répondre : une réservation dont
la plage a commencé.
Faire remarquer que la couverture de branches nomme ce manque alors que la
couverture de lignes le tait.
Piège : comparer une date naïve à une date avertie lève une erreur de type, et
l'échec parle de types au lieu de parler de la règle.
-->

---

## XII. Séparer avant de couvrir

- Deux conditions successives donnent deux tests nommés, pas une expression unique.
- Un `return` unique n'offre qu'une destination : sur une ligne, rien ne se voit.
- `# pragma: no cover` sur une branche atteignable est **le seul vrai mensonge du chapitre**.

---

## XIII. Ce que le chiffre ne dit pas

![La mesure observe les instructions atteintes et les issues prises ; l'assertion, l'ordre des scénarios et la valeur de borne lui échappent](assets/deck/m4c09-ce-qu-elle-voit.svg)

- Un test sans assertion **est compté comme un test qui vérifie**.
- La mesure ignore les séquences : trois tests ne font pas un parcours.
- Un `pragma` sur du code atteignable masque le manque pour de bon.

---

## XIV. Une assertion faible traverse la route

```python
# tests/test_api_reservations.py
def test_creation_renvoie_201(client, salle):
    reponse = client.post("/reservations", json={
        "salle_id": salle["id"],
        "debut": "2027-01-11T09:00:00+01:00",
        "fin": "2027-01-11T11:00:00+01:00",
        "demandeur": "Robin Hotton",
        "effectif": 8,
    })
    assert reponse.status_code == 201
```

- Route, validation, service et écriture sont exercés ; seul le statut est vérifié.
- Ni l'identifiant rendu, ni l'en-tête `Location` : un corps vide passerait.

<!--
Montrer le test qui traverse toute la chaîne et n'affirme que le code de statut.
Demander ce qui pourrait casser sans qu'il rougisse, et faire lister :
identifiant, en-tête de localisation, contenu du corps.
Faire remarquer que la couverture est élevée et la valeur de preuve faible : ce
sont deux mesures différentes.
Piège : une assertion faible traverse la route et donne l'illusion d'un test
d'API ; le contrat s'affirme champ par champ.
-->

---

## XV. Le scénario absent

- Créer, annuler, recréer : trois tests séparés ne jouent jamais la séquence.
- Aucun test ne vérifie de bout en bout qu'une annulation libère la salle.
- Un effectif de 21 couvre la capacité 20, 200 ou 500 ; la borne égale, non.

---

## XVI. Un seuil transforme une mesure en objectif

> Quand une mesure devient une cible, **elle cesse d'être une bonne mesure**.

- Un plancher modeste garde une vertu : il empêche la chute silencieuse.
- Une exigence plus haute sur le code neuf tient sans reprendre l'existant.

---

## XVII. Ce que chaque geste fait au chiffre

| Geste | Effet sur le chiffre | Effet sur la suite | Geste | Effet sur le chiffre | Effet sur la suite |
| --- | --- | --- | --- | --- | --- |
| ajouter le test d'une promesse du contrat | monte un peu | protège une promesse | découper une fonction pour changer le rapport | bouge | ajoute du code que personne ne demande |
| ajouter un test sans assertion | monte autant | ne protège rien, brouille les rouges | retirer une branche impossible | bouge peu | raccourcit le code et la relecture |
| poser un `pragma` sur du code atteignable | monte | masque le manque pour de bon | baisser le seuil | baisse | acceptable si c'est écrit et daté |

---

## XVIII. Ce qu'on écrit dans une revue

- Pas un pourcentage, mais **une question** : quelle promesse aucun test n'exerce ?
- Quelles valeurs de borne manquent, quel chemin d'erreur n'a jamais été emprunté ?
- Un seuil qui descend s'écrit, avec sa raison et sa date.

---

<!-- _class: exercise -->

## XIX. Exercices 18 et 19

Énoncés et corrigés : [exercices 18 et 19](https://github.com/DiginamicAcademy/cours-tests-logiciels-python/blob/main/09-couverture.md#09-exercices).

- 18\. Mesurer la suite, lire le rapport et nommer deux angles morts utiles.
- 19\. Ajouter le test d'une branche métier, retirer un test qui n'apporte rien.


---

<!-- _class: section -->

# 10 - Recette, critères d'acceptation et non-régression


---

## I. Une livraison ne s'accepte pas toute seule

Ce qu'une suite verte ne dit pas, et qui décide qu'une livraison convient.

- La suite verte dit que ce que vous avez écrit tient.
- Elle **ne dit pas** que la livraison convient à qui l'a commandée.
- La recette engage quelqu'un qui n'a pas écrit le code.

Un même défaut y reçoit trois verdicts, selon le juge qui le constate.

---

## II. Trois recettes, trois juges

![Une même livraison devant trois juges, chacun cherchant le défaut que les autres ne voient pas](assets/deck/m4c10-trois-juges.svg)

- Le juge du métier ne lit pas le code, et n'a pas à le lire.
- Une recette qui ne se déroule qu'avec vous à côté est une démonstration.

---

## III. Ce que la non-régression protège

- Elle ne protège pas le code, mais **les promesses déjà acceptées**.
- Le cahier grandit par les acceptations, jamais par les tests qui passent.
- Les parcours touchés par la modification, refus compris, sont obligatoires.
- Un cas réécrit sans le dire n'est plus le même cas.

---

## IV. Quatre ensembles à couvrir, un cinquième à dire

| À couvrir | Pourquoi |
| --- | --- |
| les cas acceptés à la livraison précédente | tels qu'ils ont été acceptés |
| les promesses du contrat sans cas | six routes, trois refus, le 404 d'absence |
| les parcours touchés par la modification | et les refus autant que les succès |
| ce qui n'a pas été exercé | nommé et daté, sinon la campagne se dit complète |

> Un cas qu'on retire est presque toujours celui qui gêne : le retirer est une décision, pas un nettoyage.

---

## V. Un critère se lit en trois morceaux

![La situation se construit, l'action est unique, l'observation se constate : le verdict tombe sans interprétation](assets/deck/m4c10-critere.svg)

- Dans une API, l'observation est un code, un champ du corps, un état de la base.
- Un critère **n'appartient pas à celui qui code** : il est accepté avant la livraison.

---

## VI. Du besoin au critère qui se tranche

| Formulation reçue | Critère qui se tranche |
| --- | --- |
| "empêcher les doubles réservations" | une seconde réservation sur la même plage rend `409` et `salle_indisponible` |
| "un effectif trop important doit être refusé" | un effectif au-dessus de la capacité rend `409` et `capacite_depassee` |
| "les réservations doivent rester cohérentes" | une fin antérieure ou égale au début rend `422`, et rien n'est créé |

Le test de lecture : sauriez-vous écrire l'assertion qui tranche ce critère ? Si deux développeurs en écrivent deux versions, **il est encore trop large**.

---

## VII. Trois gestes qui rendent un critère décidable

| Geste | Ce qu'il produit |
| --- | --- |
| nommer | le code rendu, le champ du corps, l'état de la base |
| borner | une valeur, un intervalle, un jeu fermé, pris dans le besoin |
| situer | quelles données, quel état du système |

Rapide, robuste, intuitif, sécurisé **ne se tranchent jamais tels quels**. Un critère doit pouvoir échouer : écrivez le cas qui le met en défaut.

---

## VIII. Étant donné, quand, alors

Il vient du développement piloté par le comportement, et sa notation s'appelle Gherkin : trois étiquettes suffisent.

```text
Cas R-04 - Réserver une plage libre
Étant donné une salle "Atelier" de capacité 8
  et cette salle libre le 11 janvier 2027 de 9 heures à 11 heures
Quand un client réserve cette plage pour 6 personnes
Alors la réponse porte le code 201
  et son corps cite la plage réservée
```

- L'état doit être constructible : sinon le cas ne s'exécute pas.
- Une seule action par cas : trois gestes ne disent pas lequel a produit le résultat.

<!--
Montrer la notation et faire remarquer que trois étiquettes suffisent : un état,
une action, un résultat attendu.
Demander au groupe de réécrire le même cas sans les étiquettes, puis de comparer
la clarté des deux versions.
Faire remarquer que l'état doit être constructible, sinon le cas ne s'exécute pas
et reste une intention.
Piège : plusieurs gestes dans l'action rendent le diagnostic impossible ; une
seule action par cas.
-->

---

## IX. Deux codes, deux propriétaires

| Ce qui est écrit | Ce qu'il dit | Où il vit |
| --- | --- | --- |
| `409` | le protocole a refusé | la ligne de statut |
| `salle_indisponible` | le domaine a refusé, et pourquoi | le corps de la réponse |

- Les confondre rend le procès-verbal ambigu : 409 ici, `capacite_depassee` là.
- Le cas porte un identifiant, `R-04`, cité par le procès-verbal ; ni durée ni nom.

---

## X. Trois règles d'écriture du cas

- Nommer le besoin, pas la fonction : un client réserve cette plage.
- Écrire le Alors **en positif** : refuser la `500` laisse passer un `201` sur une plage prise.
- Deux observations au plus par cas, sinon ce n'est plus un cas, c'est une campagne.

---

## XI. Automatiser, ou garder la main

Un fichier `.feature` ne fait rien seul : un outil le relie à du code, ligne par ligne.

| On automatise quand | Cela reste manuel quand |
| --- | --- |
| le résultat attendu ne bouge plus | la fonctionnalité est neuve, rien à affirmer |
| le cas sera rejoué à chaque livraison | ce qui demande un œil : un message, un rendu |
| ses données se construisent par script | elles dépendent d'un tiers absent |
| aucun jugement humain ne tranche | le cas ne se rejouera qu'une fois |

Un fichier que personne n'exécute vieillit plus mal qu'un test : **il ressemble à une preuve**.

---

## XII. Trois parties, une fonction pytest

| Cas de recette | Fonction pytest |
| --- | --- |
| Étant donné | la préparation qui construit la salle et les réservations posées |
| Quand | l'appel |
| Alors | l'assertion |

- La notation ajoute la lisibilité pour le métier, elle n'ajoute aucune preuve.
- Automatiser un cas ne l'accepte pas : l'automatisation rejoue une promesse.

---

## XIII. Des données qui provoquent le cas

![La règle de capacité se joue de part et d'autre de la borne ; six dans une salle de huit n'exerce que le chemin normal](assets/deck/m4c10-bornes.svg)

- Trois fois le même champ, trois règles différentes, et trois juges.

---

## XIV. Un jeu de données construit, nommé, versionné

| Ce qu'on refuse | Ce qu'on écrit à la place |
| --- | --- |
| un tirage aléatoire | la valeur de la borne, écrite en dur |
| "aujourd'hui" ou "bientôt" | une date passée explicite, une date future explicite |
| la base de développement | le jeu de recette, nommé et versionné |

- Le même jeu sert d'une campagne à l'autre, sinon rien ne se compare.
- Aucune donnée personnelle réelle : le champ `demandeur` porte un nom de groupe.

---

## XV. Consigner une anomalie en cinq lignes

Quatre éléments font d'une observation un fait utilisable : l'attendu, l'observé, le cas et ses données, l'effet.

```text
Attendu     : une seconde réservation sur une plage déjà réservée rend 409 avec le code salle_indisponible.
Observé     : la seconde réservation rend 201, et deux réservations coexistent sur la même plage.
Cas         : R-05, jeu de recette du 11 janvier 2027, livraison taguée tp-01.
Reproduction: deux appels POST /reservations successifs avec le même salle_id et la même plage.
Effet       : deux groupes se voient attribuer la même salle au même moment.
```

La dernière ligne rend la gravité **constatable au lieu de discutable**.

---

## XVI. Quatre gravités, trois décisions

| Gravité | Ce que cela veut dire | Effet sur la livraison |
| --- | --- | --- |
| bloquante | un usage prévu est impossible, ou une promesse est fausse | la livraison ne passe pas |
| majeure | l'usage reste possible, mais faux ou coûteux | passe avec réserve, correction planifiée |
| mineure | une gêne réelle, un contournement simple | passe, la correction attend |
| cosmétique | présentation, libellé, ponctuation | sans effet sur la décision |

- La gravité dit ce que l'écart coûte, la priorité dit quand on le corrige.
- Une réserve sans porteur n'est pas une réserve, c'est un oubli.

---

## XVII. Le procès-verbal tient sur une page

![Le cycle de recette, du scénario à la décision, puis le retour vers la suite de tests et le cahier de recette](assets/deck/m4c10-cycle-recette.svg)

- Il est lu par celui qui décide, pas archivé par acquit de conscience.
- Six mois plus tard, la seule pièce qui explique pourquoi cette version est en service.

---

## XVIII. Six rubriques, et l'absence se remarque

- L'identification de la livraison : un tag ou un commit, jamais la version d'hier.
- L'environnement et le jeu de données, nommés et versionnés.
- Le tableau des cas, les anomalies avec gravité et décision, les limites.
- La décision de recette, et son auteur.

---

## XIX. Le modèle tient en cinq colonnes

| Cas | Verdict | Anomalie | Gravité | Décision |
| --- | --- | --- | --- | --- |
| R-01 | conforme | aucune | - | - |
| R-04 | écart | seconde réservation acceptée sur une plage déjà réservée | bloquante | corrigée |

- Pour une API, un cas est un appel : la requête et la réponse en deux lignes de texte.
- Une capture ne se diff, se relit mal et vieillit au premier changement de version.

---

## XX. Trois décisions, deux signatures

| Décision | Ce qu'elle engage |
| --- | --- |
| acceptée | rien ne reste ouvert |
| acceptée avec réserves | les réserves, qui les porte, jusqu'à quand |
| refusée | ce qui empêche la livraison |

Signé par la seule équipe technique, il vaudrait auto-relecture : le fait et la décision viennent de deux personnes.

---

<!-- _class: exercise -->

## XXI. Exercices 20 et 21

Énoncés et corrigés : [exercices 20 et 21](https://github.com/DiginamicAcademy/cours-tests-logiciels-python/blob/main/10-recette.md#10-exercices).

- 20\. Cinq critères d'acceptation d'une réservation, tranchables par oui ou par non.
- 21\. Un procès-verbal à partir de trois écarts, avec gravité et décision.


---

<!-- _class: section -->

# 11 - Organiser et fiabiliser une suite de tests


---

## I. Une suite qui ne protège plus

Où ranger chaque test, comment en lancer une partie, à quelles conditions croire le résultat.

- Trop longue, elle est évitée : on ne la lance plus.
- Rouge en permanence, elle n'est plus lue : **elle ne dit plus rien**.
- Instable, elle fait relancer au lieu de lire.
- Trois réponses : ranger, sélectionner, rendre déterministe.

---

## II. Une arborescence qui dit le niveau

![Une suite rangée en trois dossiers, unit, integration et api, ce que chacun laisse réel et la commande pytest qui le cible](assets/deck/m4c11-trois-niveaux.svg)

- Le critère de rangement n'est pas le nom : **c'est ce que le test laisse réel**.
- Déplacer un fichier ne change rien à la découverte : `test_*.py` reste collecté.
- Ce que le rangement change : une campagne ciblée, et une ligne d'échec qui dit quel défaut chercher.

---

## III. Deux fichiers, un même nom

- Sans `__init__.py`, pytest importe chaque module sous son seul nom de fichier.
- Deux `test_reservations.py` à deux niveaux se disputent ce nom.
- Un `__init__.py` par dossier donne `api.test_reservations`.
- L'autre issue, plus lisible : des noms de fichiers uniques.

---

## IV. Ce qui n'a pas de place claire

- Un test qui vérifie la base et le refus en 409 traverse deux niveaux.
- La première réponse : le couper en deux, une moitié par niveau.
- S'il doit rester entier, il va au plus haut niveau qu'il exerce.

---

## V. Le conftest suit le même critère

- Ce que plusieurs niveaux emploient monte dans `tests/conftest.py`.
- Ce qu'un seul niveau emploie reste dans le `conftest.py` de ce dossier.
- Une fixture d'API à la racine est chargée par des tests qui n'en veulent pas.

---

## VI. Un nom de test qui documente

- Trois informations, trois supports : le dossier, le nom, le marqueur.

| Nom | Ce qui manque ou déborde |
| --- | --- |
| `test_1` | tout : ni sujet, ni condition, ni verdict |
| `test_reservation` | pas de verdict, on ne sait pas ce qui est attendu |
| `test_api_integration_reservation_salle_pleine_409` | le niveau est déjà dans le dossier, le code dans l'assertion |
| `test_refuse_une_reservation_si_la_salle_est_deja_prise` | sujet, condition et verdict, rien de plus |

---

## VII. Le nom porte le verdict

- Le verbe du verdict (`refuse`, `rend`, `conserve`), la condition, le sujet.
- Ni niveau, ni nom de fixture, ni numéro d'ordre : tout cela est écrit ailleurs.
- Une forme longue se relit sans contexte, c'est ce qu'on lui demande.

---

## VIII. Une liste de marqueurs close

![Deux tests restent dans leur dossier, chacun porte une étiquette, et deux commandes pytest sélectionnent des parties différentes de la même suite](assets/deck/m4c11-marqueurs.svg)

- Un marqueur ne déplace rien : il ajoute une dimension de sélection.
- Une liste close, pas une liste courte : chaque marqueur dit quelle campagne il sépare.

---

## IX. Le réglage, et ce qu'il empêche

```toml
# pyproject.toml
[tool.pytest.ini_options]
testpaths = ["tests"]
pythonpath = ["."]
addopts = "--strict-markers"
markers = [
    "lent: démarre le serveur ou attend une ressource extérieure",
    "api: traverse une route par le client de test",
]
```

- `markers` déclare la liste et son sens, `--strict-markers` refuse un marqueur absent.
- Sans lui, `@pytest.mark.lnet` **passe inaperçu** et le test lent revient dans la campagne rapide.

<!--
Montrer la déclaration des marqueurs et faire remarquer le rôle du mode strict.
Demander ce qui se passe pour un marqueur mal orthographié, et faire répondre :
il passe inaperçu et le test lent revient dans la campagne rapide.
Faire remarquer que la déclaration donne le sens et que l'option impose la
sévérité : les deux vont ensemble.
Piège : sans le mode strict, une faute de frappe dans un nom de marqueur ne
produit aucune erreur, et la campagne ralentit sans prévenir.
-->

---

## X. Trois sélections, une seule suite

```bash
python -m pytest -m "not lent"      # tout sauf ce qui démarre le serveur
python -m pytest -m api             # le seul niveau d'API
python -m pytest -k chevauchement   # sur le nom, sans rien déclarer
```

- `xfail`, `skip`, `skipif`, `parametrize` et `usefixtures` sont fournis par pytest.

---

## XI. L'ordre, la date, l'aléatoire

![Le verdict dépend de trois choses que le test ne commande pas, l'ordre de la campagne, la date du jour et un tirage aléatoire](assets/deck/m4c11-sources-hasard.svg)

- Déterministe veut dire : **même résultat** quel que soit l'ordre, l'heure, l'état laissé.
- Ce que le test ne commande pas décide du verdict, donc l'échec n'a pas de cause à corriger.

---

## XII. Trois hasards, trois symptômes

| Source | Ce que le test suppose | Ce qui casse |
| --- | --- | --- |
| l'ordre | qu'un test précédent a créé deux salles | lancé seul, il échoue |
| la date | qu'une date écrite en dur est encore future | le jour où elle est passée |
| l'aléatoire | qu'un tirage retombe sur la même valeur | une fois sur cinquante |

---

## XIII. La fabrique porte la solidité du test

```python
# tests/api/test_reservations.py
def test_refuse_annulation_apres_le_debut(client, reservation_passee):
    reponse = client.delete(f"/reservations/{reservation_passee['id']}")
    assert reponse.status_code == 409
```

- La fabrique écrit `debut="2027-01-11T09:00:00+01:00"` : le test dépend du calendrier.
- Elle exprime un décalage depuis un instant figé : il ne dépend plus de rien.
- Un test n'a pas besoin de variété : **une valeur choisie**, et une deuxième pour l'autre cas.

---

## XIV. Répéter, mélanger, isoler

```bash
python -m pytest --ff
python -m pytest tests/api/test_reservations.py
python -m pytest -k annulation
```

- `--ff` fait passer d'abord ce qui avait échoué : l'ordre n'est plus celui du disque.
- Sa limite est le cache : il ne déplace que ce qui a échoué la fois d'avant.
- Mélanger vraiment demande `pytest-randomly` : **une dépendance de plus, donc une décision**.

---

## XV. Deux campagnes, pas une

```bash
python -m pytest -m "not lent"   # pendant qu'on écrit
python -m pytest                 # avant de pousser, et en intégration continue
```

- La campagne par défaut rend un verdict sans rien démarrer : elle se lance souvent.
- La campagne complète contient tout, y compris ce qui démarre le serveur : avant de pousser.

---

## XVI. Le marqueur porte une décision, pas une mesure

- `lent` isole ce qui démarre le serveur ou attend une ressource extérieure.
- `python -m pytest --durations=10` affiche les dix tests les plus longs.
- Le plus lent n'est pas forcément à marquer : une règle métier reste dans la campagne par défaut.

---

## XVII. Un test instable se répare ou sort

![Deux causes possibles d'un échec intermittent, départagées en reproduisant l'échec à entrée contrôlée, puis la quarantaine et sa sortie](assets/deck/m4c11-instable.svg)

- Instable : le verdict dépend de ce que le test ne commande pas.
- Défaut réel : la condition qui déclenche l'échec existe aussi en production.
- Reproduire à entrée contrôlée départage les deux coupables.

---

## XVIII. La quarantaine, avec sa sortie

```python
import pytest


@pytest.mark.xfail(
    reason="annulation tardive : comparaison de dates naive, correctif suivi",
    strict=True,
)
def test_refuse_annulation_apres_le_debut(client, reservation_passee):
    ...
```

- `strict=True` fait échouer la suite si le test se met à passer : **le correctif se signale**.
- Ce qui n'est pas admis est de laisser échouer : une suite rouge n'est plus lue.

> Un test qu'on relance au lieu de le lire ne protège déjà plus.

<!--
Montrer le marqueur de quarantaine, puis faire lire la raison écrite à côté.
Demander ce que le mode strict apporte en plus, et faire répondre : il signale le
moment où le test se met à passer, donc l'arrivée du correctif.
Faire remarquer qu'une quarantaine sans raison ni suivi ne se lève jamais.
Piège : un test laissé en échec chronique n'est plus lu ; la quarantaine n'est
acceptable que si sa sortie est nommée.
-->

---

## XIX. Le trajet d'un push

![Les étapes d'un workflow minimal, du push à la machine ubuntu jusqu'au verdict de pytest, sur une autre machine que le poste de développement](assets/deck/m4c11-workflow.svg)

- Le workflow répond à une question : **la suite passe-t-elle ailleurs que sur ma machine ?**
- Deux choses et rien de plus : installer les dépendances, lancer les tests.

---

## XX. Un premier workflow, minimal

```yaml
name: Tests
on: [push, pull_request]
jobs:
  tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-python@v7
        with:
          python-version: "3.12"
      - run: python -m pip install -r requirements.txt -r requirements-dev.txt
      - run: python -m pytest
```

<!--
Montrer le workflow minimal et faire nommer chaque étape : récupérer, installer,
lancer.
Demander ce qui manque pour que la campagne soit utile, et faire lister les
dépendances de test, la version de Python, le cache.
Faire remarquer que le fichier ne dit rien de la base : ici sqlite suffit, mais
la question se posera au premier service externe.
Piège : sans le fichier de dépendances de développement, la campagne échoue à
l'installation et le rouge ne parle pas du code.
-->

---

## XXI. Trois points, vérifiables au premier passage

- L'installation nomme les deux fichiers, que l'un chaîne l'autre ou non.
- `pythonpath = ["."]` dispense d'installer le projet, sinon la machine d'intégration échoue.
- Une suite vide rend un code de sortie non nul : **un dépôt vert n'est pas un dépôt testé**.

---

<!-- _class: exercise -->

## XXII. Exercices 22 et 23

Énoncés et corrigés : [exercices 22 et 23](https://github.com/DiginamicAcademy/cours-tests-logiciels-python/blob/main/11-organiser-fiabiliser-suite.md#11-exercices).

- 22\. Ranger la suite du TP-02 en trois dossiers, sans changer un test.
- 23\. La commande unique, le marqueur `lent`, deux passes.

---

## XXIII. Le TP-02, sa suite et ses preuves

- Le rendu est le dépôt du TP précédent mis à jour, pas un projet neuf.
- Une commande unique au README, avec la sortie de votre dernière campagne.

| Preuve | Ce qu'elle contient |
| --- | --- |
| `preuves/plan-de-test.md` | une page, six colonnes, un scénario par ligne |
| `preuves/rapport-couverture.md` | le tableau, deux manques utiles, deux qui ne le sont pas |
| `preuves/cahier-de-recette.md` | cinq critères tranchables, avec leur verdict |
| `preuves/tests-non-ecrits.md` | trois familles écartées et ce qui les justifie |

Énoncé : [TP-02, suite de tests de l'API de réservation](https://github.com/DiginamicAcademy/cours-tests-logiciels-python/blob/main/12-TP-02-suite-tests.md)

---

## XXIV. QCM du module

Vingt questions, une seule bonne réponse par question.

---

## XXV. Ce qu'on emporte du module

- Une suite part d'un risque, pas d'un outil.
- Une route se teste comme un contrat : codes, champs, corps d'erreur.
- La couverture dit ce qui n'a pas été exercé, **jamais ce qui est bon**.

---

## XXVI. Ce qu'on emporte, côté outillage

- pytest exécute, les fixtures préparent, les doublures isolent.
- Une recette engage quelqu'un qui n'a pas écrit le code.
- Une commande unique, un déterminisme prouvé, un workflow vert.

---

## XXVII. La suite du parcours

- module 5 : qualité logicielle, intégration continue et monitoring ;
- le style, le typage et le lint rejoignent la suite dans le pipeline ;
- puis la construction de l'image et sa publication dans un registre ;
- le corrigé du TP-02, tagué, devient le socle du TP-03.
