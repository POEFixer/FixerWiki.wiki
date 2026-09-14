# Trade Bridge(브라우저 확장 프로그램)

[언어 선택](Home) · [사용 가이드](wiki_ko) · [거래 설정](wiki_ko#trade)

무료 Trade Bridge 확장 프로그램은 브라우저의 거래 사이트 로그인 상태를 이용해 아이템을 찾고 판매자에게 연락합니다. 구매는 POEFixer가 처리합니다. 같은 컴퓨터에서 POEFixer와 브라우저를 계속 실행하세요.

검색, 구매 설정, 로그는 POEFixer에서 관리합니다. **브라우저 확장 프로그램** 모드에서는 쿠키를 복사할 필요가 없습니다. 사용하는 거래 기능이 라이선스에 포함되어 있어야 합니다.

[설치](#install) · [연결](#connect) · [아이템 구매](#use) · [원격 에이전트](#remote-agent) · [도움말](#help)

<a id="1-how-it-works"></a>
<a id="2-install-the-extension"></a>
<a id="install"></a>
## 확장 프로그램 설치

사용하는 브라우저의 안내를 선택하세요. 확장 프로그램은 POEFixer에 포함되어 있습니다.

<a id="chrome--edge"></a>
<a id="chrome-edge"></a>
### Chrome 또는 Edge

1. POEFixer에서 **구성 → 거래**를 열고 **거래 데이터 소스** 아래의 **브라우저 확장 프로그램**을 선택합니다.
2. **설치 도우미…**을 누릅니다. 확장 프로그램 폴더 경로가 클립보드에 복사되고 이 가이드가 열립니다.
3. Chrome에서는 `chrome://extensions`, Edge에서는 `edge://extensions`를 엽니다.
4. **Developer mode**를 켭니다.
5. **Load unpacked**를 누르고 복사한 폴더 경로를 붙여 넣어 해당 폴더를 선택합니다.

수동 설치는 POEFixer 폴더의 `Resources\extension\poefixer-extension-chrome.zip`을 압축 해제합니다. 5단계에서 `manifest.json`이 들어 있는 압축 해제 폴더를 선택하세요.

POEFixer 업데이트 후에는 브라우저 확장 프로그램 페이지에서 Trade Bridge의 **Reload**를 누르세요. ZIP으로 설치했다면 새 파일부터 압축 해제합니다.

<a id="firefox"></a>
### Firefox

1. POEFixer 폴더의 `Resources\extension\poefixer-extension-firefox.zip`을 압축 해제합니다.
2. Firefox에서 `about:debugging#/runtime/this-firefox`를 엽니다.
3. **Load Temporary Add-on…**을 누르고 압축 해제 폴더의 `manifest.json`을 선택합니다.
4. 임시 부가 기능은 설치 상태가 유지되지 않으므로 Firefox를 재시작하면 반복합니다.

Firefox에 영구 설치하려면 Mozilla가 서명한 부가 기능이 필요합니다. 동봉된 ZIP은 위의 임시 설치 절차를 사용합니다.

<a id="then-connect"></a>
<a id="connect"></a>
## POEFixer에 연결

1. **구성 → 거래 → 거래 데이터 소스**를 **브라우저 확장 프로그램**으로 유지합니다.
2. **Port**를 확인합니다. 기본값은 **47362**입니다. 브리지가 멈춰 있다면 **브리지 시작**를 누릅니다.
3. 브라우저에서 확장 프로그램 팝업을 열고 같은 **Port**를 입력한 뒤 **Save**를 누릅니다.
4. 팝업에 **Host: connected**가 표시되는지 확인합니다.
5. 그 브라우저의 공식 거래 사이트에서 거래할 계정으로 로그인합니다.

**Memory** 또는 **WGC**는 게임을 계속 실행해야 합니다. [Packages](wiki_ko#packages)는 POEFixer에서 로그인하므로 게임 클라이언트를 꺼 둘 수 있습니다.

<a id="3-use-it"></a>
<a id="use"></a>
## 아이템 검색과 구매

1. 공식 거래 사이트에서 올바른 게임과 리그로 검색을 만듭니다. 지불할 의사가 있는 가격을 설정한 뒤 검색 URL을 복사합니다.
2. POEFixer에서 **거래 링크**를 열고 검색 목록 위의 **+**를 누릅니다. 주소를 붙여 넣고 이름을 입력한 뒤 **URL 추적**을 누릅니다.
3. 검색의 화폐 필터와 [지출 한도](wiki_ko#spend-limit)를 확인합니다.
4. 검색의 **Play** 버튼을 눌러 조건에 맞는 신규 매물 구매를 시작합니다. 해당 검색을 멈추려면 **Stop**을 누릅니다.

확장 프로그램은 활성 검색마다 고정된 백그라운드 탭을 엽니다. 탭을 열어 두고 로그인 상태를 유지하세요. 브라우저에서 Live Search를 직접 시작할 필요는 없습니다. POEFixer의 검색 상태에서 준비되었는지 확인하세요.

기존 매물을 사려면 실시간 검색을 중지하고 검색의 **장바구니**를 누릅니다. 개수 또는 **나열된 모든 항목 구매**를 선택하세요. Manual Buy와 실시간 검색은 동시에 실행할 수 없습니다. 결과는 **거래 로그**에서 확인합니다.

<a id="packages-multi-item-seller-batches"></a>
구매 옵션은 **구성 → 거래**에서 설정합니다. 동일한 [Auto-Stash](wiki_ko#auto-stash) 설정이 적용됩니다. Packages 모드에서는 판매자 한 명을 한 번 방문해 조건에 맞는 아이템 여러 개를 살 수 있습니다. **Unknown** 결과는 같은 아이템을 다시 구매하기 전에 확인하세요.

<a id="remote-agent"></a>
## 선택 사항: Remote TLS agent

자신의 Linux 호스트가 있는 사용자를 위한 별도 데이터 소스입니다. PC의 POEFixer는 계속 실행해야 합니다. PC를 끄고 거래하려면 [TradeNode](wiki_ko#tradenode)를 참고하세요.

1. **구성 → 거래**에서 **원격 TLS 에이전트**를 선택합니다. 여기에 표시된 설치 안내를 Linux 호스트에서 따릅니다.
2. **에이전트 주소**에 호스트를 입력합니다. `host` 또는 `host:port` 형식을 쓰며 기본 포트는 **47362**입니다. 호스트와 호스팅 제공업체의 방화벽 모두에서 이 포트에 접근할 수 있어야 합니다.
3. **생성**를 누르고 **페어링 코드**를 복사한 뒤 설치 프로그램의 페어링 요청에 코드 전체를 붙여 넣습니다.
4. 같은 페이지의 **거래용 쿠키**에 **POESESSID**를 입력합니다. [거래 쿠키](Trade-Cookies-KO)를 참고하세요.
5. **브리지 시작**를 누르고 **에이전트 연결됨**가 표시될 때까지 기다립니다.

주소나 페어링 키를 바꾼 뒤에는 **적용**로 다시 연결합니다. 새 키는 호스트에서도 `pfx pair`로 입력해야 합니다. 에이전트가 오래되었다는 안내가 나오면 `pfx update`를 사용하세요. 에이전트 하나는 한 번에 POEFixer 인스턴스 하나만 처리합니다. Remote TLS agent는 한국 렐름을 지원하지 않습니다.

<a id="5-troubleshooting"></a>
<a id="help"></a>
## 도움말

| 표시 또는 증상 | 해결 방법 |
|---|---|
| **Host: disconnected** | POEFixer를 열어 두고 브리지를 시작한 뒤 앱과 팝업의 Port를 맞추세요. |
| 확장 프로그램은 연결됐지만 구매할 수 없음 | 계정과 게임 상태, POEFixer의 메시지를 확인하세요. Packages는 로그인과 캐릭터 선택을 완료해야 합니다. |
| 검색이 준비 상태가 되지 않음 | 고정 탭을 열어 거래 사이트에 로그인했는지 확인하고, 브라우저 확인 절차를 완료하세요. |
| 브라우저 확장 프로그램이 오래됨 | POEFixer를 업데이트하고 확장 프로그램을 다시 불러오세요. |
| 포트가 이미 사용 중임 | POEFixer와 팝업에서 다른 Port를 선택한 뒤 브리지를 재시작하세요. |
| 에이전트가 연결되지 않음 | 주소, 서비스, 양쪽 방화벽을 확인하세요. 페어링이 거부되면 호스트에 새 페어링 코드를 입력합니다. |

[사용 가이드로 돌아가기](wiki_ko) · [거래 쿠키](Trade-Cookies-KO) · [추가 도움말](wiki_ko#help)
