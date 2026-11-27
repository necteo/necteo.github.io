---
title: 'Java만 쓰다가 Kotlin Spring 코드를 읽으며 정리한 것'
published: 2026-10-31
description: 'require, use, 구조 분해부터 설정값과 전역 예외 처리까지'
pinned: false
author: 'necteo'
image: ''
tags: ['Kotlin', 'Spring Boot']
category: 'Back'
draft: true
---

회사 서버가 Kotlin + Spring Boot라 Java로만 써 보던 걸 Kotlin으로 읽게 됐다

대부분 Java의 개념을 더 짧게 쓰는 방식이었다

### Kotlin 문법

| 문법 | 뜻 | 예 |
|---|---|---|
| `enum class` | 값마다 데이터와 함수를 가질 수 있는 정해진 객체 묶음. 함수 안에는 선언할 수 없음 | `enum class Unit(val label: String)` |
| `companion object` | Java의 `static`. 객체 없이 클래스 이름으로 부름 | `Unit.from("day")` |
| `const val` | 컴파일할 때 값이 박히는 상수. `companion object`나 파일 최상위에만 씀 | `const val TIMEOUT_CODE = 159` |
| `require` / `check` / `error` | 조건이 false면 `IllegalArgumentException` / `IllegalStateException` / 조건 없이 `IllegalStateException` | `require(days >= 1)` |
| `use { }` | 블록이 끝나면(예외가 나도) 닫고, 블록의 마지막 값을 돌려줌. Java의 try-with-resources | `response.use { ... }` |
| inline 람다 안의 `return` | 람다가 아니라 바깥 함수가 반환함 | `use` 블록 안의 `return` |
| `a to b`, `Triple` | 두 값, 세 값을 묶은 객체 | `"day" to "일"` |
| `val (x, y) = ...` | 구조 분해. 묶인 값을 한 번에 풀어 담음 | `val (func, label) = when (unit) { ... }` |
| `@Volatile` | 다른 스레드가 바꾼 값을 바로 보게 함 | 여러 스레드가 읽는 상태 깃발 |
| `"\${...}"` | 문자열 안의 `$`를 변수 표시가 아닌 글자로 씀 | `@Value("\${app.cluster}")` |
| `String.matches(Regex)` | 문자열 전체가 정규식과 맞는지 확인 | 테이블 이름 검사 |

제일 자주 본 건 `require`와 구조 분해였다

```kotlin
fun ttlExpression(unit: String, amount: Int): String {
    require(amount >= 1) { "보관 기간은 1 이상이어야 합니다" }

    val (func, label) = when (unit) {
        "day" -> "toIntervalDay" to "일"
        "month" -> "toIntervalMonth" to "개월"
        else -> throw IllegalArgumentException("지원하지 않는 단위: $unit")
    }
    return "event_date + $func($amount)"
}
```

SQL에 들어가는 값은 변수 이름도 실제 내용과 맞추는 게 좋다

`"Day"`만 담긴 변수를 `intervalFunction`이라고 부르지 말고, `toIntervalDay`처럼 함수 이름 전체를 담는 식

그리고 요청 값을 문자열로 가공해서 SQL에 붙이지 않고, 위처럼 정해진 값으로만 바꿔 넣었다

### 설정값과 비밀값

| 종류 | 예 | 두는 곳 |
|---|---|---|
| 설정값 | 클러스터 이름, DB 이름, 타임아웃 | `application.properties` (깃에 올림) |
| 비밀값 | 비밀번호, API 키, 토큰 | 환경 변수, 깃에서 뺀 `.env`, 시크릿 저장소 |

비밀값도 키 자리는 properties에 두고, 값만 환경 변수에서 가져온다

```properties
app.clickhouse.cluster-name=${CLUSTER_NAME:default_cluster}
app.clickhouse.password=${DB_PASSWORD}
```

`${CLUSTER_NAME:default_cluster}`는 환경 변수가 없을 때 기본값을 쓴다

기본값을 둔다면 그대로 써도 맞는 값이어야 한다

빈 문자열을 넣으면 키를 빠뜨려도 서버가 뜨고, 쓰는 순간에야 에러가 난다

주석에는 키 이름을 반복하지 말고 어디에 쓰이고 무엇과 맞춰야 하는지를 적는다

### `@Value`와 `@ConfigurationProperties`

- `@Value("\${키}")`: 키 하나씩 문자열로 읽는다
- `@ConfigurationProperties`: 키 묶음을 객체 하나로 읽는다. `cluster-name`은 `clusterName` 필드에 자동으로 연결된다

```kotlin
@ConfigurationProperties(prefix = "app.clickhouse")
data class ClickHouseProperties(
    val clusterName: String,
    val password: String,
)
```

properties 파일은 값을 적는 곳이고, `@ConfigurationProperties`는 그 값을 읽는 통로다

서로 대신하지 않는다

### 전역 예외 처리

`@RestControllerAdvice` 안의 `@ExceptionHandler`가 예외 종류별로 응답을 만든다

맞는 핸들러가 없으면 `Exception` 핸들러가 받아 500이 된다

그래서 `require`가 던지는 `IllegalArgumentException`용 핸들러가 없으면, 요청 값이 잘못된 경우도 500으로 나간다

상태 코드를 고를 때는 화면의 axios 인터셉터도 먼저 봐야 한다

프로젝트에 따라 특정 상태 코드를 로그아웃 신호로 쓰기도 해서, 업무 에러에 그 코드를 쓰면 안 된다

### logger

```kotlin
log.info("TTL 변경: {}", query)
log.error("TTL 변경 실패", e)
```

- `{}`는 레벨이 꺼져 있으면 문자열을 아예 만들지 않는다
- 예외를 넘기면 스택 트레이스까지 남는다. `println`은 메시지만 남고 끄려면 코드를 지워야 한다

### 그 밖에

- **새 API가 「No static resource」로 실패**: 컨트롤러를 만든 뒤 서버를 재시작하지 않아 매핑이 등록되지 않았고, Spring이 정적 파일로 찾다 실패한 것. 재시작하고, 그래도 같으면 `package` 선언이 `@SpringBootApplication` 하위 패키지인지 본다
- **`permitAll`은 막지 않을 뿐**: Spring Security에서 `permitAll`인 경로는 필터가 막지 않으니까, 인증이 필요하면 컨트롤러에서 직접 토큰을 확인해야 한다. 토큰을 헤더에서 읽는지 쿠키에서 읽는지도 프로젝트 필터를 먼저 보고 맞춘다
- **DTO에 없는 필드는 무시된다**: Spring Boot의 기본 JSON 설정이다. 반대로 null이 안 되는 필드가 요청에 없으면 400
- **이름이 어긋난 `Int`는 0**: 화면과 서버의 파라미터 이름이 어긋나 빠진 `Int`가 에러 없이 0으로 채워져서, 어떤 값을 골라도 같은 결과가 나왔다

### 마무리

Kotlin은 Java에서 길게 쓰던 걸 짧게 쓰는 문법이 대부분이었다

설정은 「값을 적는 곳」과 「읽는 통로」를 나눠서 보니 정리가 됐고

예외는 핸들러가 없으면 다 500이 된다는 것부터 확인해야 했다
