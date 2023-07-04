# Swift의 새로운 기능

## 스의프트의 새로운 기능

- [swift-evelution](https://github.com/apple/swift-evolution)에서 애플한테 제안을 하는데, 

   이 제안을 애플에서 검토 후 받아들이는데 이번에 추가된 새로운 기능이 다수 존재

- 애플에서는 따로 커뮤니티를 만들어서 개발에 관한 부분을 활성화하기 위해서 [Swift.org](https://www.swift.org/)에서도 다양한 활동 수행

  if/else 및 switch 문을 표현식으로 사용이 가능

  Type check 속도 향상

  Generics 사용 방법의 편의성 (each 키워드)

## ifelse 및 switch 문을 표현식으로 사용

### if/else 및 switch문을 등호 뒤에도 사용이 가능

- 이전 코드) 읽기 어려운 상항 연산자로 초기화하는 상태

<img width="561" alt="스크린샷 2023-07-04 오전 10 18 25" src="https://github.com/ehrldyd15/WWDC/assets/46097621/274a3b9f-1c20-40e4-b384-188ac8477dba">

- 변경 코드) 읽기 쉬운 코드로 변경이 가능

<img width="642" alt="스크린샷 2023-07-04 오전 10 18 28" src="https://github.com/ehrldyd15/WWDC/assets/46097621/521bf9c7-7283-486c-a6ee-16f0b0c2c399">

### 원래는 closure를 사용하여 초기화 했다면, 이제는 표현식으로 편하게 사용 가능

- 이전 코드) closure를 사용하여 초기화

<img width="659" alt="스크린샷 2023-07-04 오전 10 20 19" src="https://github.com/ehrldyd15/WWDC/assets/46097621/db816283-d307-462c-8145-871c4e89f2cb">

- 변경 코드) if문이 표현식으로 사용할 수 있기 때문에 단순히 사용 가능

<img width="637" alt="스크린샷 2023-07-04 오전 10 20 23" src="https://github.com/ehrldyd15/WWDC/assets/46097621/caa94caf-852b-4ef9-87e4-7202dab362d8">

## Type check 속도 향상

- 원래는 ResultBuilder 사용 시, 컴파일 에러를 발생하는데까지 type을 검색하는데 가능한 많은 유효하지 않은 경로를 탐색하는데 시간이 오래걸렸음

- Swift 5.8부터 type 검사가 훨씬 빨라짐

- 오류 메시지가 더욱 명확해짐

### Swift5.7에서는 부정확한 컴파일 에러가 발생

<img width="1191" alt="스크린샷 2023-07-04 오전 10 32 49" src="https://github.com/ehrldyd15/WWDC/assets/46097621/1f155157-80be-41ca-b876-2a395f8ef2c9">

### Swift5.8 에서는 정확한 컴파일 에러가 발생

<img width="1219" alt="스크린샷 2023-07-04 오전 10 32 55" src="https://github.com/ehrldyd15/WWDC/assets/46097621/8c0dbce1-e21a-43a0-af8a-eccf2801fef9">

## Generics 사용 방법의 편의성 (each 키워드)

### each 키워드 - 인수의 개수를 추상화해주는 기능

- 이전에는 generics를 사용할 때 인수 타입과 반환 타입이 여러개가 생길 때 일일이 다 작성해줘야 하는 번거로움이 존재

<img width="983" alt="스크린샷 2023-07-04 오전 10 37 00" src="https://github.com/ehrldyd15/WWDC/assets/46097621/e68b1e55-ac8f-4db8-a1c8-e27a8587a0ee">

- each를 사용하면 인수의 개수 자체를 추상화하여 일일이 인수의 개수를 추가시켜주지 않아도됨

<img width="994" alt="스크린샷 2023-07-04 오전 10 37 39" src="https://github.com/ehrldyd15/WWDC/assets/46097621/6fdf831d-91b8-49c4-a981-7e9cf819d507">

-> 사용하는쪽 코드

<img width="1037" alt="스크린샷 2023-07-04 오전 10 38 33" src="https://github.com/ehrldyd15/WWDC/assets/46097621/bf9e913d-f634-470b-899e-37b808450e2d">

**참고 자료**

https://ios-development.tistory.com/1406

https://github.com/apple/swift-evolution

https://developer.apple.com/videos/play/wwdc2023/10164/