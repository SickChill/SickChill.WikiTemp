## What is Post Processing?

Post Processing is the set of actions SickChill runs after an episode finishes downloading—such as moving or linking the file into your library, renaming it, handling associated files/subtitles, and notifying media servers.

## Post Processing Explained

There are three ways to trigger Post Processing in SickChill:

1. **Auto Post-Processing:** Enable automatic post-processing under **Settings -> Post Processing** so SickChill periodically scans your `Post Processing Dir` for newly completed downloads. (You can also trigger an immediate scan via **Shows -> Force Auto Post-Processing**.)
2. **[Manual Post Processing](#manual-post-processing):** Trigger post-processing on demand for a specific folder.
3. **External script (e.g., NZBtoMedia):** Have your download client notify SickChill immediately when a download completes. This avoids periodic folder polling and is ideal for NAS devices so drives can spin down.

For full descriptions of each post-processing setting, see [Settings explained](Settings-explained#post-processing).

## Manual Post Processing

To manually post-process downloaded files, open **Shows -> Manual Post-Processing**:

![pp](images/postprocess.png)

- `Enter the folder containing the episode:`  
  Browse to or enter the folder to post-process (for example, `/path/to/downloads`).
- `Process Method to be used:`
  - `Copy` — Copies the file into your show folder, leaving the original in your download folder.
  - `Move` — Moves the file into your show folder (removes it from your download folder; avoid if you are still seeding a torrent).
  - `Hard Link` — Creates a hard link in your show folder while keeping the file in your download folder (ideal for seeding torrents on the same filesystem).
  - `Symbolic Link` — Creates a symlink in your show folder pointing to the file in your download folder (note: deleting the original breaks the link).
- `Force already Post Processed Dir/Files:`  
  Force re-processing of files/folders that SickChill has already processed.
- `Mark Dir/Files as priority download:`  
  Mark the processed release as a priority/replace download (overrides existing files even if quality is not higher).
- `Delete files and folders:`  
  Delete leftover source files and empty folders after manual post-processing completes.
- `Mark download as failed:`  
  Mark the download as failed so SickChill adds it to Failed Downloads and searches for an alternative release.

## Extra Scripts

Examples:

- Windows: `C:\path\to\pythonw.exe C:\path\to\script.py`
- Linux / macOS: `python3 /path/to/script.py`

Use single backslashes on Windows; SickChill/Python will handle escaping.  
Multiple scripts can be separated by `|`.  
Scripts run after SickChill completes its own post-processing.

Parameters passed to each script:

- `argv[0]`: File path to the script
- `argv[1]`: Final full path to the episode file
- `argv[2]`: Original full path of the episode file
- `argv[3]`: Show indexer ID
- `argv[4]`: Season number
- `argv[5]`: Episode number
- `argv[6]`: Episode Air Date
