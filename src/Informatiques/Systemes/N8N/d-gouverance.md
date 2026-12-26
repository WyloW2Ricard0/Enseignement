---
# Variable
showMiniToc: true
effectiveDate: false
image: ""

# Content pour faciliter la recherche
title:
intro: Planifiez, déployez et déployez n8n Enterprise à travers votre organisation.
type: cours
topics:

# Information
author: RICHARD Wilfried
featuredLinks:
  - aval:
  - amont:
  - ofi: https://docs.n8n.io/enterprise-hub
changelog:
  - 2026-12-26-11 : Création du fichier
---
# D. Gouvernace

n8n Enterprise ajoute les fonctionnalités de sécurité,
de gouvernance et de mise à l’échelle dont les organisations ont besoin pour faire fonctionner n8n sur de nombreuses équipes.

Ces fonctionnalités vous aident à sécuriser, gouverner et faire évoluer le n8n dans toute votre organisation.
Le forfait Enterprise vous donne accès à ces forfaits, et certains sont également disponibles sur d’autres forfaits.

## D1. Gérer les utilisateurs

### D1a. Gestion des utilisateurs sur le cloud n8n

### D1b. Gestion des utilisateurs sur n8n hébergé

### D1c. Configurer SSO

[Connexion unique (SSO)](https://docs.n8n.io/administer/manage-users-and-access/verify-user-identity) ; Vérifier l’identité de l’utilisateur via SAML, OIDC ou LDAP.

### D1d. Définir les permissions et rôles (RBAC)

[Contrôle d’accès basé sur les rôles (RBAC)](https://docs.n8n.io/administer/manage-users-and-access/set-permissions-and-roles-rbac) ; [Contrôlez](https://docs.n8n.io/deploy/host-n8n/configure-n8n/security/manage-security-policies) ce que chaque utilisateur peut faire.

### D1e. Organiser le travail dans les projets

[Projets](https://docs.n8n.io/administer/manage-users-and-access/organize-work-in-projects) ; Regroupez les flux de travail et les identifiants par équipe.

## D2. Configurer le contrôle de versions et les environnements

[Contrôle de code source et environnements](https://docs.n8n.io/administer/use-source-control-and-environments) ; Utilisez Git pour versionner votre travail et le déplacer entre développement et production.

### D2a. Comprendre le contrôle de version

### D2b. Utiliser le contrôle de versions et les environnements

### D2c. Configurer le contrôle de version

### D2d. Travailler avec les environnements

### D2e. Déplacer le travail entre environnements

## D3. Surveiller et enregistrer

### D3a. Suivez l’utilisation avec Insights

[Perspectives](https://docs.n8n.io/administer/observe-and-log/track-usage-with-insights) ; Suivez la performance du flux de travail et le temps gagné sur l’ensemble de votre instance.

### D3b. Flux des journaux vers des systèmes externes

[Flux de logs](https://docs.n8n.io/administer/observe-and-log/stream-logs-to-external-systems) ; Envoyez des événements n8n à vos outils externes de [journalisation](https://docs.n8n.io/build/manage-workflows/view-change-history) et de surveillance.

## D4. Gérer la sécurité

### D4a. Gérer les politiques de sécurité

### D4b. Effectuer des audits de sécurité

### D4c. Rédiger les données d’exécution

[Mode multi-mains](https://docs.n8n.io/deploy/host-n8n/configure-n8n/scaling/enable-queue-mode#multi-main-setup) ; Exécutez plusieurs instances principales pour la haute disponibilité sur n8n auto-hébergé.

## D5. Gérer les identifiants

### D5a. Partagez les identifiants de manière sécurisée

### D5b. Utiliser des magasins secrets externes

[Secrets externes](https://docs.n8n.io/administer/manage-credentials/use-external-secret-stores) ; Gardez vos identifiants dans votre propre coffre secret plutôt que dans N8N.

### D5c. Réécritures d’identifiants (auto-hébergé uniquement)

- [Rédaction des données](https://docs.n8n.io/deploy/host-n8n/configure-n8n/security/redact-execution-data) ; Masquer les données d’exécution du flux de travail tout en conservant l’état d’exécution et les détails de timing.
