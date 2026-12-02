# 3. Création de vidéos et d'images

Objectif : passer du script TikTok écrit par l'IA à une vraie vidéo, et du visuel sans texte à une couverture prête à publier.

### Satori — priorité pour les images
- **Lien** : https://github.com/vercel/satori · **Licence** : MPL-2.0 (usage commercial libre ; si l'on modifie les fichiers de Satori eux-mêmes, ces modifications restent publiques) · ★ 14 200 · mis à jour le 1er déc. 2026
- **Ce qu'il fait** : transforme une petite maquette HTML/CSS en image (SVG, puis PNG avec `@resvg/resvg-wasm`), et fonctionne **dans un Worker Cloudflare**.
- **Dans ia-autonome** : poser automatiquement le titre, le prix et « Commande ici 👉 » sur l'image FLUX générée par Workers AI. Aujourd'hui, il faut le faire à la main dans Canva ou CapCut.
- **Coût** : 0 € (dans le Worker).

### MoneyPrinterTurbo
- **Lien** : https://github.com/harry0703/MoneyPrinterTurbo · **Licence** : MIT · ★ 147 100 · mis à jour le 1er déc. 2026
- **Ce qu'il fait** : fabrique une vidéo courte verticale à partir d'un sujet ou d'un script : images vidéo libres de droits, voix off, sous-titres, musique.
- **Dans ia-autonome** : à faire tourner **sur ton ordinateur** (Python), en lui donnant le script TikTok envoyé chaque jour sur Telegram.
- **Attention** : utilise des services extérieurs (banques de vidéos comme Pexels ou Pixabay avec une clé gratuite, et un service de voix) : lire les conditions du service de voix choisi et préférer un service officiel. Vérifier que les vidéos de stock sont bien libres pour un usage commercial.

### Remotion
- **Lien** : https://github.com/remotion-dev/remotion · **Licence** : Remotion License · ★ 77 100 · mis à jour le 1er déc. 2026
- **Condition de licence** : **gratuit, même pour un usage commercial, pour une personne seule ou une entreprise de 3 personnes au plus** ; licence payante au-delà.
- **Ce qu'il fait** : fabrique des vidéos avec du code (React) : mêmes gabarits, textes et produits qui changent chaque jour.
- **Dans ia-autonome** : un gabarit de vidéo « produit du jour » rempli automatiquement avec la fiche. Le rendu se fait sur un ordinateur ou un serveur, pas dans le Worker.

### Motion Canvas
- **Lien** : https://github.com/motion-canvas/motion-canvas · **Licence** : MIT · ★ 20 700 · mis à jour le 2 juil. 2026
- **Ce qu'il fait** : animations par le code (textes, formes, transitions), licence MIT sans condition.
- **Dans ia-autonome** : alternative à Remotion pour des vidéos animées simples (tutoriels, présentations de produits). Rendu sur ordinateur.

### Déjà en place : Workers AI (service Cloudflare)
Le Worker utilise déjà Workers AI : Llama 3.3 70B pour les textes et FLUX.1 schnell pour les images, dans la part gratuite quotidienne de Cloudflare.
