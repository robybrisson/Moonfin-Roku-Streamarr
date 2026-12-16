<h1 align="center">Streamfin for Roku</h1>
<h3 align="center">Jellyfin client for Roku, with Streamarr/Indiearr integration — a fork of Moonfin</h3>

Streamfin is a personal fork of [Moonfin for Roku](https://github.com/Moonfin-Client/Roku) (itself an enhanced fork of the official Jellyfin Roku client), rebranded and extended with Streamarr/Indiearr playback. It works with Jellyfin, Emby, Plex and Silo servers and can sync preferences through the Moonfin server plugin / Moonbase.

## Attribution & license

Streamfin is based on Moonfin by the Moonfin-Client project and contributors. Upstream: https://github.com/Moonfin-Client/Roku — please support upstream development (e.g. https://www.buymeacoffee.com/moonfin). Licensed under GPL-2.0; see [LICENSE](LICENSE). The Moonfin name and original artwork belong to the upstream project; 

## Features

- **A modern home screen and nine detail screen styles.** The focused row item grows into a landscape card with metadata and ratings. Frost is the default detail screen, and Modern, Classic, Spotlight, Nouveau, Minimalist, Stage, Premiere and Quick Look stay selectable.
- **Themes**, with built-in Streamfin, Neon Pulse, and 8-Bit Hero looks, a community Theme Store, and server-shared themes. Your choice syncs across devices.
- **A featured media bar** with six styles: Streamfin, MakD, Banner, Gallery, Bookshelf, and the rounded Aya hero.
- **A home screen full of rows** you pick and order yourself, with no cap on how many. Choose from Seerr rows, IMDb and TMDB charts, Watching on MDBList, Radarr and Sonarr calendars, Favorites, Collections, Genres, Playlists, Audio, Since You Watched, Rewatch, and Recently Released, plus rows for one specific collection, genre, or playlist. The whole layout syncs. See [Home Rows](https://github.com/Streamfin-Client/Plugin/wiki/Home-Rows).
- **Seerr built into the detail screen.** Request in HD or 4K with smart season selection, track your requests and issues, filter NSFW content, and get Seerr results in global search. See [Seerr Setup](https://github.com/Streamfin-Client/Roku/wiki/Seerr-Setup).
- **Jellyfin, Emby and Plex.** Sign in with a server address, a Plex account or Emby Connect, use Quick Connect with a QR code on Jellyfin, and play across your connected Jellyfin and Emby servers. Plex Home users and their PINs work too.
- **Silo support**, through Silo's own API: the household's profiles with their PINs, signing in with a code approved on another device, Silo's playback plans, skip markers and seek previews, and Silo's own requests.
- **Watch Parties and SyncPlay.** Watch together on your own devices, with a lobby, voting, chat and reactions, through Moonbase on Jellyfin, Emby and Plex and Silo's own rooms on Silo. Jellyfin's SyncPlay groups work too.
- **A Calendar and Smart Search** through Moonbase. The Calendar shows what's coming up in Sonarr and Radarr and what aired recently, and Smart Search finds titles from a description in your own words.
- **Settings sync** through the [Streamfin server plugin](https://github.com/Streamfin-Client/Plugin), or Moonbase for Plex and Moonbase for Silo on those servers. Your theme, layouts, row order, hidden items, and much more follow you between devices, and Settings is laid out the same way as the other Moonfin apps.
- **Playback done right**: player controls rebuilt to match Moonfin-Core, trickplay previews while scrubbing, pre-playback track selection, an episode browser in the player, dual subtitles, HDR10+ and Dolby Vision with fallbacks, manual subtitle sync, theme music, and rearrangeable player buttons.
- **Live TV** with a full screen guide, rewind and Jump to Live, and recording from the guide or the player, with series rules that pick which episodes to record.
- **Libraries and music your way**, with Classic, Modern and Docked library styles, three music library styles, and a rebuilt music player that keeps going while you browse.
- **A setup wizard on first run** that shows live previews built from your own artwork, and skips anything you have already chosen, and a Settings screen that previews each change live.
- **Ratings that follow your sources**, including TMDB episode ratings and extra sources like Letterboxd and MDBList through the plugin.
- **Quality of life everywhere**: four keyboard styles, in-library search with a full sort and filter dialog, a shuffle dialog with five picks at a time, an account switcher on the navigation bar avatar, sign in PINs kept on your server, and in-app diagnostic logging with a log viewer.

The full list is on the [Features](https://github.com/Streamfin-Client/Roku/wiki/Features) wiki page.

## Screenshots

<p align="center">
  <img src="images/readme/1-home.png" width="100%" alt="Home screen with the featured media bar" />
</p>
<p align="center">
  <img src="images/readme/2-playback.png" width="49%" alt="Player with trickplay thumbnails and the subtitle menu" />
  <img src="images/readme/5-livetv.png" width="49%" alt="Live TV guide, channel changer and player" />
</p>
<p align="center">
  <img src="images/readme/3-details.png" width="49%" alt="The five detail screen styles" />
  <img src="images/readme/4-mediabars.png" width="49%" alt="The six media bar styles" />
</p>
<p align="center">
  <img src="images/readme/8-home-rows.png" width="49%" alt="Modern and Classic home rows" />
  <img src="images/readme/6-navigation.png" width="49%" alt="Top and Sidebar navigation" />
</p>
<p align="center">
  <img src="images/readme/9-music.png" width="100%" alt="Music player with synced lyrics" />
</p>

**Disclaimer:** Screenshots shown in this documentation feature media content, artwork, and actor likenesses for demonstration purposes only. None of the media, studios, actors, or other content depicted are affiliated with, sponsored by, or endorsing the Streamfin client or the Jellyfin project. All rights to the portrayed content belong to their respective copyright holders. These screenshots are used solely to demonstrate the functionality and interface of the application.

## Installation

**The easy way:** add [Streamfin](https://channelstore.roku.com/details/92a83c9f4112b76a7bcee3dc076254ca:3251a91bf7af7339652d5409ccfdcb39/moonfin) from the Roku Channel Store. It installs on your devices and updates itself from then on.

Streamfin needs Roku OS 9.1 or newer, which covers most Roku devices from 2018 onwards. Once it's installed, [Getting Started](https://github.com/Streamfin-Client/Roku/wiki/Getting-Started) walks through connecting to your server and signing in with Quick Connect, Plex or Emby Connect.

Seerr is optional. It connects through the [Streamfin server plugin](https://github.com/Streamfin-Client/Plugin), so there is nothing to type on the Roku. See [Seerr Setup](https://github.com/Streamfin-Client/Roku/wiki/Seerr-Setup).

<details>
<summary><b>Advanced:</b> sideloading the newest build</summary>

Sideloading gets you the newest build before it reaches the store. Download the latest `.zip` from the [Releases page](https://github.com/Streamfin-Client/Roku/releases) and install it through Roku Developer Mode.

Step-by-step instructions are on [Installation and Sideloading](https://github.com/Streamfin-Client/Roku/wiki/Installation-and-Sideloading).

</details>

## Building

```bash
git clone https://github.com/Streamfin-Client/Roku.git
cd Roku
npm install
npm run build
```

Node.js and npm are the only prerequisites. The output lands in `out/Streamfin_Roku_v{version}.zip`. Full details are on [Building from Source](https://github.com/Streamfin-Client/Roku/wiki/Building-from-Source).

## Documentation

The deeper reference material lives in the [Wiki](https://github.com/Streamfin-Client/Roku/wiki):

| Page | What it covers |
|------|----------------|
| [Features](https://github.com/Streamfin-Client/Roku/wiki/Features) | The full feature list, section by section |
| [Installation and Sideloading](https://github.com/Streamfin-Client/Roku/wiki/Installation-and-Sideloading) | The Channel Store, Developer Mode, sideloading, and supported devices |
| [Getting Started](https://github.com/Streamfin-Client/Roku/wiki/Getting-Started) | Picking your server, Quick Connect, the setup wizard, and the settings worth a look on day one |
| [User Guide](https://github.com/Streamfin-Client/Roku/wiki/User-Guide) | The remote inside the player, typing, finding things, Seerr requests, the Calendar, Watch Parties, themes and home rows |
| [Common Problems](https://github.com/Streamfin-Client/Roku/wiki/Common-Problems) | Plain fixes for connection, sign-in, install, playback, sound, subtitle and sync trouble |
| [Seerr Setup](https://github.com/Streamfin-Client/Roku/wiki/Seerr-Setup) | Connecting Seerr through the Streamfin server plugin |
| [Building from Source](https://github.com/Streamfin-Client/Roku/wiki/Building-from-Source) | Toolchain, build steps, and deploying to a device |
| [Development](https://github.com/Streamfin-Client/Roku/wiki/Development) | Project structure, BrighterScript notes, and developer guidelines |

## Contributing

Contributions are welcome. Check the existing issues first, and open an issue before starting a large change. Match the existing code style, which `bsfmt.json` enforces, and test on real Roku hardware where you can. Features that would help all Jellyfin users are worth proposing upstream first.

To submit a change, fork the repo, create a feature branch, make your changes with clear commit messages, and open a pull request with a clear description.

## Help translate Streamfin [here](https://translate.moonfin.io/projects/moonfin/roku/)

<a href="https://translate.moonfin.io/projects/moonfin/roku/">
  <img
    src="https://translate.moonfin.io/widget/moonfin/roku/multi-auto.svg"
    alt="Streamfin Roku translation status by language"
  />
</a>

Translations contributed to Streamfin that are universally applicable will be submitted upstream to benefit the entire community.

## Support and Community

- **Issues** for bugs and feature requests: [GitHub Issues](https://github.com/Streamfin-Client/Roku/issues)
- **Discussions** for questions and ideas: [GitHub Discussions](https://github.com/Streamfin-Client/Roku/discussions)
- **Upstream Jellyfin** for server-related questions: [jellyfin.org](https://jellyfin.org)

## Credits

Streamfin for Roku is built upon the excellent work of:

- **[Jellyfin Project](https://jellyfin.org)** for the foundation and upstream codebase
- **[MakD](https://github.com/MakD)** for the original Jellyfin-Media-Bar concept that inspired our featured media bar
- **Jellyfin Roku Contributors** for the original client
- **Streamfin Contributors** for everything they have added to this fork

## License

This project inherits the GPL v2 license from the upstream Jellyfin Roku project. See the [LICENSE](LICENSE) file for details.

---

<p align="center">
   <strong>Streamfin for Roku</strong> is an independent fork and is not affiliated with the Jellyfin or Emby projects.<br>
   <a href="https://github.com/Streamfin-Client">Back to main Streamfin project</a>
</p>
