# 万億 — support site

Support and privacy pages for the 万億 iPhone app.

This lives in its own **public** repo so that GitHub Pages can serve it for free while the
app source stays private. (Publishing Pages from a private repo works only on GitHub Pro
or higher.)

## Publishing

From this directory:

```bash
git init -b main
git add .
git commit -m "Support and privacy pages"
gh repo create manoku-support --public --source=. --push
```

Then enable Pages — Settings ▸ Pages ▸ Source: `main`, folder `/ (root)` — or:

```bash
gh api -X POST repos/tomriley/manoku-support/pages -f "source[branch]=main" -f "source[path]=/"
```

The site appears at `https://tomriley.github.io/manoku-support/` within a minute or two.

## URLs for App Store Connect

| Field | URL |
|---|---|
| Support URL | `https://tomriley.github.io/manoku-support/` |
| Privacy Policy URL | `https://tomriley.github.io/manoku-support/privacy.html` |

Check both load in a browser before submitting — App Review rejects a support URL that 404s.

## Keeping it accurate

The privacy policy states that the app makes **no network requests** and collects nothing.
If a future version fetches live exchange rates, this policy must be updated before that
version ships, along with the App Privacy answers in App Store Connect.
