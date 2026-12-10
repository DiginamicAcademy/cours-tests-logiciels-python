[← Chapitre précédent](06-doublures.md) · [Sommaire](Readme.md) · [Chapitre suivant →](08-tests-api.md)

# 07 - Tests d'intégration et base de test

## Objectifs

Une doublure remplace une dépendance et le test continue de passer, avec la limite qui allait
avec : elle ne connaît ni le langage SQL (Structured Query Language), ni une contrainte de
table, ni une session fermée trop tôt. Ce chapitre branche les tests sur une vraie base.

À l'issue de ce chapitre, vous serez capable de :

- situer la frontière entre un test unitaire et un test d'intégration sur une fonction qui
  interroge la base ;
- choisir entre une base SQLite en mémoire et un fichier SQLite selon la preuve attendue ;
- brancher une session sur une base de test par `dependency_overrides`, puis retirer le
  remplacement ;
- garantir qu'aucun test ne dépend de l'ordre d'exécution ;
- énoncer ce qu'une base en mémoire ne prouve pas, et où l'écrire.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. Ce qu'une intégration vérifie](#07-i-ce-quune-intégration-vérifie)
- [II. Base jetable et isolation](#07-ii-base-jetable-et-isolation)
- [III. Session et dépendances FastAPI](#07-iii-session-et-dépendances-fastapi)
- [IV. Données de référence et nettoyage](#07-iv-données-de-référence-et-nettoyage)
- [V. Rapidité et fidélité du moteur de test](#07-v-rapidité-et-fidélité-du-moteur-de-test)
- [Exercices](#07-exercices)

<a id="07-i-ce-quune-intégration-vérifie"></a>

## I. Ce qu'une intégration vérifie

Une fonction qui interroge la base ne se teste pas comme une fonction qui calcule. Entre les
deux, il y a une frontière que l'on peut placer au mauvais endroit.

### A. Unitaire ou intégration : la frontière

Le socle porte un module de requêtes, `app/services/reservations.py`, qui ne connaît ni
HTTP (HyperText Transfer Protocol) ni FastAPI :

```python
# app/services/reservations.py - extrait
def reservations_de_la_salle(session: Session, salle_id: int) -> list[Reservation]:
    """Rend les réservations d'une salle, de la première à la dernière."""
    requete = select(Reservation).where(Reservation.salle_id == salle_id)
    return list(session.exec(requete.order_by(Reservation.debut)).all())
```

La signature porte le choix : la session arrive en paramètre, et c'est elle qui décide du
niveau du test, pas le dossier où le fichier se trouve. Un objet qui imite `exec` donne un
test unitaire : la requête est construite, aucune table n'est touchée. Une vraie session donne
une intégration : la requête part, la base répond, la contrainte s'applique.

La frontière tient donc en une question : qu'est-ce que je laisse réel ? Le test reste
unitaire quand tout ce qu'il traverse est du Python remplaçable par une doublure correcte. Il
devient une intégration dès que la propriété vérifiée n'existe que dans l'autre système : un
tri que fait la base, une contrainte de table, une transaction. Une route, elle, ajoute la
validation du corps et le code de statut, et se vérifie du point de vue du client.

### B. Ce que le test unitaire laisse intact

**1. La requête elle-même.** Un `where` sur la mauvaise colonne, un `order_by` sur `id` au
lieu de `debut` : la doublure rend la liste qu'on lui a préparée, et le test passe.

**2. La contrainte de table.** Le socle interdit deux réservations au même horaire dans la
même salle, par un `UniqueConstraint("salle_id", "debut")` déclaré dans les `__table_args__`
du modèle. Deux lignes identiques, et c'est la base qui refuse : un test unitaire ne peut pas
l'observer. Cette contrainte attrape le doublon exact, pas le chevauchement d'une minute,
qu'aucune unicité n'exprime : ce refus-là reste au code, et se vérifie sur la route.

**3. Le cycle de vie de la session.** Un `commit` oublié laisse la donnée en suspens, et le
`with` qui ferme la session annule la transaction.

**4. La correspondance entre la classe et la table.** `Field(max_length=60)` sur le nom d'une
salle borne la valeur à l'entrée de l'API, mais SQLite ne refuse pas un texte plus long écrit
directement en base.

<a id="07-ii-base-jetable-et-isolation"></a>

## II. Base jetable et isolation

Une base de test n'est pas une base de développement en plus petit : c'est une base que l'on
jette. Sa forme se choisit selon ce que le test doit prouver, et sa durée de vie décide de ce
qu'un test hérite du précédent.

### A. SQLite en mémoire, fichier SQLite : deux usages

La question posée comme un partage entre unitaire et intégration n'a pas de bonne réponse :
le service et la route sont deux tests d'intégration, et tous deux tournent sur une base en
mémoire. Le partage porte sur ce que la base doit permettre.

| Adresse | Ce qu'elle permet | Ce qu'elle coûte |
| --- | --- | --- |
| `sqlite://` avec `StaticPool` | la quasi-totalité de la suite : service, routes, contraintes | une seule connexion partagée, donc rien à observer de l'extérieur |
| `sqlite:///./test.db` | une seconde connexion indépendante, un état qui survit à la fermeture, un examen après échec, le schéma créé par `python -m app.db.init` | un fichier à supprimer et à ignorer dans Git |

`StaticPool` garde une connexion unique pour tous les usages ; sans lui, une base en mémoire
ouverte par une autre connexion serait une base neuve, donc vide. La règle qui rend la suite
lisible : la mémoire par défaut, le fichier en exception motivée.

### B. Une transaction par test, ou une remise à zéro

La remise à zéro reconstruit le schéma avant chaque test :

```python
SQLModel.metadata.drop_all(MOTEUR_TEST)
SQLModel.metadata.create_all(MOTEUR_TEST)
```

C'est la stratégie du module précédent, et la plus simple à défendre : elle ne suppose rien du
code traversé, et elle efface aussi bien les lignes que les identifiants.

La transaction par test ouvre une connexion, la met en transaction et y rattache la session par
`Session(bind=connexion)`. Elle est plus rapide, mais sa condition est stricte, et elle ne se
lit pas comme une fermeture qui annule tout : avec la valeur par défaut de
`join_transaction_mode`, la session rejoint la transaction de la connexion sans ouvrir la sienne
et sans poser de point de sauvegarde. Un `session.commit()` dans une route achève donc la
session sans rien valider de la connexion, et un `session.close()` ne touche pas la transaction
extérieure. C'est le nettoyage qui doit l'annuler par un `rollback` explicite, puis fermer la
connexion : sinon la transaction reste ouverte, et le test suivant lit les lignes du précédent.
Supporter de vraies validations intermédiaires demande l'inverse, une session qui pose son
propre point de sauvegarde (`join_transaction_mode="create_savepoint"`), hors du programme de ce
cours.

Une seule stratégie pour toute la suite : deux familles qui cohabitent se contredisent.

<a id="07-iii-session-et-dépendances-fastapi"></a>

## III. Session et dépendances FastAPI

Une route ne voit pas la base : elle voit une session qu'une dépendance lui a passée.
Remplacer cette dépendance suffit donc à changer la base.

![Le trajet en boucle d'un test d'intégration : requête, dépendance remplacée, session, transaction, retour à l'état initial](assets/cycle-session-test.svg)

### A. `get_session` et le cycle de vie d'une session

```python
# app/db/session.py - extrait
def get_session() -> Iterator[Session]:
    """Ouvre une session pour la durée d'une requête, et la ferme ensuite."""
    with Session(moteur) as session:
        yield session
```

FastAPI appelle cette fonction à chaque requête, s'arrête au `yield`, passe la session à la
route, puis reprend une fois la réponse construite. Le `with` ferme alors la session, même
quand la route a levé une exception, et une transaction non validée est annulée.

Trois conséquences comptent. Une session par requête, jamais une session partagée par
l'application : deux requêtes simultanées verraient sinon les mêmes objets. La dépendance ne
valide rien, le `commit` appartenant au code qui écrit. Et le moteur est créé avec
`check_same_thread=False`, parce que FastAPI peut exécuter la dépendance et la route dans deux
fils différents du même processus, ce que SQLite refuse par défaut.

### B. `dependency_overrides` et son nettoyage

`app.dependency_overrides` est un dictionnaire posé sur l'objet application : la clé est la
dépendance d'origine, la valeur est celle qui la remplace. Le `conftest.py` de la suite porte
les deux fixtures qui en découlent :

```python
# tests/conftest.py
"""Fixtures communes à la suite de tests.

La base de test est une base SQLite en mémoire, construite depuis les classes SQLModel.
Elle ne prouve rien sur le schéma réel, qui vient de app.db.init ; elle n'impose pas les
clés étrangères, faute de PRAGMA foreign_keys = ON ; elle ne connaît ni verrou, ni accès
concurrent, ni deux connexions indépendantes.
"""

from collections.abc import Iterator

import pytest
from fastapi.testclient import TestClient
from sqlalchemy.pool import StaticPool
from sqlmodel import Session, SQLModel, create_engine

import app.models  # noqa: F401 - charge les tables dans les métadonnées
from app.db.session import get_session
from app.main import app

MOTEUR_TEST = create_engine("sqlite://", connect_args={"check_same_thread": False},
                            poolclass=StaticPool)


@pytest.fixture
def session() -> Iterator[Session]:
    """Rend une session sur une base vide, refaite pour chaque test."""
    SQLModel.metadata.drop_all(MOTEUR_TEST)
    SQLModel.metadata.create_all(MOTEUR_TEST)
    with Session(MOTEUR_TEST) as session_de_test:
        yield session_de_test


@pytest.fixture
def client(session: Session) -> Iterator[TestClient]:
    """Rend un client dont les routes lisent la base de test."""

    def _session_de_test() -> Iterator[Session]:
        yield session

    app.dependency_overrides[get_session] = _session_de_test
    yield TestClient(app)
    app.dependency_overrides.clear()
```

La session du test et celle des routes sont la même, ce qui rend l'arrangement lisible : le
test écrit une salle, appelle la route, et lit le résultat sans se demander sur quelle base il
travaille. Une session neuve par requête se défend aussi, en obligeant le test à valider
lui-même ce qu'il prépare.

Cette forme remplace celle du chapitre 05, et le changement est délibéré : là-bas le moteur
s'appelait `MOTEUR` et `_session_de_test`, posée en remplacement de dépendance, ouvrait une
session par requête ; ici le moteur devient `MOTEUR_TEST`, la fixture `session` ouvre la
session et `client(session)` la partage avec la route. Deux formes à la fois dans une même
suite se contredisent : la seconde ne voit pas ce que la première a écrit, ou l'inverse. Le
nom du moteur change donc avec la stratégie, pour qu'aucun fichier ne puisse emprunter
l'ancienne sans le dire.

La ligne fragile de ce fichier est la dernière, `clear()`. Sans elle, le remplacement survit
au test : `app` est un objet unique, importé une fois par le processus, et le dictionnaire
reste chargé pour tous les fichiers exécutés ensuite. Un test qui construit `TestClient(app)`
sans poser son propre remplacement hérite alors de celui du précédent, et ne teste pas ce
qu'il croit tester.

> ⚠️ Le client et le démarrage. `TestClient(app)` seul n'exécute pas le `lifespan`. Écrit
> `with TestClient(app) as client`, il l'exécute, et si ce démarrage crée le schéma sur le
> moteur de production, les tests écrivent dans la base de développement.

<a id="07-iv-données-de-référence-et-nettoyage"></a>

## IV. Données de référence et nettoyage

Une campagne laisse derrière elle des lignes, des remplacements et parfois un fichier. Ce qui
doit exister avant le premier test et ce qui doit avoir disparu après le dernier se décident
ensemble.

### A. Ce qui doit exister avant le premier test

La question ne se pose que dans un cas : une table que les tests ne remplissent pas eux-mêmes,
comme un référentiel importé ou une grille tarifaire livrée avec l'application. Aucun test ne
sait la fabriquer sans recopier une donnée dont un autre système est propriétaire.

Le socle n'en a aucune : ses deux tables, `salle` et `reservation`, se remplissent par ses
propres routes. Une campagne qui peut tout fabriquer n'a pas de données de référence, elle a
des fabriques, et c'est plus solide, parce qu'une fabrique dit exactement ce dont le test a
besoin. La fabrique d'une salle valide la ligne puis la relit par `session.refresh` : après un
`commit`, SQLModel expire les attributs, et `refresh` les recharge explicitement.

Deux règles les gouvernent. Ne jamais écrire un identifiant en dur : la base les attribue, le
test les reçoit, et `salle_id=1` parce que "c'est la première" suppose un ordre
d'attribution que le premier fixture ajouté dément. Savoir qu'un compteur repart de zéro :
après `drop_all` puis `create_all`, la première ligne insérée reçoit de nouveau l'identifiant
1, si bien qu'un test qui compte sur l'identifiant 2 dépend du nombre exact de lignes posées
avant lui.

> ⚠️ Ce que les métadonnées contiennent. `drop_all` et `create_all` ne travaillent que sur les
> classes effectivement importées. Un `conftest.py` qui importe `Reservation` sans
> `app.models` crée la table `reservation` et laisse `salle` absente ; les erreurs qui suivent
> parlent de table manquante, jamais d'import oublié.

### B. Ce qui doit disparaître après le dernier

Quatre choses, dont aucune ne se nettoie par politesse : le remplacement de dépendance, retiré
par `clear()` au démontage ; la session, fermée par le `with`, ce qui annule ce qui n'a pas été
validé ; les lignes, sans importance sur une base en mémoire, mais sur fichier c'est le
fichier qu'on retire ; la base de développement, jamais ouverte.

Le contrôle qui attrape le premier point sans dépendre d'un ordre de fichiers est une fixture
`autouse`, courte, posée à côté des autres : elle affirme `app.dependency_overrides == {}`
avant et après chaque test du dossier, ce qui désigne le test fautif au lieu de faire échouer
trois tests plus loin un jour sur deux.

Le reste se vérifie à la fin de la campagne : `git status --short` ne montre rien de nouveau,
ce qui suppose `test.db` et `data/` dans `.gitignore`, et l'horodatage de `data/app.db` n'a pas
bougé.

<a id="07-v-rapidité-et-fidélité-du-moteur-de-test"></a>

## V. Rapidité et fidélité du moteur de test

Le moteur choisi décide de ce que la suite peut affirmer. Une base en mémoire va vite et ne
prouve pas tout ; le taire transforme une suite verte en certificat qu'elle n'a pas signé.

Cinq choses restent hors de sa portée. Le schéma réel : `create_all` construit les tables
depuis les classes, donc une migration oubliée ne se voit pas. Les clés étrangères : sans
`PRAGMA foreign_keys = ON`, une réservation pointant vers une salle absente passe sans erreur.
Le verrou et l'accès concurrent : une seule connexion, un seul fil, donc aucun scénario de
deux écritures simultanées. Le fichier : ni verrou, ni écriture sur disque, ni perte au
mauvais moment. Et le changement de moteur : le jour où l'application change de base, la suite
reste verte pendant que le SQL, lui, ne passe plus.

Où le dire : dans la chaîne de documentation du `conftest.py` montrée plus haut, que le
prochain lecteur ouvrira en premier. Cinq lignes suffisent, et elles changent la valeur d'une
suite verte : chacun sait ce qui a été vérifié, au lieu de croire que le schéma l'a été.

<a id="07-exercices"></a>

## Exercices

### Exercice 13 - Isoler la base d'un test de service

Reprenez la fonction `reservations_de_la_salle` du début du chapitre. Écrivez, dans
`tests/test_reservation_service.py`, un test qui prouve qu'elle ne rend que les réservations
d'une salle donnée, dans l'ordre de leur début.

La mise en place comporte deux salles, trois réservations sur la première à trois horaires
distincts insérées dans le désordre chronologique, et une quatrième sur la seconde salle.

Contraintes : le test n'écrit rien dans la base de développement ; il ne contient aucun
identifiant écrit en dur, les identifiants venant des objets créés par la base ; il passe deux
fois de suite, avec `python -m pytest tests/test_reservation_service.py` lancé depuis la
racine du projet.

<details>
<summary>Corrigé - Exercice 13</summary>

Le moteur, la fixture `session` et l'import de `app.models` sont ceux du `conftest.py` de la
section III. Le fichier ne porte donc que ce qui lui est propre :

```python
# tests/test_reservation_service.py
"""Tests d'intégration du dépôt des réservations."""

from datetime import datetime, timedelta, timezone

from sqlmodel import Session

from app.models.reservation import Reservation
from app.models.salle import Salle
from app.services.horloge import en_utc
from app.services.reservations import reservations_de_la_salle

DEBUT_DE_REFERENCE = datetime(2027, 1, 11, 9, 0, tzinfo=timezone.utc)


def _salle(session: Session, nom: str, capacite: int) -> Salle:
    """Pose une salle et rend son objet, identifiant compris."""
    salle = Salle(nom=nom, capacite=capacite)
    session.add(salle)
    session.commit()
    session.refresh(salle)
    return salle


def _reservation(salle_id: int, decalage: int, demandeur: str) -> Reservation:
    """Construit une réservation d'une heure, décalée de `decalage` heures."""
    debut = DEBUT_DE_REFERENCE + timedelta(hours=decalage)
    return Reservation(
        salle_id=salle_id, debut=debut, fin=debut + timedelta(hours=1),
        demandeur=demandeur, effectif=2,
    )


def test_reservations_de_la_salle_filtre_et_ordonne(session: Session) -> None:
    turing = _salle(session, "Salle Turing", 8)
    noether = _salle(session, "Salle Noether", 4)
    assert turing.id is not None
    assert noether.id is not None

    # Insertion volontairement dans le désordre : sans ORDER BY, la base rend
    # l'ordre d'insertion, et l'assertion sur les débuts échoue.
    session.add(_reservation(turing.id, 4, "Service communication"))
    session.add(_reservation(turing.id, 0, "Pôle formation"))
    session.add(_reservation(turing.id, 2, "Direction"))
    session.add(_reservation(noether.id, 1, "Atelier"))
    session.commit()

    resultat = reservations_de_la_salle(session, turing.id)

    assert [en_utc(reservation.debut) for reservation in resultat] == [
        en_utc(DEBUT_DE_REFERENCE),
        en_utc(DEBUT_DE_REFERENCE + timedelta(hours=2)),
        en_utc(DEBUT_DE_REFERENCE + timedelta(hours=4)),
    ]
    assert all(reservation.salle_id == turing.id for reservation in resultat)
```

`en_utc` ramène les deux côtés de la comparaison au même repère : la valeur relue ne porte
pas toujours son fuseau, selon la version du pilote, et le chapitre 06 en a donné le geste.
Sans lui, la liste des débuts se compare à des instants qui ne sont pas dans le même repère,
et l'assertion échoue sur une différence de forme alors que le code testé est juste.

**Ce que le test vérifie.** La liste des débuts attrape deux choses d'un coup : un `where`
manquant, puisque la réservation de l'autre salle tombe à une heure absente de la liste
attendue, et un `order_by` manquant ou fautif, puisque les lignes sont insérées dans l'ordre
inverse de celui qu'on affirme. La seconde assertion attrape un cas que la première ne verrait
pas : une réservation d'une autre salle portant justement l'un des trois horaires attendus.

**Ce qu'il ne vérifie pas.** Ni le code de statut, ni le corps JSON, ni la contrainte
d'unicité : ce sont d'autres tests, à un autre niveau.

**Pourquoi deux passages.** La contrainte `UniqueConstraint("salle_id", "debut")` rend
l'épreuve décisive : sans remise à zéro entre deux campagnes, la seconde tentative réinsère la
réservation de 9 heures pour la salle Turing, et la base refuse avec une erreur d'intégrité. Le
test passerait une fois et échouerait la fois suivante, symptôme exact d'un test qui n'isole
pas sa base.

</details>

### Exercice 14 - Reproduire une dépendance d'ordre, puis la supprimer

Deux tests, dans un fichier placé hors de la suite, par exemple `experiences/test_ordre.py`.
Il n'est pas là pour rester : il est là pour montrer le défaut.

```python
# experiences/test_ordre.py
"""Deux tests qui se marchent dessus. À reproduire, puis à corriger."""

from fastapi.testclient import TestClient
from sqlalchemy.pool import StaticPool
from sqlmodel import Session, SQLModel, create_engine

import app.models  # noqa: F401
from app.db.session import get_session
from app.main import app

MOTEUR_PARTAGE = create_engine("sqlite://", connect_args={"check_same_thread": False},
                               poolclass=StaticPool)

# Le schéma est créé une seule fois, à l'import, et rien ne le refait ensuite.
SQLModel.metadata.create_all(MOTEUR_PARTAGE)


def _session_partagee():
    with Session(MOTEUR_PARTAGE) as session:
        yield session


# Posé à l'import : le remplacement vaut pour tout le processus.
app.dependency_overrides[get_session] = _session_partagee

client = TestClient(app)


def test_a_creation_d_une_salle() -> None:
    reponse = client.post("/salles", json={"nom": "Salle Hilbert", "capacite": 6})
    assert reponse.status_code == 201


def test_b_la_liste_ne_contient_qu_une_salle() -> None:
    reponse = client.get("/salles")
    assert len(reponse.json()) == 1
```

1. Lancez `python -m pytest experiences/test_ordre.py`, puis chaque test seul. Notez les trois
   verdicts.
2. Expliquez en trois lignes pourquoi le second test dépend du premier.
3. Réécrivez les deux tests dans `tests/test_salles.py`, sans changer ce qu'ils vérifient, et
   débarrassez-vous de la dépendance d'ordre.
4. Prouvez le résultat par trois campagnes : le fichier entier, chaque test seul, puis le
   fichier relancé une seconde fois.

<details>
<summary>Corrigé - Exercice 14</summary>

**1. Les verdicts.** Le fichier entier passe. `test_b_la_liste_ne_contient_qu_une_salle`
lancé seul échoue : la base est vide, la liste rend zéro salle. Le premier lancé seul passe, et
ne prouve rien du second.

**2. Pourquoi.** Trois causes se cumulent : le moteur est créé une fois à l'import et rien ne
le remet à zéro, le remplacement est posé à l'import donc pour tout le processus, et
l'assertion du second test porte sur un état absolu, `len == 1`, au lieu d'une propriété de la
salle qu'il a lui-même créée. Aucune ne suffit seule, et c'est ce qui rend le défaut si
courant : chaque ligne, prise à part, paraît raisonnable.

**3. La réécriture.**

```python
# tests/test_salles.py
"""Les deux mêmes propriétés, chacune sur sa propre base."""

from fastapi.testclient import TestClient


def test_creation_d_une_salle(client: TestClient) -> None:
    reponse = client.post("/salles", json={"nom": "Salle Hilbert", "capacite": 6})

    assert reponse.status_code == 201
    corps = reponse.json()
    assert corps["nom"] == "Salle Hilbert"
    assert reponse.headers["location"].endswith(f"/{corps['id']}")


def test_la_salle_creee_se_lit_dans_la_liste(client: TestClient) -> None:
    creation = client.post("/salles", json={"nom": "Salle Noether", "capacite": 4})
    assert creation.status_code == 201

    reponse = client.get("/salles")

    assert reponse.status_code == 200
    assert [salle["nom"] for salle in reponse.json()] == ["Salle Noether"]
```

**Ce qui change, ce qui reste.** Les deux propriétés vérifiées sont intactes : une salle se
crée en 201 avec un en-tête `Location` cohérent, et une salle créée se retrouve dans la liste,
l'énoncé du second test gagnant même en précision puisqu'il parle de sa salle au lieu d'un
total. Le reste change : le moteur, le schéma et le remplacement viennent du `conftest.py`,
donc un par test et remis à zéro, et chaque test prépare sa propre donnée.

**Un signal à retenir.** Les préfixes `test_a_` et `test_b_` sont le symptôme, pas la
solution : un nom qui commence par une lettre d'ordre existe pour que deux tests s'exécutent
dans un ordre donné.

**4. Les trois campagnes.** `python -m pytest tests/test_salles.py` rend deux tests verts ;
chacun des deux, lancé seul, reste vert ; une seconde campagne complète reste verte. Le
troisième point est celui qu'on oublie : sans remise à zéro, le second passage trouverait
quatre salles dans la liste et l'assertion finale échouerait.

</details>

---

[← Chapitre précédent](06-doublures.md) · [Sommaire](Readme.md) · [Chapitre suivant →](08-tests-api.md)
