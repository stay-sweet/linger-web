# Linger — Public information

The English/Swedish website for Linger, an app for a couple's intimate life on iPhone. It follows Homefin's website (the portfolio product sites standard) in structure, in Linger's dark plum and gold. Plain HTML, shared CSS and a small language selector; no build step, external dependencies or analytics.

**Status: draft.** The repository is `stay-sweet/linger-web` (public, created 17 December 2026), but GitHub Pages is off and the domain isn't set up, so nothing is served. Before publishing (LIN-50 in linger-apple's `.floe/work.md`):

- Fill in Stay Sweet AB's registration number in both privacy policies (`[org. no.]`, `[org.nr]`) and set the date. Remove the draft notice (`<div class="draft">`) from both.
- Have counsel check the legal bases (section 10) and the open questions recorded in LIN-50.
- Drop section 5 (Purchases) and the Couple mode support section if couple mode does not ship with the first release.
- Decide the site's own copy and visual direction once the new illustrations exist. The current pictures are for private use and are not on the site.

## Pages and languages

| Page | English | Swedish |
| --- | --- | --- |
| Home | `/en/` | `/sv/` |
| Privacy policy | `/en/privacy/` | `/sv/privacy/` |
| Support | `/en/support/` | `/sv/support/` |
| Page not found | `/404.html` (both languages, served by GitHub Pages for unknown addresses) | |

`/`, `/privacy/` and `/support/` are language entry pages. They pick a language from an explicit `?lang=en` or `?lang=sv` (also `#english` or `#svenska`), then a saved choice, then the browser language, with English as the fallback. `/en/` and `/sv/` pages always keep their language. The dropdown opens the same page in the other language and saves only that explicit choice in `linger.language` in local storage; without storage, navigation still works, and without JavaScript ordinary links choose the language.

Each localized page has its own title, description, canonical URL, alternate-language metadata (`en`, `sv`, and `x-default` for the entry page) and Open Graph tags. The site is dark only, like the app; colours are custom properties at the top of `styles.css`. Update English and Swedish together and edit the HTML directly. The Swedish pages use the app's own terms (totalsträckskrypterat, Parläge, Bara för mig, iCloud-nyckelring).

**Before the app is in the App Store** the home page says "Coming soon to iPhone" ("Kommer snart till iPhone") and has no store button or Smart App Banner. **When it launches**, add `<meta name="apple-itunes-app" content="app-id=<App Store id>">` to the head of `/en/` and `/sv/`, add the App Store button and replace the availability text. Do not add the tag with a placeholder id.

`assets/app-icon.png` is the production icon (`Design/AppIcon/icon.svg` in linger-apple) rendered at 1024 px on white, the light appearance the App Store shows:

```sh
resvg --background white -w 1024 -h 1024 ../linger-apple/Design/AppIcon/icon.svg assets/app-icon.png
```

Support and privacy text follow the app's actual behaviour: end-to-end encryption in the users' own iCloud, keys in iCloud Keychain, pairing, the public catalog and app notices, couple mode, App Lock, notifications and Delete All Data (linger-apple's README). Keep them aligned as the app changes. Contact is StaySweet at `info@staysweet.dev`.

## Local preview and verification

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open `http://127.0.0.1:8000/`. Check the six localized pages at desktop and mobile widths, the language selector, browser Back, navigation and email links, and `/`, `/privacy/` and `/support/` with and without a saved language. Static checks: `node --check language.js` and `git diff --check`.

## GitHub Pages

To publish at `https://linger.staysweet.dev`, set it up like Homefin's site: the `main` branch's root through **Settings → Pages → Deploy from a branch**, `CNAME` with the custom domain, `.nojekyll`, and a `linger` DNS CNAME to `stay-sweet.github.io` with HTTPS. Publishing is the owner's decision. Set the repository's website to the domain once the site is live. Paths are root-relative for the custom domain.

The App Store listing (`Store/listing.md` in linger-apple) uses `https://linger.staysweet.dev/` (marketing), `/support/` and `/privacy/`, which pick the visitor's language.

## Git identity

Commits use the repository-local identity `Stay Sweet <info@staysweet.dev>`, like the other product sites:

```sh
git config --local user.name "Stay Sweet"
git config --local user.email "info@staysweet.dev"
```

## Project knowledge and work

Work records are in linger-apple's `.floe/` (`LIN`). Record work for this repository there. Read [AGENTS.md](AGENTS.md) before starting.
