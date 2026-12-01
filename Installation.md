# Installation

Grab the latest files from
[Releases](https://github.com/Horstmann-Trust/horstmann-trust-toolkit/releases).

## Setup exe (recommended)

`HTToolkit-X.Y.Z-setup.exe` — Inno Setup installer. Per-user install
into `%LOCALAPPDATA%\Programs\Horstmann Trust Toolkit` — **no admin
rights needed**. Adds Start-menu shortcuts for all three apps and an
optional desktop icon.

## MSI

`HTToolkit-X.Y.Z.msi` — Windows Installer package, same per-user
layout. Useful for scripted installs:

```bat
msiexec /i HTToolkit-X.Y.Z.msi /qn
```

Upgrades are handled automatically (MajorUpgrade) — installing a newer
MSI removes the old one.

## SmartScreen / antivirus

The installers are unsigned, so Windows SmartScreen may warn — click
**More info → Run anyway**. An OV/EV code-signing certificate is the
permanent fix and on the roadmap; nothing is packed with UPX to reduce
false positives.

## Uninstall

Settings → Apps → **Horstmann Trust Toolkit** → Uninstall (works for
both installer formats).
