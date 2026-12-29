#### What is SickChill?

SickChill is an automatic TV show PVR that searches for your favorite shows, sends releases to your NZB or torrent download client, and post-processes and organizes completed episodes in your library.

#### How does it work?

When you add a show to SickChill, show metadata (air dates, episode titles, numbers, artwork) is fetched from an indexer such as [TheTVDB](https://thetvdb.com/). SickChill monitors upcoming and missing episodes, searches your configured Torrent and/or NZB providers for releases matching your [Quality Settings](Quality-Settings), and sends matches to your download client (SABnzbd, NZBGet, qBittorrent, Transmission, Deluge, etc.). Once a download completes, SickChill's post-processor moves or links the file into your show folder, renames it, optionally downloads subtitles and metadata, and notifies your media server (Kodi, Plex, Emby, Jellyfin) or mobile/chat apps.

#### Features

- Automatic torrent and NZB searching, downloading, and post-processing at your preferred qualities (SD, HD, 4K UHD, and 8K UHD)
- Automatic subtitle downloads with multi-language, hearing-impaired, and forced subtitle options
- Supports regular TV, Air-By-Date, Anime, and Sports shows
- Built-in torrent and NZB providers (including **Jackett-SC**), plus Custom Newznab and Custom Torrent RSS support
- Notifications and library updates for Kodi, Plex, Emby, Jellyfin, Discord, Telegram, Slack, Mattermost, Gotify, Pushover, Pushbullet, Trakt, X, Email, Rocket.Chat, Matrix, and more
- Artwork and metadata generation (`.nfo`, posters, banners, fanart) with optional personal TheTVDB and Fanart.tv API keys
- Configurable automatic episode renaming, sorting, and post-processing
- Schedule, History, Backlog Overview, Mass Update, and Episode Status Management views
- Season Order support (Aired / DVD / Absolute where provided by the indexer)
- Automatic XEM Scene Numbering and show/season Scene Exceptions
- Built-in web interface with Dark and Light themes, live Log Viewer, and API Builder
- Failed download handling and PROPER/REPACK support
- SQLite WAL mode and configurable database cache size for improved performance

#### Dependencies

SickChill runs on **Python 3** (Python 3.8 or higher recommended) with `pip` or `poetry`, plus standard dependencies installed automatically from [PyPI](https://pypi.org/).

#### Support

If this [Wiki](https://github.com/SickChill/SickChill/wiki) does not answer your question, join the [SickChill Discord](https://discord.gg/U8WPBdf).

#### Bugs / Issues

If you have found a bug and verified it is reproducible, please report it in the [SickChill Discord help channel](https://discord.com/channels/502612977271439372/1048317980343283733) so the developers can investigate.

---

Disclaimer: SickChill should only be used with shows that you already own or are in the public domain.
