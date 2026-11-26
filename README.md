# Nexora — production site

Static HTML/CSS/JS. No build step, no dependencies, no cookies, no third-party requests.

## Before you deploy (2 minutes)
Replace the placeholder domain and email everywhere:

    grep -rl "nexora.example" . | xargs sed -i 's/nexora\.example/yourdomain.com/g'

(Affects canonical/OG URLs, sitemap, robots.txt, JSON-LD, security.txt and the contact email.)
Then review privacy/ and terms/ (templates, not legal advice).

## Preview locally
    python3 -m http.server 8000   # then open http://localhost:8000

## Deploy
- **Netlify / Cloudflare Pages**: drag-and-drop this folder. `_headers` sets security + cache headers.
- **Vercel**: import the folder. `vercel.json` sets headers and clean URLs.
- **Apache / cPanel**: upload the folder contents to `public_html`. `.htaccess` forces HTTPS and sets headers.
- **GitHub Pages**: works, but it cannot set HTTP headers (the CSP `<meta>` in each page still applies). 404 page assumes the site is at the domain root.
- **Nginx**: see `deploy/nginx.conf.example`.

## After deploy
Submit `https://yourdomain.com/sitemap.xml` in Google Search Console, then test at securityheaders.com and PageSpeed Insights.

## Structure
    index.html, 404.html          pages (privacy/ and terms/ are folders)
    assets/css, js, fonts, images, icons
    robots.txt, sitemap.xml, site.webmanifest, favicon.ico   (must stay at the root)
    _headers, vercel.json, .htaccess                          (host config, root)
    deploy/nginx.conf.example     Nginx config (not served)
    .well-known/security.txt
