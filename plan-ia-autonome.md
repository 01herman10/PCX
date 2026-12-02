# Plan proposé : brancher PCX sur le Worker ia-autonome

> **Statut : proposition, en attente de validation.** Le Worker n'est pas modifié tant que ce plan n'est pas validé, étape par étape. Aucune clé secrète n'est touchée, aucune dépense n'est faite sans accord (budget total : 30 €).

## Ce que fait le Worker aujourd'hui

Une tâche planifiée lit les produits et les ventes Chariow, demande à l'IA (Llama 3.3 sur Workers AI) un rapport, une nouvelle fiche produit et un script TikTok, génère une image de couverture (FLUX), puis envoie le tout sur Telegram. Le robot Telegram répond aux messages du patron. Les ventes arrivent par le « Pulse » de Chariow. La mémoire tient dans un carnet KV.

## Les étapes, dans l'ordre

| # | Étape | Outils PCX | Coût | Ce qu'il faudra faire de ton côté |
|---|---|---|---|---|
| 0 | **Sécuriser les adresses d'administration du Worker** (priorité, détails donnés en privé) | Hono | 0 € | Choisir une clé d'accès et la ranger toi-même dans les secrets Cloudflare |
| 1 | Mettre le code du Worker dans un dépôt GitHub (privé conseillé), avec tests et mise en ligne automatique | Wrangler | 0 € | Créer le dépôt ou valider sa création |
| 2 | Robot Telegram avec vraies commandes (/rapport, /produit, /image, /script, /ventes) et boutons « Valider » / « Refaire » | grammY | 0 € | Rien (le branchement Telegram actuel est gardé) |
| 3 | Couvertures prêtes à publier : titre, prix et « Commande ici 👉 » écrits automatiquement sur l'image | Satori + resvg-wasm | 0 € | Choisir les couleurs et la police |
| 4 | Fiches produits fiables : réponses structurées et vérifiées au lieu de chercher « TITRE » dans le texte | AI SDK + workers-ai-provider | 0 € | Rien |
| 5 | Une équipe d'agents qui garde sa mémoire : Directeur, Adjoint, Marketing, Création, Service client ; journal des ventes complet en base | Cloudflare Agents SDK, Drizzle + D1 | 0 € (offre gratuite) | Valider le rôle de chaque agent |
| 6 | *(optionnel)* Vidéos TikTok fabriquées à partir du script | MoneyPrinterTurbo sur ton ordinateur, ou Remotion | 0 € sur ton PC | Installer l'outil sur ton PC (accompagné pas à pas) |
| 7 | *(optionnel)* Publications programmées sur TikTok et les autres réseaux | Postiz | ~5 €/mois de serveur | Créer les applications développeur TikTok/Meta et attendre leur validation |
| 8 | *(optionnel)* Service client sur WhatsApp, par l'API officielle | WhatsApp Business Cloud API | Selon les messages envoyés | Compte WhatsApp Business vérifié chez Meta |

## Garde-fous gardés à chaque étape

- L'IA ne publie et ne promet rien sans les règles actuelles : honnêteté, pas de prix inventé, budget de 30 € au maximum.
- Toute action qui coûte de l'argent ou publie au nom de la boutique passe d'abord par une validation sur Telegram.
- Chaque outil est relu (code de la version installée, empreinte, scripts d'installation) au moment de l'installer, selon [securite.md](securite.md).
- Les clés (Chariow, Telegram, WhatsApp…) restent dans les secrets Cloudflare, jamais dans le code ni dans ce dépôt.
