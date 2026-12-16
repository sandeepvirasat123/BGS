# BGS Industrial Solution — Stickova Adhesives website

A modern, animated, responsive website for **BGS Industrial Solution Pvt. Ltd.** and the **Stickova** adhesive range, built from *STICKOVA CATALOG.pdf*.

## Pages

| Page | What's on it |
| --- | --- |
| `index.html` | Animated hero, industries marquee, the three product families, **Smart tools** (product finder + bag calculator), best sellers, about, scroll-linked process timeline, industries, FAQ, partner CTA |
| `products/` | Full catalogue: category tabs, live search, product detail dialog (prev/next, share, compare, enquire), deep links such as `products/#ruby` |
| `about/` | Company story, stats, leadership messages, How We Work |
| `partner/` | Dealer / distributor programme, partner benefits, application form |
| `contact/` | Phone, WhatsApp, email (copy button), both offices, quote form with your enquiry list, map |
| `404.html` | Friendly not-found page |

## Features

**For visitors**
- **Enquiry list.** Add any products, set quantity and pack size, then send them all as one WhatsApp message or through the quote form. The list is saved on the visitor's device.
- **Compare.** Put up to 3 products side by side, including which jobs each one suits.
- **Product finder.** Pick the job (pools, mosaic, bus seats, laminates…) and get ranked matches.
- **Adhesive calculator.** Enter area, trowel size and wastage to get the number of 20 KG bags, and add them to the enquiry in one click.
- **Ctrl + K / "/" search** across products, pages and actions.
- **Dark mode.** Follows the system setting, with a toggle that is remembered.
- Mobile quick-action bar (Call · WhatsApp · Enquiry), floating WhatsApp button, back-to-top button with progress ring, toasts.

**Motion & design**
- Intro loader (first visit per session), word-by-word headline reveals, animated gradient blobs, rotating "Engineered for…" chip.
- Mouse-depth parallax in the hero, scroll parallax on images, 3D tilt and spotlight glow on cards, magnetic buttons, custom cursor (mouse only).
- Process timeline that fills as you scroll, animated counters, smooth page-to-page transitions (View Transitions API), header that hides on scroll down.
- Every animation is switched off for visitors with *Reduce motion* enabled.

**Technical**
- Installable PWA with offline support (`manifest.webmanifest`, `sw.js`).
- SEO: Organization and FAQ structured data, `sitemap.xml`, `robots.txt`, Open Graph tags.
- Accessible: keyboard navigation, focus states, ARIA on tabs, dialogs and accordion, skip link.

## Tech

Plain HTML, CSS and JavaScript, with no build step and no dependencies (Google Fonts: Sora + Inter).

```
index.html  404.html
products/  about/  partner/  contact/   each page is index.html in its folder (clean URLs)
products.html  about.html  …            redirects from the old .html addresses
manifest.webmanifest  sw.js  sitemap.xml  robots.txt
assets/
  css/style.css      design tokens (light + dark), components, motion
  js/data.js         ← products, contact details, FAQ, calculator rates (edit here)
  js/main.js         header/footer, theme, enquiry list, compare, search, tools, effects
  img/               optimised images extracted from the catalog + PWA icons
```

## Editing

- **Clean URLs:** each page is `<name>/index.html` with `<base href="../">`, so write links and asset paths from the site root (`products/#ruby`, `assets/img/…`). Use `./` for the home page.

- **Products, contact details, FAQ:** `assets/js/data.js`. Every page updates automatically.
- **Calculator consumption rates:** `BGS.calculator` in `data.js`. ⚠️ These are typical industry figures (3.5–7 kg/m² by trowel size), **not** from the catalog. Replace them with tested Stickova values when you have them.
- **Header / footer:** once in `assets/js/main.js` (`headerHTML` / `footerHTML`).
- **After deploying changes,** bump `VERSION` in `sw.js` so returning visitors get the new files.
- **Forms** have no backend. They open WhatsApp or the email app with the enquiry pre-filled. To store submissions, point them at Formspree or your own API.
- `sitemap.xml`, `robots.txt` and the structured data assume the domain `www.bgsindustrialsolutions.com`. Change these if the site goes live elsewhere.

## Run locally

Serve the folder with any web server (pages use folder URLs such as `/about/`, which don't work when opening files directly):

```bash
python -m http.server 8000   # then visit http://localhost:8000
```

## Deploy

It's a static site, so it works on GitHub Pages (Settings → Pages → Deploy from branch → `main` / root), Netlify, Vercel or any host.
