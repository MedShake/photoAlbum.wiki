# Procédure de publication

[English](Release-process) | **Français**

Cette procédure décrit l’automatisation présente dans le dépôt. Pour la v0.2.0, `main` est fonctionnellement préparée, mais `pyproject.toml` déclare encore `0.1.0` ; le changement de version doit faire partie du commit de publication.

## 1. Préparer le commit de publication

Modifiez l’unique source de version du projet dans `pyproject.toml` :

```toml
[project]
version = "0.2.0"
```

Après une installation éditable, actualisez les métadonnées du paquet :

```bash
python -m pip install -e .
```

N’ajoutez pas d’autre chaîne de version codée en dur. `importlib.metadata`, la boîte de dialogue À propos et le User-Agent HTTP lisent les métadonnées du paquet.

Relisez les README français et anglais comme points d’entrée concis, puis ce wiki comme documentation longue. Les notes de release doivent résumer les changements sans recopier des sections entières du wiki.

## 2. Vérifier l’arbre source

Depuis l’environnement du projet :

```bash
QT_QPA_PLATFORM=offscreen pytest -q
photo-album-cli templates
```

Effectuez aussi un contrôle rapide de l’interface avec un vrai projet : ouverture ou migration, actualisation des sources, contrôle du Plan et de l’Aperçu, puis création d’un PDF. Le comportement Synology demande une vérification séparée avec un NAS disponible.

Ne commitez et ne poussez l’état destiné à la release sur `main` qu’après ces contrôles.

## 3. Publier la GitHub Release

Créez une GitHub Release dont le tag reprend la version du projet précédée de `v` :

```text
pyproject.toml : 0.2.0
tag GitHub     : v0.2.0
version Debian : 0.2.0
```

Pour une préversion Python comme `0.2.0rc1`, le constructeur Debian produit `0.2.0~rc1`.

Le tag doit viser le commit voulu sur `main`. La publication lance `.github/workflows/release.yml` ; son job de validation refuse un tag différent de la version de `pyproject.toml`.

## 4. Builds automatisés

Le workflow utilise Python 3.12 et construit :

- un bundle Linux PyInstaller contenant `photo-album` et `photo-album-cli` ;
- un paquet Debian `amd64` ;
- un bundle Windows x86-64 PyInstaller ;
- un installateur Windows construit avec Inno Setup.

Les jobs vérifient que les deux exécutables démarrent au moins jusqu’à l’aide de la CLI et que les ressources attendues sont présentes. La suite de tests doit avoir été exécutée pendant la préparation : le workflow de release actuel ne lance pas pytest.

Pour une release publiée, le workflow joint le paquet Debian et l’installateur Windows versionnés, ainsi que leurs alias stables :

```text
photo-album_0.2.0_amd64.deb
PhotoAlbum-0.2.0-Windows-x64-Setup.exe
photo-album_latest_amd64.deb
PhotoAlbum-latest-Windows-x64-Setup.exe
```

Les bundles applicatifs Linux et Windows restent des artefacts du workflow ; dans l’état actuel, seul le paquet Debian et l’installateur Windows sont joints à la release.

## 5. Vérifications après publication

Une fois le workflow terminé :

1. vérifiez la réussite des jobs de validation, Linux, Windows et publication ;
2. vérifiez la présence des quatre assets attendus ;
3. vérifiez que les liens permanents des README résolvent les alias stables ;
4. installez et lancez les paquets Debian et Windows publiés ;
5. vérifiez la version affichée et créez un petit PDF.

Le workflow **Release builds** peut aussi être lancé manuellement. Un lancement manuel crée des artefacts de workflow, mais n’envoie aucun fichier vers une GitHub Release.
