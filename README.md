# spellbrew-site

Public site for **Spellbrew**, the match-3 puzzle game for iPhone, iPad and Mac.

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
- Copy is deliberately factual: the game is in development and the site states that.
  Do not add an App Store link, review quotes or feature claims that the build does not
  support.

## Deploy

Served with GitHub Pages from `main`. Push to `main` and the site updates.
