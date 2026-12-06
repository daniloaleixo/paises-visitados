# Passport "light touch" reskin — design

Date: 2026-12-06 · Size: small change

## Intent

Make Países Visitados more appealing to look at. Only the look changes; how the tool
works stays the same.

## Goals

- A travel-passport feel, kept light: warm paper palette, serif headings, teal ink for
  visited countries.
- A clearer header: title, a one-line hint, and a counter pill.

## Non-goals

- No behaviour changes: click, hover, zoom, `countries.md` parsing, and the (unsaved)
  visited toggle all stay as they are.
- No build step, no framework, no new npm dependencies.

## Anti-goals

- The heavier "full journal" decoration (dashed borders, stamps on each row, paper tags).
  It was considered and rejected as too busy.
- Anything that makes the list of 256 countries harder to scan.

## Approaches

1. **Restyle in place** (picked). Rewrite `style.css` around CSS custom properties, make
   small markup changes in `index.html`, and change about three lines of `script.js`.
   Fits a static, no-build site.
2. Rebuild with a CSS framework (for example Tailwind). Rejected: it adds a build step
   and dependencies, and means rewriting the markup `script.js` generates. Too much for
   a reskin.

## Decided

- **Palette**:
  - paper background `#f7f1e3`
  - lines `#e3d6b8`
  - ink text `#3b2f20`
  - unvisited land `#e6dbc0`
  - visited countries teal `#2f7f73`
  - region titles and the selected country, brick red `#b5452f`
- **Layout**:
  - the map is the main area, with the country list moved to the **right**
  - on phones (≤600px), keep today's stacking: header, map, then the list
  - separators are thin solid lines, not dashed
- **Header**:
  - serif title "Países visitados"
  - small grey hint underneath: "Clique num país para marcar"
  - teal pill on the right with "X / Y"
  - the GitHub icon stays
- **List**:
  - region titles in serif brick red, with the `n/total` count, sticky as now
  - country names in sans-serif
  - visited countries get a teal ✓ in place of the green badge
  - hover and selected states use teal and brick in place of blue
- **Map**:
  - unvisited land is paper-tan, with paper-coloured borders between countries
  - visited countries are teal
  - the hovered country is a lighter teal
  - the selected (zoomed) country is brick
- **HTML clean-up**: add `<!DOCTYPE html>` and a proper `<html lang="pt-BR">` around
  `<head>` and `<body>`, keep only one charset meta, and fix the viewport meta to use
  commas.
- **Script**: `script.js` writes the counter into the new pill element instead of
  overwriting the `<h3>` title. It does this in both places: on initial load and in
  `setVisited`.

## Builder's calls (proposed by Claude, not chosen by the user)

- **Fonts**: Google Fonts, Lora for headings and Inter for text, with Georgia and
  system-ui as fallbacks. Load them with `preconnect` and `display=swap`.
- **Country list**: about 280px wide (today it's 250px). Add a little more vertical
  padding per row.
- **The hint text**: it should be honest about today's behaviour. Clicking the map
  zooms in; clicking a name in the list marks it. If the builder finds the short hint
  misleading, use "Clique num país da lista para marcar".
- **Scrolling**: keep the Safari-specific CSS (`-webkit-overflow-scrolling`, sticky
  prefix).

## Verification

Run `npm start`, then on desktop and at a 375px-wide viewport check that:

- the map loads
- hover, zoom and the visited toggle work
- the counter and region counts update
- the console has no errors
