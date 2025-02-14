## UIStackView 성능 변화
- iOS 9부터 UIStackView를 사용하여 레이아웃을 잡을 수 있었다. 
- 이때 UIStackView는 CATransformLayer를 사용하여 자체 렌더링 과정이 없었기에 기존의 UIView를 사용하는 것보다 가볍고 빨랐다.
- 때문에 UIStackView에는 배경색, 그림자 등을 줄 수 없었다.
- 하지만 iOS 14 이후부터는 CATransformLayer를 CALayer로 바꾸면서 배경색, 그림자 등을 줄 수 있게 되고, 자체 렌더링 과정이 생겼다.
- 이로 인해 그 전 CATransformLayer를 사용할 때보다는 성능이 떨어지게 되었다. 
- 하지만, 디바이스의 발전으로 인해 그 정도는 수용가능한 범위이지 않았을까 하는 생각을 한다. 
- [관련 링크](https://useyourloaf.com/blog/stack-view-background-color-in-ios-14/)

## Content Hugging vs Compression Resistance
- 둘은 목적 자체가 다르기 때문에 Content Hugging 대신 Compression을 사용할 수는 없다.
- Content Hugging은 뷰가 자신의 intrinsic content size보다 작아지지 않도록 방지하는 역할을 한다.
- Compression Resistance는 뷰가 intrinsic content size보다 불필요하게 커지지 않도록 하는 역할을 한다.

## Constraint add/remove -> active/inactive
- 토글로 뷰의 크기 상태에 따라 유동적인 변경이 가능하다. 