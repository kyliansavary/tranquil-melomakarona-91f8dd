# Working on this site

> **Retired.** The website now lives in [kyliansavary.github.io](https://github.com/kyliansavary/kyliansavary.github.io). Make all edits there.

- This repository (`tranquil-melomakarona-91f8dd`) is the only source for the website, and Netlify publishes its `main` branch. The older `savary-lesson-plans` repository is retired. Start from the latest `main`; never rebuild from a live Netlify site or an old zip.
- The site is published at tranquil-melomakarona-91f8dd.netlify.app. Ignore savary-flight-training.netlify.app.
- Slide numbers from the owner mean the numbers shown in the deck's page counter.
- After removing slides, also update: the deck's roadmap slide, "next slide" and "slide N" references, jump buttons, speaker notes, and the lesson's `n` and `k` in the `data` block of `index.html`.
- Three CFII decks in `lessons/` remove slides in code: `cfii-b` has a `CUT` list of slide ids; `cfii-a` and `cfii-c` splice by original slide number just before `DECK.start()`. The page counter shows numbers after those cuts.
- Open the changed decks in a browser and check for errors before pushing.
- New or rewritten slides: push them to a branch and show the owner first. `main` can publish straight to the live site.
- The Seminole lessons are in `maneuvers/<slug>-pa44/`. Only `assets/js/se-me-toggle.js` links to them, so a link crawl misses them; include them in checks.
- Owner rules: do not remove or change slides or pictures in the Weather and Human Factors lessons (Weather may get added slides and fact fixes). Do not cite anything cancelled. Use FAA sources, the POH and Paragon only. If something is unclear, ask; do not guess.
