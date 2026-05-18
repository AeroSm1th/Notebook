# React 核心：JSX

## 1. JSX 是什么？

JSX ，全称 JavaScript XML，是 JavaScript 的一种**语法扩展 **。

- **表面上**：它看起来像 HTML，用来描述 UI 的外观。
- **本质上**：它就是 **JavaScript 对象**。
- **幕后机制**：浏览器并不认识 JSX。我们需要构建工具（如 Babel）将 JSX 编译成标准的 JavaScript 函数调用。

```JavaScript
// ✅ 你写的 JSX
const element = <h1>Hello</h1>;

// ⚙️ 编译后的真面目 (Babel 转换)
const element = React.createElement("h1", null, "Hello");
```

> **核心结论**：JSX 是 `React.createElement` 的**语法糖**。因为在 JS 里写 HTML 结构比写一堆 `createElement` 函数要直观得多。

------

## 2. 核心思维：声明式 vs 命令式 

这是 React 最重要的设计理念。

| **特性**     | **命令式 (Imperative)**                      | **声明式 (Declarative)**       |
| ------------ | -------------------------------------------- | ------------------------------ |
| **关注点**   | **过程** ("怎么做")                          | **结果** ("想要什么")          |
| **操作对象** | 直接操作 **DOM**                             | 操作 **数据 (State/Props)**    |
| **比喻**     | 手把手教司机：踩离合、挂挡、给油...          | 直接告诉司机：**“带我去机场”** |
| **代码风格** | `document.querySelector('#app').append(...)` | `return <div>{data}</div>`     |

- **React 的做法**：你只需要通过 JSX 描述“基于当前数据，界面应该长什么样”。React 会负责处理所有复杂的 DOM 操作（添加、删除、更新）。

------

## 3. JSX 的核心规则 

JSX 既然本质是 JS，就必须遵守 JS 的规则。

### ① 只能有一个根元素

函数只能返回**一个**值。所以 JSX 片段必须包裹在一个父级标签里。

- 如果不想在 DOM 中增加多余的 `<div>`，请使用 **Fragment**。

```react
// ❌ 错误：返回了两个平行的标签
return (
  <h1>Title</h1>
  <p>Text</p>
);

// ✅ 正确：使用 React Fragment (简写 <>)
return (
  <>
    <h1>Title</h1>
    <p>Text</p>
  </>
);
```

### ② "JavaScript 模式"：花括号 `{}`

在 JSX 中，遇到 `{}` 就意味着**“进入了 JavaScript 世界”**。

- **允许**：**表达式 (Expressions)**。即**会产生值**的代码。
  - 变量：`{name}`
  - 运算：`{age + 10}`
  - 方法调用：`{arr.map(...)}`
  - 三元运算符：`{isLogin ? "User" : "Guest"}`
- **禁止**：**语句 (Statements)**。即控制流程的代码。
  - ❌ `if (x) {}` (请改用三元运算符)
  - ❌ `for (...) {}` (请改用 `.map()`)
  - ❌ `switch`

------

## 4. JSX 与 HTML 的区别

由于 JSX 会被编译成 JS 对象，所以属性名不能和 JS 的关键字冲突。

| **HTML 属性** | **JSX 属性**        | **原因**                                |
| ------------- | ------------------- | --------------------------------------- |
| `class`       | **`className`**     | `class` 是 JS 定义类的关键字            |
| `for`         | **`htmlFor`**       | `for` 是 JS 循环的关键字                |
| `onclick`     | **`onClick`**       | 使用**小驼峰 (camelCase)** 命名所有事件 |
| `style="..."` | **`style={{...}}`** | 样式必须是一个**对象**                  |
| `<br>`        | **`<br />`**        | 所有标签必须**闭合**                    |

------

## 5. 实战代码重构 

基于你提供的 `pizzaData`，我们来演示**声明式编程**。我们不再手动复制粘贴 `<Pizza />`，而是根据数据自动生成。

```react
import React from "react";
import ReactDOM from "react-dom/client";

// 数据源 (Model)
const pizzaData = [
  {
    name: "Focaccia",
    ingredients: "Bread with italian olive oil and rosemary",
    price: 6,
    photoName: "pizzas/focaccia.jpg",
    soldOut: false,
  },
  {
    name: "Pizza Margherita",
    ingredients: "Tomato and mozarella",
    price: 10,
    photoName: "pizzas/margherita.jpg",
    soldOut: false,
  },
  // ... 其他数据
];

// 1. Pizza 组件：接收 props (数据)，负责渲染 UI (外观)
function Pizza(props) {
  // 💡 声明式：如果有数据就渲染，如果 soldOut 就变灰，全靠数据驱动
  return (
    <div className={`pizza ${props.soldOut ? "sold-out" : ""}` } >
      <img src={props.photoObj} alt={props.name} />
      <div>
        <h3>{props.name}</h3>
        <p>{props.ingredients}</p>
        
        {/* 💡 JS 模式：使用花括号 {} 进行逻辑判断 */}
        <span>{props.soldOut ? "SOLD OUT" : props.price}</span>
      </div>
    </div>
  );
}

// 2. App 组件：逻辑容器
function App() {
  return (
    <div className="container">
      <h1>Hello React!!!</h1>
      
      <div className="pizzas">
        {/* 💡 核心：列表渲染 
          不使用 for 循环，而是使用 .map() 表达式
          将 数据数组 映射为 组件数组
        */}
        {pizzaData.map((pizza) => (
          <Pizza 
            name={pizza.name} 
            ingredients={pizza.ingredients}
            price={pizza.price}
            photoObj={pizza.photoName}
            soldOut={pizza.soldOut}
            key={pizza.name} // ⚠️ 列表渲染必须有唯一的 key
          />
        ))}
      </div>
    </div>
  );
}

const root = ReactDOM.createRoot(document.getElementById("root"));
root.render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

### 👨‍✈️ 领航员总结

你的笔记核心点其实都记对了，现在只需要记住这句话：

**JSX 就是在 JavaScript 里写 XML，它让我们通过数据（Data）去描述界面（UI），而不是通过操作 DOM 去改变界面。**