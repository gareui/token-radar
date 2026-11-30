# Fonts in this repo

## Anton (display font, `dashboard/fonts/anton.woff2`)

- **Source:** [Anton](https://github.com/googlefonts/AntonFont) by The Anton Project
  Authors, via Google Fonts.
- **License:** SIL Open Font License 1.1 (OFL-1.1). The full license text is at
  <https://openfontlicense.org> and in the upstream repository linked above.
- **What was changed:** the file is a subset of Anton-Regular containing only
  printable ASCII (U+0020–U+007E), converted to WOFF2, so the dashboard stays
  self-contained and small. No glyph shapes were altered.
- **Use:** display headlines, table headers, tabs and buttons in
  `dashboard/app.css` (`--font-display`). Body text stays on the system sans
  stack and numbers stay monospace, as in the Persona series' clean menu text
  paired with heavy condensed display type.

The dashboard loads the font from a relative path only (`fonts/anton.woff2`);
it makes no network request.
