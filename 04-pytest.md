[← Chapitre précédent](03-pyramide-tests.md) · [Sommaire](Readme.md) · [Chapitre suivant →](05-fixtures.md)

# 04 - pytest : assertions, organisation et paramétrage

## Objectifs

Le chapitre précédent a réparti les scénarios entre les niveaux de test ; il reste l'outil
qui les exécute. pytest découvre des fonctions par leur nom, lit des résultats par des
assertions, et se règle dans un fichier du projet.

À l'issue de ce chapitre, vous serez capable de :

- écrire un test que pytest découvre, et reconnaître ce qu'il ignore sans le dire ;
- formuler une assertion qui nomme la propriété vérifiée ;
- organiser les fichiers de test et fixer les règles de la campagne dans le projet ;
- remplacer une série de tests copiés-collés par un test paramétré ;
- déclarer un marqueur et lancer une campagne rapide sans exécuter le reste.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. Découverte et conventions](#04-i-découverte-et-conventions)
- [II. Assertions et messages utiles](#04-ii-assertions-et-messages-utiles)
- [III. Organisation et configuration](#04-iii-organisation-et-configuration)
- [IV. `parametrize`](#04-iv-parametrize)
- [V. Marqueurs et sélection](#04-v-marqueurs-et-sélection)
- [Exercices](#04-exercices)

<a id="04-i-découverte-et-conventions"></a>

## I. Découverte et conventions

Une campagne qui ne trouve aucun test ressemble à une campagne qui passe : même silence,
même absence de rouge. La première chose à connaître n'est donc pas la syntaxe d'un test,
mais la règle que pytest applique pour décider ce qu'il exécute.

### A. Noms de fichiers, noms de fonctions

pytest part du dossier où la commande est lancée, ou de celui qu'une option désigne, et
applique trois filtres. Le filtre porte sur le nom, jamais sur le contenu.

| Ce qui est examiné | Forme retenue | Option qui la change |
| --- | --- | --- |
| fichiers | `test_*.py`, `*_test.py` | `python_files` |
| fonctions | nom commençant par `test` | `python_functions` |
| classes | nom commençant par `Test`, sans `__init__` | `python_classes` |

```python
# tests/test_capacite.py
from app.models.salle import SalleCreate


def test_capacite_normale_acceptee():
    assert SalleCreate(nom="Atelier", capacite=12).capacite == 12


def verifie_capacite_nulle():
    """Jamais exécutée : le nom ne commence pas par test."""
    SalleCreate(nom="Atelier", capacite=0)
```

`python -m pytest` rend ici `1 passed`, même si le fichier contient deux fonctions. Une
classe collectée est une classe dont le nom commence par `Test` et qui ne définit pas
`__init__` ; nommée `CapaciteTest`, ou pourvue d'un constructeur, elle est ignorée.

### B. Ce qui est ignoré en silence

Les cas de silence se comptent sur une main : un fichier mal nommé, une fonction
`verifie_...`, une classe dont le nom ne commence pas par `Test`, un dossier hors de `testpaths` le jour où cette
option est posée (section III), et une campagne lancée depuis un autre dossier.

Le symptôme est toujours le même : la ligne `no tests ran`, et un code de sortie 5, que
pytest réserve au cas où rien n'a été collecté. Le contrôle le moins cher est la collecte
seule, `python -m pytest --collect-only -q`, qui énumère ce qu'une campagne exécuterait sans
rien exécuter.

Deux réglages rendent le silence bruyant : `--strict-markers`, qui transforme un marqueur
inconnu en erreur (section V), et `filterwarnings = ["error"]`, qui traite les avertissements
comme des échecs et attrape ainsi `def test_capacite(): return salle.capacite == 12`, dont la
valeur de retour est ignorée puisqu'un test n'affirme que par `assert`.

<a id="04-ii-assertions-et-messages-utiles"></a>

## II. Assertions et messages utiles

Un échec n'a de valeur que s'il dit quoi corriger : le nom du test est la promesse,
l'assertion la phrase qui la tient, et l'échec doit joindre les deux.

### A. Une assertion par propriété

Une propriété, ici, est ce que le nom du test annonce. Un test qui vérifie le code de statut,
l'en-tête et le corps sous un nom qui n'en annonce qu'un ment sur ce qu'il prouve, et son
premier échec masque les deux autres. `client` désigne le client de test de l'application.

```python
def test_creation_salle_rend_201():
    reponse = client.post("/salles", json={"nom": "Atelier", "capacite": 12})
    assert reponse.status_code == 201


def test_creation_salle_rend_la_salle_creee():
    reponse = client.post("/salles", json={"nom": "Atelier", "capacite": 12})
    corps = reponse.json()
    assert corps["nom"] == "Atelier"
    assert corps["capacite"] == 12
```

Deux tests plutôt qu'un, donc deux créations au lieu d'une : c'est le prix, payé une fois
dans une préparation partagée. Quand l'assertion tombe, pytest réécrit l'expression et
affiche la valeur obtenue puis la valeur attendue, sous la forme `assert 422 == 201`. La
cause du refus est dans le corps de la réponse, que ce message ne montre pas : c'est le cas
où le message ajouté après une virgule rend service, `assert reponse.status_code == 201,
f"corps rendu : {reponse.text}"`, et le rapport nomme alors le champ fautif, au lieu du seul
code de statut HTTP (HyperText Transfer Protocol).

![Les quatre zones d'un échec de test, du nom du test à la ligne fautive, avec ce qu'on lit dans chacune](assets/anatomie-echec-test.svg)

Une assertion nomme une valeur précise : `assert corps["nom"]` passe pour une chaîne vide,
`assert corps["nom"] == "Atelier"` dit ce qu'on attend. Une seconde propriété, elle, appelle
un second test.

### B. `pytest.raises` et le contenu d'une erreur

Quand le code est censé refuser, le test vert est celui qui obtient l'exception.
`pytest.raises` inverse donc le verdict : le bloc doit lever l'exception nommée, et le test
échoue si rien n'est levé.

```python
import pytest
from pydantic import ValidationError

from app.models.reservation import ReservationCreate

CORPS = {"salle_id": 1, "debut": "2027-01-11T10:00:00+01:00",
         "fin": "2027-01-11T09:00:00+01:00", "demandeur": "Camille", "effectif": 6}


def test_fin_avant_debut_refusee():
    with pytest.raises(ValidationError):
        ReservationCreate(**CORPS)
```

`pytest.raises` s'emploie sur une exception, pas sur un code de statut : un client de test
rend la réponse d'un refus, il ne la lève pas, et une 404 s'observe par
`reponse.status_code == 404`.

Le paramètre `match` filtre sur le texte de l'exception, par recherche et non par égalité,
avec une expression régulière : `pytest.raises(ValidationError, match="postérieure au début")`
sur le même appel. La recherche accepte un fragment, et l'argument étant une expression
régulière, un point y vaut n'importe quel caractère et une parenthèse s'échappe par `re.escape`.

Jusqu'où affirmer sur un message ? Un message est de la prose : il se reformule, se traduit,
et le test tombe à chaque retouche sans qu'aucun comportement n'ait changé. La règle tenable
est d'affirmer sur le fragment qui nomme la règle, jamais sur la phrase entière ; quand le
code expose un identifiant stable, c'est lui qu'on affirme et le message redevient libre.

<a id="04-iii-organisation-et-configuration"></a>

## III. Organisation et configuration

Une suite de tests est un projet dans le projet : elle a ses fichiers, ses règles, et un
endroit unique où ses décisions sont écrites.

### A. `tests/`, `conftest.py`, ce qui se partage

Les tests se rangent en miroir des domaines de l'application, non en miroir des fichiers
source : un fichier par domaine, un sous-dossier pour un niveau séparé, et `conftest.py` à
la racine de `tests/`.

`conftest.py` est lu par pytest avant les tests du dossier qui le contient et de ses
sous-dossiers. Ce qu'il définit n'a pas besoin d'être importé : le nom de la fonction devient
un paramètre de test.

```python
# tests/conftest.py, avec pytest, TestClient et app importés en tête
@pytest.fixture
def client() -> TestClient:
    return TestClient(app)
```

Un test du même dossier l'obtient en le nommant : `def test_liste_des_salles_vide(client):`.
Un `client = TestClient(app)` écrit en tête de fichier serait construit à l'import et partagé
par tous les tests du fichier, quand une fixture est appelée à chaque test. Le client ne
porte pas d'état, mais la base en porte : sa préparation s'écrit donc une seule fois, deux
fichiers qui préparent chacun la leur divergeant à la première évolution.

Le critère de montée tient en deux lignes : un élément monte quand deux fichiers en ont
besoin, ou quand sa préparation porte une décision qui doit exister une seule fois, comme
quelle application ou quelle base. Le reste demeure local au fichier.

### B. `pyproject.toml`, le fichier qui fixe les règles

Une option tapée à la main n'existe que pour la personne qui l'a tapée. Les règles du projet
s'écrivent dans `pyproject.toml`, et s'appliquent à toute campagne lancée depuis ce dossier,
y compris celle de l'intégration continue.

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
pythonpath = ["."]
addopts = "-ra --strict-markers"
filterwarnings = ["error"]
markers = [
    "rapide: ne touche ni base de données ni réseau",
    "lent: demande une base, un fichier ou un service",
]
```

`testpaths` fait démarrer la collecte dans `tests/` et laisse le reste du dépôt hors
parcours, ce qui accélère la campagne et pose le revers de la section I : un fichier rangé
ailleurs n'est plus vu. `pythonpath` ajoute la racine au chemin d'import, ce que
`python -m pytest` fait déjà depuis la racine, mais qui tient ici même si la commande part
d'un autre outil. `addopts` ajoute `-ra` et `--strict-markers` à chaque campagne : `-ra`
réclame en fin de rapport le résumé de tout ce qui n'est pas passé, tests écartés et leurs
raisons compris, et `--strict-markers` refuse un marqueur non déclaré au lieu de l'ignorer.
`filterwarnings` traite les avertissements comme des échecs, et `markers` déclare les
marqueurs.

<a id="04-iv-parametrize"></a>

## IV. `parametrize`

Quatre tests qui ne diffèrent que par une valeur sont un seul test écrit quatre fois : la
duplication n'ajoute pas de couverture, elle ajoute des endroits à corriger et un cas qu'on
oubliera.

### A. Un test, plusieurs cas

Un test de borne s'écrit d'abord pour une valeur, puis se recopie pour chaque valeur voisine,
avec le même corps : `test_capacite_zero_refusee` appelle `SalleCreate(nom="Atelier",
capacite=0)` sous `pytest.raises(ValidationError)`, et `test_capacite_negative_refusee` fait
de même pour `-1`. `parametrize` extrait précisément cette valeur variable.

```python
# une fonction, quatre cas
@pytest.mark.parametrize("capacite", [0, -1, 501, 2000])
def test_capacite_hors_bornes_refusee(capacite):
    with pytest.raises(ValidationError):
        SalleCreate(nom="Atelier", capacite=capacite)
```

Le décorateur appelle la fonction une fois par valeur et présente chaque appel comme un test
distinct : le rapport rend `4 passed`, quatre lignes nommées d'après la valeur, pour la
couverture des quatre fonctions écrites à la main. Plusieurs paramètres se déclarent de la
même façon, sous forme de tuples.

La limite est nette : le paramétrage ne convient que si le corps est identique partout. Dès
que le résultat attendu change le déroulement, il faut deux tests, sans quoi un `if` dans le
corps cache deux comportements derrière un même verdict et le rapport ne dit plus lequel est
tombé.

### B. Identifiants lisibles et cas nommés

Sans nom, l'identifiant d'un cas est la valeur convertie en texte, ce qui devient illisible
dès qu'un tuple apparaît. La liste `ids` nomme les cas dans l'ordre et se décale dès qu'on
insère une valeur en tête ; la forme suivante nomme chaque cas sur place.

```python
@pytest.mark.parametrize(
    "capacite",
    [
        pytest.param(0, id="capacite nulle"),
        pytest.param(-1, id="capacite negative"),
        pytest.param(501, id="un au-dessus du maximum"),
    ],
)
def test_capacite_refusee(capacite):
    with pytest.raises(ValidationError):
        SalleCreate(nom="Atelier", capacite=capacite)
```

Le rapport affiche `test_capacite_refusee[capacite nulle]`, et la sélection par nom fonctionne
sur cet identifiant. `pytest.param` accepte en plus un argument `marks=`, qui marque un cas
sans marquer les autres (section V).

<a id="04-v-marqueurs-et-sélection"></a>

## V. Marqueurs et sélection

Toute la suite ne se lance pas à chaque frappe. Il faut pouvoir demander une partie de la
campagne sans réorganiser les fichiers pour cela. Un marqueur est une étiquette posée par un
décorateur : il ne change pas l'exécution du test, il le rend sélectionnable.

```python
# tests/test_reservations.py, avec les quatre dates de l'exercice 6
@pytest.mark.rapide
def test_deux_plages_qui_se_touchent_ne_se_chevauchent_pas():
    assert chevauche(DEBUT_A, FIN_A, DEBUT_B, FIN_B) is False


@pytest.mark.lent
def test_creation_puis_annulation_libere_la_plage(client):
    ...  # le corps demande une base de test
```

Un marqueur s'applique à une fonction, à une classe entière, ou à un module par la variable
`pytestmark` posée en tête de fichier. Un test peut en porter deux, et c'est ce qu'un dossier
ne sait pas faire : `tests/unit/` range un test par niveau, un marqueur dit ce qu'il coûte.

```bash
python -m pytest -m rapide
python -m pytest -m "not lent"
```

`-m` filtre sur les marqueurs, `-k` sur les noms, et les deux acceptent `and`, `or`, `not` et
des parenthèses. Sur le fichier ci-dessus, `-m rapide` rend `1 passed, 1 deselected`. Un
marqueur mal orthographié, lui, ne casse rien : sans déclaration, pytest avertit et poursuit,
`-m rapide` ne sélectionne aucun test, et la campagne affiche `no tests ran` avec le code de
sortie 5. `--strict-markers` transforme cette faute de frappe en erreur de collecte.

<a id="04-exercices"></a>

## Exercices

### Exercice 6 - Faire échouer un test exprès

Le service de réservation porte cette fonction, et son test est vert.

```python
# app/services/reservations.py
def chevauche(
    debut_a: datetime, fin_a: datetime, debut_b: datetime, fin_b: datetime
) -> bool:
    """Deux plages se chevauchent si chacune commence avant que l'autre ne finisse."""
    return debut_a < fin_b and debut_b < fin_a
```

```python
# tests/unit/test_chevauchement.py
DEBUT_A = datetime.fromisoformat("2027-01-11T09:00:00+01:00")
FIN_A = datetime.fromisoformat("2027-01-11T10:00:00+01:00")
DEBUT_B = datetime.fromisoformat("2027-01-11T10:00:00+01:00")
FIN_B = datetime.fromisoformat("2027-01-11T11:00:00+01:00")


def test_deux_plages_qui_se_touchent_ne_se_chevauchent_pas():
    assert chevauche(DEBUT_A, FIN_A, DEBUT_B, FIN_B) is False
```

1. cassez la fonction d'un cran, en remplaçant les deux `<` par `<=`, puis relevez ce que la
   campagne affiche ;
2. rétablissez la fonction et vérifiez que le test repasse ;
3. écrivez à côté un test qui passerait quoi qu'il arrive, et dites en une phrase pourquoi il
   ne prouve rien ;
4. donnez le signe qui, à la lecture d'un test, annonce qu'il ne peut pas échouer.

<details>
<summary>Corrigé - Exercice 6</summary>

**1. La fonction cassée, et l'échec.** Seule la ligne du retour change, en
`return debut_a <= fin_b and debut_b <= fin_a`, et le test affiche alors `assert True is
False` : la valeur rendue, puis la valeur attendue, avec le nom du test et la ligne de
l'assertion. Le défaut est donc nommé sans qu'on ait ouvert le fichier du service. `is False`
plutôt que `not chevauche(...)` n'est pas un détail de style : l'échec affiche la valeur
rendue au lieu d'une négation à interpréter.

**2. Le rétablissement.** Les deux `<` reviennent, la campagne rend `1 passed`. Un test qu'on
a vu rouge puis vert est un test dont on sait qu'il mesure quelque chose.

**3. Le test qui ne peut pas échouer.**

```python
def test_chevauchement_verifie_par_lui_meme():
    resultat = chevauche(DEBUT_A, FIN_A, DEBUT_B, FIN_B)
    assert resultat == chevauche(DEBUT_A, FIN_A, DEBUT_B, FIN_B)
```

Cette assertion compare la fonction à elle-même : elle est vraie par construction, quelle que
soit la valeur rendue. Un `assert True` dirait la même chose en moins de caractères. Le test
prouve que pytest tourne, pas que le chevauchement est correct.

**4. Les signes d'un test qui ne peut pas échouer.**

- l'attendu est recalculé par le code testé, comme ci-dessus ;
- l'assertion porte sur une constante, ou sur une valeur relue du même appel ;
- aucun cas ne devrait être refusé, alors que la fonction a une branche de refus ;
- le test n'a jamais été vu rouge, ni à l'écriture, ni depuis.

Un test qu'on n'a jamais vu échouer n'est pas un test, c'est une ligne qui passe.

</details>

### Exercice 7 - Quatre tests copiés-collés en un seul

Voici un des quatre tests écrits à la main sur les bornes de capacité d'une salle, entre 1 et
500 ; les trois autres ne diffèrent que par la valeur, -1, 501 et 2000.

```python
def test_capacite_zero_refusee():
    with pytest.raises(ValidationError):
        SalleCreate(nom="Atelier", capacite=0)
```

1. réécrivez les quatre tests en un seul test paramétré, avec un identifiant lisible par cas ;
2. dites combien de tests le rapport affiche, avant et après ;
3. ajoutez le cas d'une capacité acceptée, 12, et expliquez pourquoi il ne peut pas entrer dans
   le même paramétrage.

<details>
<summary>Corrigé - Exercice 7</summary>

**1. Le test paramétré.**

```python
@pytest.mark.parametrize(
    "capacite",
    [
        pytest.param(0, id="capacite nulle"),
        pytest.param(-1, id="capacite negative"),
        pytest.param(501, id="un au-dessus du maximum"),
        pytest.param(2000, id="tres au-dessus du maximum"),
    ],
)
def test_capacite_hors_bornes_refusee(capacite):
    with pytest.raises(ValidationError):
        SalleCreate(nom="Atelier", capacite=capacite)
```

**2. Le compte.** Avant, le rapport rend `4 passed`, une ligne par fonction ; après, `4
passed` également, une ligne par cas, nommée `test_capacite_hors_bornes_refusee[capacite
nulle]` et ainsi de suite. La couverture ne bouge pas, c'est le nombre d'endroits où corriger
qui passe de quatre à un.

**3. Le cas accepté.**

```python
def test_capacite_dans_les_bornes_acceptee():
    salle = SalleCreate(nom="Atelier", capacite=12)
    assert salle.capacite == 12
```

Il ne peut pas rejoindre le paramétrage : un cas accepté n'attend pas d'exception, il attend
une valeur, et le faire entrer demanderait un `if` sur la valeur attendue. Le test porterait
alors un nom qui ment, `test_capacite_hors_bornes_refusee[12]` affirmant le contraire de son
titre. Deux propriétés, deux tests ; le fichier rend `5 passed`.

</details>

### Exercice 8 - Deux marqueurs et une campagne rapide

Un projet n'a pas encore de configuration pytest. Trois tests vivent dans
`tests/test_reservations.py` : le refus d'une fin antérieure au début et le chevauchement
détecté par le service, tous deux sans base ni réseau, puis une création suivie d'une
annulation par le client de test, qui demande une base.

1. déclarez deux marqueurs, `rapide` et `lent`, avec leur description, dans le fichier de
   configuration du projet ;
2. marquez les trois tests ;
3. donnez les deux commandes qui n'exécutent que les rapides, l'une par le marqueur, l'autre
   par exclusion, et la ligne de résumé attendue ;
4. dites ce que produit `-m rapide` si un décorateur écrit `@pytest.mark.rapid` sans
   déclaration, puis ce que produit `--strict-markers` dans le même cas.

<details>
<summary>Corrigé - Exercice 8</summary>

**1. La configuration.**

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = "--strict-markers -ra"
markers = [
    "rapide: ne touche ni base de données ni réseau",
    "lent: demande une base, un fichier ou un service",
]
```

**2. Les trois tests marqués.** Le corps de la réservation et les quatre dates sont ceux de
l'exercice 6 ; seule l'étiquette change.

```python
# tests/test_reservations.py
@pytest.mark.rapide
def test_fin_avant_debut_refusee():
    with pytest.raises(ValidationError):
        ReservationCreate(**CORPS)


@pytest.mark.rapide
def test_chevauchement_detecte_par_le_service():
    assert chevauche(DEBUT_A, FIN_A, DEBUT_A, FIN_B) is True


@pytest.mark.lent
def test_creation_puis_annulation_libere_la_plage(client):
    ...  # prépare une base de test, hors du propos de l'exercice
```

**3. Les deux campagnes.** `python -m pytest -m rapide` et
`python -m pytest -m "not lent"` rendent la même ligne de résumé, `2 passed, 1 deselected` :
le troisième test n'est pas ignoré par accident, il est écarté et le compte le dit.

**4. La faute de frappe.** Sans déclaration et sans `--strict-markers`, pytest avertit et
poursuit : `@pytest.mark.rapid` ne correspond à aucune sélection, la campagne affiche
`no tests ran` et rend le code de sortie 5. Avec `--strict-markers`, la collecte s'arrête sur
une erreur qui nomme le marqueur inconnu, et la faute se voit au premier lancement.

</details>

---

[← Chapitre précédent](03-pyramide-tests.md) · [Sommaire](Readme.md) · [Chapitre suivant →](05-fixtures.md)
