---
# Variable
showMiniToc: true
effectiveDate: false
image: ""

# Content pour faciliter la recherche
title: "Modèle intégré d'évaluation et de planification des tâches"
intro: "Formalisation multidimensionnelle du Criticité attendu, de l'efficience, de l'essentialité et de l'urgence, puis planification sous contrainte de capacité."
type: reflexion
topics:
  - productivité

# Information
author: RICHARD Wilfried
featuredLinks:
  - aval:
  - amont:
  - ofi: 
changelog:
  - 2026-12-27 : Création du fichier d'un projet 2025
  - 2026-12-30 : justifier de prendre PICK dans Eisenhower et non RICE
  - 2027-01-01 : Definition de la volumétrie d'une tache
---
# 🧭 A. Modèle intégré de priorisation

**Objectif :** unifier plusieurs méthodes de gestion des tâches dans un référentiel quantifiable,
tout en distinguant **évaluation**, **décision**, **ordonnancement** et **exécution**.

**Principe :** un score permet de comparer des tâches selon des hypothèses explicites ; 
il ne détermine pas, à lui seul, leur ordre d'exécution. 
Les dépendances, obligations et contraintes contextuelles restent déterminantes.

## A1. 🎯 Sélection et capacité quotidienne

### A1a. Pareto : concentration des effets

Le principe de Pareto suggère qu'une part minoritaire des causes peut produire une part majoritaire des effets (heuristique 80/20).
Il motive la recherche des tâches à forte contribution.

### A1b. Ivy Lee : concentration sur les priorités

La méthode d'Ivy Lee consiste à sélectionner des tâches quotidiennes d'un plus grand nombre.

La méthode constitue une **discipline de sélection** les tache en deux liste ;
5 a faire aujourd'hui le reste plus tard.

Elle fix un chiffre peut importe le nombre de tache,
contrairement au principe de Pareto.

### A1c. Règle 1-3-5 : faisabilité de la charge

Les 5 taches peuve etre trop longue a réaliser dans la journé,
adapter la sélection à la capacité réelle de la journée :
- **1** tâche volumineuse (2.5 heur),
- **3** tâches intermédiaires (50 min),
- **5** tâches courtes (30 min).

> Démonstration du volume :
>
> Ces 9 taches doivent être executer dans une journée de 8h ; $Duree_j$
>
> Comme une tache court peut etre plus importante q'une tache volumineuse,
> on pose que le temps est reparti uniformement ; $Duree_v=2.67h$
>
> Donc par quantité :
> - tâche volumineuse $~2.67h$
> - tâche intermédiaires $~0.89h=53'$
> - tâche courtes $~0.53h=32'$

⚠️ Il s'agit d'un **gabarit ajustable**.

### A1c. 🐸 Mangez la grenouille

Commencer, lorsque le contexte le permet, par une tâche difficile ou importante, 
tout ce qui suit semble plus facile.

## A2. 📐 Évaluation multidimensionnelle

Une bonne organisation ne consiste pas à exécuter le plus grand nombre de tâches, 
mais à réaliser les engagements pertinents dans les délais, 
avec les ressources disponibles et un résultat vérifiable.

Une tâche est **importante** lorsque quand celle-ci contribue à la réalisation de vos objectifs à court, moyen ou long terme. 
Plus une tâche vous permet d’avancer rapidement vers vos objectifs, plus elle est importante.

La sélection quotidienne nécessite alors une caractérisation préalable des tâches selon des critères distincts.

### A2a. PICK : Criticité et effort

"Toute action entraine une réaction" ; on s'attend à ce que cette reaction soit un Criticité potentiel
- on ne fait pas d'action qui nou desserve -
On peut y definire une échelle de 1 a 4.

Dans un contexte de ressources limitées, 
l'efficience renseigne sur la capacité d'une tâche à contribuer aux objectifs
sans compromettre les autres possibilités d'action.
Il est donc necessaire d'ajouter la dimension de l'effort pour pouvoir les sélectionner.

En représentant les idées en fonction de leur Criticité et de leur effort, 
le graphique PICK précise clairement :


Les tâches sont réparties en quatre catégories :
1. **Challenge** (gain élevé, effort élevé) : difficiles mais le vaut bien .
2. **Implement** (gain élevé, effort faible) : opportunité rapidement exploitable, faire maintenant.
3. **Possible** (gain faible, effort faible) : amélioration secondaire, idées a prendre en compte.
4. **Réexaminer** (gain faible, effort élevé) :  ne valent pas l’effort requis, action non pertinente.

```mermaid
quadrantChart
    x-axis "Effort fort" --> "Effort faible"
    y-axis "Criticité faible" --> "Criticité fort"
    quadrant-1 "2. Implement"
    quadrant-2 "1. Challenge"
    quadrant-3 "4. Réexaminer" 
    quadrant-4 "3. Possible"
```

### A2b. ⚖️ RICE : Criticité attendu et efficience

PICK identifie les deux dimensions à comparer, mais ne précise pas leur calcul. 
RICE en propose une formalisation quantitative, 
fondée sur l'estimation du Criticité attendu et sa pondération par l'effort.

$$RICE = Reach * Intensité * Confidence / Effort$$
- Reach (portée) : Étendue des éléments concernés par le résultat de la tâche.
- Intensité (impact) : Ampleur du changement attendu si la tâche est accomplie.
- Confidence (confiance) : fiabilité des estimations.
- Effort (effort) : Quantité positive de ressources mobilisées, selon une unité commune.

⚠️ Il faut ensuite fixer des échelles comparables.
Par exemple, Reach ne doit pas favoriser systématiquement concernant 100 personnes
au détriment d'une tâche personnelle essentielle.

> Démonstration du Criticité :
> 
> Le Criticité total est la somme des bénéfices individuels ;$G=\sum_{i=1}^{n}g_i$
>
> Si éléments sont concernés (R) bénéficie de la même intensité moyenne (I) ; $G=R*I$
>
> Le Criticité potentiel n'est pas nécessairement réalisé ; $E[G]=P(succes)*G(succes)+P(echec)×G(echec)$
>
> En supposant que : 
> - La probabilité de succès est C.
> - Un échec ne produit aucun Criticité (ni aucune perte).
> Alors : $E[G]=R×I×C$
> 
> Ainsi RICE est bien l'efficience de la tache ; $$

Pour obtenir un indice de Criticité normalisé entre 1 et 4 ; 1 représente la meilleure catégorie,
les trois variables Reach, Intensité et Confidence sont chacune bornées sur cette même échelle.
Leur agrégation par moyenne géométrique permet de conserver ces bornes :

$$G = \sqrt[3]{Reach * Impact * Confidence}$$

Cette normalisation garantit une évaluation homogène et monotone du Criticité attendu, facilitant la comparaison des tâches. 
Elle conserve la monotonie avec le RICE.

### A2c. ⏱️ Eisenhower : efficience et urgence

Le score RICE permet de quantifier l'efficience d'une tâche, mais ne tient pas compte de sa sensibilité temporelle.

On definit une tâche est urgente quand celle-ci doit être traitée le plus **rapidement** possible,
tout report de la tâche entraîne une conséquence négative.

Pour définir le degré d'urgence, quatre niveaux sont établis.
Sans durée estimée d'exécution car il est pris en compte dans l'effort,
calculé en soustrayant la durée estimée d'exécution du temps restant avant l'échéance.
1. Critique : cette semaine (J<5)
2. Majeur : dans quelques semaines (5<=J<30)
3. Mineur : dans quelques mois (30<=J<120)
4. Insuffisant : dans quelques trimestre (120<=J)

ℹ️ Une échéance dépassée donne `J < 0`, relève de la classe 1,
remotera tout en haut.
Pour une tache sans echeance, releve de la classe 4
*Ils ne constituent pas des mesures universelles de l'urgence.*

On peut ainsi ce placer facilement sur la matrice *Eisenhower*.

```mermaid
quadrantChart
    x-axis "Urgent fort" --> "Urgent faible"
    y-axis "PICK faible" --> "PICK fort"
    quadrant-1 "2. Planifier"
    quadrant-2 "1. Immédiat"
    quadrant-3 "3. Déléguer"
    quadrant-4 "4. Réévaluer"
```

> Choix de PICK et non RICE dans la matrice :
>
> Pour comparer RICE a PICK on a besoin de normaliser et boner RICE nommé RICE_b,
> tout en respectant
> - borner entre 1 et 4 , où 1 = efficience maximal et 4 = efficience minimal.
> - Meilleur cas $RICE_b=1$
> - Pire cas $RICE_b=4$;
>
> Or, dans notre notation, $Criticité_b\times Effort_b\in [1,4]^2$ ;
> - Criticité_b : indice de Criticité inversé, où 1 = Criticité maximal et 4 = Criticité minimal.
> - Effort_b : indice d'effort inversé, où 1 = effort maximal et 4 = effort minimal.
> 
> Pour calculer un indice où une valeur élevée représente systématiquement une situation défavorable, il faut réorienter l'effort.
> On recherche une transformation $f(Effort_b)$ ; $h(1)=4$ & $h(4)=1$
> Une transformation possible est l'inversion multiplicative ; $Effort_i=4/Effort_b$
> Elle respecte les deux bornes et inverse le sens de variation.
>
> La moyenne géométrique constitue une solution possible ; $M_g(a,b)=\sqrt{ab}$
> Elle présente trois propriétés :
> - Bornage : si $a\times b\in [1,4]^2$, alors $M_g(a,b)\in [1,4]$.
> - Monotonie : l'indice augmente lorsque l'une des variables augmente.
> - Symétrie : les deux variables ont la même influence multiplicative relative
> - Coherence : la formule ce raproche du RICE.
> 
> On obtient :
>
> $$RICE_b=2*\sqrt{Criticité_b / Effort_b}$$
> 
> Calculle du $RICE_b$
> |Criticité\Effort|1. Critique ⚫|2. Majeur 🔴|3. Mineur 🟡|4. Insuffisant 🟢|
> |-|-:|-:|-:|-:|
> |1. Critique ⚫   |2.0 🔴|1.4 ⚫|1.1 ⚫|1.0 ⚫|
> |2. Majeur 🔴     |2.8 🔴|2.0 🔴|1.6 ⚫|1.4 ⚫|
> |3. Mineur 🟡     |3.4 🟡|2.5 🔴|2.0 🔴|1.7 ⚫|
> |4. Insuffisant 🟢|4.0 🟢|2.8 🔴|2.3 🔴|2.0 🔴|
>
> On observe :
> - $RICE_b$ peut favoriser les tâches faciles ce qui va au contraire de [Mangez la grenouille 🐸](#a1c-mangez-la-grenouille) mais il ne faut pas non plus accumuler trop de tache facile ([OHIO](#a3c-ohio-only-handle-it-once)).
> - $RICE_b$ recouvre à 87% des 2 haute catégories, il vas donc sur évaluer l'importance des taches.
>
> **PICK est donc privilerger pour sa repartition uniforme.**

### A2d. 📋 Kanban : état d'exécution

Pour compléter cette évaluation par une dimension opérationnelle,
Kanban décrit le **flux opérationnel**,
en distinguant les différentes étapes du cycle de vie d’une tâche :

1. **Bloqué** : un prérequis empêche l'exécution.
2. **À faire** : la tâche est réalisable, mais non commencée.
3. **En cours** : l'exécution a débuté.
4. **À vérifier** : le livrable est produit, mais son acceptation reste à confirmer.
5. **Fait** : les critères de réalisation sont satisfaits.
6. **Abandonné** : l'exécution a été explicitement interrompue ou annulée.

Cette classification évite notamment de considérer une tâche comme achevée
alors que son résultat n'a pas encore été vérifié.

⚠️ Les états **Fait** et **Abandonné** conservent la traçabilité des décisions ;
On reste avec un max a 4.

 ### A2e. 🏗️ MoSCoW : ordonnancement des exigences du projet

MoSCoW permet une **hiérarchie d'engagements** d'un projet
selon leur criticité fonctionnelle et leur contribution au périmètre de livraison.

1. **Must have** : indispensables à la réalisation.
2. **Should have** : irréalisable sans les exigences precedant.
3. **Could have** : importantes, mais différables.
4. **Won't have** : facultative, selon les ressources disponibles.

✅ MoSCoW, détermine si une tâche est indispensable.
Cette classification évite de consacrer des ressources à des améliorations irréalisable ou facultatives.

⚠️ Une tâche *Won't have* ne doit pas être automatiquement planifiée.
Son exclusion doit être conservée pour assurer la traçabilité.

### A2f. 📊 Indice d'importance

Maintenant que les différentes dimensions d'évaluation sont formalisées,
leur agrégation permet de construire un **indice composite** d'importance.

<!-- $$Importance = \sqrt[7]{Reach * Impact * Confidence * Effort * Urgent * Kanban * MoSCoW}$$ -->
$$Importance = \sqrt[3]{Eisenhower * Kanban * MoSCoW}$$

⚠️ Elle nécessite encore une validation empirique
confrontant les scores calculés à des résultats observables indépendants.

❌ Cette approche présente toutefois une contrainte opérationnelle :
elle nécessite de renseigner au 3 a 7 dimensions par tâche,
ce qui augmente la charge de saisie et peut compromettre l'adoption du système.

*Cette formulation constitue un modèle conventionnel d'évaluation multidimensionnelle,
sans prétendre établir un ordre d'exécution absolu*

## A3. 🗓️ Planification et exécution

### A3a. Time blocking et chunking

Réserver des plages calendaires adaptées à la durée estimée,
aux dépendances et à la disponibilité.
Décomposer les travaux volumineux en unités exécutables,
sans empiéter systématiquement sur les autres créneaux.

### A3b. 🍅 Pomodoro

Alterner, à titre de cadence indicative,
**25 minutes de concentration** et **5 minutes de pause** ;
prévoir une pause plus longue après quatre cycles.
Ajuster la cadence aux contraintes de la tâche.

### A3c. OHIO : *Only Handle It Once*

Limiter les reprises inutiles et l'accumulation de microtâches.
Lorsqu'un élément est examiné, décider si possible de son traitementn.

---

La flexibilité est votre atout pour vous adapter aux impondérables.
Être flexible signifie savoir réévaluer les priorités en fonction des circonstances et ajuster votre plan d’action.

## Références et provenance

- Sean McBride, *RICE: Simple prioritization for product managers*, Intercom (2018) : https://www.intercom.com/blog/rice-simple-prioritization-for-product-managers
- Stephen R. Covey, *The 7 Habits of Highly Effective People* (1989) : formalisation populaire de la matrice urgence/importance.
- Brian Tracy, *Eat That Frog!* (2001) : approche « Mangez la grenouille ».
