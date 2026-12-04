# Arthur Satouf’s academic website

Built with the MIT-licensed [Academic Pages](https://github.com/academicpages/academicpages.github.io) template.

## Edit the site

- Biography, research, teaching, and web CV live in `_pages/`.
- Add or edit a publication in `_publications/`. Each entry supplies its title, date, authors, venue, summary, and publication link.
- The menu lives in `_data/navigation.yml`. Profile settings live in `_config.yml`.

## Preview locally

Use Ruby 3.4 and Node.js. Install dependencies with `bundle install` and `npm install`. Then run `npm run build:js` followed by `bundle exec jekyll serve`. The site is served at `http://localhost:4000`.

## Deploy on GitHub Pages

Use the confirmed website repository. For a new repository, copy this source tree into its root, including `.github/workflows/jekyll.yml`. For an existing Academic Pages site, merge the relevant content and settings into its existing files and retain any site-specific configuration.

Set `url`, `baseurl`, and `repository` in `_config.yml` to match the confirmed destination. For a user site, set `url` to its Pages origin and leave `baseurl` empty. Select **GitHub Actions** as the source in **Settings → Pages**. The included workflow deploys pushes to `main` or `master` and can be dispatched manually. Check the workflow result and open the Pages URL after deployment.
