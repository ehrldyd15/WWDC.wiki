# Animation Complete Callback

<img width="1348" alt="스크린샷 2023-06-12 오전 9 04 51" src="https://github.com/ehrldyd15/WWDC/assets/46097621/3e40c21f-af04-4498-b8ff-c539f07fbc82">

이제 SwiftUI에는 애니메이션이 실제로 완료된 시점과 뷰에서 제거된 시점을 찾을 수 있는 내장된 방법이 있다.

<img width="1343" alt="스크린샷 2023-06-12 오전 9 10 45" src="https://github.com/ehrldyd15/WWDC/assets/46097621/f9256c7e-6059-4dc2-9615-c05f98c43cf9">

completionCriteria의 인자로 .logicallyComplete 옵션을 부여하면 애니메이션이 실제로 완료된 시점에서 프린트가 찍힌다. 

<img width="1337" alt="스크린샷 2023-06-12 오전 9 15 57" src="https://github.com/ehrldyd15/WWDC/assets/46097621/8b623d14-ef01-4403-abd0-7c8291cfc946">

completionCriteria의 인자로 .removed 옵션을 부여하면 애니메이션이 뷰에서 제거된 시점에서 프린트가 찍힌다.


