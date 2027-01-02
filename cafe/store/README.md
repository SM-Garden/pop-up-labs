# Play 스토어 등록 안내 — 단체 커피 주문

웹 앱(PWA)을 그대로 안드로이드 앱으로 감싸는 **TWA(신뢰할 수 있는 웹 활동)** 방식으로 올립니다. 앱 내용은 지금 사이트(<https://sm-garden.github.io/pop-up-labs/cafe/>)를 그대로 쓰므로, 사이트를 고치면 스토어 앱에도 바로 반영됩니다.

이 폴더에 준비된 것:

| 파일 | 쓰는 곳 |
|---|---|
| `icon-512.png` | 앱 아이콘 (512×512, 32비트 PNG) |
| `feature-graphic.png` | 그래픽 이미지 (1024×500) |
| `screenshots/01.png` ~ `06.png` | 휴대전화 스크린샷 (1080×1920, 9:16) |
| 이 문서 | 스토어 문구, 데이터 보안 답변, 등록 순서 |

개인정보처리방침 주소: <https://sm-garden.github.io/pop-up-labs/cafe/privacy.html>

---

## 0. 지금 바로 할 일: Firebase 규칙 바꾸기

개인정보처리방침에 "7일이 지나면 자동으로 지워져요"라고 적었으니, 이 규칙을 먼저 게시해야 그 말이 맞게 됩니다.

1. [Firebase 콘솔 → Realtime Database → 규칙](https://console.firebase.google.com/project/cafe-order-c8098/database/cafe-order-c8098-default-rtdb/rules) 탭을 열어요.
   (안 열리면 <https://console.firebase.google.com> 에서 프로젝트를 고르고 **Realtime Database → 규칙**)
2. 내용을 모두 지우고 [`cafe/database.rules.json`](../database.rules.json)의 내용을 붙여넣은 다음 **게시**
   ([원본 텍스트](https://raw.githubusercontent.com/SM-Garden/pop-up-labs/main/cafe/database.rules.json)를 열어 전체 선택해 복사하면 편해요.)
3. [**데이터** 탭](https://console.firebase.google.com/project/cafe-order-c8098/database/cafe-order-c8098-default-rtdb/data)에서 `rooms`를 한 번 지워 주세요. 규칙을 바꾸기 전에 만든 방은 만든 시각 기록(`ages`)이 없어서 자동으로 지워지지 않아요. (지금 주문을 받는 중인 모임이 없을 때 하세요.)

규칙을 바꾸기 전에도 앱은 그대로 동작합니다. 바꾸고 나면 총무 앱이 하루 한 번 7일 지난 방을 찾아 지웁니다.

---

## 1. 개발자 계정 만들기

- [Play Console 가입](https://play.google.com/console/signup)에서 **개인** 계정으로 가입, 등록비 **25달러(1회)** ([가입 안내](https://support.google.com/googleplay/android-developer/answer/6112435))
- 신분증 확인과 휴대전화 인증이 있어요. 며칠 걸릴 수 있어요.
- **개발자 이메일**은 스토어에 공개돼요. 이 앱용으로 만든 Gmail을 쓰면 좋아요. 개인정보처리방침의 문의처가 "스토어의 개발자 이메일"이라 여기로 연락이 와요.

> 2023년 11월 13일 이후에 만든 **개인** 계정은 정식 출시 전에 **테스터 12명이 14일 연속** 비공개 테스트에 참여해야 해요(5번, [Google 도움말](https://support.google.com/googleplay/android-developer/answer/14151465)). 테스터를 미리 모아 두세요.

## 2. 안드로이드 앱 파일 만들기 (PWABuilder)

1. <https://www.pwabuilder.com> 에 사이트 주소 `https://sm-garden.github.io/pop-up-labs/cafe/` 를 넣고 **Start**
2. **Package for stores → Android → Generate Package**
3. 옵션 (나머지는 기본값 그대로):
   - **Package ID:** `io.github.smgarden.cafeorder` (출시 후에는 바꿀 수 없어요)
   - **App name:** `단체 커피 주문`
   - **Launcher name:** `커피 주문`
   - **Signing key:** *Create new* (이름, 조직 등은 본인 정보)
4. 내려받은 zip 안의 파일:
   - `app-release-bundle.aab` → Play Console에 올리는 파일
   - `signing.keystore`, `signing-key-info.txt` → **업로드 키. 잃어버리지 않게 안전한 곳에 따로 보관**하세요(저장소에 올리면 안 돼요).
   - `assetlinks.json` → 3번에서 씀

## 3. 주소창 없애기: assetlinks.json 올리기

앱이 이 사이트의 주인이라는 것을 확인하는 파일이에요. 없으면 앱 위쪽에 브라우저 주소창이 보여요.
이 파일은 도메인 맨 위(`https://sm-garden.github.io/.well-known/assetlinks.json`)에 있어야 해서, 지금 저장소(pop-up-labs)가 아닌 **새 저장소**가 필요해요.

1. [GitHub 새 저장소 만들기](https://github.com/new)에서 소유자를 **SM-Garden**으로 고르고, `SM-Garden.github.io` 라는 이름의 **Public** 저장소를 만들어요.
2. 그 안에 `.well-known/assetlinks.json` 과 빈 파일 `.nojekyll` 을 넣어요.
3. `assetlinks.json` 에는 지문(SHA-256)이 **두 개** 들어가야 해요.
   - PWABuilder가 준 파일에 있는 **업로드 키** 지문
   - Play Console → 앱 → **테스트 및 출시 → 설정 → 앱 무결성 → 앱 서명**에 있는 **앱 서명 키** 지문 (처음 .aab를 올린 뒤에 보여요)
   - 어느 지문을 왜 쓰는지: [Google의 PWA를 Play에 올리기 안내](https://developers.google.com/codelabs/pwa-in-play), [Chrome의 TWA 안내](https://developer.chrome.com/docs/android/trusted-web-activity/android-for-web-devs)

```json
[{
  "relation": ["delegate_permission/common.handle_all_urls"],
  "target": {
    "namespace": "android_app",
    "package_name": "io.github.smgarden.cafeorder",
    "sha256_cert_fingerprints": ["업로드 키 지문", "앱 서명 키 지문"]
  }
}]
```

4. <https://sm-garden.github.io/.well-known/assetlinks.json> 이 열리면 끝이에요.

저장소를 만들고 지문 두 개를 알려 주시면, 파일은 제가 만들어 드릴게요.

## 4. Play Console에서 앱 만들기

**앱 만들기:** 앱 이름 `단체 커피 주문`, 기본 언어 한국어, 앱(게임 아님), 무료

### 스토어 등록정보

- **앱 이름 (30자):** `단체 커피 주문`
- **간단한 설명 (80자):**

```
단톡방에 링크 하나! 각자 음료를 고르면 총무는 모아서 주문하고 나눠 주기만 하세요.
```

- **자세한 설명 (4000자):**

```
단체로 카페에 갈 때, 누가 뭘 마실지 일일이 묻고 적느라 힘드셨죠?
'단체 커피 주문'은 단톡방에 링크 하나만 보내면 각자 폰으로 음료를 고르고, 총무는 모인 주문을 한눈에 보고 주문하고 나눠 주는 앱이에요.

■ 이렇게 써요
① 모으기: 단톡방에 링크를 보내면 각자 음료, 맛, 이름을 남겨요. 폰이 어려운 분은 총무가 대신 눌러 담아요.
② 주문하기: 총 잔 수와 예상 금액을 확인하고, [점원에게 보여주기]로 큰 글씨 화면을 그대로 보여 주세요.
③ 나눠주기: 음료가 나오면 [부르기]로 이름을 크게 띄우고, 건넨 잔은 눌러서 체크해요.

■ 이런 점이 편해요
• 일행은 로그인도 설치도 필요 없어요. 링크만 열면 돼요.
• 메뉴판 사진을 찍으면 메뉴를 만들어 줘요. 자주 가는 카페는 저장해 두고 불러와요.
• 에이드나 허브티처럼 맛을 고르는 메뉴, 연하게·샷 추가 같은 요청사항도 정리돼요.
• 같은 음료는 맛별로 묶어 보여 줘서 카운터에서 헷갈리지 않아요.
• 총무가 자리를 비울 때는 주문서를 사진으로 만들어 단톡방에 올릴 수 있어요.
• 카톡으로 주문서 복사, QR로 링크 보여주기, 짧은 링크도 돼요.

■ 이런 모임에 좋아요
교회, 동아리, 회사 팀, 스터디, 학부모 모임처럼 여럿이 함께 카페에 갈 때

■ 개인정보
회원가입이 없고 광고도 없어요. 단톡방 링크 주문의 이름과 음료만 잠깐 저장하고, 총무가 마감하거나 7일이 지나면 지워져요.
```

- **앱 아이콘:** `icon-512.png`
- **그래픽 이미지:** `feature-graphic.png`
- **휴대전화 스크린샷:** `screenshots/01.png` ~ `06.png` (순서대로)
- **앱 카테고리:** 식음료
- **연락처:** 이메일(필수), 웹사이트 `https://sm-garden.github.io/pop-up-labs/cafe/`

### 앱 콘텐츠 (정책)

| 항목 | 답 |
|---|---|
| 개인정보처리방침 | `https://sm-garden.github.io/pop-up-labs/cafe/privacy.html` |
| 광고 | 광고 없음 |
| 앱 액세스 | 모든 기능을 제한 없이 이용 가능 (로그인 없음) |
| 콘텐츠 등급 | 카테고리 "기타(유틸리티, 생산성 등)". 폭력·성적 내용·도박 등은 모두 "아니요". **사용자 간 상호작용/콘텐츠 공유: 예** (같은 링크의 사람들이 서로의 이름과 주문을 봄). 위치 공유·디지털 구매: 아니요 |
| 타겟층 | **만 18세 이상** 권장 (만 13세 미만을 고르면 가족 정책 검토가 추가돼요) |
| 뉴스 앱 / 정부 앱 / 금융 기능 / 건강 | 모두 아니요 |
| 데이터 보안 | 아래 표 |

### 데이터 보안 답변

- 필수 사용자 데이터 유형을 수집하거나 공유하나요? **예**
- 모든 사용자 데이터가 전송 중에 암호화되나요? **예** (모두 HTTPS)
- 사용자가 데이터 삭제를 요청할 수 있나요? **예** (주문 취소, 링크 마감, 문의)

| 데이터 유형 | 수집 | 공유 | 일시적 처리 | 필수/선택 | 목적 |
|---|---|---|---|---|---|
| 개인 정보 → **이름** | 예 | 아니요 | 아니요 | 필수 (링크로 주문할 때) | 앱 기능 |
| 개인 정보 → **이메일 주소** | 예 | 아니요 | 아니요 | 선택 (기능 제안에 답장을 원해 적을 때) | 개발자 커뮤니케이션 |
| 앱 활동 → **기타 사용자 제작 콘텐츠** (음료, 맛, 요청사항, 모임 이름, 기능 제안 내용) | 예 | 아니요 | 아니요 | 필수 | 앱 기능, 개발자 커뮤니케이션 |
| 사진 및 동영상 → **사진** (메뉴판 사진) | 예 | 아니요 | **예** | 선택 (본인 AI 키를 넣었을 때만) | 앱 기능 |

- **공유 아님**으로 답하는 이유: Firebase, Web3Forms는 앱을 대신해 데이터를 처리하는 서비스 제공업체이고, Gemini로 보내는 사진은 사용자가 직접 넣은 키로 사용자가 요청한 작업이라 Play 정책상 "공유"에 해당하지 않아요.
- 사용 통계는 날짜별 숫자만 올리고 누가 썼는지 알 수 있는 값이 없어서 사용자 데이터로 적지 않았어요.
- 위치, 연락처, 기기 ID, 금융 정보 등은 수집하지 않아요.

## 5. 비공개 테스트 (테스터 12명, 14일)

1. **테스트 및 출시 → 테스트 → 비공개 테스트** ([만드는 법](https://support.google.com/googleplay/android-developer/answer/9845334)) → 트랙 만들기 → `app-release-bundle.aab` 업로드 → 출시 노트 작성 → 검토 요청
2. **테스터:** 이메일 목록(Gmail 주소 12개 이상) 또는 [Google 그룹](https://groups.google.com)을 추가. 그룹으로 묶어 두면 사람이 바뀌어도 Play Console을 고칠 필요가 없어요.
3. 테스터에게 **테스트 참여 링크**를 보내요. 각자 링크에서 "테스터 되기"를 누르고 Play 스토어에서 설치하면 돼요.
4. **14일 동안 계속** 참여 상태를 유지해야 해요. 중간에 그만두면 그 사람은 다시 세어요. 가끔 실제로 써 보고 의견을 주면 심사에 도움이 돼요.
5. 테스트 중에 의견을 반영해 사이트를 고치면 앱에도 바로 반영돼요(앱을 다시 올릴 필요 없음).

> 교회나 모임 단톡방에서 "안드로이드 폰 쓰시는 분 12명, 2주만 설치해 두세요"라고 모으면 가장 빨라요. 아이폰은 테스터가 될 수 없어요.

## 6. 프로덕션(정식 출시) 신청

14일이 지나면 대시보드에 **프로덕션 액세스 신청**이 열려요([조건과 신청 방법](https://support.google.com/googleplay/android-developer/answer/14151465)). 테스트가 어땠는지 묻는 질문에 답하고 신청하면, 검토(보통 7일 이내) 후 정식 출시 트랙을 쓸 수 있어요. 그다음 프로덕션 트랙에 같은 .aab를 올리고 검토를 요청하면 됩니다.

## 나중에 바꿀 때

- **앱 화면이나 기능:** 사이트(`cafe/index.html`)만 고치면 돼요. 스토어에 다시 올릴 필요가 없어요.
- **앱 이름, 아이콘, 주소 같은 앱 정보:** PWABuilder로 새로 만들 때 **같은 Package ID와 같은 업로드 키**를 써야 해요. 버전 코드도 하나 올려서 만들어요.
