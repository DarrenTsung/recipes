# AGENTS.md

This file provides guidance to Codex (Codex.ai/code) when working with code in this repository.

## Overview

This is a personal recipe collection site built with Jekyll and hosted on GitHub Pages, with custom layouts (see Architecture).

## Local Development

```bash
bundle exec jekyll serve
```

## Architecture

- `_config.yml` — Jekyll config. Recipes are a Jekyll **collection** (`site.recipes`) with `output: true` and permalink `/:name`. `fonts_url` sets the Google Fonts stylesheet.
- `_recipes/` — Each recipe is a Markdown file with YAML front matter (`title`, `category`, optional `native_name` shown under the title, e.g. `魚香茄子 (yú xiāng qiézi)`). Filenames use `snake_case`.
- `index.md` — Home page; just front matter. Everything is rendered by `_layouts/home.html`: a searchable recipe index grouped by category, ending with a **Want to Try** group (also a filter chip).
- **Want to Try:** recipes with `want_to_try: true` in front matter are listed in that group instead of their normal category (remove the flag once tried). Every entry opens to a recipe page, so for a video or web recipe write out the ingredients/steps with the link as the Source.
- **Categories:** `_data/categories.yml` sets the category list and order on the home page. Every recipe should have a `category:` matching one of them (anything else shows under "Other").
- Site design is custom (the `minima` theme is still set but its layouts are overridden): `_layouts/default.html`, `home.html`, `page.html` (recipe pages), `_includes/recipe-item.html`, `assets/css/site.css`, `assets/js/site.js` (search, category filter, tap-to-check ingredients/steps, screen kept awake on recipe pages, light/dark toggle saved in localStorage). Recipe pages split content on `##` headings into sections (a `## Notes` section always renders just above Ingredients; put servings and other remarks there rather than as loose text under the title); `## Ingredients` and `## Instructions` get the checklist behavior, so keep those heading names.
- **Portion scaling:** recipe pages get a −/+ picker under Ingredients (in `site.js`). Set `yield: 4` (and optionally `yield_unit: bagels`, default `servings`) in front matter when the recipe states a yield; without it the picker scales the batch (1×). It scales the amount at the start of each ingredient line, amounts in parentheses on that line (not a package size right after a count, e.g. `1 (14.5 oz) can`), and amounts with a weight/volume unit in Instructions. Items under a `### Per bowl:` heading don't scale. To stop one line scaling, start it with `{:.no-scale}` (e.g. `- {:.no-scale} ½ chicken stock ...`).
- **Baking in grams:** Breakfast & Baking recipes lead with grams and keep the original volume in parentheses, e.g. `8g (2 tsp) baking powder`.
- AGENTS.md, CLAUDE.md and README.md are excluded from the built site via `_config.yml`.

## Adding a Recipe

Create a new `.md` file in `_recipes/` with this structure:

```markdown
---
title: Recipe Name
category: Soups & Stews
---

## Source

<link>

## Ingredients:

- ...

## Instructions:

1. ...
```

The default layout for recipes is `page` (set in `_config.yml` defaults), so no `layout` front matter is needed.

Not all sections are required — some recipes omit Source or Instructions. Use `Adapted from: <link>` inline instead of a Source section when there are significant modifications.

Consistency rules (the layout depends on them):
- Source is either a `## Source` section or an `Adapted from:` line; the page shows it as a small "Source" link (or a tooltip when there's no URL, e.g. a cookbook page).
- Servings, yield, storage and other remarks go in `## Notes` (rendered above Ingredients), not as loose lines in Ingredients/Instructions.
- Ingredient sub-groups use `###` headings. For an optional/timing label inside one list, put it on its own line with blank lines around it, e.g. `(Optional)`.

## Writing Style

- **Terse and practical.** No prose, no backstory, no filler. Just the recipe.
- **Personal notes are parenthetical asides**, not full sentences (e.g., "that's an 8 on my induction stove-top").
- **Ingredients are brief:** `1 fillet baked salmon, flaked into bite-size pieces` — not "Take one fillet of baked salmon and flake it..."
- **Measurements:** Include an approximate gram weight for every ingredient where practical, including liquids and produce. Keep the original volume or count alongside it (e.g., `¼ cup honey (~85g)`, `1 green onion (~15g)`). Skip estimates for unmeasured amounts like salt to taste. Mention specific brands/products when relevant.
- **Cross-link other recipes** using Jekyll-relative paths: `[baked salmon](/baked_salmon)`.
- **Sub-sections in ingredients** use `###` headings in sentence case without "For" (e.g., `### Dashi:`, `### Per bowl:`).

## Commit Conventions

Prefix recipe commits with `recipes:` (e.g., `recipes: add chili oil`). Prefix site infrastructure commits with `site:`.

## Publishing

Always commit and push completed changes to `origin/main` unless the user explicitly asks to keep them local. Include only files and edits for the current task. Verify that GitHub Pages builds the pushed commit and that any changed pages are live.
