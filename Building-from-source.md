# Building from source

Python 3.11+ (developed on 3.14), Windows.

```bash
git clone https://github.com/Horstmann-Trust/horstmann-trust-toolkit.git
cd horstmann-trust-toolkit
pip install -r requirements.txt

python -m ht_qc.app      # StudbookQC
python -m ht_gen.app     # PedigreeGen
```

## Tests

```bash
PYTHONIOENCODING=utf-8 python tests/test_regressions.py
pytest tests/
```

~280 assertions + 100 pytest cases covering parsers, QC rules, the
genetics engine, planning maths and guide/tour wiring.

## Installers

```bash
pip install -r requirements-dev.txt
python set_version.py X.Y.Z    # stamps VERSION + build_info.py
build_installer.bat            # → installer_output\HTToolkit-X.Y.Z-setup.exe
python tools/make_msi.py       # → installer_output\HTToolkit-X.Y.Z.msi
```

Needs Inno Setup 6 (`ISCC.exe` on PATH) for the exe and WiX
(`dotnet tool install --global wix`; `wix eula accept wix7` once)
for the msi.

## Layout

`ht_qc` QC app + parsers · `ht_gen` genetics/planning engine + Qt UI ·
`ht_prog` programme records · `ht_ai` briefing/anonymizer ·
`ht_launch` launcher · `tests/` · `tools/`

Please don't commit real studbook exports — they're licensed data.
Use `tools/make_demo_studbook.py` or the temp-file fixtures in tests.
