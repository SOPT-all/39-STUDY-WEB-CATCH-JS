## Q1. O/X

1. 브라우저는 HTML을 파싱해 DOM을 만듭니다.
2. `display: none`이 적용된 요소는 DOM에서도 사라집니다.
3. 레이아웃 단계에서는 요소의 크기와 위치를 계산합니다.
4. 버튼의 글자색만 바꿔도 항상 레이아웃을 다시 계산합니다.

## Q2. 출력 예측

`app.js`에는 `console.log(document.getElementById('booking'))`이 들어 있습니다.

```html
<head>
  <script src="./app.js"></script>
</head>
<body>
  <button id="booking">예매하기</button>
</body>
```

콘솔에 어떤 값이 출력되나요? 스크립트가 실행되는 시점을 기준으로 이유도 적어주세요 ~~~

## Q3. 코드 오류 찾기

HTML에 `<ul id="fruits"><li>Apple</li></ul>`이 있습니다. 기존 `Apple` 노드를 그대로 유지하면서 리스트 끝에 `Banana`를 추가하려고 아래처럼 작성했습니다.

```js
const fruits = document.getElementById('fruits')

fruits.innerHTML += '<li>Banana</li>'
```

화면에는 `Apple`과 `Banana`가 모두 보이지만 기존 `Apple` 노드는 유지되지 않습니다. 문제가 되는 줄을 찾아서 고쳐주세요.

## Q4. 바텀시트의 `overflow`

스타일시트에 `body { overflow: auto; }`가 있고 `body`의 인라인 스타일에는 `overflow`가 없습니다.

이 상태에서 `document.body.style.overflow`와 `getComputedStyle(document.body).overflow`를 각각 읽으면 어떤 값이 나올지 작성해주세요.

## Q5. `classList`

```html
<button id="tab" class="tab active">상영중</button>

<script>
  const tab = document.getElementById('tab')
  tab.classList.toggle('active', true)
</script>
```

실행 후 버튼의 `class` 값은 무엇인가요?

① `tab`  
② `tab active`  
③ `tab active active`
