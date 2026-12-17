# Chapel plan

One line per feature: the main process that would make it work.

## Clean pasted verse lists

Parse the paste against `views/common/bible-books.json` (USFM key, English name, pin abbreviation, aliases), then write one standard abbreviation per line that is a substring of bible.com’s English book name.

## Present up to four verses

When a pin opens, collect its verse numbers from the range or list, keep at most the first four, and send that set through the same multi-select + projector path ⌘-click already uses.

## Pin list styles (dev)

Change the pin-panel CSS (dark-mode editor first) until contrast and layout read clearly in chapel lighting.

## WMI identity

Set `manifest.json` name to **Project verses for WMI** and recolor the gray icon tile to WMI purple `#4f2683`.