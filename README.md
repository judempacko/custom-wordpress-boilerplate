# Custom WordPress Block Theme Boilerplate 🚀

Un modèle professionnel et moderne pour développer des thèmes WordPress (Full Site Editing) en utilisant Docker, `wp-env`, et `@wordpress/scripts`.
_(A professional, modern boilerplate for developing WordPress Block Themes)._

---

## 📖 Documentation Détaillée (Docs)

Pour garder ce README clair, les détails techniques approfondis sont séparés par langue dans le dossier `docs/` :

**🇫🇷 Français**

- [**🏗 Architecture & Fonctionnement Docker** (`docs/fr/ARCHITECTURE.md`)](docs/fr/ARCHITECTURE.md)
- [**🚢 Déploiement & Maintenance** (`docs/fr/DEPLOYMENT.md`)](docs/fr/DEPLOYMENT.md)

**🇬🇧 English**

- [**🏗 Architecture & Docker Setup** (`docs/en/ARCHITECTURE.md`)](docs/en/ARCHITECTURE.md)
- [**🚢 Deployment & Maintenance** (`docs/en/DEPLOYMENT.md`)](docs/en/DEPLOYMENT.md)

---

## ⚡ Quick Start / Installation Rapide

Suivez ces étapes pour configurer le projet sur une nouvelle machine :

1.  **Cloner le dépôt** :

    ```bash
    git clone https://github.com/votre-nom/votre-repo.git
    cd custom-wordpress-boilerplate
    ```

2.  **Installer les Dépendances** :

    ```bash
    npm install
    ```

3.  **Télécharger WordPress (Local Core)** :

    ```bash
    npm run setup
    ```

4.  **Démarrer le Serveur Local (Docker)** :

    ```bash
    npm run env start
    ```

5.  **Lancer le Compilateur (Watcher)** :

    ```bash
    npm start
    ```

6.  **Activer le Thème** (Si WordPress ne l'a pas activé automatiquement) :
    Ouvrez un nouveau terminal et lancez la commande suivante :
    ```bash
    npx wp-env run cli wp theme activate custom-wordpress-boilerplate
    ```
    _(Alternative : Allez dans http://localhost:8888/wp-admin > Apparence > Thèmes et activez "Custom WordPress Boilerplate")._

🎉 **Le site est accessible à** : [http://localhost:8888](http://localhost:8888)

---

## 🔐 Accès Administration (Local)

- **URL Tableau de bord** : [http://localhost:8888/wp-admin](http://localhost:8888/wp-admin)
- **Identifiant (User)** : `admin`
- **Mot de passe (Password)** : `password`

> ⚠️ **Note** : Ces identifiants sont générés par `wp-env` pour le développement local uniquement.

---

## 📂 Structure du Thème (Overview)

- **`src/`** : Fichiers sources (JS, SCSS). -> Compile vers `build/`.
- **`build/`** : Fichiers statiques générés. **Ne pas modifier manuellement.**
- **`templates/` & `parts/`** : Fichiers HTML structurels du Block Theme.
- **`theme.json`** : Configuration centrale des styles (Typographie, Couleurs, Espacements).
- **`docker-compose.override.yml` & `.wp-env.json`** : Configurations du serveur Docker local.

---

**License** : ISC | **Créé pour la performance et le confort de développement.**
