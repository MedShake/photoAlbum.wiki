# Templates intégrés

**Français** | [English](Templates)

Les templates définissent le contenu et le rendu des pages. Un projet peut mélanger les templates des deux packs intégrés. L’application ne propose que ceux qui acceptent le rôle demandé, la position de couverture et les dimensions physiques courantes.

Utilisez **Aide → Documentation des templates…** pour lire la documentation fournie avec chaque pack installé.

## MSB

MSB est le pack par défaut et fournit la configuration initiale complète d’un album.

| Template | Rôles disponibles | Comportement principal |
| --- | --- | --- |
| Pêle-mêle annuel | Toute couverture ; page spéciale | Construit un pêle-mêle à partir de toutes les photos datées disponibles, avec titre facultatif automatique ou Markdown et plusieurs propositions. |
| Nuage géographique | Toute couverture ; page spéciale | Place les noms de villes géographiquement et adapte leur taille au nombre de photos. Il peut utiliser la palette mensuelle MSB ou des couleurs propres à la page. |
| Carte géographique | Toute couverture ; page spéciale | Place les photos géolocalisées sur une carte, avec filtrage facultatif par année et projection Web Mercator, Equal Earth ou Robinson. Les points peuvent suivre les couleurs des mois ou une couleur unique ; leur taille, leur opacité et la légende mensuelle sont réglables. |
| Calendrier annuel | Toute couverture ; page spéciale ; séparateur d’année | Affiche le calendrier d’une année et les numéros de pages correspondants. Dimensions minimales : 180 × 180 mm. |
| Séparateur d’année simple | Séparateur d’année | Affiche l’année avec une typographie réglable. |
| Séparateur de mois avec liste des villes | Séparateur de mois | Affiche le mois et les villes représentées pendant la période. Dimensions minimales : 130 × 145 mm. |
| Séparateur de mois simple | Séparateur de mois | Affiche le mois ou le mois et l’année. Le mode automatique tient compte du séparateur d’année réellement présent. |
| Séparateur de jour simple | Séparateur de jour | Affiche une date localisée. Le mode automatique tient compte des séparateurs de mois et d’année réellement présents. |
| Une, deux, trois ou quatre photos | Page photo | Dispositions à capacité fixe avec légendes réglables. |
| Dédicace | 2e, 3e ou 4e de couverture ; page spéciale ; page spéciale du corps | Affiche un texte Markdown avec réglages de typographie et de cadre. |
| Page blanche | 2e, 3e ou 4e de couverture ; page spéciale ; page spéciale du corps | Produit une page volontairement vide. |

MSB fournit aussi deux modes automatiques de pages photo : l’un choisit entre une et deux photos, et le mode proposé par défaut choisit entre une, deux et trois. La sélection utilise l’orientation des photos et la géométrie de la page. Le mode 1/2 associe deux photos paysage sur une page portrait, ou deux photos portrait sur une page paysage. Le mode 1/2/3 privilégie le motif paysage–portrait–portrait sur une page portrait et portrait–paysage–paysage sur une page paysage ; sinon, il applique la règle 1/2. Les photos carrées ou d’orientation inconnue restent seules. L’ordre chronologique est conservé. La disposition fixe à quatre photos reste disponible manuellement.

Les légendes des pages photo peuvent contenir la légende éditoriale, la date et l’heure de prise de vue et le lieu. Chaque composant peut être affiché, masqué et réordonné. MSB réserve au maximum trois lignes par photo ; le Plan signale les débordements.

Le thème MSB du projet contient une police par défaut partagée et une couleur par mois. Les templates compatibles peuvent en hériter tout en conservant des surcharges locales.

## Simplex

Simplex fournit actuellement un seul template **Photo pleine page**. Il est disponible aux quatre positions de couverture, comme page spéciale ordinaire et comme page spéciale dans le corps.

L’image peut venir d’une photo du projet ou d’un fichier externe. Elle remplit la page sans marge en conservant son rapport d’aspect ; l’excédent est rogné symétriquement. Le projet conserve une référence vers le fichier externe : déplacer ou supprimer ce fichier le rend indisponible.

Le titre facultatif peut être automatique ou écrit en Markdown. Le texte automatique décrit la période des photos datées : un mois et une année, une année ou une plage d’années. Sa position, sa police, sa taille et sa couleur sont réglables. Choisir une photo dans ce template ne change pas son état d’utilisation ; utilisez l’état « hors corps, disponible aux modèles » si elle ne doit pas figurer aussi dans les pages photo.

Pour la structure et les contrats d’un pack, voir [Créer des packs de templates](Template-packs-fr).
