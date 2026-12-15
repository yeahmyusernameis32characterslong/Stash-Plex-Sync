# Plex Sync for Stash

<sub><i>Disclaimer: This is a Codex-led development project.</i></sub>

Plex Sync is a lightweight Stash plugin for transferring metadata and artwork from Stash to a selected Plex library.

The plugin is designed around simplicity, with Stash remaining the authoritative source of metadata. Synchronisation is performed manually from within Stash, without scheduled tasks or background services. Existing media is matched using file paths, and only missing or changed metadata is updated.

## Features

- **Metadata synchronisation:** Titles, descriptions, release dates, studios, performers and directors.
- **Artwork:** Scene posters, backgrounds and optional performer portraits.
- **Studio collections:** Create and maintain Plex Collections using Stash studios and their logos.
- **Categories:** Transfer Stash tags based on a configurable minimum scene count.
- **Media matching:** Path-based matching with support for multiple media folder mappings.
- **Age certification:** Preserve, clear or apply country-specific content ratings.
- **Authentication:** Multiple connection methods with optional encrypted credential storage.
- **Validation and reporting:** Test configurations, preview media matches and review synchronisation results.

All changes are made through the Plex API without directly modifying the Plex database or creating NFO files.

## Requirements

- Stash and Plex Media Server.
- Python 3.10 or newer.
- FFmpeg.
- A Plex library configured with:
  - **Scanner:** Plex Video Files
  - **Agent:** Plex Personal Media

Supporting tools are bundled for Windows and Linux x86-64, with configuration options for other supported environments.

## Download and installation

**Current version: 0.2.0.2 (Development Release)**

### Install through Stash (Recommended)

In Stash, navigate to **Settings → Plugins → Add Source** and enter the following:

- **Name:** Plex Sync
- **Local path:** `plex-sync`
- **Source URL:** `https://raw.githubusercontent.com/yeahmyusernameis32characterslong/Stash-Plex-Sync/main/index.yml`

Refresh **Available Plugins** and install **Plex Sync**.

### Manual installation

[Download Plex Sync 0.2.0.2](https://github.com/yeahmyusernameis32characterslong/Stash-Plex-Sync/releases/download/v0.2.0.2/PlexSync-0.2.0.2.zip) | [All releases](https://github.com/yeahmyusernameis32characterslong/Stash-Plex-Sync/releases)

Installation and configuration instructions are included in the release package.

## Known limitations

Plex Web may not display Cast & Crew, even when performer metadata is present and accessible through native Plex applications.

## Development

Plex Sync is currently under active development. Feedback, feature suggestions and bug reports are welcome through GitHub Issues.
