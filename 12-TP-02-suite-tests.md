[← Chapitre précédent](11-organiser-fiabiliser-suite.md) · [Sommaire](Readme.md) · [Chapitre suivant →](A-Glossaire-et-ressources.md)

# TP-02 - Suite de tests de l'API de réservation

## Objectifs

Votre socle du module précédent portait un créneau : une plage ouverte dans une salle, qu'une réservation désignait ensuite. Ce TP part de la version où la réservation porte elle-même ses bornes, un début et une fin, et où le créneau n'existe plus. Si vous cherchez votre ancien code, c'est là que vous le retrouverez : rien ne vous manque.

L'API répond, et deux tests de fumée prouvent qu'elle démarre. Aucun des deux ne dit ce qui se passe quand deux groupes visent la même salle à la même heure, ni quand l'un d'eux annule une réservation déjà commencée. Ce TP transforme ces deux tests en une suite qui vaut comme preuve : rangée, lancée par une commande unique, déterministe, et accompagnée d'un rapport de couverture que vous savez lire.

À l'issue de ce TP, vous serez capable de :

- décider ce qui mérite un test à partir d'une analyse de risque, et non du nombre de routes ;
- choisir, pour chaque règle métier, le niveau de test qui la prouve ;
- couvrir les bornes d'un domaine, y compris celles qui ne déclenchent rien ;
- isoler la base et l'horloge pour qu'une campagne rende le même verdict deux fois de suite ;
- ranger une suite dans une arborescence qui dit le niveau de chaque test ;
- rendre une suite, sa commande unique et un rapport de couverture commenté.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. Le contexte et le contrat du socle](#12-i-le-contexte-et-le-contrat-du-socle)
- [II. Ce qui est demandé, risque par risque](#12-ii-ce-qui-est-demandé-risque-par-risque)
- [III. Les règles d'exécution, d'isolation et de déterminisme](#12-iii-les-règles-dexécution-disolation-et-de-déterminisme)
- [IV. Le livrable](#12-iv-le-livrable)
- [V. Auto-évaluation](#12-v-auto-évaluation)

<a id="12-i-le-contexte-et-le-contrat-du-socle"></a>

## I. Le contexte et le contrat du socle

Un centre de formation loue ses salles à des groupes extérieurs. Le planning vit dans un tableur partagé : deux personnes y posent la même salle sur la même plage horaire sans le voir, et personne ne sait quelle version fait foi. L'API de réservation reprend ce planning, et c'est elle que vous testez. Ce TP ne vous demande pas de la réécrire : le contrat ci-dessous est celui de votre socle, il fait foi, et votre travail consiste à prouver qu'il tient.

### A. Deux ressources, deux tables

Table `salle` :

| Colonne | Type | Contrainte |
| --- | --- | --- |
| `id` | entier | clé primaire, attribuée par la base |
| `nom` | texte | obligatoire, de 1 à 60 caractères |
| `capacite` | entier | obligatoire, de 1 à 500 |

Table `reservation` :

| Colonne | Type | Contrainte |
| --- | --- | --- |
| `id` | entier | clé primaire, attribuée par la base |
| `salle_id` | entier | clé étrangère vers `salle.id`, obligatoire |
| `debut` | horodatage | obligatoire, avec son décalage horaire |
| `fin` | horodatage | obligatoire, strictement postérieure à `debut` |
| `demandeur` | texte | obligatoire, de 1 à 80 caractères |
| `effectif` | entier | obligatoire, supérieur ou égal à 1 |
| `salle_id` et `debut` | le couple des deux colonnes | unique, par un `UniqueConstraint("salle_id", "debut")` : deux réservations ne partagent pas la même salle au même début |

Une salle porte plusieurs réservations, une réservation appartient à une seule salle. Elle ne désigne plus une plage préparée à l'avance : elle porte ses bornes, ce qui rend le créneau inutile et fait de l'absence de chevauchement la règle centrale du domaine. Les horodatages suivent ISO 8601, la norme internationale d'écriture des dates et des heures, édictée par l'ISO (International Organization for Standardization), et s'écrivent avec leur décalage, `2027-01-11T09:00:00+01:00` : sans lui on ne sait pas de quel fuseau on parle, et deux écritures du même instant ne se comparent plus.

### B. Les six routes

| Méthode | Route | Ce qu'elle fait | Succès | Refus |
| --- | --- | --- | --- | --- |
| `GET` | `/salles` | liste les salles | 200 | - |
| `POST` | `/salles` | crée une salle | 201 | 422 |
| `POST` | `/reservations` | réserve une plage dans une salle | 201 | 404, 409, 422 |
| `GET` | `/salles/{salle_id}/reservations` | liste les réservations d'une salle | 200 | 404 |
| `GET` | `/reservations/{reservation_id}` | lit une réservation | 200 | 404 |
| `DELETE` | `/reservations/{reservation_id}` | annule une réservation | 204 | 404, 409 |

Deux corps de requête, et deux seulement. Une salle s'envoie en `{"nom": "Atelier", "capacite": 8}` ; une réservation porte ses cinq champs :

```json
{
  "salle_id": 1,
  "debut": "2027-01-11T09:00:00+01:00",
  "fin": "2027-01-11T11:00:00+01:00",
  "demandeur": "Groupe A",
  "effectif": 6
}
```

Un `201` porte le corps de la ressource créée, `id` compris, et l'en-tête `Location`, l'adresse de cette ressource. Un `200` rend la ressource ou la liste demandée. Un `204` ne porte aucun corps, et c'est une propriété à vérifier, pas un détail.

Une réservation acceptée déclenche en plus une confirmation, par `notification.service_par_defaut().envoyer_confirmation(demandeur, message)` : l'implémentation par défaut poste sur l'adresse réglée par `settings.url_notification()`. Ce n'est pas une dépendance du contrat, c'est un effet de bord de la création, et il se teste comme tel.

### C. Les refus attendus

| Situation | Code de statut | Corps | Qui le décide |
| --- | --- | --- | --- |
| La salle ou la réservation désignée n'existe pas | 404 | `detail` | votre code |
| La plage chevauche une réservation de la même salle | 409 | `salle_indisponible` | votre code |
| L'effectif dépasse la capacité de la salle | 409 | `capacite_depassee` | votre code |
| L'annulation vise une réservation dont le début est passé | 409 | `annulation_tardive` | votre code |
| Le corps de la requête est mal formé | 422 | `validation` | le modèle d'entrée |

Les refus métier partagent une enveloppe, deux clés `code` et `message`, plus `details` pour la validation :

```json
{"code": "salle_indisponible", "message": "La salle est déjà réservée sur cette plage."}
```

Le code fait partie du contrat, le message est libre. Un client programme sur le code ; un test qui affirme le message mot pour mot casse à la première reformulation sans rien apprendre sur le contrat. L'absence fait exception et garde la clé `detail` seule, `{"detail": "La réservation 7 est inconnue."}`, parce qu'une adresse qui ne mène nulle part n'est pas un refus du domaine.

### D. Un jeu de données de travail

| `nom` | `capacite` |
| --- | --- |
| Atelier | 8 |
| Amphithéâtre | 60 |

| `salle_id` | `debut` | `fin` | `demandeur` | `effectif` |
| --- | --- | --- | --- | --- |
| 1 | `2027-01-11T09:00:00+01:00` | `2027-01-11T11:00:00+01:00` | Groupe A | 6 |
| 1 | `2027-01-11T14:00:00+01:00` | `2027-01-11T17:00:00+01:00` | Groupe B | 8 |
| 2 | `2027-01-12T09:00:00+01:00` | `2027-01-12T12:00:00+01:00` | Groupe C | 40 |

Ce jeu sert de matière aux scénarios. Il ne se recopie pas tel quel dans chaque test : les données dont un test a besoin se construisent par une fixture ou une fabrique, comme au chapitre 05.

### E. Ce que le socle ne fait pas

- pas d'authentification ni de droits : les codes 401 et 403 ne sont pas dans la matière de ce module, ils arrivent plus tard dans le parcours ;
- pas de pagination, de filtre ni de tri ;
- pas de modification d'une réservation : elle s'annule et se refait ;
- pas de notification à recevoir ni de service tiers à interroger : le socle envoie, il n'écoute rien ;
- pas de Docker obligatoire.

<a id="12-ii-ce-qui-est-demandé-risque-par-risque"></a>

## II. Ce qui est demandé, risque par risque

Une suite se construit dans l'ordre inverse de celui du code : on part de ce qui peut mal tourner et de ce que cela coûte, et on écrit le test qui rendrait le défaut visible.

### A. Les sept risques qui méritent une suite

| Risque | Ce qui le rend vrai | Niveau qui le prouve | Scénario minimal |
| --- | --- | --- | --- |
| Une réservation acceptée n'est jamais écrite | un `201` rendu, aucune ligne en base | API | créer, puis relire par `GET /reservations/{id}` |
| Deux réservations occupent la même salle au même moment | recouvrement partiel, total, ou d'une minute | unitaire et API | quatre recouvrements, deux contacts de borne |
| Une salle est réservée au-delà de sa capacité | effectif supérieur à `capacite` | API | `capacite` puis `capacite + 1` |
| Une réservation s'annule alors que le groupe est dans la salle | début déjà passé | API | annulation après le début |
| Une plage libérée reste bloquée | réservation annulée toujours comptée | API | annuler, puis réserver la même plage |
| Une confirmation part sans réservation, ou pas du tout | l'envoi est déclenché avant, ou après, la vérification des règles | API | la fabrique doublée, puis un succès et un refus |
| La suite ne vaut que sur le poste de son auteur | ordre, date du jour, base fichier | les trois | deux passes successives, ordre mélangé |

Les six premiers sont des risques produit : ce qui casse pour l'usager. Le septième est un risque projet : la suite ne casse rien en production, elle cesse simplement de dire la vérité, et c'est ainsi qu'une équipe apprend à ne plus la lire.

### B. Une règle, un test, un niveau

Choisissez le niveau le plus bas qui prouve la règle, et ne descendez pas plus bas.

- **La règle de chevauchement** compare deux plages : c'est une fonction, quatre arguments, un booléen. Elle se teste sans base, sans serveur et sans horloge, donc au niveau unitaire, avec beaucoup de cas pour un coût dérisoire.
- **La persistance et le nettoyage** demandent une vraie base et une vraie session : c'est le niveau d'intégration.
- **Le contrat** porte sur ce qu'un client reçoit, un code de statut, un en-tête, la forme du corps : il ne se prouve qu'au niveau de l'API.

Un même risque peut demander deux niveaux : la règle se teste seule pour l'exhaustivité des cas limites, et une fois par la route pour vérifier qu'elle est branchée. Ce qui n'est pas admis, c'est un test d'API par cas de la règle : trois lignes de code de plus par cas, une campagne plus lente, et un échec qui ne dit plus si c'est la règle ou le branchement.

### C. Les bornes, une par une

Chaque ligne attend un test, et le tableau se lit en entier avant d'écrire la première ligne.

| Champ | Valeur | Attendu |
| --- | --- | --- |
| `nom` de salle | vide | 422 |
| `nom` de salle | 60 caractères | 201 |
| `nom` de salle | 61 caractères | 422 |
| `capacite` | 0 | 422 |
| `capacite` | 500 | 201 |
| `capacite` | 501 | 422 |
| `demandeur` | vide | 422 |
| `demandeur` | 80 caractères | 201 |
| `demandeur` | 81 caractères | 422 |
| `effectif` | 0 | 422 |
| `effectif` | égal à `capacite` | 201 |
| `effectif` | égal à `capacite + 1` | 409 |
| `fin` | égale à `debut` | 422 |
| `fin` | antérieure à `debut` | 422 |
| `salle_id` | inexistante | 404 |

### D. Le chevauchement, et la borne qui n'en est pas un

La règle s'écrit en deux lignes et se prouve en six cas.

```python
def chevauche(debut_a, fin_a, debut_b, fin_b):
    """Deux plages se chevauchent si chacune commence avant que l'autre ne finisse."""
    return debut_a < fin_b and debut_b < fin_a
```

Dans la route, les quatre bornes passent par `en_utc` avant d'entrer dans la fonction, celle de la demande comme celles qui viennent de la base : une borne relue ne porte pas toujours son fuseau, et comparée à une borne qui porte le sien elle lève `TypeError`. La section III.B donne le helper, et le chapitre 06 en a donné la raison.

Le cas qui décide de tout est le contact : une réservation qui finit à 11:00 et une autre qui commence à 11:00 ne se chevauchent pas, un groupe quitte la salle quand l'autre entre. La comparaison est stricte des deux côtés, et un `<=` posé par mégarde refuse la moitié des réservations légitimes. Le test le montre, à condition de nommer chaque cas.

```python
from datetime import datetime

import pytest

from app.services.reservations import chevauche

DEBUT = datetime.fromisoformat("2027-01-11T09:00:00+01:00")
FIN = datetime.fromisoformat("2027-01-11T11:00:00+01:00")


@pytest.mark.parametrize(
    ("debut", "fin", "attendu"),
    [
        ("2027-01-11T08:00:00+01:00", "2027-01-11T09:00:00+01:00", False),
        ("2027-01-11T11:00:00+01:00", "2027-01-11T13:00:00+01:00", False),
        ("2027-01-11T08:00:00+01:00", "2027-01-11T10:00:00+01:00", True),
        ("2027-01-11T10:00:00+01:00", "2027-01-11T12:00:00+01:00", True),
        ("2027-01-11T09:30:00+01:00", "2027-01-11T10:30:00+01:00", True),
        ("2027-01-11T07:00:00+01:00", "2027-01-11T20:00:00+01:00", True),
    ],
)
def test_chevauchement(debut, fin, attendu):
    plage = (datetime.fromisoformat(debut), datetime.fromisoformat(fin))
    assert chevauche(DEBUT, FIN, *plage) is attendu
```

Deux `False` et quatre `True`, chaque identifiant de cas lisible dans le rapport : voilà ce que `parametrize` achète, et le chapitre 04 en a donné la mécanique. Reste le cas que la fonction ne tranche pas seule : le chevauchement ne compte que dans la même salle, et deux salles différentes acceptent la même plage. C'est un test d'API, pas un cas de la fonction.

### E. Trois gestes dans le code, et aucun autre

Le contrat ne bouge pas : ni route, ni modèle, ni code de statut. Trois gestes internes rendent la suite possible, et ce sont les seuls.

1. **Sortir la règle de chevauchement dans une fonction pure**, qui prend les bornes de deux plages et rend un booléen. Sans elle, la règle n'existe qu'à l'intérieur d'une route, et son test coûte un serveur.
2. **Faire de l'heure courante une seule porte** : une fonction unique, appelée depuis les modules qui en ont besoin, et aucun `datetime.now()` ailleurs.
3. **Rien d'autre.** Si votre socle ne tient pas ce contrat, corrigez-le et dites-le dans votre note de rendu ; ce que le TP n'autorise pas, c'est d'ajuster le contrat à votre code.

### F. Ce que la suite ne teste pas

Un test absent est une décision, et une décision se justifie. Sont hors périmètre, pour ce module : les codes 401 et 403, l'authentification et les droits ; la pagination, les filtres et les tris, absents du contrat ; le message exact d'un refus, qui n'est pas contractuel ; la performance, la charge et la concurrence ; toute interface graphique, il n'y en a pas ; et les cas qu'un utilisateur seul ne peut pas produire sans instrumentation lourde.

<a id="12-iii-les-règles-dexécution-disolation-et-de-déterminisme"></a>

## III. Les règles d'exécution, d'isolation et de déterminisme

Une suite qui ne rend pas le même verdict deux fois de suite ne prouve rien : elle informe sur l'humeur du poste. Ce qui suit la tient debout, et tient en quatre points : une base à elle, une horloge figée, un rangement qui dit le niveau, une commande qui ne se compose pas.

### A. Une base par test, jamais celle de développement

Quatre obligations, dont le chapitre 07 donne la mécanique : un moteur SQLite en mémoire partagé par un `StaticPool`, avec `check_same_thread` à `False` ; un schéma créé avant la campagne, sur une base neuve à chaque test ; la dépendance de session remplacée dans la fixture, jamais dans le corps du test ; et `app.dependency_overrides.clear()` après chaque test, sans quoi le suivant hérite d'un moteur que plus personne ne remplit.

Un test qui écrit dans le fichier `data/app.db` laisse ses traces et échoue au deuxième passage, pour une raison qui n'a rien à voir avec le code testé. C'est le symptôme le plus courant d'une suite qui ment.

### B. L'horloge, une dépendance qu'on fige

La notification se remplace par une doublure, et le chapitre 06 en a donné le geste. L'heure, elle, décide du sort de la règle d'annulation tardive, et le jeu de données porte des dates de 2027 : une suite qui attendrait janvier 2027 pour être verte, ou qui cesserait de l'être ce jour-là, serait une suite fausse. L'heure se lit donc par une seule fonction :

```python
from datetime import datetime


def maintenant():
    """Heure courante de l'application, seule porte d'entrée de l'horloge."""
    return datetime.now().astimezone()
```

Une seconde pièce complète le module, et c'est elle qui rend la comparaison possible. La route d'annulation compare la borne relue en base à l'heure courante, et cette borne ne porte pas toujours son fuseau : SQLite n'a pas de type horodatage avec fuseau, et selon la version de SQLModel la valeur relue revient avec son décalage ou sans lui. Comparée telle quelle à `maintenant()`, qui porte le sien, elle lève `TypeError: can't compare offset-naive and offset-aware datetimes` sur une des deux piles. Le chapitre 06 en a donné le geste, et il se pose à la lecture, jamais dans le test.

```python
# app/services/horloge.py, à côté de maintenant()
from datetime import datetime, timezone


def en_utc(instant: datetime) -> datetime:
    """Ramène un horodatage relu à un instant comparable, en temps universel."""
    if instant.tzinfo is None:
        return instant.replace(tzinfo=timezone.utc)
    return instant.astimezone(timezone.utc)
```

La route compare alors `en_utc(reservation.debut) <= en_utc(horloge.maintenant())`. Le geste ne coûte rien quand le pilote rend déjà le fuseau, et il remet les deux côtés dans le même repère quand il ne le rend pas. Il ne répare pas l'instant pour autant : un pilote qui jetterait le décalage au stockage laisserait `en_utc` réétiqueter une heure locale en temps universel, avec une heure d'écart. La pile du cours range en temps universel et rend le fuseau, donc le geste y est une ceinture, pas un rattrapage. Rien ne change dans le test, et c'est le code qui lit, jamais le code qui vérifie, qui sait dans quel repère il lit.

Deux conventions l'accompagnent. Les modules appellent `horloge.maintenant()` en important le module et non la fonction : c'est ce qui permet de remplacer le nom à un seul endroit. Et le remplacement se fait dans le test qui en dépend, avec `monkeypatch`, jamais par une variable d'environnement lue à l'import.

```python
from datetime import datetime

from app.services import horloge

INSTANT = datetime.fromisoformat("2027-01-11T10:00:00+01:00")


def test_annulation_refusee_apres_le_debut(client, reservation_commencee, monkeypatch):
    monkeypatch.setattr(horloge, "maintenant", lambda: INSTANT)
    reponse = client.delete(f"/reservations/{reservation_commencee['id']}")
    assert reponse.status_code == 409
    assert reponse.json()["code"] == "annulation_tardive"
```

Le test dit ce qu'il vérifie dans son nom, fige l'instant dont il a besoin, et n'affirme que ce qui est contractuel.

### C. Une arborescence qui dit le niveau

Le nom d'un test dit ce qu'il vérifie ; le dossier qui le porte dit ce qu'il met en jeu.

```text
tests/
├── conftest.py
├── unit/
│   └── test_chevauchement.py
├── integration/
│   └── test_reservations_repository.py
└── api/
    ├── test_salles.py
    └── test_reservations.py
```

Cette arborescence donne la forme attendue d'un rendu neuf, pas l'inventaire d'un projet existant. Celle du chapitre 11 est un extrait : les seuls fichiers que son exercice nomme, d'où les noms qu'elle porte et que celle-ci ne montre pas. Les deux ne se contredisent donc pas.

Un fichier dont on ne sait pas placer le contenu dans un de ces trois dossiers est un test qui ne sait pas ce qu'il prouve.

### D. Une commande unique

Une seule commande lance la campagne, sans option à composer, et les réglages qui la définissent vivent dans `pyproject.toml` pour que la campagne soit la même sur tous les postes.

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

D'où `python -m pytest` depuis la racine du projet, et la même commande avec les trois options de mesure du chapitre 09, `python -m pytest --cov=app --cov-branch --cov-report=term-missing`, pour la campagne qui rend le rapport de couverture. `--strict-markers` fait échouer la campagne sur un marqueur non déclaré au lieu de l'ignorer en silence. La couverture se mesure en lignes et en branches, et le rapport nomme les lignes manquantes : un pourcentage seul ne dit pas où regarder.

Aucun seuil n'est imposé ici, ni dans `pyproject.toml`, ni dans le rapport. Un seuil transforme une mesure en objectif, et un objectif se satisfait en écrivant des tests qui touchent du code sans rien affirmer.

Reste la passe en ordre mélangé, et elle demande un greffon : `pytest-randomly`, déclaré dans `requirements-dev.txt` et épinglé comme le reste. Installé, il mélange l'ordre des tests à chaque campagne et affiche la graine qu'il a tirée ; `python -m pytest --randomly-seed=<graine>` rejoue exactement le même ordre, de quoi reproduire un échec au lieu de le laisser disparaître, et `python -m pytest -p no:randomly` rend l'ordre des fichiers, pour comparer les deux passes. Un test qui ne passe que dans un ordre est un test qui dépend d'un autre, et la graine le nomme.

<a id="12-iv-le-livrable"></a>

## IV. Le livrable

### A. Les quatre pièces et leur place

Le rendu est votre dépôt du TP précédent, mis à jour : même projet, même contrat, une suite qui le prouve.

```text
mon-tp-api/
├── app/
├── tests/
│   ├── conftest.py
│   ├── unit/
│   ├── integration/
│   └── api/
├── preuves/
│   ├── plan-de-test.md
│   ├── rapport-couverture.md
│   ├── cahier-de-recette.md
│   └── tests-non-ecrits.md
├── requirements-dev.txt
└── README.md
```

`requirements-dev.txt` gagne `pytest-cov` et `pytest-randomly`, épinglés à la version que vous avez réellement installée. Le README porte la commande unique et la sortie recopiée de votre dernière campagne, comme au TP précédent.

### B. Le plan de test, une page

Six colonnes, une ligne par scénario retenu : risque, scénario, niveau, donnée, résultat attendu, priorité. Une page, pas un document. C'est la pièce qui montre que la suite vient d'une analyse et non d'une exploration du code.

### C. Le rapport de couverture commenté

La sortie de la campagne avec son tableau de couverture, puis un commentaire en trois parties : ce que la mesure a exécuté et sur quel périmètre ; deux lignes manquantes que vous jugez dignes d'un test et deux que vous jugez indignes, avec la raison de chaque jugement ; une branche partiellement couverte, et ce que vous en faites. Aucun pourcentage ne remplace le commentaire : un rapport qui recopie un chiffre sans le lire ne dit rien de plus que le chiffre.

### D. Le cahier de recette

Cinq critères d'acceptation au moins, chacun tranchable par oui ou par non, dans la forme étant donné, quand, alors, avec pour chacun le cas exécuté et son verdict. Un critère qu'on ne peut pas trancher n'est pas un critère, c'est un souhait.

### E. La note des tests non écrits

Pour chaque famille écartée de la partie II.F, une phrase : ce qui la justifie, et ce qu'un jour où le contrat bougerait rendrait nécessaire. Trois familles au minimum. Les deux dernières pièces sont celles qu'on saute, et ce sont elles qui distinguent un rendu réfléchi d'un rendu complet.

### F. Comment votre rendu sera relu

| Ce qui est regardé | Ce qui le montre |
| --- | --- |
| La démarche | le plan de test tient sur une page et chaque ligne de la suite s'y rattache |
| Les règles métier | les cinq règles du socle, nommées ci-dessous, ont chacune un test qui échouerait si la règle tombait |
| Les bornes | les contacts de borne sont testés et attendus comme non conflictuels |
| L'isolation | aucun test ne touche le fichier de développement, les remplacements se nettoient |
| Le déterminisme | deux passes successives, et une passe en ordre mélangé par `pytest-randomly`, rendent le même verdict |
| La couverture | le rapport est commenté, deux lignes manquantes sont jugées et arbitrées |

Les cinq règles du socle, celles que le tableau des refus de la partie I.C énumère, et que la relecture vérifie une par une :

- la salle ou la réservation désignée existe, sinon `404` ;
- deux réservations d'une même salle ne se chevauchent pas, sinon `409` `salle_indisponible` ;
- l'effectif d'une réservation ne dépasse pas la capacité de sa salle, sinon `409` `capacite_depassee` ;
- une réservation déjà commencée ne s'annule pas, sinon `409` `annulation_tardive` ;
- le corps de la requête est bien formé, sinon `422` `validation`.

La relecture porte sur la pertinence des scénarios avant le taux de couverture : une suite qui couvre beaucoup et rate le contact de borne est à reprendre, quel que soit son chiffre.

<a id="12-v-auto-évaluation"></a>

## V. Auto-évaluation

Avant de rendre, cochez honnêtement. Une case cochée sans avoir été vérifiée ne trompe que vous.

- [ ] Ma suite se lance par `python -m pytest` depuis la racine du projet, sans option à retenir.
- [ ] Elle passe deux fois de suite, et passe encore quand `pytest-randomly` mélange l'ordre des tests.
- [ ] Aucun test n'écrit dans le fichier `data/app.db` ; chaque test part d'une base neuve et les remplacements de dépendance sont nettoyés.
- [ ] Aucun test ne dépend de l'heure qu'il est : l'horloge est remplacée là où l'application la lit.
- [ ] Les six routes du contrat ont chacune un test de succès : un `200`, `201` ou `204` attendu et vérifié.
- [ ] Chaque refus listé au tableau des routes de la partie I.B a son test : `422` sur la création d'une salle ; `404`, `409` et `422` sur la création d'une réservation ; `404` sur la lecture d'une réservation ; `404` sur la liste des réservations d'une salle ; `404` et `409` sur l'annulation.
- [ ] Les deux contacts de borne du chevauchement sont testés et attendus comme non conflictuels.
- [ ] Une plage qui chevauche, dans la même salle, rend 409 avec le code `salle_indisponible` ; la même plage dans une autre salle rend 201.
- [ ] Un effectif égal à la capacité passe, un effectif supérieur rend 409 avec `capacite_depassee`.
- [ ] Une réservation annulée libère sa plage : la même plage se réserve à nouveau en 201.
- [ ] Une annulation après le début rend 409 avec `annulation_tardive`.
- [ ] Une réservation acceptée demande une confirmation, une réservation refusée n'en demande aucune.
- [ ] Une salle inconnue rend 404 et non une liste vide ; une réservation inconnue rend 404 avec `detail`.
- [ ] Un `204` ne porte aucun corps, et un `201` porte l'en-tête `Location`.
- [ ] Mes tests sont rangés en `unit`, `integration` et `api`, et le nom de chacun dit la règle qu'il vérifie.
- [ ] Le marqueur `lent` est déclaré, et `--strict-markers` est actif.
- [ ] `preuves/plan-de-test.md` tient sur une page et porte les six colonnes.
- [ ] `preuves/rapport-couverture.md` nomme deux lignes manquantes utiles et deux qui ne le sont pas, avec la raison.
- [ ] `preuves/cahier-de-recette.md` porte cinq critères tranchables par oui ou par non, et leur verdict.
- [ ] `preuves/tests-non-ecrits.md` nomme trois familles écartées et ce qui les justifie.
- [ ] Mon README porte la commande unique et la sortie recopiée de ma dernière campagne.
- [ ] Un fichier `.github/workflows/tests.yml` installe les dépendances et lance la suite, et son premier passage sur le dépôt est vert.

---

[← Chapitre précédent](11-organiser-fiabiliser-suite.md) · [Sommaire](Readme.md) · [Chapitre suivant →](A-Glossaire-et-ressources.md)
