# 4. Service client

Objectif : répondre vite et honnêtement aux clients (questions sur un produit, accès après achat, remboursement), en gardant la main sur les cas délicats.

### Solution sans frais, dans le Worker (recommandée pour commencer)
Un agent « Service client » (voir [Cloudflare Agents SDK](01-agents-ia.md)) qui répond sur Telegram, puis sur WhatsApp par l'API officielle, à partir des fiches produits et d'une FAQ rangée dans la base. Il transmet au patron tout ce qu'il ne sait pas, sans jamais inventer de promesse ni de prix.

### Chatwoot
- **Lien** : https://github.com/chatwoot/chatwoot · **Licence** : MIT, sauf le dossier `enterprise/` · ★ 40 900 · mis à jour le 2 déc. 2026
- **Ce qu'il fait** : boîte de réception commune pour WhatsApp (API officielle), Telegram, Instagram, e-mail et le site, avec réponses automatiques et suivi des conversations.
- **Dans ia-autonome** : quand le volume de clients grandit, le Worker se branche à Chatwoot pour proposer des réponses, et une personne valide.
- **Attention** : lourd à héberger (Ruby, PostgreSQL, Redis) : prévoir un serveur payant. Ne pas utiliser le dossier `enterprise/`. Couper la télémétrie dans les réglages.

### Typebot
- **Lien** : https://github.com/baptisteArno/typebot.io · **Licence** : FSL-1.1 (devient Apache-2.0 deux ans après chaque version) · ★ 10 700 · mis à jour le 7 nov. 2026
- **Condition de licence** : autorisé pour son propre commerce, **interdit pour créer un produit concurrent** de Typebot.
- **Ce qu'il fait** : parcours de questions-réponses (« choisissez votre produit », « recevez votre lien »), intégrable sur un site ou WhatsApp.
- **Dans ia-autonome** : parcours guidé avant achat. À héberger soi-même.
