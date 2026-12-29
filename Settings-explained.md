---

[ [Help & Info] ](#help--info) [ [General] ](#general) [ [Backup & Restore] ](#backup--restore) [ [Search Settings] ](#search-settings) [ [Search Providers] ](#search-providers)
[ [Subtitles Search] ](#subtitles-search) [ [Post Processing] ](#post-processing) [ [Notifications] ](#notifications) [ [Anime] ](#anime)

---

## The settings (gearwheels) section explained

- This is the section where you configure SickChill to your liking.  
  SickChill supports a large number of customization settings. Many of these settings are for advanced users only, so make sure you understand what a setting does before changing it.  
  The gearwheels menu also includes **API Builder** at the bottom for testing SickChill API calls.

![status menu](images/SettingsIcon.png)

## Help & Info

![Help Info](images/HelpInfo.png)

- `SickChill Info:`  
  Shows your install method, SickChill version, branch/revision, and database version to help you or the developers troubleshoot issues.
- `Python Version:`  
  Shows your Python version. Make sure you are running a supported Python 3 release with `pyopenssl` and `cryptography` installed.
- `OS:`  
  Shows the operating system and platform SickChill is running on.
- `Locale:`  
  Shows the system locale (language) setting. UTF-8 is strongly advised to prevent problems with special characters.
- `User:`  
  Shows the system user account running SickChill.
- `Program Folder:`  
  Shows the location of your SickChill program folder.
- `Config File:`  
  Shows the location of your `config.ini` file, which stores all of your SickChill settings.
- `Database Files:`  
  Shows the location of your database files (including `sickchill.db`, `cache.db`, and `failed.db`).
- `Cache Folder:`  
  Shows the location of your cache folder (search data, banners, posters, and temporary files).
- `Log Folder:`  
  Shows the location of your `sickchill.log` file, which records events, warnings, and errors.
- `Executable:`  
  Shows the location of the Python executable.
- `Main Script:`  
  Shows the location of the main script used to start SickChill.
- `Website, Wiki, Source, Discord, etc.:`  
  Key resource links if you need documentation or support.

## General

General Configuration is organized into five tabs: **Misc**, **Indexer / Data**, **Interface**, **Logging**, and **Advanced**.

#### Misc

![misc](images/GeneralMisc.png)

- `Launch browser:`  
  Automatically opens the SickChill web page on startup.
- `Initial page:`  
  Select the default page that SickChill opens when you access the web interface (`Shows`, `Schedule`, `History`, or `News`).
- `Large Screen Margins:`  
  Remove side margins on large screens.
- `Hour to update shows:`  
  Set the hour (0–23) when SickChill updates show information from the indexers (air dates, show ended status, etc.). Minutes are randomized on startup. It is best to pick a quiet time of day.
- `Days between disk refreshes for shows not in the TVDB update feed:`  
  Shows not listed in the daily TVDB update feed are disk-refreshed only if the show folder changed, or after this many days (default: `7`, mtime-only: `0`, never auto disk-refresh: `-1`).
- `Days to wait before updating paused and ended shows:`  
  Paused and ended shows are only updated after this many days have passed if there is an update for the show (default: `14`, daily: `0`, never: `-1`).
- `Send to trash for actions:`  
  Moves files to the system recycle bin/trash instead of permanently deleting them when using show "Remove" and delete files, and/or on scheduled deletes of the oldest log files.  
  Note: Does not work on all operating systems. [(NSSM / WinService workaround)](FAQs-and-Fixes#why-does-the-send-to-trash-option-not-send-the-files-to-the-recycle-bin)
- `Show root directories:`  
  Manage the root folder(s) where your TV show folders are stored (for example, `/path/to/tv`).

#### Updates

- `Check for software updates:`  
  Display notifications when updates are available. Checks run on startup and at the configured interval.
- `Automatically update:`  
  Automatically fetch and install software updates on startup and in the background.
- `Check the server every*:`  
  Interval in hours between software update checks (default: `168` hours / 7 days).
- `Notify on software update:`  
  Send a message to all enabled notifiers when SickChill has been updated.

#### Indexer / Data

![indexer-data](images/GeneralIndexerData.png)

- **Indexer options**
  - `Default Indexer Language:`  
    Default language used when adding shows and fetching metadata. Note: this does not set subtitle language.
  - `Use initial indexer set to:`  
    Default indexer (such as `theTVDB`) selected when adding new shows.
  - `Timeout show indexer at:`  
    Seconds of inactivity before timing out when searching for new shows (default: `20`).
- **TheTVDB**
  - `API key:`  
    Optional personal TheTVDB v4 API key. Leave blank to use SickChill's built-in project key.
  - `Subscriber PIN:`  
    Optional. Required only if your TheTVDB key type requires a subscriber PIN.
- **Fanart.tv**
  - `Personal API key:`  
    Optional personal API key from your fanart.tv account. Leave blank to use only the SickChill project key; adding a personal key shortens the delay on newly uploaded artwork.
- **Trakt**
  - `Client ID` / `Client Secret:`  
    Credentials from your Trakt VIP API application (`trakt.tv/oauth/applications`). Trakt VIP is required for this integration. Once saved, **Add From Trakt Lists** becomes available on the Add Shows page.
  - `Username:`  
    Your Trakt account username.
  - `Trakt Authorization:`  
    Click **Authorize with Trakt** (device code flow) or use the optional legacy **Get Trakt PIN** flow to authorize SickChill. Enable Trakt notifications and sync under **Settings -> Notifications**.

#### Interface

![interface-1](images/GeneralInterface.png)

**User Interface** (Options for visual appearance)

- `Interface Language:`  
  Select the web interface language (`System Language` by default). Save and refresh your browser to apply.
- `Display theme:`  
  Choose between the **Dark** and **Light** themes. Save and refresh your browser to apply.
- `Use a background image` / `Background Path:`  
  Use a custom background image for SickChill.
- `Show fanart in the background` / `Fanart transparency:`  
  Display show fanart in the background on the show summary page and adjust its transparency.
- `Use a custom stylesheet file` / `Stylesheet File Path:`  
  Apply your own `.css` stylesheet to SickChill (for advanced users).
- `Show all seasons:`  
  Show all seasons on the show summary page instead of only the latest season.
- `Sort with "The", "A", "An":`  
  Include leading articles when sorting show lists.
- `Definite/Indefinite articles to remove for sorting:`  
  Pipe-separated list of leading articles to ignore when sorting (default: `the|a|an`).
- `Missed episodes range:`  
  Set the range in days for missed episodes shown on the **Schedule** page.
- `Display fuzzy dates:`  
  Move absolute dates into tooltips and display relative dates such as "Last Thu" or "On Tue".
- `Trim zero padding:`  
  Remove leading `0` from hours and day-of-month numbers.
- `Date style:`  
  Choose how dates are formatted.
- `Time style:`  
  Choose between 12-hour (AM/PM) or 24-hour time format.
- `Timezone:`  
  Display dates and times in either your `Local` timezone or the show's `Network` timezone.
- `Download url:`  
  Optional URL where shows can be downloaded directly from the episode list. [See here](How-to-use-Download-url).

**Web Interface**

- `API key:`  
  Used by external apps and scripts to communicate with SickChill. Click **Generate** to create or rotate a key.
- `HTTP logs:`  
  Enable logs from the internal web server. Keep disabled unless troubleshooting.
- `HTTP username` / `HTTP password:`  
  Set credentials to require login when opening the SickChill web interface. Leave blank for no authentication.
- `HTTP port:`  
  Web port SickChill listens on (default: `8081`). Make sure no other application uses this port.
- `Notify on login:`  
  Send a notification when a new login occurs on the web interface.
- `Listen on IPv6:`  
  Attempt binding to any available IPv6 address.
- `Enable HTTPS` / `HTTPS certificate` / `HTTPS key:`  
  Enable HTTPS access and specify paths to your certificate and key files.
- `Reverse proxy headers:`  
  Accept reverse proxy headers (`X-Forwarded-For`, `X-Forwarded-Host`, and `X-Forwarded-Proto`) when running SickChill behind a reverse proxy.

#### Logging

![logging-settings](images/GeneralLogging.png)

_A restart is required after changing Log Dir; Enable debug requires saving and refreshing the logger._

- `Log Dir:`  
  Folder where SickChill log files are written (for example, `/path/to/logs`).
- `Notify on Logged Errors:`  
  Send logged errors to your enabled notifiers.
- `Enable debug:`  
  Enable debug logging for more detailed troubleshooting output.
- `Enable database debug:`  
  Enable database debug logging (very verbose; use only when diagnosing database issues).
- `Number of Log files saved:`  
  Number of rotated log files kept before the oldest are deleted (default: `5`).
- `Size of Log files saved:`  
  Maximum size in MB of each log file before rotation (default: `1 MB`, max: `100 MB`).

#### Advanced

![advanced-settings](images/GeneralAdvanced.png)

- `Enable database WAL mode:`  
  Default: disabled. Enables SQLite Write-Ahead Logging (WAL) for better concurrency. Requires a restart. If WAL files cannot be created, SickChill automatically falls back to the default journal mode.
- `Database cache size (MB):`  
  Default: `8 MB`. Larger values can improve performance on systems with spare RAM. Requires a restart.
- `CPU throttling:`  
  Control CPU usage (`Normal` default). Note: `High` means lower CPU use, and `Low` means higher CPU use.
- `Anonymous redirect:`  
  Backlink protection via an anonymizer service when opening external links (must end in `?`).
- `Verify SSL Certs:`  
  Verify SSL certificates for HTTPS connections. Only disable for broken SSL installations or testing.
- `No Restart:`  
  Only shut down when restarting SickChill. Select this only if external service supervision (such as systemd or FireDaemon) automatically restarts SickChill.
- `Encrypt passwords:`  
  Encrypt passwords stored in `config.ini`. Passwords must contain only ASCII characters.
- `Unprotected calendar:`  
  Allow subscribing to the iCal calendar feed without username/password (needed by services such as Google Calendar).
- `Google Calendar Icons:`  
  Show an icon next to exported calendar events in Google Calendar.
- `Proxy host:`  
  Optional proxy to use when connecting to providers (with an option to also use it for indexers like TVDB, XEM, AniDB).
- `Skip Remove Detection:`  
  Skip detection of removed episode files. If disabled, missing files are updated to the default deleted episode status.
- `Ignore Broken Symbolic Links:`  
  Log broken symbolic link warnings as debug messages when calculating show size.
- `Default deleted episode status:`  
  Status assigned to episodes whose media files have been deleted (for example, `Archived` preserves the previously downloaded quality).

## Backup & Restore

- Allows you to create and restore a backup of your SickChill configuration and data:
  - `sickchill.db` (your shows and episode data)
  - `config.ini` (your settings)
  - `Cache folder` (cached images and search data)

![backup](images/backup.png)

- `Backup:`  
  Select the folder where SickChill saves your backup archive.

![restore](images/restore.png)

- `Restore:`  
  Browse and select a backup archive to restore.

## Search Settings

This section configures how SickChill searches for episodes and sends downloads to your NZB or torrent clients.

#### Episode Search

![episode-search-1](images/SearchEpisodes.png)

- `Randomize Providers:`  
  Randomize the provider search order instead of searching strictly from top to bottom.
- `Download propers:`  
  Automatically search for and download `PROPER` / `REPACK` / `REAL` releases to replace nuked downloads.
- `Proper search window:`  
  Number of days (1–7, default: `2`) to look back for `PROPER`/`REPACK`/`REAL` episodes.
- `Check propers every:`  
  Frequency for checking for proper releases.
- `FlareSolverr URI:`  
  URL of your FlareSolverr server (e.g., `http://localhost:8191/v1`). Experimental.
- `Backlog search day(s):`  
  Number of days covered by a "Forced Backlog Search" (e.g., `7` days).
- `Backlog search frequency:`  
  Time in minutes between automatic backlog searches (minimum `720`).
- `Daily search frequency:`  
  Time in minutes between daily searches (minimum `10`; a moderate interval such as 40–120 minutes is recommended to avoid hammering providers).
- `Cache Retention:`  
  Number of days cached search results are kept (default: `30` days).
- `Ignore words:`  
  Comma-separated words; any search result containing one or more of these words is skipped. Applies to all shows. Use with caution.
- `Prefer words:`  
  Comma-separated words; search results containing these words are preferred in the order listed. Applies to all shows.
- `Require words:`  
  Comma-separated words; results matching none of these words are ignored. Prefixing a word with `+` (e.g., `word1,+word2,word3`) requires all `+`-prefixed words to be present.
- `Ignore language names in subbed results:`  
  Comma-separated language codes to ignore in subbed releases (e.g., `dk` ignores `dksub`, `dksubs`, `dksubbed`).
- `Allow high priority:`  
  Set downloads of recently aired episodes to high priority in supported download clients.
- `Use Failed Downloads:`  
  Enable Failed Download Handling so bad/failed downloads are recorded in `failed.db` and not snatched again.
- `Delete Failed:`  
  Automatically delete leftover files from failed downloads (visible when `Use Failed Downloads` is enabled).
- `Backlog search for missing only:`  
  Restrict backlog searches to missing episodes only, ignoring downloaded episodes that are not yet a preferred quality.
- `Backlog quality search:`  
  How far back the quality backlog looks for episodes that can be upgraded (default: `1 year`; set `0` to search all aired quality mismatches).
- `Episode Skipped if older than:`  
  Number of days since an episode aired after which older episodes are set to `Skipped` (default: `30` days; set `0` to disable).

#### NZB Search

![nzb-search](images/SearchSABNZB.png)
![nzbget](images/SearchNZB.png)

- `Search NZBs:`  
  Enable NZB search providers for Usenet downloads.
- `Usenet retention:`  
  Age limit in days for NZBs matching your Usenet provider's retention.
- `Send .nzb files to:`  
  Choose your NZB download client (`SABnzbd`, `NZBget`, `Synology Download Station`, or `Black hole` to save `.nzb` files into a watched folder).
- `SABnzbd / NZBget settings:`  
  Configure the server URL/host:port, credentials or API key, categories (standard, backlog, anime, and anime backlog), and priority options (`Use forced priority` for SABnzbd or `NZBget priority`).

#### Torrent Search

This tab configures your torrent download client.

![torrent-search](images/SearchTorrDLS.png)

- `Search torrents:`  
  Enable torrent search providers (required for built-in torrent providers including **Jackett-SC**).
- `Trackers list:`  
  Optional extra trackers to append to magnet links.
- `Send torrents to:`  
  Select your torrent client (such as `qBittorrent`, `Transmission`, `Deluge`, `uTorrent`, `rTorrent`, `Synology Download Station`, or `Black hole`).
- `Client connection & folders:`  
  Configure the client host:port, RPC URL / HTTP authentication / certificate verification (depending on client), username, password, torrent labels (standard and anime), downloaded/incomplete folder paths, `Minimum seeding time`, `Start torrent paused`, and `Allow high bandwidth`.

## Search Providers

This section lets you enable, prioritize, and configure your NZB and Torrent search providers.

#### Provider Priorities

Enable or disable providers and drag and drop them into the order you want them searched. Built-in NZB and Torrent providers (including **Jackett-SC**) appear together in this list. For Jackett setup, see the [Jackett setup guide](Settings-jackett).

![provider-priorities](images/provider-priorities-torrent.png)

#### Provider Options

Configure settings for each enabled provider.

![provider-options](images/provider-options.png)

- `Configure provider:`  
  Select an enabled provider to configure.
- `URL / Site URL & API key:`  
  Connection details and credentials for the selected provider (for **Jackett-SC**, this also includes `Jackett indexer` and `Jackett search categories`).
- `Seed ratio / Minimum seeders / Minimum leechers:`  
  Optional torrent seeding and peer thresholds (for torrent providers).
- `Enable daily searches:`  
  Use this provider during daily searches.
- `Enable backlog searches:`  
  Use this provider during backlog searches.
- `Season search mode / Enable fallback:`  
  Choose whether full-season searches look for season packs or individual episodes, and whether to fall back if needed.

#### Configure Custom Newznab Providers

Add, edit, or remove custom Newznab (Usenet) indexers.

> **Important:** **Do not add Jackett/Torznab here.** If you previously added a Custom Newznab provider named Jackett (from older guides), delete or disable it and use the built-in **Jackett-SC** torrent provider instead. See the [Jackett setup guide](Settings-jackett).

![configure-custom-newznab-providers](images/configure-custom-newznab-providers.png)

- `Select provider:`  
  Choose `-- add new provider --` to add a new custom Newznab provider, or pick an existing one to edit.
- `Provider name:`  
  Display name for the provider.
- `Site URL:`  
  The indexer's URL (HTTPS recommended when supported).
- `API key:`  
  Your API key from the indexer (enter `0` if none is required).
- `Newznab search categories:`  
  Click **Fetch Categories**, select the TV categories you want on the left (commonly `5030` SD, `5040` HD, `5010` WEB-DL, `5060` Sport, `5070` Anime), then click **Update Categories** and save.

#### Configure Custom Torrent Providers

Add custom torrent RSS feeds that are not built in.

![configure-custom-torrent-providers](images/configure-custom-torrent-providers.png)

- `Select Provider:`  
  Add a new custom torrent RSS provider or edit an existing one.
- `Provider name:`  
  Name for the provider.
- `RSS Url:`  
  The RSS feed URL from your torrent site.
- `Cookies:`  
  Optional cookie values if the feed requires authentication.
- `Search element:`  
  Optional RSS element name to match against if the feed uses a non-standard field.

## Subtitles Search

Configure automatic subtitle searching and downloading.

![subtitles-search](images/subtitles-search.png)

- `Search Subtitles:`  
  Enable automatic subtitle searching and downloading.
- `Subtitle Languages:`  
  Select the subtitle languages SickChill should search for.
- `Subtitle Directory:`  
  Optional folder to store all subtitles in one place. Leave blank to store subtitles alongside the episode files.
- `Subtitle Find Frequency:`  
  Time in hours between subtitle scans (default: `1`).
- `Include Specials:`  
  Include a show's specials when searching for subtitles.
- `Perfect matches:`  
  Only download subtitles matching release group, video codec, audio codec, and resolution (disabling may result in out-of-sync subtitles).
- `Subtitles History:`  
  Log downloaded subtitles on the **History** page.
- `Subtitles Multi-Language:`  
  Append language codes to subtitle filenames (required when using multiple subtitle languages).
- `Delete unwanted subtitles:`  
  Delete unwanted subtitle languages bundled with a release.
- `Embedded Subtitles:`  
  Ignore subtitles embedded inside video files so SickChill searches for external subtitles.
- `Hearing Impaired Subtitles:`  
  Download hearing-impaired (SDH/HI) subtitles when available.
- `Forced/Foreign Subtitles:`  
  Prefer forced subtitles for foreign-language dialogue.
- `Extra Scripts:`  
  Optional script(s) to run after a subtitle is downloaded (separated by `|`).

#### Subtitles Plugin

Enable and order the subtitle providers SickChill searches.

![subtitles-plugin](images/subtitles-plugin.png)

#### Plugin Settings

Enter account credentials for subtitle providers that require or support logins.

![subtitle-accounts](images/subtitle-accounts.png)

## Post Processing

Configure actions SickChill performs after an episode finishes downloading. More information can also be found on the [Post Processing](Post-Processing) page.

![postprocessing-1](images/PostProcMain.png)

- `Enable:`  
  Enable the automatic post-processor to scan and process files in your Post Processing Dir. (Do not enable if you use an external post-processing script.)
- `Post Processing Dir:`  
  Folder that SickChill monitors for completed TV downloads (for example, `/path/to/downloads`). Use separate downloading and completed folders in your download client if possible.
- `Processing Method:`  
  How files are placed into your show folders: `Copy`, `Move`, `Hard Link`, or `Symbolic Link`. Avoid `Move` if your torrent client continues seeding the files; [Hard Link](https://en.wikipedia.org/wiki/Hard_link) is recommended for seeding.
- `Auto Post-Processing Frequency:`  
  Interval in minutes between scans (minimum `10`).
- `Postpone post processing:`  
  Wait to process a folder if sync/incomplete files are present.
- `Sync File Extensions:`  
  Comma-separated list of extensions or filename globs ignored during post-processing (e.g., `!sync,lftp-pget-status,bts,!qb`).
- `Rename Episodes:`  
  Rename episodes using your **Episode Naming** settings.
- `Create missing show directories:`  
  Recreate missing show directories if they were deleted.
- `Add shows without directory:`  
  Allow adding shows without creating a directory (not recommended).
- `Move associated files:`  
  Move associated files (`.srt`, `.srr`, `.sfv`, etc.) with the episode during post-processing.
- `Rename .nfo file:`  
  Rename an existing `.nfo` file to `.nfo-orig` to avoid conflicts.
- `Associated file extensions:`  
  Comma-separated list of associated file extensions to keep while post-processing.
- `Delete non associated files:`  
  Delete non-associated files during post-processing.
- `Change File Date:`  
  Set the file's last-modified date to the episode's air date (some systems may ignore this).
- `Timezone for File Date:`  
  Timezone used when setting the file date (`network` or `local`).
- `Unpack` / `Unpack Directory:`  
  Configure how RAR archives in your download directory are handled and optionally specify a separate unpack folder.
- `Unrar Location` / `Unar Tool:`  
  Paths to `unrar` or `unar` if not in your system `PATH`.
- `Delete RAR contents:`  
  Delete extracted RAR contents even if Processing Method is not set to `Move`.
- `Don't delete empty folders:`  
  Leave empty folders behind after post-processing (can be overridden during manual post-processing).
- `Follow symbolic-links:`  
  Follow symbolic links inside the download directory (experts only; ensure there are no circular links).
- `Use icacls:`  
  _Windows only._ Sets video file permissions after using the `Move` method.
- `Extra Scripts:`  
  Run custom scripts after SickChill's post-processing. See [Post Processing](Post-Processing) for script arguments.

#### Episode Naming

![episode-naming](images/PostProcEpName.png)

- `Name Pattern:`  
  Choose a preset naming scheme or build a custom pattern. Use the naming legend to view all available tokens.
- `Multi-Episode Style:`  
  Choose how multi-episode files are numbered.
- `Strip Show Year:`  
  Remove the year from show names if present.
- `No Brackets on Show Year:`  
  Remove brackets around the show's year when renaming.
- `Custom Air-By-Date:`  
  Use a separate naming pattern for air-by-date shows.
- `Custom Sports:`  
  Use a separate naming pattern for sports shows.
- `Custom Anime:`  
  Use a separate naming pattern, multi-episode style, and absolute-numbering option (`Add Absolute Number`, `Only Absolute Number`, or `No Absolute Number`) for anime shows.

#### Metadata

![metadata](images/PostProcMetaData.png)

- `Metadata Type:`  
  Select the metadata format supported by your media player (e.g., `KODI 12+`).
- `Select Metadata:`  
  Choose which metadata and artwork files to store in each show folder.

Enabling at least `Show Metadata` is recommended: if your database ever needs to be rebuilt, **Add Existing Shows** uses `tvshow.nfo` to match shows automatically. See [MetaData](MetaData) for more details.

## Notifications

Notifications is organized into two tabs: **Notifier List** (to enable or disable services) and **Notifier Settings** (to configure the services you enabled).

#### Notifier List

![notifier-list](images/NotificationsList.png)

Check the services you want to use and click **Save Changes**. Services are grouped into three columns:

- **Home Theater / NAS**
  - `KODI` — Open-source media center software; supports notifications and library updates.
  - `Plex Media Server` — Media server notifications and library updates.
  - `Plex Home Theater` — Plex client notifications.
  - `Emby` — Media server notifications and library updates.
  - `Jellyfin` — Open-source media server notifications and library updates.
  - `NMJ` / `NMJv2` — Networked Media Jukebox (Popcorn Hour).
  - `Synology` — Synology NAS media indexer updates.
  - `Synology Notifier` — Synology DSM notification system.
  - `pyTivo` — Load completed downloads to TiVo.
- **Devices**
  - `Prowl` — Push notifications for iOS.
  - `Libnotify` — Desktop notifications on Linux/*nix systems.
  - `Pushover` — Real-time push notifications for Android and iOS.
  - `Pushbullet` — Push notifications across mobile and desktop browsers.
  - `Free Mobile` — SMS API for Free Mobile (France) subscribers.
  - `Join` — Cross-device push notifications.
  - `Gotify` — Self-hosted push notification server.
- **Social**
  - `Discord` — Channel notifications via Discord webhook.
  - `X` — Post notifications to X (formerly Twitter).
  - `Telegram` — Notifications via Telegram bot.
  - `Trakt` — Sync and notifications with Trakt (configure your Trakt VIP API Client ID, Client Secret, and authorization under **General -> Indexer / Data**).
  - `Email` — Send email notifications (configurable per show).
  - `Slack` — Channel notifications via Slack webhook.
  - `Mattermost Webhook` / `Mattermost Bot` — Team chat notifications for Mattermost.
  - `Rocket.Chat` — Open-source team chat notifications.
  - `Matrix` — Open federated chat notifications.

#### Notifier Settings

![notifier-settings](images/NotificationsSettings.png)

Once one or more notifiers are checked on the **Notifier List** tab, their configuration panels appear here. Each notifier lets you choose which events trigger notifications (snatch, download, subtitle download, library update, etc.), enter host/webhook/credential details, test the connection, and save changes.

## Anime

#### AnimeDB Settings

![anidb](images/anidb.png)

- `Enable:`  
  Allow SickChill to use data from AniDB.
- `AniDB Username` / `AniDB Password:`  
  Your AniDB account credentials.
- `AniDB MyList:`  
  Automatically add post-processed episodes to your AniDB MyList.

#### Look & Feel

- `Split show lists:`  
  Separate anime and regular shows into groups on the Shows page.
- `Split in tabs:`  
  Display the split show lists as tabs.
