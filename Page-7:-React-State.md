# React State

State 用於儲存資料，當資料內容改變時，React 會自動更新對應的 HTML 元素。

### 使用 `useState` 的範例

#### 1. 使用 `useState` 前

變數在 JavaScript 中改變，但畫面不會刷新數值。範例中的按鈕顯示點擊次數，當按鈕被點擊時，`Log` 會顯示點擊次數增加，但按鈕上的數字卻沒有更新，因為 React 未偵測到變數改變來自動更新畫面。

```jsx
function MyClickCountComponent() {
  let clickCount = 0;
  const handleClick = () => {
    clickCount = clickCount + 1;
    console.log(clickCount);
  }

  return <button onClick={handleClick}>點擊次數 :{clickCount}</button>
}
```

#### 2. 使用 `useState` 後

使用 `useState` 來管理 state，React 會自動更新畫面。`useState` 返回一個包含兩個元素的陣列 `[currentValue, setValueFunction]`，`currentValue` 是當前的 state 值，`setValueFunction` 用於改變 state 值。

```jsx
import { useState } from 'react';

function MyClickCountComponent() {
  const [clickCount, setClickCount] = useState(0);

  const handleClick = () => {
    setClickCount(clickCount + 1);
    console.log(clickCount);
  }

  return <button onClick={handleClick}>點擊次數 :{clickCount}</button>
}
```

#### 3. 發現問題

在使用 `useState` 後，可能會注意到 `console.log(clickCount)` 的輸出與按鈕上顯示的點擊次數不同。當呼叫 `setClickCount(clickCount + 1)` 時，`clickCount` 仍是先前的值，而不是更新後的值。這是因為 `useState` 的更新是**非同步的**，React 排程狀態的更新而不會立即執行。

這意味著在 `console.log(clickCount)` 執行時，`clickCount` 仍然保持在更新之前的值。因此，您可能會看到的日誌輸出與畫面顯示的次數不同步，日誌顯示的值通常會比畫面少 1。

#### 4. 不同組件之間的 State 是獨立的

React 中每個組件的 state 是獨立存在的，彼此之間互不影響。如果同一個組件被多次渲染，則每個實例都有自己的 state。


[上一頁: React 中的 Props](https://github.com/Jacky-Jen-you/React-Learning-Notes/wiki/Page-6:-React-%E4%B8%AD%E7%9A%84-Props)  
[下一頁: React 的 Render 渲染](https://github.com/Jacky-Jen-you/React-Learning-Notes/wiki/Page-8:-React-%E7%9A%84-Render-%E6%B8%B2%E6%9F%93)