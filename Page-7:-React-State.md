# React State

## 使用 `useState`
```jsx
import { useState } from 'react';

function MyClickCountComponent() {
  const [clickCount, setClickCount] = useState(0)

  const handleClick = () => {
    setClickCount(clickCount + 1)
  }

  return <button onClick={handleClick}>點擊次數 :{clickCount}</button>
}
```
[上一頁: React 中的 Props](https://github.com/Jacky-Jen-you/React-Learning-Notes/wiki/Page-6:-React-%E4%B8%AD%E7%9A%84-Props)  
[下一頁: React 的 Render 渲染](https://github.com/YourUsername/YourRepoName/wiki/React-%E7%9A%84-Render-%E6%B8%B2%E6%9F%93)