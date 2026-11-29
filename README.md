# jarvis_updates
Fichiers de mise à jour de JARVIS

## HAPPY 7.0 : fluidité de l’interface

Dans **Docteur PC → Fluidité de HAPPY**, le mode **Automatique** adapte les effets à l’ordinateur et les réduit si l’interface saccade durablement. Les profils **Standard**, **Équilibré** et **Léger** sont aussi sélectionnables pour la session. La voix, le moteur IA et les réglages de Windows ne changent pas.

Pour l’essayer sur les sources de `HAPPY.zip`, ferme HAPPY et extrais `updates/happy-7.0-docteur-performance.zip` dans le dossier `HAPPY` (celui qui contient `happy_web.py`). Accepte le remplacement des fichiers du dossier `web`, puis relance HAPPY. Si tu utilises la version installée, il faut reconditionner l’application à partir des sources corrigées : ce paquet n’est pas un installeur Windows.

Le fichier `updates/happy-7.0-docteur-performance.patch` permet aussi d’appliquer et de relire les changements avec `git apply` à la racine des sources de HAPPY. Les tests du choix de profil se lancent avec `node --test tests/performance.mjs` (Node.js 22.7 ou plus récent).
