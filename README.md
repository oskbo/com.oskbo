# com.oskbo — Shared App Hub, Privacy & Legal Docs

Public repository hosting **GitHub Pages**, shared branding resources, **Privacy Policies**, **Terms of Use**, **Support**, and **Licenses** for Android and Web apps published under **`oskbo.com`**.

## Live URLs (GitHub Pages)
- **App Hub:** `https://oskbo.github.io/com.oskbo/`
- **Privacy Policy (Overview):** `https://oskbo.github.io/com.oskbo/privacy/`
- **Familjeharpan Privacy Policy:** `https://oskbo.github.io/com.oskbo/privacy/familjeharpan.html`
- **Legal & Open-Source Licenses:** `https://oskbo.github.io/com.oskbo/legal/`
- **Terms of Use:** `https://oskbo.github.io/com.oskbo/legal/terms.html`
- **Support & Contact:** `https://oskbo.github.io/com.oskbo/support/`

## Adding a New App
1. Add app icons/graphics under `docs/assets/<app-slug>/`.
2. Copy `docs/privacy/familjeharpan.html` to `docs/privacy/<app-slug>.html` and tailor its data/privacy notes.
3. Add a card for the app in `docs/index.html` and a link in `docs/privacy/index.html`.
4. Push to `main` — GitHub Actions automatically deploys `docs/` to GitHub Pages.

## Connecting `oskbo.com` or Subdomains via GoDaddy (Later)

### Option A: Connect a Subdomain (e.g. `apps.oskbo.com`) — Recommended
1. In **GoDaddy DNS Management** for `oskbo.com`, add a **CNAME** record:
   - **Type:** `CNAME`
   - **Name:** `apps`
   - **Value:** `oskbo.github.io`
   - **TTL:** Default (or 1 hour)
2. Add a file `docs/CNAME` containing `apps.oskbo.com` (or enter `apps.oskbo.com` under **GitHub Repo → Settings → Pages → Custom domain**).
3. Enable **Enforce HTTPS** once DNS propagates.
4. Your URLs automatically become `https://apps.oskbo.com/privacy/familjeharpan.html`, etc.

### Option B: Connect the Apex Domain (`oskbo.com`)
1. In **GoDaddy DNS Management** for `oskbo.com`, add four **A** records pointing `@` to GitHub Pages:
   - `185.199.108.153`
   - `185.199.109.153`
   - `185.199.110.153`
   - `185.199.111.153`
   *(Optional: also add a `CNAME` for `www` → `oskbo.github.io`.)*
2. Set `oskbo.com` in **GitHub Repo → Settings → Pages → Custom domain** and enable **Enforce HTTPS**.

## License
MIT License — see [LICENSE](LICENSE).
