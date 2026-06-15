# Spikra website — demo build (v2: team content merged)

A fast, **statically-rendered** marketing site. Every word is real HTML in the initial
response (no JS-rendered copy), so crawlers and AI answer engines can read and quote it —
the core SEO/GEO requirement. This is a **demo / reference build** for the designer.

## What's in this version
This merges the team's **WEBSITE REMAP CONTENT** (messaging, hero, stat bar, two-layer
industry framing, vision/mission, full team roster) onto the **SEO/GEO engine** from the
earlier build (real-HTML pages, titles/meta/canonical/social tags, JSON-LD schema, FAQ,
real case studies with metrics, sitemap/robots/redirects).

**Structure decision:** we adopted the **team's new navigation/IA**
(`Zoho ▾ · AI · What We Do · About · Learn ▾ · Contact`), with 301 redirects from the old
slugs. The fourth vertical now covers **both lending (NBFC) and wealth management**.

## How it's built
[build.py](build.py) defines the shared `<head>`, header, and footer once, then writes
static HTML. Edit it and re-run:
```bash
python3 build.py            # regenerates all pages + sitemap.xml
python3 -m http.server 8080 # preview at http://localhost:8080 (serve over HTTP — clean URLs)
```

## Pages & routes (team's IA)

| Nav | Page | URL |
|---|---|---|
| (logo) | Home | `/` |
| Zoho ▾ | Overview + CRM/Books/Analytics/Flow/Contracts/Bookings | `/zoho/`, `/zoho-crm/`, `/zoho-books/`, `/zoho-analytics/`, `/zoho-flow/`, `/zoho-contracts/`, `/zoho-bookings/` |
| AI | AI on Zoho (hub) | `/ai/` (+ `/ai-agents/`) |
| What We Do | Implementation & consulting | `/what-we-do/` (301 from `/services`) |
| About | Story, vision/mission, team roster | `/about/` |
| Learn ▾ | Customer Stories · Webinars & Events | `/customer-stories/`, `/webinars-events/` |
| Contact | Book a free call | `/contact-us/` |
| — | Industry Solutions hub (Real Estate, Solar, ITES, NBFC & Wealth) | `/growth-solutions/` |
| — | Bluewaters case study · AI Event 2026 · extra add-ons | `/bluewaters/`, `/ai-event2026/`, `/design-as-a-service/`, `/lead-enrichment/`, `/training/` |

Plus `404.html`, `robots.txt`, `sitemap.xml`, `_redirects`. Assets in `assets/`.

## SEO/GEO included on every page
- Unique title + meta description, single `<h1>`, ordered headings.
- Canonical + Open Graph + Twitter tags.
- JSON-LD: `Organization` (home), `ProfessionalService` + `Person` (about), `Service`
  (what-we-do, ai, growth-solutions, product pages), `FAQPage` (home + growth-solutions),
  `Review` (customer-stories — real named testimonials, no invented ratings).
- Real case studies with hard, sourced numbers (Marathon Realty, SHARC Energy).
- Consistent header/footer, internal linking, the canonical entity line in the footer.

## ⚠️ Resolve / confirm before publishing
1. **Founder's name — DECIDE ONE.** The team doc says **"Radha Lakshmi"**; public sources
   (Zoho blog, LinkedIn) say **"Radha Rengachari."** This build uses **"Radha Rengachari"**
   for entity consistency. Pick one canonical name and use it identically on the site,
   LinkedIn, Google Business Profile, and Zoho listings. (Set it in `build.py` → `TEAM`,
   `FOUNDER_SCHEMA`, `ENTITY`, `ORG_SCHEMA`.)
2. **"Danie"** in the team roster has no role — fill it in (`build.py` → `TEAM`).
3. **Confirm the page inventory & nav labels** against the real site/Framer dashboard.
4. **Phone** `+91 75300 59991` (live WhatsApp) — keep identical everywhere.
5. **Stats:** 200+ customers · 400+ projects · 6+ countries (from the team doc) — keep current.
6. **Registered address:** JSON-LD has country + Tamil Nadu only; add the exact street/locality
   (public sources suggest Thanjavur — confirm).
7. **Booking:** the "Book a Free Call" CTA → `/contact-us/`, which has a `mailto:` placeholder.
   Swap in the live **Zoho Bookings** embed (see `<!-- DESIGNER -->` in `contact-us/index.html`).
8. **Placeholders to fill:** `/bluewaters/` (challenge/solution/result), `/webinars-events/`
   (schedule + registration), `/ai-event2026/` (date/venue or retire), the two Layer-2
   "Explore your solution" buckets (currently link to `/what-we-do/`), and real **client logos**
   for the homepage client strip.
9. **Rendering is everything:** keep it published as real HTML (the static build does this).
   If it goes back into Framer, verify "View Source" shows the words — see the SEO/GEO note.

## Apache redirect equivalents
`_redirects` is Netlify format. For Apache `.htaccess`:
```apache
Redirect 301 /services /what-we-do/
Redirect 301 /contact /contact-us/
```
