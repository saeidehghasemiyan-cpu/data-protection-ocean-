# Data Protection Ocean

A playful learning site about data protection, guided by our platypus mascot.

- **Formats** (the yellow submarine): games, videos, music, podcasts, interactive stories, comic books and flash cards.
- **Topics** (the islands): each topic opens into subtopics, and each subtopic shows all its activities in every format.
- Nickname and avatar on first visit, XP, levels and badges, encouraging pop-ups, downloads, and four languages (English, Spanish, Arabic, French).

The whole site is a single file, `index.html`, with no build step. Open it in a browser, or publish it with GitHub Pages (Settings → Pages → Deploy from branch → `main` / root).

## Adding real content

All content lives in plain lists near the top of the script in `index.html`:

- `TOPICS`: the topic islands (currently examples).
- `SUBS`: the subtopics for each topic (currently examples).
- `ITEMS`: every activity (format, topic, title, description, duration, languages). Set `files` per language, e.g. `files:{EN:'content/game-en.zip'}`, to make the download buttons serve real files.
- `ASSETS`: optional image slots for the hero picture, mascot, format art and activity covers.

Progress is stored in each visitor's own browser (localStorage).
