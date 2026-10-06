# Sources de photos et métadonnées

[English](Photo-sources) | **Français**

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

Les sources locales analysent les fichiers JPEG et PNG. Le parcours des sous-dossiers se règle séparément pour chaque source. Changer le chemin ou cette option ne modifie aucun fichier.

Lorsque la taille et la date de modification d’un fichier n’ont pas changé, l’analyse enregistrée est réutilisée. Les fichiers disparus après une analyse complète sont marqués absents ; l’arrêt d’une analyse ne marque pas les fichiers non parcourus comme absents.

## Synology Photos

Choisissez **Ajouter… → Synology Photos…**, saisissez l’adresse du NAS et les identifiants Synology, ajoutez éventuellement un code 2FA, puis sélectionnez un album. L’adaptateur utilise les appels WebAPI de Synology Photos en lecture seule.

Le mot de passe, le code 2FA, l’identifiant de session et le jeton restent en mémoire pour la connexion courante et ne sont pas enregistrés dans le projet. L’adresse du NAS, le chemin de l’API, le choix de vérification TLS, l’album sélectionné, l’identité stable de la source et, s’il est fourni, le nom d’utilisateur sont conservés.

L’import crée un instantané dans le projet et télécharge les miniatures. Les originaux ne sont récupérés qu’au besoin, notamment avant l’export PDF. Après réouverture d’un projet, les miniatures en cache restent disponibles, mais une synchronisation ou l’accès à un original absent du cache demande de reconnecter la source avec **Modifier…**.

Reconnecter le même NAS et le même album attache une session sans actualiser l’instantané. Utilisez **Synchroniser les sources** pour mettre explicitement à jour le contenu distant.

Synology Photos repose sur une API privée qui peut varier selon les versions de DSM ou de Photos. La compatibilité de connexion se limite donc au comportement implémenté et testé par l’adaptateur actuel.

## Politique de métadonnées

Chaque source propose des choix pour la date, les coordonnées GPS et le lieu effectifs selon les candidats qu’elle fournit :

- les dossiers locaux préfèrent normalement les dates et coordonnées EXIF ; le nom de fichier sert de repli pour la date ;
- les sources distantes préfèrent normalement les métadonnées du fournisseur ;
- le lieu peut venir du fournisseur, du géocodage inverse Nominatim ou être désactivé ;
- les valeurs saisies manuellement ont toujours priorité sur les choix automatiques.

Changer une politique recalcule les valeurs effectives à partir des candidats enregistrés ; les autres candidats et les corrections manuelles ne sont pas supprimés.

Lorsque Nominatim est activé, les coordonnées GPS sont envoyées sur Internet au service OpenStreetMap Nominatim configuré afin d’obtenir des informations géographiques. Aucune requête Nominatim n’est envoyée si l’option est désactivée. Les résultats sont mis en cache dans le projet et une position voisine déjà résolue peut être réutilisée.

## Valeurs importées et valeurs éditoriales

Les métadonnées de la source et les choix de l’utilisateur sont volontairement séparés. Un lieu ou une description importés restent disponibles comme candidats. Le texte de lieu et la légende visibles dans l’album final sont des valeurs éditoriales qui peuvent être corrigées sans modifier la source ni le candidat importé.

Voir [Fonctions avancées](Advanced-usage-fr) pour les états d’utilisation des photos et la maintenance en ligne de commande.
