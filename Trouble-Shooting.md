Zookeeper 관련 이슈와 해결 방안을 정리합니다.
 
----------

`Connection request from old client /x.x.x.x:52036; will be dropped if server is in r-o mode` 로그 분석
- Zookeeper 3.4 에 Read Only Mode Server 기능이 추가되었고, Zookeeper 클라이언트는 해당 기능을 사용할 지에 대한 flag 를 담아 연결 요청해야 합니다.
  - 3.4 미만의 Old Zookeeper 클라이언트에서는 해당 기능을 지원하지 않아 flag 를 전달하지 않아서 출력되는 로그 메세지입니다.
  - 만약 Zookeeper 서버에서 Read Only 기능을 사용하는 경우 Old Zookeeper 클라이언트의 연결은 거부하겠다는 경고 메세지입니다.
  - 참고로, Read Only 기능은 default로 비활성화되어 있습니다.
- 위 로그를 확인하면, Read Only 기능을 사용하지 않는 경우라면 동작에 문제 없긴 하지만,
  가능하면 Zookeeper 클라이언트의 버전을 서버와 동일하게 맞춰주는 것이 좋습니다.

참고) Read Only Mode Server 기능이란?

Setting this value to true enables Read Only Mode server support (disabled by default). ROM allows clients sessions which requested ROM support to connect to the server even when the server might be partitioned from the quorum. In this mode ROM clients can still read values from the ZK service, but will be unable to write values and see changes from other clients.

----------

