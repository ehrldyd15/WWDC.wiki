# New Navigation Stack

![스크린샷 2022-06-13 오후 12 39 57](https://user-images.githubusercontent.com/46097621/173276462-64ade894-0eb8-4ee8-b3bb-65239b57c14f.png)

위의 빨간색 박스에 인트값을 설정하면 네비게이션이 작동하지 않는다.

![스크린샷 2022-06-13 오후 12 42 24](https://user-images.githubusercontent.com/46097621/173276478-11d407f5-9915-4f6c-935c-72a5ccf8199b.png)

위처럼 value값과 타입이 일치해야해서 숫자로 바꿔주면 이동이 가능해진다.

![스크린샷 2022-06-13 오후 12 45 40](https://user-images.githubusercontent.com/46097621/173276485-71bface6-b0de-417c-800f-9ac6664c258f.png)

버튼을 만들어서 위의 코드를 넣어주면 바로 전 화면으로 이동한다.

![스크린샷 2022-06-13 오후 12 45 46](https://user-images.githubusercontent.com/46097621/173276491-d942b592-7d7c-4a93-b9da-9346d5323185.png)

깔끔하게 전 화면으로 돌아온다.

![스크린샷 2022-06-13 오후 12 46 55](https://user-images.githubusercontent.com/46097621/173276499-749fbb01-9a9c-4fa5-b062-b8717ad7c95f.png)

NavigationLink를 하나 더 넣어주면

다음 화면으로 넘어갈때마다 계속 NavigationLink가 생성되며 화면을 무한히 이동할 수 있게된다.

![스크린샷 2022-06-13 오후 12 49 13](https://user-images.githubusercontent.com/46097621/173276507-6e66b852-2b6e-4cfd-9d6d-57722c81b78b.png)

위 코드를 입력하고나서..

예를들어 화면을 5번 이동을 한 후에 'Pop To Root' 버튼을 누르면 stack = .init()에 의하여 가장 처음 화면으로 돌아온다.

![스크린샷 2022-06-13 오후 12 49 18](https://user-images.githubusercontent.com/46097621/173276517-987621fd-a565-4480-b6b4-07cfcbefe78b.png)

깔끔하게 처음화면으로 돌아왔다.

### 참고자료

https://www.youtube.com/watch?v=thT00pe9epg

(12:15)