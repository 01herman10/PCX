# MAYSON — dépôts GitHub retenus et plan d'assemblage

> Étape 1 de la demande MAYSON (cerveau, site privé, tâches complexes, recherche des vrais besoins, voix).
> Vérifié le 3 décembre 2026. **Étape A faite et en ligne** (voir plus bas) ; étapes B à E en attente de validation.

## Mise à jour du 3 décembre : nouvelle règle du patron

« Ne dépends pas des dépôts : copie le code utile directement dans MAYSON, analyse-le, adapte-le et améliore-le.
Seulement des dépôts sous licence MIT ou Apache 2.0, avec les mentions des auteurs dans CREDITS.md. »

Conséquences sur la liste ci-dessous :

| Avant | Maintenant |
|---|---|
| Paquets `agents`, `ai`, `workers-ai-provider` installés | **Code utile copié et adapté** dans `src/mayson/` du dépôt IA-autonome (réparation du JSON coupé, lecture des réponses de Workers AI, états d'accord) ; aucun nouveau paquet installé. Crédits : `CREDITS.md` et `LICENSES/`. |
| Satori + resvg-wasm (MPL-2.0) pour les affiches | **Écartés** (licence MPL). Étape C : dessin directement avec le Canvas du navigateur (aucune bibliothèque) ; dans le Worker, Cloudflare Images. |
| mediabunny (MPL-2.0) pour les vidéos | **Écarté** (licence MPL). Étape D : WebCodecs du navigateur + code d'assemblage MP4 à reprendre d'un dépôt MIT (à vérifier à l'étape D, par exemple Vanilagy/mp4-muxer). |
| ffmpeg.wasm (moteur GPL) pour le montage | **Écarté** (GPL). Montage simple fait avec WebCodecs (couper, coller, texte, musique). |
| sherpa-onnx (Apache 2.0) pour la voix | **Gardé** (Apache 2.0). Les voix Piper ne sont pas des dépôts de code : `fr_FR-gilles-low` (CC0, domaine public) ou `fr_FR-mls-medium` (CC-BY 4.0) — à choisir à l'étape E. |
| agents-starter (React) pour le site | Remplacé par un **site écrit pour MAYSON** (une page, sans bibliothèque), servi par le Worker à l'adresse `/mayson`. |
| Nouveau Worker « mayson » séparé | **Dans le Worker ia-autonome**, comme demandé : la mémoire est une base D1 (`mayson-memoire`) plutôt qu'un Durable Object, ce qui évite « wrangler deploy ». |

## Étape A — faite le 3 décembre 2026

Cerveau (comprendre, découper, chercher, faire, vérifier, expliquer), mémoire D1 et carnet de leçons, accord avant toute
action qui ne s'annule pas (boutons Telegram et site), site privé `/mayson` fermé par la clé `MAYSON_CLE`, messages libres
Telegram envoyés à MAYSON. Vérifié chez Cloudflare avec le vrai modèle (lecture des ventes ; parcours d'accord complet).
Il reste au patron à régler sa clé `MAYSON_CLE` (guide donné sur Telegram/conversation).

## Comment les dépôts ont été vérifiés

Pour chaque dépôt : étoiles, date de la dernière mise à jour, archivé ou non, licence (API GitHub). Pour chaque paquet retenu :
version fixée **publiée depuis au moins deux semaines**, paquet téléchargé depuis le registre officiel **sans rien exécuter**,
puis recherche dans tout le code : adresses internet écrites en dur, `eval` / `new Function`, `child_process`, cookies,
envoi de statistiques (« telemetry »), scripts lancés à l'installation.

Résultat : **aucun script d'installation, aucun envoi de données caché** dans les paquets retenus. Les adresses trouvées sont
celles de services d'IA qui ne sont appelés que si on les configure (on ne s'en sert pas : on passe par Workers AI, gratuit).
Points relevés, sans danger pour notre usage :
- `agents` : `child_process` seulement dans l'outil en ligne de commande et le « harness » de développement, pas dans le Worker ;
  « telemetry » = branchement OpenTelemetry local, rien n'est envoyé si on ne le configure pas.
- `@ffmpeg/ffmpeg` : `new Function("return this")` (code standard pour trouver l'objet global) ; va chercher le moteur sur
  unpkg.com par défaut → on hébergera le moteur sur notre site.
- `deep-chat` (alternative) : `new Function` pour lire des attributs HTML écrits par nous ; mémoire locale du navigateur.
- Les moteurs compilés (WebAssembly de ffmpeg et sherpa-onnx) ne se lisent pas : on vérifiera leur empreinte et on les
  téléchargera depuis les versions officielles du projet au moment de l'installation.

## Dépôts retenus

| Partie de MAYSON | Dépôt | Licence | ★ / mise à jour | Ce qu'il fait pour nous |
|---|---|---|---|---|
| Cerveau (réfléchir, découper, agir, vérifier) | [cloudflare/agents](https://github.com/cloudflare/agents) — paquet `agents` 0.33.0 | MIT | 6 209 ★ / 2 déc. 2026 | L'agent qui tourne chez Cloudflare : mémoire SQLite intégrée (historique, carnet de leçons), outils, **accord humain avant une action**, tâches planifiées. Gratuit (Durable Objects SQLite inclus dans l'offre gratuite). |
| Cerveau (étapes et outils) | [vercel/ai](https://github.com/vercel/ai) — paquet `ai` 7.0.177 | Apache-2.0 | 28 337 ★ / 2 déc. 2026 | Boucle « réfléchir → appeler un outil → vérifier » en plusieurs étapes, réponses structurées (fini de chercher « TITRE » dans le texte). |
| Lien avec l'IA gratuite | [cloudflare/ai](https://github.com/cloudflare/ai) — paquet `workers-ai-provider` 4.0.1 | MIT | 1 235 ★ / 27 oct. 2026 | Branche le cerveau sur Workers AI (gratuit, sans clé). |
| Site pour parler au cerveau | [cloudflare/agents-starter](https://github.com/cloudflare/agents-starter) | MIT | 1 361 ★ / 2 déc. 2026 | Modèle officiel complet : discussion en direct, outils automatiques, **outils qui demandent ton accord avant de s'exécuter**, sur téléphone et ordinateur. Sert de base au site privé. |
| Images aux dimensions exactes, affiches | [vercel/satori](https://github.com/vercel/satori) 0.63.2 + resvg-wasm 2.6.2 | MPL-2.0 | 14 236 ★ / 1er déc. 2026 | Mise en page précise (titre, prix, slogan, lien) **dans ton navigateur** sur le site : là, pas de limite de calcul (dans le Worker gratuit c'était 900 ms pour 10 ms permis). |
| Texte sur image depuis Telegram | Cloudflare Images (service officiel, déjà en place) | — | — | Couvertures de l'étape 3 (vérifiées). |
| Création des images | Workers AI FLUX.2 klein 9B / 4B (déjà en place) | — | — | Visuels nets ; agrandissement par Cloudflare Images pour l'impression (300 DPI). |
| Petites vidéos (images + texte + musique) | [Vanilagy/mediabunny](https://github.com/Vanilagy/mediabunny) — 1.66.1 | MPL-2.0 | 7 590 ★ / 2 déc. 2026 | Fabrique des MP4 dans le navigateur (WebCodecs) : rapide et léger, vidéo verticale 1080 × 1920 pour TikTok. |
| Assembler des vidéos (couper, coller, musique) | [ffmpegwasm/ffmpeg.wasm](https://github.com/ffmpegwasm/ffmpeg.wasm) — `@ffmpeg/ffmpeg` 0.12.15 + `@ffmpeg/core` 0.12.10 | MIT (moteur : GPL-2.0+) | 18 012 ★ / 29 sept. 2026 | Le vrai ffmpeg dans le navigateur, pour le montage. Moteur GPL : usage commercial permis, on indique sa source. |
| Mot d'appel « Hey Mayson » + voix d'homme | [k2-fsa/sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) — 2.0.1 | Apache-2.0 | 16 396 ★ / 2 déc. 2026 | Écoute du mot d'appel **sur ton appareil** (rien n'est envoyé avant le mot d'appel), mots libres sans entraînement ; voix française parlée sur l'appareil. |
| Voix d'homme (modèle) | Piper `fr_FR-mls-medium` (voix d'homme choisie parmi 125) ou `fr_FR-upmc-medium` (Pierre) | CC-BY 4.0 / CC-BY-SA 4.0 | — | Voix française d'homme, usage commercial permis avec mention de la source. |
| Comprendre ta voix après le mot d'appel | Workers AI Whisper large-v3-turbo (service officiel) | — | — | Transcription en français, gratuite dans la part quotidienne. |
| Tendances | Flux officiel Google Trends (`trends.google.com/trending/rss?geo=CI`, SN, CM, CD…) | — | testé le 3 déc. | Recherches du moment par pays, sans clé. Le Congo-Brazzaville n'y est pas (testé : refusé). |
| Questions et problèmes des vendeurs | YouTube Data API v3 (officielle, gratuite) | — | — | Commentaires et questions sous les vidéos populaires « vendre sur WhatsApp / TikTok » en Afrique francophone. **Clé gratuite à créer par toi** (guide pas à pas fourni). |

## Dépôts écartés, et pourquoi

| Dépôt | Raison |
|---|---|
| mastra-ai/mastra | Licence mixte (parties « entreprise »), trop lourd pour un Worker gratuit. |
| langchain-ai/langgraphjs | Fait double emploi avec agents + ai, prévu pour Node.js plus que pour les Workers. |
| mem0ai/mem0 | Demande une base de vecteurs et OpenAI par défaut ; la mémoire SQLite de `agents` suffit. |
| assistant-ui, deep-chat | Bons, mais agents-starter fournit déjà le site **et** l'accord avant action. deep-chat reste une solution de secours. |
| pat310/google-trends-api | Non officiel, plus mis à jour depuis 2022. |
| GeneralMills/pytrends | Archivé. |
| davidteather/TikTok-Api | Aspire TikTok sans autorisation (contraire aux règles de TikTok). |
| searxng/searxng | Licence AGPL et demande un serveur (payant). |
| remotion-dev/remotion | Licence maison, rendu sur serveur ou PC. |
| Picovoice/porcupine | Demande une clé et un compte ; conditions de l'offre gratuite limitées. |
| dscripka/openWakeWord | Modèles prêts à l'emploi en usage **non commercial** seulement. |
| ccoreilly/vosk-browser | Paquet pas publié depuis 2022 (gardé comme secours pour le mot d'appel). |
| rhasspy/piper | Archivé ; la suite (piper1-gpl) est en GPL-3. On utilise seulement ses voix, via sherpa-onnx. |
| hexgrad/kokoro | Pas de voix d'homme en français. |
| Reconnaissance vocale du navigateur (Web Speech) | Envoie le son à Google en continu : contraire à ta règle de confidentialité. |
| TikTok, groupes Facebook | Aucun accès officiel gratuit aux tendances ou aux groupes : **pas automatisable honnêtement**. Tu peux coller des liens TikTok, MAYSON les lira. |

## Plan d'assemblage (en français simple)

**Un seul nouveau Worker « mayson »** sur ton compte Cloudflare, gratuit, séparé de ia-autonome (qui garde son rapport du matin,
ses boutons, ses images et son script TikTok sans changement) :

1. **Le cerveau** (agents + ai + workers-ai-provider) : il comprend ta demande, pose une question s'il doute, découpe le travail,
   utilise ses outils (tes ventes Chariow, les produits déjà proposés, les tendances, YouTube, les images), vérifie son résultat,
   puis t'explique ce qu'il a fait. **Il n'agit que quand tu le demandes.** Tout ce qui coûte, publie, contacte quelqu'un ou ne
   s'annule pas passe par un bouton « J'accepte / Je refuse ». Ses règles sont écrites en dur : honnêteté, 30 € maximum, jamais
   tes clés.
2. **La mémoire** : historique des demandes et **carnet de leçons** (« ça a marché / ça n'a pas marché, pourquoi ») dans la base
   SQLite intégrée de l'agent ; il relit ses leçons avant chaque travail.
3. **Le site privé** (à partir d'agents-starter, en français) : discussion, images et vidéos à voir et télécharger, historique,
   carnet de leçons. Fermé par **ta clé secrète** `MAYSON_CLE` que tu tapes toi-même (je ne la vois jamais). Hébergé sur
   Cloudflare (Worker avec fichiers statiques, gratuit comme Pages). Option plus solide et gratuite : Cloudflare Access
   (code reçu par e-mail).
4. **Telegram** : ia-autonome transmet tes messages libres à MAYSON (liaison directe entre Workers, gratuite). Les commandes
   et le rapport du matin restent comme aujourd'hui.
5. **Recherche des vrais besoins** (chaque matin, dans le rapport existant) : tendances Google (CI, SN, CM, CD…), questions
   des vendeurs sous les vidéos YouTube, tes ventes Chariow, produits déjà proposés → **un besoin précis avec sa source et le
   nombre de personnes concernées**. Sinon, il le dit honnêtement au lieu d'inventer. Nouvelle fiche (BESOIN, TITRE, PROBLÈME
   RÉSOLU, CE QUE LA PERSONNE SAURA FAIRE, DESCRIPTION, CONTENU, PRIX unique en FCFA, COMMENT LE CRÉER), relue et corrigée par
   le cerveau avant envoi.
6. **Images aux bonnes dimensions** : formats prêts (TikTok 1080 × 1920, Instagram 1080 × 1350 et 1080 × 1080, Facebook
   1200 × 630, statut WhatsApp 1080 × 1920, bannière de site 1920 × 600) ; millimètres → pixels à 300 DPI (A4 = 2480 × 3508).
   Visuel FLUX.2 puis agrandissement, texte posé proprement ; taille et lisibilité vérifiées avant envoi.
7. **Vidéos** : dans ton navigateur, sur le site (voir le choix ci-dessous).
8. **La voix** (sur le site) : « Hey Mayson » écouté sur l'appareil ; petit son et « Oui, je t'écoute » ; ta phrase est transcrite
   par Whisper (Cloudflare) **seulement après** le mot d'appel ; réponse à voix haute (voix d'homme) et en texte ; gros bouton
   pour couper le micro.

### Le montage vidéo : les solutions gratuites

| Solution | Avantages | Limites |
|---|---|---|
| **Dans le navigateur, sur le site (recommandé)** : mediabunny pour créer, ffmpeg.wasm pour assembler | Gratuit, rien à installer, tes fichiers restent chez toi | La page doit rester ouverte ; sur téléphone, vidéos courtes seulement (moins d'une minute environ) ; ffmpeg.wasm pèse ~30 Mo au premier chargement et il est lent sur téléphone : mieux sur ordinateur |
| Sur ton PC (ffmpeg, ou MoneyPrinterTurbo, MIT, 147 k ★) | Puissant, vidéos longues | Installation, le PC doit être allumé ; MoneyPrinterTurbo demande des clés (IA, banque d'images) |
| Serveur Cloudflare (Containers) | Automatique | **Payant** : écarté |

### La voix : limites, et une application sur le téléphone ?

- MAYSON n'entend « Hey Mayson » **que quand la page est ouverte** et le micro autorisé ; le téléphone peut couper le micro
  quand l'écran s'éteint ou que tu changes d'application.
- Le mot d'appel tourne sur ton appareil : il faudra le régler (risque de fausses alertes ou d'oublis) avec ta voix.
- La voix d'homme Piper est claire mais un peu moins naturelle qu'une voix payante.
- **Application sur le téléphone** : installer le site comme application (« Ajouter à l'écran d'accueil ») est gratuit et
  pratique, mais n'écoute pas non plus en arrière-plan. Une vraie application Android (gratuite, même moteur sherpa-onnx)
  pourrait écouter écran éteint ; c'est un travail à part, possible plus tard. Sur iPhone, Apple ne le permet pas.

## Les étapes, à valider une par une

| # | Étape | Ce que tu auras | Ce qu'il faudra faire de ton côté |
|---|---|---|---|
| A ✅ | Cerveau + site privé (texte) + mémoire + accord avant action ; Telegram relié | Parler à MAYSON par écrit, sur le site et sur Telegram | Choisir ta clé `MAYSON_CLE` et la taper toi-même (guidé) |
| B | Recherche des vrais besoins + nouvelle fiche produit vérifiée, dans le rapport du matin | Un besoin réel et sa source avant chaque fiche | Créer une clé YouTube gratuite (guidé pas à pas) |
| C | Images aux dimensions exactes, affiches, texte sur image | Images prêtes pour chaque réseau et pour l'impression | Rien |
| D | Vidéos dans le navigateur (création, puis montage) | Vidéos TikTok verticales | Rien |
| E | Voix : « Hey Mayson », réponse parlée | Parler à MAYSON à voix haute | Autoriser le micro |

Coût prévu : **0 €** (offres gratuites Cloudflare : Workers, Durable Objects, Workers AI 10 000 « neurones » par jour,
Images 5 000 par mois ; YouTube : quota gratuit). Toute dépense éventuelle sera demandée avant.
