Pingala Software website v19 (LIVE version)
===========================================
Use this version only for www.pingalasoftware.com. It is open to Google.
Use the DEMO version for pingalademosite.netlify.app.

PART 1: UPLOAD (does not change the current site)
1. On github.com create a NEW public repository named yourusername.github.io (tick "Add a README").
   Do not upload into the old website's repository: Vercel publishes from it.
2. Add file > Upload files: drag in the six folders (ar, assets, brand, downloads, en, og). Commit changes.
3. Add file > Upload files again: drag in all the loose files. Commit changes.
   (GitHub accepts 100 files at a time, so two uploads are needed.)
4. Settings > Pages: Deploy from a branch, main, / (root), Save.
5. Open https://yourusername.github.io and test the site.

PART 2: MOVE THE DOMAIN (only after testing)
1. Settings > Pages > Custom domain: www.pingalasoftware.com, Save. (pingalasoftware.com will forward to it.)
2. Cloudflare > DNS > Records: take a screenshot of the full list first.
3. Delete only the A, AAAA or CNAME records for pingalasoftware.com (@) and www. Leave MX and TXT alone (email).
4. Add, each set to "DNS only" (grey cloud):
   A      @    185.199.108.153
   A      @    185.199.109.153
   A      @    185.199.110.153
   A      @    185.199.111.153
   CNAME  www  yourusername.github.io
5. Settings > Pages: tick "Enforce HTTPS" when it becomes available (can take up to 24 hours).
6. Submit https://www.pingalasoftware.com/sitemap.xml in Google Search Console.
To go back: restore the old records from the screenshot.

Good to know
- Page text is saved inside each page and in app.js, so wording changes need a new build.
- _headers and _redirects are used by Netlify only. GitHub Pages ignores them.
