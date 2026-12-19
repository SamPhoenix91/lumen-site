# lumen-site

The website for Lumen, a media player for Plex, Jellyfin, Emby and IPTV on Apple TV, iPhone and iPad, Android and Windows, plus Lumen Server, a headless build for Mac, Windows and Linux that you use in a browser.

Served by GitHub Pages at https://lumen.nemul.dev. Plain HTML and CSS, no build step.

- `index.html`: home page
- Builds aren't committed to the repo (too large for GitHub Pages). They're attached to this repo's GitHub Releases,
  and the download buttons link to them as `releases/latest/download/<file>`. Bulb is a public image at
  `ghcr.io/samphoenix91/bulb`. The comments in `download/index.html` and `bulb/index.html` list the file names.
- `download/`: download page. Each platform shows a "Coming soon" badge; swap it for a link when a build is out (see the comment at the top of `download/index.html`)
- `privacy/`: privacy policy
- `screenshots/`: drop images in this folder and add a `<figure>` for each to `screenshots/index.html`
