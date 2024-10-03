# React 中的 Props

## 範例 1:
```jsx
function MyComponent(props) {
  return <div>{props.a}</div>
}

function App() {
  return <MyComponent a="I'm props" />
}
```

## 範例 2: 解構賦值
```jsx
function MyComponent({a, b, c}) {
  return (
    <>
      <div>{a}</div>
      <div>{b}</div>
      <div>{c}</div>
    </>
  )
}

function App() {
  return <MyComponent a="I'm props" b="你好" c={6666} />
}
```

[上一頁: React 中的條件判斷](https://github.com/Jacky-Jen-you/React-Learning-Notes/wiki/Page-5:-React-%E4%B8%AD%E7%9A%84%E6%A2%9D%E4%BB%B6%E5%88%A4%E6%96%B7)  
[下一頁: React State](https://github.com/YourUsername/YourRepoName/wiki/React-State)