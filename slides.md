---
marp: true
theme: default
style: |
  section {
    background: #121114;
    color: #ccc;
    font-size: 20px;
    padding: 60px;
    font-family: "Segoe UI", "Noto Sans", sans-serif;
  }
  h1, h2, h3 { color: #8393f0; }
  h1 { font-size: 50px; }
  h2 { font-size: 34px; }
  h3 { font-size: 26px; }
  strong { color: #e8e8ee; }
  table { font-size: 0.85em; }
  th { color: #8393f0; }
  pre { background: #17151a; color: #ccc; }
  pre code, pre code.hljs, .hljs { color: inherit !important; }
  blockquote { border-left: 4px solid #67b26f; padding-left: 16px; color: #b8b8c0; font-style: normal; }
  section.lead { justify-content: center; text-align: center; }
  section.lead h1 { font-size: 60px; }
  section.lead h2 { font-size: 26px; color: #9aa0b5; font-weight: normal; }
  section.statement { justify-content: center; }
  section.statement h1 { font-size: 44px; }
  section.section { justify-content: center; }
  section.exercise { border-top: 10px solid #4a90d9; }
  section.correction { border-top: 10px solid #67b26f; }
  section.synthese { border-top: 10px solid #8393f0; }
  .hljs-keyword, .hljs-built_in { color: #8261f1; }
  .hljs-string { color: #298b52; }
  .hljs-number { color: #d24e45; }
  .hljs-comment { color: #717c88; }
  .hljs-title, .hljs-function { color: #9d6d0e; }
  .hljs-type, .hljs-params { color: #118797; }
paginate: true
header: "Module 4 - Tests logiciels avec Python"
footer: "![height:20px](assets/Logo-diginamic-color-blk.png)"
---

<!-- _class: lead -->

# Tests logiciels avec Python

## Module 4 - Du risque au verdict

---

<!-- _class: statement -->

# Un test ne prouve pas que le code est juste.

Il prouve qu'un scénario précis produit le résultat attendu, et rien de plus.

---

## Le programme du module

- 01\. Stratégie de test et analyse de risques
- 02\. Scénarios, cas limites et tables de décision
- 03\. Pyramide des tests et niveaux de recette
- 04\. pytest : assertions, organisation et paramétrage
- 05\. Fixtures et fabriques de données
- 06\. Doublures de test
- 07\. Tests d'intégration et base de test
- 08\. Tests d'API et vérification des contrats
- 09\. Couverture de code : mesurer sans se raconter d'histoires
- 10\. Recette, critères d'acceptation et non-régression
- 11\. Organiser et fiabiliser une suite de tests
- TP-02 et QCM de fin de module

---

## D'où l'on part

Le module 3 a laissé une API de réservation qui fonctionne : deux ressources, des routes vérifiées, une base SQLite, et un client de test qui ne démarre aucun serveur.

- `POST /salles`, `GET /salles`
- `POST /reservations`, `GET /reservations/{reservation_id}`
- `GET /salles/{salle_id}/reservations`, `DELETE /reservations/{reservation_id}`

Ce module ne réécrit pas cette API. Il apprend à prouver qu'elle fait ce qu'elle dit.

---

## Où l'on va

À la fin du module, vous saurez répondre à trois questions sur une suite de tests, sans hésiter.

- **Qu'est-ce qui est couvert ?** Un risque nommé, un scénario écrit, une assertion qui peut échouer.
- **Combien ça coûte ?** Un niveau de test choisi par le risque, pas par habitude.
- **Est-ce que ça tient ?** Une suite lisible, stable, rejouable en intégration continue.

---

<!-- _class: section -->

# 01. Stratégie de test et analyse de risques

Partir du risque et pas de l'outil : décider où passe l'effort, et l'écrire.

---

## Ce qu'un test prouve

- Une propriété s'écrit en français avant de s'écrire en code.
- L'assertion la traduit en une comparaison que la machine tranche.
- Le verdict est binaire : le test tient ou il ne tient pas.
- Une suite verte prouve des propriétés sur des exemples, pas le logiciel.
- Un test peut exécuter dix appels et n'affirmer aucune propriété.
- Il suppose un jeu de données représentatif et un environnement proche du client.

---

## Le test qui ne peut pas échouer

- Aucune assertion : le test appelle la route et se termine.
- Une assertion vraie par construction, que le code ne peut pas rendre fausse.
- Une tautologie : l'attendu est recalculé par le code testé.
- Un échec avalé par un `try` qui attrape tout, ou par un saut conditionnel.
- Vert au premier lancement, vert après la panne : il prête une crédibilité qu'il n'a pas.
- Le seul contrôle qui tranche : casser la ligne surveillée et voir le rouge.

---

## Le plan de test en six colonnes

- Six colonnes : risque, scénario, niveau, donnée, résultat attendu, priorité.
- La ligne s'écrit avant le test, sinon le plan décrit ce qu'on a fait.
- Le résultat attendu s'écrit avant de lancer : c'est lui qui empêche d'adapter.
- La priorité ne se négocie pas à la baisse : un risque haut reste haut.
- Un plan n'est pas la liste des tests : un risque peut en demander trois.
- Il se relit à deux ; un fichier de tests vert ne montre pas un risque mal nommé.

---

<!-- _class: exercise -->

## Exercices du chapitre 01

Énoncés et corrigés : [exercices 1](https://github.com/DiginamicAcademy/cours-tests-logiciels-python/blob/main/01-strategie-test.md#01-exercices).

- Classer cinq risques : famille, gravité, décision et raison pour chacun.

---

<!-- _class: section -->

# 02. Scénarios, cas limites et tables de décision

Dériver les cas d'un besoin, et s'arrêter avant l'énumération sans fin.

---

## Trois familles de scénarios

- Nominal : le chemin prévu, sans détour, et il réussit.
- Alternatif : une autre branche prévue, qui réussit aussi.
- Erreur : ce que le service refuse, avec son code et son corps.
- Le refus annoncé se teste finement ; la panne ne se dérive pas d'un besoin.
- Un test qui emprunte deux familles n'affirme rien de net.
- Le nom du test porte la règle, la situation et l'attendu.

---

## Classes d'équivalence et valeurs limites

- Deux valeurs sont équivalentes quand le code les traite de la même façon.
- On coupe le domaine à chaque seuil de la règle : chaque morceau est une classe.
- Une classe se teste une fois, par un représentant pris loin des bornes.
- Autour d'un seuil, trois valeurs suffisent : seuil moins un, seuil, seuil plus un.
- `le=500` accepte 500, `lt=500` le refuse : le `e` veut dire égal.
- Une comparaison décalée d'un cran ne se voit que sur la borne.

---

## La table de décision

- La prose raconte les cas qu'on a pensés et se tait sur les autres.
- Une table énumère toutes les combinaisons : l'absence de ligne devient visible.
- n conditions binaires donnent 2 puissance n lignes : un point de départ.
- Deux réductions sont licites : condition indifférente, combinaison impossible.
- Fusionner deux lignes dont l'action diffère fige une erreur de prix.
- Une table réduite se relit à l'envers : quelle combinaison y tombe ?

---

<!-- _class: exercise -->

## Exercices du chapitre 02

Énoncés et corrigés : [exercices 2 à 4](https://github.com/DiginamicAcademy/cours-tests-logiciels-python/blob/main/02-scenarios-cas-limites.md#02-exercices).

- Classes d'un tarif dégressif, bornes d'une plage, table de remise à réduire.

---

<!-- _class: section -->

# 03. Pyramide des tests et niveaux de recette

Tous les tests ne se valent pas : choisir le niveau qui rend un échec lisible.

---

## Les cinq cibles de test

- Unitaire : la fonction et ses types, sans base, sans réseau, sans horloge.
- Intégration : le code et une vraie base, le client et le réseau remplacés.
- API : la route, le framework, la validation et une base de test.
- Système : l'application déployée, sa configuration et son fichier de base.
- Bout en bout : toute la chaîne, et un échec qui ne dit plus où il est.
- Un niveau se définit par ce qu'il laisse réel, pas par ce qu'il vérifie.

---

## La pyramide et son coût

- La pyramide est une conséquence économique, pas une consigne de forme.
- Une suite d'API prend souvent une forme couchée : le client de test ne démarre rien.
- Un niveau haut se paie quatre fois : écriture, exécution, échec, changement.
- Le cône de glace : beaucoup de bout en bout, et plus personne ne lit les échecs.
- Seul le bout en bout voit l'assemblage : variable absente, dépendance mal branchée.
- Quelques parcours suffisent, et leur rareté fait leur valeur.

---

## Ce qu'on n'automatise pas

- Le jugement : un test dit qu'un message existe, jamais qu'il est compréhensible.
- L'exploratoire : un script rejoue ce que quelqu'un a déjà imaginé.
- L'esthétique et l'ergonomie : aucune assertion ne tranche l'ordre des champs.
- Ne pas automatiser veut dire vérifier autrement : relecture, essai, décision écrite.
- Un test qui tombe à chaque renommage interne vérifie la forme, pas le comportement.
- Un test bruyant coûte plus cher que son absence : il use la confiance dans la suite.

---

<!-- _class: exercise -->

## Exercices du chapitre 03

Énoncés et corrigés : [exercices 5](https://github.com/DiginamicAcademy/cours-tests-logiciels-python/blob/main/03-pyramide-tests.md#03-exercices).

- Répartir six scénarios entre niveaux, et dire ce que le niveau ne prouve pas.

---

<!-- _class: section -->

# 04. pytest : assertions, organisation et paramétrage

L'outil qui exécute les tests : ce qu'il découvre, ce qu'il ignore, ce qu'il montre.

---

## La découverte, et ce qu'elle ignore

- Trois filtres, tous sur les noms : fichiers, fonctions, classes.
- Le filtre porte sur le nom, jamais sur le contenu du fichier.
- Une fonction `verifie_...`, une classe dont le nom ne commence pas par `Test`, ou une classe qui définit `__init__`, ne sont jamais exécutées.
- Rien collecté : `no tests ran` et le code de sortie 5.
- `python -m pytest --collect-only -q` énumère ce qui serait lancé.
- `--strict-markers` et `filterwarnings = ["error"]` rendent le silence bruyant.

---

## Une assertion utile

- Une propriété, une assertion : un nom qui en annonce trois ment sur ce qu'il prouve.
- `assert 422 == 201` affiche la valeur rendue et la valeur attendue.
- Le corps de la réponse n'y est pas : un message après la virgule le donne.
- `assert corps["nom"]` passe sur une chaîne vide ; `== "Atelier"` dit l'attendu.
- `pytest.raises` s'emploie sur une exception, jamais sur un code de statut.
- Affirmer sur le fragment qui nomme la règle, pas sur la phrase entière.

---

## parametrize, un test pour plusieurs cas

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

Le décorateur appelle la fonction une fois par valeur, et le rapport nomme chaque cas.

- Même corps partout, sinon deux tests : un `if` cache deux comportements.
- `ids` se décale dès qu'on insère une valeur ; `pytest.param` nomme sur place.

---

## Marqueurs et sélection

- Un marqueur est une étiquette posée par un décorateur, pas un rangement.
- Le dossier range par niveau ; le marqueur dit ce que le test coûte.
- `-m` filtre sur les marqueurs, `-k` sur les noms, avec `and`, `or` et `not`.
- `-m rapide` rend `1 passed, 1 deselected` : le compte dit ce qui est écarté.
- Les marqueurs se déclarent dans `pyproject.toml` du projet.
- `--strict-markers` transforme la faute de frappe en erreur de collecte.

---

<!-- _class: exercise -->

## Exercices du chapitre 04

Énoncés et corrigés : [exercices 6 à 8](https://github.com/DiginamicAcademy/cours-tests-logiciels-python/blob/main/04-pytest.md#04-exercices).

- Faire échouer un test exprès, paramétrer quatre cas, déclarer deux marqueurs.

---

<!-- _class: section -->

# 05. Fixtures et fabriques de données

Une préparation déclarée une fois, une donnée fabriquée à la demande, et une base rendue intacte.

---

## Une fixture est un contrat

- Trois tests qui recopient la même préparation divergent sans prévenir.
- Une précondition se factorise, un cas de test ne se factorise pas.
- Une fixture promet : la donnée existe, elle est à ce test, elle a la forme de l'API.
- Nommer la fixture en paramètre est la demande, sans import ni appel.
- Un nom inconnu arrête le test, un paramètre oublié ne dit rien.

---

## La portée se choisit

- function : appelée à chaque test, rien ne survit au suivant.
- module : une fois par fichier, le premier test laisse ses lignes aux suivants.
- session : une fois par campagne, une même base pour toute la suite.
- Une portée large se justifie si construire coûte cher et que personne n'écrit dedans.
- Une fixture de session ne peut pas dépendre d'une fixture de test.
- Ici tout reste en portée function : une décision, pas une paresse.

---

## Fabrique de données

```python
def salle_valide(**surcharges: object) -> dict[str, object]:
    corps = {"nom": "Arago", "capacite": 8}
    corps.update(surcharges)
    return corps

def reservation_valide(salle_id: int, **surcharges: object) -> dict[str, object]:
    corps = {"salle_id": salle_id,
             "debut": "2027-01-11T09:00:00+01:00",
             "fin": "2027-01-11T12:00:00+01:00"}
    corps.update(surcharges)
    return corps
```

Ce qui a une valeur valide par défaut la reçoit, ce qui dépend d'une autre ligne reste obligatoire.

---

<!-- _class: exercise -->

## Exercices 9 et 10 : fixtures et fabriques

Énoncés et corrigés : [exercices 9 et 10](https://github.com/DiginamicAcademy/cours-tests-logiciels-python/blob/main/05-fixtures.md#05-exercices).

Deux fixtures de portée function à écrire, une fabrique surchargeable employée sur trois cas.

---

<!-- _class: section -->

# 06. Doublures de test

Isoler une dépendance lente, instable ou absente, et mesurer ce que le remplacement retire à la preuve.

---

## Cinq doublures, cinq intentions

- Le bouchon factice remplit une place dans la signature, il ne rend rien.
- Le bouchon rend une réponse fixée d'avance, sans aucune logique.
- Le faux tient lieu d'implémentation, en plus simple, et il fonctionne.
- L'espion enregistre les appels, puis laisse faire l'original.
- Le simulacre attend des appels précis et échoue si l'attente n'est pas tenue.
- Choisir la plus faible qui suffit : un faux couvre la plupart des tests de route.

---

## patch et monkeypatch

```python
def test_annulation_refusee_apres_le_debut(client, monkeypatch):
    reservation = reserver(client, "2027-01-11T09:00:00+01:00",
                           "2027-01-11T11:00:00+01:00")
    monkeypatch.setattr(
        horloge, "maintenant",
        lambda: datetime.fromisoformat("2027-01-11T10:00:00+01:00"),
    )
    reponse = client.delete(f"/reservations/{reservation['id']}")

    assert reponse.status_code == 409
    assert reponse.json()["code"] == "annulation_tardive"
```

Les deux remplacent la référence que le code lit au moment de l'appel, pas l'endroit où la fonction est définie.

---

## Ce que la doublure ne prouve plus

- L'adaptateur n'a pas tourné : ni l'adresse visée, ni le corps HTTP.
- Le faux ne lève jamais, donc aucune panne n'est simulée.
- Un envoi qui échoue après l'enregistrement reste une décision du métier.
- Une doublure écrite à la main dérive dès que l'interface change.
- Ce qui reste prouvé : le code appelle ce qu'il doit, avec les bonnes valeurs.
- Un test doublé n'est pas une preuve d'intégration.

---

<!-- _class: exercise -->

## Exercices 11 et 12 : doublures et interactions

Énoncés et corrigés : [exercices 11 et 12](https://github.com/DiginamicAcademy/cours-tests-logiciels-python/blob/main/06-doublures.md#06-exercices).

Un faux service d'envoi à écrire, puis un simulacre bavard à remplacer par ce faux.

---

<!-- _class: section -->

# 07. Tests d'intégration et base de test

Brancher la suite sur une vraie base, choisir son moteur, et rendre la place nette après la campagne.

---

## La frontière de l'intégration

- La frontière ne se lit pas dans le dossier, elle se lit dans ce qu'on laisse réel.
- Une doublure d'exec construit la requête et ne touche aucune table.
- Un where sur la mauvaise colonne, un order_by sur id : la doublure ne voit rien.
- La contrainte d'unicité et le cycle de vie de la session n'existent que dans la base.
- Le test unitaire laisse aussi intacte la correspondance entre la classe et la table.
- Dès que la propriété vérifiée vit dans l'autre système, c'est une intégration.

---

## Deux bases SQLite, deux usages

- sqlite:// avec StaticPool : la quasi totalité de la suite, une seule connexion.
- StaticPool est indispensable, sinon une autre connexion ouvre une base neuve et vide.
- sqlite:///./test.db : une seconde connexion, un état qui survit à la fermeture.
- Le fichier sert à examiner après un échec, et il se met dans .gitignore.
- Remise à zéro du schéma, ou une transaction par test que la fermeture annule.
- Une seule stratégie pour toute la suite : deux familles se contredisent.

---

## dependency_overrides

```python
@pytest.fixture
def client(session: Session) -> Iterator[TestClient]:
    def _session_de_test() -> Iterator[Session]:
        yield session

    app.dependency_overrides[get_session] = _session_de_test
    yield TestClient(app)
    app.dependency_overrides.clear()
```

La dernière ligne n'est pas une politesse : le remplacement survit au test et sert aux fichiers suivants. TestClient(app) sans with n'exécute pas le lifespan.

---

<!-- _class: exercise -->

## Exercices 13 et 14 : base isolée et ordre

Énoncés et corrigés : [exercices 13 et 14](https://github.com/DiginamicAcademy/cours-tests-logiciels-python/blob/main/07-tests-integration.md#07-exercices).

Un test de service sur une base de test, puis une dépendance d'ordre reproduite et supprimée.

---

<!-- _class: section -->

# 08. Tests d'API et vérification des contrats

Ce qu'un client a le droit d'attendre d'une route, affirmé depuis l'extérieur et non depuis le code.

---

## Une route est un contrat

```python
def test_reservation_creee_rend_son_contrat(client):
    reponse = client.post("/reservations", json=CHARGE)

    assert reponse.status_code == 201
    corps = reponse.json()
    assert set(corps) == {"id", "salle_id", "debut", "fin",
                          "demandeur", "effectif"}
    assert reponse.headers["Location"].endswith(f"/reservations/{corps['id']}")
```

L'égalité d'ensembles est stricte : un champ renommé, un champ disparu et un champ apparu la font échouer.

---

## Les codes et ce qu'ils portent

- 200 rend la ressource lue, ou la collection demandée.
- 201 rend la ressource créée, id compris, et porte l'en-tête Location.
- 204 ne rend aucun corps, et on affirme cette absence plutôt que de la supposer.
- 404 : la ressource n'existe pas, le code a cherché et n'a pas trouvé.
- 409 : la requête est bien formée, c'est l'état du serveur qui s'y oppose.
- 422 : le contrat de forme est violé, avant même d'atteindre votre code.

---

## Le corps d'erreur

- Une seule enveloppe : code et message, plus details pour une validation.
- Le message est une prose libre : on affirme qu'il n'est pas vide, jamais sa phrase.
- Le nom du champ fautif se cherche dans le texte, et c'est un choix qu'on assume.
- Le 404 fait exception, avec detail : le TP-02 le dit noir sur blanc.
- On affirme le statut et le code métier ; la forme d'un 201, elle, se vérifie champ par champ.
- Un refus de validation n'est pas un 400 : exiger le 400 réécrit le contrat.

---

<!-- _class: exercise -->

## Exercices 15 à 17 : contrat de route

Énoncés et corrigés : [exercices 15 à 17](https://github.com/DiginamicAcademy/cours-tests-logiciels-python/blob/main/08-tests-api.md#08-exercices).

Les quatre codes d'une route de réservation, une collection lue en tranches, une réponse tierce refusée.

---

<!-- _class: section -->

# 09. Couverture de code

Ce que la suite a réellement exécuté, et ce que le taux ne dit pas.

---

## Lignes et branches

- une instruction exécutée prouve qu'elle a été atteinte, pas qu'elle a bien calculé;
- l'outil compte des instructions, pas des lignes physiques du fichier;
- une branche est une issue possible d'une condition, prise ou non;
- un `if` sans `else` peut être couvert en lignes et partiel en branches;
- une branche partielle se note d'une flèche vers la destination jamais prise;
- la question n'est pas comment couvrir, mais si l'issue peut arriver.

---

## Produire et lire le rapport

```bash
python -m pytest --cov=app --cov-branch --cov-report=term-missing
```

- `--cov=app` mesure le paquet livré, jamais `tests/`;
- `--cov-branch` ajoute les issues de condition au décompte;
- `term-missing` nomme les lignes manquantes, fichier par fichier;
- on lit `Missing` avant le taux, et un pourcentage ne nomme rien;
- l'ordre de traitement vient du risque, jamais du nombre de lignes;
- `fail_under` fixe le seuil, choisi juste en dessous du taux mesuré.

---

## Ce que le chiffre ne dit pas

- un test sans assertion est compté comme un test qui vérifie;
- une assertion faible traverse la route sans rien affirmer du corps;
- la mesure ignore les séquences : trois tests ne font pas un parcours;
- la valeur de borne exacte ne ressort pas du rapport;
- un `pragma` posé sur du code atteignable masque le manque pour de bon;
- un seuil atteint arrête la question, pas le risque.

---

<!-- _class: exercise -->

## Exercices 18 et 19

Énoncés et corrigés : [exercices 18 et 19](https://github.com/DiginamicAcademy/cours-tests-logiciels-python/blob/main/09-couverture.md#09-exercices).

- 18 : mesurer la suite, lire le rapport et nommer deux angles morts utiles.
- 19 : ajouter le test d'une branche métier, retirer un test qui n'apporte rien.


---

<!-- _class: section -->

# 10. Recette, critères d'acceptation et non-régression

Ce qu'une suite verte ne dit pas, et qui décide qu'une livraison convient.

---

## Trois recettes, trois juges

- la recette métier : le commanditaire juge sur les critères qu'il a acceptés;
- la recette utilisateur : ceux qui feront le travail, dans leur usage réel;
- la non-régression : l'équipe rejoue le corpus des cas déjà acceptés;
- un cas accepté entre au cahier de recette et s'y rejoue à chaque livraison;
- une recette qui exige votre présence à côté est une démonstration;
- un même défaut reçoit trois verdicts selon le juge qui le constate.

---

## Un critère qui se tranche

- trois morceaux : une situation constructible, une action unique, une observation;
- l'observation est un code de statut, un champ du corps ou un état de la base;
- le test de lecture : savez-vous écrire l'assertion qui le tranche ?
- rapide, robuste, intuitif ou sécurisé ne se tranchent jamais tels quels;
- nommer, borner, situer : trois gestes qui rendent un critère décidable;
- un critère qui ne peut pas échouer ne tranche rien.

---

## Le procès-verbal de recette

- une page : la livraison taguée, l'environnement et le jeu de données nommés;
- le tableau des cas, avec identifiant, critère visé et verdict;
- les anomalies avec leur fait, leur gravité et leur décision;
- la gravité dit ce que l'écart coûte, la priorité dit quand on le corrige;
- pour une API, la requête et la réponse en deux lignes, jamais une capture;
- trois décisions : acceptée, acceptée avec réserves, refusée.

---

<!-- _class: exercise -->

## Exercices 20 et 21

Énoncés et corrigés : [exercices 20 et 21](https://github.com/DiginamicAcademy/cours-tests-logiciels-python/blob/main/10-recette.md#10-exercices).

- 20 : cinq critères d'acceptation d'une réservation, tranchables par oui ou non.
- 21 : un procès-verbal à partir de trois écarts, avec gravité et décision.


---

<!-- _class: section -->

# 11. Organiser et fiabiliser une suite de tests

Où ranger chaque test, comment en lancer une partie, à quelles conditions croire le résultat.

---

## Une arborescence qui dit le niveau

- `tests/unit` : la fonction et ses types, sans base ni réseau;
- `tests/integration` : le code et une base SQLite réelle;
- `tests/api` : l'application, sa validation et une base de test;
- déplacer un fichier ne change pas la découverte, mais rend la campagne ciblée;
- un test à cheval sur deux niveaux se coupe en deux plutôt que de choisir;
- une fixture dont plusieurs niveaux dépendent monte dans `tests/conftest.py`.

---

## Un test instable se répare ou sort

- instable : le verdict dépend de ce que le test ne commande pas;
- défaut réel : la condition qui déclenche l'échec existe aussi en production;
- reproduire l'échec à entrée contrôlée départage les deux coupables;
- d'abord supprimer la source : fabrique déterministe, horloge figée, base neuve;
- la quarantaine porte un motif et `strict=True` pour se lever toute seule;
- une suite rouge en permanence n'est plus lue, donc ne protège plus.

---

## Un premier workflow, minimal

```yaml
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
      - run: python -m pip install -r requirements.txt -r requirements-dev.txt
      - run: python -m pytest
```

Deux choses et rien de plus : installer les dépendances, lancer les tests.

---

<!-- _class: exercise -->

## Exercices 22 et 23

Énoncés et corrigés : [exercices 22 et 23](https://github.com/DiginamicAcademy/cours-tests-logiciels-python/blob/main/11-organiser-fiabiliser-suite.md#11-exercices).

- 22 : ranger la suite du TP-02 dans les trois dossiers, sans changer un test.
- 23 : la commande unique, le marqueur `lent`, deux passes pour le déterminisme.


---

## Le TP-02, sa suite et ses preuves

- le rendu est le dépôt du TP précédent mis à jour, pas un projet neuf;
- une commande unique au README, avec la sortie de votre dernière campagne;
- `preuves/plan-de-test.md` : une page, six colonnes, un scénario par ligne;
- `preuves/rapport-couverture.md` : le tableau, deux manques utiles, deux qui ne le sont pas;
- `preuves/cahier-de-recette.md` : cinq critères tranchables, avec leur verdict;
- `preuves/tests-non-ecrits.md` : trois familles écartées et ce qui les justifie.

Énoncé : [TP-02, suite de tests de l'API de réservation](https://github.com/DiginamicAcademy/cours-tests-logiciels-python/blob/main/12-TP-02-suite-tests.md)

---

## QCM du module

Vingt questions, une seule bonne réponse par question.

---

## Ce qu'on emporte du module

- une suite part d'un risque, pas d'un outil : un plan, des scénarios, des niveaux;
- pytest exécute, les fixtures préparent, les doublures isolent;
- une route se teste comme un contrat : codes, champs, corps d'erreur;
- la couverture dit ce qui n'a pas été exercé, jamais ce qui est bon;
- une recette engage quelqu'un qui n'a pas écrit le code;
- une commande unique, un déterminisme prouvé, un premier workflow vert.

---

## La suite du parcours

- module 5 : qualité logicielle, intégration continue et monitoring;
- le style, le typage et le lint rejoignent la suite dans le pipeline;
- la suite écrite ici devient la base des contrôles qui suivent;
- puis la construction de l'image et sa publication dans un registre;
- le corrigé du TP-02, tagué, devient le socle du TP-03.
