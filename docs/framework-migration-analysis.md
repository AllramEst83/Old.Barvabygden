# Frontend Architecture Analysis: Modern Framework Migration vs. Vanilla HTML/CSS/JS

**Repository:** `C:\Users\kaywi\dev\Old.Barvabygden` ([barvabygden.se](https://barvabygden.se))  
**Date:** November 20, 2026  
**Deployment Model:** Local build/tooling → Manual SFTP synchronization via WinSCP to one.com (Apache shared hosting)

---

## 1. Executive Summary & Recommendation

**Verdict: Stay with Vanilla HTML5, CSS3 (Bootstrap 5), and Vanilla JavaScript.**

Migrating `Old.Barvabygden` to a modern frontend framework (such as React, Vue, Angular, Svelte, or Next.js/Nuxt) would require **high upfront effort (~15–30+ developer days)**, break or complicate your existing PowerShell verification and image-optimization pipeline, introduce significant **WinSCP deployment friction**, and deliver **almost zero end-user or maintainer benefit**.

`Old.Barvabygden` is a **content- and archive-centric community website** with very low interactive state complexity. Its recent architectural cleanups—folder restructuring (`pages/`, `fragments/`, `barva-bladet/`, `assets/`, `attic/`), automated `<picture>` WebP optimization, manifest-driven `.htaccess` 301 redirects, zero-dependency Reader Mode (`läsläge`), and AI agent skills (`.agents/skills/`)—have already solved the hard problems of maintaining this site.

The few remaining maintainability pain points (such as shared headers/footers across newly modernized subpages, repetitive HTML in `fragments/newsletter.html`, and duplicate code in `site-legacy.js`) can be solved in **1–2 days within the current vanilla stack** using tiny PowerShell scripts or lightweight Web Components—without introducing `node_modules`, a mandatory bundler step, or WinSCP upload churn.

---

## 2. Current Codebase Inventory & Architecture

A direct audit of `C:\Users\kaywi\dev\Old.Barvabygden` shows a well-organized hybrid of modernized Bootstrap 5 pages and preserved historical HTML archives:

| Layer | Files & Scope | Technical Characteristics |
| :--- | :--- | :--- |
| **Landing Page** | `index.html` (~2,033 lines) | Modern UTF-8 HTML5 + Bootstrap 5.0.2 single-page hub with 10 anchored sections (`#hero`, `#events`, `#about`, `#barvaif`, `#museum`, `#archive`, `#services`, `#community`, `#publications`, `#contact`). |
| **Runtime HTML Fragments** | `fragments/events.html` (~882 lines)<br>`fragments/newsletter.html` (~2,647 lines) | Fetched asynchronously by `assets/js/site.js` (`fetch()`) into `#events-container` and `#archiveAccordion`. `events.html` includes ~340 lines of inline copy-paste templates and documentation. |
| **Standalone Pages** | `pages/*.htm` (33 files) | 1 fully modernized Bootstrap 5 page (`stiftelsen-barva-bygdegard.htm`) + 32 legacy pages originally created in Microsoft FrontPage 5.0 / Word (HTML 4.0 Transitional, `<table>` layouts, `<font>` tags, mixed `UTF-8` and `windows-1252` encodings), targeted for incremental cleanup per `docs/modernization-plan.md`. |
| **Newsletter Archive** | `barva-bladet/<year>/` (1998–2019)<br>50 HTML issues + 19 PDFs + ~329 issue images | Historical issues (nr 1–54). HTML issues use a minimal modernized wrapper (`body.bb-legacy`, `.bb-topbar`, `<main class="container-lg bb-issue my-3">`) paired with the custom **Reader Mode** overlay while keeping original historical markup intact. |
| **Stylesheets** | `assets/css/*.css` (5 files, ~1,733 lines) | `site.css` (1,049 lines, CSS custom properties), `reader-mode.css` (425 lines), `barvagarden.css` (119 lines), `fallbacks.css` (88 lines), `lightbox.css` (52 lines). |
| **JavaScript** | `assets/js/*.js` (7 files, ~2,405 lines) | `site.js` (493 lines), `event-countdown.js` (423 lines), `reader-mode.js` (336 lines), `lightbox.js` (102 lines), `scroll-target.js` (21 lines), plus legacy IE/ES5 fallbacks `site-legacy.js` (639 lines) and `polyfills.js` (391 lines). |
| **Media & Images** | `assets/images/` + `barva-bladet/**/images/` | ~512 optimized live images + `.webp` siblings (~27 MB total, reduced from ~120 MB), wrapped in `<picture><source type="image/webp"><img ...></picture>`. |
| **Server Config** | `.htaccess` (269 lines) | HTTPS redirect, `RedirectMatch 404` protection for repo-only paths, cache headers, `AddType image/webp .webp`, and **206 generated `Redirect 301` rules** (130 page/PDF + 76 image redirects). |
| **PowerShell Tooling** | `scripts/*.ps1` + `*.csv` | `check-links.ps1`, `check-images.ps1`, `optimize-images.ps1`, `apply-image-pictures.ps1`, `build-redirects.ps1`, `update-version.ps1`, `check-live.ps1`, driven by `path-manifest.csv` (1,026 rows) and `image-manifest.csv` (542 rows). |

---

## 3. How the WinSCP + one.com Deployment Constraint Impacts This Decision

Your deployment workflow—building locally on Windows and manually synchronizing files to one.com over SFTP via **WinSCP**—is a decisive architectural factor:

### 3.1 Hosting Constraints on one.com
* **Static-Only Apache Hosting:** one.com serves static files with Apache `.htaccess`. There is no Node.js server runtime, meaning Server-Side Rendering (SSR) or Incremental Static Regeneration (ISR) in frameworks like Next.js, Nuxt, or SvelteKit cannot run on the server. Any framework **must** compile down to a 100% static export (`dist/` or `out/`).
* **URL & `.htaccess` Contract:** The live site enforces 206 `Redirect 301` rules in `.htaccess` and preserves historical `.htm` URLs (`/pages/kyrka.htm`, `/barva-bladet/2015/barva-news-2015-issue-46.htm`).

### 3.2 WinSCP Workflow: Vanilla vs. Framework Build (`dist/`)

| Deployment Aspect | Current Vanilla Stack | Modern Framework (Vite / React / Vue / Astro) |
| :--- | :--- | :--- |
| **Routine Event Update** | Edit `fragments/events.html` → Upload **1 file** in WinSCP (takes ~5 seconds). | Edit component/data → Run `npm run build` → Sync `dist/` in WinSCP. |
| **WinSCP "Delete files" Setting** | Kept **OFF** safely (`docs/deploy-runbook.md`) so legacy root media on one.com remain intact for external links. | Bundlers emit **content-hashed filenames** (`index-a8f3d1.js`). With "Delete files" OFF in WinSCP, old hashed JS/CSS bundles accumulate on one.com after every deploy. |
| **Upload Amplification (HTML Churn)** | Only the exact `.html`/`.htm` file you edited changes on disk. | Modifying a shared layout component or running a full SSG build regenerates **all ~85 HTML files** with new asset hashes and `mtime` timestamps, causing WinSCP to queue all 85+ pages for upload. |
| **27 MB Image/PDF Copy Churn** | Images live in place in the repo; untouched images keep their timestamps and are skipped by WinSCP. | Bundlers copy `public/` (27 MB of images/PDFs) into `dist/` on clean builds, resetting file timestamps. Unless WinSCP is strictly set to compare by size/checksum only, it will attempt to re-upload ~1,100 media files. |
| **Source vs. Deploy Root** | Repo root *is* the web root (filtered by the WinSCP exclusion mask). What you test locally is byte-for-byte what is uploaded. | Repo root is source code; WinSCP must be pointed at `dist/`. `.htaccess` and static assets must be copied into `dist/` on every build. |

---

## 4. Effort Assessment: Migrating to a Modern Frontend Framework

To evaluate migration fairly, we must distinguish between two very different types of modern frontend frameworks:
1. ** Option A — SPA / Component Frameworks (React, Vue, Svelte, Angular with Vite, or Next.jsStatic Export)**
2. ** Option B — Content-First Static Site Generators (Astro or Eleventy / 11ty)**

### 4.1 Task-by-Task Migration Effort Breakdown

| Component / Area | Effort (Option A: React / Vue / Next.js) | Effort (Option B: Astro / 11ty SSG) | Why It Takes This Effort |
| :--- | :---: | :---: | :--- |
| **1. Project Scaffold, Build Pipeline & `.htaccess` Integration** | **1–2 days** | **1 day** | Configure bundler, static asset pass-through, `.htm` file extension preservation (most frameworks output `/page/index.html` or `.html` by default, which breaks your `.htm` links and 206 `.htaccess` redirects), and WinSCP `dist/` output structure. |
| **2. Landing Page (`index.html` – 2,033 lines) & CSS** | **3–5 days** | **1.5–2 days** | In React/Vue, 2,033 lines of HTML must be converted into JSX/SFC syntax (`class` → `className`, self-closing tags, inline `style` strings → objects, Bootstrap JS data-attributes replaced or wired to lifecycle hooks). In Astro/11ty, standard HTML can be pasted into partials with minimal changes. |
| **3. Dynamic Fragments (`events.html` & `newsletter.html` – 3,529 lines)** | **2–3 days** | **1.5–2 days** | Extract ~10 active event cards (with rich custom tables, hero images, and club badges) and 54 newsletter issue entries (1998–2019) into structured JSON/Markdown collections and build card components. |
| **4. Interactive JS Modules (`site.js`, `event-countdown.js`, `lightbox.js`, `reader-mode.js`, `scroll-target.js`)** | **2–4 days** | **0.5–1 day** | In React/Vue, vanilla DOM manipulation (like `site.js` wrapping `<picture>` in shimmer skeletons or `reader-mode.js` cloning `<main>` and stripping attributes) conflicts with the Virtual DOM and must be rewritten as state/refs/hooks. In Astro/11ty, existing vanilla JS files can be kept almost as-is. |
| **5. Standalone Pages (`pages/*.htm` – 33 files)** | **8–15 days** | **3–8 days** | **The biggest bottleneck.** 32 of the 33 pages are legacy FrontPage/HTML4 files with table layouts, `<font>` tags, unclosed elements, and `windows-1252` encoding (e.g., `utst.htm`, `kyrka.htm`). JSX/Vue compilers **cannot parse malformed HTML4**. Migrating them into a component framework forces you to execute the entire `docs/modernization-plan.md` rewrite across all 32 pages up front, or leave them outside the framework in `public/pages/`. |
| **6. Newsletter Archive (`barva-bladet/<year>/*.htm` – 50 HTML issues)** | **Not Recommended (Keep static) / 10+ days if converted** | **Keep static (0.5 day pass-through)** | Per `.agents/skills/modernize-legacy-barva-bladet/SKILL.md`, these 50 archival issues must **not** have their historical table/Word markup rewritten. Even in a React/Vue project, these 50 `.htm` files would have to bypass the framework and sit raw in `public/barva-bladet/`. |
| **7. PowerShell QA & Image Tooling Adaptation (`scripts/*.ps1` & `.agents/skills/`)** | **2–4 days** | **1–2 days** | `check-links.ps1`, `check-images.ps1`, and `apply-image-pictures.ps1` scan tracked `.html/.htm/.css/.js` files in git. If source files become `.tsx`, `.vue`, `.astro`, or `.json`, `apply-image-pictures.ps1` can no longer auto-wrap `<img>` tags in `<picture>`, and link/image checkers must be rewritten to scan `dist/` and map errors back to source files. All 10 custom skills in `.agents/skills/` would also need updating. |
| **Total Estimated Effort** | **~18–33 days** *(or ~10–15 days if `pages/` & `barva-bladet/` are left as raw static files outside the framework)* | **~6–14 days** *(or ~4–6 days if legacy `pages/` & `barva-bladet/` are passed through untouched)* | — |

---

## 5. Technical Trade-Off Analysis: Does a Framework Solve Real Problems Here?

### 5.1 Why People Migrate to Frameworks vs. `Old.Barvabygden` Reality

1. **Complex Client-Side State Synchronization?**
   * *Framework strength:* Synchronizing deeply nested UI state (logged-in user state, shopping carts, real-time dashboards, multi-step forms).
   * *Barvabygden reality:* The site has **zero server mutations, zero auth, and zero complex state**. Its client-side logic consists of:
     * Updating text on `.js-event-countdown` every 60 seconds (`event-countdown.js`).
     * Toggling a CSS class on `#lightbox` and cycling an array of image URLs (`lightbox.js`).
     * Prepending cards with `data-added` within the last 2 days (`site.js`).
     * Cloning `<main>` into a reader overlay and saving `rm-theme` and `rm-font-size` in `localStorage` (`reader-mode.js`).
   * All of these are already written, tested, accessible, and under 1,400 lines of zero-dependency ES6 JavaScript.

2. **Component Reuse (Header, Footer, Event Cards, Archive Cards)?**
   * *Framework strength:* Avoiding copy-pasted navbars and card markup.
   * *Barvabygden reality:* This is the **only genuine advantage** a framework or SSG would provide:
     * Currently, as you modernize the 32 legacy pages in `pages/*.htm` (following `docs/modernization-plan.md`), each modernized page duplicates the `<head>`, `<header class="site-header">`, and `<footer>` boilerplate (as seen in `pages/stiftelsen-barva-bygdegard.htm`).
     * `fragments/newsletter.html` is 2,647 lines of repetitive Bootstrap accordion/card HTML for 54 issues.
   * **However**, you do not need React, Vue, or a Node.js bundler to eliminate header/footer duplication or generate `newsletter.html`. Both can be solved with a 40-line vanilla JS/PowerShell helper (detailed in Section 6).

3. **Performance & Bundle Size?**
   * *Framework impact:* Adding React + ReactDOM (+ optional router/Bootstrap wrapper) adds ~45–60 KB of gzipped JS that must parse and hydrate before the page is interactive. Worse, an SPA shifts HTML rendering to the client unless pre-rendered.
   * *Barvabygden reality:* The current site loads Bootstrap 5 CSS/JS from jsDelivr CDN plus ~15 KB of custom vanilla JS, with pre-optimized WebP `<picture>` images and zero hydration cost.

4. **Long-Term Maintenance & Contributor Experience?**
   * *Framework impact:* A Node.js toolchain introduces `package.json`, `node_modules/`, framework upgrades, and transitive dependency vulnerabilities. When a community site sits untouched for 4 months between seasonal event updates, returning to a Node/Vite project frequently means debugging broken npm packages or Node version incompatibilities before you can publish a 20-line event card.
   * *Barvabygden reality:* With vanilla HTML/CSS/JS, there are **zero runtime npm dependencies** (`npx sharp-cli@6.1.0` is only invoked on demand by `scripts/optimize-images.ps1` when adding new images). Five years from now, you can open `fragments/events.html` in any text editor, add an `<article class="event-card">`, upload that single file via WinSCP, and it will work immediately.

5. **Partial Migration ("Split Brain" Architecture) Trap:**
   * Because the 50 historical newsletters (`barva-bladet/<year>/*.htm`) and the 32 unmodernized FrontPage pages (`pages/*.htm`) cannot be fed into JSX/Vue templates without massive manual rewrites, migrating to React or Vue today would result in a **split architecture**: `index.html` running inside a React/Vue build pipeline while 82+ `.htm` files live as raw legacy static files in `public/`. That gives you the build complexity of a framework *plus* the maintenance of raw legacy HTML files.

---

## 6. Recommended Path Forward: Enhance the Existing Vanilla Architecture

Rather than migrating to a frontend framework, you should **stay with Vanilla HTML, CSS (Bootstrap 5), and JS**, and make four small, high-leverage improvements that address every real maintainability pain point in **~1–2 days total** while keeping your 1-file WinSCP deployment workflow intact.

### Improvement 1: Retire `site-legacy.js`, `polyfills.js`, and `document.write()` (~1–2 hours)
* **Current Pain:** `index.html` uses `<script>document.write(...)</script>` (lines 2013–2028) to conditionally load either `site.js` (493 lines) or `site-legacy.js` (639 lines, an ES5/XHR clone of `site.js`), alongside `polyfills.js` (391 lines) and `fallbacks.css` (88 lines). Every change to `site.js` has to be maintained twice or drifts out of sync, and `document.write()` blocks parser preloading in modern browsers.
* **Fix:** All browsers in active use (Chrome 60+, Edge 79+, Firefox 55+, Safari 12+) natively support `fetch`, `Promise`, `Array.from`, and CSS custom properties. Remove `polyfills.js`, `site-legacy.js`, and `document.write()`, and load `event-countdown.js` and `site.js` directly with `<script defer src="...">`. This cuts **~1,030 lines of duplicate JavaScript** immediately.

### Improvement 2: Solve Header/Footer Duplication on Modernized Subpages (~2–4 hours)
As you modernize the remaining pages in `pages/*.htm` per `docs/modernization-plan.md`, avoid duplicating the navbar and footer across 33 files using one of two zero-bundler options:
* **Option 2A (Client-Side Custom Element / Fragment Include):** Create a tiny `assets/js/site-shell.js` (~40 lines) defining `<site-header>` and `<site-footer>` (or injecting `fragments/header.html` and `fragments/footer.html`). Every modernized page in `pages/*.htm` stays a normal static `.htm` file with zero build step.
* **Option 2B (PowerShell Stamp Script in `scripts/`):** Similar to how `scripts/apply-image-pictures.ps1` and `scripts/build-redirects.ps1` already work, add a 50-line `scripts/sync-shell.ps1` that stamps the shared `<header>` and `<footer>` block between `# BEGIN site-header` / `# END site-header` comment markers in modernized `pages/*.htm` files. This keeps 100% static HTML on disk (great for SEO and `check-links.ps1`) with zero runtime fetch.

### Improvement 3: Optional Data-Driven Generator for `fragments/newsletter.html` (~2–3 hours)
* **Current Pain:** `fragments/newsletter.html` is 2,647 lines of identical Bootstrap accordion/card markup for 54 issues.
* **Fix:** If editing `fragments/newsletter.html` by hand feels verbose, store the issue metadata in a small `scripts/newsletter-issues.csv` (or `.json`) and add a 40-line `scripts/build-newsletter-fragment.ps1` that writes `fragments/newsletter.html`.
  * You keep the exact same static output file (`fragments/newsletter.html`), `check-links.ps1` continues to validate it on disk, and WinSCP still uploads just that single file when an issue is added.

### Improvement 4: Extend `scripts/update-version.ps1` to Cover `pages/*.htm` (~30 minutes)
* **Current Pain:** `scripts/update-version.ps1` defaults to updating `?v=yyyy.MM.dd.HHmm` only in `index.html`, whereas modernized subpages like `pages/stiftelsen-barva-bygdegard.htm` and `barva-bladet/<year>/*.htm` also link `site.css`, `barvagarden.css`, `reader-mode.css`, and `reader-mode.js`.
* **Fix:** Update `scripts/update-version.ps1` (or pass only files modified in `git status`) so cache-busting query parameters are only bumped on files whose target `.css`/`.js` actually changed—preventing unnecessary WinSCP uploads of untouched HTML files.

---

## 7. Decision Matrix Summary

| Criterion | Stay Vanilla HTML/CSS/JS (+ Minor Script Enhancements) | Content SSG (Astro / 11ty Static Build) | SPA / Meta-Framework (React / Vue / Next.js) |
| :--- | :--- | :--- | :--- |
| **Migration Effort** | **0 days** (1–2 days for optional improvements) | **6–14 days** | **18–33 days** |
| **WinSCP Upload Experience** | **Excellent** (upload only the 1–2 edited files; no timestamp or hash churn) | **Moderate** (must sync `dist/`; risk of full-site HTML timestamp churn) | **Poor** (content-hashed bundles accumulate on one.com when "Delete files" is OFF; full-site HTML churn) |
| **Compatibility with 32 Legacy `pages/*.htm` & 50 `barva-bladet/*.htm`** | **Native** (coexists seamlessly; modernize page-by-page at your own pace) | **Pass-through required** (legacy HTML4 cannot be parsed as components without cleanup) | **Incompatible** (JSX/Vue compilers reject HTML4; forces upfront rewrite or split-brain `public/` folder) |
| **Compatibility with PowerShell Scripts (`check-links`, `check-images`, `apply-image-pictures`)** | **100% compatible as-is** | **Requires adapting scripts** to run post-build against `dist/` | **Breaks source-level scripts** (JSX/Vue files cannot be mutated by `apply-image-pictures.ps1`) |
| **Long-Term Maintenance (Zero-Touch Resilience)** | **Best** (zero `node_modules` rot; editable in any text editor years later) | **Medium** (Node/npm toolchain must be kept working to build & deploy) | **Worst** (high dependency churn for a seasonal community website) |
| **Runtime Performance & SEO** | **Excellent** (zero framework JS payload, instant static HTML + WebP) | **Excellent** (zero/minimal JS payload) | **Worse** (45–150 KB JS bundle overhead; risk of broken `.htm` SEO if routed client-side) |
| **Overall Recommendation** | **STRONGLY RECOMMENDED** | Only consider if you ever rebuild all 32 legacy pages from scratch | **NOT RECOMMENDED** |
