# TotalCmd Backup Manager 1.16 - Third-Party Corresponding Sources

Release tag: `totalcmd-backup-manager-1.16-thirdparty` · Repository: `UBERMOB-ThirdParty-Sources` · Publisher: UBERMOB (https://ubermob.com)

This release provides, free of charge, the complete corresponding source code of the LGPL-3.0 libraries
included in **TotalCmd Backup Manager 1.16** (public Portable package, file version 1.16.0.2):
Qt 6.10.1 (Base, SVG, Image Formats, Translations) and Qt for Python (PySide6 / Shiboken6) 6.10.1.

| Archive | Component | Size (bytes) | SHA-256 |
|---|---|---|---|
| `qtbase-everywhere-src-6.10.1.tar.xz` | Qt Base 6.10.1 | 50,234,516 | `5A6226F7E23DB51FDC3223121EBA53F3F5447CF0CC4D6CB82A3A2DF7A65D265D` |
| `qtsvg-everywhere-src-6.10.1.tar.xz` | Qt SVG 6.10.1 | 2,613,980 | `C02F355A58F3BBCF404A628BF488B6AEB2D84A94C269AFDB86F6E529343AB01F` |
| `qtimageformats-everywhere-src-6.10.1.tar.xz` | Qt Image Formats 6.10.1 | 2,032,448 | `498EABDF2381DB96F808942B3E3C765F6360FE6C0E9961F0A45FF7A4C68D7A72` |
| `qttranslations-everywhere-src-6.10.1.tar.xz` | Qt Translations 6.10.1 | 1,626,252 | `8E49A2DF88A12C376A479AE7BD272A91CF57EBB4E7C0CF7341B3565DF99D2314` |
| `pyside-setup-everywhere-src-6.10.1.tar.xz` | Qt for Python (PySide6 / Shiboken6) 6.10.1 | 17,746,968 | `FD54F40853D61DFD845DBB40D4F89FBD63DF5ED341B3D9A2C77BB5C947A0A838` |

- The archives are the unmodified official source archives of the Qt Project; each matched the SHA-256 value published
  by Qt. UBERMOB did not modify Qt or Qt for Python.
- The Qt and Qt for Python binaries in the program package are the unmodified files of the official PyPI wheels
  pyside6_essentials-6.10.1-cp39-abi3-win_amd64.whl, shiboken6-6.10.1-cp39-abi3-win_amd64.whl (see `SOURCE_MANIFEST.json`).
- License texts: `LGPL-3.0-only.txt`, `GPL-3.0-only.txt` (copied from the Qt 6.10.1 sources). Each archive also contains
  its own `LICENSES/` folder; third-party code inside Qt is under its own licenses.
- How to replace the libraries in the program and the tests performed: `QT_LIBRARY_REPLACEMENT.txt`.
- This repository is not under a single license. Each archive keeps the licenses stated in it.
- TotalCmd Backup Manager's own program code is not published and is not part of this release.
- Verify downloads with `SHA256SUMS.txt`, for example in PowerShell:
  `Get-FileHash .\qtbase-everywhere-src-6.10.1.tar.xz -Algorithm SHA256`
- Contact: https://ubermob.com or support@ubermob.com
