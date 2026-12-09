# Kitterman Family Website — Design & Layout Specification

## 1. Visual Style & Global Features
- **Site Title:** Kitterman Family
- **Hero Banner:** Full-width hero banner at the top of the homepage (and configurable per-page background/banner support for future customization).
- **Per-Page Background Image Support:** Design layout components to accept an optional `backgroundImage` prop/frontmatter field so individual pages (Home, Terry, Rachael, Kids, About) can have custom background images added later without refactoring.

## 2. Top Navigation Bar & Dropdown Structure
Update `src/data/navigation.json` and `src/components/Navbar.astro` (plus the mobile menu drawer) to support top-level links and dropdown sub-menus:
- **Home** (`/`)
- **Rachael** *(Dropdown)*
  - Books (`/rachael/books/`)
  - Details (`/rachael/details/`)
- **Terry** *(Dropdown)*
  - Books (`/terry/books/`)
  - Details (`/terry/details/`)
- **Kids** (`/kids/`)
- **About** (`/about/`)

## 3. Page-by-Page Layout Requirements

### Homepage (`/`)
- **Top Section:** Hero banner welcoming visitors to the Kitterman Family site.
- **Main Content Section:** Blog post feed explicitly labeled with the heading **"Family Happenings"**, displaying chronological family updates and Christmas letters from `src/content/posts/`.

### Author Book Pages (`/rachael/books/` and `/terry/books/`)
- **Layout:** Clean list/grid of book cards managed via Sveltia CMS (`src/data/rachael-books.json` and `src/data/terry-books.json`).
- **Each Book Card Contains:**
  1. **Cover Image**
  2. **Title**
  3. **Brief Description**
  4. **Up to 3 Purchase / Reading Links** (e.g., Button 1: "Read on Kindle" + URL; Optional Button 2: "Read on Inkitt" or custom platform label + URL).

### Author Details Pages (`/rachael/details/` and `/terry/details/`)
- **Layout:** Bio/author details page rendered from Markdown (`src/content/spec/rachael-details.md` and `src/content/spec/terry-details.md`) so each author can edit their own bio and details in Sveltia CMS.

### Kids Section (`/kids/`)
- **Layout:** Static overview page rendered from Markdown (`src/content/spec/kids.md`) serving as a placeholder hub until individual kid pages or subdomains are added later.

### About Page (`/about/`)
- **Layout:** Rendered from Markdown (`src/content/spec/about.md`) containing:
  - Family introduction
  - Curated list of useful links
  - Website contact email address (e.g., `contact@kittermanfamily.org`)

## 4. Technical & Sveltia CMS Guardrails (Do Not Break)
- **Preserve Sveltia CMS:** Keep `public/admin/index.html` and `public/admin/config.yml` intact and working with **Sveltia CMS Additions**.
- **CMS-Editable Data:** Store Rachael's books, Terry's books, navigation items, and page Markdown files in `src/data/` and `src/content/spec/` so `public/admin/config.yml` can expose them cleanly in the `/admin` dashboard without code edits.
- **Responsive Design:** Ensure dropdown menus for **Rachael** and **Terry** work smoothly on both desktop hover/click and mobile touch screens.
