# lumen-site

The website for Lumen, a media player for Plex, Jellyfin, Emby and IPTV on Apple TV, iPhone and iPad, Android and Windows, plus Lumen Server, a headless build for Mac, Windows and Linux that you use in a browser.

Served by GitHub Pages at https://lumen.nemul.dev. Plain HTML and CSS, no build step.

- `index.html`: home page
- `downloads/`: the files the download buttons serve, one folder per build (see `downloads/README.md`)
- `download/`: download page. Each platform shows a "Coming soon" badge; swap it for a link when a build is out (see the comment at the top of `download/index.html`)
- `privacy/`: privacy policy
- `screenshots/`: drop images in this folder and add a `<figure>` for each to `screenshots/index.html`
