# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## GitHub workflow

Remote: `https://github.com/GuiCoder-Dev/Portfolio.git` (branch `main`)

After completing any set of changes, commit and push to GitHub:
```
git add <changed files>
git commit -m "description"
git push
```
The user wants changes reflected on GitHub as part of every task.

## What this is

Static single-page portfolio for Guilherme Malagutti (back-end dev). No build system, no package manager, no framework — just `index.html` + `style.css` + local images under `img/`.

## Running locally

Open `index.html` directly in a browser. No server required.

## Architecture

Everything lives in two files:

- **`index.html`** — full page markup + all JavaScript (inline `<script>` at the bottom)
- **`style.css`** — all styles, structured in section order matching the HTML

### Page sections (in order)

`#home` (hero) → `#sobre` (about) → `#habilidades` (skills/stack) → `#projetos` (projects) → `#contato` (contact) → footer

### JavaScript (bottom of `index.html`)

Four self-contained behaviors, all inline:
1. **Typing animation** — cycles through role titles in `.hero-role`
2. **Skill bar animation** — `IntersectionObserver` triggers CSS `width` transition on `.skill-fill` when `.skills-grid` enters viewport
3. **Mobile menu** — toggles `.open` class on `.nav-links` via hamburger button
4. **Active nav highlight** — scroll listener sets `.active` on nav link matching current visible section
5. **Image gallery modal** — `projectGalleries` object maps project IDs to arrays of local image paths; `openGallery()`, `closeGallery()`, `nextImage()`, `prevImage()`, `goToImage()` drive the `#galleryModal` overlay

### Design system (CSS variables in `:root`)

| Variable | Purpose |
|---|---|
| `--green` | Primary accent color (`#6eff9e`) |
| `--bg` / `--bg2` | Page background (alternating dark sections) |
| `--surface` / `--surface2` | Card and elevated surface backgrounds |
| `--text` / `--text-muted` | Body and secondary text |
| `--font-display` | Inter (headings, body) |
| `--font-mono` | Space Mono (code card, labels, tags) |

Fonts and Font Awesome icons load from CDN — internet access needed for them to render correctly.

### Adding a new project

The projects section is a carousel showing **3 cards on desktop / 1 card on mobile (≤768px)**. Card widths and `maxIndex` are computed dynamically from `track.children.length`, so no JS constants need changing when adding cards.

1. Add images to `img/<projectid>/` (any filenames work)
2. Add a `.project-card` block as the last child of `#proj-track` in `index.html`, following the existing card pattern (folder icon, links, title, desc, tags)
3. Register the image array in the `projectGalleries` object in the inline script, keyed by the ID passed to `openGallery(event, 'projectid')`

The carousel buttons and slide logic auto-update — nothing else to change.

### Responsive breakpoints

- `≤900px` — hero stacks vertically, layout adjustments
- `≤640px` — mobile menu toggle shown, reduced padding, modal nav buttons repositioned
