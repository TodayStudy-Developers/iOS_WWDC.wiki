## Test Attribute

- Test Attribute가 붙은 걸 타입으로 묶으면 suite가 됨
- Test Attribute를 쓰면 옆에 테스트 가능하다는 표시가 생김
- 구조체로 감싸 줬을 때 표시가 생기는데 편의상 suite로 취급을 해서 테스트를 감싸는 테스트를 생성을 해 줌

## Parameter Raised 테스트
- 테스트나 suite에 있는 serialize나 속성을 줄 수 있는 부분을 trait라고 함
- 테스트 기능 중에 Parameter Raised 테스트가 좋아 보임
- Parameter Raised 메서드를 쓰니까 하나로 통일해서 두 가지 상황에 대해서 대응을 할 수 있지 않을까 생각함

## 패스워드 검증 결과
- 테스트를 할 때 모든 데이터에 대해서 검증을 다 진행을 하는 편인지 궁금함
- 패스워드 검증 결과가 세부적으로 나눠져 있는 편이라서 데이터가 어떤 게 문제가 될지 다 다르기 때문임
- expect와 require의 차이점은 expect는 에러가 발생해도 테스트가 진행이 되고 require는 충족되어야 하는 중요한 조건을 사용하도록 하라고 summary로 해놨음

