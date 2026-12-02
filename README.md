# PCX — boîte à outils de l'IA autonome

PCX est la base de connaissances et d'outils de l'application **ia-autonome** (Worker Cloudflare) : un directeur IA, un adjoint et des services qui vendent des produits digitaux sur la boutique Chariow « Le Studio des Vendeurs », créent des fiches produits, des images et des scripts TikTok, et envoient des rapports sur Telegram. **Uniquement de façon honnête.**

Ce dépôt **ne copie aucun code** d'autres projets : il range des fiches (lien, licence, rôle, usage prévu, vérifications). Les outils s'installent ensuite comme dépendances propres, à une version fixée, au moment de les brancher.

Vérifications faites le **2 décembre 2026**. Les étoiles et les dates bougent : les revérifier avant chaque branchement.

## Comment c'est rangé

| Dossier | Contenu |
|---|---|
| [`categories/`](categories/) | Une fiche par catégorie, avec chaque outil retenu |
| [`catalogue.json`](catalogue.json) | Le même catalogue, lisible par un programme (le Worker peut le lire) |
| [`securite.md`](securite.md) | La règle de sécurité, ce qui a été vérifié, et ses limites |
| [`plan-ia-autonome.md`](plan-ia-autonome.md) | Le plan proposé pour brancher les outils sur le Worker (en attente de validation) |
| [`rejetes.md`](rejetes.md) | Les outils écartés, et pourquoi |

## Les outils retenus en un coup d'œil

✅ = utilisable tel quel dans le Worker · 🖥️ = demande un ordinateur ou un serveur à part · ⚠️ = condition à respecter (voir la fiche)

| Catégorie | Outil | Licence | Usage commercial | Pour ia-autonome |
|---|---|---|---|---|
| [Agents IA](categories/01-agents-ia.md) | [Cloudflare Agents SDK](https://github.com/cloudflare/agents) | MIT | Oui | ✅ Directeur, adjoint et services comme agents qui gardent leur mémoire |
| | [AI SDK (Vercel)](https://github.com/vercel/ai) | Apache-2.0 | Oui | ✅ Outils et réponses structurées avec Workers AI |
| | [Mastra](https://github.com/mastra-ai/mastra) | Apache-2.0 (hors dossiers `ee/`) | Oui ⚠️ | ✅ Alternative : agents, workflows, mémoire |
| | [LangGraph.js](https://github.com/langchain-ai/langgraphjs) | MIT | Oui | ✅ Orchestration en graphe |
| | [OpenAI Agents SDK (JS)](https://github.com/openai/openai-agents-js) | MIT | Oui | ⚠️ Passages de relais entre agents ; pensé pour l'API payante d'OpenAI |
| | [VoltAgent](https://github.com/VoltAgent/voltagent) | MIT | Oui | ✅ Agents avec suivi intégré |
| | [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk) | MIT → Apache-2.0 | Oui | ✅ Exposer Chariow et Telegram comme outils |
| | [CrewAI](https://github.com/crewAIInc/crewAI), [LangGraph](https://github.com/langchain-ai/langgraph), [Agno](https://github.com/agno-agi/agno) | MIT / MIT / Apache-2.0 | Oui | 🖥️ Python ; télémétrie à couper (CrewAI, Agno) |
| [Marketing et réseaux](categories/02-marketing-reseaux.md) | [Postiz](https://github.com/gitroomhq/postiz-app) | AGPL-3.0 | Oui ⚠️ | 🖥️ Programmer les publications TikTok, Facebook, Instagram… |
| | [Activepieces](https://github.com/activepieces/activepieces) | MIT (hors `ee/`) | Oui | 🖥️ Automatisations sans code |
| | [n8n](https://github.com/n8n-io/n8n) | Sustainable Use License | ⚠️ Usage interne seulement | 🖥️ Automatisations sans code |
| [Vidéo et images](categories/03-video-images.md) | [Satori](https://github.com/vercel/satori) | MPL-2.0 | Oui | ✅ Écrire le titre sur l'image de couverture, sans Canva |
| | [MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | MIT | Oui ⚠️ | 🖥️ Vidéo courte à partir du script TikTok |
| | [Remotion](https://github.com/remotion-dev/remotion) | Remotion License | ⚠️ Gratuit pour une personne seule ou ≤ 3 salariés | 🖥️ Vidéos fabriquées par du code |
| | [Motion Canvas](https://github.com/motion-canvas/motion-canvas) | MIT | Oui | 🖥️ Animations par du code |
| [Service client](categories/04-service-client.md) | [Chatwoot](https://github.com/chatwoot/chatwoot) | MIT (hors `enterprise/`) | Oui | 🖥️ Boîte de réception commune (WhatsApp, Telegram, site) |
| | [Typebot](https://github.com/baptisteArno/typebot.io) | FSL-1.1 → Apache-2.0 | ⚠️ Pas pour un produit concurrent | 🖥️ Parcours de questions-réponses |
| [Bots Telegram et WhatsApp](categories/05-bots-telegram-whatsapp.md) | [grammY](https://github.com/grammyjs/grammY) | MIT | Oui | ✅ Commandes et menus du robot Telegram |
| | [Telegraf](https://github.com/telegraf/telegraf) | MIT | Oui | ✅ Alternative à grammY |
| | WhatsApp Business Cloud API (Meta, officielle) | Conditions Meta | Oui | ✅ Seule voie WhatsApp retenue |
| [Cloudflare Workers](categories/06-cloudflare-workers.md) | [Hono](https://github.com/honojs/hono) | MIT | Oui | ✅ Ranger les adresses du Worker |
| | [Wrangler / workers-sdk](https://github.com/cloudflare/workers-sdk) | MIT ou Apache-2.0 | Oui | ✅ Mise en ligne, tests |
| | [Drizzle ORM](https://github.com/drizzle-team/drizzle-orm) | Apache-2.0 | Oui | ✅ Base D1 bien rangée (ventes, produits) |
| | [workers-oauth-provider](https://github.com/cloudflare/workers-oauth-provider) | MIT | Oui | ✅ Connexion sécurisée si le Worker devient un serveur MCP |
| | [mcp-server-cloudflare](https://github.com/cloudflare/mcp-server-cloudflare) | Apache-2.0 | Oui | ✅ Piloter Cloudflare depuis un assistant IA |

**Écartés** (détails dans [`rejetes.md`](rejetes.md)) : AutoGen (archivé), Baileys et whatsapp-web.js (WhatsApp non officiel : contraire aux conditions de WhatsApp, risque de blocage du numéro), workers-og (plus entretenu), ComfyUI (demande une carte graphique : hors budget pour l'instant).

## Budget

Les outils marqués ✅ fonctionnent dans l'offre gratuite de Cloudflare Workers (avec Workers AI et sa part gratuite quotidienne). Les outils 🖥️ demandent un ordinateur allumé ou un petit serveur (souvent 5 à 10 € par mois) : rien n'est installé ni payé sans accord. Budget total fixé : **30 €**.
