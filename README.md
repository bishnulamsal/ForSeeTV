# ForseeTV

A free web TV player with a liquid glass interface, built with plain HTML, CSS and JavaScript.

Developed by [Bishnu Lamsal](https://bishnulamsal.com.np/).

## Features

**Player**
- Custom glass controls with play, pause, volume, mute, full screen and mini player (where the browser supports it)
- Automatic or manual quality selection (HLS streams)
- Live button to jump back to the live point
- Fill screen mode, ambient glow and sleep timer
- Retries after stream errors, with optional auto-skip for dead channels

**Channels**
- Search by name
- Filter by category and country
- Favorites and recently watched, saved in your browser
- Live/dead check with response-speed signal bars

**SEO**
- Meta, Open Graph and Twitter tags
- JSON-LD structured data, `sitemap.xml` and `robots.txt`

## Tech stack

- HTML, CSS and vanilla JavaScript (no build step)
- [hls.js](https://github.com/video-dev/hls.js) 1.5.17 for HLS playback
- Playlist from [iptv-org/iptv](https://github.com/iptv-org/iptv)

## Project structure

```
.
├── index.html      # The whole app
├── favicon.svg
├── og-image.png    # Link preview image
├── robots.txt
├── sitemap.xml
└── README.md
```

## Run locally

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPO.git
cd YOUR-REPO
python -m http.server 8000
```

Open `http://localhost:8000`. An internet connection is required.

## Deploy with GitHub Pages

1. Push the files to the `main` branch.
2. Go to **Settings → Pages** and deploy from `main`, folder `/ (root)`.
3. Add your custom domain, update your DNS records, and enable **Enforce HTTPS**.

If you use a different address, update the URLs in `index.html`, `robots.txt` and `sitemap.xml`.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| `Space` / `K` | Play or pause |
| `↑` / `↓` | Volume |
| `M` | Mute |
| `F` | Full screen |
| `/` | Search |
| `Page Up` / `Page Down` | Previous or next channel |

## Known limitations

- Some channels are offline, geo-restricted or blocked by the browser.
- On HTTPS, insecure `http` streams are hidden.
- Channels that need custom request headers are hidden.
- Signal bars measure response time, not broadcast strength.
- Volume can't be changed from the page on iPhone.

## Disclaimer

ForseeTV does not host or store any video. Stream links come from the public iptv-org playlist, and rights belong to their respective owners. To request removal of a channel from this site, please contact the developer through [bishnulamsal.com.np](https://bishnulamsal.com.np/).
