

# React memo

在 React 中，性能优化主要围绕减少 **Wasted Renders（无效渲染）** 展开。默认情况下，只要父组件状态更新，所有子组件都会重新渲染。这三个 API 的核心目标是改变这一默认行为，但它们的使用场景和成本各不相同。

## 1\. memo (React.memo)

### 核心概念

`memo` 是一个**高阶组件（HOC）**。它用于包裹一个组件，并“记忆”该组件的渲染结果。

### 工作原理

  * **浅比较（Shallow Comparison）**：当父组件重新渲染时，`memo` 会对比新旧 Props。
  * **拦截渲染**：如果 Props 的值（对于基本类型）或引用（对于引用类型）没有变化，React 将跳过该组件的渲染过程，直接复用上一次的结果。

### 代码示例

```jsx
import { memo, useState } from 'react';

// 普通组件：父组件渲染时，它总是跟随渲染
// const ListItem = ({ item }) => { ... }

// 优化后的组件：只有当 item 发生变化时才渲染
const ListItem = memo(function ListItem({ item }) {
  console.log(`Rendering item ${item.id}`);
  return <li>{item.name}</li>;
});

export default ListItem;
```

### 关键限制（Pitfall）

`memo` 仅进行浅比较。

  * **基本类型**（Number, String, Boolean）：比较值，无问题。
  * **引用类型**（Object, Array, Function）：比较内存地址。
      * **问题**：React 组件每次渲染都会重新创建组件内部定义的对象和函数。这意味着即使对象内容没变，**引用地址变了**。
      * **后果**：如果不配合 `useMemo` 或 `useCallback`，传给 `memo` 组件的 Object/Function Props 会导致 `memo` 判定为“Props 已变更”，从而导致优化失效。

-----

## 2\. useMemo

### 核心概念

`useMemo` 是一个 Hook，用于记忆**计算的结果（值）**。它在组件渲染期间执行。

### 两个主要用途

#### 1\. 避免昂贵的计算

如果有大量数据处理（如遍历大数组、复杂排序），不希望每次组件微小更新（如 input 输入）都触发重算。

```jsx
const expensiveValue = useMemo(() => {
  // 模拟耗时操作
  return items.filter(item => item.value > 100).sort((a, b) => a - b);
  //回调函数只有在初次渲染和依赖变化时才会执行，将返回值传递给expensiveValue
}, [items]); // 仅当 items 变化时才重新计算
```

#### 2\. 保持引用稳定性

这是为了配合 `memo` 使用。如果你需要将一个对象或数组作为 Prop 传递给被 `memo` 包裹的子组件，必须确保该对象的引用在父组件重渲染时保持不变。

```jsx
// ❌ 错误：每次父组件渲染，options 都是一个新对象，导致 ChildComponent 的 memo 失效
// const options = { theme: 'dark', step: 5 };

// ✅ 正确：options 的引用被缓存，除非依赖改变，否则地址不变
const options = useMemo(() => {
  return { theme: 'dark', step: 5 };
}, []);

// ChildComponent 被 memo 包裹
return <ChildComponent options={options} />;
```

-----

## 3\. useCallback

### 核心概念

`useCallback` 是一个 Hook，用于记忆**函数本身**。

### 工作原理

它并不执行函数，而是将函数定义缓存起来。在依赖项不变的情况下，多次渲染返回的是**同一个函数实例（内存地址相同）**。

### 为什么需要它？

在 JavaScript 中，`function() {} !== function() {}`。
当父组件重新渲染时，内部定义的函数会被重新创建。如果这个函数作为 Prop 传给子组件：

1.  子组件接收到了一个新的函数引用。
2.  子组件的 `memo` 检测到 Prop 变化。
3.  子组件被迫重新渲染。

**`useCallback` 的唯一作用就是防止上述情况发生，维持函数的引用稳定性。**

### 代码示例

```jsx
import { useState, useCallback, memo } from 'react';

// 被 memo 的子组件
const Button = memo(({ onClick, children }) => {
  console.log('Button rendered');
  return <button onClick={onClick}>{children}</button>;
});

export default function Parent() {
  const [count, setCount] = useState(0);

  // ❌ 错误：每次 Parent 渲染，handleClick 都是新函数
  // const handleClick = () => setCount(c => c + 1);

  // ✅ 正确：handleClick 引用被缓存
  const handleClick = useCallback(() => {
    setCount((c) => c + 1);
  }, []); // 依赖为空，函数引用永远不变

  return (
    <div>
      <p>{count}</p>
      {/* 传递给 memo 组件，必须配合 useCallback */}
      <Button onClick={handleClick}>Click me</Button>
    </div>
  );
}
```

-----

## 4\. 三者对比总结

| 特性 | memo | useMemo | useCallback |
| :--- | :--- | :--- | :--- |
| **作用目标** | **整个组件** (Component) | **值** (Value/Object) | **函数** (Function) |
| **返回值** | 一个新的组件 (HOC) | 函数执行后的结果 | 缓存的函数本身 |
| **底层机制** | 对比 Props (浅比较) | 缓存计算结果 | 缓存函数引用 |
| **核心场景** | 阻止子组件不必要的渲染 | 1. 复杂计算优化<br>2. 稳定对象引用 | 稳定函数引用 (供 memo 组件使用) |

-----

## 5\. 实践与注意事项

根据 Jonas 的课程观点，**不要过早优化**。

### 为什么不总是使用它们？

1.  **内存消耗**：缓存值和函数需要占用内存。
2.  **性能开销**：React 需要对比依赖项数组，这也是计算成本。对于简单的组件，对比 Props 的成本可能比直接重新渲染还要高。
3.  **代码复杂度**：过多的 Hooks 降低代码可读性。

### 什么时候使用？

1.  **Context API 优化**：当 Context Provider 的 value 是一个对象时，必须用 `useMemo` 包裹，否则每次 Provider 更新，所有消费者都会强制重渲染。
2.  **昂贵计算**：确定的性能瓶颈（通过 React Profiler 观察到）。
3.  **图表/动画**：由于高频更新（如拖拽、实时数据），必须减少重绘。
4.  **作为依赖项**：当一个对象或函数需要被放入另一个 `useEffect` 的依赖数组中时，必须用 `useMemo` 或 `useCallback` 稳定它，否则会导致 Effect 无限循环。

### 替代方案（结构优化）

在求助于 `memo` 之前，先检查是否可以通过**组件结构调整**来解决：

  * **向下移动 State (Move State Down)**：如果一个耗时组件不需要某个 State，将该 State 移到使用它的兄弟组件中。
  * **内容提升 (Lift Content Up)**：将不需要重渲染的部分作为 `children` 传递。React 知道 `children` 是从上层传递下来的，通常不会因中间层的 State 变化而重新渲染。