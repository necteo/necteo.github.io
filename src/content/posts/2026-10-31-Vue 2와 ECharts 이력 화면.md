---
title: 'Vue 2와 ECharts로 이력 화면 만들며 만난 것들'
published: 2026-10-31
description: 'computed에 둔 다운로드, 사전 순 비교, 가려진 탭의 타이머'
pinned: false
author: 'necteo'
image: ''
tags: ['Vue.js', 'ECharts', 'JavaScript']
category: 'Front'
draft: true
---

Nuxt 2(Vue 2, Vuex, Vuetify)로 이력 화면을 만들었다

위는 그래프, 아래는 표인 화면인데 생각보다 걸리는 게 많았다

### 1. 화면을 열어 뒀는데 기록이 빠졌다

처음엔 화면이 5분마다 확인하면서 저장 API를 부르는 방식이었다

근데 화면을 계속 열어 둔 상태에서도 기록이 띄엄띄엄 빠졌다

- 화면은 5초 타이머를 60번 세는 방식이었는데
- 5분 넘게 가려진 탭은 브라우저(Chrome)가 타이머를 1분에 한 번으로 줄인다
- 그래서 확인이 한 시간에 한 번꼴로 떨어졌다

말로 설명하기보다 그래프 뒤에 원본 사용량을 배경 선으로 깔아서

「사용량은 넘는데 기록이 없는 구간」을 화면에서 바로 보이게 했다

이걸 근거로 저장을 서버 스케줄러로 옮겼다 (「Spring @Scheduled cron 식에서 헷갈린 것들」)

### 2. `"9.50" >= "10"`이 참이다

```js
const usage = (9.5).toFixed(2)  // "9.50" (문자열)
const threshold = "10"          // 입력칸에서 문자열로 저장됨

usage >= threshold  // true
```

한쪽이 숫자면 숫자 비교인데, 둘 다 문자열이면 사전 순서 비교다

`"9"`가 `"1"`보다 뒤라서 참이 된다

`toFixed`는 문자열을 돌려준다는 걸 놓쳤다

```js
Number(usage) >= Number(threshold)  // false
```

값은 숫자로 두고, 소수점은 표시할 때만 맞추게 바꿨다

### 3. 새로고침만 해도 다운로드 확인 창이 뜬다

CSV 다운로드 함수를 `computed`에 뒀던 게 원인이었다

|  | 정체 | 언제 실행 |
|---|---|---|
| `computed` | 다른 값으로 계산되는 값 (엑셀의 수식 칸) | 읽을 때, 그리고 안에서 쓰는 값이 바뀔 때마다 다시 |
| `methods` | 부를 때 실행되는 동작 (버튼의 매크로) | 직접 부를 때만 |
| `mounted` | 화면에 붙는 시점 (파일을 열 때) | 처음 한 번 |

템플릿이 읽는 순간 실행돼 버린 것

확인 창, 다운로드처럼 「무언가를 하는」 함수는 `methods`에 둔다

### 4. 그래프 탭이 비어 있다

컴포넌트를 import만 하고 `components`에 등록하지 않았다

```js
import UsageChart from '@/components/UsageChart.vue'

export default {
  components: { UsageChart },  // 이게 없으면 에러 없이 빈 화면
}
```

카멜 표기는 템플릿에서 케밥 태그(`<usage-chart>`)로 자동 연결된다

### 5. 이전/다음을 빠르게 누르면 다른 날짜가 보인다

먼저 보낸 요청의 응답이 늦게 도착해서 나중 결과를 덮어쓴 것

요청 번호를 두고 마지막 요청의 결과만 반영했다

```js
methods: {
  async search() {
    const id = ++this.requestId
    const { data } = await this.$axios.get('/history', { params: this.params })
    if (id !== this.requestId) return  // 늦게 온 예전 응답은 버림
    this.rows = data
  },
},
```

### 6. 에러 메시지 위치는 인터셉터가 정한다

서버 에러 메시지가 화면에 안 떠서, 일반 axios 기준으로 `err.response.data.msg`로 고쳤다

근데 오히려 틀린 수정이었다

프로젝트의 axios 인터셉터가 에러를 이미 `error.response`로 바꿔서 넘기고 있었다

```js
axios.interceptors.response.use(
  (res) => res,
  (error) => Promise.reject(error.response),  // 응답 객체를 넘김
)
```

그러면 받는 쪽의 `err`는 이미 응답 객체라 `err?.data?.msg`가 맞다

에러 모양은 짐작하지 말고 인터셉터를 먼저 봐야 한다

### 7. ECharts

- `use([...])`는 앱 전체에 등록한다. 다른 컴포넌트가 등록해서 우연히 동작해도, 자기가 쓰는 건 직접 등록한다
- 카테고리 축은 칸을 직접 정한다. 빈 시간을 보여 주려고 하루의 모든 5분 칸을 깔았다. 시간 축은 시각 비율대로 그린다
- 칸이 많으면 `showAllSymbol: 'auto'`가 점을 숨긴다. 전부 보이려면 `true`
- `showSymbol: false`인 선은 이을 점이 없으면 아무것도 그리지 않는다. 혼자 떨어진 측정이 안 보였다
- `focus: 'series'`는 이름이 같아도 시리즈 하나만 강조한다. 점에 마우스를 올리면 배경 선이 흐려져서 뺐다
- 그래프 영역을 합친 뒤 시리즈에 `xAxisIndex`가 남아 있으면 `xAxis "1" not found` 에러가 난다
- `silent: true`는 마우스 반응을 끄고, `connectNulls`는 빈 칸을 선으로 잇는다. 범례를 누르면 같은 이름 시리즈가 함께 숨는다

### 8. CSS

- `height: 100%`는 바로 위 부모 높이 기준이다. 중간 요소에 높이가 없으면 0이 된다. 표 높이가 0이 돼서 CSS 변수로 높이를 내려 줬다
- CSS 변수는 자식에게 그대로 내려가서 인라인 스타일에서도 읽힌다
- flex 안의 글자 덩어리는 맨 앞 공백이 지워진다. `Total 39items`처럼 붙어서 ` `(`&nbsp;`)로 바꿨다
- Vuetify `breakpoint`는 창 크기 변경을 잠깐 늦게(디바운스) 반영하고, CSS 미디어 쿼리는 바로 반영한다
- `scoped` 스타일의 클래스는 그 컴포넌트에만 적용된다

### 9. Vuetify와 번역

- `v-text-field`의 `:max`, `:min`은 화살표 버튼의 한계일 뿐 직접 입력한 값은 안 막는다. 실제 검사는 `:rules`가 한다
- 정규식 `/^[0-9]/`는 첫 글자만 본다. `0`도 통과하니까 서버에서 한 번 더 막는다
- 다크 모드 색은 고정값 대신 `$vuetify.theme.dark`에 따라 바꾼다
- 번역 파일은 모두 한 객체로 합쳐져서, 나중에 합쳐진 파일이 같은 키를 덮어쓴다. 「전체」가 다른 파일의 Total로 덮어써졌다

### 마무리

화면은 에러가 안 나고 이상하게 동작하는 경우가 대부분이었다

문자열 비교, `computed`, 늦게 온 응답 전부 그랬다

그리고 프로젝트에 이미 있는 것(인터셉터, 등록된 모듈)을 먼저 보고 판단해야 했다
