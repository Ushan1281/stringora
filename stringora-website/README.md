# Stringora – Photo to String Art

Website and web studio for turning photos into string art weaving templates.
By Genie Crafts · Android app: [Genie Strings](https://play.google.com/store/apps/details?id=com.geniecrafts.geniestrings)

## Files
| File | What it is |
|---|---|
| `index.html` | Landing page |
| `studio.html` | Stringora Studio – the web app (runs fully in the browser, no server) |
| `assets/icon.svg` | Logo icon (also the browser tab icon) |
| `assets/logo.svg` | Logo with the Stringora name |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Host on GitHub Pages
1. Sign in at github.com and click **New repository**. Name it e.g. `stringora`, set it to **Public**, and click **Create repository**.
2. On the new repo page click **uploading an existing file**.
3. Drag in **everything inside this folder** (`index.html`, `studio.html`, `README.md`, `.nojekyll` and the `assets` folder). Click **Commit changes**.
4. Go to **Settings → Pages**. Under *Build and deployment* set **Source: Deploy from a branch**, **Branch: main**, folder **/ (root)**, and click **Save**.
5. Wait 1–2 minutes and refresh. Your site will be at `https://YOUR-USERNAME.github.io/stringora/` and the studio at `.../stringora/studio.html`.

## Custom domain (optional)
1. In **Settings → Pages → Custom domain**, enter your domain (e.g. `stringora.in` or `strings.geniecrafts.in`) and save.
2. At your domain provider add DNS records:
   - Subdomain (`strings.geniecrafts.in`): a **CNAME** record pointing to `YOUR-USERNAME.github.io`
   - Root domain (`stringora.in`): **A** records pointing to `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
3. Once it works, tick **Enforce HTTPS**.

## Updating later
Open the file on GitHub, click the pencil icon (or upload a new version with the same name), then commit. The site updates in about a minute.
