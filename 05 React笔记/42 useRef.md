# React useRef

## 1\. 核心概念

### 什么是 useRef？

`useRef` 是一个 Hook，用于在函数组件的多次渲染之间**持久化存储数据**。

### 语法结构

它返回一个**可变的（Mutable）对象**，该对象只有一个属性：`current`。

```javascript
import { useRef } from 'react';

// 初始化，initialValue 被赋值给 myRef.current
const myRef = useRef(initialValue);

console.log(myRef); // { current: initialValue }

// 修改值（不会触发重新渲染）
myRef.current = 1000;
```

-----

## 2\. 两大核心应用场景

### 场景 A：访问 DOM 节点（最常见）

在 React 中，我们通常是以声明式（Declarative）的方式编写 UI。但在某些特定场景下（如管理焦点、滚动位置、整合第三方非 React 库），我们需要**命令**地直接操作 DOM。

**步骤：**

1.  使用 `useRef(null)` 创建一个 ref。
2.  将这个 ref 通过 `ref` 属性绑定到 JSX 元素上。
3.  在 `useEffect` 中通过 `.current` 访问该 DOM 节点。

**实战案例（usePopcorn）：组件挂载时自动聚焦搜索框**

```jsx
import { useRef, useEffect } from 'react';

function Search() {
  // 1. 创建 ref，初始值为 null
  const inputEl = useRef(null);

  useEffect(function () {
    // 3. 在副作用中访问 DOM（此时 DOM 已挂载）
    // 注意：inputEl.current 就是那个 <input> DOM 对象
    inputEl.current.focus();
  }, []);

  return (
    // 2. 绑定 ref
    <input
      className="search"
      type="text"
      placeholder="Search movies..."
      ref={inputEl} 
    />
  );
}
```

### 场景 B：存储可变变量（不触发重渲染）

这是 `useRef` 容易被忽视的强大功能。它可以用来存储数据，且**当数据改变时，不会触发组件重新渲染**。这与 `useState` 形成鲜明对比。

**常见用途：**

  * 存储定时器 ID (`setTimeout`/`setInterval`) 以便后续清除。
  * 记录上一次渲染的 Props 或 State（实现 `usePrevious`）。
  * 计算组件渲染次数。

**实战案例：统计组件渲染次数**
如果在 `useEffect` 中更新 `useState` 来统计渲染次数，会导致无限循环渲染。使用 `useRef` 则完美解决。

```jsx
import { useRef, useEffect } from 'react';

function MovieDetails() {
  // 创建一个 ref 来存储计数，修改它不会导致重渲染
  const countRef = useRef(0);

  useEffect(function () {
    // 每次渲染后，让计数 +1
    countRef.current = countRef.current + 1;
    console.log(`Render count: ${countRef.current}`);
  }); // 无依赖数组，表示每次渲染都执行

  return <div>...</div>;
}
```

-----

## 3\. useRef vs. useState (深度对比)

这是面试和架构设计中的关键决策点。

| 特性 | useState | useRef |
| :--- | :--- | :--- |
| **主要目的** | 存储 UI 相关的状态 | 存储非 UI 数据 或 DOM 引用 |
| **数据更新时** | **触发组件重新渲染** | **不触发**重新渲染 |
| **更新方式** | 异步（批量更新），通过 Setter 函数 | 同步，直接修改 `.current` |
| **数据持久性** | 在渲染之间保留 | 在渲染之间保留 |
| **视图层** | 数据通常直接渲染在 JSX 中 | 数据通常用于底层逻辑，不直接显示 |

-----

## 4\. 关键规则与禁忌 

### 禁止在渲染逻辑中读写 ref

Jonas 反复强调：**React 的渲染过程必须是纯净的（Pure）。**
`useRef` 是一个可变对象，在渲染期间（Render Phase）修改它会产生副作用，导致不可预测的行为。

```jsx
function BadComponent() {
  const count = useRef(0);

  // ❌ 错误：在渲染逻辑中直接写入 ref
  // 这属于 Side Effect，应该放在 useEffect 或事件处理中
  count.current = count.current + 1;

  // ❌ 错误：在 JSX 中直接读取 ref 用于显示
  // 因为 ref 变化不会触发重渲染，视图可能不会更新，导致 UI 与数据不同步
  return <h1>{count.current}</h1>;
}
```

### 正确的使用位置

  * **useEffect** 内部。
  * **Event Handlers**（事件处理函数）内部。

-----

## 5\. 总结：心理模型

你可以把 `useRef` 想象成是一个**挂在组件实例外面的“盒子”**。

1.  **持久化**：即使组件因为 `state` 变化重写渲染了 100 次，这个“盒子”依然是同一个，里面的东西也不会丢。
2.  **隐形**：你在盒子里放东西或拿东西（修改 `.current`），React 的视图系统（View）是“看不见”的，因此不会触发更新。
3.  **引用**：如果你把盒子连在 DOM 元素上（`<div ref={box}>`），React 会在渲染完把 DOM 节点塞进盒子里供你使用。

