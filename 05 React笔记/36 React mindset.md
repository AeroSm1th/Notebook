# React Hooks 全局协同思维模型

## 0. 核心世界观：React 是什么？

在连接 Hooks 之前，先建立统一的心理模型：
React 是一个**状态同步引擎**。

* **输入**：State (数据)
* **过程**：Render (计算) + Commit (更新)
* **输出**：UI (界面) + Effects (副作用)

所有的 Hooks 都是为了服务于这个公式：`UI = f(State)` + `Side Effects`。

---

## 1. 动力核心：`useState` & `useReducer`

**角色**：**心脏 (The Heart)** —— 驱动整个应用跳动。

* **作用机制**：它们是唯二能**触发 React 重新渲染 (Re-render)** 的内置 Hook。
* **思维视角**：
  * **快照思维 (Snapshot)**：每次渲染，State 都是冻结的常量。`setState` 是在请求“下一次”渲染使用新值。
  * **最小化原则**：只存储最核心的数据。能算出来的（Derived State）绝不存。



**与其他 Hooks 的相互作用**：

* **-> useEffect**：State 的变化是 Effect 执行的**触发器**（Dependency）。
* **-> useMemo**：State 的变化导致组件重算，`useMemo` 负责拦截不必要的重算。
* **-> Context**：State 通常被喂给 Context Provider，成为全局广播的信号源。

---

## 2. 交互桥梁：`useEffect`

**角色**：**手 (The Hands)** —— 伸出组件去触碰外部世界。

* **作用机制**：在浏览器完成绘制（Paint）**之后**执行。它用于将 React 内部的 State 与外部系统（DOM, API, Timer）**同步 (Synchronize)**。
* **思维视角**：
* 不要想“生命周期”（Mount/Update），要想**“同步”**。
* 问自己：“当这个 `State` 改变时，我需要同步哪个外部系统？”
* **依赖数组**是你的“同步清单”，必须诚实填写。



**与其他 Hooks 的相互作用**：

* **<- useState**：Effect 内部通常会调用 `setState` 来将获取的数据存回 React，从而触发 UI 更新。
* **<- useRef**：Effect 经常使用 `ref.current` 来操作 DOM 元素（如 `.focus()`）或读取最新的值而不触发渲染。
* **<- useCallback**：如果 Effect 依赖了一个函数，该函数必须被 `useCallback` 包裹，否则会引发无限循环（Infinite Loop）。

---

## 3. 记忆中枢：`useMemo` & `useCallback`

**角色**：**大脑皮层 (The Optimizer)** —— 过滤噪音，维持稳定。

* **作用机制**：
* `useMemo`：缓存**计算结果**。
* `useCallback`：缓存**函数引用**。


* **思维视角**：
  * **引用稳定性 (Referential Stability)**：这比“性能优化”更重要。在 JS 中 `{} !== {}`。这两个 Hook 的主要目的是为了**让 React 知道“这个对象/函数没变”**，从而避免破坏 `useEffect` 的依赖检查或 `React.memo` 的优化。



**与其他 Hooks 的相互作用**：

* **-> useEffect**：它们是 Effect 依赖数组的**稳定剂**。没有它们，包含对象/函数依赖的 Effect 就会失控。
* **-> Context**：用于包裹 Context 的 `value` 对象，防止 Provider 的父组件渲染导致所有 Consumers 强制重渲染。

---

## 4. 逃生舱与口袋：`useRef`

**角色**：**隐形口袋 (The Pocket)** —— 独立于渲染流之外。

* **作用机制**：创建一个可变的容器 `{ current: ... }`。修改它**不会**触发渲染。它在组件的整个生命周期内保持不变。
* **思维视角**：
  * **渲染无关性**：如果你需要存一个数据，但这个数据的变化**不应该**导致 UI 更新（如定时器 ID、上一次的 Props），就放这里。
  * **DOM 锚点**：它是 React 允许你直接操作 DOM 的合法后门。



**与其他 Hooks 的相互作用**：

* **-> useEffect**：通常在 Effect 中读取/写入 Ref（因为 Effect 是副作用的主场，而 Ref 修改就是一种副作用）。
* **-> useState**：Ref 可以用来保存“前一个 State”的值，用于对比逻辑。

---

## 5. 神经系统：`useContext`

**角色**：**广播网 (The Broadcast System)** —— 跨越层级的数据传输。

* **作用机制**：打破“父传子”的 Props 限制，让数据像无线电波一样覆盖子组件树。
* **思维视角**：
* 它本身不管理 State，它只是**传输** State。通常结合 `useState` 或 `useReducer` 使用。



**与其他 Hooks 的相互作用**：

* **<- useReducer**：这是 Jonas 课程中的终极形态（State Management Pattern）。`useReducer` 管理逻辑，`useContext` 分发 `dispatch` 方法，形成类似 Redux 的架构。

---

## 6. 🏆 全局协同图谱 (The Symphony of Hooks)

为了让你看清它们是如何在一个复杂组件中“共舞”的，我们来看一个经典场景：**“带有即时搜索功能的电影列表”**。

请仔细阅读以下流程，这是 React 思维的集大成体现：

1. **用户交互**：用户在输入框打字。
2. **State 响应 (`useState`)**：`query` 状态更新 -> **触发组件重新渲染**。
3. **计算派生数据**：组件函数重新执行。
* **优化 (`useMemo`)**：如果有复杂的过滤逻辑，此时根据新的 `query` 计算结果，利用缓存避免卡顿。


4. **渲染视图**：React 计算 Virtual DOM 差异，更新屏幕上的 Input 值。
5. **副作用同步 (`useEffect`)**：
* 浏览器绘制完成后，`useEffect` 发现依赖项 `[query]` 变了。
* **稳定依赖 (`useCallback`)**：Effect 调用了一个 `fetchMovies` 函数，这个函数是用 `useCallback` 定义的，确保它不会导致 Effect 意外执行。
* **发起请求**：Effect 内部发起 API 请求。
* **竞态处理**：如果在请求回来前用户又打字了，Effect 的 **Cleanup Function** 会取消上一次请求。


6. **数据回流**：
* API 数据返回。
* 调用 `setMovies` (`useState`) -> **再次触发渲染**。


7. **DOM 操作 (`useRef`)**：
* 我们希望用户按回车后聚焦输入框。
* 我们在 `useEffect` 中监听 `keydown` 事件，调用 `inputRef.current.focus()`。这不需要触发渲染，只是命令式操作。



---

## 7. 领航员的思维总结：三层视角

要真正拥有 React 思维，你在看代码时需要具备这三层视角：

1. **结构层 (Structure)**：
* 数据怎么流？ -> *Props & Context*
* 组件怎么拆？ -> *Composition*


2. **时间层 (Time/Lifecycle)**：
* 这是一个快照吗？ -> *State & Closure*
* 什么时候同步？ -> *Effects & Dependencies*
* 什么时候不需要动？ -> *Memoization*


3. **逃生层 (Imperative Escape)**：
* 我需要绕过 React 吗？ -> *Refs*



### 📝 最终建议

不要去背诵每个 Hook 的参数。
**去思考数据流**。
当你在写代码时，脑子里应该有一个动图：
*"State 变了 -> Render 跑了一遍 -> 依赖没变的 Memo 拿了缓存 -> 界面更新了 -> 依赖变了的 Effect 执行了 -> 或者是 Ref 悄悄记下了一个值。"*

**Would you like me to walk you through a code refactoring example (e.g., from a messy component to a structured one using these hooks) to test this mindset?**