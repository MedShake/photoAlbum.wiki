# What changes in v0.2.0

**English** | [Français](Version-0.2.0-fr)

This page describes the future v0.2.0 from the current `main` branch at commit `14b3372`. It is not a statement that v0.2.0 has already been released: `pyproject.toml` still reports `0.1.0` and no v0.2.0 tag is part of this documentation snapshot.

## User-visible changes since v0.1.0

- A project can use several local or Synology Photos sources.
- Sources have independent activation, recursive scanning and metadata policies.
- Synology imports use explicit snapshots, cached thumbnails and on-demand originals.
- Dates, GPS and locations retain independent EXIF, filename and provider candidates; manual corrections stay authoritative.
- Photos can be used in the body, kept only for templates, or disabled.
- Places and imported captions are separated from editorial text.
- The Plan can override one photo page and insert, disable or edit body special pages using stable content anchors.
- MSB can select one-, two- or three-photo layouts automatically according to orientation and page geometry.
- The MSB geographic map template adds year filtering, three map projections and configurable markers.
- Simplex full-page photos and MSB dedication or blank pages can be inserted inside the album body.
- PDF content, resolution and metadata preferences are persisted per project; covers-only and body-only exports are available.
- The project has a persistent display name independent from its filename.

See [Photo sources](Photo-sources), [Advanced usage](Advanced-usage) and [Built-in templates](Templates) for current behavior.

## Project compatibility

Opening a v0.1.0 project upgrades its SQLite data to schema 5 in one transaction. Existing photo candidates, manual corrections, captions and locations are retained, and migrated photos initially use the normal body state. Album settings from the previous schema load with empty editorial pagination directives.

The upgrade is performed in place. Keep a backup of a v0.1.0 project if it must remain usable with the older application.

Remote sources add a project-adjacent cache directory for assets. This cache is derived data; the `.photoalbum` SQLite file remains the project record, while source originals remain external.

## Validation status

At the documented commit, the complete suite passes in the project environment:

```text
1206 passed
```

This validates automated behavior but does not replace platform packaging checks or a manual Synology connection test before release. The remaining release-specific work is listed in [Release process](Release-process).
