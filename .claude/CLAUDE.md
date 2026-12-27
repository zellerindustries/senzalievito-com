# Senza Lievito

Static Italian marketing site (`lang="it"`) for a digital strategy consultant, built with `@minimaz/sitekit` (the `mz` build tool). No framework, no routing: plain HTML/CSS/TS bundled into static output.

## Commands

Differences from the shared scripts: `npm run format` is `prettier --write ./src`, and `cspell` checks it and en.

## Deploy & hooks

- **Deploy**: `.github/workflows/deploy.yml` also runs on manual dispatch: `npm ci --omit=dev` →
  `npm run build` → rsync `dist/` to the server over SSH (`--delete`, so `dist/` is the full source of truth
  for the live site).
- **Husky**: the `prepare` script installs the pre-commit hook.

## Architecture

- **Build mapping**: `minimaz.config.json` flattens `src/pages`, `src/scripts`, `src/styles`, and `src/public` into the root of
  `dist` (e.g. `src/pages/contatti.html` → `dist/contatti.html`; `src/pages/legal/*.html` → `dist/legal/*.html`,
  preserving subfolders). CSS bundles/minifies to `dist/style.css`, JS to `dist/script.js`.
- **Pages** (`src/pages/*.html`): when changing shared chrome (nav, footer, meta tag patterns), grep across all pages in `src/pages/` and
  `src/pages/legal/` and update each one. Subfolders under `src/pages/` (e.g. `legal/`, `vcard/`) preserve
  their path in `dist/` and may carry their own scoped CSS (e.g. `legal/legal.css`, `vcard/vcard.css`)
  alongside the page. A top-level page can do the same without a subfolder — e.g. `valentina.html` +
  `valentina.css` both flatten to `dist/` and the page links its CSS directly
  (`<link rel="stylesheet" href="/valentina.css">`), bypassing the global `style.css` bundle. `404.html`
  builds to `dist/404.html`, the conventional fallback path static hosts (and `serve`, used by `npm run
  start`) serve for unmatched routes.
- **Scripts**: `src/script.ts` is the single entry point. It imports one `init`-style function per feature
  from `src/scripts/*.ts` — accessibility fallback, flip cards, contact form, header nav, image fallback,
  smooth scroll, right-click easter-egg gif. Add new page behavior as a new module exporting a single
  `init`-style function, then call it from `script.ts`.
- **Styles**: `src/styles/*.css`, one concern per file (layout, buttons, forms, header, footer, bento-\*,
  animations, accessibility, responsive, etc.), bundled together by the build — no CSS build step/preprocessor,
  plain CSS. `src/pages/legal/legal.css` is scoped to the legal pages only.
- **Contact form** (`src/scripts/form.ts`): client-side validation, 24h resubmission lock.
- **Assets**: `src/public/` (images, fonts, favicon, `robots.txt`, `sitemap.xml`, `llms.txt`) is copied to
  `dist/` root. `bootstrap-icons` font files are remapped from `node_modules` to `/fonts` via
  `minimaz.config.json`'s `output.replace` rules.
  `sitemap.xml` entries carry a `<lastmod>` sourced from real git commit history per page — don't hand-wave a
  date when adding a page, pull it from `git log -1 --format=%cs -- <file>`.

## Structured data (JSON-LD) convention

Pages use a `@graph` array (not a single top-level entity) so a page can declare its `WebPage`/`AboutPage`/
etc. alongside related entities in one `<script type="application/ld+json">` block. Two canonical entities
are defined once and referenced by `@id` everywhere else, rather than redeclared inline — do the same when
adding a page that touches identity or org info, instead of writing a fresh inline `Person`/`Organization`:
- `https://senzalievito.com/#organization` (`ProfessionalService`, declared on `index.html`)
- `https://senzalievito.com/valentina#person` (`Person`, declared on `valentina.html`) — `chi-sono.html` and
  `vcard/index.html` both just reference it (`"mainEntity": { "@id": "..." }`) rather than duplicating it.

## SEO tooling

Maintainers may use the optional `claude-seo-ai` Claude Code plugin (installed per checkout, not part of this repo). Its `audit` skill scores Search SEO and AI visibility; its `/claude-seo-ai:fix` command applies findings (dry-run by default, user-invoked only). Nothing in the build depends on it.

## Scope

@SCOPE.md
