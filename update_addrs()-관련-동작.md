### [`int zookeeper_interest(zhandle_t *zh, socket_t *fd, int *interest, struct timeval *tv)`](https://github.com/naver/arcus-zookeeper/blob/f8f1c2887c3de57dee09f7457ef593435a85f48a/zookeeper-client/zookeeper-client-c/src/zookeeper.c#L2265)

io thread에 의해 호출됩니다.

- `update_addrs()` 호출
  - 현재 연결에 변경 필요한 경우 `fd = -1`로 초기화
- `fd == -1`인 경우
  - `zoo_cycle_next_server()` 호출
    - `zh->reconfig == 1`인 경우 `get_next_server_in_reconfig()` 호출
      - `zh->pOld`, `zh->pNew` 값에 따라 `zh->addr_cur` 설정
  - `zh->addr_cur` 사용해 새로운 연결 생성

### [`int update_addrs(zhandle_t *zh)`](https://github.com/naver/arcus-zookeeper/blob/f8f1c2887c3de57dee09f7457ef593435a85f48a/zookeeper-client/zookeeper-client-c/src/zookeeper.c#L922)

host를 resolve하여 서버 목록을 update하고 현재 연결 변경이 필요한지 결정합니다. 주요 수행 동작은 다음과 같습니다.

- 현재 연결된 서버가 update된 서버 목록에 존재하지 않는 경우
  - 최신 서버 목록 중 하나로 재연결 필요

- 현재 연결된 서버가 update된 서버 목록에 존재하는 경우
  - 서버 개수가 증가한 경우
    - 기존 서버의 연결 일부를 추가된 서버로 분산
  - 서버 개수가 감소한 경우
    - 기존 연결 유지

- 연결 변경 필요한 경우 다음 동작 수행
  - 기존 connection close 및 fd 변수 초기화
  - `zh->reconfig` flag 설정
  - 기존 서버와 추가된 서버 중 연결할 서버를 결정하기 위한 `zh->pOld`, `zh->pNew`값 설정