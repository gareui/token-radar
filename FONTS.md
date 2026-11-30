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

## How the subset was made

The source is Anton-Regular from the Google Fonts repository. It was cut
down with fontTools to the printable ASCII range (U+0020–U+007E), keeping
kerning and ligatures, dropping hinting, and converting the result to WOFF2.
That leaves 101 glyphs — capitals, lowercase, digits and punctuation — which
is everything the display stack renders, because every headline, header,
tab and button on the page is uppercased by CSS before it is drawn.

Two details of the file were cleaned by hand after subsetting. The name
table's vendor and license URLs were removed, and the copyright line was
kept without its URL, so the file carries no http(s) string anywhere — the
entry's own check refuses any dashboard file that names one. The subset
still declares the original copyright, and the full attribution lives in
this file, so the font's provenance is intact.

The result is 5,208 bytes. With it the whole dashboard directory totals
43,834 bytes, comfortably inside the 64 KiB cap the dossier's text allows,
and the page renders the same face whether the reader is online or not.
