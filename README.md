# Data Protection Ocean

A playful learning site about data protection, guided by our platypus mascot.

- **Formats** (the yellow submarine): games, videos, music, podcasts, interactive stories, comic books and flash cards.
- **Topics** (the islands): each topic opens into subtopics, and each subtopic shows all its activities in every format.
- IPCO contact from the platypus helper, downloads, and four languages (English, Spanish, Arabic, French).

The whole site is a single file, `index.html`, with no build step. Open it in a browser, or publish it with GitHub Pages (Settings → Pages → Deploy from branch → `main` / root).

## Adding real content

All content lives in plain lists near the top of the script in `index.html`:

- `TOPICS`: the 7 topic islands.
- `SUBS`: the subtopics for each topic (currently examples).
- `ITEMS`: every activity (format, topic, title, description, duration, languages). Set `files` per language, e.g. `files:{EN:'content/game-en.zip'}`, to make the download buttons serve real files.
- `ASSETS`: optional image slots for the hero picture, mascot, format art and activity covers.

## Progress

There is no sign-up and no points. Finished activities are saved automatically in the visitor's own browser (localStorage).

## Contact

Clicking the platypus in the bottom-right corner shows the IPCO contact: ipco.io@geneva.msf.org (set in `IPCO_EMAIL`).
