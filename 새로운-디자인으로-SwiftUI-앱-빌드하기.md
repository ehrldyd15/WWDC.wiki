# 새로운 디자인으로 SwiftUI 앱 빌드하기

## App structure

NavigationSplitView, TabView, Sheets 등이 Liquid Glass design을 위하여 조정되었다.

### NavigationSplitView

![스크린샷 2025-06-26 오전 10 08 56](https://github.com/user-attachments/assets/43b45004-0461-4db2-98b2-4a1b23e54c5d)

NavigationSplitView 콘텐츠 위에 Liquid Glass 사이드바가 떠있는데 사진이 잘려보인다.

![스크린샷 2025-06-26 오전 10 03 55](https://github.com/user-attachments/assets/21e7e472-ce3f-4f6f-a8ee-965f07e4c4ee)

backgroundExtensionEffect modifier를 사용하면 뷰가 잘림현상 없이 안전영역 밖으로 확장 된다.

![스크린샷 2025-06-26 오전 10 12 49](https://github.com/user-attachments/assets/c7b32592-02d5-484b-ab94-be1f4cd1674e)

사이드바를 잠시 숨기면 이미지는 안전 구역 밖에서 미러링되고 흐려져 모든 내용을 표시하면서 아트워크를 확장한다.

![스크린샷 2025-06-26 오전 10 14 39](https://github.com/user-attachments/assets/eab620cd-4b2d-4c9a-8a25-458c36adf00f)

사이드바 반대편의 Inspector는 더 섬세한 레이어로 콘텐츠를 보여준다.

### TabView

![스크린샷 2025-06-26 오전 10 17 53](https://github.com/user-attachments/assets/2e6a5160-77f7-40d9-b5ff-5c33b2223002)

![스크린샷 2025-06-26 오전 10 18 24](https://github.com/user-attachments/assets/4d204de0-6496-40b2-8178-fb1f99463458)

스크롤을 내리면 탭바가 화살표 방향으로 축소된다. 덕분에 콘텐츠에 집중할 수 있다.

![스크린샷 2025-06-26 오전 10 22 02](https://github.com/user-attachments/assets/672f6415-3628-40d2-81fc-ecddf9854b3b)

tapBarMinimizeBehavior 수정자를 사용하면 되는데 .onScrollDown 방식으로 채택한다.

이 방식으로 반대방향(위로)으로 스크롤하면 탭바가 다시 확장한다.

다른 예시를 살펴보자

![스크린샷 2025-06-26 오전 10 28 40](https://github.com/user-attachments/assets/44e0662e-f4cd-4b56-830a-8ab12c364d5b)

tabViewBottomAccessory를 탭바위에 배치했다. tapBarMinimizeBehavior에 의해서 스크롤을 내리면..

![스크린샷 2025-06-26 오전 10 30 43](https://github.com/user-attachments/assets/5dcaafea-df22-4dce-a55c-62df754ce2e1)

탭바의 축소 동작이 제공하는 추가 공간을 최대한 활용하여 tabViewBottomAccessory를 배치한다.

![스크린샷 2025-06-26 오전 10 34 14](https://github.com/user-attachments/assets/6ebbc9e3-af7a-4b8c-80e9-d6e0a91462d5)

환경변수를 tabViewBottomAccessoryPlacement로 적용하여면 탭바 축소시 악세서리의 콘텐츠를 조정한다.

### Sheets

![스크린샷 2025-06-26 오후 2 08 18](https://github.com/user-attachments/assets/db048ec5-f46f-4398-8ba7-3a9d9bc3bdfd)

iOS26 부터는 시트는 기본적으로 Liquid Glass 배경과 함꼐 삽입된다.

![스크린샷 2025-06-26 오후 2 09 47](https://github.com/user-attachments/assets/e7a11036-5c74-4e97-8f29-5ce9efbc9228)

높이가 낮으면 하단 에지가 디스플레이의 아래 둥근 모서리에 자리한다.

![스크린샷 2025-06-26 오후 2 09 58](https://github.com/user-attachments/assets/42438a59-70fe-49f8-91c8-b9e27417ea09)

중간 높이일떄 Liquid Glass 상태에서 화면 중간에 위치한다

![스크린샷 2025-06-26 오후 2 10 02](https://github.com/user-attachments/assets/a17d2473-e950-4eee-add1-a37bad937eb5)

전체시트로 전환될떄 Liquid Glass 효과가 점점 사라지며 화면 끝에 위치한다.

![스크린샷 2025-06-26 오후 2 16 21](https://github.com/user-attachments/assets/9fc7a643-9f6e-4ca3-abbe-b8958b365349)

기존에는 PresentationBackground를 사용하여 맞춤형 배경을 시트에 적용했었는데 iOS26부터는 presentationDetents를 사용해보자.

다음은 다양한 시트의 종류에 대하여 알아보자

https://github.com/user-attachments/assets/262faa33-50fd-4b2e-9152-ee1f5f7939de

시트는 해당 버튼에서 바로 확장되어 나타난다.

뷰가 확장되며 프레젠테이션 되게 하려면 matchedTransitionSource로 만들고

SheetContent를 navigationTransition으로 표시하자

https://github.com/user-attachments/assets/498af3bc-e9e7-407d-a846-627607e5ae7d

시트와 마찬가지로 메뉴나, 알림, 팝오버 등도 Liquid Glass 제어 기능에서 잘 동작한다.

https://github.com/user-attachments/assets/2a751987-5078-4836-96fa-e3a357f7c8f3

대화 상자도 해당되는 버튼에서 자동으로 확장되며 나타난다.

## Toolbars

![스크린샷 2025-06-26 오후 2 41 10](https://github.com/user-attachments/assets/0e098b96-ad69-4b05-850c-4e63b79b4acb)

ToolbarSpacer API를 활용하여 Item들을 그룹화할 수 있다.

![스크린샷 2025-06-26 오후 2 48 13](https://github.com/user-attachments/assets/84443498-697f-400c-b5c5-975312bb65b4)

하단 바텀시트에서 ToolbarSpacer를 .flexible로 유연한 공간을 만들 수 있다.

![스크린샷 2025-06-26 오후 2 52 42](https://github.com/user-attachments/assets/e007d10d-3848-401b-8646-12d2b2059323)

sharedBackgroundVisibility를 사용하여 항목을 알맞은 그룹으로 배경없이 분류할 수 있다.

![스크린샷 2025-06-26 오후 2 55 29](https://github.com/user-attachments/assets/4c701a54-e2c8-4a66-9ed8-d856f39a7bad)

.badge API 한줄로 Badge도 만들 수 있다.

![스크린샷 2025-06-26 오후 2 57 50](https://github.com/user-attachments/assets/31d52cdd-0f8e-47a5-92a2-153fba0ce325)

일일반적으로 모노크롬 렌더링은 앱의 콘텐츠를 강조하고 가독성을 유지해 준다.

![스크린샷 2025-06-26 오후 3 01 45](https://github.com/user-attachments/assets/099a9bbe-f77c-4688-b060-bff4c08710ff)

tint를 사용하여 아이콘의 색갈을 입힐 수 있지만 모노크롬 렌더링을 사용하면 시각 효과뿐 아니라 의미도 전달할 수 있다.

https://github.com/user-attachments/assets/ae01acbf-9b77-40a8-bff2-40b79cc77cb1

가독성을 유지해주는 자동스크롤 에지 효과는 시스템 툴바 아래의 콘텐츠에 블러효과를 제공한다.

![스크린샷 2025-06-26 오후 3 08 43](https://github.com/user-attachments/assets/b0c0d6a3-de37-4d6c-911a-33266d6c043c)

하지만 위 처럼 뒤에 추가배경 혹은 쉐도우 효과가 있을 경우 간섭을 피하기 위해 효과를 반드시 삭제해야 한다. 

## Search

### Search in the toolbar

![스크린샷 2025-06-26 오후 3 32 39](https://github.com/user-attachments/assets/eaa0517b-2981-4e5c-9a9d-93952f7aeb82)

상단 후행에 검새바가 있는데 Liquid Glass위에 올라가있으며 이 위치에 검색바가 있으면 앱의 콘텐츠가 최대한 검색 가능하도록 해야 한다.

![스크린샷 2025-06-26 오후 3 34 21](https://github.com/user-attachments/assets/009a044e-0015-4f78-886e-3fc9dc24ea42)

NavigationSplitView에 serchable modifier를 적용하는 것은 검색이 NavigationSplitView 전체에 적용되었다는 의미이다.

https://github.com/user-attachments/assets/52a0af9d-8fe1-43de-831d-b449fafbcb01

하단의 검색버튼이 활성화됨과 동시에 키보드 위로 옮겨지며 크기가 확장된다.

이처럼 검색바를 네비게이션 영역에서 최소화 하고 싶다면 searchToolbarBehavior를 사용하면 된다.

### Search as a page

다중탭 검색은 대표적으로 건강앱이 있는데

![스크린샷 2025-06-26 오후 3 56 58](https://github.com/user-attachments/assets/bc921cca-0cd5-497c-b677-880c16303cc9)

특특정 탭을 선택하고 검색을 누르면

![스크린샷 2025-06-26 오후 3 57 09](https://github.com/user-attachments/assets/cb0b11db-c8a0-4f69-99fc-b9fd61646663)

위 처럼 연관된 검색리스트를 볼 수 있으며 검색바를 누르면 키보드가 올라온다.

## Liquid Glass effects

![스크린샷 2025-06-26 오후 4 37 50](https://github.com/user-attachments/assets/067087b3-927c-4404-a855-c505dea85e20)

glassEffect 효과에 의해서 라벨의 배경색이 맞춰진다. 

![스크린샷 2025-06-26 오후 4 44 39](https://github.com/user-attachments/assets/79bcab38-b34a-4e77-93d5-7dc87334af81)

GlassEffectContainer로 확장된 배지 스택의 각뷰가 Glass 효과를 받는다.

https://github.com/user-attachments/assets/7dd419be-ab31-43ab-969c-fcb430542133

그러나 Glass 효과를 받는 뷰는 자신보다 더 큰 영역의 콘텐츠를 샘플링해서 효과를 부여하는데

Glass 뷰 끼리는 콘텐츠를 샘플링할 수 없다.

### 자료출처 

https://developer.apple.com/kr/videos/play/wwdc2025/323/