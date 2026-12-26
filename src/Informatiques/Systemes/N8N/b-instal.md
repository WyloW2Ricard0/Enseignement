---
# Variable
showMiniToc: true
effectiveDate: false
image: ""

# Bontent pour faciliter la recherche
title:
intro: Planifiez, déployez et déployez n8n Enterprise à travers votre organisation.
type: tutoriel
topics:

# Information
author: RICHARD Wilfried
featuredLinks:
  - amont: ../a-info.md
  - aval:
  - ofi: https://docs.n8n.io/deploy/host-n8n
changelog:
  - 2026-12-26-11 : Création du fichier
---
# B. 🐳 Déployer n8n en local

**Objectif :**
instance n8n self-hosted, persistante, accessible exclusivement via localhost:5678, 
sans exposition WAN ni dépendance à n8n Cloud.

## B2. 🚀 Installation CLI

Installation officielle automatisée :
```sh
curl -fsSL https://get.n8n.io | sh
```

Le bootstrap provisionne automatiquement :
- compose.yml : définition des services.
- .env : configuration et secrets.
- Volume Docker : persistance des données.
- SQLite : DB embarquée.
- Services sandbox/Assistant : composants auxiliaires.


Nécessite Docker sous Linux ou macOS (ou WSL sous Windows). 
Consultez le [guide d’installation](https://docs.n8n.io/deploy/host-n8n/install-options/one-line-setup) en une ligne pour savoir ce qu’il fait,
ou [continuez à lire pour comparer chaque méthode d’installation](https://docs.n8n.io/deploy/host-n8n/install-options).


## B3. 🔒 Isolation réseau

**Politique :** 
bind loopback uniquement, aucun reverse proxy, tunnel ou port forwarding.

Vérifier également qu'aucun autre port n'est publié sur une interface publique.
Dans n8n/compose.yml, vérifier que le port du service n8n est publié ainsi :
```yml
ports:
  - "127.0.0.1:5678:5678"
```

## B4. 💾 Persistance et DB

SQLite suffit pour une instance standalone à faible concurrence.

- Workflows, credentials et historique : SQLite.
- Configuration et clé de chiffrement : volume persistant.
- Pas de PostgreSQL ni Redis requis.
- Ne jamais supprimer les volumes sans sauvegarde.
Pour HA, forte concurrence ou queue mode, voir :

- 📚 [Choisir la base de données](https://docs.n8n.io/deploy/host-n8n/configure-n8n/choose-n8ns-database)
- 📚 [Queue mode](https://docs.n8n.io/deploy/host-n8n/configure-n8n/scaling/enable-queue-mode) ; Activer le mode file d’attente
- 📚 [Contrôle de concurrence](https://docs.n8n.io/deploy/host-n8n/configure-n8n/scaling/control-concurrency)

## B5. 🛡️ Configuration et sécurité

Dans n8n/.env, conserver les secrets générés et la configuration du bootstrap.
Vérifier les paramètres utiles :
- TZ=Europe/Paris : timezone système.
- GENERIC_TIMEZONE=Europe/Paris : timezone des triggers planifiés.
- N8N_ENCRYPTION_KEY : clé de chiffrement des credentials, à préserver impérativement.

Ne pas régénérer la clé de chiffrement d'une instance existante sans procédure de migration.

- 📚 [Variables d'environnement](https://docs.n8n.io/deploy/host-n8n/configure-n8n/basic-configuration/use-environment-variables)
- 📚 [Exemple](https://docs.n8n.io/deploy/host-n8n/configure-n8n)

## B6. 🧠 IA locale

Dans n8n/compose.yml, sous services:, ajouter le service suivant, 
sans supprimer les services existants :
```yaml
  ollama:
    image: ollama/ollama:latest
    restart: unless-stopped
    volumes:
      - ollama_data:/root/.ollama
# ... Sous la section racine volumes:, ajouter 
  ollama_data: # Aucun port hôte nécessaire : communication via le réseau Compose interne.
```

Depuis le répertoire parent conservé le modèle dans le volume ollama_data :
```sh
docker compose -f ./n8n/compose.yml up -d ollama
docker compose -f ./n8n/compose.yml exec ollama ollama pull qwen3:4b
```

🔌 Ajouter Ollama Chat Model dans l'éditeur n8n (http://localhost:5678) :
- Base URL	http://ollama:11434
- API Key	Vide
- Model	qwen3:4b

## B7. 🩺 Vérification

```sh
# Status
docker compose -f ./n8n/compose.yml ps
# Upgrade
curl -fsSL https://get.n8n.io | sh -s -- --upgrade
# Démarrer
docker compose -f ./n8n/compose.yml up -d
# Vérifier le binding réseau :
docker compose -f ./n8n/compose.yml port n8n 5678
Résultat attendu : adresse loopback 127.0.0.1, port 5678.
# liveness HTTP
curl -fsS http://127.0.0.1:5678/healthz
# disponibilité DB et migrations
curl -fsS http://127.0.0.1:5678/healthz/readiness
# métriques au format Prometheus
curl -fsS http://127.0.0.1:5678/metrics
# Valider la connectivité
docker compose -f ./n8n/compose.yml exec ollama ollama list
docker compose -f ./n8n/compose.yml exec n8n node -e "fetch('http://ollama:11434/api/tags').then(r=>r.json()).then(console.log).catch(e=>{console.error(e);process.exit(1)})"
# Résultat attendu : JSON contenant qwen3
# Consulter les logs en cas d'erreur :
docker compose -f ./n8n/compose.yml logs --tail=100
```

- [monitoring](https://docs.n8n.io/deploy/host-n8n/keep-n8n-running/visualize-metrics-with-grafana)
- [Grafana](https://docs.n8n.io/deploy/host-n8n/keep-n8n-running/visualize-metrics-with-grafana)

🧑‍💻 Initialisation

1. Ouvrir : http://localhost:5678
2. Créer le compte propriétaire.
3. Accéder à l'éditeur.
4. Créer un workflow de validation : 
   - Manual Trigger
   - Edit Fields (Set) avec status = OK
5. Exécuter le workflow et vérifier la sortie JSON.
6. Arrêter : `docker compose -f ./n8n/compose.yml down`

## B8. 📚 Architecture avancée

Les intégrations SaaS, OAuth externes, webhooks entrants depuis Internet
nécessitent une configuration supplémentaire.
Ils ne sont pas requis pour utiliser les workflows locaux.

- 🐘 [PostgreSQL](https://docs.n8n.io/deploy/host-n8n/configure-n8n/choose-n8ns-database)
- ⚙️ [Task runners](https://docs.n8n.io/deploy/host-n8n/configure-n8n/set-up-task-runners)
- 🗄️ [Stockage externe](https://docs.n8n.io/deploy/host-n8n/configure-n8n/scaling/use-external-storage)
- 🏭 [Exigences de production](https://docs.n8n.io/deploy/host-n8n/install-options/production-requirements)
- 🔑 [Gestion des licences](https://docs.n8n.io/deploy/host-n8n/configure-n8n/manage-your-license)
