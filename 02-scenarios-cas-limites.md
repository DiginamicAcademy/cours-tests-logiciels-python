[← Chapitre précédent](01-strategie-test.md) · [Sommaire](Readme.md) · [Chapitre suivant →](03-pyramide-tests.md)

# 02 - Scénarios, cas limites et tables de décision

## Objectifs

Un risque nommé ne dit pas encore quoi écrire. Entre la décision de tester et la
première assertion, il reste à tirer d'un besoin les cas qui le couvrent, et à
s'arrêter avant l'énumération sans fin.

À l'issue de ce chapitre, vous serez capable de :

- raconter un comportement en trois familles de scénarios ;
- découper un domaine en classes d'équivalence et choisir un représentant par
  classe ;
- placer les valeurs limites et décider de quel côté de la borne elles tombent ;
- écrire une table de décision et la réduire sans perdre un cas ;
- nommer un test de façon qu'il documente la règle qu'il vérifie.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. Scénario nominal, alternatif et d'erreur](#02-i-scénario-nominal-alternatif-et-derreur)
- [II. Classes d'équivalence](#02-ii-classes-déquivalence)
- [III. Valeurs limites](#02-iii-valeurs-limites)
- [IV. Table de décision](#02-iv-table-de-décision)
- [V. Cas d'abus et données inattendues](#02-v-cas-dabus-et-données-inattendues)
- [Exercices](#02-exercices)

<a id="02-i-scénario-nominal-alternatif-et-derreur"></a>

## I. Scénario nominal, alternatif et d'erreur

Un comportement se raconte avant de se tester. Pourquoi trois familles
suffisent-elles à décrire un comportement qu'une infinité de demandes peut
déclencher ?

### A. Trois familles, une seule histoire

Le besoin tient en une phrase : un client réserve une salle pour une plage
horaire. Trois déroulements en sortent, et trois seulement.

- Le **scénario nominal** suit le chemin prévu, sans détour, et réussit. La salle
  existe, elle est libre, l'effectif tient dans la capacité, les dates sont
  cohérentes : la réponse est un `201` qui porte la réservation créée.
- Le **scénario alternatif** emprunte une autre branche prévue et réussit aussi.
  La plage demandée touche celle d'une réservation existante sans la recouvrir :
  la vérification de chevauchement répond non, et la création aboutit. Rien n'a
  échoué, le chemin n'est simplement pas celui du cas nominal.
- Le **scénario d'erreur** demande ce que le service refuse : la salle n'existe
  pas et c'est un `404`, la plage recouvre une réservation et c'est un `409`, le
  corps est incomplet et c'est un `422`.

Chaque famille se termine par une attente différente, donc par une assertion
différente, et un test qui en emprunte deux à la fois n'affirme rien de net. La
famille d'erreur contient de plus deux choses qu'on confond : le **refus annoncé**,
que le contrat prévoit avec un code et un corps, se teste aussi finement que le
nominal, tandis que la **panne**, base injoignable ou disque plein, ne se dérive
pas d'un besoin et ne s'écrit pas ici.

### B. Nommer un test pour qu'il documente une règle

Un nom de test est lu deux fois : par celui qui l'écrit, qui a tout le contexte,
et par celui qui ouvre un rapport d'échec des mois plus tard sans ce contexte. Le
rapport de pytest cite chaque test sous la forme `fichier.py::nom_du_test`, une
ligne qui voyage dans le journal d'intégration et dans la revue de code.

Un bon nom porte trois choses : la règle (accepter, refuser, rendre), la situation
qui la déclenche, et le résultat attendu quand il n'est pas évident.

```python
def test_refuse_une_reservation_qui_recouvre_une_autre(): ...
def test_accepte_une_reservation_qui_touche_la_precedente(): ...
def test_un_effectif_superieur_a_la_capacite_rend_409(): ...
```

Les noms qui ne documentent rien : `test_reservation_2` ne donne qu'un numéro,
`test_erreur` ne dit ni laquelle ni décidée par quoi, `test_verifier_creneau` nomme
la fonction interne plutôt que la règle. Un nom long est acceptable, un nom faux ne
l'est pas : le nom dit ce que le code doit faire, jamais ce qu'il fait aujourd'hui,
sinon il fige la faute et la protège des corrections.

> 💡 Un nom se relit à l'envers. Si le test échoue, la phrase du nom devient-elle
> une promesse que l'API (interface de programmation applicative) a rompue ? Si
> oui, le nom est bon.

<a id="02-ii-classes-déquivalence"></a>

## II. Classes d'équivalence

Un domaine contient trop de valeurs pour être parcouru, et trop peu de
comportements pour justifier un test par valeur. Quelles valeurs méritent un test,
et pourquoi les autres n'en méritent pas ?

### A. Découper un domaine en classes

La durée d'une réservation ne se stocke pas : elle se déduit des deux bornes
`debut` et `fin`. Bornée à huit heures, elle va de 1 à 480 minutes, soit 480
valeurs et 480 tests qui traverseraient le même chemin. Ce qui compte n'est pas la
valeur, c'est la décision que le code prend à partir d'elle.

Deux valeurs sont équivalentes, du point de vue du test, quand le code les traite
de la même façon : mêmes comparaisons franchies, même branche prise, même réponse.
Cet ensemble est une **classe d'équivalence**, et une classe se teste une fois.

La méthode tient en trois gestes.

1. Lire la règle écrite et relever ses seuils : "jusqu'à 8 heures", "au moins
   10 personnes", "à partir de 4 heures".
2. Couper le domaine à chaque seuil. Chaque morceau est une classe.
3. Confronter ces coupures aux comparaisons du code : c'est là que naissent les
   défauts, un seuil que la règle pose et que le code ignore, ou l'inverse.

Le socle ne borne pas la durée : il exige seulement que la fin soit strictement
postérieure au début, si bien qu'une réservation de treize heures y passe sans
objection. Pour l'exercice, on ajoute au contrat une borne haute de huit heures, et
c'est cette borne ajoutée qui découpe le domaine : durée nulle refusée, durée d'une
minute à huit heures acceptée, durée au-delà de huit heures refusée. Deux coupures,
trois classes.

![Trois classes d'équivalence de la durée d'une réservation, un représentant par classe et les quatre bornes 0, 1, 480 et 481 minutes testées à part](assets/classes-equivalence.svg)

Les deux classes de refus ne se testent pas de la même façon : l'une vérifie la
borne basse, l'autre la borne haute, et une erreur de signe dans une comparaison ne
se voit pas dans l'autre. Un domaine que la règle ne découpe pas n'a qu'une classe,
comme un champ texte libre : la coupure viendra d'ailleurs, d'une longueur maximale
ou d'un format.

### B. Un représentant par classe, et pas plus

Une classe se teste par un seul de ses membres, son **représentant**, pris à
l'intérieur de la classe et loin des bornes : une valeur posée sur une borne teste
deux choses à la fois, et son échec ne dit pas laquelle a cédé.

Une classe peut n'avoir aucun intérieur. La classe "1 à 2 heures" ne contient que
deux valeurs, toutes deux des bornes ; son représentant sera donc une borne, et le
test de borne la couvrira. Ce n'est pas une faute mais une information : la classe
est trop étroite pour être testée autrement.

Reste le deuxième représentant. Il prend le même chemin que le premier, donc il ne
peut échouer que pour la même raison : un seul suffit. Un second représentant qui
échoue prouve que la classe n'en était pas une et que le code cache une décision
que la lecture n'a pas vue.

Le socle en donne l'exemple. La règle parle d'une classe, "un effectif qui tient
dans la capacité", soit tout entier de 1 à la capacité. Le code, lui, peut fermer
la salle quand l'effectif atteint exactement la capacité : dans une salle de
20 places, l'effectif 5 est un représentant, l'effectif 20 révèle une classe.

<a id="02-iii-valeurs-limites"></a>

## III. Valeurs limites

Les classes disent quelles valeurs se ressemblent, elles ne disent pas où le code
se trompe le plus souvent. Le défaut d'une condition écrite à la hâte se loge sur
la borne, au cran d'à côté.

### A. La borne appartient-elle à la classe ?

Le défaut classique n'est pas la comparaison absente, c'est la comparaison décalée
d'un cran : `>` écrit là où la règle dit "au moins". La borne est donc la seule
valeur qui puisse révéler l'erreur, et il faut savoir de quel côté la règle la
place : autour de chaque seuil, les trois valeurs `{seuil - 1, seuil, seuil + 1}`
suffisent, chacune portant une attente explicite. En Python, le `e` de `ge` et de
`le` signifie "égal" : la borne est incluse.

La borne haute de huit heures, celle que l'exercice ajoute au contrat, s'écrit de
deux façons, et les deux ne se valent pas :

| Contrainte | Sens | 480 accepté ? | 481 accepté ? |
| --- | --- | --- | --- |
| `le=480` | au plus 480 | oui | non |
| `lt=480` | strictement moins de 480 | non | non |

La règle qui tranche est celle du document écrit, pas celle du code trouvé : si le
code refuse 480 minutes quand la règle ajoutée dit "jusqu'à 8 heures", le défaut
est dans le code, et adapter le test au code le fige pour toutes les campagnes
suivantes.

### B. Dates, capacités, doublons : les limites de la réservation

Le socle porte des bornes qu'il n'a jamais nommées, et l'exercice en ajoute une.
Les rassembler les rend visibles, et chaque ligne devient un test. La salle de test
est celle que crée la fixture : elle fixe sa capacité à 20, reçoit son identifiant
en retour de la création, et porte déjà deux réservations le 3 février 2027, de
09:00 à 10:00 puis de 14:00 à 16:00.

| Envoi | Attente | Code | Ce qui décide |
| --- | --- | --- | --- |
| 11:00 à 12:00, effectif 5 | accepté | 201 | aucune règle ne s'oppose |
| 10:00 à 11:00, effectif 5 | accepté | 201 | les plages se touchent, sans se recouvrir |
| 09:30 à 11:00, effectif 5 | refusé | 409 | recouvrement d'une demi-heure |
| 09:00 à 10:00, effectif 5 | refusé | 409 | doublon exact |
| 15:00 à 15:30, effectif 5 | refusé | 409 | plage incluse dans une autre |
| 12:00 à 12:00, effectif 5 | refusé | 422 | durée nulle |
| 13:00 à 12:30, effectif 5 | refusé | 422 | fin antérieure au début |
| 09:00 à 18:00, effectif 5 | refusé | 422 | au-delà des 8 heures ajoutées |
| 11:00 à 12:00, effectif 21 | refusé | 409 | effectif au-delà de la capacité |
| 11:00 à 12:00, dans la salle 99 | refusé | 404 | l'identifiant 99 n'existe pas |

Trois codes, trois natures de refus : `422` pour une charge utile invalide que le
client corrige, `404` pour une ressource visée qui n'existe pas, `409` pour une
demande bien formée à laquelle l'état du service s'oppose.

La ligne la plus instructive est la deuxième. Deux plages qui se touchent ne se
recouvrent pas, et c'est ce qui permet d'enchaîner deux réservations dans la même
salle : la condition s'écrit avec des inégalités strictes, sur des plages dites
semi-ouvertes, où le début appartient à la plage et la fin à la suivante.

```python
def se_recouvrent(debut_a, fin_a, debut_b, fin_b) -> bool:
    """Deux plages [debut, fin) se recouvrent-elles ?"""
    return debut_a < fin_b and debut_b < fin_a
```

Écrire `<=` au lieu de `<` refuse toute réservation contiguë, et le refus ne se
voit dans aucun test qui ne place pas deux plages bord à bord. Ce tableau se relit
à chaque changement de borne : une capacité modifiée, et deux lignes deviennent
fausses sans que rien ne signale l'oubli.

<a id="02-iv-table-de-décision"></a>

## IV. Table de décision

Deux conditions qui se combinent font déjà quatre cas, trois en font huit, et la
prose cesse d'être fiable bien avant. Comment les écrire de façon qu'aucune
combinaison ne passe entre les lignes ?

### A. Conditions, actions, combinaisons

La prose raconte les cas qu'on a pensé à raconter et se tait sur les autres. Une
**table de décision** énumère toutes les combinaisons, y compris celles auxquelles
personne n'a pensé : l'absence de ligne devient visible. Les conditions tiennent en
colonnes, une ligne par combinaison, l'action en dernière colonne, et n conditions
binaires donnent 2 puissance n lignes : un point de départ, jamais un point
d'arrivée.

La règle, telle que le service commercial l'énonce : "le tarif horaire de la salle
est de 24,00 euros. Le week-end, il augmente de moitié. Un adhérent obtient une
remise de 20 pour cent. Les personnes qui bénéficient du tarif réduit paient au
plus 15,00 euros l'heure."

| Ligne | Adhérent | Tarif réduit | Week-end | Prix horaire |
| --- | --- | --- | --- | --- |
| 1 | non | non | non | 24,00 |
| 2 | non | non | oui | 36,00 |
| 3 | oui | non | non | 19,20 |
| 4 | oui | non | oui | 28,80 |
| 5 | non | oui | non | 15,00 |
| 6 | non | oui | oui | 15,00 |
| 7 | oui | oui | non | 15,00 |
| 8 | oui | oui | oui | 15,00 |

Ce que la table dit et que la prose cachait : les lignes 5 à 8 rendent le même
prix, alors que trois conditions différentes y mènent. Chaque ligne est une classe,
et chaque classe se teste une fois.

### B. Réduire sans perdre un cas

Deux réductions sont légitimes : retirer les lignes dont l'action ne dépend pas
d'une condition, qu'on marque d'un tiret, et retirer les combinaisons impossibles,
celles où une condition en implique une autre. Est illégitime la fusion de deux
lignes dont l'action diffère, ou dont le calcul dépend de la condition déclarée
indifférente.

| Règle | Adhérent | Tarif réduit | Week-end | Prix horaire |
| --- | --- | --- | --- | --- |
| R1 | non | non | non | 24,00 |
| R2 | non | non | oui | 36,00 |
| R3 | oui | non | non | 19,20 |
| R4 | oui | non | oui | 28,80 |
| R5 | - | oui | - | 15,00 |

Huit lignes deviennent cinq. Les lignes 5 à 8 se fondent en R5 parce que
l'adhésion et le week-end n'ont plus d'effet : dès que le tarif réduit s'applique,
le plafond de 15,00 euros ramène tous les prix calculés sous lui. La fusion est
justifiée, mais par un nombre et non par l'élégance de la table.

Le contre-exemple tient dans ce nombre. Avec un plafond à 25,00 euros, "réduit et
semaine" vaudrait 24,00 et "réduit, week-end et adhérent" vaudrait 25,00 : R5
devrait éclater de nouveau, sept lignes au lieu de cinq pour la même règle. Les
quatre lignes qui restent sont irréductibles, et une table réduite se relit à
l'envers : quelle combinaison y tombe, et quelle réponse le service rend.

<a id="02-v-cas-dabus-et-données-inattendues"></a>

## V. Cas d'abus et données inattendues

Une donnée inattendue n'est ni une attaque ni forcément une faute de
l'utilisateur : c'est une valeur que personne n'a écrite dans la règle, et que le
service reçoit quand même.

### A. Un corps qui ne ressemble pas au contrat

Un corps de requête, le plus souvent du JSON (JavaScript Object Notation), arrive
et ne ressemble pas au modèle. Six situations, et aucune ne s'invente : chacune se
lit dans le modèle déclaré.

- **Le JSON est illisible** : virgule finale, guillemet simple. Le corps n'arrive
  pas jusqu'au modèle, la réponse est un `422` dont le détail désigne un échec de
  décodage, et la route n'a pas été appelée.
- **Un champ obligatoire manque.** `422`, avec `["body", "salle_id"]` dans le
  détail : l'emplacement du champ, pas seulement le refus.
- **Un champ en trop est présent.** Pydantic l'ignore par défaut : le client reçoit
  un `201` et son champ a disparu sans un mot. Un test documente ce choix, soit en
  constatant la tolérance, soit en la fermant par `extra="forbid"`.
- **Le type est inattendu mais convertible.** La chaîne `"12"` devient l'entier 12
  en mode permissif : ce n'est pas un défaut mais une décision, qu'un test fige.
- **La valeur est nulle sur un champ obligatoire.** `422`. Un `null` n'est pas une
  absence de champ, et les deux produisent le même refus pour des raisons
  différentes.
- **La chaîne est trop longue.** `422`. Une borne de longueur est une classe
  d'équivalence comme une autre : un représentant dedans, un juste au-delà.

### B. Une valeur licite de forme, illicite de sens

Ici la validation de forme laisse passer et c'est la règle de gestion qui tranche.
Ces cas ne se lisent plus dans le modèle, ils se lisent dans la règle.

- **Un nom fait d'une espace.** `min_length=1` compte un caractère : un demandeur
  vide est accepté par le schéma et refusé par le bon sens.
- **Un début dans le passé.** Le contrat ne le refuse pas : rien n'y compare les
  bornes à l'horloge. Une extension peut l'ajouter, et le choix se prend une fois.
  Déclaré comme contrainte du champ, il rend un `422` ; vérifié contre l'horloge du
  serveur, il rend un `409`.
- **Une salle fermée.** Rien dans le contrat ne porte de date de fin de travaux.
  Une extension peut ajouter une période d'indisponibilité à la salle : la
  réservation qui la touche serait alors refusée par une règle d'état, donc un
  `409`.
- **Un effectif gigantesque.** `1000000000` est un entier positif, la forme passe,
  et c'est la capacité de la salle qui refuse, avec un `409`.
- **Un texte qui contient une apostrophe ou un mot du langage.** Ce n'est pas un
  cas d'abus à part, c'est une valeur, relue telle quelle dès lors que la requête
  est paramétrée.

Deux familles de refus, deux niveaux de test : la forme appartient au modèle et se
teste par le corps, le sens appartient à la règle et se teste par l'état du
service. Un test qui vérifie les deux à la fois ne dit jamais lequel a cédé. Et ce
chapitre borne les valeurs sans étudier les intentions : une campagne aléatoire,
une mesure de charge, une recherche de faille ne se déduisent pas d'un besoin.

<a id="02-exercices"></a>

## Exercices

### Exercice 2 - Dériver les classes d'équivalence d'une règle de tarif
La salle se loue à l'heure, et le tarif horaire baisse avec la durée. La règle,
telle qu'elle est écrite pour cet exercice :

"Une réservation dure entre 1 et 8 heures, et les durées se comptent en heures
entières : une demande de 2 h 30 ne relève pas de cette règle. Jusqu'à 2 heures, le
tarif horaire est plein. De 3 à 5 heures, une remise de 10 pour cent s'applique. De
6 à 8 heures, la remise passe à 20 pour cent. En dessous d'une heure comme au-delà
de 8 heures, la réservation est refusée."

Le plancher d'une heure est propre à cet exercice : le socle, lui, accepte une
réservation dès la minute. Comme la borne haute de huit heures, cette règle de
tarif est ajoutée au contrat pour les besoins de l'exercice.

1. Découpez le domaine de la durée en classes d'équivalence, avec pour chacune le
   tarif appliqué et la réponse attendue.
2. Choisissez un représentant par classe et justifiez chaque choix.
3. Dressez le tableau des valeurs limites : pour chaque seuil, les valeurs,
   l'attente et le code.
4. Une des classes n'a aucune valeur intérieure. Laquelle, et qu'est-ce que cela
   change pour son représentant ?

<details>
<summary>Corrigé - Exercice 2</summary>

**1. Les classes.** La règle pose quatre seuils : 1, 2, 5 et 8. En heures entières,
chaque bande contient ses entiers et rien d'autre : 1 et 2 pour C1, 3, 4 et 5 pour
C2, 6, 7 et 8 pour C3. Aucune durée ne tombe entre deux entiers, donc la règle ne
laisse aucun trou.

| Classe | Durée en heures | Tarif | Réponse |
| --- | --- | --- | --- |
| C0 | moins de 1 | aucun | `422` |
| C1 | 1 et 2 | plein | `201` |
| C2 | 3 à 5 | remise de 10 pour cent | `201` |
| C3 | 6 à 8 | remise de 20 pour cent | `201` |
| C4 | plus de 8 | aucun | `422` |

Les deux refus ne se recouvrent pas : C0 teste la borne basse du domaine, C4 la
borne haute, et une comparaison fausse d'un seul côté ne se voit que dans l'une.
C0 vient du plancher d'une heure que l'exercice ajoute : hors de cet exercice, le
socle accepterait une réservation de trente minutes.

**2. Les représentants.** Les durées étant des heures entières, chaque classe a
des valeurs nommées : le représentant se prend à l'intérieur de la classe, loin des
bornes, soit 0 pour C0, 2 pour C1 (voir la question 4), 4 pour C2 (le seul qui ne
soit ni 3 ni 5), 7 pour C3 (le seul qui ne soit ni 6 ni 8), 9 pour C4.

**3. Les valeurs limites.** Autour de chaque seuil, la borne et ses voisines
entières, ce qui couvre toutes les durées de 0 à 9 heures.

| Valeur | Attente | Code | Borne franchie |
| --- | --- | --- | --- |
| 0 | refusé | 422 | borne basse du domaine |
| 1 | accepté, plein tarif | 201 | borne basse incluse |
| 2 | accepté, plein tarif | 201 | dernier plein tarif |
| 3 | accepté, remise de 10 | 201 | premier de C2 |
| 4 | accepté, remise de 10 | 201 | intérieur de C2 |
| 5 | accepté, remise de 10 | 201 | dernier de C2 |
| 6 | accepté, remise de 20 | 201 | premier de C3 |
| 7 | accepté, remise de 20 | 201 | intérieur de C3 |
| 8 | accepté, remise de 20 | 201 | borne haute incluse |
| 9 | refusé | 422 | borne haute dépassée |

**4. La classe sans intérieur.** C1, "1 à 2 heures", ne contient que deux valeurs,
toutes deux des bornes : 1 est la borne basse du domaine, 2 le premier seuil de
remise. Son représentant est donc une borne, et le test de borne le couvre : un
même test rend les deux services, ce qu'il faut savoir pour ne pas croire la
classe deux fois couverte.

</details>

### Exercice 3 - Le tableau des bornes d'une plage de réservation
La salle de test est celle que crée la fixture : elle fixe sa capacité à 20 et
reçoit son identifiant en retour de la création. Elle porte déjà deux réservations
le 3 février 2027, de 09:00 à 10:00 puis de 14:00 à 16:00. Pour cet exercice, le
contrat reçoit une borne haute de 8 heures ; le socle, lui, n'en porte aucune et
n'exige que la fin strictement postérieure au début. Pour chacune des situations,
dites si la création est acceptée ou refusée, avec quel code, et quelle règle
décide : la forme, l'existence de la ressource, ou l'état du service.

Dix envois, tous sur la salle de test sauf le dernier, tous à 5 personnes sauf
mention contraire : 11:00 à 12:00 ; 10:00 à 11:00 ; 09:30 à 11:00 ; 09:00 à 10:00 ;
15:00 à 15:30 ; 12:00 à 12:00 ; 13:00 à 12:30 ; le 4 février de 08:00 à 17:00 ;
11:00 à 12:00 avec 21 personnes ; 11:00 à 12:00 dans la salle 99.

Ajoutez une ligne : la plage de 10:00 à 14:00, avec un effectif de 20. Que
rend-elle, et pourquoi ?

<details>
<summary>Corrigé - Exercice 3</summary>

| Situation | Attente | Code | Ce qui décide |
| --- | --- | --- | --- |
| 1 | accepté | 201 | aucune règle ne s'oppose |
| 2 | accepté | 201 | plage contiguë, sans recouvrement |
| 3 | refusé | 409 | recouvrement de la plage 09:00 à 10:00 |
| 4 | refusé | 409 | doublon exact |
| 5 | refusé | 409 | plage incluse dans 14:00 à 16:00 |
| 6 | refusé | 422 | durée nulle, la forme est invalide |
| 7 | refusé | 422 | fin antérieure au début |
| 8 | refusé | 422 | neuf heures, au-delà des 8 heures ajoutées |
| 9 | refusé | 409 | effectif au-delà de la capacité de 20 fixée par la fixture |
| 10 | refusé | 404 | l'identifiant 99 n'existe pas |
| ligne ajoutée | accepté | 201 | contiguë aux deux, effectif à la capacité |

La ligne ajoutée coche trois bornes : elle commence à la fin exacte de la première
réservation et finit au début exact de la seconde, donc elle touche sans recouvrir ;
l'effectif vaut exactement la capacité, et la règle dit "au plus" ; ses quatre
heures restent sous la borne de 8 heures ajoutée pour l'exercice.

Un seul signe suffirait à la faire basculer : `<=` au lieu de `<` dans la condition
de recouvrement, et la plage est refusée pour un conflit qui n'existe pas ; `>` au
lieu de `>=` dans la comparaison de capacité, et l'effectif 20 est refusé dans une
salle qui l'accueille.

</details>

### Exercice 4 - Construire puis réduire une table de décision
La remise accordée sur une facture dépend de la durée de la réservation et de
l'effectif annoncé. À partir de 4 heures de location et de 10 personnes, la remise
est de 15 pour cent, portée à 25 pour cent pour un adhérent. À partir de 4 heures
mais pour moins de 10 personnes, elle est de 10 pour cent. En dessous de 4 heures,
elle n'est que de 5 pour cent, et uniquement à partir de 10 personnes. Aucune
remise n'est accordée dans les autres cas.

1. Nommez les conditions et leurs valeurs.
2. Écrivez la table complète, toutes combinaisons confondues.
3. Réduisez-la, et justifiez chaque ligne retirée.
4. Qu'est-ce qui rendrait une fusion illégitime ?

<details>
<summary>Corrigé - Exercice 4</summary>

**1. Les conditions.** Trois conditions binaires, donc huit combinaisons : `D`, la
durée atteint 4 heures ; `E`, l'effectif atteint 10 personnes ; `A`, le demandeur
est adhérent.

**2. La table complète.**

| Ligne | D | E | A | Remise |
| --- | --- | --- | --- | --- |
| 1 | non | non | non | 0 pour cent |
| 2 | non | non | oui | 0 pour cent |
| 3 | non | oui | non | 5 pour cent |
| 4 | non | oui | oui | 5 pour cent |
| 5 | oui | non | non | 10 pour cent |
| 6 | oui | non | oui | 10 pour cent |
| 7 | oui | oui | non | 15 pour cent |
| 8 | oui | oui | oui | 25 pour cent |

**3. La table réduite.** L'adhésion ne change le montant que lorsque la durée et
l'effectif sont tous deux au niveau ; ailleurs elle est indifférente, et les
lignes se fondent deux à deux.

| Règle | D | E | A | Remise | Lignes fusionnées |
| --- | --- | --- | --- | --- | --- |
| R1 | non | non | - | 0 pour cent | 1 et 2 |
| R2 | non | oui | - | 5 pour cent | 3 et 4 |
| R3 | oui | non | - | 10 pour cent | 5 et 6 |
| R4 | oui | oui | non | 15 pour cent | 7, seule |
| R5 | oui | oui | oui | 25 pour cent | 8, seule |

Trois fusions, aucune ligne supprimée pour cause d'impossibilité : dans cette
règle aucune condition n'en implique une autre. Huit lignes deviennent cinq.

**4. Ce qui rendrait une fusion illégitime.** Deux choses : deux lignes dont la
remise diffère, comme R4 et R5, que l'adhésion sépare à elle seule ; et une colonne
déclarée indifférente alors que le calcul la lit encore. Fusionner les lignes 1 et
2 est licite parce que la remise vaut 0 dans les deux cas, quel que soit
l'adhérent : on recalcule chaque ligne fusionnée, on ne se fie pas à l'allure de la
table.

</details>

---

[← Chapitre précédent](01-strategie-test.md) · [Sommaire](Readme.md) · [Chapitre suivant →](03-pyramide-tests.md)
