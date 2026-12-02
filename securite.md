# Règle de sécurité et vérifications

## La règle

Avant d'utiliser un dépôt ou un outil public : lire son code, vérifier qu'il n'y a ni virus, ni envoi de données, ni accès aux comptes, ni commande dangereuse, et que la licence autorise l'usage commercial. Au moindre doute, s'arrêter et expliquer pourquoi. Ne jamais copier un dépôt entier : dépendances propres, source et licence toujours citées.

## Ce qui a été vérifié pour ce catalogue (2 décembre 2026)

Pour chaque outil retenu :

1. **Licence** : texte de la licence lu sur le dépôt. Les licences « maison » (n8n, Remotion, Typebot, parties `ee/` ou `enterprise/`) sont signalées avec leur condition.
2. **Vie du projet** : nombre d'étoiles, date de la dernière mise à jour, dépôt archivé ou non (API GitHub). Un dépôt archivé ou sans mise à jour depuis plus d'un an est écarté.
3. **Envoi de données** : recherche de « telemetry » dans la documentation. Trouvé et confirmé :
   - CrewAI : statistiques anonymes par défaut ; à couper avec `OTEL_SDK_DISABLED=true` ;
   - Agno : un événement par agent ; à couper avec `AGNO_TELEMETRY=false`.
   Pour les outils à héberger (n8n, Activepieces, Chatwoot, Postiz, Mastra), chercher l'option de télémétrie dans leur documentation au moment de l'installation et la couper.
4. **Honnêteté** : les outils qui contournent les règles d'une plateforme (WhatsApp non officiel) sont écartés.

## Limites, dites clairement

Ces projets comptent souvent des centaines de milliers de lignes : **leur code n'a pas été lu en entier** pour ce catalogue. La lecture complète se fait **au moment du branchement**, sur la version exacte installée et seulement pour les paquets réellement utilisés :

- téléchargement du paquet depuis le registre officiel et contrôle de son empreinte (sha512) ;
- recherche dans le code des connexions réseau (`fetch`, `XMLHttpRequest`, `WebSocket`), de l'exécution de code (`eval`, `new Function`), des accès aux cookies et au stockage ;
- vérification des scripts lancés à l'installation (`preinstall`, `postinstall`) ;
- version fixée (jamais « latest ») et plus ancienne d'au moins deux semaines.

Exemple déjà fait pour le site Douane Afrique : i18next 27.1.5 et libphonenumber-js 1.13.16 (aucune connexion réseau, aucun code caché, empreinte conforme).

## Les clés secrètes

Aucune clé n'est écrite dans ce dépôt ni dans le code du Worker. Elles restent dans les secrets Cloudflare et se règlent par la personne propriétaire du compte.
