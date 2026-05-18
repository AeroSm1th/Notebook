## 第 1 章：初识 webpack：它到底解决了什么问题？

很多初学者第一次接触 webpack 时，最直接的感受通常是：配置好多、概念好多、报错也不好懂。

但如果一开始就去背 `entry`、`output`、loader、plugin，很容易把 webpack 学成“一堆配置项”。正确的学习顺序应该是先问一个更朴素的问题：

为什么现代前端项目需要 webpack 这样的工具？

webpack 的核心定位是：**一个面向现代 JavaScript 应用的静态模块打包工具**。它会从一个或多个入口文件开始，分析项目中的依赖关系，构建依赖图，然后把项目需要的模块组合成一个或多个 bundle，也就是最终交给浏览器加载的静态资源。

这一章先不深入配置，只建立第一层认知：webpack 是为了解决现代前端项目中“文件越来越多、依赖越来越复杂、上线要求越来越高”的问题。

### 没有打包工具时，前端项目会遇到什么问题

在很早期的前端项目里，我们可能直接在 HTML 中引入几个 JavaScript 文件：

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8" />
    <title>传统前端页面</title>
  </head>
  <body>
    <h1>用户列表</h1>

    <script src="./utils.js"></script>
    <script src="./api.js"></script>
    <script src="./user-list.js"></script>
    <script src="./main.js"></script>
  </body>
</html>
```

这个写法在小页面里看起来没什么问题，但项目稍微变大，就会出现一系列麻烦。

**第一个问题：加载顺序很容易出错。**

假设 `main.js` 依赖 `user-list.js`，`user-list.js` 又依赖 `api.js`，那么这些 `<script>` 标签的顺序就不能随便改。

如果写成这样：

```html
<script src="./main.js"></script>
<script src="./utils.js"></script>
<script src="./api.js"></script>
<script src="./user-list.js"></script>
```

页面可能会报错：

```text
Uncaught ReferenceError: renderUserList is not defined
```

这类错误的本质是：浏览器只是按照 HTML 中的顺序加载脚本，它并不知道这些文件之间真实的依赖关系。

**代码在做什么：**

上面的代码通过多个 `<script>` 标签手动引入不同的 JavaScript 文件。

**关键逻辑是什么：**

文件之间的依赖关系靠开发者自己维护。哪个文件先加载、哪个文件后加载，完全取决于 `<script>` 的排列顺序。

**为什么容易出问题：**

当文件数量少时，顺序还能靠人脑记住；当文件变成几十个甚至上百个时，手动维护顺序就非常脆弱。

**运行结果或预期现象：**

如果依赖文件没有提前加载，浏览器会在运行时提示某个变量、函数或对象未定义。

**初学者容易犯的错：**

很多人会以为“只要文件都引入了就行”，但实际上，传统 `<script>` 写法还必须保证依赖顺序正确。

------

**第二个问题：全局变量容易互相污染。**

例如：

```js
// utils.js
var name = "utils";

function formatName(value) {
  return value.trim().toLowerCase();
}
// user-list.js
var name = "user-list";

function renderUserList(users) {
  console.log(name);
}
```

这两个文件都声明了 `name`。在传统脚本写法中，如果都挂在全局作用域下，后加载的文件可能覆盖先加载文件中的变量。

也就是说，项目越大，命名冲突的风险越高。

------

**第三个问题：浏览器不能直接理解所有现代写法。**

现代前端经常会写：

```js
import { formatName } from "./utils.js";

const username = " Alice ";
console.log(formatName(username));
```

这种模块化写法比全局变量安全，也更适合维护。但并不是所有浏览器、所有项目环境都能直接处理各种现代语法、模块格式、TypeScript、JSX、Sass 等内容。

项目上线前，通常还需要进行转换、压缩、合并、拆分、加 hash 等处理。

------

**第四个问题：前端项目已经不只是 JavaScript 文件了。**

一个真实项目可能包含：

```text
src/
  index.js
  app.js
  style.css
  logo.png
  icon.svg
  index.html
  components/
    Button.jsx
    UserCard.jsx
```

也就是说，前端工程中不只有 `.js` 文件，还有 CSS、图片、字体、HTML、框架组件、TypeScript 文件等。

传统 HTML 手动引入的方式，很难统一管理这些资源之间的关系。

例如，一个组件可能同时依赖 JS、CSS 和图片：

```js
import "./button.css";
import iconUrl from "./icon.svg";

export function Button() {
  const button = document.createElement("button");
  button.innerHTML = `<img src="${iconUrl}" /> 提交`;
  return button;
}
```

这段代码表达了一个很自然的想法：按钮组件自己管理自己需要的样式和图片。

但浏览器不能天然理解“在 JS 中 import CSS 和 SVG 后应该如何打包、输出、引用”。这就需要构建工具介入。

### webpack 的一句话理解

可以先把 webpack 理解成：

**webpack 会从项目入口文件出发，顺着 `import`、`require` 等依赖关系，把项目中相关的代码和资源整理、转换、打包，最终生成浏览器可以加载的静态文件。**

比如有这样一个项目：

```text
src/
  index.js
  message.js
  style.css
```

`src/message.js`：

```js
export function getMessage() {
  return "Hello webpack";
}
```

`src/style.css`：

```css
body {
  font-family: Arial, sans-serif;
  color: #333;
}
```

`src/index.js`：

```js
import { getMessage } from "./message.js";
import "./style.css";

const root = document.createElement("div");
root.textContent = getMessage();

document.body.appendChild(root);
```

在这个例子里，`index.js` 是入口文件。

webpack 从 `index.js` 开始看，会发现：

```text
index.js
  ├─ 依赖 message.js
  └─ 依赖 style.css
```

然后 webpack 会继续处理这些依赖，最后生成构建产物。

**代码在做什么：**

`index.js` 引入了 `message.js` 中的函数，也引入了 `style.css` 样式文件，然后创建一个 `div`，把文本插入页面。

**关键逻辑是什么：**

`import { getMessage } from "./message.js"` 表示当前模块依赖另一个 JavaScript 模块。
`import "./style.css"` 表示当前入口还需要这份样式资源。

**为什么这样写：**

这种写法把“某个页面或组件需要哪些资源”写在代码附近，而不是散落在 HTML 的多个 `<script>` 或 `<link>` 标签中。项目越大，这种依赖关系越清晰。

**运行结果或预期现象：**

经过 webpack 处理后，浏览器可以加载打包后的资源，页面中会显示：

```text
Hello webpack
```

同时页面会应用 `style.css` 中定义的样式。

**初学者容易犯的错：**

很多初学者看到 `import "./style.css"` 会困惑：JavaScript 为什么能引入 CSS？

严格来说，不是浏览器原生直接完成了这件事，而是 webpack 在构建阶段识别了这个依赖，并通过对应机制处理它。后面讲 loader 时，我们会专门解释这个过程。

### webpack 不是只能打包 JavaScript

虽然 webpack 经常被称为 JavaScript 模块打包工具，但在真实项目中，它处理的不只是 JavaScript。

webpack 官方概念中提到，它会把项目需要的模块组合成一个或多个 bundle，这些 bundle 是用于提供内容的静态资源。([webpack](https://webpack.js.org/concepts/?utm_source=chatgpt.com)) 这里的“模块”可以不仅仅是 `.js` 文件，还可以通过不同机制处理 CSS、图片、字体等资源。

可以这样理解：

```text
webpack 关注的是“依赖关系”
而不是只关注“某一种文件类型”
```

例如：

```js
import "./reset.css";
import logo from "./logo.png";
import { createApp } from "./app.js";
```

从开发者视角看，这些都是当前模块需要的资源。

webpack 的任务是：

```text
发现它们
理解它们
处理它们
输出它们
让浏览器最终能正确加载它们
```

当然，webpack 并不是天然懂所有文件类型。它需要 loader、plugin、Asset Modules 等机制来扩展能力。现在不需要急着理解这些细节，只需要先记住：

**webpack 的核心不是“把 JS 合成一个文件”这么简单，而是管理整个前端项目的模块依赖与构建过程。**

### webpack 在现代前端工程中的位置

在现代前端项目里，webpack 通常位于“源码”和“浏览器可运行产物”之间。

可以把它想象成一个加工厂：

```text
开发者写的源码
  ↓
webpack 分析、转换、打包、优化
  ↓
浏览器可以加载的静态资源
```

开发者写的源码可能是：

```text
ES Module
TypeScript
JSX
Vue 单文件组件
Sass
CSS Modules
图片
字体
```

浏览器最终拿到的通常是：

```text
HTML
JavaScript bundle
CSS 文件
图片资源
字体资源
```

webpack 的价值就在于：它让开发者可以用更适合工程维护的方式写代码，再由构建工具把这些代码转换成适合浏览器加载和线上部署的形式。

这也是为什么很多框架脚手架曾经或仍然会在内部使用 webpack。初学者即使平时使用脚手架，不直接手写 webpack 配置，理解它也很有价值。

因为一旦项目出现这些问题：

```text
构建失败
页面空白
资源路径错误
CSS 没生效
图片加载不到
开发环境正常，生产环境异常
打包体积过大
```

你就需要知道背后大概发生了什么，而不是只会盲目复制配置。

### 初学者学习 webpack 时最容易误解的点

**误解一：webpack 就是把很多 JS 文件合成一个 JS 文件。**

这是早期最容易形成的印象，但不完整。

更准确地说，webpack 是从入口开始分析依赖图，然后生成一个或多个 bundle。bundle 可以是 JavaScript，也可能关联 CSS、图片、字体等静态资源。

------

**误解二：webpack 配置越复杂越专业。**

不是。

一个好的 webpack 配置应该服务于项目需要。小项目可以很简单，大项目才需要更精细的拆分和优化。

从 webpack 4 开始，webpack 已经可以在没有配置文件的情况下打包项目，但它仍然保留了很强的可配置性，用来满足更复杂的需求。

所以学习 webpack 不是为了写出很长的配置，而是为了知道：

```text
什么时候需要配置
为什么需要配置
配置项解决了什么问题
```

------

**误解三：loader 和 plugin 一开始就必须全部学会。**

不需要。

对于初学者来说，第一阶段只需要知道：

```text
loader：主要用来处理某类文件怎么转换
plugin：主要用来扩展 webpack 的构建能力
```

比如 CSS 为什么能被引入、HTML 为什么能自动生成、构建目录为什么能自动清理，这些后面都会逐步展开。

现在只要先建立直觉：webpack 本体提供核心流程，loader 和 plugin 让它变得更强。

------

**误解四：学了 Vite 就不需要理解 webpack。**

不完全是。

现代前端构建工具很多，Vite、Rollup、esbuild 等都有各自定位。但 webpack 仍然广泛存在于大量项目、框架配置和历史工程中。更重要的是，webpack 中的许多思想，比如模块、依赖图、打包、代码分割、缓存优化，在其他构建工具中也能看到影子。

所以学习 webpack 不只是学习一个工具，也是学习前端工程化中的一套基础思维。

------

**误解五：webpack 报错就是 webpack 本身的问题。**

很多 webpack 报错其实来自：

```text
路径写错
依赖没安装
loader 配置不对
文件类型没有处理规则
Node.js 版本或包版本不兼容
生产环境资源路径不正确
```

因此后面学习时，我们不会只讲“正确配置”，也会讲“错误现象”和“排查方法”。

因为真实开发中，会排错往往比会复制配置更重要。

### 小结：先把 webpack 当作“项目资源组织者”

这一章先不要求你会写 webpack 配置，只需要记住几个核心判断：

```text
传统前端项目靠 HTML 手动管理文件
现代前端项目靠模块表达依赖关系
webpack 从入口文件开始分析依赖图
webpack 把项目需要的模块处理成浏览器可加载的静态资源
webpack 不只处理 JavaScript，也能参与 CSS、图片、字体等资源的构建
```

如果用一句更适合初学者的话总结：

**webpack 的价值，是把开发阶段复杂、分散、有依赖关系的源码，整理成浏览器能高效加载的上线资源。**

下一章我们会顺着这个问题继续往下走：既然 webpack 是从入口出发分析依赖关系，那么“模块”“依赖”“依赖图”“bundle”到底分别是什么意思？这些概念理解清楚后，后面的 `entry`、`output`、loader、plugin 就不会显得那么突兀了。

## 第 2 章：从模块到依赖图：理解 webpack 的核心思维

上一章我们把 webpack 先理解成一个“项目资源组织者”：它从入口文件出发，找到项目中相关的代码和资源，然后把它们处理成浏览器可以加载的静态文件。

这一章继续往下走，重点理解 webpack 的核心思维：

**webpack 不是简单地把文件拼接在一起，而是先理解模块之间的依赖关系，再根据这些关系构建依赖图，最后生成 bundle。**

如果这一章理解清楚，后面看到 `entry`、`output`、loader、plugin、chunk、bundle 等概念时，就会顺很多。

### 什么是模块

在前端项目里，一个模块可以先简单理解为：

**一个独立文件，负责一小块明确的功能，并且可以把自己的能力导出给其他文件使用。**

例如，我们创建一个 `math.js` 文件：

```js
// src/math.js
export function add(a, b) {
  return a + b;
}

export function multiply(a, b) {
  return a * b;
}
```

然后在另一个文件中使用它：

```js
// src/index.js
import { add, multiply } from "./math.js";

console.log(add(2, 3));
console.log(multiply(2, 3));
```

代码在做什么：

`math.js` 定义了两个函数：`add` 和 `multiply`。
`index.js` 使用 `import` 从 `math.js` 中引入这两个函数，然后调用它们。

关键逻辑是什么：

`export` 表示把当前文件中的某些内容暴露出去。
`import` 表示当前文件依赖另一个模块中的内容。

为什么这样写：

这种写法可以让代码职责更清晰。`math.js` 专门负责数学计算，`index.js` 只负责使用这些能力，而不需要把所有代码都写在一个文件里。

运行结果或预期现象：

如果运行 `index.js`，控制台会输出：

```text
5
6
```

初学者容易犯什么错：

很多初学者会忘记写相对路径中的 `./`：

```js
import { add } from "math.js";
```

这通常不是引入当前目录下的 `math.js`，而是会被当成第三方包或模块名去解析。正确写法应该是：

```js
import { add } from "./math.js";
```

在 webpack 项目中，模块可以是 JavaScript 文件，也可以是 CSS、图片、字体等资源。只是不同类型的模块需要不同方式处理，这部分后面讲 loader 和资源模块时会展开。

现在先记住一句话：

**模块是 webpack 理解项目的基本单位。**

### 什么是依赖

理解了模块，接下来就要理解依赖。

依赖的意思是：

**一个模块需要使用另一个模块提供的内容。**

比如：

```js
// src/user.js
export const user = {
  name: "Alice",
  age: 18,
};
// src/message.js
import { user } from "./user.js";

export function getMessage() {
  return `Hello, ${user.name}`;
}
// src/index.js
import { getMessage } from "./message.js";

console.log(getMessage());
```

代码在做什么：

`user.js` 导出了一个用户对象。
`message.js` 引入了 `user.js`，并根据用户对象生成一段消息。
`index.js` 引入了 `message.js`，然后打印最终消息。

关键逻辑是什么：

这里形成了一个依赖链：

```text
index.js 依赖 message.js
message.js 依赖 user.js
```

也就是说，`index.js` 虽然没有直接引入 `user.js`，但它通过 `message.js` 间接依赖了 `user.js`。

为什么这样写：

真实项目中，一个页面通常不会只依赖一个文件。页面可能依赖组件，组件依赖工具函数，工具函数又依赖配置文件或第三方库。模块之间自然会形成层层依赖。

运行结果或预期现象：

控制台会输出：

```text
Hello, Alice
```

初学者容易犯什么错：

有些初学者会只盯着入口文件，以为 webpack 只处理入口文件本身。

实际上，webpack 会从入口文件开始，继续追踪入口文件依赖的模块，再追踪这些模块依赖的其他模块。只要依赖关系能被 webpack 分析到，它就会继续向下处理。

这也是为什么入口文件通常不需要手动列出所有文件。你只要从入口开始组织好依赖关系，webpack 就可以顺着依赖往下找。

### 什么是依赖图

当项目中的模块越来越多，依赖关系就不再是一条简单的线，而会变成一张网。

假设项目结构如下：

```text
src/
  index.js
  app.js
  api.js
  user-card.js
  format.js
  style.css
```

代码可能是这样：

```js
// src/index.js
import { startApp } from "./app.js";
import "./style.css";

startApp();
// src/app.js
import { fetchUsers } from "./api.js";
import { renderUserCard } from "./user-card.js";

export async function startApp() {
  const users = await fetchUsers();

  users.forEach((user) => {
    document.body.appendChild(renderUserCard(user));
  });
}
// src/api.js
export async function fetchUsers() {
  return [
    { id: 1, name: "Alice" },
    { id: 2, name: "Bob" },
  ];
}
// src/user-card.js
import { formatName } from "./format.js";

export function renderUserCard(user) {
  const div = document.createElement("div");
  div.textContent = formatName(user.name);
  return div;
}
// src/format.js
export function formatName(name) {
  return name.toUpperCase();
}
/* src/style.css */
body {
  font-family: Arial, sans-serif;
}
```

代码在做什么：

`index.js` 是入口文件，它启动应用，并引入页面样式。
`app.js` 负责获取用户数据并渲染用户卡片。
`api.js` 模拟获取用户列表。
`user-card.js` 负责创建用户卡片 DOM。
`format.js` 负责格式化用户名。
`style.css` 负责页面样式。

关键逻辑是什么：

webpack 从 `index.js` 出发，会发现：

```text
index.js
  ├─ app.js
  │   ├─ api.js
  │   └─ user-card.js
  │       └─ format.js
  └─ style.css
```

这张由模块和依赖关系组成的结构，就可以理解为依赖图。

为什么这样写：

依赖图让 webpack 知道：

```text
哪些模块被用到了
模块之间是什么关系
应该从哪里开始处理
最终哪些内容需要进入构建结果
```

运行结果或预期现象：

页面中会追加两个用户卡片，文本分别是：

```text
ALICE
BOB
```

并且页面会应用 `style.css` 中的字体样式。

初学者容易犯什么错：

有些人会把“项目目录结构”和“依赖图”混为一谈。

项目目录结构是文件在磁盘上的摆放方式，例如：

```text
src/components/Button.js
src/utils/format.js
```

依赖图是模块之间真实使用关系，例如：

```text
Button.js import format.js
```

这两者有关联，但不是同一件事。

一个文件即使放在 `src` 目录下，如果没有被入口文件直接或间接引用，webpack 通常不会主动把它放进最终 bundle 中。

### 什么是 bundle

理解了模块、依赖和依赖图之后，再来看 bundle。

bundle 可以先理解为：

**webpack 根据依赖图生成的打包结果。**

比如前面的项目经过 webpack 处理后，可能生成：

```text
dist/
  main.js
```

这个 `main.js` 就是一个 bundle。

它里面不只是 `index.js` 的代码，还包含了从 `index.js` 出发找到的相关模块代码，例如 `app.js`、`api.js`、`user-card.js`、`format.js` 等。

在更真实的项目中，构建结果可能不止一个文件：

```text
dist/
  index.html
  main.8f3a1c.js
  vendor.2c9d4e.js
  style.91ab3.css
  logo.6e2f1.png
```

这时可以简单理解为：

```text
bundle 不一定只有一个
webpack 可以根据配置和优化策略生成多个构建产物
```

例如：

`main.8f3a1c.js` 可能是业务代码。
`vendor.2c9d4e.js` 可能是第三方依赖代码。
`style.91ab3.css` 可能是抽离后的 CSS。
`logo.6e2f1.png` 可能是被 webpack 处理后输出的图片资源。

不过在入门阶段，不需要急着理解所有拆包策略。先掌握最基础的关系：

```text
模块通过 import / require 形成依赖关系
webpack 根据依赖关系生成依赖图
webpack 根据依赖图生成 bundle
```

### webpack 打包的大致流程

现在我们可以把 webpack 的工作流程串起来。

假设配置中指定入口是：

```js
// webpack.config.js
const path = require("path");

module.exports = {
  entry: "./src/index.js",
  output: {
    filename: "main.js",
    path: path.resolve(__dirname, "dist"),
  },
};
```

代码在做什么：

这段配置告诉 webpack：

从 `./src/index.js` 开始打包。
最终输出文件名叫 `main.js`。
输出目录是当前项目下的 `dist` 文件夹。

关键逻辑是什么：

`entry` 决定依赖分析从哪里开始。
`output` 决定构建结果输出到哪里，以及输出文件叫什么名字。
`path.resolve(__dirname, "dist")` 用来生成一个绝对路径，避免不同运行环境下路径解析出错。

为什么这样写：

webpack 需要一个明确的起点，也需要知道最终产物应该放在哪里。
这就是最基础的“输入”和“输出”。

运行结果或预期现象：

执行 webpack 构建后，项目中会生成类似这样的目录：

```text
dist/
  main.js
```

初学者容易犯什么错：

`output.path` 必须是绝对路径，不能直接写：

```js
output: {
  path: "./dist"
}
```

这种写法容易导致配置错误。更推荐使用：

```js
path: path.resolve(__dirname, "dist")
```

接下来，用一张简化流程图理解 webpack 的打包过程：

```text
入口文件 entry
  ↓
分析入口模块
  ↓
发现 import / require 依赖
  ↓
继续分析被依赖模块
  ↓
形成依赖图 dependency graph
  ↓
根据配置处理不同类型资源
  ↓
生成 bundle / 静态资源
```

用更口语化的话说：

webpack 会先问：“我要从哪个文件开始？”

然后它会继续问：“这个文件依赖了谁？”

接着继续追问：“被依赖的文件又依赖了谁？”

直到所有相关模块都被找到。

最后，webpack 根据这些依赖关系，把项目整理成构建产物。

### 一个容易混淆的问题：入口文件是不是最终文件

初学者经常会问：

既然入口是 `src/index.js`，那最后输出的 `dist/main.js` 是不是就是复制了一份 `index.js`？

不是。

入口文件只是 webpack 开始分析依赖关系的起点，而不是最终文件的简单复制。

例如：

```js
// src/index.js
import { sayHello } from "./hello.js";

sayHello();
// src/hello.js
export function sayHello() {
  console.log("Hello webpack");
}
```

经过 webpack 打包后，`dist/main.js` 里会包含 webpack 处理后的模块代码。真实内容可能比源码复杂，因为 webpack 需要在打包产物中维护模块加载逻辑。

代码在做什么：

`index.js` 引入 `hello.js` 中的 `sayHello` 函数，然后执行它。

关键逻辑是什么：

入口文件本身很短，但它依赖了 `hello.js`，所以 `hello.js` 的内容也会进入构建过程。

为什么这样写：

webpack 的目标不是复制入口文件，而是从入口出发，把入口所需的完整依赖都整理出来。

运行结果或预期现象：

浏览器加载最终的 `main.js` 后，控制台会输出：

```text
Hello webpack
```

初学者容易犯什么错：

不要以为没有在 HTML 中手动引入 `hello.js`，它就不会生效。

只要 `hello.js` 被入口文件直接或间接引用，webpack 就可以把它纳入构建过程。

### 再看一眼上一章的问题

上一章我们说，传统前端项目中需要手动维护多个 `<script>` 标签的加载顺序。

现在有了模块和依赖图的概念，就能理解 webpack 为什么能解决这个问题。

传统方式是：

```html
<script src="./utils.js"></script>
<script src="./api.js"></script>
<script src="./user-list.js"></script>
<script src="./main.js"></script>
```

开发者必须自己保证顺序正确。

模块化方式是：

```js
// main.js
import { renderUserList } from "./user-list.js";

renderUserList();
// user-list.js
import { fetchUsers } from "./api.js";

export async function renderUserList() {
  const users = await fetchUsers();
  console.log(users);
}
// api.js
export async function fetchUsers() {
  return ["Alice", "Bob"];
}
```

代码在做什么：

`main.js` 只关心自己直接需要的 `renderUserList`。
`user-list.js` 自己声明它需要 `fetchUsers`。
`api.js` 提供获取用户数据的函数。

关键逻辑是什么：

每个模块只声明自己的直接依赖。webpack 负责把这些直接依赖串起来，最终形成完整依赖图。

为什么这样写：

这种方式比手动维护 `<script>` 标签更可靠。文件之间的依赖关系写在代码里，而不是靠 HTML 中的顺序暗中约定。

运行结果或预期现象：

最终代码执行时，会输出：

```text
["Alice", "Bob"]
```

初学者容易犯什么错：

有些人会在模块化项目里仍然习惯性地在 HTML 中手动引入很多业务 JS 文件。
在 webpack 项目中，更常见的方式是：HTML 只引入构建后的 bundle，而源码之间的关系交给 `import` 来表达。

### 小结：webpack 先理解关系，再生成结果

这一章我们重点讲了 webpack 的核心思维。

可以用下面这组关系记住：

```text
模块：一个独立的功能单元，通常对应一个文件
依赖：一个模块需要另一个模块
依赖图：webpack 从入口出发分析出来的模块关系网
bundle：webpack 根据依赖图生成的打包结果
```

再进一步说：

```text
entry 决定从哪里开始
import / require 表达模块之间的依赖
dependency graph 描述项目中模块之间的关系
bundle 是 webpack 打包后的输出结果
```

这一章还没有正式搭建项目，但我们已经把 webpack 最核心的思维模型建立起来了。

下一章就可以真正动手了：我们会从零创建一个最小 webpack 项目，安装 `webpack` 和 `webpack-cli`，编写入口文件，执行第一次打包，再逐步引入 `webpack.config.js`。

## 第 3 章：搭建第一个 webpack 项目

上一章我们已经理解了 webpack 的核心思维：它会从入口文件出发，分析模块之间的依赖关系，形成依赖图，最后生成 bundle。

这一章开始真正动手。

我们会从零创建一个最小 webpack 项目，让它完成一件很简单但很关键的事：

**把 `src/index.js` 作为入口，打包生成 `dist/main.js`。**

这一章暂时不处理 CSS、图片、HTML 模板，也不讲复杂优化。先把最基础的构建流程跑通，后面的章节再逐步往这个项目里加能力。

### 初始化项目

先创建一个项目目录：

```bash
mkdir webpack-demo
cd webpack-demo
```

然后初始化 `package.json`：

```bash
npm init -y
```

执行完成后，项目中会生成一个 `package.json` 文件，内容大致类似：

```json
{
  "name": "webpack-demo",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "author": "",
  "license": "ISC"
}
```

代码在做什么：

`mkdir webpack-demo` 创建项目目录。
`cd webpack-demo` 进入项目目录。
`npm init -y` 使用默认选项生成 `package.json`。

关键逻辑是什么：

`package.json` 是一个前端项目的基本说明文件。它会记录项目名称、版本、脚本命令、依赖包等信息。

为什么这样写：

webpack 本身是通过 npm 包安装到项目里的。项目需要先有 `package.json`，后面安装的 `webpack`、`webpack-cli` 才能被记录下来。

运行结果或预期现象：

此时目录结构应该是：

```text
webpack-demo/
  package.json
```

初学者容易犯什么错：

有些人会直接在桌面或某个混乱目录里执行安装命令，导致 `node_modules` 和 `package.json` 出现在错误位置。

建议每个项目都放在独立文件夹中，并且先 `cd` 进入项目目录，再执行 `npm init` 和安装命令。

另外，webpack 官方安装说明建议在开始前使用较新的 Node.js 长期支持版本，也就是 LTS 版本，因为旧版本可能缺少 webpack 或相关包需要的能力。([webpack](https://www.webpackjs.com/guides/installation/?utm_source=chatgpt.com))

### 安装 webpack 和 webpack-cli

接下来安装两个开发依赖：

```bash
npm install --save-dev webpack webpack-cli
```

代码在做什么：

这条命令会安装：

```text
webpack：核心打包工具
webpack-cli：命令行工具，用来在终端中执行 webpack
```

关键逻辑是什么：

`webpack` 负责真正的构建和打包。
`webpack-cli` 负责让我们可以通过命令行运行 webpack。

为什么这样写：

webpack 官方安装说明中提到，如果使用 webpack v4 及以上版本，并且希望在命令行调用 webpack，就需要安装 CLI；同时大多数项目更推荐本地安装，而不是全局安装，这样不同项目可以使用各自的 webpack 版本。([webpack](https://www.webpackjs.com/guides/installation/?utm_source=chatgpt.com))

`--save-dev` 表示这些包是开发阶段使用的依赖。webpack 通常用于构建流程，线上浏览器运行项目时不需要直接加载 webpack 本身。

运行结果或预期现象：

安装完成后，项目中会多出：

```text
webpack-demo/
  node_modules/
  package-lock.json
  package.json
```

`package.json` 中也会出现类似：

```json
{
  "devDependencies": {
    "webpack": "...",
    "webpack-cli": "..."
  }
}
```

这里版本号可能会随着安装时间不同而变化，不需要和示例完全一致。

初学者容易犯什么错：

不要优先使用全局安装：

```bash
npm install --global webpack webpack-cli
```

全局安装看似方便，但容易造成“这个项目用的是一个版本，另一个项目用的是另一个版本”的混乱。对于初学者来说，本地安装更稳定，也更符合真实项目习惯。

### 创建源码目录和入口文件

现在创建 `src` 目录，并创建入口文件 `src/index.js`：

```bash
mkdir src
touch src/index.js
```

在 Windows PowerShell 中，如果 `touch` 不可用，可以使用：

```powershell
New-Item -ItemType File src/index.js
```

或者手动创建文件。

然后在 `src/index.js` 中写入：

```js
function createTitle() {
  const title = document.createElement("h1");
  title.textContent = "Hello webpack";
  return title;
}

document.body.appendChild(createTitle());
```

代码在做什么：

这段代码创建了一个 `h1` 元素，设置文本为 `"Hello webpack"`，然后把它添加到页面的 `body` 中。

关键逻辑是什么：

`createTitle` 函数负责创建 DOM 元素。
`document.body.appendChild(createTitle())` 负责把元素插入页面。

为什么这样写：

这个例子足够简单，不依赖框架，也不涉及 CSS、图片等额外资源。我们先用它验证 webpack 能否成功处理入口 JavaScript 文件。

运行结果或预期现象：

现在项目目录应该是：

```text
webpack-demo/
  node_modules/
  package-lock.json
  package.json
  src/
    index.js
```

初学者容易犯什么错：

文件位置很重要。webpack 在默认情况下会从 `./src/index.js` 寻找入口文件。官方入门指南也是以 `src/index.js` 作为示例入口来演示最小项目结构。([webpack](https://webpack.js.org/guides/getting-started/?utm_source=chatgpt.com))

如果你把文件写成：

```text
webpack-demo/
  index.js
```

而不是：

```text
webpack-demo/
  src/
    index.js
```

在没有额外配置的情况下，webpack 可能找不到默认入口。

### 使用命令行完成第一次打包

现在执行：

```bash
npx webpack --mode development
```

代码在做什么：

`npx webpack` 会运行当前项目本地安装的 webpack 命令。
`--mode development` 表示这次构建使用开发模式。

关键逻辑是什么：

此时我们还没有写 `webpack.config.js`，webpack 会使用默认约定：从 `src/index.js` 开始构建，并生成输出文件。

为什么这样写：

先不用配置文件，可以让初学者把注意力放在“入口源码经过 webpack 变成构建产物”这件事上。webpack 官方入门指南也提供了手动搭建项目的方式，用来帮助学习者理解 webpack 的基础工作流程。([webpack](https://webpack.js.org/guides/getting-started/?utm_source=chatgpt.com))

运行结果或预期现象：

执行成功后，项目中会生成一个 `dist` 目录：

```text
webpack-demo/
  dist/
    main.js
  node_modules/
  package-lock.json
  package.json
  src/
    index.js
```

其中 `dist/main.js` 就是 webpack 生成的 bundle。

终端中可能会看到类似信息：

```text
asset main.js ...
./src/index.js ...
webpack compiled successfully
```

这表示构建成功。

初学者容易犯什么错：

**错误一：命令写成 `webpack`，但终端提示找不到命令。**

例如：

```bash
webpack --mode development
```

如果没有全局安装 webpack，这个命令可能无法识别。更推荐使用：

```bash
npx webpack --mode development
```

或者后面通过 npm scripts 运行。

**错误二：没有安装 `webpack-cli`。**

如果只安装了 `webpack`，执行命令时可能会提示需要安装 CLI。webpack v4 之后，如果希望通过命令行调用 webpack，需要配合 webpack CLI。([webpack](https://www.webpackjs.com/guides/installation/?utm_source=chatgpt.com))

**错误三：入口文件路径写错或文件不存在。**

如果 `src/index.js` 不存在，webpack 会无法找到默认入口。此时先检查目录结构，而不是急着改配置。

### 创建 HTML 文件验证打包结果

现在虽然已经生成了 `dist/main.js`，但还没有 HTML 页面加载它。

在 `dist` 目录下手动创建一个 `index.html`：

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8" />
    <title>Webpack Demo</title>
  </head>
  <body>
    <script src="./main.js"></script>
  </body>
</html>
```

然后用浏览器打开：

```text
dist/index.html
```

页面中应该能看到：

```text
Hello webpack
```

代码在做什么：

HTML 文件通过：

```html
<script src="./main.js"></script>
```

加载 webpack 生成的 bundle。

关键逻辑是什么：

浏览器并没有直接加载 `src/index.js`，而是加载 webpack 打包后的 `dist/main.js`。

为什么这样写：

这正好对应前两章讲过的关系：

```text
开发者写源码：src/index.js
webpack 处理源码：分析、转换、打包
浏览器加载产物：dist/main.js
```

运行结果或预期现象：

浏览器打开 `dist/index.html` 后，页面会出现一个一级标题：

```text
Hello webpack
```

初学者容易犯什么错：

不要在 HTML 中这样写：

```html
<script src="../src/index.js"></script>
```

这相当于绕过了 webpack，直接让浏览器加载源码文件。

在 webpack 项目中，更常见的流程是：

```text
源码放在 src/
构建产物放在 dist/
浏览器加载 dist/ 中的结果
```

不过，这里手动创建 `dist/index.html` 只是为了验证结果。后面讲 plugin 时，我们会使用 `HtmlWebpackPlugin` 自动生成 HTML，不再手动维护这个文件。

### 引入 webpack.config.js

刚才我们是直接通过命令行运行 webpack。对于最小例子来说没问题，但真实项目中，我们通常需要一个配置文件。

在项目根目录创建：

```text
webpack.config.js
```

写入：

```js
const path = require("path");

module.exports = {
  mode: "development",

  entry: "./src/index.js",

  output: {
    filename: "main.js",
    path: path.resolve(__dirname, "dist"),
  },
};
```

代码在做什么：

这份配置告诉 webpack：

```text
使用 development 模式
从 ./src/index.js 开始打包
输出文件名为 main.js
输出目录为 dist
```

关键逻辑是什么：

`entry` 是入口，决定 webpack 从哪里开始分析依赖。
`output` 是出口，决定打包结果输出到哪里。
`mode` 是模式，影响 webpack 内部默认优化行为。
`path.resolve(__dirname, "dist")` 用来生成 `dist` 目录的绝对路径。

为什么这样写：

webpack 可以通过 JavaScript 配置文件导出一个配置对象，官方配置总览中也说明，webpack 可以通过导出配置对象的 JavaScript 文件进行配置。([Webpack 文档](https://docs.webpack.js.org/configuration/overview?utm_source=chatgpt.com))

这里先只写最核心的三个配置：`mode`、`entry`、`output`。它们刚好对应我们目前最关心的三个问题：

```text
以什么模式构建？
从哪里开始？
输出到哪里？
```

运行结果或预期现象：

再次执行：

```bash
npx webpack
```

如果项目根目录下存在 `webpack.config.js`，webpack 会默认读取它。官方入门指南也说明，存在 `webpack.config.js` 时，`webpack` 命令会默认选择使用它。([webpack](https://webpack.docschina.org/guides/getting-started/?utm_source=chatgpt.com))

执行成功后，仍然会生成：

```text
dist/
  main.js
```

初学者容易犯什么错：

**错误一：把 `webpack.config.js` 放进了 `src` 目录。**

配置文件应该放在项目根目录，也就是和 `package.json` 同级：

```text
webpack-demo/
  package.json
  webpack.config.js
  src/
    index.js
```

**错误二：忘记引入 `path`。**

下面这种写法会报错：

```js
module.exports = {
  output: {
    filename: "main.js",
    path: path.resolve(__dirname, "dist"),
  },
};
```

因为 `path` 没有定义。需要先写：

```js
const path = require("path");
```

**错误三：`output.path` 直接写相对路径。**

不推荐这样写：

```js
output: {
  path: "./dist"
}
```

`output.path` 应该使用绝对路径，所以更常见的写法是：

```js
path: path.resolve(__dirname, "dist")
```

### 配置 npm scripts

每次都输入：

```bash
npx webpack
```

虽然可以运行，但真实项目中更常见的是把构建命令写进 `package.json` 的 `scripts` 中。

修改 `package.json`：

```json
{
  "name": "webpack-demo",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "build": "webpack"
  },
  "devDependencies": {
    "webpack": "...",
    "webpack-cli": "..."
  }
}
```

然后执行：

```bash
npm run build
```

代码在做什么：

`"build": "webpack"` 定义了一个名为 `build` 的脚本命令。
`npm run build` 会执行这个脚本。

关键逻辑是什么：

在 npm scripts 中，可以直接使用本地安装在 `node_modules` 中的命令。webpack 官方入门指南也说明，使用 npm scripts 可以像使用 `npx` 一样引用本地安装的 npm 包，这是 npm 项目中常见的做法。([webpack](https://webpack.docschina.org/guides/getting-started/?utm_source=chatgpt.com))

为什么这样写：

这样做有几个好处：

```text
命令更短
团队成员使用同一套命令
不依赖全局安装
后续可以扩展更多脚本
```

例如以后可以继续添加：

```json
{
  "scripts": {
    "build": "webpack",
    "dev": "webpack serve",
    "build:prod": "webpack --mode production"
  }
}
```

不过现在先只保留 `build` 即可，不急着引入开发服务器。

运行结果或预期现象：

执行：

```bash
npm run build
```

终端会显示 webpack 构建信息，并生成或更新：

```text
dist/main.js
```

初学者容易犯什么错：

**错误一：JSON 最后一项多写逗号。**

错误示例：

```json
{
  "scripts": {
    "build": "webpack",
  }
}
```

JSON 不允许最后一项后面多逗号，正确写法是：

```json
{
  "scripts": {
    "build": "webpack"
  }
}
```

**错误二：把 `scripts` 写到错误层级。**

错误示例：

```json
{
  "name": "webpack-demo",
  "devDependencies": {
    "scripts": {
      "build": "webpack"
    }
  }
}
```

`scripts` 应该和 `name`、`version`、`devDependencies` 同级。

### 拆分一个模块，验证依赖分析

到目前为止，我们只有一个入口文件。为了验证上一章讲过的“依赖图”，现在把代码拆成两个模块。

创建：

```text
src/message.js
```

写入：

```js
export function getMessage() {
  return "Hello webpack from module";
}
```

修改 `src/index.js`：

```js
import { getMessage } from "./message.js";

function createTitle() {
  const title = document.createElement("h1");
  title.textContent = getMessage();
  return title;
}

document.body.appendChild(createTitle());
```

然后重新执行：

```bash
npm run build
```

代码在做什么：

`message.js` 导出一个 `getMessage` 函数。
`index.js` 引入这个函数，并把返回值显示到页面中。

关键逻辑是什么：

`index.js` 通过：

```js
import { getMessage } from "./message.js";
```

声明自己依赖 `message.js`。

webpack 从入口 `src/index.js` 出发，会发现这个依赖，然后把 `message.js` 也纳入构建过程。

为什么这样写：

这个例子对应第二章的核心内容：

```text
模块之间通过 import 表达依赖
webpack 根据依赖关系形成依赖图
最终 bundle 包含入口需要的相关模块
```

运行结果或预期现象：

重新打开或刷新 `dist/index.html`，页面中的文字应该变成：

```text
Hello webpack from module
```

初学者容易犯什么错：

**错误一：导出和导入名字不一致。**

错误示例：

```js
// message.js
export function getMessage() {
  return "Hello webpack";
}
// index.js
import { message } from "./message.js";
```

这里 `message.js` 导出的是 `getMessage`，但 `index.js` 引入的是 `message`，名称不匹配。

正确写法：

```js
import { getMessage } from "./message.js";
```

**错误二：路径少写 `./`。**

错误示例：

```js
import { getMessage } from "message.js";
```

正确写法：

```js
import { getMessage } from "./message.js";
```

### 当前项目结构回顾

完成这一章后，项目结构应该类似：

```text
webpack-demo/
  dist/
    index.html
    main.js
  node_modules/
  package-lock.json
  package.json
  src/
    index.js
    message.js
  webpack.config.js
```

各部分职责如下：

| 文件或目录          | 作用                             |
| ------------------- | -------------------------------- |
| `src/`              | 存放开发者编写的源码             |
| `src/index.js`      | webpack 当前入口文件             |
| `src/message.js`    | 被入口文件依赖的普通模块         |
| `dist/`             | 存放构建后的结果                 |
| `dist/main.js`      | webpack 生成的 bundle            |
| `dist/index.html`   | 临时手写的 HTML，用来加载 bundle |
| `package.json`      | 记录项目依赖和脚本命令           |
| `webpack.config.js` | webpack 配置文件                 |
| `node_modules/`     | npm 安装的依赖包                 |

这里要特别注意：

```text
src 是源码目录
dist 是构建结果目录
```

一般不要手动修改 `dist/main.js`。
如果想改页面逻辑，应该修改 `src` 中的源码，然后重新执行构建。

### 小结：我们已经完成了最小构建闭环

这一章我们完成了一个 webpack 入门项目的最小闭环：

```text
创建项目
安装 webpack 和 webpack-cli
编写 src/index.js
执行第一次打包
生成 dist/main.js
用 HTML 加载打包结果
引入 webpack.config.js
配置 npm scripts
拆分 message.js 验证依赖分析
```

现在我们已经不只是停留在概念层面，而是真正看到了这条链路：

```text
src/index.js
  ↓
webpack 从入口开始分析依赖
  ↓
生成 dist/main.js
  ↓
浏览器通过 HTML 加载 main.js
  ↓
页面显示结果
```

这一章的重点不是配置有多复杂，而是要建立一个非常重要的实践直觉：

**webpack 项目通常不是直接运行源码，而是先把源码构建成产物，再让浏览器加载构建产物。**

下一章我们会继续沿着这个项目往下看，专门拆解 `webpack.config.js`。到时候会更系统地解释 `entry`、`output`、`mode`、`devtool`、`resolve` 等配置项分别解决什么问题。

## 第 4 章：读懂 webpack 配置文件

上一章我们已经搭好了第一个最小 webpack 项目，并写出了一个基础版 `webpack.config.js`：

```js
const path = require("path");

module.exports = {
  mode: "development",

  entry: "./src/index.js",

  output: {
    filename: "main.js",
    path: path.resolve(__dirname, "dist"),
  },
};
```

这一章我们不急着增加新功能，而是先把这份配置文件读懂。

webpack 配置文件的本质是：**告诉 webpack 如何从源码入口开始构建项目，以及把构建结果输出到哪里、以什么方式输出。**

webpack 官方文档也说明，webpack 可以不写配置文件直接运行；默认情况下，它会假设入口是 `src/index.js`，输出结果是 `dist/main.js`，但真实项目通常会通过根目录下的 `webpack.config.js` 来扩展默认行为。([webpack](https://webpack.js.org/configuration/?utm_source=chatgpt.com))

### 配置文件先整体看一遍

先看这份配置：

```js
const path = require("path");

module.exports = {
  mode: "development",

  entry: "./src/index.js",

  output: {
    filename: "main.js",
    path: path.resolve(__dirname, "dist"),
  },
};
```

这段代码在做什么：

它导出了一个 webpack 配置对象。webpack 运行时会读取这个对象，然后根据里面的配置决定如何构建项目。

关键逻辑是什么：

```text
mode   决定当前构建模式
entry  决定从哪里开始分析依赖
output 决定构建结果输出到哪里
```

为什么这样写：

webpack 需要知道三个最基本的问题：

```text
我现在是开发构建还是生产构建？
我从哪个文件开始打包？
打包结果放在哪里？
```

这三个问题分别对应 `mode`、`entry`、`output`。

运行结果或预期现象：

当你执行：

```bash
npm run build
```

webpack 会读取 `webpack.config.js`，从 `src/index.js` 开始构建，然后把结果输出到 `dist/main.js`。

初学者容易犯什么错：

很多人看到配置文件的第一反应是“我要把所有配置项都学完”。其实不需要。

webpack 配置项非常多，入门阶段应该先掌握最核心的几个：

```text
entry
output
mode
devtool
resolve
```

等这些理解清楚后，再学习 loader、plugin、optimization 等更复杂的内容。

### `entry`：从哪里开始打包

`entry` 表示入口。

可以把它理解成 webpack 构建项目时进入迷宫的第一个门。

例如：

```js
module.exports = {
  entry: "./src/index.js",
};
```

这段代码在做什么：

它告诉 webpack：从 `./src/index.js` 开始分析项目。

关键逻辑是什么：

webpack 会先读取 `src/index.js`，然后继续分析这个文件中的 `import` 或 `require`，再顺着依赖继续找其他模块。

为什么这样写：

上一章我们已经把 `src/index.js` 作为项目入口。现在在配置文件里显式写出来，可以让项目结构更清晰，也方便以后修改入口位置。

运行结果或预期现象：

如果 `src/index.js` 中有：

```js
import { getMessage } from "./message.js";

console.log(getMessage());
```

webpack 会从 `index.js` 出发，继续把 `message.js` 纳入依赖图。

初学者容易犯什么错：

**第一种错误：以为 entry 只能写文件名。**

错误示例：

```js
module.exports = {
  entry: "index.js",
};
```

如果 `index.js` 不是第三方包，也不是能被 webpack 正确解析的模块名，这种写法容易找不到文件。

更清晰的写法是：

```js
module.exports = {
  entry: "./src/index.js",
};
```

这里的 `./` 表示从当前项目目录开始找。

**第二种错误：把 entry 理解成“最终输出文件”。**

`entry` 不是最终打包结果。

它只是 webpack 开始分析依赖图的起点。真正的输出文件由 `output.filename` 决定。

也就是说：

```text
entry: "./src/index.js"
```

表示从哪里开始。

```text
output.filename: "main.js"
```

表示打包后叫什么。

这两个概念不要混在一起。

webpack 官方配置说明中也提到，入口配置决定 webpack 应该使用哪些模块开始构建依赖图。([Webpack 文档](https://docs.webpack.js.org/configuration/entry-context?utm_source=chatgpt.com))

### `output`：打包结果放在哪里

`output` 表示输出配置。

最常见的写法是：

```js
const path = require("path");

module.exports = {
  entry: "./src/index.js",

  output: {
    filename: "main.js",
    path: path.resolve(__dirname, "dist"),
  },
};
```

这段代码在做什么：

它告诉 webpack：打包后生成的文件叫 `main.js`，放到项目根目录下的 `dist` 文件夹中。

关键逻辑是什么：

```text
output.filename 决定输出文件名
output.path     决定输出目录
```

为什么这样写：

源码文件通常放在 `src` 中，构建产物通常放在 `dist` 中。

这样可以把“开发时写的源码”和“构建后给浏览器使用的文件”分开。

运行结果或预期现象：

执行构建后，会得到：

```text
dist/
  main.js
```

浏览器最终加载的是：

```html
<script src="./main.js"></script>
```

也就是构建产物，而不是 `src/index.js`。

初学者容易犯什么错：

**第一种错误：`output.path` 写成相对路径。**

错误示例：

```js
module.exports = {
  output: {
    filename: "main.js",
    path: "./dist",
  },
};
```

`output.path` 应该是一个绝对路径。webpack 官方文档也明确说明，`output.path` 用来指定输出目录，并且必须是绝对路径，通常可以使用 `path.resolve()` 配合 `__dirname` 来生成。([Webpack 文档](https://docs.webpack.js.org/configuration/output?utm_source=chatgpt.com))

正确写法：

```js
const path = require("path");

module.exports = {
  output: {
    filename: "main.js",
    path: path.resolve(__dirname, "dist"),
  },
};
```

**第二种错误：不理解 `__dirname`。**

`__dirname` 是 Node.js 中的一个变量，表示当前文件所在目录。

在这里，`webpack.config.js` 位于项目根目录，所以：

```js
path.resolve(__dirname, "dist")
```

大致可以理解成：

```text
项目根目录/dist
```

这样写的好处是，不管你在哪个操作系统上运行，都能得到更稳定的路径结果。

**第三种错误：直接修改 `dist/main.js`。**

`dist/main.js` 是构建结果，不是源码。

如果你发现页面显示不对，应该修改：

```text
src/index.js
src/message.js
```

然后重新执行：

```bash
npm run build
```

不要直接改 `dist/main.js`，因为下一次构建时它会被重新生成。

### `mode`：开发模式与生产模式

`mode` 表示构建模式。

目前我们写的是：

```js
module.exports = {
  mode: "development",
};
```

这段代码在做什么：

它告诉 webpack 当前使用开发模式构建。

关键逻辑是什么：

webpack 会根据 `mode` 启用一些默认行为。常见值有：

| mode 值         | 适合场景       | 直观理解               |
| --------------- | -------------- | ---------------------- |
| `"development"` | 本地开发       | 更关注调试体验         |
| `"production"`  | 上线构建       | 更关注压缩、优化和体积 |
| `"none"`        | 不使用默认优化 | 较少用于初学阶段       |

为什么这样写：

上一章我们还在学习和调试阶段，所以使用：

```js
mode: "development"
```

这样生成的代码相对更容易阅读，也更适合观察打包结果。

运行结果或预期现象：

如果使用开发模式，构建结果通常不会像生产模式那样被强力压缩，调试时更友好。

如果改成：

```js
module.exports = {
  mode: "production",
};
```

重新执行构建，你会发现 `dist/main.js` 里的代码通常会更紧凑、更难直接阅读。

初学者容易犯什么错：

**第一种错误：不写 mode。**

如果不写 `mode`，webpack 会有自己的默认行为，但终端可能会提示你应该显式设置 `mode`。

入门阶段建议明确写出来：

```js
mode: "development"
```

这样你知道当前构建目标是什么。

**第二种错误：开发时一直使用 production。**

生产模式更适合上线构建，但本地学习和调试时，代码被压缩后不方便观察。

因此现阶段推荐：

```js
mode: "development"
```

等后面讲生产构建时，再专门切换到：

```js
mode: "production"
```

webpack 官方 `mode` 文档也说明，`mode` 可以设置为 `development`、`production` 或 `none`，webpack 会根据模式启用相应的内置优化。([webpack](https://webpack.js.org/configuration/mode/?utm_source=chatgpt.com))

### `devtool`：让错误更容易定位

接下来讲一个非常实用的配置：`devtool`。

先看问题。

假设我们把 `src/message.js` 改成这样：

```js
export function getMessage() {
  throw new Error("message 出错了");
}
```

`src/index.js` 仍然是：

```js
import { getMessage } from "./message.js";

function createTitle() {
  const title = document.createElement("h1");
  title.textContent = getMessage();
  return title;
}

document.body.appendChild(createTitle());
```

这段代码在做什么：

`getMessage` 不再正常返回字符串，而是主动抛出一个错误。

关键逻辑是什么：

当 `index.js` 调用 `getMessage()` 时，程序会中断并在浏览器控制台报错。

为什么这样写：

我们故意制造一个错误，用来观察浏览器如何定位报错位置。

运行结果或预期现象：

页面可能不会正常显示标题，浏览器控制台会出现错误信息。

初学者容易犯什么错：

如果没有合适的 Source Map，浏览器可能会把错误定位到打包后的 `dist/main.js`，而不是你真正写错的 `src/message.js`。

这就会带来一个问题：

```text
我明明写的是 src/message.js
为什么错误提示跑到了 dist/main.js？
```

原因是浏览器加载的是打包结果，不是源码。

这时候就需要 `devtool`。

可以在配置中加入：

```js
const path = require("path");

module.exports = {
  mode: "development",

  entry: "./src/index.js",

  output: {
    filename: "main.js",
    path: path.resolve(__dirname, "dist"),
  },

  devtool: "eval-source-map",
};
```

这段代码在做什么：

它让 webpack 在构建时生成 Source Map 相关信息，帮助浏览器把打包后的代码映射回源码。

关键逻辑是什么：

`devtool` 控制是否生成 Source Map，以及用什么方式生成 Source Map。

为什么这样写：

开发阶段最重要的是快速定位问题。`eval-source-map` 在开发阶段能提供较好的源码映射效果，适合学习和调试使用。

运行结果或预期现象：

重新构建并打开页面后，浏览器控制台中的错误位置更有可能指向 `src/message.js`，而不是只指向 `dist/main.js`。

初学者容易犯什么错：

**第一种错误：以为 Source Map 是 webpack 报错修复工具。**

Source Map 不会自动修复错误，它只是帮助你更容易找到错误来自哪一份源码。

**第二种错误：随便复制一个 devtool 值。**

`devtool` 有很多可选值，不同值会影响构建速度、重新构建速度和调试质量。webpack 官方文档也说明，`devtool` 用来控制是否以及如何生成 Source Map，并且不同选项会显著影响构建和重新构建速度。([webpack](https://webpack.js.org/configuration/devtool/?utm_source=chatgpt.com))

入门阶段可以先记住：

```js
devtool: "eval-source-map"
```

适合开发调试。

后面讲生产构建时，我们再讨论生产环境是否要生成 Source Map，以及应该如何选择。

### `resolve`：webpack 如何寻找模块

前面我们写过：

```js
import { getMessage } from "./message.js";
```

这里写了完整文件名 `message.js`。

但在很多项目里，你也会看到：

```js
import { getMessage } from "./message";
```

少了 `.js` 后缀，webpack 仍然可能找到对应文件。

这和 `resolve` 配置有关。

例如：

```js
const path = require("path");

module.exports = {
  mode: "development",

  entry: "./src/index.js",

  output: {
    filename: "main.js",
    path: path.resolve(__dirname, "dist"),
  },

  resolve: {
    extensions: [".js", ".json"],
  },
};
```

这段代码在做什么：

它告诉 webpack：当导入模块时，如果没有写文件后缀，可以依次尝试 `.js`、`.json`。

关键逻辑是什么：

当 webpack 看到：

```js
import { getMessage } from "./message";
```

它会尝试寻找：

```text
./message.js
./message.json
```

找到匹配文件后，就完成模块解析。

为什么这样写：

这样可以让导入语句更简洁。

运行结果或预期现象：

如果项目中存在：

```text
src/message.js
```

那么下面这种写法可以正常工作：

```js
import { getMessage } from "./message";
```

初学者容易犯什么错：

**第一种错误：以为所有后缀都能自动省略。**

webpack 只会按照 `resolve.extensions` 中列出的后缀去尝试。

例如，如果你以后使用 TypeScript：

```text
src/message.ts
```

但 `resolve.extensions` 没有写 `.ts`，那么下面这种写法可能找不到：

```js
import { getMessage } from "./message";
```

需要配置：

```js
resolve: {
  extensions: [".js", ".json", ".ts"],
}
```

当然，TypeScript 还需要对应 loader 或其他处理方式，这个后面再讲。

webpack 官方 `resolve` 文档说明，`resolve` 用于改变模块解析方式，其中 `resolve.extensions` 表示解析文件时会尝试的扩展名，默认包含 `.js`、`.json`、`.wasm`。([Webpack 文档](https://docs.webpack.js.org/configuration/resolve?utm_source=chatgpt.com))

**第二种错误：滥用省略后缀。**

省略后缀虽然方便，但初学阶段建议先写完整一点：

```js
import { getMessage } from "./message.js";
```

等你理解了 `resolve.extensions` 的作用，再根据团队规范决定是否省略。

### `resolve.alias`：给路径起别名

当项目变大后，路径可能会变得很长。

例如：

```js
import { formatName } from "../../../utils/format.js";
import { request } from "../../../services/request.js";
```

这种路径有两个问题：

```text
层级太多，不容易读
移动文件位置后，路径容易失效
```

这时可以使用 `resolve.alias` 给常用目录起别名。

例如：

```js
const path = require("path");

module.exports = {
  mode: "development",

  entry: "./src/index.js",

  output: {
    filename: "main.js",
    path: path.resolve(__dirname, "dist"),
  },

  resolve: {
    alias: {
      "@": path.resolve(__dirname, "src"),
    },
    extensions: [".js", ".json"],
  },
};
```

这段代码在做什么：

它把 `@` 映射到项目的 `src` 目录。

关键逻辑是什么：

配置后，下面这种路径：

```js
import { getMessage } from "@/message.js";
```

大致等价于：

```js
import { getMessage } from "./src/message.js";
```

但实际写代码时，`@` 会从 `src` 目录开始解析。

为什么这样写：

当项目层级变深时，别名可以减少大量 `../../../` 这样的相对路径，让代码更容易维护。

运行结果或预期现象：

如果 `src/message.js` 存在，那么在 `src/index.js` 中可以写：

```js
import { getMessage } from "@/message.js";

function createTitle() {
  const title = document.createElement("h1");
  title.textContent = getMessage();
  return title;
}

document.body.appendChild(createTitle());
```

重新执行：

```bash
npm run build
```

正常情况下仍然可以构建成功。

初学者容易犯什么错：

**第一种错误：以为 `@` 是 webpack 默认支持的。**

不是。

`@` 只是一个常见约定，必须自己配置：

```js
resolve: {
  alias: {
    "@": path.resolve(__dirname, "src"),
  },
}
```

webpack 官方文档中也提到，`resolve.alias` 可以用来创建别名，让导入或 require 某些模块更容易。([Webpack 文档](https://docs.webpack.js.org/configuration/resolve?utm_source=chatgpt.com))

**第二种错误：配置了 webpack alias，但编辑器仍然报红。**

这是一个常见现象。

webpack 知道 `@` 是什么，不代表你的编辑器、TypeScript 或 ESLint 也一定知道。

这不是 webpack 构建失败，而是其他工具没有同步配置路径别名。

后面讲 TypeScript 或工程化协作时，我们会再展开这个问题。

**第三种错误：小项目过早使用大量别名。**

别名不是越多越好。

入门项目中，一个 `@` 指向 `src` 就足够了。过多别名反而会增加理解成本。

### 配置文件常见写法与路径问题

现在我们把本章目前讲过的内容整理成一个更完整的基础配置：

```js
const path = require("path");

module.exports = {
  mode: "development",

  entry: "./src/index.js",

  output: {
    filename: "main.js",
    path: path.resolve(__dirname, "dist"),
  },

  devtool: "eval-source-map",

  resolve: {
    alias: {
      "@": path.resolve(__dirname, "src"),
    },
    extensions: [".js", ".json"],
  },
};
```

这段代码在做什么：

它配置了一个适合入门阶段使用的 webpack 开发构建：

```text
从 src/index.js 入口开始
输出 dist/main.js
使用 development 模式
开启源码映射
支持 @ 路径别名
支持省略 .js 和 .json 后缀
```

关键逻辑是什么：

这份配置围绕两个问题展开：

```text
构建流程怎么走？
模块路径怎么找？
```

`entry`、`output`、`mode` 解决构建流程问题。
`devtool` 解决调试定位问题。
`resolve` 解决模块路径解析问题。

为什么这样写：

这份配置不复杂，但已经覆盖了初学 webpack 时最常见的几个配置点。它不会让你过早进入 loader、plugin、性能优化等内容，同时又能支撑后续继续扩展。

运行结果或预期现象：

执行：

```bash
npm run build
```

项目会生成：

```text
dist/
  main.js
```

如果代码中出现错误，浏览器控制台会更容易定位到源码文件。
如果代码中使用 `@/message.js` 这样的路径，webpack 也能根据别名找到对应模块。

初学者容易犯什么错：

**第一种错误：配置文件位置不对。**

推荐结构是：

```text
webpack-demo/
  package.json
  webpack.config.js
  src/
    index.js
    message.js
```

不要写成：

```text
webpack-demo/
  src/
    webpack.config.js
    index.js
```

webpack 默认会在项目根目录寻找配置文件。

**第二种错误：路径基准混乱。**

在配置里看到路径时，要区分两类：

```text
entry 中的 "./src/index.js" 是入口请求路径
output.path 必须是绝对文件系统路径
resolve.alias 也通常使用绝对路径
```

所以你会看到：

```js
entry: "./src/index.js"
```

但 `output.path` 要写成：

```js
path: path.resolve(__dirname, "dist")
```

这不是风格不统一，而是它们的用途不同。

**第三种错误：复制配置时忘记安装相关能力。**

这一章目前只用了 webpack 自带配置，没有安装 loader 或 plugin。

但你以后看到类似：

```js
module: {
  rules: [
    {
      test: /\.css$/,
      use: ["style-loader", "css-loader"],
    },
  ];
}
```

这时就不能只复制配置，还要安装对应 npm 包。

例如：

```bash
npm install --save-dev style-loader css-loader
```

后面讲 loader 时，我们会专门处理这个问题。

### 这一章先不要急着学完所有配置

webpack 配置很庞大，但入门阶段不要试图一次性掌握所有配置。

目前你只需要形成这个结构感：

| 配置项    | 解决的问题         | 入门阶段怎么理解                          |
| --------- | ------------------ | ----------------------------------------- |
| `mode`    | 当前构建目标是什么 | 开发用 `development`，上线用 `production` |
| `entry`   | 从哪里开始打包     | 依赖图的起点                              |
| `output`  | 打包结果放哪里     | 构建产物的文件名和目录                    |
| `devtool` | 如何调试源码       | 帮浏览器把错误定位回源码                  |
| `resolve` | 如何寻找模块       | 控制后缀、省略路径、路径别名等            |

到这里，你已经能读懂一个基础 webpack 配置文件了。

### 小结：配置不是背诵项，而是问题答案

这一章我们拆解了 webpack 配置文件中最基础、最常见的几个部分：

```text
mode：告诉 webpack 当前是开发构建还是生产构建
entry：告诉 webpack 从哪里开始分析依赖
output：告诉 webpack 构建产物输出到哪里
devtool：帮助开发者更容易定位源码错误
resolve：告诉 webpack 如何寻找模块
```

更重要的是，我们把配置和问题对应起来了：

```text
不知道从哪里开始构建 → 看 entry
不知道打包结果在哪里 → 看 output
不知道为什么代码被压缩 → 看 mode
不知道报错为什么指向 dist/main.js → 看 devtool
不知道路径为什么找不到 → 看 resolve
```

学习 webpack 配置时，不要先问“这个配置项怎么背”，而要先问：

**它在解决项目中的什么问题？**

下一章我们会进入 webpack 入门中最重要的扩展机制之一：loader。

到目前为止，webpack 已经能处理 JavaScript 模块。但如果我们想在 `index.js` 中写：

```js
import "./style.css";
```

webpack 应该怎么理解 CSS？
如果我们想引入图片、字体、TypeScript，又该怎么处理？

这些问题都会在下一章通过 loader 和资源处理机制展开。

## 第 5 章：Loader：让 webpack 看懂更多文件

前几章我们一直围绕 JavaScript 文件展开：`src/index.js` 作为入口，`message.js` 作为普通模块，webpack 顺着 `import` 分析依赖，然后生成 `dist/main.js`。

但真实前端项目不可能只有 JavaScript。

一个页面通常还会有：

```text
CSS 样式
图片
字体
SVG 图标
TypeScript
JSX
Sass / Less
Vue 单文件组件
```

问题来了：

如果我们在 JavaScript 里写：

```js
import "./style.css";
```

webpack 应该怎么理解这个 CSS 文件？

如果我们写：

```js
import logoUrl from "./logo.png";
```

webpack 又应该怎么处理图片？

这一章要讲的 loader，就是 webpack 处理“非普通 JavaScript 文件”的重要机制。

简单说：

**loader 负责把某类文件转换成 webpack 能继续处理的模块。**

webpack 官方文档对 loader 的定位也是：loader 可以对文件进行预处理，使 webpack 能够打包 JavaScript 之外的静态资源，例如 CSS、图片或 TypeScript 等。([webpack](https://webpack.js.org/loaders/?utm_source=chatgpt.com))

### loader 是什么

先用一个直观类比理解 loader。

webpack 像一个工厂，入口文件是原材料进入工厂的第一站。

但是工厂里会遇到不同类型的材料：

```text
.js    可以直接加工
.css   需要先转换
.png   需要先处理成资源路径
.ts    需要先转成 JavaScript
.scss  需要先转成 CSS
```

loader 就像不同工序上的“转换机器”。

比如：

```text
CSS 文件       → css-loader / style-loader 处理
图片文件       → webpack 5 Asset Modules 处理
TypeScript 文件 → ts-loader 或 babel-loader 处理
现代 JS 语法    → babel-loader 处理
```

先看一个还没有配置 loader 的例子。

假设我们在上一章的项目中新增：

```text
src/
  index.js
  message.js
  style.css
```

`src/style.css`：

```css
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #f5f5f5;
}

h1 {
  color: #1677ff;
}
```

然后修改 `src/index.js`：

```js
import { getMessage } from "./message.js";
import "./style.css";

function createTitle() {
  const title = document.createElement("h1");
  title.textContent = getMessage();
  return title;
}

document.body.appendChild(createTitle());
```

代码在做什么：

`index.js` 除了引入 `message.js`，还引入了 `style.css`。

关键逻辑是什么：

```js
import "./style.css";
```

这行代码表示：当前入口模块依赖这份 CSS 样式。

为什么这样写：

在现代前端项目中，样式经常和组件或页面逻辑放在一起维护。谁需要某份样式，谁就直接引入它，这样依赖关系更清晰。

运行结果或预期现象：

如果此时没有配置 CSS 相关 loader，执行：

```bash
npm run build
```

webpack 很可能会报错，提示它不知道如何处理 `.css` 文件。

初学者容易犯什么错：

很多人会以为：

```js
import "./style.css";
```

是浏览器天然支持的行为。

实际上，这里的 CSS 导入是由 webpack 在构建阶段处理的。浏览器最终加载的是构建结果，不是直接理解这行源码。

这正是 loader 出场的原因。

### `module.rules`：告诉 webpack 遇到某类文件该怎么办

loader 通常配置在 `webpack.config.js` 的 `module.rules` 中。

先看结构：

```js
module.exports = {
  module: {
    rules: [
      {
        test: /\.css$/i,
        use: ["style-loader", "css-loader"],
      },
    ],
  },
};
```

这段配置可以先读成一句话：

**当 webpack 遇到以 `.css` 结尾的文件时，使用 `css-loader` 和 `style-loader` 处理它。**

完整配置可以写成：

```js
const path = require("path");

module.exports = {
  mode: "development",

  entry: "./src/index.js",

  output: {
    filename: "main.js",
    path: path.resolve(__dirname, "dist"),
  },

  devtool: "eval-source-map",

  resolve: {
    alias: {
      "@": path.resolve(__dirname, "src"),
    },
    extensions: [".js", ".json"],
  },

  module: {
    rules: [
      {
        test: /\.css$/i,
        use: ["style-loader", "css-loader"],
      },
    ],
  },
};
```

代码在做什么：

这份配置在前一章基础上增加了 `module.rules`，让 webpack 知道如何处理 CSS 文件。

关键逻辑是什么：

```js
test: /\.css$/i
```

表示匹配 `.css` 文件。

```js
use: ["style-loader", "css-loader"]
```

表示匹配到的 CSS 文件交给这两个 loader 处理。

为什么这样写：

webpack 默认不能直接把 CSS 当作 JavaScript 模块执行。
`css-loader` 负责让 webpack 能够理解 CSS 中的 `@import` 和 `url()` 等依赖关系，`style-loader` 则会把处理后的样式注入到页面 DOM 中。官方文档也说明，`style-loader` 通常和 `css-loader` 链式配合使用：`css-loader` 解释 CSS，`style-loader` 将结果注入 DOM。([Webpack 文档](https://docs.webpack.js.org/loaders/style-loader?utm_source=chatgpt.com))

运行结果或预期现象：

安装依赖后重新构建并打开页面，`h1` 应该会变成蓝色，页面背景也会变成浅灰色。

初学者容易犯什么错：

配置了 loader 还不够，还必须安装对应 npm 包。

执行：

```bash
npm install --save-dev css-loader style-loader
```

然后再运行：

```bash
npm run build
```

如果只写配置但没有安装包，webpack 会提示找不到对应 loader。

### `test`、`use`、`exclude` 分别做什么

在 webpack 配置中，loader 规则最常见的三个字段是：

```js
{
  test: /\.css$/i,
  use: ["style-loader", "css-loader"],
  exclude: /node_modules/
}
```

它们分别解决不同问题。

**`test`：匹配哪些文件**

```js
test: /\.css$/i
```

意思是：匹配所有 `.css` 结尾的文件。

这里用的是正则表达式。

```text
\.css$ 表示以 .css 结尾
i 表示忽略大小写
```

所以它可以匹配：

```text
style.css
reset.css
theme.CSS
```

**`use`：用哪些 loader 处理**

```js
use: ["style-loader", "css-loader"]
```

意思是：匹配到 CSS 文件后，用这两个 loader 处理。

需要注意，loader 链的执行顺序不是从左到右，而是从右到左。webpack 文档也说明，loader 支持链式调用，并且通常按照从右到左、从下到上的顺序执行。([Webpack 中文](https://webpack.js.cn/concepts/loaders/?utm_source=chatgpt.com))

所以：

```js
use: ["style-loader", "css-loader"]
```

实际可以理解为：

```text
先执行 css-loader
再执行 style-loader
```

为什么不能写反？

错误示例：

```js
use: ["css-loader", "style-loader"]
```

这样会让执行顺序变成：

```text
先执行 style-loader
再执行 css-loader
```

这通常不是我们想要的处理流程。

**`exclude`：排除哪些文件**

处理 JavaScript 时，我们经常会写：

```js
{
  test: /\.js$/i,
  exclude: /node_modules/,
  use: "babel-loader"
}
```

意思是：处理 `.js` 文件，但排除 `node_modules` 目录。

为什么要排除？

`node_modules` 里通常是第三方依赖，文件很多。如果每次构建都处理它们，速度会明显变慢。入门阶段可以先记住：处理业务源码时，一般会排除 `node_modules`。

### 处理 CSS：`css-loader` 与 `style-loader`

现在我们完整跑一遍 CSS 示例。

第一步，安装依赖：

```bash
npm install --save-dev css-loader style-loader
```

第二步，创建 `src/style.css`：

```css
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #f5f5f5;
}

h1 {
  padding: 24px;
  color: #1677ff;
}
```

第三步，在 `src/index.js` 中引入：

```js
import { getMessage } from "./message.js";
import "./style.css";

function createTitle() {
  const title = document.createElement("h1");
  title.textContent = getMessage();
  return title;
}

document.body.appendChild(createTitle());
```

第四步，配置 webpack：

```js
const path = require("path");

module.exports = {
  mode: "development",

  entry: "./src/index.js",

  output: {
    filename: "main.js",
    path: path.resolve(__dirname, "dist"),
  },

  module: {
    rules: [
      {
        test: /\.css$/i,
        use: ["style-loader", "css-loader"],
      },
    ],
  },
};
```

第五步，执行构建：

```bash
npm run build
```

代码在做什么：

`style.css` 定义页面样式。
`index.js` 引入这份 CSS。
webpack 通过 `module.rules` 找到 CSS 处理规则，然后用 `css-loader` 和 `style-loader` 处理它。

关键逻辑是什么：

处理链路可以理解为：

```text
style.css
  ↓
css-loader 让 webpack 理解 CSS 内容和依赖
  ↓
style-loader 把样式注入页面
  ↓
浏览器看到样式生效
```

为什么这样写：

我们希望样式也进入 webpack 的依赖图。

也就是说，`index.js` 不只声明自己依赖 `message.js`，还声明自己依赖 `style.css`。这样 webpack 就可以统一管理页面需要的代码和样式。

运行结果或预期现象：

浏览器打开 `dist/index.html` 后，页面应该显示：

```text
Hello webpack from module
```

并且：

```text
页面背景是浅灰色
标题文字是蓝色
标题有内边距
```

初学者容易犯什么错：

**第一种错误：只安装 `css-loader`，忘记 `style-loader`。**

如果只有 `css-loader`，webpack 可以理解 CSS，但样式不一定会自动插入页面。入门阶段配合使用：

```js
use: ["style-loader", "css-loader"]
```

更容易看到效果。

**第二种错误：loader 顺序写反。**

正确：

```js
use: ["style-loader", "css-loader"]
```

错误：

```js
use: ["css-loader", "style-loader"]
```

记忆方式：

```text
写在右边的 loader 先执行
写在左边的 loader 后执行
```

**第三种错误：忘记在入口文件中引入 CSS。**

即使配置了 loader，如果没有写：

```js
import "./style.css";
```

webpack 也不会知道这份 CSS 是当前入口需要的资源。

### 处理图片和字体：Asset Modules

在 webpack 5 中，图片、字体这类资源通常可以使用 Asset Modules 处理。

Asset Modules 是 webpack 5 内置的资源模块能力，可以在不额外安装 `file-loader`、`url-loader`、`raw-loader` 的情况下处理图片、字体、图标等资源。([Webpack 文档](https://docs.webpack.js.org/guides/asset-modules?utm_source=chatgpt.com))

先创建目录：

```text
src/
  assets/
    logo.png
```

这里你可以放一张任意图片，命名为 `logo.png`。

然后修改 `src/index.js`：

```js
import { getMessage } from "./message.js";
import "./style.css";
import logoUrl from "./assets/logo.png";

function createTitle() {
  const title = document.createElement("h1");
  title.textContent = getMessage();
  return title;
}

function createLogo() {
  const img = document.createElement("img");
  img.src = logoUrl;
  img.alt = "Logo";
  img.width = 120;
  return img;
}

document.body.appendChild(createLogo());
document.body.appendChild(createTitle());
```

接着修改 `webpack.config.js`：

```js
const path = require("path");

module.exports = {
  mode: "development",

  entry: "./src/index.js",

  output: {
    filename: "main.js",
    path: path.resolve(__dirname, "dist"),
    assetModuleFilename: "assets/[name][hash][ext]",
  },

  module: {
    rules: [
      {
        test: /\.css$/i,
        use: ["style-loader", "css-loader"],
      },
      {
        test: /\.(png|jpg|jpeg|gif|svg)$/i,
        type: "asset/resource",
      },
    ],
  },
};
```

代码在做什么：

`index.js` 中通过：

```js
import logoUrl from "./assets/logo.png";
```

引入图片资源。

webpack 配置中新增了一条规则：

```js
{
  test: /\.(png|jpg|jpeg|gif|svg)$/i,
  type: "asset/resource",
}
```

这条规则告诉 webpack：遇到图片文件时，把它当作资源模块处理，并输出成单独文件。

关键逻辑是什么：

`asset/resource` 会把资源文件发送到输出目录，并导出最终的 URL。webpack 官方文档也说明，`asset/resource` 会输出一个单独文件，并返回它的 URL。([Webpack 文档](https://docs.webpack.js.org/guides/asset-modules?utm_source=chatgpt.com))

所以：

```js
import logoUrl from "./assets/logo.png";
```

得到的 `logoUrl` 不是图片内容本身，而是构建后图片的访问路径。

为什么这样写：

图片不像普通 JavaScript 函数一样可以直接执行。我们真正需要的是：构建时把图片复制到合适目录，运行时让页面通过正确 URL 加载它。

运行结果或预期现象：

执行：

```bash
npm run build
```

构建后可能得到：

```text
dist/
  main.js
  assets/
    logoa1b2c3d4.png
```

浏览器打开页面后，应该能看到图片和标题。

初学者容易犯什么错：

**第一种错误：以为 `logoUrl` 是原始文件路径。**

源码里写的是：

```js
import logoUrl from "./assets/logo.png";
```

但构建后图片可能变成：

```text
assets/logoa1b2c3d4.png
```

这是正常现象。webpack 会根据配置输出资源，并生成最终引用地址。

**第二种错误：图片文件路径写错。**

如果图片实际位置是：

```text
src/assets/logo.png
```

那么从 `src/index.js` 引入时应写：

```js
import logoUrl from "./assets/logo.png";
```

不要写成：

```js
import logoUrl from "../assets/logo.png";
```

路径要从当前文件位置出发判断。

**第三种错误：webpack 4 教程和 webpack 5 写法混用。**

很多旧教程会使用：

```text
file-loader
url-loader
raw-loader
```

在 webpack 5 中，很多这类场景可以优先考虑 Asset Modules。旧 loader 不是完全不能用，但入门阶段建议先掌握 webpack 5 的内置资源模块能力。

### `asset/resource`、`asset/inline`、`asset` 的区别

webpack 5 的 Asset Modules 有几种常见类型。

入门阶段先掌握三个：

| 类型             | 作用                              | 适合场景                      |
| ---------------- | --------------------------------- | ----------------------------- |
| `asset/resource` | 输出单独文件，并导出 URL          | 较大的图片、字体、视频等      |
| `asset/inline`   | 把资源转成 Data URL 内联进 bundle | 很小的图标                    |
| `asset`          | 在单独文件和内联之间自动选择      | 想让 webpack 根据大小自动判断 |

先看 `asset/resource`：

```js
{
  test: /\.(png|jpg|jpeg|gif|svg)$/i,
  type: "asset/resource",
}
```

它会输出单独文件。

再看 `asset/inline`：

```js
{
  test: /\.svg$/i,
  type: "asset/inline",
}
```

它会把资源转换成 Data URL，直接内联到打包结果里。

再看 `asset`：

```js
{
  test: /\.(png|jpg|jpeg|gif|svg)$/i,
  type: "asset",
  parser: {
    dataUrlCondition: {
      maxSize: 4 * 1024,
    },
  },
}
```

这段配置的意思是：

```text
小于 4KB 的资源内联
大于等于 4KB 的资源输出成单独文件
```

代码在做什么：

`type: "asset"` 让 webpack 根据资源大小自动选择处理方式。

关键逻辑是什么：

`parser.dataUrlCondition.maxSize` 控制内联阈值。

为什么这样写：

很小的图片如果单独请求，可能得不偿失；内联进 bundle 可以减少请求。
较大的图片如果内联，会让 JS bundle 变得过大，反而影响加载。

运行结果或预期现象：

小图标可能不会出现在 `dist/assets` 目录中，而是被内联进 JS。
大图片会输出成单独文件。

初学者容易犯什么错：

不要盲目把所有图片都内联。

错误理解：

```text
内联可以减少请求，所以所有图片都 inline
```

更合理的理解是：

```text
小资源可以考虑内联
大资源更适合单独输出
```

### 处理现代 JavaScript：Babel 与 webpack 的关系

到目前为止，我们处理了 CSS 和图片。

接下来讲一个非常常见的问题：

webpack 和 Babel 到底是什么关系？

先说结论：

```text
webpack 负责打包
Babel 负责 JavaScript 语法转换
babel-loader 负责把 Babel 接入 webpack
```

也就是说，webpack 本身不是 Babel。

如果你写了较新的 JavaScript 语法，希望转换成更多浏览器能理解的代码，通常需要 Babel。`babel-loader` 的官方说明也指出，它允许在 webpack 中使用 Babel 转译 JavaScript 文件，从而使用较新的 JavaScript 特性或 JSX，并转换为浏览器可理解的代码。([Webpack 文档](https://docs.webpack.js.org/loaders/babel-loader?utm_source=chatgpt.com))

例如，我们在 `src/message.js` 中写：

```js
const user = {
  profile: {
    name: "Alice",
  },
};

export function getMessage() {
  return `Hello, ${user?.profile?.name ?? "webpack"}`;
}
```

这里用到了：

```text
可选链：?.
空值合并：??
模板字符串：``
```

现代浏览器基本支持这些语法，但如果你的项目需要兼容更旧的浏览器，就可能需要 Babel 转换。

安装依赖：

```bash
npm install --save-dev babel-loader @babel/core @babel/preset-env
```

然后修改 `webpack.config.js`：

```js
const path = require("path");

module.exports = {
  mode: "development",

  entry: "./src/index.js",

  output: {
    filename: "main.js",
    path: path.resolve(__dirname, "dist"),
    assetModuleFilename: "assets/[name][hash][ext]",
  },

  module: {
    rules: [
      {
        test: /\.js$/i,
        exclude: /node_modules/,
        use: {
          loader: "babel-loader",
          options: {
            presets: ["@babel/preset-env"],
          },
        },
      },
      {
        test: /\.css$/i,
        use: ["style-loader", "css-loader"],
      },
      {
        test: /\.(png|jpg|jpeg|gif|svg)$/i,
        type: "asset/resource",
      },
    ],
  },
};
```

代码在做什么：

新增了一条 JavaScript 处理规则：

```js
{
  test: /\.js$/i,
  exclude: /node_modules/,
  use: {
    loader: "babel-loader",
    options: {
      presets: ["@babel/preset-env"],
    },
  },
}
```

它会让 webpack 在处理 `.js` 文件时，先交给 Babel 转换。

关键逻辑是什么：

```text
webpack 遇到 .js 文件
  ↓
排除 node_modules
  ↓
交给 babel-loader
  ↓
babel-loader 调用 Babel
  ↓
Babel 根据 @babel/preset-env 转换语法
  ↓
webpack 继续打包
```

为什么这样写：

`@babel/preset-env` 是 Babel 中非常常用的预设，用来根据目标环境处理现代 JavaScript 语法转换。Babel 官方文档也将它描述为一个智能预设，让开发者可以使用最新 JavaScript，而不用手动管理每个具体语法转换插件。([Babel 中文网](https://babel.nodejs.cn/docs/babel-preset-env/?utm_source=chatgpt.com))

运行结果或预期现象：

执行：

```bash
npm run build
```

构建成功后，页面仍然正常显示：

```text
Hello, Alice
```

如果目标浏览器需要转换某些语法，Babel 会在构建阶段完成对应处理。

初学者容易犯什么错：

**第一种错误：以为安装 Babel 就会自动生效。**

安装了这些包：

```bash
npm install --save-dev babel-loader @babel/core @babel/preset-env
```

还不够，必须在 webpack 配置中写规则：

```js
{
  test: /\.js$/i,
  exclude: /node_modules/,
  use: {
    loader: "babel-loader",
    options: {
      presets: ["@babel/preset-env"],
    },
  },
}
```

**第二种错误：以为 webpack 会自动把所有新语法转旧。**

webpack 主要负责模块打包。
JavaScript 语法转换通常由 Babel 负责。

**第三种错误：忘记排除 `node_modules`。**

不写：

```js
exclude: /node_modules/
```

可能导致构建速度明显变慢。大多数入门项目都应该先排除第三方依赖目录。

### loader 执行顺序为什么容易写反

loader 顺序是初学者最容易踩坑的地方之一。

来看一个 Sass 的例子。虽然这一章不深入 Sass，但这个例子非常适合理解顺序。

如果我们要处理 `.scss` 文件，通常会看到：

```js
{
  test: /\.scss$/i,
  use: ["style-loader", "css-loader", "sass-loader"],
}
```

它的实际执行顺序是：

```text
sass-loader
  ↓
css-loader
  ↓
style-loader
```

为什么？

因为 webpack loader 链从右往左执行。

也就是说：

```js
use: ["style-loader", "css-loader", "sass-loader"]
```

可以理解成加工流水线：

```text
原始 SCSS
  ↓
sass-loader：把 SCSS 编译成 CSS
  ↓
css-loader：让 webpack 理解 CSS
  ↓
style-loader：把 CSS 注入页面
```

如果写成：

```js
use: ["sass-loader", "css-loader", "style-loader"]
```

执行顺序就会变成：

```text
style-loader
  ↓
css-loader
  ↓
sass-loader
```

这就乱了。

代码在做什么：

这段配置描述了处理 `.scss` 文件时需要经过的多个 loader。

关键逻辑是什么：

越靠右的 loader 越先处理原始文件，越靠左的 loader 越接近最终交给 webpack 的结果。

为什么这样写：

因为不同 loader 接收的输入格式不一样。

`style-loader` 不认识原始 SCSS。
`css-loader` 需要处理 CSS。
`sass-loader` 才负责把 SCSS 变成 CSS。

运行结果或预期现象：

顺序正确时，SCSS 能正常变成页面样式。
顺序错误时，构建可能失败，或者样式无法正确生效。

初学者容易犯什么错：

记忆成“从左到右执行”。

更推荐记成：

```text
use 数组看起来从左到右写
loader 实际从右到左执行
```

或者用一句话记：

**离原始文件越近的转换，越应该写在右边。**

### 当前 webpack 配置回顾

经过这一章扩展，我们的配置已经变成：

```js
const path = require("path");

module.exports = {
  mode: "development",

  entry: "./src/index.js",

  output: {
    filename: "main.js",
    path: path.resolve(__dirname, "dist"),
    assetModuleFilename: "assets/[name][hash][ext]",
  },

  devtool: "eval-source-map",

  resolve: {
    alias: {
      "@": path.resolve(__dirname, "src"),
    },
    extensions: [".js", ".json"],
  },

  module: {
    rules: [
      {
        test: /\.js$/i,
        exclude: /node_modules/,
        use: {
          loader: "babel-loader",
          options: {
            presets: ["@babel/preset-env"],
          },
        },
      },
      {
        test: /\.css$/i,
        use: ["style-loader", "css-loader"],
      },
      {
        test: /\.(png|jpg|jpeg|gif|svg)$/i,
        type: "asset/resource",
      },
    ],
  },
};
```

这份配置已经能处理：

```text
JavaScript
现代 JavaScript 语法转换
CSS
图片资源
路径别名
Source Map
```

对应项目结构可以是：

```text
webpack-demo/
  dist/
    index.html
    main.js
    assets/
      logoa1b2c3d4.png
  src/
    assets/
      logo.png
    index.js
    message.js
    style.css
  package.json
  webpack.config.js
```

注意，目前 `dist/index.html` 仍然是我们手写的。

下一章讲 plugin 时，会解决这个问题：让 webpack 自动生成 HTML，并自动把构建后的 JS 文件注入进去。

### 常见问题：为什么我配置了 loader 还是报错

**问题一：loader 包没有安装**

配置里写了：

```js
use: ["style-loader", "css-loader"]
```

但没有执行：

```bash
npm install --save-dev style-loader css-loader
```

这时 webpack 会提示找不到对应 loader。

解决方式：安装缺失的 loader。

------

**问题二：正则没有匹配到文件**

例如你写了：

```js
test: /\.css$/
```

但文件实际叫：

```text
style.CSS
```

某些环境下可能匹配不到。

可以写成：

```js
test: /\.css$/i
```

`i` 表示忽略大小写。

------

**问题三：loader 顺序写错**

CSS 正确写法：

```js
use: ["style-loader", "css-loader"]
```

不要写成：

```js
use: ["css-loader", "style-loader"]
```

------

**问题四：文件没有被入口引用**

配置了图片规则，不代表所有图片都会自动进入构建结果。

如果没有写：

```js
import logoUrl from "./assets/logo.png";
```

webpack 通常不会主动处理这张图片。

这和前面讲过的依赖图是一致的：

```text
进入依赖图的资源，才会被 webpack 处理
```

------

**问题五：复制了旧教程配置**

如果教程里使用：

```text
file-loader
url-loader
raw-loader
```

需要先判断教程基于 webpack 4 还是 webpack 5。

在 webpack 5 中，图片、字体等资源可以优先学习 Asset Modules，避免一开始安装太多额外 loader。

### 小结：loader 解决“某类文件如何转换”的问题

这一章我们讲了 webpack 入门中非常关键的一块：loader。

可以用这几句话总结：

```text
webpack 默认主要理解 JavaScript 和 JSON
loader 让 webpack 能够处理更多类型的文件
module.rules 用来声明某类文件应该如何处理
test 负责匹配文件
use 负责指定 loader
exclude 负责排除不需要处理的文件
loader 链通常从右到左执行
```

现在我们已经能让 webpack 处理：

```text
CSS
图片
现代 JavaScript 语法
```

也就是说，webpack 已经不只是“打包 JS 文件”，而是开始管理项目中的多种资源。

不过，loader 主要解决的是：

```text
某一种文件应该如何被转换
```

下一章要讲的 plugin，则解决另一个层面的问题：

```text
如何增强整个构建流程
```

比如：

```text
自动生成 HTML
自动清理 dist 目录
注入环境变量
参与构建生命周期
```

如果说 loader 更像“文件转换工序”，那么 plugin 更像“控制和扩展整条生产线的管理工具”。

## 第 6 章：Plugin：扩展 webpack 的构建能力

上一章我们学习了 loader。loader 的重点是：

```text
遇到某一类文件时，应该如何转换它
```

例如：

```text
.css 文件交给 css-loader 和 style-loader
图片文件交给 Asset Modules
.js 文件可以交给 babel-loader
```

这一章开始学习 webpack 的另一个重要扩展机制：plugin。

如果说 loader 更像“处理某类文件的工序”，那么 plugin 更像“参与并扩展整个构建流程的工具”。

webpack 官方文档也把 plugin 描述为给 webpack 增加额外功能的机制，可以用于 bundle 优化、资源管理、环境变量注入等场景；plugin 通常放在 `plugins` 数组中，并通过 `new` 创建实例。([Webpack 文档](https://docs.webpack.js.org/configuration/plugins))

### plugin 是什么

先用一个类比理解。

假设 webpack 是一条生产线：

```text
读取入口
  ↓
分析依赖
  ↓
使用 loader 转换模块
  ↓
生成 bundle
  ↓
输出到 dist
```

loader 主要负责生产线上的某一道“文件加工工序”。

比如：

```text
把 CSS 转成 webpack 能处理的模块
把 SCSS 转成 CSS
把现代 JS 转成兼容性更好的 JS
```

plugin 则可以参与更大的流程。

例如：

```text
构建前清理 dist 目录
构建时生成 HTML 文件
构建时注入环境变量
构建后分析 bundle 体积
生产环境抽离 CSS 文件
显示构建进度
```

也就是说，plugin 不只是处理某一个文件，而是可以影响 webpack 构建过程中的多个阶段。

先看最基本的写法：

```js
const HtmlWebpackPlugin = require("html-webpack-plugin");

module.exports = {
  plugins: [
    new HtmlWebpackPlugin(),
  ],
};
```

代码在做什么：

这段配置引入了 `html-webpack-plugin`，然后在 `plugins` 数组中创建了一个插件实例。

关键逻辑是什么：

```js
plugins: [
  new HtmlWebpackPlugin(),
]
```

表示把这个插件接入 webpack 构建流程。

为什么这样写：

plugin 通常需要通过 `new` 实例化。这样插件可以接收配置参数，也可以在内部注册 webpack 构建过程中的相关逻辑。

运行结果或预期现象：

如果配置正确，webpack 构建时会执行这个插件提供的能力。以 `HtmlWebpackPlugin` 为例，它会帮我们生成 HTML 文件，并自动引入 webpack 生成的 bundle。`HtmlWebpackPlugin` 的官方文档也说明，它可以简化用于加载 webpack bundle 的 HTML 文件创建，并且会生成包含所有 webpack bundle 的 HTML 文件。([Webpack 文档](https://docs.webpack.js.org/plugins/html-webpack-plugin))

初学者容易犯什么错：

很多人会把 plugin 写到 `module.rules` 里：

```js
module.exports = {
  module: {
    rules: [
      new HtmlWebpackPlugin(),
    ],
  },
};
```

这是错误的。

loader 写在：

```js
module.rules
```

plugin 写在：

```js
plugins
```

这是两个不同位置。

### loader 和 plugin 的区别

loader 和 plugin 经常一起出现，但它们解决的问题并不一样。

可以先用这张表建立直觉：

| 对比项   | loader                                | plugin                                  |
| -------- | ------------------------------------- | --------------------------------------- |
| 主要职责 | 转换某类文件                          | 扩展整个构建流程                        |
| 常见位置 | `module.rules`                        | `plugins`                               |
| 常见写法 | `use: ["style-loader", "css-loader"]` | `plugins: [new HtmlWebpackPlugin()]`    |
| 典型场景 | 处理 CSS、Sass、TypeScript、JSX       | 生成 HTML、清理目录、注入变量、分析体积 |
| 关注点   | 某个模块如何被处理                    | 构建过程如何被增强                      |

举个具体例子。

处理 CSS 时，我们用 loader：

```js
module: {
  rules: [
    {
      test: /\.css$/i,
      use: ["style-loader", "css-loader"],
    },
  ],
}
```

这段配置的重点是：

```text
遇到 .css 文件时怎么办？
```

生成 HTML 时，我们用 plugin：

```js
plugins: [
  new HtmlWebpackPlugin({
    template: "./src/index.html",
  }),
]
```

这段配置的重点是：

```text
构建结果中应该自动生成什么 HTML？
HTML 中应该如何引入 bundle？
```

代码在做什么：

第一段代码配置 CSS 文件处理规则。
第二段代码配置 HTML 文件生成逻辑。

关键逻辑是什么：

loader 关注文件转换。
plugin 关注构建流程增强。

为什么这样写：

CSS 文件本身需要被转换，所以使用 loader。
HTML 文件生成和资源注入属于构建流程的一部分，所以使用 plugin。

运行结果或预期现象：

CSS loader 配置正确后，样式可以生效。
`HtmlWebpackPlugin` 配置正确后，`dist` 目录中会自动生成 `index.html`，并引入构建后的 JS 文件。

初学者容易犯什么错：

看到某个 npm 包名字里带 `webpack`，就不知道它该放在哪里。

判断方式可以很简单：

```text
如果它回答“某类文件怎么处理”，大概率是 loader
如果它回答“构建流程多做什么事”，大概率是 plugin
```

例如：

```text
css-loader：处理 CSS 文件
babel-loader：处理 JavaScript 文件
html-webpack-plugin：生成 HTML
webpack-bundle-analyzer：分析 bundle
```

### 使用 HtmlWebpackPlugin 自动生成 HTML

在第三章中，我们为了验证打包结果，手动创建了：

```text
dist/index.html
```

内容大致是：

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8" />
    <title>Webpack Demo</title>
  </head>
  <body>
    <script src="./main.js"></script>
  </body>
</html>
```

这种方式能用，但有明显问题。

当输出文件名固定为 `main.js` 时还好。以后如果我们为了缓存优化，把文件名改成：

```js
filename: "main.[contenthash].js"
```

每次构建出来的文件名都可能不同，例如：

```text
main.8a7f3c.js
main.f9d21e.js
```

这时手写 HTML 就很麻烦，因为你要不断修改：

```html
<script src="./main.8a7f3c.js"></script>
```

`HtmlWebpackPlugin` 正是为了解决这类问题。它可以生成用于加载 webpack bundle 的 HTML 文件，对于带 hash 的 bundle 文件尤其有用，因为文件名会随着每次编译变化。([Webpack 文档](https://docs.webpack.js.org/plugins/html-webpack-plugin))

先安装：

```bash
npm install --save-dev html-webpack-plugin
```

然后在 `src` 目录下创建一个 HTML 模板：

```text
src/
  index.html
```

`src/index.html`：

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8" />
    <title><%= htmlWebpackPlugin.options.title %></title>
  </head>
  <body>
    <div id="app"></div>
  </body>
</html>
```

接着修改 `webpack.config.js`：

```js
const path = require("path");
const HtmlWebpackPlugin = require("html-webpack-plugin");

module.exports = {
  mode: "development",

  entry: "./src/index.js",

  output: {
    filename: "main.js",
    path: path.resolve(__dirname, "dist"),
    assetModuleFilename: "assets/[name][hash][ext]",
  },

  devtool: "eval-source-map",

  resolve: {
    alias: {
      "@": path.resolve(__dirname, "src"),
    },
    extensions: [".js", ".json"],
  },

  module: {
    rules: [
      {
        test: /\.js$/i,
        exclude: /node_modules/,
        use: {
          loader: "babel-loader",
          options: {
            presets: ["@babel/preset-env"],
          },
        },
      },
      {
        test: /\.css$/i,
        use: ["style-loader", "css-loader"],
      },
      {
        test: /\.(png|jpg|jpeg|gif|svg)$/i,
        type: "asset/resource",
      },
    ],
  },

  plugins: [
    new HtmlWebpackPlugin({
      title: "Webpack Demo",
      template: "./src/index.html",
      filename: "index.html",
    }),
  ],
};
```

代码在做什么：

这份配置新增了：

```js
const HtmlWebpackPlugin = require("html-webpack-plugin");
```

以及：

```js
plugins: [
  new HtmlWebpackPlugin({
    title: "Webpack Demo",
    template: "./src/index.html",
    filename: "index.html",
  }),
]
```

它告诉 webpack：构建时使用 `src/index.html` 作为模板，在 `dist` 目录中生成 `index.html`。

关键逻辑是什么：

```js
template: "./src/index.html"
```

表示使用哪个 HTML 模板。

```js
filename: "index.html"
```

表示生成的 HTML 文件叫什么。

```js
title: "Webpack Demo"
```

表示传入模板中的标题参数。

HTML 模板里的这句：

```html
<title><%= htmlWebpackPlugin.options.title %></title>
```

会读取插件配置中的 `title`。

为什么这样写：

这样以后即使输出文件名变化，HTML 中的 `<script>` 标签也可以由插件自动注入，不需要我们手动维护。

运行结果或预期现象：

执行：

```bash
npm run build
```

构建后 `dist` 中会出现：

```text
dist/
  index.html
  main.js
  assets/
    logoa1b2c3d4.png
```

打开 `dist/index.html`，页面仍然可以正常显示标题、样式和图片。

生成后的 HTML 可能类似：

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8" />
    <title>Webpack Demo</title>
  </head>
  <body>
    <div id="app"></div>
    <script defer src="main.js"></script>
  </body>
</html>
```

具体生成结果可能会因插件版本和配置略有差异，但核心现象是：HTML 被自动生成，并且自动引入了 webpack 输出的 bundle。

初学者容易犯什么错：

**第一种错误：继续手动维护 `dist/index.html`。**

使用 `HtmlWebpackPlugin` 后，`dist/index.html` 是构建结果，不再是源码。应该修改：

```text
src/index.html
```

而不是修改：

```text
dist/index.html
```

**第二种错误：忘记安装插件。**

配置中写了：

```js
const HtmlWebpackPlugin = require("html-webpack-plugin");
```

但没有安装：

```bash
npm install --save-dev html-webpack-plugin
```

构建时会报错。

**第三种错误：模板路径写错。**

如果模板实际位置是：

```text
src/index.html
```

那么应该写：

```js
template: "./src/index.html"
```

不要写成：

```js
template: "./index.html"
```

除非你的模板真的在项目根目录。

### 清理构建目录：避免旧文件残留

现在我们引入一个真实项目中很常见的问题。

假设一开始配置是：

```js
output: {
  filename: "main.js",
  path: path.resolve(__dirname, "dist"),
}
```

构建后得到：

```text
dist/
  index.html
  main.js
```

后来你把文件名改成：

```js
output: {
  filename: "bundle.js",
  path: path.resolve(__dirname, "dist"),
}
```

再次构建后，`dist` 中可能变成：

```text
dist/
  index.html
  main.js
  bundle.js
```

这里的 `main.js` 已经是旧文件，但它还留在目录里。

这会带来两个问题：

```text
你很难判断哪些文件是当前构建真正需要的
部署时可能把旧文件也传上去
```

在 webpack 5 中，可以使用 `output.clean` 在输出前清理输出目录。官方文档中 `output.clean: true` 的注释就是在 emit 前清理输出目录。([webpack](https://webpack.js.org/configuration/output/))

修改配置：

```js
const path = require("path");
const HtmlWebpackPlugin = require("html-webpack-plugin");

module.exports = {
  mode: "development",

  entry: "./src/index.js",

  output: {
    filename: "main.js",
    path: path.resolve(__dirname, "dist"),
    assetModuleFilename: "assets/[name][hash][ext]",
    clean: true,
  },

  plugins: [
    new HtmlWebpackPlugin({
      title: "Webpack Demo",
      template: "./src/index.html",
      filename: "index.html",
    }),
  ],
};
```

代码在做什么：

```js
clean: true
```

表示每次构建输出前，先清理 `dist` 目录中的旧构建产物。

关键逻辑是什么：

webpack 生成新文件之前，会清理输出目录，避免旧资源残留。

为什么这样写：

构建目录应该反映“当前这次构建的结果”。如果旧文件一直留着，后续排查问题和部署都会变复杂。

运行结果或预期现象：

如果 `dist` 中原本有旧文件：

```text
dist/
  old.js
  main.js
```

执行：

```bash
npm run build
```

构建后旧文件会被清理，`dist` 中只保留当前构建生成的内容。

初学者容易犯什么错：

**第一种错误：把 `clean` 写到根配置。**

错误示例：

```js
module.exports = {
  clean: true,
};
```

正确写法是放在 `output` 中：

```js
module.exports = {
  output: {
    clean: true,
  },
};
```

**第二种错误：以为 `clean: true` 会清理整个项目。**

它清理的是 webpack 的输出目录，也就是 `output.path` 指向的位置。不要把 `output.path` 配到错误位置，否则会带来风险。

**第三种错误：混用旧教程中的清理插件。**

一些旧教程会使用 `clean-webpack-plugin`。在 webpack 5 项目中，很多普通清理场景可以先使用内置的 `output.clean`。如果你接手的是老项目，看到 `CleanWebpackPlugin` 不必惊讶；但新入门项目先掌握 `output.clean` 更简单。

### 注入环境变量：DefinePlugin

真实项目中，经常会遇到这种需求：

```text
开发环境请求测试接口
生产环境请求正式接口
开发环境打印调试日志
生产环境关闭调试日志
```

这时我们需要在构建阶段给代码注入一些常量。

webpack 内置的 `DefinePlugin` 可以在编译时把代码中的变量替换成其他值或表达式，常用于让开发构建和生产构建表现不同。([webpack](https://webpack.js.org/plugins/define-plugin/))

先看业务代码。

修改 `src/message.js`：

```js
export function getMessage() {
  if (__DEV__) {
    console.log("当前是开发环境");
  }

  return `API 地址：${API_BASE_URL}`;
}
```

这里出现了两个变量：

```text
__DEV__
API_BASE_URL
```

它们不是普通 JavaScript 中天然存在的变量，而是准备由 webpack 在构建时注入。

修改 `webpack.config.js`：

```js
const path = require("path");
const webpack = require("webpack");
const HtmlWebpackPlugin = require("html-webpack-plugin");

module.exports = {
  mode: "development",

  entry: "./src/index.js",

  output: {
    filename: "main.js",
    path: path.resolve(__dirname, "dist"),
    assetModuleFilename: "assets/[name][hash][ext]",
    clean: true,
  },

  plugins: [
    new HtmlWebpackPlugin({
      title: "Webpack Demo",
      template: "./src/index.html",
      filename: "index.html",
    }),

    new webpack.DefinePlugin({
      __DEV__: JSON.stringify(true),
      API_BASE_URL: JSON.stringify("https://dev-api.example.com"),
    }),
  ],
};
```

代码在做什么：

这份配置引入了 webpack：

```js
const webpack = require("webpack");
```

然后使用 webpack 内置插件：

```js
new webpack.DefinePlugin({
  __DEV__: JSON.stringify(true),
  API_BASE_URL: JSON.stringify("https://dev-api.example.com"),
})
```

它会在编译阶段把源码里的 `__DEV__` 和 `API_BASE_URL` 替换成对应值。

关键逻辑是什么：

源码中写的是：

```js
if (__DEV__) {
  console.log("当前是开发环境");
}

return `API 地址：${API_BASE_URL}`;
```

构建时会近似变成：

```js
if (true) {
  console.log("当前是开发环境");
}

return `API 地址：${"https://dev-api.example.com"}`;
```

为什么这样写：

这样可以让同一份源码根据不同构建配置表现不同。开发环境可以启用调试信息，生产环境可以关闭调试信息或切换接口地址。

运行结果或预期现象：

执行：

```bash
npm run build
```

打开页面后，页面标题内容可能显示：

```text
API 地址：https://dev-api.example.com
```

浏览器控制台会看到：

```text
当前是开发环境
```

初学者容易犯什么错：

**第一种错误：字符串没有 `JSON.stringify`。**

错误示例：

```js
new webpack.DefinePlugin({
  API_BASE_URL: "https://dev-api.example.com",
})
```

这很容易出问题。

因为 `DefinePlugin` 做的是编译时替换，而且字符串值会被当成代码片段；官方文档也提醒，因为它做的是直接文本替换，所以字符串值本身需要包含引号，通常通过 `JSON.stringify()` 完成。([webpack](https://webpack.js.org/plugins/define-plugin/))

正确写法：

```js
new webpack.DefinePlugin({
  API_BASE_URL: JSON.stringify("https://dev-api.example.com"),
})
```

**第二种错误：把它当成运行时环境变量。**

`DefinePlugin` 不是在浏览器运行时读取服务器环境变量。

它是在 webpack 构建时替换代码。

也就是说，如果你构建时写的是：

```js
API_BASE_URL: JSON.stringify("https://dev-api.example.com")
```

那么构建后的代码里就已经固定成这个值了。

**第三种错误：随便覆盖整个 `process` 对象。**

不要这样写：

```js
new webpack.DefinePlugin({
  process: {
    env: {
      NODE_ENV: JSON.stringify("production"),
    },
  },
})
```

官方文档也提醒，定义 `process.env.NODE_ENV` 时，更推荐只定义具体键，例如 `'process.env.NODE_ENV': JSON.stringify('production')`，而不是覆盖整个 `process` 对象，否则可能影响依赖模块对 `process` 其他属性的预期。([webpack](https://webpack.js.org/plugins/define-plugin/))

更合适的写法是：

```js
new webpack.DefinePlugin({
  "process.env.NODE_ENV": JSON.stringify("development"),
})
```

不过在入门阶段，我们先使用 `__DEV__` 和 `API_BASE_URL` 这种自定义常量，理解起来更直观。

### 初学者什么时候该找 plugin，什么时候不该

学到这里，你可能会产生一种冲动：

看到问题就去找插件。

但初学阶段要克制一点。webpack 插件很多，不是每个问题都需要插件解决。

可以用下面几个问题判断。

**问题一：这是某类文件转换问题吗？**

例如：

```text
CSS 怎么处理？
Sass 怎么变成 CSS？
TypeScript 怎么变成 JavaScript？
图片怎么输出？
```

这类问题优先想到 loader 或 webpack 内置资源模块。

例如：

```text
css-loader
style-loader
sass-loader
babel-loader
ts-loader
asset/resource
```

**问题二：这是构建流程增强问题吗？**

例如：

```text
如何自动生成 HTML？
如何注入环境常量？
如何分析 bundle 体积？
如何抽离 CSS？
如何复制 public 目录资源？
```

这类问题更可能需要 plugin。

例如：

```text
HtmlWebpackPlugin
DefinePlugin
WebpackBundleAnalyzer
MiniCssExtractPlugin
CopyWebpackPlugin
```

**问题三：webpack 5 是否已经内置了能力？**

比如清理输出目录，很多场景下可以直接用：

```js
output: {
  clean: true,
}
```

不一定需要额外插件。

比如图片资源，webpack 5 可以先使用 Asset Modules，不一定一开始就安装旧教程里的 `file-loader` 或 `url-loader`。

**问题四：是否真的解决了当前项目的问题？**

不要为了“看起来专业”而加入一堆插件。

一个入门项目可能只需要：

```js
plugins: [
  new HtmlWebpackPlugin({
    template: "./src/index.html",
  }),
]
```

足够了。

等你真正遇到体积分析、CSS 抽离、多页面构建、复制静态资源等需求，再逐步引入更多插件。

### 当前项目配置回顾

到目前为止，我们的项目已经可以处理：

```text
JavaScript 模块
现代 JavaScript 语法转换
CSS
图片资源
自动生成 HTML
清理 dist 目录
注入构建期常量
```

一个完整的入门阶段配置可以整理成这样：

```js
const path = require("path");
const webpack = require("webpack");
const HtmlWebpackPlugin = require("html-webpack-plugin");

module.exports = {
  mode: "development",

  entry: "./src/index.js",

  output: {
    filename: "main.js",
    path: path.resolve(__dirname, "dist"),
    assetModuleFilename: "assets/[name][hash][ext]",
    clean: true,
  },

  devtool: "eval-source-map",

  resolve: {
    alias: {
      "@": path.resolve(__dirname, "src"),
    },
    extensions: [".js", ".json"],
  },

  module: {
    rules: [
      {
        test: /\.js$/i,
        exclude: /node_modules/,
        use: {
          loader: "babel-loader",
          options: {
            presets: ["@babel/preset-env"],
          },
        },
      },
      {
        test: /\.css$/i,
        use: ["style-loader", "css-loader"],
      },
      {
        test: /\.(png|jpg|jpeg|gif|svg)$/i,
        type: "asset/resource",
      },
    ],
  },

  plugins: [
    new HtmlWebpackPlugin({
      title: "Webpack Demo",
      template: "./src/index.html",
      filename: "index.html",
    }),

    new webpack.DefinePlugin({
      __DEV__: JSON.stringify(true),
      API_BASE_URL: JSON.stringify("https://dev-api.example.com"),
    }),
  ],
};
```

代码在做什么：

这份配置把前几章内容整合到了一起。

关键逻辑是什么：

```text
entry / output / mode：控制基础构建流程
devtool：帮助调试源码
resolve：控制模块解析
module.rules：处理不同类型文件
plugins：扩展构建流程
```

为什么这样写：

到这里，我们的 webpack 配置已经不再只是“能把 JS 打包成 main.js”，而是开始接近一个真实项目的基础构建配置。

运行结果或预期现象：

执行：

```bash
npm run build
```

最终会生成：

```text
dist/
  index.html
  main.js
  assets/
    logoa1b2c3d4.png
```

打开 `dist/index.html` 后，页面应该能正常显示内容、样式和图片。

初学者容易犯什么错：

**第一种错误：配置越来越长后，不知道哪里负责什么。**

可以先按模块理解：

```text
output 负责输出
module.rules 负责文件处理
plugins 负责流程增强
resolve 负责路径解析
```

不要把配置文件当成一整坨代码。

**第二种错误：新增插件后忘记重启构建。**

修改配置文件后，应该重新执行：

```bash
npm run build
```

如果后面使用开发服务器，有些配置变更也需要重启 dev server 才能生效。

**第三种错误：插件实例没有写 `new`。**

错误示例：

```js
plugins: [
  HtmlWebpackPlugin({
    template: "./src/index.html",
  }),
]
```

正确写法：

```js
plugins: [
  new HtmlWebpackPlugin({
    template: "./src/index.html",
  }),
]
```

官方插件配置示例也采用 `new HtmlWebpackPlugin(...)` 这种形式。([Webpack 文档](https://docs.webpack.js.org/configuration/plugins))

### 小结：plugin 解决“构建流程如何增强”的问题

这一章我们学习了 webpack 的 plugin 机制。

可以这样总结：

```text
loader 解决某类文件如何转换
plugin 解决构建流程如何增强
```

本章重点掌握了三个常见能力：

```text
HtmlWebpackPlugin：自动生成 HTML，并注入 bundle
output.clean：构建前清理输出目录
DefinePlugin：在构建阶段注入常量
```

现在你应该能区分：

```text
CSS 文件不会处理 → 找 loader
HTML 不想手写 script → 找 HtmlWebpackPlugin
dist 旧文件残留 → 看 output.clean
接口地址想按环境变化 → 看 DefinePlugin 或环境配置
```

到这里，我们已经完成了一个 webpack 入门项目的基础构建能力。

不过现在还有一个明显不方便的地方：每次改代码后，都要手动执行：

```bash
npm run build
```

然后再手动刷新浏览器。

真实开发中，这样效率太低。

下一章我们会进入开发环境配置，学习如何使用 `webpack-dev-server`，让项目可以本地启动、自动重新构建、自动刷新页面，并进一步理解 Source Map 和热更新 HMR 的作用。



## 第 7 章：开发环境：让调试和预览更顺手

前面几章中，我们已经能完成一次完整构建：

```text
修改 src 源码
  ↓
执行 npm run build
  ↓
生成 dist 产物
  ↓
打开或刷新 dist/index.html
```

这个流程能帮助我们理解 webpack 的基础工作方式，但如果用于日常开发，会很低效。

真实开发中，我们更希望：

```text
改完代码后自动重新构建
浏览器自动刷新
错误能定位到源码
CSS 改动尽量不刷新整个页面
本地可以通过一个开发服务器访问项目
```

这一章要解决的就是“开发体验”问题。

webpack 官方文档中也说明，`webpack-dev-server` 提供了开发服务器能力，并支持 live reloading 和 Hot Module Replacement，也就是热更新。它的目的不是生成最终上线产物，而是让本地开发更快、更顺手。([Webpack 文档](https://docs.webpack.js.org/configuration/devserver?utm_source=chatgpt.com))

### 开发环境和生产环境为什么要分开

先区分两个词：

```text
开发环境：给开发者本地写代码、调试、预览使用
生产环境：给真实用户访问、部署上线使用
```

这两个环境的目标不一样。

开发环境更关注：

```text
构建速度快
报错容易定位
浏览器自动刷新
调试信息清晰
配置方便修改
```

生产环境更关注：

```text
文件体积小
加载速度快
缓存效果好
资源路径正确
代码尽量压缩优化
```

所以，开发环境通常会使用：

```js
mode: "development"
```

生产环境通常会使用：

```js
mode: "production"
```

代码在做什么：

`mode` 告诉 webpack 当前构建的目标环境。

关键逻辑是什么：

开发模式会更偏向调试体验，生产模式会更偏向优化和压缩。webpack 的 `mode` 支持 `development`、`production` 和 `none`，并会根据模式启用相应默认优化。([webpack](https://webpack.js.org/guides/production/?utm_source=chatgpt.com))

为什么这样写：

如果开发时一直使用生产模式，构建结果可能被压缩，错误定位不方便。
如果上线时仍然使用开发模式，资源体积和性能可能不理想。

运行结果或预期现象：

当前阶段我们继续保持：

```js
mode: "development"
```

这样更适合本地学习和调试。

初学者容易犯什么错：

很多人会把“能运行”和“适合上线”混在一起。

本地能看到页面，不代表这份配置适合部署上线。
开发环境解决的是开发效率，生产环境解决的是上线质量。下一章我们会专门处理生产构建。

### 安装 webpack-dev-server

现在我们来安装开发服务器。

执行：

```bash
npm install --save-dev webpack-dev-server
```

代码在做什么：

这条命令安装 `webpack-dev-server`。

关键逻辑是什么：

`webpack-dev-server` 会在本地启动一个开发服务器，并在源码变化后自动重新构建、刷新页面或进行热更新。

为什么这样写：

目前我们每次改代码都要手动执行：

```bash
npm run build
```

然后再手动刷新浏览器。开发服务器可以把这个流程自动化。

运行结果或预期现象：

安装完成后，`package.json` 的 `devDependencies` 中会多出类似：

```json
{
  "devDependencies": {
    "webpack-dev-server": "..."
  }
}
```

版本号不需要和示例完全一致。

初学者容易犯什么错：

**第一种错误：以为安装后会自动启动。**

安装只是把包放进项目里，还需要配置命令并执行。

**第二种错误：版本和 Node.js 不兼容。**

当前 webpack 官方文档提示，`webpack-dev-server` v5.0.0 及以上需要 Node.js `>= 18.12.0`、webpack `>= 5.0.0` 和 webpack-cli `>= 4.7.0`。如果你遇到奇怪的安装或启动错误，可以先检查 Node.js 和相关包版本。([webpack](https://webpack.js.org/configuration/dev-server/?utm_source=chatgpt.com))

可以查看 Node.js 版本：

```bash
node -v
```

### 配置 devServer

接下来修改 `webpack.config.js`。

在原有配置基础上加入 `devServer`：

```js
const path = require("path");
const webpack = require("webpack");
const HtmlWebpackPlugin = require("html-webpack-plugin");

module.exports = {
  mode: "development",

  entry: "./src/index.js",

  output: {
    filename: "main.js",
    path: path.resolve(__dirname, "dist"),
    assetModuleFilename: "assets/[name][hash][ext]",
    clean: true,
  },

  devtool: "eval-source-map",

  devServer: {
    port: 3000,
    open: true,
    hot: true,
  },

  resolve: {
    alias: {
      "@": path.resolve(__dirname, "src"),
    },
    extensions: [".js", ".json"],
  },

  module: {
    rules: [
      {
        test: /\.js$/i,
        exclude: /node_modules/,
        use: {
          loader: "babel-loader",
          options: {
            presets: ["@babel/preset-env"],
          },
        },
      },
      {
        test: /\.css$/i,
        use: ["style-loader", "css-loader"],
      },
      {
        test: /\.(png|jpg|jpeg|gif|svg)$/i,
        type: "asset/resource",
      },
    ],
  },

  plugins: [
    new HtmlWebpackPlugin({
      title: "Webpack Demo",
      template: "./src/index.html",
      filename: "index.html",
    }),

    new webpack.DefinePlugin({
      __DEV__: JSON.stringify(true),
      API_BASE_URL: JSON.stringify("https://dev-api.example.com"),
    }),
  ],
};
```

代码在做什么：

这份配置新增了：

```js
devServer: {
  port: 3000,
  open: true,
  hot: true,
}
```

它告诉 webpack-dev-server：

```text
本地服务运行在 3000 端口
启动后自动打开浏览器
启用热更新
```

关键逻辑是什么：

`devServer` 是专门给开发服务器使用的配置项。webpack 官方文档示例中也会通过 `devServer.port`、`devServer.open`、`devServer.hot` 等选项控制端口、自动打开浏览器和热更新能力。([Webpack 文档](https://docs.webpack.js.org/configuration/devserver?utm_source=chatgpt.com))

为什么这样写：

我们希望本地开发时通过：

```text
http://localhost:3000
```

访问项目，而不是每次手动打开 `dist/index.html`。

运行结果或预期现象：

现在配置还没有启动服务，下一步需要添加 npm script。

初学者容易犯什么错：

**第一种错误：把 `devServer` 写进 `output`。**

错误示例：

```js
output: {
  filename: "main.js",
  devServer: {
    port: 3000,
  },
}
```

`devServer` 应该和 `entry`、`output`、`module`、`plugins` 同级。

**第二种错误：以为 `devServer` 会影响生产构建。**

`devServer` 主要影响本地开发服务器。执行普通的 `webpack` 构建时，它不会像生产优化配置那样改变最终上线策略。

**第三种错误：端口被占用。**

如果 3000 端口已经被其他程序占用，可以换成：

```js
devServer: {
  port: 8080,
}
```

然后访问：

```text
http://localhost:8080
```

### 添加 dev 命令并启动项目

修改 `package.json`：

```json
{
  "scripts": {
    "build": "webpack",
    "dev": "webpack serve"
  }
}
```

如果你的 `package.json` 里还有其他字段，不要全部删除，只需要保证 `scripts` 中有这两个命令即可。

然后执行：

```bash
npm run dev
```

代码在做什么：

`"dev": "webpack serve"` 定义了一个开发命令。
`npm run dev` 会启动 webpack-dev-server。

关键逻辑是什么：

`webpack` 用于普通构建。
`webpack serve` 用于启动开发服务器。

为什么这样写：

这样可以把两个常用动作分开：

```text
npm run dev    本地开发
npm run build  打包构建
```

运行结果或预期现象：

执行 `npm run dev` 后，终端会启动一个本地服务。浏览器会自动打开：

```text
http://localhost:3000
```

页面应该能看到我们前面写的内容、样式和图片。

现在修改 `src/message.js`：

```js
export function getMessage() {
  return "Hello webpack dev server";
}
```

保存后，浏览器中的页面会自动更新。

初学者容易犯什么错：

**第一种错误：启动开发服务器后还去打开 `dist/index.html`。**

使用开发服务器时，应该访问：

```text
http://localhost:3000
```

而不是手动打开：

```text
dist/index.html
```

**第二种错误：误以为 dev server 一定会写入 dist 文件。**

webpack-dev-server 通常把构建结果放在内存中提供访问，而不是每次都真实写入 `dist` 目录。因此你改代码后看到页面更新，但 `dist/main.js` 文件不一定同步变化，这是正常现象。

**第三种错误：终端服务关闭后页面还期待自动更新。**

`npm run dev` 启动的是一个持续运行的开发服务。
如果你关闭了终端，开发服务器也会停止。

### Source Map 如何帮助定位错误

上一章我们已经接触过 `devtool`。

开发环境中，它非常重要。

假设我们故意在 `src/message.js` 中写一个错误：

```js
export function getMessage() {
  const user = null;

  return user.name;
}
```

代码在做什么：

`user` 是 `null`，但代码试图读取：

```js
user.name
```

这会触发运行时错误。

关键逻辑是什么：

JavaScript 不能从 `null` 上读取属性，所以浏览器控制台会报错。

为什么这样写：

我们故意制造错误，用来观察 Source Map 如何帮助我们定位源码位置。

运行结果或预期现象：

浏览器控制台会出现类似错误：

```text
Cannot read properties of null
```

如果配置了：

```js
devtool: "eval-source-map"
```

错误位置会更容易映射回 `src/message.js`，而不是只告诉你错误来自打包后的 `main.js`。

webpack 官方文档说明，`devtool` 用来控制是否以及如何生成 Source Map，不同选项会影响构建和重新构建速度；开发指南中也说明 Source Map 可以把打包后的代码映射回原始源码，从而帮助定位错误。([webpack](https://webpack.js.org/configuration/devtool/?utm_source=chatgpt.com))

初学者容易犯什么错：

**第一种错误：以为 Source Map 会修复错误。**

Source Map 只是帮助定位错误，不会改变代码逻辑。

**第二种错误：看到报错来自 `main.js` 就去改 `dist/main.js`。**

即使报错堆栈中出现 `main.js`，也应该回到 `src` 目录修改源码。

**第三种错误：开发环境关闭 Source Map。**

如果你写成：

```js
devtool: false
```

调试会变困难。入门阶段建议保留：

```js
devtool: "eval-source-map"
```

### 自动刷新和热更新 HMR 的区别

使用 `webpack-dev-server` 后，你会看到代码保存后浏览器自动变化。

这里有两个容易混淆的概念：

```text
Live Reload：页面整体刷新
HMR：只替换变化的模块，尽量不刷新整个页面
```

Live Reload 比较好理解：代码变化后，浏览器重新加载整个页面。

HMR 是 Hot Module Replacement，中文常叫“热模块替换”或“热更新”。webpack 官方概念文档说明，HMR 可以在应用运行时替换、添加或删除模块，而不需要完整刷新页面，这样可以在开发时保留应用状态并提升效率。([Webpack 文档](https://docs.webpack.js.org/concepts/hot-module-replacement?utm_source=chatgpt.com))

举个直观例子。

如果你只是改 CSS：

```css
h1 {
  color: red;
}
```

理想情况下，浏览器可以只更新样式，不刷新整个页面。

如果页面中有一个计数器：

```js
let count = 0;

const button = document.createElement("button");
button.textContent = `count: ${count}`;

button.addEventListener("click", () => {
  count += 1;
  button.textContent = `count: ${count}`;
});

document.body.appendChild(button);
```

如果只是改样式，HMR 可以尽量保留当前页面状态，例如按钮计数不被重置。

代码在做什么：

这段代码创建一个按钮，每点击一次，按钮上的数字加一。

关键逻辑是什么：

`count` 保存当前点击次数。
如果页面整体刷新，`count` 会重新变成 `0`。
如果只是热更新样式，页面状态可能被保留。

为什么这样写：

这个例子能直观看出“刷新页面”和“局部替换模块”的区别。

运行结果或预期现象：

点击按钮几次后，如果只修改 CSS 并保存，按钮数字可能不会被重置。
如果发生整页刷新，按钮数字会回到初始值。

初学者容易犯什么错：

**第一种错误：以为 HMR 永远不会刷新页面。**

不是所有变化都能无刷新更新。
某些 JavaScript 逻辑变化无法安全替换时，仍然可能触发整页刷新。

**第二种错误：以为配置 `hot: true` 后所有框架都自动完美热更新。**

CSS 的热更新通常比较直观。
React、Vue 等框架的组件热更新还依赖对应工具链和 loader 支持。webpack 开发指南也提到，很多框架已经在对应 loader 或工具中内置了 HMR 支持，通常不需要手写底层 HMR 代码。([Webpack 文档](https://docs.webpack.js.org/guides/development?utm_source=chatgpt.com))

**第三种错误：过早手写复杂 HMR 代码。**

初学阶段先理解：

```text
devServer.hot 开启热更新能力
CSS 修改通常能直观看到热更新效果
复杂应用里的 HMR 由框架工具链进一步接管
```

不需要一开始就深挖底层 API。

### 手动理解一个简单 HMR 示例

虽然真实项目中很少需要初学者手写 HMR，但看一个简化例子有助于理解它的思想。

创建 `src/render.js`：

```js
export function render() {
  const app = document.querySelector("#app");

  app.innerHTML = `
    <h1>Hello HMR</h1>
    <p>修改 render.js 后，观察页面是否整页刷新。</p>
  `;
}
```

修改 `src/index.js`：

```js
import "./style.css";
import { render } from "./render.js";

render();

if (module.hot) {
  module.hot.accept("./render.js", () => {
    render();
  });
}
```

代码在做什么：

`render.js` 负责渲染页面内容。
`index.js` 调用 `render()`。
当 `render.js` 更新时，`module.hot.accept` 会重新执行 `render()`。

关键逻辑是什么：

```js
if (module.hot) {
  module.hot.accept("./render.js", () => {
    render();
  });
}
```

这段代码表示：如果当前环境支持 HMR，就接受 `render.js` 的热更新，并在它变化后重新渲染页面。

为什么这样写：

HMR 并不是“webpack 猜到所有代码怎么更新”。
对于某些 JavaScript 模块，开发者或框架需要告诉 webpack：这个模块更新后应该怎么处理。

运行结果或预期现象：

启动：

```bash
npm run dev
```

然后修改 `src/render.js` 中的文字，例如：

```js
<h1>Hello webpack HMR</h1>
```

保存后，页面内容会更新。

初学者容易犯什么错：

**第一种错误：直接复制 HMR 示例，却不知道为什么需要重新调用 `render()`。**

因为模块代码变了，但页面上已经存在的 DOM 不会自动按你的业务逻辑重画。
所以示例中需要在模块更新后手动调用 `render()`。

**第二种错误：在生产代码中保留过多 HMR 逻辑。**

HMR 是开发体验工具，不是业务功能。
真实框架项目通常由脚手架或框架插件处理，不需要到处写 `module.hot.accept`。

**第三种错误：使用 ES Module 环境时被 `module.hot` 困惑。**

`module.hot` 是 webpack 提供的 HMR API，不是浏览器原生标准。它只在 webpack 构建的特定开发环境中有意义。

### 开发环境常见问题：页面不刷新

如果你修改代码后页面没有变化，可以按下面顺序排查。

**先确认你访问的是开发服务器地址。**

应该访问：

```text
http://localhost:3000
```

而不是：

```text
dist/index.html
```

如果你打开的是本地 HTML 文件，webpack-dev-server 无法帮你自动刷新。

**确认开发服务还在运行。**

终端中应该仍然有 `npm run dev` 相关进程。

如果终端被关闭，需要重新执行：

```bash
npm run dev
```

**确认保存的是 `src` 中的源码。**

正确修改位置：

```text
src/index.js
src/message.js
src/style.css
src/render.js
```

不要修改：

```text
dist/main.js
dist/index.html
```

`dist` 是构建产物，不是开发源码。

**确认配置文件改动后重启了服务。**

如果你修改的是：

```text
webpack.config.js
```

建议停止当前服务，然后重新执行：

```bash
npm run dev
```

很多配置变更需要重启开发服务器才能生效。

### 开发环境常见问题：端口冲突

如果执行：

```bash
npm run dev
```

终端提示端口被占用，比如：

```text
EADDRINUSE: address already in use
```

说明当前端口已经被其他程序使用。

解决方式之一是修改端口：

```js
devServer: {
  port: 8080,
  open: true,
  hot: true,
}
```

代码在做什么：

把开发服务器端口从 `3000` 改成 `8080`。

关键逻辑是什么：

同一台机器上，同一时间一个端口通常只能被一个服务占用。

为什么这样写：

如果 3000 被占用，换一个可用端口即可。

运行结果或预期现象：

重新执行：

```bash
npm run dev
```

然后访问：

```text
http://localhost:8080
```

初学者容易犯什么错：

**第一种错误：看到端口冲突就删除依赖。**

端口冲突和依赖安装通常没关系。

**第二种错误：改了端口但还访问旧地址。**

如果配置改成：

```js
port: 8080
```

就应该访问：

```text
http://localhost:8080
```

### 开发环境常见问题：资源路径错误

有时候页面能打开，但图片不显示、资源 404。

比如浏览器控制台出现：

```text
GET http://localhost:3000/assets/logo.png 404
```

这类问题通常和资源路径有关。

在我们的项目中，推荐通过 import 引入图片：

```js
import logoUrl from "./assets/logo.png";

const img = document.createElement("img");
img.src = logoUrl;
document.body.appendChild(img);
```

代码在做什么：

通过 `import` 把图片纳入 webpack 依赖图，然后把构建后得到的 URL 赋给 `img.src`。

关键逻辑是什么：

图片进入依赖图后，webpack 才知道它需要被处理和输出。

为什么这样写：

这比在代码中硬写路径更可靠。

不推荐初学者一开始就写：

```js
img.src = "/assets/logo.png";
```

因为这要求你非常清楚资源最终部署在哪里，以及服务器如何提供这个目录。

运行结果或预期现象：

通过 `import` 引入后，webpack 会根据 Asset Modules 配置处理图片，页面中应该能正常显示图片。

初学者容易犯什么错：

**第一种错误：把源码路径当成浏览器访问路径。**

源码中有：

```text
src/assets/logo.png
```

不代表浏览器可以直接访问：

```text
http://localhost:3000/src/assets/logo.png
```

webpack 项目中，浏览器访问的是构建结果或开发服务器提供的资源，不是直接访问你的源码目录结构。

**第二种错误：图片没有被任何模块引用。**

如果你只是把图片放在：

```text
src/assets/logo.png
```

但没有任何地方 `import` 它，webpack 通常不会主动处理它。

### 推荐的当前开发配置

这一章结束时，我们可以把当前开发配置整理成这样：

```js
const path = require("path");
const webpack = require("webpack");
const HtmlWebpackPlugin = require("html-webpack-plugin");

module.exports = {
  mode: "development",

  entry: "./src/index.js",

  output: {
    filename: "main.js",
    path: path.resolve(__dirname, "dist"),
    assetModuleFilename: "assets/[name][hash][ext]",
    clean: true,
  },

  devtool: "eval-source-map",

  devServer: {
    port: 3000,
    open: true,
    hot: true,
  },

  resolve: {
    alias: {
      "@": path.resolve(__dirname, "src"),
    },
    extensions: [".js", ".json"],
  },

  module: {
    rules: [
      {
        test: /\.js$/i,
        exclude: /node_modules/,
        use: {
          loader: "babel-loader",
          options: {
            presets: ["@babel/preset-env"],
          },
        },
      },
      {
        test: /\.css$/i,
        use: ["style-loader", "css-loader"],
      },
      {
        test: /\.(png|jpg|jpeg|gif|svg)$/i,
        type: "asset/resource",
      },
    ],
  },

  plugins: [
    new HtmlWebpackPlugin({
      title: "Webpack Demo",
      template: "./src/index.html",
      filename: "index.html",
    }),

    new webpack.DefinePlugin({
      __DEV__: JSON.stringify(true),
      API_BASE_URL: JSON.stringify("https://dev-api.example.com"),
    }),
  ],
};
```

配套的 `package.json` scripts 可以是：

```json
{
  "scripts": {
    "dev": "webpack serve",
    "build": "webpack"
  }
}
```

代码在做什么：

`webpack.config.js` 描述开发构建和开发服务器配置。
`package.json` 提供两个命令：

```text
npm run dev    启动本地开发服务器
npm run build  执行普通构建
```

关键逻辑是什么：

开发时用 dev server，构建时用 webpack build。

为什么这样写：

这样可以把“本地开发预览”和“生成构建产物”分开，避免混淆。

运行结果或预期现象：

开发时执行：

```bash
npm run dev
```

浏览器访问：

```text
http://localhost:3000
```

需要生成 `dist` 产物时执行：

```bash
npm run build
```

初学者容易犯什么错：

**第一种错误：以为 `npm run dev` 就等于最终构建。**

`npm run dev` 主要用于本地开发。
真正检查构建产物时，还是要执行：

```bash
npm run build
```

**第二种错误：开发服务器正常就不测试 build。**

有些问题只会在构建时暴露。比如资源路径、生产压缩、环境变量等。后面进入生产构建后，我们会专门处理这些差异。

### 小结：开发环境是为了提升反馈速度

这一章我们把项目从“手动构建 + 手动刷新”升级到了“开发服务器 + 自动更新”。

重点内容可以总结为：

```text
webpack-dev-server 用于本地开发预览
devServer 配置开发服务器行为
npm run dev 启动开发服务器
devtool 帮助把错误定位回源码
Live Reload 是整页刷新
HMR 是尽量局部更新模块
开发环境关注调试效率，不等于生产环境配置
```

现在我们的开发流程变成了：

```text
启动 npm run dev
  ↓
浏览器打开 localhost:3000
  ↓
修改 src 源码
  ↓
webpack 自动重新构建
  ↓
浏览器自动更新
```

这已经接近真实前端项目的日常开发体验了。

但目前我们的配置仍然偏向开发环境。上线时还需要考虑另一组问题：

```text
代码是否压缩？
文件名是否适合缓存？
CSS 是否应该单独抽离？
开发环境和生产环境配置是否应该拆开？
接口地址如何切换？
构建结果应该如何检查？
```

下一章会进入生产构建。我们会把开发环境和生产环境的目标区分清楚，并开始整理更适合上线的 webpack 配置。

## 第 8 章：生产构建：让代码适合上线

上一章我们把项目升级成了适合本地开发的形态：

```text
npm run dev
  ↓
启动开发服务器
  ↓
修改源码后自动重新构建
  ↓
浏览器自动刷新或热更新
```

但开发环境的目标是“写代码方便”，生产环境的目标是“上线后稳定、快速、可缓存”。

所以这一章开始，我们要从开发视角切换到上线视角。

生产构建主要关心这些问题：

```text
代码是否压缩？
文件名是否适合长期缓存？
CSS 是否应该单独输出？
开发环境和生产环境配置是否应该拆开？
接口地址如何按环境切换？
构建结果是否干净、可部署？
```

webpack 官方生产环境指南也强调，开发环境关注强大的 Source Map、live reloading 和 HMR，而生产环境更关注压缩 bundle、更轻量的 Source Map 和资源优化，以改善加载时间。([webpack](https://webpack.js.org/guides/production/?utm_source=chatgpt.com))

### `development` 和 `production` 模式的区别

我们前面一直使用：

```js
module.exports = {
  mode: "development",
};
```

开发模式适合本地调试，但不适合直接上线。

生产环境应该使用：

```js
module.exports = {
  mode: "production",
};
```

代码在做什么：

`mode: "production"` 告诉 webpack 当前构建目标是生产环境。

关键逻辑是什么：

webpack 会根据 `mode` 启用不同的默认行为。生产模式下，webpack 会默认启用一些优化能力，例如代码压缩。webpack 官方生产环境指南也说明，webpack v4+ 在 `production` 模式下会默认压缩代码。([webpack](https://www.webpackjs.com/guides/production/?utm_source=chatgpt.com))

为什么这样写：

上线代码应该尽量小、加载快、适合缓存。生产模式可以帮我们自动开启一些基础优化，而不是完全手动配置。

运行结果或预期现象：

如果把配置改成：

```js
module.exports = {
  mode: "production",
};
```

然后执行：

```bash
npm run build
```

你会发现 `dist/main.js` 通常会比开发模式下更小，代码也更难直接阅读。

初学者容易犯什么错：

**第一种错误：开发时一直用 production。**

生产模式会压缩代码，不适合观察构建结果，也不利于调试。

开发时建议：

```js
mode: "development"
```

上线构建时使用：

```js
mode: "production"
```

**第二种错误：上线时忘记切换模式。**

如果上线时仍然使用开发模式，构建产物可能包含更多调试信息，体积也可能更大。

**第三种错误：以为 production 解决所有上线问题。**

`mode: "production"` 会启用一些默认优化，但它不是万能的。

比如：

```text
CSS 是否抽离
文件名是否带 hash
接口地址如何切换
资源路径是否正确
构建产物如何检查
```

这些仍然需要我们根据项目情况配置。

### 拆分公共配置、开发配置、生产配置

到目前为止，我们只有一个配置文件：

```text
webpack.config.js
```

这个文件里同时放了：

```text
开发服务器配置
Source Map 配置
loader 配置
plugin 配置
输出配置
环境变量配置
```

随着项目复杂起来，一个配置文件会越来越难维护。

更推荐的方式是拆成三份：

```text
webpack.common.js  公共配置
webpack.dev.js     开发环境配置
webpack.prod.js    生产环境配置
```

webpack 官方生产环境指南也推荐将开发环境和生产环境拆成独立配置，同时保留一个 common 配置，再通过 `webpack-merge` 合并，避免重复编写公共部分。([webpack](https://webpack.js.org/guides/production/?utm_source=chatgpt.com))

先安装：

```bash
npm install --save-dev webpack-merge
```

代码在做什么：

安装 `webpack-merge`，用于合并多个 webpack 配置对象。

关键逻辑是什么：

公共配置放在 `webpack.common.js`。
开发环境配置通过 `merge(common, devConfig)` 合并。
生产环境配置通过 `merge(common, prodConfig)` 合并。

为什么这样写：

开发环境和生产环境有很多相同部分，例如入口、loader、HTML 插件；也有很多不同部分，例如 `mode`、`devServer`、Source Map、CSS 处理方式、文件名 hash。

拆分后结构更清晰。

运行结果或预期现象：

项目结构会变成：

```text
webpack-demo/
  package.json
  webpack.common.js
  webpack.dev.js
  webpack.prod.js
  src/
    index.js
    index.html
    style.css
    message.js
```

初学者容易犯什么错：

不要一开始就把配置拆得过细。

对于入门项目，三份配置已经足够：

```text
common
dev
prod
```

不要过早拆成十几个配置文件，否则反而增加理解成本。

### 编写公共配置 webpack.common.js

公共配置中放两类内容：

```text
开发环境和生产环境都需要的内容
与具体环境无关的基础构建规则
```

创建 `webpack.common.js`：

```js
const path = require("path");
const HtmlWebpackPlugin = require("html-webpack-plugin");

module.exports = {
  entry: "./src/index.js",

  output: {
    path: path.resolve(__dirname, "dist"),
    assetModuleFilename: "assets/[name].[hash][ext]",
    clean: true,
  },

  resolve: {
    alias: {
      "@": path.resolve(__dirname, "src"),
    },
    extensions: [".js", ".json"],
  },

  module: {
    rules: [
      {
        test: /\.js$/i,
        exclude: /node_modules/,
        use: {
          loader: "babel-loader",
          options: {
            presets: ["@babel/preset-env"],
          },
        },
      },
      {
        test: /\.(png|jpg|jpeg|gif|svg)$/i,
        type: "asset/resource",
      },
    ],
  },

  plugins: [
    new HtmlWebpackPlugin({
      title: "Webpack Demo",
      template: "./src/index.html",
      filename: "index.html",
    }),
  ],
};
```

代码在做什么：

这份配置保留了入口、输出目录、资源文件命名、路径别名、JavaScript 处理、图片处理和 HTML 生成。

关键逻辑是什么：

这些能力在开发和生产中都需要：

```text
entry：项目入口一致
output.path：输出目录一致
resolve：模块解析规则一致
babel-loader：JS 转换规则一致
Asset Modules：图片资源处理一致
HtmlWebpackPlugin：HTML 生成方式一致
```

为什么这样写：

公共配置负责描述“这个项目的基本构建方式”。
它不应该放太多只属于开发或生产的细节。

运行结果或预期现象：

单独运行 `webpack.common.js` 并不是我们的目标。它会被 `webpack.dev.js` 和 `webpack.prod.js` 引入并合并。

初学者容易犯什么错：

**第一种错误：把 `devServer` 放进 common。**

`devServer` 只服务于本地开发，不应该放在公共配置中。

**第二种错误：把 `mode` 放进 common。**

如果 common 里写了：

```js
mode: "development"
```

那么生产配置再合并时就容易混乱。

更清晰的方式是：

```text
webpack.dev.js 里写 development
webpack.prod.js 里写 production
```

**第三种错误：把开发专用的 `style-loader` 放进 common。**

开发环境可以用 `style-loader` 把 CSS 注入页面。
生产环境通常更希望把 CSS 抽离成单独文件。
所以 CSS 规则可以分别放在 dev 和 prod 中。

### 编写开发配置 webpack.dev.js

创建 `webpack.dev.js`：

```js
const webpack = require("webpack");
const { merge } = require("webpack-merge");
const common = require("./webpack.common.js");

module.exports = merge(common, {
  mode: "development",

  output: {
    filename: "main.js",
  },

  devtool: "eval-source-map",

  devServer: {
    port: 3000,
    open: true,
    hot: true,
  },

  module: {
    rules: [
      {
        test: /\.css$/i,
        use: ["style-loader", "css-loader"],
      },
    ],
  },

  plugins: [
    new webpack.DefinePlugin({
      __DEV__: JSON.stringify(true),
      API_BASE_URL: JSON.stringify("https://dev-api.example.com"),
    }),
  ],
});
```

代码在做什么：

这份配置把 common 配置和开发环境配置合并起来。

关键逻辑是什么：

开发环境专属内容包括：

```text
mode: "development"
devtool: "eval-source-map"
devServer
style-loader
开发接口地址
__DEV__: true
```

为什么这样写：

开发环境更关注调试体验和反馈速度。
`style-loader` 能让 CSS 快速注入页面，配合 dev server 使用体验很好。

运行结果或预期现象：

执行开发命令后，项目会启动本地服务，并使用开发环境接口地址：

```text
https://dev-api.example.com
```

初学者容易犯什么错：

**第一种错误：忘记从 common 合并。**

错误示例：

```js
module.exports = {
  mode: "development",
};
```

这样会丢失 common 中的入口、loader、plugin 等配置。

正确写法：

```js
module.exports = merge(common, {
  mode: "development",
});
```

**第二种错误：开发环境也使用 CSS 抽离。**

不是不能用，但入门阶段开发环境先用 `style-loader` 更简单，改样式时反馈也更直接。

**第三种错误：环境常量没用 `JSON.stringify`。**

`DefinePlugin` 是编译时替换。字符串值通常要用 `JSON.stringify()` 包起来，否则容易被当成代码片段处理。webpack 官方文档也说明，`DefinePlugin` 会直接替换代码中的变量，字符串值本身需要包含引号，常见写法就是 `JSON.stringify()`。([webpack](https://webpack.js.org/plugins/define-plugin/?utm_source=chatgpt.com))

### 编写生产配置 webpack.prod.js

生产环境要做几件事：

```text
使用 production 模式
输出带 contenthash 的文件名
抽离 CSS 文件
注入生产环境接口地址
关闭或调整 Source Map
```

先安装 CSS 抽离插件：

```bash
npm install --save-dev mini-css-extract-plugin
```

`mini-css-extract-plugin` 的作用是把 CSS 提取到单独文件中，并且通常与 `css-loader` 一起使用。它是基于 webpack 5 新特性构建的插件。([webpack](https://webpack.docschina.org/plugins/mini-css-extract-plugin/?utm_source=chatgpt.com))

创建 `webpack.prod.js`：

```js
const webpack = require("webpack");
const { merge } = require("webpack-merge");
const MiniCssExtractPlugin = require("mini-css-extract-plugin");
const common = require("./webpack.common.js");

module.exports = merge(common, {
  mode: "production",

  output: {
    filename: "js/[name].[contenthash].js",
  },

  devtool: "source-map",

  module: {
    rules: [
      {
        test: /\.css$/i,
        use: [MiniCssExtractPlugin.loader, "css-loader"],
      },
    ],
  },

  plugins: [
    new MiniCssExtractPlugin({
      filename: "css/[name].[contenthash].css",
    }),

    new webpack.DefinePlugin({
      __DEV__: JSON.stringify(false),
      API_BASE_URL: JSON.stringify("https://api.example.com"),
    }),
  ],
});
```

代码在做什么：

这份配置定义生产环境构建方式。

关键逻辑是什么：

```text
mode: "production"                 开启生产模式
filename: "js/[name].[contenthash].js"   JS 文件名带内容 hash
MiniCssExtractPlugin.loader        抽离 CSS
filename: "css/[name].[contenthash].css" CSS 文件名带内容 hash
__DEV__: false                     关闭开发标记
API_BASE_URL                       切换到生产接口
```

为什么这样写：

上线资源应该适合浏览器缓存。

如果文件内容没有变化，文件名不变，浏览器可以继续使用缓存。
如果文件内容变化，`contenthash` 变化，浏览器会请求新文件。

webpack 的 `output.filename` 支持 `[name]`、`[id]`、`[contenthash]`、`[chunkhash]` 等占位符；当文件内容变化时，使用内容 hash 可以帮助生成更适合缓存的文件名。([webpack](https://webpack.js.org/configuration/output/?utm_source=chatgpt.com))

运行结果或预期现象：

执行生产构建后，`dist` 目录可能变成：

```text
dist/
  index.html
  js/
    main.8f3a1c2d9b.js
  css/
    main.91ab3c4d2e.css
  assets/
    logo.a1b2c3d4.png
```

生成的 `index.html` 会自动引用这些带 hash 的文件。

初学者容易犯什么错：

**第一种错误：生产环境继续使用 `style-loader`。**

`style-loader` 会把 CSS 注入到 JS 运行时中。
生产环境更常见的方式是把 CSS 抽离成独立文件，方便浏览器并行加载和缓存。

开发环境：

```js
use: ["style-loader", "css-loader"]
```

生产环境：

```js
use: [MiniCssExtractPlugin.loader, "css-loader"]
```

**第二种错误：只配置了插件，忘记替换 loader。**

错误示例：

```js
plugins: [
  new MiniCssExtractPlugin()
]
```

但 CSS 规则还是：

```js
use: ["style-loader", "css-loader"]
```

这样 CSS 不会按预期抽离。

正确写法是：

```js
use: [MiniCssExtractPlugin.loader, "css-loader"]
```

**第三种错误：hash 写错位置。**

不推荐只写：

```js
filename: "main.js"
```

生产环境更推荐：

```js
filename: "js/[name].[contenthash].js"
```

这样构建产物更适合缓存。

### 修改 package.json scripts

现在我们已经有三个配置文件：

```text
webpack.common.js
webpack.dev.js
webpack.prod.js
```

需要修改 `package.json`：

```json
{
  "scripts": {
    "dev": "webpack serve --config webpack.dev.js",
    "build": "webpack --config webpack.prod.js"
  }
}
```

代码在做什么：

`npm run dev` 使用 `webpack.dev.js` 启动开发服务器。
`npm run build` 使用 `webpack.prod.js` 执行生产构建。

关键逻辑是什么：

同一个项目，通过不同命令读取不同配置文件。

为什么这样写：

这样开发和上线构建就分清楚了：

```text
开发时：npm run dev
上线前：npm run build
```

运行结果或预期现象：

执行：

```bash
npm run dev
```

会启动本地开发服务器。

执行：

```bash
npm run build
```

会生成适合上线部署的 `dist` 目录。

初学者容易犯什么错：

**第一种错误：build 仍然指向旧配置。**

错误示例：

```json
{
  "scripts": {
    "build": "webpack"
  }
}
```

如果项目里已经拆成多个配置文件，最好明确指定：

```json
{
  "scripts": {
    "build": "webpack --config webpack.prod.js"
  }
}
```

**第二种错误：命令里配置文件名写错。**

比如文件叫：

```text
webpack.prod.js
```

但命令写成：

```json
"build": "webpack --config webpack.production.js"
```

会找不到配置文件。

**第三种错误：JSON 末尾多写逗号。**

错误：

```json
{
  "scripts": {
    "dev": "webpack serve --config webpack.dev.js",
    "build": "webpack --config webpack.prod.js",
  }
}
```

正确：

```json
{
  "scripts": {
    "dev": "webpack serve --config webpack.dev.js",
    "build": "webpack --config webpack.prod.js"
  }
}
```

### 代码压缩与文件名 hash

生产构建中最直观的两个变化是：

```text
代码被压缩
文件名带 hash
```

例如开发环境输出：

```text
dist/
  main.js
```

生产环境输出：

```text
dist/
  js/
    main.8f3a1c2d9b.js
  css/
    main.91ab3c4d2e.css
```

**代码压缩解决什么问题？**

压缩会去掉不必要的空格、换行、注释，并进行一些代码优化，让文件体积更小。

文件体积越小，浏览器下载越快，页面加载速度通常越好。

**文件名 hash 解决什么问题？**

假设用户第一次访问页面时下载了：

```text
main.8f3a1c2d9b.js
```

浏览器可以缓存它。

如果下一次发布时代码没有变化，文件名不变，浏览器可以继续用缓存。

如果代码变化了，文件名变成：

```text
main.6e7f8a9b0c.js
```

浏览器会请求新文件。

这就是 `contenthash` 的意义：**文件名和文件内容关联起来**。

代码在做什么：

```js
output: {
  filename: "js/[name].[contenthash].js",
}
```

表示输出 JS 文件时，使用入口名称和内容 hash 组成文件名。

关键逻辑是什么：

```text
[name]        入口或 chunk 的名称
[contenthash] 根据文件内容生成的 hash
```

为什么这样写：

这样可以兼顾缓存和更新。

运行结果或预期现象：

多次构建时，如果文件内容没有变化，hash 通常保持不变。
如果文件内容变化，hash 会变化。

初学者容易犯什么错：

**第一种错误：以为 hash 是随机数。**

`contenthash` 不是为了“看起来复杂”，而是为了缓存控制。

**第二种错误：所有环境都使用 contenthash。**

开发环境没必要优先使用复杂 hash 文件名。
开发时更关注调试方便，可以使用：

```js
filename: "main.js"
```

生产环境再使用：

```js
filename: "js/[name].[contenthash].js"
```

**第三种错误：HTML 手动引入带 hash 文件。**

不要手写：

```html
<script src="./js/main.8f3a1c2d9b.js"></script>
```

因为每次内容变化，hash 都可能变化。

应该交给 `HtmlWebpackPlugin` 自动注入。

### CSS 抽离与资源输出

开发环境中，我们使用：

```js
use: ["style-loader", "css-loader"]
```

这会让样式通过 JavaScript 注入到页面中。

生产环境中，我们使用：

```js
use: [MiniCssExtractPlugin.loader, "css-loader"]
```

配合：

```js
new MiniCssExtractPlugin({
  filename: "css/[name].[contenthash].css",
})
```

代码在做什么：

把 CSS 从 JavaScript bundle 中抽离出来，生成独立的 CSS 文件。

关键逻辑是什么：

`MiniCssExtractPlugin.loader` 负责在 loader 阶段接管 CSS 输出。
`MiniCssExtractPlugin` 插件负责最终生成 CSS 文件。

为什么这样写：

生产环境中，把 CSS 独立出来有几个好处：

```text
浏览器可以并行加载 CSS 和 JS
CSS 可以单独缓存
HTML 中可以直接通过 link 标签加载 CSS
```

运行结果或预期现象：

构建后会看到类似：

```text
dist/
  index.html
  css/
    main.91ab3c4d2e.css
  js/
    main.8f3a1c2d9b.js
```

生成后的 HTML 中可能会自动包含：

```html
<link href="css/main.91ab3c4d2e.css" rel="stylesheet">
<script defer src="js/main.8f3a1c2d9b.js"></script>
```

具体格式可能会因插件版本略有不同，但核心现象是：CSS 和 JS 都被自动引入。

初学者容易犯什么错：

**第一种错误：生产环境没有看到 CSS 文件。**

检查是否同时做了两件事：

```js
use: [MiniCssExtractPlugin.loader, "css-loader"]
```

以及：

```js
plugins: [
  new MiniCssExtractPlugin()
]
```

缺一不可。

**第二种错误：还在改 dist 里的 CSS。**

`dist/css/main.xxx.css` 是构建结果。

应该修改：

```text
src/style.css
```

然后重新执行：

```bash
npm run build
```

**第三种错误：CSS 文件名不带 hash。**

生产环境建议：

```js
filename: "css/[name].[contenthash].css"
```

这样 CSS 也能利用浏览器缓存策略。

### 环境变量与接口地址切换

前面我们用过：

```js
new webpack.DefinePlugin({
  __DEV__: JSON.stringify(true),
  API_BASE_URL: JSON.stringify("https://dev-api.example.com"),
})
```

现在拆分环境后，可以分别写在开发配置和生产配置中。

开发环境 `webpack.dev.js`：

```js
new webpack.DefinePlugin({
  __DEV__: JSON.stringify(true),
  API_BASE_URL: JSON.stringify("https://dev-api.example.com"),
})
```

生产环境 `webpack.prod.js`：

```js
new webpack.DefinePlugin({
  __DEV__: JSON.stringify(false),
  API_BASE_URL: JSON.stringify("https://api.example.com"),
})
```

业务代码中可以这样使用：

```js
export async function fetchUsers() {
  const response = await fetch(`${API_BASE_URL}/users`);
  return response.json();
}

if (__DEV__) {
  console.log("当前运行的是开发构建");
}
```

代码在做什么：

`fetchUsers` 使用 `API_BASE_URL` 拼接接口地址。
`__DEV__` 控制开发环境日志。

关键逻辑是什么：

在开发构建中：

```js
API_BASE_URL
```

会被替换成：

```js
"https://dev-api.example.com"
```

在生产构建中会被替换成：

```js
"https://api.example.com"
```

为什么这样写：

同一份源码可以根据不同构建配置连接不同接口地址。

运行结果或预期现象：

开发环境请求：

```text
https://dev-api.example.com/users
```

生产环境请求：

```text
https://api.example.com/users
```

初学者容易犯什么错：

**第一种错误：以为 DefinePlugin 是运行时读取环境变量。**

不是。

`DefinePlugin` 是构建阶段替换代码。webpack 官方文档也说明，它允许创建能在编译时配置的全局常量。([webpack](https://webpack.js.org/plugins/define-plugin/?utm_source=chatgpt.com))

也就是说，构建完成后，接口地址已经写进构建产物里了。

**第二种错误：敏感信息写进前端构建变量。**

不要把密码、私钥、数据库连接串写进前端环境变量。

前端代码最终会被浏览器下载，用户有办法看到其中的内容。

适合放在前端构建变量里的通常是：

```text
接口基础地址
功能开关
构建环境标记
静态资源路径
```

不适合放：

```text
数据库密码
服务端密钥
第三方平台私钥
```

**第三种错误：在配置文件里直接依赖 `process.env.NODE_ENV` 判断 mode。**

webpack 官方生产指南提醒，在 webpack 配置文件中，`process.env.NODE_ENV === 'production'` 这样的判断不一定会按很多初学者预期工作；更清晰的方式是通过不同配置文件和不同命令区分开发、生产环境。([webpack](https://www.webpackjs.com/guides/production/?utm_source=chatgpt.com))

### Source Map 在生产环境中怎么选

开发环境我们使用：

```js
devtool: "eval-source-map"
```

它调试体验好，但不适合直接照搬到生产环境。

生产环境可以有几种选择：

```js
devtool: "source-map"
```

或者：

```js
devtool: false
```

简单理解：

| 配置              | 特点                 | 适合情况           |
| ----------------- | -------------------- | ------------------ |
| `eval-source-map` | 调试体验好，适合开发 | 本地开发           |
| `source-map`      | 生成独立 map 文件    | 需要线上错误定位   |
| `false`           | 不生成 Source Map    | 不希望暴露源码映射 |

代码在做什么：

`devtool` 控制 Source Map 的生成方式。

关键逻辑是什么：

生产环境是否生成 Source Map，要看项目对线上排错和源码暴露的取舍。webpack 的 `devtool` 文档也说明，不同选项会影响构建速度、重新构建速度和 Source Map 质量。([webpack](https://webpack.js.org/guides/production/?utm_source=chatgpt.com))

为什么这样写：

如果你希望线上错误能映射回源码，可以生成 Source Map。
如果你更担心源码映射被公开访问，可以关闭或采用更严格的发布策略。

运行结果或预期现象：

如果配置：

```js
devtool: "source-map"
```

生产构建后可能会多出：

```text
main.8f3a1c2d9b.js.map
```

如果配置：

```js
devtool: false
```

则不会生成 Source Map 文件。

初学者容易犯什么错：

**第一种错误：生产环境继续使用 `eval-source-map`。**

它更适合开发，不适合生产上线。

**第二种错误：完全不知道项目有没有发布 `.map` 文件。**

如果生成了 Source Map，要明确它是否会被部署到线上，以及是否允许外部访问。

**第三种错误：把 Source Map 当成性能优化工具。**

Source Map 主要用于调试定位，不是直接提升运行性能的工具。

### 构建结果应该如何检查

生产构建完成后，不要只看到命令成功就结束。

应该检查几个关键点。

执行：

```bash
npm run build
```

然后查看：

```text
dist/
```

重点检查：

```text
是否生成 index.html
是否生成 js 目录
是否生成 css 目录
图片是否输出到 assets
HTML 是否正确引用 JS 和 CSS
旧文件是否被清理
文件名是否带 contenthash
页面能否正常打开
```

如果你用的是本地静态服务，也可以安装一个简单的预览工具，例如：

```bash
npm install --save-dev http-server
```

然后在 `package.json` 中加一个脚本：

```json
{
  "scripts": {
    "dev": "webpack serve --config webpack.dev.js",
    "build": "webpack --config webpack.prod.js",
    "preview": "http-server dist"
  }
}
```

执行：

```bash
npm run preview
```

代码在做什么：

`preview` 命令用本地静态服务器预览 `dist` 目录。

关键逻辑是什么：

生产构建结果应该用接近真实部署的方式检查，而不是只依赖开发服务器。

为什么这样写：

`webpack-dev-server` 是开发环境。
`dist` 是生产构建产物。
上线前应该检查 `dist` 是否可以被正常访问。

运行结果或预期现象：

执行 `npm run preview` 后，终端会显示一个本地访问地址。打开后应该能看到构建后的页面。

初学者容易犯什么错：

**第一种错误：用 dev server 的正常结果代表 build 一定正常。**

开发服务正常，不代表生产构建一定正常。

**第二种错误：不检查浏览器控制台。**

页面看起来正常，也要打开控制台检查是否有：

```text
404
资源加载失败
接口地址错误
运行时报错
```

**第三种错误：构建后 dist 里有旧文件。**

确认 common 配置里有：

```js
output: {
  clean: true,
}
```

这样每次构建前会清理输出目录。

### 当前配置完整回顾

现在项目配置可以整理成三份。

`webpack.common.js`：

```js
const path = require("path");
const HtmlWebpackPlugin = require("html-webpack-plugin");

module.exports = {
  entry: "./src/index.js",

  output: {
    path: path.resolve(__dirname, "dist"),
    assetModuleFilename: "assets/[name].[hash][ext]",
    clean: true,
  },

  resolve: {
    alias: {
      "@": path.resolve(__dirname, "src"),
    },
    extensions: [".js", ".json"],
  },

  module: {
    rules: [
      {
        test: /\.js$/i,
        exclude: /node_modules/,
        use: {
          loader: "babel-loader",
          options: {
            presets: ["@babel/preset-env"],
          },
        },
      },
      {
        test: /\.(png|jpg|jpeg|gif|svg)$/i,
        type: "asset/resource",
      },
    ],
  },

  plugins: [
    new HtmlWebpackPlugin({
      title: "Webpack Demo",
      template: "./src/index.html",
      filename: "index.html",
    }),
  ],
};
```

`webpack.dev.js`：

```js
const webpack = require("webpack");
const { merge } = require("webpack-merge");
const common = require("./webpack.common.js");

module.exports = merge(common, {
  mode: "development",

  output: {
    filename: "main.js",
  },

  devtool: "eval-source-map",

  devServer: {
    port: 3000,
    open: true,
    hot: true,
  },

  module: {
    rules: [
      {
        test: /\.css$/i,
        use: ["style-loader", "css-loader"],
      },
    ],
  },

  plugins: [
    new webpack.DefinePlugin({
      __DEV__: JSON.stringify(true),
      API_BASE_URL: JSON.stringify("https://dev-api.example.com"),
    }),
  ],
});
```

`webpack.prod.js`：

```js
const webpack = require("webpack");
const { merge } = require("webpack-merge");
const MiniCssExtractPlugin = require("mini-css-extract-plugin");
const common = require("./webpack.common.js");

module.exports = merge(common, {
  mode: "production",

  output: {
    filename: "js/[name].[contenthash].js",
  },

  devtool: "source-map",

  module: {
    rules: [
      {
        test: /\.css$/i,
        use: [MiniCssExtractPlugin.loader, "css-loader"],
      },
    ],
  },

  plugins: [
    new MiniCssExtractPlugin({
      filename: "css/[name].[contenthash].css",
    }),

    new webpack.DefinePlugin({
      __DEV__: JSON.stringify(false),
      API_BASE_URL: JSON.stringify("https://api.example.com"),
    }),
  ],
});
```

`package.json`：

```json
{
  "scripts": {
    "dev": "webpack serve --config webpack.dev.js",
    "build": "webpack --config webpack.prod.js"
  }
}
```

代码在做什么：

这组配置把开发构建和生产构建拆开了。

关键逻辑是什么：

```text
common：两边都需要的基础配置
dev：开发服务器、开发 Source Map、style-loader、开发接口
prod：生产模式、contenthash、CSS 抽离、生产接口
```

为什么这样写：

开发环境和生产环境目标不同，拆开后更容易维护，也更不容易互相影响。

运行结果或预期现象：

开发时：

```bash
npm run dev
```

生产构建时：

```bash
npm run build
```

构建后：

```text
dist/
  index.html
  js/
    main.xxxxx.js
  css/
    main.xxxxx.css
  assets/
    logo.xxxxx.png
```

初学者容易犯什么错：

**第一种错误：common、dev、prod 三份配置互相重复太多。**

重复越多，后续越难维护。公共内容放 common，环境差异放 dev/prod。

**第二种错误：生产配置忘记处理 CSS。**

如果 common 中没有 CSS 规则，而 prod 中也忘了写 CSS 规则，生产构建会无法处理 `.css` 文件。

**第三种错误：配置拆分后不知道问题在哪里。**

可以按这个顺序排查：

```text
入口、HTML、图片、JS loader → 看 common
开发服务器、热更新、开发样式 → 看 dev
hash、CSS 抽离、生产接口 → 看 prod
```

### 小结：生产构建关注上线质量

这一章我们完成了从开发环境到生产环境的切换。

重点内容可以总结为：

```text
开发环境关注调试效率
生产环境关注加载速度、缓存、体积和部署稳定性
webpack 配置可以拆成 common、dev、prod
production 模式会启用默认优化和压缩
contenthash 让文件名和内容变化关联起来
MiniCssExtractPlugin 可以把 CSS 抽离成单独文件
DefinePlugin 可以按环境注入构建期常量
构建后要检查 dist，而不是只看命令是否成功
```

现在我们的项目已经具备了一个基础工程的两条主线：

```text
npm run dev    本地开发
npm run build  生产构建
```

下一章会继续深入“性能优化入门”。

这一章我们已经接触了压缩、hash 和 CSS 抽离，但这只是生产构建的基础。后面还会进一步理解：

```text
为什么 bundle 过大会影响页面性能
什么是 Code Splitting
什么是 Dynamic Import
Tree Shaking 如何移除未使用代码
contenthash 为什么和缓存策略密切相关
如何用分析工具观察 bundle 组成
```

也就是说，下一章会从“能上线”继续走向“上线后更快、更合理”。

## 第 9 章：性能优化入门：让 bundle 更小、更合理

上一章我们已经让项目具备了生产构建能力：

```text
npm run build
  ↓
使用 production 模式
  ↓
输出带 contenthash 的 JS / CSS / 图片
  ↓
生成适合部署的 dist 目录
```

但“能上线”不等于“上线后体验好”。

如果打包出来的 JS 很大，用户第一次打开页面时就要下载、解析、执行大量代码。即使其中很多功能当前页面根本用不到，也可能被提前加载。

这一章我们开始进入 webpack 性能优化入门。

先明确一点：**优化不是背配置，而是围绕加载速度、缓存命中率、代码体积和资源加载顺序做取舍。**

webpack 官方文档也把 Code Splitting 描述为 webpack 最有吸引力的特性之一，它可以把代码拆分成多个 bundle，让它们按需加载或并行加载，从而影响加载时间。([webpack](https://webpack.js.org/guides/code-splitting/?utm_source=chatgpt.com))

### 为什么 bundle 过大会影响页面性能

假设我们生产构建后得到：

```text
dist/
  index.html
  js/
    main.9a8b7c6d.js
  css/
    main.1a2b3c4d.css
```

如果 `main.9a8b7c6d.js` 很大，例如几 MB，用户打开页面时可能会经历：

```text
下载 JS 文件
  ↓
浏览器解析 JS
  ↓
浏览器执行 JS
  ↓
页面功能真正可用
```

也就是说，JS 文件不是“下载完就结束”。浏览器还要解析和执行它。

对于初学者来说，可以先记住一个直观判断：

```text
bundle 越大，首屏需要处理的内容通常越多
首屏不需要的代码越多，用户越容易白等
```

例如，一个后台管理系统有三个页面：

```text
首页 Dashboard
用户管理 UserList
图表分析 Charts
```

如果用户只打开 Dashboard，但我们把所有页面代码都打进一个大 `main.js`：

```text
main.js
  ├─ Dashboard 代码
  ├─ UserList 代码
  ├─ Charts 代码
  ├─ 图表库
  └─ 其他依赖
```

用户第一次访问 Dashboard 时，也要下载图表分析页面和图表库相关代码。

这就不合理。

更理想的方式是：

```text
首屏先加载 Dashboard 必需代码
用户进入 Charts 页面时，再加载图表相关代码
```

这就是后面要讲的 Code Splitting 和 Dynamic Import 的意义。

### Code Splitting：把一个大包拆成多个小包

Code Splitting，中文常叫“代码分割”或“拆包”。

它的目标不是简单地“文件越多越好”，而是：

**把不同使用时机、不同变化频率、不同职责的代码拆开，让浏览器更合理地加载它们。**

webpack 官方文档中提到，代码分割主要有三类常见方式：入口配置拆分、通过 `SplitChunksPlugin` 防止重复依赖，以及通过动态导入在模块内部拆分代码。([webpack](https://webpack.js.org/guides/code-splitting/?utm_source=chatgpt.com))

先从最直观的多入口拆分看起。

假设我们有两个入口：

```text
src/
  index.js
  admin.js
```

`src/index.js`：

```js
console.log("这是普通用户页面");
```

`src/admin.js`：

```js
console.log("这是后台管理页面");
```

生产配置中可以写：

```js
module.exports = {
  entry: {
    main: "./src/index.js",
    admin: "./src/admin.js",
  },

  output: {
    filename: "js/[name].[contenthash].js",
  },
};
```

代码在做什么：

这里不再只有一个入口，而是配置了两个入口：

```text
main  → ./src/index.js
admin → ./src/admin.js
```

关键逻辑是什么：

`[name]` 会使用入口名称生成文件名。

所以构建后可能得到：

```text
dist/
  js/
    main.aaaa1111.js
    admin.bbbb2222.js
```

为什么这样写：

如果项目确实有多个独立页面，多入口可以让不同页面加载不同入口文件，而不是所有页面都共用一个巨大入口。

运行结果或预期现象：

执行：

```bash
npm run build
```

会生成多个 JS 文件。

初学者容易犯什么错：

**第一种错误：以为多入口就是性能优化的万能方案。**

多入口适合多页面或明显独立的入口场景。
如果是单页应用中的路由级懒加载，后面要讲的动态导入通常更自然。

**第二种错误：多个入口重复打进同一个第三方库。**

比如 `main` 和 `admin` 都引入了同一个大型依赖，如果没有额外配置，这个依赖可能在多个 bundle 中重复出现。webpack 官方 Code Splitting 指南也提醒，多入口方式虽然直观，但如果入口之间有重复模块，可能导致重复打包。([webpack](https://webpack.js.org/guides/code-splitting/?utm_source=chatgpt.com))

### SplitChunks：把公共依赖拆出来

如果多个入口或多个模块都依赖同一个第三方库，就可以考虑使用 `splitChunks`。

假设项目中安装并使用了 `lodash`：

```bash
npm install lodash
```

`src/index.js`：

```js
import _ from "lodash";

console.log(_.join(["user", "page"], " "));
```

`src/admin.js`：

```js
import _ from "lodash";

console.log(_.join(["admin", "page"], " "));
```

如果两个入口都打入 lodash，就可能产生重复。

可以在生产配置中加入：

```js
module.exports = {
  optimization: {
    splitChunks: {
      chunks: "all",
    },
  },
};
```

代码在做什么：

这段配置告诉 webpack：对同步和异步 chunk 都尝试进行公共依赖拆分。

关键逻辑是什么：

```js
splitChunks: {
  chunks: "all",
}
```

表示让 webpack 分析哪些模块可以从原来的 bundle 中拆出来，避免重复打包。

为什么这样写：

第三方依赖通常体积较大，而且变化频率比业务代码低。把它们拆出来，有助于减少重复，也有助于缓存。

运行结果或预期现象：

构建后可能会看到类似：

```text
dist/
  js/
    main.xxxxx.js
    admin.xxxxx.js
    vendors.xxxxx.js
```

具体文件名会根据 webpack 版本、配置和项目内容有所不同。

初学者容易犯什么错：

**第一种错误：看到多个文件就以为变差了。**

拆包后文件数量可能增加，但这不一定是坏事。

优化的目标不是“文件越少越好”，而是：

```text
首屏需要什么就先加载什么
多个页面共用什么就尽量复用什么
变化频率低的依赖尽量让浏览器缓存住
```

**第二种错误：盲目把所有 node_modules 都拆成一个巨大 vendors。**

这在小项目里可能没问题，但大型项目中，`vendors` 本身也可能变得很大。

入门阶段先理解 `splitChunks` 的意义，后续再深入 `cacheGroups` 等更细粒度配置。

**第三种错误：没有观察构建结果。**

配置优化后，要看真实输出和体积变化，而不是凭感觉判断。后面会讲 bundle 分析工具。

### Dynamic Import：按需加载代码

多入口适合多页面场景。

对于单页应用，或者某些“用户点了才需要”的功能，更常见的是动态导入：

```js
import("./module.js").then((module) => {
  module.run();
});
```

webpack 官方 Code Splitting 指南把动态导入列为代码分割的一种方式：通过模块内部的函数调用来拆分代码。([webpack](https://webpack.js.org/guides/code-splitting/?utm_source=chatgpt.com))

来看一个真实一点的例子。

假设我们有一个“打开图表”的按钮。图表模块比较大，用户不点击按钮时不需要加载。

创建 `src/chart.js`：

```js
export function renderChart() {
  const chart = document.createElement("div");
  chart.textContent = "这里渲染一个复杂图表";
  chart.style.padding = "16px";
  chart.style.border = "1px solid #ccc";

  document.body.appendChild(chart);
}
```

修改 `src/index.js`：

```js
import "./style.css";

const button = document.createElement("button");
button.textContent = "加载图表";

button.addEventListener("click", async () => {
  const module = await import("./chart.js");
  module.renderChart();
});

document.body.appendChild(button);
```

代码在做什么：

页面初始只创建一个按钮。
当用户点击按钮时，才通过 `import("./chart.js")` 加载图表模块。
模块加载完成后，调用 `renderChart()` 渲染图表。

关键逻辑是什么：

```js
const module = await import("./chart.js");
```

这是动态导入。

它和普通静态导入不同：

```js
import { renderChart } from "./chart.js";
```

静态导入会让模块进入初始依赖图。
动态导入会让 webpack 有机会把这个模块拆成单独的 chunk，在运行时按需加载。

为什么这样写：

图表功能不是页面一打开就必须使用。
把它延迟到用户点击时再加载，可以减少首屏初始 bundle 的压力。

运行结果或预期现象：

构建后，`dist/js` 中除了 `main.xxxxx.js`，还可能多出一个额外的 chunk 文件。

页面打开时先加载主 bundle。
点击按钮时，浏览器再请求图表模块对应的 chunk，然后页面中出现：

```text
这里渲染一个复杂图表
```

初学者容易犯什么错：

**第一种错误：把 `import()` 和普通 `import` 混淆。**

普通静态导入：

```js
import { renderChart } from "./chart.js";
```

表示页面初始化时就需要这个模块。

动态导入：

```js
import("./chart.js")
```

表示运行到这里时再加载模块。

**第二种错误：忘记动态导入是异步的。**

错误示例：

```js
const module = import("./chart.js");
module.renderChart();
```

这里的 `module` 是一个 Promise，不是模块本身。

正确写法：

```js
const module = await import("./chart.js");
module.renderChart();
```

或者：

```js
import("./chart.js").then((module) => {
  module.renderChart();
});
```

**第三种错误：所有模块都动态导入。**

首屏必须用到的核心代码，不一定适合动态导入。
动态导入更适合：

```text
路由页面
弹窗内容
图表模块
富文本编辑器
大型第三方库
用户触发后才用到的功能
```

### 给动态 chunk 起一个更好懂的名字

动态导入生成的文件名有时可能不够直观，例如：

```text
js/123.abc456.js
```

我们可以通过 webpack 魔法注释给 chunk 命名：

```js
button.addEventListener("click", async () => {
  const module = await import(
    /* webpackChunkName: "chart" */
    "./chart.js"
  );

  module.renderChart();
});
```

同时在生产配置里设置 chunk 文件名：

```js
module.exports = {
  output: {
    filename: "js/[name].[contenthash].js",
    chunkFilename: "js/[name].[contenthash].chunk.js",
  },
};
```

代码在做什么：

`webpackChunkName` 给动态导入生成的 chunk 提供名称。
`chunkFilename` 控制非入口 chunk 的输出文件名。

关键逻辑是什么：

入口文件使用：

```js
filename
```

动态导入产生的 chunk 通常使用：

```js
chunkFilename
```

为什么这样写：

这样构建结果更容易理解：

```text
js/
  main.xxxxx.js
  chart.xxxxx.chunk.js
```

比一堆数字文件名更容易排查。

运行结果或预期现象：

构建后会生成一个和 `chart` 相关的 chunk 文件。
用户点击按钮时，浏览器会请求这个 chunk。

初学者容易犯什么错：

**第一种错误：以为 chunk 名一定等于最终文件名。**

最终文件名还会受到 `chunkFilename`、hash、构建模式等影响。

**第二种错误：把动态 chunk 当作入口文件。**

动态 chunk 不是入口，它是运行时按需加载出来的代码块。

**第三种错误：所有 chunk 都手动命名。**

在小项目中可以命名关键 chunk。
大型项目中，通常结合路由、框架工具链和命名规则管理，不必每个都手动写。

### Tree Shaking：移除没有用到的代码

Tree Shaking，直译是“摇树”。

它的意思可以这样理解：

```text
项目像一棵树
真正用到的代码是树上还需要的果实
没用到的代码像枯枝
构建时尽量把枯枝摇掉
```

更准确地说，Tree Shaking 是 JavaScript 中常见的 Dead Code Elimination，也就是移除未使用代码。webpack 官方文档说明，Tree Shaking 依赖 ES2015 模块语法的静态结构，也就是 `import` 和 `export`，并且生产模式会启用包括压缩和 Tree Shaking 在内的优化。([webpack](https://webpack.js.org/guides/tree-shaking/?utm_source=chatgpt.com))

来看一个例子。

创建 `src/math.js`：

```js
export function square(x) {
  return x * x;
}

export function cube(x) {
  return x * x * x;
}
```

修改 `src/index.js`：

```js
import { cube } from "./math.js";

console.log(cube(5));
```

代码在做什么：

`math.js` 导出了两个函数：`square` 和 `cube`。
`index.js` 只导入并使用了 `cube`。

关键逻辑是什么：

`cube` 被使用了，`square` 没有被使用。

为什么这样写：

这个例子用来观察 webpack 是否能识别未使用导出。

运行结果或预期现象：

控制台会输出：

```text
125
```

在生产构建中，webpack 和压缩工具会尽量移除未使用的 `square` 相关代码。

初学者容易犯什么错：

**第一种错误：以为 Tree Shaking 对所有写法都一样有效。**

Tree Shaking 更依赖 ES Module 的静态结构。

推荐写法：

```js
export function cube(x) {
  return x * x * x;
}

import { cube } from "./math.js";
```

不利于静态分析的写法可能让优化变困难。

**第二种错误：以为只要 production 就一定删干净。**

JavaScript 是动态语言，有些代码是否有副作用很难判断。webpack 官方文档也专门区分了 `sideEffects` 和 `usedExports`：`sideEffects` 可以帮助跳过整个模块或子树，而 `usedExports` 更多依赖压缩工具判断语句级副作用。([webpack](https://webpack.js.org/guides/tree-shaking/?utm_source=chatgpt.com))

**第三种错误：忽略 CSS 等副作用导入。**

例如：

```js
import "./style.css";
```

这类导入没有导出值，但有副作用：它会让样式生效。

如果在 `package.json` 中错误配置：

```json
{
  "sideEffects": false
}
```

webpack 可能认为某些没有导出被使用的模块可以删除。

如果项目中导入 CSS，官方 Tree Shaking 文档也提醒，应把 CSS 加到副作用列表中，避免生产模式下被意外移除。([webpack](https://webpack.js.org/guides/tree-shaking/?utm_source=chatgpt.com))

更安全的写法可以是：

```json
{
  "sideEffects": [
    "*.css"
  ]
}
```

### `sideEffects`：告诉 webpack 哪些文件有副作用

副作用可以先这样理解：

**一个模块被导入时，即使没有使用它的导出，也会影响程序行为。**

例如 CSS：

```js
import "./style.css";
```

这行代码没有导入变量，但会改变页面样式。

再比如 polyfill：

```js
import "./polyfill.js";
```

它可能会修改全局对象，为旧浏览器补能力。

这些都属于有副作用的模块。

如果你的项目大多数 JS 模块都是纯工具函数，可以在 `package.json` 中提供提示：

```json
{
  "sideEffects": [
    "*.css"
  ]
}
```

代码在做什么：

它告诉 webpack：除了匹配到的 CSS 文件外，其他模块如果没有被使用，可以更大胆地优化。

关键逻辑是什么：

```text
sideEffects 不等于“有没有副作用函数”
它是告诉打包工具：某些模块被 import 时是否可能产生额外影响
```

为什么这样写：

Tree Shaking 需要知道哪些模块可以安全删除。
如果一个模块只是导出函数，没有被使用，就可以考虑移除。
如果一个模块被导入时会修改全局状态、注入样式、执行初始化逻辑，就不能随便删。

运行结果或预期现象：

生产构建时，未使用且无副作用的模块更可能被移除。
CSS 文件不会因为没有导出值而被错误丢弃。

初学者容易犯什么错：

**第一种错误：随手写 `"sideEffects": false`。**

如果项目中有：

```js
import "./style.css";
```

或者：

```js
import "./setup-global.js";
```

就要小心。

更稳妥的方式是明确保留副作用文件：

```json
{
  "sideEffects": [
    "*.css",
    "./src/setup-global.js"
  ]
}
```

**第二种错误：把“函数内部会改变量”和这里的 sideEffects 完全混为一谈。**

webpack 这里关注的是模块级别：导入这个模块是否会产生额外影响。

**第三种错误：不看构建结果就判断 Tree Shaking 生效。**

是否真的减少体积，要结合生产构建和 bundle 分析工具观察。

### 缓存优化：contenthash、runtimeChunk 和 vendor chunk

上一章我们已经使用了：

```js
filename: "js/[name].[contenthash].js"
```

它的核心意义是：

```text
文件内容不变 → 文件名尽量不变 → 浏览器继续使用缓存
文件内容变化 → 文件名变化 → 浏览器请求新文件
```

但在更复杂的项目里，只使用 `contenthash` 还不够。

webpack 运行时代码和业务代码混在一起时，有时业务代码的小变化会影响更多文件的 hash。webpack 官方缓存指南建议可以用 `optimization.runtimeChunk: 'single'` 把运行时代码拆成单独 chunk；同时也建议把第三方库拆成 vendor chunk，因为第三方库通常比本地业务源码变化更少。([webpack](https://webpack.js.org/guides/caching/?utm_source=chatgpt.com))

可以在 `webpack.prod.js` 中加入：

```js
module.exports = merge(common, {
  mode: "production",

  output: {
    filename: "js/[name].[contenthash].js",
    chunkFilename: "js/[name].[contenthash].chunk.js",
  },

  optimization: {
    runtimeChunk: "single",

    splitChunks: {
      cacheGroups: {
        vendor: {
          test: /[\\/]node_modules[\\/]/,
          name: "vendors",
          chunks: "all",
        },
      },
    },
  },
});
```

代码在做什么：

这段配置做了两件事：

```text
runtimeChunk: "single" 把 webpack 运行时代码拆出来
vendor cacheGroup 把 node_modules 中的第三方依赖拆到 vendors
```

关键逻辑是什么：

`runtimeChunk` 处理 webpack 运行时代码。
`splitChunks.cacheGroups.vendor` 处理第三方依赖拆分。

为什么这样写：

第三方依赖通常不像业务代码那样频繁变化。
如果把它们拆成 `vendors`，业务代码变化时，浏览器可能还能继续使用缓存中的第三方依赖文件。

运行结果或预期现象：

生产构建后可能看到：

```text
dist/
  js/
    runtime.xxxxx.js
    vendors.xxxxx.js
    main.xxxxx.js
  css/
    main.xxxxx.css
  index.html
```

初学者容易犯什么错：

**第一种错误：把缓存优化理解成“永远不更新”。**

缓存优化不是让用户永远加载旧代码，而是：

```text
没变的文件继续缓存
变了的文件通过新文件名更新
```

**第二种错误：所有项目都照搬 vendor 拆分。**

小项目依赖很少时，过度拆分可能收益不明显。
优化要结合真实构建结果看。

**第三种错误：没有配合服务器缓存策略。**

webpack 负责生成适合缓存的文件名。
真正的 HTTP 缓存策略还需要服务器或部署平台配合。

例如，带 hash 的静态资源通常可以设置较长缓存，而 `index.html` 通常不应该长期强缓存。这个属于部署层面，后面进阶方向可以继续学习。

### 使用 bundle 分析工具观察构建结果

优化最忌讳凭感觉。

如果你觉得 bundle 很大，应该先问：

```text
到底哪个模块大？
是业务代码大，还是第三方依赖大？
是否引入了不该引入的库？
是否重复打包了某些依赖？
动态导入是否真的拆出了 chunk？
```

这时可以使用 `webpack-bundle-analyzer`。

它的 README 将其描述为一个可以用交互式、可缩放 treemap 可视化 webpack 输出文件大小的工具。([GitHub](https://github.com/webpack/webpack-bundle-analyzer?utm_source=chatgpt.com))

安装：

```bash
npm install --save-dev webpack-bundle-analyzer
```

在 `webpack.prod.js` 中引入：

```js
const { BundleAnalyzerPlugin } = require("webpack-bundle-analyzer");
```

然后加入插件：

```js
plugins: [
  new BundleAnalyzerPlugin(),
]
```

更完整一点：

```js
const webpack = require("webpack");
const { merge } = require("webpack-merge");
const MiniCssExtractPlugin = require("mini-css-extract-plugin");
const { BundleAnalyzerPlugin } = require("webpack-bundle-analyzer");
const common = require("./webpack.common.js");

module.exports = merge(common, {
  mode: "production",

  output: {
    filename: "js/[name].[contenthash].js",
    chunkFilename: "js/[name].[contenthash].chunk.js",
  },

  devtool: "source-map",

  optimization: {
    runtimeChunk: "single",

    splitChunks: {
      cacheGroups: {
        vendor: {
          test: /[\\/]node_modules[\\/]/,
          name: "vendors",
          chunks: "all",
        },
      },
    },
  },

  module: {
    rules: [
      {
        test: /\.css$/i,
        use: [MiniCssExtractPlugin.loader, "css-loader"],
      },
    ],
  },

  plugins: [
    new MiniCssExtractPlugin({
      filename: "css/[name].[contenthash].css",
    }),

    new webpack.DefinePlugin({
      __DEV__: JSON.stringify(false),
      API_BASE_URL: JSON.stringify("https://api.example.com"),
    }),

    new BundleAnalyzerPlugin(),
  ],
});
```

代码在做什么：

这段配置在生产构建中加入了 bundle 分析插件。

关键逻辑是什么：

构建完成后，分析工具会展示 bundle 中各模块的体积占比，让你直观看到哪些模块占空间。

为什么这样写：

如果不分析，你可能只知道“main.js 很大”，但不知道它为什么大。
分析后你可能发现：

```text
某个图表库占了很大体积
某个工具库被完整引入
某个依赖重复打包
动态导入没有按预期拆包
```

运行结果或预期现象：

执行：

```bash
npm run build
```

构建完成后，通常会打开一个可视化分析页面，显示每个 bundle 和模块的体积占比。

初学者容易犯什么错：

**第一种错误：把分析插件长期默认开在生产构建中。**

分析工具适合排查和优化时使用。
如果每次正式构建都自动打开分析页面，会影响流程。

可以单独加一个命令，例如：

```json
{
  "scripts": {
    "build": "webpack --config webpack.prod.js",
    "analyze": "webpack --config webpack.prod.js --env analyze=true"
  }
}
```

然后在配置中按需启用。入门阶段先知道工具用途即可。

**第二种错误：只看文件大小，不看使用场景。**

有些模块大，但如果它只在用户点击后懒加载，影响首屏可能不大。
有些模块不算最大，但如果在首屏必加载，也值得优化。

**第三种错误：为了变小而牺牲可维护性。**

优化不是把所有代码写得极端复杂。
初学阶段优先做收益明显、风险较低的优化：

```text
生产模式
contenthash
CSS 抽离
动态导入
公共依赖拆分
Tree Shaking
观察 bundle 组成
```

### 一个更完整的生产优化配置示例

现在可以把第 8 章和第 9 章内容合并，整理出一个更完整的 `webpack.prod.js`：

```js
const webpack = require("webpack");
const { merge } = require("webpack-merge");
const MiniCssExtractPlugin = require("mini-css-extract-plugin");
const common = require("./webpack.common.js");

module.exports = merge(common, {
  mode: "production",

  output: {
    filename: "js/[name].[contenthash].js",
    chunkFilename: "js/[name].[contenthash].chunk.js",
  },

  devtool: "source-map",

  optimization: {
    runtimeChunk: "single",

    splitChunks: {
      cacheGroups: {
        vendor: {
          test: /[\\/]node_modules[\\/]/,
          name: "vendors",
          chunks: "all",
        },
      },
    },
  },

  module: {
    rules: [
      {
        test: /\.css$/i,
        use: [MiniCssExtractPlugin.loader, "css-loader"],
      },
    ],
  },

  plugins: [
    new MiniCssExtractPlugin({
      filename: "css/[name].[contenthash].css",
    }),

    new webpack.DefinePlugin({
      __DEV__: JSON.stringify(false),
      API_BASE_URL: JSON.stringify("https://api.example.com"),
    }),
  ],
});
```

代码在做什么：

这份配置让生产构建具备：

```text
生产模式
JS 文件 contenthash
动态 chunk 文件名
Source Map
运行时代码拆分
第三方依赖拆分
CSS 抽离
生产环境常量注入
```

关键逻辑是什么：

`output` 管理文件名和缓存。
`optimization` 管理运行时代码和公共依赖拆分。
`module.rules` 管理 CSS 生产处理方式。
`plugins` 管理 CSS 输出和环境常量。

为什么这样写：

这份配置不是为了“复杂”，而是围绕生产环境的几个关键目标：

```text
让首屏少加载不必要代码
让第三方依赖更容易被缓存
让 CSS 独立输出
让文件内容变化能反映到文件名中
```

运行结果或预期现象：

执行：

```bash
npm run build
```

可能得到：

```text
dist/
  index.html
  js/
    runtime.xxxxx.js
    vendors.xxxxx.js
    main.xxxxx.js
    chart.xxxxx.chunk.js
  css/
    main.xxxxx.css
  assets/
    logo.xxxxx.png
```

如果没有使用动态导入，就不会生成 `chart.xxxxx.chunk.js`。
如果没有第三方依赖，也可能不会生成明显的 `vendors` 文件。
构建结果要结合实际项目内容来看。

初学者容易犯什么错：

**第一种错误：看到示例结果和自己不一样就认为配置错了。**

webpack 输出结果和你的源码、依赖、版本、配置有关。
示例里的文件名和数量只是帮助理解，不要求完全一致。

**第二种错误：为了拆包而拆包。**

拆包会带来额外请求数量。
现代浏览器可以并行请求，但请求太碎也会增加管理成本。

优化要平衡：

```text
单个文件不要太大
文件数量不要碎到难以管理
首屏优先加载必要资源
非首屏功能按需加载
缓存命中率尽量高
```

**第三种错误：只配置，不验证。**

每次做性能优化后，都应该执行：

```bash
npm run build
```

并检查：

```text
dist 文件数量和体积
浏览器 Network 面板
bundle analyzer 报告
页面是否正常运行
```

### 常见优化误区

**误区一：bundle 越小越好。**

体积小通常是好事，但不是唯一目标。

如果为了减少几 KB，写出很难维护的代码，可能不划算。

更合理的目标是：

```text
首屏资源合理
非首屏功能按需加载
大依赖有意识地引入
缓存策略稳定
构建结果可解释
```

**误区二：只要加了 splitChunks 就完成优化。**

`splitChunks` 只是工具。

它能不能带来收益，取决于项目结构、依赖大小、页面加载路径和缓存策略。

**误区三：所有第三方库都没问题。**

第三方库很方便，但也可能让 bundle 变大。

比如你只需要一个小函数，却引入了一个大型库的完整包，就可能不划算。

优化时应该关注：

```text
这个库有多大？
是否支持按需引入？
是否有更轻量替代？
是否只在某个页面才需要？
```

**误区四：Tree Shaking 一定自动生效。**

Tree Shaking 更依赖 ES Module、生产模式、无副作用提示和压缩优化。
如果库本身写法不利于静态分析，或者项目副作用配置不正确，效果可能有限。

**误区五：只看构建体积，不看运行体验。**

有些代码体积不大，但执行很慢。
有些资源体积较大，但被懒加载到非首屏场景，影响较小。

性能优化要结合浏览器 Network、Performance、实际用户访问路径一起看。

### 小结：优化要从“为什么”开始

这一章我们从入门角度学习了 webpack 性能优化的几个核心方向：

```text
bundle 过大会影响下载、解析和执行
Code Splitting 可以把代码拆成多个 bundle
SplitChunks 可以帮助拆分公共依赖
Dynamic Import 可以实现按需加载
Tree Shaking 可以移除未使用代码
sideEffects 可以帮助 webpack 判断模块是否能安全删除
contenthash、runtimeChunk、vendor chunk 有助于缓存优化
bundle 分析工具可以帮助看清体积来源
```

现在你应该能把一些常见问题和优化方向对应起来：

```text
首屏 bundle 太大 → 考虑动态导入、路由拆分、分析依赖
多个入口重复依赖 → 考虑 splitChunks
第三方库变化少 → 考虑 vendor chunk 和缓存
未使用工具函数仍被打包 → 检查 Tree Shaking 和模块写法
不知道谁占体积 → 使用 bundle analyzer
```

这一章之后，我们已经从“能构建”走到了“能初步优化”。

下一章会把 webpack 放进真实技术栈中看：它和 Babel、TypeScript、React、Vue、Sass、PostCSS、CSS Modules 等工具分别是什么关系？为什么很多脚手架会隐藏 webpack 配置？当项目出了问题时，我们又应该如何判断到底是 webpack、loader、框架，还是语言工具链的问题。

## 第 10 章：webpack 与常见技术栈协作

前面几章我们已经围绕一个小项目，逐步讲过：

```text
entry / output / mode
loader
plugin
dev server
生产构建
代码分割
缓存优化
Tree Shaking
```

到这里，webpack 本身的基础框架已经建立起来了。

但真实项目里，webpack 通常不会单独出现。它经常和 Babel、TypeScript、React、Vue、Sass、PostCSS、CSS Modules 等工具一起工作。

这一章要解决的问题是：

**这些工具分别负责什么？webpack 在中间扮演什么角色？出了问题时，应该怎么判断是哪一层的问题？**

先给出一个总览：

```text
webpack：负责模块打包和构建流程组织
Babel：负责 JavaScript / JSX 语法转换
TypeScript：负责类型系统和 TS 到 JS 的转换
React / Vue：负责组件化 UI 开发
Sass：负责增强 CSS 语法
PostCSS：负责 CSS 后处理
CSS Modules：负责局部作用域样式
loader / plugin：负责把这些能力接入 webpack
```

webpack 是“组织者”，但不是所有事情都由 webpack 自己完成。

### webpack 和 Babel 如何协作

先回忆第 5 章讲过的一句话：

```text
webpack 负责打包
Babel 负责 JavaScript 语法转换
babel-loader 负责把 Babel 接入 webpack
```

Babel 主要解决的是“语法能不能转换”的问题。

比如你写了：

```js
const user = {
  profile: {
    name: "Alice",
  },
};

const name = user?.profile?.name ?? "Anonymous";

console.log(`Hello, ${name}`);
```

这段代码使用了：

```text
可选链 ?.
空值合并 ??
模板字符串
const
```

如果目标浏览器比较旧，可能需要把部分现代语法转换成兼容性更好的写法。这时就需要 Babel。

在 webpack 中接入 Babel，通常配置：

```js
module.exports = {
  module: {
    rules: [
      {
        test: /\.js$/i,
        exclude: /node_modules/,
        use: {
          loader: "babel-loader",
          options: {
            presets: ["@babel/preset-env"],
          },
        },
      },
    ],
  },
};
```

代码在做什么：

这条规则让 webpack 在处理 `.js` 文件时，把文件交给 `babel-loader`。

关键逻辑是什么：

```text
webpack 发现 .js 文件
  ↓
babel-loader 接手
  ↓
Babel 根据 @babel/preset-env 转换语法
  ↓
webpack 继续分析依赖并打包
```

为什么这样写：

webpack 本身主要负责模块打包，不负责完整的 JavaScript 兼容性转换。`babel-loader` 的官方文档也说明，它可以让 webpack 使用 Babel 转译 JavaScript 文件，从而使用最新 JavaScript 特性和 JSX，并转换为浏览器能理解的代码。([Webpack 文档](https://docs.webpack.js.org/loaders/babel-loader?utm_source=chatgpt.com))

运行结果或预期现象：

执行构建后，源码中的现代语法会根据 Babel 配置被转换。页面功能保持不变，但构建产物更适合目标浏览器。

初学者容易犯什么错：

**第一种错误：以为 webpack 会自动转换所有新语法。**

webpack 能分析模块依赖，但语法转换通常要靠 Babel。

**第二种错误：只安装 Babel，不配置 loader。**

安装：

```bash
npm install --save-dev @babel/core @babel/preset-env babel-loader
```

只是第一步，还需要在 webpack 中写 `module.rules`。

**第三种错误：不知道 Babel 配置可以单独放文件。**

上面的写法把 Babel 配置写在 webpack 配置里。真实项目中，也经常单独创建：

```text
babel.config.js
```

例如：

```js
module.exports = {
  presets: ["@babel/preset-env"],
};
```

然后 webpack 中只写：

```js
{
  test: /\.js$/i,
  exclude: /node_modules/,
  use: "babel-loader",
}
```

这样职责更清晰：

```text
webpack.config.js 负责构建流程
babel.config.js   负责 Babel 转换规则
```

### webpack 和 TypeScript 如何协作

TypeScript 解决的是另一类问题：类型。

JavaScript 中可以这样写：

```js
function add(a, b) {
  return a + b;
}

add(1, "2");
```

这段代码在运行时会得到：

```text
"12"
```

但这可能不是我们想要的结果。

TypeScript 可以帮助我们在开发阶段提前发现问题：

```ts
function add(a: number, b: number): number {
  return a + b;
}

add(1, "2");
```

这里 `"2"` 是字符串，而函数要求 `number`，TypeScript 会提示类型错误。

在 webpack 项目中使用 TypeScript，有两种常见方式。

**方式一：使用 ts-loader**

安装：

```bash
npm install --save-dev typescript ts-loader
```

创建 `tsconfig.json`：

```json
{
  "compilerOptions": {
    "target": "ES2018",
    "module": "ESNext",
    "strict": true,
    "sourceMap": true,
    "moduleResolution": "Node"
  }
}
```

修改 webpack 配置：

```js
module.exports = {
  entry: "./src/index.ts",

  module: {
    rules: [
      {
        test: /\.tsx?$/i,
        exclude: /node_modules/,
        use: "ts-loader",
      },
    ],
  },

  resolve: {
    extensions: [".tsx", ".ts", ".js"],
  },
};
```

代码在做什么：

`ts-loader` 负责让 webpack 能处理 `.ts` 和 `.tsx` 文件。
`resolve.extensions` 让导入模块时可以省略 `.ts`、`.tsx` 后缀。

关键逻辑是什么：

```text
webpack 遇到 .ts / .tsx 文件
  ↓
ts-loader 调用 TypeScript 编译能力
  ↓
TypeScript 转成 JavaScript
  ↓
webpack 继续打包
```

为什么这样写：

webpack 官方 TypeScript 指南也给出了类似配置：通过 `ts-loader` 加载 `.ts`、`.tsx` 文件，并在 `resolve.extensions` 中加入 `.tsx`、`.ts`、`.js`。文档同时提醒，如果想让 webpack 更好地 Tree Shaking，应避免把 TypeScript 的 `module` 设置为 `CommonJS`。([webpack](https://webpack.js.org/guides/typescript/?utm_source=chatgpt.com))

运行结果或预期现象：

如果入口是：

```ts
function add(a: number, b: number): number {
  return a + b;
}

console.log(add(1, 2));
```

构建后页面或控制台可以正常输出：

```text
3
```

如果写成：

```ts
console.log(add(1, "2"));
```

TypeScript 会提示类型不匹配。

初学者容易犯什么错：

**第一种错误：只配置 webpack，不创建 tsconfig.json。**

`ts-loader` 使用 TypeScript 编译器，并依赖 `tsconfig.json` 配置。([Webpack 文档](https://docs.webpack.js.org/loaders/ts-loader?utm_source=chatgpt.com))

**第二种错误：忘记配置 `resolve.extensions`。**

如果没有：

```js
resolve: {
  extensions: [".tsx", ".ts", ".js"],
}
```

那么下面这种导入可能失败：

```ts
import { add } from "./math";
```

**第三种错误：把 TypeScript 的 `module` 设置成 `CommonJS`。**

对于前端 webpack 项目，更推荐保留 ES Module 形式，例如：

```json
{
  "compilerOptions": {
    "module": "ESNext"
  }
}
```

这样更利于 webpack 做 Tree Shaking。

**方式二：使用 Babel 处理 TypeScript**

如果项目已经使用 Babel，也可以通过 `@babel/preset-typescript` 处理 TypeScript 语法。

大致思路是：

```bash
npm install --save-dev @babel/preset-typescript
```

`babel.config.js`：

```js
module.exports = {
  presets: [
    "@babel/preset-env",
    "@babel/preset-typescript",
  ],
};
```

webpack：

```js
module.exports = {
  module: {
    rules: [
      {
        test: /\.[jt]sx?$/i,
        exclude: /node_modules/,
        use: "babel-loader",
      },
    ],
  },

  resolve: {
    extensions: [".tsx", ".ts", ".jsx", ".js"],
  },
};
```

这种方式要特别注意：

```text
Babel 可以移除 TypeScript 类型语法并转成 JS
但 Babel 本身不做完整类型检查
```

webpack 中文 TypeScript 指南也提醒，如果使用 `@babel/preset-typescript`，底层插件不会执行类型检查。([webpack](https://webpack.docschina.org/guides/typescript/?utm_source=chatgpt.com))

所以真实项目里经常会配合：

```bash
tsc --noEmit
```

单独做类型检查。

可以在 `package.json` 中写：

```json
{
  "scripts": {
    "type-check": "tsc --noEmit",
    "build": "npm run type-check && webpack --config webpack.prod.js"
  }
}
```

这样构建前先检查类型，再执行 webpack 构建。

### webpack 和 React 项目的关系

React 本身负责 UI 组件开发。

例如：

```jsx
function App() {
  return <h1>Hello React</h1>;
}
```

这里的 JSX 不是浏览器直接执行的标准 JavaScript 语法。它需要被转换。

所以 React 项目通常需要：

```text
React：负责组件模型
Babel：负责转换 JSX 和现代 JS
webpack：负责打包模块和资源
babel-loader：负责把 Babel 接入 webpack
```

安装常见依赖：

```bash
npm install react react-dom
npm install --save-dev @babel/core @babel/preset-env @babel/preset-react babel-loader
```

`babel.config.js`：

```js
module.exports = {
  presets: [
    "@babel/preset-env",
    "@babel/preset-react",
  ],
};
```

webpack 中处理 JSX：

```js
module.exports = {
  module: {
    rules: [
      {
        test: /\.(js|jsx)$/i,
        exclude: /node_modules/,
        use: "babel-loader",
      },
    ],
  },

  resolve: {
    extensions: [".js", ".jsx"],
  },
};
```

创建 `src/App.jsx`：

```jsx
export function App() {
  return (
    <main>
      <h1>Hello React with webpack</h1>
      <p>这是一个 React 组件。</p>
    </main>
  );
}
```

创建 `src/index.jsx`：

```jsx
import React from "react";
import { createRoot } from "react-dom/client";
import { App } from "./App.jsx";
import "./style.css";

const root = createRoot(document.querySelector("#app"));
root.render(<App />);
```

`src/index.html` 保持有根节点：

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8" />
    <title>React Webpack Demo</title>
  </head>
  <body>
    <div id="app"></div>
  </body>
</html>
```

代码在做什么：

`App.jsx` 定义 React 组件。
`index.jsx` 创建 React 根节点，并把 `App` 渲染到 `#app` 中。
webpack 通过 `babel-loader` 处理 JSX 和现代 JS。

关键逻辑是什么：

```text
JSX 源码
  ↓
Babel 转成 JavaScript
  ↓
webpack 分析依赖
  ↓
生成浏览器可加载的 bundle
```

为什么这样写：

React 负责声明 UI，Babel 负责把 JSX 转成 JS，webpack 负责把整个项目打包起来。

运行结果或预期现象：

页面中会显示：

```text
Hello React with webpack
这是一个 React 组件。
```

初学者容易犯什么错：

**第一种错误：装了 React，却没装或没配置 Babel JSX 转换。**

如果没有 `@babel/preset-react`，webpack 处理 JSX 时可能报错。

**第二种错误：入口后缀变了，但 entry 没改。**

如果入口从：

```text
src/index.js
```

变成：

```text
src/index.jsx
```

配置中也要改：

```js
entry: "./src/index.jsx"
```

或者确保 `resolve.extensions` 包含 `.jsx`。

**第三种错误：以为 React 热更新完全由 webpack 自动完成。**

webpack 提供 HMR 基础能力，但 React 组件的良好热更新体验通常还需要 React 生态里的额外工具支持。入门阶段先理解分工即可：

```text
webpack-dev-server：提供开发服务器和 HMR 基础
React 工具链：让组件更新体验更好
```

### webpack 和 Vue 项目的关系

Vue 项目中最典型的文件是 `.vue` 单文件组件。

例如 `src/App.vue`：

```vue
<template>
  <main class="app">
    <h1>{{ title }}</h1>
    <p>这是一个 Vue 单文件组件。</p>
  </main>
</template>

<script>
export default {
  data() {
    return {
      title: "Hello Vue with webpack",
    };
  },
};
</script>

<style scoped>
.app {
  padding: 24px;
}
</style>
```

这个文件里同时包含：

```text
template
script
style
```

浏览器不能直接执行 `.vue` 文件。webpack 也不会天然理解 `.vue` 文件，需要 `vue-loader` 接入。

Vue Loader 官方文档说明，Vue Loader 是 webpack 的 loader，允许使用 Vue 单文件组件格式；它还能让 `.vue` 文件中的不同部分继续使用其他 webpack loader，例如在 `<style>` 中使用 Sass，并处理模板和样式中引用的资源。([Vue Loader](https://vue-loader.vuejs.org/zh/?utm_source=chatgpt.com))

典型配置大致是：

```js
const { VueLoaderPlugin } = require("vue-loader");

module.exports = {
  module: {
    rules: [
      {
        test: /\.vue$/i,
        loader: "vue-loader",
      },
      {
        test: /\.css$/i,
        use: ["style-loader", "css-loader"],
      },
    ],
  },

  plugins: [
    new VueLoaderPlugin(),
  ],

  resolve: {
    extensions: [".js", ".vue"],
  },
};
```

代码在做什么：

`vue-loader` 处理 `.vue` 文件。
`VueLoaderPlugin` 配合 `vue-loader` 工作。
CSS 仍然交给前面学过的 `style-loader` 和 `css-loader`。

关键逻辑是什么：

```text
.vue 文件
  ↓
vue-loader 拆解 template / script / style
  ↓
style 部分继续走 CSS loader
  ↓
script 部分继续走 JS 处理
  ↓
webpack 打包最终模块
```

为什么这样写：

Vue 单文件组件把一个组件相关的结构、逻辑、样式放在同一个文件里。webpack 通过 `vue-loader` 理解这种文件格式，再把内部不同部分交给合适的 loader 处理。

运行结果或预期现象：

如果入口文件中挂载 Vue 应用，页面会显示 Vue 组件内容。

例如：

```js
import { createApp } from "vue";
import App from "./App.vue";

createApp(App).mount("#app");
```

初学者容易犯什么错：

**第一种错误：只配置 `vue-loader`，忘记 `VueLoaderPlugin`。**

Vue Loader v15 及以上通常需要配合 `VueLoaderPlugin`。

**第二种错误：忘记处理 `<style>`。**

`.vue` 文件中的 `<style>` 最终仍然需要 CSS loader 链处理。

**第三种错误：把 Vue、Vue Loader、webpack 的职责混在一起。**

可以这样分清：

```text
Vue：组件框架
.vue 文件：Vue 单文件组件格式
vue-loader：让 webpack 能处理 .vue 文件
webpack：组织模块依赖并打包输出
```

### Sass、PostCSS、CSS Modules 分别解决什么问题

前面我们已经能处理普通 CSS：

```js
{
  test: /\.css$/i,
  use: ["style-loader", "css-loader"],
}
```

真实项目中，CSS 也会变复杂。

常见三个方向是：

```text
Sass：增强 CSS 写法
PostCSS：对 CSS 做后处理
CSS Modules：解决样式命名冲突
```

它们不是同一个东西。

### Sass：增强 CSS 语法

Sass / SCSS 可以让 CSS 支持变量、嵌套、拆分等能力。

例如 `src/style.scss`：

```scss
$primary-color: #1677ff;

.page {
  padding: 24px;

  h1 {
    color: $primary-color;
  }
}
```

浏览器不认识 SCSS，所以需要先把 SCSS 编译成 CSS。

安装：

```bash
npm install --save-dev sass sass-loader
```

配置：

```js
{
  test: /\.scss$/i,
  use: ["style-loader", "css-loader", "sass-loader"],
}
```

代码在做什么：

这条规则让 webpack 可以处理 `.scss` 文件。

关键逻辑是什么：

loader 从右往左执行：

```text
sass-loader：SCSS → CSS
css-loader：让 webpack 理解 CSS 依赖
style-loader：把样式注入页面
```

为什么这样写：

SCSS 不是浏览器标准语法，需要先编译成普通 CSS。

运行结果或预期现象：

在入口中写：

```js
import "./style.scss";
```

页面会应用 SCSS 编译后的样式。

初学者容易犯什么错：

**第一种错误：loader 顺序写反。**

正确：

```js
use: ["style-loader", "css-loader", "sass-loader"]
```

错误：

```js
use: ["sass-loader", "css-loader", "style-loader"]
```

**第二种错误：只装 `sass-loader`，忘记装 `sass`。**

`sass-loader` 是 webpack loader，`sass` 是真正的 Sass 实现之一。两者通常都要装。

### PostCSS：处理编译后的 CSS

PostCSS 不是 Sass 这种“预处理语言”。它更像一个 CSS 处理平台，可以通过插件对 CSS 做转换。

最常见用途之一是配合 Autoprefixer 自动补浏览器前缀。

例如你写：

```css
.card {
  user-select: none;
}
```

PostCSS 插件可以根据目标浏览器自动补必要前缀。

安装：

```bash
npm install --save-dev postcss postcss-loader autoprefixer
```

创建 `postcss.config.js`：

```js
module.exports = {
  plugins: [
    require("autoprefixer"),
  ],
};
```

webpack 配置：

```js
{
  test: /\.css$/i,
  use: ["style-loader", "css-loader", "postcss-loader"],
}
```

如果和 Sass 一起用：

```js
{
  test: /\.scss$/i,
  use: ["style-loader", "css-loader", "postcss-loader", "sass-loader"],
}
```

代码在做什么：

Sass 先把 SCSS 编译成 CSS。
PostCSS 再对 CSS 做后处理。
css-loader 和 style-loader 继续完成 webpack 侧处理和页面注入。

关键逻辑是什么：

loader 从右往左：

```text
sass-loader
  ↓
postcss-loader
  ↓
css-loader
  ↓
style-loader
```

为什么这样写：

PostCSS 处理的是 CSS，所以它应该在 Sass 编译之后执行。`postcss-loader` 官方文档也说明，配置好 `postcss.config.js` 后可以把 `postcss-loader` 加入 webpack，并推荐和 `css-loader` 一起使用；如果和 Sass 等预处理器配合，应注意 loader 从右到左执行，因此顺序要放对。([webpack](https://webpack.js.org/loaders/postcss-loader/?utm_source=chatgpt.com))

运行结果或预期现象：

构建后，CSS 会经过 PostCSS 插件处理。是否生成前缀，取决于你的目标浏览器配置和具体 CSS 属性。

初学者容易犯什么错：

**第一种错误：把 PostCSS 当成 Sass 替代品。**

Sass 负责增强 CSS 写法。
PostCSS 负责处理 CSS 结果。
它们可以一起用。

**第二种错误：配置了 `postcss-loader`，但没有 `postcss.config.js`。**

很多 PostCSS 插件需要在 `postcss.config.js` 中声明。

**第三种错误：顺序放错。**

SCSS 场景中，推荐理解为：

```text
先把 SCSS 变 CSS
再对 CSS 做 PostCSS 处理
再交给 css-loader
最后注入或抽离
```

### CSS Modules：解决样式命名冲突

普通 CSS 是全局的。

例如组件 A 写：

```css
.title {
  color: red;
}
```

组件 B 也写：

```css
.title {
  color: blue;
}
```

如果都被引入页面，谁后加载谁可能覆盖前面的样式。

CSS Modules 的思路是：

**把 CSS 类名局部化，让不同文件中的同名 class 不容易冲突。**

例如创建 `src/Button.module.css`：

```css
.button {
  padding: 8px 12px;
  border: none;
  border-radius: 4px;
}
```

在 JS 中使用：

```js
import styles from "./Button.module.css";

const button = document.createElement("button");
button.className = styles.button;
button.textContent = "提交";

document.body.appendChild(button);
```

webpack 配置：

```js
{
  test: /\.module\.css$/i,
  use: [
    "style-loader",
    {
      loader: "css-loader",
      options: {
        modules: true,
      },
    },
  ],
}
```

代码在做什么：

`Button.module.css` 中的 `.button` 会被 css-loader 处理成一个局部化类名。
JS 中通过 `styles.button` 获取转换后的真实类名。

关键逻辑是什么：

源码中写的是：

```css
.button
```

构建后可能变成类似：

```text
Button_button__a1b2c
```

具体名称由配置决定。

为什么这样写：

这样即使多个组件都叫 `.button`，构建后真实类名也不一样，减少全局样式冲突。

运行结果或预期现象：

页面中按钮样式正常生效。
打开浏览器开发者工具，可以看到元素上的 class 不是简单的 `button`，而是经过转换的名称。

初学者容易犯什么错：

**第一种错误：在 HTML 里直接写原始类名。**

如果使用 CSS Modules，不应该写：

```html
<button class="button">提交</button>
```

而应该在 JS 或组件中使用导入对象：

```js
button.className = styles.button;
```

**第二种错误：所有 CSS 都开启 modules。**

一些全局样式，例如 reset、全局主题变量、body 样式，通常不适合 CSS Modules。

常见做法是区分：

```text
style.css              普通全局 CSS
Button.module.css      CSS Modules
```

对应配置可以写两条规则：

```js
{
  test: /\.module\.css$/i,
  use: [
    "style-loader",
    {
      loader: "css-loader",
      options: {
        modules: true,
      },
    },
  ],
},
{
  test: /\.css$/i,
  exclude: /\.module\.css$/i,
  use: ["style-loader", "css-loader"],
}
```

**第三种错误：忘记 React / Vue 组件也只是消费 CSS Modules 的一层。**

CSS Modules 本身主要由 `css-loader` 提供能力，React 或 Vue 只是用它生成的类名对象。

### 框架脚手架为什么通常隐藏 webpack 配置

很多初学者不是从手写 webpack 开始，而是从脚手架开始：

```text
Create React App
Vue CLI
Next.js
Nuxt
Angular CLI
一些公司内部脚手架
```

这些工具通常不会一开始暴露完整 webpack 配置。

原因很简单：

```text
webpack 配置复杂
大多数项目有通用默认配置
初学者更应该先写业务代码
脚手架可以减少重复搭建成本
```

也就是说，脚手架做的是：

```text
把一套常见 webpack / Babel / TypeScript / CSS / dev server 配置预先组合好
```

这并不代表 webpack 不存在。

例如你在框架项目中遇到：

```text
图片加载失败
CSS Modules 不生效
别名 @ 找不到
生产构建后资源路径错误
Babel 插件不生效
TypeScript 类型检查和构建结果不一致
```

背后仍然可能和 webpack、loader、plugin、Babel、TypeScript 配置有关。

初学者应该形成一个健康认知：

```text
使用脚手架时，不必一开始就 eject 或暴露配置
但理解 webpack 能帮助你排查构建和资源问题
```

不要为了“学 webpack”就强行不用脚手架。
也不要因为脚手架隐藏了配置，就完全不理解背后机制。

### 出问题时如何判断是哪一层的问题

真实项目里，报错不一定都来自 webpack 本身。

可以按层次判断。

**一、模块路径找不到**

报错类似：

```text
Module not found: Error: Can't resolve './xxx'
```

优先检查：

```text
路径是否写错
文件是否存在
后缀是否在 resolve.extensions 中
别名是否配置正确
大小写是否一致
```

这通常是 webpack 模块解析层的问题。

**二、语法无法解析**

报错类似：

```text
Module parse failed: Unexpected token
```

可能原因：

```text
缺少对应 loader
JSX 没有经过 Babel
TypeScript 没有配置 ts-loader 或 Babel preset
Sass 没有 sass-loader
Vue 文件没有 vue-loader
```

这通常是 loader 或语言转换层的问题。

**三、类型错误**

报错类似：

```text
Type 'string' is not assignable to type 'number'
```

这通常是 TypeScript 类型系统的问题，不是 webpack 本身的问题。

如果你使用 Babel 处理 TypeScript，还要确认是否有单独执行：

```bash
tsc --noEmit
```

**四、页面运行时报错**

例如：

```text
Cannot read properties of null
```

这通常是业务代码逻辑问题，不一定是构建问题。

此时应该结合 Source Map 回到源码定位。

**五、样式没生效**

可能原因：

```text
CSS 没有 import
loader 顺序错误
CSS Modules 使用方式不对
生产环境忘记 MiniCssExtractPlugin.loader
样式被其他全局 CSS 覆盖
```

这可能是 CSS loader 链、样式作用域或业务样式优先级问题。

**六、生产环境正常构建但部署后资源 404**

可能原因：

```text
publicPath 配置不对
部署目录和资源路径不一致
HTML 缓存了旧资源名
静态服务器没有正确提供 assets/js/css 目录
```

这属于 webpack 输出配置和部署环境协作问题。

### 一个真实技术栈配置长什么样

下面给一个偏通用的配置片段，只用于帮助你建立“协作关系”的感觉，不要求现在全部背下来。

假设项目使用：

```text
React
TypeScript
Sass
PostCSS
CSS Modules
图片资源
```

开发环境中的 loader 可能类似：

```js
module.exports = {
  module: {
    rules: [
      {
        test: /\.[jt]sx?$/i,
        exclude: /node_modules/,
        use: "babel-loader",
      },
      {
        test: /\.module\.scss$/i,
        use: [
          "style-loader",
          {
            loader: "css-loader",
            options: {
              modules: true,
            },
          },
          "postcss-loader",
          "sass-loader",
        ],
      },
      {
        test: /\.scss$/i,
        exclude: /\.module\.scss$/i,
        use: [
          "style-loader",
          "css-loader",
          "postcss-loader",
          "sass-loader",
        ],
      },
      {
        test: /\.(png|jpg|jpeg|gif|svg)$/i,
        type: "asset/resource",
      },
    ],
  },

  resolve: {
    extensions: [".tsx", ".ts", ".jsx", ".js"],
  },
};
```

代码在做什么：

这段配置让 webpack 能处理：

```text
JS / JSX / TS / TSX
SCSS
SCSS Modules
PostCSS
图片资源
```

关键逻辑是什么：

不同文件类型走不同 loader 链：

```text
.tsx / .jsx → babel-loader
.module.scss → CSS Modules + PostCSS + Sass
普通 .scss → PostCSS + Sass
图片 → Asset Modules
```

为什么这样写：

真实项目里，一个文件可能经历多层处理。

比如 `.module.scss`：

```text
sass-loader：SCSS 变 CSS
postcss-loader：CSS 后处理
css-loader：处理 CSS 依赖并启用 CSS Modules
style-loader：开发环境注入页面
```

运行结果或预期现象：

组件中可以这样写：

```tsx
import styles from "./Button.module.scss";

export function Button() {
  return <button className={styles.button}>提交</button>;
}
```

样式文件：

```scss
.button {
  padding: 8px 12px;
}
```

页面中按钮样式生效，并且类名被局部化处理。

初学者容易犯什么错：

**第一种错误：看到配置长就失去方向。**

拆开看就不复杂：

```text
先看 test 匹配什么文件
再看 use 用什么 loader
再按从右到左理解执行顺序
```

**第二种错误：把开发环境配置直接复制到生产环境。**

生产环境通常要把：

```js
"style-loader"
```

替换为：

```js
MiniCssExtractPlugin.loader
```

并配合 CSS 抽离插件。

**第三种错误：所有问题都归咎于 webpack。**

React 组件错误、TypeScript 类型错误、CSS 优先级问题、接口问题，都不一定是 webpack 的问题。

webpack 负责组织和构建，但业务运行逻辑仍然由对应技术栈负责。

### 小结：webpack 是技术栈的组织者，不是全部能力本身

这一章我们把 webpack 放进真实技术栈中看了一遍。

重点可以总结为：

```text
Babel 负责 JS / JSX 语法转换，babel-loader 把它接入 webpack
TypeScript 负责类型系统，可以通过 ts-loader 或 Babel 接入 webpack
React 负责组件化 UI，JSX 通常通过 Babel 转换
Vue 单文件组件通过 vue-loader 接入 webpack
Sass 负责增强 CSS 语法，sass-loader 把 SCSS 编译成 CSS
PostCSS 负责 CSS 后处理，postcss-loader 把它接入 webpack
CSS Modules 主要通过 css-loader 的 modules 能力实现局部样式
脚手架隐藏 webpack 配置，是为了降低项目搭建成本
```

你现在应该形成一个重要判断：

```text
webpack 不是替代 Babel、TypeScript、React、Vue、Sass、PostCSS
webpack 是把这些能力组织进同一套构建流程中的工具
```

当项目报错时，也不要只问“webpack 怎么了”，而要先判断：

```text
是路径解析问题？
是文件类型没有 loader？
是语法没有转换？
是类型检查问题？
是样式作用域问题？
是部署资源路径问题？
还是业务代码运行时问题？
```

下一章会专门进入常见错误、误区与排查思路。前面我们已经学会了很多“正确配置”，但真实开发中更重要的是：看到错误时，知道从哪里开始查、怎么缩小范围、如何根据报错信息判断问题属于哪一层。

## 第 11 章：常见错误、误区与排查思路

前面我们已经讲过 webpack 的核心概念、基础配置、loader、plugin、开发环境、生产构建、性能优化，以及它和 React、Vue、TypeScript、Sass 等技术栈的协作关系。

但真实开发中，webpack 最让初学者头疼的往往不是“配置怎么写”，而是：

```text
报错了，不知道从哪里查
页面白屏，不知道是代码问题还是构建问题
开发环境正常，生产环境异常
样式不生效，不知道是 CSS 问题还是 loader 问题
图片 404，不知道是路径问题还是部署问题
```

这一章不再继续增加新配置，而是专门训练排查思路。

学习 webpack，不能只会复制正确示例，还要能看懂错误信息，知道问题属于哪一层。

### 先建立排查顺序：从错误信息开始，不要盲改配置

很多初学者遇到 webpack 报错后的第一反应是搜索整段报错，然后复制一段配置回来。

这很常见，但风险很大。

因为 webpack 报错可能来自很多层：

```text
文件路径错误
模块没有安装
loader 没有配置
loader 顺序错误
plugin 没有实例化
Babel 配置不完整
TypeScript 类型检查失败
资源路径和部署目录不匹配
业务代码运行时报错
```

排查时建议先按这个顺序来：

```text
第一步：看报错关键词
第二步：确认报错发生在构建阶段还是浏览器运行阶段
第三步：定位具体文件
第四步：判断属于路径、loader、plugin、语法、资源还是业务逻辑问题
第五步：只改最小相关配置
```

比如看到：

```text
Module not found: Error: Can't resolve './message'
```

不要第一时间去改 Babel、改 plugin、改生产优化。

这类错误首先应该查：

```text
文件是否存在
路径是否写错
大小写是否一致
后缀是否被 resolve.extensions 支持
别名是否配置正确
```

也就是说，**错误关键词通常已经告诉了你排查方向**。

### `Module not found` 如何排查

`Module not found` 是 webpack 初学阶段最常见的错误之一。

例如：

```text
Module not found: Error: Can't resolve './message' in '/project/src'
```

这句话可以拆开看：

```text
Module not found：模块没找到
Can't resolve './message'：无法解析 ./message
in '/project/src'：webpack 是从 /project/src 这个位置开始找的
```

假设项目结构是：

```text
src/
  index.js
  Message.js
```

而 `src/index.js` 中写的是：

```js
import { getMessage } from "./message";

console.log(getMessage());
```

这段代码在做什么：

`index.js` 试图从当前目录下的 `message` 模块中导入 `getMessage`。

关键逻辑是什么：

webpack 会根据 `./message` 去当前目录查找匹配文件。
如果配置了：

```js
resolve: {
  extensions: [".js", ".json"],
}
```

webpack 会尝试找：

```text
src/message.js
src/message.json
```

为什么会报错：

实际文件叫：

```text
Message.js
```

而代码中写的是：

```text
message
```

在很多文件系统和部署环境中，大小写是敏感的。`Message.js` 和 `message.js` 不是同一个文件。

正确写法：

```js
import { getMessage } from "./Message";

console.log(getMessage());
```

运行结果或预期现象：

修改路径大小写后，webpack 可以找到 `src/Message.js`，构建错误消失。

初学者容易犯什么错：

**第一种错误：忽略大小写。**

在某些系统上，本地开发可能不报错，但部署到 Linux 服务器后报错。建议从一开始就保持文件名和 import 路径大小写完全一致。

**第二种错误：忘记 `./`。**

错误示例：

```js
import { getMessage } from "message";
```

这会让 webpack 把 `message` 当成包名或模块名解析，而不是当前目录下的文件。

正确写法：

```js
import { getMessage } from "./message";
```

**第三种错误：后缀没有配置。**

如果文件是：

```text
src/message.ts
```

但配置中只有：

```js
resolve: {
  extensions: [".js", ".json"],
}
```

那么下面这种写法可能找不到：

```ts
import { getMessage } from "./message";
```

需要加入：

```js
resolve: {
  extensions: [".ts", ".js", ".json"],
}
```

如果你在排查 `Module not found`，可以按这个清单查：

```text
文件真的存在吗？
路径是从当前文件出发的吗？
相对路径有没有写 ./ 或 ../？
文件名大小写是否一致？
后缀是否在 resolve.extensions 里？
如果使用 @，alias 是否配置正确？
包是否已经 npm install？
```

### loader 相关错误：webpack 不知道如何处理某类文件

另一类常见错误是：

```text
Module parse failed: Unexpected token
You may need an appropriate loader to handle this file type
```

这类错误的意思通常是：

**webpack 遇到了某种文件或语法，但没有合适的 loader 处理它。**

比如我们在 `src/index.js` 中写：

```js
import "./style.scss";

console.log("Hello webpack");
```

创建 `src/style.scss`：

```scss
$primary-color: #1677ff;

.title {
  color: $primary-color;
}
```

但 webpack 配置中只有普通 CSS 规则：

```js
module: {
  rules: [
    {
      test: /\.css$/i,
      use: ["style-loader", "css-loader"],
    },
  ],
}
```

这时执行构建，可能会报错。

代码在做什么：

`index.js` 引入了一个 `.scss` 文件。
`style.scss` 使用了 Sass 变量 `$primary-color`。

关键逻辑是什么：

webpack 能看到这个依赖，但当前配置只声明了 `.css` 文件怎么处理，没有声明 `.scss` 文件怎么处理。

为什么会报错：

`.scss` 不是普通 CSS，也不是 JavaScript。webpack 没有对应规则时，不知道如何解析 Sass 语法。

正确配置：

```js
module: {
  rules: [
    {
      test: /\.scss$/i,
      use: ["style-loader", "css-loader", "sass-loader"],
    },
  ],
}
```

并安装依赖：

```bash
npm install --save-dev sass sass-loader style-loader css-loader
```

运行结果或预期现象：

重新构建后，`style.scss` 会先由 `sass-loader` 编译成 CSS，再由 `css-loader` 和 `style-loader` 继续处理，页面样式可以正常生效。

初学者容易犯什么错：

**第一种错误：配置了 loader，但没有安装。**

配置里写了：

```js
use: ["style-loader", "css-loader", "sass-loader"]
```

但没有安装：

```bash
npm install --save-dev sass sass-loader style-loader css-loader
```

构建时会提示找不到 loader。

**第二种错误：loader 顺序写反。**

错误写法：

```js
use: ["sass-loader", "css-loader", "style-loader"]
```

正确写法：

```js
use: ["style-loader", "css-loader", "sass-loader"]
```

因为 loader 从右往左执行：

```text
sass-loader
  ↓
css-loader
  ↓
style-loader
```

**第三种错误：`test` 没有匹配到文件。**

如果你写的是：

```js
test: /\.css$/i
```

它不会匹配：

```text
style.scss
```

所以 `.scss` 需要单独规则：

```js
test: /\.scss$/i
```

排查 loader 问题时，可以问自己：

```text
这个文件是什么类型？
webpack 配置里有没有匹配它的 test？
对应 loader 是否安装了？
loader 顺序是否正确？
这个文件是否真的被入口直接或间接 import？
```

### Babel 相关问题：语法转换不等于模块打包

Babel 相关问题通常表现为：

```text
Unexpected token
Support for the experimental syntax 'jsx' isn't currently enabled
```

或者某些新语法在旧浏览器中报错。

假设我们写了 React JSX：

```jsx
export function App() {
  return <h1>Hello React</h1>;
}
```

但 Babel 配置只有：

```js
module.exports = {
  presets: ["@babel/preset-env"],
};
```

这时 webpack 通过 `babel-loader` 处理 JSX 文件时，可能会报错。

代码在做什么：

`App.jsx` 使用 JSX 描述 UI。

关键逻辑是什么：

JSX 不是浏览器原生 JavaScript 语法，需要 Babel 使用 React 相关预设转换。

为什么会报错：

`@babel/preset-env` 主要处理现代 JavaScript 语法转换，不负责 React JSX 转换。JSX 需要 `@babel/preset-react`。

正确配置：

```bash
npm install --save-dev @babel/preset-react
```

`babel.config.js`：

```js
module.exports = {
  presets: [
    "@babel/preset-env",
    "@babel/preset-react",
  ],
};
```

webpack：

```js
module: {
  rules: [
    {
      test: /\.(js|jsx)$/i,
      exclude: /node_modules/,
      use: "babel-loader",
    },
  ],
},

resolve: {
  extensions: [".js", ".jsx"],
}
```

运行结果或预期现象：

重新构建后，JSX 会被 Babel 转成普通 JavaScript，webpack 可以继续打包。

初学者容易犯什么错：

**第一种错误：以为 webpack 自己会处理 JSX。**

webpack 负责组织模块和构建流程，JSX 转换通常由 Babel 完成。

**第二种错误：只安装 preset，不写配置。**

安装：

```bash
npm install --save-dev @babel/preset-react
```

之后，还要把它写进 Babel 配置。

**第三种错误：入口改成 `.jsx`，但 resolve 没有加 `.jsx`。**

如果你写：

```js
import { App } from "./App";
```

而文件是：

```text
App.jsx
```

需要确保：

```js
resolve: {
  extensions: [".js", ".jsx"],
}
```

排查 Babel 问题时，可以这样判断：

```text
是 JS 新语法问题？看 @babel/preset-env
是 JSX 问题？看 @babel/preset-react
是 TypeScript 语法问题？看 @babel/preset-typescript 或 ts-loader
是 Babel 没生效？看 babel-loader 是否匹配到了文件
```

### plugin 相关错误：没有实例化、位置写错、能力理解错

plugin 常见错误通常不是“语法不懂”，而是配置位置或使用方式错。

比如使用 `HtmlWebpackPlugin` 时，错误写法：

```js
const HtmlWebpackPlugin = require("html-webpack-plugin");

module.exports = {
  module: {
    rules: [
      new HtmlWebpackPlugin({
        template: "./src/index.html",
      }),
    ],
  },
};
```

代码在做什么：

这段代码试图把 `HtmlWebpackPlugin` 放进 `module.rules`。

关键逻辑是什么：

`module.rules` 是给 loader 用的。
plugin 应该放进 `plugins` 数组。

为什么会报错：

webpack 期望 `module.rules` 中是规则对象，例如：

```js
{
  test: /\.css$/i,
  use: ["style-loader", "css-loader"],
}
```

而不是插件实例。

正确写法：

```js
const HtmlWebpackPlugin = require("html-webpack-plugin");

module.exports = {
  plugins: [
    new HtmlWebpackPlugin({
      template: "./src/index.html",
    }),
  ],
};
```

运行结果或预期现象：

构建后，webpack 会根据 `src/index.html` 生成 `dist/index.html`，并自动注入 bundle。

初学者容易犯什么错：

**第一种错误：plugin 没有写 `new`。**

错误：

```js
plugins: [
  HtmlWebpackPlugin({
    template: "./src/index.html",
  }),
]
```

正确：

```js
plugins: [
  new HtmlWebpackPlugin({
    template: "./src/index.html",
  }),
]
```

**第二种错误：loader 和 plugin 分不清。**

可以用一句话判断：

```text
处理某类文件 → loader
扩展构建流程 → plugin
```

**第三种错误：修改了 HTML 模板，却改了 dist 文件。**

使用 `HtmlWebpackPlugin` 后，应该修改：

```text
src/index.html
```

不要修改：

```text
dist/index.html
```

因为 `dist/index.html` 是构建产物，下次构建会被覆盖。

### 样式不生效：从 import、loader、作用域、优先级四层查

样式不生效很常见，但原因很多。

先看一个例子。

`src/style.css`：

```css
.title {
  color: red;
}
```

`src/index.js`：

```js
const title = document.createElement("h1");
title.className = "title";
title.textContent = "Hello webpack";

document.body.appendChild(title);
```

webpack 配置：

```js
module: {
  rules: [
    {
      test: /\.css$/i,
      use: ["style-loader", "css-loader"],
    },
  ],
}
```

看起来配置没问题，但页面上的标题没有变红。

为什么？

因为 `index.js` 没有引入 CSS。

正确写法：

```js
import "./style.css";

const title = document.createElement("h1");
title.className = "title";
title.textContent = "Hello webpack";

document.body.appendChild(title);
```

代码在做什么：

`index.js` 引入 `style.css`，然后创建一个带有 `title` 类名的 `h1` 元素。

关键逻辑是什么：

只有被入口直接或间接引用的资源，才会进入 webpack 的依赖图。

为什么这样写：

webpack 不是扫描 `src` 下所有文件并自动打包。它是从入口出发，沿着依赖关系处理资源。

运行结果或预期现象：

重新构建或开发服务器自动更新后，标题文字变红。

初学者容易犯什么错：

**第一种错误：配置了 CSS loader，但忘记 import CSS。**

loader 只是告诉 webpack“遇到 CSS 怎么处理”，不会让 webpack 主动处理所有 CSS 文件。

**第二种错误：CSS Modules 使用方式错误。**

如果文件叫：

```text
Button.module.css
```

并启用了 CSS Modules，不能直接写：

```js
button.className = "button";
```

应该写：

```js
import styles from "./Button.module.css";

button.className = styles.button;
```

**第三种错误：生产环境忘记抽离 CSS 配置。**

开发环境使用：

```js
use: ["style-loader", "css-loader"]
```

生产环境使用：

```js
use: [MiniCssExtractPlugin.loader, "css-loader"]
```

并且要配置：

```js
new MiniCssExtractPlugin({
  filename: "css/[name].[contenthash].css",
})
```

**第四种错误：样式被其他 CSS 覆盖。**

如果 CSS 已加载，但样式没生效，可以打开浏览器开发者工具，检查元素上到底应用了哪些样式，是否被后面的规则覆盖。

样式问题建议按这个顺序查：

```text
CSS 文件是否被 import？
loader 是否匹配并正确执行？
开发环境和生产环境 CSS 规则是否一致？
是否使用了 CSS Modules？
className 是否写对？
样式是否被覆盖？
```

### 图片和静态资源 404：区分源码路径和访问路径

图片问题通常表现为：

```text
页面中图片裂开
浏览器 Network 面板显示 404
生产环境图片路径不对
开发环境能显示，上线后不显示
```

先看推荐写法。

项目结构：

```text
src/
  index.js
  assets/
    logo.png
```

`src/index.js`：

```js
import logoUrl from "./assets/logo.png";

const img = document.createElement("img");
img.src = logoUrl;
img.alt = "Logo";

document.body.appendChild(img);
```

webpack 配置：

```js
module: {
  rules: [
    {
      test: /\.(png|jpg|jpeg|gif|svg)$/i,
      type: "asset/resource",
    },
  ],
},

output: {
  assetModuleFilename: "assets/[name].[hash][ext]",
}
```

代码在做什么：

`index.js` 通过 `import` 引入图片资源。
webpack 使用 Asset Modules 处理图片。
`logoUrl` 会变成构建后的图片访问路径。

关键逻辑是什么：

源码里的：

```js
import logoUrl from "./assets/logo.png";
```

不是让浏览器直接访问 `src/assets/logo.png`，而是让 webpack 在构建阶段处理这张图片，并返回最终 URL。

为什么这样写：

这样图片进入依赖图，webpack 才知道它需要输出到 `dist/assets` 中。

运行结果或预期现象：

构建后可能得到：

```text
dist/
  js/
    main.xxxxx.js
  assets/
    logo.a1b2c3.png
```

页面中的图片可以正常显示。

初学者容易犯什么错：

**第一种错误：把源码路径当成浏览器路径。**

错误理解：

```text
src/assets/logo.png 存在
所以浏览器可以访问 /src/assets/logo.png
```

不一定。

webpack 项目中，浏览器访问的是构建产物或开发服务器提供的资源，不是直接访问源码目录。

**第二种错误：硬编码路径。**

不推荐初学阶段写：

```js
img.src = "/assets/logo.png";
```

除非你非常清楚部署目录和静态服务配置。

更推荐：

```js
import logoUrl from "./assets/logo.png";

img.src = logoUrl;
```

**第三种错误：生产环境部署在子路径下，资源路径仍然按根路径找。**

例如你的项目部署在：

```text
/my-app/
```

但资源请求成了：

```text
/js/main.xxxxx.js
/assets/logo.xxxxx.png
```

这可能会 404。

这类问题通常和 `output.publicPath`、部署目录、服务器静态资源配置有关。

入门阶段先记住：

```text
本地构建成功，不代表部署路径一定正确
资源 404 时要看浏览器 Network 面板里的实际请求地址
```

### 开发环境正常，生产环境异常

这是非常常见、也很容易让人焦虑的一类问题。

表现可能是：

```text
npm run dev 正常
npm run build 报错
本地开发页面正常
生产构建后页面白屏
开发环境样式正常，生产环境样式丢失
开发环境接口正常，生产环境接口地址不对
```

这类问题要先记住：

```text
开发环境和生产环境配置本来就不同
```

我们前面拆成了：

```text
webpack.common.js
webpack.dev.js
webpack.prod.js
```

所以排查时要先判断问题只发生在哪个环境。

**情况一：只有生产构建报错**

比如：

```text
npm run dev 正常
npm run build 报错
```

优先看 `webpack.prod.js`。

可能原因：

```text
生产环境 CSS loader 配置漏了
MiniCssExtractPlugin 没安装或没实例化
生产环境 DefinePlugin 变量不同
生产环境开启压缩后暴露了某些代码问题
```

**情况二：生产构建成功，但页面白屏**

优先打开浏览器控制台和 Network 面板。

检查：

```text
JS 文件是否 404？
CSS 文件是否 404？
控制台是否有运行时报错？
index.html 是否正确引用了打包产物？
资源路径是否和部署目录匹配？
```

**情况三：开发接口正常，生产接口错误**

检查 `DefinePlugin`：

开发：

```js
new webpack.DefinePlugin({
  API_BASE_URL: JSON.stringify("https://dev-api.example.com"),
})
```

生产：

```js
new webpack.DefinePlugin({
  API_BASE_URL: JSON.stringify("https://api.example.com"),
})
```

业务代码：

```js
fetch(`${API_BASE_URL}/users`);
```

代码在做什么：

根据不同构建配置，把 `API_BASE_URL` 替换成不同接口地址。

关键逻辑是什么：

`DefinePlugin` 是构建期替换，不是运行时读取。

为什么会出问题：

如果生产配置中接口地址写错，构建结果里就会固定为错误地址。

运行结果或预期现象：

开发构建请求测试接口，生产构建请求正式接口。

初学者容易犯什么错：

**第一种错误：只测试 `npm run dev`，从不测试 `npm run build`。**

上线前必须执行生产构建，并用静态服务器预览 `dist`。

**第二种错误：生产构建后还访问开发服务器。**

构建结果要检查 `dist`，而不是继续看 `localhost:3000` 的开发环境效果。

**第三种错误：忘记环境配置已经拆分。**

路径问题可能在 common，开发服务器问题在 dev，CSS 抽离和 hash 问题在 prod。不要只盯着一个文件。

### `publicPath` 和部署目录问题

资源路径问题在生产部署时非常常见。

假设生产构建后生成：

```text
dist/
  index.html
  js/
    main.abc123.js
  css/
    main.def456.css
```

如果你的应用部署在网站根路径：

```text
https://example.com/
```

那么资源路径可能是：

```text
https://example.com/js/main.abc123.js
```

但如果你的应用部署在子目录：

```text
https://example.com/my-app/
```

那么资源路径应该是：

```text
https://example.com/my-app/js/main.abc123.js
```

如果 webpack 生成的路径还是：

```text
https://example.com/js/main.abc123.js
```

就可能 404。

这时就要关注 `output.publicPath`。

例如：

```js
output: {
  path: path.resolve(__dirname, "dist"),
  filename: "js/[name].[contenthash].js",
  publicPath: "/my-app/",
}
```

代码在做什么：

`publicPath` 告诉 webpack：构建产物在浏览器中应该从哪个公共路径加载。

关键逻辑是什么：

它影响 HTML 中注入的 JS、CSS 路径，以及运行时加载动态 chunk 的路径。

为什么这样写：

如果项目部署在 `/my-app/` 子路径下，资源引用也应该带上 `/my-app/` 前缀。

运行结果或预期现象：

生成的 HTML 中，资源路径可能类似：

```html
<link href="/my-app/css/main.def456.css" rel="stylesheet">
<script defer src="/my-app/js/main.abc123.js"></script>
```

初学者容易犯什么错：

**第一种错误：不知道项目部署在根路径还是子路径。**

构建配置必须和部署方式匹配。

**第二种错误：开发环境正常就忽略 publicPath。**

开发服务器通常帮你处理了很多细节，但生产部署路径可能完全不同。

**第三种错误：动态导入 chunk 404。**

如果你用了：

```js
import("./chart.js")
```

动态 chunk 的加载路径也会受到 `publicPath` 影响。主 JS 能加载，不代表动态 chunk 一定能加载。

资源 404 时，一定要看 Network 面板里的完整请求 URL，而不是只看源码里的路径。

### 阅读 webpack 报错信息的基本方法

webpack 报错虽然看起来长，但通常可以拆成几层读。

比如：

```text
ERROR in ./src/style.scss 1:0
Module parse failed: Unexpected token (1:0)
You may need an appropriate loader to handle this file type
> $primary-color: #1677ff;
```

可以这样读：

```text
ERROR in ./src/style.scss 1:0
错误发生在 src/style.scss 第 1 行第 0 列

Module parse failed
模块解析失败

Unexpected token
遇到了不认识的语法

You may need an appropriate loader
可能缺少合适的 loader

> $primary-color: #1677ff;
具体不认识的是 Sass 变量语法
```

所以结论不是“webpack 坏了”，而是：

```text
webpack 遇到了 SCSS，但没有正确配置 sass-loader
```

再看另一个：

```text
Module not found: Error: Can't resolve '@/utils/format'
```

可以拆成：

```text
Can't resolve：路径解析失败
@/utils/format：失败的是这个别名路径
```

排查方向：

```text
resolve.alias 是否配置了 @？
@ 是否指向 src？
src/utils/format.js 是否存在？
resolve.extensions 是否包含 .js？
路径大小写是否一致？
```

阅读报错时，不要急着看全部内容，先抓这些关键词：

```text
Module not found
Module parse failed
Can't resolve
Unexpected token
Cannot find module
ValidationError
Conflict
TypeError
```

它们通常对应不同问题类型。

### 建议保留一套最小可运行配置

当配置越来越复杂时，排查会变难。

建议你始终知道项目的“最小可运行配置”是什么样。

例如，只处理 JS、CSS、HTML 的最小配置：

```js
const path = require("path");
const HtmlWebpackPlugin = require("html-webpack-plugin");

module.exports = {
  mode: "development",

  entry: "./src/index.js",

  output: {
    filename: "main.js",
    path: path.resolve(__dirname, "dist"),
    clean: true,
  },

  module: {
    rules: [
      {
        test: /\.css$/i,
        use: ["style-loader", "css-loader"],
      },
    ],
  },

  plugins: [
    new HtmlWebpackPlugin({
      template: "./src/index.html",
    }),
  ],
};
```

代码在做什么：

这份配置只保留最基础能力：

```text
从 src/index.js 入口打包
输出 dist/main.js
处理 CSS
生成 HTML
```

关键逻辑是什么：

它不包含 Babel、TypeScript、Sass、PostCSS、React、Vue、性能优化、缓存拆包等复杂内容。

为什么这样写：

当复杂配置出问题时，可以回到最小配置验证基础链路是否正常。

运行结果或预期现象：

如果最小配置能跑通，说明 webpack 基础流程没有问题。
再逐步加回 Babel、Sass、TypeScript、React 等配置，就能定位是哪一层引入了问题。

初学者容易犯什么错：

**第一种错误：一次性加太多配置。**

比如同时加 React、TypeScript、Sass、CSS Modules、PostCSS、路径别名、生产优化。
一旦报错，很难知道是哪一项导致的。

**第二种错误：复制大段配置后不理解。**

配置不是越长越好。每一段都应该能回答：

```text
它处理什么文件？
它解决什么问题？
它依赖哪些 npm 包？
它只用于开发，还是也用于生产？
```

**第三种错误：没有版本意识。**

webpack 4 和 webpack 5 的资源处理方式不同。旧教程里的 `file-loader`、`url-loader`，在 webpack 5 中很多场景可以用 Asset Modules 代替。

### 常见误区汇总

**误区一：webpack 会自动处理 src 下所有文件。**

不会。

webpack 从入口出发，顺着依赖图处理资源。

如果一个文件没有被入口直接或间接引用，webpack 通常不会主动处理它。

------

**误区二：配置了 loader，就一定生效。**

不一定。

还要满足：

```text
文件被 import 进入依赖图
test 能匹配到文件
loader 已安装
loader 顺序正确
没有被 exclude 排除
```

------

**误区三：开发环境正常，生产环境就一定正常。**

不一定。

开发和生产配置目标不同：

```text
开发环境：调试、热更新、快速反馈
生产环境：压缩、hash、CSS 抽离、缓存、部署路径
```

所以生产构建必须单独测试。

------

**误区四：所有报错都是 webpack 问题。**

不是。

例如：

```text
TypeScript 类型错误
React 运行时报错
CSS 优先级问题
接口跨域问题
服务器静态资源配置问题
```

这些都可能和 webpack 配置无关，或者只是部分相关。

------

**误区五：优化配置越多越好。**

不是。

优化要基于真实问题：

```text
首屏 bundle 太大
第三方依赖重复
动态 chunk 404
缓存命中率差
构建速度慢
```

没有观察和指标的优化，很容易变成配置堆砌。

### 小结：排查 webpack 问题，要按层次缩小范围

这一章我们没有继续增加新功能，而是专门训练了 webpack 问题排查思路。

你现在可以把常见问题归类为：

```text
路径问题：Module not found / Can't resolve
loader 问题：Module parse failed / Unexpected token
Babel 问题：现代语法、JSX、TS 语法没有转换
plugin 问题：位置写错、没 new、模板或构建流程异常
CSS 问题：没 import、loader 顺序、CSS Modules、样式覆盖
资源问题：图片 404、源码路径和访问路径混淆
环境问题：dev 正常、prod 异常
部署问题：publicPath、子路径、动态 chunk 404
```

遇到问题时，不要马上大改配置。

更稳妥的方式是：

```text
先看错误关键词
再判断发生阶段
再定位文件
再判断属于哪一层
最后只修改最相关的配置
```

到这里，webpack 入门学习的主体内容已经基本完整了。

最后一章会做收束：我们会整理 webpack 的进阶方向和长期学习路线，包括自定义 loader / plugin 的学习时机、webpack 与 Vite / Rollup / esbuild 的定位差异，以及如何阅读成熟项目中的 webpack 配置。

## 第 12 章：进阶方向与学习路线

到这里，这份 webpack 入门笔记已经完成了从“是什么”到“能实践”的主线：

```text
理解 webpack 解决什么问题
  ↓
理解模块、依赖图、bundle
  ↓
搭建最小项目
  ↓
读懂基础配置
  ↓
使用 loader 处理不同文件
  ↓
使用 plugin 扩展构建流程
  ↓
配置开发环境和生产环境
  ↓
进行初步性能优化
  ↓
理解 webpack 与常见技术栈的协作
  ↓
掌握常见错误排查思路
```

最后一章不再继续堆配置，而是帮助你建立后续学习地图：哪些内容值得继续深入，哪些内容不必过早学习，以及 webpack 应该如何和 Vite、Rollup、esbuild 等现代工具放在一起理解。

### webpack 进阶应该学什么

入门阶段，我们已经掌握了 webpack 最核心的一组能力：

```text
entry
output
mode
loader
plugin
devServer
devtool
resolve
optimization
code splitting
tree shaking
cache
```

如果继续进阶，建议不要按“配置项字典”的方式学，而是按真实问题来学。

**第一类：构建产物优化**

你可以继续深入：

```text
更细粒度的 splitChunks.cacheGroups
runtimeChunk 的缓存影响
CSS 代码分割
图片压缩
字体资源优化
Source Map 发布策略
长期缓存策略
```

这些内容适合在你已经能读懂 `dist` 目录，并能用浏览器 Network 面板观察资源加载时再学。

**第二类：构建速度优化**

当项目变大后，开发者会明显感受到：

```text
启动慢
重新构建慢
生产构建慢
CI 构建慢
```

这时可以继续研究：

```text
缓存 cache
thread-loader
减少 loader 处理范围
缩小 Babel / TypeScript 编译范围
合理排除 node_modules
使用更快的转译器
分析构建耗时
```

不过初学阶段不要过早优化构建速度。小项目里配置复杂度带来的成本，可能比优化收益还高。

**第三类：大型项目配置组织**

项目复杂后，webpack 配置可能不再只是三份文件：

```text
webpack.common.js
webpack.dev.js
webpack.prod.js
```

可能还会有：

```text
多页面配置
多环境配置
微前端配置
组件库构建配置
SSR 构建配置
内部脚手架配置
```

这时你要关注的不是“某个配置项怎么背”，而是：

```text
配置如何分层
公共能力如何复用
环境差异如何隔离
团队如何约定目录结构
构建问题如何定位
```

webpack 官方文档本身也鼓励从 Guides 和 Concepts 入手理解核心概念，再逐步深入配置和插件系统；这和我们这份笔记的学习顺序是一致的。([webpack](https://webpack.js.org/?utm_source=chatgpt.com))

### 自定义 loader 和 plugin 的学习时机

很多学习 webpack 的人，会很早看到“手写 loader”“手写 plugin”这样的文章。

但对初学者来说，不建议太早进入这部分。

更合理的学习时机是：

```text
你已经理解 loader 和 plugin 的区别
你能读懂常见 webpack 配置
你知道构建过程中哪些问题是文件转换问题
你知道哪些问题是构建流程扩展问题
你在真实项目中遇到了通用工具无法满足的需求
```

**什么时候需要自定义 loader？**

当你遇到“某类文件需要转换成 JavaScript 模块”的需求时，才考虑自定义 loader。

例如：

```text
把自定义模板语法转换成 JS
把某种文本文件转换成模块
给源码自动注入一些内容
把 Markdown 转成组件或 HTML 字符串
```

一个非常简化的 loader 可以长这样：

```js
// loaders/banner-loader.js
module.exports = function (source) {
  const banner = "// This file is processed by banner-loader\n";
  return banner + source;
};
```

在 webpack 中使用：

```js
const path = require("path");

module.exports = {
  module: {
    rules: [
      {
        test: /\.js$/i,
        include: path.resolve(__dirname, "src"),
        use: path.resolve(__dirname, "loaders/banner-loader.js"),
      },
    ],
  },
};
```

代码在做什么：

`banner-loader.js` 接收源文件内容 `source`，然后在文件最前面加上一行注释。webpack 配置中把 `src` 目录下的 `.js` 文件交给这个 loader 处理。

关键逻辑是什么：

loader 本质上是一个函数。它接收文件内容，返回转换后的内容。

为什么这样写：

这个例子很简单，只是为了说明 loader 的输入和输出关系。真实 loader 可能会解析 AST、处理资源路径、读取配置项等。

运行结果或预期现象：

如果 `src/index.js` 原来是：

```js
console.log("Hello webpack");
```

经过 loader 处理后，进入后续构建流程的内容大致会变成：

```js
// This file is processed by banner-loader
console.log("Hello webpack");
```

初学者容易犯什么错：

不要把这个例子当成生产可用 loader。它只是帮助理解 loader 工作模型。真实 loader 还要考虑 Source Map、异步处理、缓存、错误提示等问题。

**什么时候需要自定义 plugin？**

当你想参与 webpack 构建生命周期，而不是只转换某个文件时，才考虑 plugin。

例如：

```text
构建完成后输出报告
根据构建结果生成额外文件
统计资源大小
上传构建产物
检查构建产物是否符合团队规范
```

一个极简 plugin 可以这样写：

```js
// plugins/build-log-plugin.js
class BuildLogPlugin {
  apply(compiler) {
    compiler.hooks.done.tap("BuildLogPlugin", (stats) => {
      console.log("webpack 构建完成");
    });
  }
}

module.exports = BuildLogPlugin;
```

在 webpack 中使用：

```js
const BuildLogPlugin = require("./plugins/build-log-plugin");

module.exports = {
  plugins: [
    new BuildLogPlugin(),
  ],
};
```

代码在做什么：

`BuildLogPlugin` 定义了一个 `apply` 方法。webpack 执行构建时会调用插件的 `apply` 方法。这里通过 `compiler.hooks.done.tap` 注册了一个构建完成后的回调。

关键逻辑是什么：

plugin 不是处理某一个文件，而是挂到 webpack 构建流程的某个阶段。

为什么这样写：

这个例子展示了 plugin 的基本模型：通过 webpack 提供的 hook，在合适的构建阶段执行自定义逻辑。

运行结果或预期现象：

执行构建后，终端会输出：

```text
webpack 构建完成
```

初学者容易犯什么错：

不要一开始就深入 webpack plugin 的全部 hook。先记住：plugin 是通过 webpack 生命周期扩展构建流程。等你能读懂常见 plugin 的使用方式后，再学习它的内部原理会更自然。

### webpack、Vite、Rollup、esbuild 的定位差异

现代前端里，webpack 已经不是唯一构建工具。

常见工具包括：

```text
webpack
Vite
Rollup
esbuild
Rspack
Parcel
Turbopack
Rolldown
```

这一节先重点比较 webpack、Vite、Rollup 和 esbuild，因为它们是初学者最容易一起看到的几个名字。

**webpack：面向应用的成熟构建系统**

webpack 的核心优势是：

```text
生态成熟
loader / plugin 体系强大
适合复杂应用构建
历史项目和企业项目中非常常见
对各种资源类型的处理能力强
```

它不只是 JS bundler，而是一个面向前端工程的模块打包和构建系统。webpack 官方概念中仍然强调入口、输出、loader、plugin 等核心概念；这些概念也是理解大量历史项目和复杂前端工程的重要基础。([webpack](https://webpack.js.org/?utm_source=chatgpt.com))

适合继续深入 webpack 的场景：

```text
维护已有 webpack 项目
需要深度定制构建流程
项目依赖复杂 loader/plugin 生态
公司内部脚手架基于 webpack
需要理解历史工程和大型项目配置
```

**Vite：更偏向现代开发体验的工具链**

Vite 的重点是开发体验。当前 Vite 官方文档把它描述为一个让现代 Web 项目拥有更快、更轻量开发体验的构建工具，主要由开发服务器和生产构建命令两部分组成；文档还说明它在开发阶段基于原生 ESM 提供能力，并预配置生产构建输出优化后的静态资源。([vitejs](https://vite.dev/guide/?utm_source=chatgpt.com))

Vite 的思路和传统 bundle-based dev server 不一样。官方“Why Vite”文档说明，Vite 会把依赖和源码分开处理：依赖较少变化，可以预打包；源码经常变化，则通过原生 ESM 按需提供给浏览器，这也是它开发启动和更新体验较快的重要原因之一。([vitejs](https://vite.dev/guide/why?utm_source=chatgpt.com))

适合优先考虑 Vite 的场景：

```text
新建中小型现代前端项目
React / Vue / Svelte 等现代框架项目
希望开发服务器启动快、HMR 快
不需要特别复杂的 webpack 定制能力
```

需要注意的是，Vite 也在持续演进。当前 Vite 文档中已经出现 Rolldown 相关构建描述，而旧版本资料中常见的是“开发阶段依赖 esbuild、生产构建使用 Rollup”的说法；学习时要注意区分版本和文档时间，不要把旧资料当成永远不变的事实。([vitejs](https://vite.dev/guide/?utm_source=chatgpt.com))

**Rollup：更适合库构建和 ES Module 优化**

Rollup 是 JavaScript 模块打包器，官方介绍中强调它可以把小块代码编译成更大、更复杂的代码，例如库或应用，并且基于 ES Module 进行静态分析和 Tree Shaking。([rollupjs.org](https://rollupjs.org/guide/en/?utm_source=chatgpt.com))

Rollup 常见于：

```text
组件库
工具库
SDK
npm 包
需要输出 ESM / CJS / UMD 等格式的库
```

如果你要开发一个给别人安装使用的库，例如：

```text
my-ui-library
my-utils
my-sdk
```

Rollup 往往比 webpack 更自然，因为它在库构建、ESM 输出、Tree Shaking 方面有很清晰的定位。

**esbuild：追求速度的构建和转换工具**

esbuild 官方首页直接把它定位为“An extremely fast bundler for the web”，也就是极快的 Web 打包工具；它支持 bundling、minification、transpilation 等能力，并以速度作为非常突出的目标。([esbuild.github.io](https://esbuild.github.io/?utm_source=chatgpt.com))

esbuild 常见用途：

```text
快速转译 TypeScript / JSX
快速压缩代码
作为其他工具链的底层能力
构建简单项目
加速开发工具
```

不过，速度快不代表它在所有复杂应用场景下都完全替代 webpack。复杂项目里还要考虑插件生态、框架集成、资源处理、兼容性策略、团队已有基础设施等因素。

可以用下面这张表快速建立定位感：

| 工具    | 更突出的定位                            | 更常见场景                     |
| ------- | --------------------------------------- | ------------------------------ |
| webpack | 成熟、可配置、生态完整的应用构建系统    | 复杂应用、历史项目、企业工程   |
| Vite    | 现代开发体验、快速 dev server、开箱即用 | 新项目、现代框架项目           |
| Rollup  | ES Module 打包和库构建                  | 组件库、工具库、SDK            |
| esbuild | 极快的转换、压缩、打包能力              | 工具链底层、快速构建、转译压缩 |

这张表不是绝对边界。真实项目中，这些工具经常互相协作，而不是互相完全替代。

### 如何阅读成熟项目中的 webpack 配置

学完入门内容后，最好的进阶方式之一，就是去读真实项目配置。

但成熟项目里的 webpack 配置往往很长，初学者一眼看过去容易头大。

建议按照下面顺序读。

**第一步：先找入口和输出**

先看：

```js
entry
output
```

问自己：

```text
项目从哪里开始打包？
是单入口还是多入口？
输出目录在哪里？
文件名是否带 hash？
是否配置了 publicPath？
```

不要一上来就陷入 plugin 细节。

**第二步：看 module.rules**

找到：

```js
module: {
  rules: [...]
}
```

逐条问：

```text
test 匹配什么文件？
use 用了哪些 loader？
loader 执行顺序是什么？
include / exclude 限制了哪些范围？
这个规则是开发环境还是生产环境使用？
```

例如：

```js
{
  test: /\.module\.scss$/i,
  use: [
    MiniCssExtractPlugin.loader,
    {
      loader: "css-loader",
      options: {
        modules: true,
      },
    },
    "postcss-loader",
    "sass-loader",
  ],
}
```

代码在做什么：

这条规则处理 `.module.scss` 文件，并启用 CSS Modules，同时经过 Sass 和 PostCSS 处理，最后在生产环境中抽离成单独 CSS 文件。

关键逻辑是什么：

loader 从右往左执行：

```text
sass-loader
  ↓
postcss-loader
  ↓
css-loader with modules
  ↓
MiniCssExtractPlugin.loader
```

为什么这样写：

SCSS 需要先变成 CSS，CSS 再经过 PostCSS 后处理，然后由 css-loader 解析并启用 CSS Modules，最后由 MiniCssExtractPlugin 抽离输出。

运行结果或预期现象：

组件中可以写：

```js
import styles from "./Button.module.scss";
```

最终页面上使用的是构建后生成的局部化 class 名。

初学者容易犯什么错：

看到长 loader 链时不要从左往右理解。始终记住：loader 链通常从右往左执行。

**第三步：看 plugins**

找到：

```js
plugins: [...]
```

逐个判断：

```text
这个 plugin 生成了什么？
它参与哪个构建阶段？
它只在开发环境用，还是生产环境也用？
它是否依赖某个 loader 配合？
```

例如：

```text
HtmlWebpackPlugin：生成 HTML
MiniCssExtractPlugin：抽离 CSS
DefinePlugin：注入构建期常量
BundleAnalyzerPlugin：分析 bundle 体积
```

**第四步：看 optimization**

成熟项目的优化配置可能很多。

先关注：

```text
splitChunks
runtimeChunk
minimize
minimizer
usedExports
sideEffects
```

问自己：

```text
第三方依赖是否拆出？
公共模块是否拆出？
运行时代码是否拆出？
Tree Shaking 是否有相关配置？
是否自定义压缩器？
```

**第五步：看环境拆分方式**

最后看配置是如何组织的：

```text
webpack.common.js
webpack.dev.js
webpack.prod.js
webpack.config.js 接收 env 参数
内部脚手架生成配置
框架封装配置
```

读成熟配置时，不要试图一次读完所有内容。先从主线抓住：

```text
入口 → 模块处理 → 插件增强 → 输出 → 优化 → 环境差异
```

这条线读顺了，再看细节会容易很多。

### 从“会配置”到“会设计构建方案”

webpack 学到后期，重点不再是“这个配置项怎么写”，而是“为什么这个项目应该这样构建”。

可以用几个真实问题训练自己。

**问题一：这是应用还是库？**

如果是应用，更关注：

```text
首屏加载
路由懒加载
静态资源部署
缓存策略
开发服务器
生产构建
```

如果是库，更关注：

```text
输出格式
是否 external 依赖
Tree Shaking 友好性
类型声明
包体积
package.json 的 exports / main / module
```

应用构建和库构建的目标不同。webpack 更常用于复杂应用构建，Rollup 则经常用于库构建场景。Rollup 官方介绍也强调它可以将小块代码编译成库或应用，并利用 ES Module 静态分析排除未使用代码。([rollupjs.org](https://rollupjs.org/guide/en/?utm_source=chatgpt.com))

**问题二：这是开发体验问题，还是生产质量问题？**

开发体验问题：

```text
启动慢
HMR 慢
Source Map 不准
报错不清晰
本地代理不方便
```

生产质量问题：

```text
bundle 太大
缓存不稳定
资源 404
首屏慢
Source Map 暴露
代码重复打包
```

不要用生产优化手段解决开发体验问题，也不要用开发配置直接上线。

**问题三：这个功能应该由谁负责？**

例如：

```text
JSX 转换 → Babel / SWC 等转译工具
TS 类型检查 → TypeScript
SCSS 编译 → Sass
CSS 后处理 → PostCSS
HTML 生成 → HtmlWebpackPlugin
模块打包 → webpack
开发服务器 → webpack-dev-server 或其他 dev server
```

webpack 是组织者，但不是所有能力本身。

**问题四：这个优化有证据吗？**

做优化前最好先观察：

```text
dist 文件体积
Network 加载顺序
bundle analyzer 报告
Performance 面板
线上监控数据
CI 构建耗时
```

没有证据的优化，很容易变成“配置炫技”。

### 推荐学习路线

这份笔记结束后，你可以按下面路线继续学习。

**第一阶段：把基础项目敲熟**

目标不是复制配置，而是能独立解释每一段配置。

建议反复练习：

```text
从零搭 webpack 项目
添加 CSS
添加图片
添加 Babel
添加 HtmlWebpackPlugin
添加 dev server
拆分 dev/prod 配置
生产构建输出 hash 文件
```

完成标准：

```text
看到基础配置能说出每段作用
构建失败时能根据报错定位方向
知道 src 和 dist 的区别
知道 loader 和 plugin 的区别
```

**第二阶段：做一个小型真实项目**

例如：

```text
Todo List
后台列表页
图片展示页
简单 React 页面
简单 Vue 页面
```

在项目里练习：

```text
路由级动态导入
CSS Modules
Sass
PostCSS
生产构建预览
bundle 分析
```

完成标准：

```text
能够解释每个资源如何进入依赖图
能够检查生产构建结果
能够排查 CSS、图片、路径、环境变量问题
```

**第三阶段：阅读成熟项目配置**

找一个你正在维护的项目，或者找一个开源项目的构建配置。

阅读顺序：

```text
entry / output
module.rules
plugins
optimization
resolve
devServer
环境拆分
```

完成标准：

```text
能画出项目构建流程
能知道每类文件怎么处理
能判断哪些配置是历史遗留
能提出小范围改动方案
```

**第四阶段：学习构建工具生态**

这时可以系统比较：

```text
webpack
Vite
Rollup
esbuild
Rspack
Turbopack
Rolldown
Parcel
```

重点不是争论“谁最好”，而是判断：

```text
这个项目为什么选它？
它解决了什么问题？
它牺牲了什么灵活性？
它适合应用还是库？
它适合新项目还是老项目迁移？
```

Vite 当前官方文档明确强调其目标是为现代 Web 项目提供更快、更轻量的开发体验，同时保留可扩展的插件和配置能力；esbuild 官方突出速度；Rollup 官方突出 ES Module 打包和 Tree Shaking。把这些定位放在一起看，比单独比较“谁更快”更有意义。([vitejs](https://vite.dev/guide/?utm_source=chatgpt.com))

**第五阶段：学习自定义 loader / plugin**

最后再进入：

```text
webpack Compiler / Compilation
loader API
plugin hook
Tapable
自定义构建插件
内部脚手架
构建平台
```

完成标准：

```text
能写简单 loader
能写简单 plugin
能理解 plugin 在构建生命周期中做了什么
能判断一个需求应该写 loader、plugin，还是用现成生态
```

### 不建议初学者过早投入的内容

有些内容很重要，但不适合刚入门时深挖。

**不建议过早手写复杂 plugin**

原因是 plugin 涉及 webpack 内部生命周期、hook、compilation、chunk、asset 等概念。没有足够项目经验时，很容易看懂一半、用不上。

**不建议过早研究所有 optimization 细节**

`splitChunks.cacheGroups` 可以非常复杂，但初学阶段先理解：

```text
为什么要拆包
哪些代码适合拆
拆完如何验证
```

比背所有字段更重要。

**不建议一开始就纠结 webpack、Vite 谁更好**

工具选择要看项目背景。

```text
新项目可能 Vite 更顺手
老项目可能 webpack 成本更低
库项目可能 Rollup 更自然
工具链底层可能 esbuild 更合适
```

脱离场景讨论工具优劣，意义不大。

**不建议复制大型项目配置到小项目**

大型项目配置通常服务于复杂需求：

```text
多环境
多入口
国际化
监控
错误上报
微前端
SSR
老浏览器兼容
内部发布平台
```

小项目照搬，只会增加学习成本。

### 最后的知识框架回顾

现在可以把 webpack 的知识框架压缩成一张图：

```text
源码 src
  ↓
entry 入口
  ↓
依赖图 dependency graph
  ↓
module.rules + loader
  ↓
plugins 扩展构建流程
  ↓
optimization 优化拆包、缓存、Tree Shaking
  ↓
output 输出 dist
  ↓
浏览器加载 HTML / JS / CSS / assets
```

再换成问题视角：

```text
从哪里开始？        entry
输出到哪里？        output
当前什么模式？      mode
某类文件怎么处理？  loader
构建流程怎么增强？  plugin
模块路径怎么找？    resolve
怎么调试源码？      devtool
怎么本地开发？      devServer
怎么生产优化？      optimization
怎么缓存？          contenthash / runtimeChunk / splitChunks
怎么排错？          看报错关键词，分层定位
```

如果你能用自己的话解释上面这些问题，就已经不是“只会复制 webpack 配置”的阶段了。

### 收束：学习 webpack 的真正价值

学习 webpack 的价值，不只是学会某个工具。

更重要的是，你会理解现代前端工程中的一组通用思想：

```text
模块化
依赖图
构建流程
资源处理
开发环境
生产环境
代码分割
缓存策略
工程化协作
问题排查
```

这些思想不会因为工具变化而过时。

即使你以后主要使用 Vite、Rollup、esbuild、Rspack 或其他工具，webpack 中学到的很多概念仍然能迁移过去：

```text
入口和输出
模块解析
资源转换
插件扩展
开发服务器
生产构建
按需加载
Tree Shaking
缓存优化
```

所以，webpack 入门的最终目标不是把所有配置背下来，而是建立一种工程化判断能力：

**看到一个前端项目，你能理解它的源码如何变成浏览器可运行的资源；看到一个构建错误，你能判断它大概发生在哪一层；看到一个性能问题，你能知道应该从体积、拆包、缓存还是加载顺序入手。**

到这里，这份 webpack 学习笔记的主线就完整闭合了。