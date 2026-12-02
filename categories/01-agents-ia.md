# 1. Agents IA autonomes et orchestration de plusieurs agents

Objectif : passer d'un seul « directeur » à une vraie équipe (directeur, adjoint, services marketing, création, service client) qui se répartit le travail et garde sa mémoire.

### Cloudflare Agents SDK — priorité n° 1
- **Lien** : https://github.com/cloudflare/agents · **Licence** : MIT (usage commercial libre) · ★ 6 200 · mis à jour le 2 déc. 2026
- **Ce qu'il fait** : des agents qui tournent dans Cloudflare (Durable Objects), avec leur propre mémoire (base SQLite intégrée), des tâches planifiées, des appels d'outils et la communication entre agents.
- **Dans ia-autonome** : un agent par service (Directeur, Adjoint, Marketing, Création, Service client). Chacun garde son historique, au lieu des quelques textes stockés aujourd'hui dans le carnet KV. Les rapports quotidiens deviennent des tâches planifiées de l'agent Directeur.
- **Attention** : demande les Durable Objects (inclus dans l'offre gratuite Workers, avec stockage SQLite).

### AI SDK (Vercel)
- **Lien** : https://github.com/vercel/ai · **Licence** : Apache-2.0 · ★ 28 300 · mis à jour le 1er déc. 2026
- **Ce qu'il fait** : une seule façon d'appeler les modèles d'IA (dont Workers AI via `workers-ai-provider`), avec outils et **réponses structurées vérifiées** (schéma).
- **Dans ia-autonome** : obtenir la fiche produit sous forme de données sûres (titre, description, prix, étapes) au lieu de chercher « TITRE » dans le texte, et donner aux agents des outils (lire les ventes Chariow, envoyer sur Telegram).

### Mastra
- **Lien** : https://github.com/mastra-ai/mastra · **Licence** : Apache-2.0, sauf les dossiers `ee/` (licence entreprise, à ne pas utiliser) · ★ 29 900 · mis à jour le 2 déc. 2026
- **Ce qu'il fait** : cadre TypeScript complet : agents, workflows en étapes, mémoire, évaluations ; déploiement possible sur Cloudflare.
- **Dans ia-autonome** : alternative au Cloudflare Agents SDK si l'on veut des workflows visuels et des évaluations. Plus lourd.
- **Attention** : ne pas utiliser les modules `ee` ; couper la télémétrie de l'outil en ligne de commande si elle est proposée.

### LangGraph.js
- **Lien** : https://github.com/langchain-ai/langgraphjs · **Licence** : MIT · ★ 3 400 · mis à jour le 1er déc. 2026
- **Ce qu'il fait** : décrire le travail des agents comme un graphe (étapes, conditions, retours en arrière, validation humaine).
- **Dans ia-autonome** : utile si le parcours devient complexe (ex. « la fiche n'est publiée qu'après validation du patron sur Telegram »).

### OpenAI Agents SDK (JavaScript)
- **Lien** : https://github.com/openai/openai-agents-js · **Licence** : MIT · ★ 4 100 · mis à jour le 2 déc. 2026
- **Ce qu'il fait** : agents qui se passent le relais (« handoffs »), garde-fous, traces.
- **Attention** : pensé d'abord pour l'API d'OpenAI, **payante**. À garder comme référence ; Workers AI reste gratuit dans sa part quotidienne.

### VoltAgent
- **Lien** : https://github.com/VoltAgent/voltagent · **Licence** : MIT · ★ 11 000 · mis à jour le 6 nov. 2026
- **Ce qu'il fait** : cadre d'agents TypeScript avec un tableau de suivi intégré (ce que chaque agent a fait, combien ça a coûté).
- **Dans ia-autonome** : alternative si le suivi détaillé devient prioritaire.

### MCP TypeScript SDK (Model Context Protocol)
- **Lien** : https://github.com/modelcontextprotocol/typescript-sdk · **Licence** : MIT, en passage vers Apache-2.0 (les deux autorisent l'usage commercial) · ★ 13 900 · mis à jour le 30 nov. 2026
- **Ce qu'il fait** : la norme pour donner des outils à un assistant IA.
- **Dans ia-autonome** : transformer le Worker en serveur MCP (outils « ventes Chariow », « fiche du jour », « envoyer sur Telegram ») utilisable depuis Claude ou d'autres assistants. Avec [workers-oauth-provider](06-cloudflare-workers.md) pour la connexion.

### CrewAI, LangGraph (Python), Agno — en dehors du Worker
| Outil | Lien | Licence | ★ | Mise à jour | Attention |
|---|---|---|---|---|---|
| CrewAI | https://github.com/crewAIInc/crewAI | MIT | 61 400 | 1er déc. 2026 | Télémétrie anonyme par défaut : `OTEL_SDK_DISABLED=true` |
| LangGraph | https://github.com/langchain-ai/langgraph | MIT | 45 700 | 2 déc. 2026 | — |
| Agno | https://github.com/agno-agi/agno | Apache-2.0 | 43 400 | 1er déc. 2026 | Télémétrie par défaut : `AGNO_TELEMETRY=false` |

Ce sont des outils **Python** : ils ne tournent pas dans un Worker Cloudflare. À utiliser seulement sur un ordinateur ou un serveur (coût), par exemple pour des tâches longues de recherche de produits.
