# React 内部机制全解 

## 第一部分：React 的本质

在深入代码之前，必须明确 React 到底是什么，以及它为什么这么设计。

### 1. 组件化与声明式

* **组件化**：将复杂的 UI 拆分为小型的、独立的、可复用的积木。
* **声明式 (Declarative)**：
  * **命令式 (Imperative)**：你需要一步步告诉浏览器*怎么做*（选元素 -> 绑事件 -> 改文字 -> 加类名）。
  * **声明式**：你只需要描述当前状态下 UI *是什么样子*。React 负责处理从状态 A 到状态 B 的过程。
  * **公式**：`UI = f(State)`。

### 2. 库 vs 框架

* **React 是一个库**：它只负责 **View (视图层)**。
* **生态系统**：路由 (React Router)、状态管理 (Redux/Zustand)、表单 (React Hook Form) 都不是 React 核心的一部分。这给了开发者极大的灵活性，但也要求开发者具备架构能力。

---

## 第二部分：Reac运行机制

这是 React 运行的骨架。理解这个流程是排除“为什么界面没更新”或“为什么界面闪烁”的关键。

### 阶段 0: 触发 

只有两种情况会触发渲染：

1. **初始渲染 (Initial Render)**：`root.render()` 被调用。
2. **状态更新 (State Update)**：

   * `setState()`

   * `useReducer` dispatch

   * `ReactDOM.createRoot` 重新渲染

* **注意**：Props 变化**不会**直接触发渲染！Props 变化是因为**父组件**的状态更新并重新渲染了，导致子组件随之重新渲染。

### 阶段 1: 渲染阶段  —— "计算层"

* **核心动作**：渲染的本质是React 调用你的组件函数（组件函数的调用）。
* **产物**：新的 React Element Tree (Virtual DOM)。
* **Reconciliation (协调)**：
  * React 不会直接丢弃旧 DOM，而是对比（Diffing）新 Virtual DOM和旧Fiber树（链表结构）。
  * **Fiber 引擎**：在这个阶段，React 会遍历 Fiber 树，标记出需要进行的更新（Flags/Side Effects）。

* **特征**：**异步、可中断**。React 可以暂停渲染去处理高优先级的用户输入。**严禁在此阶段执行副作用（Side Effects）**。

### 阶段 2: 提交阶段  —— "执行层"

* **执行者**：React DOM (web) 或 React Native (mobile)。
* **核心动作**：将 Render 阶段计算出的差异（Diffs）应用到宿主环境（真实 DOM）。
  * 插入 (Placement)
  * 删除 (Deletion)
  * 更新 (Update)

* **特征**：**同步、不可中断**。一旦开始，必须一口气完成，以防止 UI 显示不一致。

### 阶段 3: 浏览器绘制 

* 这不是 React 的工作，是浏览器的渲染引擎将 DOM 树绘制到屏幕上。

---

## 第三部分：React 的“三位一体” 

这是 Jonas 强调必须区分的术语，混淆它们会导致思维混乱。

| 概念 | 本质 | 描述 | 类比 (Analogy) |
| --- | --- | --- | --- |
| **Component** | **函数** | 你的代码。它是 UI 的蓝图或模板。 | **披萨食谱** (Recipe) |
| **Instance** | **Fiber Node** | React 内部的数据结构。它持有实际的 State, Props 和生命周期。 | **烤箱里的披萨** (Actual Pizza) |
| **Element** | **对象** | 函数执行的返回值 (`return <div.../>`)。它是 DOM 的不可变描述。 | **装盘的披萨** (Plated Pizza) |

**深度认知**：当组件函数执行完毕，函数作用域内的变量会被销毁，但 **Instance (Fiber Node)** 依然存在于内存中，这就是为什么 `useState` 能“记住”数据的原因。

---

## 第四部分：Diffing 算法 

React 如何对比重渲染后新产生的元素树和Fiber树？全靠这两条硬性规则。

### 规则 1: 元素类型不同

* **场景**：`<div>` 变成 `<header>`，或者 `<List>` 变成 `<Message>`。
* **行为**：**毁灭打击**。
  * React 认为这是完全不同的树。
  * 它会**卸载 (Unmount)** 旧组件及其所有子组件。
  * **State 彻底销毁**。
  * 挂载 (Mount) 新组件。

* **禁忌**：**永远不要在组件内部定义另一个组件！**
```javascript
function Parent() {
   // ❌ 错误：每次 Parent 渲染，Child 都会被重新定义为新函数
   // 导致 React 认为它是“不同类型”，从而不断销毁重建，导致 Input 失去焦点、性能极差。
   function Child() { ... } 
   return <Child />;
}

```

### 规则 2: 元素类型相同

* **场景**：`<div className="a">` 变成 `<div className="b">`。
* **行为**：**温柔更新**。
  * 保留底层的 DOM 节点 (DOM Node)。
  * 保留组件实例 (Component Instance) 和 State。
  * **仅更新** 改变的属性 (Props, ClassName, Attributes)。


### Key Prop 的终极机制

`key` 是 React 在 Diffing 阶段识别“谁是谁”的唯一身份证。

1. **列表渲染**：没有 Key，React 无法区分新增项是插入还是追加，导致全部重排。
2. **状态重置 (State Resetting)**：

   * **技巧**：如果你想强制触发“规则 1”来重置一个组件的 State（例如：切换不同商品时，清空数量选择器）。

   * **操作**：给该组件传递一个基于 ID 的唯一 Key (`<Product key={productId} />`)。

   * **原理**：Key 变了 -> React 视为不同实例 -> 销毁旧的 -> 挂载新的 -> **State 重置为初始值**。


---

## 第五部分：状态更新的批处理 

Jonas 课程中特别提到了 React 17 和 React 18 的区别。

* **Render 是昂贵的**：我们不希望每次 `setState` 都触发 Render。
* **批处理 (Batching)**：React 会将事件处理函数中的多个状态更新合并为**一次 Render + Commit**。

```javascript
function handleClick() {
  setCount(c => c + 1);
  setFlag(f => !f);
  // React 18 自动批处理：只渲染 1 次
}

```

* **异步快照 (Async Snapshot)**：
  * `setState` 更新了 React 内部的 State，但**不会**立即更新当前函数作用域中的变量。
  * 如果你在 `setState(val)` 后立马 `console.log(val)`，打印的依然是旧值。


---

## 第六部分：合成事件 

当你在 JSX 中写 `onClick` 时，你并没有直接在 DOM 上绑定监听器。

1. **事件委托 (Event Delegation)**：React 把所有的事件监听器都挂载到了 **Root DOM 容器** (`#root`) 上。
2. **合成事件对象**：React 拦截到底层 DOM 事件后，会封装成一个符合 W3C 标准的 `SyntheticEvent` 对象传递给你。这抹平了不同浏览器的差异（如 IE）。
3. **传播机制**：事件依然遵循 捕获 -> 目标 -> 冒泡 的标准流程。

---

## 第七部分：Fiber 引擎与 Hooks 链表

这是最底层的“引擎室”。

### 1. Fiber 是什么？

* React 16 之前（Stack Reconciler）：递归调用，一旦开始无法停止，容易阻塞主线程造成卡顿。
* React 16+（Fiber Reconciler）：
  * 将渲染任务拆分成一个个小的 **"Unit of Work" (工作单元)**。
  * 每个组件实例对应一个 **Fiber Node**。
  * **Fiber Tree** 是一个**链表结构**（Child, Sibling, Return 指针）。


### 2. Hooks 是如何工作的？

你有没有想过，`useState` 没有任何标识符，React 怎么知道哪个 state 对应哪个 `useState`？

* **原理**：每个 Fiber Node 内部有一个 **Hooks 链表 (Linked List)**。
  * `Hook 1 (useState)` -> `next` -> `Hook 2 (useEffect)` -> `next` ...

* **规则的来源**：

  * React 完全依赖 **调用顺序 (Order)** 来对应 State。
  * 如果在 `if` 语句中调用 Hook，导致第二次渲染时少了一个 Hook，链表就会**错位**。
  * `next` 指针指向了错误的地方，导致 React 崩溃。
  * **这就是“只能在顶层调用 Hooks”这条铁律的物理原因。**


---

## 终极复习清单

为了验证你是否彻底掌握了本章，请尝试回答以下问题：

1. **Render 和 Commit 有什么区别？**（计算 vs 执行，副作用的位置）。
2. **为什么不推荐在组件里面定义组件？**（Diffing 规则 1，导致焦点丢失和性能问题）。
3. **如何利用 Key 重置组件状态？**（强制销毁实例）。
4. **Hooks 为什么不能放在条件语句里？**（破坏 Fiber 内部的链表顺序）。
5. **State 更新是同步还是异步的？**（异步/批处理，快照思维）。

这就是 Jonas 课程中 React 原理章节的完整复刻。这套理论不仅仅是知识，更是你调试 Bug、设计架构时的**直觉来源**。