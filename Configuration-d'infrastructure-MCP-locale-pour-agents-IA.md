
## Contexte et motivation
L'écosystème des agents IA évolue rapidement avec plusieurs types d'agents (Local, Background, Cloud) et les fournisseurs déploient leurs protocoles MCP à des rythmes différents. Ce wiki documente une approche d'infrastructure locale standardisée pour maintenir le contrôle sur les processus et préparer les audits de sécurité futurs.

**Pourquoi cette approche** : Exploration proactive d'une technologie émergente avec une base solide, plutôt qu'attendre la stabilisation. Approche itérative - construire la fondation maintenant, ajouter les fonctionnalités au besoin.

### Objectifs

* **Centralisation** : Configuration et gestion unifiées de tous les agents
* **Contrôle des coûts** : Réduction du gaspillage de tokens via segmentation des clients LLM
* **Sécurité** : Structure de base pour une technologie naissante, prête pour audits futurs
* **Données locales** : Base de données propriétaire pour contextes et traces
* **Flexibilité** : Fondation extensible sans limiter les implémentations futures
* **Auditabilité** : Système d'observation et gestion commune des agents

### Architecture proposée
```
Claude (Host)
    └── Clients LLM segmentés
        └── Appels pipeline → MCP Gateway (Docker Toolkit)
            └── Containers locaux → MCP Servers contextualisés
```

### Composantes

* MCP Host : Claude comme application agent principale
* MCP Clients : Segmentés pour optimiser consommation tokens
* MCP Gateway : Docker Toolkit comme couche de routage sécurisée
* MCP Servers : Contextualisés dans containers Docker locaux

## Risques identifiés
### ⚠️ Compromis sécurité vs autonomie
La puissance des agents IA nécessite des accès étendus, créant des risques d'infiltration de données. Cette infrastructure vise à encadrer ces risques tout en permettant l'exploration des capacités.

### ⚠️ Machines locales = mini-serveurs critiques
Le retour du traitement de données en local transforme chaque poste de travail en serveur contextualisé au prompteur, augmentant considérablement la valeur et la fragilité des endpoints individuels.

## Objectif du wiki
Ce wiki documente mon installation actuelle pour :

* Tracer ma configuration personnelle (référence future)
* Offrir une base d'inspiration aux collègues
* Partager découvertes et configurations sans prétention pédagogique

Si ça aide d'autres personnes en cours de route, tant mieux !

# Ressources
## Documentation MCP
* [MCP Agents/Servers locaux](https://modelcontextprotocol.io/docs/develop/connect-local-servers)
* [Connexions MCP directes](https://dev.to/debmckinney/how-to-build-production-ai-agents-with-an-mcp-gateway-2b82)

## Docker MCP Toolkit
* [MCP Gateway](https://docs.docker.com/ai/mcp-catalog-and-toolkit/mcp-gateway/)
* [Article Docker Blog](https://www.docker.com/blog/docker-mcp-gateway-secure-infrastructure-for-agentic-ai/)
* [Toolkit complet](https://docs.docker.com/ai/mcp-catalog-and-toolkit/toolkit/)

## Intégrations
* [MCP dans VSCode](https://code.visualstudio.com/docs/copilot/customization/mcp-servers)

## Claude as a Host
* [How to add MCP Servers to Claude Desktop with Docker MCP Toolkit](https://www.docker.com/blog/connect-mcp-servers-to-claude-desktop-with-mcp-toolkit/)
* [Best Practices for Claude Code](https://code.claude.com/docs/en/best-practices)


## Contexte et motivation
L'écosystème des agents IA évolue rapidement avec plusieurs types d'agents (Local, Background, Cloud) et les fournisseurs déploient leurs protocoles MCP à des rythmes différents. Ce wiki documente une approche d'infrastructure locale standardisée pour maintenir le contrôle sur les processus et préparer les audits de sécurité futurs.

**Pourquoi cette approche** : Exploration proactive d'une technologie émergente avec une base solide, plutôt qu'attendre la stabilisation. Approche itérative - construire la fondation maintenant, ajouter les fonctionnalités au besoin.

### Objectifs

* **Centralisation** : Configuration et gestion unifiées de tous les agents
* **Contrôle des coûts** : Réduction du gaspillage de tokens via segmentation des clients LLM
* **Sécurité** : Structure de base pour une technologie naissante, prête pour audits futurs
* **Données locales** : Base de données propriétaire pour contextes et traces
* **Flexibilité** : Fondation extensible sans limiter les implémentations futures
* **Auditabilité** : Système d'observation et gestion commune des agents

### Architecture proposée
```
Claude (Host)
    └── Clients LLM segmentés
        └── Appels pipeline → MCP Gateway (Docker Toolkit)
            └── Containers locaux → MCP Servers contextualisés
```

### Composantes

* MCP Host : Claude comme application agent principale
* MCP Clients : Segmentés pour optimiser consommation tokens
* MCP Gateway : Docker Toolkit comme couche de routage sécurisée
* MCP Servers : Contextualisés dans containers Docker locaux

## Risques identifiés
### ⚠️ Compromis sécurité vs autonomie
La puissance des agents IA nécessite des accès étendus, créant des risques d'infiltration de données. Cette infrastructure vise à encadrer ces risques tout en permettant l'exploration des capacités.

### ⚠️ Machines locales = mini-serveurs critiques
Le retour du traitement de données en local transforme chaque poste de travail en serveur contextualisé au prompteur, augmentant considérablement la valeur et la fragilité des endpoints individuels.

## Objectif du wiki
Ce wiki documente mon installation actuelle pour :

* Tracer ma configuration personnelle (référence future)
* Offrir une base d'inspiration aux collègues
* Partager découvertes et configurations sans prétention pédagogique

Si ça aide d'autres personnes en cours de route, tant mieux !

# Ressources
## Documentation MCP
* [MCP Agents/Servers locaux](https://modelcontextprotocol.io/docs/develop/connect-local-servers)
* [Connexions MCP directes](https://dev.to/debmckinney/how-to-build-production-ai-agents-with-an-mcp-gateway-2b82)

## Docker MCP Toolkit
* [MCP Gateway](https://docs.docker.com/ai/mcp-catalog-and-toolkit/mcp-gateway/)
* [Article Docker Blog](https://www.docker.com/blog/docker-mcp-gateway-secure-infrastructure-for-agentic-ai/)
* [Toolkit complet](https://docs.docker.com/ai/mcp-catalog-and-toolkit/toolkit/)

## Intégrations
* [MCP dans VSCode](https://code.visualstudio.com/docs/copilot/customization/mcp-servers)

## Claude as a Host
* [How to add MCP Servers to Claude Desktop with Docker MCP Toolkit](https://www.docker.com/blog/connect-mcp-servers-to-claude-desktop-with-mcp-toolkit/)
* [Best Practices for Claude Code](https://code.claude.com/docs/en/best-practices)

## Cost Management Strategy
### Task management Logic
* /clear /rename /resume
* /compact Sent instructions (TBD)
* choose models for the right tasks
* Run multiple agents at the same time and communicate them between for better efficiency. Let a master agent the authorization to orchestrate opening and closing of choosen task agent and servers.
* Let the master agent learn from the experience how to be cost effective and efficient.
* The master agent ask feedback and notes from workers agent, and handles the database
* Pass CLI tools before MCP (Note : How to secure them in that context ?)