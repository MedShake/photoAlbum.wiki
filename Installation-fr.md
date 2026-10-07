# Installation

**Français** | [English](Installation)

Les formats de distribution sont un paquet Debian pour Linux 64 bits et un installateur Windows 64 bits. Photo Album peut aussi être exécuté depuis les sources avec Python 3.11 ou plus récent.

## Paquet Debian

Téléchargez le paquet de la v0.3.0, `photo-album_latest_amd64.deb`, depuis la [page des téléchargements GitHub](https://github.com/MedShake/photoAlbum/releases), puis installez-le avec votre gestionnaire de paquets habituel ou avec :

```bash
sudo apt install ./photo-album_latest_amd64.deb
```

Le paquet installe l’application graphique et les commandes suivantes :

```text
photo-album
pa
photo-album-cli
```

Le paquet cible actuellement l’architecture `amd64`.

## Installateur Windows

Téléchargez l’installateur de la v0.3.0, `PhotoAlbum-latest-Windows-x64-Setup.exe`, depuis la [page des téléchargements GitHub](https://github.com/MedShake/photoAlbum/releases), puis exécutez-le. L’installateur est disponible en français et en anglais, installe l’application pour Windows 64 bits et peut créer un raccourci sur le bureau. La version actuelle de l’installateur demande les droits administrateur.

## Exécution depuis les sources

L’application demande Python 3.11 ou plus récent. Depuis un clone du [dépôt](https://github.com/MedShake/photoAlbum) sur `main` :

```bash
python3 -m venv .venv
. .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e .
photo-album
```

Sous Windows, créez l’environnement avec `py -3 -m venv .venv`, puis activez-le dans PowerShell avec `.\.venv\Scripts\Activate.ps1` avant d’exécuter les mêmes commandes `pip`.

Utilisez `photo-album --language fr` ou `photo-album --language en` pour imposer la langue de l’interface. Sans cette option, le français est choisi pour une locale système française ; l’anglais sert de langue de repli pour toutes les autres locales. Le chemin d’un projet `.photoalbum` peut être fourni en dernier argument.

Pour les dépendances de contribution et les commandes de test, voir [Développement](Development-fr).
