# TradeNode 가이드

[언어 선택](Home) · [Trade Bridge](Trade-Bridge-KO) · [거래 쿠키](Trade-Cookies-KO)

이 페이지는 우리 서버에서 대신 거래해 주며 웹 패널에서 관리하는 서비스인 **TradeNode**에 대한 것입니다. PC의 POEFixer 프로그램에 대한 내용이 아닙니다. 프로그램에는 별도의 [가이드](wiki_ko)가 있습니다.

패널은 영어이므로, 모든 버튼과 메시지는 패널에 보이는 그대로 적었습니다.

<a name="contents"></a>

## 목차

| 하고 싶은 작업 | 바로가기 |
|---|---|
| TradeNode가 무엇이고 무엇을 하는지 알기 | [TradeNode란](#tradenode) |
| 처음부터 첫 구매까지 설정하기 | [첫 설정](#tradenode-first-setup) |
| 기능 켜고 끄기 | [원하는 기능 켜고 끄기](#tradenode-switches) |
| 결과 읽기 | [개요와 통계](#tradenode-overview) |
| 게임 계정 추가, 시작, 중지, 교체 | [게임 계정](#tradenode-accounts) |
| 계정을 바꿀 때 검색 유지하기 | [검색 내보내기와 가져오기](#tradenode-import) |
| 계정이 끊긴 이유 알기 | [스스로 다시 로그인](#tradenode-relogin) |
| 계정이 스스로 번갈아 작동하게 하기 | [일정](#tradenode-schedule) |
| 검색, 그룹, 필터 추가 | [검색과 그룹](#tradenode-searches) |
| 라이브 검색이 놓친 매물 잡기 | [Search refresh](#tradenode-search-refresh) |
| 구매품을 보관함에 넣기, 화폐 보충, 골드 확인 | [자동 보관과 골드](#tradenode-auto-stash) |
| 구매품을 내 상점에 등록, 보관함 들여다보기 | [상점 등록과 Show stash](#tradenode-shop) |
| Currency Exchange 주문 내기 | [Currency Exchange](#tradenode-exchange) |
| 먼 판매자에게서 더 빨리 구매 | [속도와 helper](#tradenode-regional) |
| 검색을 동시에 더 많이 실행 | [추가 IP](#tradenode-ips) |
| 구매가 실패한 이유 알기 | [Trade Logs](#tradenode-logs) |
| 구매가 이렇게 자주 실패하는 이유, 저녁에 더 그런 이유 알기 | [구매가 실패하는 이유](#tradenode-why-lost) |
| 인기 아이템을 놓치는 이유 알기 | [인기 아이템](#tradenode-popular-items) |
| helper를 쓰지 않은 이유 알기 | [helper 없이](#tradenode-no-helper) |
| 거래 다시 시작하기 | [거래 중지됨](#tradenode-stopped) |
| 계정 시작시키기 | [계정이 시작되지 않을 때](#tradenode-not-starting) |
| Discord나 Telegram으로 알림 받기 | [알림](#tradenode-notifications) |
| 결제, 갱신, 바우처 사용 | [Billing](#tradenode-subscriptions) |
| 웹 계정 보호 | [웹 계정 보안](#tradenode-security) |
| 지원팀 연락, 짧은 답변 읽기 | [업데이트, 지원, 질문](#tradenode-help) |

<a name="tradenode"></a>

## TradeNode란

TradeNode는 게임 캐릭터를 우리 서버에서 온라인으로 유지하며, Path of Exile 2와 Path of Exile 1에서 대신 구매합니다. 패널에서는 이 둘을 **POE2**와 **POE1**이라고 부릅니다.

- 설치할 것도, 실행할 게임 클라이언트도 없습니다. 웹 브라우저만 있으면 됩니다.
- 검색을 시작한 뒤에는 패널을 닫고 컴퓨터를 꺼도 됩니다.
- POEFixer 프로그램을 실행할 필요가 없으며, TradeNode를 쓰는 데 필요하지도 않습니다.
- 패널은 [poefixer.trade](https://poefixer.trade)에 있습니다.

캐릭터가 내 PC에서 온라인일 필요는 없습니다. 오히려 온라인이면 안 됩니다. TradeNode가 직접 계정에 로그인하며, 게임 계정은 한 번에 세션 하나만 쓸 수 있습니다.

게임마다 구독이 따로 있습니다. 구독 하나는 한 번에 게임 계정 하나를 실행합니다. 게임마다 구독이 있으면 POE2 계정 하나와 POE1 계정 하나가 동시에 실행됩니다.

<a name="tradenode-features"></a>

### TradeNode가 하는 일

이 모든 것은 우리 서버에서 실행됩니다. 컴퓨터를 끄고 게임을 닫아도 됩니다.

- 게임 계정에 로그인해 캐릭터를 온라인으로 유지합니다.
- 공식 거래 사이트의 라이브 검색을 지켜보고 새 매물마다 구매를 시도합니다. 캐릭터가 판매자에게 이동해 아이템을 사고 집으로 돌아옵니다.
- 먼 판매자에게서는, 가능한 경우 판매자 근처의 [helper](#tradenode-regional)를 통해 구매합니다.
- 구매품을 내 보관함이나 길드 보관함에 넣고, 보호한 가방 칸을 유지하며 거기에 화폐를 보충합니다([자동 보관](#tradenode-auto-stash)).
- 골드가 **Minimum gold** 아래로 떨어지면 멈춥니다.
- 모든 시도를 결과와 이유와 함께 [Trade Logs](#tradenode-logs)에 기록합니다.
- 저장한 계정이 시계에 따라 번갈아 작동하게 합니다([일정](#tradenode-schedule)).
- 구매와 문제를 Discord, Telegram 또는 패널로 알려 줍니다([알림](#tradenode-notifications)).
- POE2 전용: 구매품을 내 상점에 등록하고 [Currency Exchange](#tradenode-exchange) 주문을 냅니다.

![합계와 판매자 도시별 구매가 표시된 TradeNode 구매 통계](https://i.imgur.com/Ur6KgT3.png)

TradeNode는 구매를 약속할 수 없습니다. 언제든 다른 구매자가 먼저일 수 있습니다. 지출 상한이 없으므로 가격 제한은 검색 자체에서 설정하세요.

<a name="tradenode-does-not"></a>

### TradeNode가 하지 않는 일

- 거래만 합니다. 제작, 레이더나 기타 오버레이, 플러그인이 없고, 게임을 대신 플레이하지 않습니다. 그런 기능은 PC의 [POE2Fixer](wiki_ko)와 [POE1Fixer](POE1Fixer-KO) 프로그램에 있습니다.
- 프로그램의 Manual Buy 같은 기능은 없습니다. 검색을 시작한 뒤에 등록된 것만 구매하며, 이미 판매 중인 것은 구매하지 않습니다.
- 지출 상한이 없습니다.
- 프록시 설정이 없고, IP 주소의 위치를 고를 수 없습니다. 프록시는 필요 없습니다. 계정은 내 연결이 아니라 우리 서버에서 로그인합니다.
- 같은 게임의 계정 두 개는 동시에 거래할 수 없습니다.

<a name="tradenode-games"></a>

### POE2와 POE1의 차이

| 기능 | POE2 | POE1 |
|---|---|---|
| 검색과 POESESSID에 쓰는 거래 사이트 | pathofexile2.com | www.pathofexile.com |
| **Game realm** | 패널에 나열된 모든 렐름. **Texas (US)**에 **Best** 표시 | **Texas (US)** |
| 구매한 아이템을 내 상점에 등록 | 가능 | 불가 |
| **Show stash** | 가능 | 불가 |
| **Currency Exchange** 섹션 | 있음 | 없음 |
| **Force Teleport** | 있음 | 패널에서 제공할 때 |
| 구매품을 받을 수 있는 보관함 탭 | 지정한 탭 | 지정한 Normal, Premium, Quad 탭 |
| 길드 보관함 | 있음 | 패널에서 제공할 때 |

한 게임용으로 복사한 POESESSID는 다른 게임에서 작동하지 않습니다.

<a name="tradenode-switch-game"></a>

### POE2와 POE1 전환

패널은 한 번에 게임 하나를 보여 줍니다. 바꾸려면 **Overview**를 열고 **TradeNode game**에서 **POE2** 또는 **POE1**을 누르세요. 페이지 제목 옆의 배지가 선택한 게임을 보여 줍니다.

게임마다 구독이 있으면 그것으로 끝입니다. 각 게임의 계정은 따로 실행됩니다.

구독 하나는 한 번에 계정 하나를 실행합니다. 다른 게임으로 옮기려면:

1. 실행 중인 계정에서 **Stop & release**를 누르고 **Stopped**가 표시될 때까지 기다리세요.
2. **TradeNode game**에서 다른 게임을 고르세요.
3. **Game accounts**를 열고 그 게임 계정에서 **Start**를 누르세요. 구독은 스스로 옮겨 갑니다.

패널에 앞서 실행된 계정이 마지막 작업을 마치는 중이라고 나오면 몇 초 뒤 **Start**를 다시 누르세요. 메시지가 계속 나오면 [계정이 마지막 작업을 마치는 중](#tradenode-last-work)을 보세요.

[목차로 돌아가기](#contents)

<a name="tradenode-first-setup"></a>

## 첫 설정

필요한 것: 웹 계정, TradeNode 구독, 캐릭터가 있는 게임 계정, 그 계정의 **POESESSID**, 게임 안의 화폐와 골드.

<a name="tradenode-register"></a>

### 가입과 로그인

1. [poefixer.trade/account/register](https://poefixer.trade/account/register)를 여세요.
2. 이메일 주소와 10자 이상의 비밀번호를 입력하거나 **Continue with Google**을 누르세요.
3. 확인 이메일의 링크를 여세요. 24시간 동안 유효합니다.

주소를 확인하기 전에는 구매하거나, 게임 계정을 추가하거나 시작할 수 없습니다. 이메일이 오지 않으면 스팸 폴더를 확인한 뒤 패널에서 **Send the link again**을 누르세요.

로그인할 수 없으면 로그인 페이지의 **Forgot your password?**를 누르세요. 2단계 인증이 켜져 있으면 인증 앱의 코드나 복구 코드도 필요합니다.

이메일로 오는 링크는 1시간 동안 유효합니다. 그 링크로 새 비밀번호를 정하면, 아직 확인하지 않은 이메일 주소도 함께 확인됩니다. 그러면 이전 확인 이메일은 더 이상 필요 없습니다. 그 링크에는 "This link is no longer valid"라고 나오지만 무시해도 됩니다.

<a name="tradenode-prepare"></a>

### 게임 계정 준비

일반 게임 클라이언트에서 한 번 한 뒤 게임을 나오세요.

1. POE2: Ange에게서 직접 아이템 하나를 사세요. 이 첫 구매를 직접 하기 전까지 서비스의 모든 구매는 **Buy failed**로 끝납니다.
2. 퀘스트 아이템을 가방에서 빼세요.
3. 검색에서 지불에 쓰는 화폐를 가방에 넣거나, TradeNode가 보충할 수 있는 보관함 탭에 넣으세요.
4. 골드를 충분히 가지세요. 모든 구매에는 골드가 듭니다.
5. 캐릭터를 자기 은신처에 두세요.
6. 게임을 나오세요. 계정은 한 번에 세션 하나만 쓸 수 있습니다.

패널의 **Overview**에 POE2용 같은 체크리스트가 있습니다. 빠르게 구매하려면 [이 설정](#tradenode-fast-setup)도 따르세요.

<a name="tradenode-add-account"></a>

### 계정 추가와 시작

1. **Billing**을 여세요. **Subscription**에서 **Buy 30 days for POE2** 또는 **Buy 30 days for POE1**을 누르거나 [바우처를 사용](#tradenode-vouchers)하세요.
2. **Overview**에서 **TradeNode game**의 게임을 고르세요.
3. **Game accounts**를 여세요. **Add a game account**에 **Name**(나만 봄), **Game account email**, **Game account password**를 입력하세요. Steam을 통한 로그인은 할 수 없습니다. 게임 계정에 자체 이메일과 비밀번호가 있어야 합니다.
4. **Game realm**을 고르세요. POE2는 **Best**로 표시된 **Texas (US)**를 유지하세요. 미국 밖의 렐름은 구매가 훨씬 느려지며, 패널이 확인을 요청합니다.
5. **Save this password so the account can sign itself back in**의 체크를 유지하세요. 없으면 시작할 때마다, 그리고 세션이 끊길 때마다 비밀번호를 입력해야 합니다.
6. **Add account**를 누른 뒤 **Start**를 누르세요.
7. 카드에 **Code needed**가 표시되면 게임이 이메일로 보낸 코드를 **Sign-in code**에 입력하고 **Send the code**를 누르세요.
8. **Character needed**가 표시되면 플레이할 캐릭터를 누르세요.
9. **Online**이 될 때까지 기다리세요.

<a name="tradenode-first-search"></a>

### 첫 검색 추가

1. 같은 게임 계정의 **POESESSID**를 복사하세요. [복사 방법](Trade-Cookies-KO#copy)을 보세요. POE2는 pathofexile2.com에서, POE1은 www.pathofexile.com에서 복사합니다. 거기에 로그인한 상태를 유지하세요. 로그아웃하면 POESESSID가 쓸모없어집니다.
2. **Trade**를 열고 계정을 연 뒤, 헤더의 **POESESSID**에 값을 붙여 넣으세요. 입력란 바깥을 클릭하면 저장됩니다.
3. 거래 사이트에서 가격 제한이 있는 좁은 검색을 만들고 주소를 복사하세요.
4. **Trade**에서 **Add a search**(더하기 표시가 있는 돋보기)를 누르고, 주소를 **Live search address**에 붙여 넣은 뒤 **Save and close**를 누르세요.
5. [자동 보관](#tradenode-auto-stash)과 **Minimum gold**를 확인하세요. 새 계정은 자동 보관이 켜져 있고 어떤 보관함 탭이든 쓸 수 있으며, **Minimum gold**는 50,000입니다. 골드가 그보다 적으면 계정이 중지됩니다.
6. **Start this search**를 누르세요. **Monitoring**이 표시되면 작동하는 것입니다.
7. 첫 시도 후 **Trade log of this account**를 누르고 결과를 읽으세요.

검색 하나로 시작하세요. 구매가 되는 것을 확인한 뒤에 더 추가하세요.

[목차로 돌아가기](#contents)

<a name="tradenode-switches"></a>

## 원하는 기능 켜고 끄기

표에서 따로 말하지 않으면 설정은 스스로 저장됩니다.

| 기능 | 켜기 | 끄기 |
|---|---|---|
| 게임 계정 | **Game accounts** → **Start** | **Stop & release** |
| 검색 하나 | **Trade** → 해당 행의 **Start this search** | **Stop this search** |
| 계정이나 그룹의 모든 검색 | **Start every search of this account**, **Start every search in this group** | 하나라도 실행 중이면 같은 버튼 |
| 스스로 다시 로그인 | **Save this password so the account can sign itself back in**에 체크하고 **Attempts after a session drop**을 0보다 크게 설정 | **Attempts after a session drop**을 0으로 설정 |
| 일정 | **Game accounts** → **Schedule** → **Manual** 또는 **Auto**, **Save schedule** | **Off**, **Save schedule** |
| 화폐 필터 | **Edit this search** → **Enable currency filter** | 체크 해제 |
| 검색 하나의 Search refresh | **Edit this search** → **Also refresh this search** | 체크 해제 |
| 그룹의 전용 POESESSID | **Group settings** → **POESESSID for this group** | **Remove this group’s POESESSID** |
| 그룹의 전용 IP | **Group settings** → **Group IP** → **Auto** 또는 IP | **Common IP** |
| **Force Teleport** | 계정의 거래 설정에서 체크 | 체크 해제 |
| 자동 보관 | **Deposit the backpack into the stash after buying** | 체크 해제 |
| 보호 칸 | **Protected inventory slots**에서 칸 누르기 | 앞쪽 칸을 누르거나 **Clear all** |
| 보호 칸의 화폐 | 칸을 마우스 오른쪽 클릭(휴대전화는 길게 누르기) → 화폐 선택 → **Apply** | 오른쪽 클릭 → **Clear** |
| 골드 부족 시 중지 | **Minimum gold**를 0보다 크게 | 0 |
| 검색 하나의 상점 등록(POE2) | **Edit this search** → **List the bought item in my shop** | 체크 해제 |
| 그룹의 상점 등록(POE2) | **Group settings** → **Shop listing for this group** | 체크 해제 |
| 보관함 창(POE2) | 계정 헤더의 **Show stash** | 체크 해제 |
| Currency Exchange(POE2) | **Currency Exchange** → **Options** → **The rules run on this account**와 켜진 규칙 하나 이상. 처음에는 체크되어 있음 | 체크 해제 |
| 거래 없이 교환만(POE2) | **Start exchange only** | **Turn trading back on** |
| 구매한 helper | **Helpers** → **Use this helper for my purchases** | 체크 해제 |
| Super Helper 슬롯 | **Helpers** → **Use this slot for my purchases** | 체크 해제 |
| 구독 자동 갱신 | **Billing** → **Renew POE2 automatically from my balance**, POE1도 같음 | 체크 해제 |
| 추가 IP 자동 갱신 | 해당 IP의 **Auto-renew** | 체크 해제 |
| 이벤트 알림 | **Notifications** → Discord, Telegram 또는 팝업 열에서 이벤트에 체크 | 체크 해제 |
| 패널의 팝업 | **Show pop-ups on this panel** | 체크 해제 |
| 2단계 로그인 | **Settings** → **Set up authenticator** | **Turn off two-factor** |

구독에 포함된 helper에는 스위치가 없습니다. 스스로 사용됩니다.

[목차로 돌아가기](#contents)

<a name="tradenode-easy"></a>
<a name="tradenode-overview"></a>

## 개요와 통계

**Overview**는 패널의 첫 페이지입니다. **TradeNode game** 선택, 구독 상태, 설정 체크리스트(POE2), **Purchase statistics**가 있습니다.

**Purchase statistics**는 선택한 게임의 최근 15일을 다룹니다. 시도, 구매, 실패, 성공률, 평균 시간, 어디에서 구매했는지, 구매가 무엇을 통해 이루어졌는지, 지출, 날짜별 활동입니다.

집계 방식:

- 건너뛴 매물은 시도에 넣지 않습니다.
- 다른 TradeNode 고객이 먼저 산 구매는 내 실패로 세지 않습니다.
- 삭제한 계정도 여전히 포함됩니다.
- **Clear Trade Logs**로 지운 기록은 세지 않습니다.

패널은 스스로 갱신됩니다. 새로 고칠 필요가 없습니다.

메뉴: **Overview**, **Game accounts**, **Trade**, **Currency Exchange**(POE2), **Notifications**, **Billing**, **Helpers**, **Settings**, **Changelog**.

[목차로 돌아가기](#contents)

<a name="tradenode-accounts"></a>

## 게임 계정

게임마다 게임 계정을 10개까지 저장할 수 있습니다. 한 게임에서는 계정 하나가 캐릭터 하나로 실행됩니다. 두 개 이상이면 패널에 타일이 보이고, **Runs now**가 실행 중인 것을 표시합니다.

같은 게임의 계정 두 개는 구독이 두 개여도 동시에 실행되지 않습니다. 두 번째 구독은 다른 게임용입니다. 그러면 POE2 계정 하나와 POE1 계정 하나가 동시에 실행됩니다.

- 계정 추가: **Add a game account**를 다시 입력하세요.
- 다른 계정 실행: 실행 중인 계정에서 **Stop & release**를 누르고 **Stopped**를 기다린 뒤, 다른 계정에서 **Start**를 누르세요. 또는 [일정](#tradenode-schedule)을 쓰세요.
- 앞서 실행된 계정이 "is finishing its last work"(마지막 작업을 마치는 중)라며 다른 계정의 시작이 거부될 때: 10초 뒤 **Start**를 다시 누르세요. 2분이 지나도 거부되면 마지막으로 실행된 계정을 검색을 꺼 둔 채 다시 시작하고, **Online**이 되면 중지한 뒤, 원하는 계정을 시작하세요. [단계별 안내](#tradenode-last-work).
- 계정 교체: **Stop & release**를 누른 뒤 **Delete**를 누르세요. 저장된 로그인 정보도 함께 삭제됩니다. 이 게임에 다음으로 추가하는 계정은 그 설정, 그룹, 검색의 사본을 꺼진 상태로 가지고 시작합니다. POESESSID는 복사되지 않으니 새 계정의 것을 붙여 넣으세요. 시작하기 전에 검색의 리그를 확인하세요.
- 두 계정을 모두 유지하며 검색을 옮기기: [내보내서 가져오세요](#tradenode-import).
- 다른 캐릭터 플레이: 실행 중인 계정에서 **Choose a different character next time**을 누른 뒤 **Stop & release**와 **Start**를 누르세요. 패널이 어떤 캐릭터를 쓸지 묻습니다. 중지된 계정에서는 대신 **Account & session**의 **Character** 입력란을 비우세요.
- 이름, 렐름, 이메일, 비밀번호 바꾸기: 계정을 중지하고 **Account & session**을 여세요. 변경 사항은 스스로 저장됩니다. 저장된 계정은 거기에 아무것도 입력할 필요가 없습니다. **New game account email**과 **New password**는 항상 빈칸으로 표시되며, 비워 두면 저장된 값이 유지됩니다. **Name**만은 비워 둘 수 없습니다. 패널에 "Enter a name of 1–64 characters"가 나오면 페이지를 새로 고치세요. 저장된 이름이 다시 나타납니다. 그때까지는 **Start**가 거부됩니다.
- 저장한 비밀번호 삭제: 계정을 중지하고 **Forget the saved password**를 누르세요. 그 뒤에는 계정이 스스로 다시 로그인할 수 없습니다.

**Stop & release**가 아무것도 하지 않거나 버튼이 원래대로 돌아오면, 페이지를 새로 고치고 다시 누르세요.

<a name="tradenode-last-work"></a>

### 계정이 마지막 작업을 마치는 중

구독 하나는 한 번에 계정 하나를 실행하므로 계정에서 계정으로 옮겨 갑니다. 같은 게임의 내 계정들 사이에서도, 구독 하나로 두 게임을 모두 쓸 때는 POE2와 POE1 사이에서도 옮겨 갑니다. **Stop & release** 직후에는 패널이 다음 계정의 **Start**를 거부할 수 있습니다: "The account that used your subscription before is finishing its last work."(앞서 구독을 사용한 계정이 마지막 작업을 마치는 중입니다.) 어느 게임이든 마지막으로 실행된 계정을 뜻합니다.

몇 초 동안은 정상입니다. 10초 뒤 **Start**를 다시 누르세요. **Stop & release**를 눌렀을 때 구매가 진행 중이었다면 계정이 그 구매를 먼저 마치므로 조금 더 걸립니다.

2분이 지나도 거부되면:

1. **Trade**에서 마지막으로 실행된 계정의 **Stop every search of this account**를 누르세요. 그러지 않으면 계정이 **Online**이 되는 즉시 검색이 다시 구매를 시작합니다. 계정을 중지하고 10분이 지나면 검색은 저절로 꺼지니, 그때는 꺼 둔 채로 두세요. 다른 게임의 계정이면 먼저 그 게임을 고르세요: **Overview** → **TradeNode game**.
2. **Game accounts**에서 그 계정의 **Start**를 누르고 **Online**이 표시될 때까지 기다리세요.
3. **Stop & release**를 누르고 **Stopped**가 표시될 때까지 기다리세요.
4. 원하는 계정에서 **Start**를 누르세요. 메시지가 한 번 더 나오면 10초 뒤 **Start**를 다시 누르세요.

그래도 안 되면 두 계정의 이름을 적어 지원팀에 연락하세요.

<a name="tradenode-account-states"></a>

### 계정 상태

| 상태 | 의미 | 해야 할 일 |
|---|---|---|
| **Stopped** | 계정이 실행 중이 아닙니다. | **Start**를 누르세요. |
| **Starting** | 로그인 중입니다. 보통 1분 이내입니다. | 기다리세요. |
| **Code needed** | 게임이 이메일로 코드를 보냈습니다. | **Sign-in code**에 입력하고 **Send the code**를 누르세요. |
| **Character needed** | 게임이 플레이할 캐릭터를 묻습니다. | 캐릭터를 누르세요. 목록이 나타나는 데 몇 초 걸릴 수 있습니다. |
| **Password needed** | 비밀번호가 다시 필요하며 저장되어 있지 않습니다. | 입력하고 **Sign in**을 누르세요. |
| **Online** | 캐릭터가 게임 안에 있습니다. | 할 일 없음. 검색을 실행할 수 있습니다. |
| **Failed** | 로그인이나 세션이 실패했습니다. 카드에 이유가 표시됩니다. | 이유를 읽고 이메일, 비밀번호, 렐름을 확인한 뒤 **Stop & release**, 그다음 **Start**를 누르세요. |
| **Blocked** | 스스로 다시 시도하지 않습니다. 카드에 이유가 표시됩니다. | 이유를 해결하고 **Stop & release**, 그다음 **Start**를 누르세요. |
| **Out of touch** | 패널이 계정을 실행하는 서버와 연결을 잃었습니다. 마지막으로 알려진 상태가 보입니다. | 기다리면 스스로 돌아옵니다. 계속되면 지원팀에 연락하세요. |

카드의 **Recent activity**에는 일어난 일이 나열됩니다. **Session** 탭은 로그인과 접속 끊김을, **Trade**는 구매와 중지를 보여 줍니다. 거래, 시작, 중지에 대한 기록은 7일, 그 밖은 24시간 남습니다. **Clear**는 현재 탭만 비웁니다.

<a name="tradenode-relogin"></a>

### 스스로 다시 로그인

게임 세션이 끊기면 계정이 스스로 다시 로그인합니다. 매번 **Start**를 누를 필요가 없습니다. 가끔 끊기는 것은 정상입니다. 게임 서버가 세션을 끝내기도 하고, 판매자에게 가는 이동이 실패한 뒤에는 계정이 다시 로그인해야 할 수도 있습니다.

**Game accounts**의 계정 카드, **Automatic re-sign-in** 아래에 설정이 두 개 있습니다.

- **Attempts after a session drop**: 0~20, 처음에는 3. 0은 끄기입니다. 계정이 자주 오프라인이면 늘리세요.
- **Wait between attempts**: 3~120초, 처음에는 10.

저장한 비밀번호가 있어야 완전히 작동합니다. 게임이 코드나 캐릭터 선택을 요구하면 여전히 직접 해야 합니다. 카드에 표시되고 **Waiting for you** 메시지가 전송됩니다.

그동안 실행 중인 검색은 **Paused**로 기다립니다. 캐릭터가 10분 안에 게임으로 돌아오지 않으면 검색이 꺼지고 **Searches stopped** 메시지를 받습니다. 직접 다시 시작하세요. POE1에서는 계정이 스스로 다시 로그인하는 시간은 계산하지 않습니다.

스스로 돌아오지 않았나요? 카드의 **Recent activity** → **Session**을 열고 이유를 찾으세요.

| 이유 | 해야 할 일 |
|---|---|
| 모든 시도를 다 썼습니다. 횟수는 계정이 게임에 1분 동안 머문 뒤에야 다시 시작됩니다. | **Start**를 누르세요. **Attempts after a session drop**을 늘리세요. |
| **Attempts after a session drop**이 0 | 0보다 크게 설정하고 **Start**를 누르세요. |
| 비밀번호가 저장되지 않았거나, 코드나 캐릭터가 필요함 | 카드에서 답하세요. 비밀번호를 저장하세요. |
| 누군가 계정에 로그인함 | 거기에서 게임을 나가고 **Start**를 누르세요. |
| 게임이 로그인을 제한함 | 몇 분 기다린 뒤 **Start**를 한 번 누르세요. |
| 지역의 지형을 학습한 적이 없다는 문구 | 캐릭터가 서비스가 들어갈 수 없는 곳에 서 있습니다. 게임 클라이언트에서 자기 은신처로 옮기고, 게임을 나온 뒤 **Start**를 누르세요. |

이유가 보이지 않는데 계속 끊기면, 문구와 시각을 적어 지원팀에 연락하세요.

<a name="tradenode-play-yourself"></a>

### 계정을 직접 플레이하기

1. **Stop & release**를 누르고 **Stopped**를 기다리세요.
2. 플레이하세요. 검색은 **Paused**로 기다립니다.
3. 게임을 나온 뒤 **Start**를 누르세요.

계정이 10분 안에 게임에 돌아오면 검색이 이어집니다. 아니면 검색이 꺼지며 직접 다시 시작해야 합니다.

계정을 먼저 중지하지 않고 게임에 로그인하면, 게임이 TradeNode 세션을 끝내며 진행 중인 구매를 잃을 수 있습니다. 일정이 켜져 있으면 **Stop & release**는 다음 시간 창이 시작될 때까지만 유지됩니다.

[목차로 돌아가기](#contents)

<a name="tradenode-schedule"></a>

## 일정

**Game accounts**의 **Schedule** 카드는 선택한 게임의 계정을 매일 정한 시각에 시작하고 중지합니다. 시각은 브라우저의 시간대 기준입니다.

1. 모드를 고르세요. **Off**, **Manual**, **Auto**.
2. **Manual**: 계정의 **Add a window**를 누르고 **From**과 **To**를 고르세요. 시간 창은 30분 이상이며 자정을 넘길 수 있고, 계정당 6개까지 둘 수 있습니다.
3. **Auto**: 하루를 00:00부터 계정 수로 똑같이 나눕니다. 화살표로 순서를 바꾸세요. 계정을 빼려면 **Takes part**의 체크를 해제하세요.
4. **Save schedule**을 누르세요. 1분 안에 적용됩니다. **Undo changes**는 저장하지 않은 것을 버립니다.

계정은 **Ready** 표시가 있어야 합니다. **Sign in once first**가 표시되면: 비밀번호를 저장하고, 직접 **Start**를 누르고, 코드를 입력하고, 캐릭터를 고르고, **Online**을 기다린 뒤 중지하세요.

알아 두면 좋은 점:

- **Stop & release**는 다음 시간 창이 시작될 때까지 유지됩니다.
- 시간 창 동안에는 같은 게임의 다른 계정을 직접 시작할 수 없습니다.
- 빈 시간에 직접 시작한 계정은 다음 시간 창까지 실행됩니다.
- 구독이 하나면 POE1과 POE2의 시간 창이 겹칠 수 없으며, **Auto**는 하루 전체를 차지합니다.

<a name="tradenode-schedule-failed"></a>

### 예약한 로그인이 실패했을 때

**Scheduled sign-in failed** 메시지를 받습니다. 그 시간 창에서는 다른 것이 시작되지 않습니다. 다음 계정은 자기 시각에 시작합니다.

| 이유 | 해야 할 일 |
|---|---|
| 저장한 비밀번호 없음 | 계정 카드에서 비밀번호를 저장하세요. |
| 10분 안에 온라인이 되지 않음 | 카드를 여세요. 코드, 캐릭터, 비밀번호가 필요할 수 있습니다. 계정은 시간 창이 끝날 때까지 답을 기다립니다. |
| 로그인이 끝남 | 카드의 이유를 읽고 해결한 뒤 직접 **Start**를 한 번 누르세요. |
| 구독이 비활성이거나 동결됨 | [Billing](#tradenode-subscriptions)을 보세요. 이 이유로는 메시지가 오지 않으며, **Schedule** 카드에 표시됩니다. |
| 구독을 다른 게임이 사용 중 | 다른 게임 계정을 중지하거나, 시간 창이 겹치지 않게 하거나, 이 게임의 구독을 추가하세요. |
| 이전 계정이 아직 중지 중이었거나 서버가 받을 수 없었음 | 일정은 시간 창이 유지되는 동안 계속 시도합니다. 그래도 계정이 온라인이 되지 않으면 직접 **Start**를 누르세요. 반복되면 지원팀에 연락하세요. |

[목차로 돌아가기](#contents)

<a name="tradenode-searches"></a>

## 검색과 그룹

여기의 모든 것은 게임 계정 패널의 **Trade**에 있습니다. 버튼은 아이콘이며, 마우스를 올리면 이름이 보입니다. 설정은 스스로 저장됩니다.

<a name="tradenode-add-search"></a>

### 검색 추가와 시작

1. **Add a search**를 누르고 주소를 **Live search address**에 붙여 넣으세요.
2. 선택 사항: **Description**(나만 봄)과 **Group**.
3. **Save and close**를 누른 뒤 **Start this search**를 누르세요.

받아들이는 주소:

| 게임 | 주소 |
|---|---|
| POE2 | `https://pathofexile2.com/trade/search/poe2/<league>/<search>` |
| POE1 | `https://www.pathofexile.com/trade/search/<league>/<search>` |

- Path of Exile 2의 거래 사이트는 pathofexile2.com으로 옮겨졌습니다. 예전 사이트(www.pathofexile.com/trade2)에서 복사한 주소는 여전히 받지만, 거기의 POESESSID는 받지 않습니다. [POESESSID](#tradenode-poesessid)를 보세요.
- 주소의 리그는 캐릭터의 리그여야 합니다.
- 한 게임의 검색을 다른 게임의 계정에 추가할 수 없습니다.
- 패널이 주소가 너무 길다고 하면, 거래 사이트에서 필터를 일부 빼고 새 주소를 복사하세요.
- 검색은 캐릭터가 **Online**일 때만 시작됩니다.
- **Edit this search**는 편집, **Log for this search**는 시도 내역 보기, **Remove this search**는 삭제입니다.

검색은 좁게 유지하고 가격 제한은 거래 사이트에서 설정하세요. 지출 상한은 없습니다.

<a name="tradenode-same-item"></a>

### 두 검색이 같은 아이템을 찾을 때

서로 방해하지 않으며 두 번 구매하지 않습니다. 계정은 한 번에 아이템 하나를 쫓습니다. 아이템을 먼저 알린 검색이 이동을 시작하고, 다른 검색에서 온 같은 아이템은 무시합니다. 둘 중 하나를 삭제할 필요는 없습니다.

계정이 다른 구매로 바쁜 동안 나타난 아이템:

- POE2: 가장 새 것을 보관했다가, 몇 초만 지났다면 계정이 준비되는 즉시 시도합니다. 나머지는 건너뜁니다.
- POE1: 건너뜁니다.

따라서 검색을 적고 좁게 두면, 가장 원하는 아이템을 위해 계정이 비어 있게 됩니다.

<a name="tradenode-limits"></a>

### 검색 개수

- IP 주소 하나에서 동시에 20개, POESESSID 하나로도 20개의 검색이 실행됩니다. 구독에는 IP 주소 하나가 포함됩니다.
- 더 많이 실행하려면 그룹에 [추가 IP](#tradenode-ips)와 전용 POESESSID가 모두 필요합니다. 하나만으로는 소용없습니다.
- 계정 하나는 그룹을 100개까지 보관합니다. 그중 10개까지 전용 POESESSID를 가질 수 있습니다.
- 패널은 목록 아래에 계정이 보관할 수 있는 검색 수를 "… of … searches"로 보여 줍니다. 중지된 검색도 셉니다. 보관할 수 있는 수이며 동시에 실행되는 수가 아닙니다. 다 채울 필요는 없습니다. 좋은 검색 몇 개면 충분합니다. 한 계정은 검색을 180개까지 보관할 수 있습니다. 이미 더 많다면 모두 그대로 남지만, 새 검색은 180개 미만이 되어야 추가할 수 있습니다.
- 고객 한 명은 추가 IP를 최대 8개까지 가질 수 있습니다.

거래 사이트 자체도 POESESSID 하나당 라이브 검색을 약 20개까지 허용합니다. 같은 POESESSID로 브라우저에 열어 둔 라이브 검색도 그 자리를 차지하므로 닫으세요.

<a name="tradenode-poesessid"></a>

### POESESSID

계정 헤더의 POESESSID는 TradeNode가 로그인하는 것과 같은 게임 계정의 것이어야 합니다. 값만 복사하세요. [복사 방법](Trade-Cookies-KO#copy)을 보세요.

- POE2는 pathofexile2.com에서, POE1은 www.pathofexile.com에서 복사합니다.
- Path of Exile 2의 거래는 www.pathofexile.com에서 pathofexile2.com으로 옮겨졌습니다. 예전 사이트의 POESESSID는 더 이상 POE2에서 작동하지 않습니다. 검색이나 이동이 **POESESSID refused**로 끝납니다. pathofexile2.com에 로그인해 새로 복사하고, 계정 헤더와 전용 값이 있는 모든 그룹에 붙여 넣으세요.
- 저장하려면 입력란 바깥을 클릭하세요. 눈 모양 버튼은 저장된 값을 보여 줍니다. 입력란을 비우면 삭제됩니다.
- 복사한 브라우저의 거래 사이트에 로그인한 상태를 유지하세요. 거기에서 로그아웃하면 POESESSID가 끝납니다.
- 나중에, 예를 들어 게임 업데이트 뒤에 거래 사이트가 거부하면, 거기에 다시 로그인해 새로 복사하세요.

그룹은 다른 거래 계정의 전용 POESESSID를 가질 수 있습니다. **Group settings**를 열고 **POESESSID for this group**에 붙여 넣으세요. 그룹의 라이브 검색이 그것을 씁니다. 구매는 항상 로그인한 게임 계정이 합니다. **Remove this group’s POESESSID**는 지웁니다. 검색이 멈추게 되면 패널이 먼저 경고합니다.

그룹 헤더의 회색 열쇠는 전용 POESESSID가 있다는 뜻입니다. 빨간 열쇠는 거래 사이트가 거부했다는 뜻이니, 새 것을 붙여 넣고 그룹을 다시 시작하세요. [그룹 POESESSID](Trade-Cookies-KO#group-poesessid)도 보세요.

<a name="tradenode-groups"></a>

### 그룹

- **Add a group**은 그룹을 만듭니다. 이름은 서로 달라야 합니다.
- **Start every search in this group**은 그 안의 모든 검색을 시작합니다. 하나라도 실행 중이면 같은 버튼이 중지합니다.
- 검색을 그룹 헤더에 끌어 놓으면 옮기고, **Ungrouped**에 놓으면 그룹에서 뺍니다. 그룹은 손잡이를 끌어 순서를 바꿉니다.
- **Group settings**(톱니바퀴)에는 **Name**, **POESESSID for this group**, 추가 IP가 있으면 **Group IP**, **Shop listing for this group**(POE2), **Export group**, **Delete group and its searches**가 있습니다.
- 삭제는 한 번 더 묻습니다. **Delete group**은 그룹과 그 검색을 삭제하고, **Keep it**은 취소합니다.

<a name="tradenode-currency-filter"></a>

### 화폐 필터

1. **Edit this search**를 열고 **Enable currency filter**에 체크하세요. 처음에는 경고를 읽고 **I understand**를 누르세요.
2. 지불하는 화폐마다 **+ Add currency**를 누르세요. 8개까지 가능합니다.
3. **Min**과 **Max**를 정하세요. 0은 제한 없음입니다. 양 끝값도 포함됩니다.
4. 사용할 행마다 **Apply**에 체크하세요.

체크된 행이 없는 화폐로 가격이 매겨진 아이템은 구매하지 않습니다. 검색은 그런 제안도 계속 받으므로, 이 필터가 거래 사이트의 필터를 대신하지는 않습니다. 검색이 너무 넓으면 여전히 **Rate limited**가 될 수 있습니다.

이 필터는 판매자에게 이동하는 속도를 늦추지 않습니다. 가격은 제안과 함께 오고, TradeNode는 제안을 어차피 읽습니다. 다만 필터가 거르는 제안도 먼저 읽어야 하며, 그동안 같은 계정의 다음 제안은 기다립니다. 그러니 가격 한도는 거래 사이트의 검색에서도 설정하고, 이 필터는 안전장치로 두세요.

끄려면 **Enable currency filter**의 체크를 해제하세요.

<a name="tradenode-force-teleport"></a>

### Force Teleport

**Force Teleport**는 계정의 거래 설정에 있는 체크 상자입니다. 새 계정은 체크되어 있습니다. POE1에서는 제공될 때만 나타납니다. TradeNode에는 이 기능이 여전히 있습니다.

- **Off**(끔): 캐릭터가 일반 이동을 요청합니다. 게임이 다른 구매자가 이미 그 아이템을 구매 중이라고 답하면, 한 번 더 요청해 그래도 갑니다. 로그에는 **Travel requests: 2**가 표시됩니다.
- **On**(켬): 일반 요청 없이 처음부터 "그래도 이동"을 요청합니다.

따라서 그런 아이템은 두 경우 모두 시도합니다. 아이템이 내 것이 되는 것은 아닙니다. 보통은 첫 번째 구매자가 가져갑니다. 꺼도 아이템을 더 얻지는 못합니다. 우리 데이터에서는 차이가 없었습니다.

위험은 본인이 감수합니다. POEFixer 프로그램은 같은 기능에 대해 경고합니다. 게임 계정의 영구 밴으로 이어질 수 있습니다.

<a name="tradenode-search-refresh"></a>

### Search refresh

라이브 검색은 거래 사이트가 매물을 알리는 순간에만 그 매물을 알 수 있습니다. Search refresh를 켜면 TradeNode가 거래 사이트에서 Search를 누른 것처럼 검색을 스스로 반복하기도 합니다. 몇 초에서 1분 간격으로 반복하며, 방금 나타난 매물을 구매합니다.

- 한 번 더 보는 것이지 더 빨리 보는 것이 아닙니다. 라이브 검색은 계속 켜져 있고, 대부분의 매물은 여전히 라이브 검색이 먼저 압니다. Search refresh는 라이브 검색이 놓친 것을 잡습니다.
- 새 매물만 구매합니다. 최근 몇 분 안에 등록된 것입니다. 새로 고침을 시작할 때 이미 등록되어 있던 것은 건너뜁니다.
- 10분 넘게 중단되면(대기, 또는 계정이 게임 밖에 있을 때) 처음부터 다시 시작합니다. 중단된 동안 등록된 것도 건너뜁니다.
- 검색은 실행 중인 검색 20개 중 자기 자리를 그대로 씁니다. Search refresh는 자리를 더 차지하지 않습니다.
- 검색의 [화폐 필터](#tradenode-currency-filter)는 이런 매물에도 적용됩니다.

켜는 방법:

1. **Edit this search**를 여세요.
2. **Also refresh this search**에 체크하세요. 스스로 저장됩니다.
3. 검색과 계정이 중지되어 있으면 시작하세요. Search refresh는 캐릭터가 게임에 있는 동안 작동합니다.

거래 사이트가 검색을 반복할 수 있는 빈도를 제한하므로, IP 주소마다 검색 하나만 새로 고칠 수 있습니다.

- 그룹에 없는 검색과 전용 IP가 없는 그룹은 구독의 IP를 쓰므로, 새로 고치는 검색은 모두 합쳐 하나입니다.
- 전용 [추가 IP](#tradenode-ips)가 있는 그룹은 각각 하나를 더 가질 수 있습니다.
- 같은 IP의 다른 검색에서 스위치에 체크하면 Search refresh가 그 검색으로 옮겨 갑니다. 스위치 아래 줄에 지금 쓰고 있는 검색의 이름이 나옵니다.
- 얼마나 자주 확인할지는 거래 사이트가 알려 주는 제한에 따라 TradeNode가 정하고, 스스로 속도를 늦춥니다. 직접 설정할 수 없습니다.
- 같은 계정으로 브라우저에서 거래 사이트를 검색하면 같은 허용량을 씁니다. 그동안 확인이 느려집니다.
- 좁은 검색이 가장 잘 맞습니다. 확인할 때마다 그 검색의 최신 매물 100개만 보입니다.

새로 고치는 검색에는 상태 아래에 표시가 있습니다. 표시에 마우스를 올리면 더 자세히 읽을 수 있습니다. Search refresh가 기다리거나 실패하면 **Also refresh this search** 아래 줄에도 이유가 나옵니다.

| 표시 | 의미 | 해야 할 일 |
|---|---|---|
| "every 12 s", 초록색 | Search refresh가 대략 그 간격으로 확인하고 있습니다. 표시에는 마지막 확인, 찾은 새 매물 수, 구매한 수도 나옵니다. | 할 일 없음. |
| 같은 표시, 노란색 | 브라우저 탭 같은 다른 무언가가 거래 사이트에서 이 IP나 POESESSID의 검색을 쓰고 있습니다. 확인이 더 느립니다. | 이 계정을 쓰는 거래 사이트 탭을 닫으세요. |
| **Refresh** | 시작하는 중이거나, 검색이 중지되었거나, 계정이 게임 밖에 있습니다. | 검색과 계정을 시작하세요. |
| **Refresh paused** | 계정이 지금 구매할 수 없습니다. 또는 거래 사이트가 열 수 있는 매물 수를 제한하고 있어 라이브 검색이 먼저입니다. | 할 일 없음. 스스로 계속됩니다. |
| **Refresh waits** | 거래 사이트가 속도를 늦추라고 했습니다. 확인이 언제 이어지는지 표시에 나옵니다. | 기다리세요. 중지했다가 시작해도 줄지 않습니다. |
| **Refresh failed** | Search refresh가 작동하지 않습니다. 이유는 표시에 나옵니다. | 아래를 보세요. |

**Refresh failed**일 때, 표시에 나온 내용별 해결 방법:

- 거래 사이트가 이 검색을 받아들이지 않았거나 링크가 예전 형식입니다: 거래 사이트에서 링크를 열고, 거기에서 Search를 누른 뒤 새 주소를 **Live search address**에 붙여 넣으세요.
- 거래 사이트가 검색 요청을 거부했습니다: 스스로 다시 시도합니다. 계속되면 새 [POESESSID](#tradenode-poesessid)를 붙여 넣으세요.
- 거래 사이트가 검색 요청에 응답하지 않습니다: 스스로 다시 시도합니다.
- 검색이 연결되어 있지 않습니다: [검색 상태](#tradenode-search-states)에서 그 검색의 상태를 확인하세요.

같은 문제는 계정 카드의 **Recent activity** → **Trade**에도 기록되며, Search refresh가 사러 가는 새 매물도 하나하나 기록됩니다.

켤 수 없을 때는 스위치가 회색입니다. 이유는 그 아래 줄에 나옵니다.

- "Your trade node needs an update for search refresh": 내 계정의 서버를 업데이트하는 중입니다. 나중에 다시 시도하세요.
- "Search refresh is switched off for now": 당분간 모두에게 꺼 두었습니다. 선택한 내용은 유지되며 나중에 다시 작동합니다.
- "Search refresh is not available for Path of Exile 1 yet": 지금은 POE2에서만 작동합니다.

<a name="tradenode-import"></a>

### 검색 내보내기와 가져오기

검색은 게임 계정 하나에 속합니다. 다른 계정으로 옮기려면 거기에서 내보내고 여기에서 가져오세요. 직접 추가할 필요가 없습니다.

1. 예전 계정의 **Trade**에서 **Export all groups and searches**를 누르세요. 파일이 저장됩니다. 계정을 삭제하기 전에 하세요.
2. 새 계정에서 **Import searches**를 누르고 파일을 골라 **Import**를 누르세요.
3. 새 계정의 POESESSID를 헤더에 붙여 넣고, 전용 값이 있던 각 그룹에도 다시 붙여 넣으세요.
4. 리그를 확인한 뒤 검색을 시작하세요.

파일에는 그룹, 검색 주소, 설명, 화폐 필터가 들어 있습니다. POESESSID, 상점 등록, 그룹의 IP, 자동 보관 설정, 카운터는 들어 있지 않습니다.

- **Export group**은 그룹 하나만 저장합니다.
- **Import searches**는 붙여 넣은 텍스트도 받으며, POEFixer 자체의 내보내기가 복사하는 텍스트도 받습니다.
- 계정에 이미 있는 검색과 다른 게임의 검색은 건너뜁니다.
- 가져온 검색은 중지 상태입니다. 직접 시작하세요.
- 계정 한도를 넘게 되는 가져오기는 거부됩니다. 더 적게 가져오세요.

<a name="tradenode-counters"></a>

### 카운터

검색, 그룹, 계정마다 이동, 구매, 실패를 셉니다. 성공률은 구매 수를 이동 수로 나눈 값입니다. **Clear this search’s counters**와 **Clear these totals**는 초기화합니다. 두 번 누르세요. Trade Logs에는 영향이 없습니다.

<a name="tradenode-search-states"></a>

### 검색 상태

| 상태 | 의미 | 해야 할 일 |
|---|---|---|
| **Monitoring** | 검색이 라이브 상태로 매물을 기다립니다. | 할 일 없음. |
| **Buying** | 구매가 진행 중입니다. | 할 일 없음. |
| **Connecting** | 연결 중입니다. 여러 검색은 몇 초 간격으로 차례로 연결됩니다. | 기다리세요. |
| **Reconnecting** | 거래 사이트가 연결을 끊었습니다. | 기다리면 스스로 다시 연결됩니다. |
| **Paused** | 캐릭터가 게임에 없거나 막 돌아오는 중입니다. | 직접 중지했다면 계정을 시작하세요. 10분이 지나면 검색이 꺼집니다. |
| **Idle** | 검색은 켜져 있지만 거래가 보류되었거나 캐릭터가 게임 밖에 있습니다. | 검색 위의 배너를 읽으세요. [거래 중지됨](#tradenode-stopped). |
| **Waiting for a free slot** | 거래 사이트가 이 POESESSID의 라이브 검색을 하나 더 거부했습니다. | 브라우저 탭과 다른 프로그램에서 이 값을 쓰는 라이브 검색을 닫으세요. 검색은 스스로 시작합니다. |
| **Rate limited** | 거래 사이트가 속도를 늦추라고 했습니다. 대기는 최대 약 한 시간까지 갈 수 있습니다. | 기다리세요. 검색을 다시 시작해도 줄지 않습니다. 더 적고 좁은 검색을 쓰세요. |
| **POESESSID refused** | 거래 사이트가 POESESSID를 받아들이지 않았습니다. | 새로 복사해 헤더나 그룹에 붙여 넣고 검색을 다시 시작하세요. |
| **No POESESSID** | 계정에도 그룹에도 없습니다. | 붙여 넣으세요. |
| **Search not found** | 거래 사이트가 이 검색을 모릅니다. 리그가 끝난 뒤에 흔합니다. | 브라우저에서 주소를 열어 보세요. 검색을 다시 만들고 새 주소를 붙여 넣으세요. |
| **Address unavailable** | 그룹의 IP 주소를 지금 사용할 수 없습니다. | **Group settings**에서 **Group IP**를 **Auto**나 다른 IP로 바꾸세요. 반복되면 지원팀에 연락하세요. |
| **Connection error** | 연결에 실패했습니다. | 기다리면 다시 시도합니다. 계속되면 지원팀에 연락하세요. |
| **Stopped** | 검색이 꺼져 있습니다. | **Start this search**를 누르세요. |

계정 위쪽의 단어가 전체를 요약합니다. **Buying**은 거래가 켜져 있다는 뜻이며, 지금 구매가 진행 중이라는 뜻은 아닙니다. **Held**와 빨간 **Stopped**에는 이유를 알려 주는 배너가 있습니다.

검색에 **Monitoring**이 표시되는데 아이템이 거의 오지 않으면: 거래 사이트에서 그중 하나를 일반 검색으로 열어 보세요. 새 아이템이 계속 나타난다면, 거래 사이트가 라이브 검색에 일부만 전달하는 것입니다. 가끔 모두에게 일어나는 일입니다. 검색을 켜 두면 스스로 끝납니다. 이럴 때 [Search refresh](#tradenode-search-refresh)는 IP마다 검색 하나를 한 번 더 살펴봅니다.

거래 사이트는 때때로, 흔히 하루 한 번 03:00 UTC 무렵에 라이브 검색을 다시 시작합니다. 그때 모든 검색이 함께 연결을 잃고 많은 검색에 약 한 시간 동안 **Rate limited**가 표시됩니다. 스스로 돌아옵니다. 새 POESESSID나 중지 후 다시 시작해도 줄지 않습니다.

[목차로 돌아가기](#contents)

<a name="tradenode-auto-stash"></a>

## 자동 보관과 골드

이 설정은 **Trade**에 있는 계정의 **Auto-stash** 블록에 있습니다. 변경은 계정을 중지하지 않아도 적용됩니다.

새 계정은 자동 보관이 켜진 상태로 시작합니다. 가방이 10%를 넘으면 보관하고, 탭 이름은 지정되어 있지 않으며, **Use any tab with room**이 선택되어 있습니다. 따라서 직접 탭을 지정하기 전까지는 구매품이 어느 탭에든 들어갈 수 있습니다. 이전에 이 게임의 계정을 삭제한 적이 있다면, 새 계정은 대신 그 계정의 설정을 가집니다.

<a name="tradenode-stash-setup"></a>

### 자동 보관 켜기

1. **Deposit the backpack into the stash after buying**에 체크하세요.
2. **Deposit when the backpack is over**를 10~80% 사이로 정하세요.
3. **Deposit into**에서 **Your own stash** 또는 **The guild stash**를 고르세요.
4. **Deposit into these stash tabs**에 사용할 순서대로 탭 이름을 추가하세요. 목록마다 20개까지입니다. 게임에 적힌 대로 입력하세요.
5. **When the target tabs are full**에서 **Stop and tell me** 또는 **Use any tab with room**을 고르세요.

캐릭터는 구매할 때마다 집으로 갑니다. 보관은 거기에서 이루어집니다.

끄려면 첫 번째 상자의 체크를 해제하세요. 그러면 구매품은 가방에 남고, 다음 아이템을 넣을 자리가 없으면 거래가 중지됩니다.

설정이 두 개 더 있습니다.

- **Wait between items**: 보관 이동 두 번 사이의 시간, 30~1000 ms, 처음에는 100. 100으로 두세요. 구매 자체를 늦추지는 않지만, 계정이 아이템을 보관하는 동안에는 아무것도 구매하지 않으므로 값을 늘리면 시간이 더 듭니다. 값을 줄여도 아끼는 시간은 아주 적습니다.
- **Give a purchase this long to confirm**: 1~60초, 처음에는 10. 판매자 상점이 열리기를 기다리는 시간도 제한하며, 이 시간은 3초보다 짧아지지 않습니다. 자동 보관이 꺼져 있어도 적용됩니다. 구매가 `purchase_timeout`으로 끝나고 연 행의 **Buy attempts**가 1 이상이면 늘리세요. 상점이 아예 열리지 않았다면 시간을 늘려도 소용없습니다.

<a name="tradenode-protected-cells"></a>

### 가방에 화폐 유지하고 보충하기

보호 칸은 절대 보관함에 넣지 않습니다. 검색에서 지불에 쓰는 화폐에 사용하세요.

1. **Protected inventory slots**에서 칸을 누르세요. 그 칸과 그 앞의 모든 칸이 세로줄 순서로 보호됩니다. 48칸까지이며, 오른쪽 아래 12칸은 구매품을 위해 항상 비워 둡니다.
2. POE1에서는 먼저 보충 탭을 지정하세요(4단계).
3. 보호 칸을 마우스 오른쪽 버튼으로 클릭하고(휴대전화에서는 길게 누르기), 목록에서 화폐를 고른 뒤 수량을 입력하고 **Apply**를 누르세요. 칸에 든 것이 이 수량보다 적으면 보충합니다. 0은 비었을 때만이라는 뜻입니다.
4. **Refill protected cells from**에서 보관함을 고르고, **Refill currency from these tabs**에 탭 이름을 지정하세요.

- 노란색: 칸이 화폐를 기다립니다. 초록색: 화폐가 있습니다.
- 가방에 있는 같은 화폐의 다른 묶음은 보충 탭으로 돌아갑니다.
- 그 칸 앞에 있으면서 아직 화폐가 없는 보호 칸에는 같은 화폐와 수량이 지정됩니다. 그중 하나를 화폐 없이 두어야 하면 오른쪽 클릭한 뒤 **Clear**를 누르세요.
- 화폐가 없는 보호 칸은 건드리지 않습니다. 남아 있어야 하는 퀘스트 아이템에 쓰세요. 거기에 들어온 다른 것도 남으며, 그런 칸을 하나만 덮는 아이템도 마찬가지입니다. 구매품이 보관되지 않는 흔한 이유가 이것입니다. 그러니 나머지 모든 보호 칸에는 화폐를 지정하세요.
- 화폐가 조금이라도 남은 칸은, 지정한 수량보다 적고 보충 탭에 더 없어도 거래를 중지시키지 않습니다. 칸이 비었고 어느 보충 탭에도 그 화폐가 없을 때에만 거래가 중지됩니다.
- 같은 창의 **Clear**는 칸의 화폐 지정을 지웁니다. **Clear all**은 모든 칸의 보호를 해제합니다.

<a name="tradenode-guild"></a>

### 길드 보관함

- 탭 이름이 정확히 일치해야 합니다.
- 길드 등급이 그 탭에 아이템을 넣고, 보충을 위해 꺼내는 것을 허용해야 합니다.
- 화폐 탭이나 에센스 탭처럼 한 종류의 아이템만 받는 탭은 보관에 쓰지 않습니다.
- **Use any tab with room**을 선택해도, 지정하지 않은 길드 탭에는 아이템이 절대 들어가지 않습니다. 지정한 탭이 가득 차면 내 보관함으로 갑니다.
- 길드 보관함에 넣은 것은 서비스가 되돌릴 수 없습니다. 길드의 다른 사람이 가져갈 수 있습니다.
- POE1: 화폐는 길드의 Currency 탭에서만 보충합니다. 길드 보관함을 쓸 수 없으면 거래가 중지되며, 대신 내 보관함에 넣는 일은 없습니다. 길드 선택지는 제공될 때만 나타납니다.

<a name="tradenode-poe1-tabs"></a>

### POE1의 보관함 탭

- 구매품은 Normal, Premium, Quad 탭에만 들어갑니다. 다른 종류는 절대 쓰지 않습니다.
- **Use any tab with room**을 선택하면 먼저 다른 Normal 탭, 그다음 Quad 탭을 씁니다. Premium 탭은 지정했을 때만 씁니다.
- 경고: 공개 탭은 거기에 들어온 것을 그 탭의 가격으로 판매에 올립니다. 그런 탭은 비공개로 바꾸거나 **Stop and tell me**를 고르세요.

POE2에서는 **Use any tab with room**이 아이템을 한 종류 전용 탭에 넣을 수 있습니다. 원치 않으면 **Stop and tell me**를 고르세요.

<a name="tradenode-gold"></a>

### 최소 골드

같은 블록의 **Minimum gold**는 마지막 골드를 지켜 줍니다. 처음에는 50,000입니다. 잔액이 그보다 적어지면 계정이 중지되고 메시지를 받습니다.

계속하려면 게임에서 캐릭터의 골드를 모은 뒤 **Start**를 누르거나, **Minimum gold**를 낮추고 **Start**를 누르세요. 0은 끄기입니다.

잔액이 알 수 없음으로 표시되면 서비스가 아직 기다리는 중입니다. 골드가 0이라는 뜻이 아닙니다.

[목차로 돌아가기](#contents)

<a name="tradenode-shop"></a>

## 상점 등록과 Show stash

둘 다 POE2에서만 작동합니다.

<a name="tradenode-shop-listing"></a>

### 구매품을 내 상점에 등록

Ange가 은신처에 있어야 합니다.

검색 하나: **Edit this search**를 열고 **List the bought item in my shop**에 체크한 뒤, 가격과 그 화폐를 정하고, 원하면 상점 탭 이름을 추가하고 **Save and close**를 누르세요.

그룹: **Group settings**를 열고 **Shop listing for this group**을 사용하세요. **Apply to these searches**에서 제외할 검색의 체크를 해제하세요. 자체 규칙이 있는 검색은 자기 규칙을 씁니다.

- 가격은 1~99,999,999의 정수입니다.
- 상점 탭 이름은 10개까지 지정할 수 있습니다. 순서대로 시도한 뒤, 자리가 있는 다른 상점 탭을 시도합니다.
- 모든 상점 탭이 가득 찼거나 등록에 실패하면 아이템은 보관함으로 갑니다.
- 게임은 등록한 아이템을 몇 분 동안 잠급니다.

등록을 그만두려면 같은 상자의 체크를 해제하세요. 이미 등록한 아이템은 상점에 남습니다.

아이템이 등록되지 않으면: Ange가 은신처에 있는지, 상점 탭에 자리가 있는지, 탭 이름이 일치하는지 확인하세요. **Notifications**에는 **Item listed in your shop**과 **Shop listing problems** 이벤트가 있습니다.

<a name="tradenode-show-stash"></a>

### Show stash

계정 헤더의 **Show stash**에 체크하세요. **Stash**, **Guild**, **Sale**이 있는 창이 열립니다. 탭을 고르면 안의 내용이 보입니다.

탭은 캐릭터가 은신처에 있고 다른 할 일이 없을 때만 불러옵니다. 구매가 우선이므로 시간이 걸릴 수 있습니다. 보기만 할 수 있으며, 패널에서는 아무것도 옮길 수 없습니다. 닫으려면 **Show stash**의 체크를 해제하세요.

[목차로 돌아가기](#contents)

<a name="tradenode-exchange"></a>

## Currency Exchange

**Currency Exchange** 섹션(POE2 전용)은 정한 규칙에 따라 게임 내 Currency Exchange에 주문을 내고, 체결된 것을 회수해 보관함에 넣습니다. 변경은 스스로 저장됩니다. POEFixer 프로그램에도 비슷한 페이지가 따로 있으며 [그 가이드](wiki_ko#currency-exchange)에 설명되어 있습니다. 둘은 설정을 공유하지 않습니다.

캐릭터는 Currency Exchange를 제공하는 NPC가 있는 은신처에 서 있어야 합니다.

<a name="tradenode-exchange-rules"></a>

### 규칙 만들고 시작하기

1. **Currency Exchange**에서 계정을 열고 **Add rule**을 누르세요.
2. 종류를 고르세요. **Sell**, **Buy**, **Flip**(사고, 들어온 것을 더 높은 가격에 판매).
3. 아이템과 **Paid in**(지불에 쓰는 것)을 고르세요.
4. **Amount per order**를 정하고, 원하면 **Limit per day**도 정하세요. 0은 제한 없음입니다. 한도는 실제로 거래된 양을 세며, 그날의 마지막 주문은 남은 만큼만 냅니다.
5. 가격을 정하세요. **Market percent** 또는 **Exact price**. 퍼센트에서는 **Lowest price**와 **Highest price**도 정할 수 있습니다.
6. Flip은 **Spread, %**를 정하세요. 0보다 커야 합니다. 판매할 때 붙는 최소한의 차익입니다. 시세가 올랐으면 더 비싸게 내놓습니다.
7. 선택 사항: **Add a time window**로 특정 시간에만 규칙을 실행합니다. 4개까지 가능합니다. 시간 창이 끝날 때 주문을 닫는 규칙은 마지막 15분(한 시간보다 짧은 시간 창에서는 더 짧게) 동안 아무것도 내지 않습니다.
8. 양식 아래의 문장을 읽으세요. 무엇이 주문될지 알려 줍니다. **Done**을 누르세요.
9. **Options**에서 **The rules run on this account**가 체크되어 있는지 확인하세요. 처음에는 체크되어 있습니다.

계정 하나에 규칙 30개까지 둘 수 있습니다. **Edit**는 규칙을 바꾸고, **Remove**에 이어 **Remove rule**은 삭제합니다. 이미 낸 주문은 목록에 남습니다.

아이템을 사지 않고 교환만 실행하려면 **Start exchange only**를 누르세요. 규칙을 켜고, 검색에서의 구매를 멈추고, 계정을 시작합니다. **Turn trading back on**은 구매를 되살립니다. 검색을 바꿔도 마찬가지입니다.

<a name="tradenode-exchange-options"></a>

### 옵션

| 옵션 | 하는 일 |
|---|---|
| **The rules run on this account** | 주 스위치. |
| **Run together with trade** | 켜짐: 구매 사이의 빈틈에 주문을 내며 구매가 우선. 꺼짐: 구매가 꺼져 있는 동안에만 규칙 실행. |
| **Check the market on a schedule** | 1분~24시간마다 시장 가격을 읽음. 처음에는 5분. |
| **Gold reserve** | 어떤 주문도 골드를 이 값 아래, 또는 **Minimum gold**에 50,000을 더한 값 아래로 내리지 않음. 처음에는 100,000. |
| **Daily gold limit** | 하루에 수수료로 쓰는 최대 골드. 0은 제한 없음. |
| **Slots to keep free** | 나에게 남겨 두는 주문 칸. |
| **Price guard, %** | 시장보다 이만큼 나쁜 주문은 내지 않음. 처음에는 10. |
| **Relist an order when the market moves** | 처음에는 꺼짐. 주문을 닫고 다시 냄. 주문을 닫으면 골드 수수료를 잃음. |
| **Also sell currency kept in protected cells** | 구매용으로 보관하는 화폐의 판매를 허용. |
| **Collect filled orders by itself** | 처음에는 켜짐. 꺼짐: 직접 **Collect**를 누름. Flip은 회수한 것만 팝니다. |
| **Also collect orders placed by hand** | 처음에는 켜짐. 게임에서 직접 낸 주문도 포함. |
| **Deposit right after collecting** | 처음에는 꺼짐: 아이템은 다음 보관함 방문을 기다림. |
| **Stash tabs, one per line, in order** | 결과가 가는 곳. 그다음 자동 보관 탭, 그다음 아무 탭. |

**Orders**에서 **Collect**는 체결된 것을 가져오고 **Close**는 주문을 끝냅니다. 닫은 주문의 골드 수수료는 돌려받지 못합니다. 여기나 게임에서 주문을 닫으면, 골드 수수료를 두 번 내지 않도록 그 규칙은 편집하거나 껐다가 켤 때까지 기다립니다.

<a name="tradenode-exchange-waiting"></a>

### 교환이 주문을 내지 않을 때

카드의 줄과 각 규칙의 단어가 이유를 알려 줍니다.

| 패널의 표시 | 해야 할 일 |
|---|---|
| The rules are switched off | **The rules run on this account**에 체크하세요. |
| No rule is on | 규칙을 켜거나 추가하세요. |
| Run together with trade is off | **Run together with trade**에 체크하거나 **Start exchange only**를 누르세요. |
| Waiting for the session | 계정을 시작하고 **Online**을 기다리세요. |
| Waiting: not in a hideout | 캐릭터가 은신처에 있어야 합니다. 거기에서 시작하세요. |
| No exchange NPC in the hideout | 게임에서 은신처에 NPC를 배치하세요. NPC가 서 있으면 거래소가 바로 계속됩니다. |
| No free order slot | 주문을 회수하거나 닫거나, **Slots to keep free**를 낮추세요. |
| Gold at the reserve | 골드를 더 모으거나 **Gold reserve** 또는 **Minimum gold**를 낮추세요. |
| Daily gold limit reached, Daily limit reached | 다음 날을 기다리거나 한도를 올리세요. |
| Price too far from the market | 가격이나 **Price guard, %**를 바꾸세요. |
| This price cannot be listed | 가격이나 수량을 조금 바꾸세요. |
| No market price yet | 다음 확인을 기다리거나 **Exact price**를 쓰세요. |
| Kept for purchases | 화폐가 보호 칸에 있습니다. **Also sell currency kept in protected cells**로 허용하세요. |
| No room in the backpack, No stash tab has room | 가방이나 보관함 탭의 공간을 비우세요. |
| Paused for a while | 기다리면 스스로 계속합니다. |
| You closed its order | 규칙을 편집하거나 껐다가 켜면 다시 주문을 냅니다. |
| Its order ended outside the exchange | 산 것을 직접 판 다음 규칙을 껐다가 켜세요. 구매부터 다시 시작합니다. |
| Waits for your open order on this pair | 그 주문을 닫거나 회수하면 규칙이 계속됩니다. |
| At this amount the sale would ask far more than the spread | 주문당 수량을 늘리세요. |
| Waiting for its items to be collected | **Orders**에서 **Collect**를 누르거나 **Collect filled orders by itself**에 체크하세요. |
| Its time window is about to end | 할 일이 없습니다. 규칙은 다음 시간 창에서 계속됩니다. |
| Paused by the service | 지금은 모두에게 교환이 꺼져 있습니다. 기다리세요. 규칙은 유지됩니다. |

브라우저 창 두 개에서 규칙을 바꾸면 패널이 어느 것을 유지할지 묻습니다. **Keep mine** 또는 **Use the saved rules**입니다.

[목차로 돌아가기](#contents)

<a name="tradenode-regional"></a>

## 속도와 helper

구매는 판매자의 은신처가 있는 게임 서버와의 짧은 대화입니다. 그 서버가 다른 대륙에 있으면 모든 단계가 더 오래 걸립니다.

**helper**는 지역의 게임 서버 근처에 둔 우리 서버입니다. 판매자가 멀리 있으면 판매자에게 가장 가까운 helper가 구매를 합니다. 누를 것은 없습니다.

- 구독에 포함된 helper는 두 게임 모두에서 스스로 사용됩니다.
- 그 순간 포함된 helper의 자리가 모두 찼거나, 판매자 근처에 helper가 없으면 메인 서버에서 구매합니다. 우선권은 누구에게도 없으며, 먼저 온 사람이 자리를 얻습니다.
- Personal helper가 있으면 고른 도시에 내 전용 자리가 있어 빈자리를 기다리지 않습니다.
- 메인 서버에 가까운 판매자에게서는 직접 구매합니다. 정상이며 더 느리지 않습니다.
- helper는 구매를 빠르게 할 뿐 보장하지 못합니다. 다른 구매자가 여전히 먼저일 수 있습니다.

속도를 위해 할 수 있는 것:

- **Game realm**을 **Texas (US)**로 유지하세요.
- 검색을 좁게 유지해, 필요 없는 아이템 때문에 계정이 바쁘지 않게 하세요.
- [가장 빠른 구매를 위한 설정 목록](#tradenode-fast-setup)을 따르세요. 무엇보다 화폐가 든 보호 칸과 길드 없음이 중요합니다.
- **Trade Logs**를 보세요. 행을 열면 각 단계의 시간이 보입니다.

<a name="tradenode-fast-setup"></a>

### 가장 빠른 구매를 위한 설정

구매할 때마다 캐릭터는 판매자에게 갔다가 집으로 돌아옵니다. 그 길에 게임이 불러올 것이 적을수록 구매가 빠릅니다. 빠른 구매에는 아래 설정이 꼭 필요합니다. 중요한 순서이며, 1번과 2번이 가장 중요합니다.

1. 화폐가 든 **Protected inventory slots**. 칸을 보호하고 검색이 지불에 쓰는 화폐를 지정하세요: [설정 방법](#tradenode-protected-cells). 그러면 아이템이 나타날 때 화폐가 이미 가방에 있습니다. 수량은 일부가 아니라 가득 찬 한 묶음으로 넣으세요.
2. 길드 없음. 캐릭터가 길드에 있으면 안 됩니다. 길드에 있으면 이동할 때마다 게임이 길드 보관함을 불러옵니다. 보관과 보충은 자기 보관함으로 하세요.
3. 보관함 탭은 되도록 적게. 아이템용 Quad 탭 하나와 화폐 탭 하나면 충분합니다.
4. 은신처의 NPC는 되도록 적게. Ange도 없어도 됩니다. Ange가 없는 은신처도 좋습니다. Ange는 Currency Exchange NPC이기도 하므로 [상점 등록](#tradenode-shop-listing)이나 [거래소](#tradenode-exchange)를 쓸 때만 필요합니다. 보관함은 남겨 두어야 합니다.
5. 친구 목록은 비워 두거나 되도록 적게.
6. 캐릭터에 장비를 착용하지 마세요. 가방에도 두지 마세요. 구매에 자리가 필요합니다.
7. 레벨이 낮은 캐릭터. 레벨은 낮을수록 좋습니다. TradeNode 전용으로 만든 별도 캐릭터가 가장 좋습니다.

<a name="tradenode-helpers"></a>

### 구매할 수 있는 helper

제공될 때는 **Billing**의 **Optional services**에 있습니다. 패널에 도시와 가격이 표시됩니다. POE2와 POE1 계정을 똑같이 지원합니다. 구매하기 전에 게임 계정을 추가하세요. Super Helper 슬롯에는 활성 구독도 필요합니다.

- **Personal helper**(**Service 1**, **Service 2** 탭): 고른 도시에서, 내 게임 계정만 쓰는 IP 주소로 나를 지원합니다. 도시마다 하나입니다. 30일은 **Ready**가 표시될 때 시작합니다. 설정에 30분까지 걸릴 수 있습니다. 정상이니 기다리세요. 설정할 수 없으면 가격이 잔액으로 돌아오고 한 시간 뒤 다시 시도할 수 있거나, 카드가 지원팀에 연락하라고 합니다.
- **Super Helpers**(**Best speed**): 도시에 있는 빠른 helper의 슬롯입니다. 결제하면 시작하고 30일 동안 유지됩니다. helper가 바쁘면 평소 방식으로 구매합니다.

그 도시에서의 구매는 포함된 helper 대신 구매한 것을 통해 이루어집니다.

메뉴의 **Helpers**에는 가진 것이 나열됩니다.

- **Use this helper for my purchases** / **Use this slot for my purchases**: 체크를 해제하면 사용을 멈추고, 체크하면 다시 사용합니다. 약 1분 걸립니다. 유료 기간은 계속 흘러갑니다.
- 한 도시에 Personal helper와 Super Helper 슬롯이 모두 있으면, 둘 중 어느 것을 쓸지 거기에서 고릅니다.
- **Add renewal to basket**: 30일 갱신하며 남은 시간에 더합니다. 결제는 **Billing**에서 마치세요.
- **Cancel service**(슬롯은 **Cancel**): 종료합니다. 환불은 없습니다.
- **Renew automatically from my balance**: 잔액이 충분하면 만료 24시간 전에 갱신합니다.

Personal helper를 교체하려면 **Billing** → **Optional services**를 열고 같은 도시의 **Replace my helper**를 누르세요. 새 것은 전액을 냅니다. 새 것이 준비될 때까지 이전 것이 작동합니다. 이전 것에 대한 환불은 없습니다.

| 상태 | 해야 할 일 |
|---|---|
| **Awaiting payment** | **Billing**에서 결제를 마치세요. |
| **Queued**, **Setting up** | 기다리세요. 결제한 일수는 아직 시작되지 않았습니다. |
| **Ready**, **Active** | 작동 중입니다. |
| **Grace** | 슬롯의 유료 기간이 끝났습니다. 24시간 더 작동합니다. 갱신하세요. |
| **Expired** | 더 이상 작동하지 않습니다. Personal helper는 잠깐 동안 갱신할 수 있으며 카드에 언제까지인지 나옵니다. 슬롯은 다시 구매해야 합니다. |
| **Needs attention** | 지원팀에 연락하세요. |
| **Ended**, **Cancelled**, **Deleted** | 없어졌습니다. 필요하면 새로 구매하세요. |

서비스를 구매할 수 없으면 패널이 이유를 알려 줍니다. 판매 일시 중지, 매진, 활성 구독 필요, 또는 곧 다시 열리는 도시입니다. 아무 말이 없으면 지원팀에 문의하세요.

<a name="tradenode-no-helper"></a>

### 구매에 helper가 쓰이지 않았을 때

흔히 정상이며 helper가 고장 났다는 뜻이 아닙니다. 이유:

- 캐릭터가 판매자의 은신처에 들어가기 전에 구매가 끝났습니다. 아이템이 이미 팔렸거나 은신처가 캐릭터를 들여보내지 않은 경우입니다. 이런 행에는 대시가, 이동 실패에는 **Node**가 표시됩니다. 많은 구매자가 원하는 아이템에서 가장 흔합니다. 거기에서는 helper가 아무것도 바꾸지 못합니다.
- 판매자의 문 앞에서 이동이 실패했습니다. 연 행의 **Hideout loading**에 `timeout` 또는 `failed`가 나옵니다. helper가 이동을 맡았더라도 그 행에는 **Node**가 표시됩니다.
- 판매자가 메인 서버에 가깝거나, 판매자 근처에 helper가 없습니다. 구매한 helper는 그 도시용이며, 그 나라의 모든 도시용이 아닙니다.
- 그 순간 포함된 helper의 자리가 모두 찼습니다.
- 내 helper가 꺼져 있거나, 아직 설정 중이거나, 몇 분 동안 점검 중입니다. **Helpers**를 보세요.
- 판매자가 서비스가 아직 모르는 새 게임 서버에 있습니다.

"go home after every purchase" 스위치는 더 이상 없습니다. 모든 계정이 그렇게 하며, helper를 쓰는 데 따로 할 일은 없습니다.

구매한 helper의 도시에서 helper가 **Ready**이고 사용 중인데도 구매에 계속 **Node**가 표시되면, **Case** 번호 두세 개와 함께 지원팀에 연락하세요.

[목차로 돌아가기](#contents)

<a name="tradenode-ips"></a>

## 추가 IP

추가 IP는 한 그룹의 검색 20개를 더 동시에 실행하게 해 줍니다. 그 그룹에는 전용 POESESSID도 필요하며, 없으면 IP는 아무것도 더하지 않습니다. 구매를 빠르게 해 주지 않습니다.

IP마다 POE2 검색 하나가 [Search refresh](#tradenode-search-refresh)도 쓸 수 있으므로, 전용 IP가 있는 그룹은 새로 고치는 검색을 따로 하나 가질 수 있습니다.

**Game accounts**의 **Additional IPs**에서 구매합니다. 패널에 "The IP address limit has been reached"가 나오면 모두 팔려 지금은 구매할 수 없습니다. 언제 다시 비는지는 아무도 알 수 없으니 나중에 확인하세요. 고객 한 명이 가질 수 있는 추가 IP는 최대 8개이며, 구독에 포함된 IP는 세지 않습니다.

1. **Game accounts**의 **Additional IPs**에서 **Buy an IP**를 누르세요. [잔액](#tradenode-balance)에서 결제합니다. **Billing** → **Optional services** → **Main Node**에서도 같은 것을 팝니다.
2. 준비될 때까지 기다리세요. 보통 몇 분입니다. 유료 기간은 그때 시작합니다. 설정할 수 없으면 가격이 잔액으로 돌아옵니다.
3. **Trade**에서 그룹의 **Group settings**를 여세요. **Group IP**를 **Auto** 또는 그 IP로 설정하세요.
4. **POESESSID for this group**에 그룹 전용 POESESSID를 붙여 넣으세요.
5. 그룹을 시작하세요.

IP는 게임 계정 하나가 아니라 웹 계정에 속합니다. 같은 게임의 다른 게임 계정으로 바꾸면, 먼저 그 계정을 시작한 뒤 그 그룹에서 IP를 고르세요.

<a name="tradenode-ip-blocks"></a>

### IP 블록

블록의 IP는 단일 IP와 똑같이 작동합니다. 결제만 다릅니다. 제공될 때는 여러 IP를 한 블록으로 묶어 팝니다. 패널에 크기와 가격이 표시됩니다. 블록은 통째로 갱신하고 해지합니다. 블록의 IP는 IP 3.1, IP 3.2처럼 번호 두 개로 표시됩니다. 각각 다른 그룹에 지정할 수 있습니다.

<a name="tradenode-ip-manage"></a>

### 게임, 갱신, 해지

- **Game**: **POE2**, **POE1**, **Split**. **Split**에서는 20개 검색 중 각 게임이 가질 수를 입력하고 **Save**를 누르세요. 패널이 이 변경으로 어떤 검색이 멈추는지 알려 줍니다.
- 구독이 하나면 IP는 구독이 쓰이는 게임을 지원합니다.
- **Auto-renew**는 만료 24시간 전에 잔액에서 결제합니다. 기간마다 한 번만 시도합니다. 잔액이 부족하면 IP는 갱신되지 않고 알림이 옵니다. 잔액을 충전하고 직접 **Renew**를 누르세요. 스위치는 다음 기간을 위해 켜진 채로 남습니다.
- **Renew**는 지금 한 기간을 더 결제하며 남은 시간에 더합니다.
- 만료 후에도 IP는 조금 더 작동합니다. 언제까지인지는 카드와 기간 종료 알림에 나옵니다. 그 기간에 갱신하면 새 기간은 이전 만료일부터 셉니다. 그 뒤에는 그룹이 공용 IP로 돌아가고, 거기에 들어가지 않는 검색은 중지됩니다.
- **Auto-renew**가 꺼져 있으면 만료 며칠 전에("Additional IP expires soon"), 그리고 자동 갱신이 실패했을 때와 기간이 끝났을 때 메시지가 옵니다. 이메일로 오며, [알림](#tradenode-notification-events)에서 **Billing and service problems**에 체크되어 있으면 Discord, Telegram, 패널 팝업으로도 옵니다.
- **Cancel**은 즉시 제거합니다. 환불은 없습니다.

IP가 계정에 반환되었다는 이유로 그룹의 검색이 중지되면: IP를 갱신하거나 구매하고, **Group IP**에서 고른 뒤 그룹을 시작하세요.

[목차로 돌아가기](#contents)

<a name="tradenode-logs"></a>

## Trade Logs: 구매가 실패한 이유

모든 시도는 아이템, 가격, 판매자, 결과, 시각과 함께 기록됩니다.

- **Trade log of this account**는 계정의 모든 시도를, **Log for this search**는 검색 하나의 시도를 엽니다.
- 계정 전체 로그에서는 행마다 그 시도가 나온 검색의 그룹과 설명이 표시됩니다. 거기에서 **Stop**으로 그 검색을 중지할 수 있습니다.
- **Status**로 걸러 보고, 정렬을 바꾸거나, 아이템, 판매자, 설명, 그룹으로 검색하세요. 시각은 UTC입니다.
- 기록은 15일 동안 보관합니다.
- 행을 누르면 열립니다. **Purchase cycle**은 각 단계의 시간을, **Reason**은 정확한 원인을, **Case**는 지원팀에 보낼 번호를 보여 줍니다.
- **Clear Trade Logs**에 이어 **Confirm clear**를 누르면 기록과 그것으로 만든 통계가 삭제됩니다. 되돌릴 수 없습니다.

<a name="tradenode-log-status"></a>

### 상태

| 상태 | 의미 |
|---|---|
| **Success** | 아이템을 구매했습니다. |
| **Unknown** | 구매 요청을 보냈지만 응답이 오지 않았습니다. 아이템이 구매되었을 수도 있습니다. 가방과 보관함을 확인하세요. |
| **In Demand** | 다른 구매자가 이미 아이템을 선점했습니다. |
| **Travel failed** | 캐릭터가 판매자의 은신처에 들어가지 못했습니다. 대부분 아이템이 이미 팔린 경우입니다. 아무것도 구매하지 않았고 지불도 없습니다. [인기 있는 아이템](#tradenode-popular-items)에서 흔합니다. |
| **Buy failed** | 캐릭터는 도착했지만 구매가 이루어지지 않았습니다. |
| **Skipped hideout** | TradeNode가 이 판매자의 은신처에서는 아직 구매할 수 없습니다. 시도로 세지 않습니다. |
| **Lost to buyer** | 다른 구매자가 먼저였습니다. |
| **Lost to TradeNode** | 다른 TradeNode 고객이 더 빨랐습니다. 우선권은 누구에게도 없습니다. 내 실패로 세지 않습니다. |
| **Item Gone** | 이동 전에 아이템이 팔렸거나 판매에서 내려졌습니다. |
| **Maintenance**, **Site Busy**, **Rate Limited** | 거래 사이트가 요청에 응답하지 않았습니다. 기다리세요. |
| **Not In Game**, **Unauthorized**, **Bad Query**, **Blocked** | 거래 사이트가 요청을 거부했습니다. 아래의 이유를 보세요. |
| **Skipped spend limit** | 나오지 않아야 합니다. TradeNode에는 지출 한도가 없습니다. 보이면 지원팀에 연락하세요. |

다른 구매자에게 아이템을 놓치는 것은 정상이며, 싸고 인기 있는 아이템에서 특히 그렇습니다. 설정의 잘못이 아닙니다. 수치는 [구매가 실패하는 이유](#tradenode-why-lost)에 있습니다.

<a name="tradenode-why-lost"></a>

### 구매가 실패하는 이유, 저녁에 더 많이 실패하는 이유

아래 수치는 우리 데이터에서 나온 것입니다. 2026년 12월 Path of Exile 2에서 **Force Teleport**를 켠 구매가 기준입니다. 결과를 약속하는 것은 아닙니다.

**실패는 대부분 선착순 경쟁에서 밀린 것입니다.** 10번 중 약 6번은 게임이 이동을 받아들였지만 캐릭터가 도착하기 전에 아이템이 팔렸습니다. 5번 중 약 1번은 이동을 요청하기도 전에 팔렸습니다.

**오후와 저녁에는 구매 실패가 더 많습니다.** 2026년 12월 19일부터 그렇고, 11:00~21:00 UTC 사이 어느 때입니다. 시간대는 날마다 다릅니다.

- 12월 21일부터는 이 시간대에 거래 사이트가 새 매물을 늦게 보냅니다. 보통은 매물이 올라온 지 1~2초 뒤에 옵니다. 피크 때는 절반이 5~10초 늦게 오고, 15초 이상 늦을 때도 있습니다.
- 12월 19일과 20일에는 대신 거래 사이트와 게임의 응답이 느렸습니다.
- 모든 계정과 모든 검색에 동시에 일어납니다. 매물이 TradeNode에 닿기 전에 생기는 일이라 어떤 설정으로도 바뀌지 않습니다. 계속 이럴지는 알 수 없습니다.

늦으면 이렇게 됩니다.

| TradeNode가 이동을 요청하는 시점 | 아이템이 이미 없는 비율 |
|---|---|
| 매물이 올라온 지 3~4초 뒤 | 100번 중 약 2번 |
| 8~11초 뒤 | 100번 중 약 20번 |
| 15초 뒤 | 절반 이상 |

그 시점에 아직 판매 중이면 구매 가능성은 한산한 시간대와 같습니다.

**은신처는 구매자 한 명만 들어가는 곳이 아닙니다.** 그런 규칙이 있다는 흔적은 찾지 못했습니다. 피크 때를 포함해 방문 3번 중 2번은 다른 플레이어가 2명 이상 있었습니다. 은신처에는 약 30명이 들어갑니다. 그 뒤에는 게임이 가득 찼다고 알립니다. 이런 일은 이동 약 2,000번 중 1번이었습니다.

**아이템 하나의 주인은 구매자 한 명입니다.** 게임은 처음 들여보낸 구매자에게 아이템을 잡아 둡니다. **Force Teleport**를 쓰면 다른 사람도 갈 수 있지만, 보통은 첫 번째 구매자가 가져갑니다.

**누가 먼저 도착하느냐가 결정합니다.** 도착했을 때 아무도 없으면 10개 중 약 9개를 구매했습니다. 다른 사람이 2명 이상이면 5번 중 약 1번, 10명을 넘으면 거의 없었습니다.

**사람이 몰리면 은신처가 안 열릴 수 있습니다.** 아주 인기 있는 아이템은 판매자의 은신처가 캐릭터를 아예 들여보내지 않을 때가 있습니다. 주로 많은 구매자가 한꺼번에 갈 때 그렇습니다. 지불은 없습니다. 어떤 설정으로도 바뀌지 않습니다.

**무엇을 검색하느냐가 가장 중요합니다.**

| 아이템 | 구매 성공 |
|---|---|
| 노리는 구매자가 적거나 매물이 많이 올라와 있음 | 10번 중 약 8번 |
| 아주 인기 있음 | 10번 중 3~4번 |
| 가장 유명한 것 | 10번 중 약 1번 |
| 평소 시세의 절반 아래 가격 | 10번 중 약 2번 |
| 평소 시세에 가까운 가격 | 10번 중 4~5번 |

가격이 비싼 것 자체는 불리하지 않습니다.

할 수 있는 일:

- 화폐를 충분히 준비하세요. 화폐 부족은 직접 고칠 수 있는 원인 중 유일하게 흔한 것입니다. 실패 100번 중 약 5번이지만, 일부 계정에서는 가장 큰 원인입니다. 이런 행에는 `send_failed`와 **Buy attempts** 1 이상이 표시됩니다. [보호 칸](#tradenode-protected-cells)을 보세요.
- 필요한 것만 검색하세요. 계정이 아이템 하나를 사러 가 있는 동안 다음 아이템은 기다리고, 1초마다 가능성이 낮아집니다. 검색이 많은 것 자체는 문제가 아닙니다. 필요 없는 아이템이 잡히는 것이 문제입니다.
- 찾는 사람이 적은 아이템의 검색을 추가하세요.

도움이 안 되는 것: **Force Teleport** 끄기, 팔린 아이템을 바로 다시 시도하기(잠시 뒤에 다시 나오는 일은 거의 없습니다), 먼 판매자 피하기(이동이 받아들여지면 멀어도 불리하지 않습니다).

<a name="tradenode-log-reasons"></a>

### 이유와 해야 할 일

연 행의 **Reason**에는 아래 코드 중 하나가 표시됩니다. Discord와 Telegram의 메시지는 같은 내용을 말로 씁니다. 예전 메시지는 더 짧았습니다. "The game refused the next step"은 `continue_refused`, "The game refused the trip to the seller"는 `whisper_refused`입니다.

고칠 것 없음:

| 이유 | 무슨 일이 있었나 |
|---|---|
| `continue_refused`, `item_gone` | 게임이 요청을 받았을 때 아이템이 이미 팔려 있어서 이동이 시작되지 않았습니다. 지불은 없습니다. 바로 다시 시도해도 소용없습니다. |
| `continue_refused`이고 **Travel request**가 13.5초 이상 걸림 | 판매자의 은신처가 제때 응답하지 않았습니다. 많은 구매자가 한꺼번에 갔을 수 있습니다. 지불은 없습니다. |
| `sold_before_entry` | 캐릭터가 가는 동안 다른 구매자가 아이템을 샀습니다. 지불은 없습니다. |
| `lost_to_other_buyer`, `not_found` | 캐릭터가 판매자의 상점에 도착했지만 아이템은 이미 누가 가져갔습니다. 지불은 없습니다. |
| `send_failed`이고 **Travel failed**, **Travel request** `ok` | 게임은 이동을 받아들였지만 판매자의 은신처가 캐릭터를 들여보내지 않았습니다. 주로 아주 인기 있는 아이템에서 많은 구매자가 한꺼번에 갈 때 생깁니다. 지불은 없습니다. |
| `send_failed`이고 **Travel failed**, **Travel request** `failed` | 요청을 보내지 못했습니다. 지불은 없습니다. |
| `purchase_timeout`이고 **Buy attempts** 0 | 캐릭터는 은신처에 있었지만 상점이 열리지 않았습니다. 지불은 없습니다. 확인 시간을 늘려도 소용없습니다. |
| `unlearned` | 판매자의 은신처를 TradeNode가 아직 모릅니다. 시간이 지나며 새 것을 학습합니다. |

확인해 볼 수 있는 것:

| 이유 | 원인 | 해야 할 일 |
|---|---|---|
| `send_failed`이고 **Buy failed**, **Buy attempts** 1 이상 | 가격을 낼 화폐가 부족했습니다. 게임이 아이템을 팔지 않았습니다. | 그 화폐를 보충 탭과 보호 칸에 더 넣거나, [화폐 필터](#tradenode-currency-filter)에서 **Max**를 설정하세요. |
| `send_failed`이고 **Buy failed**, **Buy attempts** 0 | 캐릭터는 상점에 도착했지만 지불 전에 구매가 중단되었습니다. 화폐 부족, 가방에 자리 없음, 또는 판매자가 매물을 바꾼 경우입니다. | 반복되면 화폐와 가방을 확인하세요. |
| `failed_after_5_attempts` | 구매 요청 다섯 번이 받아들여지지 않았습니다. | POE2: 게임 클라이언트에서 Ange에게서 직접 아이템 하나를 사세요. 화폐, 골드, 가방 공간을 확인하세요. |
| `purchase_timeout`이고 **Buy attempts** 1 이상 | 구매 요청을 보냈지만 게임이 제때 확인해 주지 않았습니다. | 가방을 보세요. 자리가 있는지 확인하세요. **Give a purchase this long to confirm**을 짧게 설정했다면 늘리세요. |
| `travel_timeout` | 게임이 제때 캐릭터를 은신처에 들여보내지 않았습니다. 많은 구매자가 같은 판매자에게 가거나 게임 서버가 느릴 때 생깁니다. | 인기 아이템에는 정상입니다. 싸고 평범한 아이템으로 가는 이동도 이렇게 끝나면 지원팀에 연락하세요. |
| `whisper_refused` | 이동이 시작되지 않았습니다. 대부분 캐릭터가 아직 바쁘거나 재접속 중이었고, 가끔은 아이템이 이미 팔린 경우입니다. 지불은 없습니다. | 한 시간 넘게 계속되면 계정을 중지했다가 다시 시작하고, 그래도 안 되면 지원팀에 연락하세요. |
| `session_lost` | 구매 중에 게임 세션이 끝났습니다. | 다른 곳에서 이 계정에 로그인하지 마세요. 계정 카드를 확인하세요. |
| `not_in_game` | 거래 사이트가 이 계정이 게임 안에 있다고 보지 않습니다. | POESESSID는 같은 게임 계정의 것이어야 합니다. 다시 복사해 붙여 넣으세요. 계정은 **Online**이어야 합니다. |
| `unauthorized` | 거래 사이트가 POESESSID를 거부했습니다. | 새로 복사해 붙여 넣으세요. |
| `rate_limited` | 짧은 시간에 요청이 너무 많아서 이번 것은 건너뛰었습니다. | 할 일 없음. 검색을 줄이거나 좁히면 도움이 됩니다. 같은 POESESSID를 다른 곳에서 쓰지 마세요. |
| `bad_query` | 거래 사이트가 검색을 받아들이지 않았습니다. | 거래 사이트에서 열어 리그를 확인하고 다시 추가하세요. |
| `cancelled_before_send` | 구매 전에 중지되었습니다. 나 또는 서비스가 검색이나 계정을 중지했습니다. 아무것도 구매하지 않았습니다. | 할 일 없음. |
| `cancelled_after_send` | 구매 요청을 보낸 뒤 중지되었습니다. | 가방과 보관함을 확인하세요. |
| `unknown_confirmation`, `unknown_ambiguous` | 구매 요청을 보냈지만 결과를 알 수 없습니다. 반복하지 않으므로 두 번 지불되지 않습니다. | 가방과 보관함을 확인하세요. |
| `ambiguous_duplicate` | 판매자에게 똑같은 아이템이 여러 개 있어 올바른 것을 구분할 수 없었습니다. 아무것도 구매하지 않았습니다. | 할 일 없음. |
| `maintenance`, `site_busy` | 거래 사이트가 점검 중이거나 과부하 상태입니다. | 기다리세요. |
| `blocked` | 거래 사이트가 요청 자체를 거부했습니다. | 잠시 기다리세요. 계속되면 지원팀에 연락하세요. |

POE2에서는, 매물을 지불하지 못한 뒤 계정이 5분 동안 같은 화폐로 그 가격 이상인 매물을 건너뜁니다. 지불할 수 있는 **Max**를 둔 [화폐 필터](#tradenode-currency-filter)가 이런 시도를 막아 줍니다.

<a name="tradenode-bought-not-found"></a>

### 로그에는 Success인데 아이템이 없을 때

**Success**는 아이템이 캐릭터의 가방에 들어온 것을 게임이 확인했다는 뜻입니다. 그다음 자동 보관이 보관함에 넣습니다. 찾는 방법:

1. 그 계정의 캐릭터로 게임에 접속해 보관함을 엽니다.
2. 보관함 검색에 아이템 이름을 입력하고 모든 탭을 살펴보세요. 로그에는 영어 이름이 표시됩니다. 게임이 다른 언어라면 아이템 이름이 다르므로, 옵션에 있는 단어로 검색하거나 로그의 그림을 보고 찾으세요. **Use any tab with room**이면 지정한 탭에 들어가지 않는 아이템은 다른 탭으로 갑니다. 활처럼 큰 아이템은 그 크기만큼 빈자리가 필요하므로, 작은 아이템과 다른 탭에 있을 수 있습니다.
3. 가방도 확인하세요. 길드 보관함에 넣도록 했다면 그곳도, **List the bought item in my shop**이 켜져 있다면 상점 탭도 확인하세요.

로그 행의 `4 [9, 8]`은 내 보관함이 아니라 판매자 보관함의 탭과 위치입니다.

어디에도 없다면 **Clear Trade Logs**를 누르지 마세요. 그 행을 열고 **Case**의 번호를 지원팀에 보내세요.

<a name="tradenode-log-details"></a>

### 연 행의 항목

| 항목 | 의미 |
|---|---|
| **Travel requests** | 게임에 이동을 요청한 횟수. 보통 1입니다. |
| **Buy attempts** | 구매 요청을 보낸 횟수. 0: 구매까지 가지 못했으므로 지불이 없습니다. |
| **Force teleport** | 옵션이 체크되어 있었는지. |
| **Continue sent** | 게임에 그래도 가겠다고 요청했는지. |
| **Send committed** | 구매 요청이 게임으로 나갔는지. |
| **Seller instance entered** | 캐릭터가 판매자의 은신처에 있었는지. |
| **Packet / delivery** | 시도가 어떻게 끝났는지. 이동 실패의 `cancelled`는 구매 전에 끝났다는 뜻이며, 누군가 취소했다는 뜻이 아닙니다. |

이동 요청 두 번은 정상이며 두 번의 구매가 아닙니다. 두 번 지불하는 일은 절대 없습니다. 두 경우에 생깁니다.

- **Force Teleport**가 꺼져 있고 게임이 다른 구매자가 이미 그 아이템을 구매 중이라고 답한 경우. 그러면 계정이 그래도 가겠다고 한 번 더 요청합니다.
- POE2: 아이템이 너무 새것이라 게임이 아직 몰랐던 경우. 그러면 잠시 뒤 한 번 더 요청합니다. **Force Teleport**가 켜져 있어도 생깁니다.

<a name="tradenode-popular-items"></a>

### 인기 아이템은 자주 놓칩니다

많은 사람이 원하는 아이템이나 평소 시세보다 훨씬 싼 아이템은 같은 순간에 아주 많은 구매자가 봅니다. 게임이 처음 들여보낸 사람이 가져갑니다. 그래서 이런 아이템에서 **Travel failed**, **In Demand**, **Lost to buyer**는 정상입니다. 우리 데이터에서 구매 성공은 가장 유명한 아이템이 10번 중 약 1번, 그 밖의 아주 인기 있는 아이템이 10번 중 3~4번, 평소 시세의 절반 아래인 아이템이 10번 중 약 2번이었습니다.

가격이 비싼 것 자체는 불리하지 않습니다. 어떤 설정으로도 인기 아이템 경쟁에서 무조건 이길 수는 없습니다. helper는 이동이 시작된 뒤의 부분만 빠르게 할 수 있습니다.

아무것도 바꾸지 않았는데도 어떤 날, 특히 오후와 저녁에는 훨씬 나빠집니다. 그 때문에 설정을 바꾸지 마세요. [구매가 실패하는 이유, 저녁에 더 많이 실패하는 이유](#tradenode-why-lost)를 보세요.

모든 것이 작동하는지 시험하려면, 아무도 서두르지 않는 싼 아이템의 검색을 추가하세요. 구매되면 계정은 정상입니다. 그런 아이템으로 가는 이동도 하루 종일 실패하면 **Case** 번호 몇 개와 함께 지원팀에 연락하세요.

더 많이 사려면, 찾는 사람이 적은 아이템의 검색을 쓰세요.

<a name="tradenode-no-purchases"></a>

### 구매가 전혀 없을 때

이 목록을 위에서부터 확인하세요.

1. **Game accounts**: 계정이 **Online**입니다. 아니면 [계정이 시작되지 않을 때](#tradenode-not-starting)를 보세요.
2. **Trade**: 검색 위에 배너가 없습니다. 있으면 [거래 중지됨](#tradenode-stopped)을 보세요.
3. 검색에 **Monitoring**이 표시됩니다. 아니면 [검색 상태](#tradenode-search-states)를 보세요.
4. 거래 사이트에서 검색을 열어 보세요. 거기에 새 아이템이 나타나지 않으면 살 것이 없는 것이니 범위를 넓히세요. 거기에는 나타나는데 여기에는 안 나타나면 [검색 상태](#tradenode-search-states)를 보세요.
5. 검색의 리그가 캐릭터의 리그입니다.
6. [화폐 필터](#tradenode-currency-filter)가 켜져 있으면, 판매자가 요구하는 화폐의 행에 체크가 되어 있습니다.
7. **Trade Logs**가 비어 있지 않습니다. 그렇다면 위의 이유를 읽으세요. 시도가 멈췄다면 아래를 보세요.
8. 모든 구매가 실패합니다: POE2에서는 Ange에게서 직접 아이템 하나를 산 뒤 화폐와 골드를 확인하세요.

**전에는 시도가 많았는데 지금은 전혀 없습니다.** 계정은 **Online**이고 배너도 없으며 검색에 **Monitoring**이 표시되는데, **Trade Logs**에 10~15분 동안 시도가 하나도 없는 경우입니다. 이때는 계정에서 **Stop & release**를 누르고 **Stopped**가 표시될 때까지 기다린 뒤 **Start**를 누르세요. 여기서는 검색을 바꾸거나 POESESSID를 다시 붙여 넣어도 대개 도움이 되지 않습니다. 그 뒤에도 시도가 없으면 계정 이름과 마지막 시도의 시각을 적어 지원팀에 연락하세요.

이 모든 것이 맞는데도 구매하지 않으면, 실패한 구매의 **Case** 번호와 함께 지원팀에 연락하세요.

<a name="tradenode-log-stages"></a>

### 단계, 장소, 시간

단계: **Listing fetch**, **Travel request**, **Hideout loading**, **Seller window**, **Buy**.

판매자의 도시 아래에서 행은 구매가 무엇을 통해 이루어졌는지 보여 줍니다.

| 값 | 의미 |
|---|---|
| **Helper** | 구독에 포함된 helper. |
| **Your helper** | 내 Personal helper. |
| **Your helper slot** | 내 Super Helper 슬롯. |
| **Node** | 내 계정을 실행하는 메인 서버. |
| 대시 | 장소를 고르기 전에 시도가 끝났습니다. |

[목차로 돌아가기](#contents)

<a name="tradenode-stopped"></a>

## 거래가 중지되었을 때 할 일

**Trade**를 열고 검색 위의 배너를 읽으세요.

- "Trading stopped"로 시작하는 빨간 배너는 보관함에서 온 것입니다. 원인을 해결하고 **Resume**을 누르세요. 바꾼 자동 보관 설정을 저장해도 거래가 이어집니다.
- 노란 배너는 거래가 보류되었다는 뜻입니다. 원인이 사라지면 스스로 끝납니다.
- 계정 자체가 중지된 경우: [계정이 중지됨](#tradenode-account-stopped)을 보세요.

무언가를 고치려고 게임에 들어갈 때는 먼저 **Stop & release**를 누르고, 끝난 뒤 **Start**를 누르세요. 배너가 남아 있으면 **Resume**을 누르세요.

<a name="tradenode-stash-stops"></a>

### 보관함 때문에 중지

| 배너의 내용 | 해야 할 일 |
|---|---|
| The backpack has no room for the item being bought. | 자동 보관이 꺼져 있습니다. 켜거나, 게임에서 가방을 비우고 **Resume**을 누르세요. |
| Every target tab is full. | 대상 탭 하나를 비우거나 다른 탭 이름을 추가하세요. |
| No stash tab would take the items. | 공간을 비워도 소용없을 수 있습니다. 지정한 탭이 일반 탭인지, 길드 등급으로 아이템을 넣을 수 있는지 확인하세요. 다른 탭을 지정하세요. |
| The stash could not be used. | 탭 이름과 보호 칸을 확인하고 **Resume**을 누르세요. |
| The refill currency ran out. | 보충 탭에 화폐를 넣고 **Resume**을 누르세요. |
| The auto-stash settings cannot be applied. | 배너에 설정 이름이 나옵니다. 아래를 보세요. |
| An item was left held on the cursor. | **Resume**은 소용없습니다. **Stop & release**를 누른 뒤 **Start**를 누르세요. |
| A stash action had no effect in the game. | **Resume**을 누르세요. 다시 멈추면 **Stop & release** 뒤에 **Start**를 누르세요. |
| Auto-stash could not finish in five visits. | 가득 찬 탭과 가방의 퀘스트 아이템을 확인하고 **Resume**을 누르세요. |
| An item in the backpack is unknown to the size table of this build. | 게임에서 그 아이템을 가방에서 빼고 **Resume**을 누르세요. 지원팀에 아이템 이름을 알려 주세요. |
| The stash phase was cancelled. | **Resume**을 누르세요. |
| The stash phase sent more packets than one visit allows. | **Resume**을 누르세요. 반복되면 지원팀에 연락하세요. |
| A packet the deposit needs is not known to this build. | 직접 고칠 수 없습니다. 지원팀에 연락하세요. 해결될 때까지 자동 보관을 꺼 둘 수 있습니다. |
| No cause was reported. | **Resume**을 누르세요. 반복되면 **Stop & release** 뒤에 **Start**를 누르세요. |

"settings cannot be applied"의 의미:

| 세부 내용 | 해야 할 일 |
|---|---|
| No target tab is named | **Deposit into these stash tabs**에 탭을 추가하거나 **Use any tab with room**을 고르세요. |
| No guild target tab is named | **Deposit into these guild stash tabs**에 탭을 추가하세요. |
| None of the target tab names matches | 게임에서 탭 이름을 다시 복사하세요. **Deposit into**에서 올바른 보관함을 골랐는지 확인하세요. |
| None of the currency source tab names matches | **Refill protected cells from**과 그 탭에 대해 같은 방법을 쓰세요. |
| The protected cells do not fit | **Clear all**을 누르고 칸을 다시 고르세요. |

가방의 퀘스트 아이템은 보관을 계속 멈추게 할 수 있습니다. 게임에서 빼거나, 그 칸을 보호하고 화폐를 지정하지 마세요.

<a name="tradenode-holds"></a>

### 거래 보류

| 원인 | 해야 할 일 |
|---|---|
| POESESSID 없음 | 계정 헤더에 붙여 넣으세요. |
| 거래 사이트가 POESESSID를 거부함 | 새로 복사해 붙여 넣고 검색을 다시 시작하세요. |
| 켜진 검색 없음 | 검색을 시작하세요. |
| 거래 사이트가 계정이 게임에 로그인하지 않았다고 함 | 계정이 **Online**이 될 때까지 기다리세요. 그다음 같은 게임 계정의 POESESSID를 복사해, 값이 같더라도 다시 붙여 넣으세요. |
| 거래 사이트가 검색을 거부함 | 리그가 끝났을 수 있습니다. 검색을 고치거나 삭제한 뒤 **Stop & release**와 **Start**를 누르세요. |
| 설정이 올바르지 않음 | 검색을 열어 확인하고 다시 저장하세요. |
| 서비스가 구매 하나의 추적을 놓침 | 두 번 지불되지 않도록 보류합니다. 보통 몇 분 안에 해결됩니다. 계정 카드에 구매를 정리 중이라고 나오면 기다리세요. 아니면 **Stop & release** 뒤에 **Start**를 누르세요. 중지된 계정의 카드에는 `engine_control_lost` 표시가 남아 있을 수 있습니다. 이 표시는 아무것도 막지 않으며, 그 계정의 검색이 다시 실행되면 사라집니다. |
| 배너가 서버나 노드의 업데이트를 요구함 | 직접 고칠 일이 아닙니다. 지원팀에 연락하세요. |

<a name="tradenode-account-stopped"></a>

### 계정이 중지됨

| 메시지 또는 원인 | 해야 할 일 |
|---|---|
| 골드가 **Minimum gold** 아래로 떨어짐 | 골드를 모으거나 **Minimum gold**를 낮춘 뒤 **Start**를 누르세요. |
| 누군가 계정에 로그인해 게임 세션이 끝남 | 게임 클라이언트를 나가고 **Start**를 누르세요. 본인이 아니었다면 게임 계정의 비밀번호를 바꾸세요. |
| 로그인이 오류로 끝남 | 카드에서 읽으세요. [계정이 시작되지 않을 때](#tradenode-not-starting)를 보세요. |
| 제때 온라인이 되지 않음 | **Start**를 누르고 코드나 캐릭터 요청에 곧바로 답하세요. |
| 구독이 끝남 | **Billing**에서 갱신하고 **Start**를 누르세요. |
| 지원팀이 중지함: **Recent activity** → **Session**에 "Stopped by support."라고 나옴 | 지원팀에 연락하세요. |
| 서버가 오프라인이 됨 | 기다리세요. 스스로 돌아옵니다. |
| 서버 업데이트 뒤에 비밀번호를 요구함 | 입력하고 **Sign in**을 누르세요. 이를 피하려면 비밀번호를 저장하세요. |

<a name="tradenode-searches-stopped"></a>

### 검색이 꺼졌을 때

다음 이유 중 하나와 함께 **Searches stopped** 메시지를 받습니다.

- 캐릭터가 10분 안에 게임으로 돌아오지 않았습니다. 계정을 시작하고 **Online**을 기다린 뒤 검색을 시작하세요.
- 그룹의 전용 IP가 계정에 반환되었습니다. IP가 만료되었거나 해지된 것입니다. 갱신하거나 **Group IP**에서 다른 것을 고르세요.
- 자리가 없었습니다. 그 IP나 그 POESESSID로 이미 검색 20개가 실행 중입니다. 일부를 중지하거나 [추가 IP](#tradenode-ips)를 보세요.
- 그룹의 IP를 사용할 수 없었습니다. **Group IP**를 **Auto**로 설정하고 그룹을 시작하세요.
- 거래 사이트가 POESESSID를 거부했습니다. 새 것을 붙여 넣고 시작하세요.

[목차로 돌아가기](#contents)

<a name="tradenode-not-starting"></a>

## 계정이 시작되지 않을 때

**Start**가 회색이거나 거부되면 카드에 이유가 나옵니다.

| 패널의 표시 | 해야 할 일 |
|---|---|
| 구독이 만료되었거나 없음 | **Billing**에서 구매하거나 갱신하세요. |
| 지원팀이 구독을 동결함 | 지원팀에 연락하세요. 남은 일수는 보존됩니다. |
| 지원팀이 구독을 무효화함 | 지원팀에 연락하거나 새로 구매하세요. |
| 이메일 주소가 확인되지 않음 | 이메일의 링크를 열거나 **Send the link again**을 누르세요. |
| 이 게임의 다른 계정이 실행 중 | 그 계정에서 **Stop & release**를 누르고 **Stopped**를 기다리세요. |
| 다른 게임의 계정이 구독을 사용 중 | 그 계정을 중지하거나 이 게임의 구독도 구매하세요. |
| 다른 계정이 아직 구독을 사용 중 | 실행 중인 계정이 있으면 그 계정에서 **Stop & release**를 누르고 **Stopped**를 기다리세요. 실행 중인 계정이 없으면 1분 뒤 **Start**를 다시 누르세요. 메시지가 계속 나오면 [이 단계](#tradenode-last-work)를 따르세요. |
| 앞서 구독을 사용한 계정이 마지막 작업을 마치는 중 | 몇 초 뒤 **Start**를 다시 누르세요. 2분이 지나도 거부되면 [계정이 마지막 작업을 마치는 중](#tradenode-last-work)을 보세요. |
| 일정이 이 시간을 다른 계정에 줌 | 자기 시간 창이나 빈 시간에 시작하거나 일정을 **Off**로 하세요. |
| 비밀번호 필요 | 입력하고 저장하세요. |
| 계정용 주소를 준비 중 | 약 1분 기다린 뒤 **Start**를 다시 누르세요. |
| 서버 업데이트 중 | 배너에 표시된 업데이트가 끝날 때까지 기다리세요. |
| 서버에 연결할 수 없음 | 잠시 뒤 다시 시도하세요. 계속되면 지원팀에 연락하세요. |
| 서버가 배정되지 않았거나 빈 주소가 없음 | 지원팀에 연락하세요. |
| 게임을 아직 사용할 수 없음 | 이 게임의 거래가 지금은 꺼져 있습니다. 게임 업데이트 뒤에 흔합니다. **Changelog**를 지켜보세요. |

<a name="tradenode-signin-fails"></a>

### 로그인이 실패할 때

1. 계정 카드의 이유를 읽으세요.
2. 이메일과 비밀번호를 확인하세요. 일반 게임 클라이언트나 공식 사이트에서 그것으로 로그인해 보세요. 그런 다음 여기의 계정을 중지하고 **Account & session**을 열어 다시 입력하세요.
3. 가장 새 코드만 입력하세요. 이전 코드는 더 이상 작동하지 않습니다. 이메일이 오지 않으면 스팸 폴더를 확인하고, **Stop & release**를 누르고 1분 기다린 뒤 **Start**를 누르세요.
4. 계정에는 선택한 게임(POE2 또는 POE1)의 캐릭터가 있어야 합니다.
5. **Game realm**을 확인하세요.
6. 게임 클라이언트에서 캐릭터를 자기 은신처로 옮긴 뒤 게임을 나오세요. 다른 일부 장소에서는 서비스가 게임에 들어갈 수 없습니다.
7. 게임 업데이트 직후나 게임 점검 중에는 아무도 로그인할 수 없습니다. 기다리세요.
8. 오류 뒤에 **Start**를 계속 누르지 마세요. 시도 사이에 몇 분 기다리세요.

그래도 실패하면 카드의 문구와 함께 지원팀에 연락하세요. 비밀번호는 절대 보내지 마세요.

[목차로 돌아가기](#contents)

<a name="tradenode-notifications"></a>

## 알림

1. **Notifications**를 여세요.
2. **Link Discord** 또는 **Link Telegram**을 누르고 단계를 따르세요.
3. 채널마다 따로 원하는 이벤트에 체크하세요.
4. **Send a test**를 누르세요. 1분에 한 번 작동합니다.

**Unlink**는 채널 연결을 끊습니다.

구독이 활성인 동안 여기에서 Discord를 연결하면, 우리 Discord 서버의 TradeNode 역할과 함께 비공개 TradeNode 채널이 자동으로 주어집니다. 누가 따로 줄 필요가 없습니다. 역할이 없으면, 여기에 연결한 것과 같은 Discord 계정으로 서버에 참여했는지 확인하세요. 그래도 오지 않으면 지원팀에 연락하세요.

<a name="tradenode-notification-events"></a>

### 이벤트

| 그룹 | 이벤트 |
|---|---|
| Needs you | **Waiting for you**, **Trading stopped**, **A POESESSID was refused**, **Account stopped**, **Searches stopped**, **Scheduled sign-in failed** |
| Connection | **Session dropped**, **Search rate limited**, **Server problems**, **Server updates** |
| Purchases | **Purchases**, **Failed purchases**, **Purchase summary** |
| Shop(POE2) | **Item listed in your shop**, **Shop listing problems** |
| Currency Exchange(POE2) | **Exchange order placed**, **Exchange order filled**, **Exchange: stash tab full**, **Exchange: gold limit**, **Exchange problem**, **Exchange stopped** |
| Service | **Updates**, **Service notices**, **Payments and services**, **Billing and service problems** |

처음에는 **Purchases**, **Failed purchases**, **Search rate limited**, **Item listed in your shop**, **Exchange order placed**, **Exchange order filled**가 꺼져 있습니다. 각각 메시지를 받으려면 체크하세요.

- **Purchase summary**는 선택에 따라 1, 3, 5, 9, 12, 24시간마다 오며, 시도가 있었을 때만 옵니다. 간격을 바꾸고 저장하면 그 순간부터 다시 시작됩니다. 첫 요약은 새 간격이 온전히 지난 뒤에 오며, 그 시간만 다룹니다.
- **Billing and service problems**는 추가 IP가 곧 만료된다는 것, 자동 갱신이 실패했다는 것, 기간이 끝났다는 것도 알려 줍니다.
- **Message contents**는 구매 메시지의 줄과 그 순서를 정합니다. **Preview**로 볼 수 있습니다.
- 검색 하나의 알림을 끄려면 **Edit this search**를 열고 거기의 알림 상자의 체크를 해제하세요.

<a name="tradenode-popups"></a>

### 패널의 팝업과 소리

- **Show pop-ups on this panel**로 켜고 끕니다. 패널이 열려 있어야 합니다.
- **Close a pop-up after (seconds)**: 0~3600. 0은 직접 닫을 때까지 유지합니다.
- **Play a sound**는 소리를 켭니다. 소리와 음량을 고르세요. 소리가 안 나면 페이지 아무 곳이나 한 번 클릭하세요. 브라우저에 필요한 동작입니다.

Discord나 Telegram에 메시지가 오지 않으면: 구독이 활성인지, 채널이 연결되었는지, 이벤트가 해당 열에 체크되었는지, **Send a test**가 도착하는지 확인하세요. Discord에서는 서버의 개인 메시지를 허용하세요. Telegram에서는 봇을 차단하지 마세요.

[목차로 돌아가기](#contents)

<a name="tradenode-subscriptions"></a>

## Billing

**Billing**에는 **Optional services**, **Subscription**, **Balance**, **Licence keys**, **Billing history**, **Orders**가 있습니다. 가격은 결제 전에 거기에 표시됩니다.

**Subscription**에는 POE2 행과 POE1 행이 있고, 각각 만료일이 따로 있습니다.

- 구매: **Buy 30 days for POE2** 또는 **Buy 30 days for POE1**, 또는 행의 **Pay … from balance**를 누르세요. 이 버튼은 잔액이 충분할 때 나타납니다.
- 갱신: **Renew POE2 for 30 days** 또는 **Renew POE1 for 30 days**를 누르세요. 30일이 남은 기간에 더해지므로, 자동 갱신이 켜져 있어도 일찍 갱신해서 손해 보는 것은 없습니다. 추가 IP와 helper도 마찬가지입니다. 만료 후에도 갱신할 수 있습니다.
- 자동 갱신: **Renew POE2 automatically from my balance**에 체크하세요(POE1도 같음). 만료 24시간 전에 결제합니다. 잔액이 부족하면 아무것도 청구하지 않고 이메일을 보냅니다. 기간마다 한 번만 시도합니다. 충전한 뒤에는 직접 갱신하세요. 스위치는 다음 기간에도 켜져 있습니다. 이미 끝난 구독은 스스로 갱신되지 않습니다.
- 지원팀이 동결한 경우: 계정이 중지되고 남은 일수는 보존됩니다. 지원팀에 연락하세요.

때로는 새 구독의 빈자리가 없거나, 처음 30일의 가격이 더 높습니다. **Billing**이 결제 전에 알려 줍니다. 구독이 활성인 동안의 갱신은 평소 가격을 유지합니다. 만료되게 두었고 자리가 모두 찼다면, 다시 시작하는 데 신규와 같은 비용이 듭니다. 그러니 제때 갱신하세요.

<a name="tradenode-pay"></a>

### 주문 결제

패널에서는 암호화폐로 결제합니다. 패널은 신용카드, 체크카드, PayPal을 받지 않습니다. **Pay with**에서 코인을 고르세요. 지금 사용할 수 있는 코인이 나열됩니다. 인보이스가 끝나기 전에, 같은 네트워크로, 표시된 금액을 정확히 보내세요.

| 주문 상태 | 해야 할 일 |
|---|---|
| **Awaiting payment** | 결제하세요. **Pay** 또는 **Resume payment**가 인보이스를 다시 엽니다. helper는 **Cancel invoice**로 취소합니다. |
| **Paid** | 완료. |
| **Under review** | 결제를 사람이 직접 확인해야 합니다. 예를 들어 금액이 다른 경우입니다. 오래 걸리거나 다시 보내려고 한다면 먼저 지원팀에 연락하세요. USDT는 주문 시간이 끝나기 전에 표시된 금액이 정확히 도착하면 주문이 스스로 완료되기도 합니다. |
| **Expired** | 시간이 지났습니다. 결제하지 말고 새 주문을 만드세요. 이미 돈을 보냈다면 사라진 것이 아닙니다. 주문 번호와 함께 지원팀에 연락하세요. 지원팀이 이 주문에 반영할 수 있습니다. |
| **Canceled** | 취소되었습니다. |

**신용카드나 체크카드로 결제하려면:** 마켓플레이스 Digiseller, Plati, FunPay 중 한 곳에서 TradeNode 키를 구매한 뒤 **Billing**에서 [바우처로 사용](#tradenode-vouchers)하세요. Digiseller에서 구매한 뒤 열리는 페이지에 Digiseller가 응답하지 않는다고 나와도 잃은 것은 없습니다. 몇 분 뒤에 같은 링크를 다시 여세요.

**체험판과 환불:** TradeNode에는 체험 기간이 없으며, 결제한 금액은 환불되지 않습니다. 확실하지 않으면 결제하기 전에 먼저 [TradeNode란](#tradenode)을 읽고 우리 Discord 서버에서 물어보세요.

암호화폐 결제는 네트워크 확인에 시간이 필요합니다. 주문 시간의 마지막 몇 분에 보낸 결제도 인정됩니다. 그때까지 **Expired**로 보이더라도 결제가 확인되면 주문이 스스로 **Paid**로 바뀝니다. 결제했는데 주문 상태가 바뀌지 않으면 주문 번호와 함께 지원팀에 연락하세요.

<a name="tradenode-balance"></a>

### 잔액

**Balance**에서 충전하세요. 패널에 최소 금액과 최대 금액이 표시됩니다. 잔액은 구독, 추가 IP, helper, 자동 갱신에 결제됩니다. 현금으로 돌려주지 않습니다.

<a name="tradenode-vouchers"></a>

### 바우처

바우처 키는 고른 게임의 TradeNode 30일을 줍니다.

사용하려면: **Voucher key**에 키를 붙여 넣고 **Redeem voucher**를 누른 뒤 게임 버튼을 누르세요.

구매하려면: **Buy voucher keys**에서 개수를 고르세요. 주문 하나에 1~20개입니다. 결제 후 **Orders**에서 **Reveal voucher keys**를 누르세요. 한 번만 표시되며 이메일로도 전송됩니다. 보관하세요.

이 버튼은 주문 페이지와 **Orders**에 7일 동안 또는 누를 때까지 남아 있으며, 이메일이 전달되지 못했을 때도 마찬가지입니다. 키를 아직 열지 않았는데 주소가 틀렸다는 등의 이유로 이메일이 오지 않았다면 주문 번호와 함께 지원팀에 연락하세요. 지원팀이 올바른 주소로 보낼 수 있습니다.

- 거부된 키는 소모되지 않습니다. 메시지에 이유가 나옵니다. 예를 들어 지금은 새 구독의 자리가 없을 수 있습니다. 나중에 시도하거나 지원팀에 문의하세요. 자리가 모두 찼을 때 더 높은 가격으로 산 키에는 빈 자리가 필요 없고 빈 IP 주소만 필요합니다. 빈 IP가 없으면 패널은 똑같이 "All places on the server are taken right now"라고 답합니다. 그럴 때는 다른 키를 사지 말고 지원팀에 문의하세요.
- **Pending subscription credits**: **Apply (+30 days)**를 누르고 게임을 고르세요.

<a name="tradenode-fixer-keys"></a>

### POEFixer 라이선스 키

**Licence keys**는 PC의 POEFixer 프로그램용 키를 팝니다. TradeNode 구독이 아니며, TradeNode 구독도 프로그램 키가 아닙니다.

1. 키 종류, 개수(1~50), 일수(1~365)를 고르세요.
2. **Buy keys**를 누르고 결제하세요.
3. 키는 **Your keys**에 있습니다. **Copy**는 하나를 복사합니다. 일수는 키를 처음 사용할 때부터 셉니다.

[목차로 돌아가기](#contents)

<a name="tradenode-security"></a>

## 웹 계정 보안

**Settings**를 여세요.

- **Change password**는 모든 기기에서 로그아웃시킵니다. Google로 로그인한다면 **Signed in with Google, or forgot your password? Email me a set-password link**를 누르고 이메일에서 비밀번호를 정하세요.
- **Change email**: 새 주소를 입력하고 **Send confirmation link**를 누르세요. 링크를 열 때까지 이전 주소가 유지됩니다.
- **Signed-in devices**는 로그인된 곳을 보여 줍니다. **Sign out everywhere**는 모두 끝냅니다.

2단계 인증을 켜려면 현재 비밀번호를 입력하고 **Set up authenticator**를 누른 뒤, 인증 앱으로 코드를 스캔하고 그 코드를 입력해 **Turn on two-factor**를 누르세요. 복구 코드 10개를 저장하세요. 한 번만 표시되며 각각 한 번만 작동합니다. 그다음 다시 로그인하세요.

끄려면 **Turn off two-factor**를 누르세요. **Replace recovery codes**는 새 코드 10개를 만들고 이전 것을 없앱니다.

휴대전화를 잃어버렸다면: 복구 코드로 로그인한 뒤 다시 설정하세요. 복구 코드가 남지 않았으면 지원팀에 연락해 계정의 이메일 주소를 알려 주세요.

지원팀의 누구도 비밀번호, 로그인 코드, 복구 코드, POESESSID를 묻지 않습니다. 누구에게도 보내지 마세요.

웹 계정과 데이터를 삭제하려면 지원팀에 연락하세요.

[목차로 돌아가기](#contents)

<a name="tradenode-help"></a>

## 업데이트, 지원, 질문

패널 메뉴의 **Changelog**에 바뀐 내용이 나열됩니다. 같은 내용이 우리 Discord 서버에도 올라옵니다.

서버 업데이트 중에는 패널에 배너가 표시됩니다. 거래는 일시 중지됩니다. 업데이트가 끝나면 실행 중이던 계정은 모두 스스로 다시 시작해 거래를 이어 갑니다. 업데이트 중에 직접 중지한 계정은 중지된 채로 남습니다. 저장한 비밀번호가 없는 계정은 그 뒤에 비밀번호를 요구할 수 있습니다.

버튼이 아무것도 하지 않거나, 패널이 페이지가 오래되었다고 하면, 페이지를 새로 고치고 다시 누르세요.

지원: 우리 [Discord 서버](https://discord.gg/ysg64jfG62). 패널은 지원팀에 연락하라고 하는 곳마다 현재 연락처를 보여 줍니다.

보낼 것: 어느 게임인지, 패널의 계정 이름, 메시지나 배너의 문구, 구매의 **Case** 번호 또는 주문 번호. 비밀번호, 코드, 바우처 키, POESESSID는 절대 보내지 마세요.

<a name="tradenode-faq"></a>

### 자주 묻는 질문

*컴퓨터를 켜 두어야 하나요?* 아니요. TradeNode는 컴퓨터가 꺼져 있어도 작동합니다. 검색이 실행되면 패널을 닫으세요.

*캐릭터가 내 PC에서 온라인이어야 하나요?* 아니요. 게임을 나오세요. TradeNode가 직접 계정에 로그인합니다.

*어느 Game realm이 가장 좋은가요?* **Texas (US)**입니다. 패널에 **Best**로 표시됩니다. 렐름은 게임의 로그인 서버입니다. TradeNode에서는 내 컴퓨터가 관여하지 않으므로 집에서 가까운 렐름은 중요하지 않습니다.

*거래하는 동안 플레이할 수 있나요?* 같은 게임 계정으로는 안 됩니다. 먼저 **Stop & release**를 누르거나 다른 계정으로 플레이하세요.

*이미 등록된 아이템도 구매하나요?* 아니요. 검색은 시작한 뒤에 등록된 것만 구매합니다.

*Search refresh를 쓰면 더 빨리 구매하나요?* 아니요. IP마다 검색 하나를 반복해 라이브 검색이 놓친 매물을 잡습니다. [Search refresh](#tradenode-search-refresh)를 보세요.

*두 계정이 동시에 거래할 수 있나요?* 게임마다 하나씩, 게임마다 구독이 있으면 됩니다. 같은 게임의 두 계정은 구독이 두 개여도 번갈아 작동합니다. [일정](#tradenode-schedule)을 보세요.

*지출 한도가 있나요?* 아니요. 검색에서 가격 제한을 설정하고 [화폐 필터](#tradenode-currency-filter)를 쓰세요.

*원하지 않은 아이템이 왜 구매되었나요?* 검색 중 하나에 일치한 것입니다. **Trade Logs**에서 그 행을 열어 어느 검색인지 확인하고, 그 검색을 좁히세요.

*구매한 아이템이 왜 보관함에 없나요?* 먼저 가방을 확인하세요. 보관은 가방이 설정한 퍼센트를 넘을 때만 시작합니다. 화폐가 없는 [보호 칸](#tradenode-protected-cells)을 덮는 아이템은 거기에 남습니다. 그다음 다른 탭과, POE2에서 상점 등록이 켜져 있으면 상점을 확인하세요.

*POEFixer 키가 필요한가요?* 아니요. TradeNode에는 자체 구독이 있습니다.

*제작이나 지도 플레이도 하나요?* 아니요. TradeNode는 거래만 합니다. 구매하고, 보관함을 쓰고, POE2에서는 아이템을 등록하고 Currency Exchange를 사용합니다.

*어느 검색이 이 아이템을 샀나요?* **Trade Logs**의 그 행에 검색의 그룹과 설명이 나옵니다.

*게임 업데이트 후에도 작동하나요?* 새 버전에 맞게 서비스가 준비될 때까지 일시 중지될 수 있습니다. **Changelog**와 우리 Discord 서버에서 언제인지 알려 줍니다.

*신용카드나 체크카드로 결제할 수 있나요?* 패널에서는 안 되지만, 마켓플레이스 Digiseller, Plati, FunPay에서는 됩니다. [주문 결제](#tradenode-pay)를 보세요.

*체험판이나 환불이 있나요?* 아니요. TradeNode에는 체험 기간이 없으며, 결제한 금액은 환불되지 않습니다.

*게임 계정에 안전한가요?* 아니요, 아무도 그것을 약속할 수 없습니다. 자동 거래는 우리 프로그램의 다른 기능보다 더 위험합니다. TradeNode는 대신 계정을 플레이하며, 게임의 이용 약관은 자동 플레이를 제한합니다. 스스로 거래하는 게임 계정은 실제로 밴을 당합니다. 잃으면 안 되는 계정은 사용하지 마세요. 결정은 본인의 몫입니다.

[목차로 돌아가기](#contents)
