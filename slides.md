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
  section tr, section td { background-color: transparent !important; }
  section th { background-color: #272133 !important; font-weight: bolder; }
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

## Le même défaut, trois moments

- La règle du socle refuse un effectif supérieur à la capacité, en 409 avec le code `capacite_depassee`.
- L'Atelier accueille huit personnes : huit est accepté, neuf est refusé.
- Écrite `effectif >= salle.capacite`, la condition refuse huit, et elle ne coûte pas la même chose selon le moment.
- Au poste : le contexte est encore en tête, la ligne est sous les yeux, le rétablissement est une relecture.
- Dans la suite : il faut retrouver lequel tombe, reconstituer l'intention, puis corriger deux fois, le code et le test.
- En production : le groupe de huit n'a pas sa salle, puis il faut reproduire et inspecter les données écrites entre-temps.

---

## Ce que la détection tardive déplace

- Le défaut tardif n'est pas plus difficile à corriger : d'autres choses se sont construites sur lui.
- Au poste, celui qui paie est celui qui écrit, avec son contexte, sur un temps qu'il maîtrise.
- Dans la suite, c'est encore un développeur, mais il paie deux fois : le code, puis le test qui encode le défaut.
- En production, l'usager paie d'abord, puis l'équipe sur un horaire qu'elle n'a pas choisi.
- Un client qui a appris à contourner un défaut continue de le contourner après la correction, et il faut le lui dire.
- Un défaut livré devient une fonctionnalité : le corriger devient un changement de contrat, avec un avertissement et un délai.
- Ce qui se transpose d'une équipe à l'autre n'est pas un chiffre, c'est la structure du coût.

---

## Risques produit et risques projet

- Un risque est un dommage futur, incertain mais plausible : le nommer ne le fait pas disparaître, il le rend traitable.
- Un risque produit se mesure aux dégâts que subit l'usager de l'API, donc le programme qui l'appelle, puis la personne qui attend une salle.
- Quatre formes : code de statut faux, champ absent ou renommé, règle métier qui ne tient pas, donnée perdue.
- Trois questions de gravité, dans cet ordre : qu'est-ce que l'usager perd, combien sont touchés, la perte est-elle réparable.
- Un risque projet ne casse rien pour l'usager et bloque la livraison : plus dur à défendre, donc il s'écrit.
- Quatre formes : contrat changé sans témoin, suite que personne n'ose lancer, test qui échoue au hasard, environnement non reproductible.
- La frontière n'est pas étanche : une suite qu'on ne lance plus laisse partir le défaut qui devait l'attraper.

---

## Testé, surveillé, accepté

- Un risque nommé reçoit une de ces trois sorties, et il en reçoit toujours une.
- Testé : un test automatique constate le comportement et échoue le jour où il change. C'est la sortie la plus coûteuse à entretenir.
- Surveillé : aucun test, mais un compteur, une alerte, une relecture régulière. Le défaut arrivera, on le saura vite.
- Accepté : ni test ni surveillance, avec une raison écrite et une condition de réexamen.
- "On ne teste pas le quota par demandeur" est un oubli ; une décision dit pourquoi et nomme ce qui la rendrait caduque.
- Le critère de sortie : la campagne suffit quand chaque risque de gravité haute porte une décision explicite, et quand aucune décision n'est vide.
- Charge, performance et intrusion restent hors périmètre : autre environnement, autre outillage, et les mélanger rend les deux illisibles.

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

## Un nom de test se lit dans un rapport d'échec

- Un nom est lu deux fois : par celui qui l'écrit, avec tout le contexte, et par celui qui ouvre un rapport des mois plus tard sans ce contexte.
- Le rapport cite chaque test sous la forme `fichier.py::nom_du_test`, une ligne qui voyage dans le journal d'intégration et dans la revue de code.
- Trois choses dans le nom : la règle (accepter, refuser, rendre), la situation qui la déclenche, le résultat attendu quand il n'est pas évident.
- `test_refuse_une_reservation_qui_recouvre_une_autre` se lit seule ; `test_erreur` ne dit ni laquelle, ni décidée par quoi.
- `test_verifier_creneau` nomme la fonction interne plutôt que la règle ; `test_reservation_2` ne donne qu'un numéro.
- Un nom long est acceptable, un nom faux ne l'est pas : le nom dit ce que le code doit faire, jamais ce qu'il fait aujourd'hui.
- Il se relit à l'envers : si le test échoue, la phrase du nom devient-elle une promesse que l'API a rompue ?

---

## Classes d'équivalence et valeurs limites

- Deux valeurs sont équivalentes quand le code les traite de la même façon.
- On coupe le domaine à chaque seuil de la règle : chaque morceau est une classe.
- Une classe se teste une fois, par un représentant pris loin des bornes.
- Autour d'un seuil, trois valeurs suffisent : seuil moins un, seuil, seuil plus un.
- `le=500` accepte 500, `lt=500` le refuse : le `e` veut dire égal.
- Une comparaison décalée d'un cran ne se voit que sur la borne.

---

## Un représentant par classe, et pas plus

- Une classe se teste par un seul de ses membres, son représentant, pris à l'intérieur de la classe et loin des bornes.
- Une valeur posée sur une borne teste deux choses à la fois, et son échec ne dit pas laquelle a cédé.
- Une classe peut n'avoir aucun intérieur : la classe 1 à 2 heures ne contient que deux bornes, et le test de borne la couvre.
- Le deuxième représentant prend le même chemin que le premier, donc il ne peut échouer que pour la même raison : un seul suffit.
- S'il échoue quand même, la classe n'en était pas une : le code cache une décision que la lecture n'a pas vue.
- Exemple du socle : l'effectif qui tient dans la capacité, de 1 à 20. L'effectif 5 est un représentant, l'effectif 20 révèle une classe.

---

## Les limites de la réservation, l'une sous l'autre

- La salle de test fixe sa capacité à 20 et porte déjà deux réservations le 3 février 2027, de 09:00 à 10:00 puis de 14:00 à 16:00.

| Envoi | Attente | Code | Ce qui décide |
| --- | --- | --- | --- |
| 11:00 à 12:00, effectif 5 | accepté | 201 | aucune règle ne s'oppose |
| 10:00 à 11:00, effectif 5 | accepté | 201 | les plages se touchent, sans se recouvrir |
| 09:30 à 11:00, effectif 5 | refusé | 409 | recouvrement d'une demi-heure |
| 09:00 à 10:00, effectif 5 | refusé | 409 | doublon exact |
| 12:00 à 12:00, effectif 5 | refusé | 422 | durée nulle |
| 09:00 à 18:00, effectif 5 | refusé | 422 | au-delà des 8 heures ajoutées |
| 11:00 à 12:00, effectif 21 | refusé | 409 | effectif au-delà de la capacité |

- Deux plages qui se touchent ne se recouvrent pas : `debut_a < fin_b and debut_b < fin_a`, des plages semi-ouvertes.
- Écrire `<=` au lieu de `<` refuse toute réservation contiguë, et aucun test qui ne place deux plages bord à bord ne le voit.

---

## La table de décision

- La prose raconte les cas qu'on a pensés et se tait sur les autres.
- Une table énumère toutes les combinaisons : l'absence de ligne devient visible.
- n conditions binaires donnent 2 puissance n lignes : un point de départ.
- Deux réductions sont licites : condition indifférente, combinaison impossible.
- Fusionner deux lignes dont l'action diffère fige une erreur de prix.
- Une table réduite se relit à l'envers : quelle combinaison y tombe ?

---

## Un corps qui ne ressemble pas au contrat

- Six situations, et aucune ne s'invente : chacune se lit dans le modèle déclaré.
- JSON illisible, virgule finale ou guillemet simple : `422` sur un échec de décodage, et la route n'a pas été appelée.
- Champ obligatoire manquant : `422`, et le détail porte `["body", "salle_id"]`, l'emplacement et pas seulement le refus.
- Champ en trop : Pydantic l'ignore, le client reçoit un `201` et son champ a disparu sans un mot. Un test le constate, ou le ferme par `extra="forbid"`.
- Type inattendu mais convertible : la chaîne "12" devient l'entier 12 en mode permissif, ce n'est pas un défaut mais une décision qu'un test fige.
- `null` sur un champ obligatoire : `422`. Un `null` n'est pas une absence, et les deux sont refusés pour des raisons différentes.
- Chaîne trop longue : `422`. Une borne de longueur est une classe d'équivalence : un représentant dedans, un juste au-delà.

---

## Une valeur licite de forme, illicite de sens

- Ici la validation de forme laisse passer, et c'est la règle de gestion qui tranche : ces cas se lisent dans la règle, plus dans le modèle.
- Un nom fait d'une espace : `min_length=1` compte un caractère, donc un demandeur vide passe le schéma et rate le bon sens.
- Un début dans le passé : le contrat ne le refuse pas. Déclaré au champ, il rend `422` ; vérifié contre l'horloge du serveur, il rend `409`.
- Une salle fermée : rien au contrat ne porte de fin de travaux. Une indisponibilité ajoutée serait une règle d'état, donc un `409`.
- Un effectif de `1000000000` est un entier positif : la forme passe, c'est la capacité de la salle qui refuse, en `409`.
- Une apostrophe ou un mot du langage n'est pas un cas d'abus : c'est une valeur, relue telle quelle dès que la requête est paramétrée.
- Deux familles, deux niveaux : la forme se teste par le corps, le sens par l'état du service. Un test qui fait les deux ne dit jamais lequel a cédé.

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

## Le niveau le plus bas qui couvre le risque

- Un échec se localise d'autant mieux que les causes possibles sont peu nombreuses : un unitaire tombé désigne une fonction et une branche.
- Un bout en bout tombé désigne un parcours, et laisse chercher parmi le navigateur, le réseau, le serveur, la base, la configuration et les données.
- Le niveau bas ne rend pas le test plus juste, il rend l'échec plus lisible.
- Trois questions, dans cet ordre : qu'est-ce qui peut casser et dans quel code, quel niveau le plus bas traverse vraiment ce code, que ne prouve-t-il pas.
- La deuxième porte le mot important : sans le remplacer. Un unitaire qui double la base prouve le double, pas la base.
- Si le risque est la contrainte d'unicité, le niveau bas est l'intégration, parce que c'est le seul endroit où la contrainte existe.
- Un test d'API sur le 409 prouve que le refus arrive au client ; il ne prouve pas d'où il vient, ni qu'un accès concurrent ne glissera pas entre la lecture et l'écriture.

---

## La pyramide et son coût

- La pyramide est une conséquence économique, pas une consigne de forme.
- Une suite d'API prend souvent une forme couchée : le client de test ne démarre rien.
- Un niveau haut se paie quatre fois : écriture, exécution, échec, changement.
- Le cône de glace : beaucoup de bout en bout, et plus personne ne lit les échecs.
- Seul le bout en bout voit l'assemblage : variable absente, dépendance mal branchée.
- Quelques parcours suffisent, et leur rareté fait leur valeur.

---

## Recette métier, recette utilisateur, non-régression

- Une campagne automatisée demande si le code fait ce qu'il annonce ; une recette demande si c'est bien ce qui était demandé, et si on l'accepte.
- Ce qui la distingue d'une campagne tient à trois traits, et aucun ne porte sur la technique.
- Le juge ne lit pas le code et n'a pas à le lire : il valide une règle de gestion contre le besoin écrit, pas contre l'implémentation.
- La preuve est un procès-verbal daté, avec des scénarios, des résultats et des écarts. Un test vert dans un terminal ne se signe pas, il informe l'équipe.
- La décision engage : accepter, refuser, ou accepter avec réserve en listant ce qui reste ouvert.
- La recette utilisateur déplace encore le juge : ce sont les usagers, sur leurs données et dans leur environnement.
- Elle ne vérifie pas qu'une règle est respectée, elle vérifie qu'on peut travailler : un formulaire conforme peut demander douze clics là où le métier en attend trois.

---

## Un test de non-régression protège une règle

- Il ne protège pas le code, il protège le comportement attendu, celui que le défaut violait, et il le fige comme une règle apprise à ses frais.
- Ce qu'il protège concrètement, c'est le retour du même défaut par une autre main, y compris par quelqu'un qui n'a pas connu l'incident.
- Il doit nommer la règle, pas l'incident : un nom tiré d'un numéro de ticket ne dit plus rien le jour où le suivi est archivé.
- Deux pièges le vident de son sens : reproduire l'ancienne implémentation, et le croire exhaustif. Il protège ce qu'il affirme, et rien de plus.
- Une campagne de non-régression n'est pas la suite : la suite est permanente et couvre ce que l'équipe a déjà appris, la campagne se mène sur le périmètre de ce qui change.
- Un défaut trouvé par campagne devient un test de suite.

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

## tests/, conftest.py, ce qui se partage

- Les tests se rangent en miroir des domaines de l'application, pas des fichiers source : un fichier par domaine, un sous-dossier par niveau séparé.
- `conftest.py` est lu par pytest avant les tests du dossier qui le contient et de ses sous-dossiers.
- Ce qu'il définit n'a pas besoin d'être importé : le nom de la fonction devient un paramètre de test, `def test_liste_des_salles_vide(client):`.
- Un `client = TestClient(app)` écrit en tête de fichier serait construit à l'import et partagé par tous les tests du fichier, quand une fixture est appelée à chaque test.
- Le critère de montée tient en deux lignes : un élément monte quand deux fichiers en ont besoin, ou quand sa préparation porte une décision qui doit exister une seule fois, comme quelle application ou quelle base.
- Le reste demeure local au fichier.

---

## pyproject.toml, les règles écrites une fois

- Une option tapée à la main n'existe que pour la personne qui l'a tapée : les règles du projet s'écrivent dans `pyproject.toml`.
- La section `[tool.pytest.ini_options]` s'applique à toute campagne lancée depuis ce dossier, y compris celle de l'intégration continue.
- `testpaths = ["tests"]` fait démarrer la collecte dans `tests/` et laisse le reste du dépôt hors parcours : un fichier rangé ailleurs n'est plus vu.
- `pythonpath = ["."]` ajoute la racine au chemin d'import, ce qui tient même quand la commande part d'un autre outil.
- `addopts = "-ra --strict-markers"` s'applique à chaque campagne, et `filterwarnings = ["error"]` traite les avertissements comme des échecs.
- `markers` déclare les marqueurs et leur sens, par exemple `rapide` et `lent`, sans quoi un nom mal orthographié passe inaperçu.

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

## Ce qui monte dans conftest.py, ce qui reste local

- pytest lit le `conftest.py` du dossier des tests, puis celui de chaque dossier parent jusqu'à la racine du projet.
- Une fixture trouvée dans l'un de ces fichiers est disponible pour tous les tests situés en dessous : il ne s'importe pas, il s'hérite.
- Trois questions décident du niveau de partage, et il suffit qu'une seule réponde non pour que la fixture reste locale.
- Deux fichiers au moins l'utilisent-elles ? Une fixture employée par un seul fichier se lirait loin de son unique appelant, pour rien.
- Veut-elle dire la même chose dans les deux ? `salle` désigne la salle nominale du socle, la même partout ; `salle_pleine` raconte un scénario et reste dans son fichier.
- Son nom reste-t-il compris hors de son fichier ? `donnees` ou `preparation` ne disent rien à qui la lit ailleurs : on renomme, ou on garde local.
- Deux pièges : jamais `from conftest import salle`, et `python -m pytest` plutôt que `pytest`, pour que `app` soit importable sans réglage.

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

## Des données minimales et lisibles

- Une donnée de test trop complète ne fait pas échouer le test : elle le rend muet, ce qui est pis.
- N'envoyer que ce que le cas discute, au-delà des défauts valides de la fabrique : un champ que le test ne lit pas est du bruit, et le bruit se relit comme une intention.
- Choisir des valeurs que l'assertion peut nommer : pour une salle de huit places, le cas est huit et neuf, pas six et douze.
- Éviter les valeurs tirées au hasard : un identifiant ou un nom aléatoire produit un échec que personne ne peut rejouer.
- Garder la donnée courte : trois lignes de corps se lisent d'un coup, quinze se déchiffrent.
- Six personnes sur une salle de huit restent vertes avec `>=` écrit pour `>` : la donnée n'a pas touché la borne, donc elle n'a rien prouvé.

---

## Ce qui suit le yield

- Tout ce qui précède le `yield` s'exécute avant le test, tout ce qui le suit s'exécute après, et c'est pourquoi on n'écrit pas de `try` autour.
- Ce qui suit le `yield` s'exécute quel que soit le verdict : test vert, test rouge, erreur dans le corps du test.
- Si la préparation échoue avant le `yield`, rien de ce qui suit ne s'exécute : il n'y a pas de ressource à libérer puisque rien n'a été créé.
- Le nettoyage suit l'ordre inverse de la construction : `client` est construit avant `salle`, et détruit après elle.
- Le nettoyage ne s'écrit jamais dans le corps du test : un test qui supprime sa salle en dernière ligne la laisse en place dès qu'une assertion échoue avant.
- C'est ce qui rend la portée `function` tenable : l'indépendance n'est pas une discipline que chaque test observe, c'est une propriété que la fixture garantit.

---

## tmp_path, monkeypatch, ressources propres au test

- `tmp_path` rend un chemin de répertoire propre au test : deux tests n'ont jamais le même, et rien n'est à supprimer.
- La forme `sqlite:///{tmp_path / 'test.db'}` remplace le couple `"sqlite://"` et `StaticPool` quand une base en mémoire ne convient pas.
- Le fichier n'est pas effacé à la fin du test : il reste pour qu'on l'inspecte après coup, et pytest purge les campagnes les plus anciennes.
- `monkeypatch.setenv` pose une variable d'environnement, `setattr` remplace un attribut, et tout est défait à la fin du test, même s'il échoue.
- Sa limite : il défait ce qu'il a posé, il ne défait pas ce qui a déjà été lu. Une configuration chargée à l'import ignore une variable posée ensuite.
- Un répertoire qui doit vivre toute la campagne se demande à `tmp_path_factory`, et c'est le seul cas où il devient utile.
- L'indépendance se vérifie : `python -m pytest tests/test_reservations.py::<nom_du_test>` puis `python -m pytest`.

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

## Nommer la doublure qu'on emploie

- Un test qui déclare `service = Mock()` ne dit rien de ce qu'il remplace : le relecteur doit ouvrir le code de production pour savoir si le vrai service est encore là.
- `unittest.mock` ne nomme aucune des cinq intentions : il fournit `Mock`, `MagicMock`, `AsyncMock`, `NonCallableMock`, `PropertyMock`, `patch` et `sentinel`.
- C'est donc au test d'annoncer laquelle des cinq il emploie, et le nom est le seul endroit où cela se lit.
- Nommer la doublure par son intention : `envoi_enregistre`, `horloge_figee`, plutôt qu'un `Mock()` anonyme au milieu du corps du test.
- Nommer la fabrique qui l'installe, pour que le relecteur sache d'où vient l'objet qu'il voit passer.
- Dire en tête du module de doublures ce qui n'est plus réel dans les tests qui l'emploient.
- Trois gestes, et le nom suffit à dire au relecteur ce qui a été remplacé.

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

## Le temps figé

- Le contrat porte une règle datée : une réservation dont la plage a commencé ne s'annule plus, et le refus rend 409 `annulation_tardive`.
- Un test qui prend `datetime.now()` pour fabriquer sa donnée dit seulement que la règle tient aujourd'hui, et bascule un jour sans qu'une ligne ait changé.
- Le temps se fixe des deux côtés, la donnée et l'horloge : `monkeypatch.setattr(horloge, "maintenant", lambda: datetime.fromisoformat("2027-01-11T10:00:00+01:00"))`.
- Pour que ce remplacement soit possible, le routeur appelle `horloge.maintenant()` et non `maintenant()`.
- Une date naïve, sans décalage, fait lever `TypeError` à la comparaison.
- Le décalage ne survit pas au stockage : SQLite n'a pas de type horodatage avec fuseau, `DateTime(timezone=True)` y range l'heure et rend une date naïve, même quand l'écriture portait `+01:00`.
- C'est donc la valeur relue, et non celle qu'on a écrite, que la comparaison reçoit : le défaut est dans la donnée ou dans le modèle, et le corriger dans le test déplace l'erreur.

---

## Une interface d'une seule méthode

- Envoyer n'est pas le sujet de la route : la route décide d'envoyer, quelqu'un d'autre sait envoyer. D'où une interface, `class ServiceNotification(Protocol)`, et sa seule méthode `envoyer_confirmation`.
- Le vrai service, `ServiceNotificationHttp`, est une dataclass gelée qui appelle `httpx.post` avec un délai, puis `raise_for_status()`.
- `service_par_defaut()` rend le service configuré, lu à chaque appel, et c'est cette écriture qui rend le remplacement possible.
- Le faux `EnvoiEnregistre` tient l'interface entière et retient les messages dans `self.appels`, au lieu de les envoyer.
- L'adaptateur reste à tester un cran plus bas : `patch("app.services.notification.httpx.post")`, puis on affirme l'adresse visée et le corps envoyé.
- Le chemin reste réel jusqu'au client HTTP : seul le transport est remplacé, et c'est la limite exacte du faux de la route.

---

## Ce qu'on affirme d'un appel

- Trois propriétés sont du contrat : le nombre d'appels, le destinataire, et le fait que le message porte l'identifiant de la réservation créée. Le reste est de la formulation.
- La forme qui tient : `len(envoi.appels) == 1`, puis `demandeur == "Camille"`, puis `str(reponse.json()["id"]) in message`.
- La version qui affirme la phrase entière casse à quatre occasions sans rapport avec la règle testée.
- Une reformulation du message, un changement de format de date, un identifiant différent parce que la base de test contient une ligne de plus, et le passage de la route aux arguments nommés.
- Affirmer par propriétés et décomposer `call_args` coûte une ligne de plus et survit à trois remaniements.

---

## Le simulacre bavard

- Un simulacre sans `autospec` ne vérifie rien de ce que le code lui envoie : il enregistre l'appel tel qu'il arrive, même si aucun service réel n'accepterait cette signature.
- L'assertion, elle, n'a rien de tolérant : `assert_called_once_with` compare forme et contenu, et refuse le moindre écart.
- Nommer un seul des deux arguments suffit à la faire échouer ; y ajouter `session`, que l'interface ne connaît pas, la fait échouer sur la forme avant même le contenu.
- La tolérance est dans l'enregistrement : un troisième argument de trop, un mot-clé inventé, rien ne bronche.
- Le test ne rougit donc que parce que l'assertion avait été recopiée à la main sur l'appel précédent : l'aligner suffit à reverdir un test qui décrit une signature que le vrai service refuserait d'un `TypeError`.
- Trois remèdes : affirmer par propriétés et décomposer `call_args`, préférer un faux qui enregistre, poser `autospec` avec `create_autospec(ServiceNotificationHttp, instance=True)`.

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

## get_session et le cycle de vie d'une session

- Une route ne voit pas la base : elle voit une session qu'une dépendance lui a passée. Remplacer cette dépendance suffit donc à changer la base.
- `get_session` ouvre `with Session(moteur) as session:` et rend la session par un `yield`.
- FastAPI appelle la fonction à chaque requête, s'arrête au `yield`, passe la session à la route, puis reprend une fois la réponse construite.
- Le `with` ferme alors la session, même quand la route a levé une exception, et une transaction non validée est annulée.
- Une session par requête, jamais une session partagée par l'application : deux requêtes simultanées verraient sinon les mêmes objets.
- La dépendance ne valide rien : le `commit` appartient au code qui écrit.
- Le moteur se crée avec `check_same_thread=False`, parce que FastAPI peut exécuter la dépendance et la route dans deux fils différents du même processus.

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

## Ce qui doit exister avant le premier test

- La question ne se pose que dans un cas : une table que les tests ne remplissent pas eux-mêmes, comme un référentiel importé ou une grille tarifaire livrée avec l'application.
- Le socle n'en a aucune : ses deux tables, `salle` et `reservation`, se remplissent par ses propres routes.
- Une campagne qui peut tout fabriquer n'a pas de données de référence, elle a des fabriques, et c'est plus solide, parce qu'une fabrique dit exactement ce dont le test a besoin.
- La fabrique d'une salle valide la ligne puis la relit par `session.refresh` : après un `commit`, SQLModel expire les attributs.
- Ne jamais écrire un identifiant en dur : la base les attribue, le test les reçoit, et `salle_id=1` parce que c'est la première suppose un ordre que le premier fixture ajouté dément.
- Savoir qu'un compteur repart de zéro : après `drop_all` puis `create_all`, la première ligne insérée reçoit de nouveau l'identifiant 1.
- `drop_all` et `create_all` ne travaillent que sur les classes effectivement importées : un `conftest.py` qui importe `Reservation` sans `app.models` laisse `salle` absente, et l'erreur parle de table manquante.

---

## Ce qui doit disparaître après le dernier

- Quatre choses, dont aucune ne se nettoie par politesse.
- Le remplacement de dépendance, retiré par `app.dependency_overrides.clear()` au démontage de la fixture.
- La session, fermée par le `with`, ce qui annule ce qui n'a pas été validé.
- Les lignes, sans importance sur une base en mémoire ; sur un fichier, c'est le fichier qu'on retire.
- La base de développement, jamais ouverte.
- Le contrôle qui attrape le premier point sans dépendre d'un ordre de fichiers est une fixture `autouse` : elle affirme `app.dependency_overrides == {}` avant et après chaque test du dossier, ce qui désigne le test fautif.
- En fin de campagne, `git status --short` ne montre rien de nouveau, ce qui suppose `test.db` et `data/` dans `.gitignore`.

---

## Les cinq angles morts du moteur de test

- Le moteur choisi décide de ce que la suite peut affirmer : une base en mémoire va vite et ne prouve pas tout, et le taire transforme une suite verte en certificat qu'elle n'a pas signé.
- Le schéma réel : `create_all` construit les tables depuis les classes, donc une migration oubliée ne se voit pas.
- Les clés étrangères : sans `PRAGMA foreign_keys = ON`, une réservation pointant vers une salle absente passe sans erreur.
- Le verrou et l'accès concurrent : une seule connexion, un seul fil, donc aucun scénario de deux écritures simultanées.
- Le fichier : ni verrou, ni écriture sur disque, ni perte au mauvais moment.
- Le changement de moteur : le jour où l'application change de base, la suite reste verte pendant que le SQL, lui, ne passe plus.
- Où le dire : dans la chaîne de documentation du `conftest.py`, que le prochain lecteur ouvrira en premier. Cinq lignes suffisent, et elles changent la valeur d'une suite verte.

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

## Ce qu'un client peut attendre

- Une route est une promesse publique : une méthode, un chemin, un corps, un succès, des refus. Le socle tient en deux ressources, `salle` et `reservation`, sans créneau intermédiaire.

| Méthode | Chemin | Succès | Refus |
| --- | --- | --- | --- |
| `POST` | `/salles` | 201 + `Location` | 422 |
| `GET` | `/salles` | 200 | - |
| `GET` | `/salles/{salle_id}/reservations` | 200 | 404 |
| `POST` | `/reservations` | 201 + `Location` | 404, 409, 422 |
| `DELETE` | `/reservations/{reservation_id}` | 204 | 404, 409 |

- Tient au contrat : la méthode et le chemin exacts, le code de statut et sa famille, l'en-tête `Location`, le jeu de champs et leur type, le code métier d'un refus.
- Change sans prévenir : le nom de la fonction de route, l'ordre des clauses d'un filtre, l'identifiant attribué, la formulation d'un message, l'ordre des lignes d'une collection.
- Un test de contrat affirme la première liste et ne touche la seconde que par commodité, sans jamais l'affirmer.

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

## Affirmer les champs, pas les phrases

- Un message d'erreur contient un identifiant, une date mise en forme, une majuscule et un point : rien de tout cela n'est promis, et tout cela changera.

| On affirme | Parce que | On n'affirme pas |
| --- | --- | --- |
| le code de statut | il est au contrat | - |
| le code métier d'un 409 | un programme branche dessus | la phrase du message |
| la présence et le type de chaque champ | le client les lit | la valeur d'un identifiant |
| le nombre de lignes d'une collection | il est vérifiable | l'ordre de ces lignes |

- Un test qui épingle la phrase mot pour mot interdit la correction d'une faute de frappe, et rougit pour une raison qui n'est pas une règle.
- Quand le message doit vraiment informer, c'est la présence de l'information qu'on teste : pour un dépassement, la capacité de la salle et l'effectif demandé, ces deux nombres et pas leur tournure.

---

## Le corps d'erreur

- Une seule enveloppe : code et message, plus details pour une validation.
- Le message est une prose libre : on affirme qu'il n'est pas vide, jamais sa phrase.
- Le nom du champ fautif se cherche dans le texte, et c'est un choix qu'on assume.
- Le 404 fait exception, avec detail : le TP-02 le dit noir sur blanc.
- On affirme le statut et le code métier ; la forme d'un 201, elle, se vérifie champ par champ.
- Un refus de validation n'est pas un 400 : exiger le 400 réécrit le contrat.

---

## Une lecture en tranches

- Le contrat de ce module n'a ni pagination ni filtre, il n'annonce que des collections entières : les propriétés s'apprennent quand même, puisqu'une pagination arrive toujours.
- Aucune ligne ne manque : l'union des tranches couvre la collection entière. Ce défaut casse en silence, une page manquante rend une liste plus courte.
- Aucune ligne n'apparaît deux fois : les tranches sont disjointes, et les doublons d'affichage se voient à l'oeil.
- Le total annoncé correspond au nombre de lignes servies.
- L'ordre ne dépend pas de la tranche demandée : une ligne ne change pas de rang entre deux appels, et cela demande de comparer deux lectures.
- Un découpage sans paramètre de page existe déjà : les réservations d'une salle, partition de la collection par son parent, le parent tenant la place du décalage.
- Les écrire séparément plutôt qu'en une seule égalité est un choix de diagnostic : le jour où l'une tombe, son message dit s'il manque une ligne ou s'il y en a une de trop.

---

## Deux fois la même écriture

- Un client qui n'a pas reçu de réponse renvoie sa requête : l'API doit s'en accommoder sans créer deux ressources.
- Une demande qui chevauche une réservation existante rend 409 avec le code `salle_indisponible`, donc la même requête deux fois ne produit pas deux lignes.
- Le test affirme trois choses : les deux statuts, le code métier, et le compte final, `len(liste) == 1` avec `liste[0]["id"] == premiere.json()["id"]`.
- L'annulation suit une autre logique : le premier `DELETE` rend 204, le second rend 404, car ce n'est pas une écriture répétée mais une adresse qui ne mène nulle part. Un client qui réessaie doit traiter ce 404 comme un succès.
- Une réservation annulée libère sa plage : après le `DELETE`, la même demande repart en 201. Un code qui marque la plage prise sans jamais la rendre passe tous les refus et échoue sur celle-là.
- Un test daté périme : une plage fixée au 11 janvier 2027 est verte jusqu'à cette date, puis devient fausse sans qu'une ligne ait changé.

---

## Le contrat d'une réponse tierce

- Tout ce qui précède regarde l'API depuis un client ; ce dernier moment retourne la lunette, et la réponse qu'elle reçoit n'est pas plus fiable que celle qu'elle rend.
- Une réponse tierce est une donnée non fiable : elle se valide à l'entrée comme un corps de requête, par `DisponibiliteSalle.model_validate(charge)`.
- Le 502 plutôt qu'un 500 est une convention du parcours : il sépare dans les journaux un amont fautif d'un défaut de votre code, et annonce au client qu'un nouvel essai a un sens.
- L'exception passe par la classe de base `ErreurMetier`, si bien que le gestionnaire enregistré une fois rend le corps d'erreur sans que ce service sache rien du transport.
- Le message nomme les champs manquants, ce qui distingue un refus exploitable d'un refus décoratif.
- Le test porte sur l'adaptateur et non sur une route, puisque aucune route du contrat ne l'appelle : on vérifie le contrat qu'on a écrit à l'endroit où il est écrit.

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

## Les manques lus dans l'ordre du risque

- un rapport énumère des manques, il ne les classe pas : l'ordre de lecture vient du risque déjà nommé dans le plan de test;
- d'abord une règle métier avec un calcul, une capacité ou un chevauchement de périodes;
- ensuite un refus du contrat jamais exercé, un 409 ou un 404;
- puis une branche de reprise, comme la libération d'une salle après annulation;
- enfin le code de confort, un `__repr__` ou une garde sur une entrée que le modèle refuse déjà;
- l'exemple instructif : `demandeur` est borné à un caractère minimum, donc une chaîne vide n'entre jamais, mais une chaîne d'espaces passe la validation puis se réduit à rien;
- le rapport contrôle ainsi rétroactivement le plan : une instruction manquante sans scénario signale un trou dans l'analyse du besoin.

---

## La branche partielle

- une condition dont les deux issues mènent à deux endroits différents en produit une dès qu'une seule issue est exercée;
- le cas du socle : une réservation dont la plage a commencé ne s'annule plus, et le refus rend 409 `annulation_tardive`;
- une campagne dont tous les tests annulent une plage à venir n'exerce que la sortie silencieuse, et la levée du refus apparaît dans les manques;
- écrite sur une seule ligne, la condition ne montrerait rien : un `return` unique n'offre qu'une destination, et les deux issues y aboutissent;
- les deux colonnes se lisent ensemble, l'une nommant l'instruction jamais exécutée, l'autre la condition dont une issue n'a jamais été prise;
- le réflexe utile est de séparer avant de couvrir : deux conditions successives donnent deux tests nommés, une expression unique donne une branche illisible;
- un `# pragma: no cover` posé sur une branche atteignable est le seul vrai mensonge du chapitre.

---

## Ce que le chiffre ne dit pas

- un test sans assertion est compté comme un test qui vérifie;
- une assertion faible traverse la route sans rien affirmer du corps;
- la mesure ignore les séquences : trois tests ne font pas un parcours;
- la valeur de borne exacte ne ressort pas du rapport;
- un `pragma` posé sur du code atteignable masque le manque pour de bon;
- un seuil atteint arrête la question, pas le risque.

---

## Un seuil utile et son effet pervers

- un seuil transforme une mesure en objectif, et un objectif se poursuit pour lui-même : quand une mesure devient une cible, elle cesse d'être une bonne mesure.

| Geste | Effet sur le chiffre | Effet sur la suite |
| --- | --- | --- |
| ajouter le test d'une promesse | monte un peu | protège une promesse |
| ajouter un test sans assertion | monte autant | ne protège rien, brouille les rouges |
| poser un `pragma` sur du code atteignable | monte | masque le manque pour de bon |
| retirer une branche impossible | bouge peu | raccourcit le code et la relecture |
| baisser le seuil | baisse | acceptable si c'est écrit et daté |

- un seuil garde une vertu à condition d'être modeste : il empêche la chute silencieuse de dix points que personne n'aurait vue;
- une exigence plus haute sur le code nouveau tient dans la durée sans demander de reprendre l'existant;
- ce qu'on écrit dans une revue n'est pas un pourcentage mais une question : quelle promesse n'est exercée par aucun test, quelle valeur de borne manque, quel chemin d'erreur n'a jamais été emprunté;
- et un seuil qui descend s'écrit, avec sa raison et sa date.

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

## Ce que la non-régression protège

- elle ne protège pas le code, elle protège les promesses déjà acceptées : chaque cas accepté entre dans le cahier de recette, et ce corpus se rejoue;
- le cahier grandit par les acceptations, jamais par les tests qui passent;
- avant une livraison, les cas acceptés à la livraison précédente, tels qu'ils ont été acceptés : un cas réécrit sans le dire n'est plus le même cas;
- les promesses du contrat qui ne se réduisent pas à un cas : les six routes, les trois refus métier avec leur code, le 404 qui ne prend jamais le corps d'un refus;
- les parcours touchés par la modification, et les refus autant que les succès : un refus qui disparaît ne fait échouer aucun test de succès;
- ce qui n'a pas été exercé, nommé et daté : une campagne se juge sur ce qu'elle annonce, celle qui se tait sur ses trous se fait passer pour complète;
- aucune campagne ne rejoue tout, la question n'est pas ce qu'on rejoue mais ce que cette livraison peut casser;
- retirer un cas du cahier est une décision, pas un nettoyage : elle se note, avec sa raison et son auteur.

---

## Un critère qui se tranche

- trois morceaux : une situation constructible, une action unique, une observation;
- l'observation est un code de statut, un champ du corps ou un état de la base;
- le test de lecture : savez-vous écrire l'assertion qui le tranche ?
- rapide, robuste, intuitif ou sécurisé ne se tranchent jamais tels quels;
- nommer, borner, situer : trois gestes qui rendent un critère décidable;
- un critère qui ne peut pas échouer ne tranche rien.

---

## Étant donné, quand, alors

- un critère dit ce qui doit être vrai ; le cas de recette le met en forme, et sa grammaire tient en trois mots;
- cette forme vient du développement piloté par le comportement, dont la notation s'appelle Gherkin : ni la notation ni l'outil ne sont nécessaires pour commencer;
- étant donné : l'état du monde avant l'action, avec les données qui le constituent, et il doit être constructible;
- quand : une seule action ; un cas qui crée une salle, puis une réservation, puis l'annule ne dit pas laquelle a produit le résultat;
- alors : ce qu'on observe, dans les mêmes termes qu'un critère, donc un code, un champ, un message, un état;
- deux codes se distinguent, le code de statut qui appartient au protocole et le code métier qui appartient au domaine et vit dans le corps;
- le cas porte un identifiant, `R-04`, parce que le procès-verbal le citera, et il ne porte ni durée ni nom de personne.

---

## Quand Gherkin devient du code

- un fichier `.feature` ne fait rien par lui-même : c'est un outil qui le relie à du code, ligne par ligne, et c'est là que le coût commence;
- automatiser se justifie quand quatre conditions tiennent ensemble : le résultat ne bouge plus, le cas sera rejoué à chaque livraison, ses données se construisent par script, aucun jugement humain n'est nécessaire;
- un fichier que personne n'exécute vieillit plus mal qu'un test, parce qu'il ressemble à une preuve;
- quatre situations restent manuelles sans regret : l'exploration d'une fonctionnalité neuve, ce qui demande un oeil, ce dont les données dépendent d'un tiers absent, le cas qui ne se rejouera qu'une fois;
- pour cette API, les trois parties tiennent dans une fonction pytest : la préparation est le étant donné, l'appel est le quand, l'assertion est le alors;
- la notation ajoute la lisibilité pour le métier, elle n'ajoute aucune preuve, et automatiser un cas ne l'accepte pas : l'automatisation rejoue une promesse, elle ne la décide pas.

---

## Des données qui provoquent le cas

- la faute la plus fréquente tient en une ligne : jouer le cas de la capacité avec un effectif de six dans une salle de huit, ce qui est vert et ne prouve rien;
- la méthode tient en deux gestes : lire la borne, puis placer les données de part et d'autre;
- capacité 8 et effectif 8 : à la borne, la réservation passe en 201 ; effectif 9 : au-dessus, le refus 409 porte `capacite_depassee` ; effectif 0 : la validation refuse en 422, autre règle et autre juge;
- trois fois le même champ, trois règles différentes, et c'est ce qu'un jeu bien construit rend visible;
- pas de tirage aléatoire, pas d'aujourd'hui, pas de dépendance à la base de développement : une plage déjà commencée porte une date passée explicite;
- le même jeu sert d'une campagne à l'autre, sans quoi deux procès-verbaux ne se comparent plus;
- le jeu porte un nom et une version, et aucun jeu de recette ne contient de donnée personnelle réelle : le champ `demandeur` porte un nom de groupe.

---

## Consigner une anomalie en cinq lignes

- un écart constaté n'est pas encore une anomalie, c'est une observation, et quatre éléments en font un fait utilisable;
- ce qui était attendu, ce qui a été observé, sur quel cas et avec quelles données, donc la façon de le reproduire, et ce que cela change pour quelqu'un;
- l'anomalie s'écrit alors en cinq lignes : attendu, observé, cas, reproduction, effet, et un autre la reproduit sans vous;
- la dernière ligne est celle qui rend la gravité constatable au lieu de discutable : deux groupes se voient attribuer la même salle au même moment;
- un procès-verbal sans cette ligne laisse la gravité en discussion, et la discussion tranche par la voix la plus forte.

---

## Quatre gravités, trois décisions

| Gravité | Ce que cela veut dire | Effet sur la livraison |
| --- | --- | --- |
| bloquante | un usage prévu est impossible, ou une promesse acceptée est fausse | la livraison ne passe pas |
| majeure | l'usage reste possible, mais faux ou coûteux | passe avec réserve, correction planifiée |
| mineure | une gêne réelle, un contournement simple | passe, la correction attend |
| cosmétique | présentation, libellé, ponctuation | sans effet sur la décision |

- la gravité n'est pas la priorité : la gravité dit ce que l'écart coûte, la priorité dit quand on le corrige, et elle dépend du coût du correctif ou du lot en cours;
- une faute dans un message est cosmétique et se corrige en une minute, donc tout de suite ; un défaut rare mais faux dans une règle du contrat est bloquant et passe avant le reste;
- trois issues seulement : corrigée, acceptée en réserve avec un porteur et une échéance, refusée parce que ce n'était pas un défaut;
- une réserve sans porteur n'est pas une réserve, c'est un oubli;
- et le cas qui a révélé un défaut corrigé redevient un cas de recette : c'est ainsi qu'un cahier de non-régression se remplit.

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

## Ce qui n'a pas de place claire

- un test de repository qui vérifie aussi que le refus d'unicité remonte en 409 traverse la base et la route, et n'appartient proprement à aucun des deux dossiers;
- la première réponse est de le couper en deux, et c'est presque toujours la bonne : la moitié basse vérifie la base, la moitié haute que le refus devient un 409 lisible;
- quand il doit rester entier, parce que l'enchaînement est ce qui est en jeu, il va dans le dossier du plus haut niveau qu'il exerce;
- une fixture dont plusieurs niveaux ont besoin monte dans `tests/conftest.py`, celle qu'un seul niveau emploie reste dans le `conftest.py` de ce dossier;
- sans `__init__.py`, pytest importe chaque module sous son seul nom de fichier : deux `test_reservations.py` à deux niveaux se disputent le même nom et la collecte échoue;
- un `__init__.py` par dossier de niveau fait entrer le chemin dans le nom (`api.test_reservations`), et l'autre issue, plus lisible, est de rendre les noms de fichiers uniques.

---

## Un nom de test qui documente

- trois informations se répartissent sur trois supports : le dossier dit le niveau, le nom dit la règle vérifiée, le marqueur dit à quelle campagne le test appartient.

| Nom | Ce qui manque ou déborde |
| --- | --- |
| `test_1` | tout : ni sujet, ni condition, ni verdict |
| `test_reservation` | pas de verdict, on ne sait pas ce qui est attendu |
| `test_api_integration_reservation_salle_pleine_409` | le niveau est déjà dans le dossier, le code dans l'assertion |
| `test_refuse_une_reservation_si_la_salle_est_deja_prise` | sujet, condition et verdict, rien de plus |

- le nom porte le verbe du verdict (`refuse`, `rend`, `conserve`), la condition et le sujet;
- il ne porte ni le niveau, ni le nom de la fixture, ni un numéro d'ordre : tout cela est déjà écrit ailleurs, et la forme longue se relit sans contexte.

---

## Une liste de marqueurs close

- un marqueur est une étiquette posée sur un test, que la ligne de commande sait filtrer : il ne déplace rien et ne change pas la collecte, il ajoute une dimension de sélection;
- `markers` déclare la liste et son sens, et `addopts = "--strict-markers"` transforme en erreur un marqueur non déclaré;
- sans lui, `@pytest.mark.lnet` passe pour un marqueur quelconque, la sélection `-m "not lent"` l'ignore, et le test lent se retrouve dans la campagne rapide sans que personne ne l'ait décidé;
- `python -m pytest -m "not lent"` lance tout sauf le lent, `-m api` ne lance qu'un niveau, `-k chevauchement` filtre sur le nom sans rien déclarer;
- une liste close, pas une liste courte : chaque nouveau marqueur doit répondre à la question quelle campagne il sépare, sinon c'est un commentaire déguisé;
- `xfail`, `skip`, `skipif`, `parametrize` et `usefixtures` sont fournis par pytest et n'ont pas à être déclarés.

---

## L'ordre, la date, l'aléatoire

- un test qui passe seul et échoue dans la suite est pire qu'un test absent : il apprend à relancer au lieu de lire;
- l'ordre : un test qui attend deux lignes de `GET /salles` suppose qu'un test précédent en a créé deux, et il ne vérifie plus la route mais l'histoire de la campagne;
- la date : un cas écrit avec une date future en dur échouera le jour où cette date sera passée, sans qu'une ligne ait changé;
- toute la solidité d'un tel test tient dans sa fabrique : une date écrite en dur dépend du calendrier, un décalage par rapport à un instant figé ne dépend de rien;
- l'aléatoire : une fabrique qui tire un nom ou un effectif produit un échec qui se reproduit une fois sur cinquante, sans cause identifiable;
- un test n'a pas besoin de variété, il a besoin d'une valeur choisie, et d'une deuxième valeur choisie pour l'autre cas.

---

## Répéter, mélanger, isoler

- `python -m pytest --ff` fait passer d'abord ce qui avait échoué : l'ordre n'est plus celui du disque, et une dépendance d'ordre se manifeste tout de suite;
- sa limite est celle du cache : il ne déplace que ce qui a échoué la fois d'avant, donc une première campagne doit l'amorcer;
- un fichier seul, `python -m pytest tests/api/test_reservations.py`, isole une dépendance entre fichiers;
- un test seul, `-k annulation`, la désigne au test près;
- mélanger réellement l'ordre demande un greffon comme `pytest-randomly` : c'est une dépendance de plus dans `requirements-dev.txt`, donc une décision et non un réflexe.

---

## Séparer le rapide du lent

- une suite qu'on évite de lancer ne protège plus, et on l'évite pour deux raisons : elle est trop longue, ou on ne croit plus à ce qu'elle dit;
- la campagne par défaut est celle qu'on lance pendant qu'on écrit : tests unitaires, intégrations sur base en mémoire, tests d'API sur le client de test;
- la campagne complète est celle qu'on lance avant de pousser, et que l'intégration continue exécute;
- `python -m pytest -m "not lent"` puis `python -m pytest`, et le marqueur `lent` porte donc une décision, pas une mesure;
- `python -m pytest --durations=10` affiche les dix tests les plus longs et donne de quoi décider;
- le plus lent n'est pas forcément à marquer : celui qui prend du temps pour vérifier une règle métier reste dans la campagne par défaut.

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
