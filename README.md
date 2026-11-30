# Marwah Bakoor — personal site

A static site with no build step. It runs on GitHub Pages as is.

```
index.html              the whole site (layout, animations, English and Arabic text)
articles/
  articles.json         which articles to show, plus an optional note above the list
  en/<slug>.md          one file per article, in English
  ar/<slug>.md          the same article in Arabic
```

## Add an article

1. Pick a slug: lowercase letters, numbers and hyphens, for example `my-first-post`.
2. Create `articles/en/my-first-post.md`:

   ```markdown
   ---
   title: My first post
   date: 2026-12-01
   topic: Backend
   summary: One sentence that shows under the title in the list.
   ---

   Your article in Markdown.

   ## A section heading

   Text with `inline code`, **bold**, *italic* and [a link](https://example.com).

   ```
   code blocks work too
   ```
   ```

3. Optionally add `articles/ar/my-first-post.md` with the Arabic version. An article
   only appears in a language that has its own file.
4. Add the slug to the `articles` list in `articles/articles.json`.
5. Commit and push. The site updates in about a minute.

The list is sorted by `date`, newest first. Reading time is worked out from the
word count; add `minutes: 7` to the front matter to set it yourself.

Supported Markdown: `##` and `###` headings, paragraphs, fenced code blocks, inline
code, bold, italic, links, images, bullet and numbered lists, and blockquotes.

## Remove the placeholder note

Delete the `note` block from `articles/articles.json` once the real articles are in.

## Preview locally

Browsers block loading the article files when `index.html` is opened directly, so run
a small local server from this folder:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Article links

Each article has its own link: `https://<site>/#<slug>`, for example `/#my-first-post`.
