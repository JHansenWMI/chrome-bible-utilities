# Install Project verses for WMI (unpacked)

This folder is the extension Chrome loads. You do not need git, npm, or `node_modules`.

## First load

1. Open `chrome://extensions/`
2. Turn on **Developer mode**
3. **Disable** the Chrome Web Store copy “Project verses from bible.com” if it is installed
4. **Load unpacked** and choose **this folder** (the one that contains `manifest.json`)
5. Open https://www.bible.com/bible
6. Confirm Chrome lists **Project verses for WMI** with a purple icon

## After an update

1. Copy the new files over this folder (rsync or Finder)
2. On `chrome://extensions/`, click **Reload** on this extension
3. Refresh the bible.com tab

Content scripts live in the bible.com page. Reload the extension **and** refresh bible.com.

## Copy this folder onto a Mac (rsync)

On the Mac that will run Chrome, after the source folder is available (Media volume mounted, or a USB copy):

```bash
mkdir -p "$HOME/Extensions/Project Verses for WMI"
rsync -a --delete \
  --exclude .DS_Store \
  --exclude README.md \
  "/path/to/Project Verses for WMI/" \
  "$HOME/Extensions/Project Verses for WMI/"
```

Then **Load unpacked** once, pointing at `$HOME/Extensions/Project Verses for WMI`. Later updates: run the same rsync, then Reload in Chrome.

`--delete` keeps the local copy the same as this folder. Only use it on a dedicated extension folder.

## If two copies fight over bible.com

Enable only one: the store extension, or this unpacked folder.
