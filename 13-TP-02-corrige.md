[← Chapitre précédent](12-TP-02-suite-tests.md) · [Sommaire](Readme.md) · [Chapitre suivant →](A-Glossaire-et-ressources.md)

# TP-02 - Corrigé

Ce fichier donne la suite de tests complète du TP-02, dans l'ordre où elle se construit, et ce que chaque test prouve. Il ne remplace pas le sujet : le contrat, les cinq règles, la table des bornes et l'arborescence viennent de `12-TP-02-suite-tests.md`, et rien n'y est répété.

Tout ce qui suit a été exécuté avant publication, sur la pile de référence du parcours : Python 3.13.5, `fastapi` 0.166.0, `sqlmodel` 0.0.50, `sqlalchemy` 2.1.10, `pytest` 9.2.0, SQLite en mémoire. Le résultat est en partie IV : 52 tests, 0 échec, 94 pour cent de couverture en lignes et en branches.

<a id="13-i-ce-que-le-corrige-suppose"></a>

## I. Ce que le corrigé suppose, et dans quel ordre il se construit

### A. Les trois gestes dans le socle, et les coutures déjà en place

Le TP ne demande pas de réécrire le socle. Il demande trois gestes, et la suite s'appuie dessus sans rien supposer d'autre.

| Geste | Où | Ce que la suite atteint par lui |
| --- | --- | --- |
| La règle de chevauchement extraite en fonction pure | `app/services/reservations.py`, fonction `chevauche` | le test unitaire, qui l'interroge sans base, sans serveur et sans horloge |
| Une seule porte pour l'heure | `app/services/horloge.py`, fonctions `maintenant` et `en_utc` | le gel de l'horloge dans tous les tests d'annulation, et le helper de conversion testé seul |
| Une porte pour l'envoi | `app/services/notification.py`, fonction `service_par_defaut` | la doublure, posée une fois dans `conftest.py` |

Quatre coutures viennent du module précédent et ne changent pas : `app.main:app`, `app.db.session.get_session`, les modèles `app.models.salle` et `app.models.reservation`, et `app.services.reservations.reservations_de_la_salle`. La suite ne touche à rien d'autre : elle n'appelle aucune fonction interne de votre socle, ce qui la rend vraie sur le vôtre comme sur celui-ci.

### B. L'arborescence livrée

```
.
├── pyproject.toml
└── tests/
    ├── __init__.py
    ├── conftest.py
    ├── doublures.py
    ├── fabriques.py
    ├── unit/
    │   ├── __init__.py
    │   ├── test_chevauchement.py
    │   ├── test_horloge.py
    │   └── test_notifications.py
    ├── integration/
    │   ├── __init__.py
    │   └── test_reservations_repository.py
    └── api/
        ├── __init__.py
        ├── test_reservations.py
        └── test_salles.py
```

Les quatre `__init__.py` vides ne sont pas décoratifs : ils font de `tests` un paquet importable, ce qui permet le `from tests.fabriques import ...` depuis n'importe quel sous-dossier. Sans eux, pytest insère le dossier de chaque fichier de test dans le chemin d'import, et deux fichiers portant le même nom dans deux sous-dossiers se recouvrent silencieusement.

### C. L'ordre de construction

La suite se construit dans cet ordre, et chaque étape se vérifie avant la suivante.

1. `pyproject.toml`, pour que `pytest` trouve la racine, les marqueurs et le chemin des tests.
2. `tests/fabriques.py`, les corps de requête valides. Rien ne s'écrit sans eux.
3. `tests/doublures.py`, la doublure d'envoi. Elle manque au premier test d'API qui crée une réservation, parce que la route appelle un vrai service.
4. `tests/conftest.py`, le moteur de test, la session, le client, et le remplacement de l'envoi.
5. `tests/unit/test_chevauchement.py`, la règle seule. C'est le seul endroit où les six cas sont écrits un par un.
6. `tests/unit/test_horloge.py`, le helper `en_utc`, avant que le moindre test d'annulation en dépende.
7. `tests/unit/test_notifications.py`, l'adaptateur d'envoi, un cran sous la route.
8. `tests/integration/test_reservations_repository.py`, la requête et la contrainte de table.
9. `tests/api/test_salles.py` puis `tests/api/test_reservations.py`, les six routes du contrat.

<a id="13-ii-la-suite-fichier-par-fichier"></a>

## II. La suite, fichier par fichier

### A. `pyproject.toml`, la racine et les deux marqueurs

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
pythonpath = ["."]
addopts = "--strict-markers"
markers = [
    "lent: démarre le serveur ou attend une ressource extérieure",
    "api: traverse une route par le client de test",
]
```

`pythonpath` vaut `["."]` et non `["src"]` : le projet n'a pas de disposition `src`, la racine porte `app/` et `tests/`. `--strict-markers` fait échouer la campagne sur un marqueur non déclaré au lieu de l'ignorer : c'est ce qui garantit qu'un `-m lent` ou un `-m api` sélectionne vraiment quelque chose.

Le marqueur `lent` est déclaré et, à ce stade, aucun test ne le porte. Il porte une place réservée, pas un oubli : c'est le marqueur sous lequel entrera, au TP suivant, le test qui démarre le serveur pour de bon.

### B. `tests/fabriques.py`

```python
"""Corps de requête valides, surchargeables champ par champ.

Ce qui peut avoir une valeur valide par défaut la reçoit ; ce qui dépend d'un autre
objet reste un argument obligatoire, comme `salle_id`, qui désigne une ligne que le
test vient de créer.
"""


def salle_valide(**surcharges: object) -> dict[str, object]:
    """Rend un corps de salle valide, surchargeable champ par champ."""
    corps: dict[str, object] = {"nom": "Atelier", "capacite": 8}
    corps.update(surcharges)
    return corps


def reservation_valide(salle_id: int, **surcharges: object) -> dict[str, object]:
    """Rend un corps de réservation valide pour cette salle, surchargeable."""
    corps: dict[str, object] = {
        "salle_id": salle_id,
        "debut": "2027-01-11T09:00:00+01:00",
        "fin": "2027-01-11T11:00:00+01:00",
        "demandeur": "Groupe A",
        "effectif": 6,
    }
    corps.update(surcharges)
    return corps
```

Un seul chiffre de ce fichier n'est inventé : tous viennent du jeu de données de la partie I.C du sujet. La surcharge par mots-clés remplace le copier-coller d'un corps complet dans chaque test, et elle se relit : `reservation_valide(atelier["id"], effectif=9)` dit exactement ce qui change.

### C. `tests/doublures.py`

```python
"""Doublures de la suite : ce qui tient l'interface d'une dépendance sans la remplir."""


class EnvoiEnregistre:
    """Faux service d'envoi : il retient les messages, et n'envoie rien."""

    def __init__(self) -> None:
        self.appels: list[tuple[str, str]] = []

    def envoyer_confirmation(self, demandeur: str, message: str) -> None:
        """Retient l'appel au lieu de poster quoi que ce soit."""
        self.appels.append((demandeur, message))
```

La doublure enregistre au lieu d'agir, et c'est ce qui permet d'affirmer deux choses opposées sur la même route : un succès a envoyé exactement un message, un refus n'en a envoyé aucun.

### D. `tests/conftest.py`, et les quatre décisions qu'il porte

```python
"""Fixtures communes à la suite de tests.

La base de test est une base SQLite en mémoire, construite depuis les classes
SQLModel et partagée par un `StaticPool`. Elle ne prouve rien du schéma réel, qui
vient de `app.db.init` ; elle n'impose pas les clés étrangères, faute de
`PRAGMA foreign_keys = ON` ; elle ne connaît ni verrou, ni accès concurrent, ni
deux connexions indépendantes ; et elle ne dit rien du comportement d'un autre
moteur que SQLite.
"""

from collections.abc import Callable, Iterator

import pytest
from fastapi.testclient import TestClient
from sqlalchemy.pool import StaticPool
from sqlmodel import Session, SQLModel, create_engine

import app.models  # charge les tables dans les métadonnées de SQLModel
from app.db.session import get_session
from app.main import app
from app.services import notification
from tests.doublures import EnvoiEnregistre
from tests.fabriques import reservation_valide, salle_valide

MOTEUR_TEST = create_engine(
    "sqlite://",
    connect_args={"check_same_thread": False},
    poolclass=StaticPool,
)


@pytest.fixture(autouse=True)
def remplacements_propres() -> Iterator[None]:
    """Affirme qu'aucun remplacement de dépendance ne survit au test précédent.

    Sans ce contrôle, un `clear()` oublié fait hériter le test suivant d'un moteur
    que plus personne ne remplit, et l'échec désigne trois tests plus loin un jour
    sur deux.
    """
    assert app.dependency_overrides == {}
    yield
    assert app.dependency_overrides == {}


@pytest.fixture
def session() -> Iterator[Session]:
    """Rend une session sur une base vide, refaite pour chaque test."""
    SQLModel.metadata.drop_all(MOTEUR_TEST)
    SQLModel.metadata.create_all(MOTEUR_TEST)
    with Session(MOTEUR_TEST) as session_de_test:
        yield session_de_test


@pytest.fixture
def client(session: Session) -> Iterator[TestClient]:
    """Rend un client dont les routes lisent la base de test.

    `TestClient(app)` et non `with TestClient(app)` : la forme avec `with` exécute
    le `lifespan`, qui créerait le schéma sur le moteur de l'application, donc dans
    la base de développement.
    """

    def _session_de_test() -> Iterator[Session]:
        yield session

    app.dependency_overrides[get_session] = _session_de_test
    yield TestClient(app)
    app.dependency_overrides.clear()


@pytest.fixture(autouse=True)
def envoi(monkeypatch: pytest.MonkeyPatch) -> EnvoiEnregistre:
    """Remplace le service d'envoi pour toute la campagne.

    Sans cette doublure, chaque création de réservation tenterait un appel HTTP réel
    vers l'adresse réglée par `settings.url_notification()`. La doublure est rendue
    par la fixture : un test qui vérifie l'envoi lit `envoi.appels`.
    """
    doublure = EnvoiEnregistre()
    monkeypatch.setattr(notification, "service_par_defaut", lambda: doublure)
    return doublure


@pytest.fixture
def creer_salle(client: TestClient) -> Callable[..., dict]:
    """Rend une fonction qui crée une salle et vérifie qu'elle est acceptée."""

    def _creer(**surcharges: object) -> dict:
        reponse = client.post("/salles", json=salle_valide(**surcharges))
        assert reponse.status_code == 201, reponse.json()
        return reponse.json()

    return _creer


@pytest.fixture
def creer_reservation(client: TestClient) -> Callable[..., dict]:
    """Rend une fonction qui réserve une plage et vérifie qu'elle est acceptée."""

    def _creer(salle_id: int, **surcharges: object) -> dict:
        charge = reservation_valide(salle_id, **surcharges)
        reponse = client.post("/reservations", json=charge)
        assert reponse.status_code == 201, reponse.json()
        return reponse.json()

    return _creer


@pytest.fixture
def salle(creer_salle: Callable[..., dict]) -> dict:
    """La plus petite salle du jeu de données : Atelier, huit places."""
    return creer_salle(nom="Atelier", capacite=8)


@pytest.fixture
def reservation_commencee(
    creer_salle: Callable[..., dict], creer_reservation: Callable[..., dict]
) -> dict:
    """Une réservation de 09:00 à 11:00, dont le début précède l'instant que le test fige."""
    atelier = creer_salle()
    return creer_reservation(
        atelier["id"],
        debut="2027-01-11T09:00:00+01:00",
        fin="2027-01-11T11:00:00+01:00",
    )
```

Quatre décisions y sont prises, et chacune répond à une panne connue.

1. `SQLModel.metadata.drop_all` avant `create_all` : sans le `drop`, les lignes d'un test survivent au suivant, et un test qui attend une liste vide passe ou échoue selon l'ordre de la campagne.
2. `poolclass=StaticPool` avec `sqlite://` : sans le `StaticPool`, chaque connexion ouvre une base en mémoire distincte, et le schéma créé par la fixture n'existe pas pour la connexion de la route.
3. `TestClient(app)` sans `with`, et non le contraire : la forme avec `with` exécute le `lifespan`, qui crée le schéma sur le moteur de l'application. Les tests écriraient alors dans la base de développement, et le premier symptôme serait une base qui grossit sans qu'aucune donnée ne soit créée.
4. `remplacements_propres` en `autouse` : le `clear()` de la fixture `client` est un finaliseur, et un finaliseur qui ne s'exécute pas à cause d'une exception antérieure laisse le remplacement en place. L'assertion en début de test nomme la faute au test qui la subit, pas trois tests plus loin.

### E. Le niveau unitaire

#### 1. `tests/unit/test_chevauchement.py`, la règle seule

```python
"""Tests de la règle de chevauchement, sans base, sans serveur et sans horloge."""

from datetime import datetime

import pytest

from app.services.reservations import chevauche

DEBUT = datetime.fromisoformat("2027-01-11T09:00:00+01:00")
FIN = datetime.fromisoformat("2027-01-11T11:00:00+01:00")


@pytest.mark.parametrize(
    ("debut", "fin", "attendu"),
    [
        pytest.param(
            "2027-01-11T08:00:00+01:00",
            "2027-01-11T09:00:00+01:00",
            False,
            id="contact-sur-le-debut",
        ),
        pytest.param(
            "2027-01-11T11:00:00+01:00",
            "2027-01-11T13:00:00+01:00",
            False,
            id="contact-sur-la-fin",
        ),
        pytest.param(
            "2027-01-11T08:00:00+01:00",
            "2027-01-11T10:00:00+01:00",
            True,
            id="recouvrement-par-le-debut",
        ),
        pytest.param(
            "2027-01-11T10:00:00+01:00",
            "2027-01-11T12:00:00+01:00",
            True,
            id="recouvrement-par-la-fin",
        ),
        pytest.param(
            "2027-01-11T09:30:00+01:00",
            "2027-01-11T10:30:00+01:00",
            True,
            id="plage-incluse",
        ),
        pytest.param(
            "2027-01-11T07:00:00+01:00",
            "2027-01-11T20:00:00+01:00",
            True,
            id="plage-englobante",
        ),
    ],
)
def test_chevauchement(debut: str, fin: str, attendu: bool) -> None:
    """La règle tranche les quatre recouvrements et les deux contacts de borne.

    Les deux contacts valent False : un groupe quitte la salle quand l'autre entre.
    """
    plage = (datetime.fromisoformat(debut), datetime.fromisoformat(fin))
    assert chevauche(DEBUT, FIN, *plage) is attendu


def test_la_regle_ne_depend_pas_de_l_ordre_des_deux_plages() -> None:
    """Échanger les deux plages ne change pas le verdict."""
    autre_debut = datetime.fromisoformat("2027-01-11T10:00:00+01:00")
    autre_fin = datetime.fromisoformat("2027-01-11T12:00:00+01:00")

    assert chevauche(DEBUT, FIN, autre_debut, autre_fin) is chevauche(
        autre_debut, autre_fin, DEBUT, FIN
    )
```

C'est ici, et nulle part ailleurs, que les six cas de la règle sont écrits un par un. Le second test couvre une faute que les six cas ne voient pas : une comparaison écrite avec la borne de la mauvaise plage peut rendre le bon verdict dans un sens et le faux dans l'autre.

#### 2. `tests/unit/test_horloge.py`, le helper `en_utc`

```python
"""Tests du helper `en_utc`, la conversion que le code de lecture applique."""

from datetime import UTC, datetime, timedelta

import pytest

from app.services.horloge import en_utc


def test_en_utc_convertit_un_instant_qui_porte_son_decalage() -> None:
    """Un horodatage qui porte son décalage est ramené au même instant en UTC."""
    paris = datetime.fromisoformat("2027-01-11T09:00:00+01:00")

    converti = en_utc(paris)

    assert converti == datetime.fromisoformat("2027-01-11T08:00:00+00:00")
    assert converti.utcoffset() == timedelta(0)


def test_en_utc_etiquete_un_horodatage_sans_decalage_sans_le_deplacer() -> None:
    """Le type est réparé : l'heure murale ne bouge pas d'une seconde."""
    converti = en_utc(datetime.fromisoformat("2027-01-11T09:00:00"))

    assert converti.tzinfo is UTC
    assert converti.hour == 9


def test_en_utc_ne_repare_que_le_type_pas_l_instant() -> None:
    """Un horodatage privé de son décalage est étiqueté UTC, donc décalé d'une heure.

    C'est la limite du geste, et elle s'écrit : sur un pilote qui jetterait le
    décalage au stockage, `en_utc` rendrait un instant faux d'autant d'heures que le
    décalage perdu.
    """
    prive_de_decalage = datetime.fromisoformat("2027-01-11T09:00:00")
    paris = datetime.fromisoformat("2027-01-11T09:00:00+01:00")

    assert en_utc(prive_de_decalage) == paris + timedelta(hours=1)


def test_en_utc_rend_la_comparaison_possible() -> None:
    """Sans la conversion, comparer un relu sans décalage à un instant qui en porte un lève."""
    prive_de_decalage = datetime.fromisoformat("2027-01-11T09:00:00")
    avec_decalage = datetime.fromisoformat("2027-01-11T12:00:00+01:00")

    with pytest.raises(TypeError):
        prive_de_decalage < avec_decalage  # noqa: B015 - la comparaison est le sujet

    assert en_utc(prive_de_decalage) < en_utc(avec_decalage)
```

Trois de ces quatre tests disent une limite, et c'est leur intérêt. `en_utc` répare le type pour que la comparaison ne lève plus. Il ne répare pas l'instant : un horodatage privé de son décalage est étiqueté UTC, donc lu une heure trop tard sur un jeu de données en `+01:00`. La suite ne cache pas ce trou, elle le nomme.

Une mesure, faite pour écrire ce corrigé, précise où le trou se trouve réellement, et elle vaut d'être connue avant de conclure quoi que ce soit sur votre propre socle.

| Déclaration de la colonne | À l'écriture | À la lecture | Ce que devient `en_utc` dans la route |
| --- | --- | --- | --- |
| `debut: datetime = Field(nullable=False)`, le défaut de `sqlmodel` 0.0.50 | la valeur est rangée en temps universel, et un horodatage sans décalage est refusé par le type `UTCDateTime` | la valeur revient avec son décalage, instant juste | une ceinture : la retirer ne change rien |
| `debut: datetime = Field(sa_column=Column(DateTime))`, un `DateTime` nu | le décalage est jeté au stockage | la valeur revient nue | un rattrapage : sans lui, la comparaison lève, et l'instant est faux d'une heure |

Sur la pile du cours, j'ai retiré l'appel à `en_utc` de la route de chevauchement : la suite est restée verte, 52 tests. Sur la seconde déclaration, j'ai changé la colonne et laissé `en_utc` en place : le test de contact de borne a rougi, 409 au lieu de 201, parce que toutes les bornes relues avaient glissé d'une heure.

Ce que cela veut dire pour votre rendu : la suite ne dépend pas du pilote pour être verte, elle dépend de la déclaration pour discriminer. Dans le monde où le piège existe, c'est le test de contact de borne qui le trouve, et il le trouve parce qu'un contact de borne se joue à la minute alors qu'un recouvrement se joue à l'heure.

#### 3. `tests/unit/test_notifications.py`, l'adaptateur

```python
"""Tests de l'adaptateur HTTP du service d'envoi, un cran sous la route."""

from unittest.mock import patch

from app.services.notification import ServiceNotificationHttp


def test_adaptateur_http_envoie_le_corps_attendu() -> None:
    """L'adresse visée et le corps envoyé sont ce que l'adaptateur promet.

    Seul le transport est remplacé : le chemin reste réel jusqu'au client HTTP, et
    rien ne sort sur le réseau.
    """
    with patch("app.services.notification.httpx.post") as envoi:
        ServiceNotificationHttp(url="http://exemple.test/envoi").envoyer_confirmation(
            "Groupe A", "Réservation 12 enregistrée."
        )

    assert envoi.call_args.args[0] == "http://exemple.test/envoi"
    assert envoi.call_args.kwargs["json"] == {
        "destinataire": "Groupe A",
        "message": "Réservation 12 enregistrée.",
    }
```

Le seul point de couture est `httpx.post` : tout ce qui précède reste le vrai code, et rien ne sort sur le réseau. C'est ce qui distingue ce test d'une doublure de service, qui aurait remplacé l'objet entier sans rien prouver de lui.

### F. Le niveau intégration

```python
"""Tests d'intégration : la requête part, la base répond, la contrainte s'applique."""

from datetime import UTC, datetime, timedelta

import pytest
from sqlalchemy.exc import IntegrityError
from sqlmodel import Session

from app.models.reservation import Reservation
from app.models.salle import Salle
from app.services.reservations import reservations_de_la_salle

DEBUT_DE_REFERENCE = datetime(2027, 1, 11, 9, 0, tzinfo=UTC)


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
        salle_id=salle_id,
        debut=debut,
        fin=debut + timedelta(hours=1),
        demandeur=demandeur,
        effectif=2,
    )


def test_reservations_de_la_salle_filtre_et_ordonne(session: Session) -> None:
    """La requête ne rend que la salle demandée, dans l'ordre des débuts."""
    turing = _salle(session, "Salle Turing", 8)
    noether = _salle(session, "Salle Noether", 4)
    assert turing.id is not None
    assert noether.id is not None

    # Insertion volontairement dans le désordre : sans ORDER BY, la base rend
    # l'ordre d'insertion, et l'assertion sur les débuts échoue.
    session.add(_reservation(turing.id, 4, "Service communication"))
    session.add(_reservation(turing.id, 0, "Pôle formation"))
    session.add(_reservation(turing.id, 2, "Direction"))
    session.add(_reservation(noether.id, 0, "Autre salle"))
    session.commit()

    rendues = reservations_de_la_salle(session, turing.id)

    assert [reservation.demandeur for reservation in rendues] == [
        "Pôle formation",
        "Direction",
        "Service communication",
    ]


def test_deux_reservations_au_meme_debut_dans_la_meme_salle_sont_refusees_par_la_base(
    session: Session,
) -> None:
    """La contrainte d'unicité attrape le doublon exact, et elle seule.

    Elle n'exprime pas le chevauchement d'une minute : ce refus-là reste au code,
    et se vérifie sur la route.
    """
    atelier = _salle(session, "Atelier", 8)
    assert atelier.id is not None
    premiere = _reservation(atelier.id, 0, "Groupe A")

    session.add(premiere)
    session.commit()

    session.add(_reservation(atelier.id, 0, "Groupe B"))
    with pytest.raises(IntegrityError):
        session.commit()
    session.rollback()

    assert len(reservations_de_la_salle(session, atelier.id)) == 1
```

L'insertion dans le désordre est le point du premier test : avec des insertions ordonnées, une requête sans `ORDER BY` rendrait le bon ordre par accident, et le test passerait sans rien prouver.

Le second test isole ce que la contrainte de table exprime, et ce qu'elle n'exprime pas. Un doublon exact, même début, même salle, est refusé par la base. Un chevauchement d'une minute ne l'est pas, et la base ne le verra jamais : c'est le rôle du code, prouvé un cran plus haut.

### G. Le niveau API

#### 1. `tests/api/test_salles.py`

```python
"""Tests de contrat des routes de salle."""

import pytest

from tests.fabriques import salle_valide

pytestmark = pytest.mark.api


def test_la_liste_part_d_une_base_vide(client) -> None:
    """Chaque test part d'une base neuve : une ligne laissée par un autre se verrait ici."""
    reponse = client.get("/salles")

    assert reponse.status_code == 200
    assert reponse.json() == []


def test_la_liste_rend_les_salles_creees(client, creer_salle) -> None:
    """La liste rend les salles posées, sans affirmer d'ordre que le contrat ne promet pas."""
    creer_salle(nom="Atelier", capacite=8)
    creer_salle(nom="Amphithéâtre", capacite=60)

    reponse = client.get("/salles")

    assert reponse.status_code == 200
    assert {salle["nom"] for salle in reponse.json()} == {"Atelier", "Amphithéâtre"}


def test_creation_rend_201_son_contrat_et_son_adresse(client) -> None:
    """Un 201 rend la ressource, identifiant compris, et l'adresse où la relire."""
    reponse = client.post("/salles", json={"nom": "Atelier", "capacite": 8})

    assert reponse.status_code == 201
    corps = reponse.json()
    assert set(corps) == {"id", "nom", "capacite"}
    assert corps["nom"] == "Atelier"
    assert corps["capacite"] == 8
    assert reponse.headers["Location"].endswith(f"/salles/{corps['id']}")


@pytest.mark.parametrize(
    ("surcharges", "champ"),
    [
        pytest.param({"nom": ""}, "nom", id="nom-vide"),
        pytest.param({"nom": "x" * 61}, "nom", id="nom-61-caracteres"),
        pytest.param({"capacite": 0}, "capacite", id="capacite-0"),
        pytest.param({"capacite": 501}, "capacite", id="capacite-501"),
    ],
)
def test_corps_mal_forme_rend_422(client, surcharges, champ) -> None:
    """Un corps hors bornes est refusé par le modèle d'entrée, sous l'enveloppe de validation."""
    reponse = client.post("/salles", json=salle_valide(**surcharges))

    assert reponse.status_code == 422
    assert reponse.json()["code"] == "validation"
    assert champ in reponse.text


@pytest.mark.parametrize(
    "surcharges",
    [
        pytest.param({"nom": "x" * 60}, id="nom-60-caracteres"),
        pytest.param({"capacite": 500}, id="capacite-500"),
    ],
)
def test_les_bornes_acceptees_rendent_201(client, surcharges) -> None:
    """Les bornes hautes admises par le contrat passent, et c'est la borne qui compte."""
    reponse = client.post("/salles", json=salle_valide(**surcharges))

    assert reponse.status_code == 201
```

Les deux tests de bornes se répondent : 60 et 500 passent, 61 et 501 sont refusés. Un seul des deux laisserait passer une borne écrite avec un `>` au lieu d'un `>=`, faute qui ne se voit qu'à la valeur exacte.

Le premier test n'est pas décoratif : il est la preuve que les autres partent d'une base vide. C'est le test qui échoue le premier quand le `drop_all` de la fixture disparaît.

#### 2. `tests/api/test_reservations.py`

```python
"""Tests de contrat des routes de réservation."""

from datetime import datetime

import pytest

from app.services import horloge
from tests.fabriques import reservation_valide

pytestmark = pytest.mark.api

DEBUT = "2027-01-11T09:00:00+01:00"
FIN = "2027-01-11T11:00:00+01:00"
APRES = "2027-01-11T10:00:00+01:00"
APRES_LA_FIN = "2027-01-11T12:00:00+01:00"
LENDEMAIN = "2027-01-12T09:00:00+01:00"
LENDEMAIN_FIN = "2027-01-12T12:00:00+01:00"

# Deux instants figés, l'un la veille du début de la réservation de référence,
# l'autre nettement après. L'écart laisse de la marge à un pilote qui rendrait
# l'horodatage dans un autre repère : aucun des deux cas ne bascule pour une heure.
INSTANT_AVANT_LE_DEBUT = datetime.fromisoformat("2027-01-10T10:00:00+01:00")
INSTANT_APRES_LE_DEBUT = datetime.fromisoformat("2027-01-11T10:00:00+01:00")


# --- Création : le contrat de la réponse -------------------------------------


def test_creation_rend_201_son_contrat_et_son_adresse(client, salle) -> None:
    """Un 201 porte la ressource créée, ses six champs, et l'adresse où la relire."""
    reponse = client.post("/reservations", json=reservation_valide(salle["id"]))

    assert reponse.status_code == 201
    corps = reponse.json()
    assert set(corps) == {"id", "salle_id", "debut", "fin", "demandeur", "effectif"}
    assert corps["salle_id"] == salle["id"]
    assert corps["demandeur"] == "Groupe A"
    assert reponse.headers["Location"].endswith(f"/reservations/{corps['id']}")


def test_une_reservation_acceptee_est_relue_par_la_route_de_lecture(
    client, creer_salle
) -> None:
    """Un 201 rendu sans ligne en base se verrait ici : la création a bien écrit."""
    atelier = creer_salle()

    creation = client.post("/reservations", json=reservation_valide(atelier["id"]))
    assert creation.status_code == 201

    reponse = client.get(f"/reservations/{creation.json()['id']}")

    assert reponse.status_code == 200
    assert reponse.json()["id"] == creation.json()["id"]
    assert reponse.json()["demandeur"] == "Groupe A"


# --- Les cinq règles du socle, refus par refus -------------------------------


def test_salle_inconnue_rend_404(client, creer_salle) -> None:
    """Une salle qui n'existe pas est une adresse morte : 404, et la clé detail seule.

    L'identifiant absent se déduit de celui de la seule salle créée : aucun chiffre
    n'est inventé pour désigner une ligne que la base n'a pas.
    """
    atelier = creer_salle()

    reponse = client.post("/reservations", json=reservation_valide(atelier["id"] + 1))

    assert reponse.status_code == 404
    assert set(reponse.json()) == {"detail"}


def test_plage_qui_chevauche_dans_la_meme_salle_rend_409(
    client, creer_salle, creer_reservation
) -> None:
    """Le chevauchement d'une même salle est refusé par le code, sous son code métier."""
    atelier = creer_salle()
    creer_reservation(atelier["id"], debut=DEBUT, fin=FIN)

    reponse = client.post(
        "/reservations",
        json=reservation_valide(atelier["id"], debut=APRES, fin=APRES_LA_FIN),
    )

    assert reponse.status_code == 409
    corps = reponse.json()
    assert corps["code"] == "salle_indisponible"
    assert corps["message"]


def test_la_meme_plage_dans_une_autre_salle_rend_201(client, creer_salle) -> None:
    """Le chevauchement ne compte que dans la même salle : deux salles acceptent la même plage."""
    atelier = creer_salle(nom="Atelier", capacite=8)
    amphitheatre = creer_salle(nom="Amphithéâtre", capacite=60)
    assert (
        client.post(
            "/reservations",
            json=reservation_valide(atelier["id"], debut=DEBUT, fin=FIN),
        ).status_code
        == 201
    )

    reponse = client.post(
        "/reservations",
        json=reservation_valide(amphitheatre["id"], debut=DEBUT, fin=FIN),
    )

    assert reponse.status_code == 201


@pytest.mark.parametrize(
    ("debut", "fin"),
    [
        pytest.param("2027-01-11T08:00:00+01:00", DEBUT, id="contact-sur-le-debut"),
        pytest.param(FIN, "2027-01-11T13:00:00+01:00", id="contact-sur-la-fin"),
    ],
)
def test_un_contact_de_borne_n_est_pas_un_conflit(
    client, creer_salle, creer_reservation, debut, fin
) -> None:
    """Une plage qui finit quand l'autre commence n'est pas un conflit, des deux côtés."""
    atelier = creer_salle()
    creer_reservation(atelier["id"], debut=DEBUT, fin=FIN)

    reponse = client.post(
        "/reservations", json=reservation_valide(atelier["id"], debut=debut, fin=fin)
    )

    assert reponse.status_code == 201


def test_la_borne_rendue_est_l_instant_recu(client, salle) -> None:
    """Un 201 rend le début comme un instant, pas comme une heure murale.

    Le corps est comparé en instants et non en chaînes : un socle qui rendrait
    l'heure murale sans décalage, ou qui aurait perdu le décalage au stockage,
    rendrait ici un autre instant, et la règle de chevauchement travaillerait
    ensuite sur de fausses bornes.
    """
    reponse = client.post("/reservations", json=reservation_valide(salle["id"]))

    assert reponse.status_code == 201
    corps = reponse.json()
    assert datetime.fromisoformat(corps["debut"]) == datetime.fromisoformat(DEBUT)
    assert datetime.fromisoformat(corps["fin"]) == datetime.fromisoformat(FIN)


def test_effectif_egal_a_la_capacite_rend_201(client, creer_salle) -> None:
    """La borne haute du couple effectif et capacité passe : c'est elle que le contrat admet."""
    atelier = creer_salle(capacite=8)

    reponse = client.post(
        "/reservations",
        json=reservation_valide(
            atelier["id"], debut=LENDEMAIN, fin=LENDEMAIN_FIN, effectif=8
        ),
    )

    assert reponse.status_code == 201


def test_effectif_au_dela_de_la_capacite_rend_409(client, creer_salle) -> None:
    """Un cran au-dessus de la capacité suffit, et le refus porte son code métier."""
    atelier = creer_salle(capacite=8)

    reponse = client.post(
        "/reservations",
        json=reservation_valide(
            atelier["id"], debut=LENDEMAIN, fin=LENDEMAIN_FIN, effectif=9
        ),
    )

    assert reponse.status_code == 409
    assert reponse.json()["code"] == "capacite_depassee"


@pytest.mark.parametrize(
    ("surcharges", "champ"),
    [
        pytest.param({"demandeur": ""}, "demandeur", id="demandeur-vide"),
        pytest.param(
            {"demandeur": "x" * 81}, "demandeur", id="demandeur-81-caracteres"
        ),
        pytest.param({"effectif": 0}, "effectif", id="effectif-0"),
        pytest.param({"fin": DEBUT}, "fin", id="fin-egale-au-debut"),
        pytest.param(
            {"fin": "2027-01-11T08:00:00+01:00"}, "fin", id="fin-anterieure-au-debut"
        ),
    ],
)
def test_corps_mal_forme_rend_422(client, creer_salle, surcharges, champ) -> None:
    """Un corps hors bornes est refusé par le modèle d'entrée, avant tout accès à la base."""
    atelier = creer_salle()

    reponse = client.post(
        "/reservations", json=reservation_valide(atelier["id"], **surcharges)
    )

    assert reponse.status_code == 422
    assert reponse.json()["code"] == "validation"
    assert champ in reponse.text


def test_demandeur_de_80_caracteres_est_accepte(client, creer_salle) -> None:
    """La borne haute du demandeur passe : la longueur exacte est admise."""
    atelier = creer_salle()

    reponse = client.post(
        "/reservations",
        json=reservation_valide(
            atelier["id"], debut=LENDEMAIN, fin=LENDEMAIN_FIN, demandeur="x" * 80
        ),
    )

    assert reponse.status_code == 201


# --- L'effet de bord : la confirmation --------------------------------------


def test_une_reservation_acceptee_demande_une_confirmation(
    client, salle, envoi
) -> None:
    """Une création notifie une fois, au demandeur, avec l'identifiant rendu dans le message."""
    reponse = client.post("/reservations", json=reservation_valide(salle["id"]))

    assert reponse.status_code == 201
    assert len(envoi.appels) == 1
    demandeur, message = envoi.appels[0]
    assert demandeur == "Groupe A"
    assert str(reponse.json()["id"]) in message


def test_une_reservation_refusee_ne_demande_aucune_confirmation(
    client, creer_salle, creer_reservation, envoi
) -> None:
    """L'envoi vient après la vérification des règles : un refus n'en déclenche aucun."""
    atelier = creer_salle()
    creer_reservation(atelier["id"], debut=DEBUT, fin=FIN)
    envoi.appels.clear()  # la préparation a notifié, et ce n'est pas le sujet

    reponse = client.post(
        "/reservations",
        json=reservation_valide(atelier["id"], debut=APRES, fin=APRES_LA_FIN),
    )

    assert reponse.status_code == 409
    assert envoi.appels == []


# --- Lecture -----------------------------------------------------------------


def test_lecture_rend_la_reservation_et_son_contrat(
    client, creer_salle, creer_reservation
) -> None:
    """Un 200 rend la ressource demandée, avec les six champs du contrat."""
    atelier = creer_salle()
    creee = creer_reservation(atelier["id"])

    reponse = client.get(f"/reservations/{creee['id']}")

    assert reponse.status_code == 200
    corps = reponse.json()
    assert set(corps) == {"id", "salle_id", "debut", "fin", "demandeur", "effectif"}
    assert corps["demandeur"] == "Groupe A"
    assert corps["effectif"] == 6


def test_reservation_inconnue_rend_404_avec_detail(
    client, creer_salle, creer_reservation
) -> None:
    """Une réservation absente garde la clé detail seule, sans code métier."""
    atelier = creer_salle()
    creee = creer_reservation(atelier["id"])

    reponse = client.get(f"/reservations/{creee['id'] + 1}")

    assert reponse.status_code == 404
    assert set(reponse.json()) == {"detail"}


def test_la_liste_par_salle_ne_rend_que_sa_salle(client, creer_salle) -> None:
    """La partition par salle ne perd rien et ne duplique rien.

    Le test rejoue le jeu de données de la partie I.C, ligne pour ligne : deux
    réservations sur l'Atelier, une sur l'Amphithéâtre.
    """
    atelier = creer_salle(nom="Atelier", capacite=8)
    amphitheatre = creer_salle(nom="Amphithéâtre", capacite=60)

    attendues = set()
    for salle_id, debut, fin, demandeur, effectif in (
        (atelier["id"], DEBUT, FIN, "Groupe A", 6),
        (
            atelier["id"],
            "2027-01-11T14:00:00+01:00",
            "2027-01-11T17:00:00+01:00",
            "Groupe B",
            8,
        ),
        (amphitheatre["id"], LENDEMAIN, LENDEMAIN_FIN, "Groupe C", 40),
    ):
        reponse = client.post(
            "/reservations",
            json=reservation_valide(
                salle_id, debut=debut, fin=fin, demandeur=demandeur, effectif=effectif
            ),
        )
        assert reponse.status_code == 201
        if salle_id == atelier["id"]:
            attendues.add(reponse.json()["id"])

    reponse = client.get(f"/salles/{atelier['id']}/reservations")

    assert reponse.status_code == 200
    assert {reservation["id"] for reservation in reponse.json()} == attendues


def test_salle_inconnue_rend_404_et_non_une_liste_vide(client, creer_salle) -> None:
    """Une salle inconnue rend 404 : une liste vide dirait que la salle existe et n'a rien."""
    atelier = creer_salle()

    reponse = client.get(f"/salles/{atelier['id'] + 1}/reservations")

    assert reponse.status_code == 404


def test_salle_sans_reservation_rend_une_liste_vide(client, creer_salle) -> None:
    """Une salle connue et libre rend 200 et une liste vide, ce qui n'est pas un refus."""
    atelier = creer_salle()

    reponse = client.get(f"/salles/{atelier['id']}/reservations")

    assert reponse.status_code == 200
    assert reponse.json() == []


# --- Annulation --------------------------------------------------------------


def test_annulation_d_une_reservation_a_venir_rend_204_sans_corps(
    client, reservation_commencee, monkeypatch
) -> None:
    """Un 204 ne porte aucun corps, et c'est une propriété qu'on vérifie."""
    monkeypatch.setattr(horloge, "maintenant", lambda: INSTANT_AVANT_LE_DEBUT)

    reponse = client.delete(f"/reservations/{reservation_commencee['id']}")

    assert reponse.status_code == 204
    assert reponse.content == b""


def test_annulation_retire_la_reservation(
    client, reservation_commencee, monkeypatch
) -> None:
    """Après annulation, la ressource a disparu : la route de lecture rend 404."""
    monkeypatch.setattr(horloge, "maintenant", lambda: INSTANT_AVANT_LE_DEBUT)
    identifiant = reservation_commencee["id"]

    assert client.delete(f"/reservations/{identifiant}").status_code == 204

    assert client.get(f"/reservations/{identifiant}").status_code == 404


def test_annulation_apres_le_debut_rend_409(
    client, reservation_commencee, monkeypatch
) -> None:
    """Un groupe déjà dans la salle ne se fait pas déloger : le refus porte son code."""
    monkeypatch.setattr(horloge, "maintenant", lambda: INSTANT_APRES_LE_DEBUT)

    reponse = client.delete(f"/reservations/{reservation_commencee['id']}")

    assert reponse.status_code == 409
    assert reponse.json()["code"] == "annulation_tardive"


def test_annulation_a_l_instant_du_debut_rend_409(
    client, creer_salle, creer_reservation, monkeypatch
) -> None:
    """Au début, la réservation a commencé : l'annulation ne passe plus.

    L'instant figé est relu dans le corps rendu par la route, et non écrit en dur :
    le test ne suppose donc rien du repère dans lequel le pilote rend l'horodatage.
    """
    atelier = creer_salle()
    creee = creer_reservation(atelier["id"], debut=DEBUT, fin=FIN)
    monkeypatch.setattr(
        horloge, "maintenant", lambda: datetime.fromisoformat(creee["debut"])
    )

    reponse = client.delete(f"/reservations/{creee['id']}")

    assert reponse.status_code == 409
    assert reponse.json()["code"] == "annulation_tardive"


def test_annulation_inconnue_rend_404(client, creer_salle, creer_reservation) -> None:
    """Une réservation absente rend 404, pas un 204 silencieux."""
    atelier = creer_salle()
    creee = creer_reservation(atelier["id"])

    reponse = client.delete(f"/reservations/{creee['id'] + 1}")

    assert reponse.status_code == 404
    assert set(reponse.json()) == {"detail"}


def test_une_plage_annulee_se_reserve_a_nouveau(
    client, creer_salle, creer_reservation, monkeypatch
) -> None:
    """Annuler libère la plage : la même plage se réserve à nouveau, en 201."""
    monkeypatch.setattr(horloge, "maintenant", lambda: INSTANT_AVANT_LE_DEBUT)
    atelier = creer_salle()
    premiere = creer_reservation(atelier["id"], debut=DEBUT, fin=FIN)

    assert client.delete(f"/reservations/{premiere['id']}").status_code == 204

    reponse = client.post(
        "/reservations", json=reservation_valide(atelier["id"], debut=DEBUT, fin=FIN)
    )

    assert reponse.status_code == 201
```

Trois remarques sur ce fichier, qui valent mieux que le commenter ligne à ligne.

Le gel de l'horloge est présent dans tous les tests d'annulation, sans exception, et le `monkeypatch` remet la vraie horloge à la fin de chaque test : c'est la raison pour laquelle `horloge.maintenant` s'appelle ainsi et non `datetime.now()`. Une suite qui lirait la vraie horloge serait verte en décembre 2026 et rouge en janvier 2027, à la date même du jeu de données.

L'instant figé de la borne exacte n'est pas écrit en dur : il est relu dans le corps rendu par la route. C'est ce qui rend ce test solide contre une pile qui ne rendrait pas l'horodatage dans le même repère. Écrire `2027-01-11T09:00:00+01:00` en dur aurait rendu le test juste ici et faux ailleurs.

Les identifiants absents se déduisent de ceux des lignes créées, `atelier["id"] + 1`, plutôt que d'un `999` sorti de nulle part. Un identifiant inventé ne vient pas du sujet, et il peut, un jour, désigner une vraie ligne.

### H. Les trois campagnes

```bash
python -m pytest                                          # la campagne de travail
python -m pytest --cov=app --cov-branch --cov-report=term-missing   # le rapport de couverture
python -m pytest -m "not lent"                             # ce qui tournera dans le pipeline
```

La deuxième est celle qui rend le rapport de la partie IV. La troisième sélectionne comme le fera la CI du TP suivant : le marqueur `lent` est déclaré, et `--strict-markers` garantit qu'une faute de frappe dans `-m` fait échouer la commande au lieu de tout sélectionner.

<a id="13-iii-ce-que-chaque-test-prouve"></a>

## III. Ce que chaque test prouve, et ce qu'il ne prouve pas

Les 52 tests se répartissent en 38 fonctions, dont 5 paramétrées qui portent 19 cas.

### A. Niveau unitaire

| Test | Il prouve | Il ne prouve pas |
| --- | --- | --- |
| `test_chevauchement`, 6 cas | la règle rend le verdict attendu sur les quatre recouvrements et les deux contacts de borne | que la route l'appelle, ni que les bornes qu'elle reçoit sont justes : la fonction reçoit des instants déjà corrects |
| `test_la_regle_ne_depend_pas_de_l_ordre_des_deux_plages` | le verdict est le même si l'on échange les deux plages | que les quatre formes de recouvrement sont bien celles-là : c'est le test paramétré qui le dit |
| `test_en_utc_convertit_un_instant_qui_porte_son_decalage` | un instant qui porte son décalage est ramené au même instant, en UTC | ce qui arrive quand le décalage a été perdu au stockage |
| `test_en_utc_etiquete_un_horodatage_sans_decalage_sans_le_deplacer` | le type est réparé sans déplacer l'heure murale | que l'instant obtenu soit juste : le test suivant dit qu'il ne l'est pas |
| `test_en_utc_ne_repare_que_le_type_pas_l_instant` | un horodatage nu, lu comme UTC, est décalé d'une heure sur un jeu en `+01:00` | quel pilote ou quelle déclaration de colonne produit un horodatage nu : c'est mesuré, pas testé |
| `test_en_utc_rend_la_comparaison_possible` | la comparaison lève sans le helper, et passe avec | que la route emploie le helper : la mutation le montre, aucun test ne l'affirme |
| `test_adaptateur_http_envoie_le_corps_attendu` | l'adaptateur vise l'adresse reçue et envoie le corps promis | qu'une création déclenche l'envoi, ni que le réseau accepte : le transport est remplacé |

### B. Niveau intégration

| Test | Il prouve | Il ne prouve pas |
| --- | --- | --- |
| `test_reservations_de_la_salle_filtre_et_ordonne` | la requête ne rend que la salle demandée, triée par début | que la route de liste l'emploie, ni le comportement sur un gros volume |
| `test_deux_reservations_au_meme_debut_dans_la_meme_salle_sont_refusees_par_la_base` | la contrainte d'unicité arrête le doublon exact, au niveau de la table | le chevauchement d'une minute, ni que la route traduise le refus en 409 |

### C. Niveau API, routes de salle

| Test | Il prouve | Il ne prouve pas |
| --- | --- | --- |
| `test_la_liste_part_d_une_base_vide` | chaque test part d'une base neuve | que la base de production soit vide, ce qui n'a aucun sens |
| `test_la_liste_rend_les_salles_creees` | la liste rend les salles posées, sans affirmer d'ordre | la pagination et les filtres, absents du contrat |
| `test_creation_rend_201_son_contrat_et_son_adresse` | le 201 porte les trois clés, leurs valeurs, et l'en-tête `Location` | que l'adresse annoncée soit suivie et réponde |
| `test_corps_mal_forme_rend_422`, 4 cas | un corps hors bornes est refusé sous l'enveloppe `validation` | le message exact, qui n'est pas contractuel |
| `test_les_bornes_acceptees_rendent_201`, 2 cas | 60 caractères et 500 places passent | quoi que ce soit sur les valeurs intermédiaires |

### D. Niveau API, routes de réservation

| Test | Il prouve | Il ne prouve pas |
| --- | --- | --- |
| `test_creation_rend_201_son_contrat_et_son_adresse` | le 201 porte les six clés et l'en-tête `Location` | que la ligne soit écrite : le test suivant s'en charge |
| `test_une_reservation_acceptee_est_relue_par_la_route_de_lecture` | un 201 correspond à une ligne relisible par `GET` | que la ligne survive à un redémarrage |
| `test_salle_inconnue_rend_404` | une salle absente rend 404, avec la clé `detail` seule | que la clé étrangère soit en cause : la base de test ne l'impose pas |
| `test_plage_qui_chevauche_dans_la_meme_salle_rend_409` | le code refuse le chevauchement, sous le code `salle_indisponible` | lequel des deux garde-fous a répondu, du code ou de la contrainte |
| `test_la_meme_plage_dans_une_autre_salle_rend_201` | le chevauchement ne compte que dans une même salle | qu'une salle de capacité suffisante soit choisie pour un gros effectif |
| `test_un_contact_de_borne_n_est_pas_un_conflit`, 2 cas | les deux contacts de borne passent, un groupe entrant quand l'autre sort | que la règle soit juste partout : c'est le test unitaire qui l'épuise |
| `test_la_borne_rendue_est_l_instant_recu` | la borne rendue est le même instant que celle reçue | dans quel repère elle est écrite : la comparaison porte sur l'instant |
| `test_effectif_egal_a_la_capacite_rend_201` | l'égalité avec la capacité est admise | les effectifs intermédiaires |
| `test_effectif_au_dela_de_la_capacite_rend_409` | un cran au-dessus est refusé, sous `capacite_depassee` | l'ordre des refus quand deux règles sont violées à la fois |
| `test_corps_mal_forme_rend_422`, 5 cas | cinq corps hors bornes sont refusés sous `validation` | le message, ni l'ordre des erreurs quand plusieurs champs sont faux |
| `test_demandeur_de_80_caracteres_est_accepte` | la longueur exacte de 80 est admise | la même borne sur les autres champs, qui ont leurs propres tests |
| `test_une_reservation_acceptee_demande_une_confirmation` | une création envoie exactement un message, au demandeur, avec l'identifiant | que le message soit reçu : le transport est doublé |
| `test_une_reservation_refusee_ne_demande_aucune_confirmation` | un refus par chevauchement n'envoie rien | ce que fait un refus pour cause de capacité : le même chemin, non doublé |
| `test_lecture_rend_la_reservation_et_son_contrat` | un 200 rend les six clés et leurs valeurs | que la lecture soit filtrée par un droit, absent du contrat |
| `test_reservation_inconnue_rend_404_avec_detail` | une réservation absente rend 404 avec `detail` seule | qu'un identifiant d'une autre salle rende autre chose qu'un 200 |
| `test_la_liste_par_salle_ne_rend_que_sa_salle` | la partition par salle ne perd rien et ne duplique rien | l'ordre de la liste, que le contrat ne promet pas |
| `test_salle_inconnue_rend_404_et_non_une_liste_vide` | une salle absente rend 404 et non une liste vide | rien de plus : ce test existe pour distinguer deux réponses voisines |
| `test_salle_sans_reservation_rend_une_liste_vide` | une salle libre rend 200 et une liste vide | que la liste vide soit distinguée d'une erreur par un client |
| `test_annulation_d_une_reservation_a_venir_rend_204_sans_corps` | un 204 ne porte aucun corps | que le corps soit refusé par un client qui en attendait un |
| `test_annulation_retire_la_reservation` | après annulation, la lecture rend 404 | que la ligne soit effacée plutôt qu'archivée |
| `test_annulation_apres_le_debut_rend_409` | un début passé ferme l'annulation, sous `annulation_tardive` | ce qui se passe exactement pendant la réservation |
| `test_annulation_a_l_instant_du_debut_rend_409` | au début, la réservation compte comme commencée | la même borne si le socle rendait un horodatage nu : voir la mesure de la partie II.E |
| `test_annulation_inconnue_rend_404` | une réservation absente rend 404, pas 204 | qu'une annulation en double rende autre chose : c'est le cas d'après qui le couvre |
| `test_une_plage_annulee_se_reserve_a_nouveau` | annuler libère la plage pour la même salle | que la libération soit visible d'un autre processus avant la fin de la transaction |

<a id="13-iv-la-couverture-attendue"></a>

## IV. La couverture attendue, et ce qu'elle ne voit pas

### A. Le rapport mesuré

Mesuré sur la pile de référence, avec `--cov=app --cov-branch --cov-report=term-missing` :

```
Name                           Stmts   Miss Branch BrPart  Cover   Missing
--------------------------------------------------------------------------
app/__init__.py                    0      0      0      0   100%
app/config.py                      5      1      0      0    80%   11
app/db/__init__.py                 0      0      0      0   100%
app/db/init.py                     9      3      2      1    64%   13-14, 18
app/db/session.py                  8      2      0      0    75%   17-18
app/erreurs.py                    12      0      0      0   100%
app/main.py                       24      2      0      0    92%   25-26
app/models/__init__.py             3      0      0      0   100%
app/models/reservation.py         36      1      4      1    95%   50
app/models/salle.py               17      0      0      0   100%
app/routers/__init__.py            0      0      0      0   100%
app/routers/reservations.py       38      0      8      0   100%
app/routers/salles.py             18      0      0      0   100%
app/services/__init__.py           0      0      0      0   100%
app/services/horloge.py            7      1      2      0    89%   13
app/services/notification.py      13      1      0      0    92%   32
app/services/reservations.py      35      3      8      0    93%   60-62
--------------------------------------------------------------------------
TOTAL                            225     14     24      2    94%
```

Votre rapport ne sera pas identique au chiffre près : il dépend de la longueur de vos docstrings, de vos constantes, et du découpage de vos fonctions. Ce qui doit se retrouver, c'est la forme. Les routes, les modèles et les services métier à 100 pour cent ; les portes du socle, celles qui ne servent qu'au démarrage ou qui sont remplacées dans les tests, incomplètes ; et chaque ligne manquante nommable par une phrase.

Neuf fichiers sur dix-sept sont ici à 100 pour cent, et les huit autres portent chacun une à trois instructions qu'on peut nommer. Un rapport où tout serait à 100 pour cent serait le signe que quelque chose n'est pas mesuré, pas le signe d'un bon travail.

### B. Les quatorze instructions manquantes, regroupées en huit endroits

| Fichier, lignes | Ce que la ligne fait | Pourquoi elle n'est pas couverte |
| --- | --- | --- |
| `app/config.py` 11 | rend l'adresse d'envoi configurée | la doublure remplace la fabrique du service entier, donc le réglage n'est jamais lu |
| `app/db/init.py` 13 à 14, 18 | crée le schéma et le dossier de données, et sert de point d'entrée | les tests bâtissent le schéma depuis les métadonnées SQLModel, sans passer par ce module |
| `app/db/session.py` 17 à 18 | ouvre une session sur le moteur de l'application | la dépendance est remplacée dans tous les tests, c'est la règle de l'isolation |
| `app/main.py` 25 à 26 | crée le schéma au démarrage de l'application | le client de test est créé sans `with`, donc le `lifespan` ne s'exécute pas |
| `app/models/reservation.py` 50 | refuse un corps dont une borne porte un décalage et l'autre non | aucun test n'envoie ce mélange : il n'est pas dans la table des bornes du sujet |
| `app/services/horloge.py` 13 | lit l'heure courante | la vraie horloge n'est jamais appelée, tous les tests d'annulation la remplacent |
| `app/services/notification.py` 32 | choisit le service d'envoi par défaut | la doublure remplace la fabrique |
| `app/services/reservations.py` 60 à 62 | traduit une violation de contrainte en refus métier | la vérification de chevauchement intervient avant l'écriture, donc la contrainte n'est jamais atteinte par la route |

Aucune de ces huit lignes n'est un défaut, et c'est ce qui les rend intéressantes : toutes sont du code qui ne s'exécute que hors des tests, ou qui n'existe que pour le cas qu'un seul test oublie. La dernière est la plus instructive. Le garde-fou de table et le garde-fou de code se recouvrent, et le second rend le premier inatteignable. Le test d'intégration prouve que la contrainte existe ; aucun test ne prouve plus qu'elle est nécessaire, et c'est exact, puisqu'elle ne l'est pas.

### C. Ce que la mesure ne voit pas, même à cent pour cent

Une couverture complète ne dirait rien des six points suivants, et les nommer vaut mieux que de viser le chiffre.

1. `horloge.maintenant()` n'est jamais exécutée. Un défaut dans sa propre lecture, un fuseau oublié par exemple, traverserait toute la suite sans être vu, puisque tous les tests d'annulation remplacent la fonction.
2. L'adresse d'envoi configurée n'est jamais lue. Une adresse fausse en production ne ferait rougir aucun test.
3. Rien ne mesure l'application démarrée. Le `lifespan` n'est exécuté par aucun test, volontairement, et le marqueur `lent` est vide : la suite ne prouve pas que l'application démarre.
4. La base de test n'impose pas les clés étrangères. Une réservation qui désignerait une salle absente serait acceptée ici, et refusée sur une base qui active le contrôle. Aucun test ne couvre cet écart.
5. Rien ne mesure deux requêtes simultanées. La contrainte d'unicité est prouvée seule, jamais sous concurrence, et rien ne dit ce que deux créations simultanées produisent : deux refus, un refus et une création, ou une erreur non traduite.
6. La traduction d'une violation de contrainte en refus métier n'est jamais exercée, puisque le contrôle de chevauchement la précède. C'est la ligne 60 à 62 du tableau précédent, et c'est le seul chemin d'erreur du socle qu'aucun test ne traverse.

Les points 3 et 6 se refermeront au TP suivant : le test de sonde y démarre l'application, et le jalon de déploiement y fait tourner la suite dans un conteneur, sur une base qui n'est plus en mémoire.

<a id="13-v-ce-que-le-tp-suivant-reprend"></a>

## V. Ce que le TP suivant reprend

Le TP-03, `cours-qualite-logicielle-cicd/11-TP-03-industrialisation.md`, part de ce dépôt et l'écrit dans sa première phrase : votre service répond, et une suite de tests le prouve. Il ne vous demande pas une route de plus. Il reprend donc cet état, et voici lequel, exactement.

1. L'arborescence `tests/` telle qu'elle est livrée, sans un fichier déplacé. Son pipeline lance la suite en troisième contrôle, après le linter et le vérificateur de types, par `python -m pytest --cov=app --cov-report=term-missing --cov-report=xml`.
2. Le `pyproject.toml` reste en place. Le TP-03 y ajoute les tables `[tool.mypy]` et `[tool.ruff]` à côté de `[tool.pytest.ini_options]`, qui porte déjà `testpaths`, `pythonpath` et `--strict-markers`. Retirer `--strict-markers` rendrait un `-m` mal orthographié silencieusement inoffensif, ce qui est pire qu'une erreur.
3. La commande `python -m pytest` doit rendre vert depuis la racine d'un clone neuf, sans variable d'environnement et sans préparation : c'est l'une des trois commandes que le rendu du TP-03 exige.
4. Le rapport de couverture en XML devient l'artefact du pipeline, publié même quand la suite échoue. Aucun seuil bloquant n'est demandé, et cette suite n'en introduit aucun : c'est la position du TP-03, et un seuil posé maintenant ferait échouer le pipeline sur du code qui n'existe pas encore.
5. `python -m ruff check .` et `python -m ruff format --check .` couvrent aussi `tests/`. Cette suite passe les deux, vérifié avec ruff 0.17.6 : aucun code inutile, aucun fichier à reformater. Le livrer dans un autre état ferait rougir le jalon 1 du TP-03 sur du code que vous n'avez pas écrit.
6. La doublure d'envoi, `tests/doublures.py`, et la fixture `autouse` qui la pose. Sans elles, chaque création de réservation tenterait un appel HTTP réel, et le pipeline échouerait sur une connexion refusée. C'est ce qui rend la suite exécutable dans un conteneur sans réseau.
7. L'horloge gelée, dans tous les tests d'annulation. C'est ce qui rend la suite utilisable dans un pipeline qui tournera des mois après son écriture : le jeu de données de 2027 est comparé à des instants figés, jamais à l'heure réelle.
8. Les marqueurs `api` et `lent`, déclarés tous les deux. `-m "not lent"` sélectionne aujourd'hui la totalité de la suite, et sélectionnera demain tout sauf le test qui démarre le serveur. C'est la place que le TP-03 remplit, à son jalon de sonde.

Ce que le TP-03 changera dans cette suite, en revanche, est nommé d'avance : le test qui démarre `uvicorn` et interroge la sonde portera le marqueur `lent`, il sera le premier à exécuter le `lifespan`, et il refermera les deux lignes de `app/main.py` que cette suite laisse découvertes. Aucun autre test de ce fichier n'a besoin de changer pour cela.

---

[← Chapitre précédent](12-TP-02-suite-tests.md) · [Sommaire](Readme.md) · [Chapitre suivant →](A-Glossaire-et-ressources.md)
