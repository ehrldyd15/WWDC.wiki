# Swift의 새로운 기능 2

## Swift Macro 기능

- Swift Macro가 나온이유?

  언어 자체의 기능을 확장하여 상용구를 제거하고 Swift의 Expression을 더 많이 활용 가능

  Swift의 디자인은 형식이 적고 읽기 쉽고, 쓰기 쉬운 명확하고 간결한 코드로 작성 가능한 Expression(표현력)이 핵심

ex) assert문에서 조건이 거짓이면 프로그램을 중지하지만 그런 경우 무엇이 잘못되었는지에 대한 정보를 거의 얻지 못하고 파일과 줄 번호만 획득이 가능

<img width="285" alt="스크린샷 2023-07-12 오전 10 42 29" src="https://github.com/ehrldyd15/WWDC/assets/46097621/8797a781-ccc7-4e69-8421-3fc8f0d3f660">

- 기존에 XCTest에서는 두 값을 개별적으로 사용하는 assert-equal 작업을 제공하므로 에러가 발생했을때 코드만 보고 바로 두 값이 같지 않다는 것을 알아챌수있음

<img width="666" alt="스크린샷 2023-07-12 오전 10 43 26" src="https://github.com/ehrldyd15/WWDC/assets/46097621/32cef77d-1ed6-4fa9-8335-1aecbb07120d">

- 애플에서 테스트 말고도 swift에서 이러한 기능을 만들려면 어떻게 처리해야하는지 고민이 되었고 그렇게하여 Swift Macro가 나오게 됨

- assert라는 매크로를 확장하여 #assert로 생성

<img width="436" alt="스크린샷 2023-07-12 오전 10 48 06" src="https://github.com/ehrldyd15/WWDC/assets/46097621/57b7622d-d1a5-45dc-be46-9b8962cbb828">

- Macro는 유형이나 함수와 마찬가지로 API이므로 Macro를 정의하는 모듈을 import해야 사용이 가능

  PowerAssert 매크로: 오픈소스 Swift 패키지인 [power asserts 라이브러리](https://github.com/kishikawakatsumi/swift-power-assert)에서 가져옴

<img width="578" alt="스크린샷 2023-07-12 오전 10 49 53" src="https://github.com/ehrldyd15/WWDC/assets/46097621/d7b80735-467d-49a8-8a55-99accf0749df">

- assert 매크로 선언부 - 함수처럼 생김

<img width="481" alt="스크린샷 2023-07-12 오전 10 50 21" src="https://github.com/ehrldyd15/WWDC/assets/46097621/dcdaf49e-5561-4ea7-89a9-329ce753ca36">

- 대부분의 macro는 문자열을 통해 모듈 및 type을 지정하는 externalMacro로 정의

<img width="717" alt="스크린샷 2023-07-12 오전 10 51 13" src="https://github.com/ehrldyd15/WWDC/assets/46097621/37e46e25-5313-435e-904f-dbbbab524b40">

## Swift Macro 동작 원리

1. externalMacro는 스위프트 컴파일러와 다른 곳에 존재

2. 스위프트 컴파일러가 Macro에 접근하여 해당 기능을 사용

3. 플러그인은 새로운 소스 코드를 생성한 다음 다시 Swift Compiler에 통합

<img width="1293" alt="스크린샷 2023-07-12 오전 10 52 43" src="https://github.com/ehrldyd15/WWDC/assets/46097621/3b579b7f-d1eb-468b-a056-1c6653844666">

## Swift Macro 5가지 roles

- macro를 정의할 때 위쪽에 @freestanding(epression)과 같은 키워드를 사용

  @freestanding(epression): 값을 생성할 수 있는 모든 곳에서 사용할 수 있기 때문에 식 매크로 유형으로 정의한것

<img width="721" alt="스크린샷 2023-07-12 오전 10 54 23" src="https://github.com/ehrldyd15/WWDC/assets/46097621/23a5d0ca-e043-4bec-a7e7-0bb9e1a479c8">

- 매크로의 5가지 roles

1. attached(member): type 또는 extrension에서 새 맴버를 추가한다는 의미

2. atteched(peer): 비동기 메소드의 completion handler 버전을 생성하는것과 같이 특정 작업에 의해 연결된 작업을 수행할 때 사용

3. attached(accessor): 접근자 매크로이며, property에 대한 특정 작업을 수행하는 것 (property wrapper와 비슷하지만 더 유연한 방식으로 추상화가 가능)

4. attahced(memberAttreibute): type이나 표현식 선언부에 property wrapper와 같은 속성을 추가할 수 있는 매크로 유형

5. attached(conformance): type이나 표현식에 프로토콜과 같은 타입들을 준수하게끔 할 수 있는 매크로 유형

<img width="1173" alt="스크린샷 2023-07-12 오전 10 57 00" src="https://github.com/ehrldyd15/WWDC/assets/46097621/ed9e6dda-18a0-485f-85e1-c80aaa4d4401">

ex) Combine에서 ObseravableObject를 준수하도록 하고 내부 프로퍼티들은 모두 @Published를 선언해야하는데 이 때 Swift Macro를 사용하여 중복 코드 제거와 함께 깔끔하게 사용이 가능

(Swift Macro 적용 전)

<img width="498" alt="스크린샷 2023-07-12 오전 10 58 23" src="https://github.com/ehrldyd15/WWDC/assets/46097621/5f4d733a-0aa3-4c14-b4a9-fa0613a669f2">

(Swift Macro 적용 후) - @Observable 매크로 사용

<img width="470" alt="스크린샷 2023-07-12 오전 10 59 11" src="https://github.com/ehrldyd15/WWDC/assets/46097621/067e8718-737a-4e38-b3ec-7ccbf7a803f0">

- @Observable 매크로의 role은 세 가지

<img width="671" alt="스크린샷 2023-07-12 오전 10 59 46" src="https://github.com/ehrldyd15/WWDC/assets/46097621/bc17eb5e-93b5-42cf-88b5-a49e8fb56143">

(매크로로 인해서 생략된 코드들 - dimmed 된 영역)

<img width="1258" alt="스크린샷 2023-07-12 오전 11 01 07" src="https://github.com/ehrldyd15/WWDC/assets/46097621/0069ac84-836e-458f-83bd-328cdb33622b">

- Swift Macro에 의해서 코드가 지나치게 추상화 된다고 생각 할 수 있지만, 애플에서는 이를 위해 Xcode에서 손쉽게 매크로가 어떻게 확장되어 있는지 확인이 가능

  오른쪽마우스 -> Exapnd Macro 선택

<img width="710" alt="스크린샷 2023-07-12 오전 11 01 51" src="https://github.com/ehrldyd15/WWDC/assets/46097621/3becc013-e509-411d-b013-b6876ed2bffc">

**참고 자료**

https://ios-development.tistory.com/1407

https://github.com/kishikawakatsumi/swift-power-assert

https://developer.apple.com/videos/play/wwdc2023/10164/