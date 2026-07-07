# FieldKit Instrumentation — Legal Pages (GitHub Pages)

> **This package is a starting template and is not legal advice. Hugo should review before publishing.**

Static legal site for **FieldKit Instrumentation** (Terms of Use + Privacy Policy), ready to publish
with **GitHub Pages** from a new public repository. Self-contained — no accounts, no backend, no
external fonts/CDNs, no analytics, no tracking scripts.

## Suggested repo name

```text
fieldkit-instrumentation-legal
```

## Contents

```text
index.html      Landing page with links to Terms and Privacy
terms.html      Terms of Use
privacy.html    Privacy Policy
404.html        Not-found page
.nojekyll       Tells GitHub Pages to serve files as-is (no Jekyll processing)
assets/
  styles.css    Self-contained responsive styles (no external assets)
```

## Publish with GitHub Pages

1. Create a **public** GitHub repository (suggested name `fieldkit-instrumentation-legal`).
2. Copy all files from this `fieldkit-legal-pages/` folder into the repository **root**.
3. Commit and push to the `main` branch.
4. In the GitHub repo, go to **Settings → Pages**.
5. Under **Source**, choose **Deploy from a branch**.
6. Set **Branch** to `main`.
7. Set **Folder** to `/ (root)`.
8. Save, then wait ~1–2 minutes for GitHub to publish the Pages URL.

## Expected URLs

Replace `<github-username>` with your GitHub username:

```text
TERMS_URL   = https://<github-username>.github.io/fieldkit-instrumentation-legal/terms.html
PRIVACY_URL = https://<github-username>.github.io/fieldkit-instrumentation-legal/privacy.html
```

Open both URLs in a browser and confirm they load before using them.

## What to paste into AL-07-057 after publishing

Once the pages are live (and the EAS secret `REVENUECAT_IOS_KEY` has been created by you/@devops):

```text
EAS_SECRET_REVENUECAT_IOS_KEY_EXISTS = YES
TERMS_URL   = https://<github-username>.github.io/fieldkit-instrumentation-legal/terms.html
PRIVACY_URL = https://<github-username>.github.io/fieldkit-instrumentation-legal/privacy.html
```

(Leave the RevenueCat SDK key as the `SET_IN_EAS_SECRET_REVENUECAT_IOS_KEY` marker — never paste the key value.)

## Reminders

- **No secrets** belong in this repo. It is intentionally **public**.
- **Review the wording** (effective dates, developer name, jurisdiction if you add one) before publishing.
- After publishing, add these same Terms/Privacy URLs to your **App Store Connect** app listing and the
  in-app paywall (handled by the FieldKit app work, not this repo).
- The effective date is set to `2026-07-06`; update it if you publish on a different date or revise the text.
