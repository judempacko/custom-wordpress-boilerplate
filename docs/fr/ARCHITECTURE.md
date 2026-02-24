# 🏗 Architecture et Détails Techniques

Ce projet utilise une architecture conteneurisée pour simplifier le développement de thèmes WordPress. Voici comment les différentes pièces s'assemblent :

### 1. L'Environnement (Docker et wp-env)

- **Conteneur WordPress** : Un conteneur Docker exécutant l'image officielle de WordPress (Apache/PHP).
- **Conteneur de Base de Données** : Un conteneur MariaDB/MySQL dédié pour la persistance des données.
- **Mapping de Volume** : Le répertoire actuel du projet est "monté" directement dans le conteneur WordPress dans le dossier des thèmes (`/var/www/html/wp-content/themes/custom-wordpress-boilerplate`). Cela signifie que toute modification apportée à un fichier sur votre machine est immédiatement visible pour WordPress à l'intérieur du conteneur.

### 2. Le Système de Compilation (Node.js et @wordpress/scripts)

- **Fichiers Sources (`src/`)** : C'est ici que vous écrivez votre code JavaScript moderne (ESNext) et votre SCSS/CSS.
- **Compilation en direct** : La commande `npm start` surveille (watch) ces fichiers et les compile automatiquement en JS/CSS natif dans le répertoire `build/`.
- **Intégration WordPress** : Le fichier `theme.json` (qui gère l'interface FSE) et les modèles PHP/HTML classiques (`templates/`) sont lus et traités directement par WordPress.
