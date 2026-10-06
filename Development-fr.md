# Développement

[English](Development) | **Français**

## Environnement

Photo Album demande Python 3.11 ou plus récent. Une installation éditable typique se prépare ainsi :

```bash
git clone https://github.com/MedShake/photoAlbum.git
cd photoAlbum
python3 -m venv .venv
. .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e '.[dev]'
```

Sous Windows, activez l’environnement avec `.venv\Scripts\activate`. Les dépendances d’exécution sont Pillow, pypdf et PySide6. Les dépendances de développement sont pytest et pytest-cov.

Lancez l’interface avec `photo-album` ou `pa`, et consultez la CLI avec `photo-album-cli --help`.

## Tests

Depuis la racine du dépôt, exécutez la suite complète :

```bash
pytest -q
```

Sur un système Linux sans affichage :

```bash
QT_QPA_PLATFORM=offscreen pytest -q
```

La référence `main` actuelle au commit `14b3372` passe 1 206 tests dans l’environnement virtuel du projet. Ils couvrent notamment les migrations, les sources, les politiques de métadonnées, le géocodage, le plan, la pagination, les templates, les aperçus, le rendu PDF, les traductions et le cycle de packaging.

Lors d’un changement de comportement, ajoutez les tests à la frontière qui le possède. Un changement de template doit notamment vérifier la découverte, la validation des réglages, la composition et le rendu, pas seulement son widget.

## Organisation du code

Les sources sont dans `src/photoalbum/`, les tests dans `tests/`, les scripts de distribution dans `packaging/` et l’automatisation de publication dans `.github/workflows/release.yml`. Consultez [Architecture](Architecture-fr) avant de modifier les dépendances entre ces zones.

Les traductions de l’application vivent actuellement dans `photoalbum/i18n/translator.py`. Celles des packs restent dans chaque pack. Maintenez ensemble les entrées françaises et anglaises visibles par l’utilisateur.

## Vérifications de packaging

Installez les outils de packaging avec :

```bash
python -m pip install -e '.[packaging]'
```

Le workflow de release utilise Python 3.12 et PyInstaller pour produire les bundles Linux et Windows. Le constructeur Debian enveloppe le bundle Linux ; le constructeur Windows appelle Inno Setup. Ces scripts sont des outils de publication et ne remplacent pas l’exécution des tests.

## Règles de travail

- Ne jamais modifier les fichiers photo originaux. Les corrections du projet appartiennent à SQLite.
- Conserver le réseau propre à un fournisseur dans `photoalbum.sources`.
- Utiliser les identités stables plutôt que les chemins pour l’état partagé entre sources.
- Garder les réglages d’album sérialisables et migrer explicitement leur schéma.
- Conserver une géométrie physique et une compatibilité centralisée des templates.
- Utiliser `photoalbum.template_engine.api` pour les contrats entre packs et hôte.
- Vérifier ensemble l’Aperçu et le PDF, car ils partagent les chemins de composition et de rendu.

Voir [Créer des packs de templates](Template-packs-fr) pour les contrats d’extension et [Procédure de publication](Release-process-fr) pour la publication.
