# AGENTS.md (ayydany.com)

This repository contains the source code for my personal portfolio website, built with **Hexo** and my Catppuccin fork of the **Cactus** theme ([`ayydany/hexo-theme-cactus-catppuccin`](https://github.com/ayydany/hexo-theme-cactus-catppuccin), checked out locally at `../hexo-theme-cactus-catppuccin`).

## 🏗 Repository Structure

- **`source/`**: Markdown posts, pages, and static assets.
- **`themes/`**: Gitignored. Only exists while the local theme checkout is linked (see below). Never commit it.
- **`_config.yml`**: Main Hexo configuration.
- **`_config.cactus.yml`**: Site-specific theme overrides (links, social, copy). Generic theme behavior belongs in the theme repo, not here.
- **`gulpfile.js`**: Build and automation tasks.

## 🚀 Hexo Workflow

| Task | Command | Description |
| :--- | :--- | :--- |
| **Clean** | `pnpm gulp clean` | Removes `public/`, `db.json`, `node_modules/`, and `.deploy_git/`. |
| **Develop** | `pnpm gulp dev` | Runs `hexo generate -w` and `hexo server` together. |
| **Generate** | `pnpm gulp generate` | Builds the static site into `public/`. |
| **Deploy** | `pnpm gulp deploy` | Deploys to the `live` branch. Normally CI does this on push to `master`. Refuses to run while the theme is linked. |
| **New Post** | `pnpm hexo new post "Title"` | Creates a new blog post in `source/_posts/`. Prefer writing in the vault (below). |
| **Vault Sync** | `pnpm gulp vaultSync` | Syncs Obsidian vault posts with a `status` into `source/_drafts` / `source/_posts`. |
| **Preview** | `pnpm gulp preview` | Vault sync in watch mode plus `hexo server --draft`. |

## ✍️ Vault Posts

Posts synced from the Obsidian vault (`tools/vault-sync.mjs`, listed in `vault-sync.json`) are generated files: edit the vault note, not `source/_posts/<slug>.md`, or the next sync overwrites it. `source/_drafts/` is gitignored and generated. See README "Writing posts in Obsidian".

## 🗂 Projects

`source/_data/projects.json` is the only list of projects. The homepage and the Projects page both render it as cards, so don't add projects to `source/projects/index.md`.

- `category` groups the Projects page, in order of first appearance. `home: false` keeps a project off the homepage.
- `summary` is the short text on the homepage cards, `desc` the full one on the Projects page.
- `repo` (`owner/name`) adds the language, stars, forks, licence and last update. They are fetched when the site builds, so they only change on a deploy. Private repos show the site address instead.

## ✅ CI

- `.github/workflows/build.yml`: build-only check on pull requests.
- `.github/workflows/deploy.yml`: builds and deploys to `live` on every push to `master`.
- **Both workflows build with the theme's latest `master`**, not the committed pin. After `pnpm install` they run `pnpm gulp themeBump` (in the runner only; nothing is committed back). So whatever is on theme `master` ships on the next site deploy, and the committed pin only affects local builds.

## 🎨 Theme Development Loop

The theme is a dependency pinned to a commit SHA in `package.json`, but CI always builds with the theme's latest `master` (see CI above). **Theme `master` is effectively production**: it goes live on the next site deploy. So iterate locally and only merge working theme changes:

1. **Link** the local checkout: `pnpm gulp themeLink`
   - Creates the gitignored symlink `themes/cactus -> ../hexo-theme-cactus-catppuccin`. Hexo prefers `themes/<name>/` over `node_modules/hexo-theme-<name>/`, so the local theme overrides the pinned one. `package.json` and the lockfile are not touched.
   - Set `THEME_DIR=/path/to/checkout` if the theme lives elsewhere.
2. **Develop**: `pnpm gulp dev`, then edit files in the theme repo. Watch mode picks up theme changes.
3. **Verify the theme** in its own repo: `pnpm test` and `pnpm lint`.
4. **Commit and push** the theme changes from the theme repo, using its own branch/PR flow.
5. **Unlink**: `pnpm gulp themeUnlink`
6. **Optional: refresh the local pin** with `pnpm gulp themeBump` so local builds match what CI deploys. Defaults to the theme's remote `master`; `THEME_REF=<branch-or-full-sha>` picks another. Commit `package.json` and `pnpm-lock.yaml` together as one `chore(theme): ...` commit. CI doesn't need this.
   - To publish a theme change, push any commit to site `master` or run the Deploy workflow manually (`gh workflow run deploy.yml`).

Rules for agents:
- Don't make pin commits just to get a theme change deployed. CI already uses the latest theme.
- Never commit `themes/` and never deploy while linked (the `deploy` task enforces this).
- Check `test -L themes/cactus` before assuming which theme build is in use.
