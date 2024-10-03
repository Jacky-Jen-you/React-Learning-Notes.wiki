# JSX File

JSX（JavaScript XML）是 React 推薦的一種語法擴展，允許我們將 JavaScript 和 HTML 結合在一起，從而更方便地描述 UI 結構。JSX 是 React 組件的核心部分，它將 HTML 標籤和 JavaScript 變數、方法等語法結合在同一個檔案中，並在程式執行時轉譯為 JavaScript 函數調用。

## 1. 結合 JavaScript 與 HTML

在 JSX 中，您可以輕鬆地在 HTML 中嵌入 JavaScript 表達式。使用大括弧 `{}` 來將 JavaScript 變數或方法插入到 HTML 中。

### 範例：在 HTML 中引用 JavaScript 變數或方法

```jsx
function App() {
  const text = 'hello world';

  return (
    <>
      <h1>{text}</h1>  {/* 使用 JavaScript 變數 */}
      <h1>{text.toUpperCase()}</h1>  {/* 調用 JavaScript 方法 */}
      <input type="text" placeholder={text} />  {/* 將 JavaScript 變數作為屬性 */}
    </>
  );
}
```

### 注意：
- 您可以在 JSX 中使用任何有效的 JavaScript 表達式，只需用 `{}` 將其包裹起來。
- 不支持在 JSX 中直接使用條件語句（如 `if`），但可以使用三元運算符等表達式來進行條件渲染。

## 2. 在 JSX 中定義 HTML

在 JSX 中書寫 HTML 時，有一些特殊規則必須遵守：

1. **`class` 關鍵字需使用 `className`**
   - 這是為了避免與 JavaScript 的 `class` 關鍵字發生衝突。在 JSX 中，我們用 `className` 來表示 HTML 中的 `class` 屬性。
   ```jsx
   <div className="my-class"></div>
   ```

2. **空元素必須有結尾斜線**
   - 在 HTML 中，空元素的結尾斜線是可選的，但在 JSX 中，必須為每個空元素添加斜線，如 `<input />` 或 `<br />`。
   ```jsx
   <input type="text" />
   ```

3. **`for` 屬性需使用 `htmlFor`**
   - 因為 `for` 是 JavaScript 的保留字，在 JSX 中，使用 `htmlFor` 來替代 HTML 中的 `for` 屬性。
   ```jsx
   <label htmlFor="my-input">Label</label>
   <input id="my-input" />
   ```

4. **使用物件設定行內樣式**
   - 當您在 JSX 中定義行內樣式時，必須使用 JavaScript 物件的形式。注意，物件的鍵名需要使用駝峰式大小寫（如 `backgroundColor` 而不是 `background-color`）。
   - JSX 中的樣式是雙層大括弧，內層表示物件，外層表示在 JSX 中使用 JavaScript 表達式。
   ```jsx
   function App() {
     const text = 'hello world';

     return (
       <>
         <h1 style={{ backgroundColor: 'red' }}>{text}</h1>
       </>
     );
   }
   ```

## 3. 在 JSX 中使用 JavaScript 陣列

在 JSX 中，可以輕鬆地遍歷和渲染 JavaScript 陣列，但需要注意的是，每個渲染的元素必須有唯一的 `key` 屬性，否則 React 會發出警告。

### 範例：渲染 JavaScript 陣列

```jsx
function App() {
  const numListItems = [1, 2, 3, 4, 5];  // 數字陣列
  const componentListItems = [  // 組件陣列
    <MyComponent key="1" />,
    <MyComponent key="2" />,
    <MyComponent key="3" />
  ];

  return (
    <>
      {numListItems}  {/* 直接渲染數字陣列 */}
      {componentListItems}  {/* 渲染組件陣列 */}
    </>
  );
}
```

### 注意：
- `key` 是 React 用來追蹤陣列元素更新的必要屬性。`key` 必須是每個兄弟元素中唯一的標識符，且不應該重複。
- 當使用 JavaScript 方法如 `map()` 來動態渲染陣列時，務必確保每個元素有唯一的 `key`。

```jsx
const list = [1, 2, 3, 4, 5];
const listItems = list.map((number) =>
  <li key={number.toString()}>{number}</li>
);
```

## 總結

- JSX 是 React 的核心語法，用來結合 JavaScript 和 HTML 進行 UI 的聲明式定義。
- 在 JSX 中，所有的 HTML 屬性和事件處理名稱都需要遵循 JavaScript 命名規則，如 `className` 和 `htmlFor`。
- JSX 允許您使用 JavaScript 表達式並渲染 JavaScript 陣列，但需要為每個陣列項目指定唯一的 `key`。


[上一頁: Component 組件](https://github.com/Jacky-Jen-you/React-Learning-Notes/wiki/Page-2:-Component-%E7%B5%84%E4%BB%B6)  
[下一頁: React 中的事件處理](https://github.com/Jacky-Jen-you/React-Learning-Notes/wiki/Page-4:-React-%E4%B8%AD%E7%9A%84%E4%BA%8B%E4%BB%B6%E8%99%95%E7%90%86)