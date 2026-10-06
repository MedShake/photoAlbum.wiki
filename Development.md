# Development

**English** | [Français](Development-fr)

## Environment

Photo Album requires Python 3.11 or later. A typical editable setup is:

```bash
git clone https://github.com/MedShake/photoAlbum.git
cd photoAlbum
python3 -m venv .venv
. .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e '.[dev]'
```

On Windows, activate with `.venv\Scripts\activate`. Runtime dependencies are Pillow, pypdf and PySide6. Development dependencies are pytest and pytest-cov.

Run the GUI with `photo-album` or `pa`, and inspect the CLI with `photo-album-cli --help`.

## Tests

Run the complete suite from the repository root:

```bash
pytest -q
```

On a headless Linux system:

```bash
QT_QPA_PLATFORM=offscreen pytest -q
```

The current `main` reference at commit `14b3372` passes 1,206 tests in the project virtual environment. Tests cover data migration, sources, metadata policy, geocoding, planning, pagination, templates, previews, PDF rendering, translations and packaging lifecycle.

When changing behavior, add tests at the owning boundary. In particular, a template change should normally exercise discovery, settings validation, composition and rendering rather than only its widget.

## Code organization

Source code is under `src/photoalbum/`, tests under `tests/`, distribution scripts under `packaging/`, and release automation under `.github/workflows/release.yml`. See [Architecture](Architecture) before changing dependencies between these areas.

Application translations currently live in `photoalbum/i18n/translator.py`. Pack translations live with their pack. Keep user-visible English and French entries synchronized.

## Packaging checks

Install packaging tools with:

```bash
python -m pip install -e '.[packaging]'
```

The release workflow uses Python 3.12 and PyInstaller to build Linux and Windows bundles. The Debian builder wraps the Linux bundle; the Windows builder invokes Inno Setup. These scripts are release tooling, not a substitute for running the test suite.

## Working rules

- Do not mutate original photo files. Project corrections belong in SQLite.
- Keep provider-specific network behavior inside `photoalbum.sources`.
- Use stable photo identities rather than paths for cross-source state.
- Keep album settings serializable and migrate their schema explicitly.
- Keep page geometry physical and template compatibility centralized.
- Use `photoalbum.template_engine.api` for pack-facing host contracts.
- Verify Preview and PDF together because they share composition and rendering paths.

See [Creating template packs](Template-packs) for extension-specific contracts and [Release process](Release-process) for publication.
