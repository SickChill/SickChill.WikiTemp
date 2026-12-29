## What are Scene exceptions?

Scene exceptions are alternative show names used by release groups ("the scene") when a release is named differently than on the indexer (TheTVDB).  
For example, a show may be listed as `Pawn Star$` on the indexer while releases are named `Pawn Stars`. Without a scene exception, SickChill may not match those releases.

To add a Scene exception manually:

1. Open the show and click **Edit**.
2. Go to the **Advanced** tab and find **Scene Exception**.
3. Enter the alternative scene name (you can add show-wide exceptions as well as season-specific scene exceptions) and click **Save Changes**.

On the next search, SickChill will include the new scene exception name.

SickChill also pulls community-maintained scene exception lists automatically. If you find a show that needs a scene exception, consider submitting a Pull Request to [SickChill.GitHub.io](https://github.com/SickChill/sickchill.github.io/blob/master/sb_tvdb_scene_exceptions/exceptions.txt) so other users benefit as well.

![name](images/name.png)

## What is Scene numbering?

Sometimes release groups use different season/episode numbers than an indexer such as TheTVDB. When that happens, SickChill supports **Scene Numbering** to map indexer numbers to scene numbers:

- **Manual:** On the show page, click **Select Columns**, enable **Scene** (or **Scene Absolute** for anime), and enter the scene number directly beside the episode.
- **Automatic:** SickChill pulls automatic scene numbering mappings from [thexem.info / thexem.de](http://thexem.de). Enable **Scene Numbering** under **Edit Show -> Format** (or when adding the show).

![number](images/number.png)
