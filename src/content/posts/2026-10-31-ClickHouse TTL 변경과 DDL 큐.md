---
title: 'ClickHouse에서 TTL을 바꾸다 DDL 큐가 멈춘 이야기'
published: 2026-10-31
description: 'MODIFY TTL은 설정만 바꾸는 게 아니었다'
pinned: false
author: 'necteo'
image: ''
tags: ['ClickHouse']
category: 'SQL'
draft: true
---

회사에서 데이터 보관 기간(TTL)을 바꾸는 관리 기능을 고쳤다

ClickHouse 클러스터에 `ON CLUSTER`로 ALTER를 보내는 구조였는데

같은 테이블의 TTL을 연달아 바꾸니까 DDL 큐가 멈췄다

정리해보니 `MODIFY TTL` 한 줄이 생각보다 많은 일을 하고 있었다

### TTL은 파트마다 기록된다

```sql
CREATE TABLE logs
(
    event_date Date,
    value      UInt64
)
ENGINE = MergeTree
PARTITION BY event_date
ORDER BY event_date
TTL event_date + INTERVAL 30 DAY;
```

`INTERVAL 30 DAY`라고 써도 내부에는 `toIntervalDay(30)`으로 저장된다

파트마다 만료 시각 정보를 따로 들고 있고

TTL 머지가 이 정보를 보고 지울 파트를 고른다

일 단위 파티션이면 한 파트 안의 행이 전부 같은 날짜라 같이 만료된다

그리고 보관 기간을 0으로 두면 기존 데이터가 전부 만료 대상이 된다

입력 검사에서 꼭 막아야 하는 값이었다

SummingMergeTree는 ORDER BY 키가 같은 행끼리만 합치니까

TTL 기준 컬럼이 키에 있어야 날짜가 유지된다

### MODIFY TTL은 두 단계다

```sql
ALTER TABLE logs ON CLUSTER my_cluster
MODIFY TTL event_date + INTERVAL 7 DAY;
```

1. 테이블 정의 변경 (DDL)
2. 기존 데이터 재계산 (mutation)

기본 설정에서는 2번까지 한다

큰 테이블이면 이 재계산이 수십 분 걸렸다

이 동작은 설정 세 개가 정한다

| 설정 | 의미 |
|---|---|
| `materialize_ttl_after_modify` | 기본값 1. 기존 데이터에도 새 TTL을 적용한다(mutation 생성). 0이면 머지될 때만 반영되고, 줄였을 때 예전 기한까지 남을 수 있다 |
| `replication_alter_partitions_sync` | 0이면 재계산이 끝날 때까지 기다리지 않는다. 1이면 재계산이 끝나야 쿼리가 끝난다 |
| `distributed_ddl_task_timeout` | 0이면 DDL 큐에 등록만 하고 바로 반환한다. 양수면 모든 노드가 실행할 때까지 그 초만큼 기다리고, 넘기면 에러 159(`TIMEOUT_EXCEEDED`) |

timeout이 나도 큐의 작업은 취소되지 않는다

지켜보기만 그만두는 것

### ON CLUSTER와 DDL 큐

`ON CLUSTER` DDL은 ZooKeeper의 DDL 큐에 들어가고, 각 노드가 꺼내서 차례로 실행한다

Replicated 테이블은 샤드마다 복제본 하나가 실행하고, 나머지는 ZooKeeper로 받는다

진행 상황은 `system.distributed_ddl_queue`에서 본다

```sql
SELECT entry, host, status, query
FROM system.distributed_ddl_queue
WHERE status IN ('Inactive', 'Active');
```

DDL 하나에 노드마다 한 행이고

`Inactive`(시작 전)이거나 `Active`(실행 중)면 아직 안 끝난 것

끝난 항목은 서버 설정 `distributed_ddl`의 `task_max_lifetime`(기본 7일), `max_tasks_in_queue`(기본 1000)만큼 남는다

### 큐가 멈춘 이유

Replicated 테이블은 앞 ALTER의 재계산이 끝나야 다음 ALTER를 적용한다

노드는 DDL을 순서대로 처리하니까 뒤 작업이 전부 기다리게 된다

그래서 재계산 중에 같은 테이블을 또 바꾸면

마지막 ALTER가 `Inactive`로 남은 채 큐가 풀리지 않았다

같은 클러스터의 다른 DDL까지 밀릴 수 있는 상황

단계별로는 이렇게 확인했다

```sql
-- 1. DDL이 어디까지 갔는지
SELECT entry, host, status FROM system.distributed_ddl_queue;

-- 2. 재계산이 남았는지
SELECT table, command, is_done, parts_to_do, latest_fail_reason
FROM system.mutations
WHERE is_done = 0;

-- 3. 복제 작업이 왜 미뤄졌는지
SELECT table, type, postpone_reason
FROM system.replication_queue;
```

결국 「재계산이나 DDL이 남아 있으면 새 변경은 거절한다」를 서버에 넣었다

확인하고 등록하는 사이에 요청이 겹치는 문제는 따로 정리했다 (「중복 실행 막기: 확인과 실행 사이의 틈」)

### mutation 정리

실패한 mutation은 포기하지 않고 계속 재시도해서 `is_done = 0`으로 남는다

정리는 `KILL MUTATION`으로 한다

```sql
KILL MUTATION WHERE mutation_id = 'mutation_123.txt';
```

실행 전에 조건에 실제 `mutation_id`가 들어갔는지 꼭 확인해야 한다

자리 표시(`'...'`)를 그대로 보냈다가 아무것도 안 죽은 적이 있는데, 그건 운이 좋았던 거다

지금 처리 중인 파트는 `system.merges`(`is_mutation`, `progress`)

끝난 기록은 `system.part_log`(`MutatePart`)에서 본다

여기서 한 행은 테이블이 아니라 파트 하나다

### 큐 조회가 느렸다

저장할 때마다 큐를 확인하게 했더니 응답이 0.5~4초로 들쭉날쭉했다

처음엔 ZooKeeper 상태를 의심했다

근데 쿼리별로 시간을 재 보니 ZooKeeper 조회 자체는 바로 끝났고

`system.distributed_ddl_queue`가 큐 항목(약 1000개)마다 노드별 상태를 따로 읽는 부분이 느렸다

그래서 빠른 `system.mutations` 확인을 먼저, 느린 큐 확인을 나중에 두었다

거절할 때는 빨리 응답하게 된다

### 재계산을 가볍게 하는 테이블 설정

- `ttl_only_drop_parts = 1`: 행이 전부 만료된 파트를 다시 쓰지 않고 통째로 버린다. 보관 기간을 줄일 때 효과가 있다
- `materialize_ttl_recalculate_only = 1`: 재계산 때 만료 시각만 다시 적고, 삭제는 TTL 머지에 맡긴다. 삭제가 최대 몇 시간 늦어질 수 있다

### 마무리

`MODIFY TTL`은 설정 변경이 아니라 설정 변경 + 재계산이었다

`ON CLUSTER`가 돌려준 응답은 큐에 넣었다는 뜻이지 끝났다는 뜻이 아니고

느린 원인은 짐작 말고 쿼리별로 재 봐야 한다
