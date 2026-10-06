# Creating template packs

**English** | [Français](Template-packs-fr)

Template packs are executable Python packages under `src/photoalbum/templates/`. They are not HTML or Jinja templates. Adding a pack to a distributed application requires rebuilding that application.

## Minimum structure

```text
src/photoalbum/templates/my_pack/
    __init__.py
    manifest.json
    photo/
        __init__.py
        layout.py
        widget_renderer.py
        settings.py
    i18n/en.json          # optional
    i18n/fr.json          # optional
    docs/help.en.html     # optional
    docs/help.fr.html     # optional
    assets/               # optional, recursive
```

The directory name must equal the manifest `id`. Template IDs must be globally unique; prefixing them with the pack ID is recommended.

## Manifest

The current manifest schema is version 1:

```json
{
  "schema_version": 1,
  "id": "my_pack",
  "name": "My pack",
  "version": "1.0",
  "templates": [{
    "id": "my-pack-photo",
    "name": "One photo",
    "module": "photoalbum.templates.my_pack.photo",
    "kinds": ["photo_page"],
    "photo_capacity": 1
  }]
}
```

Supported kinds are `photo_page`, `cover`, `special_page`, `body_special_page`, `day_divider`, `month_divider` and `year_divider`. A cover entry lists supported `cover_positions`: `front`, `inside_front`, `inside_back` and `back`.

Optional `page_constraints` use physical millimetres: `min_width_mm`, `max_width_mm`, `min_height_mm` and `max_height_mm`. Packs do not whitelist named paper formats or orientations.

A pack may also declare authors, a description, localized documentation, a shared `settings_editor`, automatic photo-page modes and `default_templates`. Only the application’s default pack, currently `msb`, must provide all eight default album roles.

## Public host API

Pack code should import host primitives from `photoalbum.template_engine.api`. Do not depend on GUI window internals or on private composition modules when the public façade provides the type.

Each manifest module exposes `register()` and registers a `PageTemplateExtension` for every template it owns. A template with photo capacity must also expose a layout through `register_layouts(registry)`.

```python
from photoalbum.template_engine.api import (
    PageTemplateExtension,
    register_template_extension,
)


def register():
    from .settings import PhotoSettingsWidget
    from .widget_renderer import PhotoRenderer

    register_template_extension(PageTemplateExtension(
        template_id="my-pack-photo",
        widget_renderer=PhotoRenderer(),
        settings_editor_type=PhotoSettingsWidget,
        settings_defaults=lambda: {"density": 17},
        validate_settings=validate,
        photo_scope="page",
    ))
```

Keep Qt settings-editor imports inside `register()` when practical so catalogue discovery remains read-only. A module shared by several template IDs is called once per registration pass and must register all of them.

## Composition and rendering

A photo layout implements `compose(page, instance, page_numbers, *, page_width_mm, page_height_mm, reserved_caption_lines=None)` and returns a `PageComposition`. Optional caption measurement hooks let facing pages reserve a consistent amount of caption space.

`PageRenderer.paint_template()` is the single dispatch path for settings previews, album preview, covers and PDF. A widget renderer receives named context including physical dimensions, page instance, page settings, pack settings, page photos, project photos, composition, translation and caches. Accept `**kwargs` for unused context.

PDF rendering has no asynchronous preview service. Every renderer must therefore have a synchronous path. Expensive previews may additionally expose a `TemplatePreviewBackend`; the host owns scheduling and cache management.

Per-page JSON-compatible settings live in `PageInstance.settings`. Shared pack settings live in `AlbumStructureSettings.template_pack_settings[pack_id]`. The pack owns their defaults, validation, editor and meaning.

## Translation, help and assets

Place translations in `i18n/<language>.json`. Lookup falls back from the selected pack language to pack English, then the application catalogue, then the key. Packs do not read another pack’s catalogue.

Declare localized help paths in the manifest. Missing localized help falls back to English. Help and assets must remain inside the pack directory. Package data rules already include manifests, README files, `docs/*`, `i18n/*.json`, screenshots and recursive assets.

## Verification

At minimum, test manifest discovery, registration, settings validation and persistence, layout composition, preview, PDF rendering, translations, documentation fallback and packaging. `tests/fixtures/template_packs/testpack/` is the current independent lifecycle example.

Use this command to inspect the effective catalogue:

```bash
photo-album-cli templates --format json
```
