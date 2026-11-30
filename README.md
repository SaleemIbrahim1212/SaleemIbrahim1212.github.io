# SaleemIbrahim1212.github.io

Source of the personal website of Saleem Ibrahim.

The site is built with [Jekyll](https://jekyllrb.com/) and [Bulma](https://bulma.io/). It is adapted from the [website of Alex Hernandez-Garcia](https://github.com/alexhernandezgarcia/alexhernandezgarcia.github.io), who invites others to fork it, and keeps the same licence notice (CC BY-NC-SA 4.0) and a credit in the footer.

## Where things are

| To change... | Edit... |
| --- | --- |
| Name, tagline, description, site address | `_config.yml` |
| Home page (bio, research, contact) | `index.md` |
| Photo on the home page | add a square photo to `assets/images/` and set `image:` at the top of `index.md` |
| About me | `_pages/about.md` |
| CV | `_pages/cv.md` |
| PDF of the CV | save it as `assets/pdf/cv.pdf` and uncomment `cv_pdf` in `_config.yml` |
| Projects | one file per project in `_projects/` (images in `assets/images/projects/`) |
| Other projects list | bottom of `_pages/projects.md` |
| Links in the top bar | `_data/navigation.yml` |
| Icons in the top bar (GitHub, LinkedIn, email) | `_data/social.yml` |
| Publications and talks | `_data/publications.yml` and `_data/talks.yml` |
| Blog posts | add files named `YYYY-MM-DD-title.md` to `_posts/` |
| News | one file per item in `_news/` |
| Footer text | `_includes/footer.md` |

The Publications, Blog and News pages exist but are not linked in the top bar yet. Uncomment their entries in `_data/navigation.yml` when they have content. To show the latest news on the home page, set `show_news: true` at the top of `index.md`.

Projects are sorted by their `order` value, highest first.

## Publish with GitHub Pages

1. Create a public repository named `SaleemIbrahim1212.github.io`.
2. Push the contents of this folder to its `main` branch.
3. In the repository, check that Settings > Pages is set to deploy from the `main` branch.

GitHub builds the site automatically and serves it at <https://saleemibrahim1212.github.io>. The layouts use links that start at the root of the site (`/assets/...`), so the site should be served from the root of a domain, not from a sub-folder.

## Preview on your computer

You need [Ruby](https://www.ruby-lang.org/) and [Bundler](https://bundler.io/).

```
bundle install
bundle exec jekyll serve
```

Then open <http://localhost:4000>.
