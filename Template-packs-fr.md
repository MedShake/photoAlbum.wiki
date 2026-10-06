# Créer des packs de templates

[English](Template-packs) | **Français**

Les packs de templates sont des paquets Python exécutables placés sous `src/photoalbum/templates/`. Il ne s’agit pas de templates HTML ou Jinja. L’ajout d’un pack à une application distribuée demande de reconstruire cette application.

## Structure minimale

```text
src/photoalbum/templates/my_pack/
    __init__.py
    manifest.json
    photo/
        __init__.py
        layout.py
        widget_renderer.py
        settings.py
    i18n/en.json          # facultatif
    i18n/fr.json          # facultatif
    docs/help.en.html     # facultatif
    docs/help.fr.html     # facultatif
    assets/               # facultatif, récursif
```

Le nom du dossier doit être identique à l’`id` du manifest. Les IDs de templates doivent être uniques dans tout le catalogue ; il est recommandé de les préfixer avec l’ID du pack.

## Manifest

La version actuelle du schéma de manifest est 1 :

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

Les types disponibles sont `photo_page`, `cover`, `special_page`, `body_special_page`, `day_divider`, `month_divider` et `year_divider`. Une couverture indique ses `cover_positions` : `front`, `inside_front`, `inside_back` et `back`.

Les `page_constraints` facultatives sont exprimées en millimètres physiques : `min_width_mm`, `max_width_mm`, `min_height_mm` et `max_height_mm`. Un pack ne limite pas les noms de formats ni les orientations.

Un pack peut aussi déclarer ses auteurs, une description, une documentation localisée, un `settings_editor` partagé, des modes automatiques de pages photo et des `default_templates`. Seul le pack par défaut de l’application, actuellement `msb`, doit fournir les huit rôles initiaux de l’album.

## API publique de l’hôte

Le code d’un pack doit importer les primitives de l’hôte depuis `photoalbum.template_engine.api`. Il ne doit pas dépendre des détails internes de la fenêtre principale ni des modules privés de composition lorsqu’un type existe dans la façade publique.

Chaque module cité par le manifest expose `register()` et enregistre une `PageTemplateExtension` pour tous les templates qu’il possède. Un template avec capacité photo doit également fournir un layout au moyen de `register_layouts(registry)`.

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

Dans la mesure du possible, conservez les imports Qt des éditeurs dans `register()` afin que la découverte du catalogue reste en lecture seule. Un module partagé par plusieurs IDs n’est appelé qu’une fois par passe et doit tous les enregistrer.

## Composition et rendu

Un layout photo implémente `compose(page, instance, page_numbers, *, page_width_mm, page_height_mm, reserved_caption_lines=None)` et renvoie une `PageComposition`. Des hooks facultatifs de mesure des légendes permettent de réserver un espace cohérent sur les doubles pages.

`PageRenderer.paint_template()` est l’unique chemin de dispatch pour les aperçus de réglages, l’aperçu de l’album, les couvertures et le PDF. Un renderer reçoit par arguments nommés les dimensions physiques, l’instance et ses réglages, les réglages du pack, les photos de la page et du projet, la composition, le traducteur et les caches. Acceptez `**kwargs` pour le contexte inutilisé.

Le rendu PDF ne dispose pas du service d’aperçu asynchrone. Chaque renderer doit donc posséder un chemin synchrone. Un aperçu coûteux peut fournir en plus un `TemplatePreviewBackend` ; l’hôte gère l’ordonnancement et le cache.

Les réglages compatibles JSON propres à une page vivent dans `PageInstance.settings`. Les réglages partagés vivent dans `AlbumStructureSettings.template_pack_settings[pack_id]`. Le pack possède leurs valeurs par défaut, leur validation, leur éditeur et leur signification.

## Traductions, aide et assets

Placez les traductions dans `i18n/<language>.json`. La recherche utilise la langue du pack, puis l’anglais du pack, le catalogue de l’application et enfin la clé. Un pack ne consulte pas le catalogue d’un autre pack.

Déclarez les chemins d’aide localisés dans le manifest. Une aide absente dans la langue courante retombe sur l’anglais. L’aide et les assets doivent rester dans le dossier du pack. Les règles de données du paquet incluent déjà les manifests, README, `docs/*`, `i18n/*.json`, captures et assets récursifs.

## Vérification

Testez au minimum la découverte du manifest, l’enregistrement, la validation et la persistance des réglages, la composition, l’aperçu, le PDF, les traductions, le repli de documentation et le packaging. `tests/fixtures/template_packs/testpack/` est l’exemple indépendant actuel pour le cycle de vie complet.

Cette commande inspecte le catalogue effectif :

```bash
photo-album-cli templates --format json
```
