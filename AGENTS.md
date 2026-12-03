# AGENTS.md

## Project

This is a Jekyll 4 static website for The Buckfever Underground.

Development notes are in [docs/development.md](docs/development.md).

The supported development commands are defined in [Makefile](Makefile).

Content editing categories and fields are configured in [.pages.yml](.pages.yml). When editing that file, also update the section below. A docs reference for agents for Pages CMS can be found [here](https://pagescms.org/docs/reference/).

## Content structure

The site content is organized into these Jekyll areas:

| Category | Path | Purpose and conventions |
| --- | --- | --- |
| Posts | `_posts/` | Dated news and articles. Filenames use `{year}-{month}-{day}-{title}.md`; front matter includes `title`, `categories`, and rich-text `body`. |
| Music | `_music/` | Albums and track lyrics in subfolders. Album folders contain `index.md` plus numbered track Markdown files. Front matter can include `title`, `description`, `date`, `permalink`, `image`, `bandcamp`, and `production`. |
| Pages | `_pages/` | Top-level site pages such as About, Shows, Music, Merch, Blog, Press, and Contact. Front matter includes `title` and optional `permalink`; filenames use `{primary}.md`. |
| Press | `_press/` | Press coverage in subfolders. Album overview pages use `index.md`; review child pages use fields such as `headline`, `author`, `publication`, and `time`, plus rich-text `body`. |
| Shows | `_shows/` | Individual show entries with `title`, `date`, and rich-text `body`. |
| Editing guide | `docs/content-editing.md` | Read-only Markdown guide for editors, available in Pages CMS. |
| Settings | `_config.yml` | Site-wide title, description, contact details, social usernames, and navigation configuration. |

Media managed by Pages CMS is read from `assets/images/` and served at `/assets/images/`.
Keep collection-specific grouping in the directory structure: music tracks and press reviews are grouped under matching album names.

## Make commands

Run commands from the repository root.

| Command | Purpose |
| --- | --- |
| `make` or `make all` | Install dependencies and build the production site |
| `make install` | Configure Bundler for `vendor/bundle` and install gems |
| `make upgrade` | Clean bundled gems and update dependencies |
| `make serve` or `make s` | Serve locally with trace and live reload |
| `make serve-incr` or `make i` | Serve locally with trace, live reload, and incremental builds |
| `make build` | Build the production site with `JEKYLL_ENV=production` |
| `make clean` | Remove the generated resized-image cache directory |
| `make hooks` | Link `hooks/pre-push` into `.git/hooks/pre-push` |
| `make help` or `make h` | List available Make targets |

## Working conventions

- For Markdown ordered lists, use `1.` for every item instead of manually numbering items `1.`, `2.`, `3.`, etc.
- Keep blog posts in `_posts/` named with hyphens, not underscores.
- A post category such as `categories: shows` generates a page under `_site/shows/YYYY/MM/DD/`.
- Use `_includes/image-resize.html` for explicit resized images and `_includes/image.html` for a framed image with an optional caption.
- Use Jekyll internal links for collection and page references; expect build errors for broken links.
