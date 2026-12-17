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

## Put the update on GitHub (other Macs)

GitHub is the copy both Macs use. Do not copy or rsync this repo over the LAN.

On the Mac that made the change:

```bash
cd /Users/fredchristian/dev/chrome-bible-utilities
git add -A
git status
git commit -m "describe the chapel change"
git push origin
```

On the other Mac (clone the same repo if it is not there yet, then):

```bash
cd /Users/fredchristian/dev/chrome-bible-utilities
git pull origin
```

Then **Reload** the unpacked extension and refresh bible.com, same as above.

`origin` is this fork. `upstream` is Nicolae Matei’s repo (`https://github.com/nmatei/chrome-bible-utilities.git`). Pull `upstream` only when you want his updates merged into the fork.

## If two copies fight over bible.com

Only one of these should be enabled:

- Chrome Web Store: “Project verses from bible.com”
- This unpacked folder

Disable the other on `chrome://extensions/`.

## Chrome Web Store zip

Not needed for chapel. The original project’s store zip is `npm run deploy`, which tests, zips `views` + `manifest.json` + `README.md`, and bumps the version. Chapel use is the unpacked folder plus **Reload**.