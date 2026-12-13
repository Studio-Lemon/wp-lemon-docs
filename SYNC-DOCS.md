# Documentation Sync

Part of this site is generated from the [wp-lemon](https://github.com/Studio-Lemon/wp-lemon) repository. This file explains how that content gets here and how it ends up in `docs/`.

## Overview

```
wp-lemon (release or agents change)
  └─ publish-docs.yml / publish-agents.yml
       └─ Studio-Lemon/workflows: publish-resources action
            └─ commits to this repo: generated/ and agents/
                 └─ deploy.yml (push to master)
                      └─ npm run sync-docs: generated/ → docs/reference/ (+ one migration guide)
                           └─ Docusaurus build → GitHub Pages
```

## Step 1: wp-lemon publishes to this repository

Two workflows in the wp-lemon repository call the shared [`publish-resources` action](https://github.com/Studio-Lemon/workflows/blob/main/documentation/publish-resources.md) from [Studio-Lemon/workflows](https://github.com/Studio-Lemon/workflows):

| wp-lemon workflow | Trigger | `publish_docs` | What lands here |
|-------------------|---------|----------------|-----------------|
| `.github/workflows/publish-docs.yml` | A published release, or a manual run | `'true'` | `generated/` and `agents/` |
| `.github/workflows/publish-agents.yml` | A push to `main` that changes `resources/agents/**`, or a manual run | `'false'` | `agents/` only |

The action does the following:

- Copies the contents of wp-lemon's `docs/` folder into `generated/` and wp-lemon's `CHANGELOG.md` into `generated/changelogs/` (only with `publish_docs: 'true'`).
- Packs the agent instructions from wp-lemon's `resources/agents/` into `agents/agents.tar.gz` and writes `agents/manifest.json`.
- Commits the result to this repository as `Update docs and agents from wp-lemon` or `Update agents from wp-lemon`. Nothing is committed when nothing changed.

Both workflows share one concurrency group, so publications never run at the same time.

> [!WARNING]
> Do not edit files in `generated/` or `agents/` by hand. The next publication from wp-lemon overwrites them. Change the source in the wp-lemon repository instead.

## Step 2: the sync script builds the reference pages

The generated markdown files are not used directly. The `sync-helper-functions.js` script embeds their content in `.mdx` pages. Docusaurus can then read every heading for the table of contents, which does not work when a page imports a generated markdown file as a component:

```mdx
// ❌ Headings of the imported file do not show up in the table of contents
import Functions from "../../generated/helper-functions.md";
<Functions />
```

```mdx
// ✅ The content is in the page itself
### get_constant()
Get constant value...
```

For each file the script:

1. Reads the generated markdown file from `generated/`.
2. Applies the search/replace fixes listed in `SEARCH_REPLACE_PATTERNS` (MDX-safe HTML, escaped curly braces, links without `.md`, `/docs/` link prefixes).
3. Adds frontmatter (title, description) and an optional intro text.
4. Writes the result to the destination `.mdx` file.

### When it runs

- On every push to `master`, `.github/workflows/deploy.yml` runs `npm run sync-docs`, commits changes in `docs/reference/` as `Sync documentation files`, builds the site and deploys it to GitHub Pages.
- On every `npm run build`, through the `prebuild` script.
- Manually:

```bash
npm run sync-docs
```

## Files managed by the script

| Generated source | Destination |
|------------------|-------------|
| `generated/upgrade-guides/swiper-14-upgrade.md` | `docs/migrations/swiper-14-upgrade.mdx` |
| `generated/helper-functions.md` | `docs/reference/helper-functions.mdx` |
| `generated/query-functions.md` | `docs/reference/query-functions.mdx` |
| `generated/javascript.md` | `docs/reference/javascript-functions.mdx` |
| `generated/hooks/filters.md` | `docs/reference/hooks/filters.mdx` |
| `generated/hooks/actions.md` | `docs/reference/hooks/actions.mdx` |
| `generated/reference/wp_lemon-classes-lemonpost.md` | `docs/reference/classes/lemon-post.mdx` |
| `generated/reference/wp_lemon-classes-generic_ajax_query.md` | `docs/reference/classes/generic-ajax-query.mdx` |
| `generated/reference/wp_lemon-classes-wp_lemon_site.md` | `docs/reference/classes/wp-lemon-site.mdx` |
| `generated/reference/wp_lemon-classes-image.md` | `docs/reference/classes/image.mdx` |
| `generated/reference/wp_lemon-classes-person.md` | `docs/reference/classes/person.mdx` |
| `generated/twig-macros.md` | `docs/reference/twig-macros.mdx` |
| `generated/twig-functions.md` | `docs/reference/twig-functions.mdx` |
| `generated/twig-filters.md` | `docs/reference/twig-filters.mdx` |

The `FILE_MAPPINGS` array in `sync-helper-functions.js` is the source of truth for this list.

## Adding new files

Add an entry to the `FILE_MAPPINGS` array in `sync-helper-functions.js`:

```javascript
{
  source: 'generated/your-file.md',
  dest: 'docs/reference/your-file.mdx',
  frontmatter: {
    title: 'Your Title',
    description: 'Optional description'
  },
  introText: 'Optional intro text'
}
```

Also add the new page to `sidebars.ts` if it needs to show up in the sidebar.

## Note

The destination `.mdx` files are **generated files**. Do not edit them by hand: the next sync overwrites them. Fix the content in wp-lemon (for the generated markdown) or in `sync-helper-functions.js` (for frontmatter and formatting).
