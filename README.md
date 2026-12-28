# starshipsuits

Branding and public website for Tobi's **Starship Suits**, a fursuit-making studio

Production: [starshipsuits.com](https://starshipsuits.com) — domain at Porkbun,
hosted on Netlify. Live; see **Deployment** below.

## Status

A coming-soon landing page plus three inner pages, live-ready. Built in
**Direction A, "Mission Patch"**
from `docs/02-visual-directions.html` — chosen because it is the one direction
that works before the studio has professional photography.

Direction A is not locked in. Everything visual is a CSS custom property in
`:root` plus one `@font-face` block, so moving to Direction B or C is a token
swap rather than a rewrite.

| Page | Status |
| --- | --- |
| `/` | Coming soon, with starting prices and links to the inner pages |
| `/prices/` | Commission types, single parts, add-ons and payment terms, taken from the studio's quote form (December 2026) |
| `/commissions/` | How a commission works and what to send; status "Not yet open". The quote-form link is in an HTML comment, ready to switch on |
| `/terms/` | Prices, payment and measurement terms. **Draft:** refunds and cancellation, build times, shipping, repairs and photo/character rights are still to be written |

Prices change in one place per page: the tables in `web/prices/index.html`, the
three starting prices on the home page, and the payment terms repeated on
`/terms/`. Keep them in step with the quote form.

Not yet done: the real contact route (deliberately left out rather than
invented — see the comment in `web/index.html`), and the portfolio, queue and
about pages specified in `docs/03-site-architecture.html`.

## Planning documents

Open `docs/index.html` in a browser. The set covers the brand brief, three
visual directions rendered with real type and colour, the site architecture, the
build and launch plan, and a technical profile of two competitor sites.

These are internal working documents and are **never published**. Both the
Netlify config (`publish = "web"`) and the Pages workflow stage `web/` only.

## Layout

```
web/                  the site - everything Netlify publishes
  index.html          landing page
  prices/             base prices, add-ons, payment
  commissions/        how to commission, what to send
  terms/              terms of service (draft)
  assets/css/         stylesheets
netlify.toml          publish dir, security headers, cache policy
docs/                 internal planning documents - not published
.github/workflows/    GitHub Pages staging deploy
.github/dependabot.yml
```

## Stack

Plain HTML and CSS. No framework, no build step, no backend, no server-side
state. The site is self-contained and loads no third-party scripts, fonts, or
stylesheets.

Adopting a Netlify template would change this — the templates in Netlify's
gallery are all framework-based (Astro, Next.js, Hugo) and introduce a build
step and a dependency tree. If one is adopted, update `netlify.toml`'s `command`
and `publish` accordingly, and add the matching ecosystem to
`.github/dependabot.yml`.

## Local preview

Any static file server works:

```sh
cd web && python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Deployment

**Production — Netlify.** Live at [starshipsuits.com](https://starshipsuits.com),
with DNS at Porkbun and HTTPS on. `www` redirects to the bare domain. Netlify is
connected to this repository and reads `netlify.toml`; there is no build step.

**Every push to `main` publishes to the live site**, so review changes before
merging.

**Staging — GitHub Pages.** The "Deploy staging to Pages" workflow also runs on
every push to `main` and publishes to
<https://johnzastrow.github.io/starshipsuits/>. It updates alongside production,
not ahead of it, so it is a second copy rather than a place to approve changes.

**Caching.** Fonts are cached for a year. Pages and the stylesheet are checked
for updates on every visit, so changes appear straight away. The `?v=2` on the
stylesheet links was a one-time step to replace copies cached under an earlier
one-year rule; it does not need raising for each change.

## Security notes

The site is static and public, so server-side concerns (auth, sessions, database
access, secrets) do not apply. What does:

- **Real headers come from Netlify.** `netlify.toml` sets CSP (including
  `frame-ancestors 'none'`), HSTS, `X-Content-Type-Options`, `Referrer-Policy`,
  `Permissions-Policy`, and `Cross-Origin-Opener-Policy`. GitHub Pages cannot set
  headers at all, so staging falls back to a `<meta>` CSP — which cannot express
  `frame-ancestors`, leaving staging framable. Production is the authority.
- **No third-party origins.** The CSP is `default-src 'self'`. Adding analytics,
  an embedded video, a map, or a hosted font requires widening it deliberately,
  one origin at a time — never to a wildcard. Fonts must be self-hosted.
- **A template changes this calculus.** Framework templates pull in a dependency
  tree and often load third-party assets. Review what any adopted template
  fetches at runtime before pointing DNS at it, and widen the CSP explicitly
  rather than removing it.
- **No secrets belong in this repo.** There is no server side to hold one.

## License

Source code is MIT licensed; see `LICENSE`. Brand assets — names, logos,
wordmarks, and other identity material — are not covered by that grant.
