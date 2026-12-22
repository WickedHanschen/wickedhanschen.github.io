<p align="center">
  <img src="assets/site-banner.png" alt="WickedHanschen: small tools for the stories you tell in Azeroth" width="100%">
</p>

<h1 align="center">wickedhanschen.github.io</h1>
<h3 align="center">Small tools for the stories you tell in Azeroth.</h3>

<p align="center">
  <a href="https://wickedhanschen.github.io"><b>Visit the site</b></a> ·
  <a href="https://wickedhanschen.github.io/privacy.html">Privacy</a> ·
  <a href="../../issues/new">Report a problem</a>
</p>

<p align="center">
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-gold">
  <img alt="GitHub Pages" src="https://img.shields.io/badge/hosted%20on-GitHub%20Pages-blue">
</p>

---

The home page for my World of Warcraft projects for roleplayers: in-game add-ons, a desktop app and a lore website. One page, one place to find them all.

## The projects

| Project | What it is | Get it |
|---|---|---|
| [Thespian](https://github.com/WickedHanschen/Thespian) | The emote soundboard for your roleplay (add-on) | [CurseForge](https://www.curseforge.com/wow/addons/thespian) |
| [Azeroth Signature](https://github.com/WickedHanschen/AzerothSignature) | Adds a custom signature to your chat messages (add-on) | [CurseForge](https://www.curseforge.com/wow/addons/azeroth-signature) |
| [Thank-o-Matic](https://github.com/WickedHanschen/ThankOMatic) | Thanks the players who buff you with a random emote (add-on) | [CurseForge](https://www.curseforge.com/wow/addons/thank-o-matic) |
| [TRP3 Editor](https://github.com/WickedHanschen/trp3-editor) | Edit your Total RP 3 profiles outside the game, safely (app for Windows, macOS and Linux) | [GitHub Releases](https://github.com/WickedHanschen/trp3-editor/releases/latest) |
| [The Azeroth Compendium](https://github.com/WickedHanschen/azerothcompendium) | A lore companion to the world of Warcraft, volume by volume (website) | [Open it](https://wickedhanschen.github.io/azerothcompendium/) |

## What's on the site

- **A card for each project**: banner, short description, main features, download (or open) and source links. Add-ons and the app also show the supported game versions, with the Retail, Forever and Classic logos, and their current version.
- **Screenshots** that open full size on click, or a chat-style example where a project has no screenshot yet.
- **The Azeroth Compendium's card** names no entry counts and no latest volume, so it stays correct as the Compendium grows and only needs changing if the site itself changes shape.
- **A short "about" section**, including a note that the code was developed with Claude and OpenAI Codex.
- **A footer** with links, a visit counter and the usual disclaimers.
- **A [privacy page](https://wickedhanschen.github.io/privacy.html)** that lists the only external services involved.

The illustrated home page presents all five projects together. Select a project to see its features, screenshots and links. Each project has a shareable address such as [#thespian](https://wickedhanschen.github.io/#thespian). On phones the project selector becomes a compact list.

## Privacy

No cookies, no forms, no analytics beyond a simple visit counter. Fonts and images are served from the site itself. The only external services are:

| Service | Why |
|---|---|
| GitHub Pages | Hosts the site |
| [hits.sh](https://hits.sh) | The visit counter in the footer |

## Project layout

| Path | What's in it |
|---|---|
| `index.html` | Home page, project descriptions, navigation and screenshot viewer |
| `site.css` | Responsive project library and gallery styles |
| `assets/desk.svg` | Original illustration of a moonlit writing desk |
| `privacy.html` | The privacy page |
| `assets/` | Project banners and screenshots, copied from each project's repository (the Compendium's banner and its map image were made for this page), the site's own banner (`site-banner.png`, also used as the link preview image), plus the Retail, Forever and Classic logos used in the version chips |
| `fonts/` | Self-hosted Cinzel, EB Garamond and Inter (`.woff2`, Latin subsets), `fonts.css` and their licenses |
| `favicon.svg` | The site icon |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Credits & License

- The original projects were developed with Claude. The project library and the Azeroth Compendium were redesigned with OpenAI Codex.
- Fonts: [Cinzel](https://fonts.google.com/specimen/Cinzel), [EB Garamond](https://fonts.google.com/specimen/EB+Garamond) and [Inter](https://fonts.google.com/specimen/Inter), under the SIL Open Font License 1.1 (see `fonts/OFL-*.txt`).
- Banners and screenshots come from the project repositories and are covered by their MIT licenses. The site's banner and the Compendium's banner and map image were made for this site and are covered by its MIT License.
- The Retail, Forever and Classic logos are World of Warcraft artwork by Blizzard Entertainment, used only to label the supported game versions.

Released under the [MIT License](LICENSE).

<sub>Unofficial fan projects, not affiliated with or endorsed by Blizzard Entertainment, the authors of Total RP 3 or Anthropic. World of Warcraft is a trademark of Blizzard Entertainment, Inc.</sub>
