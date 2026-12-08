# Hugo to Astro migration plan

## Purpose
Move `funkyidol-blog` from Hugo plus Congo to Astro while preserving the existing public site behavior that matters most: stable page URLs, working post images, Cloudflare Workers deployment, and analytics.

This is a planning document only. It does not start the migration.

## Decisions
- Public content URLs must not break. Blog, project, main page, and legacy alias URLs are hard-preserve.
- Post images must not break. Existing colocated post images remain colocated with their Markdown entry.
- Blog posts remain Markdown only. No MDX conversion is planned.
- The target deployment remains Cloudflare Workers.
- Analytics must be carried over. Current integrations are Counter.dev and GoatCounter.
- RSS can change or break during migration because there is no current RSS dependency.
- Tag and taxonomy URLs can change or be dropped.
- Table of contents and feature images are good to preserve where practical.
- The visual goal remains a personal-brand site with modern layout and typography. Text must stay very legible, with slightly larger-than-default font sizing. The migration should not become a full UI overhaul; that can happen later with the `impeccable` skill.
- Rollout should be implemented in phases on a branch, then shipped as a single production rollout once all gates pass.
- Rollback is Git-based. No separate infrastructure rollback plan is required.

## Current repo baseline
- Framework: Hugo with the Congo theme.
- Primary config: `hugo.toml`.
- Current deployment config: `wrangler.toml`, serving Hugo output from `./public`.
- Current build script: `build.sh`, which installs Dart Sass, Go, Hugo, Node.js, then runs `hugo --gc --minify`.
- Blog content convention: `content/blog/YYYY/MM/<slug>/index.md`.
- Blog image convention: image files sit beside `index.md` and frontmatter `feature` points to a local filename.
- Current blog entries found: 21 bundled `index.md` files under `content/blog`.
- Current blog image assets found: 27 local image files under `content/blog`.
- Current Markdown files under `content`: 35, including section pages and one draft file in a blog bundle.
- Current analytics partial: `layouts/_partials/extend-head.html`.
- Current favicon partial: `layouts/_partials/favicons.html`.
- Current custom typography CSS: `assets/css/custom.css`.

## Hard-preserve URL set
Use a fresh Hugo build/list as the source of truth before implementation. The hard-preserve set should include:
- `/`
- `/about/`
- `/blog/`
- every current `/blog/<slug>/` post URL from `hugo list all`
- `/projects/`
- every current `/projects/<slug>/` project URL from `hugo list all`
- `/portfolio/` as the legacy projects alias
- `/speaking/`
- `/tools/`
- current contact URL behavior from the fresh baseline

Allowed to change or drop:
- RSS/feed URLs
- tag and taxonomy URLs
- Hugo search JSON, unless the Astro implementation intentionally keeps local search

## Target architecture
Use Astro as a static content site deployed through Cloudflare Workers assets.

Recommended structure:

```text
src/
  content/
    blog/
      YYYY/MM/<slug>/index.md
      YYYY/MM/<slug>/<images>
    projects/
      <project>.md
    pages/
      about.md
      contact.md
      speaking.md
      tools.md
  layouts/
    BaseLayout.astro
    BlogPostLayout.astro
    PageLayout.astro
  pages/
    index.astro
    blog/index.astro
    blog/[...slug].astro
    projects/index.astro
    projects/[...slug].astro
    portfolio/index.astro
    about.astro
    contact/index.astro
    speaking.astro
    tools.astro
  components/
    Header.astro
    Footer.astro
    TableOfContents.astro
    FeatureImage.astro
  styles/
    global.css
```

Notes:
- Astro content collections are the right fit for Markdown content. Dynamic routes should use `getStaticPaths()` to generate the public URLs explicitly.
- Do not derive public post URLs from the dated folder path. Add or compute a `slug` for each entry so `/blog/:slug/` remains stable.
- Keep image paths relative to each Markdown bundle. Astro supports relative image references in Markdown/frontmatter content collections.
- Prefer static output because the current site has no dynamic runtime requirements. Add `@astrojs/cloudflare` only if a Worker runtime entry becomes necessary.

## Content model
Blog collection frontmatter should support the current fields:
- `title`
- `date`
- `draft`
- `summary`
- `description`
- `tags`
- `canonicalURL`
- `feature`
- `featureAlt`
- `showTableOfContents`

Project collection frontmatter should support:
- `title`
- `summary`
- `role`
- `tags`
- `impact`
- `weight`
- optional links

Implementation rules:
- Preserve Markdown bodies with minimal content edits.
- Preserve existing frontmatter values where possible.
- Normalize only when Astro parsing requires it.
- Keep draft behavior explicit. Drafts should not publish in production unless intentionally included.
- Preserve `canonicalURL` as canonical metadata where present.

## Visual migration scope
The first Astro version should include a restrained redesign, not a full brand rethink.

Baseline visual direction:
- personal-brand site
- modern typography
- slightly larger body text than defaults
- comfortable line height
- high contrast in both light and dark modes if both are kept
- clean article pages with readable headings, feature image support, and optional table of contents
- denser project and blog lists than a marketing landing page

Out of scope for this migration:
- a full visual identity system
- heavy animation
- complex interactive effects
- deep UI polish pass through `impeccable`

## Analytics and metadata
Carry over:
- Counter.dev script with the current `data-id`
- GoatCounter script with `https://funkyidol.goatcounter.com/count`
- favicon links from `static/icons`
- base site metadata from `hugo.toml`
- social links from `params.author.links`

Add during Astro implementation:
- canonical URLs for pages and posts
- per-page title and description
- feature image social metadata where available
- robots and sitemap generation

## Cloudflare Workers migration
Replace the Hugo-specific build pipeline with an Astro pipeline.

Expected changes:
- add `package.json`
- add Astro dependencies
- add `astro.config.mjs`
- replace `build.sh` with an Astro build script or remove it if `wrangler.toml` can call `npm run build` directly
- change `wrangler.toml` assets directory from `./public` to `./dist`
- keep `name = "funkyidol-blog"`
- update the Cloudflare compatibility date as needed when the Worker config changes

Preferred build commands:

```sh
npm ci
npm run build
```

Preferred deploy output:

```text
dist/
```

## Parity checks
Create scripts under `scripts/parity/` during implementation. These checks are release gates, not optional reports.

### URL parity
Baseline:
- Run `hugo list all` and save a CSV manifest.
- Build Hugo into a temporary clean output directory, not the existing `public/` folder.
- Extract all hard-preserve URLs from the fresh Hugo output and sitemap.

Astro:
- Build Astro into `dist/`.
- Extract generated HTML routes from `dist/`.
- Compare against the hard-preserve URL manifest.

Pass condition:
- Every hard-preserve URL exists in Astro.
- No blog, project, main page, or alias URL is lost.
- RSS and tag/taxonomy differences are reported but not blocking.

### Image parity
Baseline:
- Extract local image references from Markdown body image syntax.
- Extract frontmatter image fields such as `feature`, `cover`, and `thumb`.
- Extract static image references from main content pages, including `/headshot.jpg` and `/tools-placeholder.svg`.
- Resolve query strings and fragments before checking file existence.

Astro:
- Crawl built HTML in `dist/` for local `<img>` sources and feature image output.
- Verify each local image resolves to a real file or emitted asset.
- Verify emitted files are non-empty.

Pass condition:
- Every local image referenced by preserved pages resolves.
- Every current post feature image still appears on its post page or post card where the design calls for it.
- No Markdown image in a migrated post becomes a broken URL.

### Content parity
Baseline:
- Save a normalized manifest of page title, primary heading, canonical URL, and body text hash for all hard-preserve pages.

Astro:
- Generate the same manifest from `dist/`.

Pass condition:
- Titles and canonical URLs match unless intentionally changed in the migration notes.
- Body text hashes match for blog posts after normalizing whitespace and theme-only markup differences.
- Known intentional changes are listed explicitly.

## Phased implementation tracker

| Phase | Scope | Deliverable | Status |
| --- | --- | --- | --- |
| 0 | Baseline capture | Hugo URL, image, content, analytics, and deployment manifests saved under a temporary ignored path | Not started |
| 1 | Astro scaffold | Astro app structure, content collections, base layout, global styles, and local build command | Not started |
| 2 | Content migration | Markdown moved or copied into Astro content collections with images colocated and frontmatter supported | Not started |
| 3 | Routing parity | Blog, project, main page, contact, and `/portfolio/` routes generated with preserved public URLs | Not started |
| 4 | Article features | Feature images, optional TOC, canonical metadata, social metadata, favicons, and analytics | Not started |
| 5 | Cloudflare Workers | Wrangler/build config updated to build Astro and serve `dist/` through Workers assets | Not started |
| 6 | Authoring workflow | `scripts/new-post`, README, AGENTS guidance, and templates updated for Astro paths | Not started |
| 7 | Parity automation | URL, image, and content parity scripts added and documented | Not started |
| 8 | Final verification | Astro build, parity checks, local browser review, and Hugo compile comparison complete | Not started |

## Suggested implementation order

### Phase 0: Baseline capture
1. Record `git status --short`.
2. Generate a fresh Hugo URL manifest with `hugo list all`.
3. Build Hugo to a clean temp output directory.
4. Extract hard-preserve URLs.
5. Extract local image references and resolve them.
6. Extract analytics script inventory.
7. Save baseline manifests in an ignored temporary location.

### Phase 1: Astro scaffold
1. Add Astro project files.
2. Add content collection schemas.
3. Add layouts and global CSS.
4. Add static asset handling for icons, headshot, placeholder image, robots, and sitemap.
5. Build a minimal homepage.

### Phase 2: Content migration
1. Move or copy Hugo Markdown into Astro content collections.
2. Keep blog bundles dated.
3. Keep post images beside `index.md`.
4. Preserve frontmatter values.
5. Normalize only the fields Astro requires.

### Phase 3: Route migration
1. Generate blog post routes from collection entries.
2. Generate project routes from collection entries.
3. Add `/portfolio/` alias route.
4. Recreate top-level pages.
5. Preserve contact URL behavior from the baseline.

### Phase 4: Article and brand features
1. Add feature image rendering.
2. Add table of contents from Astro rendered headings when enabled.
3. Add canonical and Open Graph metadata.
4. Add analytics scripts to the base layout.
5. Apply the restrained personal-brand redesign.

### Phase 5: Cloudflare Workers
1. Update build output to `dist/`.
2. Update `wrangler.toml`.
3. Remove Hugo, Go, and Dart Sass installation from the deploy path.
4. Validate local `npm run build`.
5. Validate Wrangler build/deploy command shape without deploying unless explicitly requested.

### Phase 6: Authoring workflow
1. Replace `scripts/new-post` so it creates Astro Markdown bundles.
2. Update README commands.
3. Update AGENTS guidance.
4. Replace Hugo archetype/template usage with an Astro-compatible template.

### Phase 7: Parity automation
1. Add URL parity script.
2. Add image parity script.
3. Add content parity script.
4. Document how to run all gates.

### Phase 8: Final verification
1. Run Astro build.
2. Run all parity checks.
3. Start a local Astro preview.
4. Manually inspect homepage, blog list, at least three posts with images, projects, about, contact, tools, and `/portfolio/`.
5. Confirm analytics scripts appear in rendered HTML.
6. Confirm no hard-preserve URL or post image is broken.

## Release strategy
Implementation can happen across phases on one branch, but production rollout should be single-shot:
1. finish all phases
2. run all parity checks
3. run local browser QA
4. update Cloudflare Workers config
5. merge/deploy once

No partial production rollout is planned.

## Open implementation choices
- Whether to keep dark/light auto switching in the first Astro version or ship one highly polished theme first.
- Whether to preserve local search. Current Hugo has search enabled, but it was not listed as a must-preserve feature.
- Whether to keep RSS as a best-effort feature even though it is not required.
- Whether to physically move content into `src/content` or keep a compatibility import layer. The recommended path is `src/content` because it follows Astro conventions.

## Done definition
The migration is done only when:
- hard-preserve URLs pass parity
- post images pass parity
- blog post body content passes normalized parity
- feature images render where expected
- table of contents works where enabled or is explicitly deferred
- analytics scripts are present
- Cloudflare Workers build points at Astro output
- local browser QA passes across the core pages
- README, AGENTS, and new-post workflow no longer describe Hugo as the active framework
