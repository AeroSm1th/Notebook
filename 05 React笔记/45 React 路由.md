# React Router

## 1. React路由架构 

### 核心概念：客户端路由 与 SPA 

- **传统路由 (MPA)**：点击链接 -> 浏览器向服务器发送请求 -> 服务器渲染新 HTML -> 页面完全刷新。
- **客户端路由 (SPA)**：点击链接 -> JavaScript 拦截请求 -> 更新 URL -> **React 根据 URL 动态卸载旧组件、挂载新组件** -> 无需页面刷新。

### 基础配置

在 React Router v6 中，路由定义采用声明式写法。

**核心组件：**

1. **` <BrowserRouter>`**：
* 基础设施 (Infrastructure)
* 必须包裹在最外层，它赋予JavaScript监听 URL 变化的能力 (基于 History API)
1. **` <Routes>`**：
- 决策者 (Decision Maker)
- 当 URL 变化时，它会从上到下扫描内部的<Route>子组件
- 机制: 它只渲染**第一个**匹配的路径，确保页面同一时间只显示一个视图
1. **` <Route>`**：
- 映射规则 (Mapping Rule)
- 定义 "当 URL 为 path 时，显示 element 页面组件"

```react
// App.js
import { BrowserRouter, Routes, Route } from "react-router-dom";
import Homepage from "./pages/Homepage";
import Product from "./pages/Product";
import PageNotFound from "./pages/PageNotFound";

function App() {
  return (
    <BrowserRouter>
      <Routes>
        {/* 基础路径匹配 */}
        <Route path="/" element={<Homepage />} />
        <Route path="product" element={<Product />} />
        
        {/* 捕获所有未定义的路径 (404) */}
        <Route path="*" element={<PageNotFound />} />
      </Routes>
    </BrowserRouter>
  );
}
```

------

## 2. 导航机制 (Navigation)

### 声明式导航 (Declarative)

用于构建点击跳转的 UI 元素。

**`<Link>`**：生成标准的 `<a>` 标签，但阻止默认刷新行为。

**`<NavLink>`**：特殊的 Link，当当前 URL 与其 `to` 属性匹配时，会自动添加 `active` 类名（用于高亮导航菜单）。

**`<Navigate>` 组件(声明式导航)**：

1. 定义:一个特殊的 React 组件。只要它被"渲染"到屏幕上，浏览器就会立刻跳转。
2. 风格: 声明式 (Declarative)
   1. useNavigate 是命令式 
   2. **<Navigate>** 是声明式 
3. 关键属性: **replace**
   1. 写法: <Navigate to="cities" replace />
   2. 作用: "替换"当前的历史记录，而不是"追加"。
   3. 为什么重要? 防止用户点击浏览器"后退"按钮时陷入死循环 (点了后退又被弹回来)。
4. 核心场景
   1. 重定向 (Redirects): 如访问 /app 自动跳到 /app/cities
   2. 路由保护 (Guards): 如 if (!isLogin) return <Navigate to="/login" />。

```react
import { Link, NavLink } from "react-router-dom";

function PageNav() {
  return (
    <nav>
      <ul>
        {/* 普通跳转 */}
        <li><Link to="/">Home</Link></li>
        
        {/* 自动激活样式：生成的 HTML 会包含 class="active" */}
        <li><NavLink to="/pricing">Pricing</NavLink></li>
      </ul>
    </nav>
  );
}
```
```react
import { BrowserRouter, Routes, Route, Navigate } from "react-router-dom";
<Route path="app" element={<AppLayout />}>
   <Route index element={<Navigate replace to="cities" />} />
   <Route path="cities" element={<CityList />} />
   <Route path="countries" element={<CountryList />} />
   <Route path="form" element={<Form />} />
</Route>
```

### 编程式导航 

使用useNavigate程序化导航：无需用户点击任何链接就跳转到新页面
1. **定义**:允许我们通过代码逻辑 (JavaScript) 来控制页面跳转，而不是依赖用户点击链接。
2. **核心用法**:const navigate = useNavigate(); // 拿到遥控器
3. **常见场景**:
- navigate("/path"): 跳转到指定路径 (如表单提交成功后)。
- navigate(-1): 返回上一页 (实现自定义的 Back 按钮)。
- navigate(1): 前进一页。
4. **对比**:
- <Link>/<NavLink>: 声明式 (写在 JSX 里，等用户点)
- useNavigate: 命令式 (写在 JS 逻辑里，由代码触发)

**Hook**: `useNavigate()`
```react
import { useNavigate } from "react-router-dom";

function Login() {
  const navigate = useNavigate();

  function handleSubmit(e) {
    e.preventDefault();
    // 登录逻辑...
    
    // 跳转到首页
    navigate("/"); 
    
    // 或者后退一步
    // navigate(-1);
  }
}
```
------
## 3. 嵌套路由

**原理**: 在父路由内部定义子路由，实现 UI 的局部刷新。

### 架构逻辑

1. **父路由**：控制公共布局（AppLayout）。
2. **子路由**：控制局部变化的内容。
3. **URL 关系**：子路由的路径是基于父路由路径的相对路径。

### 实现步骤

#### 第一步：在路由配置中嵌套 `<Route>`

```react
// App.js
<Routes>
  {/* 父路由: /app */}
  <Route path="/app" element={<AppLayout />}>
    
    {/* 默认子路由 (Index Route) */}
    {/* 当访问 /app 时，渲染 <CityList> */}
    <Route index element={<CityList />} />
    
    {/* 子路由: /app/cities */}
    <Route path="cities" element={<CityList />} />
    
    {/* 子路由: /app/countries */}
    <Route path="countries" element={<CountryList />} />
    
    {/* 动态子路由: /app/cities/:id */}
    <Route path="cities/:id" element={<City />} />
    
  </Route>
</Routes>
```

#### 第二步：在父组件中使用 `<Outlet />`

`Outlet` 是一个占位符组件，告诉 React Router：**“如果你匹配到了子路由，就把子组件渲染在这里。”**

**渲染逻辑**:
- URL 是 "/app/cities" -> <Outlet />变成 <CityList />
- URL 是 "/app/countries"   -> <Outlet />变成 <CountryList />
- URL 是 "/app"        -> <Outlet />变成 Index Route 指定的组件

**问**：为什么子路由里的是**小组件**而不是**页面组件**呢？
- Component (组件)：在嵌套路由中，子路由往往只需要是一个局部组件。因为它不需要负责整个屏幕的渲染，它只是**依托在父级页面**上的一个片段，可以减少渲染频率提升性能。
- Page (页面)：通常对应顶级路由（如 /product, /login, /app）。它们负责通过布局组件（如 Sidebar, Navbar）搭建页面。

```react
// AppLayout.js 
import { Outlet } from "react-router-dom";
import Sidebar from "./Sidebar";

function AppLayout() {
  return (
    <div className="app">
      <Sidebar /> 
      <Map />
    </div>
  );
}
```
```react
// Sidebar.js
function Sidebar() {
  return (
    <div className={styles.sidebar}>
      <Logo />
      <AppNav />
      {/* 子路由的内容将显示在这里 */}
      <Outlet />
      <Footer />
    </div>
  );
}
```
**注意**：侧边栏 (Sidebar) 和 地图 (Map) 是父组件的一部分，所以在切换子路由时，它们不会重新渲染 (No Re-render)，性能更好。

### Index Routes (索引路由):<Route index element={<Navigate to="cities" replace />} />

- **定义**：没有 `path` 属性，但有 `index` 属性的路由。
- **作用**：当用户访问父路由的精确路径（如 `/app`）时，默认显示的子组件。如果没有 Index Route，访问 `/app` 时 `<Outlet />` 区域将是空白的。
- **常用技巧**: 配合 <Navigate />  做重定向，避免出现空白区域。


------


## 4. 动态路由

动态路由允许我们在 URL 中传递变量（Parameters），实现**URL状态管理**


### 定义动态路径

在 `Route` 定义中使用冒号 `:` 标记参数。

```react
<Route path="/app" element={<AppLayout />}>

<Route path="cities" element={<CityList />} />
// 匹配 /cities/123, /cities/lisbon 等
<Route path="cities/:id" element={<City />} />

</Route>          
```

### 读取 URL 参数

- **Hook**: `useParams()`
- 该 Hook 返回一个对象，包含 URL 中解析出的所有键值对。

```react
// City.js
import { useParams } from "react-router-dom";

function City() {
  // 从当前URL读取定义时命名的 id
  const { id } = useParams(); 

  // 通常配合 useEffect 使用 id 获取对应数据
  return <h1>City ID: {id}</h1>;
}
```
### 动态路由的工作机制：**<Route />**、<Link />和<City />
**`<Route />`**、**`<Link />`** 和 **`<City />`**（组件）构成了动态路由的完整闭环：**定义规则 -\> 触发变化 -\> 消费参数**。

#### 1. `<Route />`：定义规则 (The Setup)

**角色**：这是路由的**配置层**。它告诉 React Router：“当 URL 匹配这个模式时，请渲染这个组件，并把某一部分 URL 当作变量。”

  * **语法核心**：冒号 `:`。
  * **工作机制**：
      * 在 `path` 属性中，使用 `:id`（或其他名称）来声明占位符。
      * 当 URL 变为 `/cities/123` 时，Router 会识别出 `123` 对应的是 `:id` 位置。
      * 它将 `123` 解析为参数，传递给对应的组件（`<City />`）。

```react
// App.js
<Routes>
  {/* 定义规则：URL 中 cities 后面的部分将被识别为 id */}
  <Route path="cities/:id" element={<City />} />
</Routes>
```

#### 2. `<Link />`：触发变化 (The Trigger)

**角色**：这是路由的**交互层**。它负责生成**具体的** URL，从而触发路由更新。

  * **语法核心**：动态字符串模板。
  * **工作机制**：
      * 通常在列表组件（如 `CityItem`）中循环生成。
      * 它不能写成 `:id`，必须生成实际的值（如 `cities/7392`）。
      * 点击后，它修改浏览器地址栏 URL，但阻止页面刷新，通知 Router 进行匹配。

```react
// CityItem.js
// 假设 props.city.id 是 7392
<Link to={`${id}?lat=${position.lat}&lng=${position.lng}`}>
  查看详情
</Link>
// 生成的 URL: /cities/7392...
```

#### 3. `<City />`：消费参数 (The Consumer)

**角色**：这是路由的**展示层**。它被挂载后，需要读取 URL 中的参数来决定去后台获取哪条数据。

  * **语法核心**：`useParams()` Hook。
  * **工作机制**：
      * 组件挂载时，调用 `useParams()`。
      * 该 Hook 返回一个对象，键名（Key）严格对应 `<Route>` 中定义的变量名（即 `:id` 对应的 `id`）。
      * **数据同步**：通常配合 `useEffect`，以 `id` 为依赖项。当 `id` 变化时，触发 API 请求获取该城市的详细数据。

```react
// City.js
import { useParams, useEffect } from "react-router-dom";

function City() {
  // 1. 读取参数：这里的变量名 'id' 必须与 Route path="cities/:id" 中的一致
  const { id } = useParams(); 
  
  // 2. 使用参数：根据 ID 获取数据
  useEffect(() => {
    fetchCityData(id); 
  }, [id]); // 依赖项包含 id，确保 ID 变了数据也会变

  return <h1>City ID: {id}</h1>;
}
```


#### 4. 全流程数据流向图
以下是数据流动的步骤：

1.  **用户操作**：点击 `<Link to="cities/987">`。
2.  **URL 变更**：浏览器地址栏变为 `/app/cities/987`。
3.  **路由匹配**：`<Routes>` 扫描所有 `<Route>`，发现 `path="cities/:id"` 匹配该 URL。
4.  **参数提取**：Router 提取出 `id = 987`。
5.  **组件渲染**：Router 挂载 `<City />` 组件。
6.  **状态读取**：`<City />` 内部执行 `useParams()`，拿到 `{ id: "987" }`。
7.  **业务逻辑**：`<City />` 利用 ID 向 API 发起请求，最终渲染出“里斯本”的详情。


#### 5. 关键注意点 (Gotchas)

  * **命名一致性**：

      * 如果在 `<Route path="cities/:cityId" />` 中叫 `cityId`。
      * 那么在 `<City />` 中必须用 `const { cityId } = useParams()` 接收。
      * **如果不一致，解构出的值为 `undefined`。**

  * **类型问题**：

      * 从 URL 中解析出的参数（通过 `useParams` 获得的）**永远是 String 字符串类型**。
      * 如果你的 API 需要数字类型的 ID，在使用前可能需要转换：`Number(id)`。
-----

### 查询字符串 

#### 1.概念区分
查询字符串是 URL 中 ? 之后的部分，由键值对组成，多个键值对之间用 & 连接。
  - 格式：/app/cities?lat=38.7&lng=-9.1&sort=date
  - 作用：通常用于传递非必要的页面状态，如过滤条件、排序规则、分页索引或地图坐标。

动态路由参数 (Params) vs 查询字符串 (Search Params)
  - Params (/cities/:id)：
    - 用于标识特定的资源（如具体的城市 ID）
    - 通常是路由定义的一部分，改变它意味着访问不同的资源
  - Search Params (?lat=...)：
    - 用于修饰当前的视图或传递全局上下文
    - 不是路由定义的硬性要求（即使没有参数，页面通常也能渲染）
#### 2.核心 Hook: useSearchParams
React Router v6 提供了 useSearchParams Hook 来读写查询字符串。它的用法在语法上酷似 React 的 useState

**语法结构**
```JavaScript
import { useSearchParams } from "react-router-dom";

// 返回一个数组：
// 1. 当前参数对象 (Utility Object)
// 2. 更新参数的函数
const [searchParams, setSearchParams] = useSearchParams();
```
**读取参数**
```JavaScript
// 假设 URL 是 /app/form?lat=40&lng=-3

const lat = searchParams.get("lat"); // "40" (注意是字符串)
const lng = searchParams.get("lng"); // "-3"

// 如果参数不存在
const sort = searchParams.get("sort"); // null
```
**更新参数**
```JavaScript
// 这是一个类似对象字面量的写法
const handleSort = () => {
  setSearchParams({ 
    lat: '40', 
    lng: '-3',
    sort: 'name' 
  });
};
// URL 变为: /app/form?lat=40&lng=-3&sort=name
```
#### 3.使用场景：在组件间传递状态
在 Jonas 的 WorldWise 项目中，核心场景是：用户点击地图上的某个点 -> 跳转到表单页 -> 表单页需要知道刚才点击的经纬度。

**第一步：构建带有查询参数的链接**
在地图组件（Map）中，当用户点击地图时，通过编程式导航跳转：
```JavaScript
// 这是一个类似对象字面量的写法
import { useNavigate } from "react-router-dom";

function Map() {
  const navigate = useNavigate();
  // ...监听点击事件获得 e.latlng
  
  // 跳转到 form 路径，并在 URL 中携带 lat 和 lng
  navigate(`form?lat=${e.latlng.lat}&lng=${e.latlng.lng}`);
}
```
**第二步：在目标组件中读取参数**
在表单组件（Form）中，我们需要获取这些坐标来反向查询城市名称。

```JavaScript
// 这是一个类似对象字面量的写法
import { useSearchParams } from "react-router-dom";

function Form() {
  const [searchParams] = useSearchParams();
  const lat = searchParams.get("lat");
  const lng = searchParams.get("lng");

  if (!lat && !lng) return <Message message="请先在地图上选择一个点" />;

  // 使用 lat, lng 进行数据获取...
}
```
#### 4.实践
由于 lat 和 lng 在多个组件（Map, Form, City）中都需要使用，为了避免重复调用 searchParams.get()，可以将其封装为一个自定义 Hook。

代码实现：
```JavaScript
// hooks/useUrlPosition.js
import { useSearchParams } from "react-router-dom";

export function useUrlPosition() {
  const [searchParams] = useSearchParams();
  
  // 集中处理读取逻辑
  const lat = searchParams.get("lat");
  const lng = searchParams.get("lng");

  return [lat, lng];
}
```
使用方式：
```JavaScript
import { useUrlPosition } from "../hooks/useUrlPosition";

function Map() {
  // 直接解构获取坐标
  const [mapLat, mapLng] = useUrlPosition();
  // ...
}
```
#### 5.关键点
1. 数据类型：
  - searchParams.get() 返回的永远是 String 或 null
  - 如果需要进行数学计算或逻辑判断，必须手动转换类型
  - 例如：const lat = Number(searchParams.get("lat"))
2. 默认行为：
  - setSearchParams 默认是 Replace 行为还是 Push 行为？
  - 它会将新的记录推入历史栈（Push）。如果希望替换当前记录（即点击后退按钮不回到上一个参数状态），需要在 React Router 的导航选项中配置（虽然 setSearchParams 本身主要是更新，但在 Maps 函数中可以控制 replace: true）
3. 持久性：
  - 查询参数在页面刷新后依然存在。这是相比于 Redux/Context 等内存状态管理最大的优势。
-----

## 5. 总结

1. **URL 驱动状态**：尽可能将 UI 状态（如当前打开的 Tab、地图的中心坐标、模态框的开启状态）放入 URL。这样用户刷新页面或分享链接时，能恢复到完全一致的 UI 状态。
2. **布局分离**：利用嵌套路由和 `Outlet` 将页面公共部分（Navbar, Sidebar）与变化部分分离，避免重复渲染和代码冗余。
3. **数据与 UI 同步**：利用 `useEffect` 监听 `id` (from useParams) 的变化，确保 URL 变化时，数据立即重新获取。