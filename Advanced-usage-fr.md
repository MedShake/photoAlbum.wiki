# Fonctions avancées

[English](Advanced-usage) | **Français**

## Utilisation d’une photo

Chaque photo présente et issue d’une source active possède l’un des trois états suivants :

- **Dans le corps de l’album** : la photo participe aux pages photo chronologiques et reste disponible pour les templates.
- **Hors corps, disponible aux modèles** : la photo est absente des pages photo ordinaires, mais reste sélectionnable par les templates travaillant sur l’ensemble de l’album, notamment les couvertures.
- **Désactivée** : la photo est exclue du corps et du jeu de photos fourni aux templates.

Cet état est indépendant de l’activation de la source et de l’état de fichier manquant. Il est conservé pendant les actualisations.

## Modifier la pagination depuis le Plan

Le Plan permet d’ajouter des exceptions éditoriales sans enregistrer de numéros de page fragiles.

L’action **Modifier…** d’une page photo permet de choisir la photo qui commencera la page et le template appliqué à cette seule page. Les pages suivantes reprennent le choix par défaut de l’album jusqu’à une autre exception.

L’action **Ajouter une page spéciale après…** insère une page spéciale active après une photo ou un séparateur d’année, de mois ou de jour. Les choix intégrés sont la dédicace MSB, la page blanche MSB et la photo pleine page Simplex. Une insertion peut être modifiée, désactivée, réactivée ou supprimée.

Ces directives sont ancrées sur l’identité stable d’une photo ou sur une limite chronologique. Elles survivent donc aux changements de numéros provoqués par les autres réglages. Un ancrage devient dormant lorsque sa source ou sa photo est inactive, absente, désactivée ou hors du corps ; la directive reste enregistrée. Une page insérée incompatible est omise avec un avertissement. Une exception de page photo incompatible conserve sa coupure de page mais utilise le template par défaut jusqu’à sa correction.

## Géométrie et compatibilité des pages

Les formats nommés sont A4, A5 et US Letter, en portrait ou en paysage. Un format personnalisé accepte une largeur et une hauteur de 50 à 2000 mm avec deux décimales ; ces dimensions sont déjà physiques et le sélecteur d’orientation est donc ignoré.

Les templates sont filtrés selon leurs contraintes physiques. Une page spéciale enregistrée qui devient incompatible reste dans le projet, mais elle est exclue du Plan, de l’Aperçu et du PDF jusqu’au retour à une géométrie compatible.

Le placement d’un séparateur peut suivre le flux naturel, imposer une page droite, ou imposer une page droite avec une page gauche blanche. L’option multiple de quatre produit un diagnostic d’impression ; un export PDF partiel peut encore demander confirmation si le nombre de pages sélectionné ne respecte pas cette contrainte.

## Variantes d’export PDF

L’interface peut exporter :

- l’album complet, avec les quatre pages de couverture ;
- uniquement les quatre pages de couverture ;
- uniquement le corps intérieur de l’album.

Les résolutions disponibles sont 96, 150, 300 et 600 DPI. Le titre, l’auteur, le sujet et les mots-clés sont enregistrés dans les métadonnées du PDF. Le contenu choisi, la résolution et les métadonnées sont conservés par projet.

## Ligne de commande

`photo-album-cli` travaille sur les mêmes projets `.photoalbum` et ne modifie pas les images sources. Utilisez `photo-album-cli <commande> --help` pour la liste complète des arguments.

```text
templates          lister les templates et leur compatibilité
scan               analyser un dossier local dans un projet
set-date           définir une date de prise de vue manuelle
set-location       définir ou masquer le texte de lieu éditorial
set-gps            définir les coordonnées GPS du projet et résoudre le lieu
refresh-location   forcer le géocodage inverse de coordonnées existantes
pdf                rendre en PDF un projet déjà configuré
```

Exemples :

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
  --dpi 300 --language fr
```

La commande CLI `pdf` accepte 150, 300 ou 600 DPI et exporte l’album complet. Elle demande des réglages d’album déjà enregistrés et au moins une photo effective. Le géocodage CLI utilise Nominatim ; `scan --geocode` exige un User-Agent explicite. Si plusieurs sources locales configurées utilisent le même dossier, fournissez `scan --source-id ID` pour désigner l’occurrence.
