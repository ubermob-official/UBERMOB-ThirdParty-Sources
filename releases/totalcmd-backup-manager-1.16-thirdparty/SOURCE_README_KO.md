# TotalCmd Backup Manager 1.16 - Third-Party Corresponding Sources

Release 태그: `totalcmd-backup-manager-1.16-thirdparty` · 저장소: `UBERMOB-ThirdParty-Sources` · 제작: UBERMOB (https://ubermob.com)

이 Release는 **TotalCmd Backup Manager 1.16**(공개용 Portable, 파일 버전 1.16.0.2)에 포함된 LGPL-3.0 라이브러리의
대응 소스 전체를 무료로 제공합니다. 대상은 Qt 6.10.1(Base·SVG·Image Formats·Translations)과
Qt for Python(PySide6·Shiboken6) 6.10.1입니다.

| 파일 | 구성 요소 | 크기(바이트) | SHA-256 |
|---|---|---|---|
| `qtbase-everywhere-src-6.10.1.tar.xz` | Qt Base 6.10.1 | 50,234,516 | `5A6226F7E23DB51FDC3223121EBA53F3F5447CF0CC4D6CB82A3A2DF7A65D265D` |
| `qtsvg-everywhere-src-6.10.1.tar.xz` | Qt SVG 6.10.1 | 2,613,980 | `C02F355A58F3BBCF404A628BF488B6AEB2D84A94C269AFDB86F6E529343AB01F` |
| `qtimageformats-everywhere-src-6.10.1.tar.xz` | Qt Image Formats 6.10.1 | 2,032,448 | `498EABDF2381DB96F808942B3E3C765F6360FE6C0E9961F0A45FF7A4C68D7A72` |
| `qttranslations-everywhere-src-6.10.1.tar.xz` | Qt Translations 6.10.1 | 1,626,252 | `8E49A2DF88A12C376A479AE7BD272A91CF57EBB4E7C0CF7341B3565DF99D2314` |
| `pyside-setup-everywhere-src-6.10.1.tar.xz` | Qt for Python (PySide6 / Shiboken6) 6.10.1 | 17,746,968 | `FD54F40853D61DFD845DBB40D4F89FBD63DF5ED341B3D9A2C77BB5C947A0A838` |

- 위 파일은 Qt 프로젝트의 공식 소스 아카이브를 바꾸지 않은 것입니다. 각각 Qt가 공개한 SHA-256과 일치합니다.
  UBERMOB은 Qt와 Qt for Python을 수정하지 않았습니다.
- 프로그램 패키지의 Qt·PySide6 바이너리는 PyPI 공식 휠(pyside6_essentials-6.10.1-cp39-abi3-win_amd64.whl, shiboken6-6.10.1-cp39-abi3-win_amd64.whl)의 파일 그대로입니다
  (`SOURCE_MANIFEST.json`).
- 라이선스 원문: `LGPL-3.0-only.txt`, `GPL-3.0-only.txt`(Qt 6.10.1 소스에서 복사). 각 아카이브 안의 `LICENSES/` 폴더에도
  원문이 있으며, Qt 안의 제3자 코드는 각자의 라이선스를 따릅니다.
- 프로그램에서 라이브러리를 바꾸는 방법과 실제 시험 결과: `QT_LIBRARY_REPLACEMENT.txt`.
- 이 저장소 전체에 하나의 라이선스가 적용되지 않습니다. 각 아카이브는 그 안에 적힌 라이선스를 따릅니다.
- TotalCmd Backup Manager 자체 프로그램 코드는 공개하지 않으며 이 Release에 들어 있지 않습니다.
- 내려받은 파일은 `SHA256SUMS.txt`로 확인하세요. 예(PowerShell): `Get-FileHash .\qtbase-everywhere-src-6.10.1.tar.xz -Algorithm SHA256`
- 문의: https://ubermob.com 또는 support@ubermob.com
