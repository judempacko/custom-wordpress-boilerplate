# 🏗 Architecture & Technical Details

This project uses a containerized architecture to simplify WordPress theme development. Here is how the pieces fit together:

### 1. The Environment (Docker & wp-env)

- **WordPress Container**: A Docker container running the official WordPress image (Apache/PHP).
- **Database Container**: A dedicated MariaDB/MySQL container for data persistence.
- **Volume Mapping**: The current project directory is "mounted" directly into the WordPress container at `/var/www/html/wp-content/themes/custom-wordpress-boilerplate`. This means any change you make to a file on your machine is immediately visible to WordPress inside the container.

### 2. The Build System (Node.js & @wordpress/scripts)

- **Source Files (`src/`)**: You write modern JavaScript (ESNext) and SCSS/CSS here.
- **Compilation**: The `npm start` command watches these files and compiles them into standard JS/CSS in the `build/` directory.
- **WordPress Recognition**: The `theme.json` and standard PHP/HTML templates are read directly by WordPress.
