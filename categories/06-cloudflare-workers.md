# 6. Outils pour Cloudflare Workers

### Hono
- **Lien** : https://github.com/honojs/hono · **Licence** : MIT · ★ 33 200 · mis à jour le 1er déc. 2026
- **Ce qu'il fait** : petit routeur très rapide pour Workers : une adresse = une fonction, avec des protections prêtes (clé d'accès, en-têtes de sécurité, CORS).
- **Dans ia-autonome** : ranger les adresses du Worker (/telegram, /chariow/…, /rapport, /lancer) et protéger d'un coup celles réservées au patron.

### Wrangler (workers-sdk)
- **Lien** : https://github.com/cloudflare/workers-sdk · **Licence** : MIT ou Apache-2.0 · ★ 4 800 · mis à jour le 1er déc. 2026
- **Ce qu'il fait** : l'outil officiel pour tester et mettre en ligne un Worker, gérer les secrets, les bases D1 et KV.
- **Dans ia-autonome** : garder le code du Worker dans un dépôt GitHub et le mettre en ligne automatiquement après des tests (comme pour Douane Afrique).

### Drizzle ORM
- **Lien** : https://github.com/drizzle-team/drizzle-orm · **Licence** : Apache-2.0 · ★ 36 500 · mis à jour le 2 déc. 2026
- **Ce qu'il fait** : lire et écrire dans une base D1 avec des tables bien définies, sans fautes de frappe dans les requêtes.
- **Dans ia-autonome** : remplacer les textes tronqués du carnet KV (journal des ventes limité à 3 000 caractères) par des tables « ventes », « produits », « publications » consultables sans limite.

### workers-oauth-provider
- **Lien** : https://github.com/cloudflare/workers-oauth-provider · **Licence** : MIT · ★ 1 900 · mis à jour le 25 nov. 2026
- **Ce qu'il fait** : connexion sécurisée (OAuth 2.1) pour un Worker qui sert d'API ou de serveur MCP.
- **Dans ia-autonome** : seulement si le Worker devient un serveur MCP ouvert à des assistants IA.

### mcp-server-cloudflare
- **Lien** : https://github.com/cloudflare/mcp-server-cloudflare · **Licence** : Apache-2.0 · ★ 4 500 · mis à jour le 22 oct. 2026
- **Ce qu'il fait** : serveurs MCP officiels de Cloudflare (Workers, journaux, D1, KV…) pour piloter son compte depuis un assistant IA.
- **Dans ia-autonome** : surveiller les erreurs du Worker et ses journaux depuis un assistant, sans ouvrir le tableau de bord.
