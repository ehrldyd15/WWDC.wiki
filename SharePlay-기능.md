# SharePlay 기능

## SharePlay란?

- 하나의 `그룹`을 만들고 실시간으로 무엇을 하고 어떤 활동을 하고 있는지 공유를 하는 것 (FaceTime, EMssage, AirDrop으로 공유 가능)

- iOS17부터 AirDrop을 통해 SharePlay제공이 가능 (장치를 하나로 묶으면 SharePlay가 시작)

- 공유할 사용자 이름이나 이메일이 필요 없이 `에어드롭`만 있으면 손쉽게 가능

- Group Activities에서 `end-to-end` 암호화 채널을 제공하여 Apple은 SharePlay를 통해 전송된 앱 데이터를 볼 수 없음

- SharePlay를 사용할 수 있게하는 `GroupActivities`를 통해 어떤 앱이든지 그룹을 활동에 통합하고 활동에 참여한 참가자 간에 신속한 데이터 전송이 가능

- SharePlay의 장점 중 하나는 앱이 이미 존재하는 그룹을 활용할 수 있음

(SharePlay는 iOS, iPadOS, macOS, tvOS에서 모두 사용 가능)

## SharePlay 사용 방법

### import `GroupActivies`

![스크린샷 2023-06-22 오후 3 41 51](https://github.com/ehrldyd15/WWDC/assets/46097621/45a72f6f-e0bc-427d-b67f-f08020245768)

### struct형태에 `GroupActivity` 프로토콜을 준수하여 액티비티의 기능을 따르게 정의

![스크린샷 2023-06-22 오후 3 42 37](https://github.com/ehrldyd15/WWDC/assets/46097621/ac0310e0-3399-4a95-9421-cfdce75ede95)

### GroupActivity를 따르게 정의

![스크린샷 2023-06-22 오후 3 43 06](https://github.com/ehrldyd15/WWDC/assets/46097621/d5025b32-600d-4952-b636-56eb895019fc)

### metadata는 AirDrop으로 그룹을 요청하면 아래와 같이 상대방에게 title, subtitle, image, type정보를 가지는 푸시 노티 형태로 전송됨

![스크린샷 2023-06-22 오후 3 44 05](https://github.com/ehrldyd15/WWDC/assets/46097621/56cbe6fd-50c8-429a-b0da-01c5668fdaae)

### metadata 적용 시 주의사항

- 메타데이터의 title은 앱 이름이 아니라 그룹이 시작한 활동 이름을 명시해야함

- subtitle에는 활동에 대한 더 자세한 정보를 제공

- previewImage는 앱의 아이콘이 아니라 그룹 활동에 어울리는 이미지를 넣어야함

## SharePlay 구현 시 주의사항

아래와 같이 앱에서 직접 제공해야하는 SharePlay 버튼

![스크린샷 2023-06-22 오후 3 45 45](https://github.com/ehrldyd15/WWDC/assets/46097621/2ef18b60-5549-4417-8e23-3c9ea6284f9b)

metadata에는 상태 변경에 관한 내용도 담을 수 있는데, 

여기서 다른 사람이 보았을때 상태 변경이 일어난 사람이 어떤 활동을 하고 있는지 알 수 있게끔 알도록 내용을 남길 것

![스크린샷 2023-06-22 오후 3 47 05](https://github.com/ehrldyd15/WWDC/assets/46097621/f353f0d6-1311-413e-8a36-dd28df0eb098)

모든 앱은 SharePlay를 사용할 수 있고 그렇다는 것은 모든 앱은 FaceTime, Messsages, AirDrop 그룹에 접근할수 있는 기회가 있음

**참고 자료**

https://www.apple.com/kr/newsroom/2021/11/shareplay-powers-new-ways-to-stay-connected-and-share-experiences-in-facetime/

https://ios-development.tistory.com/1400

https://www.apple.com/kr/newsroom/2021/11/shareplay-powers-new-ways-to-stay-connected-and-share-experiences-in-facetime/

https://developer.apple.com/videos/play/wwdc2023/10239/