# junwei-ng.com

GitHub Pages builds this site with Jekyll. Review changes in a pull request
against `master`. Merging publishes the changes. **Branches and pull requests
are public.** Keep private drafts in a local checkout outside version control.

## Publish an essay

Create `writing/_posts/YYYY-MM-DD-your-slug.md` (create the folders if needed).
Use the publication date in Tokyo and a unique lowercase hyphenated slug.

```markdown
---
title: "Your title"
---

Your opening paragraph.
```

The filename supplies the date. An optional `date` in the front matter can
specify a time and offset. Add `tags: [example]` if useful. Leave categories
unset so the folder supplies the writing category. Jekyll generates
`/writing/your-slug/`, the Writing list, archives, Atom feed and sitemap.
Keep the filename stable when editing. A future date requires a fresh build
when the post becomes due.

## Add a Japanese translation

Create `_pages/ja/your-slug.md` with `layout: single`, `lang: ja`, a date,
Japanese title, subtitle and description. Set `translation_of: /writing/your-slug/`
and `permalink: /ja/writing/your-slug/`. The homepage groups both links under
the English date. Each article links to its counterpart and has its own
canonical URL and sitemap entry. Only the English post enters the Atom feed.

## Publish a conference report

Use the same filename pattern in `_posts/`. Add the following fields alongside
the title, crediting the speakers in the article as well.

```yaml
categories: [conference-reports]
conference: "Event and year"
speaker: "Presenter · Affiliation"
```

Use `overview: true` for an event overview. For a series, use the same unique
`series` title on every chapter and number each `part` starting at 1. Set
`short_title` to the chapter name. The first part supplies the speaker line.
Keep the full title for archives, search and feeds.

## Preview privately

With Ruby and Bundler installed, run `bundle install` then
`bundle exec jekyll serve` and visit <http://127.0.0.1:4000/>.
For unpublished writing, use `writing/_drafts/your-slug.md` with the same
front matter and run `bundle exec jekyll serve --drafts`. The draft folder
is ignored by Git. Move the file into the dated posts directory when ready.

Run `bundle exec jekyll build` before review. Check the homepage, the new
article, `_site/feed.xml` and `_site/sitemap.xml`. Only commit source files.

The local fonts are Latin subsets of Inter and Lora. The Lora subset is
renamed EditorialSerif. Both licenses are in `assets/fonts/`.
