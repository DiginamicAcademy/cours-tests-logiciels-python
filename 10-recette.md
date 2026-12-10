[← Chapitre précédent](09-couverture.md) · [Sommaire](Readme.md) · [Chapitre suivant →](11-organiser-fiabiliser-suite.md)

# 10 - Recette, critères d'acceptation et non-régression

## Objectifs

Une suite verte dit que ce que vous avez écrit tient ; elle ne dit pas que la
livraison convient. La recette est le moment où quelqu'un d'autre lit une
livraison contre des critères qu'il a acceptés, et décide. Ce chapitre donne les
mots, la forme des cas, et la pièce qui reste après la décision.

À l'issue de ce chapitre, vous serez capable de :

- distinguer recette métier, recette utilisateur et non-régression, et dire qui
  décide quoi ;
- écrire un critère d'acceptation qui se tranche par oui ou par non ;
- formuler un cas en étant donné, quand, alors, sans outil dédié ;
- construire un jeu de données qui déclenche réellement le cas visé ;
- consigner une anomalie avec son fait, sa gravité et sa décision ;
- produire un procès-verbal de recette qui tient sur une page.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. Trois recettes, trois juges](#10-i-trois-recettes-trois-juges)
- [II. Critère d'acceptation observable](#10-ii-critère-d-acceptation-observable)
- [III. Étant donné, quand, alors, sans framework](#10-iii-étant-donné-quand-alors-sans-framework)
- [IV. Jeu de données et anomalie](#10-iv-jeu-de-données-et-anomalie)
- [V. Le procès-verbal de recette](#10-v-le-procès-verbal-de-recette)
- [Exercices](#10-exercices)

<a id="10-i-trois-recettes-trois-juges"></a>

## I. Trois recettes, trois juges

Une livraison arrive avec une suite verte, un journal de commits et la
conviction de son auteur. Rien de tout cela ne dit qu'elle convient à celui qui
l'a commandée. La recette est cette vérification-là, et elle se reconnaît à une
seule chose : quelqu'un qui n'a pas écrit le code engage une décision.

### A. Recette métier, recette utilisateur, non-régression

Le mot recette désigne la vérification d'une livraison contre des critères
acceptés. Il ne dit pas qui vérifie, et c'est pourtant là que tout se joue :
l'interface de programmation applicative (API) de réservation peut être jugée par
un commanditaire, par des utilisateurs, ou par l'équipe qui la maintient.

| Recette | Qui juge | Sur quelle preuve | Ce que cela attrape |
| --- | --- | --- | --- |
| Métier, ou fonctionnelle | le commanditaire, celui qui a exprimé le besoin | les critères d'acceptation, exécutés sur un environnement de recette avec les données du métier | une fonction manquante, fausse, ou absente du besoin |
| Utilisateur | des personnes qui feront le travail au quotidien | les mêmes cas, joués dans leur usage réel, sur plusieurs jours | ce qui est conforme et inutilisable : un libellé qui ne veut rien dire, un détour obligatoire |
| Non-régression | l'équipe technique, et celui qui maintient | le corpus des cas déjà acceptés, rejoué à chaque livraison | ce qu'une modification a cassé ailleurs |

Le juge du métier ne lit pas le code, et il n'a pas à le lire. Sa preuve doit
s'exécuter sans vous : des cas qu'il joue, un tableau qu'il remplit, une décision
qu'il signe. Une recette qui ne peut se dérouler qu'avec vous à côté n'est pas
une recette, c'est une démonstration.

Un même défaut traverse les trois jugements avec trois verdicts : une réservation
acceptée deux fois est un défaut métier, un incident utilisateur, et un écart de
non-régression si le cas figurait déjà au cahier.

### B. Ce que la non-régression protège

La non-régression ne protège pas le code, elle protège les promesses déjà
acceptées. Chaque cas accepté à une livraison entre dans le cahier de recette,
c'est-à-dire dans le corpus des cas, et ce corpus devient ce qu'on rejoue avant
la livraison suivante. Il grandit par les acceptations, jamais par les tests qui
passent.

Avant une livraison, quatre ensembles doivent être couverts, et un cinquième
doit être dit.

1. Les cas acceptés à la livraison précédente, tels qu'ils ont été acceptés. Un
   cas réécrit sans le dire n'est plus le même cas.
2. Les promesses du contrat qui ne se réduisent pas à un cas : les six routes
   de l'API, les trois refus métier avec leur code, l'absence en `404` qui ne
   prend jamais le corps d'un refus.
3. Les parcours touchés par la modification livrée. Si la règle de capacité a
   bougé, les cas de capacité sont obligatoires, même si tout le reste est vert.
4. Les refus, autant que les succès : un refus qui disparaît ne fait échouer
   aucun test de succès.
5. Ce qui n'a pas été exercé, nommé et daté. Une campagne se juge sur ce qu'elle
   annonce ; celle qui se tait sur ses trous se fait passer pour complète.

Aucune campagne ne rejoue tout : une suite complète coûte plus cher que le
risque qu'elle écarte. La question n'est donc pas de savoir ce qu'on rejoue, mais
ce que cette livraison peut casser, et quelle preuve on en a.

> ⚠️ Un cas qu'on retire est presque toujours celui qui gêne. Retirer un cas du
> cahier est une décision, pas un nettoyage : elle se note, avec sa raison et
> son auteur.

<a id="10-ii-critère-d-acceptation-observable"></a>

## II. Critère d'acceptation observable

Un critère d'acceptation est la condition qui tranche la conformité d'une
livraison. S'il ne se tranche pas, il ne tranche rien : il exprime une intention,
et deux personnes peuvent en tirer deux verdicts opposés sans que l'une ait tort.

### A. Un critère qui se tranche par oui ou non

Un critère se lit en trois morceaux : une situation de départ qui doit être
constructible, une action unique, et une observation qu'on constate sans
interpréter. Dans une API, l'observation est presque toujours la même : un code
de statut, un champ du corps, un état de la base.

| Formulation reçue | Critère qui se tranche |
| --- | --- |
| "le système doit empêcher les doubles réservations" | une seconde réservation sur une plage déjà réservée de la même salle rend `409`, et le corps porte le code `salle_indisponible` |
| "un effectif trop important doit être refusé" | une réservation dont l'effectif dépasse la capacité de la salle visée rend `409` avec `capacite_depassee`, et un effectif égal à la capacité rend `201` |
| "les réservations doivent rester cohérentes" | une création de réservation dont la fin précède ou égale le début rend `422`, et aucune réservation n'est créée |
| "l'annulation doit rester possible" | une annulation demandée avant le début de la plage rend `204` ; après le début, elle rend `409` avec `annulation_tardive` |
| "les salles doivent être consultables" | `GET /salles` rend `200`, et la liste porte pour chaque salle un `id`, un `nom` et une `capacite` |

Le test de lecture est simple : pouvez-vous écrire l'assertion ? Si vous ne
savez pas quelle ligne de test écrirait ce critère, il n'est pas prêt, et si deux
développeurs en écrivent deux versions différentes, il est encore trop large. Et
un critère n'appartient pas à celui qui code : il est accepté par celui qui
commande, avant la livraison, sans quoi il reste une attente personnelle.

### B. Vérifiable ou décoratif

Certains mots d'un cahier des charges ne se tranchent jamais tels quels : rapide,
ergonomique, robuste, sécurisé, intuitif, adapté, moderne, en temps réel. Ils
disent une intention, ce qui n'est pas rien ; ils ne disent pas un verdict, et
c'est le problème.

Trois gestes suffisent à rendre un critère décidable.

1. Nommer l'observation : le code rendu, le champ du corps, le message, l'état de
   la base après l'appel.
2. La borner : une valeur, un intervalle, un jeu fermé de valeurs. La borne vient
   du besoin, jamais du code qui l'implémente, sinon le critère se contente de
   décrire ce que le programme fait déjà.
3. La situer : quelles données, quel état du système. Une seconde réservation ne
   veut dire quelque chose que si l'on dit ce qui la distingue de la première.

Et un critère doit pouvoir échouer. Écrivez le cas qui le met en défaut : si vous
n'y arrivez pas, il est décoratif. Qu'une API réponde est vrai de toute API qui
démarre : ce n'est pas un critère, c'est un préalable. Et un critère n'est pas un
cas de recette : le critère est la promesse, le cas une manière de l'exercer, le
test l'automatisation du cas. Une règle à deux côtés, avant et après le début
d'une plage, demande ainsi deux cas.

<a id="10-iii-étant-donné-quand-alors-sans-framework"></a>

## III. Étant donné, quand, alors, sans framework

Un critère dit ce qui doit être vrai ; encore faut-il que quelqu'un puisse le
constater sans vous. Le cas de recette est cette mise en forme, et sa grammaire
tient en trois mots.

### A. Étant donné, quand, alors : la forme lisible

Cette forme vient du développement piloté par le comportement (BDD,
behavior-driven development), dont la notation s'appelle Gherkin. Ni la notation
ni l'outil ne sont nécessaires pour commencer : trois étiquettes et des phrases
suffisent.

- Étant donné : l'état du monde avant l'action, avec les données qui le
  constituent. Il doit être constructible ; si personne ne peut créer cet état,
  le cas ne s'exécute pas.
- Quand : une seule action. Un cas qui crée une salle, puis une réservation, puis
  l'annule ne dit pas laquelle des trois a produit le résultat.
- Alors : ce qu'on observe, dans les mêmes termes qu'un critère, c'est-à-dire un
  code, un champ, un message, un état.

```text
Cas R-03 - Réserver une plage libre
Étant donné une salle "Atelier" de capacité 8
  et cette salle libre le 11 janvier 2027 de 9 heures à 11 heures
Quand un client réserve cette plage pour 6 personnes
Alors la réponse porte le code 201
  et son corps cite la plage réservée

Cas R-04 - Refuser une seconde réservation
Étant donné la salle "Atelier" déjà réservée le 11 janvier 2027, de 9 à 11 heures
Quand un second client réserve la même plage
Alors la réponse porte le code 409
  et son corps porte le code métier "salle_indisponible"
```

Les deux cas distinguent deux codes : le code de statut, qui appartient au
protocole, et le code métier, qui appartient au domaine et vit dans le corps.
Confondre les deux rend un procès-verbal ambigu, où l'on écrit 409 d'un côté et
`capacite_depassee` de l'autre.

Le cas porte un identifiant, ici `R-03`, parce que le procès-verbal le citera et
que deux personnes doivent pouvoir parler du même cas. Il ne porte ni durée ni
nom de personne : ce sont des détails de campagne, et ils changent d'une
exécution à l'autre.

Trois règles d'écriture, et elles suffisent.

1. Nommer le besoin, pas la fonction. Un client réserve cette plage, jamais
   `creer_reservation` avec une plage valide : le cas se lit par le métier.
2. Écrire le Alors en positif quand c'est possible. Une assertion qui se contente de
   refuser la `500` laisse passer tout le reste, y compris un `201` sur une plage
   déjà prise.
3. Deux observations au plus par cas. Un cas qui vérifie le code, le corps,
   l'en-tête `Location`, l'état de la base et le journal du serveur n'est plus un
   cas, c'est une campagne.

### B. Quand Gherkin devient du code

Un fichier en notation Gherkin, d'extension `.feature`, ne fait rien par
lui-même : c'est un outil qui le relie à du code, ligne par ligne, et c'est là
que le coût commence. Automatiser un cas se justifie quand quatre conditions
tiennent ensemble : son résultat attendu ne bouge plus, il sera rejoué à chaque
livraison, ses données se construisent par script sans tiers réel, et aucun
jugement humain n'est nécessaire pour trancher. Un fichier que personne
n'exécute vieillit plus mal qu'un test, parce qu'il ressemble à une preuve.

Quatre situations restent manuelles sans regret.

- L'exploration d'une fonctionnalité neuve : on ne sait pas encore quoi affirmer.
- Ce qui demande un oeil : la lisibilité d'un message, la pertinence d'un
  résultat, un agencement d'écran.
- Ce dont les données dépendent d'un tiers absent de l'environnement de recette.
- Le cas qui ne se rejouera qu'une fois, et dont le code coûterait plus que le
  geste.

Pour l'essentiel de cette API, les trois parties tiennent dans une fonction
pytest : le Étant donné est la préparation qui construit la salle et les
réservations déjà posées, le Quand est l'appel, le Alors est l'assertion. La
notation ajoute la lisibilité pour le métier ; elle n'ajoute aucune preuve, et
automatiser un cas ne l'accepte pas : l'automatisation rejoue une promesse, elle
ne la décide pas.

<a id="10-iv-jeu-de-données-et-anomalie"></a>

## IV. Jeu de données et anomalie

Un cas ne prouve rien si ses données ne le déclenchent pas, et un écart ne sert
à rien s'il n'est pas consigné de façon reproductible. Les deux questions vont
ensemble : on construit les données pour provoquer le cas, et on écrit le fait
pour qu'un autre le retrouve.

### A. Des données qui provoquent le cas

La faute la plus fréquente tient en une ligne : jouer le cas de la capacité avec
un effectif de six dans une salle de huit. Le résultat est vert, et il ne prouve
rien : on a exercé le chemin normal. La méthode tient en deux gestes, lire la
borne, puis placer les données de part et d'autre.

- Une salle de capacité 8, libre sur la plage visée, un effectif de 8 :
  à la borne, la réservation passe en `201`.
- Les mêmes salle et plage, un effectif de 9 : au-dessus de la borne, le refus
  `409` porte `capacite_depassee`.
- Les mêmes encore, un effectif de 0 : la validation refuse en `422`, et ce n'est
  ni la même règle ni le même juge.

Trois fois le même champ, trois règles différentes. C'est ce qu'un jeu bien
construit rend visible : un champ, plusieurs bornes, plusieurs verdicts.

Un jeu de recette se construit, il ne se subit : pas de tirage aléatoire, pas
d'aujourd'hui, pas de dépendance à la base de développement. La règle
d'annulation tardive dépend d'une plage déjà commencée, donc le cas porte une
date passée explicite et un second cas une date future explicite ; une campagne
qui écrit qu'une plage commence bientôt change de résultat selon l'heure à
laquelle on la lance. Et le même jeu sert d'une campagne à l'autre, sans quoi
deux procès-verbaux ne se comparent plus et un écart entre deux campagnes ne
peut plus être attribué au code.

Le jeu porte un nom et une version, et le procès-verbal le cite : un relevé qui
ne dit pas sur quelles données il a été produit ne se rejoue pas. Enfin, aucun
jeu de recette ne contient de donnée personnelle réelle. Le champ `demandeur`
porte un nom de groupe, jamais le nom d'une personne, et jamais une donnée
recopiée de la production.

### B. Consigner une anomalie : fait, gravité, décision

Un écart constaté n'est pas encore une anomalie : c'est une observation. Quatre
éléments en font un fait utilisable : ce qui était attendu, ce qui a été observé,
sur quel cas et avec quelles données, donc la façon de le reproduire, et ce que
cela change pour quelqu'un. L'anomalie s'écrit alors en cinq lignes, et un autre
la reproduit sans vous.

```text
Attendu     : une seconde réservation sur une plage déjà réservée rend 409 avec le code salle_indisponible.
Observé     : la seconde réservation rend 201, et deux réservations coexistent sur la même plage.
Cas         : R-04, jeu de recette du 11 janvier 2027, livraison taguée tp-01.
Reproduction: deux appels POST /reservations successifs avec le même salle_id et la même plage.
Effet       : deux groupes se voient attribuer la même salle au même moment.
```

Sans cette dernière ligne, la gravité se discute ; avec elle, elle se constate.
L'échelle qui suit est une convention, et ce qui compte n'est pas son nombre de
marches, mais qu'elle soit dite une fois et tenue pour toutes les campagnes.

| Gravité | Ce que cela veut dire | Effet sur la livraison |
| --- | --- | --- |
| Bloquante | un usage prévu est impossible, ou une promesse acceptée est fausse | la livraison ne passe pas |
| Majeure | l'usage reste possible, mais faux ou coûteux, avec un contournement lourd | la livraison passe avec réserve, la correction est planifiée |
| Mineure | une gêne réelle, un contournement simple | la livraison passe, la correction attend |
| Cosmétique | présentation, libellé, ponctuation | sans effet sur la décision |

La gravité n'est pas la priorité. La gravité dit ce que l'écart coûte ; la
priorité dit quand on le corrige, et elle dépend du coût du correctif ou du lot
en cours. Une faute dans un message est cosmétique et se corrige en une minute,
donc tout de suite ; un défaut rare mais faux dans une règle du contrat est
bloquant et passera avant le reste.

Chaque anomalie reçoit ensuite une décision, et il n'y a que trois issues.

- Corrigée : elle est reprise avant la prochaine présentation, et le cas qui l'a
  révélée rejoint le cahier de recette.
- Acceptée en réserve : elle est connue, quelqu'un la porte et une échéance est
  dite. Une réserve sans porteur n'est pas une réserve, c'est un oubli.
- Refusée : ce n'est pas un défaut, et il faut pouvoir le montrer. Le contrat ne
  le demande pas, ou demande l'inverse : c'est une évolution, elle change de
  dossier et pas de verdict.

Le cas qui a révélé un défaut corrigé redevient un cas de recette, et c'est ainsi
qu'un cahier de non-régression se remplit : non pas en écrivant des cas
préventifs, mais en gardant ceux qui ont servi.

<a id="10-v-le-procès-verbal-de-recette"></a>

## V. Le procès-verbal de recette

Une campagne se termine par une page. Le procès-verbal en est le relevé daté :
les cas exécutés, leurs verdicts, les écarts, les décisions, et ce qui n'a pas été
fait. Il tient sur une page parce qu'il doit être lu par celui qui décide, pas
archivé par acquit de conscience. Le cycle qui le produit a cinq étapes.

![Le cycle de recette en cinq étapes, du scénario à la décision, puis le retour vers la suite de tests et le cahier de recette](assets/cycle-recette.svg)

Un procès-verbal porte six choses, et l'absence d'une seule se remarque.

1. L'identification de la livraison : un tag ou un commit, jamais la version
   d'hier.
2. L'environnement de recette et le jeu de données, nommés et versionnés.
3. Le tableau des cas : identifiant, critère visé, verdict.
4. Les anomalies, avec leur fait, leur gravité et leur décision.
5. Les limites : ce qui n'a pas été exercé, et pourquoi.
6. La décision de recette, et son auteur.

Le modèle tient en cinq colonnes, et il se remplit sans commentaire.

| Cas | Verdict | Anomalie | Gravité | Décision |
| --- | --- | --- | --- | --- |
| R-01 | conforme | aucune | - | - |
| R-04 | écart | seconde réservation acceptée sur une plage déjà réservée | bloquante | corrigée |

Pour une API, il n'y a pas d'écran à parcourir : un cas est un appel. Le
procès-verbal cite donc la requête et la réponse, en deux lignes de texte, et non
une capture d'écran de terminal. Une capture ne se diff, se relit mal et vieillit
au premier changement de version ; deux lignes de texte se rejouent.

La décision de recette prend trois formes : acceptée, acceptée avec réserves,
refusée. Une acceptation avec réserves n'est pas une formule de politesse : elle
nomme les réserves, qui les porte et jusqu'à quand. Sans ces trois précisions,
c'est un refus qui n'ose pas dire son nom, ou une acceptation qui n'ose pas dire
le sien.

Un procès-verbal n'est pas le relevé de la suite automatisée, qu'on joint en
annexe et qu'on ne recopie pas, ni un document de communication. Il sert trois
fois : au commanditaire, qui décide ; à l'équipe, qui sait ce qui reste ; et à la
livraison suivante, qui sait quoi rejouer. Six mois plus tard, il est la seule
pièce qui explique pourquoi cette version est en service. Signé par la seule
équipe technique, il vaudrait auto-relecture : le fait et la décision viennent de
deux personnes différentes.

<a id="10-exercices"></a>

## Exercices

### Exercice 20 - Cinq critères d'acceptation pour une réservation

Le commanditaire de l'API de réservation vous remet cinq formulations tirées de
son cahier des charges.

1. Le système doit empêcher les doubles réservations.
2. Un effectif trop important doit être refusé.
3. Les réservations doivent rester cohérentes.
4. L'annulation doit rester possible.
5. Les salles doivent pouvoir être consultées.

Pour chacune, écrivez un critère d'acceptation qui se tranche par oui ou par non :
la situation, l'action, l'observation attendue, avec le code de statut et le champ
du corps quand ils existent. Ajoutez la valeur ou la borne qui rend le critère
exécutable.

Terminez par deux réponses courtes : laquelle de ces formulations est satisfaite
par une API qui accepte toute demande valide, et pourquoi ; et lesquelles exigent
deux critères plutôt qu'un.

<details>
<summary>Corrigé - Exercice 20</summary>

| Formulation | Critère d'acceptation |
| --- | --- |
| 1 | Une seconde réservation sur une plage déjà réservée rend `409`, et le corps porte le code `salle_indisponible`. |
| 2 | Une réservation dont l'effectif dépasse la capacité de la salle visée rend `409` avec `capacite_depassee` ; un effectif égal à la capacité rend `201`. |
| 3 | Une création de réservation dont la fin précède ou égale le début rend `422`, et aucune réservation n'est créée. |
| 4 | Une annulation visant une réservation dont la plage n'a pas commencé rend `204` ; une annulation visant une réservation dont la plage a commencé rend `409` avec `annulation_tardive`. |
| 5 | `GET /salles` rend `200`, et la liste porte pour chaque salle un `id`, un `nom` et une `capacite`. |

Les bornes qui rendent ces critères exécutables sont celles du contrat : une
capacité de salle entre 1 et 500, un effectif d'au moins 1, une fin strictement
postérieure au début. Le critère 2 porte les deux côtés de la borne, parce qu'une
règle de plafond se joue toujours sur la valeur du bord.

La quatrième formulation est satisfaite par une API qui accepte toute demande
valide : une annulation reste possible dans un service qui n'a jamais rien refusé,
y compris dans un service qui accepte d'annuler une réservation déjà commencée. Le
critère ne tient que par son second membre, celui qui nomme le refus, et c'est le
symptôme d'une formulation écrite du point de vue de ce qu'on craint. La cinquième
n'est pas dans ce cas : elle ne parle pas d'accepter ou de refuser, mais du contenu
d'une réponse, que rien n'oblige à remplir.

Deux formulations exigent deux critères si l'on veut qu'elles tranchent : la
deuxième, avec l'effectif au-dessus de la capacité, refusé, et l'effectif à la
capacité, accepté ; la quatrième, pour la même raison, la règle ayant un côté
avant et un côté après le début de la plage. Aucun de ces critères ne nomme une
fonction ou un fichier : ils sont exécutables par qui n'a pas écrit l'API.

</details>

### Exercice 21 - Le procès-verbal d'une campagne

Une campagne de recette s'est déroulée le 12 janvier 2027 sur une livraison
taguée `tp-01`, avec le jeu de recette du 11 janvier 2027. Six cas figuraient au
cahier ; tous ont été exécutés.

| Cas | Ce qu'il vise | Résultat obtenu |
| --- | --- | --- |
| R-01 | `GET /salles` rend les salles du jeu avec `id`, `nom` et `capacite` | conforme |
| R-02 | une réservation dont la fin précède le début rend `422` | conforme |
| R-03 | une création de réservation nominale rend `201` et cite la plage | conforme |
| R-04 | une seconde réservation sur la même plage rend `409` avec `salle_indisponible` | la seconde rend `201` |
| R-05 | une réservation de 9 personnes dans une salle de capacité 8 rend `409` avec `capacite_depassee` | la réservation rend `201` |
| R-06 | le message d'un refus de capacité est rédigé en français | le message est `Capacity exceeded` |

Un testeur ajoute une remarque absente du tableau : l'annulation d'une réservation
commencée rend `409`, alors qu'il attendait `404`.

Remplissez le procès-verbal : le tableau à cinq colonnes, la décision de recette
et, s'il y a lieu, ses réserves, et la rubrique des limites. Justifiez en une phrase
la gravité de chaque écart, et dites lequel n'empêche pas la livraison. Classez la
remarque du testeur.

Auto-évaluation, à cocher au fur et à mesure :

- [ ] la livraison est identifiée par un tag ou un commit, pas par une date
- [ ] chaque cas porte un identifiant, le critère visé et un verdict
- [ ] chaque écart porte un fait reproductible, pas une impression
- [ ] chaque anomalie a une gravité et une décision, y compris celles qu'on accepte
- [ ] les cas non exécutés sont nommés, avec leur raison
- [ ] la décision de recette est unique et nomme son auteur

<details>
<summary>Corrigé - Exercice 21</summary>

| Cas | Verdict | Anomalie | Gravité | Décision |
| --- | --- | --- | --- | --- |
| R-01 | conforme | aucune | - | - |
| R-02 | conforme | aucune | - | - |
| R-03 | conforme | aucune | - | - |
| R-04 | écart | seconde réservation acceptée sur une plage déjà réservée | bloquante | corrigée avant nouvelle présentation |
| R-05 | écart | effectif de 9 accepté dans une salle de capacité 8 | bloquante | corrigée avant nouvelle présentation |
| R-06 | écart | message de refus rédigé en anglais | mineure | acceptée en réserve, correction au prochain lot |

R-04 est bloquante : une promesse acceptée est fausse, et l'effet est immédiat
pour le métier, deux groupes se voyant attribuer la même salle. R-05 l'est pour
la même raison, sur une autre règle du contrat, et le cas place l'effectif
au-dessus de la borne, seule façon de l'éprouver. R-06 est mineure : l'écart est
réel pour un utilisateur francophone, mais aucun usage prévu n'est rendu faux par
un message en anglais. C'est donc R-06 qui n'empêche pas la livraison.

La remarque du testeur est refusée. Le contrat pose `409` avec le code
`annulation_tardive` pour cette règle, et le corps est conforme : ce n'est pas un
défaut, c'est une préférence de lecture, qui peut devenir une demande
d'évolution dans un autre dossier.

La décision de recette est un refus, le 12 janvier 2027, parce que deux critères
acceptés sont faux. Un refus ne porte pas de réserves : celles que la section V
nomme sont celles d'une "acceptée avec réserves", et la livraison ne passe pas.
R-06 reste une anomalie acceptée en réserve, avec son porteur et l'échéance du
prochain lot ; cette réserve se rattache à la livraison suivante, pas à la
décision qu'on vient d'écrire.

Quatre règles du contrat ne sont pas exercées par ces six cas : le `204` d'une
annulation nominale, et la libération de la plage qu'elle produit ; le `404`
d'absence, sur un `GET /reservations/{id}` ou un `GET /salles/{id}/reservations`
d'identifiant inconnu ; le recouvrement partiel de deux plages, aucun cas ne posant
deux réservations qui se chevauchent sans être identiques ; et l'annulation
tardive, la remarque du testeur la touchant sans figurer au cahier. Une campagne
qui les omet le dit, et la suivante les ajoute.

Reste la remarque la plus utile : R-06 a un critère, celui que l'équipe s'est
donné, mais aucun critère accepté par le commanditaire, le français d'un message
n'étant pas au contrat. Le bon geste n'est pas de le classer une fois de plus en
réserve, c'est de faire accepter le critère, faute de quoi la réserve reviendra à
chaque campagne.

</details>

---

[← Chapitre précédent](09-couverture.md) · [Sommaire](Readme.md) · [Chapitre suivant →](11-organiser-fiabiliser-suite.md)
