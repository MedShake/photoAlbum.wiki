# Évolutions de la v0.2.0

[English](Version-0.2.0) | **Français**

Cette page décrit la future v0.2.0 à partir de la branche `main` actuelle au commit `14b3372`. Elle ne signifie pas que la v0.2.0 est déjà publiée : `pyproject.toml` indique encore `0.1.0` et aucun tag v0.2.0 ne fait partie de cet instantané documentaire.

## Changements visibles depuis la v0.1.0

- Un projet peut utiliser plusieurs sources locales ou Synology Photos.
- Chaque source possède sa propre activation, son parcours récursif et sa politique de métadonnées.
- Les imports Synology reposent sur des instantanés explicites, des miniatures en cache et des originaux récupérés à la demande.
- Les dates, coordonnées GPS et lieux conservent des candidats EXIF, nom de fichier et fournisseur indépendants ; les corrections manuelles restent prioritaires.
- Une photo peut être utilisée dans le corps, réservée aux templates ou désactivée.
- Les lieux et légendes importés sont séparés des textes éditoriaux.
- Le Plan peut remplacer une page photo et insérer, désactiver ou modifier des pages spéciales dans le corps au moyen d’ancrages stables.
- MSB peut choisir automatiquement des pages à une, deux ou trois photos selon l’orientation et la géométrie.
- Le template MSB de carte géographique ajoute le filtrage par année, trois projections et des points réglables.
- La photo pleine page Simplex et les pages MSB de dédicace ou blanches peuvent être insérées dans le corps.
- Le contenu, la résolution et les métadonnées PDF sont enregistrés par projet ; les exports limités aux couvertures ou au corps sont disponibles.
- Le projet possède un nom affiché persistant, indépendant du nom de fichier.

Voir [Sources de photos](Photo-sources-fr), [Fonctions avancées](Advanced-usage-fr) et [Templates intégrés](Templates-fr) pour le comportement actuel.

## Compatibilité des projets

L’ouverture d’un projet v0.1.0 migre ses données SQLite vers le schéma 5 en une transaction. Les candidats de photos, corrections manuelles, légendes et lieux existants sont conservés, et les photos migrées utilisent initialement l’état normal du corps. Les anciens réglages d’album sont chargés avec des directives de pagination éditoriale vides.

La migration est effectuée en place. Conservez une sauvegarde d’un projet v0.1.0 s’il doit rester utilisable avec l’ancienne application.

Les sources distantes ajoutent un dossier de cache d’assets à côté du projet. Ce cache contient des données dérivées ; le fichier SQLite `.photoalbum` reste l’enregistrement du projet et les originaux restent externes.

## État de la validation

Au commit documenté, la suite complète passe dans l’environnement du projet :

```text
1206 passed
```

Cette validation automatisée ne remplace pas les contrôles des paquets sur chaque plateforme ni un essai manuel de connexion Synology avant publication. Le travail propre à la release est détaillé dans [Procédure de publication](Release-process-fr).
