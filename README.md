# WSGirlobalR

전함소녀 R(중국 본토판)을 한국어나 영어로 즐길 수 있게 하는 비공식·비영리 팬 번역 패치입니다.

**[앱 받기](https://github.com/Serinz/wsgr-GlobalR-patch/releases/latest)** · **[웹 도감](https://serinz.github.io/wsgr-GlobalR-guide/)** · [English](#english)

## 번역한 것
- 함선 대사와 도감 설명, 스킬·장비·임무·아이템 설명
- 메뉴와 안내문
- 그림 속 글자

음성은 바꾸지 않습니다.

## 필요한 것
- 안드로이드 11 이상 휴대전화 또는 PC 앱플레이어 (아이폰·아이패드는 안 됩니다)
- 중국 본토판 전함소녀 R (게임을 한 번 켜서 데이터를 모두 받아 둔 상태)
- [Shizuku](https://play.google.com/store/apps/details?id=moe.shizuku.privileged.api)

휴대전화는 루팅이 필요 없습니다. 앱플레이어는 설정에서 루트 권한을 켜야 하며, LD플레이어 14에서 시험했습니다.
지금 패치가 맞는 게임 버전은 앱의 홈 탭에서 볼 수 있습니다.

## 설치
1. [최신 릴리스](https://github.com/Serinz/wsgr-GlobalR-patch/releases/latest)에서 `wsgrGlobalR-<판>.apk`를 받아 설치합니다.
2. Shizuku를 설치하고 켭니다. 방법은 앱의 도움말 탭 → **튜토리얼 보기**에 있습니다. 휴대전화의 무선 디버깅은 집처럼 믿을 수 있는 Wi-Fi에서만 켜세요.
3. 앱의 설정 탭에서 **Shizuku 권한 요청**을 누르고 허용합니다.
4. 패치 탭에서 언어를 고르고 **적용**을 누릅니다. 원본은 자동으로 백업됩니다.
5. 홈 탭의 **게임 시작**으로 게임을 켭니다.

## 꼭 지킬 것
**게임 업데이트를 받기 전에 반드시 앱에서 원본으로 복구하세요.** (패치 탭 → 중국어 (원본) → 원본으로 복구)
패치가 적용된 채로 업데이트를 받으면 파일이 섞여 게임 데이터를 다시 받아야 할 수 있습니다.
앱의 **게임 시작**으로 켜면 업데이트가 있을 때 먼저 알려 줍니다.

## 문제가 생기면
앱의 설정 탭 → 문제 신고 → **로그 보내기**로 알려 주세요. 보낼 내용을 미리 볼 수 있고, 게임 계정과 개인 파일은 보내지 않습니다. 어색한 번역 제보도 환영합니다.

## 알아 둘 점
- 게임사가 만들거나 보증한 것이 아닙니다. 이용에 따른 불이익이 없다고 보장할 수 없으니, 이해하신 뒤 각자의 판단으로 사용해 주세요.
- 게임 데이터 폴더의 파일을 바꾸는 방식입니다. 원본은 백업해 두고 되돌릴 수 있으며, 게임 앱 자체는 고치지 않습니다.
- 패치 파일이나 번역문을 따로 배포하거나 판매하지 말아 주세요.

## 저장소 구조
| 경로 | 내용 |
|---|---|
| `index.json` | 언어 목록·버전·앱 최소 버전·공지 (앱이 가장 먼저 읽음) |
| `ko/manifest.json`, `en/manifest.json` | 언어별 패치 파일 목록 |
| `ko/names.json` | 웹 도감이 읽는 한국어 이름표 |
| Releases `app-<판>` | 패치앱 APK |
| [wsgr-GlobalR-data](https://github.com/Serinz/wsgr-GlobalR-data) | 언어별 패치 파일 (앱 전용 암호화, 앱이 알아서 받음) |

원작: 전함소녀 R (Warship Girls R) / Moe Fantasy
게임과 게임 안의 문구·그림·음성의 권리는 원저작권자에게 있습니다.

---

## English

Unofficial, non-commercial fan translation patch (Korean and English) for the mainland China version of Warship Girls R.

**You need**
- An Android 11+ phone (no root needed) or a PC emulator with root enabled (tested on LDPlayer 14). iPhone and iPad are not supported.
- The mainland China version of the game, opened once so that all game data is downloaded
- [Shizuku](https://play.google.com/store/apps/details?id=moe.shizuku.privileged.api)

**Install**
1. Download `wsgrGlobalR-<version>.apk` from the [latest release](https://github.com/Serinz/wsgr-GlobalR-patch/releases/latest) and install it.
2. Install and start Shizuku. See Help → **Open the tutorial** in the app. On a phone, turn on wireless debugging only on Wi-Fi you trust.
3. In Settings, tap **Request permission** and allow it.
4. In Patch, choose English and tap **Apply**. The original files are backed up automatically.
5. Start the game with **Start game** on the Home tab.

**Before every game update, restore the original files in the app** (Patch → Chinese (original) → Restore original). Updating with the patch applied can mix files and force a full data download.

Use it at your own risk. This patch is not made or endorsed by the game's developer. Please do not redistribute or sell the patch files or translations.

Web guide: https://serinz.github.io/wsgr-GlobalR-guide/en/

Original work: Warship Girls R / Moe Fantasy. All rights to the game, its text, art and audio belong to their owners.
