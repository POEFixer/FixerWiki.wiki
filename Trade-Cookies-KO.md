# 거래 쿠키

[언어 선택](Home) · [사용 가이드](wiki_ko) · [거래 설정](wiki_ko#trade)

쿠키를 통해 POEFixer가 거래 사이트의 로그인 상태를 이용할 수 있습니다. 거래할 게임 계정과 같은 계정에서 복사하세요. 쿠키 값은 다른 사람에게 공개하지 마세요.

[방식 선택](#setup) · [쿠키 복사](#copy) · [한국 렐름](#korean-realm) · [도움말](#help)

<a id="browser-selection"></a>
<a id="setup"></a>
## 사용 방식 선택

| 사용 방식 | 입력할 내용 |
|---|---|
| **브라우저 확장 프로그램** | 복사할 필요가 없습니다. 브라우저에서 거래 사이트에 로그인하세요. [Trade Bridge](Trade-Bridge-KO)를 참고하세요. |
| **내장 (tls-client)** | **구성 → 거래 → 거래용 쿠키**에 **POESESSID**와 **cf_clearance**를 입력합니다. |
| **원격 TLS 에이전트** | 같은 페이지에 **POESESSID**를 입력합니다. 이 모드에는 **cf_clearance**가 필요 없습니다. |
| **TradeNode** | 웹 패널의 **Trade**에 해당 계정의 **POESESSID**를 입력합니다. [TradeNode 설정](wiki_ko#tradenode)을 참고하세요. |

<a id="how-to-get-them"></a>
<a id="copy"></a>
## 쿠키 복사와 입력

1. 데스크톱의 쿠키를 바꾸기 전에 실행 중인 거래를 중지합니다.
2. 내장 데이터 소스는 **브라우저**에서 **Google Chrome** 또는 **Firefox**를 선택합니다. 이 PC의 동일한 브라우저에서 쿠키를 복사하세요.
3. 브라우저에서 공식 Path of Exile 거래 사이트를 열고 로그인한 뒤 브라우저 확인 절차를 완료합니다.
4. **F12**를 누릅니다. Chrome에서는 **Application → Cookies**, Firefox에서는 **Storage → Cookies**를 열고 거래 사이트 도메인을 선택합니다.
5. **POESESSID**를 찾아 **Value**를 선택해 복사합니다. POEFixer의 **POESESSID** 입력란에 붙여 넣습니다. 쿠키 이름은 빼고 값만 복사하세요.
6. 내장 데이터 소스는 **cf_clearance**도 같은 방법으로 복사합니다.
7. 입력란 바깥을 클릭합니다. 변경 사항은 자동으로 저장됩니다. 눈 모양 버튼으로 입력한 내용을 확인할 수 있습니다.

데스크톱 쿠키 입력 양식에는 **Save**나 **Check cookies** 버튼이 없습니다. 거래 중이라 저장되지 않았다는 안내가 나오면 거래를 중지하고 저장 확인을 기다리세요.

<a id="korean-realm"></a>
## 한국 렐름

내장 데이터 소스에서 한국 거래 사이트가 POESESSID만으로는 거부한다면 **Full Cookie (Korean realm)**를 사용합니다. 브라우저 개발자 도구의 **Network**에서 한국 거래 사이트로 보낸 요청을 선택하고, **Request Headers → Cookie**를 이 입력란에 복사합니다. 이 칸에는 헤더 값 전체를 넣습니다.

<a id="checking-the-cookies"></a>
<a id="when-to-refresh"></a>
<a id="security"></a>
<a id="help"></a>
## 도움말

| 문제 | 해결 방법 |
|---|---|
| Trade Cookies 항목이 없음 | 데이터 소스를 확인하세요. Browser extension 모드는 브라우저에서 로그인하므로 이 항목을 숨깁니다. |
| 거래 사이트가 세션을 거부하거나 **401**을 표시함 | 올바른 계정으로 다시 로그인하고 새 POESESSID를 복사하세요. |
| 내장 거래에 **403** 또는 브라우저 확인이 표시됨 | 선택한 브라우저에서 사이트를 열어 확인 절차를 완료한 뒤 쿠키를 갱신하세요. |
| 쿠키를 입력했지만 거래를 시작할 수 없음 | [거래 설정](wiki_ko#trade)과 계정 상태를 확인하세요. 쿠키가 캐릭터를 게임에 로그인시키지는 않습니다. |

[사용 가이드로 돌아가기](wiki_ko) · [Trade Bridge](Trade-Bridge-KO) · [추가 도움말](wiki_ko#help)
