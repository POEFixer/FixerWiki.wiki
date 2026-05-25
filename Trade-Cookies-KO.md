[← Home](Home)

---

# Trade Cookies

POE2Fixer는 사용자를 대신하여 거래 요청을 보내기 위해 `pathofexile.com` 브라우저 세션의 두 개의 쿠키가 필요합니다:

- `POESESSID` — 로그인된 세션 토큰.
- `cf_clearance` — Cloudflare 안티봇 클리어런스 쿠키.

**Configuration → Settings → Trade Cookies**에서 수동으로 입력합니다. 값은 저장 시 암호화되며(Windows DPAPI, 머신 바인딩), 앱 종료 시 자동으로 지워지는 `SecureString` 내 메모리에 보관됩니다.

## 가져오는 방법

1. 일반 브라우저(Chrome, Edge 또는 Firefox)에서 `https://www.pathofexile.com`을 열고 로그인합니다. Cloudflare 확인이 나타나면 완료하세요.
2. **F12**를 눌러 DevTools를 엽니다.
3. **Application** 탭(Chrome / Edge) 또는 **Storage** 탭(Firefox) → **Cookies** → `pathofexile.com` 선택.
4. `POESESSID` 행을 찾고 **Value**를 더블 클릭한 후 **Ctrl+C**를 누릅니다.

   *(Screenshot: POESESSID가 강조 표시된 DevTools)*
5. POE2Fixer에서 Settings의 *POESESSID* 옆 📋 **Paste** 버튼을 클릭합니다.
6. `cf_clearance`에 대해 반복합니다.

## 언제 새로고침해야 하는가

- `POESESSID`는 브라우저에서 pathofexile.com에서 로그아웃하거나 몇 주 동안 비활성 상태가 된 후 만료됩니다. 거래가 HTTP 401로 작동을 멈춘 경우, 두 쿠키를 모두 새로 고치세요.
- `cf_clearance`는 약 1시간 사용하지 않거나 Cloudflare가 다시 챌린지를 결정할 때 만료됩니다. 거래가 HTTP 403을 반환하면 `cf_clearance`를 새로 고치세요.

## 왜 내장 브라우저가 없는가?

이전 버전에서는 이러한 쿠키를 자동으로 스크랩하기 위해 내장된 Microsoft Edge WebView2를 사용했습니다. 이로 인해 ~250 MB의 런타임이 추가되고, 별도로 설치된 WebView2 Runtime에 의존하며, 안티치트 호환성을 복잡하게 만들었습니다. 수동 입력은 일회성 설정이며, 값은 암호화되어 저장되고 절대 머신을 떠나지 않습니다.

## 보안

- 단일 DPAPI 블롭으로 저장: `Configs/general/cookies.dat`. 파일은 다른 머신에서는 읽을 수 없습니다.
- `config.json` 파일에는 쿠키가 **포함되지 않습니다**(평문 구성을 통한 유출을 피하기 위해 별도로 저장).
- 설정 UI는 값을 다시 복사할 수 없습니다 — 마스킹된 표시는 텍스트 입력이 아닌 복사 불가능한 레이블을 사용합니다. 표시 버튼은 확인을 위해서만 그 자리에서 값을 보여줍니다.


---

[← Home](Home)
