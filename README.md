[README.md](https://github.com/user-attachments/files/36086120/README.md)
# DataPilot Analytics — Website Starter

A responsive, multi-page static website for an Australia-facing digital analytics and MarTech services business. Design direction: dark modern analytics, blue/violet accents. Language: Australian English.

## Included pages
- `index.html` — Home
- `services.html` — Service catalogue
- `agency-partners.html` — White-label agency partnership page
- `industries.html` — E-commerce, SaaS and agency audiences
- `case-studies.html` — Clearly labelled illustrative project examples
- `about.html` — Company positioning
- `contact.html` — Enquiry form
- `privacy.html` — Draft privacy policy
- `terms.html` — Draft website terms

## Run locally
Open `index.html` in a browser. No build tools, framework, package installation or paid assets are required.

## Free deployment: Cloudflare Pages
1. Create a free GitHub account if you do not already have one.
2. Create a new public or private repository, e.g. `datapilot-analytics-website`.
3. Upload the contents of this folder (not the enclosing folder) to the repository root.
4. In Cloudflare, create a free account and open **Workers & Pages → Create → Pages → Connect to Git**.
5. Select the repository. Use the static HTML preset if prompted; leave the build command blank and set the output directory to `/` (repository root).
6. Deploy. Cloudflare will provide a temporary `*.pages.dev` address. A custom domain is not needed now.

Alternative: GitHub Pages can host this static site free from a repository. Enable Pages in repository settings and publish from the main branch/root.

## Required before public launch
1. **Confirm the brand.** `DataPilot Analytics` is a working name only. Check company-name availability, trademarks and domain availability before investing in the identity.
2. **Configure contact email.** In `assets/site.js`, add this line at the top, replacing the placeholder with a real monitored address:
   `window.DATAPILOT_CONTACT_EMAIL = "hello@your-real-domain.com";`
   Until configured, the form intentionally does not send or store submissions. After configuration, it opens the visitor's email application with a pre-filled message (mailto). This is not a server-side form.
3. **Legal details.** Replace temporary-brand references in Privacy and Terms pages with verified legal entity, address and privacy contact details. Have the pages reviewed by a qualified adviser.
4. **Privacy and cross-border data.** Before client access, prepare an NDA, services agreement and data-processing terms. Review Australian Privacy Act / APP 8 obligations, Indian law, subcontractor access, retention, incident response and client approval.
5. **Case studies.** Current examples are illustrative only, not client testimonials or verified outcomes. Add actual client material only with written permission and evidence.
6. **Business claims.** Add only verified credentials, certifications, team biographies, client logos and quantified results.
7. **Booking link.** If you choose Calendly or another booking tool, add the real URL to the Contact page.
8. **SEO domain settings.** After buying a domain, add canonical URLs, a domain-specific sitemap, Search Console and analytics only after the privacy/cookie approach is decided.

## Contact form behaviour
The form validates fields in the browser and uses `mailto:` after an email address is configured. It does not transmit, save or protect form data on a server. For a more reliable production form, connect a form provider (a free tier may be available) and update the form action/handling accordingly. Check provider terms and privacy settings first.

## Notes
- No premium themes, stock images, fonts, frameworks or paid plugins are used.
- All decorative dashboard values are explicitly illustrative, not client metrics.
- The site is static and does not include a CMS, login, database or backend.
- Test on mobile and desktop after deployment.


## Cloudflare Workers Builds deployment
This package is configured for the Cloudflare Worker project shown in the supplied screenshot, whose displayed name is `website`.
- `wrangler.jsonc` uses `name: "website"` to match that project. If the actual Worker name in Settings differs, change this value to match it exactly.
- Static website files are inside `public/`, and Wrangler publishes that folder only.
- Keep Workers Builds settings: Build command `None`/blank; Deploy command `npx wrangler deploy`; Root directory `/`.
