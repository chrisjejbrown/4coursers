# Coursera to AEM Edge Delivery Services — Migration Documentation

## Table of Contents

1. [Project Overview](#project-overview)
2. [Source & Target Architecture](#source--target-architecture)
3. [Repository & Deployment](#repository--deployment)
4. [Design System](#design-system)
5. [Page Structure](#page-structure)
6. [Custom Blocks](#custom-blocks)
7. [Navigation & Footer](#navigation--footer)
8. [Import Infrastructure](#import-infrastructure)
9. [Content Files](#content-files)
10. [AEM Universal Editor Integration](#aem-universal-editor-integration)
11. [Known Issues & Resolutions](#known-issues--resolutions)
12. [Deployment Checklist](#deployment-checklist)
13. [File Reference](#file-reference)

---

## Project Overview

This project migrates the **Coursera "New on Coursera" explore page** (`https://www.coursera.org/explore/new-on-coursera`) to Adobe Edge Delivery Services (EDS) using the **xwalk (crosswalk)** approach with Universal Editor support.

| Property | Value |
|---|---|
| **Project type** | AEM EDS xwalk (markup delivery) |
| **Source URL** | `https://www.coursera.org/explore/new-on-coursera` |
| **AEM Author** | `author-p107109-e1000961.adobeaemcloud.com` |
| **AEM Site Path** | `/content/coursera` |
| **AEM DAM Path** | `/content/dam/coursera` |
| **GitHub Repo** | `chrisjejbrown/4coursers` |
| **fstab Repo** | `chrisjejbrown/coursers/main` |
| **Branch** | `aem-20260313-1151` |
| **Sidekick Library** | `sta-xwalk-boilerplate--aemysites` |

---

## Source & Target Architecture

### Source (Coursera)
- React-based SPA with dynamically-generated CSS class names (e.g., `css-198siyw`, `cds-211`)
- Images served through a proxy layer at `d3njjcbhbojbot.cloudfront.net/api/utilities/v1/imageproxy/`
- Underlying image CDNs: `d15cw65ipctsrr.cloudfront.net`, `images.ctfassets.net`, `s3.amazonaws.com/coursera/`, `coursera-course-photos.s3.amazonaws.com`

### Target (AEM EDS)
- Server-side rendered HTML with client-side block decoration
- Content authored in AEM Universal Editor, delivered via `franklin.delivery` markup endpoint
- Block code (JS/CSS) served from GitHub via AEM CDN
- Images referenced via direct CDN URLs (bypassing Coursera's proxy layer)

---

## Repository & Deployment

### Git History

```
*   9a24c44 Merge branch 'aem-20260313-1151' (local main)
|\
| * 1d37242 Add tabs-industry block (CSS rewrite + JS grouping fix)
| * 5aec21e Fix image URLs: use direct CDN sources instead of local paths
| * 29fa745 Update 21 files (styling fixes)
| * 7d16edd Update 3 files (content updates)
* | fbc362c Merge pull request #1 (initial migration)
|\|
| * 56edcfa Add 8 blocks, update importer
* | 36db0c0 Update mountpoint URL in fstab.yaml
|/
* 42fad05 Initial commit (EDS xwalk boilerplate)
```

### Deployment Status

| Item | Status |
|---|---|
| Initial blocks + importer (56edcfa) | Merged to `main` via PR #1 |
| CSS/styling fixes (29fa745) | On feature branch — **needs push to main** |
| Image URL fixes (5aec21e) | On feature branch — **needs push to main** |
| Tabs-industry fix (1d37242) | On feature branch — **needs push to main** |
| Local main merge (9a24c44) | Local only — **needs `git push origin main`** |

### fstab.yaml Configuration

```yaml
mountpoints:
  /:
    url: "https://author-p107109-e1000961.adobeaemcloud.com/bin/franklin.delivery/chrisjejbrown/coursers/main"
    type: "markup"
    suffix: ".html"
```

> **Note**: The fstab references repo name `coursers` while the GitHub repo is named `4coursers`. The `36db0c0` commit on `main` updated the mountpoint URL, and AEM resolves this correctly.

---

## Design System

The design system was extracted from Coursera's website and mapped to EDS CSS custom properties in `styles/styles.css`.

### Color Palette

| Token | Value | Usage |
|---|---|---|
| `--background-color` | `#ffffff` | Page background |
| `--light-color` | `#f2f5fa` | Light/highlight sections |
| `--dark-color` | `#0f1114` | Dark sections, footer |
| `--text-color` | `#0f1114` | Primary text |
| `--text-color-secondary` | `#5b6780` | Subtitles, captions |
| `--link-color` | `#0056d2` | Links, primary buttons, active tabs |
| `--link-hover-color` | `#003e99` | Link hover state |
| `--border-color` | `#dae1ed` | Borders, dividers |
| `--accent-color` | `#0056d2` | Accent elements (same as link) |
| `--accent-light` | `#e3eeff` | Light accent backgrounds |
| `--overlay-background-color` | `#e3eeff` | Overlays |

### Typography

| Token | Value |
|---|---|
| `--body-font-family` | "Source Sans Pro", source-sans-pro-fallback, sans-serif |
| `--heading-font-family` | "Source Sans Pro", source-sans-pro-fallback, sans-serif |
| `--heading-letter-spacing` | -0.01em |

Font loaded via Google Fonts (`fonts.css`): Source Sans Pro 400, 400i, 600, 600i, 700.

A fallback font face (`source-sans-pro-fallback`) is defined using local Arial with `size-adjust: 100%` to minimize CLS.

Self-hosted `.woff2` files are also available in `/fonts/` (Roboto variants, from the boilerplate — not currently used).

### Font Sizes

| Token | Mobile | Desktop (≥900px) |
|---|---|---|
| `--heading-font-size-xxl` | 28px | 36px |
| `--heading-font-size-xl` | 24px | 28px |
| `--heading-font-size-l` | 20px | 24px |
| `--heading-font-size-m` | 18px | 20px |
| `--heading-font-size-s` | 16px | 18px |
| `--heading-font-size-xs` | 14px | 16px |
| `--body-font-size-m` | 16px | 16px |
| `--body-font-size-s` | 14px | 14px |
| `--body-font-size-xs` | 12px | 12px |

### Spacing Scale

| Token | Value |
|---|---|
| `--spacing-xs` | 4px |
| `--spacing-s` | 8px |
| `--spacing-m` | 16px |
| `--spacing-l` | 24px |
| `--spacing-xl` | 32px |
| `--spacing-xxl` | 48px |

### Responsive Breakpoints

All custom blocks use a consistent two-breakpoint system:

| Breakpoint | Target |
|---|---|
| `< 600px` | Mobile (single column) |
| `≥ 600px` | Tablet (2 columns typically) |
| `≥ 900px` | Desktop (3-4 columns, side-by-side layouts) |

### Section Variants

| Class | Background | Text |
|---|---|---|
| `.light` / `.highlight` | `var(--light-color)` | Default |
| `.dark` | `var(--dark-color)` | White |
| `.accent` | `var(--accent-light)` | Default |

### Button Styles

- **Primary**: Blue background (`--link-color`), white text, 8px border-radius
- **Secondary**: Transparent background, blue text, no border
- **Disabled**: 50% opacity, no pointer events

---

## Page Structure

The migrated page (`explore/new-on-coursera.html`) contains **6 content sections** plus a metadata block:

```
┌─────────────────────────────────────────────┐
│ SECTION 1: Hero Banner                       │
│ ┌─────────────────────────────────────────┐  │
│ │ Promo bar (Google AI Certificate CTA)   │  │
│ └─────────────────────────────────────────┘  │
│ ┌─────────────────────────────────────────┐  │
│ │ hero-discovery block                    │  │
│ │ "Discover new courses on Coursera"      │  │
│ │ [Image] + [Text + CTA]                 │  │
│ └─────────────────────────────────────────┘  │
├─────────────────────────────────────────────┤
│ SECTION 2: Trending New Courses              │
│ <h2> heading                                 │
│ ┌─────────────────────────────────────────┐  │
│ │ cards-course block (16 course cards)    │  │
│ │ 4-column grid with images               │  │
│ └─────────────────────────────────────────┘  │
├─────────────────────────────────────────────┤
│ SECTION 3: Coursera Plus Promo               │
│ ┌─────────────────────────────────────────┐  │
│ │ hero-promo block                        │  │
│ │ Dark card with logo + CTA               │  │
│ └─────────────────────────────────────────┘  │
├─────────────────────────────────────────────┤
│ SECTION 4: New Courses by Industry           │
│ <h2> heading                                 │
│ ┌─────────────────────────────────────────┐  │
│ │ tabs-industry block (5 tabs)            │  │
│ │ Pill-style tab buttons                  │  │
│ │ 4-column course grid per tab            │  │
│ └─────────────────────────────────────────┘  │
├─────────────────────────────────────────────┤
│ SECTION 5: Explore More on Coursera          │
│ <h2> heading                                 │
│ ┌─────────────────────────────────────────┐  │
│ │ cards-explore block (3 text cards)      │  │
│ │ No images, CTA links                    │  │
│ └─────────────────────────────────────────┘  │
├─────────────────────────────────────────────┤
│ SECTION 6: World-Class Learning              │
│ <h2> heading                                 │
│ ┌─────────────────────────────────────────┐  │
│ │ columns-features block (3 columns)      │  │
│ │ Feature text without images             │  │
│ └─────────────────────────────────────────┘  │
└─────────────────────────────────────────────┘
```

---

## Custom Blocks

Six custom block variants were created for this migration. All follow EDS conventions with `decorate()` export, CSS custom properties, and consistent responsive breakpoints.

### hero-discovery

**Purpose**: Full-bleed blue hero banner with image and call-to-action.

| Property | Detail |
|---|---|
| **Files** | `blocks/hero-discovery/hero-discovery.js`, `hero-discovery.css` |
| **JS Decoration** | No-op (CSS-only styling) |
| **Layout** | Stacked mobile; `flex-direction: row-reverse` desktop (image right, text left) |
| **Visual** | Blue background (`--link-color`), white text, inverted button colors |
| **Full-bleed** | Yes — wrapper `max-width: unset`, content constrained to `--content-max-width` |
| **Image size** | 280px mobile, 360px desktop |

### cards-course

**Purpose**: Grid of course cards with thumbnail images, provider name, course title, and type.

| Property | Detail |
|---|---|
| **Files** | `blocks/cards-course/cards-course.js`, `cards-course.css` |
| **JS Decoration** | Converts rows to `<ul>/<li>` list; classifies divs as image or body; optimizes images at 750px width |
| **Layout** | CSS Grid: 1 col → 2 col (600px) → 4 col (900px) |
| **Visual** | Rounded cards (`border-radius: 16px`), border, hover shadow, `aspect-ratio: 16/9` images |
| **AEM UE** | Uses `moveInstrumentation()` for Universal Editor support |

### cards-explore

**Purpose**: Text-only information cards without images, linking to explore categories.

| Property | Detail |
|---|---|
| **Files** | `blocks/cards-explore/cards-explore.js`, `cards-explore.css` |
| **JS Decoration** | Same as cards-course (rows to `<ul>/<li>`) |
| **Layout** | CSS Grid: 1 col → 2 col (600px) → 3 col (900px) |
| **Visual** | Images hidden (`display: none`); buttons restyled as text links |
| **Difference** | 3 columns at desktop (vs 4 for cards-course); no visible images |

### hero-promo

**Purpose**: Contained promotional card with dark background, logo, heading, and CTA.

| Property | Detail |
|---|---|
| **Files** | `blocks/hero-promo/hero-promo.js`, `hero-promo.css` |
| **JS Decoration** | No-op (CSS-only styling) |
| **Layout** | CSS Grid: stacked mobile; `2fr 3fr` desktop (image:text ratio ~40:60) |
| **Visual** | Dark background (`--dark-color`), rounded corners, white text, inverted buttons |
| **Contained** | Yes — stays within `--content-max-width` (not full-bleed) |
| **Logo** | First paragraph's image in text column sized to `width: 160px` |

### tabs-industry

**Purpose**: Accessible tabbed interface showing courses grouped by industry vertical.

| Property | Detail |
|---|---|
| **Files** | `blocks/tabs-industry/tabs-industry.js`, `tabs-industry.css` |
| **JS Decoration** | Builds ARIA tab interface (tablist/tab/tabpanel roles); groups flat `h3 + p + p` sequences into `.tabs-industry-item` wrapper divs |
| **Layout** | Tab bar: horizontal scroll with pills; Panel grid: 1 col → 2 col (600px) → 4 col (900px) |
| **Visual** | Pill-shaped tab buttons (`border-radius: 32px`), active tab blue fill, progressive border direction changes across breakpoints |
| **ARIA** | Full keyboard accessibility, `aria-selected`, `aria-hidden`, `aria-controls`, `aria-labelledby` |
| **Multiple instances** | Supports multiple tab blocks per page via global counter |

**Key implementation detail**: The content in each tab panel arrives as flat `h3, p, p, h3, p, p...` elements. The JS decoration groups these into `.tabs-industry-item` wrappers, which are then laid out in a responsive CSS Grid.

### columns-features

**Purpose**: Multi-column text feature list without images.

| Property | Detail |
|---|---|
| **Files** | `blocks/columns-features/columns-features.js`, `columns-features.css` |
| **JS Decoration** | Counts columns, adds dynamic class `columns-features-{N}-cols`, marks image-only columns |
| **Layout** | Flexbox: stacked mobile; side-by-side at 900px (`flex: 1` per child) |
| **Visual** | Clean text layout with `--heading-font-size-l` headings, secondary text color for paragraphs |
| **Image ordering** | Mobile: images first (`order: 0`), text second (`order: 1`); desktop: DOM order |

---

## Navigation & Footer

### Navigation (`nav.plain.html`)

Three-section EDS navigation structure:

1. **nav-brand**: "Coursera" text link to `/`
2. **nav-sections**: Dropdown menu with Explore (Browse All, Most Popular, New on Coursera, AI Skills), Degrees, Certificates, Coursera Plus, For Enterprise
3. **nav-tools**: Search, **Join for Free** (bold primary CTA), Log In

The header block (`blocks/header/`) provides:
- Mobile hamburger menu with animated CSS icon (bars → X)
- Desktop dropdown menus with CSS triangle pointers
- Keyboard accessibility (Escape to close, Enter/Space for dropdowns)
- Optional breadcrumbs (enabled via page metadata)
- `matchMedia` responsive behavior switching

### Footer (`footer.plain.html`)

Two-part footer loaded as a fragment:

1. **Columns block** (3 columns):
   - **Coursera**: 14 links (About, Catalog, Coursera Plus, Degrees, etc.)
   - **Community**: 6 links (Learners, Partners, Beta Testers, Blog, etc.)
   - **More**: 11 links (Press, Investors, Terms, Privacy, etc.)

2. **Copyright bar**: "(c) 2026 Coursera Inc. All rights reserved." with social links (Facebook, LinkedIn, Twitter, YouTube, Instagram)

---

## Import Infrastructure

### Page Templates (`tools/importer/page-templates.json`)

Defines the `explore-page` template with CSS selectors mapping Coursera's DOM to EDS blocks:

| Block | Coursera CSS Selector |
|---|---|
| `hero-discovery` | `div.cds-211 > div.css-198siyw` |
| `cards-course` | `div.css-set5t7 section.rc-ProductCardCollection` |
| `hero-promo` | `div.css-1pntud3 section.css-1p9byib` |
| `tabs-industry` | `div.css-1idvyae` |
| `cards-explore` | `div.css-1ubt0nh ~ section.css-1p9byib` |
| `columns-features` | `div.css-2iox3` |

### Block Parsers (`tools/importer/parsers/`)

Six parsers, one per custom block. Each parser:
1. Receives a DOM element matching the template selector
2. Extracts content (headings, text, images, links)
3. Returns an EDS-compatible block table structure

| Parser | Input | Output |
|---|---|---|
| `hero-discovery.js` | Hero section DOM | 1-row block with image + richtext cells |
| `cards-course.js` | Product card collection | Multi-row block with image + text per card |
| `hero-promo.js` | Promo banner DOM | 1-row block with image + text cells |
| `tabs-industry.js` | Tab panel DOM | Multi-row block with tab title + content cells |
| `cards-explore.js` | Explore cards DOM | Multi-row block with text content cells |
| `columns-features.js` | Feature columns DOM | Multi-row block with feature descriptions |

### Transformers (`tools/importer/transformers/`)

| Transformer | Purpose |
|---|---|
| `coursera-cleanup.js` | Pre-import DOM cleanup: removes navigation, footer, scripts, and Coursera-specific wrappers |
| `coursera-sections.js` | Post-import: inserts section breaks (`---`) between major content areas based on template section definitions |

### Import Script (`tools/importer/import-explore-page.js`)

Main orchestrator that:
1. Runs `beforeTransform` hooks (cleanup)
2. Finds blocks on page using template selectors
3. Executes each block's parser
4. Runs `afterTransform` hooks (section breaks)
5. Applies WebImporter built-in rules (metadata, images)
6. Generates sanitized output path

A bundled version (`import-explore-page.bundle.js`) is provided for direct execution.

---

## Content Files

### Delivered Content

| File | Purpose |
|---|---|
| `explore/new-on-coursera.html` | Main page HTML (served by `aem up` dev server) |
| `nav.plain.html` | Navigation fragment (root level) |
| `footer.plain.html` | Footer fragment (root level) |

### AEM Upload Content

| File | Purpose |
|---|---|
| `content/explore/new-on-coursera.plain.html` | Page content for AEM upload |
| `content/nav.plain.html` | Navigation content for AEM upload |
| `content/footer.plain.html` | Footer content for AEM upload |
| `content/explore/media/` | 20 image assets (624KB total) |

### Image Strategy

Images were originally imported as local files but later switched to **direct CDN URLs** to avoid dependency on GitHub push for image delivery:

| CDN | Usage | Example |
|---|---|---|
| `d15cw65ipctsrr.cloudfront.net` | Course card thumbnails | AI-Professional-Cert_Hero_AMMAAR.png |
| `images.ctfassets.net` | Hero and promo images | landingpageheroimage.webp |
| `s3.amazonaws.com/coursera/` | Partner grid | Grid_Coursera_Partners_updated.png |
| `coursera-course-photos.s3.amazonaws.com` | Course photos | composer-02.png |

These direct URLs bypass Coursera's image proxy layer (`d3njjcbhbojbot.cloudfront.net/api/utilities/v1/imageproxy/`) for cleaner, parameter-free URLs.

---

## AEM Universal Editor Integration

### Component Definitions (`component-definition.json`)

Registers all blocks for the Universal Editor in three groups:
- **Default Content**: Text, Title, Image, Button
- **Sections**: Section (with style multiselect: Highlight)
- **Blocks**: 27 entries including 6 custom migration blocks

### Component Models (`component-models.json`)

Defines field structures for Universal Editor authoring:

| Model ID | Key Fields |
|---|---|
| `tabs-industry-item` | title (text), content_heading (text), content_headingType (select), content_image (reference), content_richtext (richtext) |
| `card` | image (reference), text (richtext) |
| `carousel-item` | media_image (reference), media_imageAlt (text), content_text (richtext) |
| `columns-features` | columns (number), rows (number) |
| `hero-discovery` | image (reference), imageAlt (text), text (richtext) |
| `hero-promo` | image (reference), imageAlt (text), text (richtext) |

Fields with a shared prefix (e.g., `content_heading`, `content_richtext`) are grouped into a single table cell during markup delivery.

### Component Filters (`component-filters.json`)

Defines allowed child components for each container type. Custom blocks have their own filters:
- `tabs-industry` → allows `tabs-industry-item` children
- `cards-course` / `cards-explore` → allows `card` children
- `columns-features` → allows `column` children

> **Note**: Custom variants (`tabs-industry`, `cards-course`, `cards-explore`, `columns-features`, `hero-discovery`, `hero-promo`) are NOT in the `section` filter. Authors cannot add these blocks via the Universal Editor — they must be present in the imported content. Add them to the section filter if authoring support is needed.

---

## Known Issues & Resolutions

### 1. Image 404s (Resolved)

**Problem**: AEM resolved local image paths (`/explore/media/filename.png`) against `www.coursera.org` instead of the project CDN.

**Resolution**: Replaced all 20 image paths with direct source CDN URLs (bypassing Coursera's proxy layer). The direct URLs are publicly accessible without query parameters.

**Commit**: `5aec21e`

### 2. Tabs-Industry Broken Grid Layout (Resolved)

**Problem**: Flat `h3 + p + p + h3 + p + p...` content in tab panels caused `grid-template-columns: repeat(4, 1fr)` to put each element in its own grid cell, resulting in a broken layout.

**Resolution**: Added JS decoration to group each `h3 + following p` elements into `.tabs-industry-item` wrapper divs. Rewrote CSS to target these grouped items.

**Commit**: `1d37242`

### 3. CSS Lint: no-descending-specificity (Resolved)

**Problem**: `.tabs-industry .tabs-industry-list button p` (specificity 0,2,2) appeared before `.tabs-industry .tabs-industry-item p` (specificity 0,2,1), violating the `no-descending-specificity` stylelint rule.

**Resolution**: Simplified the button paragraph selector to `.tabs-industry button p` (specificity 0,1,2), ensuring ascending specificity order.

### 4. Git Push Authentication (Environment Limitation)

**Problem**: `fatal: could not read Username for 'https://github.com'` — no GitHub credentials in the development environment.

**Workaround**: Code must be pushed from the user's local machine. The local `main` branch has been merged with all fixes and is ready for `git push origin main`.

### 5. Stale Code on GitHub Main (Current)

**Problem**: PR #1 merged commit `56edcfa` but not the subsequent fixes (`29fa745`, `5aec21e`, `1d37242`). AEM serves the old block code causing broken tabs display.

**Resolution**: Push updated `main` branch:
```bash
git checkout main
git push origin main
```

### 6. Section Filter Missing Custom Blocks (Note)

**Problem**: Custom block variants are not listed in the `section` filter in `component-filters.json`, preventing authors from adding them via Universal Editor.

**Resolution** (if needed): Add entries to the section filter:
```json
{
  "id": "section",
  "components": [
    "accordion", "button", "cards", "cards-course", "cards-explore",
    "carousel", "columns", "columns-features", "embed", "fragment",
    "form", "hero", "hero-discovery", "hero-promo", "image", "quote",
    "search", "tabs", "tabs-industry", "table", "text", "title", "video"
  ]
}
```

---

## Deployment Checklist

- [x] Initial blocks and importer created
- [x] Page content imported and structured
- [x] Design system extracted (colors, typography, spacing)
- [x] Custom block CSS/JS implemented (6 blocks)
- [x] Navigation content migrated
- [x] Footer content migrated
- [x] Image URLs switched to direct CDN sources
- [x] Tabs-industry grouping fix applied
- [x] CSS lint issues resolved
- [x] Component definitions registered for Universal Editor
- [x] Component models defined for all blocks
- [x] Component filters defined for block containers
- [x] Local `main` merged with all fixes
- [ ] **Push updated `main` to GitHub** (`git push origin main`)
- [ ] Verify AEM CDN picks up new block code
- [ ] Verify tabs-industry renders correctly on AEM preview
- [ ] Verify all images load on AEM-delivered pages
- [ ] Add custom blocks to section filter (if UE authoring needed)
- [ ] Upload content to AEM author instance
- [ ] Verify Universal Editor editing experience

---

## File Reference

### Block Files

```
blocks/
├── cards-course/
│   ├── _cards-course.json          # UE block definition
│   ├── cards-course.css            # Responsive card grid styles
│   ├── cards-course.js             # Row-to-list decoration + image optimization
│   └── metadata.json               # Migration metadata
├── cards-explore/
│   ├── _cards-explore.json
│   ├── cards-explore.css           # Text-only card styles (images hidden)
│   ├── cards-explore.js            # Row-to-list decoration
│   └── metadata.json
├── columns-features/
│   ├── _columns-features.json
│   ├── columns-features.css        # Flexbox feature columns
│   ├── columns-features.js         # Column counting + image detection
│   └── metadata.json
├── hero-discovery/
│   ├── _hero-discovery.json
│   ├── hero-discovery.css          # Full-bleed blue hero
│   ├── hero-discovery.js           # No-op decorator
│   └── metadata.json
├── hero-promo/
│   ├── _hero-promo.json
│   ├── hero-promo.css              # Dark contained promo card
│   ├── hero-promo.js               # No-op decorator
│   └── metadata.json
└── tabs-industry/
    ├── _tabs-industry.json
    ├── tabs-industry.css           # Pill tabs + responsive course grid
    ├── tabs-industry.js            # ARIA tabs + h3/p grouping
    └── metadata.json
```

### Configuration Files

```
component-definition.json           # Universal Editor block registry
component-filters.json              # Block containment rules
component-models.json               # Block field definitions
fstab.yaml                          # AEM markup delivery config
head.html                           # Page head (fonts, scripts, styles)
.migration/project.json             # Migration project metadata
```

### Content Files

```
explore/new-on-coursera.html        # Delivered page HTML
nav.plain.html                      # Navigation fragment
footer.plain.html                   # Footer fragment
content/explore/new-on-coursera.plain.html  # AEM upload content
content/nav.plain.html              # AEM upload navigation
content/footer.plain.html           # AEM upload footer
content/explore/media/              # 20 image assets
```

### Import Infrastructure

```
tools/importer/
├── import-explore-page.js          # Main import orchestrator
├── import-explore-page.bundle.js   # Bundled version
├── urls-explore-page.txt           # Source URLs
├── page-templates.json             # Template + selector definitions
├── parsers/                        # 6 block parsers
│   ├── cards-course.js
│   ├── cards-explore.js
│   ├── columns-features.js
│   ├── hero-discovery.js
│   ├── hero-promo.js
│   └── tabs-industry.js
├── transformers/                   # 2 DOM transformers
│   ├── coursera-cleanup.js
│   └── coursera-sections.js
└── reports/                        # Import reports
```

### Styles & Scripts

```
styles/
├── styles.css                      # Coursera design system + global styles
├── fonts.css                       # Google Fonts import (Source Sans Pro)
└── lazy-styles.css                 # Lazy-loaded styles

scripts/
├── aem.js                          # EDS core runtime
├── scripts.js                      # Page lifecycle + moveInstrumentation
├── editor-support.js               # Universal Editor integration
├── editor-support-rte.js           # Rich Text Editor support
├── placeholders.js                 # i18n placeholder utility
├── dompurify.min.js                # DOM sanitization library
└── delayed.js                      # Delayed loading stub
```
