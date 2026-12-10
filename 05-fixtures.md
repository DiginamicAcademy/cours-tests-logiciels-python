[← Chapitre précédent](04-pytest.md) · [Sommaire](Readme.md) · [Chapitre suivant →](06-doublures.md)

# 05 - Fixtures et fabriques de données

## Objectifs

Le chapitre précédent a montré comment écrire un test, l'organiser et le paramétrer. Il a laissé intacte une habitude coûteuse : la préparation. Chaque test crée une salle puis envoie sa réservation ; deux tests suffisent à ce que ces lignes soient recopiées, trois à ce que les copies divergent sans que rien ne le signale.

À l'issue de ce chapitre, vous serez capable de :

- reconnaître une préparation répétée et la transformer en fixture ;
- choisir une portée selon le coût de construction et le risque de fuite d'état ;
- décider ce qui monte dans `conftest.py` et ce qui reste dans le fichier de test ;
- écrire une fabrique de données valide par défaut et surchargeable champ par champ ;
- garantir qu'un test laisse la place nette, même quand il échoue.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. Le problème des préparations répétées](#05-i-le-problème-des-préparations-répétées)
- [II. Fixture et portée](#05-ii-fixture-et-portée)
- [III. conftest.py et partage](#05-iii-conftest.py-et-partage)
- [IV. Fabriques et données minimales](#05-iv-fabriques-et-données-minimales)
- [V. Nettoyage et indépendance](#05-v-nettoyage-et-indépendance)
- [Exercices](#05-exercices)

<a id="05-i-le-problème-des-préparations-répétées"></a>

## I. Le problème des préparations répétées

Trois tests qui préparent la même chose ne coûtent pas trois fois le même prix. Ils coûtent le prix de trois copies, qui divergent sans prévenir, et le prix de chaque modification future, payée trois fois.

### A. Ce que trois tests recopiés coûtent

Voici le fichier de tests tel qu'il sort du socle de code, avec un client partagé par tout le fichier et une base que rien ne remet à zéro.

```python
# tests/test_reservations.py
from fastapi.testclient import TestClient

from app.main import app

client = TestClient(app)


def test_reservation_enregistree():
    salle = client.post("/salles", json={"nom": "Arago", "capacite": 8}).json()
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

Le second test répète la même préparation avant d'appeler la liste des réservations de sa salle, `GET /salles/{salle_id}/reservations`, le troisième la répète encore avant de vérifier un refus. Ce qui suit vaut pour les trois.

1. **Le volume.** Sur les douze lignes du corps, onze préparent et une seule décide. Le lecteur cherche l'assertion, elle est en bas, et rien ne distingue la préparation de ce que le test affirme.
2. **La divergence.** Une copie a été adaptée un jour pour un cas voisin : elle écrit `"capacite": 9`. Les trois tests passent toujours, donc rien ne signale que le fichier ne raconte plus une seule histoire. C'est le défaut le plus coûteux, parce qu'il est silencieux.
3. **Le prix du changement.** Que le contrat ajoute un champ obligatoire à la réservation, et il faut modifier trois endroits. En oublier un laisse un test rouge pour une raison qui n'a rien à voir avec ce qu'il vérifie.

La cause n'est pas la répétition. C'est d'avoir écrit une **précondition** dans la même forme qu'un **cas de test**. Une précondition se factorise, un cas ne se factorise pas.

### B. Du code de préparation au contrat de fixture

pytest nomme ce mécanisme une fixture : une fonction décorée qui rend un objet, et que tout test demande par son nom.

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

`client` est la fixture du socle, celle qui branche l'application sur une base vide ; la section V.A la relit en entier. Le fichier de test devient ceci, et rien de plus :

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

Le test ne construit plus sa salle, il la demande. Une fixture est un **contrat**, et ce contrat promet trois choses au test qui la nomme : la salle existe dans la base au moment où le test s'exécute ; elle appartient à la base de ce test, pas à celle d'un autre ; elle est rendue sous la forme que l'API (interface de programmation d'application) stocke, `id` compris, et non sous celle du corps envoyé.

Le test s'appuie sur ces trois promesses sans savoir comment elles sont tenues. Le jour où la salle gagne un champ obligatoire, une seule fonction change, et les tests suivent. Trois règles de lecture suffisent pour la suite.

- `@pytest.fixture` sans argument nomme la fixture d'après la fonction : `def salle(...)` produit la fixture `salle`. L'argument `name=` sert quand le nom de fonction ne convient pas, par exemple pour ne pas masquer une variable du fichier.
- **Déclarer le nom en paramètre est la demande**, et c'est tout : aucun import, aucun appel. pytest appelle la fixture avant le test et passe son résultat en argument.
- Une fixture peut en demander une autre : `salle` reçoit `client`. L'ordre de construction suit les dépendances, pas l'ordre des paramètres.

Deux erreurs symétriques, qui n'ont pas le même coût. Demander un nom qu'aucune fixture ne fournit arrête le test avant son exécution, et pytest écrit que la fixture n'a pas été trouvée : c'est bruyant, donc sans danger. Oublier le paramètre est plus grave : la fixture n'est jamais construite, le test ne reçoit rien, et rien ne le dit.

<a id="05-ii-fixture-et-portée"></a>

## II. Fixture et portée

Le contrat d'une fixture dit ce qu'elle rend. Sa portée dit combien de temps cela dure, et c'est elle qui décide si deux tests peuvent se voir.

### A. function, module, session : ce que la portée change

La portée répond à une question simple : combien de fois la fonction est-elle appelée pendant une campagne ? Elle s'écrit `@pytest.fixture(scope="session")`, et sans argument la valeur est `function`.

| Portée | Appelée | Ce qui est reconstruit |
| --- | --- | --- |
| `function` | une fois par test | tout, à chaque test |
| `module` | une fois par fichier de test | au premier test du fichier seulement |
| `session` | une fois par campagne | une seule fois pour toute la suite |

Avec la portée `function`, la remise à zéro de la base s'exécute entre chaque test : deux tests ne peuvent pas se voir. Avec la portée `module`, la même base sert à tout le fichier : le premier test qui écrit laisse ses lignes aux suivants, et un test qui affirme `GET /salles` vide échoue selon sa position dans le fichier. Le test ne dépend plus du code, il dépend de son rang.

![Portées function, module et session d'une fixture, vues sur une campagne de quatre tests répartis en deux fichiers](assets/portees-fixture.svg)

Une contrainte technique accompagne ce choix : une fixture de portée large ne peut pas dépendre d'une fixture de portée étroite. Une fixture `session` qui demanderait `client` est refusée par pytest sur une erreur de portée. La règle est logique : ce qui vit une campagne ne peut pas se construire sur ce qui vit un test.

### B. Une portée choisie par le coût et le risque

**Une portée large se justifie quand construire coûte cher et que les tests qui partagent l'objet n'écrivent pas dedans.** Si l'une des deux conditions manque, la portée étroite reste le bon choix.

| Ce que la fixture rend | Portée utile | Ce qu'elle fait gagner | Ce qu'elle risque |
| --- | --- | --- | --- |
| un client et une base vide | `function` | rien | rien : c'est le prix de l'indépendance |
| un schéma créé, un moteur | `session` | les créations répétées | une écriture d'un test devient visible de tous |
| un jeu de référence en lecture seule | `session` | son chargement | une fuite si un test le modifie |

Le raisonnement se retourne quand on regarde le prix réel. Ici, une base SQLite en mémoire et la création du schéma coûtent des millisecondes : la portée large ne fait rien gagner et elle introduit un risque. **Dans ce projet, tout reste en portée `function`, et c'est une décision, pas une paresse.** Elle se réévalue le jour où la construction devient chère.

> ⚠️ Une portée large ne rend pas une suite plus rapide, elle la rend plus rapide **et** dépendante de l'ordre. Le gain se mesure, le risque ne se voit qu'un jour sur dix, quand un test passe seul et échoue dans la suite.

<a id="05-iii-conftest.py-et-partage"></a>

## III. conftest.py et partage

Une fixture définie dans un fichier de test ne sert qu'à ce fichier. La placer dans un `conftest.py` la rend visible à tous les tests du dossier, sans un seul import. Reste à savoir ce qui mérite de monter.

### A. Ce qui monte dans `conftest.py`, ce qui reste local

```text
tests/
├── conftest.py          client, salle, fabriques branchées sur le client
├── fabriques.py         fonctions pures, sans client
├── test_salles.py
└── test_reservations.py
```

pytest lit le `conftest.py` du dossier des tests, puis celui de chaque dossier parent jusqu'à la racine du projet. Une fixture trouvée dans l'un de ces fichiers est disponible pour tous les tests situés en dessous. C'est ce qui distingue un `conftest.py` d'un module ordinaire : **il ne s'importe pas, il s'hérite**.

Trois questions décident du niveau de partage, et il suffit qu'une seule réponde non pour que la fixture reste locale.

1. **Deux fichiers au moins l'utilisent-elles ?** Une fixture employée par un seul fichier n'a rien à faire dans un `conftest.py` : elle se lirait loin de son unique appelant, pour rien.
2. **Veut-elle dire la même chose dans les deux ?** `salle` désigne la salle nominale du socle, la même partout : elle monte. `salle_pleine` raconte un scénario précis des tests de réservation : elle reste dans son fichier.
3. **Son nom reste-t-il compris hors de son fichier ?** Une fixture appelée `donnees` ou `preparation` ne dit rien à qui la lit ailleurs. Elle se renomme avant de monter, ou elle reste locale.

Dans ce module, le partage se limite au `client`, à la `salle` et aux fabriques de l'exercice 10.

Deux pièges, tous deux fréquents. **Ne jamais écrire `from conftest import salle`** : l'import fonctionne tant que la racine du projet ne change pas, puis casse, et il construit un objet au lieu de laisser pytest injecter la fixture, donc sans le nettoyage qui va avec. **`python -m pytest` plutôt que `pytest`** : la forme avec `-m` place le dossier courant dans le chemin d'import, ce qui rend `app` importable depuis les tests sans réglage supplémentaire.

<a id="05-iv-fabriques-et-données-minimales"></a>

## IV. Fabriques et données minimales

Une fixture rend un objet. Une fabrique rend un objet **à la demande**, avec ce que le cas a de particulier. La fixture sert pour ce qui est toujours identique, la fabrique pour ce qui varie.

### A. Une fabrique qui rend une donnée valide, surchargeable

```python
# tests/fabriques.py
"""Corps de requête valides, surchargeables champ par champ."""


def salle_valide(**surcharges: object) -> dict[str, object]:
    """Rend un corps de salle valide, surchargeable champ par champ."""
    corps: dict[str, object] = {"nom": "Arago", "capacite": 8}
    corps.update(surcharges)
    return corps


def reservation_valide(salle_id: int, **surcharges: object) -> dict[str, object]:
    """Rend un corps de réservation valide pour cette salle, surchargeable.

    salle_id reste obligatoire : il désigne une ligne que le test vient de créer.
    """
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

La signature répond à la question du plan : **ce qui peut avoir une valeur valide par défaut la reçoit, ce qui dépend d'un autre objet reste un argument obligatoire.** `salle_id` ne peut pas avoir de défaut, parce qu'il désigne une ligne que le test vient de créer ; le figer dans une fabrique obligerait à écrire un identifiant au hasard. Tout le reste se surcharge par son nom : `reservation_valide(salle["id"], fin="2027-01-11T08:00:00+01:00")`. Et `corps.update(surcharges)` ne remplace pas seulement les clés existantes, il en ajoute : c'est ce qu'il faut pour un test qui vérifie le refus d'un champ en trop, à la condition que le modèle de la requête déclare `extra="forbid"`. Sans ce réglage, Pydantic ignore le champ inconnu et la requête passe en `201`, ce qui rendrait le test vert pour la mauvaise raison.

Reste la fabrique qui a besoin du client, pour créer réellement la ressource. Elle prend la forme d'une fixture qui rend une fonction.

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

Trois choix s'y lisent, et chacun se défend. **La fixture rend une fonction**, pas un objet : le test décide combien de fois il l'appelle et avec quelles valeurs. **Le nom est un verbe** : `creer_salle` se lit comme l'action, `salle` comme la chose, là où un nom unique rendrait la lecture ambiguë. **L'assertion est dans la fabrique** : une préparation qui échoue n'est pas un test qui échoue, c'est un test qui n'a pas pu se dérouler, et pytest le classe en erreur et non en échec.

### B. Données minimales et lisibles

Une donnée de test trop complète ne fait pas échouer le test. Elle le rend muet, ce qui est pis.

1. **N'envoyer que ce que le cas discute**, au-delà des défauts valides de la fabrique. Un champ que le test ne lit pas et que le cas ne discute pas est du bruit, et le bruit se relit comme une intention.
2. **Choisir des valeurs que l'assertion peut nommer.** Une borne se teste à la borne. Pour une salle de huit places, le cas est huit et neuf, pas six et douze.
3. **Éviter les valeurs tirées au hasard.** Un identifiant ou un nom aléatoire produit un échec que personne ne peut rejouer. Quand une valeur doit varier, elle varie sur un jeu de paramètres.
4. **Garder la donnée courte.** Trois lignes de corps se lisent d'un coup, quinze se déchiffrent.

La deuxième règle est celle qui se paie le plus cher. Un test de capacité écrit avec six personnes sur une salle de huit reste vert avec une comparaison fausse, `>=` au lieu de `>`. La donnée n'a pas touché la borne, donc elle n'a rien prouvé.

<a id="05-v-nettoyage-et-indépendance"></a>

## V. Nettoyage et indépendance

Une fixture qui prépare sans nettoyer déplace le problème d'un test vers le suivant. Le `yield` est là pour ça.

### A. Ce qui suit le `yield`

```python
# tests/conftest.py
MOTEUR = create_engine(
    "sqlite://",
    connect_args={"check_same_thread": False},
    poolclass=StaticPool,
)


def _session_de_test():
    """Dépendance de session branchée sur la base de test."""
    with Session(MOTEUR) as session:
        yield session


@pytest.fixture
def client():
    """Rend un client branché sur une base de test vide, au schéma créé."""
    SQLModel.metadata.create_all(MOTEUR)
    app.dependency_overrides[get_session] = _session_de_test
    yield TestClient(app)
    app.dependency_overrides.clear()
    SQLModel.metadata.drop_all(MOTEUR)
```

Tout ce qui précède le `yield` s'exécute avant le test, tout ce qui le suit s'exécute après. Quatre propriétés en découlent, et elles expliquent pourquoi on n'écrit pas de `try` autour.

- **Ce qui suit le `yield` s'exécute quel que soit le verdict** : test vert, test rouge, erreur dans le corps du test. C'est la raison d'être du `yield` : un test qui échoue au milieu de ses assertions n'oublie pas son nettoyage.
- **Si la préparation échoue avant le `yield`, rien de ce qui suit ne s'exécute.** L'état est incomplet des deux côtés : il n'y a pas de ressource à libérer puisque rien n'a été créé.
- **Le nettoyage suit l'ordre inverse de la construction.** `salle` dépend de `client` : `client` est construit d'abord et détruit en dernier. La base survit donc à la suppression des lignes qu'elle contient.
- **Le nettoyage ne s'écrit jamais dans le corps du test.** Un test qui supprime sa salle à la dernière ligne la laisse en place dès qu'une assertion échoue avant, et le test suivant hérite du désordre.

C'est ce qui rend la portée `function` tenable : l'indépendance n'est pas une discipline que chaque test observe, c'est une propriété que la fixture garantit.

### B. `tmp_path`, `monkeypatch`, ressources temporaires

pytest fournit des fixtures prêtes à l'emploi pour les ressources qu'on nettoie mal à la main.

**`tmp_path`** rend un chemin de répertoire propre au test. Deux tests n'ont jamais le même, rien n'est à supprimer, et pytest purge les plus anciens au fil des campagnes.

```python
@pytest.fixture
def moteur_sur_fichier(tmp_path):
    """Rend un moteur SQLite sur un fichier propre à ce test."""
    url = f"sqlite:///{tmp_path / 'test.db'}"
    moteur = create_engine(url, connect_args={"check_same_thread": False})
    SQLModel.metadata.create_all(moteur)
    yield moteur
```

Cette forme remplace le couple `"sqlite://"` et `StaticPool` quand une base en mémoire ne convient pas, et elle isole mieux : deux tests écrivent dans deux fichiers distincts, sans pool partagé à surveiller. Le fichier n'est pas effacé à la fin du test : il reste dans son répertoire, pour qu'on puisse l'inspecter après coup, et il ne disparaît que lorsque pytest purge les campagnes les plus anciennes, comme le répertoire de la section précédente.

**`monkeypatch`** pose une variable d'environnement, par `setenv`, ou remplace un attribut, par `setattr`, et défait tout à la fin du test.

Une limite à connaître : `monkeypatch` défait ce qu'il a posé, il ne défait pas ce qui a déjà été lu. Une configuration chargée au moment de l'import ignore une variable posée ensuite, et le test serait vert pour la mauvaise raison. Quand la configuration se lit à l'import, c'est la fonction de lecture qu'on remplace, pas la variable.

Un répertoire qui doit vivre toute la campagne se demande à `tmp_path_factory`, et c'est le seul cas où il devient utile.

L'indépendance se vérifie, elle ne se suppose pas. Un test juste passe seul et passe dans la suite ; les deux exécutions sont le contrôle, et la seconde attrape ce que la première ne peut pas voir.

```text
python -m pytest tests/test_reservations.py::<nom_du_test>
python -m pytest
```

<a id="05-exercices"></a>

## Exercices

### Exercice 9 - Factoriser la préparation en deux fixtures

Voici l'état de départ : `client_de_test()` est une fonction ordinaire, recopiée à l'identique dans chaque fichier de test, et chaque test commence par l'appeler.

```python
# tests/test_reservations.py, extrait de l'état de départ
def client_de_test() -> TestClient:
    SQLModel.metadata.drop_all(MOTEUR)
    SQLModel.metadata.create_all(MOTEUR)
    app.dependency_overrides[get_session] = _session_de_test
    return TestClient(app)
```

1. Écrivez `tests/conftest.py` et remplacez `client_de_test()` par une fixture `client`, de portée `function`, qui nettoie après le test au lieu de nettoyer avant.
2. Ajoutez une fixture `salle` qui rend une salle enregistrée, et une fixture `reservation` qui dépend de `salle` et rend une réservation enregistrée sur cette salle.
3. Réécrivez trois tests sans une seule ligne de préparation : réservation enregistrée, réservation présente dans la liste des réservations de sa salle (`GET /salles/{salle_id}/reservations`), et un test qui prouve l'isolation en constatant que la liste des salles est vide.
4. Expliquez en une phrase pourquoi le nettoyage passe après le `yield`, quand la version d'origine le faisait avant.

<details>
<summary>Corrigé - Exercice 9</summary>

**1. Le fichier partagé.** Le moteur, `_session_de_test` et la fixture `client` sont ceux de la section V.A, recopiés tels quels dans `tests/conftest.py`. Les deux fixtures à écrire sont celles-ci.

```python
# tests/conftest.py, à la suite de la fixture client
@pytest.fixture
def salle(client):
    """Rend une salle enregistrée, que le test n'a pas créée lui-même."""
    reponse = client.post("/salles", json={"nom": "Arago", "capacite": 8})
    assert reponse.status_code == 201, reponse.json()
    return reponse.json()


@pytest.fixture
def reservation(client, salle):
    """Rend une réservation enregistrée, sur la salle de la fixture salle."""
    corps = {
        "salle_id": salle["id"],
        "demandeur": "Camille",
        "effectif": 4,
        "debut": "2027-01-11T09:00:00+01:00",
        "fin": "2027-01-11T12:00:00+01:00",
    }
    reponse = client.post("/reservations", json=corps)
    assert reponse.status_code == 201, reponse.json()
    return reponse.json()
```

**2 et 3. Les trois tests, sans une ligne de préparation.**

```python
# tests/test_reservations.py
"""Tests des routes de réservation."""


def test_reservation_enregistree(client, salle):
    corps = {
        "salle_id": salle["id"],
        "demandeur": "Camille",
        "effectif": 4,
        "debut": "2027-01-11T10:00:00+01:00",
        "fin": "2027-01-11T11:00:00+01:00",
    }
    reponse = client.post("/reservations", json=corps)

    assert reponse.status_code == 201
    assert reponse.json()["salle_id"] == salle["id"]


def test_reservation_visible_dans_la_liste(client, salle, reservation):
    liste = client.get(f"/salles/{salle['id']}/reservations").json()

    assert [item["id"] for item in liste] == [reservation["id"]]


def test_aucune_salle_au_depart(client):
    assert client.get("/salles").json() == []
```

**Ce que chaque test vérifie.** Le premier affirme deux choses distinctes : le code de statut, et le fait que la réservation enregistrée appartient bien à la salle demandée. La seconde attrape une route qui lirait le corps puis l'ignorerait. Le deuxième compare la liste entière par identifiant, et pas seulement sa longueur : une ressource enregistrée puis perdue passe une comparaison de longueur, pas celle-ci.

Le troisième ne vérifie aucune route métier, il vérifie la fixture. Il passera tant que le nettoyage tient, et il tombera le jour où `client` passera en portée `module`. C'est un test de la plomberie, et il vaut mieux l'écrire une fois que le découvrir six mois plus tard.

**4. Le nettoyage après le `yield`.** La version d'origine détruisait la base avant de la recréer, en tête de fonction : c'était déjà du nettoyage, mais placé dans la préparation de la campagne suivante. Tant que tous les tests passent par `client_de_test()`, cela tient ; du jour où un fichier oublie l'appel, il hérite de la base laissée par le précédent. Après le `yield`, le nettoyage suit la fin du test qui a sali, quel qu'il soit, et l'oubli ne peut plus exister : c'est pytest qui exécute la fixture, pas le test.

</details>

### Exercice 10 - Une fabrique surchargeable, employée sur trois cas

Écrivez `tests/fabriques.py` avec deux fonctions : `salle_valide(**surcharges)` et `reservation_valide(salle_id, **surcharges)`. Ajoutez dans `tests/conftest.py` une fixture `creer_reservation` qui rend une fonction de création branchée sur le client.

Employez-la sur trois cas, sans recopier le corps valide dans aucun des trois :

1. une réservation de neuf heures à midi est acceptée ;
2. la même salle, sur une plage qui recouvre la première, est refusée en `409` ;
3. une réservation dont la `fin` précède le `debut` est refusée en `422`.

<details>
<summary>Corrigé - Exercice 10</summary>

**1. Les fabriques.**

```python
# tests/fabriques.py
"""Corps de requête valides, surchargeables champ par champ."""


def salle_valide(**surcharges: object) -> dict[str, object]:
    """Rend un corps de salle valide, surchargeable champ par champ."""
    corps: dict[str, object] = {"nom": "Arago", "capacite": 8}
    corps.update(surcharges)
    return corps


def reservation_valide(salle_id: int, **surcharges: object) -> dict[str, object]:
    """Rend un corps de réservation valide pour cette salle, surchargeable.

    salle_id reste obligatoire : il désigne une ligne que le test vient de créer.
    """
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

**2. La fixture branchée sur le client.**

```python
# tests/conftest.py, à la suite des fixtures client et salle
from tests.fabriques import reservation_valide


@pytest.fixture
def creer_reservation(client):
    """Rend une fonction qui envoie une réservation et vérifie le succès."""

    def _creer(salle_id: int, **surcharges: object) -> dict[str, object]:
        corps = reservation_valide(salle_id, **surcharges)
        reponse = client.post("/reservations", json=corps)
        assert reponse.status_code == 201, reponse.json()
        return reponse.json()

    return _creer
```

**3. Les trois cas.**

```python
# tests/test_reservations.py
from datetime import datetime

from tests.fabriques import reservation_valide


def test_reservation_acceptee(client, salle, creer_reservation):
    reservation = creer_reservation(salle["id"])
    attendu = datetime.fromisoformat("2027-01-11T09:00:00+01:00")

    assert reservation["salle_id"] == salle["id"]
    assert datetime.fromisoformat(reservation["debut"]) == attendu


def test_chevauchement_refuse(client, salle, creer_reservation):
    creer_reservation(salle["id"])

    corps = reservation_valide(
        salle["id"],
        debut="2027-01-11T10:00:00+01:00",
        fin="2027-01-11T13:00:00+01:00",
    )
    reponse = client.post("/reservations", json=corps)

    assert reponse.status_code == 409


def test_fin_avant_debut_refusee(client, salle):
    corps = reservation_valide(salle["id"], fin="2027-01-11T08:00:00+01:00")
    reponse = client.post("/reservations", json=corps)

    assert reponse.status_code == 422
```

**Ce que chaque cas vérifie, et pourquoi il s'écrit ainsi.** Le premier passe par la fabrique : le corps valide vient de `reservation_valide`, et l'assertion porte sur les deux champs que le socle garantit, la salle et l'horaire demandé. L'horaire se compare en instants, par `datetime.fromisoformat`, et non en chaînes de caractères : l'API peut rendre le même moment écrit en UTC, et deux écritures d'un même instant ne sont pas égales comme textes.

Le deuxième emploie deux mécanismes, et c'est délibéré. La première réservation est créée par `creer_reservation`, parce qu'on attend qu'elle réussisse. La seconde part directement sur le client, parce qu'on attend qu'elle échoue : la fabrique assertant un `201`, elle ne peut pas servir à provoquer un refus. **Une fabrique est faite pour le chemin qui doit réussir, un corps construit à la main pour le chemin qui doit échouer.** La première plage va de neuf heures à midi, la seconde de dix heures à treize : c'est leur recouvrement qui déclenche le `409`, et non un corps malformé. Un second début identique au premier aurait été attrapé par une autre règle, la contrainte d'unicité `(salle_id, debut)`, et le test aurait alors prouvé autre chose que ce qu'il annonce.

Le troisième cas n'utilise aucune création : le refus arrive avant l'insertion, sur une validation de forme. Y ajouter `creer_reservation` aurait créé une réservation inutile, puis demandé à la base de la porter pendant le test.

Deux remarques sur ce qui n'est pas vérifié. Le corps du `409` n'est pas lu : le socle lui donne une enveloppe avec un code et un message, et les vérifier fait l'objet d'un test dédié ; les mêler ici rendrait l'échec ambigu. Le `422` ne nomme pas le champ en cause, ce qui suffit tant que le corps est valide partout ailleurs ; dès qu'un corps porte plusieurs anomalies, la vérification doit le nommer, sinon le test passe pour la mauvaise raison.

</details>

---

[← Chapitre précédent](04-pytest.md) · [Sommaire](Readme.md) · [Chapitre suivant →](06-doublures.md)
