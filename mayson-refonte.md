# Refonte de MAYSON — dépôts vérifiés et plan

> 3 décembre 2026, mis à jour le 5 décembre. Styles choisis : **A · Maison** (sombre, logo or) et **B · Atelier** (clair).
> **Étape 1 validée** (IA-autonome f4b5a6d). **Étapes 2, 2 bis, 3 et 4 en ligne** (fb4adc5, 560619f), puis **les idées de LibreChat** (38eb740) : à valider par le patron.
> Règle : seulement MIT ou Apache 2.0 ; le code utile est **copié dans MAYSON**, adapté et amélioré, avec les
> auteurs cités dans `CREDITS.md` du dépôt IA-autonome.

## Pourquoi le micro et « Hey Mayson » ne marchaient pas

Ils n'avaient **pas encore été construits** : l'étape A ne contenait que le texte, la voix était prévue plus tard.
Ce n'est donc pas une panne ; c'est l'étape « Voix » ci-dessous.

## Comment les dépôts ont été vérifiés

Étoiles, dernière mise à jour, licence (API GitHub). Pour le code JavaScript à copier : paquet téléchargé sans rien
exécuter, version publiée depuis au moins deux semaines, recherche dans tout le code des envois réseau (`fetch`,
`XMLHttpRequest`, `WebSocket`, `sendBeacon`), de code dynamique (`eval`, `new Function`), des cookies et du stockage,
et des scripts lancés à l'installation. Résultat : **rien de suspect** (siriwave 2.4.0, mp4-muxer 5.2.2, snarkdown 2.0.0,
DOMPurify 3.4.18 : aucun envoi de données, aucun script d'installation ; seul le fichier de test de couverture de DOMPurify
contient des marqueurs, il ne sera pas copié). Les dépôts Python (recherche) ne servent que pour leurs méthodes et
consignes, réécrites pour MAYSON.

## Dépôts retenus

| Point | Dépôt | Licence | ★ / mise à jour | Ce qu'on reprend pour MAYSON |
|---|---|---|---|---|
| 1. Cerveau en équipe | [cloudflare/agents](https://github.com/cloudflare/agents) — `guides/anthropic-patterns` | MIT | 6 213 ★ / 3 déc. 2026 | Les modèles « chef et ouvriers » (le chef découpe et répartit), « en parallèle » (plusieurs tâches en même temps) et « évaluer puis améliorer », pour Cloudflare. Adaptés à notre file d'attente. |
| 1. Cerveau en équipe | [VoltAgent/voltagent](https://github.com/VoltAgent/voltagent) | MIT | 11 045 ★ / 6 nov. 2026 | Superviseur + sous-agents : chaque agent a un rôle, des consignes et ses propres outils. |
| 1. Garde-fous | [openai/openai-agents-js](https://github.com/openai/openai-agents-js) | MIT | 4 056 ★ / 3 déc. 2026 | « Garde-fous » d'entrée et de sortie (vérifier une demande et une réponse avant d'agir) et « agents comme outils ». |
| 1. Réfléchir plus | [princeton-nlp/tree-of-thought-llm](https://github.com/princeton-nlp/tree-of-thought-llm) | MIT | 6 092 ★ | Proposer plusieurs pistes, les noter, garder la meilleure. |
| 1. Se relire | [madaan/self-refine](https://github.com/madaan/self-refine) | Apache 2.0 | 857 ★ (article NeurIPS 2023) | Boucle « critique → correction » avant de répondre. |
| 2. Leçons | [noahshinn/reflexion](https://github.com/noahshinn/reflexion) | MIT | 3 457 ★ | Après un échec ou une correction : écrire une leçon et la relire la fois suivante (le carnet existe déjà, il sera mieux utilisé). |
| 2. Conversations | [mckaywrigley/chatbot-ui](https://github.com/mckaywrigley/chatbot-ui) et [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat) | MIT | 33 306 ★ / 47 785 ★ | Liste des conversations à gauche, rangées par date (aujourd'hui, ce mois-ci, plus ancien), titre automatique, reprise d'une ancienne conversation. |
| 2. Affichage des réponses | [developit/snarkdown](https://github.com/developit/snarkdown) + [cure53/DOMPurify](https://github.com/cure53/DOMPurify) | MIT / Apache 2.0 | 2 402 ★ / 17 566 ★ | Réponses détaillées avec titres et listes, affichées **sans danger** (rien d'exécutable). |
| 3. Mot d'appel « Hey Mayson » | [k2-fsa/sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) | Apache 2.0 | 16 413 ★ / 3 déc. 2026 | Écoute du mot d'appel **sur ton appareil** (mots libres, sans entraînement), détection de la fin de ta phrase (VAD Silero, [snakers4/silero-vad](https://github.com/snakers4/silero-vad), MIT, 10 822 ★, inclus). Rien n'est envoyé avant le mot d'appel. |
| 3. Mot d'appel (secours) | [alphacep/vosk-api](https://github.com/alphacep/vosk-api) | Apache 2.0 | 15 303 ★ | Reconnaissance française hors ligne, si « Hey Mayson » est mal entendu avec l'accent. |
| 3. Bouton rond animé | [kopiro/siriwave](https://github.com/kopiro/siriwave) | MIT | 1 733 ★ | Onde lumineuse qui bouge quand MAYSON écoute et quand elle parle. |
| 3. Voix d'homme | Voix Piper lues par sherpa-onnx (`fr_FR-gilles` CC0, `fr_FR-upmc` Pierre CC-BY-SA) ou MeloTTS ([myshell-ai/MeloTTS](https://github.com/myshell-ai/MeloTTS), MIT, sur Workers AI) | voir colonne | — | Je te ferai **écouter 2 ou 3 voix** avant de choisir. Les voix sont des données (pas du code) : licences notées dans CREDITS.md. |
| 3. Comprendre ta voix | Workers AI Whisper (service Cloudflare) | — | — | Transcription en français, **seulement après** « Hey Mayson ». |
| 5. Vidéos | [Vanilagy/mp4-muxer](https://github.com/Vanilagy/mp4-muxer) + WebCodecs et Canvas du navigateur | MIT | 620 ★ | Assemble la vidéo MP4 1080 × 1920 dans le navigateur : zoom et mouvement de caméra (effet Ken Burns), transitions, texte, voix off. Son auteur l'a remplacé par Mediabunny (licence MPL, écartée) ; mp4-muxer reste MIT et fonctionne. |

## Écartés, et pourquoi

| Dépôt | Raison |
|---|---|
| ffmpeg.wasm | Le moteur `@ffmpeg/core` est sous licence **GPL** (pas MIT / Apache). |
| Remotion | Licence maison : **payante pour les entreprises**. |
| Revideo, Motion Canvas (MIT) | Très lourds pour notre besoin, l'export vidéo demande ffmpeg ou un serveur. |
| Mediabunny | Licence MPL. |
| marked, vercel/chatbot | Licence non reconnue comme MIT / Apache par GitHub. |
| piper-tts-web | Aucune licence. |
| openWakeWord | Modèles prêts à l'emploi en usage **non commercial**. |
| Picovoice | Demande une clé et un compte. |
| Reconnaissance vocale du navigateur (Web Speech) | Envoie le son à Google en continu : contraire à ta règle de confidentialité. |

## Les 3 propositions de style (captures envoyées)

- **A · Nébuleuse** : bleu nuit, violet, lumière cyan.
- **B · Aurore** : indigo, violet et magenta, lumière dorée rosée.
- **C · Saphir** : bleu nuit profond, bleu électrique, touche dorée.

Toutes : liste des conversations à gauche, discussion au centre, **gros bouton rond** animé à côté de la zone d'écriture,
pastilles de l'équipe (« Chef : plan », « Images : affiche »…) qui s'allument pendant le travail, polices du système.

## Plan, étape par étape (ta validation à chaque étape)

| # | Étape | Ce que tu auras |
|---|---|---|
| 1 | Nouveau design (le style choisi) + conversations | Liste à gauche, rouvrir et continuer une conversation même ancienne, MAYSON se souvient de la conversation, réponses détaillées bien présentées. |
| 2 | Cerveau en équipe | Un chef qui comprend, planifie et répartit entre agents spécialisés (recherche, rédaction, images, vidéos, ventes Chariow, marketing) ; tâches en parallèle ; plusieurs pistes, la meilleure gardée ; relecture et correction ; « que sais-tu faire ? » donne la liste complète. Garde-fous inchangés. |
| 3 | Voix | Bouton rond animé, micro, « Hey Mayson », petit son puis « Oui, je t'écoute », réponse à voix haute (voix d'homme choisie par toi) et en texte, bouton pour couper le micro. Testé sur Chrome ordinateur ; le téléphone, on le teste ensemble. |
| 4 | Vidéos à partir de photos | Tu donnes tes photos ; MAYSON les anime, ajoute texte et voix off, et fabrique la vidéo verticale 1080 × 1920 dans ton navigateur. |

## Limites, dites clairement

- **Part gratuite de l'IA** : une demande traitée par toute l'équipe (plan, plusieurs agents, plusieurs pistes, relecture)
  consomme environ 1 500 à 2 000 « neurones » sur les 10 000 gratuits par jour, en plus des images (~1 500 chacune).
  Compte **environ 4 à 5 grosses demandes par jour** gratuitement ; les petites questions coûtent bien moins. Au-delà,
  il faudrait le plan Workers à 5 $/mois : je te le demanderai toujours avant.
- **Voix** : MAYSON n'entend « Hey Mayson » que quand le site est ouvert ; sur téléphone, l'écran doit rester allumé.
- **Vidéos** : fabriquées dans le navigateur. Rapide sur ordinateur et sur un téléphone Android récent avec Chrome ;
  sur iPhone, la voix off peut manquer selon la version de Safari.

## Mise à jour du 3 décembre (soir)

### Dépôts ajoutés (mêmes règles, vérifiés)

| Point | Dépôt | Licence | ★ | Ce qu'on reprend |
|---|---|---|---|---|
| Équipe d'agents, mémoire, relecture | [anthropics/claude-cookbooks](https://github.com/anthropics/claude-cookbooks) — `patterns/agents` (chef et ouvriers, « évaluer puis améliorer », orchestration en parallèle, chef de recherche et sous-agents), `misc/session_memory_compaction` (résumé des longues conversations), `managed_agents/memory_distill` (leçons tirées des échanges), `claude_agent_sdk/chief_of_staff_agent` (« chef de cabinet » et ses agents) | MIT (© 2023 Anthropic) | 55 617 | **Méthodes et consignes seulement**, réécrites pour les modèles gratuits de Cloudflare : aucun service payant. |
| Capacités et style | [anthropics/skills](https://github.com/anthropics/skills) — format des compétences (nom + description courte, détails chargés au besoin), `frontend-design`, `brand-guidelines` | Apache 2.0 (chaque dossier a sa licence) | 203 944 | Liste complète de « ce que MAYSON sait faire » ; règles d'application d'une identité de marque. |
| Organisation des agents | [crewAIInc/crewAI](https://github.com/crewAIInc/crewAI) | MIT | 61 462 | Chaque agent : rôle, objectif, consignes ; chaque tâche : résultat attendu. |
| Affichage des réponses | [markdown-it/markdown-it](https://github.com/markdown-it/markdown-it) 14.3.3 | MIT | 22 079 | Remplace snarkdown (plus mis à jour depuis 2020). Code vérifié : aucun envoi de données, aucun script d'installation. |
| Icônes | [tabler/tabler-icons](https://github.com/tabler/tabler-icons) 3.52.0 | MIT | 22 926 | Icônes fines et sobres (aucun émoji dans l'interface). Code vérifié. |

Écartés : microsoft/autogen (archivé, licence CC-BY), pipecat (licence BSD), ricky0123/vad (licence non reconnue),
LlamaIndexTS (archivé).

### Logo officiel : DJESUSMAYSON PCX

Logo fourni par le patron (fleur brun foncé sur or brossé). Versions préparées **sans toucher au dessin** :
fond transparent en brun (fonds clairs), en blanc cassé et en or (fonds sombres), agrandies ×2 avec des bords nets ;
logo carré 826 / 512 / 180 px ; icônes d'onglet 64 et 32 px. Les fichiers restent **hors de ce dépôt public** et iront dans
le dépôt privé IA-autonome. Photo du robot Telegram : à poser par le patron avec BotFather (`/setuserpic`), Telegram ne
permet pas à un robot de changer sa propre photo.

### Nouvelles propositions de style (avec le logo)

Les trois premières propositions (colorées) et la deuxième série (Onyx, Ivoire, Graphite) sont remplacées par trois styles
fondés sur les couleurs du logo — or brossé, brun presque noir, blanc cassé —, sérieux et sobres :

- **A · Maison** : tout en brun presque noir, or brossé discret, texte blanc cassé.
- **B · Atelier** : clair, blanc cassé, brun pour le texte, or pour les détails.
- **C · Signature** : colonne de gauche brun presque noir avec le logo or, zone de travail blanc cassé.

Communs : polices du système (titres à empattements), icônes fines, une seule couleur d'accent (l'or), animations rares
et lentes ; bouton rond = la fleur du logo dans un cercle sombre, fine bague dorée et lueur dorée discrète ; page de
connexion avec le logo carré.

## Décisions du patron (3 décembre, nuit) et plan complet

**Style** : A · Maison (sombre, logo or) et B · Atelier (clair, logo brun). À la première connexion, chaque personne choisit :
apparence **automatique** (claire de 6 h à 18 h à l'heure de l'appareil, sombre la nuit), toujours claire ou toujours sombre ;
son **ton** (tutoiement, vouvoiement, plus familier) et le **niveau d'explication**. Elle peut le changer en parlant à MAYSON.

**Plusieurs personnes** :
- le **propriétaire** a tous les accès, sans limite ; il peut voir un **résumé de l'activité** des autres s'il le décide ;
- les autres ont **leur propre espace MAYSON** (conversations, mémoire, fichiers, limites) et ne voient rien de ce que fait le
  propriétaire (ni ventes, ni fiches, ni leçons de la boutique) ; chacun valide lui-même ses propres actions ;
- formules : **gratuite** (inscription par e-mail, quelques créations gratuites renouvelées, différence nette avec le payant),
  puis **Pro** (on commence par celle-ci), plus tard Master et Premium ;
- **Pro vendu sur Chariow** (MoMo déjà encaissé) : à chaque vente, le Pulse ouvre l'accès pour un mois et la clé part par e-mail ;
- **e-mails** : Brevo gratuit d'abord, puis un nom de domaine à toi (environ 10 € par an, avec ton accord) ;
- **coût de l'IA** : gratuit pendant la construction, plan Cloudflare à 5 $ par mois dès les premiers clients (avec ton accord) ;
- chaque personne pourra aussi relier **Telegram** à son compte.

**Ton PC** : diagnostic en lecture seule (disques, SSD branchés ou non…), puis installation de MAYSON comme application.

| # | Étape | Contenu |
|---|---|---|
| 1 | Design, comptes, conversations — **✅ validée** | Styles Maison / Atelier, jour-nuit, logo partout et icône d'onglet ; comptes propriétaire et Pro (créés par le propriétaire, clé montrée une fois) ; préférences ; conversations (liste à gauche, reprise, mémoire et résumé des longues conversations) ; données de chacun séparées ; résumé d'activité pour le propriétaire. |
| 2 | Cerveau en équipe — **🧪 en ligne, à valider** | Chef et agents spécialisés, tâches en parallèle, plusieurs pistes, relecture, « que sais-tu faire ? ». |
| 2 bis | Paramètres et comptes — **🧪 en ligne, à valider** | Page Paramètres, compétences, comptes connectés (coffre chiffré, MAYSON demande le niveau de gestion), sessions, arrêter / réessayer, avis 👍 👎, pièces jointes, recherche, jauge de la part gratuite. |
| 3 | Voix — **🧪 en ligne, à valider** | « Hey Mayson » appris sur l'appareil, bouton-fleur animé, voix d'homme de l'appareil, Whisper pour comprendre. |
| 4 | Vidéos à partir de photos — **🧪 en ligne, à valider** | Dans le navigateur, MP4 1080 × 1920, texte, logo et voix off. |
| + | Idées de LibreChat — **🧪 en ligne, à valider** | Projets, modèles de demandes, modifier et renvoyer, export (.md / PDF), notifications, tâches programmées, entrer avec l'empreinte. |
| 5 | Inscriptions et abonnements | Inscription par e-mail (Brevo), formule gratuite limitée, Pro vendu sur Chariow, clé par e-mail, limites par formule. |
| 6 | Telegram pour chacun | Lier son compte à Telegram. |
| 7 | Ton PC | Diagnostic puis installation de MAYSON comme application. |
| 8 | Ouverture au public | Conditions d'utilisation et confidentialité, nom de domaine, plan Cloudflare payant (avec ton accord). |

Note : **markdown-it écarté** — il embarque `entities` (BSD-2-Clause) et `argparse` (PSF), pas MIT / Apache 2.0.
Les réponses seront mises en forme par un petit afficheur écrit pour MAYSON, qui ne peut rien exécuter.

## Mise à jour du 5 décembre : idées de LibreChat, en ligne (38eb740)

Repérées chez [LibreChat](https://github.com/danny-avila/LibreChat) (MIT, 47 785 ★), **réécrites pour MAYSON sans code copié** :

| Idée | Ce que tu as |
|---|---|
| Projets | Des conversations rangées ensemble (« Boutique wax »…), avec des consignes que MAYSON suit dans chacune, sans les répéter. |
| Modèles de demandes | Bouton à côté du trombone : enregistrer une demande refaite souvent, ou partir d'un exemple (fiche produit, posts, réponse à un client). |
| Modifier et renvoyer | Le crayon à côté de ta demande : tu la corriges, elle repart ; l'ancienne reste dans l'historique. |
| Export | Télécharger une conversation en texte (.md) ou l'imprimer / l'enregistrer en PDF. |
| Notifications | Quand MAYSON finit pendant que tu es ailleurs : (1) dans l'onglet, et une notification si tu l'actives (Paramètres → Notifications). |
| Tâches programmées | « Chaque lundi à 8 h, résume mes ventes » : MAYSON le refait tout seul, à ton heure ; réponses dans une conversation à part et sur Telegram pour toi. |
| Entrer avec l'empreinte | Empreinte, visage ou code du téléphone (norme WebAuthn) : seule la partie publique de la clé est gardée. |

Coût : rien de payant. Les tâches programmées passent par la file d'attente Cloudflare déjà utilisée (délai de 12 h au plus,
enchaîné) ; chaque passage compte comme une demande. 82 tests passent.
