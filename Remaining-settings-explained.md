---

[ [Shows] ](#shows) [ [Schedule] ](#schedule) [ [History] ](#history)
[ [The Manage menu] ](#the-manage-menu) [ [Mass Update] ](#mass-update) [ [Backlog overview] ](#backlog-overview) [ [Manage Searches] ](#manage-searches) [ [Episodes Status Management] ](#episodes-status-management) [ [Failed Downloads] ](#failed-downloads) [ [Missed Subtitle Management] ](#missed-subtitle-management) [ [Tools (wrench and screwdriver)] ](#tools-wrench-and-screwdriver) [ [Logs & Errors] ](#logs--errors)

---

## Shows

The **Shows** menu gives you access to **Show List**, **Add Shows**, **Manual Post-Processing**, **Force Auto Post-Processing**, and quick links to recently viewed shows.

On the **Show List** page:

`Select Column`

![1111](images/Remaining01.png)

- `Next episode` — Shows when the next episode airs.
- `Prev episode` — Shows when the last episode aired.
- `Show` — Shows the show's title, banner, or poster.
- `Network` — Shows the network on which the show airs.
- `Quality` — Shows the configured quality badge.
- `Downloads` — Shows downloaded vs. aired episode counts and progress bar.
- `Active` — Shows whether the show is active or paused.
- `Status` — Shows whether the show is Continuing or Ended.

`Layout`

- `Poster`  
  ![poster](images/Remaining02.png)
- `Small Poster`  
  ![small](images/Remaining03.png)
- `Banner`  
  ![banner](images/Remaining04.png)
- `List`  
  ![simple](images/Remaining05.png)

`Search:` Filter the show list by name directly on the page.

## Schedule

`Layout:`

- `Calendar` — Shows upcoming episodes as a calendar with posters  
  ![poster](images/Remaining06.png)
- `Banner` — Shows upcoming episodes as a list with banners  
  ![banner](images/Remaining07.png)
- `Poster` — Shows upcoming episodes as a list with posters  
  ![poster](images/Remaining08.png)
- `List` — Shows upcoming episodes as a compact list  
  ![Schedule](images/Remaining09.png)

`Sort By:` `Date`, `Network`, or `Show`.

`View Paused:` Show or hide paused shows in the schedule.

## History

![history](images/Remaining10.png)

- `Clear History` — Clears all history entries.
- `Trim History` — Trims history to the last 30 days.
- `Remove row` — Individual history lines can also be removed directly from the History table.
- `Limit:` Select how many entries to display (`10` through `1000`, or `All`).
- `Layout:`
  - `Detailed` — Displays full information for each event.
  - `Compact` — Groups and condenses entries using icons.

## The Manage menu

This drop-down menu provides maintenance tools for your library, including **Mass Update**, **Backlog Overview**, **Manage Searches**, **Episode Status Management**, media server library updates (**Update PLEX**, **Update KODI**, **Update Emby**, **Update Jellyfin**), **Manage Torrents** (when configured), **Failed Downloads**, and **Missed Subtitle Management**.

![manage](images/Remaining11.png)

## Mass Update

Mass Update lets you run actions or edit settings across multiple shows at once.

![mass-update-1](images/mass-update-1.png)

Available bulk actions:

- `Update` — Forces a full metadata update from the indexer.
- `Rescan` — Rescans files in the show folder (episodes, subtitles, metadata).
- `Rename` — Renames episode files according to your Post-Processing naming pattern.
- `Search Subtitle` — Searches for missing subtitles.
- `Delete` — Removes the show from SickChill **and** deletes its files/folder.
- `Remove` — Removes the show from SickChill while leaving files and folders untouched.

![mass-update-2](images/mass-update-2.png)

Select one or more shows and click **Edit Selected** to change settings in bulk:

- `Root Directories` — Move/reassign the show root directory.
- `Preferred Quality` — Set preset or custom Allowed/Preferred qualities.
- `Season folders` — Group episodes into per-season folders (`No` stores all episodes in one folder).
- `Paused` — Pause or unpause selected shows.
- `Default Episode Status` — Set the default status for future episodes.
- `Scene Numbering` — Enable or disable scene numbering.
- `Anime` — Mark shows as Anime.
- `Sports` — Mark shows as Sports.
- `Air by date` — Enable or disable air-by-date release format.
- `Subtitles` — Enable or disable subtitle searching.
- `Ignored Words` / `Preferred Words` / `Required Words` — Bulk-update word filters.

For details on each option, see [Show settings explained](Show-settings-explained).

## Backlog overview

The Backlog Overview lists wanted episodes that have not yet been downloaded (as well as downloaded episodes eligible for a quality upgrade, highlighted in yellow).

![backlog-overview](images/backlog-overview.png)

Use the checkboxes at the top right to filter the view:

- `Quality` — Show or hide episodes that are already downloaded but waiting for a preferred quality upgrade.
- `Paused` — Show or hide episodes belonging to paused shows.

## Manage Searches

Allows you to manually trigger:

- Daily search
- Backlog search
- Find propers search
- Subtitle search (when enabled)

![manage-searches](images/manage-searches.png)

## Episodes Status Management

Change episodes of one [Episode Status](Episode-Status) to another across your shows.

![episode-overview](images/episode-overview.png)

First choose the status you want to manage (for example, `Skipped`) and click **Manage**.

![episode-overview-2](images/episode-overview-2.png)

Select the shows/episodes you want to change, pick the target status (for example, `Wanted`), and click **Go**.

## Failed Downloads

![failed-downloads](images/failed-downloads.png)

Displays NZBs/torrents recorded in `failed.db` so SickChill will not snatch the same broken release again. You can remove entries if a release was marked failed by mistake. You can also mark an episode as failed from the show page (by setting its status to `Failed` or using the manual search icon).

## Missed Subtitle Management

Search for missing subtitles across your library.

![sub-1](images/sub-1.png)

Select the language to scan (or all configured languages).

![sub-2](images/sub-2.png)

Select the shows/episodes to search and click **Go**.

## Tools (wrench and screwdriver)

![naamloos](images/remnaamloos.png)

- **News** — Announcements and project updates.
- **Discord** — Link to the [SickChill Discord](https://discord.gg/U8WPBdf).
- **Changelog** — List of recent SickChill changes and fixes.
- **Support SickChill** — Link to support/donation info.
- **View Errors / View Warnings / View Log** — See [Logs & Errors](#logs--errors) below.
- **Check For Updates** — Manually check for SickChill updates.
- **Restart** — Restarts SickChill.
- **Shutdown** — Shuts down SickChill.
- **Logout** — Logs out the current web UI user.
- **Server Status** — Shows running/paused background threads and the **Show Queue**.

![server-status](images/server-status.png)

## Logs & Errors

**View Errors / View Warnings**

![log](images/remlog1.png)

Displays logged errors or warnings encountered by SickChill (such as provider timeouts, authentication issues, or application bugs).

- `Clear Errors` — Clears the displayed error list.
- `Submit Errors` — Lets you report an actual bug to the SickChill developers (check existing issues first and ensure debug logging is enabled under **Settings -> General -> Logging**).

**View Log**

![log](images/remlog2.png)

Live log viewer with controls across the top bar:

- `Pause / Resume` — Pause or resume automatic log updates.
- `Level:` Minimum logging level to display (`ERROR`, `WARNING`, `INFO`, plus `DEBUG` and `DB` when enabled under **Settings -> General -> Logging**).
- `Filter:` Filter log lines by subsystem/thread (such as `Backlog`, `Check Version`, `Daily Searcher`, `Find Proper`, `Find Subtitle`, `Main`, `Post Processor`, `Search Queue`, `Show Queue`, `Show Updater`, `Tornado`, `Trakt Checker`, `Thread`, etc.).
- `Search:` Filter log lines containing a specific search string.
- `Lines:` Number of recent log lines to display (`100`, `250`, `500`, `1000`, or `2000`).
- `Wrap:` Toggle between `Wrap` (wrap long lines) and `No wrap` (horizontal scrolling).
