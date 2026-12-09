[Sommaire](Readme.md) · [Chapitre suivant →](02-scenarios-cas-limites.md)

# 01 - Stratégie de test et analyse de risques

## Objectifs

L'API (interface de programmation d'application) de réservation répond, et deux tests de
fumée prouvent qu'elle démarre. Ces deux tests ne disent rien de ce qui se passe quand une
plage est déjà réservée, ni quand un groupe de neuf personnes vise une salle de huit
places. Avant d'écrire la troisième ligne de test, il faut décider où l'effort va, et cette
décision se prend sur des risques, pas sur des outils.

À l'issue de ce chapitre, vous serez capable de :

- distinguer ce qu'un test prouve de ce qu'il suppose ;
- reconnaître un test qui restera vert quoi qu'il arrive au code ;
- situer ce que coûte un défaut selon le moment où il est détecté ;
- classer les risques d'une API en risque produit et risque projet ;
- décider ce qui est testé, ce qui est surveillé et ce qui est accepté, et l'écrire ;
- remplir un plan de test à six colonnes qui tient sur une page.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. Ce qu'un test prouve, et ce qu'il ne prouve pas](#01-i-ce-quun-test-prouve-et-ce-quil-ne-prouve-pas)
- [II. Ce que coûte un défaut détecté tard](#01-ii-ce-que-coûte-un-défaut-détecté-tard)
- [III. Risques produit et risques projet](#01-iii-risques-produit-et-risques-projet)
- [IV. Périmètre, critère de sortie et plan de test](#01-iv-périmètre-critère-de-sortie-et-plan-de-test)
- [Exercices](#01-exercices)

<a id="01-i-ce-quun-test-prouve-et-ce-quil-ne-prouve-pas"></a>

## I. Ce qu'un test prouve, et ce qu'il ne prouve pas

Une suite verte n'est pas la preuve que le logiciel est juste. C'est la preuve qu'un
certain nombre de propriétés tiennent sur un certain nombre d'exemples. Savoir lesquels
change tout ce qu'on peut affirmer ensuite.

### A. Une assertion, une propriété, un verdict

L'assertion est la seule ligne qui décide quelque chose. Elle compare deux valeurs à un
instant de l'exécution.

```python
from fastapi.testclient import TestClient

from app.main import app

client = TestClient(app)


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

Relisez ce test sans complaisance. Il affirme une chose: pour la salle 1, du 11 janvier
2027 de 9 heures à 11 heures, avec ce demandeur et cet effectif, la route a rendu 201. Il
n'affirme pas que la réservation est enregistrée, ni qu'elle apparaît dans
`GET /salles/1/reservations`, ni que l'effectif a été comparé à la capacité de la
salle. Chacune de ces propriétés demanderait son assertion, donc un second test ou une
seconde ligne.

Trois mots suffisent à décrire ce qui vient de se passer.

- La propriété est ce que le test affirme du système, et elle s'écrit en français avant de
  s'écrire en code. Ici: une salle libre sur la plage demandée accepte une réservation. Si
  vous n'arrivez pas à formuler la propriété sans nommer une variable, l'assertion
  surveille un détail d'implémentation.
- L'assertion est la traduction de cette propriété en une comparaison exécutable. Une
  propriété, une assertion, et un nom de test qui dit laquelle des deux a échoué.
- Le verdict est binaire. Le test tient ou il ne tient pas. Un échec n'est pas une
  opinion, et il n'existe pas de test à moitié vert.

Ce qu'un test suppose, par conséquent, est plus large que ce qu'il prouve. Il suppose que
le jeu de données est représentatif, que l'environnement ressemble à celui du client, et
que la propriété vérifiée est celle qui compte pour ce service.

> 💡 Un test peut exécuter dix appels et ne rien affirmer. Il vérifie alors que le code ne
> plante pas, ce qui est déjà une propriété, mais ce n'est jamais celle qu'on croit avoir
> écrit.

### B. Le test qui ne peut pas échouer

Un test qui ne peut pas échouer coûte le prix d'un vrai test et ne rapporte rien. Il est
vert au premier lancement, il le reste après la panne, et il prête à la suite une
crédibilité qu'elle n'a pas.

Quatre formes suffisent à le reconnaître.

1. Aucune assertion. Le test appelle la route et se termine. Si le code lève une
   exception, pytest le voit; s'il rend un corps vide, pytest ne voit rien.
2. Une assertion vraie par construction. Vérifier que `GET /salles` rend 200 quand
   aucune branche de la route ne sait rendre autre chose: la comparaison est juste, elle
   n'apprend rien.
3. Une tautologie. L'assertion recalcule l'attendu avec le code testé, ou compare une
   valeur à elle-même: `assert reponse.json()["capacite"] == reponse.json()["capacite"]`.
   Elle passe quelle que soit la valeur, y compris la mauvaise.
4. Un échec avalé. Un `try` / `except` autour de l'appel qui attrape tout et n'échoue
   jamais, ou un saut conditionnel qui se déclenche sans qu'on le remarque.

La seule façon de savoir qu'un test peut échouer est de le faire échouer. On casse
volontairement la ligne qu'il surveille, on relance la campagne, et on regarde. Sur l'API
de réservation, le sabotage tient en une ligne.

```python
# dans la route de création, avant le sabotage
if effectif > salle.capacite:
    raise CapaciteDepassee(...)

# le sabotage, à rétablir aussitôt
if effectif > 1_000_000:
    raise CapaciteDepassee(...)
```

Si le test de l'effectif trop grand reste vert, il ne surveille pas la capacité. Ce geste
prend une minute et il est le seul contrôle qui distingue un test d'un décor. La campagne
se termine alors par un résumé court qui compte les tests passés, par exemple `4 passed`:
ce chiffre dit combien de tests ont tenu, jamais combien de défauts ont été évités.

<a id="01-ii-ce-que-coûte-un-défaut-détecté-tard"></a>

## II. Ce que coûte un défaut détecté tard

Un défaut n'a pas un prix, il a un prix à un moment donné. Le même `>=` écrit à la place
d'un `>` coûte une ligne dans un cas, une enquête dans un autre, et une session de
rattrapage dans un troisième. Ce qui change n'est pas la difficulté de la correction, c'est
le nombre de choses qui dépendent déjà de l'erreur.

### A. Le même défaut, trois moments de détection

Prenons un défaut réel du domaine. La règle du socle dit qu'un effectif supérieur à la
capacité de la salle est refusé, en 409 avec le code `capacite_depassee`. La salle
nommée Atelier accueille huit personnes, donc huit est accepté et neuf est refusé. Supposez
la comparaison écrite `effectif >= salle.capacite`: elle refuse huit.

Trois moments, trois histoires.

**Au poste, avant le commit.** La route est appelée à la main, ou un test écrit dans la
foulée échoue. Vous avez le contexte en tête, la ligne est sous vos yeux, et le
rétablissement ne demande rien d'autre que de la relire. Le coût est celui d'une
hésitation.

**Dans la suite, à l'intégration.** Les tests existent depuis quelques semaines, et l'un
d'eux tombe. Il faut retrouver lequel, comprendre ce qu'il visait, puis constater que le
code et le test ont été écrits le même jour et portent la même erreur. Le coût n'est pas
la correction, il est la reconstitution d'une intention que personne n'a plus en tête. Et
il faut corriger deux fois: le code, puis le test qui protégeait le défaut.

**En production.** Un groupe de huit se présente pour l'Atelier, l'API refuse, l'accueil
prend la réservation sur un cahier. Puis il faut reproduire, donc reconstituer un contexte
qu'on n'a pas choisi, à un moment qu'on n'a pas choisi. Enfin il
faut inspecter les données écrites pendant que la règle était fausse, parce que les
réservations de sept personnes acceptées entre-temps ne prouvent pas que la règle
fonctionnait.

Aucun rapport chiffré n'est avancé ici. Un ratio emprunté à une autre équipe ne dit rien de
la vôtre, et une durée annoncée dans un support se transforme en argument d'autorité. Ce
qui se transpose, en revanche, c'est la structure du coût.

### B. Ce que la détection tardive déplace

Le défaut tardif n'est pas plus cher parce qu'il serait plus difficile à corriger. Il est
plus cher parce que d'autres choses se sont construites sur lui.

- Au poste, celui qui paie est celui qui écrit, avec tout son contexte, sur un temps qu'il
  maîtrise.
- Dans la suite, celui qui paie est encore un développeur, mais il doit reconstituer un
  contexte, et il paie deux fois: une fois pour le code, une fois pour le test qui encode
  le défaut.
- En production, celui qui paie d'abord est l'usager: le groupe qui n'a pas sa salle, le
  client qui lit un corps d'erreur incompréhensible, la personne qui ressaisit une
  réservation perdue. L'équipe paie ensuite, sur un horaire qu'elle n'a pas choisi.

À cela s'ajoute une dépendance qui ne se répare pas par un commit. Un client qui a appris à
contourner un défaut continue de le contourner après la correction, et il faut le lui dire.

> ⚠️ Un défaut livré devient une fonctionnalité. Dès qu'un client s'appuie sur un
> comportement, le corriger devient un changement de contrat, avec un avertissement et un
> délai.

C'est la raison d'être de tout ce qui suit. Un test n'a pas pour but de prouver que le code
est bon, il a pour but de rendre le défaut visible au moment où il est encore gratuit.

<a id="01-iii-risques-produit-et-risques-projet"></a>

## III. Risques produit et risques projet

Un risque est un dommage futur, incertain mais plausible. Le nommer ne le fait pas
disparaître: cela le rend traitable. Un risque nommé peut recevoir une décision, et c'est
la décision qui décide où passe l'effort de test.

Distinguer deux familles sert à une chose très concrète: elles n'ont pas le même
bénéficiaire. Un risque produit se mesure aux dégâts que subit l'usager de l'API; un risque
projet se mesure à ce qui bloque ou ralentit l'équipe qui la maintient.

### A. Risque produit : ce qui casse pour l'usager

L'usager d'une API est le programme qui l'appelle, et derrière lui la personne qui attend
une salle. Ce qu'il subit directement tient en peu de formes.

- Un code de statut faux: un 201 sur une réservation qui n'a pas été écrite, un 500 à la
  place d'un 409 attendu.
- Un champ absent, renommé ou d'un type inattendu dans le corps de la réponse.
- Une règle métier qui ne tient pas: deux réservations sur la même plage, un effectif
  supérieur à la capacité, une annulation qui ne libère pas la place.
- Une donnée perdue ou corrompue, qui ne se rattrape pas en redéployant.

Trois questions donnent la gravité d'un risque produit, et elles se posent dans cet ordre:
qu'est-ce que l'usager perd, combien d'usagers sont touchés, et la perte est-elle
réparable? Une salle manquée un mardi matin et une base de réservations effacée ne
reçoivent pas la même note.

Les risques produit passent en premier, parce qu'aucun autre acteur ne les voit avant
l'incident.

### B. Risque projet : ce qui casse pour l'équipe

Un risque projet ne casse rien pour l'usager, et il bloque la livraison. Il est plus
difficile à défendre, parce que personne ne s'en plaint à l'extérieur, et c'est exactement
pour cela qu'il doit être écrit noir sur blanc.

- Un contrat qui change sans que personne le voie: un champ renommé dans une route que
  trois clients consomment déjà.
- Une suite que personne n'ose lancer, trop lente ou bruyante, donc une livraison qui part
  sans être vérifiée.
- Un test qui échoue au hasard: l'équipe apprend à relancer au lieu de lire, et un vrai
  défaut finit par passer pour du bruit.
- Un environnement qui n'est pas reproductible: le test passe sur un poste et tombe dans
  l'intégration continue (CI, *Continuous Integration*), le fuseau horaire ou la version de
  Python faisant la différence.

La frontière entre les deux familles n'est pas étanche, et c'est le point à retenir. Un
risque projet mal traité devient un risque produit: une suite qu'on ne lance plus laisse
partir le défaut qui devait être attrapé. Nommer la famille ne classe pas le risque une
fois pour toutes, cela indique qui doit s'en occuper et à quel titre.

<a id="01-iv-périmètre-critère-de-sortie-et-plan-de-test"></a>

## IV. Périmètre, critère de sortie et plan de test

Un risque nommé n'est pas encore une décision. Il en reste une à prendre, qui n'est pas
"faut-il tester", mais "que fait-on de ce risque". C'est cette décision, écrite, qui
distingue une stratégie d'une accumulation de tests.

### A. Ce qui est testé, ce qui est surveillé, ce qui est accepté

Un risque nommé reçoit trois sorties possibles, et il en reçoit toujours une.

- Testé: un test automatique constate le comportement, et il échoue le jour où il change.
  C'est la sortie la plus coûteuse à entretenir, puisqu'un test vit aussi longtemps que le
  code qu'il surveille.
- Surveillé: aucun test, mais une observation en place, un compteur, une alerte, une
  relecture régulière. Le défaut arrivera sans prévenir, et on le saura vite.
- Accepté: ni test ni surveillance, avec une raison écrite et une condition de réexamen.
  Une salle fermée pour travaux n'est pas testée ici; le jour où elle rouvre sans
  prévenir, la décision se rouvre.

La différence entre une décision et un oubli tient à une ligne. "On ne teste pas le quota
par demandeur" est un oubli: le contrat ne fixe aucune limite, et la phrase ne dit pas si
c'est un trou ou un choix. "Le quota par demandeur n'est pas testé dans ce périmètre,
parce qu'aucune limite n'est fixée au contrat; à réexaminer dès qu'un quota est arbitré"
est une décision: elle porte une raison, elle nomme ce qui la rendrait caduque, et elle
survit au départ de celui qui l'a prise.

L'annulation tardive, elle, est arbitrée depuis le contrat: une annulation est refusée en
409 `annulation_tardive` dès que le début de la plage est déjà passé. Elle n'a donc rien
d'une règle en suspens.

Le périmètre se borne aussi vers l'extérieur. Les tests de charge, les mesures de
performance et les tests d'intrusion ne sont pas dans ce périmètre: ils demandent un
environnement, des données et un outillage qui ne sont pas ceux d'une suite de tests de
comportement, et les mélanger rend les deux illisibles. Ce n'est pas un jugement de valeur,
c'est un bornage.

Reste le critère de sortie, qui est la phrase répondant à "quand est-ce qu'on s'arrête".
Une forme tenable: la campagne est suffisante quand chaque risque de gravité haute porte
une décision explicite, et quand aucune décision n'est vide. Cela ne dit pas que tout est
testé, cela dit que rien n'a été laissé sans réponse.

### B. Les six colonnes du plan de test

Le plan de test est un tableau, et il tient sur une page. Six colonnes, une ligne par
risque traité.

| Risque | Scénario | Niveau | Donnée | Résultat attendu | Priorité |
| --- | --- | --- | --- | --- | --- |
| La même plage est réservée deux fois | deux demandeurs visent la salle 2 sur la même plage | API | deux corps valides, mêmes `salle_id`, `debut` et `fin` | 201 puis 409 `salle_indisponible` | haute |
| L'effectif dépasse la capacité | un groupe de neuf vise l'Atelier | API | `effectif` à 9 sur une salle de 8 | 409 `capacite_depassee` | haute |

Six colonnes, et ce que chacune doit contenir.

1. Risque: le dommage, écrit comme une phrase, pas comme un nom de test.
2. Scénario: la situation qui provoquerait ce dommage, en une ligne.
3. Niveau: jusqu'où le test traverse le système, une fonction seule, une requête adressée
   à l'API, ou l'application entière avec sa base. Le niveau se choisit, il ne se devine
   pas, et un test au mauvais niveau coûte cher pour ce qu'il prouve.
4. Donnée: ce qu'il faut avoir en base ou envoyer pour déclencher le cas.
5. Résultat attendu: le code et le corps précis attendus, écrits avant d'écrire le test.
   C'est cette colonne qui empêche d'adapter l'attendu à ce que le code rend.
6. Priorité: haute, moyenne, basse, déduite de la gravité et de la vraisemblance du
   risque, jamais de la facilité à écrire le test.

Deux règles d'usage font la différence entre un plan et un inventaire. La ligne s'écrit
avant le test, pas après: un plan rempli après coup décrit ce qu'on a fait, il ne décide
rien. Et la priorité ne se négocie pas à la baisse en fin de course: un risque haut qui
n'est pas traité reste un risque haut, il change de décision, jamais de gravité.

> ℹ️ Un plan de test n'est pas la liste des tests. Un même risque peut se couvrir par
> trois tests, et un test peut couvrir deux risques. La ligne du plan dit ce qui doit être
> vrai; les tests disent comment on le constate.

Ce tableau est aussi ce qui se relit à deux. Un risque mal nommé se voit dans une colonne,
alors qu'il ne se voit jamais dans un fichier de tests qui passe.

Le trajet complet tient alors en quatre mots, et il se parcourt toujours dans le même
ordre: un risque nommé devient un scénario, le scénario devient une assertion, l'assertion
rend un verdict. Une branche sort avant le test, celle du risque accepté ou surveillé, et
c'est une sortie, pas un abandon: elle est écrite.

![Un risque nommé devient un scénario, une assertion, puis un verdict ; le risque accepté sort avant le test](assets/risque-vers-verdict.svg)

<a id="01-exercices"></a>

## Exercices

### Exercice 1 - Classer cinq risques et décider

Voici cinq risques de l'API de réservation, tous plausibles sur les six routes de son
contrat.

1. Deux demandes de réservation arrivent en même temps sur la même plage, et les deux
   sont acceptées.
2. Un groupe de neuf personnes réserve la salle Atelier, qui accueille huit personnes.
3. Le champ `capacite` disparaît de la réponse de `POST /salles` après un
   remaniement du modèle de sortie.
4. La suite de tests ne rend pas le même verdict selon le fuseau horaire de la machine qui
   l'exécute.
5. Un client envoie une réservation avec un `salle_id` qui n'existe pas.

Pour chacun, donnez trois lignes: la famille (risque produit ou risque projet), la gravité
(haute, moyenne ou basse) avec ce qui la justifie, et la décision (testé, surveillé ou
accepté) avec sa raison en une phrase.

Ajoutez une ligne finale: laquelle de ces cinq décisions vous paraît la plus fragile, et
pourquoi.

<details>
<summary>Corrigé - Exercice 1</summary>

Une lecture défendable, pas la seule. Ce qui compte n'est pas la note attribuée, c'est que
la famille, la gravité et la décision s'enchaînent par une raison.

| Risque | Famille | Gravité | Décision et raison |
| --- | --- | --- | --- |
| 1. Double réservation concurrente | produit | haute | testé pour le cas séquentiel, surveillé pour la concurrence: un test qui envoie deux requêtes l'une après l'autre ne prouve rien de la simultanéité |
| 2. Effectif au-delà de la capacité | produit | haute | testé: la perte est immédiate et visible par l'usager, et la borne 8 / 9 est une donnée stable |
| 3. Champ `capacite` disparu de la réponse | produit | haute | testé: c'est le contrat de forme, tous les clients lisent ce champ et cassent sans qu'aucun statut ne change |
| 4. Verdict dépendant du fuseau horaire | projet | moyenne | testé: un test qui dépend de la machine fait perdre confiance dans toute la suite, et l'intégration continue ne tourne pas dans le même fuseau que le poste de travail |
| 5. `salle_id` inexistant | produit | moyenne | testé: le contrat prévoit 404, et l'absence de ce test laisse une erreur interne remonter en 500 |

Aucun de ces cinq risques ne descend à basse, et ce n'est pas un oubli. Tous portent sur le
chemin par lequel une réservation se crée ou s'annule, c'est-à-dire sur ce que le service
existe pour faire. Une gravité basse se défend sur un détail de confort, un libellé
d'étiquette, un ordre de tri dans une liste: ici, il n'y en a pas.

Les trois points de méthode.

**Le risque 1 ne se tranche pas comme les autres.** Un test écrit avec un client de test
envoie ses requêtes l'une après l'autre: il prouve que le second appel rend 409 après le
premier, ce qui est déjà utile, et il ne prouve rien sur deux requêtes simultanées. La
décision honnête porte donc deux volets: un test sur le cas séquentiel, une surveillance
sur le cas concurrent. La même logique vaut pour toute règle qui dépend d'un état partagé
entre deux exécutions.

**Le risque 2 est une borne, pas une moyenne.** Le cas à écrire est 8 accepté et 9 refusé,
pas 6 accepté. Un test qui envoie six personnes reste vert avec une comparaison écrite
`>=`, et c'est pourquoi le chiffre de la donnée compte autant que l'assertion.

**Le risque 4 est un risque projet, et il se traite en priorité.** Rien ne casse chez
l'usager, mais une suite dont le verdict dépend de la machine apprend à l'équipe à ignorer
un échec. Le jour où un vrai défaut tombe, il est lu comme du bruit. C'est le passage d'une
famille à l'autre, décrit à la section III.B.

**La décision la plus fragile** est le plus souvent celle du risque 1, parce qu'elle
promet une surveillance que personne n'a encore mise en place. Une décision qui repose sur
un dispositif inexistant est un voeu. La variante défendable est de la classer
"testé, avec une limite écrite", et de nommer dans le plan la limite: deux requêtes
successives, pas deux requêtes simultanées.

</details>

---

[Sommaire](Readme.md) · [Chapitre suivant →](02-scenarios-cas-limites.md)
