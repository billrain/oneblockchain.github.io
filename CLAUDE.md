# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A Jekyll static blog site built on the "Mug" theme (originally from
github.com/nandomoreirame/mug). Content lives in `source/`, which Jekyll
builds into `_site/`.

## Commands

Ruby/Jekyll are not preinstalled in this environment — `bundle install` is
required before any of the commands below will work, and uses Jekyll 2.5.3
(old; requires a compatible Ruby, e.g. via rbenv/rvm).

```
bundle install                # install gems (jekyll 2.5.3, sass, rake)
bundle exec jekyll serve      # serve locally at localhost:4000/mug (baseurl is "/mug")
bundle exec jekyll build      # build the site into _site/
rake                          # default task: generate + publish to gh-pages (see below)
rake generate                 # build source/ -> _site/ only
rake post title="My Title"    # scaffold a new post in source/_posts/
rake page name="contact.md"   # scaffold a new page in source/
```

`rake publish` (aliased as the default `rake` task) builds the site, then
force-pushes the `_site/` contents to the `gh-pages` branch of
`GITHUB_REPONAME` (set in `Rakefile`). Treat this as a real deploy — never
run `rake` or `rake publish` without explicit user confirmation, since it
force-pushes to a remote branch.

There is no test suite or linter configured in this repo.

## Architecture

- `_config.yml` — Jekyll config. `source: source`, `destination: _site`,
  `baseurl: "/mug"`. Site-wide variables (title, author, disqus shortname,
  google_analytics id, etc.) are defined here and referenced throughout
  templates as `site.*`.
- `source/_layouts/` — `default.html` (base HTML shell, wraps everything),
  `post.html` and `page.html` (both extend `default` via front-matter
  `layout: default`).
- `source/_includes/` — partials pulled into layouts via `{% include %}`:
  `head.html` (meta tags, SEO title/description logic, GA snippet),
  `header.html`, `footer.html`, `article.html`, `pagination.html`,
  `comments.html` (Disqus, gated on `site.comments`), `search.html`,
  `github-corner.html`.
- `source/_plugins/strip.rb` — custom Liquid tag `{% strip %}...{% endstrip %}`
  that collapses multiple blank lines in rendered output; wraps the entire
  `default.html` layout.
- `source/_scss/` — Sass source, compiled via `jekyll-sass-converter` into
  `css/main.css` (compressed). `source/css/main.scss` is the entry point and
  controls import order: placeholders → reset → bourbon → base → variables →
  mixins → base → layout → icons → syntax-highlighting. `_scss/bourbon/` is
  the vendored Bourbon Sass mixin library — treat as third-party, don't
  hand-edit.
- `source/_posts/` — blog posts as Markdown with YAML front matter
  (`layout: post`, `title`, `permalink`, `date`, `categories`, `tags`,
  `comments`). Filename convention: `YYYY-MM-DD-slug.md`.
- `source/search.json` (`layout: null`) — generates a JSON index of all
  posts at build time, consumed client-side by
  `source/js/jekyll-search.min.js` for the search box in `_includes/search.html`.
- Permalinks follow `/:categories/:year/:title/` (set in `_config.yml`).
- `Rakefile` contains helper Ruby functions (`mount_slug`, `str_clean`,
  `strtag`) used by the `post`/`page` rake tasks to slugify titles and
  format tag/category YAML lists.

## Notes

- `_layouts/default.html` currently emits `<meta name="robots" content="noindex">`
  and `<meta name="googlebot" content="noindex">` — these are theme
  boilerplate meant to be removed before a real deploy (see README), so
  don't treat their presence as a bug to silently "fix" unless asked.
- `_config.yml`'s `exclude` list controls what Jekyll omits from the build
  (Gemfile, README, node/gulp/bower artifacts, etc.) — update it if adding
  new non-content tooling files at the repo root.
