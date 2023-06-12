# Updated onChange Modifier

<img width="1345" alt="스크린샷 2023-06-12 오전 10 13 50" src="https://github.com/ehrldyd15/WWDC/assets/46097621/c2c53108-6437-43ae-ade2-1712b2ab876b">

이제 onChange 수정자를 초기에 실행할 수 있으며 뷰가 처음 표시될 때 실행되므로 onAppear 수정자를 제거할 수 있다. 

또한 onChange 수정자는 이전 값과 새 값도 제공하므로 많은 시나리오에서 유용하다.

<img width="1343" alt="스크린샷 2023-06-12 오전 10 17 32" src="https://github.com/ehrldyd15/WWDC/assets/46097621/4bc5f013-edbe-49e1-84aa-6624efd953a7">

initial 옵션을 true로 하면 value가 자동으로 초기화된다. 하지만 버튼을 누르지 않았기 때문에 oldValue와 newValue는 각 0이 된다.

하지만

<img width="1337" alt="스크린샷 2023-06-12 오전 10 19 26" src="https://github.com/ehrldyd15/WWDC/assets/46097621/add462ce-c14b-403f-befe-e2e1a8720cb6">

initial 옵션을 false로 바꾸면 자동으로 초기화되지는 않고, 버튼을 눌러야지만 oldValue와 newValue는 각 0, 10으로 값이 할당된다.

콘솔창에 빨간 박스 위에 로그는 modifier 수정전에 찍힌것이니 무시하도록 하자.