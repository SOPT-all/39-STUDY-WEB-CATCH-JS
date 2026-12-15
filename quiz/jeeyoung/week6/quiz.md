## Q1. O/X

1. `addEventListener`를 사용하면 하나의 요소에 동일한 이벤트 타입의 핸들러를 여러 개 등록할 수 있다.
2. `event.target`과 `event.currentTarget`은 항상 같은 요소를 가리킨다.
3. `preventDefault()`를 사용하면 이벤트 전파를 막을 수 있다.
4. `setTimeout`에 설정한 지연 시간이 지나면 콜백 함수가 즉시 실행되는 것이 보장된다.
5. 자바스크립트는 싱글 스레드 방식으로 동작하지만 브라우저의 도움을 받아 비동기 처리를 할 수 있다.

---

## Q2. 출력 예측

```html
<div id="parent">
  <button id="child">클릭</button>
</div>

<script>
  const parent = document.getElementById('parent');
  const child = document.getElementById('child');

  parent.addEventListener('click', () => {
    console.log('A');
  });

  child.addEventListener('click', () => {
    console.log('B');
  });

  parent.addEventListener('click', () => {
    console.log('C');
  }, true);
</script>
```

버튼을 한 번 클릭했을 때 콘솔에 출력되는 순서를 작성해 주세요!

---

## Q3. 코드 수정하기

버튼에 등록한 이벤트 핸들러를 제거하려고 아래와 같이 작성했으나 여전히 버튼 클릭 시 `버튼 클릭`이 출력됩니다. 

핸들러가 제거되지 않는 이유를 설명하고 코드를 수정해 주세요.

```javascript
const button = document.querySelector('button');

button.addEventListener('click', () => {
  console.log('버튼 클릭');
});

button.removeEventListener('click', () => {
  console.log('버튼 클릭');
});
```

---

## Q4. 디바운스와 스로틀

다음 상황에서 디바운스와 스로틀 중 어떤 것을 사용하면 좋을지 작성해 주세요.

1. 검색창에 글자를 입력하다가 입력을 멈췄을 때 API를 요청하고 싶은 경우
2. 스크롤하는 동안 일정한 시간 간격으로 스크롤 위치를 확인하고 싶은 경우

---

## Q5. 출력 예측

```javascript
let count = 0;

const timerId = setInterval(() => {
  count++;
  console.log(count);

  if (count === 3) {
    clearInterval(timerId);
  }
}, 1000);

console.log('시작');
console.log(count);
```

콘솔에 출력되는 값을 순서대로 작성해 주세요.

---

## Q6. 비동기 처리

```javascript
console.log('A');

setTimeout(() => {
  console.log('B');
}, 0);

console.log('C');

setTimeout(() => {
  console.log('D');
}, 0);

console.log('E');
```

위 코드를 브라우저에서 실행했을 때 출력되는 순서를 작성해 주세요.

`setTimeout`의 지연 시간을 0으로 설정했는데도 콜백 함수가 바로 실행되지 않는 이유를 콜 스택, 태스크 큐, 이벤트 루프를 이용해 설명해 주세요.
