[← Chapitre précédent](12-TP-02-suite-tests.md) · [Sommaire](Readme.md)

# A - Glossaire et ressources

> **Nature :** annexe de référence · **Usage :** tout au long du cours

Les termes sont définis ici dans le sens que leur donne ce module. Le chapitre
entre parenthèses est celui qui les travaille.

## Glossaire

- **Assertion** : expression qu'un test affirme vraie, et dont l'échec produit un rapport lisible. Un test sans assertion vérifie qu'il ne s'est rien passé, pas que le code fait ce qu'il doit. *(chapitre 04)*
- **Branche (couverture de)** : chaque issue possible d'une décision du code, exécutée ou non par la suite de tests. Une couverture de lignes à 100 pour cent peut laisser une branche jamais prise. *(chapitre 09)*
- **Classe d'équivalence** : ensemble de valeurs que le code traite de la même façon. Tester une valeur par classe remplace l'essai de toutes les autres. *(chapitre 02)*
- **Couverture de code** : part du code exécutée par la suite, mesurée en lignes et en branches. C'est un indice de ce qui n'est pas testé, jamais une preuve de qualité. *(chapitre 09)*
- **Critère d'acceptation** : condition observable qui tranche la conformité d'une livraison, formulée pour qu'un tiers puisse répondre par oui ou par non. *(chapitre 10)*
- **Doublure** (*test double*) : objet qui remplace une dépendance pendant un test, pour isoler le code testé ou rendre le test déterministe. *(chapitre 06)*
- **Dummy, stub, fake, spy, mock** : les cinq intentions de doublure. Le dummy remplit une place, le stub rend une réponse figée, le fake a une implémentation simplifiée qui fonctionne, le spy enregistre les appels reçus, le mock vérifie les attentes. *(chapitre 06)*
- **Fabrique** (*factory*) : fonction qui rend une donnée de test valide, avec des valeurs par défaut surchargeables. Elle évite de recopier la même donnée dans vingt tests. *(chapitre 05)*
- **Fixture** : préparation déclarée une fois, reçue en paramètre par les tests qui en ont besoin, et libérée à la fin de sa portée. *(chapitre 05)*
- **Intégration continue** : exécution automatique des contrôles à chaque proposition de modification, pour que le verdict appartienne à la machine et non à celui qui a écrit le code. *(chapitre 11)*
- **Idempotence** : propriété d'une opération qui, répétée à l'identique, laisse le système dans le même état que le premier appel. Une annulation est idempotente ; une création ne l'est pas. *(chapitre 08)*
- **Marqueur** (*marker*) : étiquette déclarée sur un test, qui permet de sélectionner une partie de la suite, par exemple les tests lents. *(chapitre 04)*
- **Monkeypatch** : fixture pytest qui remplace un attribut ou une variable d'environnement le temps d'un seul test, puis rétablit l'état initial. *(chapitre 05)*
- **Non-régression** : propriété d'une suite qui, après correction d'un défaut, refuse son retour. Elle se prouve en réintroduisant volontairement le défaut, pas en constatant une suite verte. *(chapitre 03)*
- **Plan de test** : tableau des risques, des scénarios, des niveaux, des données, des priorités et du résultat attendu, sur une page. Il se relit et se discute. *(chapitre 01)*
- **Portée** (*scope*) : durée de vie d'une fixture, du seul test à la session entière. Une portée trop large fait circuler un état entre les tests. *(chapitre 05)*
- **Procès-verbal de recette** : relevé daté des cas exécutés, des écarts constatés et des décisions prises, signé par celui qui reçoit la livraison. *(chapitre 10)*
- **Quarantaine** : mise à l'écart d'un test instable, qui reste exécuté et signalé sans faire échouer la suite, le temps de le réparer. Elle vaut mieux que sa suppression, elle vaut moins que sa correction. *(chapitre 11)*
- **Recette** : vérification d'une livraison contre des critères acceptés avant sa mise à disposition. Elle ne cherche pas les défauts du code, elle constate la conformité au besoin. *(chapitre 10)*
- **Table de décision** : représentation tabulaire des conditions, des actions et de leurs combinaisons, qui montre les règles complètes et permet de les réduire sans en perdre. *(chapitre 02)*
- **Test d'API** : test d'une route sur son contrat, par le client de test du framework, sans transport réseau réel. Il vérifie le statut, la forme du document et les règles métier. *(chapitre 08)*
- **Test d'intégration** : test de plusieurs pièces ensemble, dont au moins une vraie dépendance, base de données ou routeur compris. Il montre ce que l'isolement du test unitaire laisse hors de vue. *(chapitre 07)*
- **Test de fumée** : courte passe qui vérifie que l'essentiel démarre et répond, avant de lancer une suite longue. Il ne prouve pas que le code est juste, il prouve qu'il vaut la peine d'être testé plus loin. *(chapitre 12)*
- **Test instable** (*flaky*) : test dont le verdict change sans que le code change, à cause d'une horloge, d'un ordre d'exécution, d'un état partagé ou d'une attente mal placée. *(chapitre 11)*
- **Test unitaire** : test d'une unité isolée, sans base de données, sans réseau et sans horloge réelle. Il doit pouvoir s'exécuter seul, vite, et dans n'importe quel ordre. *(chapitre 03)*
- **Valeur limite** : valeur au bord d'une classe d'équivalence, où se cache la majorité des défauts d'une condition. *(chapitre 02)*

## Ressources officielles

### pytest et son écosystème

- Documentation de pytest : <https://docs.pytest.org/>
- Couverture avec pytest : <https://pytest-cov.readthedocs.io/>
- Mesure de couverture : <https://coverage.readthedocs.io/>
- Doublures de la bibliothèque standard : <https://docs.python.org/3/library/unittest.mock.html>

### Tester une API avec FastAPI

- Tests et client de test : <https://fastapi.tiangolo.com/tutorial/testing/>
- Client HTTP asynchrone : <https://www.python-httpx.org/>

### Vocabulaire et niveaux de test

- Glossaire international du test logiciel : <https://glossary.istqb.org/>
- Les niveaux de test et leur coût : <https://martinfowler.com/bliki/TestPyramid.html>

### Intégration continue

- Documentation GitHub Actions : <https://docs.github.com/fr/actions>
- Déclencheurs et conditions d'un workflow : <https://docs.github.com/fr/actions/reference/workflows-and-actions/events-that-trigger-workflows>

---

[← Chapitre précédent](12-TP-02-suite-tests.md) · [Sommaire](Readme.md)
