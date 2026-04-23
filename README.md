# YouTube Thumbnail Previewer

A free, open-source tool to preview how your YouTube thumbnail and title look in a real feed — before you publish.

Built by [The Neon Show](https://www.youtube.com/@theneonshow) for our own thumbnail workflow, now open-sourced for everyone.

---

## Why this exists

Thumbnails look very different when viewed in isolation (like in Canva or Photoshop) versus how they actually appear on YouTube — surrounded by other videos, compressed to a small size, sitting next to a title. This tool simulates that real context so you can make better creative decisions before going live.

---

## Features

- **Three view modes** — Home feed grid, Search results page, and Watch page
- **Drop-in your thumbnail** — click any card's thumbnail to upload your own image
- **Edit everything inline** — title (with 100-character limit + live counter), channel name, views, date, subscriber count, and description
- **Custom channel logo** — click any avatar to swap in your own logo
- **Daily-rotating context videos** — surrounding cards pull from a pool of real popular YouTube videos and rotate every 24 hours so the feed always looks fresh
- **Refresh button** — load a new random set of context videos on demand
- **Light / Dark mode**
- **Zero dependencies** — single HTML file, works entirely offline after opening (thumbnails load from YouTube's CDN)

---

## Usage

**Hosted version:** Open the GitHub Pages URL for your repo — no download needed.

Or run it locally:

1. Download `index.html`
2. Open it in any modern browser (Chrome, Firefox, Safari, Edge)
3. Click any thumbnail to upload yours, then edit the title and watch it update across all three views

---

## Customising the defaults

All defaults live at the top of the `<script>` block in `index.html`:

| Constant | What it controls |
|---|---|
| `VIDEO_POOL` | The 21 context videos that rotate around your card |
| `CHANNEL_COLORS` | Gradient colours used for channel avatar fallbacks |
| `NEON_LOGO_B64` | The default channel logo (base64-encoded) |

To change the default channel name, search for `'The Neon Show'` in the `VIDEO_POOL` entries and update accordingly.

---

## How it works

- **Single file** — all HTML, CSS, and JavaScript in one `index.html`. No frameworks, no build tools.
- **Thumbnails** — loaded from YouTube's public CDN (`i.ytimg.com`) using video IDs. No API key needed.
- **Daily rotation** — uses the current date as a seed for a deterministic shuffle of the video pool, so the feed looks different each day without any network requests.
- **Inline editing** — every piece of metadata uses `contenteditable` divs with event delegation, so edits persist as you switch between views.

---

## Contributing

Contributions are welcome. A few ideas if you want to help:

- Add more verified video IDs to `VIDEO_POOL` (test with `https://i.ytimg.com/vi/VIDEO_ID/hqdefault.jpg` — 200 means it is valid)
- Add a Shorts view
- Add export or screenshot functionality

Please open an issue before starting large changes so we can align on direction.

---

## Disclaimer

This tool is not affiliated with, endorsed by, or connected to YouTube or Google in any way. It is an independent fan-made mockup built for creative workflow purposes. All YouTube trademarks and branding are property of Google LLC.

---

## License

MIT — see [LICENSE](LICENSE)
