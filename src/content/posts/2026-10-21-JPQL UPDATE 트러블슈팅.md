---
title: 'JPQL로 UPDATE 했다가 만난 에러들'
published: 2026-10-21
description: '결국 Dirty Checking으로 돌아왔다'
pinned: false
author: 'necteo'
image: ''
tags: ['JPA', 'Spring Boot', 'MySQL']
category: 'ORM'
draft: true
---

게시글 수정이랑 삭제를 만들다가

`@Query`로 UPDATE 문을 직접 써봤는데 에러를 줄줄이 만났다

<!-- ⏳ 아래 코드를 실제로 썼던 @Query로 바꾸기 (모양만 비슷하게 적어둔 것) -->

```java
@Query("update Post p set p.title = :title, p.content = :content where p.id = :id")
int updatePost(@Param("id") long id, @Param("title") String title, @Param("content") String content);
```

### 1. executeQuery로 UPDATE를?

```
Statement.executeQuery() cannot issue statements that do not produce result sets.
```

`@Query`는 따로 표시가 없으면 조회(SELECT)라고 생각하고 실행한다

결과를 받는 `executeQuery()`로 UPDATE를 보내니까 돌려줄 결과가 없다고 에러가 난 것

UPDATE, DELETE에는 `@Modifying`을 붙여야 한다

```java
@Modifying
@Query("update Post p set ...")
```

### 2. 트랜잭션이 없다

```
No active transaction for update or delete query
```

`@Modifying`을 붙이니까 이번엔 트랜잭션이 없다고 한다

데이터를 바꾸는 쿼리는 트랜잭션 안에서 실행돼야 해서

서비스 메서드에 `@Transactional`을 붙였다

### 3. clearAutomatically

<!-- ⏳ 확인: 실제로 수정 후 옛날 값이 보였는지, 검색만 해본 건지 -->

`@Modifying` 쿼리는 영속성 컨텍스트를 거치지 않고 DB에 바로 UPDATE를 보낸다

그래서 같은 트랜잭션 안에서 이미 꺼내둔 엔티티는 예전 값을 그대로 들고 있다

`@Modifying(clearAutomatically = true)`를 주면 쿼리를 실행한 뒤 영속성 컨텍스트를 비워서

다음 조회 때 DB에서 새로 가져온다

### 4. createdDate는 되는데 lastModifiedDate는 안 바뀐다

수정을 해도 수정일(`updated_at`)이 그대로였다

`@CreatedDate`, `@LastModifiedDate`는 JPA Auditing이 채워주는데

엔티티를 저장하거나 수정할 때 발생하는 엔티티 이벤트(`@PrePersist`, `@PreUpdate`)에서 동작한다

JPQL로 직접 보내는 UPDATE는 엔티티를 거치지 않으니까 Auditing도 안 탄다

작성일은 처음에 `save()`로 엔티티를 저장할 때 들어가서 정상이었던 것

### 해결: Dirty Checking

결국 `@Query`를 지우고 엔티티를 꺼내서 값을 바꾸는 방식으로 바꿨다

```java
@Transactional
@Override
public long updatePost(PostUpdateDTO updatePost) {
    Post post = pRepository.findOneByIdAndDeletedFalse(updatePost.id())
            .orElseThrow(() -> new CustomException(ErrorCode.NO_POST));
    post.updatePostData(...);
    return post.getId();
}
```

트랜잭션이 끝날 때 바뀐 값을 JPA가 알아서 UPDATE로 보내주고

이때는 엔티티를 거치니까 `@LastModifiedDate`도 같이 바뀐다

`@Modifying`, `clearAutomatically`를 신경 쓸 필요도 없어졌다

Dirty Checking은 예전에 정리한 적이 있는데 직접 겪어보니까 왜 쓰는지 알 것 같다

<!-- ⏳ 예전 글(2026-06-09 JPA Dirty Checking) 링크 붙이기 -->

### 마무리

`@Query`로 UPDATE를 직접 쓰면 영속성 컨텍스트랑 Auditing을 건너뛴다

여러 행을 한 번에 바꾸는 경우가 아니면

엔티티를 꺼내서 값을 바꾸는 게 맞는 것 같다
