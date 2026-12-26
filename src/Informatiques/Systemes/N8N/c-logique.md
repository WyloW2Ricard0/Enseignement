---
showMiniToc: true
effectiveDate: false
image: ""
title: "n8n : architecture et logique des workflows"
intro: "Structure, cycle de vie, orchestration et contrôle des flux d'exécution n8n."
type: cours
topics:
  - n8n
  - Workflows
  - Flow Logic
  - Orchestration
author: RICHARD Wilfried
featuredLinks:
  - aval:
  - amont:
  - ofi: https://docs.n8n.io/build
changelog:
  - 2026-12-26-11 : Création du fichier
---

# C. ⚙️ Architecture et logique

**Objectif :** comprendre le modèle d'exécution, 
le cycle de vie et les mécanismes de contrôle de flux avant toute implémentation.

Un workflow n8n est un graphe orienté de nodes interconnectés.
Il orchestre des traitements, des événements et des échanges de données entre services.

## C1. 🧩 Comprendre les workflows

### C1a. 🏗️ Composants d'un workflow

- **Workflow** : unité d'orchestration contenant le graphe et sa configuration.
- **Node** : unité fonctionnelle réalisant un déclenchement, un traitement ou une intégration.
- **Trigger** : point d'entrée déclenchant une exécution.
- **Action** : opération réalisée sur les données ou un système.
- **Connection** : liaison entre les sorties et les entrées des nodes.
- **Item** : unité de données transitant entre nodes, généralement structurée en JSON.
- **Credentials** : références aux paramètres d'authentification chiffrés.
- **Parameters** : configuration statique ou dynamique d'un node.

Le graphe représente les dépendances d'exécution, 
pas nécessairement un pipeline strictement linéaire.

📚 [Workflow components](https://docs.n8n.io/build/understand-workflows)

### C1b. ▶️ Créer et exécuter

Un workflow possède deux principaux modes d'exécution :
- **Manual/Test** : déclenchement contrôlé, inspection des données et diagnostic.
- **Production** : exécution via triggers actifs sur une version publiée.

Les triggers peuvent être manuels, temporels, événementiels ou HTTP.

L'exécution traverse les nodes selon les connexions, les conditions 
et les règles de scheduling.

📚 [Create and run workflows](https://docs.n8n.io/build/understand-workflows)

### C1c. 💾 Sauvegarder et publier

Distinguer :
- **Save** : persistance des modifications.
- **Publish** : mise en production d'une version du workflow.
- **Unpublish** : retrait de la version publiée.
- **Version** : état identifiable d'une définition de workflow.

Une modification sauvegardée n'implique pas nécessairement une modification 
de la version exécutée en production.

📚 [Save and publish workflows](https://docs.n8n.io/build/understand-workflows)

### C1d. 🔐 Credentials

n8n chiffre les credentials au repos à l'aide de sa clé de chiffrement.

**Principe :** séparer la définition du workflow des secrets.
Un export JSON de workflow ne doit pas servir de coffre-fort à credentials.

📚 [Create and edit credentials](https://docs.n8n.io/build/understand-workflows)

### C1e. 🧠 Gateway credits

Les Gateway credits permettent d'utiliser certains services IA
pris en charge sans configurer directement leurs credentials.

Ils ne constituent pas un moteur d'inférence local.

Pour une architecture **n8n + Ollama offline**, utiliser les credentials Ollama 
et un LLM local, sans dépendance aux Gateway credits.

📚 [Use Gateway credits](https://docs.n8n.io/build/understand-workflows)

### C1f. 📊 Exécutions

Une **execution** est une instance d'exécution d'un workflow, distincte de sa définition.
Elle possède notamment :
- Un identifiant d'exécution.
- Un état : running, success, error ou waiting selon le contexte.
- Des timestamps et une durée.
- Des données d'entrée/sortie selon la configuration de sauvegarde.
- Des traces d'erreurs exploitables pour le debugging.

Les exécutions permettent l'analyse des défaillances, 
la reproductibilité des tests et le suivi opérationnel.

La politique de rétention doit maîtriser la croissance de la DB.

📚 [Understand executions](https://docs.n8n.io/build/understand-workflows)

### C1g. ⚡ Optimisation

- Filtrer avant les traitements coûteux.
- Éviter les nodes redondants.
- Minimiser les appels API et LLM.
- Préserver la cardinalité des items.
- Préférer les traitements multi-items natifs aux boucles inutiles.
- Factoriser les blocs réutilisables en sous-workflows.
- Éviter les cycles non bornés.
- Ne pas modifier les données épinglées en production par inadvertance.

## C2. 🔀 Logique des flux

### C2a. 🚦 Routage conditionnel

Le contrôle conditionnel détermine les branches parcourues par chaque item.
- **IF** : bifurcation booléenne true/false.
- **Switch** : routage multi-cas suivant des règles configurées.

Les conditions peuvent exploiter des champs, comparaisons, 
expressions et valeurs calculées.

Attention à la distinction entre branche non exécutée et branche produisant zéro item.

📚 [Split with conditionals](https://docs.n8n.io/build/flow-logic)

### C2b. 🔗 Fusion des données

Les branches peuvent être recombinées selon différentes sémantiques :
- **Append** : concaténation des flux.
- **Combine** : association des items selon position ou champs correspondants.
- **Compare Datasets** : identification des correspondances et différences.
- **Code** : transformation ou jointure personnalisée.

Le choix dépend de la cardinalité, des clés de correspondance et du résultat attendu.

Une fusion ne garantit pas automatiquement une synchronisation métier ni l'intégrité référentielle.

📚 [Merge data](https://docs.n8n.io/build/flow-logic)

### C2c. 🔁 Boucles et itérations

Deux mécanismes principaux :
- **Traitement natif multi-items** : de nombreux nodes traitent directement tous les items entrants.
- **Loop Over Items** : traitement par lots avec contrôle explicite de l'itération.

Les boucles conditionnelles peuvent être construites avec IF et des connexions de retour.
Risques à contrôler :

- Boucles infinies.
- Rate limiting API.
- Duplication d'effets de bord.
- Consommation CPU/RAM.
- Absence de condition d'arrêt.

Préférer le traitement natif multi-items lorsque le batching explicite n'apporte aucun bénéfice.

📚 [Loop](https://docs.n8n.io/build/flow-logic)

### C2d. ⏳ Attente et reprise

Le node **Wait** suspend une exécution puis permet sa reprise selon un événement 
ou une condition configurée.

Cas d'usage :
- Délai temporel.
- Date déterminée.
- Reprise via webhook.
- Validation asynchrone.

Une attente persistante diffère d'une temporisation bloquant inutilement un processus.

Vérifier les contraintes de timeout, de reprise et de rétention.

📚 [Wait](https://docs.n8n.io/build/flow-logic)

### C2e. 🧭 Ordre d'exécution

L'ordre d'exécution dépend :
- Des connexions du graphe.
- Des branches et de leurs conditions.
- De la version et des paramètres d'exécution du workflow.
- Des mécanismes de boucle et de fusion.

Ne pas supposer que deux branches indépendantes s'exécutent simultanément.

L'ordre graphique des nodes ne constitue pas à lui seul une garantie de scheduling.

📚 [Understand execution order](https://docs.n8n.io/build/flow-logic)

### C2f. 🧱 Sous-workflows et modularité

La décomposition permet de séparer les responsabilités :
- **Parent workflow** : orchestration globale.
- **Sub-workflow** : traitement réutilisable.
- **Execute Sub-workflow** : invocation d'un autre workflow.
- **Execute Sub-workflow Trigger** : point d'entrée du workflow appelé.

Avantages :
- Réutilisation.
- Encapsulation.
- Réduction de la complexité du graphe.
- Maintenance et tests ciblés.

Définir explicitement les contrats d'entrée/sortie et la propagation des erreurs.

📚 [Break workflows into smaller parts](https://docs.n8n.io/build/flow-logic)

### C2g. ♻️ Conversion en sous-workflow

n8n permet d'extraire une partie d'un graphe existant 
pour constituer un sous-workflow réutilisable.
Points à vérifier après conversion :

- Dépendances entre nodes.
- Données d'entrée et de sortie.
- Références aux credentials.
- Expressions dépendant du contexte.
- Comportement des erreurs.

La conversion structurelle ne garantit pas à elle seule l'équivalence fonctionnelle.

📚 [Convert to sub-workflows](https://docs.n8n.io/build/flow-logic)

### C2h. 🚨 Gestion des erreurs

Mécanismes :

- **Retry On Fail** : nouvelles tentatives selon la configuration du node.
- **On Error** : arrêt ou poursuite selon la politique définie.
- **Stop And Error** : génération volontaire d'un échec.
- **Error Trigger** : déclenchement d'un workflow de traitement d'erreurs.

Un workflow de gestion des erreurs peut centraliser :

- Journalisation.
- Alerting.
- Diagnostic.
- Remédiation.
- Corrélation des incidents.

Pour les opérations non idempotentes, les retries peuvent provoquer des doublons.
Prévoir une stratégie d'idempotence, de déduplication ou de compensation.

📚 [Handle errors gracefully](https://docs.n8n.io/build/flow-logic)

## C3. 🤖 Build and manage agents

📚 [Documentation officielle](https://docs.n8n.io/build/build-and-manage-agents)

### C3a. 🧠 Architecture agentique

Un **agent IA** est une unité autonome d'orchestration utilisant un LLM 
pour sélectionner dynamiquement des actions.

**Deux implémentations :**
- **Standalone Agent** : entité autonome gérée dans l'Agent Builder.
- **AI Agent node** : composant agentique intégré dans un workflow déterministe.

Privilégier un workflow classique lorsque la séquence d'opérations est prévisible.
Réserver l'agent aux décisions nécessitant un raisonnement dynamique.

### C3b. ⚙️ Configuration et cycle de vie

Dans `Project → Agents → Create Agent` :
1. Sélectionner le modèle et ses credentials.
2. Définir les instructions système.
3. Attacher les tools nécessaires.
4. Ajouter skills, knowledge, memory ou sub-agents si justifiés.
5. Tester via `Preview`.
6. Publier une version validée.

Publier les workflows utilisés comme tools avant de publier l'agent.

### C3c. 🔧 Tools, skills et sub-agents

| Mécanisme | Utiliser lorsque |
|---|---|
| Tool | Une action atomique est nécessaire |
| Workflow tool | Une procédure déterministe comporte plusieurs étapes |
| Skill | Des instructions métier sont réutilisées |
| Sub-agent | Une responsabilité exige un raisonnement spécialisé |
| MCP | Des outils externes sont exposés via un protocole standard |

**Principes d'optimisation :**
- Limiter le nombre de tools exposés.
- Définir des contrats I/O explicites.
- Utiliser des JSON Schema pour les tools personnalisés.
- Éviter les délégations récursives non bornées.
- Préférer un workflow déterministe à un raisonnement LLM inutile.
- Imposer une approbation aux actions sensibles.

### C3d. 🗂️ Knowledge et memory

- **Session memory** : contexte de la conversation courante, activé par défaut.
- **Episodic memory** : récupération de contexte intersessions, nécessitant actuellement des credentials OpenAI.
- **Knowledge base** : recherche documentaire dans les fichiers.
- **Collections** : corpus mutualisé entre agents.

Sur une instance self-hosted, les knowledge bases nécessitent un sandbox configuré 
et restent en Preview.

Pour un déploiement strictement offline, privilégier une architecture RAG locale 
avec embeddings et stockage vectoriel locaux 
lorsque les fonctionnalités natives dépendent d'un fournisseur distant.

## C3e. 🔒 Guardrails et approbations

**Contrôles :**
- Prompt injection / jailbreak.
- Détection PII et secrets.
- Allowlist d'URL.
- Restriction thématique.
- Budgets et limites d'utilisation.
- Human-in-the-loop (HITL).

**Réponses possibles :**
- `Block execution`
- `Redact the match`
- `Send to review`

Pour les tools à effets de bord, appliquer le principe du moindre privilège 
et une validation explicite avant mutation.

Les guardrails natifs sont en Preview : 
ne pas les considérer comme une frontière de sécurité suffisante à eux seuls.

📚 [Guardrails and approvals](https://docs.n8n.io/build/build-and-manage-agents/guardrails-and-approvals)

## C3f. 🌐 Channels et schedules

Les agents publiés peuvent être déclenchés par :
- Chat natif n8n.
- API Channel.
- Microsoft Teams, Slack, Telegram, WhatsApp ou Linear.
- Schedules.
- Workflows et intégrations compatibles.

**Architecture locale recommandée :**
Application locale → API Channel → Agent → Tools locaux → Ollama

Pour l'API Channel, préférer `Header Auth` ou `JWT Auth`, 
avec endpoint accessible uniquement sur loopback ou réseau privé.

Les canaux SaaS nécessitent une connectivité externe et sortent du périmètre offline.

📚 [API Channel](https://docs.n8n.io/build/build-and-manage-agents/api)

## C3g. 🐳 Self-hosted et IA locale

**Prérequis :**
- n8n compatible avec les Standalone Agents.
- Module Agents activé.
- Sandbox configuré pour les capacités qui l'exigent.
- Provider LLM compatible avec le runtime agentique choisi.
- Tools accessibles depuis le réseau Docker.

⚠️ Ne pas supposer que les credentials Ollama du node `Ollama Chat Model` 
configurent automatiquement le modèle d'un Standalone Agent.

Pour une installation **n8n + Ollama entièrement locale**, 
le node `AI Agent` dans un workflow reste une voie directe et adaptée, 
avec `Ollama Chat Model` et tools locaux.

📚 [Self-hosted Agents](https://docs.n8n.io/build/build-and-manage-agents#self-hosted) · [Configuration du sandbox](https://docs.n8n.io/deploy/host-n8n/configure-n8n/set-up-n8n-assistant)

## C3h. 💳 Gateway credits (C1e)

Les **Gateway credits** permettent d'utiliser certains modèles IA 
et services tiers via une passerelle gérée par n8n, 
sans credentials propres au fournisseur.

| Critère | Gateway credits | Ollama local |
|---|---|---|
| Disponibilité | n8n Cloud Starter/Pro | Self-hosted |
| Inférence | Fournisseur distant | Machine locale |
| Credentials fournisseur | Non requis | Connexion locale |
| Facturation | Crédits prépayés | Ressources matérielles |
| Offline | Non | Oui |
| Dépendance Cloud | Oui | Non pour l'inférence |

**Distinctions :**
- Gateway credits : appels des nodes compatibles dans les workflows.
- Assistant credits : consommation de n8n Assistant, comptabilisée séparément.
- Ollama : inférence locale, sans Gateway credits.

Les Gateway credits ne sont pas disponibles en self-hosted.
Ils sont donc **hors périmètre de notre architecture locale**.

📚 [Gateway credits](https://docs.n8n.io/deploy/use-n8n-cloud/gateway-credits) · [Use Gateway credits](https://docs.n8n.io/build/understand-workflows/use-gateway-credits)
