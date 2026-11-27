---
title: 'ClickHouse에서 에러 없이 틀렸던 것들'
published: 2026-10-31
description: '모르는 컬럼 무시, 별칭 덮어쓰기, 두 배로 합쳐지는 중복'
pinned: false
author: 'necteo'
image: ''
tags: ['ClickHouse']
category: 'SQL'
draft: true
---

ClickHouse로 이력 테이블을 만들면서 제일 무서웠던 건

에러가 나는 경우가 아니라 에러 없이 틀린 결과가 나오는 경우였다

### 1. 컬럼 이름을 틀려도 에러가 안 난다

insert를 `JSONEachRow`로 보내는데 컬럼 이름 하나를 잘못 보냈다

```sql
INSERT INTO usage_history FORMAT JSONEachRow
{"event_time": "2026-10-30 10:05:00", "usage_valu": 91.2}
```

`JSONEachRow`는 모르는 키를 기본으로 무시한다

그래서 에러 없이 들어가고 그 컬럼은 기본값으로 채워진다

게다가 당시 엔진이 ReplacingMergeTree였는데

`optimize_on_insert`로 키가 같은 행은 저장하는 순간 합쳐져서 행이 사라진 것처럼 보였다

insert에 설정을 줘서 이름이 어긋나면 에러가 나게 했다

```sql
INSERT INTO usage_history
SETTINGS input_format_skip_unknown_fields = 0
FORMAT JSONEachRow
{"event_time": "2026-10-30 10:05:00", "usage_value": 91.2}
```

### 2. 별칭이 컬럼 이름을 덮어쓴다

```sql
SELECT toDate(event_time)       AS day,
       max(usage)               AS usage,
       argMax(threshold, usage) AS threshold_at_max
FROM usage_history
GROUP BY day;
```

「집계 안의 집계」 에러가 났다

ClickHouse에서는 별칭이 같은 쿼리 안의 컬럼 이름을 덮어쓴다

그래서 `argMax(threshold, usage)`의 `usage`가 컬럼이 아니라 `max(usage)`를 가리킨 것

날짜도 같은 일이 있었다

`toString(...) AS event_date`로 이름을 붙였더니 `WHERE event_date`가 날짜 비교가 아니라 문자열 비교가 됐다

별칭을 원래 컬럼과 다른 이름으로 바꿔서 해결했다

```sql
SELECT toDate(event_time)       AS day,
       max(usage)               AS usage_value,
       argMax(threshold, usage) AS threshold_at_max
FROM usage_history
GROUP BY day;
```

참고로 `argMax(threshold, usage)`는 `usage`가 최대인 행의 `threshold`다

하루 대표값을 보여 줄 때 「최대 사용량일 때의 임계치」가 필요해서 썼다

### 3. 중복 insert가 두 배로 합쳐진다

insert마다 작은 조각(part)이 생기고, 뒤에서 큰 조각으로 합치는 게 merge다

MergeTree 계열은 엔진과 상관없이 merge를 하고, 엔진은 그때 무엇을 더 하는지가 다르다

| 엔진 | merge 때 하는 일 | 주의 |
|---|---|---|
| MergeTree | 합치기만 | 중복이 들어가면 영구히 남음 |
| ReplacingMergeTree | 같은 키의 행을 하나만 남김 | 합쳐지기 전엔 중복이 보여서 조회에 `FINAL` 필요 |
| SummingMergeTree | 같은 키의 숫자를 더함 | 중복 insert가 값 2배로 합쳐져 겉으로 티가 안 남 |

제일 조용한 건 SummingMergeTree다

같은 데이터가 두 번 들어가도 행은 하나라서 중복처럼 안 보이고 숫자만 두 배가 된다

큰 테이블은 merge가 무겁고 merge 일꾼을 서버 전체가 같이 쓴다

그래서 엔진으로 중복을 막는 대신 앱에서 막는 쪽을 골랐다 (「중복 실행 막기: 확인과 실행 사이의 틈」)

### 4. 엔진은 ALTER로 못 바꾼다

새 테이블을 만들고 데이터를 옮긴 뒤 이름을 맞바꿔야 한다

```sql
CREATE TABLE usage_history_new AS usage_history
ENGINE = ReplacingMergeTree
ORDER BY (machine_id, event_time);

INSERT INTO usage_history_new SELECT * FROM usage_history;

EXCHANGE TABLES usage_history AND usage_history_new;
```

파티션 단위로 옮길 때는 `ATTACH PARTITION FROM`도 쓸 수 있다

테이블의 `ORDER BY`(저장 순서, 나중에 바꾸기 어려움)와 쿼리의 `ORDER BY`(결과 순서)는 다른 거라 테이블 쪽은 처음에 잘 정해야 한다

### 5. Distributed 테이블

Distributed 테이블은 데이터를 갖지 않는 창구다

insert는 샤딩 키로 샤드에 나눠 보내고, select는 모든 샤드에 보내 결과를 합친다

insert는 기본이 비동기라 직후 조회에 몇 초 안 보일 수 있다

헷갈렸던 것들

- `ON CLUSTER`는 DDL 전용이다. select에는 필요 없다
- TRUNCATE는 데이터가 있는 로컬 테이블에 한다
- 시스템 테이블은 노드마다 따로라 `clusterAllReplicas`로 모아 봐야 한다

```sql
SELECT hostName(), table, command
FROM clusterAllReplicas('my_cluster', system.mutations)
WHERE is_done = 0;
```

### 6. 파티션은 일 단위? 월 단위?

- 일 단위: 하루 단위로 지우고 관리할 수 있다
- 월 단위: 파티션이 적다. 데이터가 작으면 고려할 만하다

이번엔 다른 테이블들과 관리 방식을 맞추려고 일 단위로 했다

### 마무리

에러가 나지 않고 틀린 결과를 내는 경우가 제일 위험했다

그래서 이후로는 「실패하면 시끄럽게」를 기본으로 두고 있다

모르는 필드는 거절하고, 별칭은 컬럼과 다른 이름으로
