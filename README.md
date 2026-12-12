# spellbrew-site

Public site for **Spellbrew**, the match-3 puzzle game for iPhone and iPad.

Static HTML, no build step, no dependencies. Open `index.html` directly or serve the
folder with `python3 -m http.server`.

```
index.html      landing page (hero, screenshots, features)
support.html    contact and FAQ
privacy.html    privacy policy
assets/         web-sized screenshots exported from the game, plus icons
```

## Editing

- The palette in `index.html` mirrors the game's `Theme.swift`: ink `#0f0b09`,
  deep wood `#24160d`, brass `#c79a4a`, bright brass `#f2d184`, ember `#ed823d`,
  parchment `#e8d6b3`.
- Screenshots in `assets/` are downscaled JPEGs (760 px phone, 1100 px iPad) exported
  from the game's own captures. Re-export rather than committing full-resolution PNGs.
- Copy is deliberately factual. Do not add an App Store link, review quotes or feature
  claims the build does not support. The app is **iPhone and iPad only** (`UIRequiresFullScreen`,
  no Apple-silicon Mac build), so the site must not say "and Mac" — it did until 2026-12-12.
- **At launch, three edits** turn the site from "coming" to "here": the `<p class="status">`
  line, the footer sentence, and a store link on the hero, in the shape the sibling sites
  use — `<a href="https://apps.apple.com/app/id6846308751">Get Spellbrew on the App Store</a>`.
  The id is the app's real App Store id; the URL 404s until the app is released, which is
  why it is not on the page yet.
- The privacy policy's **Network access** section is precise on purpose: the game makes no
  requests, but StoreKit does, so the policy says which of the two talks to Apple. Do not
  shorten it back to "no network requests".

## Deploy

Served with GitHub Pages from `main`. Push to `main` and the site updates.
