# POE1Fixer의 거래 쿠키

이 페이지는 Path of Exile 1용 프로그램인 POE1Fixer의 설명입니다. Path of Exile 2는 [POE2Fixer의 거래 쿠키](Trade-Cookies-KO)를 읽으세요. 거기의 입력 양식과 거래 사이트는 다릅니다.

[언어 선택](Home) · [POE1Fixer 가이드](POE1Fixer-KO) · [POE1Fixer용 Trade Bridge](POE1-Trade-Bridge-KO)

쿠키를 쓰면 POE1Fixer가 거래 사이트의 로그인을 이용할 수 있습니다. 비밀번호처럼 다루세요. 지원팀을 포함해 누구에게도 보내지 마세요.

[필요한가](#when) · [복사](#copy) · [확인](#check) · [한국 렐름](#korean-realm) · [도움말](#help)

<a id="when"></a>
## 쿠키가 필요한가요?

| **거래 → 설정 → 소스** | 쿠키 |
|---|---|
| **브라우저 확장 프로그램**(기본) | 필요 없음. 이 항목은 숨겨집니다. 브라우저에서 거래 사이트에 로그인하세요. |
| **내장 (tls-client)** | POESESSID |
| **원격 TLS 에이전트** | POESESSID |

<a id="copy"></a>
## POESESSID 복사와 입력

1. 검색을 중지하세요. 아래에서 브라우저 도구를 여는 F12는 POE1Fixer의 중지 키이기도 합니다.
2. POE1Fixer에서 **거래 → 설정**을 열고 **거래용 쿠키**를 찾으세요. 없으면 **소스**를 **내장 (tls-client)**로 설정하세요.
3. **브라우저**에서 Google Chrome 또는 Firefox를 고르세요. 복사할 브라우저입니다.
4. 그 브라우저에서 `https://www.pathofexile.com/trade`를 열고 플레이하는 계정으로 로그인하세요.
5. F12를 누르세요. Chrome에서는 "Application" 다음 "Cookies", Firefox에서는 "Storage" 다음 "Cookies"를 여세요. `pathofexile.com`을 고르세요.
6. `POESESSID`를 찾아 이름은 빼고 값만 복사하세요.
7. **POESESSID (필수)**에 붙여 넣으세요. **값 표시**로 입력한 것을 볼 수 있습니다.
8. **저장**을 누르세요.

**cf_clearance (선택 사항)**는 사이트가 계속 브라우저 확인으로 응답할 때만 필요합니다. 그 값을 가져온 브라우저와 함께여야 작동하므로, **브라우저**에서 그 브라우저를 고르세요. **원격 TLS 에이전트**에서는 이 입력란이 보이지 않습니다. 거기에서는 필요 없습니다.

**사용 중인 프로필**은 정보일 뿐입니다. 바꿀 수 없습니다.

쿠키를 지우려면 입력란을 비우고 **저장**을 누르세요. 그 뒤에 거래 사이트에서 로그아웃하지 마세요. POESESSID가 무효가 됩니다. 브라우저를 닫는 것은 괜찮습니다.

쿠키는 이 PC와 이 Windows 계정에만 저장됩니다. 다른 PC에서는 다시 입력하세요.

<a id="check"></a>
## 쿠키 확인

**쿠키 확인**을 누르세요. 입력란을 저장하고 거래 사이트에 물어봅니다.

| 응답 | 의미 |
|---|---|
| "POETOKEN 을 받았습니다 — 쿠키가 유효합니다" | 모두 정상 |
| "Session confirmed" | 모두 정상(한국 렐름) |
| "POETOKEN not received" | 계속 진행할 수 있습니다. 거래가 안 되면 새 쿠키를 복사하세요. |
| "Session is invalid or expired" | 거래 사이트에 다시 로그인하고 새 POESESSID를 복사하세요 |
| "먼저 POESESSID를 입력하세요." | 입력란이 비어 있음 |

<a id="korean-realm"></a>
## 한국 렐름

한국 렐름 계정에만 해당합니다. 먼저 POESESSID만 시도하세요. 라이브 검색이 401로 응답하면:

1. 브라우저에서 `https://poe.kakaogames.com/trade`를 열고 로그인하세요.
2. F12를 눌러 "Network"를 열고 그 사이트로 보낸 요청 하나를 고르세요.
3. "Request Headers"에서 "Cookie"의 값 전체를 복사하세요.
4. **Full Cookie (Korean realm)**에 붙여 넣고 **저장**을 누르세요.

다른 모든 렐름에서는 이 입력란을 비워 두세요.

<a id="help"></a>
## 도움말

| 문제 | 해야 할 일 |
|---|---|
| **거래용 쿠키** 항목이 없음 | **소스**가 **브라우저 확장 프로그램**입니다. 쿠키가 필요 없습니다. |
| "세션 쿠키가 필요합니다" | POESESSID를 입력하고 **저장**을 누르세요 |
| 검색이 **연결 중...**에 머물거나, 만료된 세션으로 중지됨 | 거래 사이트에 다시 로그인하고 새 POESESSID를 복사하세요. 로그아웃이나 새 로그인이 이전 세션을 끝낼 수 있습니다. |
| HTTP 403 | 고른 브라우저에서 사이트의 브라우저 확인을 통과한 뒤, **cf_clearance (선택 사항)**를 포함해 새 값을 복사하세요 |
| "잘못된 계정" | 쿠키가 게임과 다른 계정의 것입니다. 올바른 계정에서 복사하세요. |
| 쿠키는 정상인데 아무것도 구매되지 않음 | [아무것도 구매되지 않을 때](POE1Fixer-KO#nothing-is-bought)를 보세요 |
| POESESSID를 누군가에게 보냈음 | 즉시 거래 사이트에서 로그아웃하고, 다시 로그인해 새 값을 입력하세요 |

[POE1Fixer 가이드로 돌아가기](POE1Fixer-KO) · [POE1Fixer용 Trade Bridge](POE1-Trade-Bridge-KO)
