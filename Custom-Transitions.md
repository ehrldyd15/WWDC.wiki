# Custom Transitions

<img width="1345" alt="스크린샷 2023-06-09 오전 10 40 41" src="https://github.com/ehrldyd15/WWDC/assets/46097621/3d32131e-3220-46b4-b554-b995c5cc4f64">

<img width="1345" alt="스크린샷 2023-06-09 오전 10 40 48" src="https://github.com/ehrldyd15/WWDC/assets/46097621/41f87282-7f8a-4e6a-b420-a865e100175f">

위와 같이 일반적으로 버튼을 누르면 Rectangle이 나타났다 사라지는 로직이다.

<img width="1350" alt="스크린샷 2023-06-09 오전 10 59 18" src="https://github.com/ehrldyd15/WWDC/assets/46097621/839bb7de-10b0-4d27-bb0e-3ee5bf1bf9a3">

이것이 핵심이다. 뷰의 핵심은 3가지다. 상황에 맞게 애니메이션을 실행해주면 된다. 아래에서는 willAppear를 통하여 뷰가 나타날떄 애니메이션을 작동해준다.

<img width="1343" alt="스크린샷 2023-06-09 오전 10 59 53" src="https://github.com/ehrldyd15/WWDC/assets/46097621/8ef54087-4463-45fe-9831-014dc1814c3b">

<img width="1340" alt="스크린샷 2023-06-09 오전 11 00 29" src="https://github.com/ehrldyd15/WWDC/assets/46097621/40d3faa7-cbcc-4fb0-859a-7822a1700699">

일반적으로 뷰가 나타났다 사라지는 애니메이션

<img width="1338" alt="스크린샷 2023-06-09 오전 11 01 05" src="https://github.com/ehrldyd15/WWDC/assets/46097621/1ca856fa-bbbd-4b4b-a531-a71f9ae30960">

뷰가 로테이션 되는 애니메이션이다. 하지만 한쪽방향으로만 로테이션을 돈다.

<img width="1346" alt="스크린샷 2023-06-09 오전 11 01 41" src="https://github.com/ehrldyd15/WWDC/assets/46097621/d578df2b-5408-4443-9424-916ddfad6ce4">

코드를 조금 바꿔서 뷰가 사라진 후에 로테이션했던 반대방향으로 다시 나타난다.