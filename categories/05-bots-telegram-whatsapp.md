# 5. Bots Telegram et WhatsApp

### grammY — priorité pour Telegram
- **Lien** : https://github.com/grammyjs/grammY · **Licence** : MIT · ★ 3 800 · mis à jour le 1er déc. 2026
- **Ce qu'il fait** : cadre complet pour les robots Telegram (commandes, menus à boutons, conversations, limites d'envoi), qui fonctionne **dans un Worker Cloudflare** (`webhookCallback(bot, "cloudflare-mod")`).
- **Dans ia-autonome** : remplacer l'analyse des messages faite à la main par de vraies commandes (/rapport, /produit, /image, /script, /ventes) et des boutons « Valider la fiche » / « Refaire ». Garder la vérification du jeton secret du webhook.
- **Coût** : 0 €.

### Telegraf
- **Lien** : https://github.com/telegraf/telegraf · **Licence** : MIT · ★ 9 200 · mis à jour le 27 nov. 2026
- **Ce qu'il fait** : l'autre grand cadre Telegram, plus orienté Node.js.
- **Dans ia-autonome** : grammY est préféré car il est conçu pour Cloudflare Workers.

### WhatsApp : seulement l'API officielle
- **Lien** : https://developers.facebook.com/docs/whatsapp/cloud-api (WhatsApp Business Cloud API, Meta)
- **Ce qu'elle fait** : envoyer et recevoir des messages WhatsApp depuis le Worker, de façon autorisée.
- **Dans ia-autonome** : un webhook `/whatsapp` dans le Worker, comme `/telegram` aujourd'hui, branché à l'agent Service client.
- **Attention** : compte WhatsApp Business et vérification de l'entreprise chez Meta. Les conversations ouvertes par le client sont en général gratuites ; les messages envoyés en premier par l'entreprise (modèles) sont **payants** selon le pays : à chiffrer avant tout envoi, dans la limite du budget.
- **Écartés** : Baileys et whatsapp-web.js (non officiels, voir [rejetes.md](../rejetes.md)).
