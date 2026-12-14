# Publishing the Sendvago public GitHub presence

## 1. Create a new PUBLIC repository

While signed in as `mralaoui`, visit https://github.com/new and create a public repository named `sendvago`. Do not publish the private Sendvago application code. Select **Add a README** only if you intend to replace it with the supplied README.

## 2. Upload the files

Use **Add file → Upload files** in the repository and upload `README.md`, `index.html`, and `.nojekyll`. You can also upload `PUBLISHING.md`, though it is not necessary for the site.

## 3. Enable GitHub Pages

Open **Settings → Pages → Build and deployment**. Select **Deploy from a branch**, then select the default branch (`main`) and folder **/(root)**. Save. GitHub will display the publication status and public site URL once deployment succeeds. A typical URL is `https://mralaoui.github.io/sendvago.com/` but **verify it in Settings → Pages** before sharing.

## 4. Verify

Check mobile navigation, all outbound links, factual product details, legal claims, and feature availability. The preview dashboard is deliberately labelled illustrative and is NOT a screenshot of the live app.

## 5. Optional improvements

- Replace the CSS placeholder S mark with the actual approved Sendvago image assets, without redrawing the official symbol.
- Add approved product screenshots with demo data only.
- Add a verified contact email and direct links to published privacy, terms, and pricing pages.
- Consider a separate `docs.sendvago.com` subdomain if public documentation becomes a priority.

## Important

Never put Supabase keys, Meta access tokens, environment files, production phone numbers, private user exports, admin paths, or unapproved partnership statements in this repository.

## Branding
Before publishing, add the approved `Sendvago-logo-original-transparent.png` to the `assets/` folder. The original file could not be copied from the Library in this session. No substitute logo was created.
