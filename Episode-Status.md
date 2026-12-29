## Episode Status

Episode Status shows the current state of each episode (Wanted, Snatched, Downloaded, Skipped, etc.) and determines what actions SickChill will take for that episode.

## Status Types

- **Archived ([Quality])**
  - Used for episodes you own or have archived outside SickChill's show folder (e.g., on physical media or deleted after watching when `Default deleted episode status` is `Archived`).
  - Counts toward the downloaded episode count and progress bar.

- **Ignored**
  - Episode is not wanted and is excluded from completion statistics and progress bars.

- **Skipped**
  - Episode does not exist in the folder and will not be downloaded automatically unless changed to `Wanted`.
  - Counts as 0 toward downloaded count, but is included in the total episode count (except Specials).

- **Wanted**
  - Episode is missing and queued to be searched for and downloaded.
  - Included in the total episode count.

- **Snatched** _(also **Snatched (Proper)** and **Snatched (Best)**)_
  - A matching release has been found and sent to your download client (`Proper` for a PROPER/REPACK replacement, `Best` for a Preferred quality upgrade).
  - Included in the total episode count.

- **Failed**
  - The snatched release failed to download; marks the episode so SickChill can search for an alternative release.

- **Downloaded ([Quality])**
  - Episode has been downloaded and is present in your show folder.
  - Counts toward both the downloaded count and total episode count.
  - Episodes can be shaded differently depending on your [Quality Settings](Quality-Settings):
    - **Allowed (upgradeable):** Shaded when the downloaded quality is in your Custom **Allowed** list and SickChill is still looking for a **Preferred** quality.
    - **Final / Preferred:** Shaded green when the download matches a Preset quality, an **Allowed**-only Custom quality, or any **Preferred** quality.
