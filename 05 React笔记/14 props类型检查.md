# React 进阶：PropTypes 类型检查

## 1. 为什么要用 PropTypes？

JavaScript 是弱类型的，这虽然灵活，但也很危险。

- **场景**：你写了一个 `MovieCard`，队友使用时忘了传 `title`，或者把 `rating` 传成了字符串 "10"。
- **后果**：如果没有 PropTypes，页面可能会白屏报错，或者显示怪异。
- **作用**：PropTypes 像一个**运行时（Runtime）的安检门**。如果通过的数据不合规，它不会阻止程序运行，但会在**浏览器控制台（Console）** 抛出醒目的红色警告，提醒开发者修正。

> **注意**：PropTypes 仅在**开发模式**下运行，生产环境打包时会被自动剥离，因此不会影响性能。

------

## 2. 安装与引入 

React v15.5 之后，PropTypes 被拆分成了独立的包。

```bash
npm install prop-types
```

```bash
import PropTypes from "prop-types";
```

------

## 3. 核心用法全解 

我们将 PropTypes 的检查能力分为三个等级：**基础安检**、**结构安检**、**限制安检**。

### ✅ Level 1: 基础类型与必填

最常用的检查，确保数据类型正确。

```react
MovieCard.propTypes = {
  // 1. 基础 JS 类型
  title:  PropTypes.string,
  rating: PropTypes.number,
  isShow: PropTypes.bool,
  onClick: PropTypes.func,
  data:   PropTypes.array,
  config: PropTypes.object,
  symbol: PropTypes.symbol,

  // 2. 必填项链式调用 (.isRequired)
  // 加上这个后，如果父组件没传该属性，控制台会直接报 Warning
  id: PropTypes.number.isRequired,
};
```

### 🚀 Level 2: 复杂结构

`PropTypes.array` 和 `PropTypes.object` 太宽泛了。建议使用更精确的描述。

```react
MovieCard.propTypes = {
  // 1. 数组的具体内容 (ArrayOf)
  // ❌ 宽泛：只是个数组
  // tags: PropTypes.array,
  // ✅ 精确：一个全是字符串的数组 ["Action", "Sci-Fi"]
  tags: PropTypes.arrayOf(PropTypes.string),

  // 2. 对象的具体形状 (Shape) - 最强大的功能 🔥
  // ❌ 宽泛：只是个对象
  // director: PropTypes.object, 
  // ✅ 精确：必须包含 name(string) 和 age(number) 的对象
  director: PropTypes.shape({
    name: PropTypes.string.isRequired,
    age: PropTypes.number,
  }),
};
```

### 🚧 Level 3: 枚举与限制 

限制属性只能是特定的值，类似于下拉菜单。

```react
MovieCard.propTypes = {
  // 1. 枚举 (OneOf) - 值必须是数组中的某一个
  // 只能传 'movie' 或 'series'，传 'music' 会报错
  category: PropTypes.oneOf(['movie', 'series']),

  // 2. 多种类型 (OneOfType) - 或者是数字，或者是字符串
  id: PropTypes.oneOfType([
    PropTypes.string,
    PropTypes.number
  ]),
  
  // 3. 任何可渲染内容 (Node)
  // 包括：数字、字符串、JSX 元素、数组 (通常用于 children)
  children: PropTypes.node,
};
```

------

## 4. 默认值：Default Props vs ES6 Default Parameters

在旧版 React 中，我们通常使用 `MovieCard.defaultProps` 来定义默认值。但在现代 React（函数组件）中，推荐使用 **ES6 默认参数**。

### ✅ 推荐写法 (ES6)

直接在参数解构时赋值。优点是代码更紧凑，逻辑更直观。

```react
// category 默认为 "movie"
function MovieCard({ title, category = "movie" }) {
  return <h1>{title} ({category})</h1>;
}
```

### 👴 旧式写法

虽然还能用，但 React 官方正逐渐不再推荐在函数组件中使用它。

```react
MovieCard.defaultProps = {
  category: "movie"
};
```

------

## 5. 👨‍✈️ 领航员的行业视野：TypeScript vs PropTypes

既然你已经学到了类型检查，我必须向你揭示前端开发的**“终极形态”**。

在 2024 年的现代前端开发中，**TypeScript (TS)** 已经逐渐取代了 PropTypes 成为主流。

| **特性**     | **PropTypes**                                       | **TypeScript**                                               |
| ------------ | --------------------------------------------------- | ------------------------------------------------------------ |
| **检查时机** | **运行时 (Runtime)** 浏览器跑起来后，在控制台报错。 | **编译时 (Compile time)** 写代码的时候，编辑器就会飘红线，不让你保存/运行。 |
| **代码量**   | 需要额外写很多代码定义 `propTypes` 对象。           | 直接在定义 Props 接口时完成，更简洁。                        |
| **适用场景** | 纯 JavaScript 项目，老项目维护，小型项目。          | **企业级应用**，大型团队协作，新项目首选。                   |

**领航员建议**：

1. **现在**：在你的 JS 学习阶段，熟练掌握 **PropTypes** 是非常必要的，它能帮你养成“关注数据结构”的好习惯。
2. **未来**：当你熟练掌握 React 后，下一步进阶一定是学习 **TypeScript**。到时候你会发现，你现在学的 `shape` 对应 TS 的 `interface`，`oneOf` 对应 TS 的 `Union Types`，概念是完全通用的！

继续保持，你的代码规范性已经超过了很多初学者！