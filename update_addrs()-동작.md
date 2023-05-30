[`int update_addrs(zhandle_t *zh)`](https://github.com/naver/arcus-zookeeper/blob/f8f1c2887c3de57dee09f7457ef593435a85f48a/zookeeper-client/zookeeper-client-c/src/zookeeper.c#L922)

서버 목록을 update하고 connection 변경이 필요한지 결정합니다. 주요 수행 동작은 다음과 같습니다.

- resolve_hosts 수행하여 서버 목록 최신화

- 서버 개수가 증가된 경우
  - 기존 서버 연결 중 일부를 신규 서버로 재배치 필요

- 서버 개수가 감소된 경우
  - 현재 연결된 서버가 제거된 경우 => 남은 서버 중 하나로 재분배 필요
  - 현재 연결된 서버가 남아있는 경우 => 현재 연결 유지

- 연결 변경 필요한 경우 기존 connection close 및 fd 초기화
