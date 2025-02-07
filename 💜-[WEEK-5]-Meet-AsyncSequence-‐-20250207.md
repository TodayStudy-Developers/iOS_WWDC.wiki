## 주요 주제
- AsyncStream의 처리 방법과 특징
- RxSwift와 Swift Testing의 차이점과 활용 방안
- Async Sequence를 활용한 Combine 대체 방안

### 원하는 추가 학습
- for 문에서 finish 실행 방법 확인
- RxSwift에서 로직 작성 방법 검토

### AsyncStream
- AsyncStream은 Async Sequence를 준수해서 직접 만들 수 있는 방법임
- AsyncStream으로 변경하기 위해서 클로저에서 일드 발생하는 처리랑 종료하는 처리를 같이 하는 것 같음


### RxSwift
- RxSwift로 로직 짜고 Swift Testing으로 해야지 하고 시작했는데 expectation, wait이 없어서 찾아보니까 Sync의 Context를 지원한다고 해서 처음 써봤음
- 21년도에 나온 건데 생각보다 쓰는 사람을 못 본 것 같음
- Sequence로 처리해야 할 상황을 못 봤던 것 같긴 함

### Combine 대체품
- Combine 중에 계속해서 publisher가 유지돼야 되는 상황이 아니면 대체가 될 수 있겠다고 생각이 들었음

### Async Sequence의 종료 시점
- Async Sequence를 쓰게 되면 종료 시점은 어떻게 되는지 물음
- for문을 설정을 실행을 하면 publish가 끝나지 않는다고 봐야 함
- for문 안에서 finish를 실행을 따로 시키는 방법이 Rx 코드에 있었는지

### finish 호출
- finish가 호출이 안 되면은 여기서 계속 멈춰 있음
- 기다리면서 다음 값을 await 하면서 계속 멈춰 있음

### break가 없을 경우
- break가 없다고 생각을 하면 종료 시점에 들어가긴 할까라고 생각함
- 실제로 에러나 completion을 방출하지 않는 이상 종료가 안 됨
- 테스트할 때 break로 받았으면 됐어 하고 탈퇴함

