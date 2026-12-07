# Building from source

Python 3.11+ (developed on 3.14). Windows and macOS.

```bash
git clone https://github.com/Horstmann-Trust/horstmann-trust-toolkit.git
cd horstmann-trust-toolkit
pip install -r requirements.txt

python main.py            # StudbookQC
python genetics_main.py   # PedigreeGen
python toolkit_main.py    # the launcher hub
```

Each entry point also accepts a file path:
`python main.py sample_exports/demo.zims`.

## Tests

```bash
PYTHONIOENCODING=utf-8 python tests/test_regressions.py
pytest tests/
```

~280 assertions + 100 pytest cases covering parsers, QC rules, the
genetics engine, planning maths and guide/tour wiring. On Windows the
`PYTHONIOENCODING=utf-8` prefix is required or Unicode output crashes
on cp1252; on macOS/Linux the default UTF-8 locale is fine.

## Windows installer

```bat
pip install -r requirements-dev.txt
python set_version.py X.Y.Z    :: stamps VERSION + build_info.py
build_installer.bat            :: → installer_output\HTToolkit-X.Y.Z-setup.exe
python tools\make_msi.py       :: → installer_output\HTToolkit-X.Y.Z.msi
```

Needs Inno Setup 6 (`ISCC.exe` on PATH) for the exe and WiX
(`dotnet tool install --global wix`; `wix eula accept wix7` once)
for the msi.

## macOS installer

Must run on a Mac — PyInstaller can't cross-build:

```bash
pip install -r requirements-dev.txt
python set_version.py X.Y.Z   # stamps VERSION + build_info.py
./build_mac.sh                 # → installer_output/HTToolkit-X.Y.Z.pkg + .dmg
```

Three `.app` bundles → a `pkgbuild` installer (installs to
`/Applications/Horstmann Trust Toolkit/`) + a drag-install `.dmg`
with an `Install.command` (no-admin `~/Applications` install).
`SIGN_APP` / `SIGN_PKG` env vars select Developer ID signing
identities; the script header has the notarisation commands.

### CI

`.github/workflows/build-mac.yml` builds Intel (`macos-13`) and
Apple Silicon (`macos-latest`) on every `v*` tag → GitHub Release, or
manually from the Actions tab → downloadable artifacts. Once the
`APPLE_*` secrets listed in the workflow header are configured it
signs and notarises automatically.

## Layout

`ht_qc` QC app + parsers · `ht_gen` genetics/planning engine + Qt UI ·
`ht_prog` programme records · `ht_ai` briefing/anonymizer ·
`ht_launch` launcher · `tests/` · `tools/`

`tools/make_wiki_shots.py` regenerates the wiki's screenshots from the
demo book: `python tools/make_wiki_shots.py <outdir>` (native Qt
platform, windows parked off-screen — the `offscreen` platform can't
render text on Windows).

Please don't commit real studbook exports — they're licensed data.
Use `tools/make_demo_studbook.py` or the temp-file fixtures in tests.
