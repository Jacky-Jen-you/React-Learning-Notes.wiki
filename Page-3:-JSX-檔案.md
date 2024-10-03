# JSX 檔案

## 結合 JavaScript 與 HTML
1. 在 HTML 引用 JavaScript 變數或方法使用 `{}` 大括弧

   ```jsx
   const text = 'hello world';
   
   return (
     <>
       <h1>{text}</h1>
       <h1>{text.toUpperCase()}</h1>
       <input type="text" placeholder={text}/>
     </>
   )

在 JSX 中定義 HTML

    class 關鍵字需用 className
    JSX 遇到空元素必須有結尾斜線
    for 屬性需用 htmlFor

[上一頁: Component 組件](https://github.com/YourUsername/YourRepoName/wiki/Component-%E7%B5%84%E4%BB%B6)

[下一頁: React 中的事件處理](https://github.com/YourUsername/YourRepoName/wiki/React-%E4%B8%AD%E7%9A%84%E4%BA%8B%E4%BB%B6%E8%99%95%E7%90%86)