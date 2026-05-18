# React 核心 Hook: `useState` 深度解析

在 React 中，`useState` 不仅仅是声明一个变量那么简单。为了写出高性能且无 Bug 的代码，我们需要掌握它的两种初始化方式、两种更新方式，以及不可逾越的“黄金法则”。

## 1\. 创建状态 

### 🅰 简单模式

最常见的用法。

  * **适用场景**：初始值是静态值（数字、字符串、布尔值），或者是简单的计算结果，**不消耗性能**。
  * **代码示例**：
    ```jsx
    const [count, setCount] = useState(0);
    const [isOpen, setIsOpen] = useState(false);
    ```

### 🅱 惰性初始化模式

这是 Jonas 强调的**性能优化**技巧。

  * **适用场景**：初始值需要进行**昂贵的计算**（例如：读取 LocalStorage、遍历大数组、复杂的数学运算）。

  * **核心原理**：

      * React 只会在组件 **首次渲染 (Mount)** 时调用该函数。
      * 后续的每一次重渲染 (Re-renders)，React 都会忽略这个函数，直接读取内存中的 state 值。

  * **规则**：必须传入一个**纯函数**，且不接受参数。

  * **代码示例**：

    ```jsx
    // 正确：传入回调函数
    // 只有在组件第一次挂载时，才会去读取 LocalStorage
    const [data, setData] = useState(() => {
      const localData = localStorage.getItem("data");
      return localData ? JSON.parse(localData) : [];
    });
    
    // 错误：直接调用函数
    // 每次组件重渲染，heavyFn 都会被执行！极度浪费性能！
    // const [data, setData] = useState(heavyFn()); 
    ```

-----

## 2\. 更新状态

### 🅰 简单模式 

  * **适用场景**：新的状态**不依赖于**旧的状态，或者你是要重置状态。
  * **代码示例**：
    ```jsx
    setCount(100); // 直接变成 100
    setQuery("");  // 重置为空字符串
    ```

### 🅱 回调函数模式

这是解决“状态闭包陷阱”和“批量更新问题”的标准解法。

  * **适用场景**：新的状态是**基于【当前状态 (Current State)】计算出来的**。

  * **优势**：

    1.  **解决闭包陷阱**：在 `useEffect` 或 `setTimeout` 中，能确保获取到最新的 state，而不是闭包捕获的旧 state。
    2.  **批处理安全**：如果你连续多次调用 setState，回调模式能保证每次更新都基于上一次计算的结果。

  * **规则**：传入一个纯函数 `(current) => newState`。

  * **代码示例**：

    ```jsx
    // 累加
    setCount((cur) => cur + 1);
    
    // 数组追加
    setItems((cur) => [...cur, newItem]);
    
    // 切换布尔值 (Toggle)
    setIsOpen((cur) => !cur);
    ```

-----

## 3\. 黄金法则

> **"Never mutate state directly. Always replace it with a new one."**
> **永远不要直接修改（Mutate）对象或数组！**

### 为什么？(底层原理)

React 决定是否更新组件是基于 **浅比较**，通常使用 `Object.is(oldState, newState)`。

  * **引用类型（数组/对象）**：存储的是内存地址。
  * 如果你直接修改（如 `push`），内存地址没变。
  * **结果**：React 比较发现 `oldAddr === newAddr`，认为状态没变，**拒绝重新渲染视图**。

### 错误示范 

```javascript
// 数组
const handleAdd = () => {
  cards.push(newCard); // 错误：原地修改了原数组
  setCards(cards);     // 错误：引用地址没变，React 不会更新 UI
};

// 对象
const handleUpdate = () => {
  user.name = "Jonas"; // 错误：原地修改了原对象
  setUser(user);       // 错误：引用地址没变
};
```

### 正确示范 

总是创建一个新的副本（Copy），通常使用 ES6 的**扩展运算符 (Spread Operator `...`)**。

```javascript
// 数组：创建一个包含旧元素和新元素的新数组
const handleAdd = () => {
  setCards((curCards) => [...curCards, newCard]); 
};

// 对象：创建一个新对象，先展开旧属性，再覆盖新属性
const handleUpdate = () => {
  setUser((curUser) => ({ 
    ...curUser, 
    name: "Jonas" 
  })); 
};
```

-----

### 总结

  * **性能瓶颈在初始化？** 用 `useState(() => ...)`。
  * **更新依赖旧值？** 用 `setX((cur) => ...)`。
  * **对象/数组更新没反应？** 检查是不是用了 `push` 或直接赋值，请改用 `[...spread]`。