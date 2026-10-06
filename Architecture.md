# Architecture

**English** | [Français](Architecture-fr)

This page describes the implementation boundaries of the current `main` branch. User workflows are documented separately in [Create your first album](First-album).

## Main layers

| Package | Responsibility |
| --- | --- |
| `photoalbum.models` | Photo identity, metadata candidates, effective values and usage state. |
| `photoalbum.database` | SQLite project schema, migrations and repositories. |
| `photoalbum.sources` | Provider protocol, local and Synology adapters, source configuration, metadata policy, import and asset cache. |
| `photoalbum.metadata` and `photoalbum.scanner` | Image inspection, filename dates and phased local analysis. |
| `photoalbum.geocoding` | Nominatim client, rate limiting, cache, candidate selection and location caption construction. |
| `photoalbum.album` | Persisted album settings, validation, chronological plan, pagination, composition and diagnostics. |
| `photoalbum.template_engine` | Pack discovery, public authoring API, extension registration, translation routing and preview contracts. |
| `photoalbum.templates` | Built-in MSB and Simplex packs. |
| `photoalbum.rendering` and `photoalbum.export` | Shared page painting, image cache, physical geometry and PDF writing. |
| `photoalbum.app` | Project-level orchestration used by GUI and workers. |
| `photoalbum.gui` | Qt application, workflow widgets, editors and background workers. |
| `photoalbum.i18n` | English/French application strings and date formatting. |

## Project persistence

A `.photoalbum` file is an SQLite database. The current database schema is version 5. It stores ordered source configuration, photos and independent metadata candidates, manual and editorial values, geocoding results, album settings, project name and PDF preferences.

Remote materialization uses a sibling cache named `.<project-file>.cache/assets/`. Its keys derive from stable `source_id + asset_id` identity and provider revision. A thumbnail initially occupies the canonical cache path; fetching the original upgrades that entry and records an original marker.

Credentials and session tokens are not part of persistent source configuration. Provider sessions live in `ProjectService` memory and are closed with the project.

## Photo data model

`Photo.identity` is stable across materialization and combines source and asset identity. A local path is a renderer-ready representation, not the primary identity.

The model keeps four kinds of data distinct:

1. candidates supplied by EXIF, filenames or providers;
2. the current effective date, GPS and location selected by source policy;
3. manual corrections, which have priority;
4. editorial place text, caption and album usage.

This separation lets synchronization refresh provider data without overwriting user decisions.

## Source processing

Providers implement the `PhotoSource` protocol: list collections and assets, fetch thumbnails and fetch originals. They do not depend on GUI, album composition or rendering.

Local analysis first extracts metadata, then optionally enriches eligible GPS positions with Nominatim. Remote import writes an explicit snapshot and materializes thumbnails. Operations use project-scoped repositories and commit source configuration with imported data.

Source activation, asset presence and photo usage are separate filters. `ProjectService` exposes the active set, the album/template pool and the body-only set so callers do not reproduce filtering rules.

## Album construction

`AlbumStructureSettings` owns physical page settings, cover instances, divider rules, the default photo-page selection, front/back special pages, body directives, page numbering, print constraints and pack settings.

Album construction is a deterministic sequence:

1. validate settings and template instances;
2. resolve physical page dimensions and exclude currently incompatible optional pages;
3. build a chronological semantic plan from body photos;
4. apply stable photo-page overrides and body insertions;
5. paginate and assign physical sides, including technical and editorial blanks;
6. compose template-owned page geometry;
7. compute caption and print diagnostics.

Covers are rendered separately from interior pagination and add four pages to a complete export. `AlbumBuildResult` is shared by Plan, Preview and PDF so these views consume the same effective page sequence.

## Templates and rendering

Pack manifests are discovered without importing executable modules. Registration then activates executable extensions, pack catalogues and settings metadata as one selected set. Layout registries are local to composers.

The host owns page dimensions, page roles, pagination, preview scheduling and the final `QPainter` target. Packs own template-specific settings, composition and painting. `PageRenderer.paint_template()` is the common dispatch path for interactive previews and PDF output.

## GUI and background work

`MainWindow` owns the open project and coordinates the workflow tabs. Widgets own their controls and emit user intent through Qt signals. `ScanController` and dedicated workers run scans, source synchronization, metadata refresh, geocoding and PDF export outside the GUI thread.

Places and captions are persisted immediately. Album rebuilding is deferred while editing that tab, then flushed when leaving it or before export. Album-setting changes rebuild the shared result and refresh dependent views.

Workers open database connections suitable for their thread. The GUI retains workers until their threads finish; providers remain attached to the project service only for the current session.

For implementation and tests, see [Development](Development). For the extension boundary, see [Creating template packs](Template-packs).
