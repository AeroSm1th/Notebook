
# React Custom Hooks

## 1\. 什么是 Custom Hook？

Custom Hook 本质上是一个 **JavaScript 函数**。

  * **命名规则**：必须以 `use` 开头（例如 `useMovies`, `useKey`, `useLocalStorage`）。这是 React Linter 识别它为 Hook 并强制执行 Hook 规则（如不能在条件语句中调用）的唯一依据。
  * **核心特征**：它内部**调用了其他的 Hooks**（如 `useState`, `useEffect`）。如果一个函数内部没有调用任何 Hook，那它只是一个普通的工具函数（Utility Function），而不是 Custom Hook。

### 核心目的

React 组件（如 `<Button>`）用于复用 **UI**。
Custom Hook 用于复用 **非可视化的逻辑（Non-visual Logic）**。

-----

## 2\. 为什么要使用它？

1.  **DRY 原则 (Don't Repeat Yourself)**：如果两个组件都需要从 LocalStorage 读取数据，或者都需要监听 `Esc` 按键关闭窗口，将逻辑提取出来可以避免代码重复。
2.  **逻辑抽象与分离**：将复杂的副作用（Side Effects）和状态逻辑从组件视图层中剥离。让组件（App.js）只关注“渲染什么”，而 Hook 关注“如何运作”。

-----

## 3\. 实战案例解析 

Jonas 在课程中通过重构 `App.js` 演示了几个经典的 Custom Hooks。

### 案例 A: `useLocalStorageState` (状态持久化)

这个 Hook 的目标是模仿 `useState` 的行为，但增加了自动同步到 LocalStorage 的功能。

**技术要点**：

  * **Lazy Initial State**：`useState` 接收一个回调函数，只在初次渲染时执行读取 LocalStorage 的操作（性能优化）。
  * **同步逻辑**：使用 `useEffect` 监听 state 变化，一旦变化立即存入 LocalStorage。

<!-- end list -->

```javascript
import { useState, useEffect } from "react";

export function useLocalStorageState(initialState, key) {
  // 1. 初始化 state (使用回调函数进行 Lazy Evaluation)
  const [value, setValue] = useState(function () {
    const storedValue = localStorage.getItem(key);
    // 如果 storage 里有值就用，没有就用默认传入的 initialState
    return storedValue ? JSON.parse(storedValue) : initialState;
  });

  // 2. 监听 value 变化，同步到 localStorage
  useEffect(
    function () {
      localStorage.setItem(key, JSON.stringify(value));
    },
    [value, key] // 依赖项：当 value 或 key 变化时执行
  );

  // 3. 返回与 useState 一样的格式 [state, setter]
  return [value, setValue];
}
```

### 案例 B: `useKey` (事件监听)

这个 Hook 用于监听键盘事件（如按下 `Enter` 聚焦搜索框，或按下 `Esc` 关闭电影详情）。

**技术要点**：

  * **副作用清理**：必须在 `useEffect` 的返回函数中 `removeEventListener`，防止内存泄漏和重复绑定。
  * **通用性**：将具体的按键（`key`）和回调动作（`action`）作为参数传入。

<!-- end list -->

```javascript
import { useEffect } from "react";

export function useKey(key, action) {
  useEffect(
    function () {
      function callback(e) {
        // 忽略大小写比较
        if (e.code.toLowerCase() === key.toLowerCase()) {
          action();
        }
      }

      document.addEventListener("keydown", callback);

      // 清理函数 (Cleanup Function)
      return function () {
        document.removeEventListener("keydown", callback);
      };
    },
    [action, key] // 依赖项：确保 action 更新时监听器也会更新
  );
}
```

### 案例 C: `useMovies` (数据获取)

将复杂的 `fetch` 逻辑、Loading 状态管理、Error 处理、AbortController 取消请求全部封装。

```javascript
import { useState, useEffect } from "react";

const KEY = "your_api_key";

export function useMovies(query) {
  const [movies, setMovies] = useState([]);
  const [isLoading, setIsLoading] = useState(false);
  const [error, setError] = useState("");

  useEffect(
    function () {
      // 用于处理竞态条件 (Race Conditions)
      const controller = new AbortController();

      async function fetchMovies() {
        try {
          setIsLoading(true);
          setError("");
          
          const res = await fetch(
            `https://www.omdbapi.com/?apikey=${KEY}&s=${query}`,
            { signal: controller.signal }
          );

          if (!res.ok) throw new Error("Something went wrong");

          const data = await res.json();
          if (data.Response === "False") throw new Error("Movie not found");

          setMovies(data.Search);
          setError("");
        } catch (err) {
          if (err.name !== "AbortError") {
            setError(err.message);
          }
        } finally {
          setIsLoading(false);
        }
      }

      if (query.length < 3) {
        setMovies([]);
        setError("");
        return;
      }

      fetchMovies();

      return function () {
        controller.abort();
      };
    },
    [query]
  );

  // 返回对象通常比返回数组扩展性更好（如果返回参数很多）
  return { movies, isLoading, error };
}
```

-----

## 4\. 关键规则与陷阱 

### 1\. 逻辑复用 vs 状态复用 

这是面试和实战中最大的误区。

  * **Custom Hook 复用的是“状态逻辑” (Stateful Logic)**，而不是 **“状态本身” (State)**。
  * 如果你在组件 A 和组件 B 中都调用了 `useMovies`，它们各自拥有**完全独立**的 `movies` 状态、`isLoading` 状态。它们互不干扰。
  * 如果你想要在组件间共享同一个状态（如全局用户数据），你需要的是 **Context API** 或 **Redux**，而不是单纯的 Custom Hook。

### 2\. 依赖项数组 

在 Custom Hook 内部使用 `useEffect` 时，必须极其小心依赖项。

  * Hook 接收的所有参数（如 `query`, `key`, `action`），只要在 Effect 内部使用了，都必须加入依赖数组。
  * 如果参数是对象或函数，可能会导致无限循环渲染（Infinite Loop）。解决方案通常是在父组件中使用 `useMemo` 或 `useCallback` 处理传递给 Hook 的参数。

### 3\. 返回值设计

  * **返回数组 `[val, setVal]`**：当你模仿 `useState` 或只需要返回两个值时，方便使用者重命名。
  * **返回对象 `{ val, isLoading, error }`**：当返回值超过 2 个时，使用对象解构更清晰，且使用者不需要记住顺序。

-----

## 5\. 什么时候该提取 Custom Hook？

Jonas 的建议是：

1.  **当逻辑变得过于复杂时**：即使这个逻辑只在一个组件里用，提取出来也能让组件代码更清晰（例如 `useGeolocation`）。
2.  **当逻辑需要在多个组件间共享时**：这是最直接的理由。

-----

## 6\. 总结图示

从架构角度看：

  * **UI Components (Button, List)**: 负责渲染视图。
  * **Custom Hooks (useMovies)**: 负责管理数据流和副作用。
  * **App Component**: 负责将 Hook 返回的数据传递给 UI 组件（胶水层）。

这种分离让你的 React 代码更加“专业”且易于测试。