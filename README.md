# ScanPro — Legal Site (Privacy Policy + Terms)

A tiny static website with ScanPro's **Privacy Policy** and **Terms of Service**, ready to host
free on **GitHub Pages**. Google Play requires a public Privacy Policy URL for your app, and a
Terms/EULA link for auto-renewing subscriptions — this gives you both.

## Files
| File | Purpose |
|------|---------|
| `index.html` | Privacy Policy (this becomes your Play Store "Privacy Policy URL") |
| `terms.html` | Terms of Service / EULA (subscription + auto-renewal terms) |
| `style.css` | Shared styling |
| `.nojekyll` | Tells GitHub Pages to serve the files as-is |

## How to publish on GitHub Pages

1. **Create a new, separate repo** on GitHub, e.g. `scanpro-legal` (Public).
2. Copy the **contents of this `legal-site/` folder** into the new repo (so `index.html` is at the repo root).
3. Commit and push:
   ```bash
   git init
   git add .
   git commit -m "Add ScanPro privacy policy and terms"
   git branch -M main
   git remote add origin https://github.com/<your-username>/scanpro-legal.git
   git push -u origin main
   ```
4. On GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
   pick branch **`main`** and folder **`/ (root)`**, then **Save**.
5. After ~1 minute your site is live at:
   - Privacy: `https://<your-username>.github.io/scanpro-legal/`
   - Terms: `https://<your-username>.github.io/scanpro-legal/terms.html`

## Where these URLs go
- **Google Play Console → App content → Privacy policy** → paste the Privacy URL.
- **Play Console → Store listing** and your **in-app paywall** → link both Privacy and Terms.
- **In the app** (subscription screen) → add tappable "Privacy Policy" and "Terms of Use" links.

## Before you go live — review these
The documents are tailored to how ScanPro currently works (on-device processing, Google AdMob ads,
Google Play subscriptions via RevenueCat, optional Firebase analytics/crash reporting). **Re-check
that this matches your final build** and update if anything changes:

- [ ] Confirm you actually ship **AdMob** (if no ads at launch, remove the ad sections).
- [ ] Confirm **RevenueCat** is used (remove if you integrate Play Billing directly).
- [ ] Confirm **Firebase Analytics/Crashlytics** are present and that the in-app toggle exists.
- [ ] Update the **"Last updated" date** if you change anything.
- [ ] Consider registering a custom domain for a more professional URL (optional).

> This is a solid, plain-English starting template covering Google Play, US (CCPA/CPRA, COPPA),
> and India (DPDP Act 2023) requirements. It is not legal advice. For a paid app handling real
> users, having it reviewed by a lawyer once is worth it.
