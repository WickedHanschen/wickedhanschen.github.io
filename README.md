<h1 align="center">WickedHanschen.github.io</h1>
<h3 align="center">Small tools for the stories you tell in Azeroth.</h3>

<p align="center">
  <a href="https://wickedhanschen.github.io"><b>Visit the site</b></a> ·
  <a href="https://wickedhanschen.github.io/privacy.html">Privacy</a> ·
  <a href="../../issues/new">Report a problem</a>
</p>

<p align="center">
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-gold">
  <img alt="GitHub Pages" src="https://img.shields.io/badge/hosted%20on-GitHub%20Pages-blue">
  <img alt="No build step" src="https://img.shields.io/badge/build%20step-none-success">
  <img alt="Vibecoded" src="https://img.shields.io/badge/vibecoded-claude-orange?logo=claude&logoColor=orange">
</p>

---

The home page for my World of Warcraft roleplay projects. One page, one place to find them all.

## The projects

| Project | What it is | Get it |
|---|---|---|
| [Thespian](https://github.com/WickedHanschen/Thespian) | The emote soundboard for your roleplay (add-on) | [CurseForge](https://www.curseforge.com/wow/addons/thespian) |
| [Azeroth Signature](https://github.com/WickedHanschen/AzerothSignature) | Adds a custom signature to your chat messages (add-on) | [CurseForge](https://www.curseforge.com/wow/addons/azeroth-signature) |
| [TRP3 Editor](https://github.com/WickedHanschen/trp3-editor) | Edit your Total RP 3 profiles outside the game, safely (Windows app) | [GitHub Releases](https://github.com/WickedHanschen/trp3-editor/releases/latest) |

## What's on the site

- **A card for each project**: banner, short description, main features, supported game versions, current version, download and source links.
- **Screenshots** that open full size on click.
- **A short "about" section**, including a note that the code was written with Claude.
- **A footer** with links, a visit counter and the usual disclaimers.
- **A [privacy page](https://wickedhanschen.github.io/privacy.html)** that lists the only external services involved.

It works on desktop and mobile, and follows the look of the project banners: dark background, gold accents, Cinzel and EB Garamond.

## Privacy

No cookies, no forms, no analytics beyond a simple visit counter. Fonts and images are served from the site itself. The only external services are:

| Service | Why |
|---|---|
| GitHub Pages | Hosts the site |
| [hits.sh](https://hits.sh) | The visit counter in the footer |

## Project layout

| Path | What's in it |
|---|---|
| `index.html` | The whole home page: markup, styles and a few lines of script |
| `privacy.html` | The privacy page |
| `assets/` | Project banners and screenshots, copied from each project's repository |
| `fonts/` | Self-hosted Cinzel, EB Garamond and Inter (`.woff2`, Latin subsets), `fonts.css` and their licenses |
| `favicon.svg` | The site icon |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Updating the site

There is no build step: edit the files and push to `main`. GitHub Pages publishes the change in a minute or so.

- **New release of a project**: update the version chip (`v1.0.1`, …) and, if needed, the supported game versions in that project's card in `index.html`.
- **New screenshots**: replace the file in `assets/` and keep its `width` and `height` attributes in sync.
- **New project**: copy one of the `<article class="project">` blocks, give it its own `id` and tint, and add it to the top bar and the footer links.
- **New external service**: list it in `privacy.html` and in the table above.

To preview locally, serve the folder with any static server, for example:

```powershell
py -m http.server 8000
```

then open `http://localhost:8000`.

## Credits & License

- The code of this site, and of the projects it presents, was written by [Claude](https://claude.ai), Anthropic's AI, following my ideas and directions.
- Fonts: [Cinzel](https://fonts.google.com/specimen/Cinzel), [EB Garamond](https://fonts.google.com/specimen/EB+Garamond) and [Inter](https://fonts.google.com/specimen/Inter), under the SIL Open Font License 1.1 (see `fonts/OFL-*.txt`).
- Banners and screenshots come from the project repositories and are covered by their MIT licenses.

Released under the [MIT License](LICENSE).

<sub>Unofficial fan projects, not affiliated with or endorsed by Blizzard Entertainment, the authors of Total RP 3 or Anthropic. World of Warcraft is a trademark of Blizzard Entertainment, Inc.</sub>
