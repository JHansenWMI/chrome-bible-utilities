# Chapel feature list

Work on the JHansenWMI fork of chrome-bible-utilities, for chapel services.

Deploy / reload: `docs/how-to-deploy-updates.md`. Other Macs: `docs/install-unpacked.md`.  
Two copies: chapel unpacked **2.24.1** vs upstream contrib **2.25.0** — `docs/wmi-vs-upstream.md`.

| Status | Feature |
| --- | --- |
| On `master` | **Clean pasted verse lists** — drop in a messy pastor list (commas, new lines, Roman numerals, ranges); rewrite matches as pin-ready **standard abbreviations** (`Jn 3:16`, `Eph 4:4`, `1 Cor 13:4-7`). Same matcher as Add Ref's (two letters, prefix then substring). Unmatched lines stay as typed. Book map: `views/common/bible-books.json`. |
| On `master` | **WMI identity** — Chrome name **Project verses for WMI**, icon tile WMI purple (`#4f2683`). |
| On `master` | **Present up to four verses** — click a same-chapter pin (`Jn 3:4-6`, `Jn 3:4,5,6`, `Jn 3:4,6`); select and project up to four verses. Longer ranges use the first four. A `;` later chapter or book stays a separate pin. |
| On `master` | **Line break between gapped verses** — project `Jn 1:2,4,6` with a new line between non-adjacent verses; keep `Jn 1:2,3,4` (or `2-4`) as one paragraph. |
| Planned | **Present across chapters** — open `Jn 3:4,6; 4:7` or `Jn 3:4; Mat 4:1` as one present action. Save for later. |
| On `master` | **Dark-mode Edit All** — pin-list editor (and other panel text fields) use a near-black field `#1a1a1a` with off-white text `#f9fafb`. |
| On `master` | **Appearance switch** — toolbar popup: **System / Light / Dark** (default System). Light and Dark force bible.com’s `html.dark` so the pin editor can be tested without changing the Mac. Stored on this computer only. |
| Planned | **Pin list styles (dev)** — further pin-panel display tweaks. |

Do not start planned features until this list and `docs/chapel-plan.md` are agreed.