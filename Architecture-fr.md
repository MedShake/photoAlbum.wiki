# Architecture

[English](Architecture) | **Français**

Cette page décrit les frontières d’implémentation de la branche `main` actuelle. Le parcours utilisateur est documenté séparément dans [Créer son premier album](First-album-fr).

## Couches principales

| Paquet | Responsabilité |
| --- | --- |
| `photoalbum.models` | Identité des photos, candidats de métadonnées, valeurs effectives et état d’utilisation. |
| `photoalbum.database` | Schéma SQLite du projet, migrations et repositories. |
| `photoalbum.sources` | Protocole des fournisseurs, adaptateurs local et Synology, configuration, politique de métadonnées, import et cache d’assets. |
| `photoalbum.metadata` et `photoalbum.scanner` | Lecture des images, dates dans les noms de fichiers et analyse locale par phases. |
| `photoalbum.geocoding` | Client Nominatim, limitation de débit, cache, sélection des candidats et construction des textes de lieu. |
| `photoalbum.album` | Réglages persistés, validation, plan chronologique, pagination, composition et diagnostics. |
| `photoalbum.template_engine` | Découverte des packs, API publique, enregistrement des extensions, traductions et contrats d’aperçu. |
| `photoalbum.templates` | Packs intégrés MSB et Simplex. |
| `photoalbum.rendering` et `photoalbum.export` | Peinture commune des pages, cache d’images, géométrie physique et écriture PDF. |
| `photoalbum.app` | Orchestration au niveau du projet utilisée par l’interface et les workers. |
| `photoalbum.gui` | Application Qt, widgets du parcours, éditeurs et workers d’arrière-plan. |
| `photoalbum.i18n` | Textes français/anglais de l’application et formatage des dates. |

## Persistance d’un projet

Un fichier `.photoalbum` est une base SQLite. Le schéma courant est en version 5. Il conserve la configuration ordonnée des sources, les photos et leurs candidats de métadonnées indépendants, les valeurs manuelles et éditoriales, les résultats de géocodage, les réglages de l’album, le nom du projet et les préférences PDF.

La matérialisation distante utilise un cache voisin nommé `.<fichier-projet>.cache/assets/`. Ses clés dérivent de l’identité stable `source_id + asset_id` et de la révision fournie. Une miniature occupe d’abord le chemin canonique ; la récupération de l’original met cette entrée à niveau et ajoute un marqueur d’original.

Les mots de passe et jetons de session ne font pas partie de la configuration persistante. Les sessions des fournisseurs vivent en mémoire dans `ProjectService` et sont fermées avec le projet.

## Modèle de données d’une photo

`Photo.identity` est stable indépendamment de la matérialisation et combine l’identité de la source et celle de l’asset. Un chemin local est une représentation utilisable par le renderer, pas l’identité principale.

Le modèle sépare quatre types de données :

1. les candidats fournis par EXIF, les noms de fichiers ou les fournisseurs ;
2. la date, le GPS et le lieu effectifs choisis par la politique de source ;
3. les corrections manuelles, toujours prioritaires ;
4. le texte de lieu, la légende et l’utilisation éditoriale.

Cette séparation permet à la synchronisation d’actualiser les données du fournisseur sans écraser les décisions de l’utilisateur.

## Traitement des sources

Les fournisseurs implémentent le protocole `PhotoSource` : lister les collections et assets, récupérer les miniatures et les originaux. Ils ne dépendent ni de l’interface, ni de la composition, ni du rendu.

L’analyse locale extrait d’abord les métadonnées, puis enrichit éventuellement les positions GPS admissibles avec Nominatim. L’import distant écrit un instantané explicite et matérialise les miniatures. Les opérations utilisent des repositories propres au projet et valident la configuration de la source avec les données importées.

L’activation d’une source, la présence d’un asset et l’utilisation d’une photo sont trois filtres distincts. `ProjectService` expose l’ensemble actif, le jeu fourni à l’album et aux templates, puis le jeu réservé au corps afin que les appelants ne reproduisent pas ces règles.

## Construction de l’album

`AlbumStructureSettings` possède les dimensions, les instances de couverture, les règles de séparateurs, la sélection par défaut des pages photo, les pages spéciales avant et après le corps, les directives internes, la numérotation, les contraintes d’impression et les réglages des packs.

La construction suit une séquence déterministe :

1. valider les réglages et les instances de templates ;
2. résoudre les dimensions physiques et exclure les pages facultatives actuellement incompatibles ;
3. construire un plan sémantique chronologique à partir des photos du corps ;
4. appliquer les exceptions de pages photo et les insertions ancrées ;
5. paginer et attribuer les côtés physiques, y compris les pages blanches techniques et éditoriales ;
6. composer la géométrie appartenant aux templates ;
7. calculer les diagnostics de légendes et d’impression.

Les couvertures sont rendues séparément de la pagination intérieure et ajoutent quatre pages à un export complet. `AlbumBuildResult` est partagé par le Plan, l’Aperçu et le PDF afin que ces vues consomment la même séquence effective.

## Templates et rendu

Les manifests sont découverts sans importer les modules exécutables. L’enregistrement active ensuite comme un ensemble les extensions, catalogues de traduction et métadonnées de réglages. Les registres de layouts restent propres aux compositeurs.

L’hôte possède les dimensions, les rôles de pages, la pagination, l’ordonnancement des aperçus et la cible `QPainter` finale. Les packs possèdent leurs réglages, leur composition et leur peinture. `PageRenderer.paint_template()` constitue le chemin de dispatch commun à l’aperçu interactif et au PDF.

## Interface et travaux d’arrière-plan

`MainWindow` possède le projet ouvert et coordonne les onglets. Les widgets possèdent leurs contrôles et émettent les intentions par signaux Qt. `ScanController` et des workers dédiés exécutent hors du thread graphique les analyses, synchronisations, actualisations de métadonnées, géocodages et exports PDF.

Les lieux et légendes sont enregistrés immédiatement. La reconstruction de l’album est différée pendant leur édition, puis effectuée à la sortie de l’onglet ou avant un export. Une modification des réglages d’album reconstruit le résultat partagé et actualise les vues dépendantes.

Les workers ouvrent des connexions de base adaptées à leur thread. L’interface conserve les workers jusqu’à la fin de leur thread ; les fournisseurs ne restent attachés au service de projet que pour la session courante.

Pour l’implémentation et les tests, voir [Développement](Development-fr). Pour la frontière d’extension, voir [Créer des packs de templates](Template-packs-fr).
