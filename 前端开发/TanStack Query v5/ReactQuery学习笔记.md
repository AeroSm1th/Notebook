## 第 1 章：先认识问题：为什么前端数据请求总是越写越乱

这一章先不急着学 TanStack Query 的 API。

先把一个更重要的问题想明白：**为什么很多前端项目一开始请求代码很简单，做着做着却越来越乱？**
只有先看见这个问题，后面学 Query、Mutation、缓存、失效这些概念时，才不会觉得它们只是“多出来的一堆名词”。

### 从一个“看起来完全没问题”的请求开始

很多人第一次在 React 里请求数据，通常会这样写：

```tsx
import { useEffect, useState } from 'react'

type Todo = {
  id: number
  title: string
  completed: boolean
}

export default function TodoList() {
  const [todos, setTodos] = useState<Todo[]>([])
  const [loading, setLoading] = useState(true)
  const [error, setError] = useState('')

  useEffect(() => {
    let cancelled = false

    async function fetchTodos() {
      try {
        setLoading(true)
        setError('')

        const res = await fetch('https://jsonplaceholder.typicode.com/todos?_limit=5')
        if (!res.ok) {
          throw new Error('请求失败')
        }

        const data = await res.json()
        if (!cancelled) {
          setTodos(data)
        }
      } catch (err) {
        if (!cancelled) {
          setError(err instanceof Error ? err.message : '未知错误')
        }
      } finally {
        if (!cancelled) {
          setLoading(false)
        }
      }
    }

    fetchTodos()

    return () => {
      cancelled = true
    }
  }, [])

  if (loading) return <div>加载中...</div>
  if (error) return <div>出错了：{error}</div>

  return (
    <ul>
      {todos.map(todo => (
        <li key={todo.id}>
          {todo.title} - {todo.completed ? '已完成' : '未完成'}
        </li>
      ))}
    </ul>
  )
}
```

这段代码其实没有问题，而且对初学者来说也很自然：

- 组件挂载后请求数据
- 请求前显示加载中
- 请求失败显示错误
- 请求成功后渲染列表
- 组件卸载时避免无意义更新

刚学 React 的时候，这种写法甚至会让人觉得很踏实，因为每一步都看得见，也容易理解。

**这段代码在做什么**
它在组件首次渲染后，通过 `useEffect` 发起一次请求，把返回的待办列表存进本地状态，然后根据 `loading`、`error`、`todos` 这几个状态决定页面显示什么。

**关键逻辑是什么**
关键逻辑有三层：

第一层是“副作用触发请求”。`useEffect` 的职责是告诉 React：组件渲染后，我要做一件额外的事，这里就是发请求。

第二层是“自己维护请求生命周期”。你要手动维护加载中、成功、失败这三个阶段。

第三层是“防止组件卸载后仍然 setState”。例子里用 `cancelled` 做了一个最基础的保护。

**为什么这样写**
因为 React 本身只负责 UI 渲染，不帮你管理“远端数据什么时候拉、拉回来放哪、过期了怎么办、是否要重试、多个地方要不要共享”。所以最直接的做法，就是自己用状态和副作用把这套流程拼出来。

**运行结果或预期现象**
页面首次加载时会先看到“加载中...”，稍后显示 5 条待办数据。如果请求失败，会显示错误信息。

**初学者容易犯什么错**
最常见的错误有这几类：

- 忘了处理错误态，只写成功流程
- 请求开始前没重置旧错误，导致错误信息一直残留
- 组件卸载后继续更新状态，控制台可能出现警告或埋下隐患
- 把太多业务逻辑都塞进 `useEffect`，让组件越来越难读

到这里为止，一切似乎都还正常。

问题在于：**真实项目不会只有“一个页面、一次请求、一次展示”这么简单。**

------

### 一旦页面变复杂，重复劳动就会迅速出现

想象一个更真实的页面：商品列表页。

它可能需要这些能力：

- 首次进入页面拉取列表
- 切换分类时重新请求
- 搜索关键词变化时重新请求
- 页面切回来时判断要不要刷新
- 用户点击“重试”时重新请求
- 新增商品后，让列表跟着更新
- 多个组件同时用到同一份商品数据
- 避免重复请求同一接口
- 页面切走再回来时，尽量先显示旧数据，不要每次都白屏加载

如果继续完全手写，你的代码往往会慢慢变成这样：

```tsx
import { useEffect, useState } from 'react'

type Product = {
  id: number
  name: string
  category: string
}

export default function ProductList() {
  const [products, setProducts] = useState<Product[]>([])
  const [category, setCategory] = useState('all')
  const [keyword, setKeyword] = useState('')
  const [loading, setLoading] = useState(false)
  const [error, setError] = useState('')
  const [refreshFlag, setRefreshFlag] = useState(0)

  useEffect(() => {
    let aborted = false

    async function fetchProducts() {
      try {
        setLoading(true)
        setError('')

        const params = new URLSearchParams()
        if (category !== 'all') params.append('category', category)
        if (keyword.trim()) params.append('keyword', keyword.trim())

        const res = await fetch(`/api/products?${params.toString()}`)
        if (!res.ok) {
          throw new Error('获取商品失败')
        }

        const data = await res.json()
        if (!aborted) {
          setProducts(data)
        }
      } catch (err) {
        if (!aborted) {
          setError(err instanceof Error ? err.message : '未知错误')
        }
      } finally {
        if (!aborted) {
          setLoading(false)
        }
      }
    }

    fetchProducts()

    return () => {
      aborted = true
    }
  }, [category, keyword, refreshFlag])

  return (
    <div>
      <select value={category} onChange={e => setCategory(e.target.value)}>
        <option value="all">全部</option>
        <option value="book">图书</option>
        <option value="toy">玩具</option>
      </select>

      <input
        value={keyword}
        onChange={e => setKeyword(e.target.value)}
        placeholder="搜索商品"
      />

      <button onClick={() => setRefreshFlag(v => v + 1)}>手动刷新</button>

      {loading && <p>加载中...</p>}
      {error && <p>错误：{error}</p>}

      <ul>
        {products.map(item => (
          <li key={item.id}>
            {item.name} - {item.category}
          </li>
        ))}
      </ul>
    </div>
  )
}
```

这时你会开始感到几件事：

第一，代码还是能跑，但**越来越像“拼出来的流程”**。
`loading`、`error`、`refreshFlag`、依赖数组、参数拼接、重新请求逻辑，全都散在组件里。

第二，很多逻辑会在不同页面反复出现。
用户列表、订单列表、商品详情、购物车统计……几乎每个接口都要重复写一次“加载中/错误/请求/重试”。

第三，很多高级一点的需求会变得很麻烦。
例如：

- 两个组件都要商品列表，怎么共享？
- 请求成功后缓存多久？
- 页面重新聚焦后要不要自动刷新？
- 新增商品成功后，列表怎么同步？
- 用户来回切页，能不能先显示旧数据再后台刷新？

这时你会意识到：
**真正麻烦的，不是“发请求”这件事本身，而是“围绕请求产生的一整套状态管理问题”。**

------

### 问题的根源：你处理的不是普通本地状态，而是“服务器状态”

这里必须先区分两个概念。

#### 客户端状态是什么

客户端状态，就是只存在于当前页面或当前前端应用中的状态。
比如：

- 弹窗开关
- 当前选中的 tab
- 输入框内容
- 主题色
- 表单是否展开

这些状态通常有几个特点：

- 数据来源就在前端
- 变化由用户交互直接驱动
- 前端自己就是“数据的主人”

比如：

```tsx
const [isOpen, setIsOpen] = useState(false)
const [keyword, setKeyword] = useState('')
```

这类状态，React 本身就已经很擅长处理了。

#### 服务器状态是什么

服务器状态，是存放在服务端、数据库或远程接口中的数据。
比如：

- 用户信息
- 商品列表
- 订单详情
- 消息通知
- 评论列表

它和客户端状态有一个很大的不同：

**前端不是这份数据的最终拥有者。**

前端只能：

- 去获取它
- 展示它
- 提交修改请求
- 再想办法和服务端保持同步

这意味着服务器状态天然会带来这些额外问题：

- 什么时候发请求
- 请求成功后缓存在哪里
- 这份缓存现在还算新鲜吗
- 什么时候该重新获取
- 多个组件能不能共用一份结果
- 修改后哪些旧数据失效了
- 网络抖动时要不要重试
- 窗口切回来时要不要自动更新

你会发现，这些问题并不是 `useState` 最擅长解决的。
`useState` 适合存一个值，但它不负责替你管理“这份值和远端数据之间的关系”。

这也是很多初学者一开始容易绕进去的地方：

> 他们以为自己在“管理请求结果”，
> 其实自己在处理的是“服务器状态的生命周期”。

一旦这样理解，后面很多概念都会突然顺起来：

- 为什么需要缓存
- 为什么需要 queryKey
- 为什么会有“过期”
- 为什么修改成功后还要“失效”
- 为什么会区分 query 和 mutation

------

### TanStack Query 并不是替你发请求，而是替你管理服务器状态

到了这里，我们终于可以引出 TanStack Query 了。

先说一个很重要的定位：

**TanStack Query 不是专门用来替代 `fetch` 或 `axios` 的。**
`fetch`、`axios` 负责的是“怎么把请求发出去”；
TanStack Query 负责的是“请求发出去之后，这份服务器数据该怎么被管理”。

可以把它们想成这样：

- `fetch` / `axios`：运输工具，负责把数据拉回来
- TanStack Query：仓库管理员 + 调度员，负责缓存、同步、重取、失效、共享

也就是说，真正让项目变乱的，往往不是 HTTP 调用那一行代码，而是这些围绕数据的重复工作：

- 加载状态
- 错误状态
- 缓存复用
- 数据是否过期
- 后台自动刷新
- 多组件共享
- 改动后的同步更新
- 重试与一致性

TanStack Query 的价值，就在于把这些“每个页面都要重复造一遍的轮子”抽出来，用统一的方式管理。

对于初学者来说，可以先记住一句很够用的话：

**TanStack Query 的核心任务，是管理服务器状态，而不是单纯帮你发请求。**

这句话后面会反复用到。

------

### 先不要急着背 API，先建立一个正确的直觉

在正式进入用法之前，这里先建立三个最重要的直觉。

#### 直觉一：请求不是重点，数据生命周期才是重点

很多人刚接触 TanStack Query，会把注意力放在：

- `useQuery` 怎么写
- `queryKey` 怎么传
- `queryFn` 是什么格式

这些当然重要，但更重要的是你要先知道：
**它在替你管理一份“会变化、会过期、会共享、会失效”的服务器数据。**

没有这个前提，后面很容易学成“背 API”。

#### 直觉二：不是所有状态都该交给 TanStack Query

TanStack Query 很擅长处理服务器状态，但不适合接管一切。

比如：

- 弹窗开关
- 输入框临时值
- 当前选中的菜单项

这些仍然更适合用 React 自己的状态来管理。
如果把本地 UI 状态也一股脑塞进去，项目反而会更绕。

#### 直觉三：它解决的是“规模化之后的混乱”

在一个只有一两个页面的小 demo 里，手写 `useEffect` 并不会显得多痛苦。
但项目一旦进入真实业务，服务器状态的复杂度会迅速上升。

所以学习 TanStack Query，不是因为“原来写法完全错误”，而是因为：

**原来写法在小场景能用，但在真实项目里不够省心、不够稳定、也不够好维护。**

这是一种“从能写，到写得稳”的升级。

------

### 本章小结

这一章我们先不碰具体 API，只做了一件事：**把问题看清楚。**

你已经看到：

- 手写 `useEffect + useState` 在简单场景里完全可行
- 一旦页面需求变复杂，重复劳动和边界问题会迅速增加
- 真正难管的不是按钮开关这种客户端状态，而是来自服务端的服务器状态
- TanStack Query 的价值，不在于“帮你发请求”，而在于“帮你管理服务器状态的生命周期”

带着这个认识进入下一章，就不会把 TanStack Query 误会成一个“语法更花的请求写法”。

下一章我们就正式回答一个最核心的问题：**TanStack Query 到底是什么，它具体帮我们做了哪些事。**

## 第 2 章：TanStack Query 是什么，它到底帮你做了哪些事

上一章我们先把“问题”看清了：前端请求代码之所以会越写越乱，不只是因为接口多了，而是因为**服务器状态本身就有一整套生命周期要管理**。

这一章开始回答第二个关键问题：
**TanStack Query 到底是什么？它和我们已经熟悉的 `fetch`、`axios`、Redux、Zustand 又分别是什么关系？**

先把一句核心定义说清楚：

**TanStack Query 是一个专门用来管理服务器状态的工具。**
它帮你处理“获取、缓存、同步、更新远端数据”这整套事情，让你不必在每个组件里重复手写一遍。

### 它不是“请求库替代品”，而是“服务器状态管理工具”

很多初学者第一次看到 TanStack Query，会自然地把它理解成这样：

- 它是不是比 `fetch` 更高级？
- 它是不是用来替代 `axios` 的？
- 它是不是就是一个“自动请求 Hook 库”？

这些理解不算全错，但都不够准确。

更准确的理解是：

- `fetch` / `axios` 解决的是：**怎么把请求发出去**
- TanStack Query 解决的是：**请求之后的数据怎么管**

也就是说，这两类工具的职责根本不是同一层。

来看一个简单类比。

**类比理解**

假设你经营一家餐厅：

- `fetch` / `axios` 像外卖骑手，负责把菜送过来
- TanStack Query 像后厨加仓库管理系统，负责记录库存、判断哪些菜还新鲜、哪些要重新做、哪些客人可以直接复用现成结果

所以你以后看到 TanStack Query，脑子里不要先出现“发请求”三个字，而应该先出现：

- 缓存
- 复用
- 同步
- 过期
- 重新获取
- 数据更新后如何联动

这才是它真正擅长的地方。

------

### React Query 和 TanStack Query 是什么关系

很多教程里会同时出现“React Query”和“TanStack Query”两个名字，这会让初学者有点懵。

可以这样理解：

- **React Query** 是这个库早期在 React 生态中的常见名称
- 后来这个项目扩展到不止 React，还支持更多框架，于是整个项目品牌升级为 **TanStack Query**

所以今天你看到：

- 老文章里经常写 React Query
- 新文档、新版本、更正式的说法一般写 TanStack Query

对于我们这份笔记来说，可以简单记成：

- 讲历史或旧资料时，React Query ≈ TanStack Query 的旧称
- 讲当前学习对象时，我们统一叫 **TanStack Query**

这样后面术语就不会乱。

------

### 它到底帮你做了哪些事

这一节先不急着写完整代码，先建立整体能力认知。
你可以把 TanStack Query 看成一个“围绕服务器状态展开的功能集合”。

#### 第一件事：帮你管理加载、错误、成功这些请求状态

以前你经常要手动写：

```tsx
const [data, setData] = useState(null)
const [loading, setLoading] = useState(false)
const [error, setError] = useState('')
```

然后还要在 `useEffect` 里自己切换它们的状态。

用了 TanStack Query 之后，这些状态不再需要你每次手工搭脚手架。
它会把请求过程中常见的状态组织好，你只需要根据它暴露出来的结果渲染界面。

这意味着你不用在每个页面都重复造一遍：

- 加载中
- 请求失败
- 成功后的数据
- 手动重试
- 刷新中的状态

#### 第二件事：帮你缓存请求结果

这是它最核心的价值之一。

假设你在“商品列表页”请求过一次商品数据，稍后又进入“商品详情页”，或者返回列表页。
如果还是纯手写请求，很多时候你会重新打一次接口。

TanStack Query 会把查询结果缓存起来。
下次相同查询再出现时，它可以：

- 先直接给你已有缓存
- 再决定要不要后台重新拉取新数据

这会带来两个直接好处：

- 页面反应更快
- 不会无意义地重复请求同一份数据

#### 第三件事：帮你判断数据是不是“该重新拿了”

有了缓存之后，马上就会出现一个问题：

**缓存也可能过时。**

比如：

- 用户信息可能 5 分钟内变化不大
- 消息通知可能 10 秒就需要刷新
- 股票行情可能更短时间就会变化

TanStack Query 会围绕“数据还新不新鲜”做判断。
后面我们会专门讲 `staleTime`、失效、重取这些机制，但你现在先有个直觉：

**它不是简单地“缓存就永远不请求”，而是“缓存 + 时机判断 + 必要时重新获取”。**

#### 第四件事：帮你在多个组件之间共享同一份服务器数据

这是纯手写请求时非常容易忽略，但又特别重要的一点。

比如页面上有两个组件：

- 左边显示当前用户基本信息
- 右边显示当前用户权限信息
- 顶部头像区域也需要当前用户昵称和头像

如果这些地方各自写自己的请求逻辑，常见问题会有：

- 多次重复请求同一个接口
- 页面不同区域状态不一致
- 某处修改后，另一处还显示旧数据

TanStack Query 的思路是：
**把“这是谁的数据”这件事用统一的键标识出来，然后围绕这份数据做复用。**

后面我们会正式认识 `queryKey`，但现在你只需要先记住一件事：

> 它不是只服务于“这个组件”，而是在管理“这份服务器数据”。

#### 第五件事：帮你处理数据变更后的同步

这是很多新手第一次真正感受到它价值的地方。

比如你做了一个“新增商品”操作，请求成功了。
接下来怎么办？

你通常还得考虑：

- 商品列表要不要刷新？
- 商品总数要不要更新？
- 当前页缓存是不是旧了？
- 是否可以直接把新商品插入缓存里？

如果是纯手写方式，这些同步逻辑经常散落在很多组件和回调里。
TanStack Query 则提供了一整套更统一的更新思路。

简单说就是：

- 读数据时，用查询
- 改数据时，用变更
- 改完之后，用一套明确的策略去同步旧数据

这也是后面我们会区分 Query 和 Mutation 的原因。

------

### 先看一个最小示例，建立“它长什么样”的直觉

先不要纠结每个参数什么意思，我们只看它的基本使用形状。

```tsx
import { useQuery } from '@tanstack/react-query'

type User = {
  id: number
  name: string
  email: string
}

async function fetchUsers(): Promise<User[]> {
  const res = await fetch('/api/users')
  if (!res.ok) {
    throw new Error('获取用户列表失败')
  }
  return res.json()
}

export default function UserList() {
  const { data, isPending, error } = useQuery({
    queryKey: ['users'],
    queryFn: fetchUsers,
  })

  if (isPending) return <div>加载中...</div>
  if (error instanceof Error) return <div>出错了：{error.message}</div>

  return (
    <ul>
      {data?.map(user => (
        <li key={user.id}>
          {user.name} - {user.email}
        </li>
      ))}
    </ul>
  )
}
```

你现在先不用把它全背下来，只看它传达出的感觉。

**这段代码在做什么**
它用 `useQuery` 声明了一次“查询用户列表”的操作。
TanStack Query 会负责执行请求、管理状态、保存结果，并把当前查询状态和数据返回给组件。

**关键逻辑是什么**
关键逻辑只有两块：

- `queryKey: ['users']`
  表示“这份查询数据的身份标识”
- `queryFn: fetchUsers`
  表示“真正去拿数据的函数”

组件本身不再直接组织整套请求生命周期，而是**声明自己要一份什么数据**。

**为什么这样写**
因为 TanStack Query 想把“数据怎么获取”和“组件怎么渲染”分开。

组件负责表达：

- 我要什么数据
- 现在是加载中、报错还是成功
- 成功后怎么展示

而缓存、复用、同步、重新请求这些事情，则交给工具统一管理。

**运行结果或预期现象**
如果 `/api/users` 返回成功，页面会显示用户列表。
如果请求中，显示“加载中...”。
如果失败，显示错误信息。

**初学者容易犯什么错**

- 把 `queryFn` 写成直接执行函数，而不是传函数本身
- 觉得 `queryKey` 只是“随便写个名字”，没有意识到它关系到缓存定位
- 以为 `useQuery` 自己就能发请求，忘了真正请求还是由 `fetch` 或 `axios` 完成

这个例子先帮你建立一个印象：
**TanStack Query 的写法不是“命令式地执行请求”，而更像“声明式地描述一个查询”。**

------

### 它和 fetch、axios 是什么关系

这一点必须讲透，不然后面容易误会。

#### fetch / axios 负责“发送请求”

比如：

```tsx
const res = await fetch('/api/users')
const data = await res.json()
```

或者：

```tsx
import axios from 'axios'

const res = await axios.get('/api/users')
const data = res.data
```

这些工具的职责主要是：

- 发送 HTTP 请求
- 处理请求参数
- 处理响应结构
- 可能带一些拦截器、超时、取消请求等能力

#### TanStack Query 负责“管理请求结果的生命周期”

它并不关心你必须用 `fetch` 还是 `axios`。
你完全可以：

- 用 `fetch`
- 用 `axios`
- 用你项目里封装好的 `request` 函数

只要你能提供一个返回 Promise 的函数，TanStack Query 就能接管它的结果管理。

来看两个等价写法。

**写法一：用 fetch**

```tsx
async function fetchPosts() {
  const res = await fetch('/api/posts')
  if (!res.ok) {
    throw new Error('获取文章失败')
  }
  return res.json()
}
```

**写法二：用 axios**

```tsx
import axios from 'axios'

async function fetchPosts() {
  const res = await axios.get('/api/posts')
  return res.data
}
```

然后两者都可以交给 `useQuery`：

```tsx
const { data, isPending, error } = useQuery({
  queryKey: ['posts'],
  queryFn: fetchPosts,
})
```

**为什么这样设计**
因为 TanStack Query 要解决的是“服务器状态管理”，不是把网络请求协议重新发明一遍。

所以你可以这样记：

- `fetch` / `axios`：请求工具
- TanStack Query：请求结果管理工具

两者通常是配合关系，不是互斥关系。

------

### 它和 Redux、Zustand 是什么关系

这也是初学者最常问的问题之一：

**“既然我已经有 Redux / Zustand 了，为什么还要 TanStack Query？”**

这个问题本质上是在问：
**服务器状态和客户端状态，能不能用同一套工具一起管？**

答案是：能管一部分，但往往不够省心。

#### Redux / Zustand 更擅长什么

Redux、Zustand 这类状态管理工具更擅长的是：

- 共享本地 UI 状态
- 跨组件同步前端状态
- 管理业务流程中的本地数据
- 做全局开关、筛选条件、表单暂存、权限标记等

例如：

- 当前是否登录
- 侧边栏是否折叠
- 当前选中的组织 ID
- 购物车弹窗是否打开
- 表单草稿内容

这些状态本质上是前端自己维护的。

#### TanStack Query 更擅长什么

它更擅长的是：

- 用户列表
- 订单详情
- 评论分页
- 消息通知
- 远端配置
- 服务端返回的统计数据

也就是那些：

- 需要发请求获取
- 可能过期
- 需要缓存
- 需要重新同步
- 多页面可能共享

的服务器状态。

#### 为什么不用 Redux / Zustand 直接存接口数据

当然不是完全不能。你完全可以把请求回来的数据塞进 Redux 或 Zustand。
但问题在于，你接下来还得自己处理：

- 什么时候请求
- 什么时候重试
- 什么时候缓存失效
- 什么时候该重新获取
- 多个相同请求怎么去重
- 页面切回来要不要自动刷新
- 写操作后哪些查询要同步

也就是说：

**Redux / Zustand 能存数据，但不天然擅长管理服务器状态的完整生命周期。**

而 TanStack Query 正好就是专门为这件事设计的。

#### 一个更合理的分工方式

在真实项目里，最常见也最顺手的分工通常是：

- **TanStack Query**：管理服务器状态
- **React 本地状态 / Zustand / Redux**：管理客户端状态

例如：

- `useQuery(['users'])` 管理用户列表
- `useState` 管理搜索输入框内容
- `Zustand` 管理当前选中的侧边栏菜单
- `useMutation` 管理提交修改请求
- 提交成功后让相关查询失效并重新同步

这个分工非常重要。
后面如果你把一切都塞进 TanStack Query，或者把所有接口结果都硬塞进 Redux，都会慢慢遇到不舒服的地方。

------

### 它适合解决哪些问题，不适合解决哪些问题

学一个工具，不能只知道它能做什么，还要知道它不该拿来做什么。

#### 它很适合解决的问题

**读取服务器数据**

- 用户信息
- 商品列表
- 订单详情
- 评论列表
- 分页数据
- 无限滚动数据

**管理请求状态**

- 首次加载
- 错误处理
- 重新请求
- 后台刷新

**缓存与复用**

- 同一份数据被多个组件使用
- 页面来回切换时尽量减少白屏
- 避免重复请求

**数据更新后的同步**

- 新增、修改、删除后刷新相关数据
- 直接更新缓存
- 乐观更新

#### 它不适合解决的问题

**纯本地 UI 状态**

- 弹窗是否打开
- 输入框内容
- 选项卡激活状态
- Hover 状态
- 主题切换开关

**复杂表单编辑中的临时草稿**

比如一个很长的表单，用户还没提交前的本地编辑过程，这种通常不该交给 Query 管。

**和服务器无关的瞬时状态**

例如：

- 当前鼠标是否悬停
- 某个动画是否开始
- 当前页面某个折叠面板是否展开

初学者很容易犯的一个误区是：

> 看到它好用，就想把所有状态都交给它。

但更好的做法是明确边界：

- 服务器来的数据，优先考虑 TanStack Query
- 前端自己临时控制的状态，优先考虑 React 本地状态或其他本地状态管理

------

### 它最吸引初学者的，不只是“少写代码”，而是“少做重复决策”

很多人一开始喜欢 TanStack Query，是因为它让代码看起来变短了。
但更深一层的价值其实是：

**它帮你减少了很多重复而琐碎的决策。**

比如以前你总要反复想：

- 这个请求我要不要缓存？
- 切回页面要不要刷新？
- 数据改完后怎么通知别的组件？
- 同一个接口在两个地方请求怎么办？
- 老数据要先保留还是直接清空？

这些问题单看都不大，但项目一多就会消耗很多心智。

TanStack Query 的好处是，它给了你一套相对统一的默认思路。
即使你还没有深入到所有高级机制，也已经能明显感受到：

- 代码更集中
- 角色更清晰
- 数据行为更可预期

对于初学者来说，这种“结构感”非常重要。

------

### 本章小结

这一章我们解决了“它是什么”的问题。

现在你应该已经能比较清楚地区分这几件事：

- TanStack Query 不是简单的请求库替代品
- 它真正管理的是服务器状态，而不是单纯发送 HTTP 请求
- `fetch`、`axios` 负责请求本身，TanStack Query 负责请求结果的生命周期
- Redux、Zustand 更偏向客户端状态管理，而 TanStack Query 更擅长服务器状态管理
- 它最适合处理远端数据的获取、缓存、同步与更新，不适合拿来包办所有本地 UI 状态

到这里，我们已经知道：

- 为什么需要它
- 它大概能做什么

但还差最关键的一步：

**它内部到底有哪些核心角色？这些角色是怎么配合起来工作的？**

下一章我们就正式把最重要的几个名词讲清楚：
**Query、Mutation、QueryClient、QueryKey。**

## 第 3 章：先把核心名词搞懂：Query、Mutation、QueryClient、QueryKey

上一章我们已经知道，TanStack Query 管的不是“怎么发请求”，而是“服务器状态怎么被获取、缓存、同步和更新”。

这一章要做的事，是把后面会反复出现的四个核心角色先讲清楚：

- Query：读数据
- Mutation：改数据
- QueryClient：缓存与调度中心
- QueryKey：数据身份标识

这四个概念一旦顺了，后面学 `useQuery`、`useMutation`、缓存失效、乐观更新时，就不会觉得是在背零散 API。

### 先把四个角色放在一张脑内图里

你可以先把它们想成这样：

- **Query**：我想读一份远端数据
- **Mutation**：我想改一份远端数据
- **QueryKey**：我读的到底是哪一份数据
- **QueryClient**：负责把这些数据和规则统一管理起来

如果用“图书馆”来类比，会更直观一点：

- Query 像“借书请求”
- Mutation 像“修改图书信息”或“归还后更新库存”
- QueryKey 像“书的索引号”
- QueryClient 像“图书馆管理员系统”

TanStack Query 在 React 中最核心的使用方式，仍然是围绕查询、变更和客户端对象展开；而在 v5 中，查询和变更相关 Hook 统一采用对象参数写法，比如 `useQuery({ queryKey, queryFn })`、`useMutation({ mutationFn })`。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/migrating-to-v5?utm_source=chatgpt.com))

先提前说一句：
**这四个角色不是彼此独立的知识点，它们是一起协作的。**
后面每学一个新能力，你几乎都能回到这四个角色来理解。

------

### Query：负责“读数据”

先讲最重要也最常用的一个：**Query**。

当你想从服务端拿一份数据时，比如：

- 用户列表
- 商品详情
- 订单记录
- 评论分页

这类“读取”动作，在 TanStack Query 里通常都归到 Query 这边。

最常见的形式就是 `useQuery`：

```tsx
import { useQuery } from '@tanstack/react-query'

type User = {
  id: number
  name: string
}

async function fetchUsers(): Promise<User[]> {
  const res = await fetch('/api/users')
  if (!res.ok) {
    throw new Error('获取用户失败')
  }
  return res.json()
}

export default function UserList() {
  const { data, isPending, error } = useQuery({
    queryKey: ['users'],
    queryFn: fetchUsers,
  })

  if (isPending) return <div>加载中...</div>
  if (error instanceof Error) return <div>出错了：{error.message}</div>

  return (
    <ul>
      {data?.map(user => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  )
}
```

**这段代码在做什么**
它声明了一次“获取用户列表”的查询。组件并不是自己去手搓整个请求生命周期，而是告诉 TanStack Query：
“我要一份 key 为 `['users']` 的数据，这份数据通过 `fetchUsers` 获取。”

**关键逻辑是什么**
关键逻辑有两个：

- `queryKey: ['users']`：告诉系统，这份数据是谁
- `queryFn: fetchUsers`：告诉系统，这份数据怎么拿

也就是说，Query 的核心不是“执行一段异步代码”这么简单，而是“围绕一份可缓存、可复用的服务器数据建立读取模型”。

**为什么这样写**
因为 TanStack Query 想让“读什么数据”和“怎么管理这份数据”绑定在一起。
只要你明确了数据身份和获取方式，后续的缓存、复用、重新获取，才有统一管理的基础。

**运行结果或预期现象**
组件首次渲染时会进入加载态；请求成功后显示用户列表；请求失败则显示错误信息。

**初学者容易犯什么错**

- 把 `queryFn` 写成 `fetchUsers()`，导致组件渲染时就直接执行
- 觉得 Query 只是“一个带状态的请求 Hook”，没有意识到它背后还连着缓存
- `queryKey` 写得太随意，后面一复杂就分不清数据身份

这里你先记住一句特别重要的话：

**Query 关注的是“读”，不是“改”。**

只要你的动作本质上是在“拿数据来看”，它大概率就属于 Query。

------

### Mutation：负责“改数据”

和 Query 对应的另一个核心角色，就是 **Mutation**。

如果说 Query 管的是“读”，那 Mutation 管的就是“写”：

- 新增一条数据
- 修改一条数据
- 删除一条数据
- 提交表单
- 点赞、收藏、取消关注

这些动作的共同点是：
**它们会让服务端的数据发生变化。**

最常见的形式就是 `useMutation`：

```tsx
import { useMutation } from '@tanstack/react-query'

type CreateUserInput = {
  name: string
}

async function createUser(input: CreateUserInput) {
  const res = await fetch('/api/users', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify(input),
  })

  if (!res.ok) {
    throw new Error('创建用户失败')
  }

  return res.json()
}

export default function CreateUserButton() {
  const mutation = useMutation({
    mutationFn: createUser,
  })

  return (
    <button
      onClick={() => mutation.mutate({ name: 'Alice' })}
      disabled={mutation.isPending}
    >
      {mutation.isPending ? '提交中...' : '创建用户'}
    </button>
  )
}
```

TanStack Query 的 Mutation 以 `mutationFn` 为核心，用来执行会改变服务端数据的异步任务；在 v5 的对象写法中，这也是标准用法。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/migrating-to-v5?utm_source=chatgpt.com))

**这段代码在做什么**
点击按钮时，会触发一次“创建用户”的写操作，请求成功后返回新建用户的数据。

**关键逻辑是什么**
这里的关键不是“发了一个 POST 请求”，而是：

- 这是一次会修改服务端状态的操作
- 所以它不属于 Query，而属于 Mutation
- 它的生命周期和读取数据不一样

**为什么这样写**
因为“读”和“写”天然是两类不同的动作。

读取数据时，通常要考虑：

- 缓存
- 复用
- 新鲜度
- 后台刷新

而写数据时，通常要考虑：

- 提交中状态
- 成功或失败反馈
- 写完后哪些旧查询需要同步

这两类问题虽然相关，但关注点不同，所以 TanStack Query 把它们拆成 Query 和 Mutation 两条主线。

**运行结果或预期现象**
点击按钮后，按钮会进入提交中；请求完成后恢复正常。如果请求失败，可以进一步显示错误信息；如果成功，后续还可以刷新相关列表。

**初学者容易犯什么错**

- 把新增、删除也写进 `useQuery`
- 以为 Mutation 成功后，所有相关页面都会自动同步
- 只关注“提交成功没”，忽略“提交后列表怎么更新”

这里也先提前埋一个伏笔：
**Mutation 只负责“改”，但不自动替你决定“哪些旧数据要更新”。**
后面讲缓存失效时，这一点会非常关键。

------

### QueryClient：缓存与调度中心

如果说 Query 和 Mutation 是你每天直接接触的“动作”，那 **QueryClient** 更像背后的总控中心。

它负责统一管理：

- 查询缓存
- 变更后的联动
- 失效与重新获取
- 默认配置
- 查询数据的读写

官方文档里，`QueryClient` 就是整个客户端实例的核心对象，它可以获取、预取、设置、失效、重取查询数据。([TanStack](https://tanstack.com/query/latest/docs/reference/QueryClient?utm_source=chatgpt.com))

你通常会在应用入口创建它：

```tsx
import React from 'react'
import ReactDOM from 'react-dom/client'
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'
import App from './App'

const queryClient = new QueryClient()

ReactDOM.createRoot(document.getElementById('root')!).render(
  <QueryClientProvider client={queryClient}>
    <App />
  </QueryClientProvider>
)
```

然后在组件里通过 `useQueryClient()` 访问它：

```tsx
import { useMutation, useQueryClient } from '@tanstack/react-query'

async function deleteUser(id: number) {
  const res = await fetch(`/api/users/${id}`, {
    method: 'DELETE',
  })

  if (!res.ok) {
    throw new Error('删除用户失败')
  }

  return true
}

export default function DeleteUserButton({ id }: { id: number }) {
  const queryClient = useQueryClient()

  const mutation = useMutation({
    mutationFn: deleteUser,
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['users'] })
    },
  })

  return (
    <button onClick={() => mutation.mutate(id)}>
      删除用户
    </button>
  )
}
```

**这段代码在做什么**
应用启动时创建了一个 `QueryClient`，并通过 `QueryClientProvider` 注入到整棵 React 组件树中。
在删除用户成功后，组件再通过 `queryClient.invalidateQueries({ queryKey: ['users'] })` 告诉系统：用户列表这份缓存可能旧了，请按规则重新同步。

**关键逻辑是什么**
关键逻辑不是“我拿到了一个全局对象”，而是：

- `QueryClient` 统一管理整个应用的查询世界
- 它知道有哪些查询、各自的 key 是什么、缓存状态如何
- 它可以对查询进行全局层面的操作

**为什么这样写**
因为如果没有一个中心对象，缓存就会散掉。
每个组件各管各的，就很难实现：

- 数据共享
- 精准失效
- 全局配置
- 统一调度

所以你可以把 QueryClient 理解成：
**TanStack Query 在当前应用中的“服务器状态操作台”。**

**运行结果或预期现象**
当删除成功后，key 为 `['users']` 的查询会被标记为需要更新；相关界面会在合适时机重新拿到新的列表数据。

**初学者容易犯什么错**

- 每次组件渲染都新建一个 `QueryClient`
- 没有用 `QueryClientProvider` 包裹应用
- 不知道什么时候该用 Hook，什么时候该用 `queryClient`
- 误以为 `invalidateQueries` 是“删除缓存”，其实它更像“标记旧了，应该重新同步”

后面你会发现，很多高级能力其实都绕不开 QueryClient。
比如：

- 手动更新缓存
- 预取数据
- 批量失效
- 获取已有缓存

所以它虽然不是最早要精通的概念，但一定要先知道它的角色。

------

### QueryKey：数据的身份标识

现在轮到最容易“看起来简单，实际上很关键”的概念：**QueryKey**。

你可以把它理解成：

**一份查询数据的名字，但它不是随便起的名字，而是这份数据在缓存中的身份标识。**

比如：

```tsx
['users']
['user', 1]
['products', { category: 'book', page: 2 }]
```

在官方文档里，Query Key 顶层必须是数组；它可以很简单，也可以由字符串、数字、对象等可序列化内容组成，只要它能唯一描述这份查询数据即可。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/query-keys?utm_source=chatgpt.com))

来看几个例子：

```tsx
useQuery({
  queryKey: ['users'],
  queryFn: fetchUsers,
})

useQuery({
  queryKey: ['user', userId],
  queryFn: () => fetchUserById(userId),
})

useQuery({
  queryKey: ['products', { category, page }],
  queryFn: () => fetchProducts({ category, page }),
})
```

**这段代码在做什么**
它们分别描述了三种不同的数据身份：

- `['users']`：用户列表
- `['user', userId]`：某个具体用户
- `['products', { category, page }]`：某个筛选条件下的商品列表

**关键逻辑是什么**
关键逻辑是：

> 不是“发了什么请求”决定缓存是谁，
> 而是“你给这份数据起了什么 QueryKey”决定缓存是谁。

TanStack Query 正是根据 QueryKey 来管理查询缓存的。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/query-keys?utm_source=chatgpt.com))

**为什么这样写**
因为同一个接口，在不同参数下，返回的可能不是同一份数据。

比如：

- `/api/products?page=1`
- `/api/products?page=2`

虽然接口路径看起来都像商品列表，但它们代表的是不同的数据集合，所以 QueryKey 也必须不同。

如果 key 不区分参数，就会出现缓存串数据的问题。

**运行结果或预期现象**
当 `userId`、`category`、`page` 这些条件变化时，TanStack Query 会把它们识别成不同的查询身份，从而分别缓存和管理。

**初学者容易犯什么错**

- 把 QueryKey 当备注名，随便写成 `'data'`、`'list'`
- 查询函数依赖了某个参数，却没把这个参数放进 QueryKey
- 直接在 key 里塞不稳定对象，导致缓存行为混乱
- 不理解“列表”和“详情”应当是不同 key

这里有一条非常重要的经验，建议你现在就记住：

**只要 `queryFn` 依赖了某个会变化的值，这个值通常就应该进入 QueryKey。**
官方文档也明确建议：如果查询函数依赖某个变量，就应把它放进 QueryKey，这样缓存和重取行为才会和数据身份保持一致。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/query-keys?utm_source=chatgpt.com))

------

### 四个角色是怎么配合起来的

前面四个概念分开看了，现在把它们串起来。

看一个稍微完整一点的例子：

```tsx
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query'

type Todo = {
  id: number
  title: string
}

async function fetchTodos(): Promise<Todo[]> {
  const res = await fetch('/api/todos')
  if (!res.ok) {
    throw new Error('获取待办失败')
  }
  return res.json()
}

async function addTodo(input: { title: string }) {
  const res = await fetch('/api/todos', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify(input),
  })

  if (!res.ok) {
    throw new Error('新增待办失败')
  }

  return res.json()
}

export default function TodoPage() {
  const queryClient = useQueryClient()

  const { data, isPending, error } = useQuery({
    queryKey: ['todos'],
    queryFn: fetchTodos,
  })

  const addTodoMutation = useMutation({
    mutationFn: addTodo,
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['todos'] })
    },
  })

  if (isPending) return <div>加载中...</div>
  if (error instanceof Error) return <div>出错了：{error.message}</div>

  return (
    <div>
      <button
        onClick={() => addTodoMutation.mutate({ title: '学习 TanStack Query' })}
      >
        新增待办
      </button>

      <ul>
        {data?.map(todo => (
          <li key={todo.id}>{todo.title}</li>
        ))}
      </ul>
    </div>
  )
}
```

**这段代码在做什么**
这个页面同时做了两件事：

- 用 Query 读取待办列表
- 用 Mutation 新增待办项

新增成功后，再通过 QueryClient 让 `['todos']` 这份查询失效并重新同步。

**四个角色各自负责什么**

- **Query**：读取 `['todos']` 对应的待办列表
- **Mutation**：提交新增待办请求
- **QueryKey**：标识“待办列表”这份数据
- **QueryClient**：在新增成功后，通知这份数据需要更新

**为什么这样设计**
因为这套分工非常清晰：

- 读的逻辑归读
- 改的逻辑归改
- 数据身份单独表达
- 缓存调度统一处理

这样一来，项目一复杂，你也不会把“拿数据”“改数据”“同步数据”全都揉在一个 `useEffect` 或一个点击事件里。

**运行结果或预期现象**
页面会先显示待办列表。点击“新增待办”后，新增请求成功，列表会按新的服务器状态刷新。

**初学者容易犯什么错**

- 新增成功后忘记同步列表
- 把 `['todos']` 写成和实际列表不一致的 key
- 不理解为什么“新增”是 Mutation、“列表”是 Query
- 过早尝试手改缓存，反而把流程写复杂

你现在可以把这套协作关系先记成一句话：

> Query 用来读，Mutation 用来改，QueryKey 用来标识数据，QueryClient 用来统一管理这些数据的缓存与同步。

后面几章其实都只是围绕这句话不断展开。

------

### 本章小结

这一章我们把 TanStack Query 最核心的四个角色先搭起来了：

- **Query**：读取服务器数据
- **Mutation**：修改服务器数据
- **QueryClient**：缓存与调度中心
- **QueryKey**：查询数据的身份标识

到这里，你不一定已经会写复杂业务，但你至少应该已经能回答这些问题：

- 为什么“读”和“写”要分开
- 为什么 QueryKey 不能乱写
- 为什么 QueryClient 是一个中心对象
- 为什么一次新增成功后，旧列表不一定会自动变对

下一章我们就不再停留在名词层面，而是正式开始搭第一个可运行示例，把 `QueryClientProvider`、`useQuery` 和基本页面渲染真正接起来。

## 第 4 章：第一个可运行示例：把 TanStack Query 接进 React 项目

上一章我们已经把四个核心角色先认识了：

- Query：读数据
- Mutation：改数据
- QueryClient：缓存与调度中心
- QueryKey：数据身份标识

这一章开始真正动手。目标很明确：**不再停留在概念层面，而是亲手把 TanStack Query 接进一个 React 项目，让第一个查询真正跑起来。**

这一章不会一下子把所有能力都讲完。我们只做三件事：

- 把环境接好
- 写出第一个 `useQuery`
- 看懂最基础的加载、错误、成功三种状态

先把最重要的一句话放前面：

**TanStack Query 不是“导入 `useQuery` 就直接能用”的。**
它需要先有一个 `QueryClient`，再通过 `QueryClientProvider` 挂到 React 组件树上。这样后面的查询才能共享缓存和配置。

------

### 先准备一个最小项目结构

为了让例子尽量清晰，这一章假设你已经有一个 React 项目。
不管你是用 Vite、Create React App，还是别的脚手架，核心思路都一样。

我们先假设项目结构大致如下：

```text
src/
  main.tsx
  App.tsx
```

如果你的项目还没有安装 TanStack Query，先安装它：

```bash
npm install @tanstack/react-query
```

如果你想在开发时更方便地观察缓存和查询状态，还可以装 Devtools：

```bash
npm install @tanstack/react-query-devtools
```

这里先别被 “Devtools” 这个名字吓到。
你可以把它理解成：**TanStack Query 自带的调试面板**。
它不是必须的，但对初学者非常有帮助，因为很多“看不见的缓存行为”都能在里面看到。

**这一步在做什么**
第一条命令安装核心库，第二条命令安装调试工具。

**关键逻辑是什么**
核心库负责真正的查询与缓存管理，Devtools 只是辅助观察，不参与业务逻辑。

**为什么这样写**
因为我们希望先把“能跑起来”和“能看懂它在跑什么”同时准备好。初学者学这类工具，最大的困难不是写代码，而是很多内部状态看不见。

**运行结果或预期现象**
安装完成后，项目里就可以导入 `QueryClient`、`QueryClientProvider`、`useQuery` 等 API 了。

**初学者容易犯什么错**

- 只安装了调试工具，忘了安装核心库
- 包名写错
- 安装成功后没有重启开发服务器，导致编辑器或运行环境没及时识别

------

### 第一步：创建 QueryClient，并把它挂到应用根部

这一节是最关键的接线步骤。

先看 `main.tsx`：

```tsx
import React from 'react'
import ReactDOM from 'react-dom/client'
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'
import App from './App'

const queryClient = new QueryClient()

ReactDOM.createRoot(document.getElementById('root')!).render(
  <React.StrictMode>
    <QueryClientProvider client={queryClient}>
      <App />
    </QueryClientProvider>
  </React.StrictMode>
)
```

**这段代码在做什么**
它做了两件事：

第一，创建了一个 `QueryClient` 实例。
第二，用 `QueryClientProvider` 把这个实例提供给整个 React 应用。

这样一来，后面无论哪个组件里调用 `useQuery`，都能接入同一个查询系统、同一套缓存和同一个调度中心。

**关键逻辑是什么**
关键逻辑是这句：

```tsx
const queryClient = new QueryClient()
```

它创建的是整个应用的查询客户端。你可以把它理解成“这套服务器状态管理系统的总入口”。

而这句：

```tsx
<QueryClientProvider client={queryClient}>
  <App />
</QueryClientProvider>
```

表示把这个总入口注入给整棵组件树。

**为什么这样写**
因为 TanStack Query 不是某个单独组件内部的工具，它要解决的是：

- 多组件共享数据
- 统一缓存
- 统一查询行为
- 统一失效与重新获取

如果没有一个挂在应用根部的客户端对象，后面这些能力都没法成立。

**运行结果或预期现象**
这段代码本身不会在页面上显示任何变化，但它是后面所有查询能够正常工作的前提。

**初学者容易犯什么错**

- 忘了用 `QueryClientProvider` 包裹 `App`
- 在组件内部创建 `new QueryClient()`，导致每次渲染都重新创建客户端
- 以为每个页面都要单独创建一个 `QueryClient`

这里有一个经验非常重要：

**通常一个前端应用只需要一个长期存在的 `QueryClient`。**
不要把它写到页面组件里，也不要因为切换页面就重新 new 一个。

------

### 第二步：写一个最简单的查询函数

接下来我们要写第一个真实查询。

为了让例子更贴近真实项目，我们先写一个查询函数，再交给 `useQuery` 使用。

先看 `App.tsx`：

```tsx
import { useQuery } from '@tanstack/react-query'

type Todo = {
  id: number
  title: string
  completed: boolean
}

async function fetchTodos(): Promise<Todo[]> {
  const res = await fetch('https://jsonplaceholder.typicode.com/todos?_limit=5')

  if (!res.ok) {
    throw new Error('获取待办列表失败')
  }

  return res.json()
}

export default function App() {
  return <div>准备开始查询...</div>
}
```

这一步还没有真正发起查询，我们先只把查询函数准备好。

**这段代码在做什么**
它定义了一个 `fetchTodos` 函数，用于请求待办列表数据。如果请求失败，就抛出错误；如果成功，就返回解析后的 JSON 数据。

**关键逻辑是什么**
关键逻辑是：**查询函数要返回一个 Promise，并且失败时要抛出错误。**

也就是说，TanStack Query 不是自己凭空知道成功还是失败，而是依赖你提供的这个异步函数来告诉它结果。

**为什么这样写**
因为 TanStack Query 负责“管理异步结果”，但真正的请求细节还是由你自己决定。你可以用 `fetch`，也可以用 `axios`，只要最后能给出一个返回 Promise 的函数即可。

**运行结果或预期现象**
现在页面仍然只会显示“准备开始查询...”，因为我们还没有把 `fetchTodos` 接到 `useQuery` 上。

**初学者容易犯什么错**

- 直接在组件渲染阶段调用 `fetchTodos()`，而不是交给 `useQuery`
- 请求失败时没有抛错，导致错误态无法正确进入
- 忘记 `return res.json()`，最后 `data` 拿到的是 `undefined`

这里先记一个小原则：

**查询函数最好只做“拿数据并返回数据”这件事。**
不要一开始就在里面塞太多 UI 逻辑，比如弹窗提示、页面跳转、手动改状态。这样后面会更清晰。

------

### 第三步：把查询函数接到 useQuery 上

现在正式进入这一章最核心的部分：第一个 `useQuery`。

把 `App.tsx` 改成这样：

```tsx
import { useQuery } from '@tanstack/react-query'

type Todo = {
  id: number
  title: string
  completed: boolean
}

async function fetchTodos(): Promise<Todo[]> {
  const res = await fetch('https://jsonplaceholder.typicode.com/todos?_limit=5')

  if (!res.ok) {
    throw new Error('获取待办列表失败')
  }

  return res.json()
}

export default function App() {
  const { data, isPending, error } = useQuery({
    queryKey: ['todos'],
    queryFn: fetchTodos,
  })

  if (isPending) {
    return <div>加载中...</div>
  }

  if (error instanceof Error) {
    return <div>请求失败：{error.message}</div>
  }

  return (
    <div>
      <h1>待办列表</h1>
      <ul>
        {data?.map(todo => (
          <li key={todo.id}>
            {todo.title} - {todo.completed ? '已完成' : '未完成'}
          </li>
        ))}
      </ul>
    </div>
  )
}
```

现在，这个例子就真正接起来了。

**这段代码在做什么**
组件渲染时，`useQuery` 会根据：

- `queryKey: ['todos']`
- `queryFn: fetchTodos`

去发起一次“查询待办列表”的操作。

在这个过程中，TanStack Query 会自动管理查询状态，并把结果暴露给组件：

- `isPending`：当前是否还在等待首次结果
- `error`：请求是否出错
- `data`：成功拿到的数据

**关键逻辑是什么**
这一段最关键的，不是 `if (isPending)` 这些分支，而是这句：

```tsx
const { data, isPending, error } = useQuery({
  queryKey: ['todos'],
  queryFn: fetchTodos,
})
```

这是一种声明式写法。它表达的不是：

> “现在立刻执行这段请求流程。”

而是：

> “这个组件需要一份 key 为 `['todos']` 的数据，这份数据通过 `fetchTodos` 获取。”

然后 TanStack Query 会负责：

- 什么时候执行
- 如何跟踪状态
- 如何缓存结果
- 后续是否复用

**为什么这样写**
因为如果仍然用 `useEffect + useState`，你就要自己管理：

- `loading`
- `error`
- `data`
- 副作用执行时机
- 多组件复用问题

而现在这些通用工作被收进了 `useQuery` 的查询模型中。

**运行结果或预期现象**
页面初次进入时，会先看到“加载中...”。
请求成功后，会显示 5 条待办列表。
如果请求失败，则显示“请求失败：xxx”。

**初学者容易犯什么错**

- 把 `queryFn` 写成 `fetchTodos()`，导致函数在渲染时立即执行
- `queryKey` 写成普通字符串，而不是数组
- 看到 `data?.map(...)` 就困惑为什么要加可选链，实际上是因为首次成功前 `data` 还没准备好
- 把 UI 渲染逻辑和请求逻辑混得太深，导致组件难读

这一步完成后，你已经拥有了第一段真正可用的 TanStack Query 代码。

------

### 对比一下：它和 useEffect + useState 到底少了什么，换来了什么

很多初学者到这里会有一个感觉：

“好像代码也没有少到特别夸张，为什么说它更适合真实项目？”

这是一个很好的问题。

先看传统写法通常要自己管什么：

```tsx
const [data, setData] = useState([])
const [loading, setLoading] = useState(true)
const [error, setError] = useState('')

useEffect(() => {
  async function run() {
    try {
      setLoading(true)
      setError('')
      const res = await fetch(...)
      const data = await res.json()
      setData(data)
    } catch (err) {
      setError(...)
    } finally {
      setLoading(false)
    }
  }

  run()
}, [])
```

再看 `useQuery` 的思路：

```tsx
const { data, isPending, error } = useQuery({
  queryKey: ['todos'],
  queryFn: fetchTodos,
})
```

表面上看只是把一些状态和流程收起来了，但本质差异更深：

**传统写法更像是在描述“请求过程”**
你要自己一步一步告诉代码：

- 开始请求
- 进入加载态
- 成功存数据
- 失败存错误
- 最后结束加载

**useQuery 更像是在声明“我要这份数据”**
至于这份数据当前有没有、是否在加载、是否失败、有没有缓存，系统统一帮你管理。

这两种思维方式的区别，在简单页面里不一定特别明显。
但项目一复杂，后者会明显更稳、更统一。

------

### 页面里最基础的三种状态应该怎么写

刚接触 TanStack Query 时，最常写的页面分支就是这三种：

- 加载中
- 出错
- 成功显示数据

这不是“初级写法”，而是非常正常、非常常用的基本写法。

我们把刚才的例子稍微整理一下：

```tsx
import { useQuery } from '@tanstack/react-query'

type Todo = {
  id: number
  title: string
  completed: boolean
}

async function fetchTodos(): Promise<Todo[]> {
  const res = await fetch('https://jsonplaceholder.typicode.com/todos?_limit=5')

  if (!res.ok) {
    throw new Error('获取待办列表失败')
  }

  return res.json()
}

export default function App() {
  const query = useQuery({
    queryKey: ['todos'],
    queryFn: fetchTodos,
  })

  if (query.isPending) {
    return <div>页面正在加载数据...</div>
  }

  if (query.error instanceof Error) {
    return <div>页面加载失败：{query.error.message}</div>
  }

  return (
    <div>
      <h1>待办列表</h1>
      <ul>
        {query.data.map(todo => (
          <li key={todo.id}>
            {todo.title}
          </li>
        ))}
      </ul>
    </div>
  )
}
```

**这段代码在做什么**
它和上一段逻辑一样，只是把返回结果统一放进了 `query` 变量里，让代码更集中一些。

**关键逻辑是什么**
这个结构很好地体现了查询页面最常见的阅读顺序：

- 先看是不是还在等结果
- 再看是不是出错
- 最后再渲染成功状态

**为什么这样写**
因为初学阶段，最重要的不是写得花，而是写得清楚。
这种写法虽然朴素，但特别适合建立正确习惯：先处理状态分支，再处理成功数据。

**运行结果或预期现象**
首次进入页面时显示“页面正在加载数据...”，成功后渲染待办标题列表，失败时显示错误信息。

**初学者容易犯什么错**

- 在 `isPending` 时就直接访问 `query.data.map`
- 错误对象没判断类型就直接取 `message`
- 明明页面已经有三种状态，却还额外维护一套本地 `loading`、`error` 状态，造成重复

你可以先把这类写法当成“最稳的基本盘”。
后面随着场景变复杂，我们再逐步讲更细的状态差异。

------

### 为什么 queryKey 要从第一个例子就认真写

虽然这一章只是入门，但 `queryKey` 不能因为“现在例子简单”就随手写。

比如我们这里写的是：

```tsx
queryKey: ['todos']
```

这表示：
**当前查询拿到的是“待办列表”这份数据。**

如果以后你的页面开始支持条件筛选，比如：

- 只看已完成
- 只看未完成
- 按关键词搜索

那么 key 就不能继续只写 `['todos']`，否则不同条件下的数据会被当成同一份缓存。

例如未来可能会变成：

```tsx
queryKey: ['todos', { completed: true }]
```

或者：

```tsx
queryKey: ['todos', { keyword }]
```

这一章你还不需要完全掌握 key 设计，但至少要先建立一个意识：

**QueryKey 不是标签名，而是缓存身份。**

一开始就认真对待它，后面会省很多事。

------

### 把 Devtools 打开，你会第一次看见“查询系统在工作”

如果你前面已经安装了 Devtools，现在可以把它加进来。

先改 `main.tsx`：

```tsx
import React from 'react'
import ReactDOM from 'react-dom/client'
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'
import { ReactQueryDevtools } from '@tanstack/react-query-devtools'
import App from './App'

const queryClient = new QueryClient()

ReactDOM.createRoot(document.getElementById('root')!).render(
  <React.StrictMode>
    <QueryClientProvider client={queryClient}>
      <App />
      <ReactQueryDevtools initialIsOpen={false} />
    </QueryClientProvider>
  </React.StrictMode>
)
```

页面右下角通常会出现一个可展开的调试入口。

**这段代码在做什么**
它把 TanStack Query 的开发调试面板挂进了当前应用。你可以在里面看到：

- 当前有哪些 query
- 它们的 key 是什么
- 当前状态是 pending、success 还是 error
- 缓存里现在有没有数据

**关键逻辑是什么**
Devtools 不会改变你的业务逻辑，它只是把“原本隐藏在内部的查询状态”可视化了。

**为什么这样写**
因为初学者最难理解的往往不是 `useQuery` 这一行代码，而是：

- 它什么时候请求了
- 为什么数据明明还在却又发了一次请求
- 为什么这个 key 和那个 key 被当成不同查询

有了 Devtools，这些现象就更容易观察。

**运行结果或预期现象**
你会在调试面板里看到一个 key 为 `['todos']` 的查询。请求成功后，它的状态会变成成功，并显示缓存数据概况。

**初学者容易犯什么错**

- 把 Devtools 当成“必须在生产环境里保留”的功能
- 看到面板里状态变化就慌，其实这正是它工作的过程
- 没装 `@tanstack/react-query-devtools` 却直接导入组件

这类工具对学习阶段尤其有价值。
你还没完全理解缓存之前，先学会“观察它”，进步会更快。

------

### 一个常见错误示例：为什么我明明写了 useQuery，却还是报错

这一节专门看一个很常见的错误。

错误写法：

```tsx
import { useQuery } from '@tanstack/react-query'

async function fetchTodos() {
  const res = await fetch('/api/todos')
  return res.json()
}

export default function App() {
  const query = useQuery({
    queryKey: ['todos'],
    queryFn: fetchTodos,
  })

  return <div>{query.data.length}</div>
}
```

这段代码的问题在于：
它没有处理“首次加载时 `data` 还不存在”的情况。

更稳妥的写法是：

```tsx
import { useQuery } from '@tanstack/react-query'

async function fetchTodos() {
  const res = await fetch('/api/todos')
  if (!res.ok) {
    throw new Error('获取待办失败')
  }
  return res.json()
}

export default function App() {
  const query = useQuery({
    queryKey: ['todos'],
    queryFn: fetchTodos,
  })

  if (query.isPending) {
    return <div>加载中...</div>
  }

  if (query.error instanceof Error) {
    return <div>出错了：{query.error.message}</div>
  }

  return <div>待办数量：{query.data.length}</div>
}
```

**错误示例在做什么**
它直接假设 `query.data` 一定存在，但实际在首次加载完成前，这个假设并不成立。

**关键逻辑是什么**
查询不是同步拿到结果的。
在异步结果真正回来之前，组件会先经历一个“等待结果”的阶段。

**为什么正确写法更合理**
因为它先明确处理了“等待中”和“失败”这两个状态，再去使用成功数据。这样组件行为更可靠，也更符合查询的真实生命周期。

**运行结果或预期现象**
正确写法会在加载时显示加载文案，成功后显示待办数量，失败则显示错误信息。

**初学者容易犯什么错**

- 以为 `useQuery` 和本地同步变量一样，一上来就能直接读到最终值
- 为了图省事，满屏都写可选链，但没有真正处理加载和错误状态
- 只想把页面“跑通”，忽略状态完整性，后面一复杂就开始出错

------

### 本章小结

这一章我们已经把 TanStack Query 真正接进了 React 项目，并完成了第一个可运行示例。

你现在应该已经掌握了这几件事：

- 要先创建 `QueryClient`
- 要用 `QueryClientProvider` 把它挂到应用根部
- `useQuery` 通过 `queryKey` 和 `queryFn` 声明一份查询
- 页面至少要先处理加载、错误、成功三种基本状态
- Devtools 可以帮助你观察查询和缓存的真实运行状态

到这里，你已经不只是“知道 Query 是什么”，而是已经把第一条查询链路真正跑通了。

但还有一个非常关键的问题，我们还没展开：

**`useQuery` 返回的这些字段，到底各自代表什么？什么时候该用哪个？参数化查询又该怎么写？**

下一章我们就专门把 `useQuery` 讲透，从“能跑”进入“会用”。

## 第 5 章：学会 useQuery：从“能用”到“会用”

上一章我们已经把第一个查询跑起来了。现在的问题不再是“能不能用”，而是：**`useQuery` 到底该怎么写，才算真正写对了？**

这一章会把初学者最容易混淆的几个点讲透：

- `queryKey` 和 `queryFn` 分别负责什么
- 查询参数应该怎么进入缓存体系
- `enabled` 到底什么时候该用
- `isPending` 和 `isFetching` 看起来都像“在加载”，但它们其实不是一回事
- 为什么很多看似能跑的写法，后面会埋坑

TanStack Query 的官方 `useQuery` 参考明确把 `queryKey`、`queryFn`、`enabled` 等列为核心选项；同时返回值里也明确区分了 `isPending`、`isFetching`、`isLoading`、`isRefetching` 等状态，这说明“会写一个查询”和“理解查询状态”本来就是一体的。([TanStack](https://tanstack.com/query/latest/docs/framework/react/reference/useQuery))

### 先把 useQuery 看成一个“声明查询”的入口

先看一段最小而标准的写法：

```tsx
import { useQuery } from '@tanstack/react-query'

type User = {
  id: number
  name: string
  email: string
}

async function fetchUsers(): Promise<User[]> {
  const res = await fetch('/api/users')

  if (!res.ok) {
    throw new Error('获取用户列表失败')
  }

  return res.json()
}

export default function UserList() {
  const query = useQuery({
    queryKey: ['users'],
    queryFn: fetchUsers,
  })

  if (query.isPending) {
    return <div>加载中...</div>
  }

  if (query.error instanceof Error) {
    return <div>请求失败：{query.error.message}</div>
  }

  return (
    <ul>
      {query.data.map(user => (
        <li key={user.id}>
          {user.name} - {user.email}
        </li>
      ))}
    </ul>
  )
}
```

**这段代码在做什么**
它声明了一份“用户列表”查询。这份查询的身份是 `['users']`，获取方式是 `fetchUsers`。组件自己不再手写 `useEffect + useState` 流程，而是把“我要什么数据”交给 `useQuery` 描述。

**关键逻辑是什么**
核心只有两个：

- `queryKey`：这份数据是谁
- `queryFn`：这份数据怎么拿

这两个东西一旦明确，TanStack Query 才能继续处理缓存、复用、重新获取这些后续工作。官方文档也把 `queryKey` 视为必填项，并说明它会被稳定地哈希处理，用来标识查询；`queryFn` 则是获取数据的函数。([TanStack](https://tanstack.com/query/latest/docs/framework/react/reference/useQuery))

**为什么这样写**
因为 `useQuery` 的本质不是“执行一次请求”，而是“声明一份查询”。你不是在描述过程，而是在描述一份服务器状态。

**运行结果或预期现象**
首次进入组件时会先显示“加载中...”；成功后显示用户列表；失败则显示错误信息。

**初学者容易犯什么错**

- 把 `queryFn` 写成 `fetchUsers()`，导致渲染时直接执行
- 把 `queryKey` 随便写成 `'data'`、`'list'`
- 在还没处理等待状态前就直接访问 `query.data.map(...)`

------

### `queryKey` 不是备注名，而是缓存身份

这一章最重要的概念，可能不是 `useQuery` 本身，而是 `queryKey`。

官方文档明确说明：Query Key 顶层必须是数组；它可以简单到只有一个字符串，也可以包含多个字符串和嵌套对象。只要它能唯一描述这份查询数据，并且可以被序列化，就可以用。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/query-keys))

来看三个例子：

```tsx
useQuery({
  queryKey: ['users'],
  queryFn: fetchUsers,
})

useQuery({
  queryKey: ['user', userId],
  queryFn: () => fetchUserById(userId),
})

useQuery({
  queryKey: ['products', { category, page }],
  queryFn: () => fetchProducts({ category, page }),
})
```

这三份查询虽然都叫“查数据”，但它们根本不是同一份缓存：

- `['users']`：用户列表
- `['user', userId]`：某个具体用户
- `['products', { category, page }]`：某个筛选条件下的商品列表

**这段代码在做什么**
它用不同的 key 去标识不同的数据身份。TanStack Query 后续判断“是不是同一份查询”、能不能复用缓存，核心依据就是 key。

**关键逻辑是什么**
**不是接口路径决定缓存身份，而是 `queryKey` 决定缓存身份。**

例如：

- 第 1 页商品列表
- 第 2 页商品列表

哪怕都来自同一个接口路径，它们也不是同一份数据，所以 key 不能写成一样。

**为什么这样写**
因为服务器数据很多时候是“同类接口 + 不同参数”的组合。只有把参数也带进数据身份里，缓存系统才能可靠工作。

**运行结果或预期现象**
当 `userId`、`category`、`page` 变化时，TanStack Query 会把它们识别为不同查询，并分别维护。

**初学者容易犯什么错**

- 把所有列表都叫 `['list']`
- 查询函数用了 `page`，但 key 里没带 `page`
- 列表和详情用了同一个 key，导致缓存串数据

------

### 只要查询函数依赖某个变量，这个变量通常就该进 `queryKey`

这是一个特别重要、而且最好尽早养成的习惯。

官方 Query Keys 指南直接写得很清楚：**如果你的查询函数依赖某个会变化的变量，就应该把它包含进 Query Key。**([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/query-keys))

来看一个详情页例子：

```tsx
import { useQuery } from '@tanstack/react-query'

type User = {
  id: number
  name: string
  email: string
}

async function fetchUserById(userId: number): Promise<User> {
  const res = await fetch(`/api/users/${userId}`)

  if (!res.ok) {
    throw new Error('获取用户详情失败')
  }

  return res.json()
}

export default function UserDetail({ userId }: { userId: number }) {
  const query = useQuery({
    queryKey: ['user', userId],
    queryFn: () => fetchUserById(userId),
  })

  if (query.isPending) {
    return <div>详情加载中...</div>
  }

  if (query.error instanceof Error) {
    return <div>详情加载失败：{query.error.message}</div>
  }

  return (
    <div>
      <h2>{query.data.name}</h2>
      <p>{query.data.email}</p>
    </div>
  )
}
```

**这段代码在做什么**
它根据传入的 `userId` 查询对应用户详情，并把 `userId` 同时放进了 `queryKey` 和 `queryFn`。

**关键逻辑是什么**
这里的 `userId` 不只是请求参数，它也是“这份数据身份的一部分”。

如果不把 `userId` 放进 `queryKey`，那么：

- 用户 1 的详情
- 用户 2 的详情

在缓存系统眼里，可能会被误认为是同一份数据。

**为什么这样写**
因为 Query Key 的职责，本来就是完整描述“我要的是哪一份数据”。

**运行结果或预期现象**
当 `userId` 变化时，组件会切换到新的查询身份，并拿到对应用户详情。

**初学者容易犯什么错**

- `queryFn` 写成 `() => fetchUserById(userId)`，但 key 仍旧只写 `['user']`
- 误以为“参数在函数里已经传了，key 就不用管了”
- 详情页和列表页 key 设计没有层次，后面失效更新很难精确控制

------

### 参数化查询：列表、详情、筛选、本质上都是同一个模式

初学者经常把“列表查询”“详情查询”“带筛选查询”看成三套写法。其实它们本质上是一个模式：

> 用 `queryKey` 描述数据身份，
> 用 `queryFn` 根据这个身份去拿数据。

比如商品筛选页：

```tsx
import { useQuery } from '@tanstack/react-query'

type Product = {
  id: number
  name: string
  category: string
}

type ProductFilters = {
  category: string
  keyword: string
}

async function fetchProducts(filters: ProductFilters): Promise<Product[]> {
  const params = new URLSearchParams()

  if (filters.category !== 'all') {
    params.set('category', filters.category)
  }

  if (filters.keyword.trim()) {
    params.set('keyword', filters.keyword.trim())
  }

  const res = await fetch(`/api/products?${params.toString()}`)

  if (!res.ok) {
    throw new Error('获取商品失败')
  }

  return res.json()
}

export default function ProductList({
  category,
  keyword,
}: {
  category: string
  keyword: string
}) {
  const query = useQuery({
    queryKey: ['products', { category, keyword }],
    queryFn: () => fetchProducts({ category, keyword }),
  })

  if (query.isPending) {
    return <div>商品加载中...</div>
  }

  if (query.error instanceof Error) {
    return <div>商品加载失败：{query.error.message}</div>
  }

  return (
    <ul>
      {query.data.map(product => (
        <li key={product.id}>
          {product.name} - {product.category}
        </li>
      ))}
    </ul>
  )
}
```

**这段代码在做什么**
它根据分类和关键词查询商品列表，并把这两个条件都放进了查询身份里。

**关键逻辑是什么**
对于 TanStack Query 来说：

- “图书 + React”
- “玩具 + 积木”

不是同一份商品列表，所以它们不能共享同一个 key。

**为什么这样写**
这样做之后，缓存系统才能区分不同筛选条件下的结果；当筛选条件切换回来时，也更有机会复用已有缓存。

**运行结果或预期现象**
当 `category` 或 `keyword` 改变时，查询会切换到新的 key，对应加载新的数据。

**初学者容易犯什么错**

- 只改了 `queryFn` 里的参数，没改 `queryKey`
- 在 key 里放完全无关的临时变量，导致缓存粒度混乱
- 每次都重新造一个非常随意的 key 结构，项目后期很难维护

------

### `enabled`：不是“可有可无的布尔值”，而是“这份查询是否已经具备执行条件”

`enabled` 是初学者特别容易误用的一个选项。

官方文档说明：如果你不想让查询自动运行，可以用 `enabled: false`；同时它也经常用于“依赖前一个查询结果再执行下一个查询”的场景。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/disabling-queries))

最典型的场景就是：**先有用户，再查用户项目。**

```tsx
import { useQuery } from '@tanstack/react-query'

type User = {
  id: number
  name: string
}

type Project = {
  id: number
  name: string
}

async function fetchUserByEmail(email: string): Promise<User> {
  const res = await fetch(`/api/users/by-email?email=${encodeURIComponent(email)}`)
  if (!res.ok) {
    throw new Error('获取用户失败')
  }
  return res.json()
}

async function fetchProjectsByUser(userId: number): Promise<Project[]> {
  const res = await fetch(`/api/projects?userId=${userId}`)
  if (!res.ok) {
    throw new Error('获取项目失败')
  }
  return res.json()
}

export default function UserProjects({ email }: { email: string }) {
  const userQuery = useQuery({
    queryKey: ['user', email],
    queryFn: () => fetchUserByEmail(email),
  })

  const userId = userQuery.data?.id

  const projectsQuery = useQuery({
    queryKey: ['projects', userId],
    queryFn: () => fetchProjectsByUser(userId as number),
    enabled: !!userId,
  })

  if (userQuery.isPending) {
    return <div>正在查找用户...</div>
  }

  if (userQuery.error instanceof Error) {
    return <div>用户加载失败：{userQuery.error.message}</div>
  }

  if (projectsQuery.isPending) {
    return <div>正在加载项目...</div>
  }

  if (projectsQuery.error instanceof Error) {
    return <div>项目加载失败：{projectsQuery.error.message}</div>
  }

  return (
    <ul>
      {projectsQuery.data?.map(project => (
        <li key={project.id}>{project.name}</li>
      ))}
    </ul>
  )
}
```

官方 Dependent Queries 指南给出的就是这个思路：第二个查询可以通过 `enabled` 控制，在依赖值存在之前不执行；其状态会先表现为 `status: 'pending'`、`fetchStatus: 'idle'`，等条件满足后才进入真正获取。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/dependent-queries))

**这段代码在做什么**
先根据邮箱查询用户，再根据查到的 `userId` 查询该用户的项目。

**关键逻辑是什么**
第二个查询虽然已经被“声明”出来了，但在 `userId` 还不存在之前，它不应该执行。`enabled: !!userId` 就是在表达这个前置条件。

**为什么这样写**
因为这类查询不是“不需要执行”，而是“现在还不具备执行条件”。

**运行结果或预期现象**
页面会先请求用户；用户数据拿到后，项目查询才开始真正发送。

**初学者容易犯什么错**

- 依赖值还没准备好，就强行执行第二个请求
- 用一堆 `if` 把 `useQuery` 包起来，破坏 Hook 调用规则
- 把 `enabled` 理解成“控制按钮是否可点”，没有意识到它控制的是查询生命周期

------

### `isPending` 和 `isFetching` 都像在加载，但它们关注的不是同一件事

这一点必须讲透，不然后面一到“页面明明有数据却还显示加载中”就容易乱。

官方 `useQuery` 参考说明：

- `isLoading` 等同于 `isFetching && isPending`
- `isRefetching` 等同于 `isFetching && !isPending`
  这说明 `isPending` 更偏向“这份查询还没拿到初始结果”，而 `isFetching` 则表示“当前有获取动作正在发生”。([TanStack](https://tanstack.com/query/latest/docs/framework/react/reference/useQuery))

官方 Simple Example 也展示了一个很典型的写法：首次用 `isPending` 控制整页加载，后续再用 `isFetching` 显示一个轻量的 “Updating...” 提示。([TanStack](https://tanstack.com/query/latest/docs/framework/react/examples/simple))

先看一个更直观的例子：

```tsx
import { useQuery } from '@tanstack/react-query'

type Repo = {
  full_name: string
  description: string
}

async function fetchRepo(): Promise<Repo> {
  const res = await fetch('/api/repo')
  if (!res.ok) {
    throw new Error('获取仓库信息失败')
  }
  return res.json()
}

export default function RepoInfo() {
  const query = useQuery({
    queryKey: ['repo'],
    queryFn: fetchRepo,
  })

  if (query.isPending) {
    return <div>首次加载中...</div>
  }

  if (query.error instanceof Error) {
    return <div>加载失败：{query.error.message}</div>
  }

  return (
    <div>
      <h1>{query.data.full_name}</h1>
      <p>{query.data.description}</p>
      <div>{query.isFetching ? '后台更新中...' : '数据已同步'}</div>
    </div>
  )
}
```

**这段代码在做什么**
它把“首次没有数据时的等待”与“已有数据但正在后台刷新”区分开来。

**关键逻辑是什么**

- `isPending`：这份查询还没拿到第一次可用结果
- `isFetching`：当前正在获取数据，不管是第一次，还是后续刷新

所以会出现两种完全不同的体验：

- 首次加载：页面通常需要完整 loading
- 后台刷新：页面可以继续显示旧数据，只在角落提示“更新中”

**为什么这样写**
因为“没有数据”和“已有数据但正在刷新”是两种用户体验。前者通常要挡住内容，后者通常不该让整页闪白。

**运行结果或预期现象**
第一次进入时显示“首次加载中...”；成功后显示仓库信息；如果后续有重新获取，页面仍显示旧内容，只额外提示“后台更新中...”。

**初学者容易犯什么错**

- 只要 `isFetching` 为真，就整页显示 loading，导致界面频繁闪烁
- 把 `isPending` 和 `isFetching` 当成同义词
- 已经有旧数据了，却还把页面当成“空数据页”处理

你可以先记一个很好用的经验：

**`isPending` 更像“第一次还没拿到结果”，`isFetching` 更像“现在正在和服务端通信”。**

------

### 一个很常见的误区：把 `enabled: false` 当成默认搜索方案

很多新手写搜索页时，会很自然地写出这种模式：

```tsx
const query = useQuery({
  queryKey: ['products'],
  queryFn: fetchProducts,
  enabled: false,
})
```

然后点击按钮时再 `refetch()`。

这不是绝对错误，但它很容易把查询写回“命令式”思路：
我先关掉自动行为，再手动命令它执行。

官方文档也提醒了：`enabled = false` 是“禁用自动运行”的方式；如果只是因为条件尚未准备好，更常见的是把条件放进 key，并用 `enabled` 作为前置判断，而不是把整个查询长期关掉。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/disabling-queries))

更自然的搜索思路通常是：

```tsx
const query = useQuery({
  queryKey: ['products', keyword],
  queryFn: () => fetchProducts(keyword),
  enabled: !!keyword,
})
```

这样写时，查询的身份、查询条件和执行条件是一致的。

**这段代码在做什么**
当 `keyword` 有值时，查询自动按这个关键词执行；没有值时，查询暂不运行。

**关键逻辑是什么**
不是“我手动触发一次请求”，而是“当前输入条件是否已经足以描述一份有效查询”。

**为什么这样写**
因为 TanStack Query 更适合描述式的数据流：条件变了，查询身份和执行条件自然也跟着变。

**运行结果或预期现象**
输入为空时不请求；输入有效关键词后，按关键词查询，并以关键词作为缓存的一部分。

**初学者容易犯什么错**

- 一上来就把所有查询都写成 `enabled: false + refetch()`
- 查询条件变了，但 key 没变，导致缓存和展示不对应
- 误以为“能手动触发”就是“最灵活”，结果把声明式优势用没了

------

### 一个错误示例：为什么“能跑”不等于“写对”

看一个很常见的反例：

```tsx
function UserDetail({ userId }: { userId: number }) {
  const query = useQuery({
    queryKey: ['user'],
    queryFn: () => fetch(`/api/users/${userId}`).then(res => res.json()),
  })

  return <div>{query.data?.name}</div>
}
```

这段代码表面上能跑，但它有一个很大的问题：
**查询函数依赖了 `userId`，但 `queryKey` 没带上 `userId`。**

正确写法应该是：

```tsx
function UserDetail({ userId }: { userId: number }) {
  const query = useQuery({
    queryKey: ['user', userId],
    queryFn: () => fetch(`/api/users/${userId}`).then(res => res.json()),
  })

  if (query.isPending) {
    return <div>加载中...</div>
  }

  if (query.error instanceof Error) {
    return <div>加载失败：{query.error.message}</div>
  }

  return <div>{query.data.name}</div>
}
```

**错误示例在做什么**
它把不同用户详情都塞进了同一个缓存身份 `['user']` 里。

**关键逻辑是什么**
缓存系统无法仅凭 `queryFn` 内部的闭包变量，准确地区分数据身份；它真正认的是 `queryKey`。

**为什么正确写法更合理**
因为 `['user', userId]` 才完整描述了“当前要的是哪个用户”。

**运行结果或预期现象**
修正后，不同 `userId` 会被当成不同详情查询处理，缓存行为更可靠。

**初学者容易犯什么错**

- 闭包里用了变量，就误以为缓存也会自动知道
- 只顾着把请求发出去，忽略了查询身份设计
- 直到出现“切换详情页显示错人”才发现问题

------

### 本章小结

这一章的重点，不是又学了几个配置项，而是开始真正理解 `useQuery` 的思维方式了：

- `useQuery` 是在声明一份查询，不是在手搓一次请求
- `queryKey` 负责描述数据身份，不能当备注名乱写
- 只要查询函数依赖会变化的值，这个值通常就应该进入 `queryKey`
- `enabled` 适合表达“查询条件是否已经具备”
- `isPending` 和 `isFetching` 都和加载有关，但前者更偏向首次结果未到，后者更偏向当前正在获取

到了这里，你已经从“会抄一个 `useQuery` 示例”进入到“开始能设计一个查询”了。

接下来，我们就要进入 TanStack Query 最核心、也最容易让初学者一开始“会用但没懂”的部分：**缓存到底是怎么工作的。**

## 第 6 章：缓存到底是怎么工作的：新鲜、过期、失效、重取

前一章我们已经会写 `useQuery` 了，但很多初学者到这一步都会遇到同一种“会用但没懂”的感觉：

- 为什么明明有缓存，还是又发请求了？
- 为什么页面切回来会重新获取？
- 为什么数据“过期”了，却还没有被删除？
- 为什么 `invalidateQueries` 之后数据又更新了？

这一章就是把这些现象串成一条完整时间线。只要这条时间线顺了，后面学 Mutation、失效更新、乐观更新时，心里就不会乱了。

### 先把三个很容易混在一起的概念拆开

学习 TanStack Query 缓存，最重要的第一步不是记参数，而是先把三组概念分开：

**第一组：新鲜（fresh）和过期（stale）**
它回答的是：**这份缓存现在还算不算“够新”**。
新鲜，不代表永远不请求；过期，也不代表缓存已经被删。默认情况下，TanStack Query 会把缓存数据视为 stale；如果配置了 `staleTime`，那么在这段时间内它会被视为 fresh。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/important-defaults?from=reactQueryV3))

**第二组：活跃（active）和非活跃（inactive）**
它回答的是：**现在还有没有组件正在用这份查询**。
如果一份查询已经没有任何 `useQuery` 实例在观察它了，它会变成 inactive，但仍然可以继续留在缓存里，等你稍后回来再用。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/important-defaults?from=reactQueryV3))

**第三组：缓存还在，还是已经被垃圾回收**
它回答的是：**这份缓存是否还保存在内存里**。
默认情况下，inactive 的查询会在 5 分钟后被垃圾回收；在这之前，它虽然没人正在看，但依然还在缓存中。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/important-defaults?from=reactQueryV3))

先记一句很关键的话：

**过期不等于删除，没人使用也不等于立刻删除。**

很多误解，都是因为把这三层问题混在了一起。

------

### 先看一条完整时间线：一次查询的缓存生命周期

官方缓存示例给了一条很适合初学者建立直觉的时间线。我们把它翻成更容易理解的话。默认前提是：

- `staleTime = 0`
- `gcTime = 5 分钟`

这也是官方文档里讲解缓存生命周期时使用的默认前提。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/caching))

假设你写了这样一个查询：

```tsx
const query = useQuery({
  queryKey: ['todos'],
  queryFn: fetchTodos,
})
```

然后它会经历这样一条路径：

**第一步：第一次挂载，没有缓存**
因为此前从来没有出现过 `['todos']` 这份查询，所以组件会先进入一次“硬加载”，并发起网络请求。请求成功后，结果会被缓存到 `['todos']` 下面。默认 `staleTime` 是 0，所以数据一进入缓存，马上就会被视为 stale。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/caching))

**第二步：另一个地方又挂载了同样的查询**
如果第二个组件也使用 `['todos']` 这个 key，那么它会先立刻拿到缓存中的旧数据；但因为这份数据默认已经 stale，所以它仍会再触发一次新的网络请求。请求完成后，缓存更新，两个组件都会一起拿到新结果。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/caching))

**第三步：所有组件都卸载了**
这时查询不会立刻消失，而是变成 inactive。既然暂时没人用它，系统就开始为它安排垃圾回收计时。默认是 5 分钟。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/caching))

**第四步：在 5 分钟内你又回来了**
如果在 `gcTime` 到期前，又有一个组件使用了 `['todos']`，TanStack Query 会立刻把现有缓存还给你，然后在后台重新运行 `fetchTodos`。也就是说，你通常能先看到旧数据，再等它悄悄刷新。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/caching))

**第五步：5 分钟过去仍没人再用**
这时缓存才会真正被删除。下次再访问同一个查询，就会重新走一遍“首次无缓存加载”的流程。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/caching))

这条时间线里，最值得你抓住的不是细节，而是这个顺序：

> 先缓存，再判断新鲜度；
> 没人用了先保留；
> 保留一段时间后才回收。

这就是 TanStack Query 默认缓存行为的骨架。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/caching))

------

### `staleTime`：控制“多久之内这份数据算新鲜”

现在单独看第一个最核心的参数：`staleTime`。

它控制的是：**从这次数据成功进入缓存开始，多久之内把它视为 fresh。**
官方文档明确说明，设置了 `staleTime` 的查询会在这段时间内保持 fresh；而更长的 `staleTime` 会减少重新获取的频率。默认情况下，缓存数据会被认为是 stale。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/important-defaults?from=reactQueryV3))

来看一个很常见的场景：用户资料页。

```tsx
import { useQuery } from '@tanstack/react-query'

type UserProfile = {
  id: number
  name: string
  email: string
}

async function fetchUserProfile(): Promise<UserProfile> {
  const res = await fetch('/api/me')

  if (!res.ok) {
    throw new Error('获取用户资料失败')
  }

  return res.json()
}

export default function ProfilePage() {
  const query = useQuery({
    queryKey: ['me'],
    queryFn: fetchUserProfile,
    staleTime: 5 * 60 * 1000,
  })

  if (query.isPending) {
    return <div>资料加载中...</div>
  }

  if (query.error instanceof Error) {
    return <div>资料加载失败：{query.error.message}</div>
  }

  return (
    <div>
      <h1>{query.data.name}</h1>
      <p>{query.data.email}</p>
      <p>{query.isFetching ? '后台同步中...' : '数据已是最新一轮缓存'}</p>
    </div>
  )
}
```

**这段代码在做什么**
它查询当前登录用户资料，并设置 `staleTime` 为 5 分钟。也就是说，在这 5 分钟内，这份资料会被视为 fresh。

**关键逻辑是什么**
关键不是“缓存 5 分钟后自动删除”，而是“在 5 分钟内，它被认为足够新”。
这会影响很多自动重新获取行为，因为 fresh 数据不会像 stale 数据那样频繁触发重取。官方文档直接写到：更长的 `staleTime` 会让查询不那么频繁地重新获取。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/important-defaults?from=reactQueryV3))

**为什么这样写**
因为用户资料这类数据通常不会每几秒就变化一次。给它设置一个合理的“保鲜时间”，能减少不必要的请求，也能让页面切换时更稳定。

**运行结果或预期现象**
第一次进入页面时仍会请求一次。成功后，如果你在 5 分钟内再次进入同一查询，通常可以直接使用这份 fresh 缓存，而不会像默认 stale 那样频繁地重新获取。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/important-defaults?from=reactQueryV3))

**初学者容易犯什么错**

- 以为 `staleTime` 是“缓存多久后删除”
- 以为只要设置了 `staleTime`，就永远不会重新请求
- 给所有查询都设置超长 `staleTime`，结果本该频繁更新的数据变得太旧

这里一定要分清：

**`staleTime` 解决的是“新不新”，不是“删不删”。**

------

### `gcTime`：控制“没人用了以后，缓存还保留多久”

第二个很关键的参数是 `gcTime`。

它控制的是：**一份查询在没有任何活跃观察者之后，还要在缓存里保留多久。**
官方文档明确说明：没有活跃实例的查询会被标记为 inactive，并默认在 5 分钟后垃圾回收。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/important-defaults?from=reactQueryV3))

来看一个商品详情页例子：

```tsx
import { useQuery } from '@tanstack/react-query'

type Product = {
  id: number
  name: string
  description: string
}

async function fetchProduct(id: number): Promise<Product> {
  const res = await fetch(`/api/products/${id}`)

  if (!res.ok) {
    throw new Error('获取商品详情失败')
  }

  return res.json()
}

export default function ProductDetail({ productId }: { productId: number }) {
  const query = useQuery({
    queryKey: ['product', productId],
    queryFn: () => fetchProduct(productId),
    staleTime: 60 * 1000,
    gcTime: 30 * 60 * 1000,
  })

  if (query.isPending) {
    return <div>详情加载中...</div>
  }

  if (query.error instanceof Error) {
    return <div>详情加载失败：{query.error.message}</div>
  }

  return (
    <article>
      <h1>{query.data.name}</h1>
      <p>{query.data.description}</p>
    </article>
  )
}
```

**这段代码在做什么**
它查询商品详情，并把这份查询设置成：

- 1 分钟内视为 fresh
- 组件卸载后，缓存仍可保留 30 分钟

**关键逻辑是什么**
`staleTime` 和 `gcTime` 管的是两件不同的事：

- `staleTime`：这份数据多久之内算新鲜
- `gcTime`：没人用它之后，缓存还留多久

**为什么这样写**
商品详情页是一个很典型的场景：
你可能刚看完一个商品，返回列表后又点回来。即使它已经 stale，也可能仍然希望先拿到旧缓存，减少页面空白；而把 `gcTime` 拉长，可以提高短时间内回访时的缓存复用机会。

**运行结果或预期现象**
只要 30 分钟内再次进入同一个商品详情，即使这份数据已经 stale，它也仍有机会先从缓存返回，再在后台更新；只有超过 `gcTime` 且期间没有重新激活，它才会被真正回收。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/caching))

**初学者容易犯什么错**

- 看到数据“过期”了，就以为缓存已经没了
- 把 `gcTime` 调得很短，导致页面来回切换时总像第一次打开
- 误把 `gcTime` 当成“刷新频率”

你可以把它们粗略记成：

- `staleTime` 像“保鲜期”
- `gcTime` 像“放冰箱里还能留多久”

这个类比不完全严谨，但对入门特别有帮助。

------

### 为什么切回窗口、重新联网、重新挂载时会自动更新

很多新手第一次看到这个现象会有点惊讶：

- 切到别的标签页再切回来，怎么又请求了一次？
- 网络断开再恢复，怎么又更新了？
- 刚刚另一个地方也拿过这份数据，怎么新组件一挂载又发请求？

官方 Important Defaults 里把默认行为写得很清楚：**stale 的查询会在后台自动重新获取，当新实例挂载、窗口重新获得焦点、网络重连时都可能发生。**([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/important-defaults?from=reactQueryV3))

这也是为什么你会经常看到这样一种体验：

- 页面上已经有旧数据了
- 但右下角、角落、小提示又显示“更新中...”

因为这时发生的不是“首次加载”，而是“后台重取”。

如果你确实不希望窗口重新聚焦时触发更新，可以显式配置：

```tsx
import { useQuery } from '@tanstack/react-query'

async function fetchDashboard() {
  const res = await fetch('/api/dashboard')
  if (!res.ok) {
    throw new Error('获取仪表盘数据失败')
  }
  return res.json()
}

export default function DashboardPage() {
  const query = useQuery({
    queryKey: ['dashboard'],
    queryFn: fetchDashboard,
    staleTime: 2 * 60 * 1000,
    refetchOnWindowFocus: false,
  })

  if (query.isPending) {
    return <div>仪表盘加载中...</div>
  }

  if (query.error instanceof Error) {
    return <div>仪表盘加载失败：{query.error.message}</div>
  }

  return (
    <div>
      <pre>{JSON.stringify(query.data, null, 2)}</pre>
      <div>{query.isFetching ? '后台刷新中...' : '当前未刷新'}</div>
    </div>
  )
}
```

**这段代码在做什么**
它查询仪表盘数据，并把“窗口重新聚焦时自动重取”关闭了。

**关键逻辑是什么**
默认情况下，stale 查询在某些时机会自动后台重取；但这些触发点并不是写死不能改的，可以通过选项控制。官方文档点名提到了 `refetchOnMount`、`refetchOnWindowFocus`、`refetchOnReconnect` 这些时机选项。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/important-defaults?from=reactQueryV3))

**为什么这样写**
有些页面确实更适合“切回来就更新”，例如消息通知、监控面板；但也有些页面对频繁刷新比较敏感，或者服务端压力更高，就可以把触发时机收紧一些。

**运行结果或预期现象**
首次加载照常执行；之后切走再切回来时，不会因为窗口重新聚焦而自动后台更新，但其他触发条件仍然可能按各自配置生效。

**初学者容易犯什么错**

- 以为“有缓存”就绝不会再请求
- 一看到自动重取就觉得是重复请求或 bug
- 遇到请求频繁，就直接把所有自动行为都关掉，而不是先考虑 `staleTime` 是否更适合调整

通常来说，**先考虑合理设置 `staleTime`，再考虑是否关闭某个自动重取时机**，会比“一上来全关掉”更自然。官方文档也明确把 `staleTime` 作为减少过度重取的推荐手段。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/important-defaults?from=reactQueryV3))

------

### `invalidateQueries`：不是删除缓存，而是“明确告诉系统，这份数据旧了”

现在讲这一章最关键、也最容易误解的一个动作：**失效**。

官方 Query Invalidation 指南解释得非常明确：调用 `invalidateQueries` 之后，至少会发生两件事：

- 这份查询会被标记为 stale
- 如果它当前正被 `useQuery` 等观察着，还会在后台重新获取

而且，这种 stale 标记会覆盖原本的 `staleTime` 判断。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/query-invalidation))

先看一个最典型的例子：新增待办后，让待办列表刷新。

```tsx
import { useMutation, useQuery, useQueryClient } from '@tanstack/react-query'

type Todo = {
  id: number
  title: string
}

async function fetchTodos(): Promise<Todo[]> {
  const res = await fetch('/api/todos')
  if (!res.ok) {
    throw new Error('获取待办失败')
  }
  return res.json()
}

async function addTodo(input: { title: string }) {
  const res = await fetch('/api/todos', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify(input),
  })

  if (!res.ok) {
    throw new Error('新增待办失败')
  }

  return res.json()
}

export default function TodoPage() {
  const queryClient = useQueryClient()

  const todosQuery = useQuery({
    queryKey: ['todos'],
    queryFn: fetchTodos,
    staleTime: 5 * 60 * 1000,
  })

  const addTodoMutation = useMutation({
    mutationFn: addTodo,
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['todos'] })
    },
  })

  if (todosQuery.isPending) {
    return <div>列表加载中...</div>
  }

  if (todosQuery.error instanceof Error) {
    return <div>列表加载失败：{todosQuery.error.message}</div>
  }

  return (
    <div>
      <button
        onClick={() => addTodoMutation.mutate({ title: '学习缓存机制' })}
        disabled={addTodoMutation.isPending}
      >
        {addTodoMutation.isPending ? '提交中...' : '新增待办'}
      </button>

      <ul>
        {todosQuery.data.map(todo => (
          <li key={todo.id}>{todo.title}</li>
        ))}
      </ul>
    </div>
  )
}
```

**这段代码在做什么**
页面先查询待办列表，并把它设为 5 分钟内 fresh。新增待办成功后，调用 `invalidateQueries({ queryKey: ['todos'] })`。

**关键逻辑是什么**
这里最重要的点是：
虽然这份列表原本还在 5 分钟 fresh 期内，但你已经知道“用户刚刚新增过数据”，所以这份缓存不能再盲目相信。失效会直接把它标记为 stale；如果当前页面正在显示这份列表，它还会后台重新获取。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/query-invalidation))

**为什么这样写**
因为“等它自然过期”并不总是合适。官方文档开篇就强调：有些时候你已经明确知道数据过时了，例如用户刚刚做了某个写操作，这时用 `invalidateQueries` 主动标记 stale 更合适。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/query-invalidation))

**运行结果或预期现象**
点击“新增待办”后，如果提交成功，待办列表会在后台更新；用户通常会看到列表变成最新状态，而不是继续等 `staleTime` 慢慢过去。

**初学者容易犯什么错**

- 以为失效等于“立刻把缓存删掉”
- 以为设置了长 `staleTime`，就不能主动刷新
- 失效了错误的 key，导致该更新的没更新，不该更新的反而一起动了

这里还有一个很实用的点：
`invalidateQueries({ queryKey: ['todos'] })` 支持前缀匹配。也就是说，如果你有：

- `['todos']`
- `['todos', { page: 1 }]`

这两类查询，都可以一起被这个前缀匹配到。官方文档明确给出了这种按 key 前缀批量失效的例子。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/query-invalidation))

------

### 把这一章浓缩成一句可执行的话

如果你现在脑子里还有点绕，可以先把本章收成一句特别实用的话：

> 查询成功后，数据会进缓存；
> `staleTime` 决定它多久算新鲜；
> 没人用了会变 inactive；
> `gcTime` 决定它多久后被回收；
> 一旦你明确知道它旧了，就用 `invalidateQueries` 主动标记 stale，并让活跃查询后台同步。

这句话还不够覆盖所有细节，但已经足够支撑你看懂大多数“为什么它又请求了”的场景了。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/caching))

------

### 本章小结

这一章我们真正把缓存机制的主骨架搭起来了：

- 默认情况下，查询结果会进入缓存，但会立刻被视为 stale
- `staleTime` 决定的是“多久算新鲜”
- `gcTime` 决定的是“没人用了以后缓存还能留多久”
- stale 查询会在一些默认时机自动后台重取，比如重新挂载、窗口聚焦、网络重连
- `invalidateQueries` 的核心不是删除缓存，而是主动告诉系统“这份数据现在该被当成旧的了”

到这里，你已经能解释很多初学者第一次看到会困惑的现象了：

- 为什么有缓存还会重新请求
- 为什么页面切回来会更新
- 为什么数据过期了却还没消失
- 为什么手动失效能让活跃页面变新

接下来就可以进入另一个同样关键的话题了：
**读取数据我们已经讲清楚了，但写数据该怎么做？为什么“新增、修改、删除”不能继续用 Query 的思路来理解？**

## 第 7 章：学会 useMutation：新增、修改、删除数据时该怎么做

前面几章我们一直在讲“读数据”：

- `useQuery` 负责读取服务器状态
- 缓存负责复用和同步
- `staleTime`、`gcTime`、失效、重取都围绕“查询结果”展开

但真实项目不可能只有“读”，一定还有“写”：

- 新增一条待办
- 修改用户资料
- 删除一条评论
- 提交表单
- 点赞、收藏、取消关注

这类动作在 TanStack Query 里不再归 Query 管，而是归 **Mutation** 管。官方文档也明确把 mutation 定位为通常用于 create / update / delete 或其他 server side-effects 的操作，并通过 `useMutation` 暴露出来。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/mutations))

这一章的目标很明确：
**把“写操作”这条线先跑通。**

### 为什么“写数据”不能继续按 Query 的思路理解

先从思维方式上把 Query 和 Mutation 分开。

Query 关注的是：

- 这份数据是谁
- 怎么读取
- 能不能缓存
- 什么时候该重新获取

Mutation 关注的是：

- 这次提交是否正在进行
- 成功还是失败
- 提交结果是什么
- 提交之后哪些查询需要同步

官方文档对这一点的区分很直接：Query 是查询，Mutation 则通常用于 create / update / delete 这类会改变服务端状态的操作。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/mutations))

你可以把它们理解成两种完全不同的问题：

- Query：我要读一份服务器数据
- Mutation：我要对服务器做一次变更

这也是为什么“新增用户”不该用 `useQuery`，“删除商品”也不该用 `useQuery`。不是因为它们不能发请求，而是因为它们的生命周期和关注点都不对。

------

### 先写一个最小的 useMutation：新增待办

先看一个最简单的例子：新增一条待办。

```tsx
import { useMutation } from '@tanstack/react-query'

type NewTodoInput = {
  title: string
}

type Todo = {
  id: number
  title: string
}

async function createTodo(input: NewTodoInput): Promise<Todo> {
  const res = await fetch('/api/todos', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify(input),
  })

  if (!res.ok) {
    throw new Error('新增待办失败')
  }

  return res.json()
}

export default function CreateTodoButton() {
  const mutation = useMutation({
    mutationFn: createTodo,
  })

  return (
    <button
      onClick={() => mutation.mutate({ title: '学习 useMutation' })}
      disabled={mutation.isPending}
    >
      {mutation.isPending ? '提交中...' : '新增待办'}
    </button>
  )
}
```

**这段代码在做什么**
它定义了一个 `createTodo` 函数，用来向服务端提交一条新的待办。组件里通过 `useMutation` 包装这个函数，然后在点击按钮时调用 `mutation.mutate(...)` 触发提交。

**关键逻辑是什么**
这一段的核心只有两个点：

第一，`mutationFn` 是真正执行写操作的函数。官方 `useMutation` 参考明确说明，`mutationFn` 是一个执行异步任务并返回 Promise 的函数，而你传给 `mutate` 的变量会被交给这个函数。([TanStack](https://tanstack.com/query/latest/docs/framework/react/reference/useMutation))

第二，Mutation 和 Query 不一样，它不是“组件渲染时自动跑起来”的。
它通常由某个用户动作触发，比如点击按钮、提交表单。

**为什么这样写**
因为写操作本来就更像“事件”而不是“页面数据声明”。
用户不点击“新增”，你就不该发送 POST 请求。

**运行结果或预期现象**
按钮初始状态显示“新增待办”。点击后进入“提交中...”，请求成功后恢复正常；如果请求失败，后面我们会补上错误提示。

**初学者容易犯什么错**

- 以为 `useMutation` 会像 `useQuery` 一样自动执行
- 把 `mutationFn` 写成 `createTodo()`，导致渲染时就发请求
- 把“新增”继续写成 `useQuery`

这一步完成后，你已经拥有了最基本的写操作模型。

------

### `useMutation` 返回的东西，和 `useQuery` 关注点不一样

官方 `useMutation` 参考列出了几个最常用的返回值：

- `isIdle`
- `isPending`
- `isSuccess`
- `isError`
- `mutate`
- `mutateAsync`
- `reset`
- `data`
- `error`
- `variables`

它还明确说明，这些布尔值都是从 `status` 推导出来的；而 `mutateAsync` 与 `mutate` 类似，但会返回一个可以 `await` 的 Promise。([TanStack](https://tanstack.com/query/latest/docs/framework/react/reference/useMutation))

对于初学者来说，先记住这几个就够用：

- `isPending`：当前提交是否正在进行
- `isError` / `error`：本次提交是否失败、失败原因是什么
- `isSuccess` / `data`：本次提交是否成功、成功返回了什么
- `mutate`：触发一次 mutation
- `mutateAsync`：触发一次 mutation，并拿到 Promise

和 Query 对比一下会更清楚：

- Query 更像“页面要展示的数据状态”
- Mutation 更像“某次提交动作的状态”

这也是为什么你不会用 Mutation 去做“页面首次加载列表”，也不会用 Query 去做“点击保存”。

------

### 给用户完整反馈：提交中、失败、成功都要交代清楚

写操作最容易出问题的地方，不是能不能发出去，而是**用户知不知道现在发生了什么**。

来看一个稍微完整一点的表单例子：

```tsx
import { useState } from 'react'
import { useMutation } from '@tanstack/react-query'

type CreateUserInput = {
  name: string
  email: string
}

type User = {
  id: number
  name: string
  email: string
}

async function createUser(input: CreateUserInput): Promise<User> {
  const res = await fetch('/api/users', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify(input),
  })

  if (!res.ok) {
    throw new Error('创建用户失败')
  }

  return res.json()
}

export default function CreateUserForm() {
  const [name, setName] = useState('')
  const [email, setEmail] = useState('')

  const mutation = useMutation({
    mutationFn: createUser,
  })

  function handleSubmit(e: React.FormEvent<HTMLFormElement>) {
    e.preventDefault()

    mutation.mutate({
      name,
      email,
    })
  }

  return (
    <form onSubmit={handleSubmit}>
      <div>
        <input
          value={name}
          onChange={e => setName(e.target.value)}
          placeholder="姓名"
        />
      </div>

      <div>
        <input
          value={email}
          onChange={e => setEmail(e.target.value)}
          placeholder="邮箱"
        />
      </div>

      <button type="submit" disabled={mutation.isPending}>
        {mutation.isPending ? '提交中...' : '创建用户'}
      </button>

      {mutation.isError && mutation.error instanceof Error && (
        <p>提交失败：{mutation.error.message}</p>
      )}

      {mutation.isSuccess && (
        <p>创建成功：用户 {mutation.data.name} 已创建</p>
      )}
    </form>
  )
}
```

**这段代码在做什么**
它实现了一个最基础的“创建用户”表单。用户提交时会触发 mutation；在提交过程中按钮禁用；失败时显示错误；成功时显示成功反馈。

**关键逻辑是什么**
关键不是“提交成功”这一件事，而是把 mutation 的生命周期完整暴露给用户：

- 正在提交时，避免重复点击
- 出错时，让用户知道不是没反应
- 成功时，给出结果确认

官方 `useMutation` 参考中明确列出了 `isPending`、`isError`、`isSuccess`、`data`、`error` 这些返回值，它们就是为了表达这类生命周期状态。([TanStack](https://tanstack.com/query/latest/docs/framework/react/reference/useMutation))

**为什么这样写**
因为写操作比读操作更需要“动作反馈”。
列表加载失败，用户通常还能刷新页面；但表单提交失败，如果页面没有反馈，用户会直接怀疑是不是按钮坏了。

**运行结果或预期现象**
用户点击提交后，按钮文案变成“提交中...”；如果成功，会看到“用户 xxx 已创建”；如果失败，会看到错误文案。

**初学者容易犯什么错**

- 提交时不禁用按钮，导致重复提交
- 成功或失败都没有界面反馈
- 只在 `mutationFn` 里 `console.log`，页面上什么都不显示
- 提交成功后忘了处理表单状态，例如是否清空输入框

------

### `mutate` 和 `mutateAsync`：一个偏事件触发，一个偏 Promise 流程

这是很多初学者第一次接触 mutation 时会问的问题：

**“我到底该用 `mutate` 还是 `mutateAsync`？”**

官方 `useMutation` 参考的定义很清楚：

- `mutate`：触发 mutation
- `mutateAsync`：类似 `mutate`，但会返回一个可 `await` 的 Promise ([TanStack](https://tanstack.com/query/latest/docs/framework/react/reference/useMutation))

先看最常见的 `mutate`：

```tsx
const mutation = useMutation({
  mutationFn: createUser,
})

mutation.mutate(
  { name: 'Alice', email: 'alice@example.com' },
  {
    onSuccess: () => {
      console.log('创建成功')
    },
    onError: error => {
      console.error('创建失败', error)
    },
  }
)
```

再看 `mutateAsync`：

```tsx
const mutation = useMutation({
  mutationFn: createUser,
})

async function handleCreate() {
  try {
    const user = await mutation.mutateAsync({
      name: 'Alice',
      email: 'alice@example.com',
    })

    console.log('创建成功', user)
  } catch (error) {
    console.error('创建失败', error)
  }
}
```

**这两段代码在做什么**
它们都在触发同一件事：创建用户。区别只是“后续流程怎么接”。

**关键逻辑是什么**

- `mutate` 更适合“触发一个动作，然后通过回调处理结果”
- `mutateAsync` 更适合“我要把这次提交放进 `async/await` 流程里继续往下写”

**为什么这样写**
因为有些场景只是一次简单按钮点击，`mutate` 足够了；但如果你要：

- 提交成功后再跳转
- 连续串联多个异步步骤
- 在一个 `try/catch` 里统一处理

那么 `mutateAsync` 往往更顺手。官方文档对 `mutateAsync` 的定义正是“返回一个可 awaited 的 Promise”。([TanStack](https://tanstack.com/query/latest/docs/framework/react/reference/useMutation))

**运行结果或预期现象**
两者都能完成 mutation。区别主要体现在代码组织方式上，而不是结果本身。

**初学者容易犯什么错**

- 用 `await mutation.mutate(...)`，但 `mutate` 并不会像 `mutateAsync` 那样把结果返回给你
- 明明只需要一个简单按钮提交，却把逻辑写得过于复杂
- 用 `mutateAsync` 却忘了 `try/catch` 处理失败情况

入门阶段你可以先用一个简单经验：

**简单交互先用 `mutate`，需要串联异步流程时再考虑 `mutateAsync`。**

------

### `onSuccess`、`onError`、`onSettled`：副作用写在哪里更合适

除了读取 mutation 的状态，你还经常会在提交成功或失败后做一些额外事情。官方文档把这些生命周期回调列得很明确：

- `onMutate`
- `onSuccess`
- `onError`
- `onSettled`

并说明它们适合用于 mutation 生命周期中的副作用处理，例如 mutation 后的 invalidation / refetch，以及 optimistic updates。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/mutations))

先看一个很常见的成功提示：

```tsx
import { useMutation } from '@tanstack/react-query'

async function updateProfile(input: { name: string }) {
  const res = await fetch('/api/profile', {
    method: 'PATCH',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify(input),
  })

  if (!res.ok) {
    throw new Error('更新资料失败')
  }

  return res.json()
}

export default function UpdateProfileButton() {
  const mutation = useMutation({
    mutationFn: updateProfile,
    onSuccess: () => {
      alert('资料更新成功')
    },
    onError: error => {
      console.error('更新失败', error)
    },
    onSettled: () => {
      console.log('无论成功失败，这里都会执行')
    },
  })

  return (
    <button
      onClick={() => mutation.mutate({ name: '新名字' })}
      disabled={mutation.isPending}
    >
      保存资料
    </button>
  )
}
```

**这段代码在做什么**
它在 mutation 成功时提示用户，失败时输出错误，无论成功失败都执行一段收尾逻辑。

**关键逻辑是什么**
这些回调本质上是“mutation 生命周期钩子”：

- `onSuccess`：成功后做什么
- `onError`：失败后做什么
- `onSettled`：无论成功失败都做什么

**为什么这样写**
因为 mutation 的后续副作用常常是固定的，比如：

- 弹成功提示
- 关闭弹窗
- 记录埋点
- 刷新某些查询

把它们写在 mutation 配置里，能让“提交”和“提交之后的处理”放在同一个语义块里。

**运行结果或预期现象**
点击按钮后会发起资料更新；成功会弹提示；失败会走错误逻辑；无论结果如何都会执行 `onSettled`。

**初学者容易犯什么错**

- 把所有副作用都塞进 `mutationFn`
- 在页面各处零散处理成功和失败，后面很难维护
- 把“界面反馈”和“缓存同步”混在一起，不分层次

这里先埋个伏笔：
**“缓存同步”也是一种副作用。**
而且它通常是 mutation 成功后最重要的副作用之一。

------

### 为什么 mutation 成功了，列表却不一定会自动更新

这是初学者最常见、也最容易困惑的问题之一：

> “我都新增成功了，为什么列表还没变？”

这是因为 mutation 的职责只是“把写操作做成功”，它不会自动猜出你想更新哪些查询。

官方文档在 Invalidations from Mutations 里写得很直接：当某个 mutation 成功时，应用里很可能有相关查询需要 invalidated，可能还需要 refetch，来反映最新变化。通常会在 `onSuccess` 里通过 `queryClient.invalidateQueries(...)` 去做这件事。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/invalidations-from-mutations))

来看一个最典型的例子：

```tsx
import { useMutation, useQuery, useQueryClient } from '@tanstack/react-query'

type Todo = {
  id: number
  title: string
}

async function fetchTodos(): Promise<Todo[]> {
  const res = await fetch('/api/todos')
  if (!res.ok) {
    throw new Error('获取待办失败')
  }
  return res.json()
}

async function createTodo(input: { title: string }): Promise<Todo> {
  const res = await fetch('/api/todos', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify(input),
  })

  if (!res.ok) {
    throw new Error('新增待办失败')
  }

  return res.json()
}

export default function TodoPage() {
  const queryClient = useQueryClient()

  const todosQuery = useQuery({
    queryKey: ['todos'],
    queryFn: fetchTodos,
  })

  const createTodoMutation = useMutation({
    mutationFn: createTodo,
    onSuccess: async () => {
      await queryClient.invalidateQueries({ queryKey: ['todos'] })
    },
  })

  if (todosQuery.isPending) {
    return <div>列表加载中...</div>
  }

  if (todosQuery.error instanceof Error) {
    return <div>列表加载失败：{todosQuery.error.message}</div>
  }

  return (
    <div>
      <button
        onClick={() => createTodoMutation.mutate({ title: '新的待办' })}
        disabled={createTodoMutation.isPending}
      >
        {createTodoMutation.isPending ? '提交中...' : '新增待办'}
      </button>

      <ul>
        {todosQuery.data.map(todo => (
          <li key={todo.id}>{todo.title}</li>
        ))}
      </ul>
    </div>
  )
}
```

**这段代码在做什么**
页面上同时有：

- 一个查询：读取待办列表
- 一个 mutation：新增待办

mutation 成功后，通过 `queryClient.invalidateQueries({ queryKey: ['todos'] })` 把待办列表这份查询标记为需要同步。

**关键逻辑是什么**
mutation 和 query 是两条线：

- mutation 只负责把“新增”这件事做完
- query 仍然负责“列表是什么样”

所以 mutation 成功后，要显式告诉系统：
“和 `['todos']` 相关的查询现在可能旧了，请同步一下。”官方文档给出的标准方案就是在 `onSuccess` 中调用 `invalidateQueries`。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/invalidations-from-mutations))

**为什么这样写**
因为系统并不知道：

- 这次 mutation 影响了哪份列表
- 是否还影响了统计数量
- 是否还影响了某个详情页

这些都需要你明确表达。

**运行结果或预期现象**
点击“新增待办”并成功后，待办列表会重新同步到最新状态，而不是继续停留在旧数据上。

**初学者容易犯什么错**

- 以为 mutation 成功后，所有相关查询都会自动变对
- 失效错了 key，导致列表不更新
- 在 mutation 成功后强行刷新整个页面，而不是同步相关查询

这一节先让你建立一个非常重要的认知：

**mutation 负责“改”，query 负责“显示”；写完以后，显示层要不要同步、怎么同步，需要你显式设计。**

而这，正是下一章要展开讲的重点。

------

### 一个常见误区：把 useMutation 当成“提交完就结束”的孤立动作

很多初学者一开始会把 mutation 写成这样：

```tsx
const mutation = useMutation({
  mutationFn: createTodo,
})

mutation.mutate({ title: '学习 TanStack Query' })
```

代码本身没错，但如果你只停在这里，通常会漏掉三类事情：

- 用户反馈有没有完整处理
- 成功后页面数据要不要同步
- 失败后状态要不要清空或重试

官方文档里甚至专门提供了 `reset` 用来清除 mutation 的错误或结果状态，这说明 mutation 不是“一次提交函数”那么简单，它本身也是有状态生命周期的。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/mutations))

比如一个简单的错误清理例子：

```tsx
import { useState } from 'react'
import { useMutation } from '@tanstack/react-query'

async function createTodo(input: { title: string }) {
  const res = await fetch('/api/todos', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify(input),
  })

  if (!res.ok) {
    throw new Error('创建失败')
  }

  return res.json()
}

export default function CreateTodoForm() {
  const [title, setTitle] = useState('')

  const mutation = useMutation({
    mutationFn: createTodo,
  })

  function handleSubmit(e: React.FormEvent) {
    e.preventDefault()
    mutation.mutate({ title })
  }

  return (
    <form onSubmit={handleSubmit}>
      {mutation.isError && mutation.error instanceof Error && (
        <p onClick={() => mutation.reset()}>
          提交失败：{mutation.error.message}（点击清除）
        </p>
      )}

      <input
        value={title}
        onChange={e => setTitle(e.target.value)}
        placeholder="输入待办标题"
      />

      <button type="submit" disabled={mutation.isPending}>
        提交
      </button>
    </form>
  )
}
```

**这段代码在做什么**
它在提交失败时显示错误信息，并允许用户通过 `reset()` 把 mutation 状态清掉。

**关键逻辑是什么**
mutation 不是“点完按钮就算结束”的黑盒，它会留下自己的状态。如果你希望重新开始一轮干净的交互，有时就需要 `reset()`。官方文档专门用一个“Resetting Mutation State”小节来说明这一点。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/mutations))

**为什么这样写**
因为实际交互里，用户经常会：

- 提交失败后修改输入再试一次
- 关闭错误提示
- 重新开始一轮创建流程

这时 mutation 的历史状态就不一定还该保留。

**运行结果或预期现象**
提交失败后会看到错误文案；点击错误文案可以把这次失败状态清掉。

**初学者容易犯什么错**

- mutation 失败后一直保留旧错误，影响下一次交互
- 不理解为什么明明请求结束了，组件里还残留 `isError`
- 把 mutation 当纯函数来理解，忽略了它自己的状态生命周期

------

### 本章小结

这一章我们正式把“写操作”这条线搭起来了。

你现在应该已经掌握这些关键点：

- `useMutation` 主要处理 create / update / delete 这类会改变服务端状态的操作 ([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/mutations))
- `mutationFn` 是真正执行写操作的异步函数，`mutate` 传入的变量会交给它 ([TanStack](https://tanstack.com/query/latest/docs/framework/react/reference/useMutation))
- `isPending`、`isError`、`isSuccess`、`data`、`error` 这些状态能帮助你给用户完整反馈 ([TanStack](https://tanstack.com/query/latest/docs/framework/react/reference/useMutation))
- `mutateAsync` 和 `mutate` 的核心区别是前者返回一个可 `await` 的 Promise ([TanStack](https://tanstack.com/query/latest/docs/framework/react/reference/useMutation))
- mutation 成功并不等于相关列表会自动更新，通常还需要配合 `invalidateQueries` 等手段同步查询数据 ([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/invalidations-from-mutations))

到这里，读和写两条主线我们都已经分别讲清楚了。

但真正进入真实项目时，最关键的问题其实是这一个：

**写操作之后，页面上的旧数据到底该怎么同步才算合理？**
下一章我们就专门讲这件事：`invalidateQueries`、`setQueryData` 和乐观更新，三种常见策略该怎么理解、什么时候用、各自有什么取舍。



## 第 8 章：数据更新后的同步策略：invalidate、setQueryData、乐观更新

上一章我们已经把 `useMutation` 这条线跑通了，但还差最关键的一步：

**写操作成功之后，页面上的旧数据到底怎么变成新数据？**

这件事没有唯一答案。TanStack Query 至少给了你三种很常见的同步思路：

- `invalidateQueries`：告诉系统“这份数据旧了，请重新同步”
- `setQueryData`：直接把已有缓存改成你想要的样子
- 乐观更新：在请求成功之前，先假设它会成功，让界面立即变化

官方文档分别把这三类能力拆开讲：失效会把查询标记为 stale，并让当前活跃的查询后台重取；如果 mutation 响应里已经带回了新对象，可以直接用 `setQueryData` 更新缓存；乐观更新则允许你在 mutation 完成前先更新 UI 或缓存。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/query-invalidation?utm_source=chatgpt.com))

这一章不只是讲“怎么写”，更重要的是讲清楚：**什么时候该用哪一种。**

### 先建立一个判断框架：你到底缺的是“重新确认”，还是“立即替换”

很多初学者会把这三种方式看成平级 API，其实它们背后的思路并不一样。

`invalidateQueries` 更像在说：

> 我知道旧数据不可信了，
> 但我希望以服务端结果为准，再重新拿一遍。

`setQueryData` 更像在说：

> 服务端已经把最新结果返回给我了，
> 我不想浪费一次额外请求，直接把缓存改掉。

乐观更新更像在说：

> 我想让用户立刻看到变化，
> 先按“成功了”的样子更新，失败再回滚。

官方文档对这三种思路的描述其实非常一致：失效适合“明确知道查询已过期”时主动标记 stale；`setQueryData` 适合“mutation 已经返回了我们需要的新对象”；乐观更新则是“在 mutation 完成前先更新 UI 或缓存”。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/query-invalidation?utm_source=chatgpt.com))

你可以先记一个很实用的选择原则：

- **最稳妥**：先想 `invalidateQueries`
- **最省请求**：再考虑 `setQueryData`
- **最即时**：最后考虑乐观更新

这不是硬规则，但对初学者非常好用。

------

### 第一种：`invalidateQueries`——最常见、最稳妥的同步方式

先从最推荐的新手起点讲起：`invalidateQueries`。

官方文档明确说明：当你调用 `invalidateQueries` 时，会发生两件事：

- 这份查询会被标记为 stale
- 如果它当前正被 `useQuery` 等观察着，还会在后台重新获取

而且这个 stale 标记会覆盖原本的 `staleTime` 判断。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/query-invalidation?utm_source=chatgpt.com))

来看一个最典型的例子：新增待办后刷新待办列表。

```tsx
import { useMutation, useQuery, useQueryClient } from '@tanstack/react-query'

type Todo = {
  id: number
  title: string
}

async function fetchTodos(): Promise<Todo[]> {
  const res = await fetch('/api/todos')
  if (!res.ok) {
    throw new Error('获取待办列表失败')
  }
  return res.json()
}

async function createTodo(input: { title: string }): Promise<Todo> {
  const res = await fetch('/api/todos', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify(input),
  })

  if (!res.ok) {
    throw new Error('新增待办失败')
  }

  return res.json()
}

export default function TodoPage() {
  const queryClient = useQueryClient()

  const todosQuery = useQuery({
    queryKey: ['todos'],
    queryFn: fetchTodos,
    staleTime: 5 * 60 * 1000,
  })

  const createTodoMutation = useMutation({
    mutationFn: createTodo,
    onSuccess: async () => {
      await queryClient.invalidateQueries({ queryKey: ['todos'] })
    },
  })

  if (todosQuery.isPending) {
    return <div>列表加载中...</div>
  }

  if (todosQuery.error instanceof Error) {
    return <div>列表加载失败：{todosQuery.error.message}</div>
  }

  return (
    <div>
      <button
        onClick={() => createTodoMutation.mutate({ title: '学习同步策略' })}
        disabled={createTodoMutation.isPending}
      >
        {createTodoMutation.isPending ? '提交中...' : '新增待办'}
      </button>

      <ul>
        {todosQuery.data.map(todo => (
          <li key={todo.id}>{todo.title}</li>
        ))}
      </ul>
    </div>
  )
}
```

**这段代码在做什么**
页面先查询 `['todos']` 这份待办列表。新增待办成功后，不直接手改列表，而是把 `['todos']` 标记为 stale，并让活跃查询重新同步。

**关键逻辑是什么**
关键是这句：

```tsx
await queryClient.invalidateQueries({ queryKey: ['todos'] })
```

它表达的不是“我把缓存删掉”，而是“我现在知道这份列表可能旧了，请按 TanStack Query 的查询机制重新确认一次”。官方文档对它的描述正是“标记为 stale，并在活跃时后台重取”。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/query-invalidation?utm_source=chatgpt.com))

**为什么这样写**
因为对列表页来说，最稳的来源仍然是服务端。
新增成功之后，列表里可能不只是多了一条数据，还可能涉及：

- 排序变化
- 过滤条件影响
- 服务端自动补字段
- 列表统计变化

这时候重新获取，往往比手工拼接更不容易出错。

**运行结果或预期现象**
点击“新增待办”成功后，列表会自动更新到最新状态。
如果当前页面正显示这份列表，通常会后台重取，而不是整页白屏重载。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/query-invalidation?utm_source=chatgpt.com))

**初学者容易犯什么错**

- 以为失效就是删除缓存
- 失效错了 key，导致页面没更新
- 明明只影响一小类数据，却用过大的前缀把很多查询都一起失效了

这里还要记住一个官方文档特别强调的点：
`invalidateQueries({ queryKey: ['todos'] })` 支持前缀匹配；如果你还有 `['todos', { page: 1 }]` 这类 key，它们也可能一起被匹配到。你还可以用更具体的 key，或者用 `exact: true` 做精确匹配。([tanstack.dev](https://tanstack.dev/query/latest/docs/framework/react/guides/query-invalidation?utm_source=chatgpt.com))

------

### 什么时候优先选 `invalidateQueries`

对初学者来说，这一节特别重要，因为它关系到“默认决策”。

下面这些场景，通常优先考虑 `invalidateQueries`：

**列表页、统计页、聚合页**
因为它们往往受很多条件影响，重新获取比手工拼装更稳。

**你不确定服务端最终返回什么样时**
例如新增后服务端会补默认字段、生成排序位置、写入更新时间，这时直接重取更保险。

**一个 mutation 可能影响多处查询时**
例如新增评论后，可能同时影响：

- 评论列表
- 文章详情里的评论数
- 用户主页里的最新评论

这时“按 key 失效相关查询”通常比“手工改一堆缓存”更容易维护。官方文档也明确把 mutation 成功后的 invalidation 作为标准做法来介绍。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/query-invalidation?utm_source=chatgpt.com))

你可以把它理解成：
**当你不想自己当“本地缓存修理工”时，先让 TanStack Query 帮你重新确认。**

------

### 第二种：`setQueryData`——当你已经拿到了最新结果，就别再浪费一次请求

现在来看第二种策略：`setQueryData`。

官方文档专门有一节 “Updates from Mutation Responses”，核心思想非常直接：

> 如果 mutation 响应里已经返回了最新对象，
> 与其再 refetch 一次，不如直接用 `setQueryData` 把已有缓存更新掉。 ([tanstack.dev](https://tanstack.dev/query/v5/docs/framework/react/guides/updates-from-mutation-responses?utm_source=chatgpt.com))

最典型的场景，是“编辑详情页”。

```tsx
import { useMutation, useQuery, useQueryClient } from '@tanstack/react-query'

type Todo = {
  id: number
  title: string
}

async function fetchTodoById(id: number): Promise<Todo> {
  const res = await fetch(`/api/todos/${id}`)
  if (!res.ok) {
    throw new Error('获取待办详情失败')
  }
  return res.json()
}

async function updateTodo(input: { id: number; title: string }): Promise<Todo> {
  const res = await fetch(`/api/todos/${input.id}`, {
    method: 'PATCH',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({ title: input.title }),
  })

  if (!res.ok) {
    throw new Error('更新待办失败')
  }

  return res.json()
}

export default function TodoDetail({ id }: { id: number }) {
  const queryClient = useQueryClient()

  const todoQuery = useQuery({
    queryKey: ['todo', id],
    queryFn: () => fetchTodoById(id),
  })

  const updateTodoMutation = useMutation({
    mutationFn: updateTodo,
    onSuccess: (updatedTodo, variables) => {
      queryClient.setQueryData(['todo', variables.id], updatedTodo)
    },
  })

  if (todoQuery.isPending) {
    return <div>详情加载中...</div>
  }

  if (todoQuery.error instanceof Error) {
    return <div>详情加载失败：{todoQuery.error.message}</div>
  }

  return (
    <div>
      <h1>{todoQuery.data.title}</h1>

      <button
        onClick={() =>
          updateTodoMutation.mutate({
            id,
            title: todoQuery.data.title + '（已修改）',
          })
        }
      >
        修改标题
      </button>
    </div>
  )
}
```

**这段代码在做什么**
页面先查询单条待办详情。点击“修改标题”后，服务端返回更新后的 todo 对象；成功时直接把 `['todo', id]` 这份缓存改成返回值。

**关键逻辑是什么**
关键不是“少写了一次请求”，而是：
**你已经拥有最新数据了。**

既然 mutation 响应本身就是更新后的对象，再去 refetch 同一条详情，很多时候就是重复劳动。官方文档对这个场景的建议正是“利用 mutation 返回的对象，立即用 `setQueryData` 更新现有查询”。([tanstack.dev](https://tanstack.dev/query/v5/docs/framework/react/guides/updates-from-mutation-responses?utm_source=chatgpt.com))

**为什么这样写**
因为详情对象通常边界很清晰：

- key 很明确
- 返回对象也很明确
- 服务端已经把最新值给你了

这时直接改缓存，既省请求，也能让界面立刻对齐最新状态。

**运行结果或预期现象**
点击按钮成功后，页面上的标题会马上变成新值，而不是等下一次查询完成后才变化。

**初学者容易犯什么错**

- mutation 成功后又 `invalidateQueries`，又 `setQueryData`，重复做了两套同步
- 用错 key，把别的详情缓存改了
- 直接原地修改旧对象，而不是返回新对象

这里必须强调一个官方文档明确提到的要求：
**通过 `setQueryData` 更新缓存时，要保持不可变更新。**
也就是说，不要直接改旧对象本身，而要返回一个新的对象或数组。([tanstack.dev](https://tanstack.dev/query/v5/docs/framework/react/guides/updates-from-mutation-responses?utm_source=chatgpt.com))

------

### `setQueryData` 不只是改详情，也能改列表，但复杂度会明显上升

很多人学会 `setQueryData` 后，会自然想把列表也一起手动改掉。

这是可以的，但你要意识到：
**一旦从“单个对象”进入“列表集合”，复杂度会上一个台阶。**

比如删除一条待办：

```tsx
import { useMutation, useQuery, useQueryClient } from '@tanstack/react-query'

type Todo = {
  id: number
  title: string
}

async function fetchTodos(): Promise<Todo[]> {
  const res = await fetch('/api/todos')
  if (!res.ok) {
    throw new Error('获取待办失败')
  }
  return res.json()
}

async function deleteTodo(id: number): Promise<{ success: true; id: number }> {
  const res = await fetch(`/api/todos/${id}`, {
    method: 'DELETE',
  })

  if (!res.ok) {
    throw new Error('删除待办失败')
  }

  return { success: true, id }
}

export default function TodoList() {
  const queryClient = useQueryClient()

  const todosQuery = useQuery({
    queryKey: ['todos'],
    queryFn: fetchTodos,
  })

  const deleteTodoMutation = useMutation({
    mutationFn: deleteTodo,
    onSuccess: (_result, deletedId) => {
      queryClient.setQueryData<Todo[]>(['todos'], oldTodos => {
        if (!oldTodos) return oldTodos
        return oldTodos.filter(todo => todo.id !== deletedId)
      })
    },
  })

  if (todosQuery.isPending) {
    return <div>列表加载中...</div>
  }

  if (todosQuery.error instanceof Error) {
    return <div>列表加载失败：{todosQuery.error.message}</div>
  }

  return (
    <ul>
      {todosQuery.data.map(todo => (
        <li key={todo.id}>
          {todo.title}
          <button onClick={() => deleteTodoMutation.mutate(todo.id)}>
            删除
          </button>
        </li>
      ))}
    </ul>
  )
}
```

**这段代码在做什么**
删除成功后，不重新请求列表，而是直接从缓存中的数组里把对应项过滤掉。

**关键逻辑是什么**
这里的缓存不再是单个对象，而是一整个数组。
你需要自己保证更新逻辑正确，例如：

- 删掉目标项
- 保持数组结构正确
- 不要直接改原数组

**为什么这样写**
如果你很确定：

- 服务端已经成功删除
- 列表排序不会因此变化
- 不需要额外服务端计算

那么直接更新缓存会很高效。

**运行结果或预期现象**
点击“删除”成功后，这一项会立即从列表中消失，不需要额外等待新的网络请求。

**初学者容易犯什么错**

- `oldTodos?.splice(...)` 这种原地修改
- 误把“详情缓存”和“列表缓存”当成同一份数据处理
- 只改了列表，忘了详情页缓存也可能还存在

这也是为什么新手阶段我更建议你把 `setQueryData` 主要先用在：

- 单对象详情更新
- 非常简单的列表增删改

一旦列表有分页、筛选、排序、统计，手工改缓存的难度就会明显上升。

------

### 第三种：乐观更新——先让界面变，再等服务端确认

现在进入最“有即时感”、也最容易写复杂的策略：乐观更新。

官方文档明确说，TanStack Query 提供了两种乐观更新方式：

- 通过 `useMutation` 返回的 `variables` 直接先更新 UI
- 通过 `onMutate` 直接更新缓存

同时也明确提醒：乐观更新存在失败风险，很多情况下可以通过重新获取来恢复为真实服务端状态；如果 refetch 不够，还可以借助 `onMutate` 返回上下文，在 `onError` 里回滚。([tanstack.dev](https://tanstack.dev/query/v5/docs/framework/react/guides/optimistic-updates?utm_source=chatgpt.com))

先看一个最经典的缓存型乐观更新：新增待办。

```tsx
import { useMutation, useQuery, useQueryClient } from '@tanstack/react-query'

type Todo = {
  id: number
  title: string
}

async function fetchTodos(): Promise<Todo[]> {
  const res = await fetch('/api/todos')
  if (!res.ok) {
    throw new Error('获取待办失败')
  }
  return res.json()
}

async function createTodo(input: { title: string }): Promise<Todo> {
  const res = await fetch('/api/todos', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify(input),
  })

  if (!res.ok) {
    throw new Error('新增待办失败')
  }

  return res.json()
}

export default function TodoPage() {
  const queryClient = useQueryClient()

  const todosQuery = useQuery({
    queryKey: ['todos'],
    queryFn: fetchTodos,
  })

  const createTodoMutation = useMutation({
    mutationFn: createTodo,
    onMutate: async newTodo => {
      await queryClient.cancelQueries({ queryKey: ['todos'] })

      const previousTodos = queryClient.getQueryData<Todo[]>(['todos'])

      queryClient.setQueryData<Todo[]>(['todos'], oldTodos => {
        const optimisticTodo: Todo = {
          id: Date.now(),
          title: newTodo.title,
        }

        return oldTodos ? [...oldTodos, optimisticTodo] : [optimisticTodo]
      })

      return { previousTodos }
    },
    onError: (_error, _variables, context) => {
      queryClient.setQueryData(['todos'], context?.previousTodos)
    },
    onSettled: async () => {
      await queryClient.invalidateQueries({ queryKey: ['todos'] })
    },
  })

  if (todosQuery.isPending) {
    return <div>列表加载中...</div>
  }

  if (todosQuery.error instanceof Error) {
    return <div>列表加载失败：{todosQuery.error.message}</div>
  }

  return (
    <div>
      <button
        onClick={() => createTodoMutation.mutate({ title: '乐观更新示例' })}
        disabled={createTodoMutation.isPending}
      >
        {createTodoMutation.isPending ? '提交中...' : '新增待办'}
      </button>

      <ul>
        {todosQuery.data.map(todo => (
          <li key={todo.id}>{todo.title}</li>
        ))}
      </ul>
    </div>
  )
}
```

**这段代码在做什么**
在真正请求发出去前，`onMutate` 先把一条“假想的待办”插进 `['todos']` 缓存里，所以用户会马上看到新增项。
如果请求失败，就把缓存回滚到旧快照；无论成功失败，最后都再失效一次，让服务端结果重新对齐。

**关键逻辑是什么**
乐观更新的核心是一条小流程：

- 先暂停相关查询，避免旧请求覆盖你的乐观结果
- 记住旧缓存快照
- 立刻写入“假想新状态”
- 如果失败，用旧快照回滚
- 最后再和服务端重新对齐

官方文档给出的标准写法，正是围绕 `onMutate`、`onError`、`onSettled` 这几步展开。([tanstack.dev](https://tanstack.dev/query/v5/docs/framework/react/guides/optimistic-updates?utm_source=chatgpt.com))

**为什么这样写**
因为乐观更新真正要解决的，不是“少一次请求”，而是“让用户觉得系统反应立刻发生了”。

这在下面这些场景特别常见：

- 点赞
- 收藏
- 勾选完成
- 删除一项
- 聊天发送中的临时消息

**运行结果或预期现象**
点击新增后，列表会马上出现一条新项，即使网络还没返回。
如果服务端成功，最终结果会被重新对齐；如果失败，这条临时项会回滚消失。

**初学者容易犯什么错**

- 只做“先改缓存”，却忘了失败回滚
- 不先 `cancelQueries`，结果后台旧请求把乐观结果冲掉
- 乐观更新了列表，却忘了其他相关缓存也可能需要处理
- 把复杂分页列表也强行乐观更新，最后维护成本很高

------

### 乐观更新不一定非要改缓存，也可以只在 UI 上“先显示一下”

官方文档还提到一个更轻量的思路：
**不直接改缓存，而是利用 mutation 的 `variables` 先在 UI 上临时显示。**
这更适合“只有当前组件需要立即看到变化”的场景。([tanstack.dev](https://tanstack.dev/query/v5/docs/framework/react/guides/optimistic-updates?utm_source=chatgpt.com))

例如一个很简单的“发送中”列表：

```tsx
import { useMutation, useQuery } from '@tanstack/react-query'

type Todo = {
  id: number
  title: string
}

async function fetchTodos(): Promise<Todo[]> {
  const res = await fetch('/api/todos')
  if (!res.ok) {
    throw new Error('获取待办失败')
  }
  return res.json()
}

async function createTodo(input: { title: string }): Promise<Todo> {
  const res = await fetch('/api/todos', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify(input),
  })

  if (!res.ok) {
    throw new Error('新增待办失败')
  }

  return res.json()
}

export default function TodoPage() {
  const todosQuery = useQuery({
    queryKey: ['todos'],
    queryFn: fetchTodos,
  })

  const createTodoMutation = useMutation({
    mutationFn: createTodo,
  })

  if (todosQuery.isPending) {
    return <div>列表加载中...</div>
  }

  if (todosQuery.error instanceof Error) {
    return <div>列表加载失败：{todosQuery.error.message}</div>
  }

  const optimisticTitle =
    createTodoMutation.isPending ? createTodoMutation.variables?.title : null

  return (
    <div>
      <button
        onClick={() => createTodoMutation.mutate({ title: '仅 UI 乐观展示' })}
      >
        新增待办
      </button>

      <ul>
        {todosQuery.data.map(todo => (
          <li key={todo.id}>{todo.title}</li>
        ))}

        {optimisticTitle && <li>{optimisticTitle}（发送中）</li>}
      </ul>
    </div>
  )
}
```

**这段代码在做什么**
它没有直接改缓存，而是在 mutation 处于 pending 时，把本次提交的标题以“发送中”的形式临时显示在界面上。

**关键逻辑是什么**
这里的乐观感来自 UI，而不是缓存。
官方文档把这看作更简单的一种乐观更新方式，因为它不直接和缓存交互。([tanstack.dev](https://tanstack.dev/query/v5/docs/framework/react/guides/optimistic-updates?utm_source=chatgpt.com))

**为什么这样写**
因为有时候你只需要当前区域“看起来马上有反应”，并不需要全局缓存立刻变化。

**运行结果或预期现象**
点击新增后，列表底部会立刻出现一条“发送中”的临时项。
真正成功后，你仍然可以再通过失效或重取让正式数据回到列表里。

**初学者容易犯什么错**

- 明明只是单组件临时展示，却一上来就写复杂的缓存回滚
- 把这种 UI 级乐观展示误以为已经同步了全局缓存
- 没有在成功后通过正式数据重新对齐

------

### 三种方式到底怎么选：一个面向初学者的决策建议

到这里，我们可以把三种方式放在一起看了。

**优先用 `invalidateQueries` 的情况**

- 你最在意正确性和可维护性
- 这是列表、分页、聚合、统计等复杂数据
- 服务端返回的不只是你眼前看到的字段
- 你不想自己手工维护很多缓存分支

这是最稳妥的默认选择。官方文档也把 mutation 后 invalidation 作为最标准、最常见的做法来介绍。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/query-invalidation?utm_source=chatgpt.com))

**优先用 `setQueryData` 的情况**

- mutation 已经返回了最新对象
- 你要更新的是单条详情，或者非常简单的列表局部
- 你明确知道如何不可变地改缓存
- 你想避免一次明显多余的请求

这是“我已经知道新答案”的场景。官方文档对它的推荐前提也正是“mutation 响应里已经有新对象”。([tanstack.dev](https://tanstack.dev/query/v5/docs/framework/react/guides/updates-from-mutation-responses?utm_source=chatgpt.com))

**考虑乐观更新的情况**

- 你特别在意交互即时感
- 用户能明显感知等待，例如点赞、勾选、删除、发送
- 你能接受并处理失败回滚
- 你愿意承担更高一点的状态复杂度

官方文档明确把它作为“在 mutation 完成前先更新 UI”的能力来讲，但同时也强调了失败和回滚问题。([tanstack.dev](https://tanstack.dev/query/v5/docs/framework/react/guides/optimistic-updates?utm_source=chatgpt.com))

对入门阶段，我给你的实际建议是：

**先把 `invalidateQueries` 用稳，再学 `setQueryData`，最后再把乐观更新用于真正值得即时反馈的场景。**

这样你的学习曲线会顺得多。

------

### 一个很常见的误区：不是“越少请求越高级”

很多初学者学到 `setQueryData` 和乐观更新后，会产生一种错觉：

> 能不 refetch 就不 refetch，
> 能自己改缓存就说明写得更高级。

这其实不对。

TanStack Query 官方在讲 invalidation 时就专门强调过，它的设计并不是让你去维护一个复杂的规范化本地缓存，而是鼓励你使用**有针对性的失效、后台重取，以及必要时的原子更新**。([TanStack](https://tanstack.com.cn/query/latest/docs/framework/react/guides/query-invalidation?utm_source=chatgpt.com))

也就是说，**少请求不是唯一目标**。
更重要的是：

- 正确
- 易维护
- 与服务端真实状态一致
- 团队里别人也能看懂

很多时候，一次清晰的 invalidation 比一段聪明但脆弱的手工缓存更新更好。

------

### 本章小结

这一章我们把 mutation 之后最关键的“同步策略”讲清楚了：

- `invalidateQueries` 适合在你明确知道查询旧了，但希望以服务端结果为准时使用；它会把查询标记为 stale，并让活跃查询后台重取。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/query-invalidation?utm_source=chatgpt.com))
- `setQueryData` 适合 mutation 已经返回了最新对象的场景，可以立即更新缓存，避免额外网络请求，但要注意不可变更新。([tanstack.dev](https://tanstack.dev/query/v5/docs/framework/react/guides/updates-from-mutation-responses?utm_source=chatgpt.com))
- 乐观更新适合对即时反馈要求高的交互，可以先更新 UI 或缓存，再在失败时回滚、最终和服务端对齐。([tanstack.dev](https://tanstack.dev/query/v5/docs/framework/react/guides/optimistic-updates?utm_source=chatgpt.com))

到这里，你已经不只是会“新增、修改、删除”，而是开始会思考：

- 改完之后哪些数据该同步
- 到底该重新获取，还是直接改缓存
- 什么场景值得为了体验去做乐观更新

下一章我们就进入更接近真实项目的使用模式：
**分页、无限滚动、依赖查询、并行查询。**

## 第 9 章：真实项目里的常见模式：分页、无限滚动、依赖查询、并行查询

前面我们已经把最基础的“读”和“写”跑通了。接下来要进入更接近真实业务的场景：**一个页面往往不只是“查一次数据然后渲染出来”**，而是会出现分页、加载更多、先查 A 再查 B、同时查多份数据这些模式。

这一章的重点不是再学一批新名词，而是把前面已经学过的 Query 思维，放进更真实的页面结构里。TanStack Query 官方也把分页查询、无限查询、依赖查询、并行查询单独作为常见模式来讲，这说明它们不是边角功能，而是日常使用中的主力场景。([TanStack](https://tanstack.com/query/v5/docs/framework/react/guides/parallel-queries))

### 分页查询：页码一变，查询身份也要跟着变

先看最常见的列表分页。

很多初学者会把分页理解成“同一个列表，换个参数重新请求”。这个理解只对了一半。
在 TanStack Query 里，更准确的理解是：

**第 1 页、第 2 页、第 3 页，本质上是不同的查询身份。**

所以页码必须进入 `queryKey`。

```tsx
import React from 'react'
import {
  keepPreviousData,
  useQuery,
} from '@tanstack/react-query'

type Project = {
  id: number
  name: string
}

type ProjectPage = {
  items: Project[]
  hasMore: boolean
}

async function fetchProjects(page: number): Promise<ProjectPage> {
  const res = await fetch(`/api/projects?page=${page}`)

  if (!res.ok) {
    throw new Error('获取项目列表失败')
  }

  return res.json()
}

export default function ProjectListPage() {
  const [page, setPage] = React.useState(1)

  const query = useQuery({
    queryKey: ['projects', page],
    queryFn: () => fetchProjects(page),
    placeholderData: keepPreviousData,
  })

  if (query.isPending) {
    return <div>列表首次加载中...</div>
  }

  if (query.error instanceof Error) {
    return <div>列表加载失败：{query.error.message}</div>
  }

  return (
    <div>
      <h1>项目列表</h1>

      <ul>
        {query.data.items.map(project => (
          <li key={project.id}>{project.name}</li>
        ))}
      </ul>

      <div style={{ display: 'flex', gap: 8 }}>
        <button
          onClick={() => setPage(p => Math.max(1, p - 1))}
          disabled={page === 1 || query.isFetching}
        >
          上一页
        </button>

        <span>
          第 {page} 页 {query.isFetching ? '（后台切页中）' : ''}
        </span>

        <button
          onClick={() => {
            if (!query.isPlaceholderData && query.data.hasMore) {
              setPage(p => p + 1)
            }
          }}
          disabled={query.isPlaceholderData || !query.data.hasMore}
        >
          下一页
        </button>
      </div>
    </div>
  )
}
```

TanStack Query 官方在分页查询里给出的核心建议非常明确：把页码放进 `queryKey`，并且可以结合 `placeholderData: keepPreviousData` 保留上一页结果，从而避免页码切换时界面在成功态和加载态之间来回跳。官方示例还会配合 `isPlaceholderData` 来判断当前是不是暂时沿用上一页数据。([TanStack](https://tanstack.com/query/v5/docs/framework/react/guides/paginated-queries))

**这段代码在做什么**
它实现了一个最基础的页码分页列表。页码一变化，`queryKey` 就从 `['projects', 1]` 变成 `['projects', 2]`，所以 TanStack Query 会把它们当成两份不同的分页结果来管理。

**关键逻辑是什么**
关键有两层。

第一层是：

```tsx
queryKey: ['projects', page]
```

这告诉缓存系统，“当前查的是哪一页”本身就是数据身份的一部分。

第二层是：

```tsx
placeholderData: keepPreviousData
```

这表示切到下一页时，不要立刻把页面清空，而是先暂时保留上一页结果，等新页真正返回后再替换。官方分页指南把它称为改善分页体验的重要方式。([TanStack](https://tanstack.com/query/v5/docs/framework/react/guides/paginated-queries))

**为什么这样写**
因为纯分页最容易出现的体验问题就是“翻页闪一下”。
用户点击下一页后，如果旧内容立刻消失、页面变回一大块 loading，体验会很生硬。保留上一页数据再平滑切换，通常更自然。

**运行结果或预期现象**
首次进入页面时会正常加载。点击“下一页”时，旧数据会短暂保留，同时后台请求新页；等新页返回后，列表再更新成真正的下一页内容。

**初学者容易犯什么错**

- 页码变了，但 `queryKey` 没带页码，导致所有页共用一份缓存
- 翻页时直接整页 loading，忽略了 `placeholderData`
- 没理解 `isPlaceholderData`，在“临时旧数据阶段”就继续盲目翻下一页

这里你可以先记一句很实用的话：

**分页不是一份列表换参数，而是一组“按页区分身份的查询”。**

------

### 无限滚动：不是“页码翻页”，而是“把多页结果接起来”

分页和无限滚动看起来都像“继续拿下一批数据”，但它们的组织方式不一样。

分页更像：

- 当前只看一页
- 页码切换时，界面替换成新页

无限滚动更像：

- 先拿第一页
- 再拿第二页
- 再把第二页接到第一页下面
- 直到没有更多为止

这种场景官方推荐使用 `useInfiniteQuery`。它的关键配置是：

- `initialPageParam`
- `getNextPageParam`
- `fetchNextPage`
- `hasNextPage`

也就是：从哪里开始、下一页参数怎么推导、怎么触发加载更多、现在还有没有下一页。([TanStack](https://tanstack.com/query/v5/docs/framework/react/guides/infinite-queries))

```tsx
import { useInfiniteQuery } from '@tanstack/react-query'

type Project = {
  id: number
  name: string
}

type ProjectCursorPage = {
  items: Project[]
  nextCursor?: number
}

async function fetchProjectPages({
  pageParam,
}: {
  pageParam: number
}): Promise<ProjectCursorPage> {
  const res = await fetch(`/api/projects?cursor=${pageParam}`)

  if (!res.ok) {
    throw new Error('获取项目分页失败')
  }

  return res.json()
}

export default function InfiniteProjectList() {
  const query = useInfiniteQuery({
    queryKey: ['projects-infinite'],
    queryFn: ({ pageParam }) => fetchProjectPages({ pageParam }),
    initialPageParam: 0,
    getNextPageParam: lastPage => lastPage.nextCursor,
  })

  if (query.isPending) {
    return <div>列表首次加载中...</div>
  }

  if (query.error instanceof Error) {
    return <div>列表加载失败：{query.error.message}</div>
  }

  return (
    <div>
      <h1>项目列表（加载更多）</h1>

      {query.data.pages.map((page, pageIndex) => (
        <ul key={pageIndex}>
          {page.items.map(project => (
            <li key={project.id}>{project.name}</li>
          ))}
        </ul>
      ))}

      <button
        onClick={() => query.fetchNextPage()}
        disabled={!query.hasNextPage || query.isFetchingNextPage}
      >
        {query.isFetchingNextPage
          ? '加载更多中...'
          : query.hasNextPage
            ? '加载更多'
            : '没有更多了'}
      </button>

      {query.isFetching && !query.isFetchingNextPage && (
        <p>后台同步中...</p>
      )}
    </div>
  )
}
```

官方无限查询指南给出的核心结构就是：`useInfiniteQuery` 接收 `initialPageParam` 与 `getNextPageParam`，结果中会有 `data.pages`、`fetchNextPage`、`hasNextPage`、`isFetchingNextPage` 等字段；当 API 不直接返回 cursor 时，也可以利用当前 `pageParam` 自己推导下一页参数。([TanStack](https://tanstack.com/query/v5/docs/framework/react/guides/infinite-queries))

**这段代码在做什么**
它先加载第一页，然后用户点击“加载更多”时再拿下一页，并把后续结果继续追加展示。

**关键逻辑是什么**
关键不是“再发一次请求”，而是**无限查询的数据结构不再是单页对象，而是 `pages` 数组**。
你现在拿到的不是一份列表，而是“多页结果的集合”。

另外，`getNextPageParam` 很关键。
它告诉 TanStack Query：这次请求结束后，下一次该用什么参数去拿下一页。

**为什么这样写**
因为无限滚动本质上是“顺着一条数据流不断往后取”，而不是“在多个互斥页面之间来回切换”。
所以它更适合用“页集合”的思维来管理，而不是普通 `useQuery` 的单页替换思维。

**运行结果或预期现象**
首次进入页面时显示第一页内容。点击“加载更多”后，第二页会追加到第一页下面；如果还有更多，按钮可继续点；如果没有更多，则按钮变成“没有更多了”。

**初学者容易犯什么错**

- 还按普通 `useQuery` 的思路写无限滚动，结果自己手动维护一堆数组拼接逻辑
- 忘记设置 `initialPageParam`
- 没有正确实现 `getNextPageParam`
- 把 `isFetching` 和 `isFetchingNextPage` 混为一谈，导致“后台同步中”和“加载下一页中”提示混乱

这里有个特别重要的直觉：

**分页是“当前看哪一页”，无限滚动是“我已经累积了哪些页”。**

------

### 依赖查询：先拿到前置结果，再决定下一步能不能查

依赖查询适合这种情况：

- 先根据邮箱查用户
- 再根据用户 id 查项目
- 先查订单
- 再根据订单里的商品 id 查商品详情

也就是说，**第二个查询不是一开始就能跑，它依赖第一个查询的结果。**

这时官方推荐的方式不是去破坏 Hook 规则，而是继续正常声明第二个查询，再用 `enabled` 控制它什么时候真正开始执行。官方依赖查询指南给出的典型例子就是先查用户、再查用户项目；并明确写出在依赖值还没准备好时，第二个查询会处于 `status: 'pending'`、`fetchStatus: 'idle'`，等条件满足后才进入 `fetching`。([TanStack](https://tanstack.com/query/v5/docs/framework/react/guides/dependent-queries))

```tsx
import { useQuery } from '@tanstack/react-query'

type User = {
  id: number
  name: string
}

type Project = {
  id: number
  name: string
}

async function fetchUserByEmail(email: string): Promise<User> {
  const res = await fetch(`/api/users/by-email?email=${encodeURIComponent(email)}`)

  if (!res.ok) {
    throw new Error('获取用户失败')
  }

  return res.json()
}

async function fetchProjectsByUserId(userId: number): Promise<Project[]> {
  const res = await fetch(`/api/projects?userId=${userId}`)

  if (!res.ok) {
    throw new Error('获取项目失败')
  }

  return res.json()
}

export default function UserProjectsByEmail({
  email,
}: {
  email: string
}) {
  const userQuery = useQuery({
    queryKey: ['user', email],
    queryFn: () => fetchUserByEmail(email),
  })

  const userId = userQuery.data?.id

  const projectsQuery = useQuery({
    queryKey: ['projects', userId],
    queryFn: () => fetchProjectsByUserId(userId as number),
    enabled: !!userId,
  })

  if (userQuery.isPending) {
    return <div>正在查找用户...</div>
  }

  if (userQuery.error instanceof Error) {
    return <div>用户加载失败：{userQuery.error.message}</div>
  }

  if (projectsQuery.isPending) {
    return <div>正在加载该用户的项目...</div>
  }

  if (projectsQuery.error instanceof Error) {
    return <div>项目加载失败：{projectsQuery.error.message}</div>
  }

  return (
    <div>
      <h1>{userQuery.data.name} 的项目</h1>
      <ul>
        {projectsQuery.data?.map(project => (
          <li key={project.id}>{project.name}</li>
        ))}
      </ul>
    </div>
  )
}
```

**这段代码在做什么**
它先根据邮箱查询用户，再根据用户 id 查询项目列表。
在用户 id 还没有拿到之前，项目查询虽然已经被声明出来了，但不会真正执行。

**关键逻辑是什么**
关键是：

```tsx
enabled: !!userId
```

它不是在控制按钮，也不是在控制渲染，而是在控制“这份查询是否已经具备执行条件”。
这正是前面第 5 章讲 `enabled` 时埋下的那条线：不是“禁用查询”，而是“条件还没成熟”。官方文档对依赖查询也是这个思路。([TanStack](https://tanstack.com/query/v5/docs/framework/react/guides/dependent-queries))

**为什么这样写**
因为 Hook 不能按条件调用。
你不能写成“如果有 userId 才调用 `useQuery`”，那会破坏 React Hook 规则。更自然的方式是：始终声明它，但把执行时机交给 `enabled`。

**运行结果或预期现象**
页面会先请求用户；用户拿到后，项目查询才开始真正获取。
在这之前，项目查询是“待命状态”，不是失败，也不是已成功。

**初学者容易犯什么错**

- 把第二个 `useQuery` 放进 `if (userId)` 里面
- 不用 `enabled`，直接让第二个请求带着 `undefined` 去请求
- 看到项目查询一开始也是 pending，就误以为哪里写错了

这里你可以把依赖查询理解成：

**查询不是只能“立刻执行”或“永远不执行”，它也可以“先声明，等条件成熟再执行”。**

------

### 并行查询：几份互不依赖的数据，尽量一起拿

很多真实页面在首屏时需要的不止一份数据。比如一个仪表盘页面可能同时需要：

- 当前用户信息
- 团队信息
- 项目概览
- 通知列表

如果这些查询彼此没有依赖关系，就不应该一个接一个串着查，而应该并行查。

官方并行查询指南把它分成两种情况：

- **固定数量的并行查询**：直接把多个 `useQuery` 并排写在组件里
- **动态数量的并行查询**：使用 `useQueries`

同时文档也提醒：如果你使用的是 Suspense 模式，简单把多个查询并排写在同一个组件里并不能得到同样的并行效果，因为第一个查询抛出的 promise 会先让组件挂起；这种情况下更适合 `useSuspenseQueries` 或其他拆分方式。([TanStack](https://tanstack.com/query/v5/docs/framework/react/guides/parallel-queries))

先看固定数量的并行查询。

```tsx
import { useQuery } from '@tanstack/react-query'

async function fetchUsers() {
  const res = await fetch('/api/users')
  if (!res.ok) throw new Error('获取用户失败')
  return res.json()
}

async function fetchTeams() {
  const res = await fetch('/api/teams')
  if (!res.ok) throw new Error('获取团队失败')
  return res.json()
}

async function fetchProjects() {
  const res = await fetch('/api/projects')
  if (!res.ok) throw new Error('获取项目失败')
  return res.json()
}

export default function DashboardPage() {
  const usersQuery = useQuery({
    queryKey: ['users'],
    queryFn: fetchUsers,
  })

  const teamsQuery = useQuery({
    queryKey: ['teams'],
    queryFn: fetchTeams,
  })

  const projectsQuery = useQuery({
    queryKey: ['projects'],
    queryFn: fetchProjects,
  })

  const isPending =
    usersQuery.isPending || teamsQuery.isPending || projectsQuery.isPending

  const error =
    usersQuery.error || teamsQuery.error || projectsQuery.error

  if (isPending) {
    return <div>仪表盘加载中...</div>
  }

  if (error instanceof Error) {
    return <div>加载失败：{error.message}</div>
  }

  return (
    <div>
      <p>用户数：{usersQuery.data.length}</p>
      <p>团队数：{teamsQuery.data.length}</p>
      <p>项目数：{projectsQuery.data.length}</p>
    </div>
  )
}
```

**这段代码在做什么**
它同时声明了三份互不依赖的查询。因为它们没有前后依赖，所以可以并行开始执行。

**关键逻辑是什么**
这里没有什么隐藏技巧。
官方文档对固定数量并行查询的建议甚至很直接：数量不变时，直接把多个 `useQuery` 或 `useInfiniteQuery` 并排写出来就行。([TanStack](https://tanstack.com/query/v5/docs/framework/react/guides/parallel-queries))

**为什么这样写**
因为串行会平白增加等待时间。
如果三份数据互不依赖，就让它们同时去拿，页面整体速度通常更好。

**运行结果或预期现象**
页面会同时发起三次查询，而不是“用户查完再查团队，再查项目”。

**初学者容易犯什么错**

- 习惯性把彼此无关的数据查成串行流程
- 统一 loading 时写得太粗糙，导致某一块失败把全部信息都吞掉
- 后面切到 Suspense 模式时，忘了同一组件中的并排查询有额外注意点

------

### 动态并行查询：当查询数量会变，用 `useQueries`

如果并行查询的数量不是固定的，而是“根据当前数据动态变化”，就不能再机械地写多个 `useQuery` 了。

最典型的例子：

- 先有一个用户 id 列表
- 再为每个用户拉详情
- 用户数量是不确定的

这时官方推荐用 `useQueries`。文档明确说明：如果需要执行的查询数量会随着渲染变化，手写多个 Hook 会违反 Hook 规则；这时应使用 `useQueries`，它接收一个 `queries` 数组并返回一组查询结果。([TanStack](https://tanstack.com/query/v5/docs/framework/react/guides/parallel-queries))

```tsx
import { useQueries } from '@tanstack/react-query'

type User = {
  id: number
  name: string
}

async function fetchUserById(userId: number): Promise<User> {
  const res = await fetch(`/api/users/${userId}`)

  if (!res.ok) {
    throw new Error(`获取用户 ${userId} 失败`)
  }

  return res.json()
}

export default function UserCards({
  userIds,
}: {
  userIds: number[]
}) {
  const userQueries = useQueries({
    queries: userIds.map(userId => ({
      queryKey: ['user', userId],
      queryFn: () => fetchUserById(userId),
    })),
  })

  const isPending = userQueries.some(query => query.isPending)
  const firstError = userQueries.find(
    query => query.error instanceof Error
  )?.error

  if (isPending) {
    return <div>用户卡片加载中...</div>
  }

  if (firstError instanceof Error) {
    return <div>有用户加载失败：{firstError.message}</div>
  }

  return (
    <div>
      {userQueries.map((query, index) => (
        <div key={userIds[index]}>
          <h3>{query.data?.name}</h3>
          <p>ID: {query.data?.id}</p>
        </div>
      ))}
    </div>
  )
}
```

**这段代码在做什么**
它根据传入的 `userIds` 动态创建多份查询，并并行获取每个用户的详情。

**关键逻辑是什么**
关键是查询数量不再是写死的，而是来自 `userIds.map(...)`。
如果你硬要写成多个 `useQuery`，数量变化时就会违反 Hook 规则；`useQueries` 就是专门处理这种“动态并行”的。官方文档正是这样解释它的使用场景。([TanStack](https://tanstack.com/query/v5/docs/framework/react/guides/parallel-queries))

**为什么这样写**
因为 React Hook 要求调用顺序稳定。
当查询数量本身会变时，唯一自然的做法就是把它们收进一个统一的 `useQueries` 调用里。

**运行结果或预期现象**
会根据 `userIds` 的数量并行发起对应数量的查询，并返回一个同顺序的结果数组。

**初学者容易犯什么错**

- 在 `map` 里面直接写 `useQuery`
- 动态数量查询还继续走手写多个 Hook 的思路
- 对 `useQueries` 返回值理解成单个对象，而不是结果数组

这里你可以记成一句很好用的话：

**固定数量并行：多个 `useQuery` 并排写。
动态数量并行：`useQueries`。**

------

### 这一章最容易混淆的地方：分页、无限滚动、依赖、并行，不是四个零散技巧

学到这里，很多人会把这一章看成“4 个常见例题”。
其实更好的理解方式是：

- **分页**：同类数据，按参数切换身份
- **无限滚动**：同类数据，按页不断累积
- **依赖查询**：后一个查询要等前一个条件成熟
- **并行查询**：多份互不依赖的数据同时获取

也就是说，这四种模式的区别不在 API 名字，而在于：

**数据之间到底是什么关系。**

你以后遇到真实需求时，先别急着想“该用哪个 Hook”，而是先问自己：

- 这是同一类数据的不同页吗？
- 这是页的累积吗？
- 这是前后依赖吗？
- 还是几份完全独立的数据？

只要关系看对了，Hook 选择通常就不难了。

------

### 本章小结

这一章我们把四种最常见的真实项目模式串起来了：

- 分页查询要把页码这类参数放进 `queryKey`；在 v5 里可以配合 `placeholderData: keepPreviousData` 减少切页闪动。([TanStack](https://tanstack.com/query/v5/docs/framework/react/guides/paginated-queries))
- 无限滚动适合用 `useInfiniteQuery`；它围绕 `initialPageParam`、`getNextPageParam`、`fetchNextPage`、`hasNextPage` 组织多页结果。([TanStack](https://tanstack.com/query/v5/docs/framework/react/guides/infinite-queries))
- 依赖查询的核心是 `enabled`；第二个查询可以先声明，等依赖值准备好后再真正执行。([TanStack](https://tanstack.com/query/v5/docs/framework/react/guides/dependent-queries))
- 固定数量的并行查询可以直接把多个 `useQuery` 并排写；动态数量时更适合 `useQueries`。([TanStack](https://tanstack.com/query/v5/docs/framework/react/guides/parallel-queries))

到这里，你已经能覆盖很多真实页面了。
但越接近真实项目，越容易开始踩坑：key 写得不稳、状态理解错、改完数据没同步、把 TanStack Query 当万能全局状态库用……

下一章我们就专门把这些高频误区和排错思路讲透。

## 第 10 章：常见误区与排错：为什么它和我想的不一样

到这一章，你其实已经会用 TanStack Query 了：

- 会写 `useQuery`
- 会写 `useMutation`
- 知道缓存、失效、重取的大方向
- 也能处理分页、依赖查询、并行查询

但真实项目里，很多“明明照着写了却结果不对”的问题，恰恰就出在这一阶段。

这一章不再按“新功能”来讲，而是按“高频误区”来讲。你会发现，很多 Bug 不是 API 不会用，而是**脑子里对数据身份、查询状态、缓存同步的理解还差半步**。

### 误区一：`queryKey` 写得太随意，最后缓存串数据

这是最常见、也最值得优先检查的一类问题。

很多初学者一开始会这样写：

```tsx
function UserDetail({ userId }: { userId: number }) {
  const query = useQuery({
    queryKey: ['user'],
    queryFn: () => fetch(`/api/users/${userId}`).then(res => res.json()),
  })

  return <div>{query.data?.name}</div>
}
```

这段代码看起来能跑，但它埋了一个很大的坑：

- 用户 1 的详情和用户 2 的详情
- 在缓存系统眼里，居然都是 `['user']`

而 Query Key 本来就是用来唯一标识一份查询数据的；如果查询函数依赖某个变量，这个变量就应该进入 key。([TanStack](https://tanstack.com.cn/query/latest/docs/framework/react/guides/queries?utm_source=chatgpt.com))

正确写法应该是：

```tsx
function UserDetail({ userId }: { userId: number }) {
  const query = useQuery({
    queryKey: ['user', userId],
    queryFn: () => fetch(`/api/users/${userId}`).then(res => res.json()),
  })

  if (query.isPending) {
    return <div>加载中...</div>
  }

  if (query.error instanceof Error) {
    return <div>加载失败：{query.error.message}</div>
  }

  return <div>{query.data.name}</div>
}
```

**这段代码在做什么**
它把“当前是哪一个用户”明确放进了查询身份里。

**关键逻辑是什么**
不是“请求地址里有 `userId` 就够了”，而是“缓存系统必须也知道 `userId` 是这份数据身份的一部分”。

**为什么这样写**
因为 TanStack Query 管理的是“查询数据”，不是“某次函数调用”。
它判断是不是同一份缓存，靠的是 `queryKey`，不是你闭包里用了什么变量。([TanStack](https://tanstack.com.cn/query/latest/docs/framework/react/guides/queries?utm_source=chatgpt.com))

**运行结果或预期现象**
切换不同 `userId` 时，会命中各自独立的详情缓存，而不是互相覆盖。

**初学者容易犯什么错**

- 所有列表都写成 `['list']`
- 所有详情都写成 `['detail']`
- `queryFn` 依赖了 `page`、`keyword`、`userId`，但 key 没带这些变量
- key 结构没有层次，后面做失效同步时很难精确控制

这一类问题的排查思路很简单：
**只要发现“数据好像串了”“切换条件后显示不对”“怎么像命中了别人的缓存”，先查 key。**

------

### 误区二：把 `staleTime` 和 `gcTime` 混成一回事

这个误区几乎人人都会踩一次。

很多人会这样理解：

- `staleTime` = 缓存多久后删除
- `gcTime` = 多久后重新请求

但这两个理解都不对。

官方默认行为里，查询数据默认会被视为 stale；`staleTime` 控制的是“多久之内算 fresh”，而 inactive 查询默认会在 5 分钟后被垃圾回收，这才是 `gcTime` 在控制的事。([TanStack](https://tanstack.dev/query/latest/docs/framework/react/guides/important-defaults?utm_source=chatgpt.com))

先看一段代码：

```tsx
const query = useQuery({
  queryKey: ['profile'],
  queryFn: fetchProfile,
  staleTime: 2 * 60 * 1000,
  gcTime: 10 * 60 * 1000,
})
```

这段配置的意思不是：

- 2 分钟后删除缓存
- 10 分钟后刷新一次

真正的意思是：

- **前 2 分钟**：这份数据被视为 fresh，通常不会因为一些默认时机而频繁重取
- **没人用了以后**：即使已经 inactive，缓存仍可继续保留 10 分钟
- **超过 10 分钟且无人再使用**：才可能被垃圾回收

**这段代码在做什么**
它把“新鲜度”和“缓存保留时间”分别配置了。

**关键逻辑是什么**
`staleTime` 解决“新不新”，`gcTime` 解决“删不删”。

**为什么这样写**
因为一份数据完全可能：

- 已经过期，但缓存还在
- 没人在用，但缓存还没删
- 仍在缓存中，同时下次重新挂载时又触发后台重取

这些情况并不矛盾。

**运行结果或预期现象**
在 2 分钟内返回同一查询时，更容易直接使用 fresh 数据；如果组件卸载了，只要 10 分钟内重新回来，仍然可能先看到旧缓存再后台同步。

**初学者容易犯什么错**

- 看到“过期”就以为缓存没了
- 把 `gcTime` 当成轮询时间
- 为了“防止重复请求”，盲目把 `staleTime` 设得特别长

排查这类问题时，你最好先问自己两个问题：

- 我现在困惑的是“为什么它又请求了”？
- 还是“为什么它明明没人用了还没消失”？

前者优先看 `staleTime` 和自动重取时机。
后者优先看 `gcTime` 和是否真的已经 inactive。

------

### 误区三：把 `isPending`、`isFetching`、`isError` 理解乱了，页面状态就会乱

这一类问题最典型的表现是：

- 页面明明已经有旧数据了，却又整页白屏 loading
- 只是后台刷新一下，界面却抖动得像首次进入
- 用户看到“加载中...”和已有内容同时出现，完全看不懂

官方查询状态说明里，一个非常关键的区分是：

- `isPending` 更偏向“还没有可用数据”
- `isFetching` 表示“查询函数当前正在运行”，它可以出现在首次加载，也可以出现在成功后的后台重取阶段。([TanStack](https://tanstack.com.cn/query/latest/docs/framework/react/guides/queries?utm_source=chatgpt.com))

来看一个错误示例：

```tsx
function RepoPage() {
  const query = useQuery({
    queryKey: ['repo'],
    queryFn: fetchRepo,
  })

  if (query.isFetching) {
    return <div>加载中...</div>
  }

  if (query.error instanceof Error) {
    return <div>出错了：{query.error.message}</div>
  }

  return <div>{query.data.full_name}</div>
}
```

这段代码的问题在于：
它把所有“正在获取”的情况都当成了“页面没有内容”。

更稳妥的写法应该是：

```tsx
function RepoPage() {
  const query = useQuery({
    queryKey: ['repo'],
    queryFn: fetchRepo,
  })

  if (query.isPending) {
    return <div>首次加载中...</div>
  }

  if (query.error instanceof Error) {
    return <div>出错了：{query.error.message}</div>
  }

  return (
    <div>
      <h1>{query.data.full_name}</h1>
      <p>{query.isFetching ? '后台更新中...' : '数据已同步'}</p>
    </div>
  )
}
```

**这段代码在做什么**
它把“首次还没拿到数据”和“已有数据但正在后台刷新”分开处理。

**关键逻辑是什么**
`isPending` 适合控制“整页首次等待”；
`isFetching` 更适合在已有内容存在时，显示轻量级刷新提示。([TanStack](https://tanstack.com.cn/query/latest/docs/framework/react/guides/queries?utm_source=chatgpt.com))

**为什么这样写**
因为这两种用户体验完全不同：

- 没数据时，用户确实需要等
- 有旧数据时，用户通常更希望先继续看内容，而不是整页闪白

**运行结果或预期现象**
首次进入页面时会显示完整 loading；后续后台同步时，页面内容保留，只在局部提示“更新中”。

**初学者容易犯什么错**

- 只要 `isFetching` 为真，就整页 loading
- 用一堆可选链逃避状态判断，但没有真正设计状态
- 明明已经有 `data` 了，还把页面当成“空态”处理

你以后只要看到“页面抖”“切回来总闪”“背景刷新把内容顶掉”，优先检查这里。

------

### 误区四：Mutation 成功了，却没有让相关 Query 同步

这个问题在前两章我们已经多次碰到，但它确实值得单独拎出来。

最常见的现象是：

- 新增成功了，但列表没变化
- 删除成功了，但页面上这条还在
- 编辑成功了，但详情页和列表页内容不一致

原因通常不是 mutation 没成功，而是**mutation 和 query 根本不是一条自动联动的线**。

官方关于 mutation 后同步的建议很明确：当 mutation 成功后，往往需要让相关查询失效，或者根据 mutation 返回值直接更新缓存。([TanStack](https://tanstack.com.cn/query/latest/docs/framework/react/guides/updates-from-mutation-responses?utm_source=chatgpt.com))

先看一个“能提交，但不会同步”的写法：

```tsx
function TodoPage() {
  const todosQuery = useQuery({
    queryKey: ['todos'],
    queryFn: fetchTodos,
  })

  const createTodoMutation = useMutation({
    mutationFn: createTodo,
  })

  return (
    <div>
      <button onClick={() => createTodoMutation.mutate({ title: '新待办' })}>
        新增
      </button>

      <ul>
        {todosQuery.data?.map(todo => (
          <li key={todo.id}>{todo.title}</li>
        ))}
      </ul>
    </div>
  )
}
```

这段代码的问题不是“写错了”，而是“写到一半就停了”。

更完整的写法应该明确同步策略：

```tsx
function TodoPage() {
  const queryClient = useQueryClient()

  const todosQuery = useQuery({
    queryKey: ['todos'],
    queryFn: fetchTodos,
  })

  const createTodoMutation = useMutation({
    mutationFn: createTodo,
    onSuccess: async () => {
      await queryClient.invalidateQueries({ queryKey: ['todos'] })
    },
  })

  if (todosQuery.isPending) {
    return <div>列表加载中...</div>
  }

  if (todosQuery.error instanceof Error) {
    return <div>列表加载失败：{todosQuery.error.message}</div>
  }

  return (
    <div>
      <button
        onClick={() => createTodoMutation.mutate({ title: '新待办' })}
        disabled={createTodoMutation.isPending}
      >
        {createTodoMutation.isPending ? '提交中...' : '新增'}
      </button>

      <ul>
        {todosQuery.data.map(todo => (
          <li key={todo.id}>{todo.title}</li>
        ))}
      </ul>
    </div>
  )
}
```

**这段代码在做什么**
新增成功后，把 `['todos']` 这份查询标记为 stale，并让活跃页面重新同步。

**关键逻辑是什么**
Mutation 负责“改”，Query 负责“展示”。
所以改完之后要不要同步、同步哪些查询，必须显式表达。

**为什么这样写**
因为系统不会自动猜：

- 哪些列表受影响
- 哪些详情受影响
- 哪些统计数字也该更新

**运行结果或预期现象**
点击新增成功后，待办列表会自动更新，而不是停留在旧结果。

**初学者容易犯什么错**

- 以为 mutation 成功后列表一定会自动变
- 所有情况都只会 `invalidateQueries`，却不知道详情更新有时更适合 `setQueryData`
- 失效 key 太宽，导致一大堆不相关查询也一起动了

这里最实用的排查问题是：

**这次写操作，影响了哪些查询？我有没有把它们同步到位？**

------

### 误区五：把 TanStack Query 当成万能全局状态库

这是一个会随着项目变大越来越明显的问题。

很多人刚用上 TanStack Query，会很喜欢它这种“数据统一管理”的感觉，于是慢慢开始想把所有状态都交给它：

- 弹窗开关
- 当前 tab
- 搜索框输入值
- 表单临时内容
- 菜单是否展开

这通常会越写越绕。

因为 TanStack Query 最擅长的是**服务器状态**，也就是：

- 来自服务端
- 需要缓存
- 需要同步
- 可能过期
- 可能被多个页面共享

而不是：

- 本地 UI 小状态
- 表单临时草稿
- 鼠标悬停
- 折叠展开
- 当前输入中的文本

看一个不太合适的写法：

```tsx
function SearchPanel() {
  const [keyword, setKeyword] = React.useState('')

  const query = useQuery({
    queryKey: ['ui-keyword'],
    queryFn: async () => keyword,
  })

  return (
    <input
      value={query.data ?? ''}
      onChange={e => setKeyword(e.target.value)}
    />
  )
}
```

这个例子故意有点夸张，但它能说明问题：
**不是“能塞进 Query”就说明“应该塞进 Query”。**

更自然的写法是：

```tsx
function SearchPanel() {
  const [keyword, setKeyword] = React.useState('')

  return (
    <input
      value={keyword}
      onChange={e => setKeyword(e.target.value)}
    />
  )
}
```

而当你真正需要查询时，再把这个本地状态作为查询条件传给 Query：

```tsx
function ProductPage() {
  const [keyword, setKeyword] = React.useState('')

  const query = useQuery({
    queryKey: ['products', keyword],
    queryFn: () => fetchProducts(keyword),
    enabled: !!keyword,
  })

  return (
    <div>
      <input
        value={keyword}
        onChange={e => setKeyword(e.target.value)}
        placeholder="搜索商品"
      />

      {query.isPending ? (
        <p>搜索中...</p>
      ) : (
        <ul>
          {query.data?.map(product => (
            <li key={product.id}>{product.name}</li>
          ))}
        </ul>
      )}
    </div>
  )
}
```

**这段代码在做什么**
它把“输入框当前值”保留在本地状态里，而把“基于这个值查询服务端商品列表”交给 TanStack Query。

**关键逻辑是什么**
本地输入状态和服务器查询结果，是两类不同的状态。

**为什么这样写**
因为职责一清晰：

- 输入框归 React 本地状态
- 远端商品结果归 TanStack Query

后面代码会更稳定，也更容易维护。

**运行结果或预期现象**
输入框负责收集关键词，查询负责拿远端结果，两者各司其职。

**初学者容易犯什么错**

- 见到“共享状态”就想用 Query 管一切
- 把本地 UI 状态和服务器状态混在一起
- 最后既不好调试，也不好命名

当你感觉“这状态怎么越来越怪、越来越不像查询”时，很可能就是边界放错了。

------

### 误区六：排错时只盯着请求代码，不看“数据身份”和“状态流”

很多 TanStack Query 问题，如果只盯着接口函数本身，很难查出来。

比如下面这些现象：

- 请求确实成功了，但页面没更新
- 页面有旧数据，却还显示 loading
- 切换参数后结果像没变
- 新增后列表数量没对上
- 某个区域明明不该刷新，却总在刷新

这些问题往往不是 `fetch` 写错，而是：

- Query Key 设计错了
- 状态判断错了
- 失效范围错了
- 同步策略选错了
- 对默认行为理解错了

所以比起“盯请求函数”，更有效的办法是按顺序排：

#### 第一步：先确认 Query Key

问自己：

- 这份数据到底是谁？
- 所有会影响结果的参数，都进 key 了吗？
- 这个 key 会不会和别的查询撞上？

#### 第二步：再确认当前是“没数据”还是“后台刷新”

问自己：

- 我该看 `isPending` 还是 `isFetching`？
- 现在是首次加载，还是已有旧数据后重取？
- 页面为什么闪，是不是把后台刷新当成首次 loading 了？

#### 第三步：如果是 mutation 后没更新，确认同步动作

问自己：

- 成功后有没有失效相关查询？
- 这次更适合 `invalidateQueries` 还是 `setQueryData`？
- 影响的到底是详情、列表，还是两者都有？

#### 第四步：确认默认行为是不是在起作用

默认情况下，查询数据会被视为 stale，stale 查询在新实例挂载、窗口重新聚焦、网络重连时都可能后台重取；失败查询默认还会重试 3 次。很多“怎么又请求了”“怎么报错慢半拍”的现象，本质上只是默认行为在工作。([TanStack](https://tanstack.dev/query/latest/docs/framework/react/guides/important-defaults?utm_source=chatgpt.com))

这个排查顺序比“到处加 `console.log`”更有用，因为它是在沿着 TanStack Query 的核心模型查问题。

------

### 给初学者的一套最实用排错清单

当你以后遇到问题时，可以按这个顺序快速过一遍：

1. **先看 key**
   这份数据的身份是不是描述完整了？
2. **再看状态判断**
   你区分清楚 `isPending` 和 `isFetching` 了吗？
3. **再看是不是默认重取**
   是不是窗口聚焦、重新挂载、网络重连触发了后台同步？
4. **如果是 mutation 后的问题，看同步策略**
   你失效了哪些查询？还是该直接改缓存？
5. **最后再看请求函数本身**
   只有前面这些都对了，才值得回到 API 细节里排查。

这套顺序的好处是：
它更符合 TanStack Query 的思维方式。你查的不是“某个请求为什么怪”，而是“这份服务器状态在系统里被怎么理解和管理”。

------

### 本章小结

这一章我们没有学新 API，但把最容易让初学者绊倒的地方集中讲清了：

- `queryKey` 不稳定，缓存就会串
- `staleTime` 和 `gcTime` 分别管“新不新”和“删不删”
- `isPending` 和 `isFetching` 不该混着用
- mutation 成功不等于 query 自动同步
- TanStack Query 擅长的是服务器状态，不是所有本地状态
- 排错时不要只盯请求函数，更要看数据身份、状态流和同步策略

到这里，你已经不只是“会用”，而是开始具备“出问题时知道该从哪里查”的能力了。

下一章我们就把视角再往工程实践拉一步：
**在真实项目里，Query Key 怎么组织，API 层、Hook 层、页面层怎么分工，怎样写得更稳、更适合长期维护。**

## 第 11 章：项目里怎么写得更稳：目录组织、封装、最佳实践

前一章我们集中解决了“为什么它和我想的不一样”。这一章再往前走一步：**即使你已经会写 Query 和 Mutation，如果项目结构混乱，后面仍然会越来越难维护。**

这一章不再讨论“某一个 API 怎么用”，而是讨论更贴近真实团队协作的问题：

- Query Key 到底怎么组织，后面才不容易乱
- 请求函数、业务 Hook、页面组件，分别该写什么
- 什么时候值得封装，什么时候只是把简单问题写复杂了
- 在团队里，怎样让 TanStack Query 的代码更稳定、更容易看懂

这一章的目标不是教你写“最高级”的结构，而是教你写**足够稳、足够清晰、适合长期维护**的结构。

### 为什么同样都会用，项目质量差距会这么大

刚开始学 TanStack Query 时，很多人都能写出这样的代码：

```tsx
function UserPage({ userId }: { userId: number }) {
  const userQuery = useQuery({
    queryKey: ['user', userId],
    queryFn: () => fetch(`/api/users/${userId}`).then(res => res.json()),
  })

  const updateMutation = useMutation({
    mutationFn: (input: { name: string }) =>
      fetch(`/api/users/${userId}`, {
        method: 'PATCH',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(input),
      }).then(res => res.json()),
    onSuccess: () => {
      // ...
    },
  })

  // ...
}
```

它不是不能跑，但当项目一大，问题就来了：

- 请求逻辑散在页面里，到处重复
- `queryKey` 写法不统一
- mutation 成功后的同步方式每个人都不一样
- 页面组件同时承担“取数据、改数据、拼参数、处理副作用、渲染 UI”
- 别人接手时，很难一眼看懂“哪一层负责什么”

所以工程实践的核心目标其实不是“封装越多越高级”，而是：

**把职责分开，让同类问题在项目里用同一种方式解决。**

你可以把这一章记成一句话：

> 会用 TanStack Query，是会写页面。
> 会组织 TanStack Query，才是会写项目。

------

### 先建立一个推荐分层：API 层、Query Hook 层、页面层

对初学者来说，最实用、也最容易长期维持的分层方式通常是三层：

- **API 层**：只负责和后端通信
- **Query / Mutation Hook 层**：只负责把 API 接进 TanStack Query
- **页面 / 组件层**：只负责组织页面交互和渲染

先看一个简单目录：

```text
src/
  api/
    users.ts
  queries/
    userKeys.ts
    useUserQueries.ts
    useUserMutations.ts
  pages/
    UserDetailPage.tsx
```

这种结构的好处是：

- 找请求函数时，知道去 `api/`
- 找 Query Key 规则时，知道去 `queries/`
- 找页面逻辑时，知道去 `pages/`

它不是唯一结构，但它对大多数中小型前端项目都足够清晰。

------

### API 层：只负责请求，不负责缓存，不负责页面反馈

先看 `api/users.ts`：

```tsx
export type User = {
  id: number
  name: string
  email: string
}

export type UpdateUserInput = {
  name: string
  email: string
}

export async function fetchUserById(userId: number): Promise<User> {
  const res = await fetch(`/api/users/${userId}`)

  if (!res.ok) {
    throw new Error('获取用户详情失败')
  }

  return res.json()
}

export async function updateUser(
  userId: number,
  input: UpdateUserInput
): Promise<User> {
  const res = await fetch(`/api/users/${userId}`, {
    method: 'PATCH',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify(input),
  })

  if (!res.ok) {
    throw new Error('更新用户失败')
  }

  return res.json()
}
```

**这段代码在做什么**
它只定义了两个纯请求函数：

- `fetchUserById`
- `updateUser`

它们都只做一件事：和服务端通信，然后返回结果。

**关键逻辑是什么**
API 层只回答两个问题：

- 请求怎么发
- 成功后返回什么数据

它不回答这些问题：

- 这份数据的 Query Key 是什么
- 是否要缓存
- 是否要失效
- 页面上要显示什么 loading
- 成功后要不要弹 toast

**为什么这样写**
因为一旦 API 层也开始关心缓存和页面行为，职责就会混乱。
后面同一个 API 可能会被多个页面、多个 Query、多个场景复用，如果它掺杂了页面逻辑，就会越来越难维护。

**运行结果或预期现象**
这些函数本身不会直接渲染任何东西，也不会自动接入 TanStack Query。它们只是“可被 Query 或 Mutation 使用的请求函数”。

**初学者容易犯什么错**

- 在 API 函数里直接调用 `queryClient`
- 在 API 层直接弹成功提示
- 在 API 层里夹带页面跳转、弹窗关闭这类 UI 行为
- 一个 API 函数里混入太多“只有某个页面才需要”的逻辑

你可以把 API 层理解成：
**它只负责向后端拿答案，不负责决定前端怎么管理这个答案。**

------

### Query Key 统一管理：别让 key 在项目里四处漂

如果项目稍微大一点，Query Key 最好不要在各个页面里随手现写。

因为一旦大家风格不统一，后面很容易出现这些问题：

- 同一类数据出现多个写法
- 失效时不知道到底该匹配哪个 key
- 列表、详情、筛选 key 没有层次
- 代码 review 时很难判断 key 是否稳定

一个很实用的做法是：**把 key 组织成工厂函数。**

例如 `queries/userKeys.ts`：

```tsx
export const userKeys = {
  all: ['users'] as const,
  lists: () => [...userKeys.all, 'list'] as const,
  list: (filters: { keyword?: string }) =>
    [...userKeys.lists(), filters] as const,
  details: () => [...userKeys.all, 'detail'] as const,
  detail: (userId: number) => [...userKeys.details(), userId] as const,
}
```

然后在 Query 里这样用：

```tsx
useQuery({
  queryKey: userKeys.detail(userId),
  queryFn: () => fetchUserById(userId),
})
```

失效时也这样用：

```tsx
queryClient.invalidateQueries({
  queryKey: userKeys.lists(),
})
```

**这段代码在做什么**
它把“用户相关的所有 key 规则”集中放在一个地方统一管理。

**关键逻辑是什么**
不是为了“写得高级”，而是为了让 key 有层次：

- `all`：用户相关全部
- `lists`：所有用户列表
- `list(filters)`：某个具体筛选条件下的用户列表
- `details`：所有用户详情
- `detail(userId)`：某个具体用户详情

这种层次一旦建立起来，后面你做失效、精确更新、排错时会非常舒服。

**为什么这样写**
因为 TanStack Query 的很多能力都依赖 key 的结构化设计：

- 缓存复用
- 精准失效
- 局部更新
- 排查问题

如果 key 完全没有结构，后面这些能力都很难用稳。

**运行结果或预期现象**
项目里所有和用户相关的查询会使用统一的 key 规则，页面之间不容易出现“其实是同一类数据却各写各的”情况。

**初学者容易犯什么错**

- 覺得 key 工厂“麻烦”，结果每个文件自己手写一套
- 把所有 key 都做得过于复杂，反而失去可读性
- key 命名没有层次，后面失效时只能写很粗的匹配

一个很好用的经验是：

**不是所有项目都必须有庞大的 key 工厂，但只要你发现同类 key 开始重复出现，就值得统一。**

------

### Hook 层：把“如何接入 TanStack Query”集中起来

API 层有了，Key 统一了，下一层就轮到 Query / Mutation Hook。

例如 `queries/useUserQueries.ts`：

```tsx
import { useQuery } from '@tanstack/react-query'
import { fetchUserById } from '../api/users'
import { userKeys } from './userKeys'

export function useUserDetail(userId: number) {
  return useQuery({
    queryKey: userKeys.detail(userId),
    queryFn: () => fetchUserById(userId),
    enabled: !!userId,
  })
}
```

再看 `queries/useUserMutations.ts`：

```tsx
import { useMutation, useQueryClient } from '@tanstack/react-query'
import { updateUser } from '../api/users'
import { userKeys } from './userKeys'

export function useUpdateUser(userId: number) {
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: (input: { name: string; email: string }) =>
      updateUser(userId, input),
    onSuccess: updatedUser => {
      queryClient.setQueryData(userKeys.detail(userId), updatedUser)
      queryClient.invalidateQueries({ queryKey: userKeys.lists() })
    },
  })
}
```

**这段代码在做什么**
它把“用户详情怎么查”“用户资料怎么更新并同步”封装成了可复用 Hook。

**关键逻辑是什么**
Hook 层负责的是：

- 选用哪个 API
- 用什么 key
- 配什么 `enabled`
- mutation 成功后怎么同步缓存

它不负责：

- 输入框怎么摆
- 按钮怎么排
- 成功后要不要跳转页面
- 当前组件要展示哪种 UI

**为什么这样写**
因为“接入 TanStack Query 的方式”本身就是项目中的一类重复问题。
如果每个页面都自己拼：

- key
- queryFn
- onSuccess
- invalidateQueries
- setQueryData

那同类逻辑会越来越散。

**运行结果或预期现象**
页面组件调用这些 Hook 时，不再需要关心底层 key 和请求细节，而是直接拿到一个“已经接好查询系统”的结果。

**初学者容易犯什么错**

- Hook 层只是简单转发，没提供任何实际价值
- 过早把所有 Query 都封装成 Hook，导致目录爆炸
- 一个 Hook 里塞太多页面专属逻辑，结果看起来像“半个页面”

这里有个判断标准很好用：

**如果一段 Query / Mutation 逻辑会在多个地方复用，或者你希望它的 key / 同步策略保持统一，就值得封装。**

------

### 页面层：少关心“怎么请求”，多关心“怎么组织交互”

有了 API 层和 Hook 层后，页面层应该变得明显更清爽。

来看 `pages/UserDetailPage.tsx`：

```tsx
import React from 'react'
import { useUserDetail } from '../queries/useUserQueries'
import { useUpdateUser } from '../queries/useUserMutations'

export default function UserDetailPage({ userId }: { userId: number }) {
  const userQuery = useUserDetail(userId)
  const updateUserMutation = useUpdateUser(userId)

  const [name, setName] = React.useState('')
  const [email, setEmail] = React.useState('')

  React.useEffect(() => {
    if (userQuery.data) {
      setName(userQuery.data.name)
      setEmail(userQuery.data.email)
    }
  }, [userQuery.data])

  if (userQuery.isPending) {
    return <div>详情加载中...</div>
  }

  if (userQuery.error instanceof Error) {
    return <div>详情加载失败：{userQuery.error.message}</div>
  }

  function handleSubmit(e: React.FormEvent) {
    e.preventDefault()

    updateUserMutation.mutate({
      name,
      email,
    })
  }

  return (
    <form onSubmit={handleSubmit}>
      <h1>编辑用户</h1>

      <div>
        <input
          value={name}
          onChange={e => setName(e.target.value)}
          placeholder="姓名"
        />
      </div>

      <div>
        <input
          value={email}
          onChange={e => setEmail(e.target.value)}
          placeholder="邮箱"
        />
      </div>

      <button type="submit" disabled={updateUserMutation.isPending}>
        {updateUserMutation.isPending ? '保存中...' : '保存'}
      </button>

      {updateUserMutation.isError &&
        updateUserMutation.error instanceof Error && (
          <p>保存失败：{updateUserMutation.error.message}</p>
        )}

      {updateUserMutation.isSuccess && <p>保存成功</p>}
    </form>
  )
}
```

**这段代码在做什么**
页面层主要负责：

- 调用业务 Hook
- 处理本地输入状态
- 组织表单交互
- 根据 Query / Mutation 状态渲染 UI

**关键逻辑是什么**
页面层不再自己决定：

- key 怎么写
- 请求函数选哪个
- 更新成功后如何同步详情和列表

这些都被下沉到了 Hook 层。

**为什么这样写**
因为页面最应该关心的是“用户正在做什么”和“界面该怎么反馈”，而不是“这次失效要不要用哪个前缀 key”。

**运行结果或预期现象**
页面会更像一个“正常 React 页面”，而不是把 Query 系统、请求函数、缓存策略全部摊在一起。

**初学者容易犯什么错**

- 仍然在页面里重新拼一套 `useQuery`
- Hook 已经封装了同步逻辑，页面里又额外手动失效一次
- 本地表单状态和远端查询状态混在一起，导致渲染逻辑很乱

如果你感觉页面越来越像“控制台脚本”，那通常说明分层还不够清晰。

------

### 什么时候该封装自定义 Hook，什么时候只是“包了一层但没变简单”

这是工程实践里很关键的一条判断线。

不是所有 Query 都值得立刻封装成 Hook。
例如这种只在一个页面里出现一次、逻辑也很简单的查询：

```tsx
const healthQuery = useQuery({
  queryKey: ['health'],
  queryFn: fetchHealthStatus,
})
```

如果你硬要封装成：

```tsx
function useHealthStatus() {
  return useQuery({
    queryKey: ['health'],
    queryFn: fetchHealthStatus,
  })
}
```

但整个项目里只有这一个地方会用它，而且也没有额外抽象价值，那这种封装就比较弱。

#### 更值得封装的情况

**情况一：同类 Query 会在多个地方复用**

例如：

- 当前用户信息
- 项目列表
- 订单详情

这些查询很可能不止一个页面会用到。

**情况二：Query 自带一套固定规则**

例如：

- 统一的 key
- 固定的 `enabled`
- 固定的 `staleTime`
- mutation 成功后的同步策略

这时封装后可以减少重复和不一致。

**情况三：你想隐藏复杂度**

例如某个 Hook 内部会：

- 先查 A
- 再根据 A 的结果查 B
- 组合两个结果
- 暴露给页面一个更简洁的接口

这种就很适合封装。

#### 不值得封装的情况

**情况一：只是把同样代码包了一层函数，完全没降低复杂度**
这种封装只是增加跳转成本。

**情况二：封装后名字反而更抽象，页面看不出它做什么**
比如 `useDataManager()`、`usePageResource()` 这种太空泛的命名。

**情况三：一个 Hook 管太多事情**
例如一个 Hook 同时管：

- 列表查询
- 详情查询
- 新增
- 删除
- 筛选条件
- 表单输入
- 弹窗开关

这种就不是封装，是混装。

你可以记一个很实际的判断标准：

**封装之后，调用方有没有更简单、更稳定、更不容易写错？**
如果没有，那就说明还不值得封。

------

### 怎样避免“过度封装”

很多人一开始意识到“要分层”，接着就会走到另一个极端：什么都封装。

结果项目会变成这样：

- 一个简单列表，要点进 6 个文件才能看懂
- 一个 queryKey，要绕三层 helper 才知道长什么样
- Hook 名字很抽象，行为很具体
- API、Hook、页面之间互相跳来跳去，阅读负担更大

所以“结构化”和“过度封装”之间要有一个平衡。

#### 一个比较健康的原则

**简单场景优先直接写，重复出现后再抽。**

例如：

- 一个页面只用一次的简单 Query，可以先直接写
- 当你发现同类 key、同类同步逻辑、同类请求反复出现时，再抽 Hook 和 key 工厂

#### 另一个很重要的原则

**封装的是“规则”，不是“代码长度”。**

很多人封装只是为了让页面文件变短，但真正应该抽出来的是这些东西：

- 一致的 key 规则
- 一致的同步策略
- 一致的默认参数
- 一致的错误处理边界

页面短不短，不是最重要的。
更重要的是，同类行为有没有被统一。

------

### 团队协作里，命名比技巧更重要

一个项目要长期维护，最怕的不是“少一个高级技巧”，而是“同类东西叫法完全不统一”。

例如下面两种写法混在一起就会很痛苦：

- `['user', id]`
- `['users', 'detail', id]`

或者：

- `useUserInfo`
- `useUserDetail`
- `useFetchUser`
- `useCurrentUserData`

如果这些名字都在表达差不多的东西，团队后面会非常难找、难改、难 review。

#### 比较推荐的命名思路

**Query Key 命名保持树状层次**

- `userKeys.all`
- `userKeys.lists()`
- `userKeys.list(filters)`
- `userKeys.details()`
- `userKeys.detail(id)`

**Hook 命名保持“业务含义 + 动作”**

- `useUserDetail`
- `useUserList`
- `useUpdateUser`
- `useDeleteUser`

不要一会儿叫 `fetch`，一会儿叫 `query`，一会儿叫 `info`，一会儿叫 `data`。

#### 为什么命名这么重要

因为 TanStack Query 项目里，很多关键行为本来就是“通过名字让人看懂”的：

- 这个 key 代表列表还是详情
- 这个 Hook 是查询还是变更
- 这个 mutation 会影响哪些缓存
- 这个页面拿的是哪一层封装

命名统一，很多 review 成本会直接下降。

------

### 给初学者的一套可落地组织方案

如果你现在就要在一个新项目里落地，我建议用下面这个朴素但很稳的方式开始：

```text
src/
  api/
    users.ts
    products.ts
    orders.ts

  queries/
    userKeys.ts
    productKeys.ts
    orderKeys.ts

    useUserQueries.ts
    useUserMutations.ts
    useProductQueries.ts
    useProductMutations.ts

  pages/
    UserListPage.tsx
    UserDetailPage.tsx
    ProductListPage.tsx
```

然后遵守这几个规则：

#### 规则一：请求函数进 `api/`

只做请求和返回值处理，不做缓存和 UI 逻辑。

#### 规则二：Key 逐步集中

同类 key 重复出现后，及时抽成 key 工厂。

#### 规则三：Query / Mutation 逻辑进 Hook

只要同步策略、默认参数、key 规则开始重复，就抽 Hook。

#### 规则四：页面层尽量只关心交互和渲染

页面读起来应该像页面，而不是像缓存调度器。

#### 规则五：优先统一，再谈高级

先让整个团队“同类问题同类写法”，再去追求更复杂的抽象。

这套方案不花哨，但非常适合作为入门到中级阶段的长期写法。

------

### 一个完整的小型示例：把三层串起来

为了把这一章真正落地，我们最后看一个缩小版完整串联。

#### API 层

```tsx
export type Product = {
  id: number
  name: string
}

export async function fetchProducts(): Promise<Product[]> {
  const res = await fetch('/api/products')

  if (!res.ok) {
    throw new Error('获取商品列表失败')
  }

  return res.json()
}

export async function createProduct(input: {
  name: string
}): Promise<Product> {
  const res = await fetch('/api/products', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify(input),
  })

  if (!res.ok) {
    throw new Error('创建商品失败')
  }

  return res.json()
}
```

#### Key 层

```tsx
export const productKeys = {
  all: ['products'] as const,
  lists: () => [...productKeys.all, 'list'] as const,
}
```

#### Hook 层

```tsx
import { useMutation, useQuery, useQueryClient } from '@tanstack/react-query'
import { createProduct, fetchProducts } from '../api/products'
import { productKeys } from './productKeys'

export function useProductList() {
  return useQuery({
    queryKey: productKeys.lists(),
    queryFn: fetchProducts,
  })
}

export function useCreateProduct() {
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: createProduct,
    onSuccess: async () => {
      await queryClient.invalidateQueries({
        queryKey: productKeys.lists(),
      })
    },
  })
}
```

#### 页面层

```tsx
import React from 'react'
import { useCreateProduct, useProductList } from '../queries/useProductQueries'

export default function ProductListPage() {
  const [name, setName] = React.useState('')

  const productsQuery = useProductList()
  const createProductMutation = useCreateProduct()

  function handleSubmit(e: React.FormEvent) {
    e.preventDefault()

    createProductMutation.mutate(
      { name },
      {
        onSuccess: () => {
          setName('')
        },
      }
    )
  }

  if (productsQuery.isPending) {
    return <div>商品列表加载中...</div>
  }

  if (productsQuery.error instanceof Error) {
    return <div>商品列表加载失败：{productsQuery.error.message}</div>
  }

  return (
    <div>
      <form onSubmit={handleSubmit}>
        <input
          value={name}
          onChange={e => setName(e.target.value)}
          placeholder="输入商品名"
        />
        <button type="submit" disabled={createProductMutation.isPending}>
          {createProductMutation.isPending ? '创建中...' : '创建商品'}
        </button>
      </form>

      <ul>
        {productsQuery.data.map(product => (
          <li key={product.id}>{product.name}</li>
        ))}
      </ul>
    </div>
  )
}
```

**这组代码在做什么**
它用最小结构把三层完整串起来了：

- API 层处理请求
- Key 层统一数据身份
- Hook 层统一 Query 和 Mutation 逻辑
- 页面层只关心输入、按钮和列表展示

**关键逻辑是什么**
真正稳定的工程写法，核心不是“拆多少文件”，而是“每层有没有明确职责”。

**为什么这样写**
因为当项目继续变大时，这种结构很容易扩展：

- 想改 key 规则，去 key 层
- 想改同步策略，去 Hook 层
- 想改请求实现，去 API 层
- 想改 UI，去页面层

**运行结果或预期现象**
页面会显示商品列表；提交表单后创建商品；成功后列表自动同步，并清空输入框。

**初学者容易犯什么错**

- 页面层和 Hook 层重复做同一件事
- Hook 层封装得太薄，实际没有统一规则
- key 层定义了工厂，但项目里仍有人绕开它手写 key

------

### 本章小结

这一章我们把 TanStack Query 放进了“真实项目长期维护”的语境里，重点不是 API，而是组织方式。

你现在应该已经能建立这样一套实践意识：

- API 层只负责请求
- Query Key 最好逐步统一管理
- Hook 层负责把 API、key、缓存同步策略接到一起
- 页面层尽量只关注交互和渲染
- 封装不是为了文件变短，而是为了让规则统一、调用更稳
- 命名一致性和职责边界，往往比“炫技巧”更重要

到这里，这份笔记的主体其实已经完成了：从“为什么需要它”，一路走到了“项目里怎么写得更稳”。

下一章我们就把视角再往外扩一点，作为整份入门笔记的收束：
**继续深入的路线有哪些，SSR、持久化缓存、离线、Devtools、生态协作分别在解决什么问题。**

## 第 12 章：继续深入的路线：SSR、持久化、离线、Devtools 与生态

到这里，这份学习笔记已经把 TanStack Query 的主体打通了：

- 你知道它在解决什么问题
- 你会写查询、变更、失效和缓存更新
- 你能处理分页、依赖查询、并行查询
- 你也知道在项目里怎么组织代码

这一章不再追求“再学多少 API”，而是做整份入门笔记的收束：**如果你已经能把普通业务页面写起来了，接下来最值得深入的方向是什么？它们分别在解决什么问题？**

TanStack Query 官方文档把 SSR / Hydration、Prefetching & Router Integration、Offline Queries and Mutations、Devtools、持久化相关插件等都作为独立主题列出来，这本身就说明：它的进阶不是“学更多零散参数”，而是进入更完整的应用场景。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/ssr?utm_source=chatgpt.com))

### 先别急着“全都学”，先知道每条路线在解决什么问题

初学者最常见的后续困惑不是“没东西可学”，而是“东西太多，不知道先学什么”。

这里先给你一个总判断：

- **SSR / Hydration**：解决首屏、预取、服务端直出和客户端接管的问题
- **持久化缓存**：解决刷新页面后缓存全丢、重新进应用全都重查的问题
- **离线能力**：解决网络不稳定、断网重连、离线期间操作如何恢复的问题
- **Devtools**：解决“我不知道它内部到底发生了什么”的调试问题
- **生态协作**：解决 TanStack Query 和 Router、表单、本地状态管理如何分工的问题

这一章你会发现，它们并不是“高级玩家专属功能”，而是当你的应用从“能跑”走向“像一个完整产品”时，自然会遇到的问题。

------

### SSR 与 Hydration：解决“首屏数据从哪里来，客户端怎么接手”

先说最常见也最容易听到的两个词：**SSR** 和 **Hydration**。

你可以先用一句话理解：

- **SSR**：服务端先把页面和数据准备好
- **Hydration**：客户端接手这份已经准备好的结果，继续变成可交互应用

TanStack Query 官方把 “Server Rendering & Hydration” 单独作为一整块内容来讲；同时 hydration 的参考文档明确说明，`dehydrate` / `hydrate`（以及 `HydrationBoundary`）适合把已经预取过的查询从服务端传到客户端，或者把查询状态存到持久化位置后再恢复。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/ssr?utm_source=chatgpt.com))

先看一个“理解用”的最小示例：

```tsx
import {
  QueryClient,
  dehydrate,
  HydrationBoundary,
  QueryClientProvider,
  useQuery,
} from '@tanstack/react-query'

type Post = {
  id: number
  title: string
}

async function fetchPosts(): Promise<Post[]> {
  const res = await fetch('https://example.com/api/posts')
  if (!res.ok) {
    throw new Error('获取文章失败')
  }
  return res.json()
}

// 假设这是服务端阶段
async function getDehydratedState() {
  const queryClient = new QueryClient()

  await queryClient.prefetchQuery({
    queryKey: ['posts'],
    queryFn: fetchPosts,
  })

  return dehydrate(queryClient)
}

function PostList() {
  const query = useQuery({
    queryKey: ['posts'],
    queryFn: fetchPosts,
  })

  if (query.isPending) {
    return <div>加载中...</div>
  }

  if (query.error instanceof Error) {
    return <div>加载失败：{query.error.message}</div>
  }

  return (
    <ul>
      {query.data.map(post => (
        <li key={post.id}>{post.title}</li>
      ))}
    </ul>
  )
}

// 假设这是客户端接手阶段
export async function App() {
  const dehydratedState = await getDehydratedState()
  const queryClient = new QueryClient()

  return (
    <QueryClientProvider client={queryClient}>
      <HydrationBoundary state={dehydratedState}>
        <PostList />
      </HydrationBoundary>
    </QueryClientProvider>
  )
}
```

**这段代码在做什么**
它先在“服务端阶段”预取 `['posts']` 这份查询，然后把缓存状态序列化；到客户端后，再把这份状态注入回来，让 `PostList` 在初始阶段就能拿到已经准备好的数据。

**关键逻辑是什么**
核心不是“代码写复杂了”，而是：

- 服务端先把查询跑完
- 查询结果变成可传输状态
- 客户端不从零开始，而是接着这份状态继续工作

**为什么这样写**
因为很多应用都有这种需求：

- 首屏想更快显示内容
- 希望减少客户端首次白屏等待
- 希望服务端路由阶段就把数据准备好
- 希望减少请求瀑布流

**运行结果或预期现象**
用户第一次打开页面时，更容易直接看到已经准备好的内容，而不是先看到一个空壳页面再慢慢请求。

**初学者容易犯什么错**

- 一开始就死记 `dehydrate` / `hydrate` 的细节，却没理解它在解决“首屏数据来源”问题
- 以为 SSR 就等于“所有数据都必须服务端查”
- 没分清“服务端预取”和“客户端后续重新同步”是两阶段行为

对入门者来说，你先不用立刻精通 SSR 的每个框架细节。
你只要先建立一个正确直觉：

**SSR / Hydration 的核心，不是某个 API 名字，而是“让查询缓存跨越服务端和客户端两端流动”。**

------

### 为什么 SSR 学习时，最好顺带理解“预取”这个动作

你会发现，SSR 和“预取”几乎总是绑在一起出现。

因为 SSR 真正要做的，并不是“服务端也能渲染 React”这么抽象，而是：

> 在页面真正需要展示之前，
> 能不能先把未来要用到的查询准备好。

这也是为什么官方会把 “Prefetching & Router Integration” 单独列成一块。它背后其实是在解决一个很具体的问题：**减少组件树里层层触发请求导致的请求瀑布流。**([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/ssr?utm_source=chatgpt.com))

先看一个很轻量的预取例子：

```tsx
import { QueryClient } from '@tanstack/react-query'

type Product = {
  id: number
  name: string
}

async function fetchProduct(id: number): Promise<Product> {
  const res = await fetch(`/api/products/${id}`)
  if (!res.ok) {
    throw new Error('获取商品失败')
  }
  return res.json()
}

const queryClient = new QueryClient()

async function preloadProductDetail(productId: number) {
  await queryClient.prefetchQuery({
    queryKey: ['product', productId],
    queryFn: () => fetchProduct(productId),
  })
}
```

**这段代码在做什么**
它在页面真正渲染详情前，先把商品详情查到缓存里。

**关键逻辑是什么**
预取不是“再查一次”，而是“把本来晚点才会发生的查询，提前到更合适的时机”。

**为什么这样写**
因为如果你总是在组件挂载后才开始查，复杂页面很容易形成：

- 路由先渲染
- 父组件再查
- 子组件拿到父组件结果后再查
- 更深层组件继续查

这就是典型的请求瀑布流。预取和路由协作，通常就是为了把这些请求尽量前移。

**运行结果或预期现象**
进入目标页面时，更容易直接拿到缓存中的结果，减少层层等待。

**初学者容易犯什么错**

- 以为预取一定只能在 SSR 用
- 看到 `prefetchQuery` 就立刻到处加，结果把代码写得很散
- 不先想“哪部分真正值得前移”，只是一味预取所有东西

你可以把预取理解成：

**SSR 是“服务端先准备好”，预取是“在更早的时机先准备好”。**

------

### 持久化缓存：解决“页面一刷新，缓存全没了”

前面我们讲的缓存，默认都在内存里。

这意味着：

- 切页面回来，缓存可能还在
- 但只要浏览器彻底刷新
- 或应用被重新打开
- 内存里的缓存通常就没了

如果你的应用希望“上次看过的数据，下次打开还能先接上”，就会进入**持久化缓存**这个话题。

TanStack Query 的 hydration 参考文档明确提到：`dehydrate` 生成的状态不仅可以用于服务端传客户端，也可以用于把查询持久化到 `localStorage` 或其他持久化位置；而参考目录里也列出了 `persistQueryClient`、`createSyncStoragePersister`、`createAsyncStoragePersister` 等持久化插件。([TanStack](https://tanstack.com/query/latest/docs/framework/reference/hydration?utm_source=chatgpt.com))

先看一个“概念型”示例：

```tsx
import { QueryClient } from '@tanstack/react-query'
import { persistQueryClient } from '@tanstack/react-query-persist-client'
import { createSyncStoragePersister } from '@tanstack/query-sync-storage-persister'

const queryClient = new QueryClient()

const persister = createSyncStoragePersister({
  storage: window.localStorage,
})

persistQueryClient({
  queryClient,
  persister,
})
```

**这段代码在做什么**
它把 QueryClient 中的缓存同步保存到浏览器本地存储里。这样应用刷新后，缓存不一定要从零开始。

**关键逻辑是什么**
不是“把所有数据永久存下来”，而是“让查询缓存跨越一次页面重启”。

**为什么这样写**
因为很多产品会遇到这些需求：

- 用户刚刚浏览过的数据，刷新后不想全空
- 某些低频变化数据，重新进入应用时想先用旧缓存
- 移动端或弱网场景下，希望更快恢复之前状态

**运行结果或预期现象**
页面重开后，某些查询可能可以先从持久化缓存恢复，再决定是否后台同步。

**初学者容易犯什么错**

- 以为“持久化缓存”就等于“数据永远可信”
- 把非常敏感、非常短生命周期的数据也随手持久化
- 只关注“能不能存”，忽略“恢复后是否还该重新同步”

这里要特别注意一个认知：

**持久化缓存解决的是“恢复体验”，不是“永远不再请求”。**

也就是说，就算缓存恢复回来了，你仍然要考虑：

- 它现在是不是已经旧了
- 需不需要后台刷新
- 哪些数据值得恢复，哪些不值得

------

### 离线能力：解决“网络不稳定时，应用是不是立刻失控”

再往前走一步，就是**离线能力**。

很多人一开始会觉得“离线支持是不是特别高级，离我很远”。
其实它对应的是非常现实的问题：

- 用户断网了，页面还能不能先看缓存
- 断网时提交的 mutation 怎么处理
- 网络恢复后，是否可以重新同步

官方文档目录里把 “Offline Queries and Mutations” 作为专门的示例主题列出来，这说明离线并不是附带小功能，而是 TanStack Query 生态里一个明确支持的使用方向。([TanStack](https://tanstack.com/query/latest/docs/framework/reference/hydration?utm_source=chatgpt.com))

你可以先把离线能力拆成两半理解：

**第一半：离线时还能不能先读到旧数据**
这通常和缓存、持久化恢复有关。

**第二半：离线时发出的写操作怎么办**
这通常和 mutation 队列、恢复、重试有关。

先看一个“断网后仍先用缓存”的思路化示例：

```tsx
import { useQuery } from '@tanstack/react-query'

async function fetchMessages() {
  const res = await fetch('/api/messages')
  if (!res.ok) {
    throw new Error('获取消息失败')
  }
  return res.json()
}

export default function MessagePage() {
  const query = useQuery({
    queryKey: ['messages'],
    queryFn: fetchMessages,
    staleTime: 60 * 1000,
  })

  if (query.isPending) {
    return <div>消息加载中...</div>
  }

  if (query.error instanceof Error && !query.data) {
    return <div>离线且没有可用缓存：{query.error.message}</div>
  }

  return (
    <div>
      <ul>
        {query.data?.map((message: { id: number; text: string }) => (
          <li key={message.id}>{message.text}</li>
        ))}
      </ul>

      {query.isFetching && <p>正在尝试同步最新消息...</p>}
    </div>
  )
}
```

**这段代码在做什么**
它的重点不是“完整离线方案”，而是展示一种产品体验：
即使网络有问题，只要缓存里还有旧数据，页面也不一定非要退化成完全不可用。

**关键逻辑是什么**
离线能力的第一步，往往不是“神奇地不联网也能拿新数据”，而是“已有数据能不能稳住体验”。

**为什么这样写**
因为对用户来说，“还能先继续看之前内容”往往已经比“整个页面报错”好很多。

**运行结果或预期现象**
如果之前已经有缓存，断网后页面仍可能显示旧消息，并尝试在网络恢复时重新同步。

**初学者容易犯什么错**

- 一听到离线就以为必须一次做全套
- 把“离线支持”理解成“完全不需要服务端”
- 没有先区分“读缓存兜底”和“离线 mutation 恢复”是两个层次

如果你是初学者，我建议你把离线能力的学习顺序定成这样：

1. 先理解“缓存能否兜底”
2. 再理解“持久化恢复”
3. 最后再进入“离线 mutation 如何恢复”

这样会顺很多。

------

### Devtools：它不是可有可无的小面板，而是你理解 Query 行为的放大镜

对初学者来说，**Devtools 往往是最被低估的进阶工具**。

因为 TanStack Query 最大的学习难点，本来就不是“怎么写出一行 Hook”，而是：

- 什么时候命中缓存了
- 什么时候又后台重取了
- 这个 key 到底长什么样
- 为什么 mutation 后这个查询没更新
- 当前这个查询是 active、stale，还是正在 fetching

官方文档目录里专门把 Devtools 单列出来，同时还给了 Embedded Panel 示例，这说明它不是边角功能，而是官方鼓励使用的调试方式之一。([TanStack](https://tanstack.com/query/latest/docs/framework/reference/hydration?utm_source=chatgpt.com))

最基础的接法你前面已经见过了：

```tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'
import { ReactQueryDevtools } from '@tanstack/react-query-devtools'

const queryClient = new QueryClient()

export default function App() {
  return (
    <QueryClientProvider client={queryClient}>
      {/* 你的应用 */}
      <ReactQueryDevtools initialIsOpen={false} />
    </QueryClientProvider>
  )
}
```

**这段代码在做什么**
它给你的应用挂上了一个查询调试面板，让你直接看到当前缓存和查询状态。

**关键逻辑是什么**
Devtools 的价值不在于“多一个插件”，而在于它把原本抽象的缓存行为变成了可视化信息。

**为什么这样写**
因为你学到后面会发现，很多问题不是代码写错，而是你对当前查询状态判断错了。
这时靠肉眼读代码很难，而 Devtools 能让你直接看到：

- 当前有哪些 key
- 哪些是 active
- 哪些是 stale
- 哪些在 fetching
- mutation 有没有成功
- 失效后有没有真的触发重取

**运行结果或预期现象**
开发时你能更清晰地观察 Query 系统的内部状态变化，排错速度会快很多。

**初学者容易犯什么错**

- 觉得 Devtools 只是“调试时锦上添花”
- 不会用面板去验证自己的 key 和状态判断
- 遇到缓存问题还在盲猜，而不是先打开 Devtools 看真实状态

如果你只能从本章带走一个最实用建议，那就是：

**继续深入 TanStack Query 时，最先练熟的进阶工具应该是 Devtools。**

------

### 生态协作：TanStack Query 不该单打独斗

学到这个阶段，你已经很容易产生一个错觉：

> “既然 Query 这么强，是不是很多别的东西都可以不管了？”

实际上，TanStack Query 真正好用的前提之一，是它和其他角色分工明确。

TanStack 官网首页把 Query 和 Router 并列放在同一套应用栈里；而 Query 官方文档也把 “Prefetching & Router Integration” 专门拿出来讲。这说明它并不是鼓励你让 Query 包办一切，而是鼓励它和路由、页面层预取等机制协作。([TanStack](https://tanstack.com/?utm_source=chatgpt.com))

#### 和 Router 的关系：路由负责“去哪”，Query 负责“到那以后要什么数据”

你可以把它们理解成这样的分工：

- Router 决定页面切换和 URL
- Query 决定页面进入后数据如何获取、缓存和同步

当两者配合时，就会出现这些更自然的能力：

- 路由切换前预取页面数据
- 根据路由参数生成 `queryKey`
- 页面切走再切回来时复用缓存
- SSR 场景下在路由层提前准备数据

先看一个很轻量的路由参数配合例子：

```tsx
function ProductDetailPage({ productId }: { productId: number }) {
  const query = useQuery({
    queryKey: ['product', productId],
    queryFn: () => fetchProductById(productId),
  })

  // ...
}
```

这里的重点不在于路由库是什么，而在于：

**路由参数经常天然就是 Query Key 的一部分。**

#### 和表单的关系：表单负责“本地编辑过程”，Mutation 负责“提交到服务端”

很多新手会把表单编辑过程也想塞进 Query。其实更自然的分工是：

- 表单本地输入：React 本地状态 / 表单库管理
- 提交动作：`useMutation`
- 提交成功后的同步：`invalidateQueries` 或 `setQueryData`

例如：

```tsx
function EditProfileForm() {
  const [name, setName] = React.useState('')
  const updateMutation = useMutation({
    mutationFn: updateProfile,
  })

  function handleSubmit(e: React.FormEvent) {
    e.preventDefault()
    updateMutation.mutate({ name })
  }

  return (
    <form onSubmit={handleSubmit}>
      <input value={name} onChange={e => setName(e.target.value)} />
      <button type="submit">保存</button>
    </form>
  )
}
```

这里的关键不是写法本身，而是边界清晰：

- 表单临时值不属于 Query
- 提交给服务端这件事才属于 Mutation

#### 和本地状态管理的关系：服务器状态归 Query，本地 UI 状态归 React / Zustand / Redux

这一点我们前面已经多次强调过，这里再收束一次：

- 用户列表、订单详情、评论分页：给 Query
- 弹窗开关、主题切换、当前选中 tab：给本地状态
- 表单草稿、拖拽中状态、hover 状态：给本地状态

真正稳的项目，通常不是“一个库管一切”，而是：

**每类状态交给最擅长处理它的工具。**

------

### 一条比较稳的继续深入路线

如果你学到这里，准备继续往下深入，我建议按这个顺序，而不是东一块西一块乱跳：

### 先把 Devtools 用熟

因为它会直接提高你之后学习所有主题的速度。
你越能看懂查询状态，后面学 SSR、持久化、离线，就越不容易迷路。([TanStack](https://tanstack.com/query/latest/docs/framework/reference/hydration?utm_source=chatgpt.com))

### 再把预取和 Router 配合想清楚

因为这是你从“页面内请求”走向“应用级数据流”的第一步。
也是减少请求瀑布流、为 SSR 做准备的基础。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/ssr?utm_source=chatgpt.com))

### 然后学习 SSR / Hydration

当你已经理解“为什么要预取”，再去学 SSR 和客户端接水，会自然很多。
否则很容易只记住 `dehydrate` / `hydrate` 的表面写法。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/ssr?utm_source=chatgpt.com))

### 接着学习持久化缓存

因为这时你已经能区分：

- 内存缓存
- 服务端预取状态
- 客户端恢复状态

再去看持久化，就不容易混淆。([TanStack](https://tanstack.com/query/latest/docs/framework/reference/hydration?utm_source=chatgpt.com))

### 最后再进入离线能力

因为离线几乎是把前面几条线综合起来：

- 缓存
- 持久化
- mutation 恢复
- 网络状态变化
- 重试与重同步

如果前面基础不稳，直接上离线会很容易写乱。([TanStack](https://tanstack.com/query/latest/docs/framework/reference/hydration?utm_source=chatgpt.com))

------

### 到这一步，你应该怎样看待 TanStack Query

写到这里，这份学习笔记也接近收尾了。

如果现在再回头看 TanStack Query，你会发现它已经不再只是一个“请求 Hook 库”：

- 它是一套服务器状态管理思路
- 它把读、写、缓存、失效、同步组织成了统一模型
- 它能和 Router、SSR、持久化、离线这些更完整的应用能力连接起来
- 它真正的价值，不在于少写几行 `useEffect`，而在于让数据流更清晰、更可维护

你最开始学它时，看到的是：

- `useQuery`
- `useMutation`
- `queryKey`

但学到现在，更重要的其实是这些判断能力：

- 这份数据是谁
- 什么时候应该重取
- 写完之后该怎么同步
- 哪些状态属于服务器状态，哪些不属于
- 应用级的数据准备，应该放在页面内、路由层，还是服务端阶段

这才是它真正帮你建立起来的能力。

------

### 本章小结

这一章我们把“继续深入”的路线图收束成了几条清晰方向：

- **SSR / Hydration** 解决的是服务端预取后的状态如何交给客户端继续使用。([TanStack](https://tanstack.com/query/latest/docs/framework/react/guides/ssr?utm_source=chatgpt.com))
- **持久化缓存** 解决的是应用重开或刷新后，缓存如何恢复，而不是重新从零开始。([TanStack](https://tanstack.com/query/latest/docs/framework/reference/hydration?utm_source=chatgpt.com))
- **离线能力** 解决的是网络波动时，如何让读和写尽量保持可恢复、可重同步。([TanStack](https://tanstack.com/query/latest/docs/framework/reference/hydration?utm_source=chatgpt.com))
- **Devtools** 是理解 Query 内部行为最有效的调试工具之一。([TanStack](https://tanstack.com/query/latest/docs/framework/reference/hydration?utm_source=chatgpt.com))
- **生态协作** 的重点不是让 Query 包办一切，而是让它和 Router、表单、本地状态管理各司其职。([TanStack](https://tanstack.com/?utm_source=chatgpt.com))

至此，这份面向入门者的 TanStack Query 学习笔记，已经从“为什么要学”一路走到了“如何在真实项目里持续深入”。

如果你愿意，下一轮我们可以开始做两种延伸中的任意一种：
一种是把整份笔记再整理成一版“适合发布的完整文稿”，另一种是单独挑一个进阶主题，比如 SSR 或离线，继续按这一份笔记的风格往下深挖。

