# How to deploy updates (this fork)

Chapel copy, named **Project verses for WMI** (purple icon). It is loaded unpacked from disk. Chrome does not pick up code changes until you reload the extension.

**Repo:** https://github.com/JHansenWMI/chrome-bible-utilities  
**Folder:** `/Users/fredchristian/dev/chrome-bible-utilities`

## First load

Do this once per Chrome profile.

1. Open `chrome://extensions/`
2. Turn on **Developer mode**
3. **Disable** the Chrome Web Store copy of “Project verses from bible.com” so both copies do not attach to bible.com
4. **Load unpacked** and choose `/Users/fredchristian/dev/chrome-bible-utilities`
5. Open https://www.bible.com/bible
6. Confirm Chrome lists **Project verses for WMI** with a purple icon (not the store copy’s red/gray book)

## After a code change (same Mac)

1. Save the files in `/Users/fredchristian/dev/chrome-bible-utilities`
2. Open `chrome://extensions/`
3. On this unpacked extension, click **Reload** (circular arrow)
4. Reload the bible.com tab (or close it and open https://www.bible.com/bible again)

Content scripts live in the bible.com page. Reloading the extension is not enough if that tab was already open; refresh the page too.

## Put the update on GitHub (source)

Keep the chapel git clone as the source of truth for code:

```bash
cd /Users/fredchristian/dev/chrome-bible-utilities
git add -A
git status
git commit -m "describe the chapel change"
git push origin
```

`origin` is this fork. `upstream` is Nicolae Matei’s repo. Pull `upstream` only when you want his updates merged into the fork.

## Copy onto other Macs (unpacked folder)

Chrome only needs `manifest.json` and `views/`. Refresh the share copy with the **gitignored** local script (paths stay off GitHub):

```bash
scripts/deploy-unpacked.local.sh
```

If that file is missing, copy `scripts/deploy-unpacked.local.sh.example` to `scripts/deploy-unpacked.local.sh` and set the destination.

Setup notes that travel with the copy: `docs/install-unpacked.md`. The other Mac can rsync that folder into a local `Extensions` directory, **Load unpacked** once, then rsync + Chrome **Reload** after each update. You do not need git or npm on that Mac.

## If two copies fight over bible.com

Only one of these should be enabled:

- Chrome Web Store: “Project verses from bible.com”
- This unpacked folder

Disable the other on `chrome://extensions/`.

## Chrome Web Store zip

Not needed for chapel. The original project’s store zip is `npm run deploy`, which tests, zips `views` + `manifest.json` + `README.md`, and bumps the version. Chapel use is the unpacked folder plus **Reload**.