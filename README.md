# UnlockR (web / mobile)

A **fully in-browser** app to remove password protection from a file you own,
using the password you already know. No server, no uploads — the file is
processed entirely on your device. Runs on your phone and can be hosted free on
GitHub Pages.

> Companion to the local (laptop) version of UnlockR, which is more reliable for
> Office files.

## What works

| Format | Support | Notes |
|--------|---------|-------|
| **PDF** | ✅ Reliable | Uses `qpdf` compiled to WebAssembly. Fully offline after first load. |
| **Word / Excel / PowerPoint** | ⚠️ Experimental | Uses `officecrypto-tool` in the browser. Works for many files, not all. If one fails, use the laptop version. |

It decrypts with the **correct** password — it does not crack unknown passwords.
The optional "case variants" toggle tries a small fixed set (as-is, lowercase,
UPPERCASE, Capitalised, Title Case, swapped) for a mistyped Caps Lock — it is not
a brute-force search.

## How it's built

Single static `index.html`. The decryption engines load on demand from public
CDNs the first time you unlock a file:

- `https://cdn.jsdelivr.net/npm/@jspawn/qpdf-wasm/` (PDF)
- `https://esm.sh/officecrypto-tool` (Office)

No build step, no dependencies to install.

## Put it on GitHub + GitHub Pages

**1. Create an empty repo** on github.com (e.g. `unlockr-web`), **Public**
(required for free GitHub Pages). Don't add a README/.gitignore — this folder
already has them.

**2. Push this folder:**

```bash
cd unlockr-web
git init
git add .
git commit -m "UnlockR web: initial"
git branch -M main
git remote add origin https://github.com/<your-username>/unlockr-web.git
git push -u origin main
```

**3. Turn on Pages:** repo → **Settings** → **Pages** → under *Build and
deployment*, Source = **Deploy from a branch**, Branch = **main**, folder =
**/ (root)** → **Save**.

**4. Wait ~1 minute**, then open:

```
https://<your-username>.github.io/unlockr-web/
```

**5. (Optional) Add to Home Screen** on your phone so it behaves like an app:
open it in the browser → Share → *Add to Home Screen*.

## Updating later

```bash
git add .
git commit -m "what changed"
git push
```

Pages redeploys automatically in a minute or so.

## Notes

- First unlock downloads the PDF engine (a few MB); after that the browser caches
  it and it's instant, even offline.
- To lock the engines to fixed versions (so a future library update can't break
  the app), pin versions in the CDN URLs at the top of the `<script>` in
  `index.html`, e.g. `@jspawn/qpdf-wasm@<version>`.
- Everything is client-side, so your files and passwords never touch any server —
  including GitHub's.
