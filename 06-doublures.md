[← Chapitre précédent](05-fixtures.md) · [Sommaire](Readme.md) · [Chapitre suivant →](07-tests-integration.md)

# 06 - Doublures de test

## Objectifs

Le chapitre précédent a posé les fixtures et les fabriques. Reste le collaborateur
qu'aucune préparation ne rend utilisable, parce qu'il est lent, instable, ou hors
du périmètre du test. Ce chapitre nomme les façons de le remplacer, et mesure ce
que chacune retire à la preuve.

À l'issue de ce chapitre, vous serez capable de :

- nommer cinq doublures et l'intention de chacune ;
- employer `patch` et `monkeypatch` au bon endroit ;
- remplacer une horloge, un envoi de courriel et un appel HTTP ;
- affirmer une interaction sans sur-spécifier l'implémentation ;
- dire ce qu'un test doublé ne prouve plus.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. Cinq doublures, cinq intentions](#06-i-cinq-doublures-cinq-intentions)
- [II. `unittest.mock` et `monkeypatch`](#06-ii-unittest-mock-et-monkeypatch)
- [III. Remplacer une horloge, un envoi de courriel, un appel HTTP](#06-iii-remplacer-une-horloge-un-envoi-de-courriel-un-appel-http)
- [IV. Vérifier une interaction sans sur-spécifier](#06-iv-verifier-une-interaction-sans-sur-specifier)
- [V. Ce que la doublure ne prouve plus](#06-v-ce-que-la-doublure-ne-prouve-plus)
- [Exercices](#06-exercices)

<a id="06-i-cinq-doublures-cinq-intentions"></a>

## I. Cinq doublures, cinq intentions

Une doublure prend la place d'un collaborateur le temps d'un test. Toutes se
ressemblent à l'écran : un objet passé là où le code attend le vrai. Ce qui les
sépare est ce qu'elles rendent au test, donc ce que le test peut en conclure.

### A. Dummy, stub, fake, spy, mock

Les cinq mots viennent de la littérature du test, pas de la bibliothèque
standard : `unittest.mock` n'en connaît qu'un, `Mock`.

| Doublure | Intention | Ce qu'elle rend au test | Dans le socle |
| --- | --- | --- | --- |
| bouchon factice (dummy) | remplir une place dans une signature | rien : elle existe pour que l'appel soit possible | une session passée à une fonction qui ne la lit jamais |
| bouchon (stub) | rendre une réponse fixée d'avance | une valeur, sans logique | une horloge figée qui rend toujours neuf heures |
| faux (fake) | tenir lieu d'implémentation, en plus simple mais qui fonctionne | un comportement crédible et complet | `EnvoiEnregistre`, qui retient les messages au lieu de les envoyer |
| espion (spy) | enregistrer les appels, puis laisser faire l'original | la trace de ce qui a été demandé | un enrobage de `envoyer_confirmation` qui note puis délègue |
| simulacre (mock) | attendre des appels précis et échouer si l'attente n'est pas tenue | un verdict sur l'interaction | `MagicMock` et ses assertions `assert_called_*` |

![Cinq doublures en trois colonnes : ce que chacune rend au test et ce qu'elle ne prouve pas, du bouchon factice au simulacre](assets/doublures-taxonomie.svg)

La différence qui compte est entre le faux et le simulacre. Un faux se comporte :
il retient, et le test l'interroge après coup comme il interrogerait le vrai service
par un journal. Un simulacre attend, et échoue dès que la réalité s'écarte de sa
liste d'appels prévus.

> 💡 Choisir la plus faible qui suffit. Un faux couvre la plupart des tests de route ;
> un simulacre ne se justifie que pour affirmer aussi qu'un appel n'a pas eu lieu.

### B. Nommer la doublure qu'on emploie

Un test qui déclare `service = Mock()` ne dit rien de ce qu'il remplace : le
relecteur doit ouvrir le code de production pour savoir si le vrai service est
encore là. Trois gestes tiennent dans le nom : nommer la doublure par son intention
(`envoi_enregistre`, `horloge_figee`), nommer la fabrique qui l'installe, et dire
en tête du module de doublures ce qui n'est plus réel dans les tests qui
l'emploient.

<a id="06-ii-unittest-mock-et-monkeypatch"></a>

## II. `unittest.mock` et `monkeypatch`

`unittest.mock` construit des doublures et sait les poser ; `monkeypatch` est une
fixture de pytest qui remplace un attribut puis le remet en place. Le second est
plus simple, le premier plus outillé, et le piège est commun : le remplacement doit
porter sur l'endroit où le code regarde.

### A. `patch`, `Mock`, `MagicMock`, `autospec`

`Mock` accepte tout : n'importe quel attribut, n'importe quel appel, avec n'importe
quels arguments. `MagicMock` ajoute les méthodes particulières, donc il remplace
aussi un gestionnaire de contexte. `patch` installe une doublure à la place d'un
nom, et la retire à la sortie du bloc.

Le point délicat est l'emplacement : la cible doit être la référence lue au moment
de l'appel, pas l'endroit où la fonction est définie. Le routeur écrit
`notification.service_par_defaut().envoyer_confirmation(...)` (section III.B) : il
lit l'attribut sur le module à chaque appel, et c'est ce module qu'il faut
remplacer.

```python
def test_envoi_appele(client):
    with patch.object(reservations.notification, "service_par_defaut") as fabrique:
        client.post("/reservations", json={...})

    fabrique.return_value.envoyer_confirmation.assert_called_once()
```

Écrivez plutôt `from app.services.notification import service_par_defaut` dans le
routeur, et ce remplacement n'aura plus aucun effet : le nom est lié au chargement
du module. C'est l'erreur la plus fréquente, et elle est silencieuse : le test
passe, l'appel réel a eu lieu.

`autospec` corrige l'autre défaut. Une doublure ordinaire accepte une signature
fausse : appelez `envoyer_confirmation(destinataire=...)` quand la méthode attend
`demandeur`, et le simulacre enregistre sans broncher. Le test est vert, la
production casse au premier envoi réel.

```python
doublure = create_autospec(ServiceNotificationHttp, instance=True)
doublure.envoyer_confirmation(destinataire="Camille")  # TypeError : signature
```

### B. `monkeypatch` : attribut, variable d'environnement, horloge

`monkeypatch` fait la même chose en plus court, et défait tout à la fin du test, même
s'il échoue. Trois usages, qui sont les trois du socle.

**Un attribut de module**, quand la cible est un objet Python et non un chemin :
`monkeypatch.setattr(notification, "service_par_defaut", lambda: envoi)` remplace la
fabrique par une fonction qui rend le faux, et la retire à la fin du test.

**Une variable d'environnement.** Un réglage lu à chaque appel reste surchargeable :
la fonction de lecture tient en une ligne, `os.environ.get("URL_NOTIFICATION", ...)`,
et `monkeypatch.setenv` la pose pour la durée du test. Un réglage lu au chargement du
module, lui, ne se surcharge plus si le module est déjà importé.

**L'horloge**, la plus discrète des dépendances : `datetime.now()` appelé dans le
corps d'une fonction ne se remplace pas de l'extérieur, alors que la même ligne
sortie dans un module se remplace.

```python
# app/services/horloge.py
def maintenant() -> datetime:
    """Horodatage courant, avec son décalage horaire."""
    return datetime.now().astimezone()
```

Le routeur appelle `horloge.maintenant()` et non `maintenant()` : c'est cette
écriture qui rend le remplacement possible.

<a id="06-iii-remplacer-une-horloge-un-envoi-de-courriel-un-appel-http"></a>

## III. Remplacer une horloge, un envoi de courriel, un appel HTTP

Trois dépendances du socle méritent une doublure : l'horloge rend le test dépendant
du jour où on l'exécute, le service d'envoi ne doit jamais partir depuis une
campagne, et le client HTTP (protocole de transfert hypertexte) dépend d'un serveur
qu'on ne possède pas.

### A. Le temps figé

Le contrat porte une règle datée : une réservation dont la plage a commencé ne peut
plus être annulée, et le refus rend 409 `annulation_tardive`.

```python
# app/routers/reservations.py
@router.delete("/reservations/{reservation_id}", status_code=status.HTTP_204_NO_CONTENT)
def annuler_reservation(reservation_id: int, session: Session = Depends(get_session)) -> None:
    reservation = session.get(Reservation, reservation_id)
    # la 404 d'une réservation inconnue est écrite juste avant
    if reservation.debut <= horloge.maintenant():
        raise RefusMetier("annulation_tardive", "Une réservation dont la plage a commencé ne peut plus être annulée.")
    session.delete(reservation)
    session.commit()
```

Un test qui prendrait `datetime.now()` pour fabriquer sa donnée dirait seulement que
la règle tient aujourd'hui : passé la date choisie, il basculerait d'un côté ou de
l'autre de la borne sans qu'une ligne ait changé. Le temps se fixe des deux côtés,
la donnée et l'horloge. Une date naïve, sans décalage, fait lever `TypeError` à la
comparaison : le défaut est dans la donnée ou dans le modèle, et le corriger dans le
test ne fait que déplacer l'erreur.

```python
# tests/api/test_reservations.py
def reserver(client, debut: str, fin: str) -> dict:
    """Crée une réservation valide et rend le corps de la réponse."""
    corps = {"salle_id": 1, "debut": debut, "fin": fin, "demandeur": "Camille", "effectif": 4}
    reponse = client.post("/reservations", json=corps)
    assert reponse.status_code == 201
    return reponse.json()


def test_annulation_refusee_apres_le_debut(client, monkeypatch):
    reservation = reserver(client, "2027-01-11T09:00:00+01:00", "2027-01-11T11:00:00+01:00")
    monkeypatch.setattr(
        horloge, "maintenant", lambda: datetime.fromisoformat("2027-01-11T10:00:00+01:00")
    )

    reponse = client.delete(f"/reservations/{reservation['id']}")

    assert reponse.status_code == 409
    assert reponse.json()["code"] == "annulation_tardive"
```

### B. Le service de notification et le client HTTP

Le socle envoie une confirmation quand une réservation est créée. Envoyer n'est pas
le sujet de la route : la route décide d'envoyer, quelqu'un d'autre sait envoyer.
D'où une interface d'une seule méthode.

```python
# app/services/notification.py
class ServiceNotification(Protocol):
    """Ce que la route attend d'un service d'envoi, et rien de plus."""

    def envoyer_confirmation(self, demandeur: str, message: str) -> None: ...


@dataclass(frozen=True)
class ServiceNotificationHttp:
    """Implémentation réelle : un appel HTTP vers le service d'envoi."""

    url: str

    def envoyer_confirmation(self, demandeur: str, message: str) -> None:
        reponse = httpx.post(
            self.url, json={"destinataire": demandeur, "message": message}, timeout=5.0
        )
        reponse.raise_for_status()


def service_par_defaut() -> ServiceNotification:
    """Rend le service configuré, lu à chaque appel."""
    return ServiceNotificationHttp(url=settings.url_notification())
```

Après `session.commit()`, la route pose l'en-tête `Location` puis appelle
`notification.service_par_defaut().envoyer_confirmation(demandeur, message)`. Le
faux tient cette interface entière tout en retenant ce qu'on lui demande.

```python
# tests/doublures.py
class EnvoiEnregistre:
    """Faux service d'envoi : il retient les messages, et n'envoie rien."""

    def __init__(self) -> None:
        self.appels: list[tuple[str, str]] = []

    def envoyer_confirmation(self, demandeur: str, message: str) -> None:
        self.appels.append((demandeur, message))
```

Reste l'adaptateur, que le faux ne couvre pas. Son test remplace le client HTTP, un
cran plus bas : l'adresse visée et le corps envoyé sont ce qu'on vérifie, et rien ne
sort sur le réseau.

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

Le chemin reste réel jusqu'au client HTTP : seul le transport est remplacé, et c'est
la limite exacte du faux de la route.

<a id="06-iv-verifier-une-interaction-sans-sur-specifier"></a>

## IV. Vérifier une interaction sans sur-spécifier

Une doublure permet d'affirmer qu'un appel a eu lieu. Tout l'art est de choisir ce
qu'on affirme : trop peu, le test ne dit rien ; trop, il gèle une implémentation et
cassera au premier remaniement.

### A. Ce qu'on affirme d'un appel

Trois propriétés sont du contrat : le nombre d'appels, le destinataire, et le fait
que le message porte l'identifiant de la réservation créée. Le reste est de la
formulation.

```python
def test_reservation_notifiee(client, monkeypatch):
    envoi = EnvoiEnregistre()
    monkeypatch.setattr(notification, "service_par_defaut", lambda: envoi)
    reponse = client.post("/reservations", json={...})

    assert reponse.status_code == 201
    assert len(envoi.appels) == 1
    demandeur, message = envoi.appels[0]
    assert demandeur == "Camille"
    assert str(reponse.json()["id"]) in message
```

La version qui affirme la phrase entière, `assert_called_once_with("Camille",
"Réservation 12 enregistrée le 11/01/2027 à 09:00.")`, casse à quatre occasions sans
rapport avec la règle testée : une reformulation du message, un changement de format
de date, un identifiant différent parce que la base de test contient une ligne de
plus, et le passage de la route aux arguments nommés.

### B. Le mock bavard qui casse à chaque refactor

Le simulacre accepte tout, donc il enregistre exactement la forme de l'appel, et une
assertion écrite dessus fige cette forme, y compris ce qui n'a aucune importance.

```python
def test_reservation_notifiee_mock(client):
    with patch("app.routers.reservations.notification.service_par_defaut") as fabrique:
        client.post("/reservations", json={...})

    fabrique.return_value.envoyer_confirmation.assert_called_once_with(
        demandeur="Camille",
        message="Réservation 1 enregistrée le 11/01/2027 à 09:00.",
        session=ANY,
    )
```

Le paramètre `session` n'existe pas dans l'interface : le simulacre l'accepte quand
même, et l'assertion passe. Le jour où `demandeur` devient `nom_demandeur`, elle
échoue alors que le comportement est identique et le contrat tenu : un test qui
échoue sur un renommage interne apprend à ne plus croire ses rouges.

Trois remèdes : affirmer par propriétés et décomposer `call_args` ; préférer un faux
qui enregistre, lequel ignore la forme de l'appel ; poser `autospec`, qui refuse les
arguments absents de la signature.

<a id="06-v-ce-que-la-doublure-ne-prouve-plus"></a>

## V. Ce que la doublure ne prouve plus

Une doublure retire du réel, et ce qu'elle retire n'est plus prouvé par le test qui
l'emploie. Le savoir ne suffit pas, il faut l'écrire : c'est le genre de vide qui se
remplit de confiance.

- **L'adaptateur n'a pas tourné.** Un faux service d'envoi prouve que la route
  décide d'envoyer ; il ne prouve ni l'adresse visée, ni le corps HTTP, ni que le
  service distant l'accepte.
- **Aucune panne n'est simulée.** Le faux ne lève jamais. Or l'envoi réel peut
  échouer après l'enregistrement : la réservation existe, la confirmation n'est
  jamais partie, personne ne le sait. Cette décision relève du métier, pas du test.
- **La doublure peut dériver, et la séquence réelle n'est pas vérifiée.** Rien
  n'oblige un faux écrit à la main à suivre l'interface quand elle change, et il
  enregistre des appels sans leur ordre dans une transaction.

Ce qui reste prouvé n'est pas rien : le code appelle ce qu'il doit appeler, avec ce
qu'il doit transmettre. Le monde extérieur, lui, n'est pas convoqué.

> ⚠️ Un test doublé n'est pas une preuve d'intégration. Avant de livrer, demandez
> quelle part du chemin réel une campagne entièrement doublée laisse intacte.

<a id="06-exercices"></a>

## Exercices

### Exercice 11 - Remplacer l'envoi de notification par une doublure

La route `POST /reservations` enregistre une réservation puis appelle
`notification.service_par_defaut().envoyer_confirmation(demandeur, message)`.

Écrivez trois tests, sans modifier une ligne du code de production : une réservation
valide rend 201 et le service a reçu exactement un appel, adressé au demandeur ; le
message porte l'identifiant rendu par l'API ; une réservation refusée pour
dépassement de capacité, donc en 409, ne déclenche aucun envoi. Ajoutez une phrase
qui dit pourquoi vous n'affirmez pas le texte complet du message.

<details>
<summary>Corrigé - Exercice 11</summary>

Les fixtures `client` (base en mémoire, session remplacée) et `salle_id` viennent du
socle du module précédent ; le chapitre suivant les détaille.

**La doublure** est un faux, pas un simulacre : il tient l'interface entière.

```python
# tests/doublures.py
class EnvoiEnregistre:
    """Faux service d'envoi : il retient les messages, et n'envoie rien."""

    def __init__(self) -> None:
        self.appels: list[tuple[str, str]] = []

    def envoyer_confirmation(self, demandeur: str, message: str) -> None:
        self.appels.append((demandeur, message))
```

**Les trois tests.** La requête est écrite une fois, dans une fonction que chaque
test surcharge.

```python
# tests/api/test_reservations.py
@pytest.fixture(name="envoi")
def fixture_envoi(monkeypatch):
    envoi = EnvoiEnregistre()
    monkeypatch.setattr(notification, "service_par_defaut", lambda: envoi)
    return envoi


def poster(client, salle_id, effectif: int = 4):
    corps = {"salle_id": salle_id, "demandeur": "Camille", "effectif": effectif,
             "debut": "2027-01-11T09:00:00+01:00", "fin": "2027-01-11T11:00:00+01:00"}
    return client.post("/reservations", json=corps)


def test_reservation_valide_notifie_une_fois(client, salle_id, envoi):
    reponse = poster(client, salle_id)
    assert reponse.status_code == 201
    assert len(envoi.appels) == 1
    assert envoi.appels[0][0] == "Camille"


def test_message_porte_l_identifiant_cree(client, salle_id, envoi):
    identifiant = poster(client, salle_id).json()["id"]
    assert str(identifiant) in envoi.appels[0][1]


def test_refus_de_capacite_n_envoie_rien(client, salle_id, envoi):
    reponse = poster(client, salle_id, effectif=9)
    assert reponse.status_code == 409
    assert reponse.json()["code"] == "capacite_depassee"
    assert envoi.appels == []
```

**Pourquoi le texte complet n'est pas affirmé.** La phrase du message est une
décision de rédaction, pas une règle du service : elle peut changer sans qu'un
comportement change. Le demandeur et l'identifiant sont des faits du contrat, la
tournure non.

**Ce que ce corrigé ne prouve pas.** L'envoi réel n'a pas eu lieu : le corps HTTP et
l'adresse visée restent couverts par le test de l'adaptateur, section III.B.

</details>

### Exercice 12 - Remplacer un mock bavard par un fake

Voici un test qui passe, et qui cassera pour de mauvaises raisons.

```python
# tests/api/test_reservations.py
def test_reservation_notifiee(client, salle_id):
    corps = {"salle_id": salle_id, "demandeur": "Camille", "effectif": 4,
             "debut": "2027-01-11T09:00:00+01:00", "fin": "2027-01-11T11:00:00+01:00"}
    with patch("app.routers.reservations.notification.service_par_defaut") as fabrique:
        reponse = client.post("/reservations", json=corps)

    assert reponse.status_code == 201
    fabrique.return_value.envoyer_confirmation.assert_called_once_with(
        demandeur="Camille",
        message="Réservation 1 enregistrée le 11/01/2027 à 09:00.",
        session=ANY,
    )
```

1. Listez ce que cette assertion fige, et pour chaque point, dites si le
   changement correspondant trahit un défaut ou non.
2. Réécrivez le test avec un faux, en n'affirmant que des propriétés du contrat.
3. En trois lignes, dites ce que le test réécrit prouve encore, et ce qu'il ne
   prouve plus.

<details>
<summary>Corrigé - Exercice 12</summary>

**1. Ce que l'assertion fige.**

| Ce qui est figé | Ce qui change | Défaut ? |
| --- | --- | --- |
| la phrase entière du message | une reformulation du texte | non |
| le format de date `JJ/MM/AAAA` | un passage à un autre format de date | non |
| l'identifiant `1` écrit en dur | une ligne de plus dans la base de test | non |
| les arguments nommés | un passage aux arguments positionnels | non |
| le paramètre `session` | sa suppression dans l'interface | oui, et le simulacre l'accepte |

Le dernier point est le plus instructif : le simulacre n'a aucune idée de la
signature réelle, donc il valide un appel qui n'existe pas. L'assertion est précise
sur ce qui n'a pas d'importance et muette sur ce qui en a.

**2. Le test réécrit.** Le faux `EnvoiEnregistre` et la fixture `envoi` sont ceux de
l'exercice 11 ; seul le test change.

```python
def test_reservation_valide_notifie_le_demandeur(client, salle_id, envoi):
    reponse = poster(client, salle_id)

    assert reponse.status_code == 201
    assert len(envoi.appels) == 1
    demandeur, message = envoi.appels[0]
    assert demandeur == "Camille"
    assert str(reponse.json()["id"]) in message
```

**3. Ce que le test prouve, et ce qu'il ne prouve plus.** Il prouve que la route crée
la réservation, puis demande un envoi à l'interface, une seule fois, au bon
destinataire, avec un message qui porte l'identifiant créé. Il ne prouve plus rien du
transport : ni l'adresse visée, ni le corps HTTP, ni le comportement quand l'envoi
échoue. Ces deux dernières propriétés appartiennent au test de l'adaptateur, et à une
décision du métier sur l'échec d'envoi.

</details>

---

[← Chapitre précédent](05-fixtures.md) · [Sommaire](Readme.md) · [Chapitre suivant →](07-tests-integration.md)
