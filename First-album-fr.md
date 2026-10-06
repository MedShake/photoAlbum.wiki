# Créer son premier album

[English](First-album) | **Français**

Photo Album enregistre son travail dans un projet `.photoalbum`. Le projet contient la configuration des sources, les métadonnées extraites, les corrections éditoriales, les réglages de l’album et les préférences PDF. Les fichiers image originaux ne sont pas modifiés.

## 1. Créer un projet

Choisissez **Fichier → Nouveau projet**, sélectionnez un fichier `.photoalbum`, puis saisissez le nom du projet. Ce nom affiché peut ensuite être modifié sans renommer le fichier.

## 2. Ajouter et analyser des photos

Dans **Photos**, choisissez **Ajouter… → Dossier local…**. Activez les sous-dossiers si nécessaire, puis lancez **Analyser les sources**. L’analyse locale accepte les fichiers JPEG et PNG (`.jpg`, `.jpeg`, `.png`).

Pour chaque photo, l’application lit les dimensions, l’orientation EXIF, la date de prise de vue et les coordonnées GPS lorsqu’elles existent. Une date peut aussi être extraite d’un nom de fichier non ambigu comme `2025-06-15_14-30-45.jpg` ou `20250615_143045.jpg`.

Les photos sans date exploitable sont signalées et ne participent pas à la composition chronologique tant qu’une date n’est pas définie. Les actions du tableau permettent de saisir ou restaurer une date, modifier ou restaurer les coordonnées GPS, ouvrir l’image ou changer son utilisation.

## 3. Vérifier les lieux et les légendes

Dans **Lieux et légendes**, vérifiez le texte de lieu issu de la source ou du géocodage inverse. Sélectionnez les composants géographiques à afficher dans l’album, saisissez un lieu personnalisé si nécessaire, puis ajoutez une légende éditoriale.

Utilisez `Ctrl`+clic pour sélectionner plusieurs entrées compatibles et modifier leur lieu en une seule opération. Les descriptions importées depuis une source restent des propositions : elles ne sont pas rendues comme légendes éditoriales tant que vous ne les adoptez pas.

## 4. Configurer l’album

Dans **Paramètres album**, choisissez :

- le format A4, A5, US Letter ou un format personnalisé ;
- l’orientation portrait ou paysage pour les formats nommés ;
- les templates des quatre pages de couverture ;
- les séparateurs facultatifs de jour, mois et année, ainsi que leur placement ;
- le mode par défaut des pages photo ;
- les pages spéciales placées avant ou après le corps de l’album ;
- la numérotation et l’éventuelle contrainte d’un nombre de pages multiple de quatre.

Le mode MSB proposé par défaut choisit automatiquement des pages à une, deux ou trois photos selon l’orientation des images et la géométrie de la page.

## 5. Contrôler le plan

Le **Plan** présente les couvertures, pages du corps, séparateurs, pages spéciales et pages blanches techniques dans leur ordre physique. Il signale aussi les emplacements photo inutilisés, les légendes trop longues, les templates incompatibles et la contrainte de nombre de pages.

Les messages d’optimisation sont indicatifs : ils précisent combien de photos peuvent encore être ajoutées avant une limite de période sans créer une page supplémentaire.

## 6. Prévisualiser et exporter

Utilisez **Aperçu** pour contrôler les mêmes compositions que celles envoyées au moteur PDF. Ouvrez ensuite **PDF**, choisissez le fichier de sortie, le contenu exporté, la résolution et les métadonnées, puis sélectionnez **Générer le PDF**.

L’interface propose 96, 150, 300 et 600 DPI. Elle peut exporter l’album complet, uniquement les quatre pages de couverture ou uniquement le corps. Ces préférences PDF sont enregistrées dans le projet ; le chemin du fichier de sortie ne l’est pas.

Pour les sources multiples, Synology Photos, la pagination personnalisée et la ligne de commande, consultez [Sources de photos et métadonnées](Photo-sources-fr) et [Fonctions avancées](Advanced-usage-fr).
