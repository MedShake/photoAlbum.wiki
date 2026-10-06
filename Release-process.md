# Release process

**English** | [Français](Release-process-fr)

This procedure reflects the current repository automation. For v0.2.0, `main` is functionally prepared but `pyproject.toml` still declares `0.1.0`; the version bump is a required release commit.

## 1. Prepare the release commit

Update the single project version source in `pyproject.toml`:

```toml
[project]
version = "0.2.0"
```

After an editable install, refresh package metadata:

```bash
python -m pip install -e .
```

Do not add separate hard-coded application version strings. `importlib.metadata`, the About dialog and the HTTP user agent read package metadata.

Review the English and French README files as concise entry points, and review this wiki as the long-form documentation. Release notes should summarize changes rather than copy whole wiki sections.

## 2. Verify the source tree

From the project environment:

```bash
QT_QPA_PLATFORM=offscreen pytest -q
photo-album-cli templates
```

Also perform a short GUI check with a real project: open or migrate it, refresh sources, inspect Plan and Preview, and create a PDF. Synology behavior requires a separate check against an available NAS.

Commit and push the intended release state to `main` only after these checks.

## 3. Publish the GitHub Release

Create a GitHub Release whose tag is the project version prefixed by `v`:

```text
pyproject.toml : 0.2.0
GitHub tag     : v0.2.0
Debian version : 0.2.0
```

For a Python prerelease such as `0.2.0rc1`, the Debian builder converts it to `0.2.0~rc1`.

The release tag must target the intended commit on `main`. Publishing the release starts `.github/workflows/release.yml`; its validation job rejects a tag that does not match `pyproject.toml`.

## 4. Automated builds

The workflow uses Python 3.12 and builds:

- a Linux PyInstaller bundle containing `photo-album` and `photo-album-cli`;
- an `amd64` Debian package;
- a Windows x86-64 PyInstaller bundle;
- a Windows installer built with Inno Setup.

The jobs verify that both executables start at least far enough for CLI help and that packaged resources are present. The test suite must already have been run during release preparation; the current release workflow does not run pytest.

For a published release, the workflow attaches the versioned Debian package and Windows installer, plus stable aliases:

```text
photo-album_0.2.0_amd64.deb
PhotoAlbum-0.2.0-Windows-x64-Setup.exe
photo-album_latest_amd64.deb
PhotoAlbum-latest-Windows-x64-Setup.exe
```

The Linux and Windows application bundles are retained as workflow artifacts; only the Debian package and Windows installer are uploaded as release assets by the current publish job.

## 5. Post-publication checks

After the workflow finishes:

1. check that validation, Linux, Windows and publish jobs succeeded;
2. check all four expected release assets;
3. check that the permanent README download links resolve to the stable aliases;
4. install and launch the published Debian and Windows packages;
5. verify the displayed version and create a small PDF.

The **Release builds** workflow may also be run manually. A manual run creates workflow artifacts but does not upload files to a GitHub Release.
