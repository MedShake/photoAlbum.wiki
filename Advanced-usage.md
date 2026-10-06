# Advanced usage

**English** | [Français](Advanced-usage-fr)

## Photo usage

Every active, present photo has one of three usage states:

- **In the album body**: the photo participates in chronological photo pages and is available to templates.
- **Outside the body, available to templates**: the photo is omitted from ordinary photo pages but remains selectable by album-wide templates such as covers.
- **Disabled**: the photo is excluded from both the body and template photo pool.

This state is independent from source activation and missing-file status, and is preserved during source refreshes.

## Editing pagination in the Plan

The Plan can add editorial exceptions without storing fragile page numbers.

**Modify…** on a photo page lets you choose the photo that starts the page and select a template for that single page. Later pages return to the album default until another override is encountered.

**Add a special page after…** inserts an enabled body special page after a photo or a year, month or day divider. Built-in choices are the MSB dedication, the MSB blank page and the Simplex full-page photo. Insertions can be edited, disabled, re-enabled or deleted.

These directives are anchored to stable photo identities or chronological boundaries. They therefore survive page-number changes caused by other settings. An anchor becomes dormant when its source or photo is inactive, missing, disabled, or outside the body; the saved directive is retained. An incompatible inserted page is omitted with a warning. An incompatible photo-page override keeps its page boundary but uses the default template until corrected.

## Page geometry and compatibility

Named formats are A4, A5 and US Letter in portrait or landscape. Custom width and height can be set from 50 to 2000 mm with two decimals; custom dimensions are already physical, so the orientation selector is ignored.

Templates are filtered by their physical constraints. A saved special page that becomes incompatible is kept in the project but excluded from the Plan, Preview and PDF until the geometry becomes compatible again.

Divider placement can follow the natural flow, force a right-hand page, or force a right-hand page with a blank facing page. The multiple-of-four option reports a print diagnostic; partial PDF exports can still trigger a confirmation when their selected page count does not meet it.

## PDF variants

The GUI can export:

- the complete album, including four cover pages;
- the four covers only;
- the interior album body only.

Available resolutions are 96, 150, 300 and 600 DPI. Title, author, subject and keywords are written as PDF metadata. Content choice, resolution and metadata are saved per project.

## Command line

`photo-album-cli` operates on the same `.photoalbum` projects and does not modify source images. Run `photo-album-cli <command> --help` for complete arguments.

```text
templates          list discovered templates and compatibility
scan               scan a local folder into a project
set-date           set a manual capture date
set-location       set or hide the editorial location text
set-gps            set project GPS coordinates and resolve the location
refresh-location   force reverse geocoding for existing coordinates
pdf                render a saved project to PDF
```

Useful examples:

```bash
photo-album-cli templates --format json
photo-album-cli scan ./photos --project album.photoalbum --recursive
photo-album-cli scan ./photos --project album.photoalbum --geocode \
  --user-agent "Photo Album user@example.org"
photo-album-cli set-date ./photos/image.jpg "2025-07-14 18:30:00" \
  --project album.photoalbum
photo-album-cli set-location ./photos/image.jpg --text "Paris, France" \
  --project album.photoalbum
photo-album-cli pdf --project album.photoalbum --output album.pdf \
  --dpi 300 --language en
```

The CLI `pdf` command accepts 150, 300 or 600 DPI and exports the complete album. It requires saved album settings and at least one effective photo. CLI geocoding uses Nominatim; `scan --geocode` requires an explicit user agent. If several configured local sources use the same directory, pass `scan --source-id ID` to identify the occurrence.
