# 🚢 Deployment and Maintenance Strategy

### 1. The Deployment Process: From Local to Production

When you are ready to deploy your theme to a live production site (e.g., OVH, Kinsta, WP Engine):

1.  **Build Final Assets**: Stop the `npm start` watcher and run:
    ```bash
    npm run build
    ```
2.  **Prepare the Theme Folder**:
    The only part of this project that gets uploaded to production is the theme itself. You need to create an archive (e.g., `.zip`) of your current folder but **EXCLUDE developmental files**.
    - **INCLUDE**: `build/` (The compiled UI assets), `templates/`, `parts/`, `patterns/`, `theme.json`, `style.css`, `index.php`.
    - **EXCLUDE**: `src/`, `core/`, `node_modules/`, `.wp-env.json`, `package.json`, `package-lock.json`.
3.  **Upload to Server**: Upload your prepared theme folder to your live WordPress instance under `/wp-content/themes/custom-wordpress-boilerplate/`.

> **Note**: In production, you typically do NOT use Docker or `wp-env`. The live hosting server already provides PHP and the Database.

### 2. Database Maintenance & Content Synchronization

Because your local development uses a temporary Docker database, **content (posts, pages, products) should not be synced via git or deployments.**

**Recommended Workflow (Separation of Concerns)**:

- **Code (Theme updates)**: Always flows from **Local -> Production**. (You edit locally, `npm run build`, and push files).
- **Content (Database updates)**: If you need real content to test your designs locally, you should pull the database from **Production -> Local**. You can use migration plugins (like _WP Migrate DB_, _All-in-One WP Migration_, or _Duplicator_) to export the live database and import it into your local `http://localhost:8888/wp-admin`.
- **Never push your local database to production** to avoid overwriting live user data or new posts.

---

## 🛠 Common Maintenance Scenarios

To guide you through the lifecycle of the project, here is how to handle typical maintenance situations.

### Scenario A: Modifying the Design (CSS/HTML/JS)

_Challenge: The client requests a main color change or a template layout adjustment._

1.  **Local**: Edit `theme.json`, `style.scss`, or the HTML files in `templates/`.
2.  **Build**: Verify the output on `localhost:8888`, then run `npm run build`.
3.  **Production**: Upload only the modified files from your `custom-wordpress-boilerplate/` folder to the live server (via FTP or a Git pipeline). The production database remains untouched.

### Scenario B: Testing with "Real Content"

_Challenge: Your local site is empty, and you need the client's actual texts/images to code a new page accurately._

1.  **Production**: Install a migration plugin like _WP Migrate_ or _Duplicator_ on the live site.
2.  **Export**: Create a full export of the database (and the `/uploads` folder if needed).
3.  **Local**: Log into `localhost:8888/wp-admin` and use the same tool to import that file.
4.  You can now code safely with 100% realistic content.

### Scenario C: Adding Features Requiring DB Configurations (e.g., ACF, New Plugins)

_Challenge: You add a plugin (e.g., Contact Form) or custom fields that alter the database structure/settings._

1.  **Local**: Install the plugin locally, configure your fields or forms.
2.  **Code**: Integrate the display of these fields into your `templates/` or `src/`.
3.  **Production (Deployment)**:
    - Push your updated code (the theme).
    - **Manually on Prod**: Log into the production dashboard, install/activate the same plugin, and recreate the configuration (or use the plugin's native JSON Export/Import feature like ACF does).
    - _Do not push your entire local database to production!_

### Scenario D: Updating WordPress Core or Critical Plugins

_Challenge: A security patch requires updating WordPress core._

1.  **Option 1 (Direct on Prod)**: For standard sites, use the built-in automatic updater in the production dashboard after taking a backup.
2.  **Option 2 (Safe Testing)**: If you doubt compatibility with your theme, first change the local version in `.wp-env.json` (`"core": "new_version.zip"`). Test your theme. If no layout breaks, perform the update on production.
