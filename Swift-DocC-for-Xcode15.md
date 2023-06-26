# Swift-DocC for Xcode15

- Xcode15에서 새로운 Documentation Preview 에디터를 사용하여 에디터를 떠나지 않고도 preview로 실시간 확인이 가능

- 소스코드안에서 코딩도하고 문서도 주어진 마크다운 형식대로 만들면 그 자체로 문서화가 되게끔 하는 것

- Xcode의 Quick Help를 사용했을때도 적용되는데 Xcode15부터 기존과는 다르게 표출

## Xcode15 미만에서의 Quick Help

<img width="561" alt="스크린샷 2023-06-26 오후 3 04 39" src="https://github.com/ehrldyd15/WWDC/assets/46097621/2469694c-5b27-4909-9599-f2e4a2cc16e2">

<img width="616" alt="스크린샷 2023-06-26 오후 3 04 56" src="https://github.com/ehrldyd15/WWDC/assets/46097621/821a4783-2151-46b6-b692-d8aabca783b4">

## Xcode 15부터

내부적으로 만들어줬던 타이틀들이 제거되며(Sumamry, Declaration, Discussion) 가장 위쪽에 Path정보와 직관적으로 변경

![스크린샷 2023-06-26 오후 3 10 25](https://github.com/ehrldyd15/WWDC/assets/46097621/38795517-be2d-4f98-9c7f-7f31118aa6c9)

Xcode15에서는 Quick Help 뿐만이 아닌, 코드 오른쪽에 preview로 볼 수 있는 공간이 따로 생성되어 완전히 새로운 경험을 제공

실시가능으로 markdown을 변경하면 오른쪽 preview도 실시간으로 반영됨

![스크린샷 2023-06-26 오후 3 11 01](https://github.com/ehrldyd15/WWDC/assets/46097621/ba6f786d-1364-4963-96fe-3dc069c5798b)

## 웹 문서 Swift-DocC

Swift-DocC 형태로 사용하면 관련 API에 대한 페이지를 자동으로 생성해줌

Xcode에서 Build Documentation을 선택하면, Xcode가 프로젝트의 모든 종속성에 대한 문서도 생성하므로 타사 라이브러리에 의존하는 경우 이러한 문서도 같이 표시됨

![스크린샷 2023-06-26 오후 3 16 30](https://github.com/ehrldyd15/WWDC/assets/46097621/53c07e8e-b121-47ab-bf8c-7a704aa52bd9)

Swift-DocC에 관한 문법이 궁금하면 WWDC2022 영상의 [Improve the discoverability of your Swift-DocC content](https://developer.apple.com/videos/play/wwdc2022/110369/) 참고

## Preview로 문서 보완하기

Xcode15부터 markdown에 관한 preview가 제공되기 때문에 실시간으로 주석을 코드 바로 위에 작성하면 작성된 문서를 볼 수 있고 사진 넣기도 가능

![스크린샷 2023-06-26 오후 3 19 17](https://github.com/ehrldyd15/WWDC/assets/46097621/ac5e60bd-f668-4dbc-9764-a9e06ee4e798)

markdown파일에서는 틸트 2개로 클래스나 구조체 이름을 감싸 놓으면 자동으로 위에서 정의한 페이지로의 링크가 생성됨

아래 문서는 .md 형태의 파일

![스크린샷 2023-06-26 오후 3 21 39](https://github.com/ehrldyd15/WWDC/assets/46097621/e4b58379-2f02-4e6a-8692-c218a6a7ed65)

## Swift-DocC로 문서 가독성 높이기 예제 문서

1. 기존에는 단락이 수직으로 되어 있어서 읽기가 어려움

![스크린샷 2023-06-26 오후 3 23 09](https://github.com/ehrldyd15/WWDC/assets/46097621/7857bb71-df66-4725-a741-e8d69bb6dee8)

@Row, @Colume 사용하여 수직으로 단락과 이미지가 나누어져 있었지만, 이미지를 오른쪽으로 이동시킴

![스크린샷 2023-06-26 오후 3 24 37](https://github.com/ehrldyd15/WWDC/assets/46097621/14a097a6-6f91-4514-9445-78c9424e8d65)

@Column 옆에 사이즈를 조절하여 이미지의 사이즈 조절도 가능

![스크린샷 2023-06-26 오후 3 24 43](https://github.com/ehrldyd15/WWDC/assets/46097621/f3df370a-2bc3-41ca-91cc-d1fe4b6dc937)

2. 기존에는 Localization에 관한 내용이 있는데 각 English, Chinese, Spanish가 있는 상태이지만 수직으로 되어 있어서 같은 단락임에도 나누어져 있는 느낌을 줌

![스크린샷 2023-06-26 오후 3 26 35](https://github.com/ehrldyd15/WWDC/assets/46097621/16cfd860-db4f-44e9-8f50-31da79b2bb82)

Tab Navigator를 사용하여 같은 내용의 레벨을 묶을 수 있다.

@TabNavigatior, @Tab을 사용하면 오른쪽처럼 연관있는 자료끼리 tab이 생긴다.

![스크린샷 2023-06-26 오후 3 27 11](https://github.com/ehrldyd15/WWDC/assets/46097621/def1fd7e-07ea-44cf-9a18-b92581a2b8ea)

3. 비디오 정보를 넣고 싶을때는 @Video 키워드를 사용한다.

![스크린샷 2023-06-26 오후 3 29 07](https://github.com/ehrldyd15/WWDC/assets/46097621/e6b084b4-b98e-40bf-8871-f1bcfc3bc815)

4. 아래 파란색 부분을 더욱 눈에 띄게 만들고 싶을때는

![스크린샷 2023-06-26 오후 3 32 09](https://github.com/ehrldyd15/WWDC/assets/46097621/ae8e6a83-74b6-4de7-af41-2c20c98d0e18)

@Metadata로 이미지를 넣고, 컬러 설정이 가능

@PageImage와 @PageColor를 사용

@PageColor는 accent color로 적용되며 가운데 영역을 중심으로 퍼져나가도록 적용됨

![스크린샷 2023-06-26 오후 3 32 56](https://github.com/ehrldyd15/WWDC/assets/46097621/e37ccada-22a4-45d4-9fb1-6a8fac8bfe7b)

## 테마 설정 방법

앱의 성격에 따라 색상과 글꼴이 다를 수 있는데 이 모든것을, 전반적으로 문서에 적용되도록 하는 json 형태로 설정도 가능

![스크린샷 2023-06-26 오후 3 34 25](https://github.com/ehrldyd15/WWDC/assets/46097621/03391d2e-99c9-41d3-a415-24dffa467fa2)

## Swift-DocC 최종 목표

Swift-DocC를 잘 작성해놓으면 이제는 애플 swift 문서처럼 검색도 가능하고, 

설명도 깔끔하게 있기 때문에 자기 자신이 만든 코드를 아래처럼 문서화와 체계적으로 살펴볼 수 있는 하나의 문서와 소스코드의 통합을 이루는 것

![스크린샷 2023-06-26 오후 3 35 35](https://github.com/ehrldyd15/WWDC/assets/46097621/5fa6f390-c38b-4a1c-b6aa-e60cc67cc8b2)

정적 호스팅 서비스에 게시하는 방법은 [WWDC2022에서의 Swift-DocC영상](https://developer.apple.com/videos/play/wwdc2022/110369/)을 참고

**참고 자료**

https://ios-development.tistory.com/1402

https://developer.apple.com/videos/play/wwdc2023/10244/

https://developer.apple.com/videos/play/wwdc2022/110369/