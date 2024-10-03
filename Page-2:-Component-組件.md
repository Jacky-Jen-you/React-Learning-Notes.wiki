# Component 組件

## 功能
1. 把多個 HTML 元素組裝再一起

2. 把網頁拆成不同部分實作

## 建立方式
1. **class** ( 以前較常見 )

2. **function**
   - 規則 : 必須大寫開頭，否則 React 會報錯 ( Pascal Case, 駝峰式大小寫 )，React 為了區分是組件還是 HTML 元素
   - 使用方式 :
     ```jsx
     function MyComponent() {
       return <div>你好</div>
     }

     function App() {
       return (
         <div><MyComponent/></div>
       )
     }
     ```
   - 注意事項:
     1. 不要把組件定義在另一個組件之內
     2. 通常每個組件寫成獨立的 `.jsx` 檔案
     3. 組件命名與 `.jsx` 檔案名一致
     4. 每個組件只能回傳一個元素，若需回傳多個組件，需包在另一個 HTML 元素內
     5. **Fragment**: 使用 `<> </>` 包裝元素，避免多餘的 `div`

[上一頁: 使用 Vite 建立 React 專案](https://github.com/Jacky-Jen-you/React-Learning-Notes/wiki/Page-1:-%E4%BD%BF%E7%94%A8-Vite-%E5%BB%BA%E7%AB%8B-React-%E5%B0%88%E6%A1%88
)  
[下一頁: JSX 檔案](https://github.com/Jacky-Jen-you/React-Learning-Notes/wiki/Page-3:-JSX-%E6%AA%94%E6%A1%88
)