# 額外學習知識

## 1. What's the Difference Between Default and Named Exports in JavaScript?

### Default Export
模組只有一個功能或物件，外部使用 `import "{class} or {function}" from myModules` 時，class 與 function 名稱可任意命名，不必與模組內定義的一致。

範例：
```javascript
// mathOperations.js - 預設匯出
export default function add(a, b) {
  return a + b;
}

// main.js - 匯入模組
import addOperation from './mathOperations';
console.log(addOperation(5, 3));  // 8
```

### Named Export
模組提供一個以上的功能或物件時使用，外部可明確引用模組功能。

範例：
```javascript
// mathOperations.js - 具名匯出
export function add(a, b) {
  return a + b;
}

export function subtract(a, b) {
  return a - b;
}

export function multiply(a, b) {
  return a * b;
}

// main.js - 匯入模組
import { add, subtract } from './mathOperations';
console.log(add(5, 3));       // 8
console.log(subtract(5, 3));  // 2
```

## 2. JavaScript Arrow Function
箭頭函數（Arrow Function）與傳統的 function 表達式或函數聲明基本功能等效，類似於 Python 的 lambda 語法糖。

範例：
```javascript
// 普通的 function 表達式:
const add = function(a, b) {
  return a + b;
};

// 等效的箭頭函數:
const add = (a, b) => a + b;
```

## 3. JavaScript 陣列用法

### 陣列的建立
1. 使用中括弧 `[]`：
   ```javascript
   let arr = [1, 2, 3, 4, 5];
   ```

2. 使用 Array Constructor：
   ```javascript
   let arr = new Array(1, 2, 3, 4, 5);
   ```

### 陣列的特性
1. **索引從 0 開始**：
   ```javascript
   console.log(arr[0]);  // 輸出：1
   ```

2. **動態大小**：
   ```javascript
   arr.push(6);  // 添加元素 6 到陣列末尾
   console.log(arr);  // 輸出：[1, 2, 3, 4, 5, 6]
   ```

3. **可混合型別**：
   ```javascript
   let mixedArray = [1, 'hello', true];
   ```

### 陣列長度變換
1. `push()`：在陣列末端添加一個或多個元素。
   ```javascript
   arr.push(7);  // 在末尾添加 7
   ```

2. `pop()`：移除並返回陣列的最後一個元素。
   ```javascript
   let lastElement = arr.pop();  // 移除最後一個元素
   console.log(lastElement);  // 輸出：7
   ```

3. `shift()`：移除並返回陣列的第一個元素。
   ```javascript
   let firstElement = arr.shift();  // 移除第一個元素
   console.log(firstElement);  // 輸出：1
   ```

4. `unshift()`：在陣列的開頭添加一個或多個元素。
   ```javascript
   arr.unshift(0);  // 在開頭添加 0
   console.log(arr);  // 輸出：[0, 2, 3, 4, 5, 6]
   ```

5. `splice()`：從陣列中移除或添加元素。
   ```javascript
   arr.splice(2, 1);  // 從索引 2 開始移除 1 個元素
   console.log(arr);  // 輸出：[0, 2, 4, 5, 6]
   ```

6. `slice()`：返回一個新陣列，包含從開始到結束（不包括結束）索引的元素。
   ```javascript
   let newArray = arr.slice(1, 3);  // 複製索引 1 到 3（不包括 3）之間的元素
   console.log(newArray);  // 輸出：[2, 4]
   ```

7. `forEach()`：對陣列的每個元素執行一次指定的函數。
   ```javascript
   arr.forEach(function(element) {
     console.log(element);  // 依次輸出每個元素
   });
   ```

### 陣列的長度
```javascript
console.log(arr.length);  // 輸出：5
```

### 陣列的迭代
可以使用 `for` 或其他迭代方法來遍歷陣列。
```javascript
for (let i = 0; i < arr.length; i++) {
  console.log(arr[i]);
}
```

1. **map()**：為陣列中的每個元素建立一個新陣列，並對每個元素應用一個函數。
   ```javascript
   let squared = arr.map(x => x * x);
   console.log(squared);  // 輸出：[0, 4, 16, 25, 36]
   ```

2. **filter()**：根據條件過濾陣列，返回符合條件的元素組成的新陣列。
   ```javascript
   let evenNumbers = arr.filter(x => x % 2 === 0);
   console.log(evenNumbers);  // 輸出：[0, 4, 6]
   ```

[上一頁: React 的 Render 渲染](https://github.com/Jacky-Jen-you/React-Learning-Notes/wiki/Page-8:-React-%E7%9A%84-Render-%E6%B8%B2%E6%9F%93)