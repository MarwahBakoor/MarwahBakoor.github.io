personal blog: https://marwahbakoor.github.io

## Recent reads

Articles (and books, when you want them) live in `reads/reads.json`. To add one, copy an entry in `reads` and change it:

- `type`: `"book"` or `"article"`
- `status`: add `"reading"` for a book you're in the middle of (it's pinned to the top); leave it out otherwise
- `date`: when you read it, `"2026-12"` or `"2026-12-04"`; newest shows first, grouped by year
- `link`: optional page for the book or the article itself
- `source`: optional, for articles: the site or publication, like `"Joel on Software"`
- `en` / `ar`: `title`, `author` and `opinion` in each language. Anything missing in `ar` falls back to the English, so English-only titles only need writing once.

Inside an `opinion`, separate paragraphs with a blank line (`\n\n` in the JSON). A paragraph that is only `:::demo NAME` shows an animation there. Available names: `problem`, `control`, `buffer`, `drop`, `http2`. The first paragraph is the preview; everything after it opens with "Read more".

The page shows 10 at a time with a "Show more" button. The Book/Article tags and the All / Books / Articles filter only appear once the list has both books and articles.

An optional `note` at the top of the file (`{"en": "...", "ar": "..."}`) shows a line under the heading.
