# Chapel plan

One line per feature: the main process that would make it work.

## Clean pasted verse lists

Use the same book matcher as Add Ref's search (two characters, prefix then substring, then `bible-books.json`), write the standard abbreviation, and leave unmatched lines as typed.

## Present up to four verses

When a same-chapter pin opens, collect verse numbers from its range or comma list (stop at `;`), keep at most the first four, and select that set in one present. Later chapter or book after `;` stays another pin.

## Line break between gapped verses

When building projector HTML, insert a line break before a verse whose number is not one more than the previous selected verse; leave consecutive numbers in the existing paragraph flow.

## Present across chapters (later)

Treat a `;` chapter or book jump as one present action, instead of separate pins.

## Pin list styles (dev)

Change the pin-panel CSS (dark-mode editor first) until contrast and layout read clearly in chapel lighting.

## WMI identity

Set `manifest.json` name to **Project verses for WMI** and recolor the gray icon tile to WMI purple `#4f2683`.