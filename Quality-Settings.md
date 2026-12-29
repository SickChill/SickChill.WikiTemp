---

[ [Quality Settings] ](#quality-settings) [ [Quality detection/determination] ](#quality-detectiondetermination) [ [Quality names to recognize the Quality of a file] ](#quality-names-to-recognize-the-quality-of-a-file) [ [Difference between Preset and Custom Qualities] ](#difference-between-preset-and-custom-qualities) [ [Preset Qualities] ](#preset-qualities) [ [Custom Qualities] ](#custom-qualities) [ [Example Custom Qualities] ](#example-custom-qualities) [ [Media Extensions] ](#media-extensions)

---

## Quality Settings

One of the most important settings is the quality setting for your shows. This tells SickChill which release qualities to search for on your NZB/Torrent providers and when to stop upgrading an episode. (For historical notes on the removal of the legacy *Archive on first match* option, see [Qualities-Changes](Qualities-Changes).)

## Quality detection/determination

When SickChill searches for episodes, it parses release titles (using SickChill's quality rules and GuessIt) to determine each release's quality from keywords such as resolution (`720p`, `1080p`, `2160p`/`4K`, `4320p`/`8K`), source (`HDTV`, `WEB-DL`, `WEBRip`, `BluRay`, `DVDRip`), and codec (`x264`, `h264`, `x265`/`HEVC`, etc.).

This quality detection also applies to existing/imported files on disk. If files are renamed without quality indicators, SickChill may classify them as `Unknown`.

## Quality names to recognize the Quality of a file

- **SDTV** — Standard-definition TV/WEB releases (`PDTV`, `HDTV`, `DSR`, `TVRip`, `SATRip`, `WEB-DL`, `WEBRip` without `720p`/`1080p`/`2160p`).
- **SD DVD** — Standard-definition disc rips (`DVDRip`, `BDRip`/`BRRip` without HD/UHD resolution).
- **720p HDTV** — `720p` + `HDTV`.
- **RawHD** — `720p` or `1080i` + `HDTV` + `MPEG-2` (or `1080i.HDTV` + `h264`).
- **1080p HDTV** — `1080p` + `HDTV`.
- **720p WEB-DL** — `720p` + `WEB-DL` / `WEBRip` / `iTunes`.
- **1080p WEB-DL** — `1080p` + `WEB-DL` / `WEBRip` / `iTunes`.
- **720p BluRay** — `720p` + `BluRay` / `HDDVD` / `BDRip` / `BRRip`.
- **1080p BluRay** — `1080p` + `BluRay` / `HDDVD` / `BDRip` / `BRRip`.
- **4K UHD TV** — `2160p` / `4K` + `HDTV` / `UHDTV`.
- **4K UHD WEB-DL** — `2160p` / `4K` + `WEB-DL` / `WEBRip`.
- **4K UHD BluRay** — `2160p` / `4K` + `BluRay` / `BDRip` / `BRRip`.
- **8K UHD TV** — `4320p` / `8K` + `HDTV` / `UHDTV`.
- **8K UHD WEB-DL** — `4320p` / `8K` + `WEB-DL` / `WEBRip`.
- **8K UHD BluRay** — `4320p` / `8K` + `BluRay` / `BDRip` / `BRRip`.

Note: All `RIP` qualities can have either `rip` or `mux` in the filename (e.g., `WEBRip` and `WEBMux`), and files must match one of the supported [Media Extensions](#media-extensions).

## Difference between Preset and Custom Qualities

There are two ways to configure quality for a show: [Preset Qualities](#preset-qualities) (ready-made sets where the first best matching release is final) or [Custom Qualities](#custom-qualities) (separate **Allowed** and **Preferred** lists for automatic quality upgrades).

## Preset Qualities

When using a Preset Quality, the first best matching release SickChill finds is downloaded and considered final (not upgraded further):

- **Any** — Matches any SD, HD, 4K UHD, or 8K UHD quality.
- **SD** — `SDTV` or `SD DVD`.
- **HD** — `720p HDTV`, `1080p HDTV`, `720p WEB-DL`, `1080p WEB-DL`, `720p BluRay`, or `1080p BluRay`.
- **HD720p** — `720p HDTV`, `720p WEB-DL`, or `720p BluRay`.
- **HD1080p** — `1080p HDTV`, `1080p WEB-DL`, or `1080p BluRay`.
- **UHD** — All 4K UHD and 8K UHD qualities (`TV`, `WEB-DL`, `BluRay`).
- **UHD-4K** — `4K UHD TV`, `4K UHD WEB-DL`, or `4K UHD BluRay`.
- **UHD-8K** — `8K UHD TV`, `8K UHD WEB-DL`, or `8K UHD BluRay`.
- **Custom** — Opens the **Allowed** and **Preferred** lists described below.

For older or niche shows that were never released in HD/UHD, choose `SD` or `Any` so SickChill can actually find matching releases.

## Custom Qualities

Selecting **Custom** gives you two lists:

- **Allowed** — Qualities SickChill will accept right away. If **Preferred** is empty, the first best match from **Allowed** is final. If **Preferred** has entries, SickChill will download an **Allowed** release and keep searching for better releases until it finds one in **Preferred**.
- **Preferred** — Target qualities that replace any **Allowed** quality (even if the Preferred quality is lower in the list). As soon as an episode matches any quality in **Preferred**, it is treated as final and will not be replaced again (except by a `PROPER`/`REPACK` if enabled).

*(Note: The legacy "Archive on First Match" checkbox was removed because Preferred qualities now stop automatically on the first Preferred match.)*

## Example Custom Qualities

_I only want WEB-DLs:_  
Choose **Custom**, select `720p WEB-DL` and `1080p WEB-DL` under **Allowed**, and leave **Preferred** empty.

_I want to watch right away in 720p, then upgrade once to any 1080p release:_  
1. Select **Custom**.
2. Under **Allowed**, choose `720p HDTV`, `720p WEB-DL`, and `720p BluRay`.
3. Under **Preferred**, choose `1080p HDTV`, `1080p WEB-DL`, and `1080p BluRay`.

SickChill may snatch a 720p release first so you can watch immediately, and then upgrade when any of your 1080p Preferred qualities is released.

_I want any available release now, and eventually a 4K UHD WEB-DL or BluRay:_  
1. Select **Custom**.
2. Under **Allowed**, select your fallback SD/HD qualities.
3. Under **Preferred**, select `4K UHD WEB-DL` and `4K UHD BluRay`.

## Media Extensions

`3gp`, `avi`, `divx`, `dvr-ms`, `f4v`, `flv`, `m2ts`, `m4v`, `mkv`, `mov`, `mp4`, `mpeg`, `mpg`, `ogm`, `ogv`, `rmvb`, `tp`, `ts`, `vob`, `webm`, `wmv`, `wtv`
