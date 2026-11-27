---
title: 'Elasticsearch 쿼리를 SQL로 읽기'
published: 2026-10-31
description: 'bool, term, range부터 저장 방식, strict 매핑, 9시간 차이까지'
pinned: false
author: 'necteo'
image: ''
tags: ['Elasticsearch', 'Spring Boot']
category: 'Back'
draft: true
---

Elasticsearch에서 측정값을 읽어 오는 기능을 만들었다

JSON 쿼리가 처음엔 안 읽혔는데 SQL로 바꿔 읽으니까 금방 익숙해졌다

### 쿼리를 SQL로 읽기

| ES | SQL |
|---|---|
| `bool.filter: [A, B]` | `WHERE A AND B` |
| `bool.should: [A, B]` + `minimum_should_match: 1` | `(A OR B)` |
| `bool` 안의 `bool` | 괄호 |
| `term` | `=` |
| `range` (`gt`, `gte`, `lt`, `lte`) | `>`, `>=`, `<`, `<=` |
| `aggs` | `GROUP BY` |

```json
{
  "query": {
    "bool": {
      "filter": [
        { "term": { "machine_id": 1 } },
        { "range": { "measured_at": { "gt": "2026-10-30 10:00:00", "lte": "2026-10-30 10:05:00" } } }
      ]
    }
  }
}
```

```sql
WHERE machine_id = 1
  AND measured_at > '2026-10-30 10:00:00'
  AND measured_at <= '2026-10-30 10:05:00'
```

알아 둘 것

- 검색은 기본 10건만 돌려준다(size 기본값). 전부 읽을 때는 `searchForStream`(스크롤)
- 인덱스 이름 끝에 `*`를 붙이면 그 인덱스가 아직 없어도 에러 없이 빈 결과가 나온다. 월별 인덱스를 읽을 때 편하다

### 저장 방식

| 동작 | 같은 ID가 없으면 | 있으면 |
|---|---|---|
| `index` | 새로 만듦 | 통째로 덮어씀 |
| `index`, ID 없이 | 새 ID로 새 문서 | (항상 새 문서 → 중복 위험) |
| `create` | 새로 만듦 | 409 에러 |
| `update` | 404 에러 | 보낸 필드만 수정 |

ID 없이 `index`하면 매번 새 문서라 같은 걸 두 번 저장해도 모른다

### 낙관적 잠금

문서마다 고칠 때마다 오르는 번호(`_seq_no`, `_primary_term`)가 있다

「읽었을 때의 번호와 같을 때만 저장」하면 그사이 누가 고쳤을 때 409로 거절된다

```
PUT locks/_doc/job?if_seq_no=41&if_primary_term=1
```

`_version`은 문서 하나의 수정 횟수고, `_seq_no`는 샤드 전체 순번이라 건너뛰며 오른다

이걸로 서버 여러 대의 중복 실행을 막았다 (「중복 실행 막기: 확인과 실행 사이의 틈」)

### strict 매핑과 Spring Data의 `id`

`dynamic: strict` 인덱스는 매핑에 정의된 필드만 허용한다

여기에 Spring Data로 DTO를 저장했더니 `id` 필드가 거부됐다

Spring Data는 DTO의 `@Id`를 문서 ID뿐 아니라 문서 안에도 `id` 필드로 넣기 때문

그래서 저장은 `Map`으로 필드를 정확히 지정해서 하고, DTO는 읽기에만 썼다

같은 인덱스에 쓰는 기존 코드가 왜 `Map`을 쓰는지 그때 이해했다

### text와 keyword

- `text`: 검색용으로 단어를 쪼개 저장
- `keyword`: 값 통째로 저장, 정확히 일치 검색

### 9시간 어긋날 뻔했다

측정 시각이 `"2026-10-30 10:05:00"`처럼 시간대 없는 한국 시간 문자열로 저장돼 있었다

근데 ES는 시간대 없는 날짜를 UTC로 해석한다

정렬 값(epoch)을 계산해 보고 확인했다

그래서 조회 범위를 한국 시간 기준 epoch나 시간대 붙은 값으로 넘기면 9시간 어긋난다

저장된 것과 같은 형식의 문자열(`yyyy-MM-dd HH:mm:ss`)로 넘기게 했다

위 `range` 예시가 그 모양이다

### 마무리

ES 쿼리는 `bool.filter`를 `AND`로 읽으면 대부분 읽힌다

저장은 ID와 동작(`index`/`create`/`update`)을 같이 봐야 중복을 안 만든다

날짜는 저장된 형식 그대로 넘기는 게 제일 안전했다
