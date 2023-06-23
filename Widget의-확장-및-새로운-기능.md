# Widget의 확장 및 새로운 기능

## Widget의 확장

### 기존의 Widget은 두곳에서만 존재 

- iOS14에서 홈 화면에 위젯

- iOS16에서 WidgetKit API를 사용하여 잠금 화면에 위젯 

### 앞으로 위젯은 4곳에서도 사용 가능하도록 확장됨

- Mac의 데스크탑

- iPad의 잠금 화면

- iPhone의 새로운 StandBy 모드

- Apple Watch의 새로운 Smart Stack

![스크린샷 2023-06-23 오전 10 07 16](https://github.com/ehrldyd15/WWDC/assets/46097621/7aa4f09f-4524-4afe-a005-d74b8be23eda)

## 위젯의 새로운 기능

### Content margin

- 위젯의 본문에 자동으로 적용되는 padding이며, 콘텐츠가 위젯 컨테이너의 가장자리에 가까워지는 것을 방지

- Content margin은 위젯이 표시되는 환경에 따라 더 크거나 작을 수 있음

![스크린샷 2023-06-23 오전 10 14 49](https://github.com/ehrldyd15/WWDC/assets/46097621/780d6a06-c208-401b-bbcc-f7da310cf864)

단, Content Margin은 watchOS 10 이상에서 위젯의 safe area 콘텐츠 여백 사용으로 대체되었음

SwiftUI에서 사용했던 ignoresSafeArea()같은 메소드를 사용해도 안쓴것과 동일하게 적용됨

(safeArea를 강제하게하는 애플의 의도)

![스크린샷 2023-06-23 오전 10 20 26](https://github.com/ehrldyd15/WWDC/assets/46097621/1323b298-1a83-486e-ae4f-93b8c6670947)

ignoreSafeArea()는 더 이상 무의미

단, ignoresSafeArea()대신에 contentMarginsDisabled를 추가하여 safe area를 비활성화가 가능

![스크린샷 2023-06-23 오전 10 22 18](https://github.com/ehrldyd15/WWDC/assets/46097621/ecd1ca49-1813-4229-b5f6-526d786c5b43)

## 잠금화면에서의 위젯

위젯은 렌더링 모드로 표시 (`렌더링 모드`: 위젯의 채도가 낮아지고, 자동으로 잠금 화면 배경과 어울리는 적절한 색상이 지정됨)

![스크린샷 2023-06-23 오전 10 23 35](https://github.com/ehrldyd15/WWDC/assets/46097621/e21d752f-499e-4be8-be86-ee29dad681dd)

또 맨 오른쪽의 경우, Night mode로 될 때 아래처럼 돌고래가 배경색과 같아지면서 안보이는 케이스가 존재

![스크린샷 2023-06-23 오전 10 28 41](https://github.com/ehrldyd15/WWDC/assets/46097621/d0213295-c20d-4b3e-b9d3-a690cce8048a)

랜더링 모드에 있을 때 위 현상을 막기 위해서 배경을 제거하는 방법?

`widgetRenderingMode` 환경 변수를 사용하여 현재 렌더링 모드 감지가 가능

Avatar의 includesBackground 매개변수에 vibrant가 아닐때는 false로 떨어지게끔 설정 (vibrant가 나이트 모드를 의미)

![스크린샷 2023-06-23 오전 10 33 19](https://github.com/ehrldyd15/WWDC/assets/46097621/320bc5f2-9151-47de-a34d-5da3f68849ab)

![스크린샷 2023-06-23 오전 10 33 41](https://github.com/ehrldyd15/WWDC/assets/46097621/cf9e7669-703e-4b3e-893f-eb9e12f86a90)

**참고자료** 

https://ios-development.tistory.com/1401

https://developer.apple.com/wwdc23/10027