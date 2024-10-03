# React 中的 Props

`Props` 是 Properties 的縮寫，表示屬性。它是 React 用於從父組件向子組件傳遞資料的一種機制。透過 `props`，父組件可以將資料作為參數傳遞給子組件，從而使子組件在不同的情況下呈現不同的內容。

## 注意事項

- `props` 用於傳遞資料至 React 組件，但不適用於普通的 HTML 元素。例如，您不能使用 `props` 將資料傳遞給原生的 `<div>` 或 `<span>` 標籤。
- `props` 是只讀的，這意味著子組件無法修改從父組件接收到的 `props`。如果需要修改資料，應使用 `state`。

## 範例 1：基礎用法

在這個範例中，`App` 組件作為父組件，將資料透過 `props` 傳遞給子組件 `MyComponent`。子組件 `MyComponent` 接收 `props` 並使用 `{props.a}` 來呈現傳遞過來的資料。

```jsx
function MyComponent(props) {
  console.log(props);  // 查看傳遞進來的 props 物件

  return <div>{props.a}</div>;  // 顯示 props.a 的內容
}

function App() {
  return (
    <>
      <MyComponent a="I'm props" />
    </>
  );
}
```

在上例中，`MyComponent` 接收到一個名為 `a` 的 `props`，並將其值 "I'm props" 顯示在頁面上。

## 範例 2：解構賦值用法

在這個範例中，使用了 ES6 的**解構賦值**來提取 `props` 的各個屬性。這使得程式碼更加簡潔，並且不需要在組件內部一直使用 `props.a`、`props.b` 等來引用。

```jsx
function MyComponent({a, b, c}) {
  return (
    <>
      <div>{a}</div>
      <div>{b}</div>
      <div>{c}</div>
    </>
  );
}

function App() {
  return (
    <>
      <MyComponent a="I'm props" b="你好" c={6666} />
    </>
  );
}
```

在這裡，我們直接解構 `props` 中的 `a`、`b`、`c` 屬性，並將它們顯示在不同的 `<div>` 元素中。

## 範例 3：傳遞函數作為 Props

除了資料，父組件還可以將函數作為 `props` 傳遞給子組件。這允許子組件觸發父組件的行為。

```jsx
function MyButton({ onClick }) {
  return <button onClick={onClick}>點擊我</button>;
}

function App() {
  const handleClick = () => {
    alert("按鈕被點擊！");
  };

  return (
    <>
      <MyButton onClick={handleClick} />
    </>
  );
}
```

在這個範例中，`App` 組件將 `handleClick` 函數作為 `props` 傳遞給子組件 `MyButton`，當按鈕被點擊時，`handleClick` 會被觸發，並彈出提示框。

## Props 是只讀的

`props` 是一個只讀屬性，這意味著子組件無法修改從父組件接收到的 `props`。如果嘗試修改 `props`，React 會報錯。這樣的設計是為了保證組件之間的資料流是單向的（從父組件到子組件），從而確保應用程式的可預測性。

```jsx
function MyComponent(props) {
  props.a = "New Value";  // 這樣做會報錯，因為 props 是只讀的
  return <div>{props.a}</div>;
}
```

## 總結

- `props` 是 React 用來從父組件向子組件傳遞資料的機制。
- `props` 是只讀的，無法在子組件中進行修改。
- 可以將資料、函數等作為 `props` 傳遞，並在子組件中使用它們來顯示或執行某些操作。


[上一頁: React 中的條件判斷](https://github.com/Jacky-Jen-you/React-Learning-Notes/wiki/Page-5:-React-%E4%B8%AD%E7%9A%84%E6%A2%9D%E4%BB%B6%E5%88%A4%E6%96%B7)  
[下一頁: React State](https://github.com/Jacky-Jen-you/React-Learning-Notes/wiki/Page-7:-React-State)