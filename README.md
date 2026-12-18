# qTrustVault ME

M.2 2230 E-key HSM (Hardware Security Module) — `IM20001-MRC04-3`

ICTK 제품 문서 / Product documentation / 製品ドキュメント

## 데이터 시트 / Datasheet / データシート

| 언어 / Language | 문서 (PDF) | 개정 / Revision | 상태 / Status |
| --- | --- | --- | --- |
| 한국어 | [qtrust-vault-me-datasheet-kr_v1.1.pdf](datasheet/qtrust-vault-me-datasheet-kr_v1.1.pdf) | 1.1 (2026-11-25) | Release |
| English | [qtrust-vault-me-datasheet-en_v1.1.pdf](datasheet/qtrust-vault-me-datasheet-en_v1.1.pdf) | 1.1 (2026-11-25) | Release |
| 日本語 | [qtrust-vault-me-datasheet-jp_v1.1.pdf](datasheet/qtrust-vault-me-datasheet-jp_v1.1.pdf) | 1.1 (2026-11-25) | Release |

적용 하드웨어 HW 3.1 · 응용 펌웨어 1.2.1 기준 / Hardware HW 3.1, application firmware 1.2.1 / 対象ハードウェア HW 3.1、アプリケーションファームウェア 1.2.1

> 사양은 제품 개선을 위해 예고 없이 변경될 수 있습니다.
> Specifications are subject to change without notice for product improvement.
> 仕様は製品改良のため予告なく変更されることがあります。

## PKCS#11 레퍼런스 가이드 / PKCS#11 Reference Guide / PKCS#11 リファレンスガイド

| 언어 / Language | 문서 (PDF) | 개정 / Revision | 상태 / Status |
| --- | --- | --- | --- |
| 한국어 | [qtrust-vault-me-pkcs11-reference-guide-kr_v1.5.pdf](reference-guide/qtrust-vault-me-pkcs11-reference-guide-kr_v1.5.pdf) | 1.5 (2026-12-18) | Release |
| English | [qtrust-vault-me-pkcs11-reference-guide-en_v1.5.pdf](reference-guide/qtrust-vault-me-pkcs11-reference-guide-en_v1.5.pdf) | 1.5 (2026-12-18) | Release |
| 日本語 | [qtrust-vault-me-pkcs11-reference-guide-jp_v1.5.pdf](reference-guide/qtrust-vault-me-pkcs11-reference-guide-jp_v1.5.pdf) | 1.5 (2026-12-18) | Release |

## 라이브러리 / Library / ライブラリ

애플리케이션에 연결해 쓰는 PKCS#11 v2.40 라이브러리입니다. 헤더와 서드파티 고지가 함께 들어 있습니다.
The PKCS#11 v2.40 library you link your own application against. The headers and the third-party notices come with it.
アプリケーションから利用する PKCS#11 v2.40 ライブラリです。ヘッダとサードパーティ通知が同梱されています。

| 대상 / Platform | 파일 / File | 버전 / Version |
| --- | --- | --- |
| Windows x64 | `qtrust-vault-me-pkcs11-win-x64_v1.6.zip` | 1.6 |
| Windows x86 | `qtrust-vault-me-pkcs11-win-x86_v1.6.zip` | 1.6 |
| Linux x86_64 | `qtrustvault-linux-1.0.tar.gz` | 1.5 — `CKA_LABEL` 검색 미포함 / no `CKA_LABEL` search / `CKA_LABEL` 検索なし |

→ [릴리스 v1.6 / Release v1.6 / リリース v1.6](../../releases/tag/v1.6)

## 소프트웨어 / Software / ソフトウェア

바로 설치해 쓰는 사용자용 프로그램입니다. Windows 64비트·32비트 설치 프로그램으로 제공합니다.
Ready-to-install user programs, as Windows 64-bit and 32-bit installers.
そのままインストールして使うユーザープログラムです。Windows 64 ビット・32 ビットのインストーラで提供します。

| 프로그램 / Program | 대상 / Target | 파일 / File |
| --- | --- | --- |
| PKCS#11 Client | Windows x64 | `qtrust-vault-me-pkcs11-client-win-x64_v1.1.0_setup.exe` |
| PKCS#11 Client | Windows x86 | `qtrust-vault-me-pkcs11-client-win-x86_v1.1.0_setup.exe` |
| Master Key Setup Tool | Windows x64 | `qtrust-vault-me-masterkey-setup-tool-win-x64_v1.1.0_setup.exe` |
| Master Key Setup Tool | Windows x86 | `qtrust-vault-me-masterkey-setup-tool-win-x86_v1.1.0_setup.exe` |
| Firmware Updater | Windows x64 · x86 | `qtrust-vault-me-firmware-updater_v1.1.0_setup.exe` |

→ [릴리스 tools-v1.1.0 / Release tools-v1.1.0 / リリース tools-v1.1.0](../../releases/tag/tools-v1.1.0)

Firmware Updater 설치 프로그램에는 모듈 펌웨어 1.3.0 이 들어 있습니다. 이미지 단독 `vault_tac_app_1.3.0_44B15F34.qvfw` 도 같은 릴리스에 있습니다. 업데이트가 실패해도 모듈은 쓰던 펌웨어로 동작하며 키·PIN·마스터 키는 유지됩니다.
The Firmware Updater installer carries the module firmware 1.3.0. The image on its own, `vault_tac_app_1.3.0_44B15F34.qvfw`, is in the same release. A failed update leaves the module running the firmware it had, and the keys, PIN and master key are kept.
Firmware Updater にはモジュールのファームウェア 1.3.0 が同梱されています。イメージ単体 `vault_tac_app_1.3.0_44B15F34.qvfw` も同じリリースにあります。更新に失敗してもモジュールは従来のファームウェアで動作し、鍵・PIN・マスターキーは保持されます。

PKCS#11 Client 설치 프로그램에는 PKCS#11 라이브러리가 들어 있으므로 위 라이브러리를 따로 받을 필요가 없습니다. 필요 환경은 Windows 10 이상과 .NET Framework 4.8 이며, UART 드라이버는 따로 설치해야 합니다 (Reference Guide 2.2 절).
The PKCS#11 Client installer carries the library, so there is no need to download it separately. It needs Windows 10 or later and .NET Framework 4.8; the UART driver is a separate install (Reference Guide 2.2).
PKCS#11 Client のインストーラにはライブラリが含まれているため、上記ライブラリを別途入手する必要はありません。必要環境は Windows 10 以降と .NET Framework 4.8 で、UART ドライバは別途インストールが必要です(Reference Guide 2.2 節)。

## 오픈소스 고지 / Open Source Notices / オープンソース通知

제품에 포함된 제3자 소프트웨어의 저작권 표시와 라이선스 조건입니다 — 모듈 펌웨어, 부트로더, PKCS#11 라이브러리, 사용자용 프로그램 전부를 다룹니다.
Copyright notices and licence terms for the third-party software in this product — covering the module firmware, the bootloader, the PKCS#11 library and the user programs.
製品に含まれるサードパーティソフトウェアの著作権表示とライセンス条件です — モジュールファームウェア、ブートローダ、PKCS#11 ライブラリ、ユーザープログラムのすべてを対象とします。

- [qtrust-vault-me-oss-notices_v1.1.pdf](oss-notices/qtrust-vault-me-oss-notices_v1.1.pdf) — 1.1 (2026-11-24), Release — 제품 전체 / the whole product / 製品全体
- `THIRD_PARTY_NOTICES.txt` ([릴리스 v1.6 / Release v1.6 / リリース v1.6](../../releases/tag/v1.6)) — 라이브러리 패키지만 해당 / the library package only / ライブラリパッケージのみ

---

© ICTK Co., Ltd. All rights reserved.
