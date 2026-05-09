# Elise Resume Site (Jekyll + GitHub Pages)

This repo publishes a markdown-first resume with custom theming.

## Local development

1. Install Ruby and Bundler.
2. Install dependencies:

   bundle install

3. Serve locally:

   bundle exec jekyll serve

4. Open:

   http://127.0.0.1:4000

## Deploy to GitHub Pages

1. Create a GitHub repository and push this project to `main`.
2. In GitHub, open **Settings -> Pages**.
3. Under **Build and deployment**, choose **GitHub Actions**.
4. Push to `main` and the workflow in `.github/workflows/pages.yml` will deploy.

## Editing content

Edit `resume.md`.

## Editing theme

Edit `assets/css/style.css` and `_layouts/resume.html`.
