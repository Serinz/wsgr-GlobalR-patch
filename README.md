# wsgr-GlobalR-patch

전함소녀 R(중국 본토판) 비공식 한국어 패치 배포 저장소입니다.

원작: 전함소녀 R (Warship Girls R) / Moe Fantasy
비공식·비영리 팬 번역 패치입니다.

## 앱 받기
- [Releases](../../releases)에서 `app-<판>` 릴리스의 `wsgrGlobalR-<판>.apk`를 내려받아 설치합니다.
- `ko-<판>` 릴리스는 패치 파일입니다. 앱이 알아서 받으므로 직접 받을 필요가 없습니다.

## 필요한 것
- 중국 본토판 전함소녀 R (`com.huanmeng.zhanjian2`)
- Shizuku (켜는 방법은 앱의 도움말 탭에 있습니다)

## 꼭 지킬 것
게임 업데이트를 받기 전에 반드시 앱에서 원본으로 복구하세요.
패치가 적용된 채로 업데이트를 받으면 파일이 섞여 게임 데이터를 다시 받아야 할 수 있습니다.

## 구조
| 경로 | 내용 |
|---|---|
| `index.json` | 언어 목록·버전·앱 최소 버전·공지 (앱이 가장 먼저 읽음) |
| `ko/manifest.json` | 한국어 패치 파일 목록 |
| Releases `app-<판>` | 패치앱 APK |
| Releases `ko-<판>` | 한국어 패치 파일 (앱 전용 암호화) |

이 저장소는 자동으로 갱신됩니다.

---

Original work: Warship Girls R / Moe Fantasy. Unofficial, non-commercial fan translation patch.
