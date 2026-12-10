# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A Shopify Online Store 2.0 theme for Viburnum Home, built on Pixel Union's **Grid** theme (v5.2.0, see `config/settings_schema.json`). There is no build step, package manager, or test suite: files are served by Shopify as-is.

## Commands

Uses the Shopify CLI (store: `viburnum-curated-home.myshopify.com`):

- `shopify theme dev --store viburnum-curated-home.myshopify.com`: local preview with hot reload
- `shopify theme check`: lint Liquid/JSON
- `shopify theme push --unpublished` / `shopify theme pull`: sync with a remote theme

## Workflow

- `main` is connected to the live theme via Shopify's GitHub integration. Commits titled "Update from Shopify for theme viburnum-home/main" are merchant edits made in the theme editor and synced back. Work happens on `update/<topic>` branches merged via PR.
- `templates/*.json`, `sections/*-group.json`, and `config/settings_data.json` are written by the theme editor. Expect them to change on `main` independently; merge from `main` before editing them, and prefer adding settings/blocks to section schemas over hand-editing large chunks of template JSON.

## Architecture

- **Vendor vs. custom code.** Unprefixed (and `pxs-`/`pxu-`) sections, snippets, and assets are the stock Grid theme. Custom work is prefixed `v-` (sections, snippets, assets). Prefer adding/editing `v-` files over modifying vendor files; when a vendor section is replaced, the original is commented out rather than deleted (e.g. `layout/theme.liquid` renders `v-header` instead of `header`).
- **`assets/grid.js` is a compiled webpack bundle** with no source in this repo. Don't edit it for features; add a separate `v-*.js` asset instead.
- **Global CSS**: `theme.css.liquid` (vendor, Liquid-templated) and `viburnum-home.css` (custom overrides) are both loaded in `layout/theme.liquid`.
- **Page-specific CSS/JS** is loaded in one of two ways:
  - Inside a section with `{{ 'file.css' | asset_url | stylesheet_tag }}` (e.g. `v-trade-form__*.liquid`, `v-grid.liquid`).
  - Via the `v-file-loader` section placed in a JSON template, whose settings name the CSS/JS asset. This is how per-page stylesheets like `about-us.css`, `faqs.css`, `v-landing-pages.css` get attached; the asset filename lives in the template JSON, not in Liquid.
- **Per-instance styling**: custom sections emit a `{% style %}` block scoped with `#shopify-section-{{ section.id }}` and drive values from section settings.
- **Vertical spacing**: `snippets/v-spacing.liquid` renders a `__height__{size}` spacer div; sections expose a size setting and render it.
- Custom section presets use the `"category": "Viburnum Sections"` grouping in the theme editor.
- **Landing pages** (`templates/product.product-landing-page.json`): a stripped-down product template using `v-min-header`, `v-file-loader` (loading `v-landing-pages.css`, which hides the normal header/footer), `v-product-banner`, and `v-lp-*` sections.
- **Trade program form** (`v-trade-form__simple` / `__complex`, `assets/v-trade-form.{css,js}`) posts to an external serverless worker (`assets/trade-form-worker.js`, Cloudflare Worker source kept in assets for reference, not used by the theme) which writes `trade_application` metaobjects via the Admin API. Setup details are in `README.md`.
