[← Chapitre précédent](02-scenarios-cas-limites.md) · [Sommaire](Readme.md) · [Chapitre suivant →](04-pytest.md)

# 03 - Pyramide des tests et niveaux de recette

## Objectifs

Le chapitre précédent a produit des scénarios et des cas limites. Il reste à décider
où chacun s'exécute : sur une fonction seule, sur le code et sa base, sur la route
telle qu'un client l'appelle, ou sur l'application déployée. Ce choix décide de ce
qu'un échec vous apprend, et de ce qu'un succès vous autorise à affirmer.

À l'issue de ce chapitre, vous serez capable de :

- nommer les cinq cibles de test du parcours et dire ce que chacune met en jeu ;
- choisir le niveau le plus bas qui couvre le risque ;
- distinguer recette métier, recette utilisateur et non-régression ;
- décider ce qui ne sera pas automatisé.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. Unitaire, intégration, système, API, bout en bout](#03-i-unitaire-intégration-système-api-bout-en-bout)
- [II. Pyramide et compromis rapidité contre confiance](#03-ii-pyramide-et-compromis-rapidité-contre-confiance)
- [III. Recette métier, recette utilisateur, non-régression](#03-iii-recette-métier-recette-utilisateur-non-régression)
- [IV. Ce qu'il ne faut pas automatiser](#03-iv-ce-quil-ne-faut-pas-automatiser)
- [Exercices](#03-exercices)

<a id="03-i-unitaire-intégration-système-api-bout-en-bout"></a>

## I. Unitaire, intégration, système, API, bout en bout

Un niveau de test ne se définit pas par ce qu'il vérifie, mais par ce qu'il laisse
réel. C'est cette composition qui décide de ce qu'un échec signifie : ce que le test
a traversé quand il est tombé, et ce qu'il n'a jamais touché.

### A. Ce que chaque niveau met en jeu

Une même règle du socle se vérifie à plusieurs niveaux : deux réservations ne peuvent
pas occuper la même plage dans la même salle. Voici d'abord cette règle telle
qu'elle est écrite dans le service, sans base de données et sans framework.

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

Deux plages qui se touchent ne se chevauchent pas : une réservation qui finit à
10 heures et une autre qui commence à 10 heures cohabitent. La comparaison stricte le
dit, le nom de la fonction ne le dit pas. C'est une décision de borne, prise une fois,
et le test qui la fixe est le seul endroit où elle se relit.

Ce que chaque cible met en jeu, pour cette règle. Ces cinq noms sont des cibles de test
du parcours, pas les niveaux de la taxonomie ISTQB (International Software Testing
Qualifications Board), dont le glossaire du cours donne la référence : les uns nomment la
quantité de réel engagée (`unitaire`, `intégration`, `bout en bout`), les autres ce que
le test traverse (`API`, `système`). Le mélange est assumé, il décrit le travail réel
d'une suite.

| Niveau | Ce qui est réel | Ce qui est remplacé | Ce qu'un échec localise |
| --- | --- | --- | --- |
| unitaire | la fonction et ses types | la base, le réseau, l'horloge, le client | la fonction, une branche |
| intégration | le code et une vraie base SQLite | le client, le réseau | la requête, la contrainte, la session |
| API | l'application, le framework, la validation, une base de test | le client extérieur | la route et son contrat d'échange |
| système | l'application déployée, sa configuration, son fichier de base | l'utilisateur | le déploiement, le câblage, les migrations |
| bout en bout | toute la chaîne, le client compris | rien | le parcours, sans dire où |

Le test unitaire de la règle ne prépare rien et n'ouvre aucune ressource.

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

Il échoue pour une seule raison possible : la comparaison a changé. Aucune base mal
initialisée, aucune variable d'environnement, aucun port occupé ne peut en être la
cause.

Le test d'intégration, lui, ne vérifie pas la comparaison : il vérifie la contrainte
que la table porte, le couple `(salle_id, debut)` déclaré en `UniqueConstraint` dans
le modèle de la réservation. Cette contrainte arrête le doublon exact de début, et rien
de plus : une réservation qui commence à 9 heures et une autre qui commence à 10 heures
pour la même salle passent la table sans difficulté. Le chevauchement partiel reste au
code, et c'est la route qui le prouve.

```python
# tests/integration/test_reservations_base.py
from datetime import datetime, timezone

import pytest
from sqlalchemy.exc import IntegrityError

from app.models import Reservation, Salle


def test_la_base_refuse_deux_reservations_au_meme_debut(session) -> None:
    """session est une session ouverte sur une base SQLite de test, vide au départ."""
    salle = Salle(nom="Arago", capacite=8)
    session.add(salle)
    session.commit()

    session.add(
        Reservation(
            salle_id=salle.id,
            debut=datetime(2027, 3, 4, 9, 0, tzinfo=timezone.utc),
            fin=datetime(2027, 3, 4, 10, 0, tzinfo=timezone.utc),
            demandeur="Groupe A",
            effectif=6,
        )
    )
    session.commit()

    session.add(
        Reservation(
            salle_id=salle.id,
            debut=datetime(2027, 3, 4, 9, 0, tzinfo=timezone.utc),
            fin=datetime(2027, 3, 4, 11, 0, tzinfo=timezone.utc),
            demandeur="Groupe B",
            effectif=4,
        )
    )
    with pytest.raises(IntegrityError):
        session.commit()
```

Le test d'API, enfin, part de l'extérieur et ne sait rien de ce qui se passe dedans.
Il envoie un corps JSON (JavaScript Object Notation), lit un code de statut, et
s'arrête là.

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

    # Un début différent, et une plage qui recouvre la première : la contrainte
    # d'unicité (salle_id, debut) ne peut pas l'arrêter, seul le chevauchement
    # décide. C'est le cas que ce test annonce, et le seul que la route tranche.
    chevauchant = {
        **corps,
        "debut": "2027-03-04T09:30:00+01:00",
        "fin": "2027-03-04T10:30:00+01:00",
        "demandeur": "Groupe B",
    }
    reponse = client.post("/reservations", json=chevauchant)

    assert reponse.status_code == 409
```

Ces deux blocs prennent leur `session` et leur `client` dans un `conftest.py`, et ne
s'exécutent pas sans lui : le chapitre 05 y pose la fixture `client` sur une base de test, et
le chapitre 07 donne le fichier entier, avec la fixture `session` qui la sous-tend.

Trois tests, une règle, trois affirmations différentes. L'unitaire affirme la
comparaison, chevauchement partiel compris. L'intégration affirme que la base refuse le
doublon exact de début. L'API affirme que le refus arrive au client sous la forme d'un
409, et c'est à ce niveau, sur la route, qu'un chevauchement partiel se prouve. Aucun ne
remplace les autres, et c'est précisément l'erreur à ne pas commettre : remplacer la
contrainte de la base par une vérification en Python laisse le test d'API vert et
l'intégration rouge, ce qui est exactement l'information qu'on veut.

### B. Le niveau le plus bas qui couvre le risque

Un échec se localise d'autant mieux que les causes possibles sont peu nombreuses. Un
test unitaire tombé désigne une fonction et une branche ; un test de bout en bout
tombé désigne un parcours, et laisse chercher parmi le navigateur, le réseau, le
serveur, la base, la configuration et les données. Le niveau bas ne rend pas le test
plus juste, il rend l'échec plus lisible.

La règle de choix tient en une phrase : le niveau le plus bas qui exécute réellement
le code où le risque se trouve. Trois questions, dans cet ordre.

1. Qu'est-ce qui peut casser, et dans quel code ?
2. Quel est le niveau le plus bas qui traverse vraiment ce code, sans le remplacer ?
3. Que ne prouve pas ce niveau, et qui couvre le reste ?

La deuxième question porte le mot important : sans le remplacer. Un test unitaire qui
double la base prouve le double, pas la base. Si le risque est la contrainte
d'unicité, alors le niveau bas est l'intégration, parce que c'est le seul endroit où
la contrainte existe.

La troisième question évite la confiance excessive. Un test d'API sur le 409 prouve
que le refus arrive au client ; il ne prouve pas d'où vient le refus, ni qu'un accès
concurrent ne glissera pas entre la lecture et l'écriture. Ce qui reste non prouvé se
note, et se couvre ailleurs ou s'accepte.

> ⚠️ Le niveau bas n'est pas le plus petit nombre de couches, c'est le plus petit
> nombre de couches qui exécute le code en cause. Descendre plus bas qu'il ne faut
> produit un test qui ment sur ce qu'il garantit.

<a id="03-ii-pyramide-et-compromis-rapidité-contre-confiance"></a>

## II. Pyramide et compromis rapidité contre confiance

La forme d'une suite prédit ce qu'elle coûte à maintenir et ce qu'elle dit quand elle
tombe. Elle ne prédit rien de sa pertinence : une suite peut être parfaitement
ordonnée et ne rien affirmer.

### A. La pyramide comme conséquence, non comme consigne

Le modèle le plus répandu est la pyramide des tests, attribuée à Mike Cohn dans
*Succeeding with Agile* (2009). Sa version d'origine nomme trois étages : Unit, Service,
UI. Le découpage unitaire, intégration, bout en bout est une reformulation ultérieure,
et elle ne dit pas la même chose : le milieu de Cohn est un service complet, pas une
couture entre le code et sa base. L'intention d'origine est économique, pas esthétique :
un niveau haut coûte plus cher par test, donc une équipe qui paie ce coût pour chaque
risque finit par cette forme : beaucoup de tests à la base, moins au milieu, très peu au
sommet.

C'est un modèle de conséquence, et c'est là qu'il faut le prendre. Une équipe qui
écrit un test de bout en bout pour chaque règle de comparaison n'obtient pas une
pyramide, elle obtient une suite lente et fragile ; une équipe qui n'écrit que des
tests unitaires obtient une suite rapide qui ne sait rien du câblage de son
application. La forme découle du choix par risque, elle ne le remplace pas.

![Pyramide des tests : beaucoup de tests unitaires rapides en bas, peu de tests de bout en bout lents en haut](assets/pyramide-tests.svg)


Une suite d'API prend d'ailleurs souvent une forme couchée : beaucoup de tests d'API,
peu d'unitaires purs. La raison est concrète. Avec le client de test de FastAPI, un
test d'API ne démarre ni serveur ni port, il coûte presque le même prix qu'un test
unitaire, et il traverse d'un coup la route, la validation, la session et la base. Ce
n'est pas de la paresse, c'est un bon rapport entre le prix et ce qui est prouvé.

Quand les deux coûtent le même prix, écrivez les deux, mais gardez le rôle de chacun :
le test d'API prouve que la règle arrive au client, le test unitaire dit laquelle des
branches a cédé. La forme de la suite ne dispense jamais de cette répartition.

### B. Le coût d'un niveau haut

Un test de niveau haut se paie quatre fois : à l'écriture, à chaque exécution, à
chaque échec et à chaque changement de l'application.

- **À l'écriture** : il faut une base peuplée, un serveur lancé, une configuration, un
  jeu de données stable.
- **À chaque exécution** : il traverse des composants réels, donc il prend un temps
  qui se multiplie par le nombre de tests.
- **À chaque échec** : il faut reproduire, isoler, puis remonter la chaîne jusqu'à la
  cause.
- **À chaque changement** : une adresse modifiée, un libellé reformulé, un écran
  réorganisé cassent le test alors que le comportement est intact.

Le symptôme d'une suite qui a basculé du mauvais côté porte un nom imagé, le cône de
glace : beaucoup de vérifications manuelles et de tests de bout en bout, peu de tests
unitaires. La suite est alors lente, elle tombe pour des raisons extérieures, et plus
personne ne lit ses échecs. Une suite qu'on ne lit plus ne protège plus rien.

Ce qu'un test de bout en bout apporte et que les autres ne peuvent pas apporter, c'est
l'assemblage. Une variable d'environnement absente, une dépendance mal branchée entre
deux processus, une migration oubliée au démarrage, une sérialisation qui diffère
entre deux versions, un intermédiaire réseau qui réécrit une adresse : rien de tout
cela n'existe dans un test unitaire, et tout cela existe dans un déploiement.

Un test de bout en bout se justifie donc sur des propriétés qui n'existent qu'à ce
niveau, et se choisit sur des parcours, pas sur des règles. Quelques-uns suffisent,
et c'est leur rareté qui fait leur valeur.

<a id="03-iii-recette-métier-recette-utilisateur-non-régression"></a>

## III. Recette métier, recette utilisateur, non-régression

Une campagne de tests automatisés répond à la question : le code fait-il ce qu'il
annonce ? Une recette répond à une autre question : est-ce bien ce qui était demandé,
et l'accepte-t-on ? Le juge n'est pas le même, la preuve non plus, et confondre les
deux est la façon la plus sûre de livrer quelque chose de conforme et d'inutilisable.

### A. Trois recettes, trois juges

| Recette | Qui juge | Sur quel document | Quelle preuve | Quelle décision |
| --- | --- | --- | --- | --- |
| métier | le commanditaire, côté client | le cahier des charges, le contrat | les scénarios exécutés et leurs résultats | accepter, refuser, accepter avec réserve |
| utilisateur | les usagers, sur leurs données | leurs usages réels | les anomalies observées en situation | adopter l'outil, ou exiger des corrections |
| non-régression | l'équipe technique | la version livrée précédemment | la suite automatisée et une campagne ciblée | livrer ou ne pas livrer |

La recette métier diffère d'une campagne automatisée par trois traits, et aucun ne
porte sur la technique.

D'abord le juge : une personne qui ne lit pas le code et qui n'a pas à le lire. Elle
valide une règle de gestion contre le besoin écrit, pas contre l'implémentation.

Ensuite la preuve : un procès-verbal daté, avec des scénarios, des résultats et des
écarts. Un test vert dans un terminal ne se signe pas ; il informe l'équipe, il ne
dégage pas le client.

Enfin la décision : accepter, refuser, ou accepter avec réserve en listant ce qui
reste ouvert. Une campagne automatique produit un verdict par test ; une recette
produit une décision, qui vaut engagement.

La recette utilisateur déplace encore le juge : ce sont les usagers, sur leurs
données, dans leur environnement. Elle ne vérifie pas qu'une règle est respectée,
elle vérifie qu'on peut travailler. Un formulaire conforme peut demander douze clics
là où le métier en attend trois, et aucun test automatique ne le dira.

### B. Ce qu'un test de non-régression protège

Un défaut est corrigé, un test est écrit pour lui. Ce test ne protège pas le code : il
protège le comportement attendu, celui que le défaut violait, et il le fige comme une
règle que l'équipe a apprise à ses frais.

Ce qu'il protège concrètement, c'est le retour du même défaut par une autre main, y
compris par quelqu'un qui n'a pas connu l'incident. C'est la mémoire de l'équipe,
écrite dans un endroit que personne n'oublie de consulter : la suite.

Pour qu'il tienne cette promesse, il doit nommer la règle, pas l'incident. Un test
appelé `test_une_reservation_qui_finit_a_dix_heures_laisse_la_plage_de_dix_heures`
se lit et se comprend des mois plus tard. Un test appelé d'après un numéro de ticket
ne dit plus rien à personne le jour où le suivi est archivé.

Deux pièges le vident de son sens. Le premier est de reproduire l'ancienne
implémentation : au premier remaniement de la correction, le test tombe alors que la
règle tient toujours. Le second est de le croire exhaustif : il protège ce qu'il
affirme, et rien de plus. Ce qui n'a jamais été affirmé reste non protégé, quel que
soit le nombre de tests de non-régression.

Une campagne de non-régression n'est pas la suite. La suite est permanente et couvre
ce que l'équipe a déjà appris. La campagne, elle, se mène sur le périmètre de ce qui
change, avant une livraison, pour vérifier ce que la suite ne connaît pas encore. Les
deux se complètent, et un défaut trouvé par campagne devient un test de suite.

<a id="03-iv-ce-quil-ne-faut-pas-automatiser"></a>

## IV. Ce qu'il ne faut pas automatiser

Un test automatique tranche. Il ne juge pas. Tout ce qui demande une appréciation se
laisse déplacer, pas remplacer : on peut outiller une partie du travail, jamais
l'ensemble de la décision.

### A. Le jugement, l'exploratoire, l'esthétique

Trois familles de vérifications restent humaines par nature.

Le jugement d'abord. Un test peut affirmer qu'un message existe, qu'il porte un code
et un champ `detail`. Il ne peut pas affirmer qu'il est compréhensible. La clarté d'un
refus, la justesse d'un mot, la cohérence de vocabulaire entre deux réponses voisines
se lisent.

L'exploratoire ensuite. Un script rejoue ce que quelqu'un a déjà imaginé. Chercher ce
que personne n'a imaginé, en variant les saisies, en enchaînant des actions
inhabituelles, en suivant une intuition, reste un travail humain. Il se pratique
délibérément, avec une note de ce qui a été essayé, et il produit des cas que la
suite ne contenait pas.

L'esthétique et l'ergonomie enfin : l'ordre des champs d'un formulaire, le ton d'un
message, la place d'une information dans une réponse. Aucune assertion n'y tranche
quoi que ce soit.

Sur une API, six contrôles se traitent à la lecture ou en séance, pas dans la suite.

1. La pertinence des noms de champs du contrat : un `fin` ici et un `date_fin` dans
   l'API voisine exigent une traduction pour chaque client.
2. La lisibilité d'un message d'erreur pour un humain qui le reçoit à l'écran.
3. La cohérence entre la documentation publiée et l'usage réel qu'on en fait.
4. Le temps de réponse perçu, qui relève d'une mesure de charge, hors du périmètre de
   ce module.
5. Le choix d'un code de statut quand deux se défendent, par exemple 409 ou 422 sur
   un chevauchement.
6. L'accueil d'un premier appelant : comprend-il quoi envoyer sans avoir à poser la
   question ?

Ne pas automatiser ne veut pas dire ne pas vérifier. Cela veut dire que la
vérification prend une autre forme, une relecture, une séance d'essai ou une décision
consignée, et qu'elle n'est pas confiée à un script qui ne saurait pas la porter.

### B. Le test dont la maintenance dépasse le service

Un test doit rapporter plus qu'il ne coûte. Certains coûtent plus, et se reconnaissent
à des signes nets.

- Il tombe à chaque renommage interne, alors qu'aucun comportement n'a changé.
- Il affirme sur un détail d'implémentation : un attribut privé, une requête SQL
  (Structured Query Language) comparée au caractère près, un message entier, l'ordre
  exact d'appels internes.
- Sa préparation est plus longue que ce qu'il vérifie.
- Il passe en local après trois essais et échoue une fois sur cinq en intégration
  continue.
- Il porte une marque d'instabilité depuis plus d'une livraison, et personne ne le
  répare.

Le coût réel n'est pas le test, c'est la confiance dans l'ensemble. Une suite qui
signale des échecs sans cause finit par ne plus être lue, et le jour où une vraie
régression arrive, elle se noie dans le bruit. Un test bruyant coûte donc plus cher
que son absence.

La question qui tranche est toujours la même : si ce test tombe, est-ce que je change
le code ou le test ? Si la réponse est systématiquement le test, alors il vérifie la
forme de l'implémentation, pas le comportement attendu. Il se réécrit au niveau du
contrat, ou il se supprime. Supprimer un mauvais test est un gain immédiat ; le
garder au cas où est une dette avec intérêts.

<a id="03-exercices"></a>

## Exercices

### Exercice 5 - Répartir six scénarios dans les niveaux
Voici six scénarios écrits pour l'API de réservation.

1. Deux plages qui se touchent ne se chevauchent pas.
2. Une deuxième réservation sur la même salle et la même heure de début est refusée
   par la base.
3. Un corps de réservation sans le champ `fin` rend une 422 dont le `loc` désigne ce
   champ.
4. Une capacité de zéro est refusée par le schéma `Salle` à sa construction, avant toute
   écriture en base.
5. Une salle qui porte douze réservations étalées sur trois mois les liste toutes, sans
   en omettre une.
6. Une réservation créée est toujours là après un redémarrage de l'application.

Pour chacun, indiquez le niveau retenu parmi unitaire, intégration, API, système et
bout en bout, puis justifiez-le en une phrase. Ajoutez, pour chaque scénario, une
phrase qui dit ce que le niveau retenu ne prouve pas.

<details>
<summary>Corrigé - Exercice 5</summary>

| Scénario | Niveau | Justification | Ce que ce niveau ne prouve pas |
| --- | --- | --- | --- |
| 1 | unitaire | la comparaison de deux plages est une fonction pure, sans base ni réseau | que la route appelle bien cette fonction |
| 2 | intégration | la contrainte d'unicité vit dans la table, et un double ne la porterait pas | que le refus est traduit en 409 pour le client |
| 3 | API | seul le cadre de validation de la route produit ce corps et ce `loc` | que le message est lisible pour un humain |
| 4 | unitaire | la contrainte `ge=1` est portée par le schéma, et se déclenche à la construction du modèle | que la base refuse une capacité nulle écrite par un autre chemin |
| 5 | intégration | la sélection par `salle_id` est écrite dans la requête, donc elle n'existe qu'avec une vraie base | que la route ne tronque pas cette liste, par une pagination ou un filtre de période |
| 6 | système | la propriété porte sur l'application configurée et son fichier de base, redémarrage compris | ce que devient une donnée ancienne après une migration |

Trois remarques sur ce corrigé.

**Le scénario 4 est unitaire tant que la règle est dans le schéma.** Le jour où la
capacité est validée par un contrôle en base, il devient une intégration. Le niveau
suit l'endroit où le code vit, il ne se choisit pas une fois pour toutes.

**Le scénario 5 porte sur l'exhaustivité, pas sur l'ordre.** La sélection par salle est
écrite dans la requête, d'où l'intégration ; si ce que l'on veut affirmer est que la
route ne tronque pas cette liste, le test remonte au niveau API. Le niveau se lit dans
le code et dans ce qu'on affirme, pas dans l'intitulé du scénario.

**Le scénario 6 admet une variante d'intégration** si le test ouvre deux fois
l'application sur une base fichier. Il reste système dès que le redémarrage passe par
le serveur lancé et sa configuration réelle.

Aucun des six ne demande un test de bout en bout, et c'est le résultat intéressant de
l'exercice. Un parcours complet se réserve à ce que seul un parcours complet peut
montrer : l'assemblage. Les règles, elles, se prouvent plus bas.

</details>

---

[← Chapitre précédent](02-scenarios-cas-limites.md) · [Sommaire](Readme.md) · [Chapitre suivant →](04-pytest.md)
