# SwiftUI_WebKit (+iOS26)

## 1. URL 전달

![스크린샷 2025-06-25 오전 10 25 22](https://github.com/user-attachments/assets/b16010aa-b999-4299-81ac-b6570b8517aa)

간단하게 WebView에 url만 전달한다.

## 2. URL 교체

![스크린샷 2025-06-25 오전 10 26 47](https://github.com/user-attachments/assets/6f322dd4-ec4e-4b21-b193-9380a76d3ce8)

상단의 토글버튼으로 url을 교체해준다.
개발계, 검증계, 운영게에 따라서 분기처리할 수 있겠다..

## 3. WebVIew Title

![스크린샷 2025-06-25 오전 10 28 48](https://github.com/user-attachments/assets/a30c0ad0-3939-4ae3-8ef1-bc34f892ec39)

웹페이지의 변경사항을 상단 네비게이션바 Title에 표시한다.

WebPage는 웹 콘텐츠를 나타내는 새로운 Observable 클래스로 Swift와 SwiftUI는 완벽하게 동작하도록 설계되어있다.

## 4. 웹 콘텐츠를 로드하는 방법

![스크린샷 2025-06-25 오전 10 40 23](https://github.com/user-attachments/assets/fb7492c2-d086-4ada-bb05-4deefc19d776)

왼쪽부터..

- WebPage에 원격 URL을 로드 이는 load API와 URL요청으로 처리

- HTML 문자열과 기본 URL을 API에 제공하여 HTML 콘텐츠를 직접 로드
 
- WebPage는 웹 아카이브 데이터와 같은 다양한 유형의 데이터를 직접 로드하는 것도 지원한다.

## 5. 간단한 웹뷰 세팅

![스크린샷 2025-06-25 오전 10 43 19](https://github.com/user-attachments/assets/9dd22a71-c1b0-405d-9892-184268645b4d)

변경사항에 쉽게 반응할 수 있도록 뷰모델 클래스에 @Observable을 적용하고 URL을 웹페이지에 로드하는 함수를 만든다.

![스크린샷 2025-06-25 오전 10 47 44](https://github.com/user-attachments/assets/edb7d1ab-5b18-477a-a8ce-c0785af0e562)

모델의 webPage를 사용하여 WebView를 만든다.

뷰가 처음 표시될 떄 모델의 loadArticle() 함수를 호출하고 ignoreSafeArea를 사용하여 페이지가 기기 하단까지 늘어나도록 한다.

## 6. URLSchemeHandler

WebKit은 원격 URL과 데이터를 바로 로드할 수 있다. 또한, 앱에 번들로 포함된 콘텐츠를 로드하거나 로컬파일에 접근할 수 있다.

나만의 스키마 핸들러를 구현하면 해당 스키마를 포함한 URL로 연결되는 모든 이동이 핸들러를 통해 처리되며 개발자가 제공한 데이터를 사용한다.

스키마가 뭔지 살펴보면

![스크린샷 2025-06-25 오전 10 59 53](https://github.com/user-attachments/assets/cde4ff95-aacd-4352-8b70-dfd857e8937d)

위는 HTTPS 스키마

WebKit은 https, file, about처럼 흔히 사용되는 스키라를 처리한다.

![스크린샷 2025-06-25 오전 11 00 57](https://github.com/user-attachments/assets/c157cad1-6e91-4ef2-bf5f-f417c0a0fa73)

하지만 lakes 스키마와 같은 맞춤형 스키마의 경우 애플리케이션의 코드가 lake 스키마 URL의 리소스를 로드하도록 URLSchemeHandler 프로토콜이 지시한다.

![스크린샷 2025-06-25 오전 11 03 15](https://github.com/user-attachments/assets/672b1d07-c200-4404-adbf-bdbe212b9420)

URLSchemeHandler 프로토콜을 준수하는 유형을 만들고 URLSchemeTask 결과의 AsyncSequence를 반환하여 프로토콜의 reply함수를 구현하여 응답 방식을 결정

이 함수는 URLRequest 매개변수도 제공한다.

이벤트 시퀀스를 생성할 떄는 먼저 URLResponse를 포함하는 URLSchemeTaskResult를 yield(생성자)로 처리해야 한다.

URLResponse를 yield로 처리한 후 데이터를 제공하면 된다.

일반적으로 위 방법은 대부분 적합하지만 떄로는 데이터를 비동기적으로 스트리밍해야 할 수 있다.

![스크린샷 2025-06-25 오전 11 09 16](https://github.com/user-attachments/assets/baad6e2c-c789-4081-abf6-274ed7443ba1)

AsyncSequence 반환 유형 덕분에 이 또한 쉽게 구현할 수 있다.

여기서는 단일 응답을 비동기적으로 받는다. 

![스크린샷 2025-06-25 오전 11 11 12](https://github.com/user-attachments/assets/c56de96c-235c-43a6-86a7-de5305f166c0)

또한, 데이터 값의 AsyncSequence를 받게된다. 이를 반환된 시퀀스에 추가한다.

언제든지 URL 스키마 작업이 취소되면 함수 내부의 작업도 자동으로 취소된다.

![스크린샷 2025-06-25 오전 11 13 10](https://github.com/user-attachments/assets/cb6e513d-6ffa-49f4-86b7-0399379f843f)

사용자가 앱을 바로 사용할 수 있도록 호수 몇개를 미치 입력해두고자 한다. 

이 기능을 구현하기 위해 앱에 HTML 및 CSS 에셋을 추가하고 위에서 만든 맞춤형 스키마 핸들러를 사용한다.

이제 스키마 핸들러와 WebPage를 등록하면 된다.

![스크린샷 2025-06-25 오전 11 15 45](https://github.com/user-attachments/assets/f4fd1708-35d2-4fc3-8892-a7cbac621a64)

이를 위해 처리할 스키마를 사용하여 URLScheme을 생성한다.

WebKit이 이미 처리하는 스키마를 제공하면 이니셜라이저가 nil을 반환한다.

![스크린샷 2025-06-25 오전 11 17 41](https://github.com/user-attachments/assets/324c0651-f523-40de-882d-88a26cb10850)

그다음 WebPage.Configuration을 만들고 사전에 작업한 스키마 핸들러를 추가해 준다.

마지막으로 configuration을 전달한다.

![스크린샷 2025-06-25 오전 11 19 38](https://github.com/user-attachments/assets/0cdc3496-ca37-437a-9522-bb1680be65ef)

이제 몇 가지 기본 LakeArticle값을 만들고 맞춤형 스키마를 가진 URL을 지정할 수 있다.

이러면 웹 콘텐츠를 웹에서 가져오는 대신 번들에 저장된 리소스로부터 로드한다.

## 7. Communicate with the page

![스크린샷 2025-06-25 오전 11 26 28](https://github.com/user-attachments/assets/c51df809-69fa-47c2-88ee-c17d9c6d84bb)

WebPage의 새 Observable인 currentNavigationEvent 속성을 사용하면 탐색 상태에 쉽게 접근할 수 있다.

이벤트를 가져왔다면 

이벤트의 탐색 ID를 가져오고 이벤트 유형에 따라 작업을 실행할 수 있다.

이제 다양한 탐색 이벤트 유형을 살펴보자

![스크린샷 2025-06-25 오후 12 42 11](https://github.com/user-attachments/assets/edfaaf13-d565-4ebc-a94d-f448ffe3eec9)

탐색은 항상 여러 단계로 진행이 되는데 먼저 startedProvisionalNavigation으로 시작한다.

서버가 요청을 리디렉션하면 receivedServerRedirect 이벤트를 받을 수 있다.

기본 프레임에서 콘텐츠를 수신하기 시작하면 Committed 이벤트가 발생하고 탐색이 완료되면 finish 이벤트가 발생한다.

하지만 여기까지 도달할 수 없는 경우도 있다.

![스크린샷 2025-06-25 오후 12 44 36](https://github.com/user-attachments/assets/9c158914-2235-4e2e-817c-f5d9cc6947b4)

탐색은 언제든지 실패할 수 있으며 이 경우 failed 또는 failedProvisionalNavigation 이벤트가 발생한다.

새 탐색이 시작되면 currentNavigationEvent 속성이 해당 탐색을 반영한다.

![스크린샷 2025-06-25 오후 12 47 05](https://github.com/user-attachments/assets/66af4c24-472f-4d1b-bc4b-a8aca8096fd7)

일반적으로는 발생하는 모든 탐색에 대해 지속적으로 반응하고 싶어할 것이다. 사용자가 링크를 클릭하거나 load함수가 호출되는 경우 처럼

![스크린샷 2025-06-25 오후 12 47 05](https://github.com/user-attachments/assets/0ce6f1c5-6e19-4406-8b8c-59e4a5bc8987)

Swift6.2에서 제공하는 새로운 Observations API를 사용할 수 있다. 위 방법으로 웹콘텐츠의 변경사항에 대응할 수 있다.

currentNavigationEvent외에도 WebPage에는 변경 사항을 관찰하는 다양한 속성이 있다.

Observing page properties / Evaluating JavaScript / Navigation policies 등등

### Observing page properties

![스크린샷 2025-06-25 오후 12 53 52](https://github.com/user-attachments/assets/b42997f9-14fd-41d9-b5e2-51415e305aec)

상단 title의 경우 간단하게 설정할 수 있다.

![스크린샷 2025-06-25 오후 12 54 33](https://github.com/user-attachments/assets/3d605612-38dc-4b4d-8749-043dea59e9b2)

페이지 제목 외에도 현재 URL, 추정로딩 진행률, 페이지 테마 색상 등 다양한 속성이 더 있다.

### Evaluating JavaScript

위의 일반적인 표준 속성이 아닌 페이지로부터 특정 정보를 받고 싶다면

새로운 callJavaScrip API를 사용하면 javaScrip를 통하여 직접 웹페이지와 통신이 가능하다.

![스크린샷 2025-06-25 오후 1 00 49](https://github.com/user-attachments/assets/10b726c9-c976-4a3e-851a-1eafe51baa23)

일반적인 javaScript 코드를 작성하여 전달하면 된다.

javaScript의 반환 유형은 선택사항인 Any값이다. 따라서 적절한 타입으로 캐스팅 한다.

![스크린샷 2025-06-25 오후 1 02 27](https://github.com/user-attachments/assets/7421ae46-740e-43fe-bda0-91efa2f1c5a0)

이 방법으로 페이지의 HTML을 사용하고 각 섹션의 ID와 제목을 모두 가져와 parseSections 함수를 간단하게 구현할 수 있다.

또한, 결과를 쉽게 처리할 수 있도록 섹션 구조체 배열로 변환한다.

### Navigation policies

앱에서 웹 콘텐츠 내 탐색이 내가 원하는 방식으로 작동하도록 맞춤형 탐색 정책을 구현할 수 있다.

이를 위해 WebPage.NavigationDeciding을 준수하는 새 NavigationDecider 유형을 만들어보자

URL에 따라 탐색 허용 여부를 결정하기 위해 탐색 액션에 대한 정책을 지정한다.

![스크린샷 2025-06-25 오후 1 18 07](https://github.com/user-attachments/assets/c862a5db-6c95-4888-89ad-98a87dd9056c)

위 함수는 탐색에 사용되는 NavigationAction과 요청에 따라 조정할 수 있는 NavigationPreferences를 제공한다.

![스크린샷 2025-06-25 오후 1 19 15](https://github.com/user-attachments/assets/7815a030-2a56-4c18-a1a9-ad5e87ce6d9e)

URL 스키마가 lakes이거나 호스트가 lakes.apple.com이면 링크가 외부링크가 아닌 앱의 일부이므로 탐색을 허용한다.

![스크린샷 2025-06-25 오후 1 21 12](https://github.com/user-attachments/assets/15c8fe64-7a00-4c0f-9ed8-4c50b18c8a73)

이 경우에 해당하지 않으면 앱 내의 WebPage가 탐색을 하면 안되기 떄문에 탐색을 취소하고 ActicleViewModel의 urlToOpen 속성을 업데이트 한다.

맞춤형 NavigationDecider를 설정했으니 이를 사용하기 위해 웹페이지를 설정해야 한다.

![스크린샷 2025-06-25 오후 1 22 42](https://github.com/user-attachments/assets/4f80865b-9d5f-439a-ba6c-15e653b21ede)

ArticleViewModel로 돌아가서 새 NavigationDecider와 urlToOpen 속성을 만든다.

앞서 지정한 정책을 사용하도록 WebPage에서 NavigationDecider를 받도록 업데이트 한다.

![스크린샷 2025-06-25 오후 1 26 00](https://github.com/user-attachments/assets/2b81e15f-ce1e-40eb-9e63-ba232a6648d9)

ArticleView에서 모델의 urlToOpen 속성변경을 확인할때 속성이 nil이 아닌 경우 탐색이 취소되었음을 알 수 있다.

SwiftUI Enviroment 값인 openURL을 사용하여 기본 브라우저에서 URL을 열도록 한다.

## 8. Customize web content interaction

사용자가 웹 콘텐츠와 상호작용 하는 방법을 알아보자

### configuring scrolling behavior

먼저 웹뷰가 수직으로만 바운싱 하도록 스크롤링을 구성해보자

![스크린샷 2025-06-25 오후 1 33 30](https://github.com/user-attachments/assets/62603b4f-aa9a-4ebb-b7da-1d83828d6698)

표준 scrollBounceBehavior를 사용한다.

콘텐츠가 뷰보다 큰 경우에만 수평 축이 바운싱 되도록 구현하려면 basedOnSize 값을 설정한다.

![스크린샷 2025-06-25 오후 1 40 22](https://github.com/user-attachments/assets/14fa508d-d6ea-4f51-8f4f-5e4134b46028)

visionOS에 추가된 look to scrollrl은 단일 modifier로 쉽게 구성할 수 있다.

![스크린샷 2025-06-25 오후 1 40 22](https://github.com/user-attachments/assets/0d5db826-8080-4ab9-ba5a-0360fbbf3cc6)

새 webViewScrollInputBehavior modifier를 사용할때 visionOS의 WebVIew는 new look ScrollInputKind를 지원한다.

기본적으로 비활성화 상태인데 앱에서 활성화 하려면 단일 modifier를 사용하고 look kind에 대해 활성화 되도록 설정한다.

### Enabling find-in-page

사용자가 문서를 쉽게 검색할 수 있도록 페이지 내 찾기 기능을 지원할 수 있다.

![스크린샷 2025-06-25 오후 1 48 23](https://github.com/user-attachments/assets/385e07ec-d26f-47a8-a338-99cba760d532)

기존의 findNavigator modifier는 WebView와 완벽하게 작동하므로 간단하게 페이지 내 찾기 기능 지원을 추가할 수 있다.

상단바에 탐색 버튼까지 추가해준다.

![스크린샷 2025-06-25 오후 1 50 46](https://github.com/user-attachments/assets/b15c635f-7d30-4f2a-92c3-79643e228edd)

iOS 및 iPadOS에서는 찾기 탐색기가 화면 키보드에 표시되거나 웹뷰 하단에 표시된다.

![스크린샷 2025-06-25 오후 1 51 36](https://github.com/user-attachments/assets/ce968f4c-1f7e-4d11-adcd-86fcde48df4b)

macOS 및 visionOS에서는 웹 뷰 상단에 표시된다.

### scrolling to a position

더 나은 접근성을 위해 스크롤링을 개선해보자

문서를 탐색하는 또 다른 쉬운 방법은 사이드바에서 섹션을 선택하고 웹 뷰가 해당 섹션으로 스크롤되도록 하는 것이다.

웹뷰의 스크롤 위치를 선택된 섹션과 동기화해야 사용자가 현재 위치를 알 수 있다.

![스크린샷 2025-06-25 오후 1 55 56](https://github.com/user-attachments/assets/5bd5a75c-777e-47d5-89f6-0a5358892ccd)

위처럼 사이드바에서 Transportation을 선택했을때 해당 섹션으로 이동한다.

![스크린샷 2025-06-25 오후 1 57 25](https://github.com/user-attachments/assets/1b2f11ca-b914-42c2-9086-65bcdc4b27b7)

앞서 설명한 callJavaScript를 사용할건데 이번에는 인수로 구성된 딕셔너리를 제공한다.

이 인수의 키값은 JavaScript에서 로컬변수로 표시되며 그 값은 JavScript 값으로 변환된다.

![스크린샷 2025-06-25 오후 2 00 28](https://github.com/user-attachments/assets/4bfe810a-d11d-45cd-b31f-b13bf2640cce)

View로 돌아와서 스크롤 위치와 섹션을 제어하기 위해 State를 추가한다.

WebView에 스크롤 위치를 연결하려면 새로운 webViewScrollPosition modifier를 사용한다.

이제 스크롤 위치에서 scrollTo를 사용하고 섹션의 계산된 위치를 전달하면 섹션이 변경될 떄마다 스크롤 위치를 설정할 수 있다.

사이드바를 사용하여 특정 섹션으로 스크롤 할 수 있으니 스크롤 시 사이드바도 업데이트해보자.

![스크린샷 2025-06-25 오후 2 04 39](https://github.com/user-attachments/assets/ced0950f-5cb3-4a99-8714-136ab88bd9d3)

새로운 webViewOnScrollGeometryChange modifier를 사용하자

contentOffset 또는 크기와 같은 WebView의 스크롤 Geometry가 변경될 때마다 해당 modifier는 제공된 변경을 적용하고 변환된 값이 변경되면 클로저를 호출한다. 

클로저 내에서 새로운 스크롤이 오프셋에 가장 가까운 섹션을 계산하고 선택된 섹션을 업데이트 한다.

### 자료출처

https://developer.apple.com/kr/videos/play/wwdc2025/231/



