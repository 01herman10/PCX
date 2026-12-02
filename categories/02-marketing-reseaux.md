# 2. Automatisation marketing et réseaux sociaux

Objectif : publier les vidéos et légendes préparées par l'IA aux bons moments, sur TikTok et les autres réseaux, sans tout faire à la main.

**À savoir avant tout** : publier automatiquement sur TikTok, Instagram ou Facebook demande toujours une **application développeur validée par chaque réseau** (TikTok Content Posting API, Meta Graph API). C'est gratuit mais demande une démarche et un délai de validation. Tant que ce n'est pas fait, l'IA prépare et la publication reste manuelle.

### Postiz
- **Lien** : https://github.com/gitroomhq/postiz-app · **Licence** : AGPL-3.0 · ★ 42 800 · mis à jour le 1er déc. 2026
- **Ce qu'il fait** : calendrier de publications pour plus de 20 réseaux (TikTok, Instagram, Facebook, YouTube, LinkedIn…), avec une API pour programmer des publications.
- **Dans ia-autonome** : le Worker envoie chaque jour la légende et la vidéo à l'API de Postiz, qui publie à l'heure choisie.
- **Attention** : à héberger soi-même (Docker, petit serveur payant) ou offre en ligne payante. AGPL : usage commercial autorisé ; si l'on modifie Postiz **et** qu'on le propose à d'autres en ligne, il faut publier ses modifications.

### Activepieces
- **Lien** : https://github.com/activepieces/activepieces · **Licence** : MIT, sauf `packages/ee` (licence entreprise) · ★ 25 800 · mis à jour le 1er déc. 2026
- **Ce qu'il fait** : automatisations « sans code » (si vente Chariow → message, tableur, e-mail…), avec des centaines de connecteurs.
- **Dans ia-autonome** : relier la boutique à d'autres services sans écrire de code. Le Worker reste le cerveau.
- **Attention** : à héberger soi-même ; couper la télémétrie dans les réglages d'installation.

### n8n
- **Lien** : https://github.com/n8n-io/n8n · **Licence** : Sustainable Use License (pas une licence libre classique) · ★ 212 800 · mis à jour le 1er déc. 2026
- **Ce qu'il fait** : le plus utilisé des outils d'automatisation, avec des nœuds IA.
- **Condition de licence** : autorisé pour **ses propres usages internes d'entreprise**, interdit de le revendre comme service. Les fichiers `.ee.` sont sous licence payante.
- **Dans ia-autonome** : possible pour l'usage interne de l'entreprise ; Activepieces (MIT) est préféré pour éviter toute ambiguïté.
- **Attention** : à héberger soi-même ; couper l'envoi de statistiques (diagnostics) dans les réglages.
