[← Chapitre précédent](07-tests-integration.md) · [Sommaire](Readme.md) · [Chapitre suivant →](09-couverture.md)

# 08 - Tests d'API et vérification des contrats

## Objectifs

Le chapitre précédent a branché les tests sur une base isolée. Ils prouvent ce que la base contient, pas ce qu'un client a le droit d'attendre : un champ renommé dans un corps de réponse, un en-tête `Location` oublié, un conflit de réservation qui sort en `400` ne font rougir aucune suite qui n'interroge que des lignes. Ce chapitre change de lunette, et l'API (interface de programmation d'application) n'est plus lue par celui qui l'a écrite mais par un client qui ne connaît que son contrat.

À l'issue de ce chapitre, vous serez capable de :
- écrire un test de route comme un test de contrat, du point de vue du client ;
- affirmer un code de statut, un en-tête et la forme d'un corps, dans un ordre qui rend l'échec lisible ;
- distinguer le refus de validation du refus métier, et dire de quoi chacun dépend ;
- éprouver une collection lue en plusieurs fois, et l'effet d'une écriture répétée ;
- refuser proprement la réponse malformée d'un service tiers.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. Tester une route comme un contrat](#08-i-tester-une-route-comme-un-contrat)
- [II. Codes, en-têtes et corps](#08-ii-codes-en-têtes-et-corps)
- [III. Schémas de succès et d'erreur](#08-iii-schémas-de-succès-et-derreur)
- [IV. Pagination, filtres et idempotence](#08-iv-pagination-filtres-et-idempotence)
- [V. Le contrat d'une réponse tierce](#08-v-le-contrat-dune-réponse-tierce)
- [Exercices](#08-exercices)

<a id="08-i-tester-une-route-comme-un-contrat"></a>

## I. Tester une route comme un contrat

Une route est une promesse publique, fixée en quelques lignes : une méthode, un chemin, un corps, un succès, des refus. Un test de contrat relit cette promesse depuis l'extérieur, sans rien savoir de la façon dont elle est tenue.

### A. Ce qu'un client peut attendre

Le socle tient en deux ressources. Une salle porte un nom et une capacité. Une réservation porte la salle, l'horodatage de début, celui de fin, un demandeur et un effectif. Il n'y a pas de créneau intermédiaire : une réservation occupe directement une plage dans une salle.

| Méthode | Chemin | Corps envoyé | Succès | Refus |
| --- | --- | --- | --- | --- |
| `GET` | `/salles` | aucun | 200 | |
| `POST` | `/salles` | `nom`, `capacite` | 201 + `Location` | 422 |
| `GET` | `/salles/{salle_id}/reservations` | aucun | 200 | 404 |
| `POST` | `/reservations` | `salle_id`, `debut`, `fin`, `demandeur`, `effectif` | 201 + `Location` | 404, 409, 422 |
| `GET` | `/reservations/{reservation_id}` | aucun | 200 | 404 |
| `DELETE` | `/reservations/{reservation_id}` | aucun | 204 | 404, 409 |

| Tient au contrat | Change sans prévenir |
| --- | --- |
| la méthode et le chemin exacts | le nom de la fonction de route |
| le code de statut et sa famille | l'ordre des clauses dans le code |
| l'en-tête `Location` sur un 201 | l'identifiant attribué à la ressource |
| le jeu de champs et le type de chacun | la formulation des messages |
| le code métier d'un refus | l'ordre des lignes d'une collection |

Un test de contrat affirme la colonne de gauche. Il touche à celle de droite par commodité, pour retrouver une ressource qu'il vient de créer, mais il ne l'affirme jamais : une assertion sur l'ordre d'une liste, sans tri promis, casse au premier changement d'index de la base.

### B. Un changement de schéma doit faire échouer la suite

Voici le test qu'une suite écrite au fil des chapitres précédents laisse volontiers, et il est vert. `CHARGE` est la constante du module de test, et `salle` la fixture du chapitre 05.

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

Renommez `debut` en `debut_le` dans le modèle de réponse : ce test reste vert, il n'a jamais lu le corps. Le client, lui, reçoit un document dont un champ a changé de nom, et son code lève une erreur au premier accès.

La correction tient en une ligne, et c'est la plus rentable du chapitre : affirmer l'ensemble des clés.

```python
def test_reservation_creee_rend_son_contrat(client, salle):
    reponse = client.post("/reservations", json={**CHARGE, "salle_id": salle["id"]})

    assert reponse.status_code == 201
    corps = reponse.json()
    assert set(corps) == {"id", "salle_id", "debut", "fin", "demandeur", "effectif"}
    assert reponse.headers["Location"].endswith(f"/reservations/{corps['id']}")
```

L'égalité d'ensembles est volontairement stricte : elle attrape le renommage, la disparition d'un champ et l'apparition d'un champ que le contrat ne nomme pas. Une colonne interne recopiée dans la réponse fait échouer le test, et c'est le service attendu. Un contrat qui s'élargit est une décision, et une décision se prend en modifiant l'assertion.

<a id="08-ii-codes-en-têtes-et-corps"></a>

## II. Codes, en-têtes et corps

Un test de contrat se lit dans l'ordre du contrat : le statut, puis les en-têtes, puis la forme du corps, puis les valeurs. Cet ordre n'est pas une manie : la première assertion qui tombe nomme la couche fautive, et l'échec se corrige sans enquête.

### A. 200, 201, 204 : le corps qu'on a le droit d'envoyer

Un `200` rend la ressource lue ou la collection demandée. Un `201` rend la ressource créée, `id` compris, et porte l'en-tête `Location`, l'adresse de ce qui vient d'être créé. Un `204` ne rend aucun corps.

```python
def test_annulation_rend_204_sans_corps(client, salle):
    creation = client.post("/reservations", json={**CHARGE, "salle_id": salle["id"]})
    assert creation.status_code == 201

    reponse = client.delete(f"/reservations/{creation.json()['id']}")

    assert reponse.status_code == 204
    assert reponse.content == b""
```

`reponse.content` est la réponse brute, en octets. Un `204` qui porterait un corps par confort de développement échoue ici, et c'est ce qu'on veut. Le corollaire pratique : ne jamais appeler `.json()` sur la réponse d'un `204`, la bibliothèque lève une erreur de décodage dont le message parle de JSON alors que le défaut est dans le test.

L'en-tête du `201` s'affirme par la fin de l'adresse, comme au test de la section I.B : ce qui est promis, c'est l'adresse de la ressource créée et l'identifiant qu'elle porte. Le préfixe de montage est une décision d'exploitation, prise une fois pour le parcours, et un test qui la fige interdit de déplacer l'API sous un préfixe.

### B. 404, 409, 422 : ce que le refus doit dire

Trois refus, trois décisions. Un client qui ne les distingue pas ne peut pas se comporter correctement : réessayer sur un `422` est inutile, abandonner sur un `409` est une faute.

- `404` : la ressource désignée n'existe pas. Votre code a cherché et n'a pas trouvé.
- `409` : la requête est bien formée, c'est l'état du serveur qui s'y oppose. La salle est prise sur cette plage, l'effectif dépasse sa capacité, l'annulation arrive trop tard. Le corps porte un code métier stable : `salle_indisponible`, `capacite_depassee`, `annulation_tardive`.
- `422` : la requête ne respecte pas le contrat de forme. Elle est refusée avant d'atteindre votre code, et aucun état n'a été consulté.

La distinction qui compte pour un test est celle du `422` et du `409`. Le premier ne dépend d'aucune donnée : on l'éprouve sans qu'aucune salle n'existe. Le second dépend de l'état : il faut avoir créé la salle puis l'avoir réservée sur la plage visée. Un test de `409` qui ne construit pas cet état mesure autre chose que ce qu'il annonce.

Sur le corps d'un refus, une règle cinglante : le statut et le code métier, jamais la structure. Elle ne vaut que pour le refus : sur un `201`, c'est l'ensemble des clés qui s'affirme, comme la section I.B l'a montré.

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

Le code métier se lit sous la clé `code` de l'enveloppe d'erreur du socle, et le message s'affirme comme non vide : il informe, il n'est pas promis mot pour mot. Un programme branche sur `code`, personne ne branche sur une phrase. Le `404` échappe à la règle faute de code à porter : on s'y arrête au statut.

![Les trois familles de codes HTTP 2xx, 4xx et 5xx, ce que chacune rend, le corps attendu et l'assertion qui va avec](assets/codes-et-corps.svg)

<a id="08-iii-schémas-de-succès-et-derreur"></a>

## III. Schémas de succès et d'erreur

Affirmer un corps, c'est choisir ce qu'on épingle. Trop peu, et le test ne voit rien passer, comme la section I.B l'a montré. Trop, et il casse à chaque reformulation, ce qui finit par le faire désactiver.

### A. Affirmer les champs, pas les phrases

Un message d'erreur contient un identifiant, une date mise en forme, une majuscule et un point. Rien de tout cela n'est promis, et tout cela changera : un test qui l'épingle mot pour mot interdit la correction d'une faute de frappe.

| On affirme | Parce que | On n'affirme pas |
| --- | --- | --- |
| le code de statut | il est au contrat | |
| le code métier d'un `409` | un programme branche dessus, il est stable | la phrase du message |
| la présence et le type de chaque champ | le client les lit | la valeur d'un identifiant |
| le nombre de lignes d'une collection | il est vérifiable | l'ordre de ces lignes, sans tri au contrat |

Quand le message doit vraiment informer, c'est la présence de l'information qu'on teste, jamais sa tournure : pour un dépassement de capacité, le message nomme la capacité de la salle et l'effectif demandé, et ce sont ces deux nombres qu'on cherche dans le texte.

### B. Le corps d'erreur de FastAPI : `detail` et `loc`

Avant tout gestionnaire, une erreur de validation sort de FastAPI sous cette forme. Le corps est du JSON (JavaScript Object Notation).

```json
{"detail": [{"type": "greater_than_equal", "loc": ["body", "effectif"],
             "msg": "Input should be greater than or equal to 1", "input": 0}]}
```

`loc` est le chemin de l'erreur, écrit pour un programme : le premier segment dit d'où vient la valeur (`body`, `query` ou `path`), les suivants nomment le champ, et un indice apparaît dans une liste. `msg` est une phrase pour un humain, produite par la bibliothèque de validation, et qui change d'une version à l'autre : on ne l'affirme jamais.

Le socle ramène ce corps à son enveloppe d'erreur : les deux clés `code` et `message`, plus `details` pour une validation, où `champ` reprend le chemin de `loc` sans son premier segment.

```json
{"code": "validation",
 "message": "Le corps de la requête ne respecte pas le contrat.",
 "details": [{"champ": "effectif", "message": "Input should be greater than or equal to 1"}]}
```

Le nom du champ fautif vit dans `champ`, et c'est la seule chose qu'affirme un test de refus de forme. Il le cherche dans le texte de la réponse plutôt que dans une clé, et c'est un choix : il porte sur le nom du champ, jamais sur la place que `details` lui donne. Une assertion écrite `details[0]["champ"]` suppose une erreur unique, alors qu'un corps vide en produit une par champ manquant.

```python
def test_effectif_nul_signale_le_champ(client):
    reponse = client.post("/reservations", json={**CHARGE, "effectif": 0})

    assert reponse.status_code == 422
    assert "effectif" in reponse.text
```

Deux pièges coûtent chacun une heure. L'indexation d'abord : `details[0]` suppose une seule erreur, alors qu'un corps vide en produit une par champ manquant, dans un ordre que rien ne garantit. Le statut ensuite : un refus de validation n'est pas un `400`. Le `422` dit que la requête est comprise et refusée ; exiger le `400` revient à réécrire le contrat au lieu de le vérifier.

<a id="08-iv-pagination-filtres-et-idempotence"></a>

## IV. Pagination, filtres et idempotence

Une collection et une écriture répétée portent des propriétés qu'aucune assertion sur un seul élément ne couvre. Le contrat de ce module n'a ni pagination ni filtre, il n'annonce que des collections entières : les propriétés s'apprennent quand même, parce qu'une pagination arrive toujours et qu'une pagination fausse ne se voit pas.

### A. Limites, décalages, tri

Une lecture découpée en tranches doit tenir quatre propriétés, et chacune attrape un défaut différent.

1. aucune ligne ne manque : l'union des tranches couvre la collection entière ;
2. aucune ligne n'apparaît deux fois : les tranches sont disjointes ;
3. le total annoncé correspond au nombre de lignes servies ;
4. l'ordre ne dépend pas de la tranche demandée : une ligne ne change pas de rang entre deux appels.

La première casse en silence, puisqu'une page manquante rend une liste plus courte sans que personne remarque la disparition. La deuxième produit des doublons d'affichage, visibles à l'oeil. La quatrième ne se vérifie pas en une passe, il faut comparer deux lectures identiques.

Le contrat offre un découpage sans paramètre de page : les réservations d'une salle. C'est une partition de la collection par son parent, et elle se teste avec les mêmes assertions, le parent tenant la place du décalage. Les écrire séparément plutôt qu'en une seule égalité est un choix de diagnostic : le jour où l'une tombe, son message dit s'il manque une ligne ou s'il y en a une de trop.

### B. Deux fois la même écriture

Un client qui n'a pas reçu de réponse renvoie sa requête : l'API doit s'en accommoder sans créer deux ressources.

Le contrat tranche pour la réservation. Une salle ne porte qu'une réservation par plage horaire, et une demande qui chevauche une réservation existante rend `409` avec le code `salle_indisponible`. La même requête envoyée deux fois ne produit donc pas deux lignes, et le test affirme trois choses : les deux statuts, le code métier, le compte final.

```python
def test_deux_fois_la_meme_reservation_n_en_cree_qu_une(client, salle):
    charge = {
        "salle_id": salle["id"],
        "debut": "2027-01-11T09:00:00+01:00",
        "fin": "2027-01-11T11:00:00+01:00",
        "demandeur": "Groupe A",
        "effectif": 6,
    }

    premiere = client.post("/reservations", json=charge)
    seconde = client.post("/reservations", json=charge)

    assert premiere.status_code == 201
    assert seconde.status_code == 409
    corps = seconde.json()
    assert corps["code"] == "salle_indisponible"
    assert corps["message"]

    liste = client.get(f"/salles/{salle['id']}/reservations").json()
    assert len(liste) == 1
    assert liste[0]["id"] == premiere.json()["id"]
```

L'annulation suit la même logique avec un autre code : le premier `DELETE` rend `204`, le second rend `404`, car ce n'est pas une écriture répétée mais une adresse qui ne mène nulle part. Un client qui réessaie son annulation doit traiter ce `404` comme un succès, et c'est au contrat de le lui dire.

Reste le corollaire qu'on oublie : une réservation annulée libère sa plage. Après le `DELETE`, la même demande repart en `201`. Un code qui marque une plage comme prise sans jamais la rendre passe toutes les vérifications de refus et échoue sur celle-là.

> ⚠️ Un test daté périme. Le refus d'annulation tardive compare la date du début à l'horloge de la machine : un test qui fixe le 11 janvier 2027 est vert jusqu'à cette date, puis devient faux sans qu'une ligne ait changé. Placez vos plages à une année d'avance, en sachant que ce report n'est pas une solution. Une horloge injectée rendrait le test indépendant du jour de l'exécution ; elle n'est pas au contrat de ce module, et c'est une dette nommée plutôt qu'un détail caché.

<a id="08-v-le-contrat-dune-réponse-tierce"></a>

## V. Le contrat d'une réponse tierce

Tout ce qui précède regarde l'API depuis un client. Ce dernier moment retourne la lunette : l'API devient cliente d'un autre service, et la réponse qu'elle reçoit n'est pas plus fiable que celle qu'elle rend.

Le socle de ce module ne sort pas sur le réseau, mais la frontière existe dès qu'une route dépend d'un service de disponibilité, d'un envoi de courriel ou d'un référentiel externe. Le principe tient en une phrase : une réponse tierce est une donnée non fiable, et elle se valide à l'entrée comme un corps de requête.

```python
from app.erreurs import ErreurMetier


class ServiceIndisponible(ErreurMetier):
    """Le service tiers a repondu, mais pas selon son contrat."""

    statut = 502
    code = "service_indisponible"
```

Un modèle de lecture déclare les quatre champs attendus, et la validation tient en un appel, `DisponibiliteSalle.model_validate(charge)`, qui lève une erreur dès que la forme ne convient pas. L'exercice 17 en écrit l'adaptateur complet et ses tests.

Trois décisions se lisent dans ce dispositif. Le `502` plutôt qu'un `500` est une convention de ce parcours, pas une règle : la RFC 9110 (le document de normalisation de l'Internet Engineering Task Force, l'IETF) réserve `502` à une passerelle qui reçoit d'un amont une réponse inutilisable, et ce service est ici appelé en direct. La convention garde deux usages, elle sépare dans les journaux un amont fautif d'un défaut de votre code, et elle annonce au client qu'un nouvel essai a un sens ; un autre projet prendrait `500`, ou `503` pour dire que le service est momentanément indisponible. L'exception passe ensuite par la classe de base `ErreurMetier`, celle du chapitre 07 importée depuis `app.erreurs`, si bien que le gestionnaire enregistré une fois rend le corps d'erreur sans que ce service sache rien du transport. Et le message nomme les champs manquants, ce qui distingue un refus exploitable d'un refus décoratif.

Le test, lui, porte sur l'adaptateur et non sur une route, puisque aucune route du contrat ne l'appelle : on vérifie le contrat qu'on a écrit à l'endroit où il est écrit, plutôt que d'inventer une route pour avoir un client à interroger.

> ℹ️ Une seule enveloppe. Tout refus du socle sort sous la forme `{code, message}`, et un refus de validation y ajoute `details`. Un test de refus affirme donc le statut, le `code` métier et un message non vide, sans crainte d'une prochaine retouche : le code est le contrat, le message est libre. L'absence est la seule exception, elle garde `detail` seul, et c'est pourquoi le `404` se vérifie par son statut.

<a id="08-exercices"></a>

## Exercices

### Exercice 15 - Les quatre codes de la route de réservation

Écrivez, dans `tests/test_api_reservations.py`, quatre tests des routes de réservation, en prenant la fixture `client` du chapitre précédent.

1. `POST /reservations` sur une salle libre rend `201`, un corps dont l'ensemble des clés est exactement `id`, `salle_id`, `debut`, `fin`, `demandeur`, `effectif`, et un en-tête `Location` qui finit par `/reservations/` suivi de l'identifiant rendu.
2. `POST /reservations` sur une salle inconnue rend `404`.
3. `POST /reservations` deux fois sur des plages qui se chevauchent rend `201` puis `409`, le corps portant `salle_indisponible`.
4. `POST /reservations` avec un effectif nul rend `422`, et le corps nomme le champ `effectif`.

Les quatre tests sont indépendants : chacun construit la salle dont il a besoin, et aucun ne dépend de l'ordre d'exécution.

<details>
<summary>Corrigé - Exercice 15</summary>

```python
# tests/test_api_reservations.py
"""Tests de contrat des routes de reservation."""


def _salle(client, nom="Atelier", capacite=8):
    """Cree une salle et rend son identifiant."""
    reponse = client.post("/salles", json={"nom": nom, "capacite": capacite})
    assert reponse.status_code == 201
    return reponse.json()["id"]


def _reservation(client, salle_id, debut, fin, effectif=6):
    """Envoie une demande de reservation et rend la reponse."""
    return client.post(
        "/reservations",
        json={"salle_id": salle_id, "debut": debut, "fin": fin,
              "demandeur": "Groupe A", "effectif": effectif},
    )


def test_creation_rend_201_son_contrat_et_son_adresse(client):
    salle_id = _salle(client)

    reponse = _reservation(
        client, salle_id, "2027-01-11T09:00:00+01:00", "2027-01-11T11:00:00+01:00"
    )

    assert reponse.status_code == 201
    corps = reponse.json()
    assert set(corps) == {"id", "salle_id", "debut", "fin", "demandeur", "effectif"}
    assert corps["salle_id"] == salle_id
    assert reponse.headers["Location"].endswith(f"/reservations/{corps['id']}")


def test_salle_inconnue_rend_404(client):
    reponse = _reservation(
        client, 999, "2027-01-11T09:00:00+01:00", "2027-01-11T11:00:00+01:00"
    )

    assert reponse.status_code == 404


def test_plages_qui_se_chevauchent_rendent_409(client):
    salle_id = _salle(client)
    assert _reservation(
        client, salle_id, "2027-01-11T09:00:00+01:00", "2027-01-11T11:00:00+01:00"
    ).status_code == 201

    reponse = _reservation(
        client, salle_id, "2027-01-11T10:00:00+01:00", "2027-01-11T12:00:00+01:00"
    )

    assert reponse.status_code == 409
    corps = reponse.json()
    assert corps["code"] == "salle_indisponible"
    assert corps["message"]


def test_effectif_nul_rend_422_sur_le_champ(client):
    reponse = _reservation(
        client, 1, "2027-01-11T09:00:00+01:00", "2027-01-11T11:00:00+01:00", effectif=0
    )

    assert reponse.status_code == 422
    assert "effectif" in reponse.text
```

Trois points de méthode. Les appels d'appui affirment eux-mêmes le `201` de la salle, sans quoi une préparation ratée produirait un `404` sur le test suivant et l'échec désignerait la mauvaise ligne. Le test du `422` envoie `salle_id: 1` sans qu'aucune salle n'existe, et c'est volontaire : le refus de validation sort avant votre code, donc l'état du serveur n'a aucune importance, et créer la salle d'abord vérifierait la même chose pour deux appels de plus. Le test du `409` construit son état, une réservation posée puis une seconde qui la chevauche : sa plage commence avant la fin de la première, c'est là que le conflit naît, et c'est cette plage-là qu'un code naïf laisse passer. Enfin, le corps n'est affirmé que là où le contrat le promet : l'ensemble des clés sur un `201`, le code métier et un message non vide sur un `409`, le nom du champ sur un `422` (cherché dans le texte, par choix), et rien du tout sur un `404`.

</details>

### Exercice 16 - Une collection lue en tranches, sans doublon et sans trou

Le contrat n'a pas de pagination. Le découpage que les routes offrent est la partition des réservations par leur salle : `GET /salles/{salle_id}/reservations`.

Écrivez, dans `tests/test_api_collections.py`, un test qui crée deux salles puis trois réservations de plages disjointes, réparties deux et une, lit les réservations de chaque salle, vérifie qu'aucune n'apparaît dans les deux tranches, et que l'union des tranches est exactement l'ensemble des réservations créées. Ajoutez sous le test ce qui changerait si la route acceptait une limite et un décalage, et dites ce qui ne changerait pas.

<details>
<summary>Corrigé - Exercice 16</summary>

```python
# tests/test_api_collections.py
"""Proprietes d'une collection lue en plusieurs tranches."""


def _salle(client, nom):
    reponse = client.post("/salles", json={"nom": nom, "capacite": 8})
    assert reponse.status_code == 201
    return reponse.json()["id"]


def _reserver(client, salle_id, debut, fin):
    reponse = client.post(
        "/reservations",
        json={"salle_id": salle_id, "debut": debut, "fin": fin,
              "demandeur": "Groupe A", "effectif": 6},
    )
    assert reponse.status_code == 201
    return reponse.json()["id"]


def test_les_tranches_par_salle_ne_perdent_ni_ne_dupliquent_rien(client):
    atelier = _salle(client, "Atelier")
    grande = _salle(client, "Grande salle")

    crees = {
        _reserver(client, atelier, "2027-01-11T09:00:00+01:00", "2027-01-11T11:00:00+01:00"),
        _reserver(client, atelier, "2027-01-11T14:00:00+01:00", "2027-01-11T16:00:00+01:00"),
        _reserver(client, grande, "2027-01-12T09:00:00+01:00", "2027-01-12T11:00:00+01:00"),
    }

    tranches = {}
    for salle_id in (atelier, grande):
        reponse = client.get(f"/salles/{salle_id}/reservations")
        assert reponse.status_code == 200
        tranches[salle_id] = [reservation["id"] for reservation in reponse.json()]

    assert [len(tranches[salle_id]) for salle_id in (atelier, grande)] == [2, 1]

    lues = [identifiant for identifiants in tranches.values() for identifiant in identifiants]
    assert len(lues) == len(set(lues))
    assert set(lues) == crees
```

Ce qui changerait avec une limite et un décalage tient dans la boucle seule, qui deviendrait une boucle de pages par salle :

```python
page = client.get(f"/salles/{salle_id}/reservations?limite=2&decalage={decalage}")
```

Ce qui ne changerait pas : les deux assertions de fin, qui portent la propriété et non la route.

Le test n'affirme aucun ordre, le contrat n'en promettant aucun, et une assertion sur la suite des identifiants casserait au premier changement d'index de la base. Il n'affirme pas non plus de total, faute de champ qui l'annonce : une fois ce champ ajouté au contrat, la troisième propriété de la section IV.A mériterait sa propre assertion.

</details>

### Exercice 17 - Refuser une réponse tierce malformée

Un service de disponibilités rend, quand tout va bien, un document de quatre champs : `salle_id`, `debut`, `fin`, `libre`. Il rend parfois autre chose : un champ manquant quand sa base est en maintenance, une valeur nulle quand il n'a pas trouvé la salle.

1. Écrivez un adaptateur `lire_disponibilite(charge: dict) -> DisponibiliteSalle` qui valide la charge reçue et refuse par une exception métier dédiée, de code `service_indisponible` et de statut `502`, dont le message nomme les champs fautifs.
2. Écrivez les deux tests de `tests/test_disponibilites.py` : une charge complète est acceptée, une charge tronquée est refusée en `502`.
3. Dans le test de refus, affirmez le statut, le code métier et le nom du champ manquant. N'affirmez pas la phrase entière, et dites en une ligne pourquoi.

<details>
<summary>Corrigé - Exercice 17</summary>

```python
# app/services/disponibilites.py
"""Lecture d'une reponse de service tiers, ramenee au contrat local."""

from pydantic import BaseModel, ValidationError

from app.erreurs import ErreurMetier


class ServiceIndisponible(ErreurMetier):
    """Le service tiers a repondu, mais pas selon son contrat."""

    statut = 502
    code = "service_indisponible"


class DisponibiliteSalle(BaseModel):
    """Forme attendue de la reponse d'un service de disponibilites."""

    salle_id: int
    debut: str
    fin: str
    libre: bool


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

```python
# tests/test_disponibilites.py
"""Tests du contrat d'une reponse tierce."""

import pytest

from app.services.disponibilites import ServiceIndisponible, lire_disponibilite

CHARGE_COMPLETE = {"salle_id": 1, "debut": "2027-01-11T09:00:00+01:00",
                   "fin": "2027-01-11T11:00:00+01:00", "libre": True}
CHARGE_TRONQUEE = {"salle_id": 1, "debut": "2027-01-11T09:00:00+01:00"}


def test_charge_complete_est_acceptee():
    disponibilite = lire_disponibilite(CHARGE_COMPLETE)

    assert disponibilite.salle_id == 1
    assert disponibilite.libre is True


def test_charge_tronquee_est_refusee_en_502():
    with pytest.raises(ServiceIndisponible) as refus:
        lire_disponibilite(CHARGE_TRONQUEE)

    assert refus.value.statut == 502
    assert refus.value.code == "service_indisponible"
    assert "fin" in refus.value.message
```

La phrase entière n'est pas affirmée parce qu'elle n'est pas promise : le message sert au diagnostic, et le jour où il sera mieux tourné, le test ne doit pas s'y opposer. Ce sur quoi un programme ou un humain peut compter, c'est le statut, le code métier et le nom du champ refusé ; le nom `fin` est stable, il vient du modèle.

Ces tests n'utilisent pas la fixture `client` et ne touchent aucune base : un test qui n'a besoin de rien est un test qui ne cassera pas pour une raison extérieure. Et `pytest.raises` sert deux fois, de garde et de lecture, puisque `refus.value` rend l'exception attrapée, dont les attributs sont ceux que le gestionnaire lira pour composer la réponse.

</details>

---

[← Chapitre précédent](07-tests-integration.md) · [Sommaire](Readme.md) · [Chapitre suivant →](09-couverture.md)
