[← Home](Home)

---

# Trade Cookies

POE2Fixer는 사용자를 대신하여 거래 요청을 보내기 위해 `pathofexile.com` 브라우저 세션의 두 개의 쿠키가 필요합니다:

- `POESESSID` — 로그인된 세션 토큰.
- `cf_clearance` — Cloudflare 안티봇 클리어런스 쿠키.

**Configuration → Settings → Trade Cookies**에서 수동으로 입력합니다. 값은 저장 시 암호화되며(Windows DPAPI, 머신 바인딩), 앱 종료 시 자동으로 지워지는 `SecureString` 내 메모리에 보관됩니다.

## 브라우저 선택

거래 요청은 실제 브라우저로 위장하며, `cf_clearance`는 이를 발급한 정확히 그 브라우저에서만 작동합니다. **Google Chrome 또는 Firefox가 설치되어 있어야 합니다** — Trade Cookies 섹션 상단의 *Browser* 선택기에서 하나를 고르고, 항상 이 PC의 같은 브라우저에서 쿠키를 복사하세요. POE2Fixer는 거래 정체성을 선택한 브라우저의 설치된 버전에 자동으로 맞춥니다(다른 브라우저, 예를 들어 Edge의 쿠키는 거래 사이트 확인을 통과하지 못합니다).

## 가져오는 방법

1. Google Chrome 또는 Firefox를 설치하고 *Browser* 선택기에서 같은 브라우저를 선택합니다.
2. 해당 브라우저에서 `https://www.pathofexile.com/trade2/`을 열고 로그인합니다. Cloudflare 확인이 나타나면 완료하세요.
3. **F12**를 눌러 DevTools를 엽니다 → **Application** 탭(Chrome) 또는 **Storage** 탭(Firefox) → **Cookies** → `pathofexile.com` 선택.
4. `POESESSID` 행을 찾고 **Value**를 더블 클릭한 후 **Ctrl+C**를 누릅니다.

   *(Screenshot: POESESSID가 강조 표시된 DevTools)*
5. POE2Fixer에서 Settings의 *POESESSID* 옆 📋 **Paste** 버튼을 클릭합니다.
6. `cf_clearance`에 대해 반복한 후 **쿠키 확인**을 누릅니다.

## 쿠키 확인

**쿠키 확인** 버튼은 사용자의 쿠키로 거래 사이트를 로드하고 `POETOKEN`이 발급되는지 확인합니다:

- **POETOKEN 수신됨** — 쿠키가 거래 사이트 확인을 완전히 통과했습니다. 이제 사용할 수 있습니다.
- **POETOKEN 수신 안 됨** — 그래도 계속 진행할 수 있습니다(토큰은 선택 사항이며 거래는 토큰 없이도 작동합니다). 다만 거래에 문제가 생기면 선택한 브라우저에서 새 쿠키를 붙여넣고 다시 확인하세요.

## 언제 새로고침해야 하는가

- `POESESSID`는 브라우저에서 pathofexile.com에서 로그아웃하거나 몇 주 동안 비활성 상태가 된 후 만료됩니다. 거래가 HTTP 401로 작동을 멈춘 경우, 두 쿠키를 모두 새로 고치세요.
- `cf_clearance`는 약 1시간 사용하지 않거나 Cloudflare가 다시 챌린지를 결정할 때 만료됩니다. 거래가 HTTP 403을 반환하면 `cf_clearance`를 새로 고치세요.

## 보안

- 단일 DPAPI 블롭으로 저장: `Configs/general/cookies.dat`. 파일은 다른 머신에서는 읽을 수 없습니다.
- `config.json` 파일에는 쿠키가 **포함되지 않습니다**(평문 구성을 통한 유출을 피하기 위해 별도로 저장).
- 설정 UI는 값을 다시 복사할 수 없습니다 — 마스킹된 표시는 텍스트 입력이 아닌 복사 불가능한 레이블을 사용합니다. 표시 버튼은 확인을 위해서만 그 자리에서 값을 보여줍니다.


---

[← Home](Home)
