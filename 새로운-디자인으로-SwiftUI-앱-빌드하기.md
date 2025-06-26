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

## Search

## Controls

## Liquid Glass effects

## Next steps 