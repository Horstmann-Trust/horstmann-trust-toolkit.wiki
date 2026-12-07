# Installation

Grab the latest files from
[Releases](https://github.com/Horstmann-Trust/horstmann-trust-toolkit/releases).

## Windows — setup exe (recommended)

`HTToolkit-X.Y.Z-setup.exe` — Inno Setup installer. Per-user install
into `%LOCALAPPDATA%\Programs\Horstmann Trust Toolkit` — **no admin
rights needed**. Adds Start-menu shortcuts for all three apps and an
optional desktop icon.

## Windows — MSI

`HTToolkit-X.Y.Z.msi` — Windows Installer package, same per-user
layout. Useful for scripted installs:

```bat
msiexec /i HTToolkit-X.Y.Z.msi /qn
```

Upgrades are handled automatically (MajorUpgrade) — installing a newer
MSI removes the old one.

## macOS

Two files per architecture — `-silicon` for Apple Silicon (M1/M2/M3/…),
`-intel` for Intel Macs:

- **`HTToolkit-X.Y.Z-*.pkg`** — double-click installer, puts the three
  apps into `/Applications/Horstmann Trust Toolkit/` (system-wide,
  asks for admin).
- **`HTToolkit-X.Y.Z-*.dmg`** — open it and double-click
  **`Install.command`**: copies the apps into
  `~/Applications/Horstmann Trust Toolkit` (**no admin needed**) and
  clears the download-quarantine flag for you.

### Gatekeeper (unsigned builds)

Until the builds carry an Apple Developer ID signature, macOS will
refuse the first launch of a downloaded copy. Either run the
`Install.command` in the dmg, or:

1. Try to open the app — it will be refused.
2. **System Settings → Privacy & Security → "Open Anyway"** — then
   open the app again and confirm.

Terminal equivalent:

```bash
xattr -dr com.apple.quarantine "/path/to/StudbookQC.app"
```

(repeat for `PedigreeGen.app` and `HTToolkit.app` — or point it at the
whole `Horstmann Trust Toolkit` folder).

## SmartScreen / antivirus

The installers are unsigned, so Windows SmartScreen may warn — click
**More info → Run anyway**. An OV/EV code-signing certificate is the
permanent fix and on the roadmap; nothing is packed with UPX to reduce
false positives.

## Uninstall

- **Windows**: Settings → Apps → **Horstmann Trust Toolkit** →
  Uninstall (works for both installer formats).
- **macOS**: delete the `Horstmann Trust Toolkit` folder from
  `/Applications` (or `~/Applications` if you used `Install.command`).
