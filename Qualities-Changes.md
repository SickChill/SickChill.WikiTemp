#### Qualities handling

**Archive on first match** was removed from SickChill to eliminate confusion with the separate **Archived** [Episode Status](Episode-Status) and to simplify quality upgrades (including support for 4K UHD and 8K UHD qualities).

- **Archived Status** is an episode status for episodes you know you own (for example, on disc or removed from disk) where SickChill does not have a local file at the show location.
- **Allowed / Preferred Qualities** control how SickChill downloads and upgrades episodes.

#### How Allowed and Preferred work

- If you have qualities set in **Preferred**, any episode matching a quality in **Preferred** is treated as final ("best" match) and will not be replaced with another quality.
- If you **only** have qualities in **Allowed** (or use a Preset quality other than Custom), SickChill stops on the first match and will not replace it.
- If you have qualities in **both** lists, SickChill accepts a quality in **Allowed** and continues looking for upgrades until it downloads a quality in **Preferred**.

See [Quality Settings](Quality-Settings) for full details and examples.
