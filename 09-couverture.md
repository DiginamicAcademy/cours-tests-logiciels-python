[← Chapitre précédent](08-tests-api.md) · [Sommaire](Readme.md) · [Chapitre suivant →](10-recette.md)

# 09 - Couverture de code : mesurer sans se raconter d'histoires

## Objectifs

Une suite verte dit que les tests écrits passent, jamais quels chemins ils ont
pris. Reste une question de mesure : quelle part du code vos tests ont-ils
réellement exercée ? Ce chapitre outille cette mesure puis en désarme l'usage,
parce qu'un taux dit ce qui n'a pas été exercé, jamais ce qui est de qualité.

À l'issue de ce chapitre, vous serez capable de :

- distinguer la couverture de lignes de la couverture de branches, et dire ce que
  chacune prouve ;
- produire un rapport avec `coverage` et `pytest-cov`, et lire ses colonnes ;
- relier une instruction non couverte au scénario de votre plan de test ;
- nommer les qualités d'un test qu'aucun taux ne mesure ;
- fixer un seuil qui serve la reprise du code, et reconnaître les comportements
  qu'un seuil imposé provoque.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. Couverture de lignes et de branches](#09-i-couverture-de-lignes-et-de-branches)
- [II. Mesurer avec coverage et pytest-cov](#09-ii-mesurer-avec-coverage-et-pytest-cov)
- [III. Lire un rapport et trouver l'angle mort](#09-iii-lire-un-rapport-et-trouver-l-angle-mort)
- [IV. Ce que la couverture ne mesure pas](#09-iv-ce-que-la-couverture-ne-mesure-pas)
- [V. Seuil utile et effet pervers](#09-v-seuil-utile-et-effet-pervers)
- [Exercices](#09-exercices)

<a id="09-i-couverture-de-lignes-et-de-branches"></a>

## I. Couverture de lignes et de branches

Le mot couverture recouvre deux mesures : les instructions exécutées au moins une
fois, et les issues de condition empruntées. Confondre les deux revient à annoncer
une suite complète sur un code dont la moitié des décisions n'a jamais été prise.

### A. Ce qu'une ligne exécutée prouve

L'outil compte des instructions, pas des lignes physiques : une affectation, un
appel, un `return`, une ligne de `if`. Une instruction exécutée prouve qu'elle a
été atteinte et n'a pas levé d'exception avec les valeurs reçues, jamais qu'elle a
produit la bonne valeur : cette vérification appartient à l'assertion, que la
mesure ne lit pas.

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

Le test exerce la fonction sur la fixture `salle` du chapitre 05, une salle de huit
places : il exécute l'affectation, la condition et le `return`, jamais l'affectation
de la seconde ligne du corps, faute d'entrées où les prises dépassent la capacité. Le
rapport ne dit pas que la règle est fausse, il dit qu'elle n'a jamais servi.

### B. La branche qu'aucun test n'a prise

Une condition a deux issues, et les instructions d'un `if` sans `else` peuvent
toutes être exécutées alors qu'une des issues n'a jamais eu lieu.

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

Toutes les instructions du corps sont exécutées, sauf `nom = "anonyme"`, celle que garde le
`if` : le rapport de lignes signale donc une instruction manquante, et c'est la mesure de
branches qui dit pourquoi, l'issue du `if` n'ayant jamais été prise. Une branche partielle
est une ligne de condition qui pouvait sauter vers plusieurs destinations et dont une seule
a été atteinte, notée par une flèche entre la ligne de condition et la destination jamais
prise.

La question n'est pas comment couvrir la branche, mais si l'issue non prise peut
arriver : si elle le peut, il manque un test ; sinon la condition n'a pas de raison
d'être et c'est le code qu'il faut simplifier. L'outil sait marquer ces cas de
structure d'un `# pragma: no branch`.

![La même fonction mesurée en couverture de lignes puis en couverture de branches, et ce que chaque mesure laisse passer](assets/lignes-branches.svg)

<a id="09-ii-mesurer-avec-coverage-et-pytest-cov"></a>

## II. Mesurer avec `coverage` et `pytest-cov`

Deux noms pour une seule mesure : `coverage` est l'outil qui compte,
`pytest-cov` le greffon qui le branche sur pytest. Le greffon ne vient pas avec
pytest : il s'installe à part, par `pip install pytest-cov`, et sa ligne rejoint
`requirements-dev.txt` à côté de `pytest` et `httpx`. Sans lui, la commande qui suit
répond `unrecognized arguments: --cov=app`, et rien n'est mesuré. Choisissez l'un des deux
chemins et tenez-vous y.

### A. La commande et le rapport

Avec le greffon, une seule commande produit le résultat des tests puis le tableau.

```bash
python -m pytest --cov=app --cov-branch --cov-report=term-missing
```

`--cov=app` désigne le paquet mesuré, pas le dépôt entier : mesurer `tests/`
gonfle le chiffre sans rien dire du code livré. `--cov-branch` demande la mesure
de branches. `--cov-report` choisit la forme : `term-missing` pour le tableau et
sa colonne des manques, `html` pour des pages colorées à relire, `xml` pour un
outil d'intégration.

Sans le greffon, `python -m coverage run -m pytest` puis `python -m coverage
report -m` font le même travail en deux gestes, avec une trace gardée dans un
fichier `.coverage` qui ne se versionne pas.

| Colonne | Ce qu'elle compte | Ce qu'on en fait |
| --- | --- | --- |
| `Name` | le fichier mesuré | on trie par ce qui compte, pas par ordre alphabétique |
| `Stmts` | les instructions du fichier | le dénominateur du taux de lignes |
| `Miss` | celles jamais exécutées | à confronter au plan de test |
| `Branch` | les issues de condition | absent si `--cov-branch` n'est pas demandé |
| `BrPart` | les conditions à issue incomplète | à traiter après les `Miss` |
| `Cover` | le taux, lignes seules ou lignes et branches | jamais lu seul |
| `Missing` | numéros de lignes, plages et flèches | la seule colonne qui dit où regarder |

On commence par `Missing`, qui nomme un endroit du code là où un pourcentage ne
nomme rien ; `Miss` et `BrPart` gardent chacun leur dénominateur.

### B. Configuration et seuil

La ligne de commande devient vite un rituel qu'on oublie de répéter. La
configuration se pose une fois, dans `pyproject.toml`.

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

`branch = true` demande la mesure de branches pour toute campagne, `show_missing`
rend la colonne des manques permanente, `fail_under` fixe le seuil : sous le taux
déclaré, la campagne échoue et l'intégration continue voit un rouge. Le 80 posé ici
n'a de sens qu'après une première mesure : sur votre socle, relevez le taux, puis posez
le seuil juste en dessous, comme la fin de section le détaille. `exclude_also`
allonge la liste des lignes qu'on ne veut pas compter. Écrite à sa place,
`exclude_lines` ne l'allonge pas mais la remplace : les exclusions par défaut de
l'outil, dont `pragma: no cover` et `if TYPE_CHECKING:`, disparaissent alors de la
mesure.

coverage lit sa configuration sans qu'on lui dise où : à défaut de `.coveragerc`, il
essaie `.coveragerc.toml`, `setup.cfg`, `tox.ini` puis `pyproject.toml`, et retient le
premier fichier qui porte des réglages de couverture. La section `[tool.coverage]` de
`pyproject.toml` suffit donc, et `--cov-config` ne sert qu'à départager plusieurs de
ces fichiers dans un même dépôt, en désignant celui qui fait foi. `--cov-fail-under=80`
pose le seuil d'une campagne sans toucher au fichier, pour essayer un seuil avant de
l'adopter. Le seuil se choisit d'ailleurs en regardant le taux obtenu puis en le fixant
juste en dessous : posé avant la première mesure, ce n'est qu'une opinion.

<a id="09-iii-lire-un-rapport-et-trouver-l-angle-mort"></a>

## III. Lire un rapport et trouver l'angle mort

Un rapport énumère des manques, il ne les classe pas : l'ordre de lecture vient du
risque déjà nommé dans votre plan de test, jamais du nombre de lignes.

### A. Les lignes manquantes, dans l'ordre du risque

Du plus grave au plus anodin : une règle métier avec un calcul, une capacité ou un
chevauchement de périodes ; un refus du contrat, un 409 ou un 404 jamais exercé ;
une branche de reprise, comme la libération d'une salle après annulation ; enfin
le code de confort, un `__repr__` ou une garde sur une entrée que le modèle refuse
déjà.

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

| Ce qui manque | Nature | Question à poser |
| --- | --- | --- |
| la levée de `CapaciteDepassee` | refus 409 | le scénario d'effectif trop grand figure-t-il au plan ? |
| le corps du `if not nom` | garde défensive | le modèle accepte-t-il un demandeur vide ? |

La seconde ligne est la plus instructive : le modèle borne `demandeur` entre un et
quatre-vingts caractères, donc une chaîne vide n'entre jamais. Une chaîne faite
d'espaces, elle, compte pour un caractère : elle passe la validation, puis se réduit
à rien une fois les espaces retirés, si bien que la garde reste atteignable par
l'API. Un test qui la couvre et un refus de ces chaînes au modèle se défendent tous
deux ; ce qui ne se défend pas, c'est de la laisser sans décision écrite. Le rapport
contrôle ainsi rétroactivement le plan de test : une instruction manquante sans
scénario signale un trou dans l'analyse du besoin.

### B. La branche partielle

Les branches partielles se traitent après les lignes manquantes, parce qu'elles
sont plus difficiles à interpréter. Une condition dont les deux issues mènent à
deux endroits différents du fichier en produit une dès qu'une seule de ces issues
est exercée. Le socle en donne le cas courant : une réservation dont la plage a
commencé ne s'annule plus, et le refus rend 409 `annulation_tardive`.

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

Écrite sur une seule ligne, la condition ne montrerait rien de tel : un `return`
unique n'offre qu'une destination, et les deux issues y aboutissent au même endroit.
Une campagne dont tous les tests annulent une plage à venir n'exerce que la sortie
silencieuse : la condition est notée à issue incomplète, et la levée du refus
apparaît dans la colonne des manques. Les deux colonnes se lisent ensemble, l'une
nommant l'instruction jamais exécutée, l'autre la condition dont une issue n'a
jamais été prise.

Le réflexe utile est de séparer avant de couvrir : deux conditions successives
donnent deux tests nommés, là où une expression unique donne une branche illisible.
Un `elif` jamais emprunté se traite pareil, et un `# pragma: no cover` posé sur une
branche atteignable est le seul vrai mensonge de ce chapitre.

<a id="09-iv-ce-que-la-couverture-ne-mesure-pas"></a>

## IV. Ce que la couverture ne mesure pas

La mesure observe des instructions et des sauts, jamais les assertions, l'ordre des
appels ni les valeurs reçues : tout ce qui fait un bon test lui échappe.

### A. L'assertion faible

Un test peut traverser une route entière sans rien vérifier, et la mesure le
comptera exactement comme un test qui vérifie.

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

Ce test exerce la route, la validation du modèle, le service et l'écriture en
base. Il vérifie un statut, et rien du reste : ni l'identifiant rendu, ni l'en-tête
`Location` que le contrat exige sur un 201. Un service qui rendrait un corps vide
passerait sans broncher.

La version extrême est un test sans aucune assertion : pytest l'accepte, la mesure
le compte, et il ne peut pas échouer. Le remède n'est pas un outil de couverture,
c'est le contrat : une assertion par promesse, un 201 rend un identifiant et un
`Location`, un 409 rend un code et un message. Ce que la mesure ne voit pas, la
famille des tests de mutation le verrait ; c'est un autre outil, hors de ce module.

### B. Le scénario absent

La mesure porte sur des instructions et des sauts, jamais sur des séquences. Un
scénario du contrat en enchaîne plusieurs : créer une réservation, l'annuler, en
créer une autre sur la même période. Trois tests séparés peuvent couvrir chaque
ligne du service sans qu'aucun ne joue la séquence : la promesse qui compte, une
annulation libère la salle, n'aura jamais été vérifiée de bout en bout.

Le même angle mort se cache dans les valeurs. Une condition sur l'effectif comparé à
la capacité de la salle est couverte par un effectif de vingt et un, que la salle en
accueille vingt, deux cents ou cinq cents : le rapport ne distingue pas ces cas,
alors que la valeur exactement égale à la capacité est la borne qui compte.

<a id="09-v-seuil-utile-et-effet-pervers"></a>

## V. Seuil utile et effet pervers

Un seuil transforme une mesure en objectif, et un objectif se poursuit pour
lui-même : quand une mesure devient une cible, elle cesse d'être une bonne mesure.

| Geste | Effet sur le chiffre | Effet sur la suite |
| --- | --- | --- |
| ajouter le test d'une promesse du contrat | monte un peu | protège une promesse |
| ajouter un test sans assertion | monte autant | ne protège rien, et brouille les rouges |
| poser un `pragma` sur du code atteignable | monte | masque le manque pour de bon |
| découper une fonction pour changer le rapport | bouge | ajoute du code que personne ne demande |
| retirer une branche impossible | bouge peu | raccourcit le code et la relecture |
| baisser le seuil | baisse | acceptable si c'est écrit et daté |

Un seuil garde pourtant une vertu, à condition d'être modeste : il empêche la
chute silencieuse. Un plancher bas sur tout le dépôt attrape la campagne qui perd
dix points sans que personne ne l'ait vu, et une exigence plus haute sur le code
nouveau tient dans la durée sans demander de reprendre l'existant. Ce qu'on écrit
dans une revue n'est donc pas un pourcentage mais une question : quelle promesse
n'est exercée par aucun test, quelles valeurs de borne sont absentes, quel chemin
d'erreur n'a jamais été emprunté ; et un seuil qui descend s'écrit, avec sa raison
et sa date.

<a id="09-exercices"></a>

## Exercices

### Exercice 18 - Mesurer une suite, lire le rapport et nommer deux angles morts

Le fichier `app/services/reservations.py` contient, écrit dans ce chapitre, les
fonctions `places_restantes`, `normaliser_demandeur` et `verifier_effectif`, avec la
classe `CapaciteDepassee` dérivée d'`ErreurMetier`. Trois tests les exercent, dont
deux demandent la fixture `salle` : elle n'est pas redéfinie dans le fichier de test,
elle vient du `conftest.py` du chapitre 05.

```python
# tests/conftest.py - la fixture du chapitre 05
import pytest


@pytest.fixture
def salle(client):
    """Rend une salle enregistrée, que le test n'a pas créée lui-même."""
    reponse = client.post("/salles", json={"nom": "Arago", "capacite": 8})
    assert reponse.status_code == 201, reponse.json()
    return reponse.json()
```

```python
# tests/test_reservations.py
from app.services.reservations import (
    normaliser_demandeur,
    places_restantes,
    verifier_effectif,
)


def test_places_restantes_sur_une_salle_a_moitie_pleine(salle):
    assert places_restantes(salle, 4) == 4


def test_normaliser_un_demandeur_entoure_d_espaces():
    assert normaliser_demandeur("  Robin Hotton  ") == "Robin Hotton"


def test_effectif_dans_les_bornes(salle):
    assert verifier_effectif(salle, 5) is None
```

1. Lancez la campagne avec `--cov=app --cov-branch --cov-report=term-missing`,
   puis recopiez le tableau obtenu.
2. Pour chaque instruction jamais exécutée, dites à quel scénario elle correspond
   et si ce scénario figure dans votre plan de test.
3. Nommez deux angles morts utiles, en distinguant une instruction manquante
   d'une branche partielle.
4. Dites lequel vous traitez en premier, et pourquoi ce n'est pas le plus gros.

<details>
<summary>Corrigé - Exercice 18</summary>

**1. La campagne.** La commande imprime le résultat des tests puis un tableau dont
la dernière ligne, `TOTAL`, agrège les fichiers ; c'est la liste des manques qu'on
recopie, le compte exact dépendant de la version de l'outil.

**2. Les manques, nommés.** Trois instructions jamais exécutées, trois conditions
à issue incomplète.

| Où | Ce qui manque | Type | Scénario correspondant |
| --- | --- | --- | --- |
| `places_restantes` | l'affectation `restantes = 0` | instruction | des prises supérieures à la capacité |
| `normaliser_demandeur` | l'affectation `nom = "anonyme"` | instruction | un demandeur vide ou fait d'espaces |
| `verifier_effectif` | la levée de `CapaciteDepassee` | instruction | un effectif supérieur à la capacité |
| `places_restantes` | la condition `if restantes < 0` | branche | le cas où les prises dépassent |
| `normaliser_demandeur` | la condition `if not nom` | branche | un demandeur vide ou fait d'espaces |
| `verifier_effectif` | la condition `if effectif > salle["capacite"]` | branche | un effectif supérieur à la capacité |

**3. Deux angles morts, et leur décision.** La levée de `CapaciteDepassee` est une
instruction manquante sur une règle métier : le contrat promet un 409 de code
`capacite_depassee` quand l'effectif dépasse la salle, et aucun test ne l'exerce,
donc elle vaut un test. Le corps du `if not nom` est une garde qu'une chaîne vide
n'atteint jamais, le modèle la refusant avant, mais qu'un demandeur fait d'espaces
atteint, puisque les espaces se réduisent à rien : il vaut donc une décision écrite,
garder la garde et la tester, ou refuser ces chaînes au modèle.

**4. Lequel en premier.** La capacité : c'est un refus du contrat, visible de
l'utilisateur, et une erreur y produit un 500 ou une réservation acceptée.

```python
import pytest

from app.services.reservations import CapaciteDepassee


def test_effectif_superieur_a_la_capacite(salle):
    with pytest.raises(CapaciteDepassee) as refus:
        verifier_effectif(salle, 21)

    assert refus.value.code == "capacite_depassee"
    assert refus.value.statut == 409
    assert "21" in refus.value.message
```

</details>

### Exercice 19 - Ajouter le test d'une branche métier, retirer un test qui n'apporte rien

La suite suivante couvre la création d'une réservation, au niveau de la route.

```python
# tests/test_api_reservations.py
CORPS = {
    "salle_id": 1,
    "debut": "2027-01-11T09:00:00+01:00",
    "fin": "2027-01-11T11:00:00+01:00",
    "demandeur": "Robin Hotton",
    "effectif": 8,
}


def test_creation_renvoie_201(client, salle):
    reponse = client.post("/reservations", json={**CORPS, "salle_id": salle["id"]})
    assert reponse.status_code == 201


def test_creation_ecrit_la_reservation(client, salle, session):
    reponse = client.post("/reservations", json={**CORPS, "salle_id": salle["id"]})
    assert reponse.status_code == 201
    assert reponse.headers["location"].endswith(str(reponse.json()["id"]))
    assert reponse.json()["demandeur"] == "Robin Hotton"
    assert session.exec(select(Reservation)).one().salle_id == salle["id"]
```

1. Désignez le test qui n'apporte rien, et dites ce qui le rend redondant.
2. Écrivez le test de la branche métier absente : une réservation dont l'effectif
   dépasse la capacité de la salle, refusée en 409 avec le code
   `capacite_depassee` et un message qui cite la valeur demandée.
3. Dites ce que ce test ajoute au rapport, et ce qu'il ajoute à la confiance que
   vous pouvez affirmer. Les deux réponses ne se ressemblent pas.
4. Supprimez le test retenu, relancez la campagne, et dites ce qui a changé.

<details>
<summary>Corrigé - Exercice 19</summary>

**1. Le test à retirer.** `test_creation_renvoie_201` double
`test_creation_ecrit_la_reservation` : même route, même corps, même chemin
d'exécution, et une assertion plus faible déjà contenue dans les quatre du second.
Quelle modification du code ferait tomber ce test sans faire tomber l'autre ?
Aucune, donc il est à retirer.

**2. Le test de la branche métier.**

```python
def test_effectif_superieur_a_la_capacite_refuse(client, salle):
    reponse = client.post(
        "/reservations",
        json={**CORPS, "salle_id": salle["id"], "effectif": 21},
    )

    assert reponse.status_code == 409
    corps = reponse.json()
    assert corps["code"] == "capacite_depassee"
    assert "21" in corps["message"]
```

La fixture `salle` porte une capacité de huit : un effectif de vingt et un
déclenche le refus, et les trois assertions couvrent le statut, le code et le message.

**3. Ce qu'il ajoute, et à quoi.** Au rapport, peu de choses : la levée de
`CapaciteDepassee` si aucun test unitaire ne l'exerce déjà, car la route, la
validation et le service étaient déjà traversés. À la confiance, beaucoup : la
promesse du contrat est prouvée de bout en bout, du corps de la requête au corps
de la réponse. C'est l'écart que la mesure ne sait pas rendre.

**4. Après suppression.** Le tableau ne bouge qu'à la marge, quelques instructions
sortant du dénominateur. Si le chiffre change beaucoup, c'est que le test supprimé
exerçait du code que les autres n'exerçaient pas : la suppression est prématurée.
Un retrait se décide en relançant la campagne, jamais sur la lecture du code seul.

</details>

---

[← Chapitre précédent](08-tests-api.md) · [Sommaire](Readme.md) · [Chapitre suivant →](10-recette.md)
