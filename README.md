# By Xav

Xavere Ricketts’s portfolio and engineering notes, built with Astro.

## Local development

Install dependencies with `npm ci` and start the local site with `npm run dev`.
Run `npm run build` to generate the static site in `dist/`.

## Writing

Add a Markdown file under `src/pages/writing/`. Copy the layout, title, date,
and description fields from the existing article. The filename determines
the article URL, and the homepage lists articles by date.

## Hosting

Build with `npm run build`. The Cloudflare Workers static assets configuration
points to `dist/`. The custom domain is configured in the hosting account.
