# 🚢 Stratégie de Déploiement et Maintenance

### 1. Le Processus de Déploiement : De Local à Production

Lorsque vous êtes prêt à déployer votre thème sur un site en production public (ex: OVH, Kinsta, Hostinger) :

1.  **Compiler les Assets Finaux** : Arrêtez le "watcher" `npm start` dans votre terminal et lancez une compilation propre :
    ```bash
    npm run build
    ```
2.  **Préparer le Dossier du Thème** :
    Seul le thème lui-même doit être envoyé en production. Préparez un fichier `.zip` ou un transfert FTP de votre dossier courant en **IGNORANT les fichiers de développement**.
    - **À INCLURE** : `build/` (Les assets compilés), `templates/`, `parts/`, `patterns/`, `theme.json`, `style.css`, `index.php`.
    - **À EXCLURE** : L'environnement local et les sources (`src/`, `core/`, `node_modules/`, `.wp-env.json`, `package.json`, `package-lock.json`).
3.  **Envoi au Serveur** : Uploadez ce dossier allégé sur votre hébergement WordPress de production, dans le répertoire `/wp-content/themes/custom-wordpress-boilerplate/`.

> **Note** : En production, vous n'utilisez généralement **PAS** Docker ou `wp-env`. Votre hébergeur fournit déjà PHP et la base de données (MySQL).

### 2. Maintenance de la Base de Données et Synchronisation

Étant donné que votre environnement de développement local utilise une base de données Docker temporaire, **le contenu (articles, pages) ne doit pas être synchronisé via Git ou vos déploiements.**

**Workflow Recommandé (Séparation des Processus)** :

- **Code (Mises à jour du thème)** : Le code voyage toujours de **Local -> Production**. (Vous codez localement, effectuez un `npm run build`, et uploadez les fichiers).
- **Contenu (Mises à jour de la Base de Données)** : Si vous avez besoin de contenu réel pour tester vos designs en local, vous devez cloner la base de données de **Production -> Local**. Vous pouvez utiliser des extensions de migration (comme _WP Migrate DB_, _All-in-One WP Migration_, ou _Duplicator_) sur le site en ligne pour exporter la base de données et l'importer dans votre administration locale `http://localhost:8888/wp-admin`.
- **N'envoyez jamais votre base de données locale vers la production** pour éviter d'écraser de vraies données utilisateurs ou de nouveaux articles publiées entre temps.

---

## 🛠 Scénarios de Maintenance Courants

Pour vous guider dans le quotidien de la vie du projet, voici comment réagir face aux situations de maintenance classiques.

### Scénario A : Modifier le design (CSS/HTML/JS)

_Problème : Le client demande de changer la couleur principale ou l'agencement d'un modèle._

1.  **Local** : Modifiez `theme.json`, `style.scss` ou les fichiers HTML dans `templates/`.
2.  **Compilation** : Vérifiez le résultat sur `localhost:8888` puis lancez `npm run build`.
3.  **Production** : Envoyez uniquement les fichiers modifiés de votre dossier `custom-wordpress-boilerplate/` vers le serveur distant (via FTP ou un pipeline Git). La base de données de production reste intacte.

### Scénario B : Tester avec du "vrai contenu"

_Problème : Votre site local est vide, et vous avez besoin des vrais textes/images du client pour coder une nouvelle page._

1.  **Production** : Installez une extension comme _WP Migrate_ ou _Duplicator_ sur le site en ligne.
2.  **Export** : Créez un export complet de la base de données (et du dossier `/uploads` si nécessaire).
3.  **Local** : Connectez-vous à `localhost:8888/wp-admin`, utilisez le même outil pour importer ce fichier.
4.  Vous pouvez maintenant coder avec un contenu 100% réaliste, en toute sécurité.

### Scénario C : Ajouter une fonctionnalité requérant des configurations (Ex: ACF, Nouveaux Plugins)

_Problème : Vous ajoutez un plugin (ex: formulaire de contact) ou des champs personnalisés qui modifient la base de données._

1.  **Local** : Installez le plugin en local, configurez vos champs ou votre formulaire.
2.  **Code** : Intégrez l'affichage de ces champs dans vos `templates/` ou `src/`.
3.  **Production (Déploiement)** :
    - Poussez votre code mis à jour (le thème).
    - **Manuellement en Prod** : Connectez-vous sur la production, installez/activez le même plugin, et re-créez la configuration (ou utilisez la fonction d'export/import JSON native de plugins comme ACF).
    - _Ne copiez pas toute la base locale vers la prod !_

### Scénario D : Mise à jour de WordPress ou des Plugins critiques

_Problème : Une faille de sécurité nécessite de mettre à jour le cœur de WordPress._

1.  **Option 1 (Direct en Prod)** : Si le site est classique, utilisez la mise à jour automatique de l'interface d'administration en production après avoir fait une sauvegarde.
2.  **Option 2 (Risqué/Testé)** : Si vous avez un doute sur la compatibilité avec votre thème, basculez d'abord la version locale dans `.wp-env.json` (`"core": "nouvelle_version.zip"`). Testez. Si votre thème survit, effectuez la mise à jour en production.
