다음 이미지는 예전에 멘토님께 cqrs 패턴을 적용한 아키텍처 구조를 설명 들었을때 봤던 이미지 입니다.
![image](https://github.com/sixes-sense/.github/assets/94158097/3102943e-1c05-4450-b42f-bc4000d99356)
왼쪽 그림에 A는 application, D는 domain, i는 infraStructure를 의미합니다.
오른쪽 그림에서 c는 controller, s는 외부서버를 의미합니다.

먼저 왼쪽 그림에 대해서 설명하겠습니다.
첫번째 계층은 Application 입니다. 
클라이언트와 통신이 주목적입니다.
 Application 계층에서 c는 controller, s는 service를 의미합니다.
왼쪽 s와 오른쪽 s가 각각 있는데요, s는 트랜젝션을 관리하거나 dto를 entity로 변경하거나, entity를 dto로 변경하는 것을 의미합니다.

두 번째 계층은 Domain 입니다.
Domain계층에서는  Repository와 Service 인터페이스가 있습니다.
또한 이 계층에서는 aggregate가 있습니다. aggregate은 일종의 도메인 자원이라고 볼 수 있습니다.
aggregate에는 entity, dto, vo로 구성됩니다(필요 시에 생성하시면 됩니다)

세 번째 계층은 infraStructure 입니다.
infraStructure계층에서는 Repository와 Service가 있는데요, 인터페이스를 상속받는 구현체로 사용됩니다.
외부 서버와 통신하거나, 유효성(validation)을 체크하는 목적으로 사용됩니다.
저희 프로젝트에서는 jpa와 mybatis를 사용하기 때문에 Repository에 별도의 구현 클래스가 필요하지 않습니다.