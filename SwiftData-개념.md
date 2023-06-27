# SwiftData 개념

- iOS17+ 에서 제공

- Swift macro가 제공하는 표현식을 제공

- @Model 키워드로 사용

- SwiftData는 즉시 사용할 수 있도록 기본적인 value type 프로퍼티를 기본적으로 포함

  기본 타입 (String, Int, Double, ...)

  Collection 타입 (Array, Set, Dictionary)

  기타 (Struct, Codable)

- SwiftData 모델은 타입을 관계로 참조함

  모델 유형 간에 link를 만들 수 있음

## @Model

- import SwiftData로 모듈 임포트

![스크린샷 2023-06-27 오전 9 14 21](https://github.com/ehrldyd15/WWDC/assets/46097621/55dc6a80-d7ab-43a5-90a8-cd4e73215287)

- SwiftData를 사용하려는 클래스 바로 위에 @Model을 선언

![스크린샷 2023-06-27 오전 9 16 01](https://github.com/ehrldyd15/WWDC/assets/46097621/65868486-0a40-4f49-8eed-23215f0e04c8)

## MetaData (@Model, @Attribute, @Relationship)

- @Model: SwiftData 모델임을 선언

- @Attribute: 고유성 제약 조건을 추가 가능

- @Relationship을 사용하여 모델간의 링크 동작을 변경 할 수 있음

- Transient macro를 사용하여 SwiftData에 특정 프로퍼티를 포함하지 않도록 지시할 수 있음

![스크린샷 2023-06-27 오전 9 18 43](https://github.com/ehrldyd15/WWDC/assets/46097621/638b7dbc-8bdc-45ac-ac02-181d959b9417)

- @Relationship(.cascade)을 사용하여 이 변수가 삭제될때마다 SwiftData에 관련 항목을 모두 삭제하도록 지시하는 것

![스크린샷 2023-06-27 오전 9 19 14](https://github.com/ehrldyd15/WWDC/assets/46097621/c10af27e-7707-4161-8223-8ebdaab399b0)

## ModelContainer, ModelContext 개념

### ModelContainer 개념

- model 타입에 관한 영구적인 backend를 제공 (스키마를 지정하기만 하면, config와 옵션들을 커스텀화할수 있음) 

- 지정하려는 모델 유형 목록을 지정하기만 하면 모델 컨테이너 생성이 가능 

- 컨테이너 설정이 되면 ModelContext로 데이터를 가져오고 저장할 준비가 완료

![스크린샷 2023-06-27 오전 9 21 22](https://github.com/ehrldyd15/WWDC/assets/46097621/87cc8546-f366-4407-b4d2-471b4b83ec62)

![스크린샷 2023-06-27 오전 9 22 55](https://github.com/ehrldyd15/WWDC/assets/46097621/27eb97f0-3068-4807-84ce-8194e9487c31)

### ModelContext 개념

- 모델에 대한 모든 변경 사항을 관찰하고 이에 대해 작동할 많은 작업을 제공

- 업데이트 추적, 데이터 로드, 변경사항 저장, 변경사항 취소할 수 있는 인터페이스

![스크린샷 2023-06-27 오전 9 24 39](https://github.com/ehrldyd15/WWDC/assets/46097621/8c9c59d2-ef65-4aa0-b620-50d6e27a7b85)

#Predicate 키워드를 사용하여 쿼리

![스크린샷 2023-06-27 오전 9 26 06](https://github.com/ehrldyd15/WWDC/assets/46097621/139cfbda-f821-4ae8-b8e8-dd8bd3df7d49)

FetchDescriptor도 같이 사용하여 정렬 순서를 정하고, context.fetch로 데이터를 로드

![스크린샷 2023-06-27 오전 9 26 33](https://github.com/ehrldyd15/WWDC/assets/46097621/5d3c831a-850e-4340-bf89-420c59c7002d)

추가를 하고 싶은 경우 context.insert()사용

![스크린샷 2023-06-27 오전 9 27 05](https://github.com/ehrldyd15/WWDC/assets/46097621/f87ba13a-b339-4ebf-845f-85f24dd6498e)

cf) 삭제할경우 context.delete(myTrip)

(* SwiftData 컨테이너 및 컨텍스트의 작동 방식에 대해 더욱 자세히 알고싶은 경우, "[Dive Deeper into SwiftData](https://developer.apple.com/videos/play/wwdc2023/10196/)" 참고)

## SwiftUI에서의 SwiftData

- SwiftData는 SwiftUI에서 사용하기 쉽게 되어 있음

- SwiftUI에서의 SwiftData를 사용하면 편리한 점

  데이터 저장소 구성이 매우 쉽게 사용 가능: .modelContainer

  SwiftUI에서는 environment에서 model context를 전파함

### ex) SwiftUI에서 SwiftData

- SwiftUI에서 @Query를 사용하면 데이터 사용이 매우 쉬움

- 한 줄의 코드로 데이터베이스에 저장된 모든 항목을 쉽게 로드하고 필터링이 가능

![스크린샷 2023-06-27 오전 9 31 38](https://github.com/ehrldyd15/WWDC/assets/46097621/a09a89cb-a4da-43bf-bf3b-95515b2de732)

- SwiftUI에서 SwiftData를 사용하면 oberserve 기능을 제공되므로 자동으로 리프레시가 됨 (@Published가 필요 없음)

**참고 자료**

https://ios-development.tistory.com/1403

https://developer.apple.com/videos/play/wwdc2023/10187/