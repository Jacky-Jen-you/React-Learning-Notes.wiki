# Component 組件

React 的核心概念之一是 **組件**。組件是可重複使用的 UI 模塊，用來將網頁拆分為可獨立管理的部分。每個 React 應用程式都是由多個組件組成的，這些組件可以彼此嵌套、互動或共享資料。

## 1. 功能

1. **組裝 HTML 元素**：React 組件將多個 HTML 元素封裝在一起，使其成為可重用的 UI 模塊。
2. **拆解頁面**：組件允許您將網頁分解為更小的部分，從而使開發和維護更加簡單。

## 2. 建立方式

React 支援兩種方式來建立組件：

### 2.1 Class 組件（以前較常見）

在 React 的早期版本中，**class 組件**是建立組件的主要方式。Class 組件必須繼承 `React.Component` 並實作 `render()` 方法。

```jsx
import React, { Component } from 'react';

class MyComponent extends Component {
  render() {
    return <div>你好，這是 Class 組件</div>;
  }
}

function App() {
  return (
    <div>
      <MyComponent />
    </div>
  );
}
```

**注意**：Class 組件在 React 16.8 之後已逐漸被 **Function 組件** 取代，因為 Function 組件能夠使用 Hooks 來處理 state 和其他 React 特性。

### 2.2 Function 組件（現代常見方式）

**Function 組件**是 React 開發中最常用的方式，它本質上是一個 JavaScript 函數，並返回一個 React 元素。Function 組件可以使用 React Hooks 來處理 state 和副作用。

#### 規則

- **大寫開頭**：組件的命名必須以大寫字母開頭（Pascal Case），這是 React 區分自定義組件和 HTML 元素的重要規則。如果使用小寫字母開頭，React 會將其視為 HTML 元素而不是自定義組件。
  
#### 範例：Function 組件

```jsx
function MyComponent() {
  return <div>你好，這是 Function 組件</div>;
}

function App() {
  return (
    <div>
      <MyComponent />
    </div>
  );
}
```

### 3. 注意事項

#### 3.1 不要將組件定義在另一個組件之內

React 中不應將一個組件定義在另一個組件之內，這會導致性能問題，甚至可能導致應用程式報錯。組件應保持獨立定義。

#### 3.2 每個組件應寫成獨立的 `.jsx` 檔案

為了更好地管理程式碼，通常會將每個組件寫成獨立的 `.jsx` 檔案，並透過 `export` 和 `import` 來共享組件。

```jsx
// ChildComponent.jsx
function ChildComponent() {
  return <h2>我是子組件</h2>;
}

export default ChildComponent;
```

然後在主組件中導入：

```jsx
import ChildComponent from './ChildComponent';

function App() {
  return (
    <div>
      <ChildComponent />
    </div>
  );
}
```

#### 3.3 組件命名規範

按照慣例，組件的命名應與它的檔案名一致，這樣可以使程式碼更具可讀性和可維護性。例如，如果組件名為 `ChildComponent`，那麼其檔案應命名為 `ChildComponent.jsx`。

#### 3.4 每個組件只能回傳一個根元素

在 React 中，每個組件必須回傳一個單一的根元素。如果需要回傳多個元素，這些元素必須包裹在另一個 HTML 元素中。

#### 3.5 使用 Fragment 包裝多個元素

如果不希望在 HTML 中引入多餘的 `div`，可以使用 **Fragment** 來包裹多個元素。`Fragment` 是 React 提供的一種輕量級包裝器，允許您在不引入多餘 DOM 標籤的情況下返回多個元素。

```jsx
function App() {
  return (
    <>
      <h1>標題 1</h1>
      <h2>標題 2</h2>
    </>
  );
}
```

與以下的 `div` 包裝形式相比，`Fragment` 更加輕量：

```jsx
function App() {
  return (
    <div>
      <h1>標題 1</h1>
      <h2>標題 2</h2>
    </div>
  );
}
```

## 總結

- React 組件是網頁的基本構建單位，可以通過 Class 或 Function 的方式建立。
- Function 組件是現代 React 中的主流方式，結合了 Hooks 功能，使得組件更簡潔高效。
- 使用組件時，必須遵守 React 的一些命名和結構規則，例如大寫開頭、獨立定義組件、單一根元素等。


[上一頁: 使用 Vite 建立 React 專案](https://github.com/Jacky-Jen-you/React-Learning-Notes/wiki/Page-1:-%E4%BD%BF%E7%94%A8-Vite-%E5%BB%BA%E7%AB%8B-React-%E5%B0%88%E6%A1%88
)  
[下一頁: JSX 檔案](https://github.com/Jacky-Jen-you/React-Learning-Notes/wiki/Page-3:-JSX-%E6%AA%94%E6%A1%88
)