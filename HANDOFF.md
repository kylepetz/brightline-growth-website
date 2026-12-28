# Handoff: Brightline Growth website

## Goal
Publish this static site to a new public GitHub repo (`brightline-growth-website`) and serve it with GitHub Pages. Domain later: brightlinegrowth.com.

## State
- Site is complete and tested at desktop (1280px) and phone (390px) widths, no horizontal scroll.
- Local git repo on `main` with one commit. No remote yet.
- Built on the Brightline Growth design system (navy `#071d3e`, lime `#86cd03`, Barlow / Barlow Condensed, square corners, no gradients/shadows/photos).

## Files
| File | Purpose |
|---|---|
| `index.html` | Home: intro, four things to check, services, how I work, price, CTA |
| `paid-media.html`, `attribution.html`, `automation.html` | One page per service |
| `contact.html` | Contact form (validation, honeypot, FormSubmit POST with reCAPTCHA, redirects to `thanks.html`) |
| `thanks.html` | Post-submit confirmation page (noindex) |
| `privacy.html` | Privacy policy (CA/CCPA section, no analytics) |
| `terms.html` | Terms of service (CA law, California courts venue) |
| `404.html` | Not-found page |
| `assets/styles.css` | All styles, tokens as CSS variables |
| `assets/*.svg` | Official logo lockups and BG mark (full color + reversed) |
| `.nojekyll` | Tells Pages to serve files as-is |

## Steps for Claude Code
1. `gh repo create brightline-growth-website --public --source . --push`
2. Enable Pages from `main` / root:
   `gh api -X POST repos/{owner}/brightline-growth-website/pages -f "source[branch]=main" -f "source[path]=/"`
3. Wait ~1 min, confirm `https://{owner}.github.io/brightline-growth-website/` returns 200 and all four pages load.
4. Submit a test through the contact form, then click FormSubmit's activation email.

## Open decisions
- **Contact email:** no address is shown on the site. Form submissions go to `hi@brightlinegrowth.com`, set in the form `action` in `contact.html`. After activating FormSubmit, you can swap the address in `action` for the random alias FormSubmit provides so the inbox isn't visible in the page source.
- **Custom domain:** live at brightlinegrowth.com (DNS at Squarespace Domains: 4 GitHub A records on @, `www` CNAME to `kylepetz.github.io`; MX and TXT records left for Google Workspace). `CNAME` file in repo. HTTPS enforced once the certificate is issued.
- **Legal review:** privacy/terms are accurate for the site as built (no analytics, pixels, or cookies). Update the privacy policy before adding any tracking.

## Known limits
- `404.html` uses root-absolute paths so it renders on any bad URL.
- Fonts are self-hosted in `assets/fonts` (Latin characters only). Two are preloaded in each page head; keep those paths in sync if a file is renamed.
