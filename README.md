# 우리집 사진첩

**안 쓰는 안드로이드 폰을 가족 사진 서버로.**
집에 둔 폰 한 대에 아이들 사진을 넣어 두면, 따로 사시는 할머니·할아버지도 휴대폰·태블릿·TV에서 주소 하나로 바로 볼 수 있습니다.

---

- [설치 파일 다운로드](https://github.com/yapyap05/mobile-media-server/releases/tag/v1.1.0)
   - 다운로드 화면의 media-server-package.zip 를 다운로드 받아 주세요
- [설치 가이드](docs/manual/설치-가이드.md)
- [사용 가이드](docs/manual/사용-가이드.md)

---

![버전](https://img.shields.io/badge/version-1.1.0-blue) ![라이선스](https://img.shields.io/badge/license-MIT-green) ![플랫폼](https://img.shields.io/badge/server-Android%20%2B%20Termux-orange)

| 로그인 | 사진 보기 | 관리 |
|---|---|---|
| ![로그인](docs/manual/images/11-login.jpg) | ![사진 보기](docs/manual/images/12-gallery.jpg) | ![관리](docs/manual/images/21-admin-top.jpg) |

> 화면은 디자인 목업이며, 사진은 예시 그림입니다.

---

## 주요 기능

- **사진·동영상 보기:** 전체 / 날짜별 / 폴더별 보기, 사진만·동영상만·기간 거르기
- **슬라이드쇼:** 3·5·10초 간격, 동영상 포함. TV에 띄우면 디지털 액자
- **원본 내려받기:** 줄인 사진으로 빠르게 보고, 필요할 때 원본 그대로 받기
- **부모님 친화 화면:** 큰 글자, 밝게·어둡게, 심플·귀여운·게임 테마, TV 리모컨 조작
- **가족 앱 설치 불필요:** 브라우저로 열고 홈 화면에 추가
- **관리 대시보드:** 배터리 온도, 저장 공간, 서버 멈춤 기록, 스캔, 로그인 기록
- **원본 보호:** 원본 사진은 읽기만 하고 고치거나 지우지 않음
- **과열 보호:** 배터리 온도가 43℃를 넘으면 미리보기 만들기를 잠시 멈춤
- **원스톱 설치:** 폰에서 명령 한 줄로 설치, 자동 실행, Cloudflare 터널 연결까지

## 작동 방식

![연결 구조](docs/manual/images/01-flow.svg)

```text
가족 기기 (브라우저) ──https──▶ Cloudflare ◀──터널── 서버 폰 (Termux)
                                                     ├─ 사진첩 서버 (Node.js, :3055)
                                                     └─ 사진 폴더 (/sdcard/Pictures/...)
```

- 집 공유기의 포트를 열지 않습니다. 서버 폰이 Cloudflare 쪽으로 먼저 연결합니다(Cloudflare Tunnel).
- 사진첩 비밀번호는 **열람용**(가족)과 **관리자용** 두 가지입니다.

## 빠른 시작

자세한 방법은 [설치 가이드](docs/manual/설치-가이드.md)에 그림과 함께 있습니다.

1. **Cloudflare:** 도메인을 연결하고 **Networking → Tunnels**에서 터널을 만든 뒤, **Routes → Published application**으로 `http://localhost:3055`를 연결합니다.
2. **서버 폰:** F-Droid에서 Termux, Termux:API, Termux:Boot를 설치합니다.
3. **설치 파일:** [Releases](../../releases)에서 `media-server-package`를 받아 `install-settings.txt`(사진 폴더, 주소)와 `tunnel-token.txt`(터널 토큰)를 채운 뒤, 폰의 `Download`에 폴더째 복사합니다.
4. **설치:** Termux에서 한 줄 실행합니다.

   ```sh
   bash /sdcard/Download/media-server-package/media-server-launcher.sh
   ```

5. 화면에 나온 주소를 가족에게 알려 줍니다.

## 문서

| 문서 | 내용 |
|---|---|
| [설치 가이드](docs/manual/설치-가이드.md) | Cloudflare 터널, 폰 준비, 설치, 문제 해결 |
| [사용 가이드](docs/manual/사용-가이드.md) | 사진 보기, 슬라이드쇼, 화면 설정, 관리 화면 |
| [이용약관](docs/legal/이용약관.md) · [개인정보 안내](docs/legal/개인정보-안내.md) | 무료 프로그램 이용 조건과 책임 |

## 요구 사항

| 구분 | 조건 |
|---|---|
| 서버 | 안드로이드 7 이상 폰, F-Droid판 Termux · Termux:API · Termux:Boot |
| 네트워크 | 집 Wi-Fi, Cloudflare 계정(무료), 도메인 |
| 보는 기기 | 크롬·Safari·삼성 인터넷 등 최신 브라우저 (안드로이드 크롬 68, iOS 14 이상) |

설치 스크립트가 Node.js(22.13 이상), libvips, ffmpeg, cloudflared를 자동으로 설치합니다.

## 주의

- 이 프로그램은 **무료**이며 **얍얍돌이가 제작한 날것 그대로** 제공됩니다. 설치와 사용에 따른 책임은 사용자에게 있습니다.
- 언제든 데이터가 지워지거나 오류가 생길 수 있고, 인터넷에 연결된 서비스인 만큼 해킹될 가능성이 있습니다.
- **백업이 아닙니다.** 중요한 사진은 다른 곳에도 보관하세요.
- 주소를 아는 사람은 로그인 화면까지 들어올 수 있습니다. 비밀번호를 길게 정하고 가족에게만 알려 주세요.

## 제작 정보

| 항목 | 내용 |
|---|---|
| 제작사 | 오치상사 IT사업부 |
| 제작자 | 얍얍돌이 |
| 연락처 | kuni5458@gmail.com |
| 후원 | [카카오페이로 커피 한 잔](https://qr.kakaopay.com/Ej9P1J0nh) — 후원과 관계없이 모든 기능은 무료입니다 |

버그 신고와 문의는 [Issues](../../issues) 또는 메일로 보내 주세요.

## 라이선스

[MIT License](LICENSE) © 2026 오치상사 (Ochi Global)
