# Ghost Overlay Legal Static Site

This standalone directory holds the public static legal & support pages required for App Store Review:

- `index.html`
- `privacy.html` (multi-language, defaults to English)
- `terms.html` (multi-language, defaults to English)
- `support.html`

## Recommended Deployment (Keeping Main Source Private)

1. Create a separate **public** GitHub repository named `ghost-overlay-legal` under `https://github.com/dongyiwei123/ghost-overlay-legal`.
2. Copy the files inside `legal-pages/` (`index.html`, `privacy.html`, `terms.html`, `support.html`) to the root of that public repo and push to `main`.
3. In GitHub repo **Settings → Pages**, set Source to `Deploy from a branch` (`main` / `(root)`).
4. Your live HTTPS URLs will match `src/config/legal.ts` automatically:
   - `https://dongyiwei123.github.io/ghost-overlay-legal/privacy.html`
   - `https://dongyiwei123.github.io/ghost-overlay-legal/terms.html`
   - `https://dongyiwei123.github.io/ghost-overlay-legal/support.html`
