# Changelog

All notable changes to Lerret are documented here. The format follows [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/) and the project adheres to [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html).

> Pre-1.0 versions (`0.x.y`) may include breaking changes between minor releases.

The published packages are [`@lerret/cli`](https://www.npmjs.com/package/@lerret/cli), [`@lerret/core`](https://www.npmjs.com/package/@lerret/core), and [`create-lerret`](https://www.npmjs.com/package/create-lerret). Each tracks its own SemVer; this file is the consolidated project changelog.

## [Unreleased]

## @lerret/cli 0.5.10 — 2026-12-02

### Fixed
- **Assets that use `import.meta.url` render in the in-chat studio.** The authoring guide tells Claude to load a logo with `new URL('../_brand/logo.png', import.meta.url)`, but the in-chat studio runs assets as classic scripts, where `import.meta` is a syntax error ("Cannot use 'import.meta' outside a module"), so every such card showed an error. Each module now gets its own `import.meta.url`, and images it points at resolve to the project file.

## @lerret/cli 0.5.9 — 2026-12-02

### Fixed
- **The in-chat studio shows the project you asked for.** The studio opens before `lerret_open` finishes, and it waited only 3 seconds for the result to learn which folder to show. When the call took longer (a permission prompt, a big project), it fell back to the server's default project, so asking for one project showed another. It now reads the folder from the call's arguments as soon as it opens, and waits for the result instead of guessing.

## @lerret/cli 0.5.8 — 2026-11-25

### Changed
- **The in-chat studio opens big projects fast.** It used to download every file, images included, before showing anything (a 1.4 GB project took about 7 minutes). It now loads code, notes and fonts first and fetches each image or model only when the canvas shows it. Opening that project went from about 18,500 server calls to 66.

## @lerret/cli 0.5.7 — 2026-11-24

### Fixed
- **The in-chat studio opens projects that contain symlinked folders.** A symlink to a folder inside `.lerret/` (or a broken symlink) was read as a file, so the studio failed with "EISDIR: illegal operation on a directory". Linked folders are now skipped by the MCP App (they can point at gigabytes outside the project); `@lerret/cli dev` is unchanged.

## @lerret/cli 0.5.6 · create-lerret 0.1.10 · Lerret plugin 0.2.9 — 2026-11-24

### Fixed
- **"Open my studio" opens it in the chat.** When the Lerret MCP App is connected, Claude now calls `lerret_open` and shows the studio in the conversation, in Claude Code too, instead of starting a browser or preview-pane studio from an old `.claude/launch.json` entry. The server's own instructions say so, so it works even when the `/lerret` skill isn't loaded.

## @lerret/cli 0.5.5 — 2026-11-22

### Fixed
- **Page maps no longer overlap in Claude Desktop's in-chat studio.** The map is laid out before its notes render, then re-measured once they have. Claude Desktop's chat frame never delivered the resize/animation-frame events that triggered that second pass, so notes kept a guessed height and covered each other. The map now also re-checks on plain timers.

## @lerret/cli 0.5.4 — 2026-11-20

### Fixed
- **Page maps no longer overlap in the in-chat studio.** A chat app can load the studio while it is still hidden. Everything measured then reads as 0, so Mermaid diagrams came out as blank squares and notes got a guessed height, and the map stayed broken after it was shown. Diagrams and page-map layout now wait until the studio is visible.

## @lerret/cli 0.5.3 · create-lerret 0.1.9 · Lerret plugin 0.2.8 — 2026-11-20

### Fixed
- **The studio in a chat shows the project you're working on.** `lerret_open` (and every Lerret MCP tool) takes an optional `folder`, so one Claude Desktop setup works for every project instead of the one `--folder` named. A studio stays on the project it opened, even when another chat opens a different one. `--folder` is now an optional default; without it the server starts and waits for a `folder`.
- **No second, browser studio.** The `/lerret` skill now opens the studio with `lerret_open` when the MCP App is available, instead of also starting `@lerret/cli dev`.

## create-lerret 0.1.8 · Lerret plugin 0.2.7 — 2026-11-19

### Added
- **The AI guidance knows the MCP App.** The `/lerret` plugin skill and the AI files `create-lerret` writes now cover `@lerret/cli mcp`: when to use it (Claude Desktop, ChatGPT), the Claude Desktop config entry with an absolute `--folder`, and that inside Claude Code the preview pane stays the studio.

## @lerret/cli 0.5.0 — 2026-11-18

### Added
- **The studio inside Claude and ChatGPT.** `@lerret/cli mcp` serves a project as an MCP App (the open standard both chats implement). The chat's model authors with `lerret_write`, checks its work with `lerret_render`, and `lerret_open` shows the live studio in the conversation: pages, 3D, props, export. Edits appear live; clicking an artboard tells the model what "this" means; "Open studio" goes full screen or to Claude's side panel. Stdio for Claude Desktop, `--http <port>` for URL-based hosts. Files stay local and writes are limited to `.lerret/`.

## create-lerret 0.1.7 · Lerret plugin 0.2.6 — 2026-11-18

### Added
- **The AI guidance knows 3D models.** The `/lerret` Claude Code plugin skill and the files `create-lerret` writes for AI tools (`lerret-author` skill, `AGENTS.md`, Cursor, Copilot) now cover `.glb`/`.gltf`/`.stl`/`.obj` assets: drop the file in a page folder, brand look, `.gltf` side files, limits.

## @lerret/cli 0.4.0 · @lerret/core 0.1.6 — 2026-11-17

### Added
- **3D models as assets.** A `.glb`, `.gltf`, `.stl` or `.obj` file in a page folder is an artboard: lit, framed from a three-quarter view and drawn in the folder's brand colours (STL/OBJ take the accent colour; glTF keeps its own materials). Open it in focus view to drag-rotate and zoom. Exports to PNG/JPG from the studio and `@lerret/cli export`. A `.gltf`'s side files (`.bin`, textures) are read in. Rendered with three.js (MIT), loaded only when a page has a model.

### Changed
- A `.glb`/`.gltf`/`.stl`/`.obj` file already sitting in a page folder now shows as an artboard. Files used only inside a component can live in a root `_` folder (e.g. `.lerret/_models/`), which never becomes a page.

## @lerret/cli 0.3.3 — 2026-11-17

### Changed
- **AI items hidden from the Lerret menu.** *AI settings* and *Revert AI history* no longer show while the studio's AI input is switched off; they come back together with it.

## @lerret/cli 0.3.2 — 2026-11-17

### Fixed
- **Smooth zoom on slower computers.** On pages with many artboards, the name labels now pause resizing while you zoom and snap to size when you stop, and group frames no longer re-animate their shadow on every zoom step. Artboards that come into view stay drawn until they are well away, so zooming in and out doesn't redraw them again. With the CPU slowed 6×, a zoom on a 93-artboard page went from 24 stutters to 8, with a quarter of the style work.

## @lerret/cli 0.3.1 — 2026-11-17

### Fixed
- **Smoother canvas on big projects.** Scrolling no longer stutters and zooming no longer freezes with many artboards: artboards far off-screen skip drawing (exports still capture them), the canvas measures cards once per gesture and updates once per frame, and a pause in scrolling no longer redraws everything. On a 93-artboard project the worst scroll freeze dropped from 567 ms to 117 ms and the worst zoom freeze from 383 ms to 17 ms.
- **Zoom feels right.** One mouse-wheel notch with ⌘/Ctrl zooms about 1.28× (it was 2.7×), Firefox's line-based wheel is handled, and the point under the cursor stays put — small pages are no longer pulled back to the centre while zooming.

## @lerret/cli 0.3.0 · @lerret/core 0.1.5 · create-lerret 0.1.6 — 2026-11-16

### Added
- **Mermaid diagrams as assets.** A `.mmd` or `.mermaid` file in `.lerret/` is an artboard: it renders as a diagram sized to fit (plus 32 px padding), shows an error card for invalid text, and exports to PNG/JPG like any design (plus an SVG button in the studio). *New asset → Mermaid diagram* starts one. Plain Mermaid only — the same file works on GitHub, Notion and in editors.
- **On-brand diagrams.** Diagrams take their colours and fonts from the folder's `config.json` (brand library colours first, then common var names, then an optional `mermaid.themeVariables` block that can reference vars as `"$accent"`); a file's own frontmatter can override (`theme: base`). The default look is a calm neutral: quiet 1.5 px connectors, slim arrowheads, rounded boxes, label chips the line never cuts through, and even S-curves between boxes. `img:` paths in a diagram resolve relative to the file.
- **Diagrams inside designs.** A JSX asset can `import mermaid from 'mermaid'` with nothing to install, so it stays plain React. Export waits for anything marked `data-lerret-pending` (up to 10 s). New *Diagram card* poster template. ```` ```mermaid ```` fences render in Markdown notes.
- **Page maps (`_index.mmd`).** A page or group may hold an `_index.mmd` flowchart that arranges its canvas: every node named after an asset places that asset's real artboard there, with Mermaid's arrows and labels drawn behind. Assets the map doesn't name stay in the normal row below. The map is hidden as an artboard and skipped by export. Page/group menu: *Create page map* / *Open page map*.
- **Edit page maps on the canvas.** Drag any card's handle onto another card to add an arrow (the first arrow in a folder creates `_index.mmd`); click an arrow to label it, make it solid / dashed / thick, or delete it; flip a map between left-to-right and top-to-bottom. Every edit rewrites the plain `_index.mmd`.
- The AI agent instructions and the `/lerret` skill cover diagrams, brand looks, the JSX pattern and page maps.

## @lerret/cli 0.2.2 — 2026-11-04

### Fixed

- **Workflow Preview:** clicking a thumbnail opened a broken image for every row except the last. Each new thumbnail revoked the earlier thumbnails' image URLs. The URLs now stay valid until the next preview run or until the step is closed.
- **Workflow name suggestion:** the person's name (e.g. `Jane Doe` → *Name*) is now suggested even when another text already matched its column through the design's data (e.g. a `team` field → *Team*). Previously any such match skipped the name.
- **`clear --all` deleted the brand library and saved workflows.** It only protected `config.json` and `_fonts/`, so `_brand/`, `.workflows/` and `.state/` were removed too. `--all` now keeps every reserved `_` / `.` folder; name one (`clear _brand`) to remove it.
- **Workflow labels:** preview captions and the default *Name files by* column now use the mapped name column, not whichever column was mapped first.

## @lerret/cli 0.2.1 — 2026-10-28

### Fixed

- **`lerret dev` served a 404 from the npm package.** The release workflow packs with `pnpm pack`, which runs `prepack` but not `prepublishOnly`, so the pre-built studio (`dist-studio/`) was never built into the tarball. The studio build now runs on `prepack`.

## @lerret/cli 0.2.0 · @lerret/core 0.1.4 · create-lerret 0.1.5 — 2026-10-28

### Added
- **Workflow mode** — switch the dock to *Workflow* to fill a design from a spreadsheet in bulk. Click anywhere on the canvas (the cursor shows ⊕) to add a step there — upload a data file, one of the page's designs, or (once there is a step) a Preview / Download finish — and it connects to the step before it. Drop an Excel (.xlsx) or CSV file to add a Spreadsheet node, connect it to a design, pick which text on the design each column replaces (the name is suggested automatically), then finish with a **Preview** node (all rows as thumbnails) or a **Download** node (PNG or JPG images in a ZIP named from a column, or one combined PDF; standard or 2× quality). Workflows save per page in `.lerret/.workflows/`.
- **Simple design editor** — Edit mode is rebuilt for people who don't code: a plain-language Design panel (Background, Text, Image, Screenshot, Phone frame, Shape) with fonts, colour swatches and gradients, corners, shadows, position and size, and arrange; an **+ Add** menu (text, image, rectangle, circle, phone frame); resize handles and snap-to-center guides. Dropping an image on a phone screen fills it; on an image replaces it.
- **Poster templates** — new store assets can start from *Headline + phone*, *Phone + caption* or *Big statement*, generated at the chosen size with their text in the data file.
- **Export for App Store** — a page/group menu action that exports every App Store-sized design as exact-size JPGs in one ZIP, one folder per device, and lists what isn't an App Store size.
- **Microsoft Store preset** in the New-asset platform picker: desktop screenshots (1920×1080, 4K), hero art, poster art, box art and store logo.
- **Platform size presets when creating an asset.** The studio's "New asset" dialog now asks where the asset will be published — Instagram, Facebook, LinkedIn, X, Product Hunt, App Store, Google Play, YouTube, Pinterest, TikTok, or Web & email — then offers that platform's formats (e.g. Instagram Post, Story, Reel cover) with to-scale previews, or a custom W×H. The pick becomes the starter component's `meta.dimensions`. The `/__lerret/create` endpoint accepts an optional `dimensions: { width, height }`, and `@lerret/core` exports `validateAssetDimensions`.
- **Brand library** — a built-in **Brand** page, pinned first in the page list, holds the project's colours, text styles (Heading, Body, … — family, size, weight, line height, spacing; add your own) and logo sets (several logos, each with Colour / Light / Dark / … versions). A new project opens a **setup popup** that can **import from a website or store link** (name, tagline, colours, fonts and logo/app icon; the CLI fetches it with SSRF protection) and is re-runnable from the Brand page. Everything is **linked**: values are mirrored into the root `config.json` vars (`--brand-*`) and designs reference them, logos are referenced from `.lerret/_brand/` — so editing or replacing an item updates every design that uses it. In the Design panel, brand colours appear above the suggested colours, text uses **Figma-style text styles** with **Detach** (keep the look, stop following the brand), and linked colours show by name with Detach. Brand logos are in the **+ Add** menu (click, or drag onto a design). Templates and + Add start on brand. Stored in `.lerret/_brand/brand.json`.
- **Store image sets** — in *New asset*, pick a platform, then tick several formats with a count each, pre-set to what a real listing needs (Microsoft Store: 5 desktop screenshots, hero art, poster art; App Store: 5 iPhone screenshots; Google Play: 5 phone screenshots, feature graphic, icon). More than one asset creates a group named after the platform.
- The AI agent instructions explain the brand library (read `_brand/brand.json`, use it linked, fill it once from a link) and per-platform store image sets.

### Fixed
- Design panel (text): the align buttons fill their row (no empty grey tail) and sit above Colour; Arrange adds **Bring forward** / **Send backward** (one layer at a time) next to Bring to front / Send to back.
- Brand page editing: clicking a colour or text style opens an edit popover next to it (pick the colour, hex, name; or font, size, weight, line height, spacing, upload a font) — changes apply as you make them, with Delete inside; replaces the cramped inline forms. *+ Add* creates the item and opens its popover.
- Workflow add menu on a page with many designs: only the designs list scrolls (with a fade hinting at more), so *Upload data file* and *Finish with* are always visible, and the menu always fits above the dock.
- Hidden folders at the project root (e.g. `.workflows/`, where workflows are saved) no longer appear as pages when they are created while the studio is running — live updates now follow the same rule as the initial scan.
- Workflow with a large spreadsheet (e.g. 23,000 rows) no longer fails to save with a misleading "can't reach the dev server": big sheets stay in memory for the session and are saved as their columns + a sample (after a reload the step asks to upload the file again); Preview shows the first 60 rows, Download renders them all. The write endpoint now answers an over-size save with a clear "too large to save" error instead of dropping the connection.
- Brand import from a website: the site's own logo is picked over customer / partner logo strips, the same icon at several sizes appears once, and a site's private fonts become the closest free Google family (e.g. NotionInter → Inter) so text styles render.
- A new project asks one thing at a time: the quick-tour offer waits until the brand setup popup is closed.
- Exports (PNG/JPG/ZIP, App Store, workflow) now embed the project's custom fonts from `.lerret/_fonts/`.
- Marketing landing site scaffold (Astro 5) for `lerret.io`, hosted on Firebase. Private — lives in the maintainer workspace.
- `app/sitemap.js` and `app/robots.js` for the docs site so search crawlers (Algolia DocSearch first) can discover all pages.
- A "Community & support" channels table on the docs root.

### Changed
- **License: relicensed to MIT.** Lerret is now MIT-licensed — free to use, self-host, modify, embed, and redistribute, including in commercial and closed-source products. This reverts the brief AGPL-3.0 + commercial dual-license; the commercial license and CLA are dropped in favor of a DCO (`Signed-off-by`). The core stays fully open; the project is sustained by hosted services around it, not by the license.
- Docs content expanded from 221 → 1,556 lines across 8 pages. Every CLI flag, prop tier, config rule, and asset behavior verified against the actual source in `packages/cli` and `packages/core`.
- Nextra global footer now surfaces GitHub, Discussions, Issues, npm, X, and `lerret.io` on every page; navbar gains a Discussions link.

### Fixed
- `docsRepositoryBase` in the Nextra layout pointed at the wrong path (missing the `public/` workspace prefix), which 404'd every "Edit this page on GitHub" link.

## @lerret/cli 0.1.14 — 2026-09-21

### Fixed
- **The studio no longer logs a 404 for every artboard.** A plain page load emitted two `404`s per artboard — `<Name>.data.js` at `/@lerret-project/` and again at `/@fixture-lerret/` — before falling back to the `.data.json` that actually existed. The studio cannot stat the filesystem, so it discovered an asset's co-located data file empirically: import the higher-precedence `.data.js` (FR22) and treat a 404 as "not present". A `.data.js` is the rare form, so the common case was a guaranteed miss — and because the probe re-runs on every auto-refresh tick, a 1s-refresh asset produced one 404 per second. The server already knew the answer: `@lerret/cli`'s plugin now runs core's `loadAssetData` (the same function `export` uses) and ships the resolved path per asset as `assetDataEntries` in the virtual module, refreshed on every `lerret:change`. The canvas fetches exactly that file — one request for an asset with data, **none** for an asset without. Creating or deleting a data file still reaches the canvas live: the reload subscription continues to watch both possible paths, and the fetch target is resolved at fetch time rather than memoized, so a watcher-driven update needs no remount. Where no map is registered — hosted mode, the standalone fixture harness, or a studio bundle served by an older CLI — the original probing path is kept, so the bundle stays compatible in both directions.

## @lerret/cli 0.1.13 — 2026-09-21

### Fixed
- **The studio rendered a blank page and `export` wrote 0 images.** Both surfaces were dead on a freshly scaffolded project: `dev` loaded the studio but painted nothing, and `export` failed every artboard with "studio did not render page … within 30s". The published CLI serves its pre-built `dist-studio/` from inside `node_modules/`, and Vite's resolver stamps `?v=<browserHash>` onto any import resolving to a file under `node_modules` — including the bundle's own chunk-to-chunk imports. The `<script>` tag in `index.html` loads the entry chunk *without* that query, so the browser held two urls for one module, evaluated `main.jsx` twice, and called `createRoot()` twice on `#root`; the downstream `removeChild` / `insertBefore` failures were two React roots fighting over one DOM subtree. A new `enforce: 'pre'` resolver (`studioChunkResolvePlugin`) now resolves the bundle's own chunk urls itself — both relative imports and the root-absolute urls the script tag and Rolldown's `__vite__mapDeps` preload helper use — so every chunk keeps a single identity. The bug was invisible in-repo, where `dist-studio/` is not under `node_modules/`; a new opt-in smoke (`dist-studio-node-modules.smoke.test.js`) stages the real bundle under a `node_modules/` path and drives a browser at it.

## @lerret/cli 0.1.11 — 2026-05-22

### Fixed
- `@lerret/cli export` now captures artboards across **every** project page on a project-scope run, not just the first one. The studio's `ProjectCanvas` (`packages/studio/src/components/canvas/project-canvas.jsx`) only mounts one page at a time, driven by a hash route. Previously the CLI navigated to the bare studio URL and waited for the first slot — non-first pages' slots never appeared in the DOM, so those captures failed with "slot not found" (or, on page-scope runs targeting a non-first page, timed out with "studio did not render any artboards within 30s"). The orchestrator now groups expanded artboards by `pagePath`, sets `window.location.hash = '#<pagePath>'` to drive the studio's `useHashRoute`, waits for that page's first slot to attach, then captures all of its artboards before moving on. A per-page render failure is isolated — other pages still write. No studio changes were needed; the hash-route primitive was already there for the dock's page picker.

## @lerret/cli 0.1.10 — 2026-05-22

### Fixed
- `@lerret/cli export` (structured / default layout) now includes the page name in each artboard's output path, matching the PRD shape `<out>/<page>[/<group>[/…]]/<asset.name>[-<variant>].<ext>`. Previously the page level was silently dropped, so a project with `landing/heroes/Card1.jsx` and `social/Banner.jsx` wrote both into a shared top level (`out/heroes/Card1.png`, `out/Banner.png`) — losing the page and risking same-named-folder collisions across pages. The fix is CLI-only: `buildOutputPath` derives the page name from `artboard.pagePath` and prepends it in structured mode. `--flat` is unaffected. The studio's in-browser ZIP exporter is unchanged (its ZIP is rooted at the export scope, so the omission is intentional there).

## @lerret/cli 0.1.9 — 2026-05-22

### Changed
- Canonical naming sweep: every user-visible reference to the bare `lerret dev` / `lerret export` invocation is now `@lerret/cli dev` / `@lerret/cli export` — including the CLI's own `printUsage()` banners, log-line prefixes (`@lerret/cli dev: project …`), error messages (`@lerret/cli: unknown command …`), all `apps/docs/content/*.mdx`, public READMEs, `CONTRIBUTING.md`, source/JSDoc comments, and BMad planning artifacts. The `bin` field still ships `lerret` on PATH after install, but `npx`-context invocations use the scoped form (the bare `lerret` package name on npm belongs to an unrelated deprecated project). Rationale recorded in `_bmad-output/planning-artifacts/adr-002-cli-package-naming.md`.

## @lerret/cli 0.1.8 — 2026-05-22

### Fixed
- `lerret export` against the bundled `dist-studio/` no longer fails on every artboard with `Failed to fetch dynamically imported module: /src/export/capture.js`. The page-side capture call now uses a `window.__lerret_capture` hook published by the studio's CLI-mode entry, which survives production bundling. The earlier `import('/src/export/capture.js')` only worked when Vite served the studio from source — against the production bundle (hashed chunks) the source path 404'd and the studio chrome cascaded into the downstream `useState` null error.
- `lerret export` now sets the same `react` / `react-dom` / `react/jsx-(dev-)runtime` resolve aliases `lerret dev` already had, so user `.jsx`/`.tsx` assets transform correctly when the CLI is serving the pre-built bundle.

## @lerret/cli 0.1.5 — 2026-05-22

### Changed
- Republished alongside the docs URL canonicalization. All README and badge references switched from `lerret-docs.web.app` to the branded `docs.lerret.io`. No code changes.

## @lerret/cli 0.1.4 — 2026-05-22

### Fixed
- Bundled studio UI no longer prompts users with the unusable `npx lerret …` form. The unsupported-browser screen now shows `npx @lerret/cli dev`; the "not a Lerret project" empty state now shows `npx create-lerret my-canvas` (the previous `npx lerret init` was broken on two counts — bare `lerret` is squatted on npm, and `init` is not a real subcommand).
- Sweep across docs, READMEs, source comments, and workflow files to scope every CLI reference to `@lerret/cli` in the contexts where the bare form would resolve to a different (unrelated, deprecated) npm package.

## @lerret/cli 0.1.3 — 2026-05-21

### Fixed
- `react/jsx-runtime` and `react/jsx-dev-runtime` now resolve from the CLI's bundled React when running outside a workspace install.
- Republished via `pnpm publish` to resolve the `workspace:^` specifier for `@lerret/core` (an earlier `npm publish` leaked the workspace protocol into the tarball).

## @lerret/cli 0.1.1 — 2026-05-21

### Added
- Per-package README shipped inside the npm tarball.

## @lerret/cli 0.1.0 — 2026-05-21

### Added
- First public release. Two subcommands: `lerret dev` (Vite dev server + bundled studio) and `lerret export` (headless Chromium via Playwright).
- Zero-install execution verified across npm, pnpm, yarn, and bun.

## @lerret/core 0.1.2 — 2026-05-22

### Changed
- Republished alongside the docs URL canonicalization. README points at `docs.lerret.io`. No code changes.

## @lerret/core 0.1.1 — 2026-05-21

### Added
- Per-package README.

## @lerret/core 0.1.0 — 2026-05-21

### Added
- First public release. Environment-agnostic engine: filesystem contract, project loader, watcher, config cascade with deep-merge semantics, four-tier prop resolution, variant resolution, props validation, export traversal helper.

## create-lerret 0.1.4 — 2026-08-18

### Added
- Default scaffold is now a five-page teaching kit instead of the three standalone social assets it shipped at 0.1.0. Each page teaches one Lerret idea and carries a Markdown card explaining it: `intro/` (welcome), `landing/` (config vars, `landing-hero.jsx` + `about-vars.md`), `social/` (`.data.json` sidecars, `tw-banner.jsx` + `og-card.jsx` with their data files), `brand/` (props validation, `business-card.jsx` + data), and `live/` (LiveRefresh, `clock.jsx` + `counter.jsx` with their `.config.json` files). A shared `vars` block in `.lerret/config.json` re-skins the kit.
- AI-tool integration files, rendered at scaffold time from `src/ai-content.js` rather than copied from the template: `.claude/` (an author skill and an edit command), `.cursor/rules/lerret.mdc`, `.github/copilot-instructions.md`, and `AGENTS.md`. Every file written is enumerated in the success message — no silent writes. They ship with minimal (`--no-samples`) scaffolds too, since an empty project is where authoring guidance helps most.
- `--no-ai-rules` skips all four AI-tool surfaces; `--ai-tools=<list>` scopes them to a comma-separated subset of `claude`, `cursor`, `copilot`, `agents`. Passing `--ai-tools` more than once is rejected rather than silently collapsed to the last value, which is what `node:util` `parseArgs` would otherwise do.
- `--preset <name>` scaffolds a named preset from `presets.json` in place of the teaching kit: `acme`, `appstore`, `producthunt`, `social-media`, `talks`, `personal`, `live`.
- `--demo` scaffolds the teaching kit, writes a `.lerret/.state/first-run.json` marker so the studio offers the walkthrough on first mount, and spawns `@lerret/cli dev --open`. Both the marker write and the spawn are best-effort — either failing leaves a working project rather than an error.
- Mutual exclusions, each rejected with an explanation rather than a silent precedence rule: `--no-ai-rules` with `--ai-tools`, `--preset` with `--no-samples`, `--demo` with `--preset`, and `--demo` with `--no-samples`.

### Changed
- `scripts/zero-install-smoke.sh` `verify_full_tree` now asserts the five-page teaching kit files (`intro/welcome.md`, `landing/landing-hero.jsx`, `social/tw-banner.jsx`, `brand/business-card.jsx`, `live/clock.jsx`) instead of the deleted `twitter-banner` / `instagram-square` / `youtube-thumbnail` paths, which made the smoke run fail against every scaffold since 0.1.4.
- `packages/create-lerret/README.md` "Options" and "What it produces" rewritten against the template and CLI source. The npm page was still advertising a `twitter-banner` / `instagram-square` / `youtube-thumbnail` kit the scaffolder no longer writes, and documented none of the flags above. The scaffold tree is now file-for-file what `fsp.cp` copies out of `template/.lerret/`.

## create-lerret 0.1.3 — 2026-05-22

### Changed
- Republished alongside the docs URL canonicalization. README points at `docs.lerret.io`. No code changes.

## create-lerret 0.1.2 — 2026-05-21

### Fixed
- Next-steps message now prints `npx @lerret/cli dev` (the bare `npx lerret dev` resolves to a different, unrelated npm package).

## create-lerret 0.1.1 — 2026-05-21

### Added
- Per-package README.

## create-lerret 0.1.0 — 2026-05-21

### Added
- First public release. Two scaffold modes: full template with sample assets (default) and minimal empty project (`--no-samples`).
- Zero runtime dependencies — the package is template files plus a single Node script.

[Unreleased]: https://github.com/belikely-united/lerret/compare/HEAD...HEAD
