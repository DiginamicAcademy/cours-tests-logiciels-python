[← Chapitre précédent](10-recette.md) · [Sommaire](Readme.md) · [Chapitre suivant →](12-TP-02-suite-tests.md)

# 11 - Organiser et fiabiliser une suite de tests

## Objectifs

La suite du TP-02 existe, elle couvre les routes de réservation, et sa recette est écrite. Le TP-02
est énoncé au chapitre 12, et ce chapitre-ci part de la suite qu'il demande de construire sans la
redécrire. Reste ce qui décide de sa durée de vie : où chaque test se range, comment on en lance une
partie, et à quelles conditions on peut croire son résultat. Une suite qui dépend de l'ordre,
de l'heure ou de la chance ne protège plus rien.

À l'issue de ce chapitre, vous serez capable de :

- organiser une arborescence de tests qui dit le niveau de chacun ;
- tenir une liste close de marqueurs et une sélection rapide ;
- rendre une suite indépendante de l'ordre, de la date et de l'aléatoire ;
- traiter un test instable au lieu de le tolérer ;
- écrire un premier workflow d'intégration continue qui installe les dépendances et lance les tests.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. Une arborescence qui dit le niveau](#11-i-une-arborescence-qui-dit-le-niveau)
- [II. Nommage et marqueurs](#11-ii-nommage-et-marqueurs)
- [III. Déterministes et indépendants](#11-iii-déterministes-et-indépendants)
- [IV. Temps d'exécution, tests instables et quarantaine](#11-iv-temps-dexécution-tests-instables-et-quarantaine)
- [V. Un premier workflow, minimal](#11-v-un-premier-workflow-minimal)
- [Exercices](#11-exercices)

<a id="11-i-une-arborescence-qui-dit-le-niveau"></a>

## I. Une arborescence qui dit le niveau

Un dossier `tests/` plat rend tous les fichiers identiques à la lecture. Or la première chose
qu'on veut savoir d'un test n'est pas son nom, c'est ce qu'il traverse.

### A. `tests/unit`, `tests/integration`, `tests/api`

Le critère de rangement est celui qui définit les niveaux : ce que le test laisse réel.

| Dossier | Ce que le test laisse réel | Ce qu'un échec localise | Commande ciblée |
| --- | --- | --- | --- |
| `unit` | la fonction et ses types | une branche, une fonction | `python -m pytest tests/unit` |
| `integration` | le code et une base SQLite | la requête, la contrainte, la session | `python -m pytest tests/integration` |
| `api` | l'application, la validation, une base de test | la route et son contrat d'échange | `python -m pytest tests/api` |

![L'arborescence d'une suite de tests en trois niveaux unit, integration et api, les marqueurs posés par niveau et les commandes pytest qui ciblent chacun](assets/arborescence-suite.svg)

Le chemin complet est celui du corrigé de l'exercice 22, qui le construit et le justifie.
Déplacer un fichier ne change rien à la découverte : un fichier `test_*.py` reste collecté où
qu'il soit sous `testpaths`. Ce que le rangement change est ailleurs : il rend possible une
campagne ciblée (`tests/unit` sans base) et il dit, dans la ligne d'échec du rapport, quel genre
de défaut chercher.

> ⚠️ **Deux fichiers de même nom.** Sans `__init__.py`, pytest importe chaque module sous son seul
> nom de fichier, sans son dossier : deux `test_reservations.py` rangés à deux niveaux se disputent
> alors le même nom de module, et la collecte échoue. Un `__init__.py` par dossier de niveau fait
> entrer le chemin dans le nom (`api.test_reservations`), et les deux cohabitent. L'autre issue,
> plus lisible, est de rendre les noms de fichiers uniques.

### B. Ce qui n'a pas de place claire

Un test de repository qui vérifie aussi que le refus d'unicité remonte en 409 traverse la base et
la route : il n'appartient proprement à aucun des deux dossiers.

La première réponse est de le couper en deux, et c'est presque toujours la bonne : la moitié
basse vérifie que la base refuse le doublon, la moitié haute que le refus devient un 409 lisible.
Deux tests courts, deux échecs qui désignent un coupable différent.

Quand le test doit rester entier, parce que l'enchaînement est ce qui est en jeu, il va dans le
dossier du niveau le plus haut qu'il exerce : son coût et son mode d'échec sont ceux de ce niveau.

Une fixture dont plusieurs niveaux ont besoin monte dans `tests/conftest.py` ; une fixture qu'un
seul niveau emploie reste dans le `conftest.py` de ce dossier. Le critère est le nombre de niveaux
qui en dépendent : une fixture d'API posée à la racine finit par être chargée par des tests
unitaires qui n'en veulent pas.

<a id="11-ii-nommage-et-marqueurs"></a>

## II. Nommage et marqueurs

Trois informations se répartissent sur trois supports, et les confondre produit des noms
illisibles. Le dossier dit le niveau, le nom dit la règle vérifiée, le marqueur dit à quelle
campagne le test appartient. Sélectionner une partie de la suite ne consiste donc jamais à
déplacer des fichiers.

### A. Un nom de test qui documente

Un nom de test se lit dans le fichier, et dans la ligne d'échec du rapport, souvent des mois plus
tard, par quelqu'un qui ne l'a pas écrit.

| Nom | Ce qui manque ou déborde |
| --- | --- |
| `test_1` | tout : ni sujet, ni condition, ni verdict |
| `test_reservation` | pas de verdict, on ne sait pas ce qui est attendu |
| `test_api_integration_reservation_salle_pleine_409` | le niveau est déjà dans le dossier, le code dans l'assertion |
| `test_refuse_une_reservation_si_la_salle_est_deja_prise` | sujet, condition et verdict, rien de plus |

Le nom porte le verbe du verdict (`refuse`, `rend`, `conserve`), la condition et le sujet. Il ne
porte ni le niveau, ni le nom de la fixture, ni un numéro d'ordre : tout cela est déjà écrit
ailleurs, et la forme longue se relit sans contexte.

### B. Une liste de marqueurs close

Un marqueur est une étiquette posée sur un test, que la ligne de commande sait filtrer. Il ne
déplace rien et ne change pas la collecte : il ajoute une dimension de sélection.

```toml
# pyproject.toml
[tool.pytest.ini_options]
testpaths = ["tests"]
pythonpath = ["."]
addopts = "--strict-markers"
markers = [
    "lent: démarre le serveur ou attend une ressource extérieure",
    "api: traverse une route par le client de test",
]
```

Deux réglages, deux rôles. `markers` déclare la liste et son sens. `addopts = "--strict-markers"`
transforme en erreur un marqueur non déclaré : sans lui, `@pytest.mark.lnet` passe pour un
marqueur quelconque, la sélection `-m "not lent"` l'ignore, et le test lent se retrouve dans la
campagne rapide sans que personne ne l'ait décidé.

> 💡 **Une liste close, pas une liste courte.** Chaque nouveau marqueur doit répondre à la
> question "quelle campagne sépare-t-il ?". Un marqueur qui n'en sépare aucune est un commentaire
> déguisé, et il vieillira sans être relu.

- `python -m pytest -m "not lent"` lance tout sauf ce qui est marqué lent ;
- `python -m pytest -m api` ne lance que le niveau d'API ;
- `python -m pytest -k chevauchement` filtre sur le nom, sans rien déclarer.

`xfail`, `skip`, `skipif`, `parametrize` et `usefixtures` sont fournis par pytest et n'ont pas à
être déclarés : `--strict-markers` ne les concerne pas.

<a id="11-iii-déterministes-et-indépendants"></a>

## III. Déterministes et indépendants

Un test qui passe seul et échoue dans la suite est pire qu'un test absent : il apprend à relancer
au lieu de lire. Déterministe veut dire même résultat quel que soit l'ordre, l'heure, et l'état
laissé par les autres.

### A. L'ordre, la date, l'aléatoire

Trois sources de hasard entrent dans une suite sans qu'on les ait invitées.

**L'ordre.** Un test qui compte les salles rendues par `GET /salles` et attend deux lignes suppose
qu'un test précédent en a créé deux. Il ne vérifie plus la route, il vérifie l'histoire de la
campagne, et il échoue dès qu'on le lance seul.

**La date.** Le socle refuse l'annulation d'une réservation dont le début est déjà passé. Un test
écrit avec une date future en dur passe aujourd'hui et échouera le jour où cette date sera
passée, sans qu'une ligne ait changé : le cas a changé de classe tout seul.

```python
# tests/api/test_reservations.py
def test_refuse_annulation_apres_le_debut(client, reservation_passee):
    reponse = client.delete(f"/reservations/{reservation_passee['id']}")
    assert reponse.status_code == 409
```

Toute la solidité de ce test tient dans la fabrique `reservation_passee`. Si elle écrit
`debut="2027-01-11T09:00:00+01:00"`, le test dépend du calendrier ; si elle exprime le début comme
un décalage par rapport à un instant figé, il ne dépend plus de rien, et la doublure d'horloge du
chapitre 06 est ce qui rend cet instant figé possible.

**L'aléatoire.** Une fabrique qui tire un nom ou un effectif au hasard produit un échec qui se
reproduit une fois sur cinquante, sans cause identifiable. Un test n'a pas besoin de variété : il
a besoin d'une valeur choisie, et d'une deuxième valeur choisie pour l'autre cas.

### B. Répéter, mélanger, isoler

Une commande répond à la question de l'indépendance en une seule campagne, sans rien installer.

```bash
python -m pytest --ff
```

`--ff` signifie failed first : pytest relit son cache et fait passer d'abord ce qui avait échoué.
L'ordre n'est plus celui du disque, et une dépendance d'ordre se manifeste tout de suite. Sa limite
est celle du cache : il ne déplace que ce qui a échoué la fois d'avant, donc une première campagne
doit l'amorcer.

Deux sondes complètent, sans dépendance. Un fichier seul
(`python -m pytest tests/api/test_reservations.py`) isole une dépendance entre fichiers ; un test
seul (`-k annulation`) la désigne au test près. Mélanger réellement l'ordre demande un greffon
comme `pytest-randomly` : c'est une dépendance de plus dans `requirements-dev.txt`, donc une
décision et non un réflexe.

<a id="11-iv-temps-dexécution-tests-instables-et-quarantaine"></a>

## IV. Temps d'exécution, tests instables et quarantaine

Une suite qu'on évite de lancer ne protège plus. On l'évite pour deux raisons : elle est trop
longue, ou on ne croit plus à ce qu'elle dit. Les deux se traitent, et pas de la même façon.

### A. Séparer le rapide du lent

La campagne par défaut est celle qu'on lance pendant qu'on écrit : tests unitaires, intégrations
sur base en mémoire, tests d'API sur le client de test. La campagne complète est celle qu'on lance
avant de pousser, et que l'intégration continue exécute.

```bash
python -m pytest -m "not lent"
python -m pytest
```

Le marqueur `lent` porte donc une décision, pas une mesure. `python -m pytest --durations=10`
affiche les dix tests les plus longs et donne de quoi décider, mais le plus lent n'est pas
forcément à marquer : celui qui prend du temps pour vérifier une règle métier reste dans la
campagne par défaut.

### B. Un test instable se répare ou sort

Un test qui échoue une fois sur cinq pose une question préalable : est-ce le test ou le code ?

**Le test est instable** quand son résultat dépend de ce qu'il ne commande pas : l'ordre, l'heure,
l'aléatoire, un état partagé, une temporisation. **Le défaut est réel** quand la condition qui
déclenche l'échec existe aussi en production : deux requêtes simultanées sur la même salle au même
moment, un fuseau horaire, une limite de ressource. Le premier se répare dans le test, le second
dans le code.

Le diagnostic tient en une phrase : reproduire l'échec en contrôlant l'entrée. S'il disparaît, le
coupable est le test ; s'il persiste à entrée identique, le coupable est le code.

Traiter veut dire réparer, pas tolérer. Trois gestes admis, dans cet ordre.

1. Supprimer la source d'instabilité : une fabrique déterministe, une horloge figée, une base
   remise à zéro.
2. Si le défaut est réel et hors périmètre du moment, mettre le test en quarantaine avec une marque
   d'échec attendu qui porte un motif.

```python
import pytest


@pytest.mark.xfail(
    reason="annulation tardive : comparaison de dates naive, correctif suivi",
    strict=True,
)
def test_refuse_annulation_apres_le_debut(client, reservation_passee):
    ...
```

`strict=True` fait échouer la suite si le test se met à passer : le jour où le code est corrigé, la
marque devient fausse et la suite le dit. Sans `strict`, un test réparé resterait marqué des mois
sans que personne ne le sache.

3. Si le test ne peut pas être réparé et ne couvre plus rien, il se supprime, en le disant. Ce qui
   n'est pas admis est de le laisser échouer : une suite rouge en permanence n'est plus lue, et une
   suite qu'on ne lit plus ne protège rien.

<a id="11-v-un-premier-workflow-minimal"></a>

## V. Un premier workflow, minimal

Le workflow répond à la question "est-ce que la suite passe ailleurs que sur ma machine ?". Il doit
faire deux choses et rien de plus : installer les dépendances, lancer les tests. Tout ce qu'il
ajoute est une chose de plus à lire quand il tombe.

```yaml
# .github/workflows/tests.yml
name: Tests

on: [push, pull_request]

jobs:
  tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-python@v7
        with:
          python-version: "3.12"
      - name: Installer les dépendances
        run: |
          python -m pip install --upgrade pip
          python -m pip install -r requirements.txt -r requirements-dev.txt
      - name: Lancer la suite
        run: python -m pytest
```

Les versions ci-dessus ont été relevées le 9 décembre 2026 sur les dépôts officiels des deux
actions : `actions/checkout` en 7.0.1 et `actions/setup-python` en 7.1.0, l'étiquette `v7`
désignant la dernière version de la branche majeure 7. La version de Python ne se relève pas :
c'est celle que le Readme du cours annonce comme minimale, 3.12.

`on` liste les événements déclencheurs. `jobs` contient les machines, et `steps` s'exécute dans
l'ordre sur la même machine, en s'arrêtant au premier échec. `uses` emploie une action écrite par
d'autres, `with` lui passe des paramètres, `run` exécute une commande du shell, et la barre
verticale ouvre un bloc de plusieurs lignes.

Deux points de vigilance, vérifiables à la première exécution. L'installation nomme les deux
fichiers de dépendances : c'est redondant si `requirements-dev.txt` commence par
`-r requirements.txt`, et c'est la seule forme qui reste juste si ce chaînage n'y est pas. Le
second point concerne `pyproject.toml` : `pythonpath = ["."]` ajoute la racine du dépôt au chemin
d'import, ce qui permet à `from app.main import app` de fonctionner sans installer le projet comme
paquet ; sans cette ligne, la suite passe sur un poste où le projet a été installé et échoue sur la
machine d'intégration.

Une suite vide rend un code de sortie non nul, donc le travail échoue : c'est ce qui empêche de
confondre un dépôt vert avec un dépôt testé.

Ce que ce workflow laisse à la suite du parcours, et c'est délibéré : le contrôle de style, la
vérification des types, la construction de l'image et sa publication dans un registre. Chacun
ajoute une étape, donc un mode de panne, et chacun s'apprend avec l'outil qui le porte.

<a id="11-exercices"></a>

## Exercices

### Exercice 22 - Réorganiser la suite sans changer un test
La suite du TP-02, celle qu'énonce le chapitre 12, tient dans un dossier `tests/` plat. Voici ses sept
fichiers.

| Fichier | Ce que fait le test |
| --- | --- |
| `test_chevauchement.py` | appelle la fonction de chevauchement sur deux plages, sans base ni client |
| `test_validation_modele.py` | construit un modèle de réservation invalide et attend l'erreur de validation |
| `test_salle_repository.py` | crée une salle par le repository, sur une vraie base SQLite |
| `test_unicite_reservation.py` | insère deux réservations sur la même salle et le même début, attend le refus de la base |
| `test_salles.py` | appelle `POST /salles`, `GET /salles` et `GET /salles/{salle_id}` par le client de test |
| `test_reservations.py` | appelle `POST /reservations` et `DELETE /reservations/{reservation_id}`, vérifie les codes |
| `test_sante.py` | les deux tests de fumée : l'application démarre, `GET /salles` répond |

1. Placez chaque fichier dans un dossier de niveau, avec le critère qui l'y envoie en une phrase.
2. Deux fichiers sont ambigus au premier regard. Nommez-les et dites ce qui tranche.
3. Répartissez le `conftest.py` entre la racine et les dossiers, en justifiant chaque descente.
4. Si un même nom de fichier existait à deux niveaux, que casserait la première collecte, et
   quelles sont les deux façons de le régler ?

La consigne est de ne changer aucun test : ni une assertion, ni une signature de fixture, ni un nom
de fonction. Seul l'emplacement change.

Auto-évaluation, à cocher au fur et à mesure :

- [ ] chaque fichier est dans un seul dossier, et le critère est écrit
- [ ] aucun fichier de niveau ne dépend d'une fixture propre à un autre niveau
- [ ] la collecte passe sans erreur de nom de module
- [ ] `python -m pytest tests/unit` tourne sans ouvrir de base

<details>
<summary>Corrigé - Exercice 22</summary>

**1. Le classement, avec le critère.**

| Fichier | Dossier | Critère |
| --- | --- | --- |
| `test_chevauchement.py` | `unit` | deux dates et une comparaison, rien d'autre n'est réel |
| `test_validation_modele.py` | `unit` | la contrainte est portée par le modèle et se déclenche à sa construction |
| `test_salle_repository.py` | `integration` | la requête a besoin d'une vraie base pour exister |
| `test_unicite_reservation.py` | `integration` | la contrainte vit dans la table, aucun double ne la porterait |
| `test_salles.py` | `api` | le client traverse la route, la validation et la base de test |
| `test_reservations.py` | `api` | même raison, et le contrat d'échange est ce qui est vérifié |
| `test_sante.py` | `api` | un test de fumée traverse l'application entière |

```text
tests/
├── conftest.py
├── unit/
│   ├── test_chevauchement.py
│   └── test_validation_modele.py
├── integration/
│   ├── test_salle_repository.py
│   └── test_unicite_reservation.py
└── api/
    ├── conftest.py
    ├── test_salles.py
    ├── test_reservations.py
    └── test_sante.py
```

**2. Les deux ambigus.**

`test_validation_modele.py` peut sembler relever de l'API, puisque la route refuse aussi un corps
invalide. Ce qui tranche est ce que le test instancie : s'il construit le modèle directement, il ne
traverse aucune route et il est unitaire. Le test d'API qui vérifie le 422 est un autre test, et il
existe déjà dans `test_reservations.py`.

`test_unicite_reservation.py` peut sembler relever de l'API, puisque le client reçoit un 409. Ce
qui tranche est l'objet de l'assertion : le test attend le refus de la base, pas sa traduction en
réponse. Les deux tests se complètent sans se doubler : l'un prouve que la règle tient dans la
table, l'autre qu'elle parvient au client sous une forme lisible.

**3. Le `conftest.py`, en deux étages.**

`tests/conftest.py` garde ce que plusieurs niveaux emploient : le moteur de base, la remise à zéro
du schéma, la session, les fabriques de salle et de réservation. `tests/api/conftest.py` garde la
fixture `client`, c'est-à-dire l'application avec ses dépendances remplacées et le client de test
monté dessus. Elle descend parce qu'un seul niveau en dépend : un test unitaire qui chargerait ce
fichier préparerait une base et une application dont il n'a aucun besoin.

**4. Ce qui casse à la première collecte.**

Rien, avec ces sept noms, parce qu'ils sont tous distincts. Le piège apparaît dès qu'un même nom
de fichier existe à deux niveaux, par exemple un `test_reservations.py` dans `api/` et un autre
dans `integration/` : sans `__init__.py`, les deux se disputent le même nom de module et la
collecte échoue.

- Renommer pour rendre les noms uniques : `test_reservations_api.py` et
  `test_reservations_base.py`. C'est le choix le plus lisible, et il ne coûte qu'un fichier renommé
  par collision ; le contenu du test ne bouge pas, seule son adresse change.
- Poser un `__init__.py` dans chaque dossier de niveau : le chemin complet entre dans le nom du
  module, au prix d'un fichier vide par dossier et d'un chemin d'import plus long dans les messages
  d'échec.

</details>

### Exercice 23 - Une commande, un marqueur, deux passes
La suite du TP-02 est complète, et elle tient dans un seul dossier.

1. Déclarez un marqueur `lent` dans la liste close du projet, avec son sens en une phrase, et faites
   en sorte qu'un marqueur non déclaré fasse échouer la campagne. Écrivez le bloc de
   `pyproject.toml` correspondant.
2. Écrivez les deux commandes, celle de la campagne rapide et celle de la campagne complète, et
   dites laquelle sert à quoi.
3. Prouvez le déterminisme par deux passes successives : dites exactement ce que vous comparez, et
   ce qui peut légitimement différer.
4. Marquez un test `lent`, puis lancez la campagne rapide. Que se passe-t-il tant qu'aucun test ne
   porte le marqueur ?

Auto-évaluation, à cocher au fur et à mesure :

- [ ] le marqueur `lent` figure dans `markers`, avec une phrase de sens
- [ ] `--strict-markers` est actif, et un marqueur inventé fait échouer la campagne
- [ ] les deux commandes sont écrites et lancées une fois chacune
- [ ] les deux passes rendent le même compte de tests passés

<details>
<summary>Corrigé - Exercice 23</summary>

**1. Déclaration du marqueur.**

```toml
# pyproject.toml
[tool.pytest.ini_options]
testpaths = ["tests"]
pythonpath = ["."]
addopts = "--strict-markers"
markers = [
    "lent: démarre le serveur ou attend une ressource extérieure",
]
```

`markers` déclare le nom et son sens, `--strict-markers` refuse tout marqueur absent de la liste.
Les deux sont nécessaires : sans la déclaration, le marqueur correct produit un avertissement à
chaque campagne ; sans la stricte, un marqueur mal orthographié passe inaperçu et la sélection ne le
filtre pas.

**2. Les deux commandes.**

```bash
python -m pytest -m "not lent"
python -m pytest
```

La première est la campagne de travail : elle rend un verdict sans rien démarrer, donc elle se lance
souvent. La seconde est la campagne de vérification : elle contient tout, y compris ce qui démarre
le serveur, et c'est elle qui sert avant de pousser et dans l'intégration continue. On écrit sous la
rapide, on pousse sous la complète.

**3. Les deux passes.**

```bash
python -m pytest
python -m pytest
```

Ce que l'on compare : le nombre de tests passés, la liste des noms en échec, et le code de sortie.
Deux passes identiques, sans ligne d'échec, prouvent la répétabilité : la suite ne dépend pas de l'état
laissé par la passe précédente. Elles ne disent rien de l'ordre, puisque la seconde rejoue exactement
l'ordre de la première. La preuve sur ce point se fait autrement : une passe mélangée, comme la
section III.B l'a posé, ou `--ff` sur un cache amorcé, décrit plus bas.

Ce qui peut légitimement différer : le temps d'exécution, qui n'est pas une preuve et ne se compare
pas ; la présence du cache de pytest, qui sert à `--lf` et à `--ff` sans changer un verdict ; le
contenu du fichier de base s'il est sur disque plutôt qu'en mémoire, ce qui est justement l'objet du
contrôle.

Un écart de compte a une cause précise : un test qui crée une donnée que le suivant compte, ou une
base qui n'est pas remise à zéro. La remise à zéro par test, installée au chapitre précédent, est ce
qui rend les deux passes identiques. Si le doute persiste sur le cache,
`python -m pytest -p no:cacheprovider` le désactive et ne laisse que la base comme variable. Un
troisième contrôle, gratuit, complète la preuve : `python -m pytest --ff` relit le cache et fait
passer d'abord les tests qui ont échoué ; l'ordre change, le verdict ne doit pas changer.

**4. Le marqueur posé, puis la campagne rapide.**

Tant qu'aucun test ne porte `lent`, `python -m pytest -m "not lent"` lance toute la suite. La
sélection est correcte et sans effet : elle retire un ensemble vide. C'est le signe que le marqueur
est déclaré mais pas encore placé, et il n'y a rien à corriger dans la configuration.

Une fois un test marqué, la campagne rapide le laisse de côté et la campagne complète le reprend. Le
seul cas qui mérite une correction est l'inverse : un test marqué `lent` qui ne démarre rien. Il
sort alors de la campagne de travail sans raison, et le marqueur devient un mensonge entretenu.

</details>

---

[← Chapitre précédent](10-recette.md) · [Sommaire](Readme.md) · [Chapitre suivant →](12-TP-02-suite-tests.md)
