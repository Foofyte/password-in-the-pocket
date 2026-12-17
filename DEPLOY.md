# Deploying to GitHub + Netlify

## The facts Netlify needs

| Setting | Value |
|---|---|
| **Build command** | `npm run build` (runs `node scripts/build.js`; no dependencies to install) |
| **Publish directory** | `dist` |
| Node version | 20 (set in `netlify.toml`) |
| Base directory | *(empty)* — only set one if your repo root is a parent folder, see Troubleshooting |

These are already in `netlify.toml`, so Netlify fills them in automatically.
The "build" is a validation + packaging step: it runs the 231 simulation tests, copies only
`index.html`, `404.html` and `assets/` into `dist/`, fingerprints asset URLs (`?v=hash`), and **fails the
deploy** if a file is missing, a filename's capitalisation is wrong, an external URL or inline script sneaks in,
or any test fails.

## 1. Push to GitHub

Work **inside the `PasswordInThePocket-Presentation` folder** so the firmware project is never included.

1. On github.com click **New repository**. Name it e.g. `password-in-the-pocket-presentation`.
   Leave "Add a README / .gitignore / licence" **unticked**. Click **Create repository**.
2. In a terminal:
   ```
   cd path/to/PasswordInThePocket-Presentation
   git init -b main
   git add .
   git commit -m "Password in the Pocket presentation simulator"
   git remote add origin https://github.com/<your-username>/password-in-the-pocket-presentation.git
   git push -u origin main
   ```
   (Use the HTTPS or SSH URL GitHub shows you. If asked for a password, use a Personal Access Token.)
3. Check on GitHub that you see `index.html`, `assets/`, `netlify.toml` … and **no** `.cpp` / `platformio.ini` files.

## 2. Create the Netlify site (from GitHub)

1. Sign in at https://app.netlify.com (you can use "Log in with GitHub").
2. **Add new site → Import an existing project → Deploy with GitHub**. Authorise Netlify and pick the repository.
3. The settings page should show **Build command `npm run build`** and **Publish directory `dist`** (read from `netlify.toml`). Branch: `main`.
4. Click **Deploy**. The first deploy takes about a minute. The deploy log should end with
   `ALL PASSED - 231 passed` and `dist/ ready: 10 files … all references verified`.
5. Optional: **Site configuration → Change site name** to get a friendly URL such as
   `https://password-in-the-pocket.netlify.app`.

Every later `git push` to `main` redeploys automatically; pull requests get preview URLs.

### Alternative: Netlify CLI (no GitHub connection)
```
npm install -g netlify-cli
netlify login
cd PasswordInThePocket-Presentation
npm run build
netlify deploy --dir=dist           # draft URL to check first
netlify deploy --dir=dist --prod    # publish
```
Use Git or the CLI rather than drag-and-drop, because drag-and-drop ignores the headers in `netlify.toml`.

## 3. Check the live site (2 minutes)

1. Open the URL. Hard-refresh (Ctrl/Cmd+Shift+R).
2. Open DevTools → **Console**: there should be **no red errors** and **no "blocked by Content Security Policy"** messages.
   DevTools → **Network**: every file `200`; no request leaves your own domain.
3. The splash appears, then the Dashboard. Click BTN1, hold BTN2, press **F** for full screen, run a demo.
4. Visit `/nothing-here`: you should see the custom 404 page.
5. Run the same checks locally at any time: `npm run build && npm run preview` → http://localhost:8080
   (the preview applies the same CSP header as Netlify).

## Troubleshooting

* **Repo root is a parent folder (e.g. it also contains the firmware):** in Netlify → *Site configuration → Build & deploy →
  Build settings* set **Base directory** to `PasswordInThePocket-Presentation`. Strongly preferred: make a separate repo as above.
* **Build fails with "referenced file not found (case-sensitive)":** Netlify runs on Linux where `App.js` ≠ `app.js`; fix the capitalisation.
* **Page is blank and the console mentions Content Security Policy:** in `netlify.toml` rename the header
  `Content-Security-Policy` to `Content-Security-Policy-Report-Only`, push, and send me the console message.
* **Old version still showing:** HTML is revalidated on every load and assets are fingerprinted, so a hard refresh fixes it.
* **No internet at the venue:** the site also works straight from disk — keep a copy of the folder and open `index.html`.

## Useful commands

| Command | What it does |
|---|---|
| `npm test` | 231 headless firmware-simulation checks |
| `npm run build` | tests + production build into `dist/` |
| `npm run preview` | serve `dist/` locally on :8080 like Netlify |
| `npm install --no-save jsdom && npm run verify` | load `dist/` over HTTP and verify assets, headers, 404 and boot |
