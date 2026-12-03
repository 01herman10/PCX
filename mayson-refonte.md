# Refonte de MAYSON — dépôts vérifiés et plan

> 3 décembre 2026. **Rien n'est encore codé : en attente de validation**, puis travail étape par étape.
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
