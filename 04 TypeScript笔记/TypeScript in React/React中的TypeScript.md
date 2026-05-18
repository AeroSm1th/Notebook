## 第 1 章：从整体上认识 React 中的 TypeScript

在正式写代码之前，我们先不急着记语法。

很多初学者第一次接触 React + TypeScript 时，会有一种感觉：React 本来已经能写页面了，为什么还要多学 TypeScript？是不是只是多写一些“看起来很复杂的类型”？`.jsx`、`.tsx`、`type`、`interface` 又分别是什么？

本章先解决这些基础认知问题。等你知道 React 和 TypeScript 各自负责什么，它们为什么适合搭配使用，后面再学习 Props、State、事件和 Hooks 的类型写法时，就不会觉得类型只是额外负担。

### React 负责什么：用组件描述界面

React 是一个用于构建用户界面的 JavaScript 库。

通俗地说，React 主要帮助我们解决一个问题：**如何把复杂页面拆成一个个可以复用、可以组合的小块。**

这些小块就是组件。

例如，一个用户信息卡片可以写成这样：

```tsx
function UserCard() {
  return (
    <div>
      <h2>张三</h2>
      <p>前端开发工程师</p>
    </div>
  );
}
```

这段代码里，`UserCard` 就是一个组件。它描述了页面上应该出现什么内容。

React 的核心思路可以简单理解为：

页面不是一整块难以维护的 HTML，而是由很多组件组合出来的。

比如一个页面可以拆成：

```text
App
├── Header
├── UserList
│   ├── UserCard
│   ├── UserCard
│   └── UserCard
└── Footer
```

每个组件负责一小部分界面。组件之间可以传递数据，也可以根据用户操作更新界面。

所以，React 主要关心的是：

- 页面应该长什么样
  
- 页面如何拆成组件
  
- 数据变化后界面如何更新
  
- 用户操作如何影响组件状态
  

但是，React 本身并不重点负责检查“你传给组件的数据类型是否正确”。

例如，假设我们希望 `UserCard` 接收一个用户名：

```jsx
function UserCard(props) {
  return <h2>{props.name}</h2>;
}

<UserCard name="张三" />;
```

这段代码可以正常工作。

但如果有人不小心这样写：

```jsx
<UserCard name={123} />;
```

React 不一定会提前提醒你这里有问题。它会尽量运行代码，至于运行结果是否符合预期，更多要靠开发者自己判断。

这就是 TypeScript 可以发挥作用的地方。

### TypeScript 负责什么：在运行前发现代码问题

TypeScript 可以理解为 JavaScript 的增强版。

更准确一点说，TypeScript 是在 JavaScript 之上增加了“类型系统”的语言。最终运行在浏览器里的仍然是 JavaScript，但在开发阶段，TypeScript 可以提前帮我们检查很多问题。

例如，在普通 JavaScript 中可以这样写：

```js
function formatPrice(price) {
  return price.toFixed(2);
}

formatPrice(19.9);
formatPrice("19.9");
```

第一行调用没有问题，因为 `19.9` 是数字，数字有 `toFixed` 方法。

第二行调用就有问题，因为 `"19.9"` 是字符串，字符串没有数字的 `toFixed` 方法。这个错误可能要等代码运行到这里时才会暴露。

如果换成 TypeScript：

```ts
function formatPrice(price: number) {
  return price.toFixed(2);
}

formatPrice(19.9);
formatPrice("19.9");
```

TypeScript 会在开发阶段就提示：

```text
Argument of type 'string' is not assignable to parameter of type 'number'.
```

意思是：你传入的是字符串，但这个函数需要的是数字。

这就是 TypeScript 最重要的价值之一：**在代码运行之前，提前发现一部分明显的问题。**

对于初学者来说，可以先把类型理解成一种“说明书”。

比如：

```ts
function formatPrice(price: number) {
  return price.toFixed(2);
}
```

这里的 `price: number` 就是在说明：

这个函数需要一个数字类型的 `price`。

它既告诉 TypeScript 如何检查代码，也告诉其他开发者这个函数应该怎么用。

在 React 项目里，这种“说明书”尤其重要。因为组件经常需要接收外部数据，比如用户名、年龄、商品价格、按钮状态、接口返回结果等。如果没有类型约束，数据一多，错误就很容易隐藏起来。

### React + TypeScript 解决了哪些痛点

React 和 TypeScript 搭配使用，主要不是为了让代码“看起来高级”，而是为了让组件之间的数据关系更清楚。

先看一个没有类型的组件：

```jsx
function ProductCard(props) {
  return (
    <div>
      <h2>{props.title}</h2>
      <p>价格：{props.price}</p>
      <p>{props.inStock ? "有货" : "缺货"}</p>
    </div>
  );
}
```

这个组件看起来不难，但如果你是第一次看到它，你可能需要自己推断：

- `title` 应该是字符串吗？
  
- `price` 是数字还是已经格式化好的字符串？
  
- `inStock` 是布尔值吗？
  
- 这些属性是不是都必须传？
  
- 有没有其他可选属性？
  

如果项目很小，这些问题还能靠记忆解决。但项目一大，组件变多，数据来源变复杂，就很容易出错。

比如有人这样使用组件：

```jsx
<ProductCard title="机械键盘" price="299" inStock="yes" />
```

从人的角度看，这段代码“好像”也能理解。但从程序角度看，问题很多：

- `price` 可能应该是数字，却传了字符串
  
- `inStock` 可能应该是布尔值，却传了 `"yes"`
  
- 后续如果要对 `price` 做数学计算，可能会出错
  
- 如果用 `inStock ? "有货" : "缺货"` 判断，字符串 `"yes"` 虽然也会被当成真值，但这不是清晰可靠的写法
  

使用 TypeScript 后，我们可以明确描述组件需要什么数据：

```tsx
type ProductCardProps = {
  title: string;
  price: number;
  inStock: boolean;
};

function ProductCard(props: ProductCardProps) {
  return (
    <div>
      <h2>{props.title}</h2>
      <p>价格：{props.price}</p>
      <p>{props.inStock ? "有货" : "缺货"}</p>
    </div>
  );
}
```

现在，`ProductCardProps` 就像这个组件的使用说明：

```text
ProductCard 需要：
- title：字符串
- price：数字
- inStock：布尔值
```

如果有人写错：

```tsx
<ProductCard title="机械键盘" price="299" inStock="yes" />
```

TypeScript 会提示错误，因为 `price` 和 `inStock` 的类型不符合要求。

这带来了几个直接好处。

第一，**错误更早暴露**。

很多问题不必等页面运行、用户点击、接口返回后才发现，编辑器里就能看到提示。

第二，**组件更容易理解**。

看到 Props 类型，就知道组件需要什么数据，不用在组件内部一点点猜。

第三，**重构更安全**。

如果你把 `price` 改成 `amount`，TypeScript 可以帮你找出哪些地方还在使用旧字段。

第四，**编辑器提示更友好**。

当你使用组件时，编辑器通常可以自动提示这个组件需要哪些属性、属性是什么类型。

例如，当你输入：

```tsx
<ProductCard />
```

编辑器可能会提示你还缺少：

```text
title
price
inStock
```

这对于初学者非常有帮助，因为类型不仅是在“报错”，也是在辅助你写代码。

### JSX、TSX、`.tsx` 文件之间的关系

学习 React + TypeScript 时，经常会看到几个容易混淆的词：JSX、TSX、`.jsx`、`.tsx`。

我们逐个拆开看。

**JSX 是什么？**

JSX 是一种 JavaScript 的语法扩展。它允许我们在 JavaScript 代码里写类似 HTML 的结构。

例如：

```jsx
function App() {
  return <h1>Hello React</h1>;
}
```

严格来说，`<h1>Hello React</h1>` 不是普通 JavaScript 语法，而是 JSX。React 工具链会把它转换成浏览器可以理解的 JavaScript。

JSX 的好处是：写界面更直观。

如果没有 JSX，写 React 组件会比较啰嗦。初学阶段只需要知道：**JSX 让我们可以用接近 HTML 的方式描述界面。**

**TSX 是什么？**

TSX 可以简单理解为：支持 TypeScript 的 JSX。

也就是说，`.tsx` 文件里既可以写 JSX，又可以写 TypeScript 类型。

比如：

```tsx
type UserCardProps = {
  name: string;
  age: number;
};

function UserCard(props: UserCardProps) {
  return (
    <div>
      <h2>{props.name}</h2>
      <p>{props.age} 岁</p>
    </div>
  );
}
```

这段代码同时包含：

- JSX：`<div>`、`<h2>`、`<p>`
  
- TypeScript 类型：`type UserCardProps`
  
- React 组件：`UserCard`
  

所以，在 React + TypeScript 项目中，只要一个文件里要写组件 JSX，通常就使用 `.tsx`。

**`.ts` 和 `.tsx` 有什么区别？**

可以先这样理解：

|文件后缀|通常用途|
|---|---|
|`.ts`|写普通 TypeScript 代码，不包含 JSX|
|`.tsx`|写 React 组件，包含 JSX|
|`.js`|普通 JavaScript 文件|
|`.jsx`|使用 JSX 的 JavaScript React 组件|

比如，工具函数通常可以放在 `.ts` 文件中：

```ts
export function formatPrice(price: number) {
  return `￥${price.toFixed(2)}`;
}
```

而 React 组件通常放在 `.tsx` 文件中：

```tsx
function ProductCard() {
  return <div>商品卡片</div>;
}
```

初学阶段可以记住一个简单规则：

写 React 组件，优先用 `.tsx`。  
写普通工具函数、类型定义、配置逻辑，通常用 `.ts`。

当然，真实项目中会有更细的组织方式，比如把类型单独放在 `types.ts`，把请求函数放在 `api.ts`，把组件放在 `UserCard.tsx`。这些内容我们会在后面的项目实践和最佳实践章节慢慢展开。

### 初学者应该如何看待“类型”：不是负担，而是说明书

很多初学者第一次写 TypeScript，会觉得类型很烦。

比如原来写 JavaScript：

```jsx
function Welcome(props) {
  return <h1>你好，{props.name}</h1>;
}
```

现在写 TypeScript：

```tsx
type WelcomeProps = {
  name: string;
};

function Welcome(props: WelcomeProps) {
  return <h1>你好，{props.name}</h1>;
}
```

看起来代码确实变多了。

但这多出来的部分不是无意义的模板代码，而是在告诉你和 TypeScript：

这个组件需要一个 `name`，并且它必须是字符串。

当组件很简单时，类型的价值可能不明显。但当组件变复杂时，类型会显著降低理解成本。

比如下面这个组件：

```tsx
type OrderStatus = "pending" | "paid" | "shipped" | "cancelled";

type OrderCardProps = {
  orderId: string;
  totalPrice: number;
  status: OrderStatus;
};

function OrderCard(props: OrderCardProps) {
  return (
    <div>
      <h2>订单号：{props.orderId}</h2>
      <p>总价：{props.totalPrice}</p>
      <p>状态：{props.status}</p>
    </div>
  );
}
```

哪怕你不看组件内部实现，只看类型，也能大概知道这个组件是做什么的。

它接收：

- 一个订单号
  
- 一个总价
  
- 一个订单状态
  

而且订单状态只能是：

```ts
"pending" | "paid" | "shipped" | "cancelled"
```

这比随便传一个字符串可靠得多。

错误写法：

```tsx
<OrderCard orderId="A001" totalPrice={199} status="done" />
```

这里的 `"done"` 不在允许范围内，TypeScript 会提醒你。

正确写法：

```tsx
<OrderCard orderId="A001" totalPrice={199} status="paid" />
```

这就是类型带来的约束能力。

不过，初学者也不需要一开始就追求“类型写得非常完美”。学习 React 中的 TypeScript，可以先遵循一个务实原则：

**先给组件输入、状态和接口数据写清楚类型。复杂类型以后再逐步学习。**

也就是说，刚开始你不需要立刻掌握所有 TypeScript 高级语法。你只需要先能回答这些问题：

- 这个组件需要哪些 Props？
  
- 每个 Props 分别是什么类型？
  
- 这个 State 保存的是什么数据？
  
- 接口返回的数据大概长什么样？
  
- 哪些值是固定选项，不能随便传？
  

这些问题恰恰是 React 开发中最常见、最实用的类型使用场景。

到这里，我们已经建立了第一层认知：

React 负责描述和更新界面；TypeScript 负责在开发阶段检查数据使用是否合理；TSX 则让我们可以在 React 组件中同时使用 JSX 和 TypeScript 类型。

接下来就可以进入更具体的基础部分：在 React 开发中，我们最先需要掌握哪些 TypeScript 类型知识。下一章会重点学习字符串、数字、布尔值、数组、对象类型、联合类型、`type` 和 `interface`，这些会成为后面给 Props、State 和接口数据建模的基础。
## 第 2 章：React 开发中最需要掌握的 TypeScript 基础

上一章我们已经建立了整体认知：React 负责描述和更新界面，TypeScript 负责在开发阶段帮助我们检查数据使用是否合理，而 `.tsx` 文件让我们可以在 React 组件中同时写 JSX 和类型。

这一章不打算完整讲完 TypeScript。TypeScript 本身内容很多，如果一开始就学习泛型、条件类型、映射类型、类型体操，反而会增加入门压力。

本章的目标更务实：**先掌握 React 开发中最常用、最容易马上用起来的 TypeScript 基础。**

学完这一章后，你应该能读懂和编写最基础的 Props 类型、State 类型和接口数据类型。

### 基本类型：描述最简单的数据

TypeScript 最基础的作用，就是告诉代码：某个值应该是什么类型。

最常见的基本类型有：

```ts
let username: string = "张三";
let age: number = 18;
let isActive: boolean = true;
```

这里的含义很直接：

```text
username 必须是字符串
age 必须是数字
isActive 必须是布尔值
```

如果写错，TypeScript 会提示：

```ts
let age: number = "18";
```

这里 `"18"` 是字符串，不是数字，所以会报错。

在 React 中，这些基本类型经常出现在 Props 中。例如：

```tsx
type UserCardProps = {
  name: string;
  age: number;
  isOnline: boolean;
};

function UserCard(props: UserCardProps) {
  return (
    <div>
      <h2>{props.name}</h2>
      <p>年龄：{props.age}</p>
      <p>{props.isOnline ? "在线" : "离线"}</p>
    </div>
  );
}
```

这个组件需要三个数据：

```text
name：用户名，字符串
age：年龄，数字
isOnline：是否在线，布尔值
```

正确使用方式：

```tsx
<UserCard name="张三" age={18} isOnline={true} />
```

错误使用方式：

```tsx
<UserCard name="张三" age="18" isOnline="yes" />
```

这里有两个问题：

```text
age 需要 number，但传入了 string
isOnline 需要 boolean，但传入了 string
```

初学者要特别注意：在 JSX 中，字符串可以直接写在引号里，但数字和布尔值通常要写在 `{}` 里。

```tsx
<UserCard name="张三" age={18} isOnline={true} />
```

不要写成：

```tsx
<UserCard name="张三" age="18" isOnline="true" />
```

因为 `"18"` 和 `"true"` 都是字符串，不是数字和布尔值。

### 数组类型：描述一组相同结构的数据

React 页面中经常要渲染列表，比如用户列表、商品列表、文章列表、菜单列表。这时我们就需要数组类型。

普通 TypeScript 中可以这样写：

```ts
const names: string[] = ["张三", "李四", "王五"];
const scores: number[] = [90, 85, 100];
```

也可以写成另一种形式：

```ts
const names: Array<string> = ["张三", "李四", "王五"];
```

对于初学者来说，先使用 `string[]`、`number[]` 这种写法就够了，更直观。

在 React 中，数组常常配合 `map` 渲染列表：

```tsx
const names: string[] = ["张三", "李四", "王五"];

function UserList() {
  return (
    <ul>
      {names.map((name) => (
        <li key={name}>{name}</li>
      ))}
    </ul>
  );
}
```

这里 `names` 是字符串数组，所以 `map` 里的 `name` 会被 TypeScript 推断为 `string`。

如果是对象数组，会更接近真实业务场景：

```tsx
type User = {
  id: number;
  name: string;
  age: number;
};

const users: User[] = [
  { id: 1, name: "张三", age: 18 },
  { id: 2, name: "李四", age: 20 },
  { id: 3, name: "王五", age: 22 },
];

function UserList() {
  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>
          {user.name} - {user.age} 岁
        </li>
      ))}
    </ul>
  );
}
```

这里的关键点是：

```ts
const users: User[] = [...]
```

意思是：`users` 是一个数组，数组里的每一项都必须符合 `User` 这个结构。

如果少写字段：

```ts
const users: User[] = [
  { id: 1, name: "张三" },
];
```

TypeScript 会提示缺少 `age`。

如果字段类型写错：

```ts
const users: User[] = [
  { id: 1, name: "张三", age: "18" },
];
```

TypeScript 会提示 `age` 应该是数字，而不是字符串。

这对于 React 列表渲染非常重要，因为页面通常不是凭空写死的，而是根据一组数据渲染出来的。

### 对象类型：描述组件需要的数据形状

在 React + TypeScript 中，对象类型非常核心。

因为组件的 Props 本质上就是一个对象。

比如：

```tsx
<UserCard name="张三" age={18} isOnline={true} />
```

从组件内部看，收到的 `props` 大致可以理解成：

```ts
{
  name: "张三",
  age: 18,
  isOnline: true
}
```

所以我们需要用对象类型来描述 Props 的形状：

```tsx
type UserCardProps = {
  name: string;
  age: number;
  isOnline: boolean;
};

function UserCard(props: UserCardProps) {
  return (
    <div>
      <h2>{props.name}</h2>
      <p>年龄：{props.age}</p>
      <p>{props.isOnline ? "在线" : "离线"}</p>
    </div>
  );
}
```

这里的 `UserCardProps` 就是在描述：

```text
UserCard 组件接收一个对象
这个对象里有 name、age、isOnline 三个属性
每个属性都有明确类型
```

对象类型也可以嵌套。

例如一个商品对象：

```ts
type Product = {
  id: number;
  title: string;
  price: number;
  category: {
    id: number;
    name: string;
  };
};
```

对应数据可能是：

```ts
const product: Product = {
  id: 1,
  title: "机械键盘",
  price: 299,
  category: {
    id: 10,
    name: "数码配件",
  },
};
```

在组件中使用：

```tsx
type ProductCardProps = {
  product: Product;
};

function ProductCard(props: ProductCardProps) {
  return (
    <div>
      <h2>{props.product.title}</h2>
      <p>价格：{props.product.price}</p>
      <p>分类：{props.product.category.name}</p>
    </div>
  );
}
```

这种写法在真实项目中非常常见。

不过初学阶段要注意：对象类型不要一开始就设计得过度复杂。先把真实用到的字段描述清楚即可，不要为了“完整”把暂时不用的字段都写进去。

### 联合类型：限制一个值只能是几种可能之一

联合类型是 React 开发中非常实用的 TypeScript 能力。

它的写法是用 `|` 表示“或者”。

例如：

```ts
type Status = "loading" | "success" | "error";
```

这表示 `Status` 只能是三个字符串之一：

```text
loading
success
error
```

不能是其他值。

来看一个组件：

```tsx
type Status = "loading" | "success" | "error";

type StatusMessageProps = {
  status: Status;
};

function StatusMessage(props: StatusMessageProps) {
  if (props.status === "loading") {
    return <p>加载中...</p>;
  }

  if (props.status === "success") {
    return <p>加载成功</p>;
  }

  return <p>加载失败</p>;
}
```

正确使用：

```tsx
<StatusMessage status="loading" />
<StatusMessage status="success" />
<StatusMessage status="error" />
```

错误使用：

```tsx
<StatusMessage status="done" />
```

因为 `"done"` 不在允许范围内。

联合类型特别适合描述固定选项，比如：

```ts
type ButtonType = "primary" | "secondary" | "danger";

type Size = "small" | "medium" | "large";

type Theme = "light" | "dark";
```

在 React 组件中经常会看到这样的写法：

```tsx
type ButtonProps = {
  text: string;
  type: "primary" | "secondary" | "danger";
};

function Button(props: ButtonProps) {
  return <button>{props.text}</button>;
}
```

使用时：

```tsx
<Button text="保存" type="primary" />
<Button text="删除" type="danger" />
```

如果有人写：

```tsx
<Button text="保存" type="blue" />
```

TypeScript 会提示错误。

这比简单写成 `string` 更安全。

对比一下：

```ts
type ButtonProps = {
  text: string;
  type: string;
};
```

这种写法虽然允许传字符串，但太宽泛了。`"primary"` 可以，`"danger"` 可以，`"abc"`、`"随便写"` 也可以。TypeScript 没法帮你判断这个字符串是不是一个合法按钮类型。

更好的写法是：

```ts
type ButtonProps = {
  text: string;
  type: "primary" | "secondary" | "danger";
};
```

初学者可以先记住：

**当一个值只能从几个固定选项中选择时，优先考虑联合类型。**

### `type` 与 `interface`：两种常见的类型声明方式

在 React + TypeScript 代码里，你经常会看到两种写法：

```ts
type User = {
  id: number;
  name: string;
};
```

还有：

```ts
interface User {
  id: number;
  name: string;
}
```

它们都可以用来描述对象结构。

例如用 `type` 写 Props：

```tsx
type UserCardProps = {
  name: string;
  age: number;
};

function UserCard(props: UserCardProps) {
  return (
    <div>
      {props.name} - {props.age}
    </div>
  );
}
```

用 `interface` 也可以：

```tsx
interface UserCardProps {
  name: string;
  age: number;
}

function UserCard(props: UserCardProps) {
  return (
    <div>
      {props.name} - {props.age}
    </div>
  );
}
```

对于初学者来说，现阶段不用纠结它们所有细节差异。可以先采用一个简单规则：

**在 React 组件 Props 中，`type` 和 `interface` 都能用。团队有规范就跟团队；没有规范时，先统一用 `type` 也完全可以。**

为什么很多示例喜欢用 `type`？

因为 `type` 不只可以描述对象，还可以方便地描述联合类型：

```ts
type Status = "loading" | "success" | "error";
```

而 `interface` 更常用于描述对象结构：

```ts
interface User {
  id: number;
  name: string;
}
```

在本笔记后续章节中，为了降低初学成本，我们会优先使用 `type` 来定义 Props、State 和一些简单的数据模型。等你熟悉之后，再根据项目规范选择 `type` 或 `interface`。

### 可选属性：有些数据不一定传

有些 Props 不是必须的。

比如一个用户卡片组件，`name` 必须有，但 `description` 可以没有。

这时可以使用 `?` 表示可选属性：

```tsx
type UserCardProps = {
  name: string;
  description?: string;
};

function UserCard(props: UserCardProps) {
  return (
    <div>
      <h2>{props.name}</h2>
      {props.description && <p>{props.description}</p>}
    </div>
  );
}
```

这里的：

```ts
description?: string;
```

表示：

```text
description 可以是 string
也可以不传
```

所以这两种写法都可以：

```tsx
<UserCard name="张三" description="前端开发工程师" />
<UserCard name="李四" />
```

但是要注意，可选属性在使用时需要考虑它不存在的情况。

错误示例：

```tsx
type UserCardProps = {
  name: string;
  description?: string;
};

function UserCard(props: UserCardProps) {
  return <p>{props.description.length}</p>;
}
```

这段代码可能会报错，因为 `description` 有可能是 `undefined`。如果没有传 `description`，你就不能直接访问它的 `length`。

更安全的写法：

```tsx
function UserCard(props: UserCardProps) {
  return <p>{props.description?.length ?? 0}</p>;
}
```

这里用了两个常见语法：

```ts
props.description?.length
```

表示：如果 `description` 存在，就读取它的 `length`；如果不存在，就得到 `undefined`。

```ts
?? 0
```

表示：如果前面的结果是 `null` 或 `undefined`，就使用默认值 `0`。

也可以使用条件判断：

```tsx
function UserCard(props: UserCardProps) {
  return (
    <div>
      <h2>{props.name}</h2>
      {props.description ? (
        <p>简介长度：{props.description.length}</p>
      ) : (
        <p>暂无简介</p>
      )}
    </div>
  );
}
```

初学阶段可以先记住：

**只要属性是可选的，使用它之前就要考虑“它可能不存在”。**

### 默认值与类型推导：不是所有地方都要手写类型

TypeScript 并不要求你给每一个变量都手动写类型。很多时候，它可以根据初始值自动推断类型。

例如：

```ts
const username = "张三";
const age = 18;
const isActive = true;
```

TypeScript 可以自动推断：

```text
username 是 string
age 是 number
isActive 是 boolean
```

所以没必要每次都写成：

```ts
const username: string = "张三";
const age: number = 18;
const isActive: boolean = true;
```

在 React 中也是一样。

例如：

```tsx
function Counter() {
  const count = 0;

  return <p>{count}</p>;
}
```

TypeScript 能知道 `count` 是数字。

对于函数参数和组件 Props，通常更需要明确类型，因为它们来自外部。

例如：

```tsx
type WelcomeProps = {
  name: string;
};

function Welcome(props: WelcomeProps) {
  return <h1>你好，{props.name}</h1>;
}
```

这里 `props` 是外部传进来的，所以我们应该明确它的结构。

默认值也很常见。比如：

```tsx
type ButtonProps = {
  text: string;
  size?: "small" | "medium" | "large";
};

function Button(props: ButtonProps) {
  const size = props.size ?? "medium";

  return <button>{props.text} - {size}</button>;
}
```

这里 `size` 是可选的。如果外部没有传，就默认使用 `"medium"`。

也可以在参数解构时设置默认值：

```tsx
type ButtonProps = {
  text: string;
  size?: "small" | "medium" | "large";
};

function Button({ text, size = "medium" }: ButtonProps) {
  return <button>{text} - {size}</button>;
}
```

这段代码更简洁。

它表示：

```text
如果传了 size，就使用传入的 size
如果没传 size，就使用 "medium"
```

正确使用：

```tsx
<Button text="保存" />
<Button text="删除" size="large" />
```

错误使用：

```tsx
<Button text="取消" size="big" />
```

因为 `"big"` 不在 `"small" | "medium" | "large"` 这个范围内。

初学者可以先形成一个判断：

```text
局部变量：很多时候可以依赖类型推导
函数参数、组件 Props、接口数据：通常应该明确写类型
```

### 初学阶段暂时不用深究的 TypeScript 内容

TypeScript 很强大，但不代表一开始就要把所有内容都学完。

在 React 入门阶段，下面这些内容可以先知道名字，不必急着深入：

|内容|初学阶段建议|
|---|---|
|泛型|先会看简单形式，后面学习 Hooks、组件复用时再深入|
|工具类型|如 `Partial`、`Pick`、`Omit`，后面做类型复用时再学|
|条件类型|暂时不用深入|
|映射类型|暂时不用深入|
|类型声明文件 `.d.ts`|后面遇到第三方库类型问题时再讲|
|类型体操|入门 React 完全不需要优先学习|

更重要的是先掌握这些高频基础：

```text
string / number / boolean
数组类型
对象类型
联合类型
type
可选属性
类型推导
```

这些已经足够支撑你写出很多 React + TypeScript 组件。

比如我们可以综合一下本章内容，写一个简单的商品卡片组件：

```tsx
type ProductStatus = "available" | "soldOut";

type Product = {
  id: number;
  title: string;
  price: number;
  status: ProductStatus;
  description?: string;
};

type ProductCardProps = {
  product: Product;
};

function ProductCard({ product }: ProductCardProps) {
  const statusText = product.status === "available" ? "有货" : "已售罄";

  return (
    <div>
      <h2>{product.title}</h2>
      <p>价格：￥{product.price}</p>
      <p>状态：{statusText}</p>
      {product.description && <p>简介：{product.description}</p>}
    </div>
  );
}
```

这段代码里已经用到了：

```text
对象类型：Product、ProductCardProps
联合类型：ProductStatus
数字类型：id、price
字符串类型：title、description
可选属性：description?
Props 类型：ProductCardProps
条件渲染：product.description && ...
```

这就是 React 中 TypeScript 的典型入门用法。

到这里，我们已经补齐了最小必要的 TypeScript 基础。接下来就可以把这些知识放进真实项目环境中，看看一个 React + TypeScript 项目应该如何创建，项目目录里有哪些关键文件，以及 `.ts`、`.tsx`、`tsconfig.json` 分别承担什么角色。
## 第 3 章：搭建一个 React + TypeScript 项目

前两章我们先建立了整体认知，又补充了 React 开发中最常用的 TypeScript 基础。现在可以把这些知识放进真实项目里了。

本章会带你认识一个 React + TypeScript 项目是如何创建的，项目目录里有哪些关键文件，以及 `.ts`、`.tsx`、`tsconfig.json` 分别承担什么角色。

这一章的重点不是一次性讲完所有工程化细节，而是让你先能看懂项目结构，并能写出第一个可运行的 TSX 组件。

### 使用 Vite 创建 React + TypeScript 项目

现在创建 React 项目，常见选择是使用 Vite。

Vite 是一个现代前端构建工具。对初学者来说，可以先把它理解成一个“项目启动器 + 开发服务器 + 打包工具”。

它主要帮我们做这些事情：

- 创建项目基础结构
  
- 启动本地开发服务
  
- 让浏览器能运行 React 和 TypeScript 代码
  
- 在开发时提供快速刷新
  
- 最终把项目打包成可以部署的静态文件
  

如果你已经安装了 Node.js，可以在终端中执行：

```bash
npm create vite@latest my-react-ts-app
```

执行后，命令行会让你选择项目模板。

通常选择：

```text
Framework: React
Variant: TypeScript
```

也可以一步到位使用：

```bash
npm create vite@latest my-react-ts-app -- --template react-ts
```

进入项目目录：

```bash
cd my-react-ts-app
```

安装依赖：

```bash
npm install
```

启动开发服务器：

```bash
npm run dev
```

启动成功后，终端通常会显示类似这样的地址：

```text
Local: http://localhost:5173/
```

在浏览器中打开这个地址，就能看到 React 项目默认页面。

这里先不用纠结 Vite 内部做了什么。初学阶段只需要知道：

```text
npm create vite@latest ... 负责创建项目
npm install 负责安装依赖
npm run dev 负责启动开发环境
```

如果你使用的是 `pnpm` 或 `yarn`，命令会略有不同，例如：

```bash
pnpm create vite my-react-ts-app --template react-ts
cd my-react-ts-app
pnpm install
pnpm dev
```

或者：

```bash
yarn create vite my-react-ts-app --template react-ts
cd my-react-ts-app
yarn
yarn dev
```

本笔记后续示例会默认使用 `npm`，但代码本身和包管理工具关系不大。

### 项目目录中的关键文件

创建完成后，一个 Vite + React + TypeScript 项目通常长这样：

```text
my-react-ts-app
├── node_modules
├── public
├── src
│   ├── assets
│   ├── App.css
│   ├── App.tsx
│   ├── index.css
│   ├── main.tsx
│   └── vite-env.d.ts
├── .gitignore
├── eslint.config.js
├── index.html
├── package.json
├── package-lock.json
├── README.md
├── tsconfig.app.json
├── tsconfig.json
├── tsconfig.node.json
└── vite.config.ts
```

不同版本的 Vite 生成的文件可能略有差异，但核心结构基本类似。

先看几个最重要的文件和目录。

|文件或目录|作用|
|---|---|
|`src`|主要源代码目录，我们大多数代码都会写在这里|
|`src/main.tsx`|React 应用入口文件|
|`src/App.tsx`|默认的根组件|
|`src/index.css`|全局样式|
|`package.json`|项目配置、依赖和脚本命令|
|`index.html`|页面 HTML 模板|
|`tsconfig.json`|TypeScript 配置入口|
|`vite.config.ts`|Vite 配置文件|
|`node_modules`|安装后的第三方依赖|

其中，初学阶段最应该关注的是：

```text
src/main.tsx
src/App.tsx
package.json
tsconfig.json
```

先看 `package.json`。

它通常包含类似内容：

```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "@vitejs/plugin-react": "latest",
    "vite": "latest",
    "react": "latest",
    "react-dom": "latest"
  },
  "devDependencies": {
    "typescript": "latest"
  }
}
```

这里最常用的是 `scripts`。

当你执行：

```bash
npm run dev
```

实际上就是在执行：

```bash
vite
```

也就是启动 Vite 开发服务器。

再看 `src/main.tsx`，它通常类似这样：

```tsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import "./index.css";
import App from "./App.tsx";

createRoot(document.getElementById("root")!).render(
  <StrictMode>
    <App />
  </StrictMode>
);
```

这段代码是 React 应用的入口。

它做了几件事：

```text
1. 引入 React 的 StrictMode
2. 引入 createRoot，用来创建 React 应用根节点
3. 引入全局 CSS
4. 引入 App 组件
5. 找到 HTML 中 id 为 root 的元素
6. 把 <App /> 渲染到这个元素中
```

其中这一行初学者可能会有点疑惑：

```tsx
document.getElementById("root")!
```

后面的 `!` 是 TypeScript 的非空断言。

它的意思是：我确认这里一定能找到这个元素，不会是 `null`。

因为 `index.html` 里通常有：

```html
<div id="root"></div>
```

所以 React 可以把应用挂载到这个 DOM 节点上。

不过，`!` 不要随便乱用。它相当于告诉 TypeScript：“这里你别担心，我保证它有值。”如果你保证错了，运行时仍然可能出问题。

初学阶段先知道它的含义即可，后面讲常见报错和类型断言时会再详细展开。

### `.tsx`、`.ts`、`.jsx`、`.js` 的区别

第一章我们已经简单区分过这些文件后缀，这里结合真实项目再梳理一遍。

在 React + TypeScript 项目中，最常见的是 `.tsx` 和 `.ts`。

|后缀|是否使用 TypeScript|是否可以写 JSX|常见用途|
|---|---|---|---|
|`.js`|否|通常不写 JSX|普通 JavaScript 文件|
|`.jsx`|否|可以|React 组件|
|`.ts`|是|不写 JSX|工具函数、类型、配置、请求逻辑|
|`.tsx`|是|可以|React 组件|

例如，React 组件通常写在 `.tsx` 文件中。

```tsx
type UserCardProps = {
  name: string;
};

function UserCard({ name }: UserCardProps) {
  return <h2>你好，{name}</h2>;
}

export default UserCard;
```

因为这里使用了 JSX：

```tsx
<h2>你好，{name}</h2>
```

所以文件应该是 `.tsx`。

而普通工具函数不需要 JSX，可以写在 `.ts` 文件中：

```ts
export function formatPrice(price: number) {
  return `￥${price.toFixed(2)}`;
}
```

类型定义也可以放在 `.ts` 文件中：

```ts
export type Product = {
  id: number;
  title: string;
  price: number;
};
```

一个简单规则是：

```text
只要文件里写了类似 <div>...</div> 的 JSX，就用 .tsx。
如果只是普通函数、类型、常量、请求逻辑，就用 .ts。
```

初学者常见错误是：在 `.ts` 文件里写 JSX。

例如创建了一个 `UserCard.ts`，里面写：

```tsx
function UserCard() {
  return <div>用户卡片</div>;
}
```

这时可能会出现语法错误。原因不是组件写错了，而是文件后缀不对。应该改成：

```text
UserCard.tsx
```

### `tsconfig.json` 大概在管什么

`tsconfig.json` 是 TypeScript 的配置文件。

它告诉 TypeScript：这个项目应该按照什么规则检查代码、如何理解模块、是否启用严格检查等。

Vite 创建的 React + TypeScript 项目里，可能会有多个 TypeScript 配置文件，例如：

```text
tsconfig.json
tsconfig.app.json
tsconfig.node.json
```

初学阶段不需要深入研究每一项配置。你只需要知道：**TypeScript 检查代码时，会参考这些配置文件。**

比如你可能会看到类似配置：

```json
{
  "compilerOptions": {
    "strict": true,
    "jsx": "react-jsx"
  }
}
```

其中两个比较重要。

`strict` 表示是否启用严格类型检查。

```json
"strict": true
```

这会让 TypeScript 更严格地检查代码。例如变量可能是 `null` 或 `undefined` 时，它会提醒你先处理这种情况。

严格模式一开始可能会让你看到更多红线，但它能帮助你养成更安全的代码习惯。对于学习 React + TypeScript，我建议不要急着关闭它。

`jsx` 表示 TypeScript 如何处理 JSX。

```json
"jsx": "react-jsx"
```

这和 React 的 JSX 编译方式有关。初学阶段不用修改它，保持模板默认配置即可。

再看一个简化版：

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "useDefineForClassFields": true,
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "allowImportingTsExtensions": true,
    "strict": true,
    "jsx": "react-jsx"
  },
  "include": ["src"]
}
```

其中：

```json
"include": ["src"]
```

表示 TypeScript 主要检查 `src` 目录下的代码。

对初学者来说，可以先这样理解 `tsconfig.json`：

```text
它不是业务代码，而是 TypeScript 的规则说明书。
它决定 TypeScript 用什么标准检查你的项目。
```

后续如果遇到一些类型检查行为，比如“为什么可能为 null 会报错”“为什么导入路径报错”，很多时候都和 TypeScript 配置有关。但刚开始不需要主动改它。

### 第一个可运行的 TSX 组件

现在我们来写一个自己的组件。

先在 `src` 目录下新建一个文件：

```text
src/UserCard.tsx
```

写入下面代码：

```tsx
type UserCardProps = {
  name: string;
  age: number;
  isOnline: boolean;
};

function UserCard({ name, age, isOnline }: UserCardProps) {
  return (
    <div>
      <h2>{name}</h2>
      <p>年龄：{age}</p>
      <p>状态：{isOnline ? "在线" : "离线"}</p>
    </div>
  );
}

export default UserCard;
```

这里我们做了几件事。

首先定义 Props 类型：

```tsx
type UserCardProps = {
  name: string;
  age: number;
  isOnline: boolean;
};
```

它表示 `UserCard` 组件需要三个属性：

```text
name：字符串
age：数字
isOnline：布尔值
```

然后定义组件：

```tsx
function UserCard({ name, age, isOnline }: UserCardProps) {
  return (
    <div>
      <h2>{name}</h2>
      <p>年龄：{age}</p>
      <p>状态：{isOnline ? "在线" : "离线"}</p>
    </div>
  );
}
```

这里使用了解构写法：

```tsx
{ name, age, isOnline }
```

它等价于从 `props` 中取出这三个属性。

也就是说，下面两种写法表达的意思接近。

第一种，直接使用 `props`：

```tsx
function UserCard(props: UserCardProps) {
  return (
    <div>
      <h2>{props.name}</h2>
      <p>年龄：{props.age}</p>
      <p>状态：{props.isOnline ? "在线" : "离线"}</p>
    </div>
  );
}
```

第二种，参数中解构：

```tsx
function UserCard({ name, age, isOnline }: UserCardProps) {
  return (
    <div>
      <h2>{name}</h2>
      <p>年龄：{age}</p>
      <p>状态：{isOnline ? "在线" : "离线"}</p>
    </div>
  );
}
```

两种都可以。后续笔记会根据场景选择更清晰的写法。

最后这一行：

```tsx
export default UserCard;
```

表示把这个组件导出，让其他文件可以使用它。

接着打开 `src/App.tsx`，改成：

```tsx
import UserCard from "./UserCard";

function App() {
  return (
    <main>
      <h1>用户列表</h1>

      <UserCard name="张三" age={18} isOnline={true} />
      <UserCard name="李四" age={22} isOnline={false} />
    </main>
  );
}

export default App;
```

现在浏览器页面中应该能看到：

```text
用户列表

张三
年龄：18
状态：在线

李四
年龄：22
状态：离线
```

如果你故意写错：

```tsx
<UserCard name="王五" age="20" isOnline="yes" />
```

TypeScript 会提示错误。

因为：

```text
age 需要 number，但传入了 string
isOnline 需要 boolean，但传入了 string
```

正确写法应该是：

```tsx
<UserCard name="王五" age={20} isOnline={true} />
```

这里再次体现了前两章讲过的内容：

```text
React 负责把 UserCard 渲染到页面上
TypeScript 负责检查传给 UserCard 的数据是否符合 UserCardProps
.tsx 文件让我们可以同时写 JSX 和类型
```

### 初学者搭项目时常见的问题

刚开始搭建 React + TypeScript 项目时，很多问题不是代码逻辑错了，而是环境、文件后缀或依赖没有处理好。

**命令无法执行**

如果执行：

```bash
npm create vite@latest my-react-ts-app
```

提示找不到 `npm`，通常说明 Node.js 没有安装，或者安装后环境变量没有配置好。

可以先检查：

```bash
node -v
npm -v
```

如果能看到版本号，说明 Node.js 和 npm 基本可用。

**页面没有自动更新**

正常情况下，`npm run dev` 启动后，修改 `src/App.tsx` 并保存，浏览器会自动更新。

如果没有更新，可以检查：

```text
开发服务器是否还在运行
终端是否有报错
浏览器是否打开的是正确的 localhost 地址
文件是否保存成功
```

**组件导入路径写错**

例如你的文件是：

```text
src/UserCard.tsx
```

在 `App.tsx` 中应该写：

```tsx
import UserCard from "./UserCard";
```

不要写成：

```tsx
import UserCard from "UserCard";
```

`"./UserCard"` 中的 `./` 表示当前目录。

**文件后缀写错**

如果组件文件里写了 JSX，文件应该是 `.tsx`。

错误：

```text
UserCard.ts
```

正确：

```text
UserCard.tsx
```

**忘记导出或导入组件**

如果在 `UserCard.tsx` 里没有写：

```tsx
export default UserCard;
```

那么在 `App.tsx` 中就不能这样导入：

```tsx
import UserCard from "./UserCard";
```

组件要被其他文件使用，就需要导出。

**把数字和布尔值写成字符串**

错误：

```tsx
<UserCard name="张三" age="18" isOnline="true" />
```

正确：

```tsx
<UserCard name="张三" age={18} isOnline={true} />
```

这是 React + TypeScript 初学阶段非常常见的错误。记住：字符串用引号，数字和布尔值通常用 `{}`。

到这里，我们已经完成了第一个 React + TypeScript 项目中的基本实践：创建项目、认识目录、理解入口文件，并写出了一个带 Props 类型的 TSX 组件。

下一章会继续深入这个最核心的部分：**如何给组件和 Props 添加类型**。我们会更系统地讨论组件本质、Props 的作用、可选 Props、默认值、`children` 的类型，以及传错属性时 TypeScript 是如何帮助我们发现问题的。
## 第 4 章：给组件和 Props 添加类型

上一章我们已经搭建了一个 React + TypeScript 项目，并写出了第一个带 Props 类型的 `UserCard` 组件。

这一章会继续深入 React + TypeScript 中最核心、最高频的部分：**如何给组件和 Props 添加类型。**

在 React 开发中，组件是构建页面的基本单位，而 Props 是组件接收外部数据的方式。可以说，只要你在写 React 组件，就几乎一定会遇到 Props 类型。

本章会重点解决几个问题：

```text
组件为什么可以看成一个函数？
Props 到底是什么？
如何用 type 描述 Props？
可选 Props 和默认值怎么写？
children 的类型应该怎么处理？
传错属性时 TypeScript 如何帮我们发现问题？
```

### 组件本质上是一个函数

在 React 中，最常见的组件写法是函数组件。

例如：

```tsx
function Welcome() {
  return <h1>你好，React</h1>;
}
```

这个 `Welcome` 就是一个组件。

它看起来像 HTML 标签一样被使用：

```tsx
<Welcome />
```

但从 JavaScript 的角度看，它本质上是一个函数。

这个函数返回一段 JSX，React 再根据这段 JSX 渲染页面。

也就是说，你可以先简单理解为：

```text
React 组件 = 返回界面结构的函数
```

比如：

```tsx
function UserCard() {
  return (
    <div>
      <h2>张三</h2>
      <p>前端开发工程师</p>
    </div>
  );
}
```

这个组件每次渲染出来的内容都是固定的：

```text
张三
前端开发工程师
```

但真实项目中，组件通常不能只展示固定内容。我们希望同一个组件可以展示不同用户、不同商品、不同文章。

这时就需要 Props。

### Props 是组件的输入

Props 可以理解为组件的外部输入。

比如我们希望 `UserCard` 既可以展示张三，也可以展示李四：

```tsx
function App() {
  return (
    <main>
      <UserCard name="张三" job="前端开发工程师" />
      <UserCard name="李四" job="后端开发工程师" />
    </main>
  );
}
```

这里的：

```tsx
<UserCard name="张三" job="前端开发工程师" />
```

就是在给 `UserCard` 组件传递 Props。

从组件内部看，React 会把这些属性组合成一个对象，大致类似：

```ts
{
  name: "张三",
  job: "前端开发工程师"
}
```

所以组件可以这样接收：

```tsx
function UserCard(props: { name: string; job: string }) {
  return (
    <div>
      <h2>{props.name}</h2>
      <p>{props.job}</p>
    </div>
  );
}
```

这里的 `props` 就是组件收到的输入。

这一行：

```tsx
function UserCard(props: { name: string; job: string }) {
```

表示 `UserCard` 组件接收一个对象，这个对象必须有：

```text
name：字符串
job：字符串
```

如果正确传入：

```tsx
<UserCard name="张三" job="前端开发工程师" />
```

没有问题。

如果漏传：

```tsx
<UserCard name="张三" />
```

TypeScript 会提示缺少 `job`。

如果类型传错：

```tsx
<UserCard name="张三" job={123} />
```

TypeScript 会提示 `job` 应该是字符串，而不是数字。

这就是 Props 类型最直接的价值：**明确组件需要什么数据，并在使用组件时提前检查。**

不过，把类型直接写在函数参数里，只适合非常简单的组件。稍微复杂一点，就建议把 Props 类型单独抽出来。

### 用 `type` 描述 Props

更常见、更推荐的写法是用 `type` 单独定义 Props。

例如：

```tsx
type UserCardProps = {
  name: string;
  job: string;
};

function UserCard(props: UserCardProps) {
  return (
    <div>
      <h2>{props.name}</h2>
      <p>{props.job}</p>
    </div>
  );
}
```

这里我们定义了一个类型：

```tsx
type UserCardProps = {
  name: string;
  job: string;
};
```

它的意思是：

```text
UserCardProps 是一个对象类型
这个对象有 name 和 job 两个属性
它们都必须是字符串
```

然后在组件参数中使用它：

```tsx
function UserCard(props: UserCardProps) {
```

这表示 `props` 必须符合 `UserCardProps` 的结构。

也可以使用参数解构，让代码更简洁：

```tsx
type UserCardProps = {
  name: string;
  job: string;
};

function UserCard({ name, job }: UserCardProps) {
  return (
    <div>
      <h2>{name}</h2>
      <p>{job}</p>
    </div>
  );
}
```

这两种写法都可以。

使用 `props.xxx` 的写法：

```tsx
function UserCard(props: UserCardProps) {
  return <h2>{props.name}</h2>;
}
```

优点是来源很清晰，一看就知道 `name` 来自 `props`。

使用解构的写法：

```tsx
function UserCard({ name }: UserCardProps) {
  return <h2>{name}</h2>;
}
```

优点是代码更短，组件参数较少时很方便。

后续示例会根据情况选择。初学阶段，两种都应该能看懂。

再看一个更接近真实场景的商品卡片组件：

```tsx
type ProductCardProps = {
  title: string;
  price: number;
  inStock: boolean;
};

function ProductCard({ title, price, inStock }: ProductCardProps) {
  return (
    <div>
      <h2>{title}</h2>
      <p>价格：￥{price}</p>
      <p>{inStock ? "有货" : "缺货"}</p>
    </div>
  );
}
```

使用组件：

```tsx
function App() {
  return (
    <main>
      <ProductCard title="机械键盘" price={299} inStock={true} />
      <ProductCard title="无线鼠标" price={99} inStock={false} />
    </main>
  );
}
```

这里有一个重要细节：数字和布尔值要用 `{}`。

正确：

```tsx
<ProductCard title="机械键盘" price={299} inStock={true} />
```

错误：

```tsx
<ProductCard title="机械键盘" price="299" inStock="true" />
```

`"299"` 是字符串，不是数字；`"true"` 也是字符串，不是布尔值。

这个问题在前面已经出现过，但在 Props 类型学习中非常常见，值得再次提醒。

### Props 可以接收对象，也可以接收对象数组

有时组件接收的不是几个简单字段，而是一个完整对象。

例如，我们先定义一个商品类型：

```tsx
type Product = {
  id: number;
  title: string;
  price: number;
  inStock: boolean;
};
```

然后让组件接收一个 `product`：

```tsx
type ProductCardProps = {
  product: Product;
};

function ProductCard({ product }: ProductCardProps) {
  return (
    <div>
      <h2>{product.title}</h2>
      <p>价格：￥{product.price}</p>
      <p>{product.inStock ? "有货" : "缺货"}</p>
    </div>
  );
}
```

使用时：

```tsx
const product = {
  id: 1,
  title: "机械键盘",
  price: 299,
  inStock: true,
};

function App() {
  return <ProductCard product={product} />;
}
```

这种写法适合数据本身已经是一个完整对象的情况，比如：

```text
接口返回的商品对象
用户列表中的某个用户对象
文章列表中的某篇文章对象
订单详情中的订单对象
```

如果是列表组件，则可能接收对象数组：

```tsx
type User = {
  id: number;
  name: string;
  age: number;
};

type UserListProps = {
  users: User[];
};

function UserList({ users }: UserListProps) {
  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>
          {user.name} - {user.age} 岁
        </li>
      ))}
    </ul>
  );
}
```

使用时：

```tsx
const users: User[] = [
  { id: 1, name: "张三", age: 18 },
  { id: 2, name: "李四", age: 22 },
];

function App() {
  return <UserList users={users} />;
}
```

这里：

```tsx
users: User[];
```

表示 `users` 是一个数组，数组里的每一项都必须符合 `User` 类型。

如果你写成：

```tsx
const users: User[] = [
  { id: 1, name: "张三", age: 18 },
  { id: 2, name: "李四" },
];
```

第二项缺少 `age`，TypeScript 会提示错误。

这种约束对列表渲染非常有帮助，因为它能保证你在 `map` 中使用的字段确实存在。

### 可选 Props 与默认值

并不是所有 Props 都必须传。

比如一个按钮组件，按钮文字 `text` 必须传，但按钮尺寸 `size` 可以不传。如果不传，就默认使用 `"medium"`。

这时可以使用可选属性：

```tsx
type ButtonProps = {
  text: string;
  size?: "small" | "medium" | "large";
};
```

这里的：

```tsx
size?: "small" | "medium" | "large";
```

表示 `size` 可以传，也可以不传。

组件可以这样写：

```tsx
type ButtonProps = {
  text: string;
  size?: "small" | "medium" | "large";
};

function Button({ text, size = "medium" }: ButtonProps) {
  return (
    <button>
      {text} - {size}
    </button>
  );
}
```

使用时：

```tsx
<Button text="保存" />
<Button text="删除" size="large" />
```

第一行没有传 `size`，组件内部会使用默认值 `"medium"`。

第二行传了 `size="large"`，就使用传入的值。

如果传错：

```tsx
<Button text="保存" size="big" />
```

TypeScript 会提示错误，因为 `"big"` 不在允许范围内。

再看一个用户头像组件：

```tsx
type AvatarProps = {
  username: string;
  imageUrl?: string;
};

function Avatar({ username, imageUrl }: AvatarProps) {
  return (
    <div>
      {imageUrl ? (
        <img src={imageUrl} alt={username} />
      ) : (
        <div>{username.slice(0, 1)}</div>
      )}
    </div>
  );
}
```

这个组件的逻辑是：

```text
如果有 imageUrl，就显示图片头像
如果没有 imageUrl，就显示用户名首字
```

可选 Props 最容易出错的地方是：忘记处理它不存在的情况。

错误示例：

```tsx
type AvatarProps = {
  username: string;
  imageUrl?: string;
};

function Avatar({ username, imageUrl }: AvatarProps) {
  return <img src={imageUrl.toUpperCase()} alt={username} />;
}
```

这里 `imageUrl` 可能是 `undefined`，所以不能直接调用 `toUpperCase()`。

正确做法是先判断：

```tsx
function Avatar({ username, imageUrl }: AvatarProps) {
  if (!imageUrl) {
    return <div>{username.slice(0, 1)}</div>;
  }

  return <img src={imageUrl} alt={username} />;
}
```

或者使用默认值：

```tsx
type AvatarProps = {
  username: string;
  imageUrl?: string;
};

function Avatar({ username, imageUrl = "/default-avatar.png" }: AvatarProps) {
  return <img src={imageUrl} alt={username} />;
}
```

初学阶段可以先记住一句话：

```text
只要一个 Props 后面有 ?，使用它之前就要考虑“不传”的情况。
```

### `children` 的类型应该怎么写

React 中有一种特殊的 Props，叫 `children`。

它表示组件标签中间包裹的内容。

例如：

```tsx
<Card>
  <h2>标题</h2>
  <p>这是一段内容</p>
</Card>
```

这里 `<Card>` 和 `</Card>` 中间的内容，就是 `Card` 组件的 `children`。

如果我们要写一个通用卡片组件，可以这样：

```tsx
type CardProps = {
  children: React.ReactNode;
};

function Card({ children }: CardProps) {
  return <div className="card">{children}</div>;
}
```

使用时：

```tsx
function App() {
  return (
    <Card>
      <h2>用户信息</h2>
      <p>这里展示用户的基本资料。</p>
    </Card>
  );
}
```

这里的关键是：

```tsx
children: React.ReactNode;
```

`React.ReactNode` 可以理解为 React 能渲染的大多数内容，包括：

```text
字符串
数字
JSX 元素
多个 JSX 元素
null
undefined
false
数组
```

所以它很适合用来描述 `children`。

使用 `React.ReactNode` 时，需要确保文件中能访问 React 类型。在大多数现代 React + TypeScript 项目中，可以直接写：

```tsx
type CardProps = {
  children: React.ReactNode;
};
```

如果项目提示找不到 `React` 命名空间，可以显式导入类型：

```tsx
import type { ReactNode } from "react";

type CardProps = {
  children: ReactNode;
};

function Card({ children }: CardProps) {
  return <div className="card">{children}</div>;
}
```

这两种写法本质上类似。

再看一个布局组件：

```tsx
import type { ReactNode } from "react";

type PageLayoutProps = {
  title: string;
  children: ReactNode;
};

function PageLayout({ title, children }: PageLayoutProps) {
  return (
    <main>
      <h1>{title}</h1>
      <section>{children}</section>
    </main>
  );
}
```

使用：

```tsx
function App() {
  return (
    <PageLayout title="设置页面">
      <p>这里是设置项内容。</p>
      <button>保存设置</button>
    </PageLayout>
  );
}
```

这里 `title` 是普通 Props，`children` 是标签内部内容。

初学者容易犯的一个错误是忘记声明 `children`。

例如：

```tsx
type CardProps = {};

function Card({ children }: CardProps) {
  return <div>{children}</div>;
}
```

这会报错，因为 `CardProps` 里没有 `children`。

正确写法：

```tsx
import type { ReactNode } from "react";

type CardProps = {
  children: ReactNode;
};

function Card({ children }: CardProps) {
  return <div>{children}</div>;
}
```

先记住一个实用规则：

```text
如果组件需要包裹其他内容，就在 Props 中声明 children: ReactNode。
```

### 不要急着使用 `React.FC`

你可能会在一些教程或旧项目里看到这种写法：

```tsx
type UserCardProps = {
  name: string;
};

const UserCard: React.FC<UserCardProps> = ({ name }) => {
  return <h2>{name}</h2>;
};
```

`React.FC` 是 React 提供的函数组件类型，`FC` 是 Function Component 的缩写。

这种写法不是完全不能用，但对于初学者来说，我更建议先使用普通函数写法：

```tsx
type UserCardProps = {
  name: string;
};

function UserCard({ name }: UserCardProps) {
  return <h2>{name}</h2>;
}
```

原因有几个。

第一，普通函数更接近 JavaScript 本身，容易理解。

你只需要知道：

```text
UserCard 是一个函数
它接收 UserCardProps
它返回 JSX
```

第二，普通函数写法对初学者更直观，不需要额外理解 `React.FC`、泛型参数、函数组件类型这些概念。

第三，现代 React + TypeScript 项目中，很多团队也倾向于直接给 Props 参数添加类型，而不是强制使用 `React.FC`。

所以本笔记后续会主要使用：

```tsx
type XxxProps = {
  // ...
};

function Xxx(props: XxxProps) {
  // ...
}
```

或者：

```tsx
type XxxProps = {
  // ...
};

function Xxx({ name, age }: XxxProps) {
  // ...
}
```

这并不是说 `React.FC` 一定错误，而是初学阶段没必要把它作为首选写法。

### 常见错误：传错属性、漏传属性、类型过宽

学习 Props 类型时，最常见的问题主要有三类。

**第一类：漏传必填属性**

组件定义：

```tsx
type UserCardProps = {
  name: string;
  age: number;
};

function UserCard({ name, age }: UserCardProps) {
  return (
    <div>
      {name} - {age}
    </div>
  );
}
```

错误使用：

```tsx
<UserCard name="张三" />
```

这里缺少 `age`。因为 `age` 没有写 `?`，所以它是必填属性。

正确写法：

```tsx
<UserCard name="张三" age={18} />
```

如果某个属性确实可以不传，就应该明确写成可选：

```tsx
type UserCardProps = {
  name: string;
  age?: number;
};
```

但不要为了消除报错就随便加 `?`。是否可选应该由业务含义决定。

**第二类：传错属性类型**

组件定义：

```tsx
type ProductCardProps = {
  title: string;
  price: number;
  inStock: boolean;
};
```

错误使用：

```tsx
<ProductCard title="机械键盘" price="299" inStock="true" />
```

这里 `price` 和 `inStock` 都传成了字符串。

正确写法：

```tsx
<ProductCard title="机械键盘" price={299} inStock={true} />
```

在 JSX 中要特别留意：

```text
"299" 是字符串
{299} 是数字

"true" 是字符串
{true} 是布尔值
```

**第三类：类型写得太宽**

比如按钮组件：

```tsx
type ButtonProps = {
  text: string;
  variant: string;
};
```

这样写可以工作，但 `variant` 太宽了。

使用时这些都不会报错：

```tsx
<Button text="保存" variant="primary" />
<Button text="保存" variant="danger" />
<Button text="保存" variant="abc" />
<Button text="保存" variant="随便写" />
```

但真实业务中，按钮类型可能只有几种：

```text
primary
secondary
danger
```

更好的写法是：

```tsx
type ButtonProps = {
  text: string;
  variant: "primary" | "secondary" | "danger";
};
```

这样错误值会被提前拦截：

```tsx
<Button text="保存" variant="abc" />
```

TypeScript 会提示 `"abc"` 不是合法值。

这类问题非常重要。TypeScript 不只是让你写 `string`、`number`、`boolean`，它还可以帮助你表达更准确的业务限制。

### 一个完整示例：商品列表组件

最后，我们把本章内容组合成一个稍完整的例子。

假设我们要写一个商品列表，每个商品有名称、价格、库存状态，还可以有可选标签。

```tsx
type ProductStatus = "available" | "soldOut";

type Product = {
  id: number;
  title: string;
  price: number;
  status: ProductStatus;
  tag?: string;
};

type ProductCardProps = {
  product: Product;
};

function ProductCard({ product }: ProductCardProps) {
  const statusText = product.status === "available" ? "有货" : "已售罄";

  return (
    <div>
      <h2>{product.title}</h2>
      <p>价格：￥{product.price}</p>
      <p>状态：{statusText}</p>
      {product.tag && <p>标签：{product.tag}</p>}
    </div>
  );
}
```

这里的 `ProductCard` 接收一个完整的 `product` 对象。

再写一个列表组件：

```tsx
type ProductListProps = {
  products: Product[];
};

function ProductList({ products }: ProductListProps) {
  return (
    <section>
      <h1>商品列表</h1>

      {products.map((product) => (
        <ProductCard key={product.id} product={product} />
      ))}
    </section>
  );
}
```

准备数据并使用：

```tsx
const products: Product[] = [
  {
    id: 1,
    title: "机械键盘",
    price: 299,
    status: "available",
    tag: "热卖",
  },
  {
    id: 2,
    title: "无线鼠标",
    price: 99,
    status: "soldOut",
  },
];

function App() {
  return <ProductList products={products} />;
}
```

这个例子里用到了本章的多个重点：

```text
用 type 描述对象类型
用联合类型限制 status 的取值
用可选属性 tag? 表示标签可以没有
ProductCard 接收单个对象
ProductList 接收对象数组
用 key 帮助 React 识别列表项
```

如果你尝试写错数据：

```tsx
const products: Product[] = [
  {
    id: 1,
    title: "机械键盘",
    price: "299",
    status: "available",
  },
];
```

TypeScript 会提示 `price` 类型错误。

如果写错状态：

```tsx
const products: Product[] = [
  {
    id: 1,
    title: "机械键盘",
    price: 299,
    status: "ready",
  },
];
```

TypeScript 会提示 `"ready"` 不属于 `ProductStatus`。

这就是 Props 类型、对象类型和联合类型配合使用时的实际价值。

到这里，我们已经比较系统地掌握了组件和 Props 的类型写法。你现在应该能为普通组件、卡片组件、列表组件、布局组件添加基础类型，也知道可选 Props、默认值和 `children` 应该怎么处理。

接下来，组件不只会接收外部数据，还会拥有自己的内部数据，并响应用户操作。下一章会进入 **State、事件与表单中的类型**，学习 `useState`、点击事件、输入框变化以及受控组件在 TypeScript 中的常见写法。

## 第 5 章：State、事件与表单中的类型

前面我们已经学习了如何给组件和 Props 添加类型。Props 可以理解为组件从外部接收的数据，比如父组件传给子组件的用户名、商品信息、按钮类型等。

但组件不只是被动接收数据。很多时候，组件内部也需要保存自己的数据，并根据用户操作改变这些数据。

比如：

```text
点击按钮后，数字加 1
输入框内容变化后，页面同步显示
勾选复选框后，记录是否选中
提交表单后，读取用户输入
```

这些场景就会用到 React 的 State 和事件处理。

本章会重点学习：

```text
useState 如何添加类型
什么时候需要手动指定 State 类型
点击事件、输入事件怎么写类型
表单输入为什么经常是字符串
受控组件是什么
初学者在 null、空数组、空字符串上容易犯哪些错
```

### `useState` 的类型推导

在 React 中，组件内部状态通常使用 `useState`。

先看一个最简单的计数器：

```tsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>当前数量：{count}</p>
      <button onClick={() => setCount(count + 1)}>增加</button>
    </div>
  );
}
```

这里：

```tsx
const [count, setCount] = useState(0);
```

表示创建了一个状态 `count`，初始值是 `0`。

TypeScript 会根据初始值自动推断：

```text
count 是 number
setCount 只能接收 number，或者返回 number 的更新函数
```

所以这样写是正确的：

```tsx
setCount(1);
setCount(count + 1);
```

但这样写会报错：

```tsx
setCount("1");
```

因为 `"1"` 是字符串，不是数字。

这就是 TypeScript 的类型推导。很多时候你不需要手动写：

```tsx
const [count, setCount] = useState<number>(0);
```

因为 TypeScript 已经能从 `0` 推断出 `number`。

再看一个字符串状态：

```tsx
import { useState } from "react";

function UsernameEditor() {
  const [username, setUsername] = useState("张三");

  return (
    <div>
      <p>用户名：{username}</p>
      <button onClick={() => setUsername("李四")}>修改用户名</button>
    </div>
  );
}
```

这里 TypeScript 会推断：

```text
username 是 string
setUsername 只能设置 string
```

布尔值也是一样：

```tsx
import { useState } from "react";

function OnlineSwitch() {
  const [isOnline, setIsOnline] = useState(false);

  return (
    <button onClick={() => setIsOnline(!isOnline)}>
      {isOnline ? "在线" : "离线"}
    </button>
  );
}
```

这里 `isOnline` 会被推断为 `boolean`。

初学阶段可以先记住：

```text
如果 useState 的初始值很明确，通常可以让 TypeScript 自动推断。
```

比如：

```tsx
useState(0);        // number
useState("");       // string
useState(false);    // boolean
```

这些都不需要急着手写类型。

### 什么时候需要手动指定 `useState` 类型

虽然 TypeScript 很擅长推断类型，但并不是所有场景都能推断得准确。

当初始值无法完整表达未来状态时，就需要手动指定类型。

最常见的情况有三类。

**第一类：初始值是 `null`**

比如用户详情一开始还没加载出来，所以用 `null` 表示暂无数据：

```tsx
import { useState } from "react";

type User = {
  id: number;
  name: string;
  age: number;
};

function UserProfile() {
  const [user, setUser] = useState(null);

  return <div>{user?.name}</div>;
}
```

这里如果只写 `useState(null)`，TypeScript 可能会认为 `user` 永远只能是 `null`。

后面如果你写：

```tsx
setUser({
  id: 1,
  name: "张三",
  age: 18,
});
```

可能会报错，因为 TypeScript 一开始没有知道 `user` 将来会变成 `User`。

更好的写法是：

```tsx
import { useState } from "react";

type User = {
  id: number;
  name: string;
  age: number;
};

function UserProfile() {
  const [user, setUser] = useState<User | null>(null);

  function loadUser() {
    setUser({
      id: 1,
      name: "张三",
      age: 18,
    });
  }

  return (
    <div>
      <button onClick={loadUser}>加载用户</button>

      {user ? (
        <p>
          {user.name} - {user.age} 岁
        </p>
      ) : (
        <p>暂无用户数据</p>
      )}
    </div>
  );
}
```

这里：

```tsx
useState<User | null>(null)
```

表示：

```text
user 一开始是 null
之后可以是 User 类型的对象
```

这个写法非常常见，尤其适合接口数据、详情数据、登录用户信息等场景。

**第二类：初始值是空数组**

比如我们要保存用户列表：

```tsx
const [users, setUsers] = useState([]);
```

这个写法看起来没问题，但 TypeScript 可能无法准确知道数组里以后要放什么类型的数据。

更推荐明确写出数组项类型：

```tsx
import { useState } from "react";

type User = {
  id: number;
  name: string;
};

function UserList() {
  const [users, setUsers] = useState<User[]>([]);

  function addUser() {
    setUsers([
      ...users,
      {
        id: Date.now(),
        name: "新用户",
      },
    ]);
  }

  return (
    <div>
      <button onClick={addUser}>添加用户</button>

      <ul>
        {users.map((user) => (
          <li key={user.id}>{user.name}</li>
        ))}
      </ul>
    </div>
  );
}
```

这里：

```tsx
useState<User[]>([])
```

表示：

```text
users 是一个数组
数组中的每一项都必须符合 User 类型
```

如果后面写错：

```tsx
setUsers([
  {
    id: 1,
    name: "张三",
    age: 18,
  },
]);
```

如果 `User` 类型中没有 `age`，在某些严格场景下 TypeScript 会提醒你这个数据结构和预期不一致。

如果写成：

```tsx
setUsers(["张三", "李四"]);
```

也会报错，因为 `users` 需要的是 `User[]`，不是 `string[]`。

**第三类：状态只能是固定选项**

比如请求状态可能有三种：

```text
loading
success
error
```

这时适合用联合类型：

```tsx
import { useState } from "react";

type RequestStatus = "idle" | "loading" | "success" | "error";

function DataPanel() {
  const [status, setStatus] = useState<RequestStatus>("idle");

  function loadData() {
    setStatus("loading");

    setTimeout(() => {
      setStatus("success");
    }, 1000);
  }

  return (
    <div>
      <button onClick={loadData}>加载数据</button>
      <p>当前状态：{status}</p>
    </div>
  );
}
```

这样写之后，下面这种错误会被拦截：

```tsx
setStatus("done");
```

因为 `"done"` 不属于 `RequestStatus`。

这个场景和前面 Props 中的联合类型是一脉相承的。只要一个值只能从固定选项里选择，就可以考虑联合类型。

### 点击事件的基本写法

React 中最常见的事件之一是点击事件 `onClick`。

最简单的写法是直接写内联函数：

```tsx
function SaveButton() {
  return <button onClick={() => alert("保存成功")}>保存</button>;
}
```

这时通常不需要你手动写事件类型，因为 TypeScript 可以根据 `button` 的 `onClick` 自动推断。

如果把事件处理函数单独抽出来，也可以这样写：

```tsx
function SaveButton() {
  function handleClick() {
    alert("保存成功");
  }

  return <button onClick={handleClick}>保存</button>;
}
```

如果你不需要事件对象，这样写就够了。

如果你需要使用事件对象，比如读取当前按钮内容，可以写：

```tsx
import type { MouseEvent } from "react";

function SaveButton() {
  function handleClick(event: MouseEvent<HTMLButtonElement>) {
    console.log(event.currentTarget.textContent);
  }

  return <button onClick={handleClick}>保存</button>;
}
```

这里：

```tsx
MouseEvent<HTMLButtonElement>
```

表示这是一个鼠标事件，并且事件来自一个 `button` 元素。

不过初学阶段不要一上来就背各种事件类型。更实用的方法是：**先让 TypeScript 帮你推断。**

例如先写内联函数：

```tsx
function SaveButton() {
  return (
    <button
      onClick={(event) => {
        console.log(event.currentTarget);
      }}
    >
      保存
    </button>
  );
}
```

此时编辑器通常能自动推断出 `event` 的类型。你把鼠标放到 `event` 上，就能看到它是什么类型。

如果之后想把函数抽出去，再参考这个类型即可。

例如：

```tsx
import type { MouseEvent } from "react";

function SaveButton() {
  function handleClick(event: MouseEvent<HTMLButtonElement>) {
    console.log(event.currentTarget);
  }

  return <button onClick={handleClick}>保存</button>;
}
```

初学者可以先遵循一个简单规则：

```text
不需要 event：不用写事件类型
需要 event 且函数写在 JSX 里：通常可以依赖推断
需要 event 且函数单独抽出：再考虑手动写事件类型
```

### 输入事件与表单值

除了点击事件，输入框变化也是 React 中非常常见的场景。

例如我们希望输入框内容变化时，页面同步显示当前输入值：

```tsx
import { useState } from "react";

function UsernameInput() {
  const [username, setUsername] = useState("");

  return (
    <div>
      <input
        value={username}
        onChange={(event) => setUsername(event.target.value)}
      />

      <p>当前输入：{username}</p>
    </div>
  );
}
```

这里有两个关键点：

```tsx
value={username}
```

表示输入框的值由 React State 控制。

```tsx
onChange={(event) => setUsername(event.target.value)}
```

表示当输入框内容变化时，把新的输入值保存到 `username`。

这种写法叫受控组件，后面的小节会展开。

先看 TypeScript 部分。

在内联 `onChange` 中，TypeScript 通常可以自动推断 `event` 的类型，所以不需要手动写：

```tsx
onChange={(event) => setUsername(event.target.value)}
```

如果把函数抽出来，可以这样写：

```tsx
import { useState } from "react";
import type { ChangeEvent } from "react";

function UsernameInput() {
  const [username, setUsername] = useState("");

  function handleChange(event: ChangeEvent<HTMLInputElement>) {
    setUsername(event.target.value);
  }

  return (
    <div>
      <input value={username} onChange={handleChange} />
      <p>当前输入：{username}</p>
    </div>
  );
}
```

这里：

```tsx
ChangeEvent<HTMLInputElement>
```

表示这是一个变化事件，来源是 `input` 元素。

如果是文本域 `textarea`，类型可以写成：

```tsx
ChangeEvent<HTMLTextAreaElement>
```

例如：

```tsx
import { useState } from "react";
import type { ChangeEvent } from "react";

function BioEditor() {
  const [bio, setBio] = useState("");

  function handleChange(event: ChangeEvent<HTMLTextAreaElement>) {
    setBio(event.target.value);
  }

  return <textarea value={bio} onChange={handleChange} />;
}
```

如果是下拉框 `select`，可以写成：

```tsx
ChangeEvent<HTMLSelectElement>
```

例如：

```tsx
import { useState } from "react";
import type { ChangeEvent } from "react";

type Role = "user" | "admin";

function RoleSelect() {
  const [role, setRole] = useState<Role>("user");

  function handleChange(event: ChangeEvent<HTMLSelectElement>) {
    setRole(event.target.value as Role);
  }

  return (
    <select value={role} onChange={handleChange}>
      <option value="user">普通用户</option>
      <option value="admin">管理员</option>
    </select>
  );
}
```

这里出现了：

```tsx
event.target.value as Role
```

这是类型断言。因为浏览器事件里的 `value` 默认是 `string`，TypeScript 不知道它一定是 `"user"` 或 `"admin"`，所以我们告诉 TypeScript：这里的值可以按 `Role` 处理。

不过类型断言不能滥用。这里之所以相对合理，是因为 `<option>` 的值确实被我们限制在 `"user"` 和 `"admin"` 两个范围内。

### 表单输入值为什么通常是字符串

初学者很容易在表单这里踩坑。

假设我们要输入年龄，可能会这样写：

```tsx
import { useState } from "react";

function AgeInput() {
  const [age, setAge] = useState(0);

  return (
    <input
      value={age}
      onChange={(event) => setAge(event.target.value)}
    />
  );
}
```

这段代码会报错。

原因是：

```tsx
const [age, setAge] = useState(0);
```

TypeScript 推断 `age` 是 `number`。

但：

```tsx
event.target.value
```

永远是字符串。

即使你的输入框写了：

```tsx
<input type="number" />
```

`event.target.value` 依然是字符串。

所以这里的问题是：

```text
setAge 需要 number
event.target.value 是 string
```

正确做法之一是把输入值转换成数字：

```tsx
import { useState } from "react";

function AgeInput() {
  const [age, setAge] = useState(0);

  return (
    <div>
      <input
        type="number"
        value={age}
        onChange={(event) => setAge(Number(event.target.value))}
      />

      <p>年龄：{age}</p>
    </div>
  );
}
```

这里使用：

```tsx
Number(event.target.value)
```

把字符串转换成数字。

但这也有一个细节：如果输入框为空字符串，`Number("")` 会得到 `0`。这不一定符合所有业务需求。

有时我们更希望表单输入阶段先用字符串保存，提交时再转换：

```tsx
import { useState } from "react";

function AgeInput() {
  const [ageText, setAgeText] = useState("");

  function handleSubmit() {
    const age = Number(ageText);

    if (Number.isNaN(age)) {
      alert("请输入有效年龄");
      return;
    }

    alert(`提交的年龄是：${age}`);
  }

  return (
    <div>
      <input
        type="number"
        value={ageText}
        onChange={(event) => setAgeText(event.target.value)}
      />

      <button onClick={handleSubmit}>提交</button>
    </div>
  );
}
```

这种写法的思路是：

```text
输入框阶段：保存用户输入的原始字符串
提交阶段：再转换和校验数字
```

在真实项目中，这种方式很常见。因为表单输入过程中，用户可能正在输入一个“不完整的值”。

比如：

```text
空字符串
负号 -
小数点 .
带空格的内容
```

这些内容在输入过程中可能暂时不是合法数字，但用户还没输完。过早把它们转换成数字，可能会让交互变得奇怪。

所以初学者要记住一个重要事实：

```text
表单输入框的 value 通常是字符串，即使 type="number" 也是如此。
```

### 受控组件：让 React 管理表单状态

在 React 中，常见的表单写法是受控组件。

所谓受控组件，就是表单元素的值由 React State 控制。

例如：

```tsx
import { useState } from "react";

function LoginForm() {
  const [username, setUsername] = useState("");
  const [password, setPassword] = useState("");

  function handleSubmit() {
    console.log({
      username,
      password,
    });
  }

  return (
    <div>
      <input
        value={username}
        onChange={(event) => setUsername(event.target.value)}
        placeholder="请输入用户名"
      />

      <input
        value={password}
        onChange={(event) => setPassword(event.target.value)}
        placeholder="请输入密码"
        type="password"
      />

      <button onClick={handleSubmit}>登录</button>
    </div>
  );
}
```

这里的两个输入框都符合受控组件的模式：

```text
State 保存值
value 使用 State
onChange 更新 State
```

也就是：

```tsx
const [username, setUsername] = useState("");

<input
  value={username}
  onChange={(event) => setUsername(event.target.value)}
/>
```

这样做的好处是，React 始终知道当前表单值是什么。

当用户输入内容时：

```text
用户输入
触发 onChange
调用 setUsername
更新 username
React 重新渲染
input 显示新的 username
```

这样我们就可以很方便地做校验、提交、清空表单等操作。

例如添加一个简单校验：

```tsx
import { useState } from "react";

function LoginForm() {
  const [username, setUsername] = useState("");
  const [password, setPassword] = useState("");

  function handleSubmit() {
    if (!username) {
      alert("请输入用户名");
      return;
    }

    if (password.length < 6) {
      alert("密码至少需要 6 位");
      return;
    }

    alert("登录成功");
  }

  return (
    <div>
      <input
        value={username}
        onChange={(event) => setUsername(event.target.value)}
        placeholder="请输入用户名"
      />

      <input
        value={password}
        onChange={(event) => setPassword(event.target.value)}
        placeholder="请输入密码"
        type="password"
      />

      <button onClick={handleSubmit}>登录</button>
    </div>
  );
}
```

TypeScript 在这里的作用是保证：

```text
username 是 string
password 是 string
setUsername 只能设置 string
setPassword 只能设置 string
```

所以你可以安全地写：

```tsx
password.length
```

因为 TypeScript 知道 `password` 是字符串。

### 使用对象管理多个表单字段

当表单字段比较少时，可以每个字段一个 `useState`。

但字段一多，可以考虑用一个对象统一管理。

例如：

```tsx
import { useState } from "react";

type RegisterForm = {
  username: string;
  email: string;
  password: string;
};

function RegisterForm() {
  const [form, setForm] = useState<RegisterForm>({
    username: "",
    email: "",
    password: "",
  });

  function updateField(field: keyof RegisterForm, value: string) {
    setForm({
      ...form,
      [field]: value,
    });
  }

  function handleSubmit() {
    console.log(form);
  }

  return (
    <div>
      <input
        value={form.username}
        onChange={(event) => updateField("username", event.target.value)}
        placeholder="用户名"
      />

      <input
        value={form.email}
        onChange={(event) => updateField("email", event.target.value)}
        placeholder="邮箱"
      />

      <input
        value={form.password}
        onChange={(event) => updateField("password", event.target.value)}
        placeholder="密码"
        type="password"
      />

      <button onClick={handleSubmit}>注册</button>
    </div>
  );
}
```

这里：

```tsx
type RegisterForm = {
  username: string;
  email: string;
  password: string;
};
```

描述了整个表单对象的结构。

这一行：

```tsx
function updateField(field: keyof RegisterForm, value: string) {
```

里面的 `keyof RegisterForm` 表示：

```text
field 只能是 RegisterForm 里的字段名
也就是 "username" | "email" | "password"
```

所以这样写是正确的：

```tsx
updateField("username", "张三");
updateField("email", "test@example.com");
```

但这样写会报错：

```tsx
updateField("age", "18");
```

因为 `age` 不在 `RegisterForm` 中。

这里第一次出现 `keyof`，先不用把它想得太复杂。可以把它理解成：

```text
从某个对象类型中取出所有属性名，组成一个联合类型。
```

也就是：

```tsx
keyof RegisterForm
```

大致相当于：

```tsx
"username" | "email" | "password"
```

这种写法在表单里很实用，因为它能避免写错字段名。

### 常见错误：`null`、空数组和类型不明确

这一章最后集中看几个初学者最容易遇到的问题。

**错误一：`useState(null)` 后无法设置对象**

错误写法：

```tsx
type User = {
  id: number;
  name: string;
};

function UserProfile() {
  const [user, setUser] = useState(null);

  function loadUser() {
    setUser({
      id: 1,
      name: "张三",
    });
  }

  return <div>{user?.name}</div>;
}
```

问题在于 TypeScript 可能把 `user` 推断成只能是 `null`。

正确写法：

```tsx
const [user, setUser] = useState<User | null>(null);
```

完整示例：

```tsx
import { useState } from "react";

type User = {
  id: number;
  name: string;
};

function UserProfile() {
  const [user, setUser] = useState<User | null>(null);

  function loadUser() {
    setUser({
      id: 1,
      name: "张三",
    });
  }

  return (
    <div>
      <button onClick={loadUser}>加载用户</button>
      <p>{user ? user.name : "暂无用户"}</p>
    </div>
  );
}
```

**错误二：`useState([])` 后数组类型不清楚**

错误写法：

```tsx
const [products, setProducts] = useState([]);
```

如果后面要保存商品数组，应该明确写：

```tsx
type Product = {
  id: number;
  title: string;
  price: number;
};

const [products, setProducts] = useState<Product[]>([]);
```

这样在渲染时：

```tsx
products.map((product) => (
  <div key={product.id}>
    {product.title} - ￥{product.price}
  </div>
));
```

TypeScript 才能知道 `product` 有 `id`、`title`、`price` 这些字段。

**错误三：输入框数字值没有转换**

错误写法：

```tsx
const [age, setAge] = useState(0);

<input
  type="number"
  value={age}
  onChange={(event) => setAge(event.target.value)}
/>;
```

问题是：

```text
age 是 number
event.target.value 是 string
```

正确写法之一：

```tsx
<input
  type="number"
  value={age}
  onChange={(event) => setAge(Number(event.target.value))}
/>
```

或者把表单输入阶段的值先保存为字符串：

```tsx
const [ageText, setAgeText] = useState("");

<input
  type="number"
  value={ageText}
  onChange={(event) => setAgeText(event.target.value)}
/>;
```

提交时再转换：

```tsx
const age = Number(ageText);
```

**错误四：为了消除报错随便使用 `as`**

例如：

```tsx
setAge(event.target.value as unknown as number);
```

这看起来“骗过了” TypeScript，但实际上没有把字符串变成数字。运行时 `event.target.value` 仍然是字符串。

类型断言不会改变真实数据。

它只是告诉 TypeScript：

```text
请把这个值当成某种类型看待。
```

但它不会做运行时转换。

真正的转换应该写：

```tsx
Number(event.target.value)
```

所以初学阶段要特别警惕：

```text
as 不是数据转换工具。
```

如果你要把字符串变数字，用 `Number()`、`parseInt()`、`parseFloat()`。
如果你要把数据变成另一种结构，需要自己写转换逻辑。

到这里，我们已经掌握了 State、事件和表单中最常见的 TypeScript 写法。相比 Props，State 更强调“数据会变化”，而事件和表单则让组件能够响应用户操作。

下一章会在这些基础上继续前进：当数据不再只是单个值，而是一组列表；当界面需要根据条件显示不同内容；当组件变复杂需要拆分时，TypeScript 又应该如何帮助我们组织代码。

## 第 6 章：列表渲染、条件渲染与组件拆分

前面我们已经学习了 Props、State、事件和表单。到这里，你已经可以写出很多基础组件了：组件可以接收外部数据，也可以保存内部状态，还能响应用户输入。

但真实页面通常不会只有一个按钮、一个输入框或一个用户卡片。更多时候，我们面对的是：

```text
一组用户
一组商品
一组文章
不同状态下显示不同内容
组件越来越长，需要拆分成更小的组件
```

这一章会把前面学过的类型知识串起来，重点学习 React 中三个非常常见的场景：

```text
列表渲染：如何渲染数组数据
条件渲染：如何根据状态显示不同 UI
组件拆分：如何把复杂组件拆成清晰的小组件
```

TypeScript 在这些场景中的作用是：**让每一层数据结构都更明确，让组件拆分后的数据传递更可靠。**

### 给列表数据定义类型

React 中的列表渲染通常从数组开始。

比如我们有一组用户数据：

```tsx
const users = [
  { id: 1, name: "张三", age: 18 },
  { id: 2, name: "李四", age: 22 },
  { id: 3, name: "王五", age: 20 },
];
```

在 JavaScript 中这样写没有问题。但在 TypeScript 中，我们通常希望明确数组中每一项的结构。

可以先定义一个 `User` 类型：

```tsx
type User = {
  id: number;
  name: string;
  age: number;
};
```

然后声明 `users` 是一个 `User[]`：

```tsx
const users: User[] = [
  { id: 1, name: "张三", age: 18 },
  { id: 2, name: "李四", age: 22 },
  { id: 3, name: "王五", age: 20 },
];
```

这里的：

```tsx
User[]
```

表示：

```text
这是一个数组
数组里的每一项都必须符合 User 类型
```

如果少写字段，TypeScript 会提醒你：

```tsx
const users: User[] = [
  { id: 1, name: "张三" },
];
```

这段代码会报错，因为缺少 `age`。

如果字段类型写错，也会报错：

```tsx
const users: User[] = [
  { id: 1, name: "张三", age: "18" },
];
```

这里 `"18"` 是字符串，而 `age` 需要数字。

列表数据在 React 中非常常见，比如：

```tsx
type Product = {
  id: number;
  title: string;
  price: number;
  inStock: boolean;
};

type Article = {
  id: number;
  title: string;
  author: string;
  publishedAt: string;
};

type Todo = {
  id: number;
  content: string;
  completed: boolean;
};
```

这些类型的作用不是为了让代码变复杂，而是为了提前说明：

```text
列表里每一项应该长什么样
组件渲染时可以使用哪些字段
哪些字段不能漏
哪些字段不能传错类型
```

当你写列表组件时，第一步通常就是先想清楚：**列表项的数据结构是什么？**

### 使用 `map` 渲染列表

有了数组数据之后，React 中通常使用 `map` 渲染列表。

例如：

```tsx
type User = {
  id: number;
  name: string;
  age: number;
};

const users: User[] = [
  { id: 1, name: "张三", age: 18 },
  { id: 2, name: "李四", age: 22 },
  { id: 3, name: "王五", age: 20 },
];

function UserList() {
  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>
          {user.name} - {user.age} 岁
        </li>
      ))}
    </ul>
  );
}
```

这里的核心是：

```tsx
users.map((user) => (
  <li key={user.id}>
    {user.name} - {user.age} 岁
  </li>
))
```

`map` 会遍历 `users` 数组，把每一个 `user` 转换成一个 `<li>`。

因为我们已经写了：

```tsx
const users: User[] = [...]
```

所以 TypeScript 知道 `user` 是 `User` 类型。

因此你可以安全地使用：

```tsx
user.id
user.name
user.age
```

如果你写错字段名：

```tsx
user.username
```

TypeScript 会提示：`User` 类型上不存在 `username`。

这就是列表数据类型的好处。它让你在渲染列表时不必靠记忆猜字段。

再看一个商品列表：

```tsx
type Product = {
  id: number;
  title: string;
  price: number;
  inStock: boolean;
};

const products: Product[] = [
  { id: 1, title: "机械键盘", price: 299, inStock: true },
  { id: 2, title: "无线鼠标", price: 99, inStock: false },
  { id: 3, title: "显示器支架", price: 159, inStock: true },
];

function ProductList() {
  return (
    <section>
      <h1>商品列表</h1>

      {products.map((product) => (
        <div key={product.id}>
          <h2>{product.title}</h2>
          <p>价格：￥{product.price}</p>
          <p>{product.inStock ? "有货" : "缺货"}</p>
        </div>
      ))}
    </section>
  );
}
```

这里也一样，`product` 的类型来自 `Product[]`。

初学者常见的问题是：数据类型没有定义清楚，导致后面写渲染逻辑时全靠猜。

不推荐：

```tsx
const products = [];
```

如果这个数组之后要保存商品数据，最好明确类型：

```tsx
const products: Product[] = [];
```

或者如果它来自 State：

```tsx
const [products, setProducts] = useState<Product[]>([]);
```

这样后面无论是 `map` 渲染，还是 `setProducts` 更新数据，TypeScript 都知道数组里应该放什么。

### `key` 的作用与常见误区

在列表渲染中，你会经常看到 `key`：

```tsx
{users.map((user) => (
  <li key={user.id}>{user.name}</li>
))}
```

`key` 是 React 用来识别列表项的特殊属性。

当列表发生变化时，比如新增、删除、重新排序，React 需要知道：

```text
哪个列表项是原来的
哪个列表项是新增的
哪个列表项被删除了
哪个列表项只是位置变了
```

`key` 就是用来帮助 React 做这个判断的。

例如：

```tsx
type Todo = {
  id: number;
  content: string;
  completed: boolean;
};

const todos: Todo[] = [
  { id: 1, content: "学习 Props 类型", completed: true },
  { id: 2, content: "学习 useState 类型", completed: true },
  { id: 3, content: "学习列表渲染", completed: false },
];

function TodoList() {
  return (
    <ul>
      {todos.map((todo) => (
        <li key={todo.id}>
          {todo.completed ? "✅" : "⬜"} {todo.content}
        </li>
      ))}
    </ul>
  );
}
```

这里使用 `todo.id` 作为 `key`，因为 `id` 通常是稳定且唯一的。

初学者常见写法是使用数组下标：

```tsx
{todos.map((todo, index) => (
  <li key={index}>{todo.content}</li>
))}
```

这不是绝对不能用，但不推荐作为默认选择。

如果列表只是静态展示，不会新增、删除、排序，用下标问题不大。但如果列表会变化，使用下标作为 `key` 可能会导致 React 错误复用元素，出现界面状态错乱。

例如一个待办列表支持删除：

```tsx
type Todo = {
  id: number;
  content: string;
};

const todos: Todo[] = [
  { id: 101, content: "学习 TypeScript" },
  { id: 102, content: "学习 React" },
  { id: 103, content: "写一个小项目" },
];
```

更推荐：

```tsx
{todos.map((todo) => (
  <li key={todo.id}>{todo.content}</li>
))}
```

不推荐：

```tsx
{todos.map((todo, index) => (
  <li key={index}>{todo.content}</li>
))}
```

可以先记住一个简单规则：

```text
优先使用数据本身稳定唯一的 id 作为 key。
没有 id 时，再谨慎考虑其他稳定字段。
尽量不要在会变化的列表中使用数组下标作为 key。
```

这里的 `key` 不是 TypeScript 的类型特性，而是 React 的渲染机制要求。但 TypeScript 可以帮助我们确保 `id` 确实存在。

比如：

```tsx
type Todo = {
  content: string;
};

const todos: Todo[] = [
  { content: "学习 React" },
];

function TodoList() {
  return (
    <ul>
      {todos.map((todo) => (
        <li key={todo.id}>{todo.content}</li>
      ))}
    </ul>
  );
}
```

这时 TypeScript 会提示：`Todo` 类型上不存在 `id`。

这就是类型和 React 机制配合的地方。

### 条件渲染中的类型收窄

条件渲染是指：根据不同条件显示不同的界面。

最简单的例子：

```tsx
type User = {
  id: number;
  name: string;
};

type UserProfileProps = {
  user: User | null;
};

function UserProfile({ user }: UserProfileProps) {
  if (!user) {
    return <p>暂无用户信息</p>;
  }

  return <p>当前用户：{user.name}</p>;
}
```

这里：

```tsx
user: User | null
```

表示 `user` 可能是一个 `User` 对象，也可能是 `null`。

在这段代码里：

```tsx
if (!user) {
  return <p>暂无用户信息</p>;
}
```

如果 `user` 不存在，就提前返回。

走到下面这行时：

```tsx
return <p>当前用户：{user.name}</p>;
```

TypeScript 就知道 `user` 不可能是 `null`，而是 `User`。

这叫类型收窄。

通俗地说，就是 TypeScript 根据你的判断条件，把一个比较宽的类型缩小成更具体的类型。

再看一个请求状态的例子：

```tsx
type RequestStatus = "idle" | "loading" | "success" | "error";

type DataPanelProps = {
  status: RequestStatus;
};

function DataPanel({ status }: DataPanelProps) {
  if (status === "loading") {
    return <p>加载中...</p>;
  }

  if (status === "error") {
    return <p>加载失败，请稍后重试。</p>;
  }

  if (status === "success") {
    return <p>加载成功！</p>;
  }

  return <p>请点击按钮开始加载。</p>;
}
```

这里的 `status` 只能是四种值之一：

```tsx
"idle" | "loading" | "success" | "error"
```

这比简单写成 `string` 更清晰。

不推荐：

```tsx
type DataPanelProps = {
  status: string;
};
```

因为如果是 `string`，下面这些值都能传：

```tsx
<DataPanel status="loading" />
<DataPanel status="done" />
<DataPanel status="abc" />
<DataPanel status="随便写" />
```

更推荐：

```tsx
type RequestStatus = "idle" | "loading" | "success" | "error";

type DataPanelProps = {
  status: RequestStatus;
};
```

这样错误值会被提前拦截：

```tsx
<DataPanel status="done" />
```

TypeScript 会提示 `"done"` 不是合法状态。

条件渲染也常和可选属性一起出现。

例如：

```tsx
type ProductCardProps = {
  title: string;
  description?: string;
};

function ProductCard({ title, description }: ProductCardProps) {
  return (
    <div>
      <h2>{title}</h2>

      {description ? (
        <p>{description}</p>
      ) : (
        <p>暂无商品简介</p>
      )}
    </div>
  );
}
```

这里 `description` 是可选的：

```tsx
description?: string;
```

所以它可能是 `string`，也可能是 `undefined`。

通过：

```tsx
description ? ... : ...
```

我们先判断它是否存在，再决定显示什么。

错误写法是直接使用它的方法：

```tsx
function ProductCard({ title, description }: ProductCardProps) {
  return (
    <div>
      <h2>{title}</h2>
      <p>简介长度：{description.length}</p>
    </div>
  );
}
```

因为 `description` 可能不存在，所以 TypeScript 会提醒你。

正确写法：

```tsx
function ProductCard({ title, description }: ProductCardProps) {
  return (
    <div>
      <h2>{title}</h2>
      <p>简介长度：{description ? description.length : 0}</p>
    </div>
  );
}
```

或者：

```tsx
function ProductCard({ title, description }: ProductCardProps) {
  return (
    <div>
      <h2>{title}</h2>
      <p>简介长度：{description?.length ?? 0}</p>
    </div>
  );
}
```

这里：

```tsx
description?.length
```

表示如果 `description` 存在，就读取 `length`；如果不存在，就得到 `undefined`。

```tsx
?? 0
```

表示如果前面的结果是 `null` 或 `undefined`，就使用 `0`。

条件渲染不仅是 React 的显示逻辑，也是 TypeScript 理解数据状态的重要线索。

### 把复杂 JSX 拆成小组件

随着页面变复杂，一个组件里的 JSX 可能会越来越长。

比如下面这个商品列表组件：

```tsx
type Product = {
  id: number;
  title: string;
  price: number;
  inStock: boolean;
  tag?: string;
};

type ProductListProps = {
  products: Product[];
};

function ProductList({ products }: ProductListProps) {
  return (
    <section>
      <h1>商品列表</h1>

      {products.length === 0 ? (
        <p>暂无商品</p>
      ) : (
        <div>
          {products.map((product) => (
            <div key={product.id}>
              <h2>{product.title}</h2>
              <p>价格：￥{product.price}</p>
              <p>{product.inStock ? "有货" : "缺货"}</p>
              {product.tag && <p>标签：{product.tag}</p>}
              <button disabled={!product.inStock}>
                {product.inStock ? "加入购物车" : "暂不可购买"}
              </button>
            </div>
          ))}
        </div>
      )}
    </section>
  );
}
```

这段代码可以运行，但 `ProductList` 做的事情有点多：

```text
判断列表是否为空
遍历商品数组
渲染每个商品的标题、价格、库存状态
处理可选标签
根据库存状态控制按钮
```

当组件越来越长时，我们可以把每个商品卡片拆成单独的 `ProductCard` 组件。

先保留数据类型：

```tsx
type Product = {
  id: number;
  title: string;
  price: number;
  inStock: boolean;
  tag?: string;
};
```

拆出 `ProductCard`：

```tsx
type ProductCardProps = {
  product: Product;
};

function ProductCard({ product }: ProductCardProps) {
  return (
    <div>
      <h2>{product.title}</h2>
      <p>价格：￥{product.price}</p>
      <p>{product.inStock ? "有货" : "缺货"}</p>

      {product.tag && <p>标签：{product.tag}</p>}

      <button disabled={!product.inStock}>
        {product.inStock ? "加入购物车" : "暂不可购买"}
      </button>
    </div>
  );
}
```

然后 `ProductList` 就可以简化为：

```tsx
type ProductListProps = {
  products: Product[];
};

function ProductList({ products }: ProductListProps) {
  return (
    <section>
      <h1>商品列表</h1>

      {products.length === 0 ? (
        <p>暂无商品</p>
      ) : (
        <div>
          {products.map((product) => (
            <ProductCard key={product.id} product={product} />
          ))}
        </div>
      )}
    </section>
  );
}
```

现在两个组件的职责更清晰：

```text
ProductList：负责列表整体结构、空状态和遍历
ProductCard：负责单个商品如何显示
```

这就是组件拆分的基本思路。

拆分组件时，TypeScript 的作用是帮我们明确组件之间传递什么数据。

`ProductCard` 需要一个 `product`：

```tsx
type ProductCardProps = {
  product: Product;
};
```

所以在 `ProductList` 里必须这样传：

```tsx
<ProductCard product={product} />
```

如果漏传：

```tsx
<ProductCard />
```

TypeScript 会提示缺少 `product`。

如果传错：

```tsx
<ProductCard product="机械键盘" />
```

TypeScript 会提示 `product` 应该是 `Product` 类型，而不是字符串。

组件拆分不是为了让文件数量变多，而是为了让代码更容易理解和维护。

一个简单判断是：

```text
如果一个组件里某一块 JSX 有独立含义，并且以后可能复用，就可以考虑拆出去。
如果一个组件已经很长，读起来需要上下滚动很多次，也可以考虑拆分。
```

但也不要过度拆分。比如只有一行简单 JSX，暂时没有复用价值，就没必要为了拆而拆。

### Props 类型如何在组件拆分中传递

拆分组件后，经常会遇到一个问题：类型应该定义在哪里？

比如我们有 `Product` 类型：

```tsx
type Product = {
  id: number;
  title: string;
  price: number;
  inStock: boolean;
  tag?: string;
};
```

如果 `ProductList` 和 `ProductCard` 写在同一个文件里，可以直接共享这个类型：

```tsx
type Product = {
  id: number;
  title: string;
  price: number;
  inStock: boolean;
  tag?: string;
};

type ProductCardProps = {
  product: Product;
};

function ProductCard({ product }: ProductCardProps) {
  return (
    <div>
      <h2>{product.title}</h2>
      <p>价格：￥{product.price}</p>
    </div>
  );
}

type ProductListProps = {
  products: Product[];
};

function ProductList({ products }: ProductListProps) {
  return (
    <section>
      {products.map((product) => (
        <ProductCard key={product.id} product={product} />
      ))}
    </section>
  );
}
```

如果组件拆到不同文件中，就可以把类型导出。

例如文件结构：

```text
src
├── components
│   ├── ProductCard.tsx
│   └── ProductList.tsx
└── types
    └── product.ts
```

在 `src/types/product.ts` 中定义类型：

```ts
export type Product = {
  id: number;
  title: string;
  price: number;
  inStock: boolean;
  tag?: string;
};
```

在 `ProductCard.tsx` 中使用：

```tsx
import type { Product } from "../types/product";

type ProductCardProps = {
  product: Product;
};

function ProductCard({ product }: ProductCardProps) {
  return (
    <div>
      <h2>{product.title}</h2>
      <p>价格：￥{product.price}</p>
      <p>{product.inStock ? "有货" : "缺货"}</p>
    </div>
  );
}

export default ProductCard;
```

在 `ProductList.tsx` 中使用：

```tsx
import type { Product } from "../types/product";
import ProductCard from "./ProductCard";

type ProductListProps = {
  products: Product[];
};

function ProductList({ products }: ProductListProps) {
  return (
    <section>
      <h1>商品列表</h1>

      {products.map((product) => (
        <ProductCard key={product.id} product={product} />
      ))}
    </section>
  );
}

export default ProductList;
```

这里出现了：

```tsx
import type { Product } from "../types/product";
```

`import type` 表示只导入类型，不导入运行时代码。

初学阶段不必过度纠结它和普通 `import` 的区别，可以先理解为：

```text
如果只是导入 TypeScript 类型，可以使用 import type。
```

这样做能让代码意图更清晰。

在组件拆分中，类型一般有几种放置方式：

| 类型类别                      | 常见放置位置                             |
| ----------------------------- | ---------------------------------------- |
| 只被当前组件使用的 Props 类型 | 直接写在组件文件中                       |
| 多个组件共享的数据类型        | 放到单独的 `types` 文件中                |
| 接口返回的数据类型            | 可以放到 `types`、`api` 或对应业务模块中 |
| 非常简单的一次性类型          | 可以就近定义                             |

初学阶段可以先遵循一个简单原则：

```text
类型先就近定义。
如果发现多个文件都要用，再抽到单独文件。
```

不要一开始就为了“架构整洁”把所有类型都拆得很远。类型离使用它的代码太远，反而会增加理解成本。

### 一个完整示例：可筛选的待办列表

最后我们写一个稍完整的例子，把列表渲染、条件渲染、组件拆分和类型结合起来。

先定义待办事项类型：

```tsx
type Todo = {
  id: number;
  content: string;
  completed: boolean;
};
```

再定义筛选条件：

```tsx
type TodoFilter = "all" | "active" | "completed";
```

这里使用联合类型限制筛选条件只能是：

```text
all：全部
active：未完成
completed：已完成
```

完整代码如下：

```tsx
import { useState } from "react";

type Todo = {
  id: number;
  content: string;
  completed: boolean;
};

type TodoFilter = "all" | "active" | "completed";

const initialTodos: Todo[] = [
  { id: 1, content: "学习 Props 类型", completed: true },
  { id: 2, content: "学习 useState 类型", completed: true },
  { id: 3, content: "练习列表渲染", completed: false },
];

type TodoItemProps = {
  todo: Todo;
};

function TodoItem({ todo }: TodoItemProps) {
  return (
    <li>
      {todo.completed ? "✅" : "⬜"} {todo.content}
    </li>
  );
}

type TodoListProps = {
  todos: Todo[];
};

function TodoList({ todos }: TodoListProps) {
  if (todos.length === 0) {
    return <p>暂无待办事项</p>;
  }

  return (
    <ul>
      {todos.map((todo) => (
        <TodoItem key={todo.id} todo={todo} />
      ))}
    </ul>
  );
}

function TodoApp() {
  const [filter, setFilter] = useState<TodoFilter>("all");

  const visibleTodos = initialTodos.filter((todo) => {
    if (filter === "active") {
      return !todo.completed;
    }

    if (filter === "completed") {
      return todo.completed;
    }

    return true;
  });

  return (
    <main>
      <h1>待办列表</h1>

      <div>
        <button onClick={() => setFilter("all")}>全部</button>
        <button onClick={() => setFilter("active")}>未完成</button>
        <button onClick={() => setFilter("completed")}>已完成</button>
      </div>

      <TodoList todos={visibleTodos} />
    </main>
  );
}

export default TodoApp;
```

这个例子里包含了多个前面学过的知识点。

`Todo` 描述列表项结构：

```tsx
type Todo = {
  id: number;
  content: string;
  completed: boolean;
};
```

`TodoFilter` 限制筛选状态：

```tsx
type TodoFilter = "all" | "active" | "completed";
```

`useState<TodoFilter>("all")` 表示当前筛选条件只能是这三种值之一：

```tsx
const [filter, setFilter] = useState<TodoFilter>("all");
```

所以这些写法是正确的：

```tsx
setFilter("all");
setFilter("active");
setFilter("completed");
```

但这个写法会报错：

```tsx
setFilter("done");
```

因为 `"done"` 不属于 `TodoFilter`。

`TodoList` 负责列表整体渲染，并处理空状态：

```tsx
function TodoList({ todos }: TodoListProps) {
  if (todos.length === 0) {
    return <p>暂无待办事项</p>;
  }

  return (
    <ul>
      {todos.map((todo) => (
        <TodoItem key={todo.id} todo={todo} />
      ))}
    </ul>
  );
}
```

`TodoItem` 负责单个待办事项的显示：

```tsx
function TodoItem({ todo }: TodoItemProps) {
  return (
    <li>
      {todo.completed ? "✅" : "⬜"} {todo.content}
    </li>
  );
}
```

这样拆分后，每个组件的职责比较清晰：

```text
TodoApp：管理筛选状态，计算可见列表
TodoList：渲染列表和空状态
TodoItem：渲染单个待办事项
```

这就是 React 组件拆分时非常常见的思路：**状态放在需要管理它的组件里，展示逻辑拆给更小的子组件。**

到这里，我们已经能处理更接近真实页面的结构：数组数据、列表渲染、空状态、条件渲染和组件拆分。TypeScript 让这些组件之间的数据关系更加明确，减少了字段写错、状态值写错、Props 漏传等问题。

下一章会继续进入 React 中更重要的部分：常用 Hooks 的 TypeScript 写法。我们会学习 `useEffect`、`useRef`、`useMemo`、`useCallback` 和自定义 Hook，在这些更偏“机制”和“复用”的场景中，类型应该如何自然地配合 React。

## 第 7 章：常用 Hooks 的 TypeScript 写法

前面我们已经学习了 Props、State、事件、表单、列表渲染、条件渲染和组件拆分。到这里，你已经可以写出比较完整的 React 页面了。

接下来要进入 React 中非常重要的一部分：Hooks。

Hooks 是 React 函数组件中用来处理状态、副作用、引用、缓存和逻辑复用的一组 API。前面我们已经用过 `useState`，这一章会继续学习几个常见 Hooks 在 TypeScript 中的写法：

```text
useEffect：处理副作用
useRef：引用 DOM 或保存可变值
useMemo：缓存计算结果
useCallback：缓存函数
自定义 Hook：复用组件逻辑
```

这一章的重点不是背诵复杂类型，而是理解：**大多数 Hooks 的类型都可以依赖 TypeScript 推导，只有少数场景需要我们手动补充类型。**

### `useEffect` 通常不需要手动写返回值类型

`useEffect` 用来处理副作用。

所谓副作用，可以先理解为：组件渲染之外发生的事情。

常见副作用包括：

```text
请求接口数据
修改页面标题
监听窗口尺寸变化
设置定时器
订阅和取消订阅某些事件
```

最简单的例子是修改页面标题：

```tsx
import { useEffect, useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    document.title = `当前数量：${count}`;
  }, [count]);

  return (
    <div>
      <p>当前数量：{count}</p>
      <button onClick={() => setCount(count + 1)}>增加</button>
    </div>
  );
}

export default Counter;
```

这里：

```tsx
useEffect(() => {
  document.title = `当前数量：${count}`;
}, [count]);
```

表示当 `count` 变化后，执行里面的逻辑，更新页面标题。

在 TypeScript 中，这种 `useEffect` 通常不需要你手动写类型。TypeScript 和 React 类型定义已经知道 `useEffect` 的回调应该是什么形状。

`useEffect` 里的函数可以：

```text
不返回任何内容
返回一个清理函数
```

比如设置定时器时，通常需要清理：

```tsx
import { useEffect, useState } from "react";

function Timer() {
  const [seconds, setSeconds] = useState(0);

  useEffect(() => {
    const timerId = window.setInterval(() => {
      setSeconds((prev) => prev + 1);
    }, 1000);

    return () => {
      window.clearInterval(timerId);
    };
  }, []);

  return <p>已经过去 {seconds} 秒</p>;
}

export default Timer;
```

这里的：

```tsx
return () => {
  window.clearInterval(timerId);
};
```

就是清理函数。组件卸载时，React 会执行它，用来清除定时器。

初学者容易犯的错误是：在 `useEffect` 的回调函数前加 `async`。

错误写法：

```tsx
import { useEffect } from "react";

function UserProfile() {
  useEffect(async () => {
    const response = await fetch("/api/user");
    const data = await response.json();
    console.log(data);
  }, []);

  return <div>用户信息</div>;
}
```

这通常会报错或不推荐。原因是 `async` 函数返回的是 `Promise`，而 `useEffect` 期望回调返回的是：

```text
undefined
或者清理函数
```

不是 `Promise`。

更推荐的写法是在 `useEffect` 内部定义一个异步函数，然后调用它：

```tsx
import { useEffect, useState } from "react";

type User = {
  id: number;
  name: string;
};

function UserProfile() {
  const [user, setUser] = useState<User | null>(null);

  useEffect(() => {
    async function loadUser() {
      const response = await fetch("/api/user");
      const data: User = await response.json();

      setUser(data);
    }

    loadUser();
  }, []);

  if (!user) {
    return <p>加载中...</p>;
  }

  return <p>当前用户：{user.name}</p>;
}

export default UserProfile;
```

这里我们继续沿用前面学过的写法：

```tsx
const [user, setUser] = useState<User | null>(null);
```

表示 `user` 一开始是 `null`，接口返回后会变成 `User`。

这一章先不深入讨论接口返回值是否真的可靠。后面讲接口数据和类型建模时，会专门说明：TypeScript 的类型只能描述我们期望的数据形状，并不能自动保证后端返回值一定正确。

### `useRef` 引用 DOM 元素时的类型

`useRef` 最常见的用途之一，是引用 DOM 元素。

比如我们想点击按钮后，让输入框自动获得焦点：

```tsx
import { useRef } from "react";

function SearchBox() {
  const inputRef = useRef<HTMLInputElement | null>(null);

  function focusInput() {
    inputRef.current?.focus();
  }

  return (
    <div>
      <input ref={inputRef} placeholder="请输入关键词" />
      <button onClick={focusInput}>聚焦输入框</button>
    </div>
  );
}

export default SearchBox;
```

这里的关键是：

```tsx
const inputRef = useRef<HTMLInputElement | null>(null);
```

它表示：

```text
inputRef 最终会引用一个 input 元素
初始值是 null
```

为什么要写 `null`？

因为组件第一次渲染时，DOM 元素还没有挂载完成，所以一开始 `inputRef.current` 是 `null`。

为什么类型是：

```tsx
HTMLInputElement | null
```

因为它可能是：

```text
HTMLInputElement：已经引用到了 input
null：还没有引用到，或者组件已经卸载
```

所以使用时要注意判断：

```tsx
inputRef.current?.focus();
```

这里的 `?.` 表示：如果 `inputRef.current` 存在，就调用 `focus()`；如果是 `null`，就什么都不做。

如果是按钮元素，可以写：

```tsx
const buttonRef = useRef<HTMLButtonElement | null>(null);
```

如果是 `div`，可以写：

```tsx
const divRef = useRef<HTMLDivElement | null>(null);
```

例如：

```tsx
import { useRef } from "react";

function BoxMeasure() {
  const boxRef = useRef<HTMLDivElement | null>(null);

  function showWidth() {
    if (!boxRef.current) {
      return;
    }

    alert(`宽度：${boxRef.current.offsetWidth}`);
  }

  return (
    <div>
      <div ref={boxRef}>这是一个盒子</div>
      <button onClick={showWidth}>查看宽度</button>
    </div>
  );
}

export default BoxMeasure;
```

这里：

```tsx
if (!boxRef.current) {
  return;
}
```

先处理了 `null` 的情况。通过这个判断之后，TypeScript 就知道下面的 `boxRef.current` 是 `HTMLDivElement`，可以安全访问 `offsetWidth`。

常见 DOM 类型可以先记住几个：

| 元素       | TypeScript 类型       |
| ---------- | --------------------- |
| `input`    | `HTMLInputElement`    |
| `textarea` | `HTMLTextAreaElement` |
| `select`   | `HTMLSelectElement`   |
| `button`   | `HTMLButtonElement`   |
| `div`      | `HTMLDivElement`      |
| `form`     | `HTMLFormElement`     |

初学阶段不用把所有 DOM 类型都背下来。需要时可以先写内联代码或参考编辑器提示。

### `useRef` 保存普通变量时的类型

`useRef` 不只能引用 DOM，也可以保存一个在组件多次渲染之间保持不变的可变值。

比如保存定时器 ID。

```tsx
import { useRef, useState } from "react";

function Stopwatch() {
  const [seconds, setSeconds] = useState(0);
  const timerRef = useRef<number | null>(null);

  function start() {
    if (timerRef.current !== null) {
      return;
    }

    timerRef.current = window.setInterval(() => {
      setSeconds((prev) => prev + 1);
    }, 1000);
  }

  function stop() {
    if (timerRef.current === null) {
      return;
    }

    window.clearInterval(timerRef.current);
    timerRef.current = null;
  }

  return (
    <div>
      <p>计时：{seconds} 秒</p>
      <button onClick={start}>开始</button>
      <button onClick={stop}>停止</button>
    </div>
  );
}

export default Stopwatch;
```

这里：

```tsx
const timerRef = useRef<number | null>(null);
```

表示 `timerRef.current` 可能是：

```text
number：定时器 ID
null：当前没有定时器
```

为什么不用 `useState` 保存定时器 ID？

因为定时器 ID 的变化不需要触发页面重新渲染。它只是组件内部需要记住的一个值。对于这种“不影响界面显示，但需要跨渲染保存”的数据，`useRef` 很适合。

再看一个记录渲染次数的例子：

```tsx
import { useEffect, useRef, useState } from "react";

function RenderCounter() {
  const [count, setCount] = useState(0);
  const renderCountRef = useRef(0);

  useEffect(() => {
    renderCountRef.current += 1;
  });

  return (
    <div>
      <p>count：{count}</p>
      <p>组件渲染次数：{renderCountRef.current}</p>
      <button onClick={() => setCount(count + 1)}>增加</button>
    </div>
  );
}

export default RenderCounter;
```

这里：

```tsx
const renderCountRef = useRef(0);
```

TypeScript 可以自动推断 `renderCountRef.current` 是 `number`，所以不必写成：

```tsx
const renderCountRef = useRef<number>(0);
```

不过，如果初始值是 `null`，并且未来会变成某种具体类型，就应该手动指定：

```tsx
const timerRef = useRef<number | null>(null);
```

`useRef` 和 `useState` 的一个重要区别是：

```text
useState 更新后会触发组件重新渲染
useRef 更新 current 不会触发组件重新渲染
```

所以不要把应该显示在页面上的数据放进 `useRef`。

例如计数器不应该这样写：

```tsx
import { useRef } from "react";

function Counter() {
  const countRef = useRef(0);

  function add() {
    countRef.current += 1;
  }

  return (
    <div>
      <p>当前数量：{countRef.current}</p>
      <button onClick={add}>增加</button>
    </div>
  );
}
```

点击按钮后，`countRef.current` 的值确实变了，但组件不会因为它变化而重新渲染，所以页面上的数字可能不会更新。

如果数据要显示到页面上，应该使用 `useState`：

```tsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>当前数量：{count}</p>
      <button onClick={() => setCount(count + 1)}>增加</button>
    </div>
  );
}
```

可以先记住：

```text
需要驱动界面更新的数据，用 useState。
只想保存一个可变值，但不需要触发渲染，用 useRef。
```

### `useMemo` 的类型推导

`useMemo` 用来缓存一个计算结果。

先看一个普通例子：

```tsx
type Product = {
  id: number;
  title: string;
  price: number;
};

type ProductListProps = {
  products: Product[];
};

function ProductList({ products }: ProductListProps) {
  const totalPrice = products.reduce((sum, product) => {
    return sum + product.price;
  }, 0);

  return <p>商品总价：￥{totalPrice}</p>;
}
```

这里的 `totalPrice` 每次组件渲染都会重新计算。对于很小的数组没有关系，但如果计算比较复杂，就可以考虑使用 `useMemo`。

```tsx
import { useMemo } from "react";

type Product = {
  id: number;
  title: string;
  price: number;
};

type ProductListProps = {
  products: Product[];
};

function ProductList({ products }: ProductListProps) {
  const totalPrice = useMemo(() => {
    return products.reduce((sum, product) => {
      return sum + product.price;
    }, 0);
  }, [products]);

  return <p>商品总价：￥{totalPrice}</p>;
}

export default ProductList;
```

这里：

```tsx
const totalPrice = useMemo(() => {
  return products.reduce((sum, product) => {
    return sum + product.price;
  }, 0);
}, [products]);
```

表示：

```text
只有当 products 变化时，才重新计算 totalPrice。
```

TypeScript 会自动推断 `totalPrice` 是 `number`，因为 `reduce` 的结果是数字。

所以通常不需要手动写：

```tsx
const totalPrice = useMemo<number>(() => {
  return products.reduce((sum, product) => sum + product.price, 0);
}, [products]);
```

虽然这样也可以，但多数时候没必要。

再看一个根据筛选条件计算可见列表的例子，这和上一章的待办列表衔接起来：

```tsx
import { useMemo, useState } from "react";

type Todo = {
  id: number;
  content: string;
  completed: boolean;
};

type TodoFilter = "all" | "active" | "completed";

const initialTodos: Todo[] = [
  { id: 1, content: "学习 Props 类型", completed: true },
  { id: 2, content: "学习 useState 类型", completed: true },
  { id: 3, content: "学习 Hooks 类型", completed: false },
];

function TodoApp() {
  const [filter, setFilter] = useState<TodoFilter>("all");

  const visibleTodos = useMemo(() => {
    if (filter === "active") {
      return initialTodos.filter((todo) => !todo.completed);
    }

    if (filter === "completed") {
      return initialTodos.filter((todo) => todo.completed);
    }

    return initialTodos;
  }, [filter]);

  return (
    <main>
      <button onClick={() => setFilter("all")}>全部</button>
      <button onClick={() => setFilter("active")}>未完成</button>
      <button onClick={() => setFilter("completed")}>已完成</button>

      <ul>
        {visibleTodos.map((todo) => (
          <li key={todo.id}>{todo.content}</li>
        ))}
      </ul>
    </main>
  );
}

export default TodoApp;
```

这里 `visibleTodos` 会被推断为 `Todo[]`。后面写：

```tsx
visibleTodos.map((todo) => ...)
```

时，TypeScript 知道 `todo` 是 `Todo`。

初学者需要注意：`useMemo` 不是每个计算都必须用。很多简单计算直接写就可以。

不必为了“看起来专业”把所有值都包进 `useMemo`：

```tsx
const fullName = useMemo(() => {
  return firstName + lastName;
}, [firstName, lastName]);
```

如果只是简单字符串拼接，通常直接写更清楚：

```tsx
const fullName = firstName + lastName;
```

可以先记住：

```text
计算很轻量：直接计算。
计算比较重，或者依赖列表数据过滤、排序、统计：可以考虑 useMemo。
```

### `useCallback` 的类型推导

`useCallback` 用来缓存函数。

它和 `useMemo` 很像，只不过：

```text
useMemo 缓存一个计算结果
useCallback 缓存一个函数
```

先看普通写法：

```tsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  function add() {
    setCount((prev) => prev + 1);
  }

  return <button onClick={add}>当前数量：{count}</button>;
}

export default Counter;
```

这段代码没有问题。

如果我们希望 `add` 函数在依赖不变时保持同一个引用，可以使用 `useCallback`：

```tsx
import { useCallback, useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  const add = useCallback(() => {
    setCount((prev) => prev + 1);
  }, []);

  return <button onClick={add}>当前数量：{count}</button>;
}

export default Counter;
```

这里 TypeScript 可以自动推断 `add` 是一个没有参数、没有显式返回值的函数。

通常不需要手动写类型。

再看一个带参数的例子：

```tsx
import { useCallback, useState } from "react";

type Todo = {
  id: number;
  content: string;
  completed: boolean;
};

const initialTodos: Todo[] = [
  { id: 1, content: "学习 React", completed: false },
  { id: 2, content: "学习 TypeScript", completed: true },
];

function TodoApp() {
  const [todos, setTodos] = useState<Todo[]>(initialTodos);

  const toggleTodo = useCallback((id: number) => {
    setTodos((prevTodos) =>
      prevTodos.map((todo) =>
        todo.id === id
          ? { ...todo, completed: !todo.completed }
          : todo
      )
    );
  }, []);

  return (
    <ul>
      {todos.map((todo) => (
        <li key={todo.id}>
          <label>
            <input
              type="checkbox"
              checked={todo.completed}
              onChange={() => toggleTodo(todo.id)}
            />
            {todo.content}
          </label>
        </li>
      ))}
    </ul>
  );
}

export default TodoApp;
```

这里需要给 `id` 写类型：

```tsx
const toggleTodo = useCallback((id: number) => {
  // ...
}, []);
```

因为 `id` 是函数参数，TypeScript 不能总是从上下文准确知道它是什么类型。写上 `number` 更清晰。

如果你写错：

```tsx
toggleTodo("1");
```

TypeScript 会提示参数应该是数字。

`useCallback` 最容易被误用。很多初学者会以为“所有函数都应该用 `useCallback` 包起来”，其实不是。

普通组件里，直接写函数通常完全可以：

```tsx
function handleClick() {
  console.log("clicked");
}
```

`useCallback` 更常见的使用场景是：

```text
函数作为 Props 传给经过优化的子组件
函数被放进其他 Hook 的依赖数组
函数创建成本较高或会引起不必要更新
```

初学阶段可以先掌握写法，不必过度使用。

一个务实建议是：

```text
先写普通函数。
真的遇到性能优化或依赖稳定问题时，再考虑 useCallback。
```

### 自定义 Hook 如何设计返回值类型

自定义 Hook 是把组件逻辑抽出来复用的一种方式。

它本质上也是一个函数，只是名字通常以 `use` 开头，并且可以在内部使用其他 Hooks。

比如我们想封装一个开关逻辑：

```tsx
import { useState } from "react";

function useToggle(initialValue = false) {
  const [value, setValue] = useState(initialValue);

  function toggle() {
    setValue((prev) => !prev);
  }

  return {
    value,
    toggle,
    setValue,
  };
}
```

使用：

```tsx
function TogglePanel() {
  const { value, toggle } = useToggle(false);

  return (
    <div>
      <p>{value ? "已开启" : "已关闭"}</p>
      <button onClick={toggle}>切换</button>
    </div>
  );
}
```

这个例子里，TypeScript 可以推断：

```text
value 是 boolean
toggle 是函数
setValue 是更新 boolean 的函数
```

但为了让自定义 Hook 的意图更清楚，也可以显式定义返回值类型：

```tsx
import { useState } from "react";

type UseToggleReturn = {
  value: boolean;
  toggle: () => void;
  setValue: React.Dispatch<React.SetStateAction<boolean>>;
};

function useToggle(initialValue = false): UseToggleReturn {
  const [value, setValue] = useState(initialValue);

  function toggle() {
    setValue((prev) => !prev);
  }

  return {
    value,
    toggle,
    setValue,
  };
}
```

这里最陌生的是：

```tsx
React.Dispatch<React.SetStateAction<boolean>>
```

它是 `setValue` 的类型。

初学阶段不用强行记住这一长串类型。你可以先不把 `setValue` 暴露出去，只暴露更简单的操作函数：

```tsx
import { useState } from "react";

type UseToggleReturn = {
  value: boolean;
  toggle: () => void;
  turnOn: () => void;
  turnOff: () => void;
};

function useToggle(initialValue = false): UseToggleReturn {
  const [value, setValue] = useState(initialValue);

  function toggle() {
    setValue((prev) => !prev);
  }

  function turnOn() {
    setValue(true);
  }

  function turnOff() {
    setValue(false);
  }

  return {
    value,
    toggle,
    turnOn,
    turnOff,
  };
}
```

这样返回值类型更容易理解：

```text
value：当前开关状态
toggle：切换
turnOn：打开
turnOff：关闭
```

再看一个更接近真实场景的自定义 Hook：管理本地输入框状态。

```tsx
import { useState } from "react";

type UseInputReturn = {
  value: string;
  onChange: (event: React.ChangeEvent<HTMLInputElement>) => void;
  clear: () => void;
};

function useInput(initialValue = ""): UseInputReturn {
  const [value, setValue] = useState(initialValue);

  function onChange(event: React.ChangeEvent<HTMLInputElement>) {
    setValue(event.target.value);
  }

  function clear() {
    setValue("");
  }

  return {
    value,
    onChange,
    clear,
  };
}

function SearchForm() {
  const keyword = useInput("");

  return (
    <div>
      <input value={keyword.value} onChange={keyword.onChange} />
      <button onClick={keyword.clear}>清空</button>
      <p>当前关键词：{keyword.value}</p>
    </div>
  );
}

export default SearchForm;
```

这里的自定义 Hook 把输入框逻辑抽出来了：

```text
保存 value
处理 onChange
清空输入框
```

组件 `SearchForm` 只负责使用这些能力。

不过，这种封装不要过早使用。初学阶段先在组件里写清楚逻辑，等发现多个组件重复出现相同逻辑时，再抽成自定义 Hook。

### 返回数组还是对象

自定义 Hook 常见返回方式有两种：返回数组，或者返回对象。

`useState` 返回的是数组：

```tsx
const [count, setCount] = useState(0);
```

我们自己的 Hook 也可以返回数组：

```tsx
import { useState } from "react";

function useCounter(initialValue = 0) {
  const [count, setCount] = useState(initialValue);

  function increment() {
    setCount((prev) => prev + 1);
  }

  function decrement() {
    setCount((prev) => prev - 1);
  }

  return [count, increment, decrement] as const;
}
```

这里的：

```tsx
as const
```

很重要。

如果不写 `as const`，TypeScript 可能会把返回值推断成一个普通数组，导致解构后类型不够准确。

使用：

```tsx
function Counter() {
  const [count, increment, decrement] = useCounter(0);

  return (
    <div>
      <p>当前数量：{count}</p>
      <button onClick={increment}>增加</button>
      <button onClick={decrement}>减少</button>
    </div>
  );
}
```

返回数组的优点是使用时可以自己命名：

```tsx
const [count, increment, decrement] = useCounter(0);
```

但缺点是顺序必须记清楚。

返回对象则更清晰：

```tsx
import { useState } from "react";

type UseCounterReturn = {
  count: number;
  increment: () => void;
  decrement: () => void;
  reset: () => void;
};

function useCounter(initialValue = 0): UseCounterReturn {
  const [count, setCount] = useState(initialValue);

  function increment() {
    setCount((prev) => prev + 1);
  }

  function decrement() {
    setCount((prev) => prev - 1);
  }

  function reset() {
    setCount(initialValue);
  }

  return {
    count,
    increment,
    decrement,
    reset,
  };
}
```

使用：

```tsx
function Counter() {
  const counter = useCounter(0);

  return (
    <div>
      <p>当前数量：{counter.count}</p>
      <button onClick={counter.increment}>增加</button>
      <button onClick={counter.decrement}>减少</button>
      <button onClick={counter.reset}>重置</button>
    </div>
  );
}
```

也可以解构：

```tsx
const { count, increment, decrement, reset } = useCounter(0);
```

初学阶段更推荐自定义 Hook 返回对象，因为字段名清楚，不容易搞错顺序。

可以先记住：

```text
返回值很少，并且像 useState 一样有明确惯例：可以返回数组。
返回值较多，或者每个值含义不同：优先返回对象。
```

### Hooks 类型错误的常见来源

Hooks 中的类型错误通常不是很神秘，很多都来自前面已经学过的基础问题。

**第一类：`useState(null)` 没有写联合类型**

错误写法：

```tsx
type User = {
  id: number;
  name: string;
};

function UserProfile() {
  const [user, setUser] = useState(null);

  function loadUser() {
    setUser({ id: 1, name: "张三" });
  }

  return <p>{user?.name}</p>;
}
```

更好的写法：

```tsx
const [user, setUser] = useState<User | null>(null);
```

这和第 5 章讲过的规则一致：如果初始值是 `null`，但未来会变成某种对象，就要手动写联合类型。

**第二类：`useRef(null)` 没有写 DOM 类型**

错误或不完整写法：

```tsx
const inputRef = useRef(null);

function focusInput() {
  inputRef.current?.focus();
}
```

TypeScript 可能不知道 `inputRef.current` 是什么元素，因此无法确认它有没有 `focus()`。

更好的写法：

```tsx
const inputRef = useRef<HTMLInputElement | null>(null);
```

这样 TypeScript 才知道它引用的是输入框。

**第三类：事件对象类型不明确**

如果事件处理函数写在 JSX 内部，通常可以推断：

```tsx
<input
  value={keyword}
  onChange={(event) => setKeyword(event.target.value)}
/>
```

如果抽成独立函数，就需要手动写类型：

```tsx
import type { ChangeEvent } from "react";

function handleChange(event: ChangeEvent<HTMLInputElement>) {
  setKeyword(event.target.value);
}
```

这和第 5 章的事件类型是一致的。

**第四类：依赖数组漏写依赖**

这不是 TypeScript 类型错误，但在 Hooks 中非常常见。

比如：

```tsx
import { useEffect, useState } from "react";

type UserProfileProps = {
  userId: number;
};

function UserProfile({ userId }: UserProfileProps) {
  const [name, setName] = useState("");

  useEffect(() => {
    async function loadUser() {
      const response = await fetch(`/api/users/${userId}`);
      const data = await response.json();
      setName(data.name);
    }

    loadUser();
  }, []);

  return <p>{name}</p>;
}
```

这里 `useEffect` 里面使用了 `userId`，但依赖数组写成了空数组：

```tsx
}, []);
```

这意味着 effect 只在组件首次渲染后执行。如果后续 `userId` 变了，它不会重新请求。

更合理的写法是：

```tsx
useEffect(() => {
  async function loadUser() {
    const response = await fetch(`/api/users/${userId}`);
    const data = await response.json();
    setName(data.name);
  }

  loadUser();
}, [userId]);
```

依赖数组不是 TypeScript 类型系统本身负责的内容，通常由 ESLint 规则帮助检查。但它是 Hooks 学习中非常重要的一部分。

**第五类：过早使用复杂泛型**

有些初学者看到 Hooks 和 TypeScript，就会试图把类型写得很复杂：

```tsx
function useSomething<T extends Record<string, unknown>>() {
  // ...
}
```

泛型确实有用，但不应该过早使用。

如果你的 Hook 只是处理字符串输入框：

```tsx
function useInput(initialValue = "") {
  // ...
}
```

就没有必要先写成泛型。

如果你的 Hook 明确要复用不同数据类型，比如封装通用请求逻辑，再考虑泛型会更合适。这个内容会在后面接口数据和进阶实践中再展开。

### 一个完整示例：搜索商品列表

最后，我们用一个完整例子把本章内容串起来。

这个例子包含：

```text
useState：保存搜索关键词
useMemo：计算筛选后的商品列表
useRef：聚焦输入框
useEffect：更新页面标题
组件拆分：ProductList 和 ProductItem
import { useEffect, useMemo, useRef, useState } from "react";

type Product = {
  id: number;
  title: string;
  price: number;
  inStock: boolean;
};

const products: Product[] = [
  { id: 1, title: "机械键盘", price: 299, inStock: true },
  { id: 2, title: "无线鼠标", price: 99, inStock: false },
  { id: 3, title: "显示器支架", price: 159, inStock: true },
  { id: 4, title: "USB-C 扩展坞", price: 199, inStock: true },
];

type ProductItemProps = {
  product: Product;
};

function ProductItem({ product }: ProductItemProps) {
  return (
    <li>
      <strong>{product.title}</strong>
      <span> - ￥{product.price}</span>
      <span> - {product.inStock ? "有货" : "缺货"}</span>
    </li>
  );
}

type ProductListProps = {
  products: Product[];
};

function ProductList({ products }: ProductListProps) {
  if (products.length === 0) {
    return <p>没有找到匹配的商品。</p>;
  }

  return (
    <ul>
      {products.map((product) => (
        <ProductItem key={product.id} product={product} />
      ))}
    </ul>
  );
}

function ProductSearchPage() {
  const [keyword, setKeyword] = useState("");
  const inputRef = useRef<HTMLInputElement | null>(null);

  const visibleProducts = useMemo(() => {
    const normalizedKeyword = keyword.trim().toLowerCase();

    if (!normalizedKeyword) {
      return products;
    }

    return products.filter((product) =>
      product.title.toLowerCase().includes(normalizedKeyword)
    );
  }, [keyword]);

  useEffect(() => {
    document.title = keyword
      ? `搜索：${keyword}`
      : "商品搜索";
  }, [keyword]);

  function focusSearchInput() {
    inputRef.current?.focus();
  }

  return (
    <main>
      <h1>商品搜索</h1>

      <input
        ref={inputRef}
        value={keyword}
        onChange={(event) => setKeyword(event.target.value)}
        placeholder="输入商品名称"
      />

      <button onClick={focusSearchInput}>聚焦搜索框</button>

      <ProductList products={visibleProducts} />
    </main>
  );
}

export default ProductSearchPage;
```

这段代码里，`keyword` 初始值是空字符串，所以 TypeScript 自动推断它是 `string`：

```tsx
const [keyword, setKeyword] = useState("");
```

`inputRef` 初始值是 `null`，未来会引用输入框，所以手动写类型：

```tsx
const inputRef = useRef<HTMLInputElement | null>(null);
```

`visibleProducts` 来自 `products.filter(...)`，TypeScript 能推断它是 `Product[]`：

```tsx
const visibleProducts = useMemo(() => {
  // ...
}, [keyword]);
```

`useEffect` 根据 `keyword` 更新页面标题：

```tsx
useEffect(() => {
  document.title = keyword
    ? `搜索：${keyword}`
    : "商品搜索";
}, [keyword]);
```

`ProductList` 接收 `Product[]`：

```tsx
type ProductListProps = {
  products: Product[];
};
```

`ProductItem` 接收单个 `Product`：

```tsx
type ProductItemProps = {
  product: Product;
};
```

整个例子可以看到，Hooks 并不是单独存在的。它们和前面学过的 Props、State、列表渲染、条件渲染、组件拆分是连在一起的。

到这里，我们已经掌握了常用 Hooks 的 TypeScript 写法。你不需要给每个 Hook 都手动写复杂类型，更多时候应该先依赖类型推导；只有在 `null`、空数组、DOM 引用、函数参数、自定义 Hook 返回值等场景中，才需要主动补充类型。

下一章会继续从单个组件扩展到多个组件之间的协作：组件组合、`children`、插槽式写法、Context 以及跨组件传值。那时我们会看到，TypeScript 不只是在组件内部帮我们检查状态，也能帮助我们把多个组件之间的协作关系表达得更清楚。

## 第 8 章：组件组合、Context 与跨组件传值

前面几章我们一直围绕单个组件或父子组件展开：组件接收 Props，组件内部使用 State，组件通过事件响应用户操作，复杂页面可以拆成多个小组件。

但真实项目中，组件之间的关系会更复杂。

比如：

```text
页面外层有布局组件
布局里面有标题区、内容区、操作区
多个组件都需要当前登录用户信息
多个组件都需要主题色、语言、权限状态
有些数据需要跨很多层组件传递
```

这时就会遇到两个重要话题：

```text
组件组合：如何用多个组件拼出页面结构
Context：如何在多个组件之间共享数据
```

这一章会继续沿用前面学过的 Props、children、联合类型和 Hooks，学习 React 中更常见的组件协作方式。

### 为什么 React 更强调组件组合

React 中有一个很重要的思想：**组件组合优于复杂继承。**

这句话听起来有点抽象，可以先用一个页面例子来理解。

假设我们要写一个设置页面：

```tsx
function SettingsPage() {
  return (
    <main>
      <h1>账号设置</h1>

      <section>
        <h2>个人资料</h2>
        <p>这里是个人资料设置。</p>
      </section>

      <section>
        <h2>安全设置</h2>
        <p>这里是安全设置。</p>
      </section>
    </main>
  );
}
```

这段代码可以工作，但如果很多页面都有类似结构：

```text
页面标题
页面内容区域
若干卡片
底部操作按钮
```

我们就可以把通用结构抽成组件。

例如先抽一个页面布局组件：

```tsx
import type { ReactNode } from "react";

type PageLayoutProps = {
  title: string;
  children: ReactNode;
};

function PageLayout({ title, children }: PageLayoutProps) {
  return (
    <main>
      <h1>{title}</h1>
      <div>{children}</div>
    </main>
  );
}
```

然后使用它：

```tsx
function SettingsPage() {
  return (
    <PageLayout title="账号设置">
      <section>
        <h2>个人资料</h2>
        <p>这里是个人资料设置。</p>
      </section>

      <section>
        <h2>安全设置</h2>
        <p>这里是安全设置。</p>
      </section>
    </PageLayout>
  );
}
```

这里的 `PageLayout` 并不知道里面具体放什么内容。它只负责页面外层结构：

```text
main
h1
内容容器
```

具体内容由 `children` 传进来。

这就是组件组合的基本思路：**一个组件不必知道所有细节，它可以只负责自己的结构，然后把可变化的部分交给外部传入。**

这和前面写过的 `ProductList`、`ProductCard` 也是同一个思路：

```text
ProductList 负责列表
ProductCard 负责单个商品
PageLayout 负责页面结构
SettingsPage 负责具体内容
```

组件组合的好处是：

```text
职责更清晰
复用更自然
组件之间耦合更低
页面结构更容易调整
```

TypeScript 在这里的作用是帮我们明确：每个组件允许外部传入什么。

比如：

```tsx
type PageLayoutProps = {
  title: string;
  children: ReactNode;
};
```

这说明 `PageLayout` 需要一个标题，也需要一段可以被 React 渲染的内容。

### `children` 与插槽式组件

上一章之前我们已经见过 `children`。它表示组件标签中间的内容。

例如：

```tsx
<Card>
  <h2>标题</h2>
  <p>内容</p>
</Card>
```

这里 `<Card>` 和 `</Card>` 中间的部分就是 `children`。

我们可以写一个通用卡片组件：

```tsx
import type { ReactNode } from "react";

type CardProps = {
  children: ReactNode;
};

function Card({ children }: CardProps) {
  return <div className="card">{children}</div>;
}
```

使用：

```tsx
function UserInfo() {
  return (
    <Card>
      <h2>用户信息</h2>
      <p>姓名：张三</p>
      <p>角色：管理员</p>
    </Card>
  );
}
```

这类组件的特点是：组件只提供外壳，内容由使用者决定。

如果我们希望卡片有标题，也可以这样设计：

```tsx
import type { ReactNode } from "react";

type CardProps = {
  title: string;
  children: ReactNode;
};

function Card({ title, children }: CardProps) {
  return (
    <section>
      <h2>{title}</h2>
      <div>{children}</div>
    </section>
  );
}
```

使用：

```tsx
function Dashboard() {
  return (
    <Card title="系统状态">
      <p>服务运行正常</p>
      <p>当前在线用户：128</p>
    </Card>
  );
}
```

有时一个组件不只需要一个可插入区域。比如页面卡片可能有：

```text
标题区
内容区
底部操作区
```

这时可以用 Props 明确传入不同区域：

```tsx
import type { ReactNode } from "react";

type PanelProps = {
  title: string;
  children: ReactNode;
  footer?: ReactNode;
};

function Panel({ title, children, footer }: PanelProps) {
  return (
    <section>
      <header>
        <h2>{title}</h2>
      </header>

      <div>{children}</div>

      {footer && <footer>{footer}</footer>}
    </section>
  );
}
```

使用：

```tsx
function ProfilePanel() {
  return (
    <Panel
      title="个人资料"
      footer={<button>保存修改</button>}
    >
      <p>用户名：张三</p>
      <p>邮箱：zhangsan@example.com</p>
    </Panel>
  );
}
```

这里：

```tsx
footer?: ReactNode;
```

表示底部区域是可选的，可以传，也可以不传。

这种写法有点像“插槽”，也就是把某些区域留出来，让使用组件的人决定放什么内容。

再看一个更接近真实项目的布局组件：

```tsx
import type { ReactNode } from "react";

type AppShellProps = {
  sidebar: ReactNode;
  children: ReactNode;
};

function AppShell({ sidebar, children }: AppShellProps) {
  return (
    <div>
      <aside>{sidebar}</aside>
      <main>{children}</main>
    </div>
  );
}
```

使用：

```tsx
function App() {
  return (
    <AppShell
      sidebar={
        <nav>
          <a href="/dashboard">仪表盘</a>
          <a href="/settings">设置</a>
        </nav>
      }
    >
      <h1>欢迎回来</h1>
      <p>这里是主内容区域。</p>
    </AppShell>
  );
}
```

这个例子里，`AppShell` 不关心侧边栏具体有哪些菜单，也不关心主区域具体显示什么。它只负责布局结构。

初学阶段可以先形成一个判断：

```text
如果组件需要包裹内容，用 children。
如果组件有多个可替换区域，可以用多个 ReactNode 类型的 Props。
```

不过不要一开始就把组件设计得太抽象。先写具体页面，发现结构重复后，再抽成布局组件或插槽式组件，会更自然。

### Props 层层传递的问题

在 React 中，父组件可以通过 Props 把数据传给子组件。

例如：

```tsx
type User = {
  id: number;
  name: string;
  role: "user" | "admin";
};

type UserInfoProps = {
  user: User;
};

function UserInfo({ user }: UserInfoProps) {
  return (
    <p>
      当前用户：{user.name}，角色：{user.role}
    </p>
  );
}

function Header({ user }: UserInfoProps) {
  return (
    <header>
      <UserInfo user={user} />
    </header>
  );
}

function App() {
  const user: User = {
    id: 1,
    name: "张三",
    role: "admin",
  };

  return <Header user={user} />;
}
```

这个例子很简单，`App` 把 `user` 传给 `Header`，`Header` 再传给 `UserInfo`。

但如果层级继续变深，问题就会出现：

```text
App
└── Layout
    └── Header
        └── UserMenu
            └── UserAvatar
```

如果只有最深层的 `UserAvatar` 需要 `user`，但中间的 `Layout`、`Header`、`UserMenu` 都只是为了继续往下传，那代码会变得很啰嗦。

类似这样：

```tsx
type User = {
  id: number;
  name: string;
};

type UserProps = {
  user: User;
};

function UserAvatar({ user }: UserProps) {
  return <div>{user.name.slice(0, 1)}</div>;
}

function UserMenu({ user }: UserProps) {
  return (
    <div>
      <UserAvatar user={user} />
    </div>
  );
}

function Header({ user }: UserProps) {
  return (
    <header>
      <UserMenu user={user} />
    </header>
  );
}

function Layout({ user }: UserProps) {
  return (
    <div>
      <Header user={user} />
      <main>页面内容</main>
    </div>
  );
}

function App() {
  const user: User = {
    id: 1,
    name: "张三",
  };

  return <Layout user={user} />;
}
```

这里 `Layout`、`Header`、`UserMenu` 本身可能并不关心 `user`，但它们都必须声明和传递 `user`。

这种现象常被称为 Props drilling，也就是 Props 层层传递。

Props 层层传递不是绝对错误。少量层级时，它很清晰，也很容易追踪数据来源。

比如：

```text
父组件传给直接子组件
列表组件传给列表项组件
页面组件传给局部区域组件
```

这些都很正常。

但如果一个数据需要跨越很多层组件，并且很多中间组件只是“转手传递”，就可以考虑使用 Context。

### 什么情况下需要 Context

Context 是 React 提供的一种跨组件共享数据的方式。

它适合解决这类问题：

```text
很多组件都需要同一份数据
数据不想一层一层通过 Props 传下去
中间组件并不关心这份数据
```

常见适合放进 Context 的数据有：

```text
当前登录用户
主题模式：light / dark
语言：zh-CN / en-US
权限信息
全局配置
```

例如一个主题模式：

```tsx
type Theme = "light" | "dark";
```

页面中很多组件都可能需要知道当前主题：

```text
Header 需要主题
Sidebar 需要主题
Button 需要主题
UserMenu 需要主题
```

如果每一层都用 Props 传，代码会很繁琐。Context 可以让上层提供主题，下面任何需要的组件直接读取。

不过，Context 不应该被当成“所有状态都放进去”的地方。

不适合随便放进 Context 的数据包括：

```text
只被一个组件使用的局部状态
只在父子之间传递的一次性数据
频繁变化且影响范围很大的输入框内容
某个小组件内部的展开 / 收起状态
```

例如一个按钮是否展开：

```tsx
const [open, setOpen] = useState(false);
```

如果只有这个组件自己用，就不需要 Context。

可以先记住一个实用判断：

```text
局部状态：放在组件内部 useState。
父子通信：优先使用 Props。
跨很多层、多个组件共享：再考虑 Context。
```

### 给 Context 添加类型

下面我们写一个完整的主题 Context。

目标是：

```text
全局保存 theme
theme 只能是 "light" 或 "dark"
任意子组件可以读取 theme
任意子组件可以切换 theme
```

先定义主题类型：

```tsx
type Theme = "light" | "dark";
```

再定义 Context 中保存的数据结构：

```tsx
type ThemeContextValue = {
  theme: Theme;
  toggleTheme: () => void;
};
```

然后创建 Context：

```tsx
import { createContext, useContext, useState } from "react";
import type { ReactNode } from "react";

type Theme = "light" | "dark";

type ThemeContextValue = {
  theme: Theme;
  toggleTheme: () => void;
};

const ThemeContext = createContext<ThemeContextValue | null>(null);
```

这里：

```tsx
createContext<ThemeContextValue | null>(null)
```

表示这个 Context 的值可能是：

```text
ThemeContextValue：正常提供了主题数据
null：还没有被 Provider 包裹
```

接着写 Provider 组件：

```tsx
type ThemeProviderProps = {
  children: ReactNode;
};

function ThemeProvider({ children }: ThemeProviderProps) {
  const [theme, setTheme] = useState<Theme>("light");

  function toggleTheme() {
    setTheme((prev) => (prev === "light" ? "dark" : "light"));
  }

  const value: ThemeContextValue = {
    theme,
    toggleTheme,
  };

  return (
    <ThemeContext.Provider value={value}>
      {children}
    </ThemeContext.Provider>
  );
}
```

`ThemeProvider` 的作用是提供数据。它把 `theme` 和 `toggleTheme` 放进 Context 中，让下面的组件可以读取。

使用时：

```tsx
function App() {
  return (
    <ThemeProvider>
      <HomePage />
    </ThemeProvider>
  );
}
```

再写一个自定义 Hook 来读取 Context：

```tsx
function useTheme() {
  const context = useContext(ThemeContext);

  if (!context) {
    throw new Error("useTheme 必须在 ThemeProvider 内部使用");
  }

  return context;
}
```

这样做有两个好处。

第一，组件里不用每次都判断 `null`。

第二，如果忘记用 `ThemeProvider` 包裹组件，会得到更明确的错误提示。

现在子组件可以这样使用：

```tsx
function ThemeButton() {
  const { theme, toggleTheme } = useTheme();

  return (
    <button onClick={toggleTheme}>
      当前主题：{theme}，点击切换
    </button>
  );
}
```

完整示例放在一起：

```tsx
import { createContext, useContext, useState } from "react";
import type { ReactNode } from "react";

type Theme = "light" | "dark";

type ThemeContextValue = {
  theme: Theme;
  toggleTheme: () => void;
};

const ThemeContext = createContext<ThemeContextValue | null>(null);

type ThemeProviderProps = {
  children: ReactNode;
};

function ThemeProvider({ children }: ThemeProviderProps) {
  const [theme, setTheme] = useState<Theme>("light");

  function toggleTheme() {
    setTheme((prev) => (prev === "light" ? "dark" : "light"));
  }

  const value: ThemeContextValue = {
    theme,
    toggleTheme,
  };

  return (
    <ThemeContext.Provider value={value}>
      {children}
    </ThemeContext.Provider>
  );
}

function useTheme() {
  const context = useContext(ThemeContext);

  if (!context) {
    throw new Error("useTheme 必须在 ThemeProvider 内部使用");
  }

  return context;
}

function ThemeButton() {
  const { theme, toggleTheme } = useTheme();

  return (
    <button onClick={toggleTheme}>
      当前主题：{theme}，点击切换
    </button>
  );
}

function HomePage() {
  const { theme } = useTheme();

  return (
    <main>
      <h1>首页</h1>
      <p>当前主题是：{theme}</p>
      <ThemeButton />
    </main>
  );
}

export default function App() {
  return (
    <ThemeProvider>
      <HomePage />
    </ThemeProvider>
  );
}
```

这个例子里，TypeScript 帮我们保证了几件事：

```text
theme 只能是 "light" 或 "dark"
toggleTheme 必须是一个函数
Provider 提供的 value 必须符合 ThemeContextValue
useTheme 返回后，组件可以安全使用 theme 和 toggleTheme
```

如果写错：

```tsx
const value: ThemeContextValue = {
  theme: "blue",
  toggleTheme,
};
```

TypeScript 会报错，因为 `"blue"` 不是合法的 `Theme`。

如果漏写：

```tsx
const value: ThemeContextValue = {
  theme,
};
```

也会报错，因为缺少 `toggleTheme`。

这就是 Context 和 TypeScript 配合的价值：共享数据的结构变得明确，多个组件读取时也更安全。

### 避免滥用 Context

Context 很方便，但不要把它当成全局变量仓库。

如果所有状态都放进 Context，很容易出现几个问题。

**第一，数据来源变得不清楚。**

如果组件内部状态都通过 Context 获取，初学者会很难判断：

```text
这个数据在哪里定义？
在哪里更新？
哪些组件会受到影响？
```

相比之下，Props 虽然有时写起来多一点，但数据流向更明显。

**第二，Context 更新可能影响很多组件。**

当 Context 的值变化时，使用这个 Context 的组件通常都会重新渲染。

例如主题切换这种低频操作没什么问题，但如果把输入框内容放进全局 Context，每输入一个字符都可能影响很多组件，就不太合适。

不推荐：

```tsx
type SearchContextValue = {
  keyword: string;
  setKeyword: (value: string) => void;
};
```

如果 `keyword` 只是某个搜索页面内部使用，放在页面组件的 `useState` 中更合适。

**第三，Context 不能替代合理的组件设计。**

有些问题并不是“缺少全局状态”，而是组件拆分不清晰。

比如父组件和直接子组件之间传递数据：

```tsx
<UserCard user={user} />
```

这很正常，不需要为了少写一行 Props 就引入 Context。

可以用下面的判断辅助决策：

| 场景                         | 更推荐的方式                   |
| ---------------------------- | ------------------------------ |
| 组件自己使用的数据           | `useState`                     |
| 父组件传给直接子组件         | Props                          |
| 列表传给列表项               | Props                          |
| 跨越很多层级的共享数据       | Context                        |
| 复杂全局状态、缓存、异步数据 | 后续再考虑状态管理或数据请求库 |

初学阶段尤其要记住：

```text
能用 Props 清晰表达的数据，不要急着放进 Context。
```

Context 应该解决真实的跨层级共享问题，而不是为了避免写 Props。

### 组件通信方式的简单对比

到目前为止，我们已经见过多种组件通信方式。

最基础的是父传子：

```tsx
type UserCardProps = {
  name: string;
};

function UserCard({ name }: UserCardProps) {
  return <p>{name}</p>;
}

function App() {
  return <UserCard name="张三" />;
}
```

这种最简单、最清晰，优先使用。

如果子组件需要通知父组件，可以通过函数 Props。

例如子组件按钮被点击后，通知父组件删除某个待办事项：

```tsx
type Todo = {
  id: number;
  content: string;
};

type TodoItemProps = {
  todo: Todo;
  onDelete: (id: number) => void;
};

function TodoItem({ todo, onDelete }: TodoItemProps) {
  return (
    <li>
      {todo.content}
      <button onClick={() => onDelete(todo.id)}>删除</button>
    </li>
  );
}
```

父组件中使用：

```tsx
import { useState } from "react";

type Todo = {
  id: number;
  content: string;
};

const initialTodos: Todo[] = [
  { id: 1, content: "学习 Props" },
  { id: 2, content: "学习 Context" },
];

function TodoApp() {
  const [todos, setTodos] = useState<Todo[]>(initialTodos);

  function deleteTodo(id: number) {
    setTodos((prevTodos) =>
      prevTodos.filter((todo) => todo.id !== id)
    );
  }

  return (
    <ul>
      {todos.map((todo) => (
        <TodoItem
          key={todo.id}
          todo={todo}
          onDelete={deleteTodo}
        />
      ))}
    </ul>
  );
}
```

这里：

```tsx
onDelete: (id: number) => void;
```

表示 `onDelete` 是一个函数，它接收数字类型的 `id`，没有返回值。

这种模式非常常见：

```text
父组件保存状态
子组件触发事件
父组件修改状态
新的数据通过 Props 再传给子组件
```

如果是跨很多层共享数据，就可以考虑 Context：

```tsx
const { theme, toggleTheme } = useTheme();
```

不同方式可以简单对比：

| 通信场景           | 推荐方式               | 说明                             |
| ------------------ | ---------------------- | -------------------------------- |
| 父组件给子组件数据 | Props                  | 最常用，数据流清晰               |
| 子组件通知父组件   | 函数 Props             | 比如 onClick、onDelete、onChange |
| 组件包裹内容       | `children`             | 适合布局、卡片、弹窗等           |
| 多个区域可替换     | `ReactNode` Props      | 类似 header、footer、sidebar     |
| 跨很多层共享数据   | Context                | 适合主题、用户、语言等           |
| 复杂应用级状态     | 状态管理库或数据请求库 | 后续进阶再学                     |

在 TypeScript 中，这些通信方式的核心都是一样的：**把数据和函数的形状描述清楚。**

例如：

```tsx
type UserCardProps = {
  user: User;
};

type TodoItemProps = {
  todo: Todo;
  onDelete: (id: number) => void;
};

type LayoutProps = {
  children: ReactNode;
  sidebar?: ReactNode;
};

type ThemeContextValue = {
  theme: "light" | "dark";
  toggleTheme: () => void;
};
```

这些类型就是组件协作的说明书。

### 一个完整示例：用户信息与主题切换

最后我们写一个稍完整的例子，把组件组合、Props、children、Context 和函数 Props 放在一起。

这个例子包含：

```text
ThemeContext：提供主题
PageLayout：页面布局组件
UserCard：展示用户信息
UserActions：通过函数 Props 通知父组件
```

完整代码如下：

```tsx
import { createContext, useContext, useState } from "react";
import type { ReactNode } from "react";

type Theme = "light" | "dark";

type ThemeContextValue = {
  theme: Theme;
  toggleTheme: () => void;
};

const ThemeContext = createContext<ThemeContextValue | null>(null);

type ThemeProviderProps = {
  children: ReactNode;
};

function ThemeProvider({ children }: ThemeProviderProps) {
  const [theme, setTheme] = useState<Theme>("light");

  function toggleTheme() {
    setTheme((prev) => (prev === "light" ? "dark" : "light"));
  }

  return (
    <ThemeContext.Provider value={{ theme, toggleTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

function useTheme() {
  const context = useContext(ThemeContext);

  if (!context) {
    throw new Error("useTheme 必须在 ThemeProvider 内部使用");
  }

  return context;
}

type PageLayoutProps = {
  title: string;
  children: ReactNode;
};

function PageLayout({ title, children }: PageLayoutProps) {
  const { theme, toggleTheme } = useTheme();

  return (
    <main>
      <header>
        <h1>{title}</h1>
        <button onClick={toggleTheme}>
          切换主题：{theme}
        </button>
      </header>

      <section>{children}</section>
    </main>
  );
}

type User = {
  id: number;
  name: string;
  role: "user" | "admin";
};

type UserCardProps = {
  user: User;
};

function UserCard({ user }: UserCardProps) {
  return (
    <article>
      <h2>{user.name}</h2>
      <p>角色：{user.role === "admin" ? "管理员" : "普通用户"}</p>
    </article>
  );
}

type UserActionsProps = {
  userId: number;
  onRefresh: (id: number) => void;
};

function UserActions({ userId, onRefresh }: UserActionsProps) {
  return (
    <button onClick={() => onRefresh(userId)}>
      刷新用户信息
    </button>
  );
}

function UserPage() {
  const user: User = {
    id: 1,
    name: "张三",
    role: "admin",
  };

  function refreshUser(id: number) {
    alert(`刷新用户 ${id} 的信息`);
  }

  return (
    <PageLayout title="用户中心">
      <UserCard user={user} />
      <UserActions userId={user.id} onRefresh={refreshUser} />
    </PageLayout>
  );
}

export default function App() {
  return (
    <ThemeProvider>
      <UserPage />
    </ThemeProvider>
  );
}
```

这个例子中，`ThemeProvider` 负责提供主题状态：

```tsx
type ThemeContextValue = {
  theme: Theme;
  toggleTheme: () => void;
};
```

`PageLayout` 使用 `children` 接收页面内容：

```tsx
type PageLayoutProps = {
  title: string;
  children: ReactNode;
};
```

`UserCard` 通过 Props 接收用户对象：

```tsx
type UserCardProps = {
  user: User;
};
```

`UserActions` 通过函数 Props 通知父组件：

```tsx
type UserActionsProps = {
  userId: number;
  onRefresh: (id: number) => void;
};
```

这几个组件分别承担不同职责：

```text
App：提供全局 ThemeProvider
UserPage：准备用户数据和业务操作
PageLayout：负责页面结构和主题切换按钮
UserCard：展示用户信息
UserActions：展示用户相关操作
```

这就是 React 组件协作中很常见的一种结构。并不是所有数据都要放在 Context 中，也不是所有数据都要从最顶层一路传到底。更合理的方式是根据数据的使用范围选择通信方式。

到这里，我们已经从单个组件走到了多个组件之间的协作。你现在应该能理解 `children`、插槽式组件、函数 Props、Context 分别适合什么场景，也能用 TypeScript 描述它们之间的数据关系。

下一章会继续进入真实项目中非常关键的一块：接口数据、异步请求与类型建模。前面我们一直在使用本地写死的数据，下一章会讨论当数据来自后端接口时，如何定义类型，如何处理加载、成功、失败状态，以及为什么不能盲目信任接口返回值。

## 第 9 章：接口数据、异步请求与类型建模

前面几章的示例，大多数数据都是我们直接写在前端代码里的，比如用户数组、商品数组、待办事项数组。

但真实项目中，前端页面的数据通常来自后端接口。

例如：

```text
用户信息来自 /api/user
商品列表来自 /api/products
订单详情来自 /api/orders/:id
搜索结果来自 /api/search
```

这时 React + TypeScript 会遇到一个非常重要的问题：

**后端返回的数据应该如何定义类型？**

本章会围绕接口数据展开，重点学习：

```text
为什么接口数据最需要类型
如何描述后端返回的数据结构
如何处理 loading / success / error 状态
null、undefined、空数组应该怎么选
API 类型和组件 Props 类型有什么区别
为什么不能盲目信任接口返回值
```

### 为什么接口数据最需要类型

前面我们给 Props、State、Context 添加类型，主要是为了让组件之间的数据关系更清楚。

而接口数据更需要类型，因为它来自前端代码之外。

本地写死的数据通常是你自己控制的：

```tsx
const user = {
  id: 1,
  name: "张三",
  age: 18,
};
```

你能看到它有哪些字段，也能马上修改它。

但接口数据来自后端，前端通常只能通过请求拿到结果：

```tsx
const response = await fetch("/api/user");
const data = await response.json();
```

这里的 `data` 到底长什么样？

可能是：

```json
{
  "id": 1,
  "name": "张三",
  "age": 18
}
```

也可能是：

```json
{
  "user_id": 1,
  "username": "张三",
  "profile": {
    "age": 18
  }
}
```

如果没有类型，前端很容易写出这种代码：

```tsx
<p>{data.name}</p>
<p>{data.age}</p>
```

但如果后端实际返回的是 `username`，不是 `name`，页面就会出问题。

TypeScript 类型可以帮助我们先描述“我们期望接口返回什么结构”。

例如：

```tsx
type User = {
  id: number;
  name: string;
  age: number;
};
```

然后在代码中按照这个结构使用：

```tsx
const data: User = await response.json();
```

这样至少可以让后续代码知道：

```text
data.id 是 number
data.name 是 string
data.age 是 number
```

需要注意的是，TypeScript 的类型检查主要发生在开发阶段。它能约束你写代码时如何使用数据，但它不会自动检查后端运行时返回的数据是否真的符合类型。

也就是说：

```tsx
const data: User = await response.json();
```

这句话更像是在告诉 TypeScript：

```text
我期望 data 是 User 类型。
```

但如果后端真的返回了错误结构，TypeScript 本身不会在运行时自动拦截。这个问题本章后面还会继续讨论。

### 定义后端返回数据的类型

假设后端有一个用户详情接口，返回数据如下：

```json
{
  "id": 1,
  "name": "张三",
  "email": "zhangsan@example.com",
  "role": "admin"
}
```

我们可以先定义类型：

```tsx
type UserRole = "user" | "admin";

type User = {
  id: number;
  name: string;
  email: string;
  role: UserRole;
};
```

这里没有把 `role` 简单写成 `string`，而是写成联合类型：

```tsx
type UserRole = "user" | "admin";
```

这样可以限制角色只能是 `"user"` 或 `"admin"`。

然后在组件中请求数据：

```tsx
import { useEffect, useState } from "react";

type UserRole = "user" | "admin";

type User = {
  id: number;
  name: string;
  email: string;
  role: UserRole;
};

function UserProfile() {
  const [user, setUser] = useState<User | null>(null);

  useEffect(() => {
    async function loadUser() {
      const response = await fetch("/api/user");
      const data: User = await response.json();

      setUser(data);
    }

    loadUser();
  }, []);

  if (!user) {
    return <p>加载中...</p>;
  }

  return (
    <section>
      <h1>{user.name}</h1>
      <p>邮箱：{user.email}</p>
      <p>角色：{user.role === "admin" ? "管理员" : "普通用户"}</p>
    </section>
  );
}

export default UserProfile;
```

这里有几个关键点。

第一，`user` 一开始没有数据，所以用 `null` 表示：

```tsx
const [user, setUser] = useState<User | null>(null);
```

第二，请求成功后，把接口数据保存到 State：

```tsx
const data: User = await response.json();

setUser(data);
```

第三，渲染前先判断是否有数据：

```tsx
if (!user) {
  return <p>加载中...</p>;
}
```

经过这个判断后，TypeScript 知道下面的 `user` 已经不是 `null`，而是 `User`。

所以可以安全访问：

```tsx
user.name
user.email
user.role
```

如果是商品列表接口，返回数据可能是一个数组：

```json
[
  {
    "id": 1,
    "title": "机械键盘",
    "price": 299,
    "inStock": true
  },
  {
    "id": 2,
    "title": "无线鼠标",
    "price": 99,
    "inStock": false
  }
]
```

可以定义：

```tsx
type Product = {
  id: number;
  title: string;
  price: number;
  inStock: boolean;
};
```

请求时：

```tsx
import { useEffect, useState } from "react";

type Product = {
  id: number;
  title: string;
  price: number;
  inStock: boolean;
};

function ProductListPage() {
  const [products, setProducts] = useState<Product[]>([]);

  useEffect(() => {
    async function loadProducts() {
      const response = await fetch("/api/products");
      const data: Product[] = await response.json();

      setProducts(data);
    }

    loadProducts();
  }, []);

  return (
    <main>
      <h1>商品列表</h1>

      {products.map((product) => (
        <article key={product.id}>
          <h2>{product.title}</h2>
          <p>价格：￥{product.price}</p>
          <p>{product.inStock ? "有货" : "缺货"}</p>
        </article>
      ))}
    </main>
  );
}

export default ProductListPage;
```

这里：

```tsx
const [products, setProducts] = useState<Product[]>([]);
```

表示商品列表一开始是空数组，请求成功后会变成接口返回的商品数组。

这个写法适合列表数据，因为空数组本身就是一个合理的初始状态。

### 处理加载中、成功、失败三种状态

真实接口请求通常不只有“有数据”和“没数据”两种状态。

更完整的请求过程一般包括：

```text
请求还没开始
请求中
请求成功
请求失败
```

为了让页面显示更清楚，我们可以定义请求状态。

最简单可以这样：

```tsx
type RequestStatus = "idle" | "loading" | "success" | "error";
```

然后在组件中使用：

```tsx
import { useEffect, useState } from "react";

type Product = {
  id: number;
  title: string;
  price: number;
  inStock: boolean;
};

type RequestStatus = "idle" | "loading" | "success" | "error";

function ProductListPage() {
  const [products, setProducts] = useState<Product[]>([]);
  const [status, setStatus] = useState<RequestStatus>("idle");
  const [errorMessage, setErrorMessage] = useState("");

  useEffect(() => {
    async function loadProducts() {
      try {
        setStatus("loading");
        setErrorMessage("");

        const response = await fetch("/api/products");

        if (!response.ok) {
          throw new Error("商品列表加载失败");
        }

        const data: Product[] = await response.json();

        setProducts(data);
        setStatus("success");
      } catch (error) {
        setStatus("error");

        if (error instanceof Error) {
          setErrorMessage(error.message);
        } else {
          setErrorMessage("未知错误");
        }
      }
    }

    loadProducts();
  }, []);

  if (status === "loading") {
    return <p>商品加载中...</p>;
  }

  if (status === "error") {
    return <p>加载失败：{errorMessage}</p>;
  }

  return (
    <main>
      <h1>商品列表</h1>

      {products.length === 0 ? (
        <p>暂无商品</p>
      ) : (
        products.map((product) => (
          <article key={product.id}>
            <h2>{product.title}</h2>
            <p>价格：￥{product.price}</p>
            <p>{product.inStock ? "有货" : "缺货"}</p>
          </article>
        ))
      )}
    </main>
  );
}

export default ProductListPage;
```

这段代码里，请求状态非常明确：

```tsx
const [status, setStatus] = useState<RequestStatus>("idle");
```

`status` 只能是四种值之一：

```text
idle
loading
success
error
```

所以这些写法是正确的：

```tsx
setStatus("loading");
setStatus("success");
setStatus("error");
```

但这个写法会报错：

```tsx
setStatus("done");
```

因为 `"done"` 不属于 `RequestStatus`。

这里还有一个重要写法：

```tsx
if (error instanceof Error) {
  setErrorMessage(error.message);
} else {
  setErrorMessage("未知错误");
}
```

在 TypeScript 中，`catch (error)` 里的 `error` 不应该随便当成 `Error` 使用。因为理论上任何值都可以被 `throw` 出来，比如字符串、对象、数字。

所以直接写：

```tsx
setErrorMessage(error.message);
```

可能会报错。

更稳妥的写法是先判断：

```tsx
if (error instanceof Error) {
  setErrorMessage(error.message);
}
```

这也是类型收窄的一种。

### 用一个对象统一描述请求状态

上一节我们用了三个 State：

```tsx
const [products, setProducts] = useState<Product[]>([]);
const [status, setStatus] = useState<RequestStatus>("idle");
const [errorMessage, setErrorMessage] = useState("");
```

这很直观，也适合初学阶段。

但有时我们会希望把请求状态放在一个对象里统一管理。

例如：

```tsx
type ProductListState = {
  status: "idle" | "loading" | "success" | "error";
  data: Product[];
  errorMessage: string;
};
```

然后：

```tsx
const [state, setState] = useState<ProductListState>({
  status: "idle",
  data: [],
  errorMessage: "",
});
```

完整示例：

```tsx
import { useEffect, useState } from "react";

type Product = {
  id: number;
  title: string;
  price: number;
  inStock: boolean;
};

type ProductListState = {
  status: "idle" | "loading" | "success" | "error";
  data: Product[];
  errorMessage: string;
};

function ProductListPage() {
  const [state, setState] = useState<ProductListState>({
    status: "idle",
    data: [],
    errorMessage: "",
  });

  useEffect(() => {
    async function loadProducts() {
      try {
        setState({
          status: "loading",
          data: [],
          errorMessage: "",
        });

        const response = await fetch("/api/products");

        if (!response.ok) {
          throw new Error("商品列表加载失败");
        }

        const data: Product[] = await response.json();

        setState({
          status: "success",
          data,
          errorMessage: "",
        });
      } catch (error) {
        setState({
          status: "error",
          data: [],
          errorMessage:
            error instanceof Error ? error.message : "未知错误",
        });
      }
    }

    loadProducts();
  }, []);

  if (state.status === "loading") {
    return <p>商品加载中...</p>;
  }

  if (state.status === "error") {
    return <p>加载失败：{state.errorMessage}</p>;
  }

  return (
    <main>
      <h1>商品列表</h1>

      {state.data.length === 0 ? (
        <p>暂无商品</p>
      ) : (
        state.data.map((product) => (
          <article key={product.id}>
            <h2>{product.title}</h2>
            <p>价格：￥{product.price}</p>
            <p>{product.inStock ? "有货" : "缺货"}</p>
          </article>
        ))
      )}
    </main>
  );
}

export default ProductListPage;
```

这种写法的好处是，请求状态被集中在一个对象里，不容易出现多个 State 之间不一致的问题。

比如不会出现：

```text
status 是 success
但 data 还是空
errorMessage 还有旧错误
```

不过这个类型还可以继续优化。

现在的 `ProductListState` 允许这种状态：

```tsx
{
  status: "success",
  data: [],
  errorMessage: "加载失败"
}
```

从类型角度看它合法，但从业务角度看有点奇怪。因为成功状态下通常不应该还有错误信息。

进阶一点可以使用联合类型描述不同状态：

```tsx
type ProductListState =
  | {
      status: "idle";
      data: Product[];
      errorMessage: "";
    }
  | {
      status: "loading";
      data: Product[];
      errorMessage: "";
    }
  | {
      status: "success";
      data: Product[];
      errorMessage: "";
    }
  | {
      status: "error";
      data: Product[];
      errorMessage: string;
    };
```

这样可以更精确地表达不同状态下数据的关系。

不过对初学者来说，这个写法稍微抽象。刚开始可以先用简单对象形式，理解请求状态之后，再逐步学习这种更精细的建模方式。

### `null`、`undefined` 与空数组的选择

接口数据中，经常会遇到三个容易混淆的值：

```text
null
undefined
空数组 []
```

它们都可以表示“没有数据”，但含义并不完全一样。

**详情数据：通常用 `null` 表示还没有加载出来**

例如用户详情：

```tsx
type User = {
  id: number;
  name: string;
};

const [user, setUser] = useState<User | null>(null);
```

这里 `null` 表示：

```text
当前还没有用户详情数据。
```

请求成功后：

```tsx
setUser({
  id: 1,
  name: "张三",
});
```

渲染时：

```tsx
if (!user) {
  return <p>加载中...</p>;
}

return <p>{user.name}</p>;
```

这种写法适合“单个对象”的数据，比如：

```text
用户详情
订单详情
文章详情
当前登录用户
```

**列表数据：通常用空数组表示初始状态**

例如商品列表：

```tsx
const [products, setProducts] = useState<Product[]>([]);
```

这里空数组表示：

```text
当前列表里没有任何商品。
```

请求成功后：

```tsx
setProducts(data);
```

渲染时：

```tsx
{products.length === 0 ? (
  <p>暂无商品</p>
) : (
  products.map((product) => (
    <ProductCard key={product.id} product={product} />
  ))
)}
```

这比写成 `Product[] | null` 更简单，因为你可以直接 `map`，不需要每次判断是否为 `null`。

不太推荐初学阶段这样写列表：

```tsx
const [products, setProducts] = useState<Product[] | null>(null);
```

因为渲染时必须先判断：

```tsx
if (!products) {
  return <p>加载中...</p>;
}

return (
  <ul>
    {products.map((product) => (
      <li key={product.id}>{product.title}</li>
    ))}
  </ul>
);
```

这不是错误，只是如果你已经用单独的 `status` 表示加载状态，那么列表本身用空数组会更方便。

**`undefined` 更常见于可选属性**

例如：

```tsx
type User = {
  id: number;
  name: string;
  avatarUrl?: string;
};
```

这里：

```tsx
avatarUrl?: string;
```

表示 `avatarUrl` 可以不存在。它的类型可以理解为：

```tsx
string | undefined
```

使用时需要判断：

```tsx
{user.avatarUrl ? (
  <img src={user.avatarUrl} alt={user.name} />
) : (
  <div>{user.name.slice(0, 1)}</div>
)}
```

可以先记住一个实用规则：

| 场景         | 推荐初始值                    |
| ------------ | ----------------------------- |
| 单个详情对象 | `null`                        |
| 列表数据     | `[]`                          |
| 可选字段     | `?`，也就是可能为 `undefined` |
| 表单输入     | 通常用空字符串 `""`           |
| 请求状态     | 单独用联合类型表示            |

这个规则不是绝对的，但足够应对大多数入门场景。

### API 类型和组件 Props 类型的边界

前面我们经常直接把接口类型传给组件。

例如：

```tsx
type Product = {
  id: number;
  title: string;
  price: number;
  inStock: boolean;
};

type ProductCardProps = {
  product: Product;
};
```

这在简单场景下没有问题。

但真实项目中，API 返回的数据结构不一定适合直接作为组件 Props。

例如后端返回的商品数据可能是：

```json
{
  "id": 1,
  "product_name": "机械键盘",
  "price_cent": 29900,
  "stock_count": 12
}
```

这时如果直接照后端字段定义：

```tsx
type ProductApiItem = {
  id: number;
  product_name: string;
  price_cent: number;
  stock_count: number;
};
```

然后组件里直接使用：

```tsx
type ProductCardProps = {
  product: ProductApiItem;
};

function ProductCard({ product }: ProductCardProps) {
  return (
    <article>
      <h2>{product.product_name}</h2>
      <p>价格：￥{product.price_cent / 100}</p>
      <p>{product.stock_count > 0 ? "有货" : "缺货"}</p>
    </article>
  );
}
```

这可以工作，但组件会被后端字段强烈影响。

如果后端把 `product_name` 改成 `name`，或者 `price_cent` 改成 `priceInCent`，组件也要跟着改。

更清晰的方式是区分 API 类型和前端视图类型。

API 类型描述后端原始数据：

```tsx
type ProductApiItem = {
  id: number;
  product_name: string;
  price_cent: number;
  stock_count: number;
};
```

前端组件使用更适合 UI 的类型：

```tsx
type Product = {
  id: number;
  title: string;
  price: number;
  inStock: boolean;
};
```

然后写一个转换函数：

```tsx
function mapProductFromApi(item: ProductApiItem): Product {
  return {
    id: item.id,
    title: item.product_name,
    price: item.price_cent / 100,
    inStock: item.stock_count > 0,
  };
}
```

请求时转换：

```tsx
const response = await fetch("/api/products");
const data: ProductApiItem[] = await response.json();

const products = data.map(mapProductFromApi);

setProducts(products);
```

完整示例：

```tsx
import { useEffect, useState } from "react";

type ProductApiItem = {
  id: number;
  product_name: string;
  price_cent: number;
  stock_count: number;
};

type Product = {
  id: number;
  title: string;
  price: number;
  inStock: boolean;
};

function mapProductFromApi(item: ProductApiItem): Product {
  return {
    id: item.id,
    title: item.product_name,
    price: item.price_cent / 100,
    inStock: item.stock_count > 0,
  };
}

type ProductCardProps = {
  product: Product;
};

function ProductCard({ product }: ProductCardProps) {
  return (
    <article>
      <h2>{product.title}</h2>
      <p>价格：￥{product.price}</p>
      <p>{product.inStock ? "有货" : "缺货"}</p>
    </article>
  );
}

function ProductListPage() {
  const [products, setProducts] = useState<Product[]>([]);

  useEffect(() => {
    async function loadProducts() {
      const response = await fetch("/api/products");
      const data: ProductApiItem[] = await response.json();

      setProducts(data.map(mapProductFromApi));
    }

    loadProducts();
  }, []);

  return (
    <main>
      <h1>商品列表</h1>

      {products.map((product) => (
        <ProductCard key={product.id} product={product} />
      ))}
    </main>
  );
}

export default ProductListPage;
```

这样做的好处是：

```text
后端字段变化时，主要修改转换函数
组件使用更符合前端语义的字段
API 数据和 UI 数据边界更清楚
组件更容易复用
```

初学阶段不一定每个接口都要这样拆，但要先建立这个意识：

**后端返回什么，不一定就原样传给组件。**

接口数据可以先经过转换，再进入组件树。

### 不要盲目信任接口返回值

这是 React + TypeScript 学习中非常重要的一点。

TypeScript 类型不会自动验证接口返回值。

例如：

```tsx
type User = {
  id: number;
  name: string;
};

const response = await fetch("/api/user");
const data: User = await response.json();
```

这段代码告诉 TypeScript：`data` 是 `User`。

但如果后端实际返回：

```json
{
  "id": "1",
  "username": "张三"
}
```

TypeScript 在运行时不会自动报错。

后面你写：

```tsx
data.name
```

可能得到 `undefined`。

这说明 TypeScript 的类型不是运行时保险箱。

它更像开发阶段的约定和说明书。它能帮助你在前端代码内部保持一致，但不能保证外部世界一定守约。

在真实项目中，如果接口数据非常关键，可以做运行时校验。

初学阶段可以先用手动判断：

```tsx
type User = {
  id: number;
  name: string;
};

function isUser(value: unknown): value is User {
  if (typeof value !== "object" || value === null) {
    return false;
  }

  const user = value as Record<string, unknown>;

  return (
    typeof user.id === "number" &&
    typeof user.name === "string"
  );
}
```

使用：

```tsx
async function loadUser() {
  const response = await fetch("/api/user");
  const data: unknown = await response.json();

  if (!isUser(data)) {
    throw new Error("用户数据格式不正确");
  }

  setUser(data);
}
```

这里有几个新点。

首先：

```tsx
const data: unknown = await response.json();
```

`unknown` 表示：我们现在还不知道这个值是什么类型。

然后通过：

```tsx
isUser(data)
```

进行判断。

这个函数的返回类型是：

```tsx
value is User
```

意思是：如果函数返回 `true`，TypeScript 就可以把 `value` 当成 `User`。

这种函数叫类型守卫。

不过，手写类型守卫会比较繁琐。真实项目中，很多团队会使用专门的运行时校验库来处理接口数据。但在入门阶段，你至少要知道：

```text
TypeScript 类型不会自动检查接口真实返回值。
接口数据来自外部，越关键越应该谨慎处理。
```

如果是内部管理系统、接口稳定、团队协作紧密，可能先用类型约定就够了。
如果是复杂业务、支付、权限、金融、医疗等高风险数据，就应该考虑更严格的运行时校验。

### 一个完整示例：用户列表页面

最后我们写一个稍完整的示例，把本章内容串起来。

这个例子包含：

```text
API 原始类型
前端 UI 类型
数据转换函数
请求状态
错误处理
列表渲染
组件拆分
```

假设后端返回用户列表：

```json
[
  {
    "id": 1,
    "username": "zhangsan",
    "display_name": "张三",
    "role": "admin",
    "avatar_url": null
  },
  {
    "id": 2,
    "username": "lisi",
    "display_name": "李四",
    "role": "user",
    "avatar_url": "https://example.com/avatar.png"
  }
]
```

前端代码：

```tsx
import { useEffect, useState } from "react";

type UserRole = "user" | "admin";

type UserApiItem = {
  id: number;
  username: string;
  display_name: string;
  role: UserRole;
  avatar_url: string | null;
};

type User = {
  id: number;
  username: string;
  displayName: string;
  role: UserRole;
  avatarUrl?: string;
};

type RequestStatus = "idle" | "loading" | "success" | "error";

function mapUserFromApi(item: UserApiItem): User {
  return {
    id: item.id,
    username: item.username,
    displayName: item.display_name,
    role: item.role,
    avatarUrl: item.avatar_url ?? undefined,
  };
}

type UserCardProps = {
  user: User;
};

function UserCard({ user }: UserCardProps) {
  return (
    <article>
      {user.avatarUrl ? (
        <img src={user.avatarUrl} alt={user.displayName} />
      ) : (
        <div>{user.displayName.slice(0, 1)}</div>
      )}

      <h2>{user.displayName}</h2>
      <p>用户名：{user.username}</p>
      <p>角色：{user.role === "admin" ? "管理员" : "普通用户"}</p>
    </article>
  );
}

type UserListProps = {
  users: User[];
};

function UserList({ users }: UserListProps) {
  if (users.length === 0) {
    return <p>暂无用户</p>;
  }

  return (
    <section>
      {users.map((user) => (
        <UserCard key={user.id} user={user} />
      ))}
    </section>
  );
}

function UserListPage() {
  const [users, setUsers] = useState<User[]>([]);
  const [status, setStatus] = useState<RequestStatus>("idle");
  const [errorMessage, setErrorMessage] = useState("");

  useEffect(() => {
    async function loadUsers() {
      try {
        setStatus("loading");
        setErrorMessage("");

        const response = await fetch("/api/users");

        if (!response.ok) {
          throw new Error("用户列表加载失败");
        }

        const data: UserApiItem[] = await response.json();
        const users = data.map(mapUserFromApi);

        setUsers(users);
        setStatus("success");
      } catch (error) {
        setStatus("error");
        setErrorMessage(
          error instanceof Error ? error.message : "未知错误"
        );
      }
    }

    loadUsers();
  }, []);

  if (status === "loading") {
    return <p>用户加载中...</p>;
  }

  if (status === "error") {
    return <p>加载失败：{errorMessage}</p>;
  }

  return (
    <main>
      <h1>用户列表</h1>
      <UserList users={users} />
    </main>
  );
}

export default UserListPage;
```

这个例子里，`UserApiItem` 描述后端原始数据：

```tsx
type UserApiItem = {
  id: number;
  username: string;
  display_name: string;
  role: UserRole;
  avatar_url: string | null;
};
```

`User` 描述前端组件更愿意使用的数据结构：

```tsx
type User = {
  id: number;
  username: string;
  displayName: string;
  role: UserRole;
  avatarUrl?: string;
};
```

转换函数负责把 API 数据变成 UI 数据：

```tsx
function mapUserFromApi(item: UserApiItem): User {
  return {
    id: item.id,
    username: item.username,
    displayName: item.display_name,
    role: item.role,
    avatarUrl: item.avatar_url ?? undefined,
  };
}
```

请求状态用联合类型控制：

```tsx
type RequestStatus = "idle" | "loading" | "success" | "error";
```

列表数据用空数组作为初始值：

```tsx
const [users, setUsers] = useState<User[]>([]);
```

错误信息单独保存：

```tsx
const [errorMessage, setErrorMessage] = useState("");
```

组件之间通过 Props 传递已经转换好的 `User`：

```tsx
<UserCard key={user.id} user={user} />
```

这就是一个比较典型的 React + TypeScript 接口数据处理流程：

```text
请求接口
拿到 API 原始数据
转换成前端需要的数据结构
保存到 State
根据状态渲染 loading / error / success
把数据通过 Props 传给展示组件
```

到这里，我们已经把数据来源从“前端写死”扩展到了“后端接口”。这一步很重要，因为真实项目中的大多数复杂度，往往都来自外部数据、异步状态和数据结构变化。

下一章会继续进入真实项目生态：样式、第三方库与类型声明。前面我们主要关注 React 组件和数据本身，下一章会讨论当 React + TypeScript 遇到 CSS Modules、组件库、工具库、`@types/*` 和 `.d.ts` 文件时，初学者应该如何理解和处理。

## 第 10 章：样式、第三方库与类型声明

前面我们已经学习了组件、Props、State、事件、Hooks、Context，以及接口数据和异步请求。到这里，你已经能写出一个比较完整的 React + TypeScript 页面。

但真实项目不会只写 React 组件本身。你还会遇到很多周边内容：

```text
样式文件怎么和 TypeScript 配合？
CSS Modules 为什么能避免类名冲突？
使用第三方组件库时，Props 类型从哪里来？
安装工具库后提示找不到类型怎么办？
@types/react、@types/lodash 这些包是什么？
.d.ts 文件到底有什么用？
```

这些问题都属于 React + TypeScript 工程实践的一部分。

本章不会深入讲复杂工程化配置，而是帮助初学者建立基本判断：**当 React + TypeScript 遇到样式、组件库、工具库和类型声明时，应该如何理解和处理。**

### 普通 CSS 与 React 组件

最简单的样式方式，是直接引入普通 CSS 文件。

例如在 `src/App.css` 中写：

```css
.user-card {
  border: 1px solid #ddd;
  padding: 16px;
  border-radius: 8px;
}

.user-name {
  font-size: 20px;
  font-weight: bold;
}
```

然后在组件中引入：

```tsx
import "./App.css";

type UserCardProps = {
  name: string;
  role: "user" | "admin";
};

function UserCard({ name, role }: UserCardProps) {
  return (
    <article className="user-card">
      <h2 className="user-name">{name}</h2>
      <p>角色：{role === "admin" ? "管理员" : "普通用户"}</p>
    </article>
  );
}

export default UserCard;
```

这里 TypeScript 主要检查的是组件逻辑和 Props 类型：

```tsx
type UserCardProps = {
  name: string;
  role: "user" | "admin";
};
```

而 CSS 类名本身：

```tsx
className="user-card"
```

通常不会被 TypeScript 检查。

也就是说，如果 CSS 中写的是：

```css
.user-card {
  padding: 16px;
}
```

但组件里不小心写成：

```tsx
<article className="user-crad">
```

TypeScript 一般不会提示你拼写错误，因为普通字符串类名对它来说只是一个字符串。

普通 CSS 的优点是简单直接，适合入门和小项目。

但它也有一个明显问题：**类名是全局的。**

比如你在 `UserCard.css` 中写：

```css
.title {
  font-size: 20px;
}
```

又在 `ProductCard.css` 中写：

```css
.title {
  color: red;
}
```

这两个 `.title` 可能会互相影响。项目大了之后，类名冲突就会变得难以维护。

这时就可以考虑 CSS Modules。

### CSS Modules：让类名更局部

CSS Modules 是一种让 CSS 类名局部生效的方式。

在 Vite + React 项目中，通常可以直接使用 `.module.css` 文件。

例如创建：

```text
src/components/UserCard.module.css
```

写入：

```css
.card {
  border: 1px solid #ddd;
  padding: 16px;
  border-radius: 8px;
}

.name {
  font-size: 20px;
  font-weight: bold;
}
```

然后在组件中使用：

```tsx
import styles from "./UserCard.module.css";

type UserCardProps = {
  name: string;
  role: "user" | "admin";
};

function UserCard({ name, role }: UserCardProps) {
  return (
    <article className={styles.card}>
      <h2 className={styles.name}>{name}</h2>
      <p>角色：{role === "admin" ? "管理员" : "普通用户"}</p>
    </article>
  );
}

export default UserCard;
```

这里和普通 CSS 最大的区别是：

```tsx
className={styles.card}
```

而不是：

```tsx
className="card"
```

`styles` 是从 CSS Module 文件中导入的对象。

你可以把它粗略理解为：

```ts
const styles = {
  card: "UserCard_card_x7a2k",
  name: "UserCard_name_p9q1m",
};
```

真实生成的类名会经过工具处理，通常会带上文件名和哈希，从而避免和其他组件的类名冲突。

这样，即使另一个组件也有 `.card`，它们最终生成的类名也不一样。

CSS Modules 的好处是：

```text
样式更局部，不容易污染其他组件
类名跟组件文件关系更清楚
适合中小型 React 项目
不需要引入额外 CSS-in-JS 库
```

不过初学者可能会遇到一个问题：TypeScript 有时不认识 `.module.css` 文件。

比如：

```tsx
import styles from "./UserCard.module.css";
```

如果项目提示类似：

```text
Cannot find module './UserCard.module.css'
```

这说明 TypeScript 不知道这种文件应该如何作为模块导入。

在 Vite 模板中，通常已经有相关声明文件，比如：

```text
src/vite-env.d.ts
```

里面可能包含：

```ts
/// <reference types="vite/client" />
```

这个声明会让 TypeScript 理解 Vite 支持的一些资源导入方式，包括 CSS Modules。

如果你不是使用 Vite，可能需要自己添加声明文件。比如创建：

```text
src/global.d.ts
```

写入：

```ts
declare module "*.module.css" {
  const classes: { readonly [key: string]: string };
  export default classes;
}
```

这段声明的意思是：

```text
凡是以 .module.css 结尾的文件
都可以被当成一个模块导入
默认导出是一个对象
对象的 key 是类名
对象的 value 是最终生成的字符串类名
```

初学阶段不需要深入掌握声明文件语法，但要知道：**当 TypeScript 不认识某类非 TS 文件时，通常需要类型声明来告诉它这个文件如何被导入。**

### 使用组件库时如何理解 Props 类型

真实项目中，我们经常会使用第三方组件库，比如按钮、弹窗、表格、表单、日期选择器等。

假设有一个组件库提供了 `Button` 组件，使用方式可能类似：

```tsx
import { Button } from "some-ui-library";

function App() {
  return (
    <Button type="primary" disabled>
      保存
    </Button>
  );
}
```

这时 TypeScript 会根据组件库提供的类型，检查你传入的 Props 是否正确。

比如组件库可能规定 `type` 只能是：

```ts
"primary" | "default" | "danger"
```

那么这样写是正确的：

```tsx
<Button type="primary">保存</Button>
<Button type="danger">删除</Button>
```

但这样写可能会报错：

```tsx
<Button type="blue">保存</Button>
```

因为 `"blue"` 不是合法的按钮类型。

这和我们自己写组件时的联合类型是同一个道理。

前面我们自己写过：

```tsx
type ButtonProps = {
  text: string;
  variant: "primary" | "secondary" | "danger";
};

function Button({ text, variant }: ButtonProps) {
  return <button>{text}</button>;
}
```

第三方组件库本质上也是提前定义好了 Props 类型，只是这些类型由库作者提供。

使用组件库时，初学者要学会依赖编辑器提示。

例如输入：

```tsx
<Button
```

编辑器通常会提示这个组件支持哪些 Props。

当你写：

```tsx
<Button type="
```

编辑器可能会提示可选值：

```text
primary
default
danger
```

这就是 TypeScript 在真实开发中的重要价值：**它不只是报错，也是在给你文档提示。**

如果组件库类型写得好，你甚至可以少查很多文档。

当然，文档仍然重要。TypeScript 能告诉你某个 Props 的类型，但不一定能完整解释它的业务含义、视觉效果或使用场景。

所以使用第三方组件库时，可以结合两种方式：

```text
看组件库文档：理解组件能做什么
看 TypeScript 提示：确认 Props 怎么写
```

### 第三方库没有类型怎么办

除了组件库，我们还会使用很多工具库，比如日期处理、数据处理、图表、富文本、地图等。

有些库本身就是用 TypeScript 写的，或者自带类型声明。安装后可以直接使用。

例如：

```bash
npm install axios
```

在代码中：

```tsx
import axios from "axios";

type User = {
  id: number;
  name: string;
};

async function loadUser() {
  const response = await axios.get<User>("/api/user");
  return response.data;
}
```

这里的：

```tsx
axios.get<User>("/api/user")
```

表示我们期望响应数据是 `User` 类型。

但是有些老的 JavaScript 库没有自带类型。使用时可能会遇到：

```text
Could not find a declaration file for module 'xxx'
```

意思是：TypeScript 找不到这个库的类型声明。

这时一般有几种处理方式。

**第一种：安装对应的 `@types` 包**

很多流行 JavaScript 库的类型声明会由社区维护在 `@types/*` 包里。

例如某些库可能需要：

```bash
npm install -D @types/lodash
```

其中 `-D` 表示安装到开发依赖，因为类型声明只在开发和构建时使用，运行时不需要。

安装后，TypeScript 就能理解这个库的类型。

**第二种：检查库是否已经自带类型**

有些库已经内置 TypeScript 类型，不需要安装 `@types/*`。

如果你额外安装了不需要的 `@types` 包，有时反而可能造成类型冲突。

一个简单判断是：如果安装库后 TypeScript 没有报找不到类型，通常就不需要额外安装 `@types`。

**第三种：临时写一个模块声明**

如果库没有类型，也没有对应的 `@types` 包，可以先自己写一个简单声明。

例如创建：

```text
src/global.d.ts
```

写入：

```ts
declare module "some-legacy-library";
```

这表示告诉 TypeScript：

```text
存在一个叫 some-legacy-library 的模块
先允许我导入它
里面的内容暂时按 any 处理
```

然后你就可以写：

```tsx
import legacyTool from "some-legacy-library";
```

这种方式可以解决“项目无法编译”的问题，但它比较粗糙，因为库里的内容会变成 `any`，TypeScript 无法提供准确检查。

稍微好一点，可以写出部分类型：

```ts
declare module "some-legacy-library" {
  export function format(value: string): string;
}
```

这样使用时：

```tsx
import { format } from "some-legacy-library";

const result = format("hello");
```

TypeScript 就知道 `format` 接收字符串，返回字符串。

初学阶段不需要一开始就写复杂声明文件。你只需要知道处理顺序：

```text
先看库是否自带类型
没有的话，看是否有 @types/xxx
还没有的话，再考虑自己写简单声明
```

### `@types/*` 是什么

在很多 TypeScript 项目里，你会看到依赖中有类似这样的包：

```json
{
  "devDependencies": {
    "@types/react": "...",
    "@types/react-dom": "...",
    "@types/node": "..."
  }
}
```

这些 `@types/*` 包是类型声明包。

它们通常不包含真正运行时代码，而是告诉 TypeScript：

```text
某个 JavaScript 库有哪些函数
组件支持哪些 Props
函数参数是什么类型
返回值是什么类型
全局对象有哪些属性
```

比如 React 本身的类型会让 TypeScript 知道：

```tsx
import type { ReactNode } from "react";
```

`ReactNode` 是什么。

也会让 TypeScript 知道 JSX 中的事件类型：

```tsx
import type { ChangeEvent, MouseEvent } from "react";
```

`ChangeEvent<HTMLInputElement>`、`MouseEvent<HTMLButtonElement>` 这些类型都来自 React 的类型声明。

再比如 Node.js 类型可以让 TypeScript 认识：

```ts
process.env.NODE_ENV
```

如果没有对应类型，TypeScript 可能会提示找不到 `process`。

`@types/*` 通常安装到开发依赖：

```bash
npm install -D @types/node
```

因为类型声明只影响开发阶段和类型检查，不会被打包到浏览器运行时代码中。

不过也要注意：并不是所有库都需要 `@types/*`。

现在很多库已经自带类型，比如：

```text
库源码本身用 TypeScript 写
或者 package.json 中声明了 types 字段
```

这种情况下通常不需要安装额外的 `@types` 包。

可以先记住一句话：

```text
@types/* 是给 TypeScript 看懂 JavaScript 库用的类型说明书。
```

### `.d.ts` 文件的基础认识

`.d.ts` 文件是 TypeScript 的类型声明文件。

它只描述类型，不写具体实现。

例如：

```ts
declare module "*.svg" {
  const src: string;
  export default src;
}
```

这段代码没有真正处理 SVG 文件，它只是告诉 TypeScript：

```text
当你导入 .svg 文件时
默认导出的内容是一个字符串
```

这样你就可以在组件中写：

```tsx
import logoUrl from "./logo.svg";

function Logo() {
  return <img src={logoUrl} alt="Logo" />;
}
```

如果没有声明，TypeScript 可能不知道 `.svg` 文件能不能被导入。

再看 CSS Modules 的声明：

```ts
declare module "*.module.css" {
  const classes: { readonly [key: string]: string };
  export default classes;
}
```

它告诉 TypeScript：

```text
.module.css 文件默认导出一个对象
对象里的每个属性都是字符串
```

所以这段代码才可以被理解：

```tsx
import styles from "./UserCard.module.css";

function UserCard() {
  return <div className={styles.card}>用户卡片</div>;
}
```

`.d.ts` 文件常见用途包括：

```text
声明 CSS Modules
声明图片、SVG 等静态资源
给没有类型的第三方库补充类型
声明全局变量
扩展已有库的类型
```

初学阶段最常见的就是前两类：CSS 和静态资源。

比如图片文件声明：

```ts
declare module "*.png" {
  const src: string;
  export default src;
}

declare module "*.jpg" {
  const src: string;
  export default src;
}

declare module "*.svg" {
  const src: string;
  export default src;
}
```

有些构建工具已经帮你处理好了这些声明。比如 Vite 项目中，`vite/client` 已经包含了很多资源类型声明，所以你可能很少需要自己写。

但是当你看到 `.d.ts` 文件时，不要害怕。它的作用可以简单理解为：

```text
告诉 TypeScript：某些东西虽然不是普通 ts/tsx 代码，但它们可以如何被使用。
```

### 不要急着自己写复杂声明文件

`.d.ts` 文件很有用，但初学者不应该一开始就沉迷于写复杂声明文件。

很多时候，类型问题有更简单的解决路径。

比如你使用某个库时报错：

```text
Could not find a declaration file for module 'xxx'
```

不要立刻自己写一大堆声明。可以按顺序排查：

```text
1. 这个库是否自带类型？
2. 是否需要升级到新版？
3. 是否有 @types/xxx？
4. 是否只是导入方式写错了？
5. 是否可以换一个 TypeScript 支持更好的库？
6. 最后再考虑自己写声明
```

如果只是临时使用一个没有类型的小库，可以先写最小声明：

```ts
declare module "some-legacy-library";
```

这能让项目继续运行，但会牺牲类型安全。

如果这个库在项目中很重要，就应该逐步补充更准确的类型。

例如一开始：

```ts
declare module "price-utils";
```

后面可以改成：

```ts
declare module "price-utils" {
  export function formatPrice(value: number): string;
  export function parsePrice(value: string): number;
}
```

这样使用时就有类型检查：

```tsx
import { formatPrice } from "price-utils";

formatPrice(99);
formatPrice("99");
```

第二行会报错，因为 `formatPrice` 需要数字。

写声明文件时要避免一个误区：为了快速消除报错，把所有东西都写成 `any`。

例如：

```ts
declare module "price-utils" {
  const anything: any;
  export default anything;
}
```

这虽然能消除报错，但 TypeScript 几乎帮不上忙了。

`any` 的问题在前面也提到过：它会绕过类型检查。你可以把它理解为告诉 TypeScript：

```text
这里不用检查了，我自己负责。
```

少量临时使用可以接受，但不应该成为常态。

### 样式方案与类型的关系

React 项目中的样式方案很多，常见有：

```text
普通 CSS
CSS Modules
Sass / Less
Tailwind CSS
CSS-in-JS
组件库自带样式系统
```

不同方案和 TypeScript 的关系不完全一样。

普通 CSS：

```tsx
import "./style.css";
```

TypeScript 通常只需要知道这个文件可以被导入，但不会检查类名是否存在。

CSS Modules：

```tsx
import styles from "./Button.module.css";

<button className={styles.primary}>保存</button>
```

TypeScript 可以知道 `styles` 是一个对象，但默认情况下不一定能精确知道它有哪些类名。

如果要做到非常精确，需要额外工具生成类型文件，比如根据 CSS Module 自动生成 `.d.ts`。这属于进阶工程化内容，初学阶段可以先不深入。

Tailwind CSS：

```tsx
<button className="px-4 py-2 rounded">
  保存
</button>
```

它主要通过字符串类名控制样式。TypeScript 本身通常不检查这些类名是否正确，但编辑器插件可以提供提示。

CSS-in-JS 或组件库样式系统可能会提供更强类型支持。

例如某些组件库允许：

```tsx
<Button color="primary" size="large">
  保存
</Button>
```

其中 `color`、`size` 的可选值由组件库类型控制。

这和我们自己写联合类型类似：

```tsx
type ButtonProps = {
  color: "primary" | "danger";
  size: "small" | "medium" | "large";
};
```

所以，样式和 TypeScript 的关系可以这样理解：

```text
如果样式写在字符串里，TypeScript 通常检查有限。
如果样式通过 Props 表达，TypeScript 更容易检查。
如果样式文件作为模块导入，可能需要声明文件配合。
```

初学阶段不用追求“样式也完全类型安全”。更重要的是：

```text
组件 Props 类型清楚
状态和接口数据类型清楚
样式命名有规律
项目结构容易维护
```

### 一个完整示例：带 CSS Modules 的按钮组件

下面我们写一个带样式和类型的按钮组件。

文件结构：

```text
src
└── components
    ├── AppButton.tsx
    └── AppButton.module.css
```

先写 CSS Module。

`AppButton.module.css`：

```css
.button {
  border: none;
  border-radius: 6px;
  padding: 8px 16px;
  cursor: pointer;
}

.primary {
  background-color: #2563eb;
  color: white;
}

.secondary {
  background-color: #e5e7eb;
  color: #111827;
}

.danger {
  background-color: #dc2626;
  color: white;
}

.small {
  font-size: 12px;
}

.medium {
  font-size: 14px;
}

.large {
  font-size: 16px;
}

.disabled {
  cursor: not-allowed;
  opacity: 0.6;
}
```

再写组件。

`AppButton.tsx`：

```tsx
import type { ReactNode } from "react";
import styles from "./AppButton.module.css";

type ButtonVariant = "primary" | "secondary" | "danger";
type ButtonSize = "small" | "medium" | "large";

type AppButtonProps = {
  children: ReactNode;
  variant?: ButtonVariant;
  size?: ButtonSize;
  disabled?: boolean;
  onClick?: () => void;
};

function AppButton({
  children,
  variant = "primary",
  size = "medium",
  disabled = false,
  onClick,
}: AppButtonProps) {
  const className = [
    styles.button,
    styles[variant],
    styles[size],
    disabled ? styles.disabled : "",
  ]
    .filter(Boolean)
    .join(" ");

  return (
    <button
      className={className}
      disabled={disabled}
      onClick={onClick}
    >
      {children}
    </button>
  );
}

export default AppButton;
```

使用：

```tsx
import AppButton from "./components/AppButton";

function App() {
  return (
    <main>
      <AppButton onClick={() => alert("保存成功")}>
        保存
      </AppButton>

      <AppButton variant="secondary" size="large">
        取消
      </AppButton>

      <AppButton variant="danger" disabled>
        删除
      </AppButton>
    </main>
  );
}

export default App;
```

这里有几个值得注意的类型设计。

按钮外观类型：

```tsx
type ButtonVariant = "primary" | "secondary" | "danger";
```

按钮尺寸类型：

```tsx
type ButtonSize = "small" | "medium" | "large";
```

Props 中把它们设置成可选：

```tsx
variant?: ButtonVariant;
size?: ButtonSize;
```

组件参数中提供默认值：

```tsx
variant = "primary",
size = "medium",
disabled = false,
```

这样使用组件时，下面都是合法的：

```tsx
<AppButton>保存</AppButton>
<AppButton variant="secondary">取消</AppButton>
<AppButton variant="danger" size="large">删除</AppButton>
```

如果写错：

```tsx
<AppButton variant="blue">保存</AppButton>
```

TypeScript 会提示 `"blue"` 不是合法的 `ButtonVariant`。

这里的样式组合：

```tsx
const className = [
  styles.button,
  styles[variant],
  styles[size],
  disabled ? styles.disabled : "",
]
  .filter(Boolean)
  .join(" ");
```

意思是把多个 CSS 类名组合成一个字符串。

例如：

```text
button primary medium
```

在 CSS Modules 中，真实类名会被转换，但我们通过 `styles.xxx` 使用即可。

这个例子体现了一个很实用的思路：

```text
样式类名负责视觉效果
联合类型负责限制可选样式方案
Props 默认值负责简化组件使用
```

这比让调用者直接传任意 className 更可控。

当然，真实项目中也常常会允许传入额外 `className`，比如：

```tsx
type AppButtonProps = {
  className?: string;
};
```

但入门阶段可以先从受控的 `variant` 和 `size` 开始，这样更容易理解类型的价值。

### 一个完整示例：使用第三方工具函数的类型思路

假设我们有一个价格格式化工具函数。

如果这个工具函数是自己写的，可以直接用 TypeScript 定义类型：

```ts
export function formatPrice(value: number): string {
  return `￥${value.toFixed(2)}`;
}
```

在组件中使用：

```tsx
import { formatPrice } from "../utils/formatPrice";

type Product = {
  id: number;
  title: string;
  price: number;
};

type ProductCardProps = {
  product: Product;
};

function ProductCard({ product }: ProductCardProps) {
  return (
    <article>
      <h2>{product.title}</h2>
      <p>价格：{formatPrice(product.price)}</p>
    </article>
  );
}

export default ProductCard;
```

这里 TypeScript 知道：

```text
formatPrice 需要 number
formatPrice 返回 string
product.price 是 number
```

所以这段代码很自然。

如果你不小心写成：

```tsx
formatPrice(product.title)
```

TypeScript 会提示错误，因为 `product.title` 是字符串。

这和使用第三方工具库是类似的。只要库有良好的类型声明，TypeScript 就能帮你检查函数参数和返回值。

如果某个工具库没有类型，使用体验就会变差：

```tsx
const result = legacyFormat(product.price);
```

TypeScript 可能不知道：

```text
legacyFormat 需要什么参数
返回什么结果
会不会返回 null
会不会抛错
```

这就是类型声明的价值。

对于真实项目来说，选择第三方库时可以额外关注：

```text
是否支持 TypeScript
是否自带类型声明
文档中是否有 TypeScript 示例
类型是否维护良好
```

这不是唯一标准，但会明显影响开发体验。

### 本章小结与下一章衔接

这一章我们从 React 组件本身走向了项目生态，学习了样式、第三方库和类型声明的基础知识。

你现在可以先建立几个判断：

```text
普通 CSS 简单直接，但类名通常不受 TypeScript 检查。
CSS Modules 可以让样式局部化，减少类名冲突。
组件库的 Props 类型本质上和我们自己写的 Props 类型类似。
@types/* 是给 JavaScript 库补充 TypeScript 类型的说明书。
.d.ts 文件用来告诉 TypeScript 某些模块、资源或全局对象的类型。
遇到缺少类型的库，先找自带类型或 @types 包，再考虑自己写声明。
```

对于初学者来说，这一章最重要的不是马上掌握所有配置，而是知道不同问题属于哪一类。

比如：

```text
className 拼错了但 TS 没报错：普通 CSS 类名通常不受 TS 检查。
导入 .module.css 报错：可能缺少 CSS Module 类型声明。
使用库时报找不到声明文件：可能需要 @types 包或自定义 .d.ts。
组件库某个 Props 传值报错：通常是传入值不符合库定义的联合类型。
```

下一章会集中处理学习 React + TypeScript 过程中最容易让人挫败的一部分：**常见误区、报错与调试思路**。我们会专门讨论为什么不要一看到红线就加 `any`，`unknown` 和 `any` 有什么区别，类型断言什么时候可以用，以及如何从 TypeScript 错误信息中找到真正的问题。

## 第 11 章：常见误区、报错与调试思路

前面我们已经学习了 React + TypeScript 的主要使用场景：Props、State、事件、表单、列表、Hooks、Context、接口数据、第三方库和类型声明。

到这里，很多初学者会发现一个现实问题：**TypeScript 的红线变多了。**

有时报错很清楚，有时报错看起来很长；有时报错确实指出了问题，有时你只是想让代码先跑起来，于是忍不住写：

```tsx
as any
```

或者：

```tsx
// @ts-ignore
```

这一章不继续堆新知识，而是专门整理常见误区和调试思路。目标是让你逐渐形成判断能力：看到 TypeScript 报错时，不是马上想办法“消除红线”，而是先理解它在提醒什么。

### TypeScript 报错通常在提醒什么

TypeScript 报错并不总是在说“你这段代码一定会崩”。很多时候，它是在说：

```text
按照当前类型信息，我不能确认这段代码是安全的。
```

这句话很重要。

比如：

```tsx
type User = {
  id: number;
  name: string;
};

function UserProfile({ user }: { user: User | null }) {
  return <p>{user.name}</p>;
}
```

这里会报错，因为 `user` 可能是 `null`。

TypeScript 的意思不是“这段代码现在一定会出错”，而是：

```text
user 的类型是 User | null
你还没有处理 null 的情况
所以我不能让你直接访问 user.name
```

正确写法是先判断：

```tsx
type User = {
  id: number;
  name: string;
};

function UserProfile({ user }: { user: User | null }) {
  if (!user) {
    return <p>暂无用户信息</p>;
  }

  return <p>{user.name}</p>;
}
```

经过：

```tsx
if (!user) {
  return <p>暂无用户信息</p>;
}
```

之后，TypeScript 就知道下面的 `user` 不再是 `null`，而是 `User`。

这就是前面讲过的类型收窄。

再看一个 Props 的例子：

```tsx
type ButtonProps = {
  variant: "primary" | "secondary" | "danger";
};

function Button({ variant }: ButtonProps) {
  return <button>{variant}</button>;
}

<Button variant="blue" />;
```

这里报错是因为 `"blue"` 不属于允许范围。

TypeScript 实际上是在提醒你：

```text
Button 组件只支持 primary、secondary、danger
你传入了一个组件不认识的值
```

所以，不要把 TypeScript 报错简单理解成“麻烦”。它通常是在帮助你发现这些问题：

```text
值可能为空
属性不存在
传入类型不匹配
函数参数不符合要求
组件缺少必填 Props
状态值不在允许范围内
第三方库使用方式不符合定义
```

调试 TypeScript 报错时，可以先问自己三个问题：

```text
这个值可能是什么类型？
我现在对它做了什么操作？
TypeScript 为什么不能确认这个操作安全？
```

这个思路比直接搜索错误信息更重要。

### `any` 为什么容易让类型系统失效

`any` 是 TypeScript 中最危险也最容易被滥用的类型。

它的意思大致是：

```text
这个值可以是任何类型。
对它做任何操作，TypeScript 都先不管。
```

例如：

```tsx
let value: any = "hello";

value.toFixed(2);
value.user.profile.name;
value();
```

这些写法 TypeScript 可能都不会报错。

但运行时会不会出错？完全有可能。

比如：

```tsx
let value: any = "hello";

value.toFixed(2);
```

字符串没有 `toFixed` 方法，运行时会报错。

如果换成更准确的类型：

```tsx
let value: string = "hello";

value.toFixed(2);
```

TypeScript 会提前提醒你：`string` 上不存在 `toFixed`。

这就是 `any` 的问题：**它会让 TypeScript 放弃检查。**

在 React 中，`any` 常见于 Props：

```tsx
function UserCard(props: any) {
  return (
    <div>
      <h2>{props.name}</h2>
      <p>{props.age}</p>
    </div>
  );
}
```

看起来省事，但问题是使用组件时，TypeScript 几乎帮不上忙：

```tsx
<UserCard username="张三" age="18" />
```

这里写了 `username`，但组件里用的是 `props.name`。`age` 传成了字符串，但组件可能希望它是数字。因为 `props` 是 `any`，TypeScript 很难提前发现这些问题。

更好的写法是：

```tsx
type UserCardProps = {
  name: string;
  age: number;
};

function UserCard({ name, age }: UserCardProps) {
  return (
    <div>
      <h2>{name}</h2>
      <p>{age}</p>
    </div>
  );
}
```

现在如果写错：

```tsx
<UserCard username="张三" age="18" />
```

TypeScript 会提醒：

```text
没有 username 这个 Props
缺少 name
age 应该是 number，不是 string
```

`any` 不是绝对不能用，但应该非常克制。

有些场景可以临时使用 `any`，比如：

```text
迁移老 JavaScript 项目
第三方库完全没有类型
短期内需要先让项目编译通过
某段历史代码类型太复杂，需要逐步改造
```

但即使使用，也最好让范围尽量小。

不推荐：

```tsx
function handleData(data: any) {
  // 整个函数内部都失去类型保护
}
```

稍微好一点：

```tsx
function handleData(data: unknown) {
  // 先判断，再使用
}
```

下一节会讲 `unknown`。

可以先记住一句话：

```text
any 是关闭检查，unknown 是要求你先检查。
```

### `unknown`、`any` 和类型断言的区别

`unknown` 也表示“未知类型”，但它比 `any` 安全。

对比一下。

使用 `any`：

```tsx
let value: any = "hello";

value.toFixed(2);
```

TypeScript 不拦你，但运行时可能出错。

使用 `unknown`：

```tsx
let value: unknown = "hello";

value.toFixed(2);
```

这会报错。

因为 TypeScript 会说：

```text
value 是 unknown
你还没有证明它是 number
所以不能调用 toFixed
```

正确写法是先判断：

```tsx
let value: unknown = "hello";

if (typeof value === "number") {
  value.toFixed(2);
}
```

经过：

```tsx
typeof value === "number"
```

之后，TypeScript 知道 `value` 在这个代码块里是 `number`，所以可以调用 `toFixed`。

这就是 `unknown` 的价值：它承认“我现在不知道类型”，但要求你在使用前先检查。

接口数据中也可以用 `unknown`。

例如：

```tsx
const response = await fetch("/api/user");
const data: unknown = await response.json();
```

这表示：接口返回了某个值，但我们暂时不盲目相信它是什么结构。

然后可以写类型守卫：

```tsx
type User = {
  id: number;
  name: string;
};

function isUser(value: unknown): value is User {
  if (typeof value !== "object" || value === null) {
    return false;
  }

  const user = value as Record<string, unknown>;

  return (
    typeof user.id === "number" &&
    typeof user.name === "string"
  );
}
```

使用：

```tsx
const response = await fetch("/api/user");
const data: unknown = await response.json();

if (!isUser(data)) {
  throw new Error("用户数据格式不正确");
}

setUser(data);
```

这里 `isUser(data)` 返回 `true` 后，TypeScript 就知道 `data` 是 `User`。

再说类型断言。

类型断言的写法是：

```tsx
value as SomeType
```

它的意思是告诉 TypeScript：

```text
请把这个值当成 SomeType 看待。
```

例如：

```tsx
const input = document.getElementById("username") as HTMLInputElement;

input.value = "张三";
```

这里我们告诉 TypeScript：这个元素是一个输入框。

类型断言有时很有用，但它不会改变运行时数据。

比如：

```tsx
const value = "123" as unknown as number;
```

这不会把字符串 `"123"` 变成数字 `123`。运行时它仍然是字符串。

如果你要转换数据，应该写真正的转换逻辑：

```tsx
const value = Number("123");
```

在 React 表单里，这个误区非常常见。

错误写法：

```tsx
const [age, setAge] = useState(0);

<input
  value={age}
  onChange={(event) =>
    setAge(event.target.value as unknown as number)
  }
/>;
```

这只是骗过 TypeScript，但 `event.target.value` 运行时仍然是字符串。

正确写法：

```tsx
const [age, setAge] = useState(0);

<input
  type="number"
  value={age}
  onChange={(event) =>
    setAge(Number(event.target.value))
  }
/>;
```

所以三者可以这样区分：

| 写法                   | 含义                   | 是否安全             |
| ---------------------- | ---------------------- | -------------------- |
| `any`                  | 不检查，随便用         | 最不安全             |
| `unknown`              | 不知道类型，先检查再用 | 更安全               |
| `as SomeType`          | 告诉 TS 把它当成某类型 | 取决于你是否真的确定 |
| `Number(value)` 等转换 | 运行时真的转换数据     | 真正改变数据         |

初学阶段可以遵循这个顺序：

```text
能写明确类型，就写明确类型。
不确定外部数据，用 unknown。
经过判断后再使用。
只有在你非常确定 TS 不知道但你知道时，才使用类型断言。
尽量少用 any。
```

### 常见报错：属性不存在

这是 React + TypeScript 中最常见的错误之一。

例如：

```tsx
type User = {
  id: number;
  name: string;
};

function UserCard({ user }: { user: User }) {
  return <p>{user.username}</p>;
}
```

TypeScript 会提示类似：

```text
Property 'username' does not exist on type 'User'.
```

意思是：`User` 类型里没有 `username` 这个属性。

这时不要急着写：

```tsx
user.username as any
```

而应该先确认：到底是类型写错了，还是代码字段写错了？

可能情况一：组件写错字段。

如果类型是对的：

```tsx
type User = {
  id: number;
  name: string;
};
```

那组件应该改成：

```tsx
return <p>{user.name}</p>;
```

可能情况二：类型漏了字段。

如果真实数据确实有 `username`：

```json
{
  "id": 1,
  "name": "张三",
  "username": "zhangsan"
}
```

那应该修改类型：

```tsx
type User = {
  id: number;
  name: string;
  username: string;
};
```

可能情况三：API 类型和 UI 类型混在一起了。

后端返回：

```json
{
  "id": 1,
  "username": "zhangsan",
  "display_name": "张三"
}
```

API 类型可以写：

```tsx
type UserApiItem = {
  id: number;
  username: string;
  display_name: string;
};
```

前端 UI 类型可以写：

```tsx
type User = {
  id: number;
  username: string;
  displayName: string;
};
```

然后转换：

```tsx
function mapUserFromApi(item: UserApiItem): User {
  return {
    id: item.id,
    username: item.username,
    displayName: item.display_name,
  };
}
```

组件里使用：

```tsx
function UserCard({ user }: { user: User }) {
  return <p>{user.displayName}</p>;
}
```

所以看到“属性不存在”时，可以按这个顺序排查：

```text
1. 字段名是不是拼错了？
2. 类型定义是不是漏字段了？
3. 后端字段和前端字段是不是应该做转换？
4. 当前变量是不是你以为的那个类型？
```

很多错误不是 TypeScript 难，而是数据结构没有理清楚。

### 常见报错：可能为 `null` 或 `undefined`

另一个高频错误是：

```text
Object is possibly 'null'.
Object is possibly 'undefined'.
```

例如：

```tsx
type User = {
  id: number;
  name: string;
};

function UserProfile({ user }: { user?: User }) {
  return <p>{user.name}</p>;
}
```

这里 `user?: User` 表示 `user` 可以不传，也就是可能为 `undefined`。

所以不能直接写：

```tsx
user.name
```

常见处理方式有几种。

第一种，提前返回：

```tsx
function UserProfile({ user }: { user?: User }) {
  if (!user) {
    return <p>暂无用户信息</p>;
  }

  return <p>{user.name}</p>;
}
```

这种方式最清晰，适合整个组件都依赖这个数据的情况。

第二种，条件渲染：

```tsx
function UserProfile({ user }: { user?: User }) {
  return (
    <div>
      {user ? <p>{user.name}</p> : <p>暂无用户信息</p>}
    </div>
  );
}
```

第三种，可选链：

```tsx
function UserProfile({ user }: { user?: User }) {
  return <p>{user?.name ?? "暂无用户信息"}</p>;
}
```

这里：

```tsx
user?.name
```

表示如果 `user` 存在，就读取 `name`；如果不存在，就得到 `undefined`。

```tsx
?? "暂无用户信息"
```

表示如果前面是 `null` 或 `undefined`，就使用默认文本。

第四种，提供默认值。

比如可选数组：

```tsx
type UserListProps = {
  users?: User[];
};

function UserList({ users = [] }: UserListProps) {
  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

这里 `users` 虽然是可选 Props，但在参数解构时给了默认值：

```tsx
{ users = [] }
```

所以组件内部可以直接 `users.map(...)`。

不推荐的方式是随便使用非空断言：

```tsx
return <p>{user!.name}</p>;
```

`!` 的意思是告诉 TypeScript：

```text
我保证 user 一定不是 null 或 undefined。
```

如果你保证错了，运行时仍然会崩。

非空断言不是不能用。比如 Vite 项目入口中常见：

```tsx
createRoot(document.getElementById("root")!).render(<App />);
```

这里通常可以接受，因为 `index.html` 中确实有：

```html
<div id="root"></div>
```

但在业务数据里，不要轻易写：

```tsx
user!.name
product!.title
order!.id
```

更好的方式是通过判断、默认值或条件渲染处理空值。

### 常见报错：类型不匹配

类型不匹配通常表现为：

```text
Type 'string' is not assignable to type 'number'.
Type '"done"' is not assignable to type 'RequestStatus'.
Argument of type 'X' is not assignable to parameter of type 'Y'.
```

这类错误看起来很多，本质都类似：**你给了一个类型，但代码需要另一个类型。**

例如：

```tsx
type ProductCardProps = {
  title: string;
  price: number;
};

function ProductCard({ title, price }: ProductCardProps) {
  return (
    <article>
      <h2>{title}</h2>
      <p>价格：￥{price}</p>
    </article>
  );
}

<ProductCard title="机械键盘" price="299" />;
```

这里 `price` 需要 `number`，但传入了字符串。

正确写法：

```tsx
<ProductCard title="机械键盘" price={299} />;
```

在 JSX 中，这个问题非常常见：

```tsx
age="18"        // string
age={18}        // number

disabled="true" // string
disabled={true} // boolean
```

再看联合类型：

```tsx
type RequestStatus = "idle" | "loading" | "success" | "error";

const [status, setStatus] = useState<RequestStatus>("idle");

setStatus("done");
```

这里 `"done"` 不在允许范围内。

解决方式不是把类型改成 `string`：

```tsx
type RequestStatus = string;
```

这样虽然消除了报错，但也失去了约束。

更好的方式是确认业务状态是否应该新增。

如果确实有 `done` 状态，就扩展联合类型：

```tsx
type RequestStatus =
  | "idle"
  | "loading"
  | "success"
  | "error"
  | "done";
```

如果业务上没有 `done`，那就应该改调用代码：

```tsx
setStatus("success");
```

类型不匹配时，可以按这个顺序排查：

```text
1. 当前值实际是什么类型？
2. 目标位置需要什么类型？
3. 是值写错了，还是类型定义不完整？
4. 是否需要数据转换，而不是类型断言？
```

例如表单数字输入：

```tsx
const [age, setAge] = useState(0);

<input
  type="number"
  value={age}
  onChange={(event) => setAge(event.target.value)}
/>;
```

报错是因为：

```text
setAge 需要 number
event.target.value 是 string
```

正确处理是转换：

```tsx
onChange={(event) => setAge(Number(event.target.value))}
```

而不是断言：

```tsx
onChange={(event) =>
  setAge(event.target.value as unknown as number)
}
```

因为断言不会改变真实值。

### 常见报错：函数参数不匹配

函数 Props 是 React 中很常见的模式，也容易出现类型不匹配。

例如：

```tsx
type TodoItemProps = {
  id: number;
  content: string;
  onDelete: (id: number) => void;
};

function TodoItem({ id, content, onDelete }: TodoItemProps) {
  return (
    <li>
      {content}
      <button onClick={onDelete}>删除</button>
    </li>
  );
}
```

这段代码会有问题。

`onClick` 期望的是一个点击事件处理函数，它会接收鼠标事件对象。而 `onDelete` 期望接收的是 `id: number`。

也就是说，React 点击按钮时会调用：

```tsx
onDelete(event)
```

但你的 `onDelete` 需要的是：

```tsx
onDelete(id)
```

正确写法是包一层函数：

```tsx
function TodoItem({ id, content, onDelete }: TodoItemProps) {
  return (
    <li>
      {content}
      <button onClick={() => onDelete(id)}>删除</button>
    </li>
  );
}
```

这个问题非常常见。

再看父组件：

```tsx
function TodoApp() {
  function deleteTodo(id: number) {
    console.log("删除：", id);
  }

  return (
    <TodoItem
      id={1}
      content="学习 TypeScript"
      onDelete={deleteTodo}
    />
  );
}
```

这里 `deleteTodo` 的类型是：

```tsx
(id: number) => void
```

正好符合：

```tsx
onDelete: (id: number) => void;
```

但按钮点击事件不能直接传 `onDelete`，因为点击事件传入的是事件对象，不是你的业务 id。

类似问题也会出现在输入框：

```tsx
type SearchBoxProps = {
  onKeywordChange: (keyword: string) => void;
};

function SearchBox({ onKeywordChange }: SearchBoxProps) {
  return <input onChange={onKeywordChange} />;
}
```

这也不对。

`input` 的 `onChange` 会传事件对象，而 `onKeywordChange` 需要字符串。

正确写法：

```tsx
function SearchBox({ onKeywordChange }: SearchBoxProps) {
  return (
    <input
      onChange={(event) =>
        onKeywordChange(event.target.value)
      }
    />
  );
}
```

可以先记住：

```text
React 原生事件处理函数接收 event。
你自己定义的业务回调可以接收业务数据。
二者不一样时，需要在中间做转换。
```

### 如何从错误信息定位问题

TypeScript 错误信息有时会很长，尤其是涉及第三方组件库、泛型、复杂 Props 时。

不要试图一次读完整段错误。可以按层次拆开。

例如错误信息可能类似：

```text
Type 'string' is not assignable to type '"primary" | "secondary" | "danger"'.
```

先抓住核心：

```text
string 不能赋值给 "primary" | "secondary" | "danger"
```

这说明你传入的是普通字符串，但目标位置需要几个固定值之一。

可能代码是：

```tsx
const variant = "blue";

<AppButton variant={variant} />;
```

而组件类型是：

```tsx
type AppButtonProps = {
  variant: "primary" | "secondary" | "danger";
};
```

解决方式是把值改成合法选项：

```tsx
const variant = "primary";

<AppButton variant={variant} />;
```

或者如果变量来自更宽的来源，比如接口、表单、路由参数，就需要先判断：

```tsx
type ButtonVariant = "primary" | "secondary" | "danger";

function isButtonVariant(value: string): value is ButtonVariant {
  return (
    value === "primary" ||
    value === "secondary" ||
    value === "danger"
  );
}

const variantFromApi = "blue";

if (isButtonVariant(variantFromApi)) {
  return <AppButton variant={variantFromApi} />;
}

return <AppButton variant="primary" />;
```

再看另一类错误：

```text
Property 'map' does not exist on type 'Product[] | null'.
```

核心是：

```text
当前值可能是 Product[]，也可能是 null。
null 上没有 map。
```

错误代码可能是：

```tsx
const [products, setProducts] = useState<Product[] | null>(null);

return (
  <div>
    {products.map((product) => (
      <ProductCard key={product.id} product={product} />
    ))}
  </div>
);
```

解决方式之一是先判断：

```tsx
if (!products) {
  return <p>加载中...</p>;
}

return (
  <div>
    {products.map((product) => (
      <ProductCard key={product.id} product={product} />
    ))}
  </div>
);
```

或者列表初始值改成空数组：

```tsx
const [products, setProducts] = useState<Product[]>([]);
```

如果已经有单独的 `status` 表示加载状态，列表本身用空数组通常更方便。

读错误信息时，可以优先寻找这几个关键词：

| 关键词                             | 常见含义                               |
| ---------------------------------- | -------------------------------------- |
| `not assignable to`                | 传入类型和目标类型不匹配               |
| `possibly 'null'`                  | 值可能是 `null`                        |
| `possibly 'undefined'`             | 值可能是 `undefined`                   |
| `does not exist on type`           | 当前类型上没有这个属性或方法           |
| `missing the following properties` | 对象缺少必填属性                       |
| `No overload matches this call`    | 调用函数或组件时参数不符合任何一种重载 |

最后一个 `No overload matches this call` 经常出现在第三方库里，看起来吓人。处理时不要从头读到尾，先找你传入的 Props 或参数中哪个被标红，通常问题就在附近。

### 什么时候可以使用类型断言

类型断言不是洪水猛兽，但要用在合适的地方。

适合使用类型断言的场景通常有一个共同点：

```text
你确实比 TypeScript 更清楚这个值的具体类型。
```

比如通过 DOM API 获取元素：

```tsx
const input = document.getElementById("username") as HTMLInputElement;

input.focus();
```

这里 TypeScript 只知道 `getElementById` 可能返回 `HTMLElement | null`，但你知道这个元素就是输入框。

不过更安全一点可以先判断：

```tsx
const element = document.getElementById("username");

if (element instanceof HTMLInputElement) {
  element.focus();
}
```

在 React 中，如果使用 `useRef`，通常不需要这样获取 DOM，更推荐：

```tsx
const inputRef = useRef<HTMLInputElement | null>(null);

function focusInput() {
  inputRef.current?.focus();
}
```

另一个相对常见的断言场景是从受控范围内读取字符串值。

例如下拉框：

```tsx
type Role = "user" | "admin";

function RoleSelect() {
  const [role, setRole] = useState<Role>("user");

  return (
    <select
      value={role}
      onChange={(event) =>
        setRole(event.target.value as Role)
      }
    >
      <option value="user">普通用户</option>
      <option value="admin">管理员</option>
    </select>
  );
}
```

这里 `event.target.value` 的类型是 `string`，但我们知道 `<option>` 只有 `"user"` 和 `"admin"`。这种断言相对可以接受。

不过更严谨的方式是做判断：

```tsx
type Role = "user" | "admin";

function isRole(value: string): value is Role {
  return value === "user" || value === "admin";
}

function RoleSelect() {
  const [role, setRole] = useState<Role>("user");

  return (
    <select
      value={role}
      onChange={(event) => {
        const value = event.target.value;

        if (isRole(value)) {
          setRole(value);
        }
      }}
    >
      <option value="user">普通用户</option>
      <option value="admin">管理员</option>
    </select>
  );
}
```

如果数据来自外部，比如接口、URL 参数、用户输入，更推荐判断，而不是直接断言。

不推荐：

```tsx
const status = searchParams.get("status") as RequestStatus;
```

因为 URL 里可能是任何字符串。

更安全：

```tsx
type RequestStatus = "idle" | "loading" | "success" | "error";

function isRequestStatus(value: string): value is RequestStatus {
  return (
    value === "idle" ||
    value === "loading" ||
    value === "success" ||
    value === "error"
  );
}

const rawStatus = searchParams.get("status");

const status: RequestStatus =
  rawStatus && isRequestStatus(rawStatus)
    ? rawStatus
    : "idle";
```

可以用一条经验判断：

```text
内部可控数据，可以谨慎断言。
外部不可控数据，优先校验。
```

### 不要用类型去掩盖数据设计问题

有些 TypeScript 报错，表面是类型问题，本质是数据设计问题。

例如一个订单状态：

```tsx
type Order = {
  id: number;
  status: string;
};
```

组件里写：

```tsx
function OrderStatus({ order }: { order: Order }) {
  if (order.status === "paid") {
    return <p>已支付</p>;
  }

  if (order.status === "shipped") {
    return <p>已发货</p>;
  }

  return <p>未知状态</p>;
}
```

这能运行，但类型太宽。`status` 是 `string`，意味着任何字符串都可以：

```tsx
const order: Order = {
  id: 1,
  status: "abc",
};
```

更好的建模是：

```tsx
type OrderStatus = "pending" | "paid" | "shipped" | "cancelled";

type Order = {
  id: number;
  status: OrderStatus;
};
```

这样组件逻辑更清楚：

```tsx
function OrderStatusText({ status }: { status: OrderStatus }) {
  if (status === "pending") {
    return <p>待支付</p>;
  }

  if (status === "paid") {
    return <p>已支付</p>;
  }

  if (status === "shipped") {
    return <p>已发货</p>;
  }

  return <p>已取消</p>;
}
```

另一个例子是把太多可选字段堆在一个类型里：

```tsx
type User = {
  id?: number;
  name?: string;
  email?: string;
  role?: "user" | "admin";
};
```

这样看起来很灵活，但使用时到处都要判断：

```tsx
user.name?.toUpperCase()
user.email?.includes("@")
```

如果一个用户对象在业务上必须有 `id`、`name`、`email`，那就应该写成必填：

```tsx
type User = {
  id: number;
  name: string;
  email: string;
  role: "user" | "admin";
};
```

只有真的可能不存在的字段，才写 `?`：

```tsx
type User = {
  id: number;
  name: string;
  email: string;
  role: "user" | "admin";
  avatarUrl?: string;
};
```

不要为了少处理报错，把所有字段都改成可选。那会让后续使用更麻烦，也会让类型失去表达业务规则的能力。

类型设计的目标不是“让代码不报错”，而是让数据结构更准确。

### 一个完整示例：从错误写法到稳定写法

最后用一个综合例子，把本章的常见问题串起来。

假设我们要写一个用户详情组件。初学者可能会写成这样：

```tsx
import { useEffect, useState } from "react";

function UserProfile() {
  const [user, setUser] = useState(null);
  const [status, setStatus] = useState("idle");

  useEffect(() => {
    async function loadUser() {
      setStatus("loading");

      const response = await fetch("/api/user");
      const data = await response.json();

      setUser(data);
      setStatus("done");
    }

    loadUser();
  }, []);

  if (status === "loading") {
    return <p>加载中...</p>;
  }

  return (
    <section>
      <h1>{user.name}</h1>
      <p>{user.email}</p>
      <p>{user.role}</p>
    </section>
  );
}

export default UserProfile;
```

这段代码有多个问题：

```text
useState(null) 没有说明 user 未来是什么类型
status 是普通 string，不能限制状态值
setStatus("done") 可能不是约定状态
user 可能还是 null，却直接访问 user.name
接口返回 data 没有明确类型
没有处理请求失败
```

我们逐步改。

先定义类型：

```tsx
type UserRole = "user" | "admin";

type User = {
  id: number;
  name: string;
  email: string;
  role: UserRole;
};

type RequestStatus = "idle" | "loading" | "success" | "error";
```

然后给 State 添加类型：

```tsx
const [user, setUser] = useState<User | null>(null);
const [status, setStatus] = useState<RequestStatus>("idle");
const [errorMessage, setErrorMessage] = useState("");
```

请求中处理成功和失败：

```tsx
useEffect(() => {
  async function loadUser() {
    try {
      setStatus("loading");
      setErrorMessage("");

      const response = await fetch("/api/user");

      if (!response.ok) {
        throw new Error("用户信息加载失败");
      }

      const data: User = await response.json();

      setUser(data);
      setStatus("success");
    } catch (error) {
      setStatus("error");
      setErrorMessage(
        error instanceof Error ? error.message : "未知错误"
      );
    }
  }

  loadUser();
}, []);
```

渲染时处理不同状态：

```tsx
if (status === "loading") {
  return <p>加载中...</p>;
}

if (status === "error") {
  return <p>加载失败：{errorMessage}</p>;
}

if (!user) {
  return <p>暂无用户信息</p>;
}
```

完整稳定版本：

```tsx
import { useEffect, useState } from "react";

type UserRole = "user" | "admin";

type User = {
  id: number;
  name: string;
  email: string;
  role: UserRole;
};

type RequestStatus = "idle" | "loading" | "success" | "error";

function UserProfile() {
  const [user, setUser] = useState<User | null>(null);
  const [status, setStatus] = useState<RequestStatus>("idle");
  const [errorMessage, setErrorMessage] = useState("");

  useEffect(() => {
    async function loadUser() {
      try {
        setStatus("loading");
        setErrorMessage("");

        const response = await fetch("/api/user");

        if (!response.ok) {
          throw new Error("用户信息加载失败");
        }

        const data: User = await response.json();

        setUser(data);
        setStatus("success");
      } catch (error) {
        setStatus("error");
        setErrorMessage(
          error instanceof Error ? error.message : "未知错误"
        );
      }
    }

    loadUser();
  }, []);

  if (status === "loading") {
    return <p>加载中...</p>;
  }

  if (status === "error") {
    return <p>加载失败：{errorMessage}</p>;
  }

  if (!user) {
    return <p>暂无用户信息</p>;
  }

  return (
    <section>
      <h1>{user.name}</h1>
      <p>邮箱：{user.email}</p>
      <p>角色：{user.role === "admin" ? "管理员" : "普通用户"}</p>
    </section>
  );
}

export default UserProfile;
```

这个版本并不是复杂了，而是把原来隐含的规则写清楚了：

```text
user 一开始是 null，成功后是 User
status 只能是四种状态之一
请求可能失败，所以要处理 error
渲染用户信息前，必须确认 user 存在
role 只能是 user 或 admin
```

这就是 TypeScript 的价值：它逼着我们把“不确定”变成清晰的判断，把“随便传”变成明确的约束。

到这里，我们已经集中处理了 React + TypeScript 入门中最常见的误区和报错。下一章会作为整份学习笔记的收束，整理项目中的最佳实践、类型组织方式、命名建议、组件和 Hook 的抽取时机，以及后续学习 React、TypeScript 和工程化的路线。

## 第 12 章：最佳实践、项目规范与进阶学习路线

前面 11 章，我们已经从整体认知一路走到了真实项目中常见的问题：组件、Props、State、事件、表单、列表、Hooks、Context、接口数据、第三方库、类型声明和常见报错。

这一章作为收束，不再引入大量新语法，而是把前面的知识整理成实践建议。

目标是帮助你从“能写 React + TypeScript”继续走向：

```text
写得更清楚
写得更稳定
写得更容易维护
知道后续该学什么
```

### Props、State、API 类型应该如何组织

在 React + TypeScript 项目中，类型通常会出现在三个高频位置：

```text
组件 Props
组件 State
接口数据
```

它们都叫“类型”，但职责不完全一样。

**Props 类型：描述组件对外需要什么**

例如：

```tsx
type UserCardProps = {
  name: string;
  role: "user" | "admin";
};

function UserCard({ name, role }: UserCardProps) {
  return (
    <article>
      <h2>{name}</h2>
      <p>{role === "admin" ? "管理员" : "普通用户"}</p>
    </article>
  );
}
```

Props 类型应该尽量贴近组件使用方式。别人看到 `UserCardProps`，应该能马上知道这个组件需要哪些输入。

如果 Props 只被当前组件使用，可以直接写在组件文件里：

```text
src/components/UserCard.tsx
type UserCardProps = {
  name: string;
  role: "user" | "admin";
};

function UserCard({ name, role }: UserCardProps) {
  // ...
}
```

如果多个组件都要使用同一种业务数据，可以抽到单独文件。

例如：

```text
src/types/user.ts
export type UserRole = "user" | "admin";

export type User = {
  id: number;
  name: string;
  email: string;
  role: UserRole;
};
```

然后组件中导入：

```tsx
import type { User } from "../types/user";

type UserCardProps = {
  user: User;
};

function UserCard({ user }: UserCardProps) {
  return <h2>{user.name}</h2>;
}
```

这里使用 `import type`，表示只导入类型。

**State 类型：描述组件内部会变化的数据**

对于简单 State，可以依赖推导：

```tsx
const [count, setCount] = useState(0);
const [keyword, setKeyword] = useState("");
const [isOpen, setIsOpen] = useState(false);
```

这些初始值很明确，TypeScript 能自动推断。

但下面这些情况，建议手动写类型：

```tsx
const [user, setUser] = useState<User | null>(null);
const [products, setProducts] = useState<Product[]>([]);
const [status, setStatus] = useState<RequestStatus>("idle");
```

对应规则是：

```text
初始值是 null，但未来会变成对象：写成 Xxx | null
初始值是空数组：写成 Xxx[]
状态只能是固定选项：写联合类型
```

**API 类型：描述后端原始数据**

接口返回的数据可以单独定义 API 类型。

例如后端返回：

```json
{
  "id": 1,
  "display_name": "张三",
  "avatar_url": null
}
```

可以写：

```ts
type UserApiItem = {
  id: number;
  display_name: string;
  avatar_url: string | null;
};
```

前端组件使用的类型可以更符合前端命名习惯：

```ts
type User = {
  id: number;
  displayName: string;
  avatarUrl?: string;
};
```

中间用转换函数连接：

```ts
function mapUserFromApi(item: UserApiItem): User {
  return {
    id: item.id,
    displayName: item.display_name,
    avatarUrl: item.avatar_url ?? undefined,
  };
}
```

这种做法能让 API 数据和 UI 数据保持边界清晰。

可以先记住一个实用原则：

```text
Props 类型靠近组件。
业务实体类型可以共享。
API 原始类型和 UI 使用类型不要盲目混在一起。
```

### 类型命名和文件拆分建议

命名不是小事。好的命名能让类型变成“说明书”，差的命名会让类型变成负担。

对于组件 Props，常见命名方式是：

```tsx
type UserCardProps = {
  user: User;
};
```

也就是：

```text
组件名 + Props
```

例如：

```tsx
type ProductCardProps = {
  product: Product;
};

type TodoItemProps = {
  todo: Todo;
  onToggle: (id: number) => void;
};

type PageLayoutProps = {
  title: string;
  children: ReactNode;
};
```

这种命名直接、清楚，不容易冲突。

对于业务实体，可以直接用名词：

```ts
type User = {
  id: number;
  name: string;
};

type Product = {
  id: number;
  title: string;
  price: number;
};

type Order = {
  id: number;
  status: OrderStatus;
};
```

对于联合类型，可以命名成某种状态、类型、模式或变体：

```ts
type RequestStatus = "idle" | "loading" | "success" | "error";

type ButtonVariant = "primary" | "secondary" | "danger";

type ThemeMode = "light" | "dark";

type UserRole = "user" | "admin";
```

不推荐太模糊的命名：

```ts
type Data = {
  id: number;
};

type Item = {
  name: string;
};

type Info = {
  value: string;
};
```

这些名字在小例子里还能看懂，但项目一大就很难判断它们到底表示什么。

文件拆分方面，初学阶段不要一开始就过度设计。可以从简单结构开始：

```text
src
├── components
│   ├── UserCard.tsx
│   ├── ProductCard.tsx
│   └── AppButton.tsx
├── types
│   ├── user.ts
│   └── product.ts
├── api
│   └── users.ts
├── hooks
│   └── useToggle.ts
└── App.tsx
```

大致可以这样放：

| 内容                        | 建议位置             |
| --------------------------- | -------------------- |
| 只给当前组件用的 Props 类型 | 当前组件文件         |
| 多个组件共享的业务类型      | `src/types`          |
| 请求函数和 API 类型         | `src/api` 或业务模块 |
| 自定义 Hook                 | `src/hooks`          |
| 通用组件                    | `src/components`     |

不过真实项目中也常按业务模块组织：

```text
src
├── features
│   ├── users
│   │   ├── api.ts
│   │   ├── types.ts
│   │   ├── UserCard.tsx
│   │   └── UserListPage.tsx
│   └── products
│       ├── api.ts
│       ├── types.ts
│       ├── ProductCard.tsx
│       └── ProductListPage.tsx
```

这种结构适合中大型项目，因为用户相关代码集中在 `users` 模块，商品相关代码集中在 `products` 模块。

初学阶段可以先遵循：

```text
小项目：按 components / types / hooks / api 分类。
项目变大：逐渐按业务模块组织。
```

不要一开始就追求完美目录结构。目录结构应该随着项目复杂度自然演进。

### 什么时候抽组件，什么时候抽 Hook

React 开发中，经常会遇到一个问题：这段代码要不要抽出去？

可以分两类看。

**抽组件：主要解决 UI 结构复用和职责拆分**

如果一段 JSX 有独立含义，可以考虑抽组件。

例如商品卡片：

```tsx
type ProductCardProps = {
  product: Product;
};

function ProductCard({ product }: ProductCardProps) {
  return (
    <article>
      <h2>{product.title}</h2>
      <p>价格：￥{product.price}</p>
      <p>{product.inStock ? "有货" : "缺货"}</p>
    </article>
  );
}
```

父组件只负责列表：

```tsx
type ProductListProps = {
  products: Product[];
};

function ProductList({ products }: ProductListProps) {
  return (
    <section>
      {products.map((product) => (
        <ProductCard key={product.id} product={product} />
      ))}
    </section>
  );
}
```

这样职责更清楚：

```text
ProductList：负责列表
ProductCard：负责单个商品展示
```

适合抽组件的情况：

```text
某块 JSX 有明确业务含义
同样结构出现多次
当前组件太长，阅读困难
某块 UI 以后可能单独维护
父组件里混入太多展示细节
```

不一定要抽组件的情况：

```text
只有一两行 JSX
没有复用价值
抽出去后反而更难理解
组件名很难起，说明边界可能不清楚
```

**抽 Hook：主要解决逻辑复用**

自定义 Hook 不负责展示 UI，它负责复用状态逻辑、事件逻辑、副作用逻辑。

例如开关状态：

```tsx
import { useState } from "react";

type UseToggleReturn = {
  value: boolean;
  toggle: () => void;
  turnOn: () => void;
  turnOff: () => void;
};

function useToggle(initialValue = false): UseToggleReturn {
  const [value, setValue] = useState(initialValue);

  function toggle() {
    setValue((prev) => !prev);
  }

  function turnOn() {
    setValue(true);
  }

  function turnOff() {
    setValue(false);
  }

  return {
    value,
    toggle,
    turnOn,
    turnOff,
  };
}
```

组件使用：

```tsx
function Sidebar() {
  const sidebar = useToggle(false);

  return (
    <div>
      <button onClick={sidebar.toggle}>
        {sidebar.value ? "收起" : "展开"}
      </button>

      {sidebar.value && <aside>侧边栏内容</aside>}
    </div>
  );
}
```

适合抽 Hook 的情况：

```text
多个组件重复使用同一段状态逻辑
逻辑和 UI 混在一起导致组件太长
需要复用请求、表单、开关、监听事件等行为
```

不适合过早抽 Hook 的情况：

```text
逻辑只出现一次
抽出去后参数和返回值很复杂
为了“看起来高级”而抽象
团队其他人读起来更困难
```

一个简单判断：

```text
重复的 JSX，优先考虑抽组件。
重复的状态逻辑，优先考虑抽 Hook。
```

### 严格模式与团队规范

TypeScript 的严格程度会影响项目质量。

在 `tsconfig.json` 中，常见配置是：

```json
{
  "compilerOptions": {
    "strict": true
  }
}
```

`strict: true` 会启用一组更严格的检查，比如：

```text
变量可能为 null 或 undefined 时要处理
函数参数类型要更明确
隐式 any 会被限制
对象属性访问更谨慎
```

初学阶段，严格模式可能会让你觉得红线很多。但从长期看，它能帮助你养成更稳定的习惯。

比如没有严格检查时，你可能写：

```tsx
function UserProfile({ user }) {
  return <p>{user.name}</p>;
}
```

这里 `user` 的类型可能变成隐式 `any`，TypeScript 基本帮不上忙。

更好的写法：

```tsx
type User = {
  id: number;
  name: string;
};

type UserProfileProps = {
  user: User;
};

function UserProfile({ user }: UserProfileProps) {
  return <p>{user.name}</p>;
}
```

团队项目中，除了 TypeScript，还常搭配 ESLint、Prettier 等工具。

它们分别关注不同问题：

| 工具       | 主要作用               |
| ---------- | ---------------------- |
| TypeScript | 检查类型               |
| ESLint     | 检查代码质量和潜在问题 |
| Prettier   | 统一代码格式           |
| Vite       | 开发服务器和构建工具   |

比如 Hooks 依赖数组漏写依赖，TypeScript 本身不一定能发现，但 ESLint 的 React Hooks 规则可以提醒你。

例如：

```tsx
useEffect(() => {
  loadUser(userId);
}, []);
```

如果 `userId` 来自 Props，这里依赖数组通常应该写：

```tsx
useEffect(() => {
  loadUser(userId);
}, [userId]);
```

团队规范不只是为了“统一风格”，更重要的是减少协作成本。

常见规范包括：

```text
Props 类型命名统一为 XxxProps
组件文件使用 PascalCase，例如 UserCard.tsx
Hook 文件使用 use 开头，例如 useToggle.ts
业务状态优先使用联合类型，而不是随便写 string
避免随意使用 any
接口数据和 UI 数据必要时做转换
```

初学阶段可以不用立刻制定复杂规范，但应该养成几个习惯：

```text
不要关闭 strict 来逃避问题。
不要看到报错就加 any。
不要把所有字段都写成可选。
组件 Props 要表达清楚。
接口数据要谨慎处理。
```

### 测试、路由、状态管理中的 TypeScript

React + TypeScript 的学习不会止步于组件本身。继续往真实项目走，会遇到更多领域。

**测试**

当你开始写测试时，TypeScript 可以帮助你检查测试数据是否符合组件要求。

例如组件：

```tsx
type UserCardProps = {
  name: string;
  role: "user" | "admin";
};

function UserCard({ name, role }: UserCardProps) {
  return (
    <article>
      <h2>{name}</h2>
      <p>{role === "admin" ? "管理员" : "普通用户"}</p>
    </article>
  );
}
```

测试中如果写：

```tsx
<UserCard name="张三" role="manager" />
```

TypeScript 会提醒 `"manager"` 不是合法角色。

这能减少测试代码本身的数据错误。

**路由**

在 React Router 等路由方案中，你会遇到 URL 参数、查询参数、页面跳转状态等。

例如 URL 参数通常是字符串：

```text
/users/123
```

取出来的 `id` 往往是：

```ts
string | undefined
```

如果你需要数字，就要转换和校验：

```tsx
const userId = Number(id);

if (Number.isNaN(userId)) {
  return <p>用户 ID 不合法</p>;
}
```

不要直接断言：

```tsx
const userId = id as unknown as number;
```

这不会真的把字符串变成数字。

**状态管理**

当项目变大时，可能会使用 Zustand、Redux Toolkit、Jotai 等状态管理工具。

无论使用哪种库，核心仍然是：

```text
状态长什么样
有哪些更新动作
组件能读取哪些状态
状态值有哪些合法变化
```

例如一个简单全局用户状态可以建模为：

```ts
type AuthState =
  | {
      status: "anonymous";
      user: null;
    }
  | {
      status: "authenticated";
      user: User;
    };
```

这样比下面这种更精确：

```ts
type AuthState = {
  status: string;
  user: User | null;
};
```

因为第一种能表达：

```text
未登录时 user 必须是 null
已登录时 user 必须是 User
```

这就是类型建模的力量。

**数据请求库**

真实项目里，你可能不会一直手写：

```tsx
useEffect(() => {
  fetch(...)
}, []);
```

而是使用 TanStack Query、SWR 等数据请求库。

这些库能帮你管理：

```text
loading
error
data
缓存
重新请求
分页
失效刷新
```

TypeScript 在这里依然重要，因为你需要描述请求结果的数据类型。

不过在学习它们之前，先理解本笔记前面讲过的基础请求状态非常有必要。工具库只是帮你管理复杂度，不会替你理解数据结构。

### 常见最佳实践清单

这一节把前面的建议整理成一个简洁清单。

**组件 Props**

```text
Props 类型用 XxxProps 命名。
只在当前组件使用的 Props 类型就近定义。
多个组件共享的数据类型再抽出去。
不要为了少报错把字段随便改成可选。
函数 Props 写清楚参数和返回值。
children 使用 ReactNode。
```

示例：

```tsx
import type { ReactNode } from "react";

type DialogProps = {
  title: string;
  children: ReactNode;
  onClose: () => void;
};

function Dialog({ title, children, onClose }: DialogProps) {
  return (
    <section>
      <h2>{title}</h2>
      <div>{children}</div>
      <button onClick={onClose}>关闭</button>
    </section>
  );
}
```

**State**

```text
简单初始值依赖类型推导。
null 初始值写联合类型。
空数组初始值写数组项类型。
固定状态值使用联合类型。
表单输入通常先按字符串处理。
```

示例：

```tsx
type RequestStatus = "idle" | "loading" | "success" | "error";

const [user, setUser] = useState<User | null>(null);
const [products, setProducts] = useState<Product[]>([]);
const [status, setStatus] = useState<RequestStatus>("idle");
const [keyword, setKeyword] = useState("");
```

**接口数据**

```text
接口返回值要定义类型。
后端原始类型和前端 UI 类型可以分开。
必要时写转换函数。
不要盲目信任接口返回值。
关键场景考虑运行时校验。
```

示例：

```ts
type ProductApiItem = {
  id: number;
  product_name: string;
  price_cent: number;
};

type Product = {
  id: number;
  title: string;
  price: number;
};

function mapProductFromApi(item: ProductApiItem): Product {
  return {
    id: item.id,
    title: item.product_name,
    price: item.price_cent / 100,
  };
}
```

**Hooks**

```text
useEffect 通常不需要手写返回值类型。
useRef 引用 DOM 时写 HTMLElement | null。
useMemo 和 useCallback 大多数时候依赖推导。
自定义 Hook 返回对象更适合初学者。
不要过早使用复杂泛型。
```

示例：

```tsx
const inputRef = useRef<HTMLInputElement | null>(null);

function focusInput() {
  inputRef.current?.focus();
}
```

**报错处理**

```text
不要第一反应就写 any。
先看当前值是什么类型。
再看目标位置需要什么类型。
需要转换就写真实转换逻辑。
外部数据优先校验，不要盲目断言。
```

错误：

```tsx
setAge(event.target.value as unknown as number);
```

正确：

```tsx
setAge(Number(event.target.value));
```

### 后续学习路线：React 深入、TypeScript 深入、工程化实践

学完这份入门笔记，你已经建立了 React + TypeScript 的基础框架。接下来可以沿着三条路线继续深入。

**路线一：React 深入**

继续学习 React 本身的核心机制：

```text
组件渲染过程
状态更新机制
受控组件与非受控组件
useEffect 的执行时机
性能优化
React.memo
useMemo / useCallback 的真实使用场景
错误边界
Suspense
服务端组件和服务端渲染
```

建议顺序是：

```text
先熟练组件和 Hooks
再理解渲染和状态更新
最后学习性能优化和高级模式
```

不要过早沉迷性能优化。大多数初学项目中，更重要的是先写清楚组件边界和数据流。

**路线二：TypeScript 深入**

当你能熟练写 Props、State、接口类型之后，可以继续学习：

```text
泛型
keyof
typeof
索引访问类型
工具类型：Pick、Omit、Partial、Required、Record
类型收窄
判别联合类型
类型守卫
声明文件
模块类型扩展
```

其中，和 React 最相关的是：

```text
泛型组件
自定义 Hook 泛型
接口数据建模
表单类型
第三方库类型
工具类型复用
```

例如后续你可以学习如何写一个泛型列表组件：

```tsx
type ListProps<T> = {
  items: T[];
  renderItem: (item: T) => React.ReactNode;
};

function List<T>({ items, renderItem }: ListProps<T>) {
  return <ul>{items.map((item, index) => <li key={index}>{renderItem(item)}</li>)}</ul>;
}
```

这类内容比入门阶段更抽象，建议等 Props、State、数组、联合类型熟练后再学。

**路线三：工程化实践**

真实项目还需要学习：

```text
Vite 配置
ESLint / Prettier
路径别名
环境变量
构建与部署
组件库
路由
状态管理
数据请求库
测试
Mock 数据
错误监控
性能分析
```

可以按项目需求逐步学习，不需要一次性全部掌握。

一个比较自然的进阶顺序是：

```text
React Router：学习页面路由
数据请求库：学习接口缓存和请求状态管理
组件库：学习真实 UI 开发
表单库：学习复杂表单处理
状态管理：学习跨页面状态
测试：学习保证组件行为
构建部署：学习项目上线
```

### 最终总结：React 中的 TypeScript 到底在帮你什么

回到第一章的问题：React 已经能写页面了，为什么还要 TypeScript？

现在可以给出更完整的回答。

React 帮你把页面拆成组件，TypeScript 帮你把组件之间、数据之间、状态之间的关系描述清楚。

在 React 项目中，TypeScript 主要帮助你：

```text
明确组件需要哪些 Props
避免传错数据类型
限制状态只能是合法值
让列表项结构更清楚
让接口数据更可控
让重构更安全
让编辑器提示更准确
让团队协作成本更低
```

它不是为了让代码变复杂，而是为了让复杂项目更可维护。

当然，TypeScript 也不是万能的。

它不能自动保证后端数据一定正确，不能替代测试，不能替代良好的组件设计，也不能靠类型解决所有业务问题。

更合理的心态是：

```text
用 TypeScript 表达你已经明确的规则。
用类型提示发现不一致。
用判断和校验处理不确定。
用清晰设计减少复杂度。
```

入门阶段，不需要一开始就写出非常高级的类型。你只要先掌握这几件事，就已经能应对大量 React 项目场景：

```text
给 Props 写清楚类型
给 State 选择合适初始值
用联合类型表达固定状态
用数组类型描述列表
用 ReactNode 处理 children
用 HTMLElement | null 处理 DOM ref
区分 API 数据和 UI 数据
少用 any，谨慎使用断言
```

当这些基础变成习惯后，再学习泛型、工具类型、复杂状态建模和工程化实践，就会顺畅很多。

这份学习笔记到这里完成了从入门认知到项目实践的第一轮路径。后续如果继续深入，可以围绕某个具体主题展开，比如“React 表单中的 TypeScript”“React Router 与 TypeScript”“使用 TanStack Query 管理接口数据”“泛型组件设计”或“中大型项目类型组织规范”。
