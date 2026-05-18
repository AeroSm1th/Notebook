# React useReducer 

## 1\. 为什么需要 useReducer？

当组件状态变得复杂时，`useState` 会暴露出以下问题：

1.  **逻辑分散**：多个 `setState` 散落在各个事件处理函数中，难以追踪状态变更的原因。
2.  **状态依赖**：当一个状态的更新依赖于另一个状态（例如：数据获取成功后，既要设置 `data`，又要设置 `loading: false`，还要设置 `status: 'ready'`）。
3.  **可读性差**：组件主体充斥着大量的状态更新逻辑，掩盖了 UI 渲染逻辑。

`useReducer` 解决了这些问题，它强制我们将状态更新逻辑集中到一个地方（Reducer 函数）。

-----

## 2\. 核心概念与工作流

Jonas 在课程中常使用“银行柜台”的类比（为了保持简洁，这里直接讲技术映射）：

1.  **State (仓库)**：组件当前的完整状态数据。
2.  **Dispatcher (触发器)**：组件用来“发布命令”的函数。组件不直接修改状态，而是说“我要执行这个动作”。
3.  **Action (指令)**：一个对象，描述发生了什么。通常包含 `type`（操作类型）和 `payload`（附带数据）。
4.  **Reducer (处理器)**：一个**纯函数**。它接收“当前状态”和“Action”，计算并返回“新的状态”。

**数据流向：**
Event -\> Dispatch(Action) -\> Reducer(CurrentState, Action) -\> NewState -\> Re-render

-----

## 3\. 基础语法与实现

### 步骤 1: 定义 Initial State 和 Reducer

Reducer 函数必须定义在组件**外部**（因为它不需要依赖组件的数据，且应该是纯函数）。

```javascript
// 1. 初始状态
const initialState = { count: 0, step: 1 };

// 2. Reducer 函数
// 参数：当前状态 (state)，动作对象 (action)
// 返回：新的状态 (next state)
function reducer(state, action) {
  console.log(state, action); // 调试利器

  // 根据 action 的类型决定怎么更新
  switch (action.type) {
    case 'inc':
      return { ...state, count: state.count + state.step };
    case 'dec':
      return { ...state, count: state.count - state.step };
    case 'setStep':
      return { ...state, step: action.payload }; // 使用 payload
    case 'reset':
      return initialState;
    default:
      throw new Error("Unknown action type");
  }
}
```

### 步骤 2: 在组件中使用 Hook

```jsx
import { useReducer } from 'react';

function Counter() {
  // 3. 初始化 Hook
  // 返回值：[当前状态对象, 用于触发更新的 dispatch 函数]
  const [state, dispatch] = useReducer(reducer, initialState);
  
  // 解构状态以便使用
  const { count, step } = state;

  return (
    <div>
      <div>
        <input 
          type="range" 
          value={step}
          // 4. Dispatch Action
          // payload 携带了用户输入的数据
          onChange={(e) => dispatch({ type: 'setStep', payload: Number(e.target.value) })}
        />
        <span>Step: {step}</span>
      </div>

      <div>
        <button onClick={() => dispatch({ type: 'dec' })}>-</button>
        <span>Count: {count}</span>
        <button onClick={() => dispatch({ type: 'inc' })}>+</button>
      </div>

      <button onClick={() => dispatch({ type: 'reset' })}>Reset</button>
    </div>
  );
}
```

-----

## 4\. 关键规则与最佳实践

### A. Reducer 必须是纯函数

这是 Jonas 反复强调的红线：

  * **不要**在 reducer 中发送 API 请求（Side Effects）。
  * **不要**在 reducer 中直接修改参数（Mutation）。如 `state.count++` 是禁止的。
  * **必须**返回一个新的对象（Immutable Update）。

### B. Action 的命名规范

虽然 Action 可以是任何值，但在 React 社区中有一个事实标准：

```javascript
{
  type: 'domain/event', // 字符串，描述发生了什么
  payload: data         // 可选，描述操作所需的数据
}
```

*Jonas 习惯在课程中使用简单的动词（如 `'start'`, `'dataReceived'`），但在大型项目中，建议使用更具描述性的命名（如 `'quiz/start'`, `'user/updated'`）。*

### C. 状态设计的思维模式

在使用 `useReducer` 时，不要孤立地思考状态变量（如 `isLoading`, `error`, `data`），而要思考**状态机（State Machine）**。

例如在 "React Quiz" 中，Jonas 将应用定义为几个明确的状态：

  * `'loading'`
  * `'error'`
  * `'ready'` (加载完成，等待开始)
  * `'active'` (正在答题)
  * `'finished'` (查看结果)

Reducer 负责处理这些状态之间的**流转**。这种模式可以消除“不可能的状态”（例如既是 `loading` 又是 `error`）。

-----

## 5\. useReducer vs useState：何时使用？

这是课程中最重要的决策矩阵：

| 特性 | useState | useReducer |
| :--- | :--- | :--- |
| **状态类型** | 简单的原始值 (number, string, boolean) | 复杂的对象或数组 |
| **状态数量** | 单个或少量独立的变量 | 多个且相互关联的变量 |
| **逻辑位置** | 逻辑写在事件处理函数中 | 逻辑集中在 reducer 函数中 |
| **依赖性** | 下一个状态不依赖于前一个状态 | 下一个状态通常依赖于前一个状态 |
| **适用场景** | 简单的计数器、表单输入、Toggle | 数据获取流程、复杂的游戏逻辑、购物车 |

**Jonas 的经验法则**：

> "一旦你在 `useState` 中发现自己写了大量的 `setIsLoading(false); setError(null); setData(res)` 这种连环更新，或者你需要依赖之前的 state 进行复杂的计算，立刻切换到 `useReducer`。"

-----

## 6\. 进阶模式：Context + useReducer

在 "WorldWise" 项目中，Jonas 展示了 React 生态中最强大的原生状态管理模式：**全局 Context 结合 useReducer**。

这种模式可以替代 Redux 用于中小型应用：

1.  **创建 Context**：提供 `CitiesContext`。
2.  **创建 Provider**：内部使用 `useReducer` 管理所有状态。
3.  **传递 Value**：将 `state` 和 `dispatch`（或者封装好的 action 函数）通过 Context 传递给子组件。
4.  **消费**：子组件调用 `dispatch`，触发 Provider 里的 Reducer，更新全局状态。

-----

## 7\. 常见陷阱 

1.  **忘记 Return**：在 Reducer 的 switch case 中，如果忘记 `return`，函数会继续执行或返回 `undefined`，导致状态丢失。
2.  **直接修改 State**：
    ```javascript
    // ❌ 错误
    case 'add':
      state.push(action.payload);
      return state;
      
    // ✅ 正确
    case 'add':
      return [...state, action.payload];
    ```
3.  **异步操作**：Reducer 必须是同步的。你不能在 reducer 里写 `async/await`。异步操作（如 `fetch`）必须在组件的 `useEffect` 或事件处理函数中完成，拿到结果后，再 `dispatch` 给 reducer。

-----