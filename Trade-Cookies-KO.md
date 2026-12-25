# 거래 쿠키

이 페이지는 Path of Exile 2용 프로그램인 POE2Fixer와 TradeNode의 설명입니다. Path of Exile 1은 [POE1Fixer의 거래 쿠키](POE1-Trade-Cookies-KO)를 읽으세요.

[언어 선택](Home) · [사용 가이드](wiki_ko) · [거래 설정](wiki_ko#trade) · [TradeNode](TradeNode-KO)

쿠키를 쓰면 POEFixer가 거래 사이트 로그인을 이용할 수 있습니다. 거래할 게임 계정과 같은 계정에서 복사하세요. 쿠키 값은 다른 사람에게 알리지 마세요.

[방식 선택](#setup) · [쿠키 복사](#copy) · [그룹 POESESSID](#group-poesessid) · [한국 렐름](#korean-realm) · [도움말](#help)

<a id="browser-selection"></a>
<a id="setup"></a>
## 사용 방식 선택

| 사용 방식 | 입력할 것 |
|---|---|
| **브라우저 확장 프로그램** | 복사할 필요가 없습니다. 브라우저에서 거래 사이트에 로그인하세요. [Trade Bridge](Trade-Bridge-KO)를 보세요. |
| **내장 (tls-client)** | **거래 → 설정 → 거래용 쿠키**에 **POESESSID**를 입력합니다. **추가 쿠키**는 선택 사항입니다. |
| **원격 TLS 에이전트** | 같은 페이지에 **POESESSID**를 입력합니다. 에이전트는 POESESSID만 사용합니다. |
| TradeNode | 웹 패널에서 해당 계정의 **POESESSID**를 입력합니다. [TradeNode의 POESESSID](TradeNode-KO#tradenode-poesessid)를 보세요. |

**내장 (tls-client)**와 **원격 TLS 에이전트** 방식, 그리고 TradeNode에서는 검색 그룹도 자체 POESESSID를 가질 수 있습니다. [그룹 POESESSID](#group-poesessid)를 보세요.

<a id="how-to-get-them"></a>
<a id="copy"></a>
## 쿠키 복사와 입력

1. 데스크톱의 쿠키를 바꾸기 전에 실행 중인 거래를 중지하세요.
2. 내장 데이터 소스라면 **브라우저**에서 **Google Chrome** 또는 **Firefox**를 고르세요. 이 PC의 같은 브라우저에서 쿠키를 복사하세요.
3. 브라우저에서 공식 [PoE 2 거래 사이트](https://pathofexile2.com/trade)를 열고, 로그인하고, 브라우저 확인이 있으면 완료하세요.
4. F12를 누르세요. Chrome에서는 Application → Cookies, Firefox에서는 Storage → Cookies를 여세요. 다른 Path of Exile 사이트가 아니라 `pathofexile2.com`을 고르세요.
5. **POESESSID**를 찾아 **Value**를 선택하고 복사하세요. 그 값을 POEFixer의 **POESESSID** 입력란에 붙여 넣으세요. 쿠키 이름은 빼고 값만 복사하세요. Cookie 줄 전체를 붙여 넣어도 됩니다. 프로그램이 거기서 POESESSID를 꺼냅니다. 온전한 POESESSID가 없는 텍스트는 거부되고 저장된 값이 그대로 남습니다.
6. 다른 쿠키가 필요하면 **추가 쿠키**에 체크하고, 나타나는 입력란에 예를 들어 `name=value; name2=value2` 형식으로 입력하세요. 필요하면 여기에 `cf_clearance`를 포함할 수 있습니다.
7. 입력란 바깥을 클릭하세요. 변경 사항은 자동으로 저장됩니다. 눈 모양 버튼으로 입력한 것을 확인하세요.

쿠키 입력 양식에는 저장하거나 쿠키를 확인하는 버튼이 없습니다. **아직 저장되지 않음: 거래 작업이 진행 중입니다. 작업이 끝나는 즉시 변경 사항이 적용됩니다.**라고 나오면, 거래 작업이 끝날 때까지 기다리거나 거래를 중지하세요.

평소에는 **추가 쿠키**의 체크를 해제해 두세요. POESESSID는 필수이고 추가 쿠키는 선택입니다. 체크를 해제해도 저장한 글은 남지만 사용하지 않습니다. 붙여 넣은 쿠키에 다른 POESESSID가 들어 있으면 기본 **POESESSID** 입력란이 우선합니다. 추가 쿠키는 앱의 공용 세션에 적용되며, 자체 POESESSID가 있는 그룹은 각자의 세션을 유지합니다. **원격 TLS 에이전트** 모드에서 추가 쿠키는 앱이 직접 보내는 요청에만 적용되며, 에이전트는 POESESSID만 사용합니다.

<a id="group-poesessid"></a>
## 그룹 POESESSID

검색 그룹은 자체 POESESSID를 쓸 수 있습니다. 예를 들어 그룹마다 거래 계정을 하나씩 둘 수 있습니다. **내장 (tls-client)**, **원격 TLS 에이전트**, TradeNode에서 작동합니다. **브라우저 확장 프로그램**은 사용하지 않습니다. 항상 실행 중인 브라우저의 세션을 씁니다.

1. [쿠키 복사와 입력](#copy)처럼 그 그룹에 쓸 계정의 POESESSID를 복사하세요.
2. **거래 → 링크**에서 그룹의 슬라이더 버튼(**그룹 설정**)을 누르고 **POESESSID**에 값을 붙여 넣으세요. 입력란 바깥을 클릭하면 스스로 저장됩니다. 눈 모양 버튼은 값을 보여 주고, 지우개(**지우기**)는 값을 지웁니다.
3. 그룹 헤더에 열쇠가 나타납니다.

- 그룹의 라이브 검색과 매물 조회는 자체 POESESSID를 사용합니다. 구매는 항상 **거래용 쿠키**의 공용 POESESSID를 사용하므로 공용 값도 계속 필요합니다.
- **Memory (유저 모드)**에서는 그룹의 POESESSID가 구매하는 계정의 것이어야 합니다. 그룹은 전용 POESESSID로 아이템을 찾지만, 판매자에게 가는 이동에는 공용 POESESSID가 사용됩니다. 그룹이 다른 계정이면 거래 사이트가 HTTP 400 "Invalid query"로 이동을 거부하고 POEFixer가 모든 거래를 중지합니다. 그룹의 POESESSID를 지워 한 계정으로 검색하고 구매하게 하세요. 한 계정으로 검색하고 다른 계정으로 구매하는 것은 **패킷 (패킷 스나이프)**에서 됩니다. 이동이 게임을 통해 이루어지기 때문입니다.
- 자체 POESESSID가 없는 그룹은 공용 값을 씁니다. 자체 값을 가질 수 있는 그룹은 최대 10개입니다.
- 값을 바꾸면, 진행 중인 구매가 끝난 뒤 그룹의 실행 중인 검색이 새 값으로 스스로 다시 연결됩니다. 실행 중인 검색을 다른 POESESSID의 그룹으로 옮겨도 같은 방식으로 다시 연결됩니다.
- 거래 사이트가 그룹의 자체 POESESSID를 거부하면, 그 값을 쓰는 검색만 중지되고(그 POESESSID를 쓰는 모든 그룹), 그 그룹의 열쇠가 빨갛게 바뀌며 POEFixer가 메시지를 보여 줍니다. POESESSID가 공용 값과 같은 그룹은 공용 값으로 간주합니다. **구성 → 알림**에서 **거래 중지됨**을 켜 두면 Discord나 Telegram에도 메시지가 갑니다. 새 POESESSID를 복사해 **그룹 설정**에 붙여 넣고 그룹을 다시 시작하세요.
- 한국 렐름에서는 **추가 쿠키**에 체크하고 입력해 두면 모든 검색이 공용 쿠키를 사용하며 그룹 입력란은 비활성화됩니다.
- TradeNode에서는 그룹의 톱니바퀴(**Group settings**)에 같은 입력란인 **POESESSID for this group**이 있습니다. 그룹 헤더의 회색 열쇠는 그룹에 자체 POESESSID가 있다는 뜻이고, 빨간 열쇠는 거래 사이트가 거부해 그 그룹의 검색이 중지되었다는 뜻입니다. 패널의 **Notifications** 섹션에서 Discord, Telegram 또는 팝업으로 알림을 받을 수 있습니다(**A POESESSID was refused**).

<a id="korean-realm"></a>
## 한국 렐름

내장 데이터 소스에서 한국 거래 사이트가 POESESSID만으로는 거부하면 **추가 쿠키**에 체크하세요. 브라우저 개발자 도구에서 Network를 열고 한국 거래 사이트로 보낸 요청을 선택한 뒤, Request Headers → Cookie의 값 전체를 나타나는 입력란에 복사하세요. 기본 **POESESSID** 입력란도 채웠다면 그 값이 우선합니다.

<a id="checking-the-cookies"></a>
<a id="when-to-refresh"></a>
<a id="security"></a>
<a id="help"></a>
## 도움말

| 문제 | 해야 할 일 |
|---|---|
| 거래용 쿠키 항목이 없음 | 데이터 소스를 확인하세요. 브라우저 확장 프로그램 모드는 브라우저에서 로그인하므로 이 항목을 숨깁니다. |
| 거래 사이트가 세션을 거부하거나 401이 나옴 | 올바른 계정으로 다시 로그인하고 새 POESESSID를 복사하세요. 다른 Path of Exile 사이트가 아니라 `pathofexile2.com`에서 가져오세요. 그 뒤에 브라우저에서 로그아웃하지 마세요. 복사한 세션이 끝납니다. |
| 검색은 아이템을 찾는데 이동이 매번 HTTP 400 "Invalid query"로 실패함 | **Memory (유저 모드)**의 경우 검색의 그룹에 다른 계정의 POESESSID가 있는지 확인하세요. 있으면 **그룹 설정**에서 지우세요. 없으면 캐릭터가 검색의 리그에 있는지, 공용 POESESSID가 플레이하는 계정의 것인지 확인하세요. [그룹 POESESSID](#group-poesessid)를 보세요. |
| 새 POESESSID를 계속 다시 입력해야 함 | 거래 사이트가 스스로 세션을 끝냅니다. 게임 업데이트 뒤에 자주 그렇습니다. 정해진 시간은 없습니다. 브라우저에서 로그아웃해도 끝나며, `pathofexile2.com`이 아니라 www.pathofexile.com에서 복사해도 마찬가지입니다. **브라우저 확장 프로그램**은 복사할 것이 없습니다. |
| 검색에 **모니터링 중**이 표시되는데 "POESESSID refused"가 나옴 | Path of Exile 2의 거래는 `pathofexile2.com`으로 옮겨졌습니다. www.pathofexile.com의 값은 거부됩니다. `pathofexile2.com`에서 새로 복사해 기본 입력란(프로그램의 **거래용 쿠키**, TradeNode의 계정)과 자체 값이 있는 모든 그룹에 넣으세요. 프로그램의 구매는 항상 기본 입력란을 사용합니다. |
| 검색이 **연결 중...**에서 멈춤 | 새 POESESSID를 복사하세요. 그래도 안 되면 [검색이 연결 중에서 멈춰 있을 때](wiki_ko#search-does-not-connect)를 보세요. |
| 그룹의 열쇠가 빨간색 | 거래 사이트가 그 그룹의 POESESSID를 거부했습니다. 그 그룹이 쓰는 계정의 새 값을 복사해 **그룹 설정**에 붙여 넣은 뒤 그룹을 시작하세요. [그룹 POESESSID](#group-poesessid)를 보세요. |
| 내장 거래에 403 또는 브라우저 확인이 나옴 | 선택한 브라우저에서 사이트를 열어 확인을 완료한 뒤 쿠키를 새로 복사하세요. |
| 쿠키를 입력했는데 거래를 시작할 수 없음 | [거래 설정](wiki_ko#trade)과 계정 상태를 확인하세요. 쿠키가 캐릭터를 게임에 로그인시키지는 않습니다. |

[사용 가이드로 돌아가기](wiki_ko) · [Trade Bridge](Trade-Bridge-KO) · [추가 도움말](wiki_ko#help)
