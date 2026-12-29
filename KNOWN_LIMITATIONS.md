# Known limitations (Milestone 2, December 2026)

These were found or confirmed while stabilizing the Excel import on top of the original radial explorer. None of them changes the default portfolio view, which stays pixel-identical to reference commit `f1b3a99` apart from its framing (since V76 the drawing is cropped to the network and fills its pane), its larger names on phones up to 600px wide (since V77) and link colours (since the V73 quick wins, links in scenario views are all grey, and in domain views blue marks a signal's main domain) (checked at 1440x900, 1024x768 and 390x844 by `tests/browser/stability.cjs`).

## Readability with large datasets

- The importer accepts up to 80 domains, 800 signals, 30 futures and 30 time windows. All of these load and stay usable without errors, but the radial layout is designed for the portfolio's size (8 domains, 40 signals, 4 futures). Since V74, above 60 signals the outer names show only on hover, keyboard focus, selection or when 40 or fewer signals are highlighted; above 12 domains domain names get smaller, and above 20 they also show only on hover, focus or highlight. Nodes themselves still crowd at the largest sizes. Above roughly 8 futures, the future buttons run past the toolbar and must be scrolled sideways (there is no visible scroll hint, the same as the original toolbar on narrow phones).
- Domains are placed by their `Angle` column. Two domains with the same or very close angles will overlap; leaving `Angle` blank spaces them evenly.
- Names are limited to 60 characters. A single very long word (with no spaces) can still run outside its label area, because labels only wrap at spaces.

## Excel compatibility

- Tested: workbooks written by the project's own generator, by openpyxl (shared strings, numeric cells, a real date cell), and the fictional example re-saved by LibreOffice Calc. A file saved by desktop Microsoft Excel itself has not been run through the importer; Excel's format is the same OOXML, but this is still worth one manual check on Windows.
- Formulas are rejected on purpose (enter plain values). A date typed into `Reference date` (which Excel stores as a day number) is accepted and read as the date it shows.
- Only `.xlsx` is accepted. `.xls`, `.xlsm`, `.csv` and `.ods` are rejected with a message. Strict Open XML (an uncommon Excel "Save as" option) and ZIP64 packages have not been tested.
- Decompression relies on the browser's built-in `DecompressionStream`, which is in current Chrome, Edge, Firefox and Safari but not in older browsers.

## Keyboard and screen readers

- The operating system's file dialog cannot be automated, so keyboard use of the file chooser was checked by focus order only; the rest of the import (Refine, Import Excel, Apply, Close, Escape) was driven by keyboard alone.
- Applying an import, or Restore portfolio, reloads the page, so focus returns to the top of the page afterward.
- Since V74 each ring is a single Tab stop; arrow keys move around the ring and Home/End jump to its ends. Escape steps back out of a signal network.
- No automated screen-reader pass (VoiceOver, NVDA) has been run.

## Data handling

- An import lives in `sessionStorage`: it survives a reload in the same tab and is gone in a new tab or browser session. Use Export JSON to keep a copy.
- Import is local only. Nothing is uploaded, and only datasets marked `synthetic` are accepted.
- The scenario photos are the four portfolio photos, reused in turn for imported futures. They are illustrations, not evidence, and say so in their alt text.

- Text containing `javascript:`, `<script` or `<iframe` is rejected even in plain descriptions. All imported text is escaped before display, so this is a conservative policy that can refuse harmless wording.

## Names on phones (V77)

- The larger phone names belong to the portfolio data. An imported workbook keeps the smaller names, because its names can be longer and would overlap.
- On phones, domain names sit above or below their dots instead of beside them. Saved images always use the full-size layout.

## Not covered by these tests

- Real Windows Chrome file picker and a real phone (tests used Chromium with phone screen sizes and touch).
- Fullscreen in the portfolio's own page (`se65-explorer` host).
- Deployment: nothing here has been merged to `main` or deployed.

## Test stability

- The pixel-parity checks occasionally see a few pixels of the centre photo rasterize differently between page loads, also on unchanged `main`. The test re-shoots a failing pair after a reload, up to 3 times, before it reports a difference. This happens much more often when other work runs on the same machine, so run the `parity` section on its own (`ONLY=parity`).

## Links and zoom (V74)

- The URL hash records the view and filters (for example `#domain=trust` or `#signal=s04&q=cyber`); the default view has no hash. Links name portfolio or workbook IDs, so a link made on an imported workbook only works where that workbook is loaded. Unknown IDs fall back to the default view. Back from a linked signal network returns to the futures view, because earlier steps are not in the link.
- Inside the portfolio's iframe, Copy link copies the explorer's own address, not the portfolio page's.
- Zoom is pinch on touch screens and Ctrl + scroll (trackpad pinch) on desktop, up to 4x. One finger keeps scrolling the page until you zoom in. The pinch was tested with synthesized touch events in Chromium, not on a real phone.

## Foresight fields, export and tour (V75)

- Optional columns: Signals `Source`, `Impact`, `Uncertainty`; Scenarios `Signal directions`, `Milestones`. Workbooks without them import as before. The portfolio dataset has none of them, so its dots and arrows look as before; only its Ideal future gained three illustrative milestones.
- `Source` shows `http(s)` links as links and everything else (for example `INT-07 (interview)`) as plain text. The tool does not check that a research ID exists. Keep participant names out of this column: imported text is shown to anyone who opens the view or a saved image.
- Save view as image draws the network unzoomed, with its title and a caveat line. Fonts fall back to Arial in the image if the web fonts have not loaded. It was checked in Chromium only.
- The guided tour (Refine, or `#tour` in the address) drives the real explorer and ends on the opening view. It uses the first domain, its first signal, the second future and the first preferred future of whatever dataset is loaded.

## Written futures (V78)

- The four portfolio futures have written stories about one invented purchase in 2034. They are illustrations, not findings. An imported workbook has no story field yet, so its futures keep the earlier panel with a lead, risk, response and milestones.
- When the explorer is embedded, the details panel now starts open. Since V80 it scrolls inside the screen on phones.

## Full screen on phones (V79)

- iPhone browsers have no full screen for page content. When the explorer sits in a page of the same site, its frame covers that page instead, and the browser's address bar stays visible. The portfolio repository tests this in `scripts/scenario-fullscreen-qa.cjs`.
- Opened on its own in such a browser, the explorer already fills the page, so the full screen button is hidden. A page from another site that embeds the explorer without allowing full screen still shows the button on computers, where it reports that full screen is unavailable.

## Details on phones (V80)

- On phones the explorer is as tall as the screen. The network stays in view and the details scroll below it, or beside it when the phone is sideways. The arrow points down or up when the details open below.
- The network gets a little smaller while the details are open, because both share the screen. Sideways, its names are small unless the details are closed or the network is pinched larger.
