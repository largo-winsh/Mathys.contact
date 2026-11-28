# Mathys.contact

Personal site for Frédéric Mathys, a senior product leader in AI, security, and trusted technology, based in Lausanne. It supports his search for VP and Head of Product roles.

## Structure

The site is a single `index.html`. A hero states who he is and that he is open to roles, then a bento of four tiles: Impact, Building, Community, and About. Each tile opens into a full-page sheet.

The URL hash is the route: `#impact`, `#building`, `#community`, and `#about`. Closing the sheet, or pressing Escape, returns to the overview and clears the hash. Arrow keys move between sheets.

## Technology

No framework and no build step. Markup, CSS, and a small script all live in `index.html`.

CSS is one `<style>` block: custom properties, a CSS grid for the bento, and a dark palette when the system prefers dark color scheme. Opening a sheet uses the View Transitions API (`document.startViewTransition`) so the tile morphs into the sheet. The transition is skipped when the browser does not support it, or when the visitor prefers reduced motion.

## Sources

Type is loaded from Google Fonts (`fonts.googleapis.com`, with a preconnect to `fonts.gstatic.com`):

- Bricolage Grotesque, optical size 12–96, weights 500, 700, and 800
- IBM Plex Sans, weights 400, 500, and 600
- IBM Plex Mono, weights 400 and 500

Icons are inline SVG. The page does not load any other third-party script, stylesheet, image, or CDN.
