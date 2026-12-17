# Chapel fork vs original project

Two working copies on this Mac:

| Copy | Folder | GitHub | What it is |
| --- | --- | --- | --- |
| Chapel | `/Users/fredchristian/dev/chrome-bible-utilities` | `JHansenWMI/chrome-bible-utilities` `master` | Unpacked **Project verses for WMI** |
| Upstream contrib | `/Users/fredchristian/dev/chrome-bible-utilities-contrib` | branch `contrib` on the same fork | Same features without WMI branding, for a PR to [nmatei/chrome-bible-utilities](https://github.com/nmatei/chrome-bible-utilities) |

`origin` on the chapel folder is the WMI fork. `origin` on the contrib folder is Nicolae’s repo (fetch-only). Push the contrib branch with `git push wmi contrib`.

## Keep on the chapel fork only

- Chrome name **Project verses for WMI** and the purple icons
- `docs/chapel-features.md`, `docs/chapel-plan.md`, `docs/how-to-deploy-updates.md`
- Chapel deploy (unpacked Reload, not Chrome Web Store zip)

## Share with the original project

- Clean pasted verse lists / standard abbreviations (`bible-books.json`)
- Prefix-first book matching (`Eph` → Ephesians)
- Present up to four verses from a same-chapter pin
- Line break between gapped projected verses
- Dark-mode Edit All contrast
- Toolbar Appearance: System / Light / Dark
