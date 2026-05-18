#  React Hooks 原理与机制

## 1\. 什么是 Hooks？

Hooks 是 React 16.8 引入的一组特殊内置函数，它们让我们能够 **钩入** React 的内部底层机制（Fiber 架构）。

  * **核心能力**：
      * 在 **Fiber 树**（React 的虚拟 DOM 节点对象）中创建和访问 State。
      * 在组件生命周期中注册和执行 **副作用 (Side Effects)**。
      * 手动操作 DOM（如 `useRef`）。
  * **非视觉逻辑复用**：
      * 以前只有类组件 (Class Components) 才有状态和生命周期。
      * 现在函数组件不仅拥有了这些能力，还能将**非 UI 相关的逻辑**（如数据获取、地理位置监听）提取为 **自定义 Hook**，实现逻辑复用。
  * **命名规范**：必须以 `use` 开头（如 `useState`, `useEffect`）。

-----

## 2\. Hooks 的两条铁律 

React 依赖 ESLint 插件强制执行这两条规则。如果你违反了，程序通常会报错或表现异常。

### 规则 1：只在顶层调用 Hooks

> **禁止**：不要在条件语句 (`if`)、循环 (`loops`)、嵌套函数或提前返回 (`return`) 之后调用 Hook。
> **正确**：Hook 必须位于组件函数体的最上层。

**为什么？(底层原理)**
Hooks 的状态并不存储在组件函数内部（因为函数执行完变量就销毁了），而是存储在 React 内部的 **Fiber 节点**上。

  * React 依靠 Hook 的**调用顺序**来将状态与 Hook 对应起来。
  * React 内部维护了一个 **Hook 链表 (Linked List)**。
  * 如果在某次渲染中，因为 `if` 条件导致某个 Hook 没有执行，链表的顺序就会错乱，后续的 `useState` 可能拿到了 `useEffect` 的数据，导致应用崩溃。

### 规则 2：只在 React 函数中调用

> **正确**：hook只能在 **React 函数组件** 或 **自定义 Hook** 中调用。
> **禁止**：普通的 JavaScript 工具函数或类组件中不能调用hook。

-----

## 3\. `useState` 深度机制

### 机制 A：初始化与惰性求值 

`useState` 的参数只在**组件挂载**时被使用。在后续的重渲染中，React 会忽略这个初始值，直接读取 Fiber 链表中存储的最新状态。

  * **普通初始化**：`useState(0)`。
  * **回调初始化 (Lazy)**：如果初始值需要昂贵的计算（如读取 LocalStorage），应该传入一个函数。

<!-- end list -->

```jsx
// 糟糕的写法：
// 每次组件渲染，localStorage.getItem 都会执行，虽然 React 只在第一次使用它。
// 这会阻塞主线程，导致性能问题。
const [val, setVal] = useState(localStorage.getItem("key"));

// 优化的写法：
// 传入回调函数。React 只有在组件初次挂载时才会调用这个函数。
const [val, setVal] = useState(() => {
  const stored = localStorage.getItem("key");
  return stored ? JSON.parse(stored) : [];
});
```

### 机制 B：State 更新的异步性与快照 

`setState` 是**异步**的（或者更准确说是“批处理”的）。调用它不会立即改变当前的变量值。

**场景：为什么连续调用三次 `setCount(count + 1)` 结果只加了 1？**

```jsx
const [count, setCount] = useState(0);

function handleTripleClick() {
  // 假设当前渲染周期中，count 是 0 (常数)
  
  setCount(count + 1); // 相当于 setCount(0 + 1)
  setCount(count + 1); // 相当于 setCount(0 + 1)
  setCount(count + 1); // 相当于 setCount(0 + 1)
}
```

**解析**：
在同一次渲染（函数执行）中，`count` 是一个**快照 (Snapshot)**，它的值是恒定不变的（0）。你只是对 React 喊了三次“把 0 变成 1”。React 合并这些操作后，结果依然是 1。

### 机制 C：函数式更新 

为了解决上述问题，我们需要使用**回调函数**形式。

```jsx
function handleTripleClick() {
  // 使用回调函数
  setCount((c) => c + 1);
  setCount((c) => c + 1);
  setCount((c) => c + 1);
}
```

**解析**：
当你传入函数时，你不再是给 React 一个“结果”，而是给 React 一条“**指令**”。React 会将这些指令加入队列依次执行：

1.  **指令 1**：获取最新状态 (0) -\> 执行 `0 + 1` -\> 暂存结果 `1`。
2.  **指令 2**：获取上一步结果 (1) -\> 执行 `1 + 1` -\> 暂存结果 `2`。
3.  **指令 3**：获取上一步结果 (2) -\> 执行 `2 + 1` -\> 最终结果 `3`。

-----

## 4\. 实战：Hooks + LocalStorage 

结合上述知识点，这是在 React 中同步本地存储的标准模式：

```jsx
import { useState, useEffect } from "react";

function App() {
  // 1. 惰性初始化：只在挂载时读取一次 LocalStorage
  const [watched, setWatched] = useState(() => {
    const storedValue = localStorage.getItem("watched");
    return JSON.parse(storedValue) || [];
  });

  // 2. 副作用：每次 watched 状态更新，同步写入 LocalStorage
  useEffect(() => {
    localStorage.setItem("watched", JSON.stringify(watched));
  }, [watched]); // 依赖项是 watched

  return <div>...</div>;
}
```

### 总结

  * **Hooks 是钩子**：钩住 React 底层的 Fiber 节点。
  * **顺序即生命**：React 靠顺序认人，千万别打乱队形（不要在 if/loop 中调用）。
  * **State 是快照**：在一次渲染中，State 永远不会变。
  * **更新即指令**：如果新状态依赖旧状态，请务必使用 `setCount(c => c + 1)` 这种“发指令”的方式。