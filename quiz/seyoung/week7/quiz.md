## Q1. 빈칸 채우기

프로미스는 처음 생성되면 **( A )** 상태입니다.
`resolve` 함수를 호출하면 **( B )** 상태가 되고, `reject` 함수를 호출하면 **( C )** 상태가 됩니다.

---

## Q2. O/X

1. `then`, `catch`, `finally`는 언제나 프로미스를 반환하기 때문에 체이닝할 수 있다.
2. `fetch` 함수는 서버가 404 응답을 보내면 프로미스를 reject한다.
3. `async` 함수는 항상 프로미스를 반환한다.
4. 제너레이터 함수를 호출하면 함수 안의 코드가 바로 끝까지 실행된다.

---

## Q3. 출력 예측

```js
Promise.reject(new Error('예매 실패'))
  .then(() => console.log('A'))
  .catch(err => console.log('B'))
  .finally(() => console.log('C'));
```

콘솔에 출력되는 값을 순서대로 작성해 주세요!

---

## Q4. 출력 예측

```js
console.log('A');

setTimeout(() => console.log('B'), 0);

Promise.resolve().then(() => console.log('C'));

console.log('D');
```

콘솔에 출력되는 순서를 작성해 주세요!

`B`와 `C` 중 어떤 것이 먼저 출력되는지 이유도 같이 적어 주세요 ~~~

---

## Q5. 코드 수정하기

영화 목록, 상영 시간표, 좌석 정보를 불러오는 코드입니다. 세 요청은 서로 관련이 없는데, 아래 코드는 전부 불러오는 데 약 6초가 걸립니다.

```js
const wait = (value, ms) =>
  new Promise(resolve => setTimeout(() => resolve(value), ms));

async function loadPage() {
  const movies = await wait('영화 목록', 3000);
  const times = await wait('상영 시간표', 2000);
  const seats = await wait('좌석 정보', 1000);

  console.log([movies, times, seats]);
}

loadPage(); // 약 6초 소요
```

약 3초 만에 끝나도록 코드를 수정해 주세요!
