# Quick Indo Kitchen — Recipe Website

Static recipe website for the Pinterest affiliate project, deployed on **Coolify** at https://quickindokitchen.trsilver.com
No build step, no backend. Plain HTML / CSS / JS.

## Brand
- **Name:** Quick Indo Kitchen — @quickindokitchen
- **Tagline:** Quick Indonesian & Asian dinners in 15 minutes — for busy home cooks. Fresh pins daily!
- **Colors:** chili red `#C1272D`, turmeric yellow `#F2A007`, leaf green `#2E7D32`, cream `#FFF8E7`
- **Fonts:** Poppins Bold (headings), Inter (body) via Google Fonts, system fallback

## What's inside
- `index.html` — homepage: hero (banner + logo + tagline), search/filter by board, grid of all 21 Week 1 recipes, 8 board sections, About, How it works, Affiliate Disclosure, SEO + Open Graph meta.
- `recipes/` — 21 recipe pages, one per pin (3 per day, Mon–Sun). Each has time, servings, US measurements, ingredients, steps, tips, tools, print button, related recipes, and a Pinterest Pin It link.
- `style.css` — single shared stylesheet, mobile responsive.
- `assets/logo.svg`, `assets/banner.svg` — branded SVG logo/banner used by the site. The original `.webp` logo/banner are kept locally in `assets/` for Pinterest profile use and are not pushed to GitHub.

## Week 1 recipes (21)
- **Mon:** 15-Min Nasi Goreng, Indomie-Style Mie Goreng, Chicken Satay Rice Bowls
- **Tue:** 10-Min Nasi Gila, Ayam Kecap, Spicy Peanut Noodle Bowl
- **Wed:** Tempeh & Tofu Kecap, Telur Balado, Bami Goreng
- **Thu:** Thai Basil Chicken Pad Krapow, Mongolian Beef Noodle Bowls, Spring Roll Bowls
- **Fri:** Quick Gado-Gado, Quick Soto Ayam, Tempe Mendoan
- **Sat:** Teriyaki Chicken Meal Prep Bowls, Crispy Air Fryer Tempeh, Mie Goreng Sayur
- **Sun:** One-Pot Nasi Goreng Ayam, Easy Pisang Goreng, Es Teler

## Deploy (Coolify)
1. Repo: https://github.com/TrZilver/quick-indo-kitchen (public, branch `main`, build pack `dockerfile`).
2. Coolify project `Gibzy`, app "Quick Indo Kitchen", domain https://quickindokitchen.trsilver.com, port 80.
3. The site is a static nginx site: `Dockerfile` is `FROM nginx:alpine` + `COPY . /usr/share/nginx/html`.
4. To redeploy: push to `main` on GitHub, then deploy the app in Coolify (or trigger a redeploy from the Coolify dashboard / API).
5. Use https://quickindokitchen.trsilver.com:
   - as the website link on the Pinterest profile, and
   - when joining Amazon Associates ("Your website and mobile apps").
6. Pinterest Pin It links in `recipes/*.html` point to `https://quickindokitchen.trsilver.com/recipes/<slug>.html`.

## Amazon Associates — IMPORTANT
All Amazon links on the site are **placeholders**, clearly marked
`[Amazon affiliate link - to be added]`. They currently point to Amazon
search pages (e.g. `amazon.com/s?k=rice+cooker`), **not** to affiliate links,
and there is no affiliate tag/ID anywhere on the site.

After Gilbert joins Amazon Associates:
1. Get each product's link via SiteStripe ("Get Link").
2. Replace the placeholder `amazon.com/s?k=...` URL in the relevant recipe page(s)
   with the real affiliate link, and remove the `[Amazon affiliate link - to be added]` marker for that link.
3. Keep the Affiliate Disclosure on the homepage — it already states the links are placeholders until then.

## Local preview
Open `index.html` in a browser, or serve the folder:
`python3 -m http.server --directory ~/workspace/quick-indo-kitchen 8000`
then visit http://localhost:8000/

## Not done here (by design)
- Not published to Netlify (Coolify is used instead).
- No Pinterest account created, nothing posted.
- No Amazon Associates account joined.
