# Tough Old Men

Static site for tougholdmen.com (Option B, "Field Guide"), served by the Cloudflare Worker `tougholdmen-com` (static assets only; see Hosting below).

- `site/` — the published site: plain HTML and one stylesheet (`assets/css/site.css`), no build step
- `site/assets/` — `css/`, `js/` (menu toggle, join-form mailto), `fonts/`, `img/`, `logo/`
- `source/raw/` — archived Wayback Machine HTML of the original 2014 site (reference only; the old build script was removed because it would overwrite the redesigned pages)
- `prototypes/` — the three design concepts (A Summit, B Field Guide, C Poster) used to choose the direction
- Preview: `python3 -m http.server 8765 -d site`, or `npx wrangler@4 dev` to match Cloudflare (trailing-slash redirects, `_headers`, the 404 page)

Pages keep their original URLs (`/adventure-story/`, `/join/`, `/contact/`, `/privacy-policy/`, `/terms-of-use/`) and add `/adventures/`, `/events/`, `/salute/`. There is no store at launch.

## Hosting (Cloudflare Workers)

`wrangler.toml` publishes `site/` as is: no build step and no Worker code. Workers Builds deploys it from this repository:

| Setting | Value |
| --- | --- |
| Build command | (none) |
| Deploy command | `npx wrangler@4 deploy` (main) |
| Non-production branch deploy command | `npx wrangler@4 versions upload` (each branch gets a preview URL) |
| Custom domain | `tougholdmen.com`, added in the dashboard (not in `wrangler.toml`, so deploys never touch it) |

- `www.tougholdmen.com` redirects to `https://tougholdmen.com/` with a zone Redirect Rule, as GitHub Pages did.
- `site/_headers` sets cache times for fonts and images; Cloudflare reads it and doesn't serve it. `site/404.html` is the not-found page.
- URLs: `html_handling = "auto-trailing-slash"`, so `/join` answers 307 to `/join/`.
- Observability is off, so there are no request logs.
- Rolling back: `npx wrangler@4 rollback`, or pick an earlier version under the Worker's Deployments.

## Before launch

- Fonts are free stand-ins: League Gothic (for Trade Gothic) and Figtree (for Gotham). License web versions of the real fonts.
- `/events/` and `/salute/` contain sample placeholder slots.
- The Join form posts to Buttondown (list: tougholdmen) with name and postal code saved as subscriber metadata. Confirm in Buttondown that open and click tracking are off.
- Signup forms send optional interest checkboxes as Buttondown tags (`interest-rides`, `interest-events`, `interest-gear`, `interest-stories`). Set Buttondown's post-subscribe redirect to `https://tougholdmen.com/thanks/`.
- Analytics: Cloudflare Web Analytics (cookieless), already described in the privacy policy. If the domain is not proxied through Cloudflare, add the beacon snippet to every page.
