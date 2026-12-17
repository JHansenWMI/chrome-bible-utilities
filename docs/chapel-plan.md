# Chapel plan

One line per feature: the main process that would make it work.

## Clean pasted verse lists

Parse the paste against `views/common/bible-books.json` (USFM key, English name, pin abbreviation, aliases), then write one standard abbreviation per line that is a substring of bible.com’s English book name.

## Present up to four verses

When a same-chapter pin opens, collect verse numbers from its range or comma list (stop at `;`), keep at most the first four, and select that set in one present. Later chapter or book after `;` stays another pin.

## Present across chapters (later)

Treat a `;` chapter or book jump as one present action, instead of separate pins.

## Pin list styles (dev)

Change the pin-panel CSS (dark-mode editor first) until contrast and layout read clearly in chapel lighting.

## WMI identity

Set `manifest.json` name to **Project verses for WMI** and recolor the gray icon tile to WMI purple `#4f2683`.