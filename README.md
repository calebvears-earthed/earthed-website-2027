# Earthed High Voltage — website

Static site. No build step.

## Files
- `index.html` — homepage
- `projects.html` — projects
- `home-energy.html` — Earthed Energy residential page
- `support.js` — rendering runtime (loads React from a CDN)
- `img/` — compressed images
- `vercel.json` — clean URLs + cache headers

## Deploy (GitHub → Vercel)
1. Upload the contents of this folder to the repo root.
2. In Vercel: Add New Project → import the repo → Framework preset: **Other** → Deploy.
3. Custom domain: Vercel → Project → Settings → Domains → add `earthedhv.au` and `www.earthedhv.au`.
   At your DNS host add:
   - A record  @   → 76.76.21.21
   - CNAME     www → cname.vercel-dns.com

## Contact
The homepage contact block links to calebvears@earthedhv.au and 0433 839 284, with a button that copies the email address. No third-party form service or secret is required.
