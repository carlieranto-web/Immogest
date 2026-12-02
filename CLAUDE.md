# ImmoGest Pro — règles pour les sessions Claude

Plusieurs sessions travaillent en parallèle sur ce dépôt : ces règles évitent d'écraser la production et de réutiliser un numéro de version.

## Git et déploiement
- Avant toute modification : `git fetch origin main` puis fusionner `origin/main` dans la branche de travail. Refaire la même chose juste avant de pousser ; si main a bougé, refusionner et relancer les tests.
- Cloudflare Workers Builds déploie **chaque branche poussée en production** (constaté le 22/11), tant que ce réglage n'est pas changé. Ne pousser une branche que si elle contient tout `origin/main` et que tous les tests passent.
- Ne pas pousser sur `main` ni fusionner une PR sans l'accord explicite de l'utilisateur.

## Version
- `APP_VERSION` (`immogest-vNNN`, worker.js) = version actuelle de `origin/main` + 1.
- La même chaîne doit figurer dans le service worker (`SW_B64`, `var C='immogest-vNNN'`) et dans l'interface (`window.APP_VERSION='immogest-vNNN'` dans `HTML_B64`). Le test « version du cache » le vérifie.
- `DATA_VERSION` ne change que si le format des données stockées change (prévoir alors la compatibilité dans `mergeDB`).

## Structure
- Tout est dans `worker.js` : service worker en base64 dans `SW_B64` (ligne 9), interface en base64 dans `HTML_B64` (ligne 10, ~1 Mo), puis le serveur et le connecteur `/mcp`.
- Modifier l'interface ou le service worker : décoder, faire un remplacement exact d'un fragment qui n'apparaît qu'**une seule fois** (vérifier le nombre d'occurrences), ré-encoder. Ne jamais réécrire ni reformater la ligne entière.
- Les fonctions présentes à la fois dans l'appli et dans le serveur/connecteur (calculs, `locPaiEncaisses`, etc.) doivent rester identiques : les corriger aux deux endroits (des tests comparent les deux copies).

## Tests
- Obligatoires avant tout commit/push : `node tests/check-ui.mjs && node tests/run.mjs && node tests/store.mjs` (supprimer ensuite les `tests/.t*.zip`).
- Ne jamais désactiver ni affaiblir un test. Ajouter un test de non-régression pour chaque bug corrigé.

## Données
- Connecteur MCP : aucune écriture sans l'accord explicite de l'utilisateur ; échapper apostrophes et HTML.
- Suppressions par tombstone (`tomb` / `_tomb`) pour qu'un autre appareil ne ressuscite pas l'élément ; ne pas casser la fusion par `_ts`, les sauvegardes `bkpre:` ni la sauvegarde e-mail du lundi.
- Ne jamais réécrire ni supprimer des paiements encaissés.

## Agents
Disponibles dans `.claude/agents` : `immogest-auditeur`, `immogest-testeur`, `immogest-correcteur`, `immogest-testeur-interface`, `immogest-controle-donnees`.
