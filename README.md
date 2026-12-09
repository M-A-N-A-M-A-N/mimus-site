# Mimus site

Support and privacy policy pages for Mimus, served by GitHub Pages.

- `index.html`: support page (the App Store "Support URL")
- `privacy/index.html`: privacy policy (the "Privacy Policy URL", also built into the app as PRIVACY_URL).
  Generated from `docs/beta/privacy-policy.md` in the app repo by `scripts/make-privacy-page.py`; edit the Markdown there, not this file.

To move to your own domain later: add it under Settings, Pages, Custom domain. GitHub then redirects the old github.io addresses to it, so links already in the App Store and in shipped builds keep working.
