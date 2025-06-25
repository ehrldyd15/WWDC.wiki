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

1. WebPage에 원격 URL을 로드 이는 load API와 URL요청으로 처리

2. HTML 문자열과 기본 URL을 API에 제공하여 HTML 콘텐츠를 직접 로드
 
3. WebPage는 웹 아카이브 데이터와 같은 다양한 유형의 데이터를 직접 로드하는 것도 지원한다.

![스크린샷 2025-06-25 오전 10 43 19](https://github.com/user-attachments/assets/9dd22a71-c1b0-405d-9892-184268645b4d)

변경사항에 쉽게 반응할 수 있도록 class에 @Observable을 적용하고 URL을 웹페이지에 로드하는 함수를 만든다.









