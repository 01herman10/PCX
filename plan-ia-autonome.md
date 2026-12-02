# Plan proposé : brancher PCX sur le Worker ia-autonome

> **Statut : étapes 0, 1 et 2 faites le 2 décembre 2026 ; étape 3 en ligne, 2e version plus nette à essayer sur Telegram (3 décembre 2026) ; étapes suivantes en attente de validation.** Le Worker n'est modifié qu'après validation de chaque étape. Aucune clé secrète n'est touchée, aucune dépense n'est faite sans accord (budget total : 30 €).

## Ce que fait le Worker aujourd'hui

Une tâche planifiée lit les produits et les ventes Chariow, demande à l'IA (Llama 3.3 sur Workers AI) un rapport, une nouvelle fiche produit et un script TikTok, génère une image de couverture (FLUX), puis envoie le tout sur Telegram. Le robot Telegram répond aux messages du patron. Les ventes arrivent par le « Pulse » de Chariow. La mémoire tient dans un carnet KV.

## Les étapes, dans l'ordre

| # | Statut | Étape | Outils PCX | Coût | Ce qu'il faudra faire de ton côté |
|---|---|---|---|---|---|
| 0 | ✅ Fait | **Sécuriser les adresses d'administration du Worker** (détails donnés en privé) | — | 0 € | Rien : les actions d'administration passent par les commandes Telegram |
| 1 | ✅ Fait | Code du Worker dans un dépôt GitHub privé, avec tests et mise en ligne automatique sûre (les secrets sont vérifiés avant chaque mise en ligne) | Wrangler | 0 € | Fait : dépôt créé, clé Cloudflare rangée dans GitHub |
| 2 | ✅ Fait | Robot Telegram avec vraies commandes (/aide, /rapport, /lancer, /produit, /image, /script, /ventes, /pulse) et boutons « Valider » / « Refaire » / « Nouvelle image » ; longs travaux d'IA dans une file d'attente Cloudflare (jusqu'à 15 min) | grammY, Cloudflare Queues | 0 € (offre gratuite) | Rien |
| 3 | 🧪 2e version en ligne, à essayer | Couvertures prêtes à publier : titre, prix et « Commande ici 👉 » écrits automatiquement sur l'image | FLUX.2 klein 9B (image nette) + Cloudflare Images (au lieu de Satori + resvg-wasm : ~900 ms de calcul par couverture, impossible avec les 10 ms du plan gratuit) | 0 € (5 000/mois gratuits, refus sans frais au-delà) | 1re version refusée (image et texte flous, personne mal dessinée) ; 2e version plus nette à essayer sur Telegram |
| 4 | À valider | Fiches produits fiables : réponses structurées et vérifiées au lieu de chercher « TITRE » dans le texte | AI SDK + workers-ai-provider | 0 € | Rien |
| 5 | À valider | Une équipe d'agents qui garde sa mémoire : Directeur, Adjoint, Marketing, Création, Service client ; journal des ventes complet en base | Cloudflare Agents SDK, Drizzle + D1 | 0 € (offre gratuite) | Valider le rôle de chaque agent |
| 6 | À valider | *(optionnel)* Vidéos TikTok fabriquées à partir du script | MoneyPrinterTurbo sur ton ordinateur, ou Remotion | 0 € sur ton PC | Installer l'outil sur ton PC (accompagné pas à pas) |
| 7 | À valider | *(optionnel)* Publications programmées sur TikTok et les autres réseaux | Postiz | ~5 €/mois de serveur | Créer les applications développeur TikTok/Meta et attendre leur validation |
| 8 | À valider | *(optionnel)* Service client sur WhatsApp, par l'API officielle | WhatsApp Business Cloud API | Selon les messages envoyés | Compte WhatsApp Business vérifié chez Meta |

## Garde-fous gardés à chaque étape

- L'IA ne publie et ne promet rien sans les règles actuelles : honnêteté, pas de prix inventé, budget de 30 € au maximum.
- Toute action qui coûte de l'argent ou publie au nom de la boutique passe d'abord par une validation sur Telegram.
- Chaque outil est relu (code de la version installée, empreinte, scripts d'installation) au moment de l'installer, selon [securite.md](securite.md).
- Les clés (Chariow, Telegram, WhatsApp…) restent dans les secrets Cloudflare, jamais dans le code ni dans ce dépôt.

## Étape suivante demandée : MAYSON

Cerveau, site privé, tâches complexes, recherche des vrais besoins, nom et voix : liste des dépôts vérifiés et plan d’assemblage dans [mayson-depots.md](mayson-depots.md). **En attente de validation avant tout code.**
