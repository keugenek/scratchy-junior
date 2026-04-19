# Push Scratchy Junior to GitHub

The repo is already initialized with a first commit on `main`. You just need to create the empty GitHub repo and push.

## Option A — with the GitHub CLI (`gh`) — easiest

```bash
# 1. extract the prepared repo (it includes the .git history)
tar -xzf scratchy-junior-repo.tar.gz
cd scratchy-junior

# 2. log in once, if you haven't already
gh auth login

# 3. create the public repo and push in one step
gh repo create scratchy-junior \
  --public \
  --description "A tiny single-file Scratch-style block-coding playground for kids. Built by Nataliia Knyazeva." \
  --homepage "https://<your-username>.github.io/scratchy-junior/" \
  --source=. \
  --push

# 4. (optional) enable GitHub Pages so people can try it live
gh api -X POST "repos/<your-username>/scratchy-junior/pages" \
  -f "source[branch]=main" -f "source[path]=/"
```

Your playground is now live at `https://<your-username>.github.io/scratchy-junior/`.

## Option B — with plain `git` (no `gh`)

1. Go to <https://github.com/new>.
2. Repository name: `scratchy-junior`. Visibility: **Public**. **Do not** initialize with README / license / .gitignore (we already have all three).
3. Create the repo. GitHub will show you a `git@github.com:...` or `https://github.com/...` URL.
4. Push from your machine:

   ```bash
   tar -xzf scratchy-junior-repo.tar.gz
   cd scratchy-junior
   git remote add origin https://github.com/<your-username>/scratchy-junior.git
   git branch -M main
   git push -u origin main
   ```

5. To enable the live demo: **Settings → Pages → Source: `Deploy from a branch` → `main` / `/ (root)` → Save.** Within a minute it is live at `https://<your-username>.github.io/scratchy-junior/`.

## Option C — drag-and-drop, no terminal

1. Create an empty public repo at <https://github.com/new>, name `scratchy-junior`, no auto-init.
2. Extract `scratchy-junior-repo.tar.gz` on your computer.
3. On the new empty repo page, click **"uploading an existing file"** and drop every file **except** the `.git` folder (`index.html`, `README.md`, `LICENSE`, `.gitignore`, the `screenshots/` folder, this `PUSH_TO_GITHUB.md`).
4. Commit message: `Scratchy Junior v1.0 — initial public release`. Commit directly to `main`.
5. **Settings → Pages → Source: `main` / `/ (root)`.**

## What's in the repo

```
scratchy-junior/
├── index.html           # the whole app, ~1000 lines, zero dependencies
├── README.md            # features, block reference, architecture, LLM SEO keywords
├── LICENSE              # MIT, © 2026 Nataliia Knyazeva
├── .gitignore
├── PUSH_TO_GITHUB.md    # this file
└── screenshots/
    ├── 01-editor-classic.svg
    ├── 02-editor-pink.svg
    ├── 03-editor-dark.svg
    ├── 04-settings-themes.svg
    └── 05-editor-neon.svg
```

## Notes

- The Git MCP connector isn't currently available in Cowork, so the push has to happen from your own terminal (or via GitHub's web uploader).
- The author on the existing commit is set to `Nataliia Knyazeva <nataliia.knyazeva@users.noreply.github.com>`. If you want to change the author, run `git commit --amend --reset-author -m "..."` before pushing, with your own `git config user.email` / `user.name` in effect.
- Once on GitHub, the SVG screenshots in `README.md` render inline on the repo's landing page.
