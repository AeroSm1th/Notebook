# React 组件通信笔记：父调子（ref + forwardRef）

## 1. 这是什么

**父调子** 指的是：父组件直接调用子组件暴露出来的某些“命令式能力”。

典型场景：

- 聚焦输入框
- 打开/关闭弹窗
- 滚动到某个位置
- 重置表单
- 触发校验
- 播放 / 暂停某个内部媒体元素

这类需求不是“传数据”，而是“让子组件立刻做一件事”，所以更适合用 `ref`。React 官方也把 ref 的典型用途定义为访问 DOM、聚焦、滚动、测量等命令式操作。([React](https://react.dev/learn/manipulating-the-dom-with-refs?utm_source=chatgpt.com))

------

## 2. 核心思想

正常 React 通信是**声明式**的：

- 父组件通过 `props` 往下传数据
- 子组件通过回调把事件往上传

但有些场景是**命令式**的：

- `focus()`
- `open()`
- `reset()`

这时父组件不是在“描述状态”，而是在“下达命令”。
这就是 `ref` 的使用场景。React 官方也强调：如果一个需求能用 prop 表达，就优先用 prop；只有那些不适合用 prop 表达的命令式行为，才建议用 ref。([React](https://react.dev/reference/react/useImperativeHandle?utm_source=chatgpt.com))

------

## 3. 三个角色分别干什么

### 3.1 `ref`

`ref` 是父组件拿到 DOM 或子组件暴露能力的入口。

```jsx
const inputRef = useRef(null);
```

特点：

- `ref.current` 可以保存引用
- 指向 DOM 时，React 会在节点挂载后把真实 DOM 放进 `current`
- 节点卸载后，`current` 会变回 `null`
- 修改 `ref.current` **不会触发重新渲染** ([React](https://react.dev/learn/referencing-values-with-refs?utm_source=chatgpt.com))

------

### 3.2 `forwardRef`

在 **React 18 及更早版本** 里，函数组件默认不能直接接收 `ref`，所以需要 `forwardRef` 来“转发 ref”。([React](https://react.dev/reference/react/forwardRef?utm_source=chatgpt.com))

它解决的是：

**“父组件的 ref 怎么传进子组件内部？”**

------

### 3.3 `useImperativeHandle`

`useImperativeHandle` 用来**自定义父组件最终能拿到什么**。

它解决的是：

**“传进去以后，父组件到底能看到哪些能力？”**

通常不是把整个 DOM 原样暴露出去，而是只暴露少量必要方法，比如：

- `focus`
- `open`
- `close`
- `reset`
- `validate`

官方定义就是：它可以让你向父组件暴露一个**自定义 ref 句柄**。([React 官方文档](https://zh-hans.react.dev/reference/react/useImperativeHandle?utm_source=chatgpt.com))

------

## 4. 最基础写法：父组件拿到子组件内部 DOM

### 子组件

```jsx
import { forwardRef } from 'react';

const MyInput = forwardRef(function MyInput(props, ref) {
  return <input ref={ref} />;
});
```

### 父组件

```jsx
import { useRef } from 'react';

function Parent() {
  const inputRef = useRef(null);

  const handleFocus = () => {
    inputRef.current?.focus();
  };

  return (
    <>
      <MyInput ref={inputRef} />
      <button onClick={handleFocus}>聚焦</button>
    </>
  );
}
```

### 这段代码的本质

- 父组件创建 `ref`
- 通过 `ref` 传给子组件
- 子组件再把这个 `ref` 挂到内部 `<input>`
- 父组件就能调用 `focus()` 等 DOM 方法

这对应 React 官方说的“向父组件暴露 DOM 节点”。([React](https://react.dev/reference/react/forwardRef?utm_source=chatgpt.com))

------

## 5. 更推荐写法：`forwardRef + useImperativeHandle`

更好的做法不是把整个 DOM 暴露给父组件，而是只暴露“能力”。

### 子组件

```jsx
import { forwardRef, useImperativeHandle, useRef } from 'react';

const MyInput = forwardRef(function MyInput(props, ref) {
  const innerRef = useRef(null);

  useImperativeHandle(ref, () => ({
    focus() {
      innerRef.current?.focus();
    },
    clear() {
      if (innerRef.current) {
        innerRef.current.value = '';
      }
    }
  }), []);

  return <input ref={innerRef} />;
});
```

### 父组件

```jsx
import { useRef } from 'react';

function Parent() {
  const inputRef = useRef(null);

  return (
    <>
      <MyInput ref={inputRef} />
      <button onClick={() => inputRef.current?.focus()}>聚焦</button>
      <button onClick={() => inputRef.current?.clear()}>清空</button>
    </>
  );
}
```

### 这样做的好处

父组件拿到的不是 DOM 本身，而是一个你设计好的接口对象：

```js
{
  focus,
  clear
}
```

这能减少父组件对子组件内部实现的依赖。([React 官方文档](https://zh-hans.react.dev/reference/react/useImperativeHandle?utm_source=chatgpt.com))

------

## 6. 为什么推荐“暴露能力”，不要“暴露整个 DOM”

### 直接暴露 DOM 的问题

- 父组件会依赖子组件内部结构
- 子组件以后改实现，父组件容易受影响
- 封装性差

### 暴露能力的优势

- 父组件只关心“你能做什么”
- 子组件内部实现可以自由调整
- API 更清晰，边界更稳定

所以更推荐：

- 暴露 `focus()`
- 暴露 `open()`
- 暴露 `reset()`

而不是直接把所有 DOM 能力交出去。这个思路和官方对 `useImperativeHandle` 的定位一致。([React 官方文档](https://zh-hans.react.dev/reference/react/useImperativeHandle?utm_source=chatgpt.com))

------

## 7. 什么时候该用

适合这些命令式场景：

- 输入框聚焦
- 滚动到顶部 / 底部
- 触发动画
- 重置表单
- 打开某个内部弹层
- 调用富文本编辑器内部 API

因为这些操作本质上都是：

**父组件希望子组件“立刻执行一个动作”。** ([React](https://react.dev/learn/manipulating-the-dom-with-refs?utm_source=chatgpt.com))

------

## 8. 什么时候不该用

如果只是状态同步，不要优先想到 ref。

例如：

- 弹窗是否显示
- 当前选中值是什么
- 表单数据是多少
- 某个按钮是否禁用

这些更适合：

- `props`
- `state`
- 状态提升
- context

React 官方明确提醒：如果能用 prop 表达，就不要用 ref。比如弹窗开关，通常更推荐 `<Modal isOpen={isOpen} />`，而不是 `modalRef.current.open()`。([React](https://react.dev/reference/react/useImperativeHandle?utm_source=chatgpt.com))

------

## 9. React 18 和 React 19 的区别

这是一个面试加分点。

### React 18 及更早

函数组件不能直接接收 `ref`，要用：

- `forwardRef`
- `useImperativeHandle`

### React 19

`ref` 已经可以直接作为 prop 使用，`forwardRef` 不再是必须，官方文档已将 `forwardRef` 标为未来将废弃。([React 官方文档](https://zh-hans.react.dev/reference/react/forwardRef?utm_source=chatgpt.com))

所以你面试时可以这样说：

**如果是 React 18 语境，父调子通常写 `ref + forwardRef + useImperativeHandle`；如果是 React 19，`ref` 可以直接作为 prop 传入，`forwardRef` 不再是必要前提。** ([React](https://react.dev/reference/react/forwardRef?utm_source=chatgpt.com))

------

## 10. 一句话理解三者关系

**`ref` 是入口，`forwardRef` 是通道，`useImperativeHandle` 是白名单。`**
也可以记成：

- `ref`：父组件想拿引用
- `forwardRef`：让引用进到子组件里
- `useImperativeHandle`：决定最终暴露什么

------

## 11. 面试标准答法

### 简洁版

“父调子里的 `ref + forwardRef` 主要用于暴露子组件的命令式能力，比如聚焦输入框、重置表单、触发滚动等。因为这些需求本质上不是传数据，而是让子组件立刻执行一个动作。在 React 18 里，函数组件默认不能直接接收 ref，所以要用 `forwardRef` 转发。进一步地，通常会结合 `useImperativeHandle`，只向父组件暴露少量必要方法，而不是把整个 DOM 全部暴露出去，这样更有利于封装。”

### 加强版

“React 推荐优先使用声明式 props 通信，但有些行为天然是命令式的，比如 focus、scroll、reset，这时可以用 ref。`forwardRef` 解决的是 ref 如何传进函数组件，`useImperativeHandle` 解决的是父组件最终能看到哪些能力。比较好的封装方式不是暴露真实 DOM，而是暴露一个受控的命令接口对象，比如 `{ focus, reset, validate }`。另外，如果项目已经是 React 19，ref 已经可以直接作为 prop 使用，`forwardRef` 不再是必须。” ([React](https://react.dev/reference/react/forwardRef?utm_source=chatgpt.com))

------

## 12. 高频易错点

### 误区 1：把 ref 当常规通信方案

不对。
ref 主要用于命令式场景，不适合替代 props/state。([React](https://react.dev/reference/react/useImperativeHandle?utm_source=chatgpt.com))

### 误区 2：父组件拿到整个 DOM 更灵活

不一定。
这会破坏封装，通常更推荐只暴露方法。

### 误区 3：`useImperativeHandle` 可以随便不写依赖

不严谨。
官方说明如果依赖变化，handle 会重新生成；没写依赖时也会在每次重新渲染时重新执行创建逻辑。([React 官方文档](https://zh-hans.react.dev/reference/react/useImperativeHandle?utm_source=chatgpt.com))

### 误区 4：React 里任何开关都适合写成 `ref.open()`

不推荐。
像弹窗开关这类通常更应该用 `isOpen` 这类 prop 表达。([React](https://react.dev/reference/react/useImperativeHandle?utm_source=chatgpt.com))

------

## 13. 最后背诵版

**父调子里的 `ref + forwardRef` 是 React 中一种命令式通信方式，适用于聚焦、滚动、重置、触发校验这类“立刻执行动作”的场景。`ref` 是父组件拿到子组件能力的入口，`forwardRef` 负责把 ref 传进函数组件，`useImperativeHandle` 负责控制最终暴露给父组件的内容。实际开发中更推荐只暴露有限的方法，比如 `focus`、`reset`、`open`，而不是把整个 DOM 全暴露出去，这样封装更好。需要注意的是，如果一个需求能通过 props 表达，就优先用 props，不要滥用 ref。React 19 开始 ref 可直接作为 prop 使用，`forwardRef` 不再是必须。** ([React](https://react.dev/reference/react/forwardRef?utm_source=chatgpt.com))

我也可以接着把它整理成 **“表格版速记卡”**，更适合你考前 1 分钟快速扫一眼。