# Mathys.contact

Personal site for Frédéric Mathys, a product leader in AI, SaaS, IoT, and cybersecurity, based in Lausanne. He left Nagravision in November 2026 and is available immediately.

## Structure

The site is a single `index.html`, plus a portrait, the Court Hub logo, a product screenshot, and a CV under `cv/`. A hero places the portrait beside the title, then a bento of three tiles: Impact, Building, and About. Each tile opens into a full-page sheet. The Building card shows the logo; the screenshot stays on the sheet.

The URL hash is the route: `#impact`, `#building`, and `#about`. Closing the sheet, or pressing Escape, returns to the overview and clears the hash. Left and right arrow keys move between sheets while the section tabs are focused.

## Technology

No framework and no build step. Markup, CSS, and a small script all live in `index.html`.

CSS is one `<style>` block: custom properties, a CSS grid for the bento, and a dark palette when the system prefers dark color scheme. Opening a sheet uses the View Transitions API (`document.startViewTransition`) so the tile morphs into the sheet. The transition is skipped when the browser does not support it, or when the visitor prefers reduced motion.

## Sources

Type is loaded from Google Fonts (`fonts.googleapis.com`, with a preconnect to `fonts.gstatic.com`):

- Bricolage Grotesque, optical size 12–96, weights 500, 700, and 800
- IBM Plex Sans, weights 400, 500, and 600
- IBM Plex Mono, weights 400 and 500

Icons are inline SVG. The page does not load any other third-party script, stylesheet, image, or CDN.
