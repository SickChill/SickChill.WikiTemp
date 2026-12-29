---

[ [Add Show button] ](#add-show-button) [ [Shows overview and buttons explained] ](#shows-overview-and-buttons-explained) [ [Shows Edit Button] ](#shows-edit-button)

---

## Add Show button

- This menu lets you add new shows, browse popular/trending shows, or import existing show folders.

![show-overview](images/showsadd-overview.png)

#### Adding a new Show

![add-show-2](images/add-show-2.png)

_Step 1_

Click **Add New Show**, enter the show name to search, select the info language, and pick the indexer to search. Click **Search**, select the matching show from the results below, and click **Next** (or click **Add** to use your saved defaults immediately).

![add-show-4](images/add-show-4.png)

_Step 2_

Choose the root folder where the show folder will be created (for example, `/path/to/tv`). If you have not set a root folder yet, click **New** to add one, then click **Next**.

![add-show-5](images/add-show-5.png)

_Step 3_

Customize the settings for this show:

- `Preferred Quality:`  
  What [quality](Quality-Settings) SickChill should search for and download.
- `Subtitles:`  
  Enable automatic subtitle searching for this show.
- `Use SC Metadata:`  
  Use SickChill metadata when searching for subtitles (overrides auto-discovered metadata).
- `Status for previously aired episodes:`  
  Status assigned to episodes that have already aired (e.g., `Skipped` or `Wanted`).
- `Status for all future episodes:`  
  Status assigned to episodes that have not yet aired. Set this to `Wanted` if you want newly aired episodes to be downloaded automatically.
- `Season Folders:`  
  Group episodes into per-season folders (uncheck to store all episodes in a single folder).
- `Anime:`  
  Mark the show as Anime so SickChill uses anime numbering and naming rules.
- `Scene Numbering:`  
  Search by [Scene Numbering](Scene-exceptions-and-numbering#what-is-scene-numbering) instead of indexer numbering.
- `Save as default:`  
  Save these options as your defaults for future shows.  
  When ready, click **Add Show**.

#### Add popular IMDB shows

![imdb](images/imdb.png)

Browse current popular/trending TV shows on [IMDb](https://www.imdb.com/) and add them directly. Shows already in your library are hidden.

#### Add popular Trakt shows

![trakt](images/trakt.png)

Browse and add trending/recommended shows from [Trakt](https://trakt.tv/).  
_Note:_ **Add From Trakt Lists** appears on the Add Shows page after you save your Trakt VIP API Client ID and Client Secret under **Settings -> General -> Indexer / Data**.

#### Adding an existing show

- Import shows that already exist in folders on disk (with episodes and/or metadata already present).

![add-existing](images/add-existing.png)

Select or add the root folder containing your show folders. SickChill lists all unimported folders and lets you choose the indexer. You can add one show or multiple shows at once.

If a show folder already contains a `tvshow.nfo` metadata file, SickChill identifies the show automatically.

![add-show-8](images/add-show-8.png)

You can customize the default options applied to the imported shows, or enable `Prompt me to set settings for each show` to configure each one individually:

- `Preferred Quality`
- `Subtitles`
- `Use SC Metadata`
- `Status for previously aired episodes`
- `Status for all future episodes`
- `Season Folders`
- `Anime`
- `Scene Numbering`
- `Save as default`

When ready, click **Submit** to import the selected shows.

## Shows overview and buttons explained

![show-overview](images/show-overview.png)

1 `Edit:`  
Opens the Edit Show page to change settings for this show.  
2 `Pause:`  
Pause or resume the show. When paused, no newly aired episodes are downloaded.  
3 `Remove:`  
Remove the show from SickChill (with a confirmation dialog offering to remove from SickChill only or also delete files/folder).  
4 `Re-Scan:`  
Rescans all files in the show folder (episodes, subtitles, metadata, etc.).  
5 `Force Full Update:`  
Forces a full refresh of show metadata from the indexer, replacing stored database values. Helpful for correcting air dates or metadata.  
6 `Preview Rename:`  
Opens the Preview Rename page to see how episode files will be renamed under your post-processing naming rules.  
7 `Download Subtitles:`  
Starts an automatic search for missing subtitles for the show.  
8 `Change Show:`  
Quickly jump between shows without returning to the main Shows list.  
9 `Display Specials / Seasons:`  
Toggle specials visibility and jump directly to any season.  
10 `Summary:`  
Overview of the show: name, IMDb rating, country/year, external links (indexer, IMDb, XEM), genres, quality, airtime, show status, default episode status, folder location, scene names, and total size.  
11 `Settings overview:`  
Quick summary of active settings for the show.  
12 `Change selected episodes to:`  
Set selected episodes to a chosen [Episode Status](Episode-Status).  
13 `Status checkboxes:`  
Filter which episode statuses are shown on the page.  
14 `Select Columns:`  
Customize which columns appear in the season tables:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`NFO:` Shows whether an episode [*.nfo](https://kodi.wiki/view/NFO_files/TV_shows) file is present.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`TBN:` Shows whether episode thumbnail/artwork is present.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Episode:` Episode number from the indexer.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Absolute:` Absolute episode number from the indexer.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Scene:` Field to manually enter a scene season/episode number.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Scene Absolute:` Field to manually enter a scene absolute number.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Name:` Episode title from the indexer.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`File name:` Filename on disk.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Size:` File size on disk.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Airdate:` Episode air date.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Download:` Direct download link (shown when `Download url` is configured under **General -> Interface**).  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Subtitles:` Flags for downloaded subtitle languages.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Status:` Current [Episode Status](Episode-Status) and quality.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Search:` Click the search icon to manually search for that episode (or mark a snatched/downloaded episode as failed and retry).

## Shows Edit Button

The Edit Show page is divided into four tabs: **Main**, **Format**, **Advanced**, and **Customize**.

![Main Settings](images/ShowMain.png)

#### Main Settings

- `Show Location:`  
  Folder path where this show's episodes are stored (for example, `/path/to/tv/Show Name`).
- `Preferred Quality:`  
  Quality preset or custom Allowed/Preferred qualities for this show. See [Quality Settings](Quality-Settings).
- `Default Episode Status:`  
  Default status for newly aired episodes. Set to `Wanted` if you want new episodes downloaded automatically. See [FAQs and Fixes](FAQs-and-Fixes#newly-aired-shows-are-not-downloading-and-set-to-skippedignored).
- `Info Language:`  
  Language used for show info and episode descriptions (not subtitles).
- `Subtitles:`  
  Enable or disable automatic subtitle downloads for this show.
- `Use SC Metadata:`  
  Use SickChill metadata when searching for subtitles instead of auto-discovered file metadata.
- `Paused:`  
  Pause the show so SickChill will not search for or download episodes.

![Format](images/ShowFormat.png)

#### Format Settings

- `Air by date:`  
  Enable if episodes are released with air dates (e.g., `Show.2025.03.02`) rather than `S02E03`.
- `Anime:`  
  Enable if the show is Anime.
- `Sports:`  
  Enable for sporting/MMA events released by date.
- `Season folders:`  
  Group episodes into per-season folders (uncheck to store all episodes in a single folder).
- `Scene Numbering:`  
  Search by [Scene Numbering](Scene-exceptions-and-numbering#what-is-scene-numbering) (uncheck to use indexer numbering).
- `Season Order:`  
  Choose the episode ordering scheme used by the indexer (for example, Aired Order, DVD Order, or Absolute Order where available).

![Advanced](images/ShowAdvanced.png)

#### Advanced Settings

- `Ignored Words:`  
  Comma-separated list of words (e.g., `word1,word2,word3`). Any release containing these words is skipped.
- `Preferred Words:`  
  Comma-separated list of words (e.g., `word1,word2,word3`). Releases containing these words are preferred in the order listed.
- `Required Words:`  
  Comma-separated list of words (e.g., `word1,+word2,word3`). Releases not matching these words are skipped; words prefixed with `+` must all be present.
- `Scene Exception:`  
  Add or remove alternative scene names for the show (including season-specific scene exceptions). See [Scene exceptions and numbering](Scene-exceptions-and-numbering).

![Customize](images/ShowCustomize.png)

#### Customize Settings

- `Name:`  
  Display name override for the show.
- `Poster, Banner, Background:`  
  Choose or upload alternate artwork for the show (from Upload, Fanart.tv, TMDB, or TheTVDB).
