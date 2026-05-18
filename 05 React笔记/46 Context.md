# React Context API 

## 1\. 核心痛点：Prop Drilling (属性透传)

在没有 Context 之前，如果应用顶层的 `App` 组件拥有状态（如用户信息），而底层的 `Avatar` 组件需要使用它，我们需要将 props 一层层向下传递：

`App` -\> `AppLayout` -\> `Header` -\> `UserMenu` -\> `Avatar`

中间的 `Layout`、`Header` 等组件根本不需要这些数据，但为了传递不得不接收。这就是 **Prop Drilling**。

  * **问题**：代码冗余、维护困难、组件耦合度高。
  * **Context 的作用**：提供一种“广播”机制，允许父组件直接向其下任意深度的子组件提供数据，跳过中间层。

-----

## 2\. Context 的三个核心步骤

使用 Context 分为三个固定步骤：**创建 (Create)** -\> **提供 (Provide)** -\> **消费 (Consume)**。

### 步骤 1: 创建 Context

通常在一个独立文件中创建。`createContext` 返回一个 Context 对象。

```javascript
// PostContext.js
import { createContext } from "react";

// 1. 创建 Context
// 参数是默认值（通常设为 null 或空对象，仅在不使用 Provider 时生效，主要用于自动补全）
const PostContext = createContext();

export default PostContext;
```

### 步骤 2: 提供 Context (Provide)

在组件树的上层，使用 `<Context.Provider>` 包裹子组件，并通过 `value` 属性传递数据。

```jsx
// App.js
import { useState } from "react";
import PostContext from "./PostContext";

function App() {
  const [posts, setPosts] = useState([]);
  const [searchQuery, setSearchQuery] = useState("");

  return (
    // 2. 提供数据
    // value 属性中的对象就是所有子组件能接收到的内容
    <PostContext.Provider value={{
      posts: posts,
      onAddPost: handleAddPost,
      searchQuery: searchQuery,
      setSearchQuery: setSearchQuery
    }}>
      <Header />
      <Main />
      <Footer />
    </PostContext.Provider>
  );
}
```

### 步骤 3: 消费 Context (Consume)

在任何子组件中，使用 `useContext` Hook 读取数据。

```jsx
// Results.js
import { useContext } from "react";
import PostContext from "./PostContext";

function Results() {
  // 3. 消费数据
  // 解构出需要的部分
  const { posts } = useContext(PostContext);

  return <p>Found {posts.length} posts</p>;
}
```

-----

## 3\. 进阶：Custom Provider & 自定义 Hook 

Jonas 强烈建议不要直接在 `App.js` 中写一大堆 Context 逻辑，也不要让组件直接导入原始的 Context 对象。他推崇 **"Encapsulation"（封装）** 模式。

### 为什么这样做？

1.  **逻辑分离**：将状态管理逻辑从 UI 组件（App.js）中剥离。
2.  **安全性**：防止组件在 Provider 作用域之外消费 Context。
3.  **易用性**：调用者不需要知道 Context 的具体名字，只需引入一个 Hook。

### 代码实现 (以 WorldWise 的 CitiesContext 为例)

```jsx
// contexts/CitiesContext.jsx
import { createContext, useState, useEffect, useContext } from "react";

// 1. 创建 Context
const CitiesContext = createContext();

// 2. 创建自定义 Provider 组件
function CitiesProvider({ children }) {
  const [cities, setCities] = useState([]);
  const [isLoading, setIsLoading] = useState(false);

  // 获取数据的逻辑封装在这里
  useEffect(function() {
    async function fetchCities() {
      // ... fetch logic
    }
    fetchCities();
  }, []);

  return (
    <CitiesContext.Provider 
      value={{
        cities,
        isLoading,
        getCity, // 也可以传递函数
      }}
    >
      {children}
    </CitiesContext.Provider>
  );
}

// 3. 创建自定义 Hook 用于消费
function useCities() {
  const context = useContext(CitiesContext);
  
  // 🛡️ 保护机制：如果我们在 Provider 外部使用这个 Hook，抛出错误
  if (context === undefined)
    throw new Error("useCities must be used within a CitiesProvider");
    
  return context;
}

export { CitiesProvider, useCities };
```

### 使用方式

**在 `App.js` 中：**

```jsx
import { CitiesProvider } from "./contexts/CitiesContext";

function App() {
  return (
    <CitiesProvider>
       <Routes>...</Routes>
    </CitiesProvider>
  );
}
```

**在组件中：**

```jsx
import { useCities } from "../contexts/CitiesContext"; // 只需要引入 Hook

function CityList() {
  const { cities, isLoading } = useCities(); // 极其简洁
  // ...
}
```

-----

## 4\. Context + useReducer (全局状态管理)

在 WorldWise 项目后期，随着状态变得复杂（需要处理 loading, data, error, currentCity, multiple actions），`useState` 变得难以维护。

Jonas 引入了 **Context + useReducer** 模式，这几乎是一个微型的 Redux。

### 架构思路

1.  **State & Dispatch**：在 Provider 中只维护一个 `useReducer`。
2.  **Value 传递**：通过 Context 将 `state` 中的数据和 `dispatch` 函数传下去。
3.  **Action 封装**：可以在 Provider 内部创建 helper 函数调用 dispatch，也可以直接把 dispatch 暴露给组件。

<!-- end list -->

```jsx
// CitiesContext.jsx (重构版)

const initialState = {
  cities: [],
  isLoading: false,
  error: ""
};

function reducer(state, action) {
  switch (action.type) {
    case 'loading': 
      return { ...state, isLoading: true };
    case 'cities/loaded':
      return { ...state, isLoading: false, cities: action.payload };
    // ...
  }
}

function CitiesProvider({ children }) {
  const [{ cities, isLoading }, dispatch] = useReducer(reducer, initialState);

  // 暴露给组件的 Action Creator (可选，Jonas 偏好这种方式以隐藏 dispatch 细节)
  async function createCity(newCity) {
    dispatch({ type: 'loading' });
    try {
      // API call...
      dispatch({ type: 'city/created', payload: newCity });
    } catch {
      dispatch({ type: 'rejected', payload: 'Error creating city' });
    }
  }

  return (
    <CitiesContext.Provider value={{
      cities,
      isLoading,
      createCity // 组件调用这个函数，而不是直接 dispatch
    }}>
      {children}
    </CitiesContext.Provider>
  )
}
```

-----

## 5\. 性能优化与注意事项

### 1\. 所有的消费者都会重渲染

这是一个非常重要的概念。当 Context 的 `value` 发生变化时，**所有**使用 `useContext` 的子组件都会强制重新渲染，即使它们只使用了 `value` 中的一部分数据。

### 2\. 必须优化 value 对象

在上面的例子中：

```jsx
value={{ cities, isLoading, createCity }}
```

**问题**：每次 `CitiesProvider` 重渲染（例如 state 变化），`value` 都会创建一个**新的对象引用**，即使改变的state与context消费无关。
**后果**：这会导致所有消费者组件认为 Context 变了，从而重渲染。

**解决方案**：结合 `useMemo`。

```jsx
const value = useMemo(() => {
  return { cities, isLoading, createCity };
}, [cities, isLoading]); // createCity 应该用 useCallback 包裹，或者它是稳定的

return <CitiesContext.Provider value={value}>{children}</CitiesContext.Provider>
```

### 3\. 何时**不**应该使用 Context？

  * **不要仅仅为了避免传递 Props 而使用 Context**。如果只是父传子，Props 更加清晰，且组件更易复用（不依赖外部 Context）。
  * **高频变化的 State**（如输入框的每个字符变化 `onChange`）。由于 Context 会触发所有消费者重渲染，这可能导致性能问题。

-----

## 6\. 总结：Jonas 的状态管理决策树

1.  **State 属于单个组件？** -\> 使用 `useState`。
2.  **State 属于少数几个层级较近的组件？** -\> 状态提升 (Lift State Up) + Props。
3.  **State 是全局的 (Global)，或者需要跨越深层级？** -\> 使用 **Context**。
4.  **State 更新逻辑复杂（多个 sub-values，依赖前一个 state）？** -\> 使用 `useReducer`。
5.  **既是全局的，逻辑又复杂？** -\> **Context + useReducer** (WorldWise 的架构)。