# React 核心概念：组件 

在 React 中，我们不再像写 HTML 那样去写页面，而是像搭积木一样，通过**组件**来构建页面。

## 1. 什么是组件？

组件是 React 用户界面的**最小构建基石**。

一个标准的组件通常包含三个要素：

1. **数据 (Data)**: 组件内部的状态（State）或接收的外部参数（Props）。
2. **逻辑 (Logic)**: 处理数据、响应用户交互的 JavaScript 代码。
3. **外观 (Appearance)**: 返回的 JSX（即 HTML 结构）。

> **一句话总结**：组件就是一个返回 JSX 的 JavaScript 函数。

## 2. 组件编写规则

在你的 `Pizza` 函数中，体现了 React 组件的两个铁律：

```react
// ✅ 规则 1：组件名首字母必须大写
// React 依靠首字母大小写来区分组件和普通 HTML 标签
// <p> 是 HTML 标签，<Pizza> 是 React 组件
function Pizza() {
  
  // ✅ 规则 2：必须返回 JSX 结构
  // 且通常只能返回【一个】根元素（这里是 div）
  return (
    <div>
      <img src="pizzas/spinaci.jpg" alt="Pizza Spinaci" />
      <h2>Pizza Spinaci</h2>
      <p>Tomato, mozarella, spinach, and ricotta cheese</p>
    </div>
  );
}
```

## 3. 组件的复用与嵌套

React 的强大之处在于**组合**。我们定义一次组件，就可以无数次地使用它。

```react
function App() {
  return (
    <div>
      <h1>Hello React!!!</h1>
      {/* 👇 这里发生了什么？ */}
      {/* 我们在 App 组件中“嵌套”了 Pizza 组件 */}
      {/* 就像函数调用一样，React 会执行 Pizza 函数的代码，把结果放这里 */}
      <Pizza />
      <Pizza />
      <Pizza />
    </div>
  );
}
```

- **父组件**：`App` (它包含了 Pizza)
- **子组件**：`Pizza` (它被包含在 App 里)
- **组件树**：这就形成了一个树状结构，`root` -> `App` -> `Pizza`。

## 4. 深度解析：本质是什么？

你笔记中关于“本质”的那段总结非常深刻，这是面试级的理解：

1. **本质是函数**：`Pizza` 就是一个普通的 JS 函数。

2. **调用即渲染**：当我们写 `<Pizza />` 时，React 内部实际上是在调用 `Pizza()` 函数。

3. **JSX 是语法糖**：

   浏览器看不懂 JSX，它会被 Babel 编译成 JS 对象。

   - 你写的：`<Pizza />`
   - React 看到的：`React.createElement(Pizza, null)`
   - **结果**：一个描述 UI 的 JavaScript 对象（React Element），也就是虚拟 DOM 节点。

## 5. 渲染流程 

```react
// 1. 获取 HTML 中的根节点（通常在 index.html 里有一个 <div id="root"></div>）
const root = ReactDOM.createRoot(document.getElementById("root"));

// 2. 将 React 组件渲染到 DOM 中
root.render(
  <React.StrictMode>
    {/* StrictMode 是严格模式，用于检查潜在问题，开发环境下会让组件渲染两次 */}
    <App /> 
  </React.StrictMode>
);
```

------

# 领航员的进阶指引

我注意到你的代码最后定义了一个 `pizzaData` 数组，但在组件里并没有使用它。目前的 `Pizza` 组件是“硬编码”的（内容写死了），这导致你复用三次 `<Pizza />` 显示的内容完全一样。

**为了让组件真正“活”起来，我们需要结合数据循环列表。**

### 下一步：如何使用那个 `pizzaData` 数组？

我们可以利用 JavaScript 的数组方法 `.map()` 来根据数据动态生成组件。

```react
function App() {
  return (
    <div>
      <h1>Hello React!!!</h1>
      <div className="pizzas">
        {/* 核心技巧：使用 map 遍历数据数组 */}
        {pizzaData.map((pizzaObj) => (
          // 这里我们需要把数据通过 Props 传给子组件（下一章的重点！）
          <Pizza 
            name={pizzaObj.name} 
            ingredient={pizzaObj.ingredients} 
            photo={pizzaObj.photoName} 
            key={pizzaObj.name} // 列表渲染必须有 key
          />
        ))}
      </div>
    </div>
  );
}
```

**你想让我为你演示如何修改 `Pizza` 组件来接收这些 `props` 参数，从而让每个披萨显示不同的内容吗？**