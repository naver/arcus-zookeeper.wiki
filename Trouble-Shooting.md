Zookeeper 와 관련된 이슈와 해결방안을 정리합니다.
 

***

`Connection request from old client /10.34.33.85:52036; will be dropped if server is in r-o mode` 로그 분석
- Zookeeper 3.4 에 Read Only Mode Server 기능이 추가되었고, Zookeeper Client는 해당 기능을 사용할 지에 대한 flag 를 담아 연결 요청해야 합니다. 3.4 미만의 Old Client 에서는 해당 기능을 지원하지 않아 flag 를 전달하지 않으며, 만약 Server 에서 Read Only 기능을 사용하는 경우 Old Client 의 연결은 거부하겠다는 경고 메세지입니다. Server 에서 Read Only 기능은 default로 비활성화되어 있습니다.
- Read Only Mode Server 기능이란? (참고) : Setting this value to true enables Read Only Mode server support (disabled by default). ROM allows clients sessions which requested ROM support to connect to the server even when the server might be partitioned from the quorum. In this mode ROM clients can still read values from the ZK service, but will be unable to write values and see changes from other clients.

***
