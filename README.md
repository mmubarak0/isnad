# ISNAD Landing Page

Responsive bilingual Arabic/English landing page.

## Publish at isnad.ki2kid.me
1. Create a public GitHub repository named `isnad` under `mmubarak0`.
2. Upload the contents of this folder to the repository root.
3. In Settings → Pages, choose Deploy from a branch → `main` → `/ (root)`.
4. Set the custom domain to `isnad.ki2kid.me`.
5. In Namecheap Advanced DNS for `ki2kid.me`, add:
   - Type: CNAME
   - Host: `isnad`
   - Value: `mmubarak0.github.io`
   - TTL: Automatic
6. After GitHub verifies DNS and provisions the certificate, enable Enforce HTTPS.

## Before publishing
Replace `hello@ki2kid.me` and the `https://wa.me/` link in `index.html` with your official contact details.
