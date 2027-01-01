---
# Variable
showMiniToc: true
effectiveDate: false
image: ""

# Content pour faciliter la recherche
title: "Organiser vos tâches sur Outlook"
intro: "Structurer ses projets, hiérarchiser ses tâches et planifier leur exécution pour gagner en rigueur."
type: process
topics:
  - productivité

# Information
author: RICHARD Wilfried
featuredLinks:
  - aval:
  - amont: src/Agilitys/tache-gestion.md
  - ofi:
changelog:
  - 2026-12-31 : Création du fichier
  - 2027-01-01 : Ajout de la nomenclature & Reformalisassions
---

# B. 🗓️ Planification Outlook

**Objectif :** appliquer plusieurs méthodes de productivité en un processus opérationnel de gestion des tâches, depuis leur création jusqu'à la vérification de leur réalisation.

**Public :** personne souhaitant organiser ses projets et ses tâches personnelles dans un environnement unique.

**Requis :** un compte Microsoft personnel utilisant Outlook et Microsoft To Do.

**Principe :** distinguer quatre opérations complémentaires :

- [B1. 📁 Structuration dans To Do](#b1-structuration-to-do) : identifier les projets, les tâches et les étapes.
- [B2. 🏷️ Classification des tâches](#b2-classification-des-taches) : caractériser les tâches selon leur nature, leur état, leur essentialité et leur efficience.
- [B3. ⭐ Planification quotidienne](#b3-planification-quotidienne) : sélectionner les tâches selon leur importance, leur urgence et la capacité disponible.
- [B4. 📝 Description et traçabilité](#b4-description-et-traçabilite) : réaliser, documenter et vérifier les résultats.

## B1. 📁 Structuration dans To Do

### B1a. Centralisation des tâches

Microsoft To Do constitue le référentiel principal des tâches.

Outlook permet de transformer un courrier électronique marqué d'un indicateur en tâche,
visible dans la liste intelligente *Courrier avec indicateur* mais pas ailleur.

✅ Elles pouront servir a lister les tache a reformuler

⚠️ Une date d'échéance ne constitue pas une réservation de temps dans le calendrier.
Elle indique quand une tâche doit être terminée, 
mais pas nécessairement quand elle doit être exécutée.

Le processus retenu est :

**Courrier → To Do → Exécution → Vérification**

### B1b. Hiérarchie des éléments

Microsoft propose trois niveaux :
1. **Liste** : conteneur logique regroupant les tâches d'un projet ou d'un domaine d'activité.
2. **Tâche** : résultat identifiable, vérifiable et susceptible d'être planifié.
3. **Étape** : action élémentaire à la réalisation d'une tâche.

⚠️ Toute action nécessitant une échéance, un rappel,
un créneau ou un suivi indépendant doit être constituée en tâche autonome.

Cette distinction garantit la granularité à la planification et au contrôle d'exécution.

### B1c. Nomenclature des tâches et des étapes

Une nomenclature homogène facilite l'identification, 
la recherche et l'interprétation des éléments.

ℹ️ Le titre indique ce qui doit être fait, 
tandis que la description précise pourquoi, 
comment et selon quels critères le résultat sera validé.

```txt
- 📁 Liste : "rapport2026"
  - 📌 Tâche : rapport2026_finance_analyse 
    - Extraire les données comptables
    - Calculer les indicateurs financiers
    - Vérifier la cohérence des résultats
  - 📌 Tâche : rapport2026_final_présenter
    - Préparer les supports
    - Répéter la présentation
```

## B2. 🏷️ Classification des tâches

ℹ️ Les taches sont grouper par liste mais elle peuvent etre afficher par categorie

La classification repose sur quatre dimensions indépendantes et répond à une finalité distincte :
- [B2a. 🛠️ Action](b2a-Action-nature-du-travail) : quelle est la nature du travail ? pour pouvoir les regrouper
- [B2b. 📋 Kanban](b2b-Kanban-état-d-exécution) : où en est son exécution ? et ainsi assurer le suivi
- [B2c. 🏗️ MoSCoW](b2c-MoSCoW-essentialite-du-projet) : a quelle phase projet l'executer ? si elle est essentiel a la suite 
- [B2d. ⚖️ PICK](b2d-PICK-efficience-attendue) : quelle est son efficience attendue ?

### B2a. 🛠️ Action : nature du travail

**Initialisation :** création de la tâche.

**Finalité :** caractériser les modalités d'intervention et faciliter le regroupement des travaux homogènes.

1. **Correction** : modification destinée à résoudre une erreur ou une anomalie.
2. **Contenu** : création, développement ou amélioration d'un livrable.
3. **Mise à jour** : actualisation d'informations ou d'éléments existants à la suite d'un changement.
4. **Présentation** : préparation, structuration ou réalisation d'une présentation.
5. **Recherche** : collecte, vérification ou analyse d'informations nécessaires à une décision ou à une réalisation.

> Une tâche de recherche ne mobilise pas nécessairement les mêmes ressources
> qu'une tâche de correction ou de présentation.

### B2b. 📋 Kanban : état d'exécution

**Actualisation  :** maintenance régulière.

**Finalité :** assurer la traçabilité du cycle de vie et identifier les interruptions du flux opérationnel.

1. **Bloqué** : un prérequis empêche temporairement son exécution.
2. **À faire** : la tâche est réalisable, mais non commencée.
3. **En cours** : l'exécution a débuté.
4. **À vérifier** : le livrable est produit, mais sa conformité reste à confirmer.
5. **Fait** : le résultat attendu et les critères de validation sont satisfaits.
6. **Abandonné** : l'exécution a été explicitement interrompue ou annulée.

### B2c. 🏗️ MoSCoW : essentialité du projet

**Initialisation :** création de la tâche.

**Finalité :** hiérarchiser selon leur nécessité pour le livrable.

1. **Must have** : indispensables à la réalisation.
2. **Should have** : irrealisable sans les exigences precedant.
3. **Could have** : importantes, mais différables.
4. **Won't have** : facultative, selon les ressources disponibles.

ℹ️ L'essentialité dépend du périmètre et de la phase du projet. 

### B2d. ⚖️ PICK : efficience attendue

**Initialisation :** création de la tâche.

**Finalité :** qualifier les arbitrages entre contribution attendue et consommation de ressources.

Les tâches sont réparties en quatre catégories :
1. **Challenge** : gain élevé, effort élevé.
2. **Implement** : gain élevé, effort faible.
3. **Possible** : gain faible, effort faible.
4. **Réexaminer** : gain faible, effort élevé.

⚠️ L'efficience ne constitue pas une mesure de l'essentialité. 
Une tâche *Challenge* peut rester obligatoire au regard des exigences MoSCoW.

### B2e. ⚠️ Charge de classification

Le référentiel comprend :
- 5 catégories Action ;
- 6 états Kanban ;
- 4 catégories MoSCoW ;
- 4 catégories PICK.

Soit *19 valeurs réparties entre quatre dimensions*.
Cette richesse améliore la caractérisation des tâches,
mais augmente la charge de saisie et de maintenance.

Pour limiter cette contrainte :
1. Renseigner _Action_, _MoSCoW_ et _PICK_ lors de la création.
3. Actualiser _Kanban_ uniquement lors des changements d'état.
4. Réévaluer _MoSCoW_ **si** le périmètre du projet évolue.
5. Réévaluer _PICK_ **si** les estimations de gain ou d'effort changent.

> Le classement doit faciliter l'exécution,
> et non devenir une activité plus coûteuse que le travail à réaliser.

⚠️ le problemme reste que dans Microsoft To Do il faut ouvrire la tache pour les voir.

## B3. ⭐ Planification quotidienne

### B3a. Importance

L'indicateur *Important* de To Do, nous permetra de **centraliser** les tâches nécessitant une attention prioritaire.

Une tâche est candidate au marquage *Important* lorsque :
1. Son niveau MoSCoW correspond à la phase actuelle du projet.
2. Sa classification PICK est *Challenge* ou *Implement*.
<!--3. Son échéance se situe dans les 30 prochains jours.<!--retirer pour ne pas a le changer tous les 4 matin-->

*Cette règle constitue une aide à la décision, et non une obligation automatique.*

### B3c. 🎯 Dimensionnement quotidien

Pour limiter la surcharge quotidienne, La règle 1-3-5 est adaptée :
- **1** tâche volumineuse (2.5 heur),
- **3** tâches intermédiaires (50 min),
- **5** tâches courtes (30 min).

ℹ️ Si une tâches est plus volumineuses,
il convient d'examiner sa décomposition.

> L'objectif n'est pas de multiplier artificiellement les tâches,
> mais de rendre leur exécution mesurable et planifiable.

### B3d. 📅 Ma journée : sélection sous contrainte de capacité

chaque nuit, La liste *Ma journée* est réinitialisée pour regroupe les tâches avec une *date d'echeance* a aujourd'hui.
Donc on va se servir, de *date d'echeance* de **Date réserver prévisionnel**.

Planification précisément sur un horizon maximal de sept jours,
audelà mettre des date generique pour penser a le planifier ;
1. debut de semaine
2. debut du mois
3. debut de trimetre
4. debut d'année

**Finalité :** anticiper les engagements tout en limitant le temps consacré à la replanification.
limiter la procrastination en bloquant les créneaux de demain.
*Cette planification doit toutefois rester adaptable.*

> Une fois la semaine organisée,
> la revue quotidienne porte principalement sur les changements
> et sur le nouveau jour entrant dans l'horizon de planification.
> *Il n'est donc pas nécessaire de reconstruire toute la semaine chaque matin.*

La sélection doit tenir compte :
1. De la date d'échéance réel.
2. De l'*Importance*.
4. De la durée estimée.
5. De la disponibilité.

ℹ️ Une tâche peut être importante sans devoir être exécutée aujourd'hui.

❌ La planification ne doit pas devenir rigide.

### B3e. Créneaux calendaires

Outlook permet de faire glisser une tâche depuis le volet To Do vers le calendrier afin de créer un événement.
(methode optionel)

ℹ️ Le calendrier représente les créneaux réservés, tandis que To Do conserve les informations de référence.

⚠️ toute modification ultérieure dans To Do ne sera pas reproduite dans l'événement créé.

## B4. 📝 Description et traçabilité

La description constitue le support de spécification avant, pendant et après l'exécution.

Elle répond à trois objectifs :
1. **Préparer** : comprendre ce qui doit être réalisé.
2. **Exécuter** : retrouver les contraintes et les ressources.
3. **Transmettre** : conserver les résultats et les décisions.

Les informations sont ensuite organisées en :
1. La **première ligne** doit synthétiser l'action sans intitulé de rubrique afin de rester lisible dans les aperçus.
2. **📝 ATTENDU** : résultat à produire.
3. **📋 CONTEXTE** : raison d'existence de la tâche.
4. **📌 CONTRAINTES** : conditions à respecter.
5. **🔗 RESSOURCES** : documents, outils et liens nécessaires.
6. **⏱️ TEMPS** : échéance & temps estimé et réellement consacré ; [Date échéance réel] & [Durée estimée].
7. **🔍 VALIDATION** : critères permettant de confirmer la conformité.
8. **✅ RÉSULTAT** : informations produites et décisions prises ;
   - [Date] & [Durée] : [Modification]
   - [Date] & [Durée] : [Modification]

## B5. 🔄 Planification et suivi de l'exécution

### B5b. 🌅 Début de journée

La revue matinale consiste à confirmer la faisabilité du programme.
1. verifier [le Dimensionnement quotidien 🎯](#b3c-Dimensionnement-quotidien) des *Dates réserver prévisionnel proches* (7 jours).
2. [sélection sous contrainte de capacité 📅](#b3d-Ma-journée-sélection-sous-contrainte-de-capacité) du le nouveau jour entrant.
3. Visualiser les taches de *Ma journé*.

### B5c. ▶️ Pendant la journée

L'exécution suit les créneaux réservés, 
sous réserve des urgences et des imprévus.
1. Réaliser les tâches prévues.
2. Actualiser la [Description et traçabilité 📝](#b4-Description-et-traçabilité).
3. Réévaluer [Kanban 📋](#b2b-Kanban-état-d-exécution).
4. Cocher les *étapes* internes terminées.

⚠️ Signaler les blocages et les conséquences sur les échéances.

### B5d. 🌙 Fin de journée

La revue de fin de journée permet de clôturer les travaux réalisés et de préparer la continuité.
1. Vérifier les tâches terminées.
2. Reprogrammer les tâches non terminer et prévenir l'accumulation.
3. Visualiser les priorités du lendemain.

## 📚 Références

Microsoft Support, Utilisation de Microsoft To Do avec les messages avec indicateur dans Outlook.
Microsoft Support, Gérer les tâches avec To Do dans Outlook.
Microsoft Support, Ajouter des étapes, une importance, des notes, des balises et des catégories à vos tâches.
Microsoft Support, Faire glisser une tâche vers votre calendrier avec To Do dans Outlook.
Microsoft Support, Ma journée et suggestions.

ℹ️ Les classifications, seuils d'urgence, 
règles de sélection et durées proposés constituent des conventions d'organisation.
Leur efficacité doit être évaluée à partir de leur utilisation réelle.
