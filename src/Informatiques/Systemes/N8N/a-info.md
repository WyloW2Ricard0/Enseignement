---
# Variable
showMiniToc: true
effectiveDate: false
image: ""

# Content pour faciliter la recherche
title:
intro: 
type: cours
topics:

# Information
author: RICHARD Wilfried
featuredLinks:
  - aval:
  - amont:
  - ofi: https://docs.n8n.io/
changelog:
  - 2026-12-26-11: Création du fichier
  - 2026-12-26-18: Ajout de "A2. Prêt à commencer ?"
---
# A. Choisissez comment utiliser n8n
 
N8N est un outil d’automatisation des flux de travail sous licence Fair-Code qui combine des fonctionnalités d’IA avec l’automatisation des processus métier.

## A1. Choisir

Décidez si n8n gère l’infrastructure ou si vous le faites.
Dans chaque option, choisissez le niveau qui offre les fonctionnalités et les limites dont vous avez besoin.
- n8n Cloud (entièrement géré)
  - Ne pas avoir d’expertise technique
  - Ne voulez pas gérer l’infrastructure
- Self-hosted (déploiement sur votre propre infrastructure).
  - Besoin d’un contrôle total sur le déploiement
  - Je veux faire tourner n8n gratuitement

## A2. Prêt à commencer ?

- [Commencez avec n8n Cloud](https://n8n.io/cloud/) — inscrivez-vous pour un accès instantané, puis choisissez un forfait
- [Commencez avec l’auto-hébergement](https://docs.n8n.io/deploy/host-n8n) — guides d’installation et de déploiement, puis choisissez un plan ou une édition

1. Install and configure n8n ; Commencez par préparer une instance
2. Flux de travail Publier ; construisez et publiez un flux
   - [Construisez votre premier flux de travail](https://docs.n8n.io/build-your-first-workflow)
   - [Comprendre les flux de travail](https://docs.n8n.io/build/understand-workflows)
3. Mettre en place la gouvernance, les rôles et la propriété ; À mesure que l’adoption augmente, définissez comment les équipes accèdent
4. Confirmer la valeur commerciale ; Mesurez la valeur que vos flux de travail créent, puis partagez
   - Suivez le [temps économisé par chaque workflow n8n](https://docs.n8n.io/administer/observe-and-log/track-usage-with-insights#setting-the-time-saved-by-a-workflow) afin qu’Insights affiche les heures économisées au fil du temps.
   - Utilisez le [nœud Temps économisé](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.timesaved) pour enregistrer dynamiquement les économies lorsqu’elles varient selon l’exécution.
6. Étendre et entraîner ;
   - [n8n Academy](https://learn.n8n.io/) propose des cours interactifs, des exercices pratiques et des quiz.
   - [YouTube n8n](https://www.youtube.com/c/n8n-io) partage des tutoriels de produits, des exemples de workflows et des webinaires.
   - [documentation N8N](https://docs.n8n.io/) explique les fonctionnalités et la configuration N8N.
   - [forum communautaire N8N](https://community.n8n.io/?tl=fr) vous met en relation avec d’autres utilisateurs N8N et l’équipe N8N.

## A3. Fonction payante

Une fois que vous avez choisi une option de déploiement, choisissez un plan ou une édition.
Certaines fonctionnalités nécessitent certains abonnements payants, notamment :
- Variables personnalisées
- Environnements
- Secrets externes
- Stockage externe pour les données binaires
- Flux de logs (journalisation standard incluse)
- Mode multi-main (le mode file d’attente est inclus)
- Projets
- SSO (SAML, LDAP)
- Flux de travail et partage des identifiants
- Contrôle de version via Git

La disponibilité des fonctionnalités change au fil du temps et varie selon le plan et l’édition.
Pour ce que chaque plan et chaque édition inclut, la [page tarifaire](https://n8n.io/pricing/) est la source définitive.

Voir aussi [Comparer les forfaits et éditions](https://docs.n8n.io/deploy/host-n8n/community-edition-features) pour savoir en quoi les forfaits et éditions auto-hébergés diffèrent.

Pour savoir comment votre forfait, votre plateforme et votre version n8n déterminent l’accès,
et comment le statut de maturité (Aperçu, GA, obsolète ou supprimé) influence si vous pouvez vous fier à une fonctionnalité,
consultez [Comprendre la disponibilité des fonctionnalités](https://docs.n8n.io/administer/understand-feature-availability).
