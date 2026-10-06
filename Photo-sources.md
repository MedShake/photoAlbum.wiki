# Photo sources and metadata

**English** | [Français](Photo-sources-fr)

A project can contain several independent photo sources. The current source types are local folders and Synology Photos albums.

## Source lifecycle

Each source has its own active state, recursive option where applicable, metadata policy and stable identity. Two source entries may point to the same folder or server and still remain distinct.

- Disabling a source hides its photos from the rest of the application without deleting the source snapshot or editorial corrections.
- Re-enabling it restores those photos.
- Deleting a source removes that source and its project records after confirmation. Other sources are not changed.
- A completed refresh marks missing assets as absent instead of silently deleting their project history.
- Manual dates, GPS coordinates, places, captions and usage choices survive a refresh.

The application processes active sources sequentially. A failure in one source does not discard successful work from the others.

## Local folders

Local sources scan JPEG and PNG files. Recursive scanning is configured per source. Changing the folder path or recursive option does not modify the files.

When a file has not changed in size or modification time, the stored analysis is reused. Files that disappear from a completed scan are marked missing; a cancelled scan does not mark unvisited files as missing.

## Synology Photos

Choose **Add… → Synology Photos…**, enter the NAS address and Synology credentials, optionally provide a 2FA code, then select an album. The adapter uses Synology Photos WebAPI calls in read-only mode.

The password, 2FA code, session ID and token are kept only for the current connection and are not written to the project. The NAS address, API path, TLS verification choice, selected album, stable source ID and, when provided, username are stored.

Import creates a project snapshot and downloads thumbnails. Full-size originals are fetched only when needed, notably before PDF export. After reopening a project, cached thumbnails remain available, but synchronization or access to uncached originals requires reconnecting the source through **Modify…**.

Reconnecting the same NAS and album attaches a session without refreshing the snapshot. Use **Synchronize sources** to explicitly update remote contents.

Synology Photos uses a private API that may vary between DSM or Photos versions. Connection compatibility is therefore limited to the behavior implemented and tested in the current adapter.

## Metadata policy

Each source exposes choices for the effective date, GPS coordinates and location according to the candidates it provides:

- local folders normally prefer EXIF dates and GPS; filenames are a date fallback;
- remote sources normally prefer provider metadata;
- location can come from the provider, Nominatim reverse geocoding, or be disabled;
- manual values always take precedence over automatic policy choices.

Changing a policy recomputes effective values from stored candidates; it does not discard the alternatives or manual corrections.

When Nominatim is enabled, GPS coordinates are sent over the Internet to the configured OpenStreetMap Nominatim service to retrieve geographic information. No Nominatim request is made when the option is disabled. Results are cached in the project and nearby cached positions may be reused.

## Imported and editorial values

Source metadata and user choices are deliberately separate. An imported place or description remains available as a candidate. The location text and caption shown in the finished album are editorial values that can be corrected without modifying either the source asset or the imported candidate.

See [Advanced usage](Advanced-usage) for photo usage states and command-line maintenance.
