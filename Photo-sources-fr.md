# Sources de photos et métadonnées

**Français** | [English](Photo-sources)

Un projet peut contenir plusieurs sources de photos indépendantes. Les types actuellement disponibles sont les dossiers locaux et les albums Synology Photos.

## Cycle de vie d’une source

Chaque source possède son état d’activation, son option de parcours récursif lorsqu’elle s’applique, sa politique de métadonnées et une identité stable. Deux entrées peuvent viser le même dossier ou le même serveur tout en restant distinctes.

- Désactiver une source masque ses photos dans le reste de l’application sans supprimer son instantané ni les corrections éditoriales.
- La réactiver restaure ces photos.
- Supprimer une source retire cette source et ses enregistrements du projet après confirmation. Les autres sources ne sont pas modifiées.
- Une actualisation terminée marque les fichiers disparus comme absents au lieu de supprimer silencieusement leur historique.
- Les dates, coordonnées GPS, lieux, légendes et choix d’utilisation manuels survivent à l’actualisation.

L’application traite les sources actives les unes après les autres. L’échec d’une source n’annule pas le travail réussi sur les autres.

## Dossiers locaux

Les sources locales analysent les fichiers JPEG et PNG. Le parcours des sous-dossiers se règle séparément pour chaque source. L’ajout d’un dossier et le changement du parcours récursif déclenchent une analyse. Après une modification du chemin, lancez **Analyser les sources**. Aucun de ces réglages ne modifie les fichiers.

Lorsque la taille et la date de modification d’un fichier n’ont pas changé, l’analyse enregistrée est réutilisée. Les fichiers disparus après une analyse complète sont marqués absents ; l’arrêt d’une analyse ne marque pas les fichiers non parcourus comme absents.

## Synology Photos

Choisissez **Ajouter… → Synology Photos…**, saisissez l’adresse du NAS et les identifiants Synology, ajoutez éventuellement un code 2FA, puis sélectionnez un album. L’adaptateur utilise les appels WebAPI de Synology Photos en lecture seule.

Le mot de passe, le code 2FA, l’identifiant de session et le jeton restent en mémoire pour la connexion courante et ne sont pas enregistrés dans le projet. L’adresse du NAS, le chemin de l’API, le choix de vérification TLS, l’album sélectionné, l’identité stable de la source et, s’il est fourni, le nom d’utilisateur sont conservés.

L’import crée un instantané dans le projet et télécharge les miniatures. Les originaux ne sont récupérés qu’au besoin, notamment avant l’export PDF. Après réouverture d’un projet, les miniatures en cache restent disponibles, mais une synchronisation ou l’accès à un original absent du cache demande de reconnecter la source avec **Modifier…**.

Reconnecter le même NAS et le même album attache une session sans actualiser l’instantané. Utilisez **Synchroniser les sources** pour mettre explicitement à jour le contenu distant.

Synology Photos repose sur une API privée qui peut varier selon les versions de DSM ou de Photos. La compatibilité de connexion se limite donc au comportement implémenté et testé par l’adaptateur actuel.

## Analyser ou synchroniser

**Analyser les sources** analyse les dossiers locaux et recalcule les métadonnées des instantanés distants déjà enregistrés. **Synchroniser les sources** actualise aussi la liste des photos distantes avant de recalculer leurs métadonnées.

L’annulation est prise en compte entre les étapes ; un import distant en cours ne s’interrompt pas au milieu de son instantané.

## Politique de métadonnées

Chaque source propose des choix pour la date, les coordonnées GPS et le lieu effectifs selon les candidats qu’elle fournit :

- les dossiers locaux préfèrent normalement les dates et coordonnées EXIF ; le nom de fichier sert de repli pour la date ;
- les sources distantes préfèrent normalement les métadonnées du fournisseur ;
- le lieu peut venir du fournisseur, du géocodage inverse Nominatim ou être désactivé ;
- les valeurs saisies manuellement ont toujours priorité sur les choix automatiques.

Changer une politique recalcule les valeurs effectives à partir des candidats enregistrés ; les autres candidats et les corrections manuelles ne sont pas supprimés.

Lorsque Nominatim est activé, les coordonnées GPS sont envoyées sur Internet au service OpenStreetMap Nominatim configuré afin d’obtenir des informations géographiques. L’option est activée par défaut pour les dossiers locaux et désactivée pour Synology. La désactiver empêche l’enrichissement automatique pendant l’analyse, mais **enregistrer ou restaurer des coordonnées GPS dans l’éditeur déclenche encore un géocodage**, indépendamment de cette option. Les résultats sont mis en cache dans le projet et une position voisine déjà résolue peut être réutilisée.

Les dates EXIF sont cherchées dans l’ordre `DateTimeOriginal`, `DateTimeDigitized`, puis `DateTime`. Les noms de fichiers reconnus peuvent fournir une date de repli ; la date de modification du fichier n’est pas une date de prise de vue.

La préférence de date utilise les autres candidats en repli : EXIF → fournisseur → nom de fichier ; fournisseur → EXIF → nom de fichier ; nom de fichier → EXIF → fournisseur. Le GPS peut aussi utiliser l’autre candidat disponible.

Dans l’éditeur d’une photo, vous pouvez corriger la date ou les coordonnées GPS, puis restaurer les valeurs automatiques. Le GPS accepte un point ou une virgule décimale, une latitude de −90 à 90 et une longitude de −180 à 180. Vider les deux champs supprime les coordonnées effectives.

## Utilisation d’une photo

Chaque photo présente et issue d’une source active possède l’un des trois états suivants :

- **Dans le corps de l’album** : la photo participe aux pages photo chronologiques et reste disponible pour les templates.
- **Hors corps, disponible aux modèles** : la photo est absente des pages photo ordinaires, mais reste sélectionnable par les templates travaillant sur l’ensemble de l’album, notamment les couvertures.
- **Désactivée** : la photo est exclue du corps et du jeu de photos fourni aux templates.

Cet état est indépendant de l’activation de la source et de l’état de fichier manquant. Il est conservé pendant les actualisations.

Pour corriger les textes de lieu et les légendes, voir [Utilisation](User-guide-fr). Pour les commandes de maintenance, voir [Fonctions avancées](Advanced-usage-fr).
