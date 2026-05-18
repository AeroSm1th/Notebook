## 第 1 章：认识 Axios：它是什么，解决什么问题

在学习 Axios 之前，我们先不急着写大量代码。对初学者来说，最重要的是先弄清楚：**Axios 在应用开发中到底扮演什么角色**。

你可以先把 Axios 理解成一个“帮我们和服务器沟通的请求工具”。当网页、移动端页面、Node.js 服务需要向后端接口获取数据、提交表单、上传文件、登录校验时，经常就会用到类似 Axios 这样的 HTTP 请求库。

Axios 官方文档对它的定位是：**一个基于 Promise 的 HTTP 客户端，适用于浏览器和 Node.js**。它可以在浏览器和 Node.js 中使用；在浏览器中底层使用 XMLHttpRequest，在 Node.js 中使用原生 `http` 模块。([axios.nodejs.cn](https://axios.nodejs.cn/docs/intro "立即开始 | Axios 文档"))

### HTTP 请求在应用开发中扮演什么角色

绝大多数应用都不是孤立运行的。

比如一个普通的用户管理页面，页面本身可能只负责展示按钮、输入框和表格，但真实数据通常来自服务器：

- 打开用户列表时，需要向服务器请求用户数据。
    
- 点击“新增用户”时，需要把表单数据提交给服务器。
    
- 修改用户信息时，需要告诉服务器更新哪条数据。
    
- 删除用户时，需要通知服务器删除对应记录。
    
- 登录成功后，后续请求可能还要携带身份凭证。
    

这些“向服务器要数据、给服务器发数据”的过程，本质上就是 **HTTP 请求**。

可以用一个简单的场景来理解：

用户在浏览器中点击“查询订单”按钮，前端代码会向后端接口发送请求：

```text
浏览器页面  --->  后端接口  --->  数据库
   ↑              ↓
   └──── 返回订单数据
```

在这个过程中，Axios 主要负责的是中间这一步：

```text
前端代码通过 Axios 发请求
Axios 把请求发送给服务器
服务器返回响应
Axios 把响应结果交给前端代码
```

也就是说，Axios 本身不负责渲染页面，也不负责操作数据库。它的核心职责是：**帮助 JavaScript 代码更方便地发送 HTTP 请求，并处理服务器返回的结果**。

### Axios 是什么：HTTP Client、Promise 与跨环境

要理解 Axios，可以拆开三个关键词。

**HTTP Client**

“Client”可以理解成“客户端”。HTTP Client 就是“发送 HTTP 请求的客户端工具”。

浏览器本身可以发请求，Node.js 也可以发请求，但直接使用底层能力通常比较繁琐。Axios 做的事情，就是把常见请求操作包装成更容易使用的 API。

例如，请求一篇文章数据时，可以写成这样：

```js
import axios from 'axios';

const response = await axios.get('https://jsonplaceholder.typicode.com/posts/1');

console.log(response.data);
```

这段代码在做什么：

它使用 `axios.get()` 向一个接口地址发送 GET 请求。`GET` 通常用于“获取数据”。请求完成后，Axios 会返回一个响应对象，常用的数据通常放在 `response.data` 里面。

关键逻辑是：

```js
const response = await axios.get(url);
```

这里的 `await` 表示：等待请求完成，再继续执行后面的代码。

为什么这样写：

网络请求不是瞬间完成的。代码发出请求后，要等待服务器处理并返回结果。Axios 基于 Promise，因此可以和 `async/await` 很自然地配合使用。官方文档也明确说明 Axios 支持 Promise API。([axios.nodejs.cn](https://axios.nodejs.cn/docs/intro "立即开始 | Axios 文档"))

预期现象是：

如果接口正常返回数据，控制台会打印类似这样的结果：

```js
{
  userId: 1,
  id: 1,
  title: '...',
  body: '...'
}
```

初学者容易犯的错误是直接这样写：

```js
const response = axios.get('https://jsonplaceholder.typicode.com/posts/1');

console.log(response.data);
```

这段代码的问题是：`axios.get()` 返回的是一个 Promise，而不是已经完成的响应结果。没有 `await` 或 `.then()`，就不能直接拿到 `response.data`。

**Promise**

Promise 是 JavaScript 中处理异步任务的一种机制。网络请求就是典型的异步任务。

所谓“异步”，可以简单理解为：这件事需要等待，但程序不能一直卡死在这里。

比如你点外卖时，不会站在厨房门口什么都不做，而是下单后等待通知。网络请求也是类似的：代码发出请求后，等待服务器返回结果。

Axios 基于 Promise，所以它可以这样写：

```js
axios.get('/api/users')
  .then(function (response) {
    console.log(response.data);
  })
  .catch(function (error) {
    console.log(error);
  });
```

也可以这样写：

```js
try {
  const response = await axios.get('/api/users');
  console.log(response.data);
} catch (error) {
  console.log(error);
}
```

这两种写法表达的是同一件事：

请求成功时，处理响应数据；请求失败时，处理错误。

在后续章节中，我们会优先使用 `async/await`。因为它更接近同步代码的阅读习惯，对初学者更友好。

**跨环境**

Axios 可以在浏览器和 Node.js 中使用。官方文档称它是“同构”的，也就是同一套代码库可以运行在浏览器和 Node.js 环境中；浏览器端底层使用 XMLHttpRequest，服务器端使用 Node.js 原生 `http` 模块。([axios.nodejs.cn](https://axios.nodejs.cn/docs/intro "立即开始 | Axios 文档"))

这意味着，Axios 不只适合前端页面，也可以用于 Node.js 脚本、服务端接口调用、命令行工具等场景。

不过在入门阶段，我们会优先从浏览器和前端项目角度学习，因为这是初学者最常见的使用场景。

### Axios 与 fetch、XMLHttpRequest 的关系

学习 Axios 时，初学者经常会问：

既然浏览器已经有 `fetch`，为什么还要学 Axios？

要回答这个问题，可以先看三者的关系。

|工具|可以理解成什么|使用体验|初学者理解建议|
|---|---|---|---|
|XMLHttpRequest|较早期的浏览器请求能力|写法偏繁琐|知道它是浏览器底层请求能力即可|
|fetch|浏览器内置的现代请求 API|比 XMLHttpRequest 简洁|可以作为 Axios 的对照对象学习|
|Axios|第三方 HTTP 请求库|封装更完整，项目能力更强|重点学习它如何简化请求和统一处理|

XMLHttpRequest 是较早期的浏览器请求方式，Axios 在浏览器环境中底层会使用它。([axios.nodejs.cn](https://axios.nodejs.cn/docs/intro "立即开始 | Axios 文档")) 但在日常项目中，我们通常不会直接写大量 XMLHttpRequest 代码，因为它的写法相对繁琐。

`fetch` 是浏览器内置的现代请求 API。它不需要额外安装，语法也比 XMLHttpRequest 简洁。比如：

```js
const response = await fetch('/api/users');
const data = await response.json();

console.log(data);
```

Axios 的写法通常是：

```js
const response = await axios.get('/api/users');

console.log(response.data);
```

这两个例子都能完成“请求用户列表”的目标，但 Axios 往往在项目中更方便，尤其是在这些场景下：

- 想统一配置接口基础地址。
    
- 想统一设置超时时间。
    
- 想在每个请求前自动加 Token。
    
- 想统一处理错误。
    
- 想统一处理响应数据。
    
- 想取消请求。
    
- 想处理上传、下载进度。
    

这些能力 Axios 都作为常见特性提供，例如拦截请求和响应、转换请求和响应数据、取消请求、超时处理、自动处理 JSON 数据等。([axios.nodejs.cn](https://axios.nodejs.cn/docs/intro "立即开始 | Axios 文档"))

不过，这并不意味着 Axios 一定“比 fetch 更高级”或者“必须替代 fetch”。更准确的说法是：

`fetch` 更像浏览器提供的原生能力，Axios 更像在真实项目中帮你做好大量封装的请求工具。

在简单场景中，`fetch` 完全够用；在中大型项目中，Axios 的统一配置、实例、拦截器、错误处理等能力会更容易体现价值。

### Axios 常见使用场景

Axios 最常见的场景是前端项目请求后端接口。

例如，一个 Vue 或 React 项目中，页面需要展示文章列表：

```js
const response = await axios.get('/api/articles');

console.log(response.data);
```

这里的 `/api/articles` 通常是后端提供的接口地址。前端不直接访问数据库，而是通过接口向后端请求数据。

另一个常见场景是提交表单：

```js
const form = {
  username: 'alice',
  password: '123456'
};

const response = await axios.post('/api/login', form);

console.log(response.data);
```

这段代码在做什么：

它使用 `axios.post()` 向 `/api/login` 提交一个对象。`POST` 通常用于“提交数据”或“创建资源”。

关键逻辑是：

```js
axios.post('/api/login', form)
```

第一个参数是请求地址，第二个参数是要提交的数据。

为什么这样写：

登录时，用户输入的用户名和密码需要发送给服务器验证。相比 GET 请求把参数拼在 URL 后面，POST 更适合提交表单类数据。

预期现象是：

如果登录成功，服务器可能返回用户信息、Token 或登录状态，例如：

```js
{
  code: 0,
  message: '登录成功',
  data: {
    token: '...'
  }
}
```

初学者容易犯的错误是把 POST 数据写到错误的位置：

```js
// 错误示例：很多初学者会误以为 params 就是所有参数
await axios.post('/api/login', {
  params: {
    username: 'alice',
    password: '123456'
  }
});
```

这段代码并不是不能运行，但它提交给后端的数据结构变成了：

```js
{
  params: {
    username: 'alice',
    password: '123456'
  }
}
```

如果后端期望收到的是：

```js
{
  username: 'alice',
  password: '123456'
}
```

那么就可能出现“后端收不到参数”的问题。

现在不用急着完全掌握这个区别。后面的第 4 章会专门讲 `params`、`data`、请求头、请求体这些内容。

Axios 还常用于这些真实场景：

- 用户登录、注册、退出登录。
    
- 查询列表、搜索数据、分页加载。
    
- 新增、编辑、删除业务数据。
    
- 上传头像、上传文件。
    
- 下载文件、导出 Excel。
    
- 请求前自动携带 Token。
    
- 登录过期后自动跳转登录页。
    
- 统一处理接口错误提示。
    

这些内容不会在第一章一次性展开。现在只需要建立一个整体印象：**Axios 是项目中连接前端代码与后端接口的重要工具**。

### 初学者学习 Axios 应该先掌握什么

学习 Axios 时，不建议一开始就研究源码、适配器、拦截器执行链、复杂封装方案。

更合理的顺序是：

|学习阶段|重点问题|
|---|---|
|第一阶段|Axios 是什么，为什么要用|
|第二阶段|如何安装，如何发送第一个请求|
|第三阶段|GET、POST、PUT、DELETE 分别怎么用|
|第四阶段|参数、请求体、请求头、响应数据怎么处理|
|第五阶段|请求失败、超时、业务错误怎么处理|
|第六阶段|如何创建实例、统一配置、使用拦截器|
|第七阶段|如何结合登录认证、文件上传、TypeScript、项目封装|

在第一章，我们只需要记住几个核心判断：

第一，Axios 不是框架。它不会帮你创建页面，也不会帮你管理组件状态。它只负责 HTTP 请求相关的事情。

第二，Axios 不是后端。它不能直接查询数据库，也不能替代服务器接口。它只是把请求发送给服务器，并接收服务器返回的响应。

第三，Axios 不是只能用于浏览器。它也可以在 Node.js 中使用。只是入门阶段，我们通常先从前端页面请求接口开始学。

第四，Axios 的价值不只是“能发请求”。如果只是发一个简单请求，很多工具都能做到。Axios 真正适合项目开发的地方在于：它能帮助我们把请求配置、响应处理、错误处理、身份认证等逻辑统一起来。

到这里，我们已经完成了 Axios 的第一层认知：**它是 JavaScript 应用中用于发送 HTTP 请求的工具，常用于前端与后端接口通信。**

下一章就可以开始真正动手：安装 Axios，并发送第一个可以运行的请求。
## 第 2 章：安装 Axios，并发送第一个请求

上一章我们已经建立了一个基础认知：**Axios 是 JavaScript 应用中用于发送 HTTP 请求的工具**。这一章开始正式动手，把 Axios 安装到项目里，并发送第一个可以运行的请求。

这一章的目标不是一次性学完所有请求配置，而是先完成一件最重要的事：**让代码真正向服务器发出请求，并拿到返回数据**。

### 在不同环境中安装 Axios

Axios 可以在浏览器和 Node.js 中使用。官方文档提供了多种安装方式，包括 npm、yarn、pnpm，以及通过 jsDelivr 或 unpkg 的 CDN 方式引入。对于现代前端项目，最常见的是使用 npm、pnpm 或 yarn 安装；对于简单 HTML 页面，可以使用 CDN。([Axios 中文网](https://axios.nodejs.cn/docs/intro "立即开始 | Axios 文档"))

如果你使用 npm：

```bash
npm install axios
```

如果你使用 pnpm：

```bash
pnpm add axios
```

如果你使用 yarn：

```bash
yarn add axios
```

这三种方式的目标都是一样的：把 Axios 安装为当前项目的依赖。

在真实项目中，如果你看到 `package.json` 中出现类似内容：

```json
{
  "dependencies": {
    "axios": "^1.x.x"
  }
}
```

就说明这个项目已经安装了 Axios。具体版本号可能会随着时间变化，这里不用记死，只需要知道它会被记录在项目依赖中。

如果你只是写一个简单的 HTML 文件，不想搭建完整工程，也可以通过 CDN 引入。官方文档给出的 CDN 引入方式包括 jsDelivr 和 unpkg。([Axios 中文网](https://axios.nodejs.cn/docs/intro "立即开始 | Axios 文档"))

```html
<script src="https://cdn.jsdelivr.net/npm/axios/dist/axios.min.js"></script>
```

通过这种方式引入后，页面中会直接出现一个全局变量 `axios`，你可以直接使用它发送请求。

这两种方式的选择可以简单理解为：

|场景|推荐方式|原因|
|---|---|---|
|Vue、React、Vite、Webpack 项目|npm / pnpm / yarn|方便和项目依赖、打包工具一起管理|
|Node.js 脚本或服务端项目|npm / pnpm / yarn|方便通过 `import` 或 `require` 引入|
|简单 HTML 示例页面|CDN|不需要搭建工程，适合快速演示|
|正式生产项目|通常使用包管理器|更利于版本锁定、构建和维护|

初学者不用纠结“npm、pnpm、yarn 哪个更好”。如果你的项目已经使用其中一种包管理器，就继续使用同一种。

### 在浏览器项目中使用 Axios

假设你正在使用 Vite、Vue、React 或其他现代前端工程，安装完成后通常可以这样引入 Axios：

```js
import axios from 'axios';
```

然后发送一个 GET 请求：

```js
import axios from 'axios';

async function loadPost() {
  const response = await axios.get('https://jsonplaceholder.typicode.com/posts/1');

  console.log(response.data);
}

loadPost();
```

这段代码在做什么：

它先通过 `import axios from 'axios'` 引入 Axios，然后定义了一个异步函数 `loadPost()`。在函数内部，`axios.get()` 会向指定地址发送 GET 请求。请求成功后，Axios 会把服务器返回的结果包装成一个响应对象，常用数据在 `response.data` 中。

关键逻辑是：

```js
const response = await axios.get('https://jsonplaceholder.typicode.com/posts/1');
```

这里有三个重点：

第一，`axios.get()` 表示发送 GET 请求。

第二，`await` 表示等待请求完成。

第三，`response.data` 才是服务器返回的主要数据。

为什么这样写：

网络请求需要时间，不能像普通变量赋值一样立刻拿到结果。Axios 基于 Promise，所以可以配合 `async/await` 使用。官方文档也把 Promise API 作为 Axios 的核心特性之一。([Axios 中文网](https://axios.nodejs.cn/docs/intro "立即开始 | Axios 文档"))

运行后的预期现象是：

浏览器控制台会打印类似下面的数据：

```js
{
  userId: 1,
  id: 1,
  title: 'sunt aut facere repellat provident occaecati excepturi optio reprehenderit',
  body: 'quia et suscipit...'
}
```

你看到的具体内容可能会因为接口数据变化而不同，但整体结构大致是一个文章对象。

初学者容易犯的错误是忘记 `await`：

```js
import axios from 'axios';

async function loadPost() {
  const response = axios.get('https://jsonplaceholder.typicode.com/posts/1');

  console.log(response.data);
}

loadPost();
```

这段代码的问题在于：`axios.get()` 返回的是 Promise，不是最终响应结果。此时 `response.data` 通常拿不到你想要的数据。

正确写法是：

```js
const response = await axios.get('https://jsonplaceholder.typicode.com/posts/1');
console.log(response.data);
```

还有一种常见错误是忘记给函数加 `async`：

```js
function loadPost() {
  const response = await axios.get('https://jsonplaceholder.typicode.com/posts/1');

  console.log(response.data);
}
```

这段代码会报错，因为 `await` 通常需要写在 `async` 函数内部。

正确写法是：

```js
async function loadPost() {
  const response = await axios.get('https://jsonplaceholder.typicode.com/posts/1');

  console.log(response.data);
}
```

### 在普通 HTML 页面中使用 Axios

如果你暂时没有使用 Vue、React 或 Vite，只想用一个 HTML 文件体验 Axios，可以使用 CDN。

下面是一个完整示例：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <title>Axios 第一个请求</title>
</head>
<body>
  <h1>Axios 请求示例</h1>
  <button id="loadBtn">加载文章</button>
  <pre id="result"></pre>

  <script src="https://cdn.jsdelivr.net/npm/axios/dist/axios.min.js"></script>

  <script>
    const button = document.querySelector('#loadBtn');
    const result = document.querySelector('#result');

    button.addEventListener('click', async function () {
      try {
        const response = await axios.get('https://jsonplaceholder.typicode.com/posts/1');

        result.textContent = JSON.stringify(response.data, null, 2);
      } catch (error) {
        result.textContent = '请求失败，请稍后重试';
        console.error(error);
      }
    });
  </script>
</body>
</html>
```

这段代码在做什么：

页面上有一个按钮和一个用于展示结果的 `pre` 标签。点击按钮后，代码通过 Axios 请求一篇文章数据，然后把结果展示到页面上。

关键逻辑是：

```js
const response = await axios.get('https://jsonplaceholder.typicode.com/posts/1');

result.textContent = JSON.stringify(response.data, null, 2);
```

第一行负责发送请求，第二行负责把返回的数据格式化后显示到页面上。

为什么这样写：

在 HTML 页面中使用 CDN 引入 Axios 时，不需要写 `import axios from 'axios'`。因为 CDN 脚本加载完成后，浏览器中会直接有一个全局的 `axios` 对象。官方文档也提供了通过 jsDelivr CDN 和 unpkg CDN 引入 Axios 的方式。([Axios 中文网](https://axios.nodejs.cn/docs/intro "立即开始 | Axios 文档"))

预期现象是：

打开页面后，点击“加载文章”按钮，页面中会显示类似这样的 JSON 数据：

```json
{
  "userId": 1,
  "id": 1,
  "title": "...",
  "body": "..."
}
```

初学者容易犯的错误是把自己的业务脚本写在 Axios CDN 之前：

```html
<script>
  axios.get('https://jsonplaceholder.typicode.com/posts/1');
</script>

<script src="https://cdn.jsdelivr.net/npm/axios/dist/axios.min.js"></script>
```

这会导致浏览器报错：`axios is not defined`。

原因很简单：代码使用 `axios` 的时候，Axios 脚本还没有加载。

正确顺序应该是先引入 Axios，再使用 Axios：

```html
<script src="https://cdn.jsdelivr.net/npm/axios/dist/axios.min.js"></script>

<script>
  axios.get('https://jsonplaceholder.typicode.com/posts/1');
</script>
```

### 在 Node.js 中使用 Axios

Axios 不只可以在浏览器里用，也可以在 Node.js 中使用。官方文档说明，Axios 适用于浏览器和 Node.js；在服务器端，它使用 Node.js 原生 `http` 模块，在浏览器端使用 XMLHttpRequest。([Axios 中文网](https://axios.nodejs.cn/docs/intro "立即开始 | Axios 文档"))

先创建一个简单的 Node.js 项目：

```bash
mkdir axios-node-demo
cd axios-node-demo
npm init -y
npm install axios
```

然后创建一个 `index.js` 文件。

如果你的项目使用 ES Module，可以这样写：

```js
import axios from 'axios';

async function main() {
  try {
    const response = await axios.get('https://jsonplaceholder.typicode.com/posts/1');

    console.log(response.data);
  } catch (error) {
    console.error('请求失败：', error.message);
  }
}

main();
```

如果你的项目使用 CommonJS，可以这样写：

```js
const axios = require('axios');

async function main() {
  try {
    const response = await axios.get('https://jsonplaceholder.typicode.com/posts/1');

    console.log(response.data);
  } catch (error) {
    console.error('请求失败：', error.message);
  }
}

main();
```

这段代码在做什么：

它在 Node.js 环境中请求一个公开接口，并把返回的数据打印到终端。

关键逻辑仍然是：

```js
const response = await axios.get('https://jsonplaceholder.typicode.com/posts/1');
```

你会发现，Node.js 里的写法和浏览器项目里的写法非常相似。这正是 Axios 对初学者友好的地方之一：很多基础请求代码可以保持一致。

为什么这样写：

无论是在浏览器还是 Node.js 中，发送 HTTP 请求的目标都是类似的：给一个 URL，等待服务器返回数据。Axios 把不同环境中的底层差异封装起来，让我们使用相似的 API。

运行方式是：

```bash
node index.js
```

预期现象是：

终端会打印文章数据对象。

初学者容易犯的错误是混用模块语法。

比如，在没有配置 ES Module 的 Node.js 项目中直接写：

```js
import axios from 'axios';
```

可能会遇到模块相关报错。

这时可以先使用 CommonJS 写法：

```js
const axios = require('axios');
```

等后续熟悉 Node.js 模块系统后，再根据项目配置决定使用 `import` 还是 `require`。

### 使用 async/await 改写请求代码

Axios 请求常见有两种写法：`.then()` 写法和 `async/await` 写法。

先看 `.then()`：

```js
axios.get('https://jsonplaceholder.typicode.com/posts/1')
  .then(function (response) {
    console.log(response.data);
  })
  .catch(function (error) {
    console.error(error);
  });
```

再看 `async/await`：

```js
async function loadPost() {
  try {
    const response = await axios.get('https://jsonplaceholder.typicode.com/posts/1');

    console.log(response.data);
  } catch (error) {
    console.error(error);
  }
}

loadPost();
```

这两段代码在做什么：

它们都向同一个接口发送 GET 请求。请求成功时打印 `response.data`，请求失败时打印错误信息。

关键逻辑的区别是：

`.then()` 把成功和失败处理写成链式调用：

```js
axios.get(url)
  .then(...)
  .catch(...);
```

`async/await` 把异步请求写得更像普通同步代码：

```js
const response = await axios.get(url);
```

为什么本笔记优先使用 `async/await`：

对初学者来说，`async/await` 通常更容易阅读。你可以从上到下理解代码执行顺序：先发送请求，再拿到响应，再处理数据。

预期现象是：

两种写法在请求成功时都会输出同样的数据。

初学者容易犯的错误是以为 `async/await` 不需要错误处理：

```js
async function loadPost() {
  const response = await axios.get('https://wrong-url.example.com/posts/1');

  console.log(response.data);
}
```

如果请求失败，这段代码可能直接抛出错误。更稳妥的写法是加上 `try...catch`：

```js
async function loadPost() {
  try {
    const response = await axios.get('https://jsonplaceholder.typicode.com/posts/1');

    console.log(response.data);
  } catch (error) {
    console.error('请求失败：', error.message);
  }
}
```

不过错误处理不是本章重点。后面的第 6 章会系统讲请求失败时应该如何判断和处理。

### 初学者常见安装与导入错误

安装和第一个请求看起来简单，但初学者经常会遇到一些基础问题。

|问题|常见原因|解决思路|
|---|---|---|
|`Cannot find module 'axios'`|没有安装 Axios，或不在当前项目目录运行代码|进入项目目录后执行 `npm install axios`|
|`axios is not defined`|在 HTML 中使用了 `axios`，但没有正确引入 CDN|先写 CDN 脚本，再写业务脚本|
|`await is only valid in async functions`|在普通函数里直接使用 `await`|给函数加上 `async`|
|`response.data` 是 `undefined`|忘记 `await`，拿到的是 Promise|使用 `await axios.get(...)`|
|Node.js 中 `import` 报错|项目没有配置 ES Module|先使用 `require('axios')`|

这里最重要的是区分两种使用方式。

如果是现代前端项目，通常写：

```js
import axios from 'axios';
```

如果是普通 HTML 页面，通常写：

```html
<script src="https://cdn.jsdelivr.net/npm/axios/dist/axios.min.js"></script>
```

如果是 Node.js CommonJS 项目，通常写：

```js
const axios = require('axios');
```

不要把这些写法混在一起。

例如，在普通 HTML 文件中不能直接写：

```html
<script>
  import axios from 'axios';
</script>
```

这是因为普通 script 标签默认不支持这种模块导入方式，也无法像前端工程那样自动从 `node_modules` 中解析依赖。

更适合普通 HTML 的写法是：

```html
<script src="https://cdn.jsdelivr.net/npm/axios/dist/axios.min.js"></script>

<script>
  axios.get('https://jsonplaceholder.typicode.com/posts/1')
    .then(function (response) {
      console.log(response.data);
    });
</script>
```

到这里，我们已经完成了 Axios 入门实践的第一步：**安装 Axios，并通过 GET 请求拿到服务器返回的数据**。

下一章会在这个基础上继续展开：Axios 不只有 `get()`，还提供了 `post()`、`put()`、`patch()`、`delete()` 等常用请求方法。只有理解这些方法分别适合什么场景，后面学习请求参数、请求体和项目封装时才不会混乱。
## 第 3 章：Axios 的基本请求方式

上一章我们已经完成了第一步：安装 Axios，并用 `axios.get()` 发送了第一个请求。现在要继续向前走一步：**系统理解 Axios 中常见的请求方式**。

在真实项目中，我们不会只“获取数据”。页面通常还需要新增数据、修改数据、删除数据。不同操作会对应不同的 HTTP 请求方法。

这一章先不深入讲复杂配置，重点解决一个问题：**什么时候该用 `get`，什么时候该用 `post`，`put`、`patch`、`delete` 又分别适合什么场景。**

### Axios 请求的两种写法：配置对象与方法别名

Axios 发送请求有两类常见写法。

第一种是传入一个配置对象：

```js
import axios from 'axios';

async function loadPost() {
  const response = await axios({
    method: 'get',
    url: 'https://jsonplaceholder.typicode.com/posts/1'
  });

  console.log(response.data);
}

loadPost();
```

这段代码在做什么：

它通过 `axios({...})` 发送一个 GET 请求，请求地址是 `https://jsonplaceholder.typicode.com/posts/1`。请求成功后，服务器返回的数据会放在 `response.data` 中。

关键逻辑是：

```js
axios({
  method: 'get',
  url: 'https://jsonplaceholder.typicode.com/posts/1'
})
```

这里的 `method` 表示请求方法，`url` 表示请求地址。

为什么这样写：

配置对象写法比较完整，适合需要同时配置很多内容的场景，比如请求方法、地址、请求头、参数、超时时间等。后面的章节讲 `params`、`data`、`headers` 时，会经常看到这种写法。

运行结果或预期现象：

控制台会打印一篇文章对象，通常包含 `userId`、`id`、`title`、`body` 等字段。

初学者容易犯的错误是把 `method` 或 `url` 写错：

```js
await axios({
  methods: 'get',
  urls: 'https://jsonplaceholder.typicode.com/posts/1'
});
```

这段代码的问题是属性名写错了。Axios 识别的是 `method` 和 `url`，不是 `methods` 和 `urls`。

第二种是方法别名写法，也就是我们上一章已经见过的：

```js
import axios from 'axios';

async function loadPost() {
  const response = await axios.get('https://jsonplaceholder.typicode.com/posts/1');

  console.log(response.data);
}

loadPost();
```

这段代码在做什么：

它通过 `axios.get()` 发送 GET 请求。相比配置对象写法，代码更短，也更直观。

关键逻辑是：

```js
axios.get(url)
```

为什么这样写：

对于常见请求，Axios 提供了更方便的方法别名，例如：

```js
axios.get(url)
axios.post(url, data)
axios.put(url, data)
axios.patch(url, data)
axios.delete(url)
```

这些方法别名更适合日常开发。看到 `axios.get()`，我们就知道它是在获取数据；看到 `axios.post()`，就知道它通常是在提交数据。

运行结果或预期现象：

它和配置对象写法的结果一样，也会打印接口返回的数据。

初学者容易犯的错误是以为两种写法是两套完全不同的机制。其实它们本质上都是 Axios 发请求的方式，只是写法不同。

可以简单理解为：

|写法|特点|适合场景|
|---|---|---|
|`axios(config)`|配置完整，扩展性强|请求配置较多时|
|`axios.get(url)` 等方法别名|简洁直观|常规 GET、POST 等请求|

在入门阶段，我们会优先使用方法别名，因为它更容易理解。等后面需要配置更多内容时，再自然过渡到配置对象写法。

### `axios.get()`：获取数据

`GET` 请求通常用于“获取数据”。

比如：

- 获取文章详情
    
- 获取用户列表
    
- 查询商品信息
    
- 获取订单详情
    
- 加载页面初始化数据
    

示例代码：

```js
import axios from 'axios';

async function getPostDetail() {
  try {
    const response = await axios.get('https://jsonplaceholder.typicode.com/posts/1');

    console.log(response.data);
  } catch (error) {
    console.error('获取文章失败：', error.message);
  }
}

getPostDetail();
```

这段代码在做什么：

它向文章详情接口发送 GET 请求，请求 ID 为 `1` 的文章数据。请求成功后，把文章详情打印到控制台。

关键逻辑是：

```js
const response = await axios.get('https://jsonplaceholder.typicode.com/posts/1');
```

这里的 URL 最后的 `/1` 通常表示获取 ID 为 1 的资源。不同后端项目的接口设计可能不同，但这种写法很常见。

为什么这样写：

当我们只是想“读取数据”，而不是创建、修改或删除数据时，通常使用 GET 请求。GET 请求语义清晰，适合查询类操作。

运行结果或预期现象：

控制台会打印类似这样的对象：

```js
{
  userId: 1,
  id: 1,
  title: '...',
  body: '...'
}
```

初学者容易犯的错误是把 GET 请求当成万能请求，什么操作都用 GET。

例如，有人可能会这样写删除用户：

```js
await axios.get('/api/deleteUser?id=1');
```

这不是推荐写法。虽然某些老项目可能这样设计接口，但从语义上看，删除数据更适合使用 `DELETE` 请求。

另一个常见问题是：GET 请求经常需要携带查询参数。例如搜索文章：

```js
import axios from 'axios';

async function searchPosts() {
  const response = await axios.get('https://jsonplaceholder.typicode.com/posts', {
    params: {
      userId: 1
    }
  });

  console.log(response.data);
}

searchPosts();
```

这段代码在做什么：

它请求文章列表，并通过 `params` 携带查询条件 `userId: 1`。Axios 会把 `params` 转成 URL 查询字符串。

关键逻辑是：

```js
axios.get(url, {
  params: {
    userId: 1
  }
})
```

为什么这样写：

GET 请求的查询条件通常放在 URL 后面，例如：

```text
/posts?userId=1
```

手动拼接字符串容易出错，使用 `params` 可以让 Axios 帮我们处理参数拼接。

运行结果或预期现象：

接口会返回 `userId` 为 `1` 的文章列表。

初学者容易犯的错误是把查询参数直接当作第二个参数传进去：

```js
await axios.get('https://jsonplaceholder.typicode.com/posts', {
  userId: 1
});
```

这段代码的问题是：Axios 不会把 `userId: 1` 自动当作查询参数。对于 `axios.get()` 来说，第二个参数是配置对象，查询参数应该写在 `params` 中。

正确写法是：

```js
await axios.get('https://jsonplaceholder.typicode.com/posts', {
  params: {
    userId: 1
  }
});
```

这里先知道这个规则即可。第 4 章会专门讲 `params` 和 `data` 的区别。

### `axios.post()`：提交数据

`POST` 请求通常用于“提交数据”或“创建数据”。

比如：

- 用户登录
    
- 用户注册
    
- 新增文章
    
- 新增订单
    
- 提交表单
    
- 上传数据
    

示例代码：

```js
import axios from 'axios';

async function createPost() {
  try {
    const response = await axios.post('https://jsonplaceholder.typicode.com/posts', {
      title: '学习 Axios',
      body: '这是我用 Axios 创建的一篇文章',
      userId: 1
    });

    console.log(response.data);
  } catch (error) {
    console.error('创建文章失败：', error.message);
  }
}

createPost();
```

这段代码在做什么：

它向文章接口发送 POST 请求，并提交一个文章对象。这个对象中包含 `title`、`body` 和 `userId`。

关键逻辑是：

```js
axios.post(url, data)
```

其中：

```js
{
  title: '学习 Axios',
  body: '这是我用 Axios 创建的一篇文章',
  userId: 1
}
```

就是要提交给服务器的数据。

为什么这样写：

当我们需要把一份数据交给服务器处理时，通常使用 POST。比如登录时提交用户名和密码，注册时提交用户信息，创建文章时提交文章内容。

运行结果或预期现象：

控制台会打印服务器返回的数据。对于示例接口来说，可能会返回类似这样的对象：

```js
{
  title: '学习 Axios',
  body: '这是我用 Axios 创建的一篇文章',
  userId: 1,
  id: 101
}
```

这里的 `id` 通常表示服务器创建资源后返回的新资源编号。

初学者容易犯的错误是把 POST 数据写进 `params`：

```js
await axios.post('https://jsonplaceholder.typicode.com/posts', {
  params: {
    title: '学习 Axios',
    body: '错误示例',
    userId: 1
  }
});
```

这段代码的问题是：它提交的数据结构变成了一个包含 `params` 字段的对象。

实际发出去的数据类似：

```js
{
  params: {
    title: '学习 Axios',
    body: '错误示例',
    userId: 1
  }
}
```

如果后端期望直接收到：

```js
{
  title: '学习 Axios',
  body: '错误示例',
  userId: 1
}
```

那后端就可能解析不到正确字段。

正确写法应该是：

```js
await axios.post('https://jsonplaceholder.typicode.com/posts', {
  title: '学习 Axios',
  body: '正确示例',
  userId: 1
});
```

这里要记住一个入门级规则：

`axios.get(url, config)` 的第二个参数通常是配置对象。  
`axios.post(url, data, config)` 的第二个参数通常是请求体数据。

也就是说：

```js
axios.get('/api/users', {
  params: { page: 1 }
});

axios.post('/api/users', {
  name: 'Alice',
  age: 18
});
```

这两个第二参数的含义是不一样的。这个区别非常重要，后面会反复用到。

### `put`、`patch`、`delete` 的使用场景

除了 `get` 和 `post`，真实项目中还会遇到 `put`、`patch` 和 `delete`。

它们的语义可以先这样理解：

|方法|常见含义|例子|
|---|---|---|
|`GET`|获取数据|获取用户列表|
|`POST`|创建数据 / 提交数据|新增用户、登录|
|`PUT`|整体更新数据|替换一条用户信息|
|`PATCH`|局部更新数据|只修改用户昵称|
|`DELETE`|删除数据|删除一条文章|

先看 `PUT`。

```js
import axios from 'axios';

async function updatePost() {
  const response = await axios.put('https://jsonplaceholder.typicode.com/posts/1', {
    id: 1,
    title: '更新后的标题',
    body: '更新后的正文内容',
    userId: 1
  });

  console.log(response.data);
}

updatePost();
```

这段代码在做什么：

它向 `/posts/1` 发送 PUT 请求，表示更新 ID 为 1 的文章。提交的数据中包含完整的文章信息。

关键逻辑是：

```js
axios.put(url, data)
```

为什么这样写：

`PUT` 通常表示对某个资源进行整体更新。可以理解成：服务器上原来有一条文章记录，现在用新的完整数据替换它。

运行结果或预期现象：

服务器会返回更新后的文章对象。

初学者容易犯的错误是以为 `PUT` 和 `POST` 完全一样。它们都可以提交数据，但语义不同。`POST` 更常用于创建，`PUT` 更常用于更新已有资源。

再看 `PATCH`。

```js
import axios from 'axios';

async function updatePostTitle() {
  const response = await axios.patch('https://jsonplaceholder.typicode.com/posts/1', {
    title: '只更新标题'
  });

  console.log(response.data);
}

updatePostTitle();
```

这段代码在做什么：

它向 `/posts/1` 发送 PATCH 请求，只提交 `title` 字段，表示只更新文章标题。

关键逻辑是：

```js
axios.patch(url, partialData)
```

这里的 `partialData` 可以理解成“部分数据”。

为什么这样写：

如果只需要修改某几个字段，而不是替换整条数据，`PATCH` 的语义更贴切。

运行结果或预期现象：

服务器会返回更新后的文章数据，文章标题会变成新值。

初学者容易犯的错误是分不清 `PUT` 和 `PATCH`：

```js
await axios.put('/api/user/1', {
  nickname: '新昵称'
});
```

如果后端把 `PUT` 理解成整体更新，而你只传了一个 `nickname`，其他字段可能会被置空或丢失。当然，具体行为取决于后端实现，但从前端角度看，使用前最好确认接口文档。

最后看 `DELETE`。

```js
import axios from 'axios';

async function deletePost() {
  const response = await axios.delete('https://jsonplaceholder.typicode.com/posts/1');

  console.log(response.status);
}

deletePost();
```

这段代码在做什么：

它向 `/posts/1` 发送 DELETE 请求，表示删除 ID 为 1 的文章。

关键逻辑是：

```js
axios.delete(url)
```

为什么这样写：

删除资源时，`DELETE` 比 `GET` 或 `POST` 更符合 HTTP 方法语义。接口地址中的 `/1` 表示要删除的资源 ID。

运行结果或预期现象：

如果删除成功，服务器可能返回空对象、删除结果，或者只返回一个成功状态码。不同后端设计不同。

初学者容易犯的错误是认为 `DELETE` 一定不能带参数。实际上，删除请求有时也可能需要额外信息，比如批量删除时提交 ID 列表。但这类写法会涉及请求配置和请求体，先不用在本章展开。

本章只需要建立一个基本判断：

```text
获取数据：GET
创建数据：POST
整体更新：PUT
局部更新：PATCH
删除数据：DELETE
```

这些不是绝对规则，最终还要看后端接口文档，但它们是非常重要的基础语义。

### 使用 `async/await` 管理异步请求

前面所有示例基本都使用了 `async/await`。现在我们稍微系统地整理一下。

一个常见的 Axios 请求结构是：

```js
import axios from 'axios';

async function requestData() {
  try {
    const response = await axios.get('/api/users');

    console.log(response.data);
  } catch (error) {
    console.error('请求失败：', error.message);
  }
}

requestData();
```

这段代码在做什么：

它定义了一个异步函数 `requestData()`，在函数中发送请求。请求成功后处理数据，请求失败后捕获错误。

关键逻辑分成两部分：

```js
const response = await axios.get('/api/users');
```

这行负责等待请求完成。

```js
try {
  // 请求代码
} catch (error) {
  // 错误处理
}
```

这部分负责处理成功和失败两种情况。

为什么这样写：

网络请求可能成功，也可能失败。如果只写成功逻辑，一旦网络断开、接口地址错误、服务器异常，代码就容易出问题。虽然本章不是专门讲错误处理，但从一开始养成 `try...catch` 的习惯会更稳妥。

运行结果或预期现象：

请求成功时，执行 `try` 中的后续代码；请求失败时，进入 `catch`。

初学者容易犯的错误是这样写：

```js
let users = [];

async function loadUsers() {
  const response = await axios.get('/api/users');
  users = response.data;
}

loadUsers();

console.log(users);
```

很多初学者以为最后一行能打印到请求结果，但它很可能先打印空数组。

原因是：`loadUsers()` 是异步函数，请求还没完成时，外面的 `console.log(users)` 已经执行了。

更合理的写法是：

```js
async function loadUsers() {
  const response = await axios.get('/api/users');

  console.log(response.data);
}

loadUsers();
```

或者：

```js
async function loadUsers() {
  const response = await axios.get('/api/users');

  return response.data;
}

async function main() {
  const users = await loadUsers();

  console.log(users);
}

main();
```

这段代码在做什么：

`loadUsers()` 负责请求用户数据，并把数据作为返回值交出去。`main()` 使用 `await loadUsers()` 等待请求完成，然后再打印用户数据。

关键逻辑是：

```js
const users = await loadUsers();
```

为什么这样写：

如果一个函数内部有异步请求，而外部代码需要使用请求结果，那么外部也应该等待这个异步函数完成。

运行结果或预期现象：

控制台会在请求完成后打印用户数据，而不是提前打印空数组。

初学者容易犯的错误是忘记：**异步函数返回的仍然是 Promise**。

例如：

```js
const users = loadUsers();
console.log(users);
```

这里打印的不是用户数组，而是一个 Promise。正确做法是：

```js
const users = await loadUsers();
```

当然，`await` 也需要放在 `async` 函数中。

### 请求方法选择的常见误区

到这里，我们已经看过了 `get`、`post`、`put`、`patch`、`delete`。这一节集中整理几个初学者最容易混淆的地方。

**误区一：所有请求都用 GET**

有些初学者会觉得 GET 最简单，于是所有接口都想写成 GET：

```js
await axios.get('/api/login?username=alice&password=123456');
```

这不是推荐写法。

登录属于提交数据，而且用户名、密码这类信息不应该直接暴露在 URL 中。更合适的写法是：

```js
await axios.post('/api/login', {
  username: 'alice',
  password: '123456'
});
```

这段代码在做什么：

它通过 POST 请求把登录表单提交给服务器，而不是把用户名和密码拼接到 URL 上。

关键逻辑是：

```js
axios.post('/api/login', loginForm)
```

为什么这样写：

POST 更适合提交表单数据，尤其是登录、注册、创建订单等操作。

运行结果或预期现象：

服务器会根据用户名和密码进行校验，成功时返回登录结果，失败时返回错误信息。

初学者容易犯的错误是认为“能请求成功就行”。事实上，请求方法不仅影响代码写法，也表达了接口语义。语义清楚，项目才更容易维护。

**误区二：分不清 POST 的第二个参数和 GET 的第二个参数**

对比这两段代码：

```js
await axios.get('/api/users', {
  params: {
    page: 1,
    pageSize: 10
  }
});
```

```js
await axios.post('/api/users', {
  name: 'Alice',
  age: 18
});
```

第一段代码在做什么：

它发送 GET 请求，第二个参数是配置对象，查询参数放在 `params` 里面。

第二段代码在做什么：

它发送 POST 请求，第二个参数是请求体数据，也就是要提交给服务器的用户信息。

关键区别是：

```js
axios.get(url, config)
axios.post(url, data, config)
```

为什么这样设计：

GET 请求通常没有请求体，查询条件一般放在 URL 参数中。POST 请求通常需要提交请求体，所以第二个参数直接代表要提交的数据。

运行结果或预期现象：

GET 请求会形成类似这样的地址：

```text
/api/users?page=1&pageSize=10
```

POST 请求会把对象作为请求体发送给服务器。

初学者容易犯的错误是把两者的第二个参数含义混在一起。

**误区三：认为 PUT 和 PATCH 可以随便换**

假设有一个用户对象：

```js
{
  id: 1,
  username: 'alice',
  nickname: 'Alice',
  email: 'alice@example.com'
}
```

如果要整体更新，可以使用：

```js
await axios.put('/api/users/1', {
  username: 'alice',
  nickname: '新昵称',
  email: 'new@example.com'
});
```

如果只想修改昵称，可以使用：

```js
await axios.patch('/api/users/1', {
  nickname: '新昵称'
});
```

这两段代码在做什么：

第一段表示提交较完整的用户信息，适合整体更新。第二段只提交 `nickname`，适合局部更新。

关键逻辑是：

```js
axios.put(url, fullData)
axios.patch(url, partialData)
```

为什么这样写：

`PUT` 和 `PATCH` 的区别主要体现在语义上。`PUT` 更偏“替换”，`PATCH` 更偏“修改一部分”。虽然不同后端实现可能不完全一样，但前端代码应该尽量按照接口文档和 HTTP 语义来写。

运行结果或预期现象：

`PUT` 通常会返回整体更新后的资源；`PATCH` 通常会返回局部更新后的资源。

初学者容易犯的错误是只传一个字段却使用 `PUT`，结果导致其他字段被后端覆盖。是否真的会覆盖取决于后端实现，但这是值得警惕的问题。

**误区四：不看接口文档，凭感觉选择方法**

Axios 只是请求工具，它不能决定后端接口到底应该怎么设计。

例如，有些接口可能这样设计：

```text
POST /api/users/delete
```

虽然从语义上看删除更适合 `DELETE`，但如果后端接口文档明确要求使用 POST，前端就应该按文档来写：

```js
await axios.post('/api/users/delete', {
  id: 1
});
```

这段代码在做什么：

它按照后端接口要求，通过 POST 请求提交要删除的用户 ID。

关键逻辑是：

```js
axios.post('/api/users/delete', { id: 1 })
```

为什么这样写：

真实项目中，接口规范可能受到历史原因、网关限制、团队习惯等影响。前端开发既要理解标准语义，也要尊重实际接口文档。

运行结果或预期现象：

如果后端按这种方式设计，服务器会根据请求体中的 `id` 删除对应用户。

初学者容易犯的错误是只背规则，不看文档。正确的做法是：先理解常见语义，再结合接口文档落地。

到这里，我们已经掌握了 Axios 最基础也最常用的请求方法。

这一章可以先记住两组核心内容：

```js
axios.get(url, config)
axios.post(url, data, config)
```

以及：

```text
GET：获取数据
POST：提交或创建数据
PUT：整体更新数据
PATCH：局部更新数据
DELETE：删除数据
```

下一章会在这些请求方法的基础上继续深入：请求参数到底应该放在哪里？什么时候用 `params`，什么时候用 `data`？请求头、超时时间、`baseURL` 又分别解决什么问题？这些内容会直接决定你能不能把 Axios 用得清楚、稳定。

## 第 4 章：请求参数、请求体与请求配置

上一章我们已经掌握了 Axios 的基本请求方法：`get`、`post`、`put`、`patch`、`delete`。但只知道“用哪个方法”还不够，真实请求通常还需要携带参数、提交数据、设置请求头、控制超时时间、统一接口前缀。

这一章重点解决一个非常关键的问题：**请求相关的信息到底应该放在哪里？**

初学 Axios 时，很多错误都不是因为不会写 `axios.get()` 或 `axios.post()`，而是因为把 `params`、`data`、`headers`、`baseURL` 混在了一起。

Axios 的请求配置中，`url` 是唯一必需配置；如果没有指定 `method`，默认会使用 `GET`。常见请求配置包括 `baseURL`、`headers`、`params`、`data`、`timeout` 等。([axios-http.com](https://axios-http.com/docs/req_config?from=20423&from_column=20423&utm_source=chatgpt.com "Request Config | Axios Docs"))

### `params`：查询字符串参数

`params` 用来配置 **URL 查询参数**。

所谓查询参数，就是 URL 中 `?` 后面的部分：

```text
/api/users?page=1&pageSize=10
```

其中：

```text
page=1&pageSize=10
```

就是查询字符串参数。

在 Axios 中，不建议手动拼接这类字符串，而是使用 `params`：

```js
import axios from 'axios';

async function loadUsers() {
  try {
    const response = await axios.get('/api/users', {
      params: {
        page: 1,
        pageSize: 10,
        keyword: 'alice'
      }
    });

    console.log(response.data);
  } catch (error) {
    console.error('获取用户列表失败：', error.message);
  }
}

loadUsers();
```

这段代码在做什么：

它向 `/api/users` 发送 GET 请求，并携带三个查询条件：`page`、`pageSize` 和 `keyword`。Axios 会把 `params` 对象转换成 URL 查询字符串。Axios 官方文档也说明，`params` 会作为 URL 参数随请求发送，并且可以是普通对象或 `URLSearchParams` 对象。([axios-http.com](https://axios-http.com/docs/req_config?from=20423&from_column=20423&utm_source=chatgpt.com "Request Config | Axios Docs"))

关键逻辑是：

```js
axios.get('/api/users', {
  params: {
    page: 1,
    pageSize: 10,
    keyword: 'alice'
  }
})
```

这段代码最终大致相当于请求：

```text
/api/users?page=1&pageSize=10&keyword=alice
```

为什么这样写：

手动拼接 URL 容易出错，尤其是参数较多、参数值包含中文、空格或特殊字符时。交给 Axios 处理会更清晰，也更容易维护。

运行结果或预期现象：

后端会收到这些查询参数，并根据它们返回对应的用户列表。例如返回第 1 页、每页 10 条、用户名中包含 `alice` 的用户。

初学者容易犯的错误是这样写：

```js
await axios.get('/api/users', {
  page: 1,
  pageSize: 10
});
```

这段代码的问题是：`axios.get()` 的第二个参数是配置对象，查询参数必须放在 `params` 字段里。上面的写法不会自动生成 `/api/users?page=1&pageSize=10`。

正确写法是：

```js
await axios.get('/api/users', {
  params: {
    page: 1,
    pageSize: 10
  }
});
```

另一个常见问题是把 POST 请求中的查询参数和请求体混淆。

有些接口可能既需要 URL 查询参数，也需要请求体。例如：

```js
import axios from 'axios';

async function createUser() {
  const response = await axios.post(
    '/api/users',
    {
      name: 'Alice',
      age: 18
    },
    {
      params: {
        source: 'admin'
      }
    }
  );

  console.log(response.data);
}

createUser();
```

这段代码在做什么：

它向 `/api/users` 发送 POST 请求。第二个参数 `{ name: 'Alice', age: 18 }` 是请求体，第三个参数中的 `params` 是 URL 查询参数。

关键逻辑是：

```js
axios.post(url, data, config)
```

对应到这段代码就是：

```js
axios.post(
  '/api/users',
  { name: 'Alice', age: 18 },
  { params: { source: 'admin' } }
)
```

为什么这样写：

`POST` 的第二个参数通常是要提交的数据，第三个参数才是配置对象。查询参数属于配置，所以要写在第三个参数里。

运行结果或预期现象：

最终请求地址大致类似：

```text
/api/users?source=admin
```

同时请求体中会包含：

```js
{
  name: 'Alice',
  age: 18
}
```

初学者容易犯的错误是把 `params` 放进第二个参数：

```js
await axios.post('/api/users', {
  name: 'Alice',
  age: 18,
  params: {
    source: 'admin'
  }
});
```

这样写时，`params` 会变成请求体的一部分，而不是 URL 查询参数。后端如果期望从 URL 上读取 `source`，就可能拿不到。

### `data`：请求体数据

`data` 表示 **请求体数据**。

请求体可以理解成“真正提交给服务器的数据内容”。它常见于 `POST`、`PUT`、`PATCH` 这类请求。

例如创建用户：

```js
import axios from 'axios';

async function createUser() {
  try {
    const response = await axios.post('/api/users', {
      name: 'Alice',
      age: 18,
      email: 'alice@example.com'
    });

    console.log(response.data);
  } catch (error) {
    console.error('创建用户失败：', error.message);
  }
}

createUser();
```

这段代码在做什么：

它向 `/api/users` 发送 POST 请求，并提交一个用户对象。这个对象会作为请求体发送给服务器。

关键逻辑是：

```js
axios.post('/api/users', {
  name: 'Alice',
  age: 18,
  email: 'alice@example.com'
})
```

为什么这样写：

创建用户属于“提交数据”的场景，数据应该放在请求体中。对于 `axios.post(url, data, config)` 来说，第二个参数就是请求体数据。

运行结果或预期现象：

服务器会收到用户信息，并可能返回新创建的用户数据，例如：

```js
{
  id: 101,
  name: 'Alice',
  age: 18,
  email: 'alice@example.com'
}
```

初学者容易犯的错误是把请求体误写成 `params`：

```js
await axios.post('/api/users', null, {
  params: {
    name: 'Alice',
    age: 18
  }
});
```

这段代码会把 `name` 和 `age` 拼到 URL 后面，而不是作为请求体提交。除非后端接口明确要求这样写，否则创建用户这类操作通常不应该这样处理。

使用配置对象时，`data` 会更明显：

```js
import axios from 'axios';

async function createUser() {
  const response = await axios({
    method: 'post',
    url: '/api/users',
    data: {
      name: 'Alice',
      age: 18
    }
  });

  console.log(response.data);
}

createUser();
```

这段代码在做什么：

它使用完整配置对象发送 POST 请求。`method` 指定请求方法，`url` 指定请求地址，`data` 指定请求体数据。

关键逻辑是：

```js
axios({
  method: 'post',
  url: '/api/users',
  data: {
    name: 'Alice',
    age: 18
  }
})
```

为什么这样写：

配置对象写法能清楚展示“请求方法、请求地址、请求体”分别在哪里，适合初学者理解 Axios 的配置结构。Axios 文档中也将 `data` 作为请求配置的一部分，并说明它适用于请求体相关场景。([axios-http.com](https://axios-http.com/docs/req_config?from=20423&from_column=20423&utm_source=chatgpt.com "Request Config | Axios Docs"))

运行结果或预期现象：

它和 `axios.post('/api/users', data)` 的效果类似，服务器会收到请求体中的用户数据。

初学者容易犯的错误是以为 `data` 可以随便用于所有请求。实际项目中，GET 请求通常使用 `params`，POST、PUT、PATCH 通常使用 `data`。是否支持 GET 请求体取决于环境和服务器实现，不建议初学阶段依赖这种写法。

可以先记住这条规则：

|场景|推荐放置位置|
|---|---|
|搜索条件、分页参数、筛选参数|`params`|
|表单提交、新增数据、修改数据|`data`|
|Token、Content-Type、语言标识|`headers`|
|接口前缀、超时时间|请求配置或实例配置|

### `headers`：请求头配置

`headers` 用来配置 **请求头**。

请求头可以理解成“这次请求的附加说明”。它不一定是业务数据本身，但会告诉服务器一些重要信息。

常见请求头包括：

|请求头|常见作用|
|---|---|
|`Content-Type`|告诉服务器请求体是什么格式|
|`Authorization`|携带登录凭证，例如 Token|
|`Accept`|告诉服务器客户端希望接收什么格式|
|`Accept-Language`|告诉服务器客户端语言偏好|

Axios 请求配置中可以通过 `headers` 设置请求头；官方文档也说明，`headers` 表示随请求发送的 HTTP 头信息。([axios-http.com](https://axios-http.com/docs/req_config?from=20423&from_column=20423&utm_source=chatgpt.com "Request Config | Axios Docs"))

先看一个最常见的例子：提交 JSON 数据。

```js
import axios from 'axios';

async function createArticle() {
  const response = await axios.post(
    '/api/articles',
    {
      title: 'Axios 入门',
      content: '这是一篇文章内容'
    },
    {
      headers: {
        'Content-Type': 'application/json'
      }
    }
  );

  console.log(response.data);
}

createArticle();
```

这段代码在做什么：

它向 `/api/articles` 发送 POST 请求，并通过请求头告诉服务器：请求体是 JSON 格式。

关键逻辑是：

```js
headers: {
  'Content-Type': 'application/json'
}
```

为什么这样写：

服务器需要知道如何解析请求体。`Content-Type: application/json` 表示请求体内容是 JSON 数据。Axios 在很多 JSON 请求场景中会自动处理相关格式，但明确写出来有助于初学者理解请求头的作用。

运行结果或预期现象：

服务器会按照 JSON 格式解析请求体，读取到 `title` 和 `content` 字段。

初学者容易犯的错误是把请求头写到请求体里：

```js
await axios.post('/api/articles', {
  title: 'Axios 入门',
  content: '这是一篇文章内容',
  headers: {
    'Content-Type': 'application/json'
  }
});
```

这段代码的问题是：`headers` 被当成了请求体的一部分，而不是真正的请求头。

正确写法是把 `headers` 放到第三个参数中：

```js
await axios.post(
  '/api/articles',
  {
    title: 'Axios 入门',
    content: '这是一篇文章内容'
  },
  {
    headers: {
      'Content-Type': 'application/json'
    }
  }
);
```

再看一个携带 Token 的例子。现在只做简单认识，后面第 9 章会系统讲登录认证。

```js
import axios from 'axios';

async function loadProfile() {
  const token = 'mock-token';

  const response = await axios.get('/api/profile', {
    headers: {
      Authorization: `Bearer ${token}`
    }
  });

  console.log(response.data);
}

loadProfile();
```

这段代码在做什么：

它请求当前用户资料，并在请求头中携带 `Authorization`。服务器可以通过这个请求头判断用户身份。

关键逻辑是：

```js
headers: {
  Authorization: `Bearer ${token}`
}
```

为什么这样写：

很多接口需要登录后才能访问。前端通常会在请求头中携带身份凭证，后端验证通过后才返回用户数据。

运行结果或预期现象：

如果 Token 有效，服务器返回用户资料；如果 Token 无效，服务器可能返回 401 未认证错误。

初学者容易犯的错误是直接把 Token 拼到 URL 中：

```js
await axios.get(`/api/profile?token=${token}`);
```

这通常不是推荐做法。Token 出现在 URL 中更容易被浏览器历史、日志、代理服务器记录。真实项目中，身份凭证通常放在请求头或 Cookie 中。

### `timeout`：请求超时控制

`timeout` 用来设置请求最长等待时间，单位是毫秒。

例如：

```js
import axios from 'axios';

async function loadData() {
  try {
    const response = await axios.get('/api/slow-data', {
      timeout: 3000
    });

    console.log(response.data);
  } catch (error) {
    console.error('请求失败或超时：', error.message);
  }
}

loadData();
```

这段代码在做什么：

它向 `/api/slow-data` 发送 GET 请求，并设置最多等待 3000 毫秒，也就是 3 秒。如果 3 秒内没有完成请求，Axios 会认为请求超时。

关键逻辑是：

```js
timeout: 3000
```

为什么这样写：

网络请求不能无限等待。用户点击按钮后，如果页面一直没有反应，体验会很差。设置超时时间可以让程序在等待过久时进入错误处理逻辑。Axios 请求配置中支持 `timeout`，用于控制请求等待时间。([axios-http.com](https://axios-http.com/docs/req_config?from=20423&from_column=20423&utm_source=chatgpt.com "Request Config | Axios Docs"))

运行结果或预期现象：

如果接口在 3 秒内返回，正常打印数据；如果超过 3 秒仍未完成，请求会进入 `catch`。

初学者容易犯的错误是把单位理解错：

```js
timeout: 3
```

这不是 3 秒，而是 3 毫秒。几乎所有正常网络请求都会超时。

正确写法应该是：

```js
timeout: 3000
```

另一个常见误区是以为设置了 `timeout` 就等于“取消请求”。严格来说，超时是 Axios 根据等待时间判断请求失败；真正主动取消请求会涉及 `AbortController`，这个内容会在后面的第 10 章专门讲。

在实际项目里，常见的超时时间可能是 5 秒、10 秒、15 秒，具体要根据业务决定。比如：

- 搜索建议：可以短一些。
    
- 普通列表：可以适中。
    
- 文件上传或导出：可能需要更长。
    

### `baseURL`：统一接口地址前缀

`baseURL` 用来配置接口地址的公共前缀。

假设你的项目里有很多接口：

```text
https://api.example.com/api/users
https://api.example.com/api/articles
https://api.example.com/api/orders
```

如果每次都写完整地址，会很重复：

```js
await axios.get('https://api.example.com/api/users');
await axios.get('https://api.example.com/api/articles');
await axios.get('https://api.example.com/api/orders');
```

可以使用 `baseURL` 简化：

```js
import axios from 'axios';

const http = axios.create({
  baseURL: 'https://api.example.com/api'
});

async function loadUsers() {
  const response = await http.get('/users');

  console.log(response.data);
}

loadUsers();
```

这段代码在做什么：

它先通过 `axios.create()` 创建了一个 Axios 实例 `http`，并配置公共接口前缀 `baseURL`。之后调用 `http.get('/users')` 时，Axios 会把 `baseURL` 和 `/users` 组合成完整请求地址。Axios 官方文档说明，`baseURL` 会被添加到 `url` 前面，除非 `url` 是绝对地址。([axios-http.com](https://axios-http.com/docs/req_config?from=20423&from_column=20423&utm_source=chatgpt.com "Request Config | Axios Docs"))

关键逻辑是：

```js
const http = axios.create({
  baseURL: 'https://api.example.com/api'
});
```

以及：

```js
http.get('/users')
```

最终请求地址大致是：

```text
https://api.example.com/api/users
```

为什么这样写：

项目中的接口通常属于同一个后端服务。如果每个请求都写完整前缀，代码会重复，也不方便切换开发环境、测试环境和生产环境。`baseURL` 可以把公共部分抽出来。

运行结果或预期现象：

代码会请求完整地址 `https://api.example.com/api/users`，并打印用户列表数据。

初学者容易犯的错误是路径斜杠混乱。

例如：

```js
const http = axios.create({
  baseURL: 'https://api.example.com/api/'
});

http.get('/users');
```

这通常也能工作，但可能形成类似下面的地址：

```text
https://api.example.com/api//users
```

很多服务器能容忍双斜杠，但不建议依赖这种行为。团队中最好约定一种写法，例如：

```js
const http = axios.create({
  baseURL: 'https://api.example.com/api'
});

http.get('/users');
```

或者：

```js
const http = axios.create({
  baseURL: 'https://api.example.com/api/'
});

http.get('users');
```

两种都可以，关键是保持一致。

`baseURL` 通常会和实例封装一起使用。这里先做入门认识，第 7 章会专门讲 `axios.create()` 和统一配置。

### 初学者最容易混淆的 `params` 与 `data`

这一章最重要的内容，就是区分 `params` 和 `data`。

可以先用一句话记住：

**`params` 放在 URL 上，`data` 放在请求体里。**

对比一下：

```js
await axios.get('/api/users', {
  params: {
    page: 1,
    pageSize: 10
  }
});
```

最终更接近：

```text
/api/users?page=1&pageSize=10
```

而：

```js
await axios.post('/api/users', {
  name: 'Alice',
  age: 18
});
```

请求体更接近：

```js
{
  name: 'Alice',
  age: 18
}
```

再看一个综合示例：

```js
import axios from 'axios';

async function updateUser() {
  const response = await axios.put(
    '/api/users/1',
    {
      nickname: 'Alice Chen',
      email: 'alice.chen@example.com'
    },
    {
      params: {
        notify: true
      },
      headers: {
        Authorization: 'Bearer mock-token'
      },
      timeout: 5000
    }
  );

  console.log(response.data);
}

updateUser();
```

这段代码在做什么：

它向 `/api/users/1` 发送 PUT 请求，表示更新 ID 为 1 的用户。请求体中包含新的昵称和邮箱；URL 查询参数中包含 `notify=true`；请求头中携带身份凭证；请求超时时间设置为 5 秒。

关键逻辑是：

```js
axios.put(url, data, config)
```

在这个例子里：

```js
{
  nickname: 'Alice Chen',
  email: 'alice.chen@example.com'
}
```

是请求体数据。

而：

```js
{
  params: {
    notify: true
  },
  headers: {
    Authorization: 'Bearer mock-token'
  },
  timeout: 5000
}
```

是请求配置。

为什么这样写：

`PUT` 请求通常用于更新数据，因此要更新的字段放在请求体里。`notify=true` 更像是这次操作的额外选项，可以放在 URL 查询参数里。Token 属于身份信息，放在请求头里。超时时间属于请求控制配置。

运行结果或预期现象：

最终请求大致是：

```text
/api/users/1?notify=true
```

请求体是：

```js
{
  nickname: 'Alice Chen',
  email: 'alice.chen@example.com'
}
```

请求头中包含：

```text
Authorization: Bearer mock-token
```

如果服务器处理成功，会返回更新后的用户信息。

初学者容易犯的错误是把所有东西都塞到一个对象里：

```js
await axios.put('/api/users/1', {
  nickname: 'Alice Chen',
  email: 'alice.chen@example.com',
  params: {
    notify: true
  },
  headers: {
    Authorization: 'Bearer mock-token'
  },
  timeout: 5000
});
```

这段代码的问题是：`params`、`headers`、`timeout` 都被放进了请求体，而不是请求配置。后端收到的数据会变成一个混杂对象，Axios 也不会把这些字段当作真正的配置来处理。

正确写法是：

```js
await axios.put(
  '/api/users/1',
  {
    nickname: 'Alice Chen',
    email: 'alice.chen@example.com'
  },
  {
    params: {
      notify: true
    },
    headers: {
      Authorization: 'Bearer mock-token'
    },
    timeout: 5000
  }
);
```

最后用一张表总结本章核心规则：

|配置项|放在哪里|主要作用|常见场景|
|---|---|---|---|
|`params`|URL 查询字符串|携带查询条件|搜索、分页、筛选|
|`data`|请求体|提交业务数据|新增、修改、登录|
|`headers`|请求头|携带附加信息|Token、Content-Type|
|`timeout`|请求配置|控制最长等待时间|防止请求长时间挂起|
|`baseURL`|实例或请求配置|统一接口前缀|项目级接口管理|

到这里，我们已经从“会发请求”进一步走到了“知道请求信息应该放在哪里”。

下一章会继续看请求完成后的另一半：**Axios 返回的响应对象到底长什么样，为什么我们经常使用 `response.data`，而不是直接使用整个 `response`。**
## 第 5 章：理解 Axios 的响应结果

前面几章我们一直在写这样的代码：

```js
const response = await axios.get('/api/users');

console.log(response.data);
```

你可能已经注意到了：我们几乎每次都在使用 `response.data`，而不是直接使用 `response`。

这一章就专门解决这个问题：**Axios 请求成功后返回的到底是什么？为什么业务代码里最常用的是 `response.data`？**

在开始之前先记住一句话：

**Axios 返回的不是单纯的业务数据，而是一个包含业务数据、状态码、响应头、请求配置等信息的响应对象。**

### Axios 响应对象的整体结构

当 Axios 请求成功后，返回的是一个响应对象。这个对象通常包含以下几个常见字段：

|字段|含义|常见用途|
|---|---|---|
|`data`|服务器返回的响应体数据|最常用，业务数据通常在这里|
|`status`|HTTP 状态码|判断请求是否成功，如 200、201|
|`statusText`|HTTP 状态文本|辅助说明状态|
|`headers`|响应头|获取服务器返回的附加信息|
|`config`|本次请求的配置|调试请求参数、地址、请求头|
|`request`|底层请求对象|一般较少直接使用，多用于调试|

先看一个完整示例：

```js
import axios from 'axios';

async function loadPost() {
  try {
    const response = await axios.get('https://jsonplaceholder.typicode.com/posts/1');

    console.log('完整响应对象：', response);
    console.log('响应数据：', response.data);
    console.log('状态码：', response.status);
    console.log('响应头：', response.headers);
    console.log('请求配置：', response.config);
  } catch (error) {
    console.error('请求失败：', error.message);
  }
}

loadPost();
```

这段代码在做什么：

它向一个文章详情接口发送 GET 请求。请求成功后，不只打印 `response.data`，还打印了完整响应对象、状态码、响应头和请求配置。

关键逻辑是：

```js
const response = await axios.get('https://jsonplaceholder.typicode.com/posts/1');
```

这行代码拿到的 `response` 不是文章本身，而是 Axios 包装后的响应对象。

为什么这样写：

初学者如果只看 `response.data`，可能会误以为 Axios 返回的就是业务数据。实际项目中，除了业务数据，有时还需要查看状态码、响应头和请求配置。先观察完整对象，有助于建立正确认知。

运行结果或预期现象：

控制台中会看到一个对象，大致结构类似：

```js
{
  data: {
    userId: 1,
    id: 1,
    title: '...',
    body: '...'
  },
  status: 200,
  statusText: 'OK',
  headers: {},
  config: {},
  request: {}
}
```

具体字段内容会根据运行环境、接口和 Axios 版本有所差异，但整体结构基本类似。

初学者容易犯的错误是这样写：

```js
const response = await axios.get('https://jsonplaceholder.typicode.com/posts/1');

console.log(response.title);
```

这通常拿不到文章标题。因为 `title` 不在 `response` 第一层，而是在 `response.data` 里面。

正确写法是：

```js
console.log(response.data.title);
```

也就是说，Axios 响应对象和业务数据之间通常隔着一层 `data`。

### `response.data`：为什么最常用的是它

在绝大多数业务代码中，我们最关心的是服务器返回的真正数据。

比如用户列表页面关心的是用户数组：

```js
[
  { id: 1, name: 'Alice' },
  { id: 2, name: 'Bob' }
]
```

文章详情页面关心的是文章对象：

```js
{
  id: 1,
  title: 'Axios 入门',
  content: '...'
}
```

登录页面关心的是登录结果：

```js
{
  token: '...',
  userInfo: {
    id: 1,
    username: 'alice'
  }
}
```

这些业务数据通常都在 `response.data` 中。

看一个用户列表示例：

```js
import axios from 'axios';

async function loadUsers() {
  try {
    const response = await axios.get('/api/users');

    const users = response.data;

    console.log('用户列表：', users);
  } catch (error) {
    console.error('加载用户失败：', error.message);
  }
}

loadUsers();
```

这段代码在做什么：

它请求 `/api/users` 接口，并把 `response.data` 保存到 `users` 变量中。后续页面渲染、列表循环、表格展示通常都会基于这个 `users` 变量完成。

关键逻辑是：

```js
const users = response.data;
```

这行代码表示：从 Axios 响应对象中取出真正的业务数据。

为什么这样写：

Axios 响应对象中包含很多信息，但页面展示通常只需要服务器返回的数据本身。把 `response.data` 赋值给语义更明确的变量，比如 `users`、`post`、`profile`，代码会更容易读。

运行结果或预期现象：

如果接口返回的是用户数组，控制台会打印用户列表。后续在 Vue、React 或普通 DOM 代码中，都可以用这个数组渲染页面。

初学者容易犯的错误是把整个 `response` 当成用户列表：

```js
const users = response;

users.forEach(user => {
  console.log(user.name);
});
```

这段代码很可能会报错，因为 `response` 是对象，不是数组。真正的数组通常在 `response.data` 中。

正确写法是：

```js
const users = response.data;

users.forEach(user => {
  console.log(user.name);
});
```

当然，实际项目中后端返回的数据不一定直接就是数组。很多接口会再包一层业务结构，这一点后面会单独讲。

### `status`、`headers`、`config` 分别有什么用

虽然 `response.data` 最常用，但其他字段并不是没用。它们在调试、判断状态、处理特殊响应时很重要。

先看 `status`。

`status` 是 HTTP 状态码。常见状态码包括：

|状态码|常见含义|
|---|---|
|200|请求成功|
|201|创建成功|
|204|请求成功，但没有响应体|
|400|请求参数错误|
|401|未登录或登录过期|
|403|没有权限|
|404|资源不存在|
|500|服务器内部错误|

示例：

```js
import axios from 'axios';

async function createPost() {
  try {
    const response = await axios.post('https://jsonplaceholder.typicode.com/posts', {
      title: 'Axios 响应对象',
      body: '学习 response 的结构',
      userId: 1
    });

    if (response.status === 201) {
      console.log('创建成功：', response.data);
    } else {
      console.log('请求完成，但状态码不是 201：', response.status);
    }
  } catch (error) {
    console.error('创建文章失败：', error.message);
  }
}

createPost();
```

这段代码在做什么：

它发送 POST 请求创建文章，并通过 `response.status` 判断服务器是否返回了 `201`。

关键逻辑是：

```js
if (response.status === 201) {
  console.log('创建成功：', response.data);
}
```

为什么这样写：

有些接口会用不同的 HTTP 状态码表达不同结果。比如创建资源成功时，服务器可能返回 `201 Created`。这时除了看业务数据，也可以结合状态码判断请求结果。

运行结果或预期现象：

如果接口返回 `201`，控制台会打印“创建成功”和服务器返回的数据。

初学者容易犯的错误是认为所有成功请求都一定是 `200`。

实际上，`200` 很常见，但不是唯一的成功状态码。比如：

```text
200：普通请求成功
201：资源创建成功
204：请求成功，但没有返回内容
```

再看 `headers`。

`headers` 是响应头，表示服务器随响应一起返回的附加信息。

例如：

```js
import axios from 'axios';

async function loadData() {
  const response = await axios.get('/api/users');

  console.log('响应头：', response.headers);
}

loadData();
```

这段代码在做什么：

它请求用户接口，并打印服务器返回的响应头。

关键逻辑是：

```js
console.log(response.headers);
```

为什么这样写：

有些信息不会放在响应体 `data` 中，而是放在响应头里。比如文件下载时的文件名、分页信息、缓存信息、内容类型等，都可能通过响应头传递。

运行结果或预期现象：

控制台会打印一个响应头对象。具体内容取决于服务器返回了哪些头信息。

初学者容易犯的错误是以为所有后端返回信息都一定在 `data` 里。实际项目中，某些接口会把额外信息放在响应头中，尤其是文件下载、分页和缓存相关场景。

再看 `config`。

`config` 是本次请求使用的配置。

```js
import axios from 'axios';

async function loadUsers() {
  const response = await axios.get('/api/users', {
    params: {
      page: 1,
      pageSize: 10
    },
    timeout: 5000
  });

  console.log('请求配置：', response.config);
}

loadUsers();
```

这段代码在做什么：

它发送一个带查询参数和超时时间的 GET 请求，并打印本次请求的配置。

关键逻辑是：

```js
console.log(response.config);
```

为什么这样写：

当接口结果不符合预期时，`config` 可以帮助我们检查请求地址、请求方法、参数、请求头等是否正确。它在调试时很有价值。

运行结果或预期现象：

控制台会看到本次请求的配置信息，例如 `url`、`method`、`params`、`timeout` 等。

初学者容易犯的错误是接口出问题时只看后端返回，不检查自己到底发了什么请求。实际排查时，经常需要同时看：

```text
请求地址对不对
请求方法对不对
params 有没有传
data 有没有传
headers 有没有带
timeout 是否过短
```

`config` 就能帮助我们回看这次请求是怎么发出去的。

### 为什么不要直接把整个 `response` 当业务数据用

在真实项目中，很多初学者会写出这样的代码：

```js
async function loadUsers() {
  const users = await axios.get('/api/users');

  console.log(users);
}
```

从变量名看，`users` 好像是用户列表。但实际上，它是 Axios 的完整响应对象。

这会带来两个问题。

第一，变量名误导自己和队友。

```js
const users = await axios.get('/api/users');
```

别人看到 `users`，会以为它是用户数组。但它其实是：

```js
{
  data: [...],
  status: 200,
  headers: {},
  config: {},
  request: {}
}
```

第二，后续使用容易出错。

比如：

```js
users.map(user => user.name);
```

这段代码可能会报错，因为 `users` 不是数组。

更推荐的写法是：

```js
async function loadUsers() {
  const response = await axios.get('/api/users');

  const users = response.data;

  console.log(users);
}
```

这段代码在做什么：

它先用 `response` 接收 Axios 的完整响应对象，再用 `users` 接收真正的业务数据。

关键逻辑是：

```js
const response = await axios.get('/api/users');
const users = response.data;
```

为什么这样写：

`response` 和 `users` 分别代表不同层次的数据。`response` 是 Axios 响应对象，`users` 是业务数据。变量名清晰，代码也更不容易出错。

运行结果或预期现象：

`users` 会保存接口返回的用户数据。后续如果它是数组，就可以正常使用 `map`、`forEach` 等数组方法。

初学者容易犯的错误是为了省一行代码，直接这样写：

```js
const users = await axios.get('/api/users');
```

更好的简写方式是使用解构：

```js
const { data: users } = await axios.get('/api/users');
```

这段代码在做什么：

它从 Axios 响应对象中直接取出 `data`，并把它重命名为 `users`。

关键逻辑是：

```js
const { data: users } = response;
```

为什么这样写：

当你明确只需要 `data` 时，解构写法可以减少中间变量，同时保持变量语义清楚。

运行结果或预期现象：

`users` 会直接等于 `response.data`。

初学者容易犯的错误是写成：

```js
const { users } = await axios.get('/api/users');
```

这通常拿不到结果，因为 Axios 响应对象第一层没有 `users` 字段。除非接口真的返回了并且经过了特殊处理，否则业务数据通常在 `data` 里。

### 前后端接口返回结构的常见约定

到目前为止，我们一直说 `response.data` 是业务数据。但真实项目中，`response.data` 里面可能还会再包一层。

例如，有些后端接口会直接返回数组：

```js
[
  { id: 1, name: 'Alice' },
  { id: 2, name: 'Bob' }
]
```

这种情况下：

```js
const response = await axios.get('/api/users');

const users = response.data;
```

`users` 就是数组。

但很多企业项目会使用统一响应结构，例如：

```js
{
  code: 0,
  message: 'success',
  data: [
    { id: 1, name: 'Alice' },
    { id: 2, name: 'Bob' }
  ]
}
```

这种情况下，Axios 的 `response.data` 是整个业务响应对象，而真正的用户列表在：

```js
response.data.data
```

看一个示例：

```js
import axios from 'axios';

async function loadUsers() {
  const response = await axios.get('/api/users');

  const result = response.data;

  if (result.code === 0) {
    const users = result.data;

    console.log('用户列表：', users);
  } else {
    console.log('业务失败：', result.message);
  }
}

loadUsers();
```

这段代码在做什么：

它先请求用户接口，然后把 `response.data` 保存为 `result`。如果 `result.code` 等于 `0`，说明业务处理成功，再从 `result.data` 中取出真正的用户列表。

关键逻辑是：

```js
const result = response.data;

if (result.code === 0) {
  const users = result.data;
}
```

为什么这样写：

很多后端会用统一结构包装业务结果。HTTP 状态码表示“请求层面是否成功”，而 `code` 表示“业务层面是否成功”。两者不是同一个概念。

运行结果或预期现象：

如果接口返回：

```js
{
  code: 0,
  message: 'success',
  data: [
    { id: 1, name: 'Alice' }
  ]
}
```

那么控制台会打印：

```js
用户列表：[
  { id: 1, name: 'Alice' }
]
```

如果接口返回：

```js
{
  code: 10001,
  message: '用户未登录',
  data: null
}
```

则会打印：

```text
业务失败：用户未登录
```

初学者容易犯的错误是看到 `response.data` 就以为已经拿到了最终数据：

```js
const users = response.data;

users.forEach(user => {
  console.log(user.name);
});
```

如果后端返回的是统一结构，那么 `response.data` 是对象，不是数组。真正的数组在 `response.data.data` 中。

正确写法是：

```js
const result = response.data;

if (result.code === 0) {
  const users = result.data;

  users.forEach(user => {
    console.log(user.name);
  });
}
```

为了避免混乱，可以给变量起更清楚的名字：

```js
const response = await axios.get('/api/users');
const result = response.data;
const users = result.data;
```

这里三个变量分别表示：

|变量|表示什么|
|---|---|
|`response`|Axios 的完整响应对象|
|`result`|后端返回的业务响应对象|
|`users`|真正用于页面展示的用户列表|

这种命名方式比直接写 `data.data` 更容易理解。

当然，真实项目中经常会通过响应拦截器统一处理这一层结构。例如把：

```js
response.data.data
```

统一转换成业务代码直接拿到的数据。但拦截器属于后面第 8 章的内容，现在不提前展开。

### HTTP 成功和业务成功不是一回事

这一节非常重要，因为它关系到后面第 6 章的错误处理。

很多初学者会以为：只要进入 `try`，就说明一切成功。

但实际情况不是这样。

看这个例子：

```js
import axios from 'axios';

async function login() {
  try {
    const response = await axios.post('/api/login', {
      username: 'alice',
      password: 'wrong-password'
    });

    console.log('响应数据：', response.data);
  } catch (error) {
    console.error('请求失败：', error.message);
  }
}

login();
```

假设后端返回：

```js
{
  code: 10002,
  message: '用户名或密码错误',
  data: null
}
```

并且 HTTP 状态码仍然是 `200`。

这段代码在做什么：

它向登录接口发送请求。虽然密码错误，但服务器正常处理了这次请求，并返回了业务失败结果。

关键逻辑是：

```js
const response = await axios.post('/api/login', loginForm);
```

这行代码只代表 HTTP 请求完成了，不一定代表登录成功。

为什么这样写：

很多后端会用 HTTP 状态码 `200` 表示“请求已正常到达服务器并得到处理”，再用业务字段 `code` 表示“业务是否成功”。所以，HTTP 成功和业务成功需要分开理解。

运行结果或预期现象：

这段代码可能不会进入 `catch`，而是在 `try` 中打印：

```js
{
  code: 10002,
  message: '用户名或密码错误',
  data: null
}
```

初学者容易犯的错误是这样判断：

```js
const response = await axios.post('/api/login', loginForm);

console.log('登录成功');
```

这太草率了。请求成功返回，并不代表登录成功。

更合理的写法是：

```js
const response = await axios.post('/api/login', {
  username: 'alice',
  password: 'wrong-password'
});

const result = response.data;

if (result.code === 0) {
  console.log('登录成功：', result.data);
} else {
  console.log('登录失败：', result.message);
}
```

这段代码在做什么：

它先发送登录请求，再根据业务字段 `code` 判断登录是否成功。

关键逻辑是：

```js
if (result.code === 0) {
  // 业务成功
} else {
  // 业务失败
}
```

为什么这样写：

`try...catch` 更适合捕获请求层面的失败，比如网络错误、超时、HTTP 错误等。业务失败通常需要根据后端返回的业务字段来判断。

运行结果或预期现象：

如果 `code` 是 `0`，打印登录成功；如果 `code` 不是 `0`，打印登录失败和后端返回的提示信息。

初学者容易犯的错误是把所有失败都交给 `catch`：

```js
try {
  const response = await axios.post('/api/login', loginForm);

  console.log('登录成功');
} catch (error) {
  console.log('登录失败');
}
```

如果后端用 `200 + code` 表达业务失败，这段代码就会误判。

这一点可以先记住：

```text
HTTP 状态码：说明请求这一层是否正常
业务 code：说明具体业务是否成功
```

这也是下一章“错误处理”的基础。

### 本章小结

这一章我们从“Axios 请求成功后返回什么”出发，理解了响应对象的结构。

现在你应该能分清楚这几层数据：

```text
response
└── data
    └── 业务数据或业务响应对象
```

在简单接口中：

```js
const users = response.data;
```

就能拿到业务数据。

在统一响应结构中：

```js
const result = response.data;
const users = result.data;
```

才是真正的业务数据。

这一章最重要的结论有四个：

|结论|说明|
|---|---|
|Axios 返回的是完整响应对象|不只是业务数据|
|`response.data` 最常用|服务器响应体通常在这里|
|`response.status` 可用于判断 HTTP 状态|但不能完全代表业务成功|
|HTTP 成功不等于业务成功|业务是否成功通常要看后端返回的 `code`|

到这里，我们已经能比较清楚地处理“请求成功”的情况了。

下一章会进入另一半：**请求失败时怎么办**。我们会系统区分网络错误、HTTP 状态码错误、业务错误，并学习 `error.response`、`error.request`、`error.message` 分别代表什么。
## 第 6 章：错误处理：请求失败时应该怎么办

上一章我们重点理解了 Axios 请求成功后的响应对象，知道了 `response.data`、`response.status`、`response.headers` 分别代表什么。

但真实项目中，请求并不总是成功。网络可能断开，接口地址可能写错，服务器可能返回 500，用户可能没有权限，登录状态也可能过期。

这一章要解决的问题是：**当 Axios 请求失败时，应该怎样判断错误类型，并给出合适的处理方式。**

先记住一个核心思路：

**错误处理不是简单地写一个 `catch`，而是要判断错误发生在哪一层。**

### Axios 中的 `try...catch`

在使用 `async/await` 时，最常见的错误处理方式是 `try...catch`。

```js
import axios from 'axios';

async function loadUser() {
  try {
    const response = await axios.get('/api/users/1');

    console.log('用户数据：', response.data);
  } catch (error) {
    console.error('请求失败：', error.message);
  }
}

loadUser();
```

这段代码在做什么：

它向 `/api/users/1` 发送 GET 请求。如果请求成功，就打印用户数据；如果请求失败，就进入 `catch`，打印错误信息。

关键逻辑是：

```js
try {
  const response = await axios.get('/api/users/1');
} catch (error) {
  console.error(error.message);
}
```

为什么这样写：

`await axios.get(...)` 可能成功返回响应，也可能因为某些原因抛出错误。`try...catch` 可以捕获这个错误，避免程序直接中断。

运行结果或预期现象：

如果请求成功，会打印：

```text
用户数据：...
```

如果请求失败，会打印类似：

```text
请求失败：Request failed with status code 404
```

或者：

```text
请求失败：Network Error
```

具体错误信息取决于失败原因。

初学者容易犯的错误是只写成功逻辑：

```js
async function loadUser() {
  const response = await axios.get('/api/users/1');

  console.log(response.data);
}
```

这段代码在接口正常时没问题，但一旦请求失败，错误可能会直接冒泡，页面逻辑也可能中断。

更稳妥的写法是：

```js
async function loadUser() {
  try {
    const response = await axios.get('/api/users/1');

    console.log(response.data);
  } catch (error) {
    console.error('加载用户失败：', error.message);
  }
}
```

对于初学阶段来说，可以先养成一个习惯：**只要发送真实请求，就考虑失败情况。**

### HTTP 状态码错误与网络错误

请求失败不只有一种原因。

Axios 官方错误处理文档中区分了几种情况：如果 `error.response` 存在，表示请求已经发出，并且服务器返回了响应，但状态码超出了默认成功范围；如果 `error.request` 存在，表示请求已经发出，但没有收到响应；如果两者都没有，则通常是请求设置阶段发生了错误。Axios 还支持通过 `validateStatus` 自定义哪些 HTTP 状态码会被当作错误。([axios-http.com](https://axios-http.com/docs/handling_errors?utm_source=chatgpt.com))

我们可以先把错误分成三大类：

|错误类型|大致含义|常见例子|
|---|---|---|
|HTTP 状态码错误|服务器有响应，但状态码表示失败|404、500、401、403|
|网络错误或无响应|请求发出去了，但没有收到服务器响应|断网、跨域失败、服务器无响应|
|请求配置错误|请求还没正常发出，配置本身就有问题|URL 格式错误、代码写错|

先看 HTTP 状态码错误。

```js
import axios from 'axios';

async function loadNotFoundUser() {
  try {
    const response = await axios.get('https://jsonplaceholder.typicode.com/users/999999');

    console.log(response.data);
  } catch (error) {
    if (error.response) {
      console.log('服务器返回了错误状态码：', error.response.status);
      console.log('服务器返回的数据：', error.response.data);
    } else {
      console.log('不是 HTTP 状态码错误：', error.message);
    }
  }
}

loadNotFoundUser();
```

这段代码在做什么：

它请求一个可能不存在的资源。如果服务器返回错误状态码，代码会进入 `catch`，并通过 `error.response.status` 查看具体状态码。

关键逻辑是：

```js
if (error.response) {
  console.log(error.response.status);
  console.log(error.response.data);
}
```

为什么这样写：

当服务器返回了响应，但状态码不在 Axios 默认认为成功的范围内时，Axios 会把它当作错误抛出。此时错误对象中会有 `error.response`，里面包含服务器返回的数据、状态码和响应头。Axios 官方文档也展示了通过 `error.response.data`、`error.response.status`、`error.response.headers` 获取错误响应信息的方式。([axios-http.com](https://axios-http.com/docs/handling_errors?utm_source=chatgpt.com))

运行结果或预期现象：

如果服务器返回 404，可能会打印：

```text
服务器返回了错误状态码：404
服务器返回的数据：...
```

初学者容易犯的错误是只看 `error.message`：

```js
catch (error) {
  console.log(error.message);
}
```

这样能看到大概错误，但丢失了很多有价值的信息，比如服务器返回的错误说明、状态码、响应头等。

再看网络错误或无响应。

```js
import axios from 'axios';

async function loadFromWrongServer() {
  try {
    const response = await axios.get('https://not-exist-example.invalid/users');

    console.log(response.data);
  } catch (error) {
    if (error.request) {
      console.log('请求已经发出，但没有收到响应');
      console.log(error.message);
    } else {
      console.log('请求还没正常发出：', error.message);
    }
  }
}

loadFromWrongServer();
```

这段代码在做什么：

它请求一个无效或不可访问的地址。如果请求发出但没有收到服务器响应，代码会进入 `error.request` 分支。

关键逻辑是：

```js
if (error.request) {
  console.log('请求已经发出，但没有收到响应');
}
```

为什么这样写：

网络错误时，服务器可能根本没有正常返回响应，所以没有 `error.response`。此时更应该检查 `error.request`。官方文档说明，在浏览器中 `error.request` 是 `XMLHttpRequest` 实例，在 Node.js 中是 `http.ClientRequest` 实例。([axios-http.com](https://axios-http.com/docs/handling_errors?utm_source=chatgpt.com))

运行结果或预期现象：

可能会打印：

```text
请求已经发出，但没有收到响应
Network Error
```

初学者容易犯的错误是认为所有失败都有 `error.response`：

```js
catch (error) {
  console.log(error.response.status);
}
```

如果是网络错误，`error.response` 可能是 `undefined`，这段代码会引发新的错误。

更安全的写法是：

```js
catch (error) {
  if (error.response) {
    console.log(error.response.status);
  } else if (error.request) {
    console.log('没有收到响应');
  } else {
    console.log(error.message);
  }
}
```

### `error.response`、`error.request`、`error.message` 的区别

这一节是 Axios 错误处理的核心。

可以先用一个简单比喻理解：

```text
error.response：服务器回你了，但说“失败”
error.request：你发出去了，但没人回你
error.message：错误的文字说明
```

更准确地说：

|字段|代表什么|常见场景|
|---|---|---|
|`error.response`|服务器返回了响应，但状态码被 Axios 认为是失败|404、500、401|
|`error.request`|请求已发出，但没有收到响应|断网、服务器不可达、跨域失败|
|`error.message`|错误说明文本|适合展示或日志记录|
|`error.config`|本次请求配置|排查请求地址、方法、参数|
|`error.toJSON()`|输出更完整的错误信息对象|调试和日志记录|

Axios 官方文档也提到，可以使用 `toJSON()` 获取包含更多 HTTP 错误相关信息的对象。([axios-http.com](https://axios-http.com/docs/handling_errors?utm_source=chatgpt.com))

下面写一个更完整的错误判断函数：

```js
import axios from 'axios';

async function loadData() {
  try {
    const response = await axios.get('/api/users/1');

    console.log(response.data);
  } catch (error) {
    handleAxiosError(error);
  }
}

function handleAxiosError(error) {
  if (error.response) {
    console.log('服务器返回了错误响应');
    console.log('状态码：', error.response.status);
    console.log('响应数据：', error.response.data);
    console.log('响应头：', error.response.headers);
  } else if (error.request) {
    console.log('请求已发送，但没有收到响应');
    console.log('错误信息：', error.message);
  } else {
    console.log('请求配置或代码执行阶段出错');
    console.log('错误信息：', error.message);
  }

  console.log('本次请求配置：', error.config);
}

loadData();
```

这段代码在做什么：

它发送请求，如果请求失败，就调用 `handleAxiosError()` 统一分析错误。错误分析函数会根据 `error.response`、`error.request` 和 `error.message` 判断问题发生在哪一层。

关键逻辑是：

```js
if (error.response) {
  // 服务器有响应，但状态码表示失败
} else if (error.request) {
  // 请求发出去了，但没有收到响应
} else {
  // 请求配置或代码阶段出错
}
```

为什么这样写：

不同错误需要不同处理方式。

如果是 401，可能要跳转登录页。  
如果是 404，可能提示资源不存在。  
如果是 500，可能提示服务器异常。  
如果是网络错误，可能提示用户检查网络。  
如果是配置错误，应该优先检查代码和请求地址。

运行结果或预期现象：

根据失败原因不同，控制台会打印不同分支的信息。

初学者容易犯的错误是只写一个笼统提示：

```js
catch (error) {
  alert('请求失败');
}
```

这对用户可能勉强够用，但对开发调试不够。你不知道失败原因是接口不存在、服务器报错、没登录、没权限，还是本地断网。

更好的方式是：**给用户友好的提示，同时给开发者保留足够的调试信息。**

例如：

```js
catch (error) {
  if (error.response) {
    console.error('HTTP 状态码：', error.response.status);
    console.error('错误响应：', error.response.data);
    alert('服务器返回错误，请稍后重试');
  } else if (error.request) {
    console.error('无响应：', error.request);
    alert('网络异常，请检查网络连接');
  } else {
    console.error('请求配置错误：', error.message);
    alert('请求配置异常，请联系开发人员');
  }
}
```

这段代码在做什么：

它既给用户显示相对友好的提示，也在控制台打印更详细的错误信息。

关键逻辑是：

```js
用户提示不要太技术化
开发日志要尽量具体
```

为什么这样写：

用户不需要看到一堆技术细节，比如 `XMLHttpRequest`、`status code 500`。但开发者排查问题时需要这些细节。

运行结果或预期现象：

用户看到的是“网络异常”或“服务器返回错误”，开发者在控制台能看到具体状态码和错误数据。

初学者容易犯的错误是把后端原始错误直接展示给用户，尤其是包含技术栈、SQL、服务器异常堆栈的信息。这不仅体验不好，也可能带来安全风险。

### 业务错误不一定等于 HTTP 错误

上一章我们已经提到过：**HTTP 成功不等于业务成功。**

这一章需要进一步把它放到错误处理中理解。

假设登录接口返回：

```js
{
  code: 10002,
  message: '用户名或密码错误',
  data: null
}
```

并且 HTTP 状态码是 200。

从 Axios 的角度看，请求是成功的，因为 HTTP 状态码是 200。代码不会进入 `catch`。

```js
import axios from 'axios';

async function login() {
  try {
    const response = await axios.post('/api/login', {
      username: 'alice',
      password: 'wrong-password'
    });

    const result = response.data;

    if (result.code === 0) {
      console.log('登录成功：', result.data);
    } else {
      console.log('登录失败：', result.message);
    }
  } catch (error) {
    console.error('请求异常：', error.message);
  }
}

login();
```

这段代码在做什么：

它发送登录请求。请求层面成功后，再检查业务字段 `code`。如果 `code === 0`，认为登录成功；否则认为业务失败。

关键逻辑是：

```js
if (result.code === 0) {
  // 业务成功
} else {
  // 业务失败
}
```

为什么这样写：

Axios 的 `catch` 主要处理请求层面的异常，比如 HTTP 状态码错误、网络错误、超时等。而业务错误通常需要根据后端响应体中的字段判断。

运行结果或预期现象：

如果用户名或密码错误，但 HTTP 状态码是 200，那么代码会打印：

```text
登录失败：用户名或密码错误
```

而不是进入 `catch`。

初学者容易犯的错误是以为登录失败一定会进入 `catch`：

```js
try {
  await axios.post('/api/login', loginForm);

  console.log('登录成功');
} catch (error) {
  console.log('登录失败');
}
```

这段代码只适合处理“请求异常”，不适合完整判断“登录是否成功”。

更合理的思路是：

```text
请求异常：catch 处理
业务失败：根据 response.data.code 处理
```

再看另一个常见场景：表单校验失败。

后端可能返回：

```js
{
  code: 40001,
  message: '表单校验失败',
  data: {
    username: '用户名不能为空',
    email: '邮箱格式不正确'
  }
}
```

前端可以这样处理：

```js
async function submitForm(form) {
  try {
    const response = await axios.post('/api/register', form);

    const result = response.data;

    if (result.code === 0) {
      console.log('注册成功');
    } else if (result.code === 40001) {
      console.log('表单错误：', result.data);
    } else {
      console.log('业务失败：', result.message);
    }
  } catch (error) {
    console.error('请求异常：', error.message);
  }
}
```

这段代码在做什么：

它把“业务失败”细分成表单校验失败和其他业务失败。请求异常仍然交给 `catch`。

关键逻辑是：

```js
if (result.code === 40001) {
  console.log('表单错误：', result.data);
}
```

为什么这样写：

不同业务失败可能需要不同 UI 处理。表单校验失败适合把错误显示在输入框旁边；登录过期适合跳转登录页；普通业务失败可以弹出提示。

运行结果或预期现象：

如果后端返回字段级错误，前端可以拿到每个字段对应的提示。

初学者容易犯的错误是把所有业务失败都当作一个普通弹窗提示，导致用户不知道具体哪个字段错了。

### 使用 `validateStatus` 改变成功/失败判断规则

默认情况下，Axios 会把超出一定范围的 HTTP 状态码当作错误抛出。一般来说，2xx 状态码会被认为是成功，非 2xx 状态码通常会进入 `catch`。Axios 文档中也说明，可以通过 `validateStatus` 自定义哪些 HTTP 状态码会导致 Promise 被 resolve 或 reject。([axios-http.com](https://axios-http.com/docs/handling_errors?utm_source=chatgpt.com))

有时，我们希望自己处理某些状态码，而不是让它直接进入 `catch`。

例如：把 400、404 这类状态也作为正常响应处理，但 500 以上才进入 `catch`。

```js
import axios from 'axios';

async function loadUser() {
  try {
    const response = await axios.get('/api/users/999', {
      validateStatus: function (status) {
        return status < 500;
      }
    });

    if (response.status === 404) {
      console.log('用户不存在');
      return;
    }

    console.log('用户数据：', response.data);
  } catch (error) {
    console.error('服务器异常或网络异常：', error.message);
  }
}

loadUser();
```

这段代码在做什么：

它请求一个用户详情，并通过 `validateStatus` 告诉 Axios：只要状态码小于 500，都不要进入 `catch`。因此，如果服务器返回 404，这段代码仍然会进入 `try`，然后由我们自己判断 `response.status === 404`。

关键逻辑是：

```js
validateStatus: function (status) {
  return status < 500;
}
```

为什么这样写：

有些业务希望把 404 当作一种可预期结果。例如查询某个资源时，资源不存在并不一定代表程序异常，而可能只是需要展示“未找到”。

运行结果或预期现象：

如果接口返回 404，代码可能打印：

```text
用户不存在
```

如果接口返回 500，代码会进入 `catch`，打印服务器异常。

初学者容易犯的错误是随意修改 `validateStatus`：

```js
validateStatus: function () {
  return true;
}
```

这样写会让所有 HTTP 状态码都进入成功分支，包括 500、401、403 等。除非你非常清楚自己在做什么，否则不建议这样写。

更稳妥的原则是：

```text
默认规则已经适合大多数场景
只有明确需要自己处理某些 HTTP 状态码时，再使用 validateStatus
```

另一个错误是把 `validateStatus` 当作业务成功判断：

```js
validateStatus: function (status) {
  return status === 200;
}
```

这只能判断 HTTP 状态码，不能判断后端返回的业务 `code`。如果后端返回 `200 + { code: 10002 }`，Axios 仍然会认为请求成功。

也就是说：

```text
validateStatus：控制 HTTP 层面是否进入 catch
业务 code：控制业务层面是否成功
```

这两个层次不要混淆。

### 初学者常见错误处理误区

最后集中整理几个常见误区。

**误区一：只写 `console.log(error)`，不分类处理**

```js
catch (error) {
  console.log(error);
}
```

这对调试有时有用，但对真实项目不够。

更好的方式是：

```js
catch (error) {
  if (error.response) {
    console.error('状态码：', error.response.status);
    console.error('错误数据：', error.response.data);
  } else if (error.request) {
    console.error('请求无响应：', error.message);
  } else {
    console.error('请求配置错误：', error.message);
  }
}
```

这段代码在做什么：

它根据错误对象的不同字段判断错误类型，而不是把所有错误混成一类。

关键逻辑是：

```js
error.response / error.request / error.message
```

为什么这样写：

不同错误类型的解决方向不同。404 要检查接口地址或资源 ID；401 要处理登录状态；500 要看服务器；网络错误要检查网络或跨域。

运行结果或预期现象：

控制台能打印更有针对性的信息，排查问题更快。

初学者容易犯的错误是看到“请求失败”就不知道下一步该查哪里。

**误区二：认为 `catch` 一定代表服务器报错**

```js
catch (error) {
  console.log('服务器报错了');
}
```

这不一定对。

进入 `catch` 可能是：

```text
接口返回了 404
接口返回了 500
请求超时
浏览器跨域拦截
本地断网
请求地址写错
请求配置异常
```

更准确的写法是先判断：

```js
catch (error) {
  if (error.response) {
    console.log('服务器返回错误状态码：', error.response.status);
  } else if (error.request) {
    console.log('请求没有收到响应');
  } else {
    console.log('请求配置错误：', error.message);
  }
}
```

**误区三：把业务错误全放进 `catch`**

如果后端使用统一响应结构：

```js
{
  code: 10002,
  message: '用户名或密码错误',
  data: null
}
```

并且 HTTP 状态码是 200，那么 Axios 不会自动进入 `catch`。

所以不要写成：

```js
try {
  const response = await axios.post('/api/login', form);

  console.log('登录成功');
} catch (error) {
  console.log('用户名或密码错误');
}
```

更合理的是：

```js
try {
  const response = await axios.post('/api/login', form);

  const result = response.data;

  if (result.code === 0) {
    console.log('登录成功');
  } else {
    console.log('登录失败：', result.message);
  }
} catch (error) {
  console.log('请求异常：', error.message);
}
```

这段代码在做什么：

它把业务失败和请求异常分开处理。

关键逻辑是：

```js
result.code 判断业务结果
catch 处理请求异常
```

为什么这样写：

用户名或密码错误是业务结果，不一定是请求异常。只有网络失败、HTTP 错误、超时等情况才更适合放在 `catch` 中处理。

运行结果或预期现象：

密码错误时，打印“登录失败”；网络异常时，打印“请求异常”。

**误区四：直接把技术错误展示给用户**

```js
catch (error) {
  alert(error.message);
}
```

这看起来省事，但用户可能看到：

```text
Request failed with status code 500
```

或者：

```text
Network Error
```

这些提示对普通用户不够友好。

更好的方式是：

```js
catch (error) {
  console.error('详细错误：', error);

  if (error.response) {
    alert('服务器处理失败，请稍后重试');
  } else if (error.request) {
    alert('网络连接异常，请检查网络后重试');
  } else {
    alert('请求发生异常，请稍后重试');
  }
}
```

这段代码在做什么：

它把详细错误留在控制台，把更容易理解的提示展示给用户。

关键逻辑是：

```js
开发者看详细日志
用户看友好提示
```

为什么这样写：

用户只需要知道下一步该怎么办，而不是理解技术错误细节。开发者才需要看完整错误对象。

运行结果或预期现象：

用户看到友好提示，开发者可以从控制台继续排查。

**误区五：每个请求都重复写一大段错误处理**

如果每个接口都这样写：

```js
try {
  const response = await axios.get('/api/users');
  console.log(response.data);
} catch (error) {
  if (error.response) {
    console.error(error.response.status);
  } else if (error.request) {
    console.error('无响应');
  } else {
    console.error(error.message);
  }
}
```

短期可以接受，但项目变大后会非常重复。

更好的方向是：先封装一个错误处理函数。

```js
function handleRequestError(error) {
  if (error.response) {
    console.error('HTTP 错误：', error.response.status);
    console.error('错误数据：', error.response.data);
    return;
  }

  if (error.request) {
    console.error('网络异常或服务器无响应');
    return;
  }

  console.error('请求配置异常：', error.message);
}
```

使用时：

```js
async function loadUsers() {
  try {
    const response = await axios.get('/api/users');

    console.log(response.data);
  } catch (error) {
    handleRequestError(error);
  }
}
```

这段代码在做什么：

它把重复的错误判断逻辑抽成 `handleRequestError()`，每个请求失败时只需要调用这个函数。

关键逻辑是：

```js
catch (error) {
  handleRequestError(error);
}
```

为什么这样写：

重复代码越多，越容易不一致。比如有的地方处理了 401，有的地方忘了处理；有的地方提示“网络错误”，有的地方提示“请求失败”。统一函数可以减少这种混乱。

运行结果或预期现象：

所有请求失败时都会使用同一套基础错误处理逻辑。

初学者容易犯的错误是过早做复杂封装。现在只需要知道“重复错误处理可以抽函数”。至于项目级统一错误处理，后面的 Axios 实例和响应拦截器会更适合解决。

### 本章小结

这一章我们从“请求失败怎么办”出发，学习了 Axios 错误处理的基本思路。

最重要的是分清三类情况：

```text
error.response：服务器返回了响应，但状态码表示失败
error.request：请求发出了，但没有收到响应
error.message：错误说明，适合日志和提示
```

同时还要分清两个层次：

```text
HTTP 错误：由状态码体现，例如 404、500、401
业务错误：由后端业务字段体现，例如 code、message
```

一个比较稳妥的基础错误处理结构是：

```js
try {
  const response = await axios.get('/api/users');

  const result = response.data;

  if (result.code === 0) {
    console.log('业务成功：', result.data);
  } else {
    console.log('业务失败：', result.message);
  }
} catch (error) {
  if (error.response) {
    console.error('HTTP 错误：', error.response.status);
  } else if (error.request) {
    console.error('网络异常或服务器无响应');
  } else {
    console.error('请求配置异常：', error.message);
  }
}
```

到这里，我们已经具备了单个请求的完整基础能力：

```text
会选择请求方法
知道参数放在哪里
能理解响应对象
能处理请求失败
```

下一章会开始进入项目化写法：**创建 Axios 实例与统一配置**。这会帮助我们从“每个地方单独写请求”升级到“项目中统一管理请求地址、超时时间、公共请求头和错误处理”。
## 第 7 章：创建 Axios 实例与统一配置

前面几章我们一直在直接使用 `axios.get()`、`axios.post()` 发送请求。这种写法适合学习阶段，也适合非常简单的脚本。

但在真实项目中，如果每个页面、每个模块都直接写：

```js
axios.get('https://api.example.com/api/users', {
  timeout: 5000,
  headers: {
    Authorization: 'Bearer xxx'
  }
});
```

代码很快就会变得重复、混乱，而且不好维护。

这一章开始，我们要从“会写单个请求”升级到“会组织项目中的请求代码”。

本章重点解决的问题是：**如何通过 Axios 实例和统一配置，让请求代码更清晰、更稳定、更适合项目维护。**

### 为什么需要 `axios.create()`

先看一个没有封装的例子。

假设项目里有三个接口：

```js
import axios from 'axios';

async function loadUsers() {
  const response = await axios.get('https://api.example.com/api/users', {
    timeout: 5000
  });

  return response.data;
}

async function loadArticles() {
  const response = await axios.get('https://api.example.com/api/articles', {
    timeout: 5000
  });

  return response.data;
}

async function loadOrders() {
  const response = await axios.get('https://api.example.com/api/orders', {
    timeout: 5000
  });

  return response.data;
}
```

这段代码在做什么：

它分别请求用户列表、文章列表和订单列表。每个请求都写了完整接口地址，并且都配置了相同的超时时间。

关键逻辑是：

```js
axios.get('https://api.example.com/api/users', {
  timeout: 5000
})
```

类似逻辑在多个函数里重复出现。

为什么这样写会有问题：

如果接口前缀从：

```text
https://api.example.com/api
```

改成：

```text
https://new-api.example.com/api
```

你就需要到处查找和替换。

如果超时时间从 5 秒改成 10 秒，也要修改很多地方。

如果后续每个请求都要带公共请求头，也会继续产生重复代码。

运行结果或预期现象：

这段代码可以正常工作，但随着接口数量增加，维护成本会越来越高。

初学者容易犯的错误是觉得“能跑就行”，于是每个页面都直接写完整请求地址。短期看简单，长期看会让项目越来越难改。

更好的做法是创建一个 Axios 实例：

```js
import axios from 'axios';

const http = axios.create({
  baseURL: 'https://api.example.com/api',
  timeout: 5000
});

async function loadUsers() {
  const response = await http.get('/users');

  return response.data;
}

async function loadArticles() {
  const response = await http.get('/articles');

  return response.data;
}

async function loadOrders() {
  const response = await http.get('/orders');

  return response.data;
}
```

这段代码在做什么：

它使用 `axios.create()` 创建了一个新的请求实例 `http`。这个实例拥有统一的 `baseURL` 和 `timeout` 配置。之后所有请求都通过 `http` 发出，而不是直接使用原始的 `axios`。

关键逻辑是：

```js
const http = axios.create({
  baseURL: 'https://api.example.com/api',
  timeout: 5000
});
```

为什么这样写：

`baseURL` 负责统一接口前缀，`timeout` 负责统一超时时间。这样每个业务请求只需要关心自己的接口路径，比如 `/users`、`/articles`、`/orders`。

运行结果或预期现象：

```js
http.get('/users')
```

实际请求的地址会基于 `baseURL` 拼接，大致等价于：

```text
https://api.example.com/api/users
```

初学者容易犯的错误是创建了实例，但后面又继续混用原始 `axios`：

```js
const http = axios.create({
  baseURL: 'https://api.example.com/api',
  timeout: 5000
});

async function loadUsers() {
  return axios.get('/users');
}
```

这段代码的问题是：`loadUsers()` 仍然使用的是原始 `axios`，不会自动使用 `http` 上配置的 `baseURL` 和 `timeout`。

正确写法是：

```js
async function loadUsers() {
  return http.get('/users');
}
```

一旦决定在项目中使用实例，就尽量保持一致：业务请求统一通过这个实例发出。

### 配置 `baseURL`、`timeout` 和公共请求头

Axios 实例最常见的用途，就是统一配置请求基础信息。

先看一个稍微完整一点的实例：

```js
import axios from 'axios';

const http = axios.create({
  baseURL: 'https://api.example.com/api',
  timeout: 5000,
  headers: {
    'Content-Type': 'application/json'
  }
});

export default http;
```

这段代码在做什么：

它创建了一个 Axios 实例，并导出这个实例。实例中统一配置了：

- `baseURL`：接口基础地址
    
- `timeout`：请求超时时间
    
- `headers`：公共请求头
    

关键逻辑是：

```js
axios.create({
  baseURL: 'https://api.example.com/api',
  timeout: 5000,
  headers: {
    'Content-Type': 'application/json'
  }
})
```

为什么这样写：

项目中很多接口都属于同一个后端服务，也经常使用相同的数据格式。把这些公共配置集中到一个地方，可以减少重复，也方便后续修改。

运行结果或预期现象：

当你使用这个实例发送请求时：

```js
http.post('/users', {
  name: 'Alice',
  age: 18
});
```

Axios 会自动使用统一配置，大致相当于：

```js
axios.post(
  'https://api.example.com/api/users',
  {
    name: 'Alice',
    age: 18
  },
  {
    timeout: 5000,
    headers: {
      'Content-Type': 'application/json'
    }
  }
);
```

初学者容易犯的错误是把所有配置都写死在每个请求里：

```js
await axios.post(
  'https://api.example.com/api/users',
  {
    name: 'Alice'
  },
  {
    timeout: 5000,
    headers: {
      'Content-Type': 'application/json'
    }
  }
);
```

如果只有一个请求，这样写没问题。但如果项目中有几十个接口，这些重复配置就会变成维护负担。

更推荐的写法是：

```js
await http.post('/users', {
  name: 'Alice'
});
```

让公共配置交给实例处理，业务请求只关心业务本身。

不过也要注意：不是所有请求头都适合一开始就写死在实例里。

例如 Token 通常是登录后才有的，而且可能会变化。初学阶段可以先这样写：

```js
const token = localStorage.getItem('token');

const http = axios.create({
  baseURL: 'https://api.example.com/api',
  timeout: 5000,
  headers: {
    Authorization: `Bearer ${token}`
  }
});
```

这段代码看起来可以，但有一个隐患。

如果用户刚打开页面时 `localStorage` 里没有 Token，后来登录成功后才保存 Token，那么实例创建时读取到的可能还是旧值。

更合理的方式通常是在请求发送前动态添加 Token，也就是使用请求拦截器。这个内容会在下一章详细讲。

所以在本章先记住：

```text
稳定不变的公共配置：适合放在 axios.create() 里
可能动态变化的配置：更适合放在拦截器里处理
```

### 创建 `request.js`：统一管理请求实例

真实项目中，我们通常不会在每个业务文件里都写 `axios.create()`。

更常见的做法是创建一个专门的请求工具文件，比如：

```text
src/
├── utils/
│   └── request.js
├── api/
│   ├── user.js
│   ├── article.js
│   └── order.js
└── main.js
```

其中 `request.js` 专门负责创建和导出 Axios 实例。

示例：

```js
// src/utils/request.js
import axios from 'axios';

const http = axios.create({
  baseURL: 'https://api.example.com/api',
  timeout: 5000,
  headers: {
    'Content-Type': 'application/json'
  }
});

export default http;
```

这段代码在做什么：

它把 Axios 实例集中放在 `src/utils/request.js` 中，并通过 `export default http` 导出。其他文件需要发请求时，直接导入这个 `http` 实例。

关键逻辑是：

```js
export default http;
```

为什么这样写：

这样可以让项目中所有请求都使用同一套基础配置。以后想修改接口前缀、超时时间或公共请求头，只需要修改 `request.js`。

运行结果或预期现象：

其他模块可以这样使用：

```js
// src/api/user.js
import http from '../utils/request';

export async function getUserList() {
  const response = await http.get('/users');

  return response.data;
}
```

这段代码会使用 `request.js` 中创建的实例发送请求。

初学者容易犯的错误是路径导入混乱：

```js
import axios from '../utils/request';
```

这段代码虽然不一定报错，但变量名叫 `axios` 容易让人误以为导入的是原始 Axios 库。更清晰的命名是：

```js
import http from '../utils/request';
```

或者：

```js
import request from '../utils/request';
```

变量名不影响运行，但会影响代码可读性。

另一个常见错误是每个 API 文件都重新创建一个实例：

```js
// src/api/user.js
import axios from 'axios';

const http = axios.create({
  baseURL: 'https://api.example.com/api',
  timeout: 5000
});
```

```js
// src/api/article.js
import axios from 'axios';

const http = axios.create({
  baseURL: 'https://api.example.com/api',
  timeout: 5000
});
```

这样又回到了重复配置的问题。

更好的方式是：

```js
// src/api/user.js
import http from '../utils/request';

export function getUserList() {
  return http.get('/users');
}
```

```js
// src/api/article.js
import http from '../utils/request';

export function getArticleList() {
  return http.get('/articles');
}
```

这样所有 API 模块都复用同一个请求实例。

### 按模块拆分 API 文件

当项目变大时，不建议在页面组件里直接写很多请求逻辑。

例如在页面里直接写：

```js
import http from '../utils/request';

async function loadPageData() {
  const userResponse = await http.get('/users');
  const articleResponse = await http.get('/articles');
  const orderResponse = await http.get('/orders');

  console.log(userResponse.data);
  console.log(articleResponse.data);
  console.log(orderResponse.data);
}
```

这段代码在做什么：

页面直接调用多个接口，并处理接口地址。短期看没问题，但页面会越来越臃肿。

关键问题是：

```text
页面既负责展示逻辑
又负责接口地址管理
还负责请求细节
```

为什么这样不好：

页面组件应该更关注“页面展示和交互”，接口请求可以单独放在 API 模块中。这样代码职责更清晰，也方便复用。

可以按业务模块拆分：

```text
src/
├── api/
│   ├── user.js
│   ├── article.js
│   └── order.js
├── utils/
│   └── request.js
└── pages/
    └── Home.js
```

用户相关接口放在 `user.js`：

```js
// src/api/user.js
import http from '../utils/request';

export function getUserList(params) {
  return http.get('/users', {
    params
  });
}

export function getUserDetail(id) {
  return http.get(`/users/${id}`);
}

export function createUser(data) {
  return http.post('/users', data);
}

export function updateUser(id, data) {
  return http.put(`/users/${id}`, data);
}

export function deleteUser(id) {
  return http.delete(`/users/${id}`);
}
```

这段代码在做什么：

它把用户相关接口统一放在一个文件中，包括获取列表、获取详情、创建用户、更新用户和删除用户。

关键逻辑是：

```js
export function getUserList(params) {
  return http.get('/users', {
    params
  });
}
```

这个函数隐藏了具体请求地址和请求方法，调用者只需要传入查询参数。

为什么这样写：

业务页面不应该到处记接口路径。把接口封装成函数后，页面代码会更接近业务语义。

运行结果或预期现象：

页面中可以这样使用：

```js
// src/pages/UserPage.js
import { getUserList, deleteUser } from '../api/user';

async function loadUsers() {
  const response = await getUserList({
    page: 1,
    pageSize: 10
  });

  console.log(response.data);
}

async function removeUser(id) {
  await deleteUser(id);

  console.log('删除成功');
}
```

这段代码在做什么：

页面不再直接关心 `/users`、`GET`、`DELETE` 等请求细节，而是调用语义明确的 API 函数。

关键逻辑是：

```js
getUserList({ page: 1, pageSize: 10 })
deleteUser(id)
```

为什么这样写：

这样的代码更像是在描述业务动作：获取用户列表、删除用户。相比直接写 `http.get('/users')`，可读性更好。

运行结果或预期现象：

`getUserList()` 会请求用户列表，`deleteUser(id)` 会删除指定用户。

初学者容易犯的错误是 API 函数命名太随意：

```js
export function getData() {
  return http.get('/users');
}
```

如果项目里有很多 `getData()`，很快就不知道它到底获取什么数据。

更推荐使用带业务含义的命名：

```js
getUserList()
getUserDetail()
createUser()
updateUser()
deleteUser()
```

这样即使不看函数内部，也能大致知道它在做什么。

### 统一处理响应数据的第一步

前面第 5 章讲过，Axios 返回的是完整响应对象：

```js
{
  data,
  status,
  headers,
  config,
  request
}
```

如果每个 API 函数都直接返回 `http.get()` 的结果，那么页面中仍然要写：

```js
const response = await getUserList();

console.log(response.data);
```

这没有错。但有些团队会希望 API 函数直接返回业务数据：

```js
const users = await getUserList();

console.log(users);
```

在不使用拦截器的情况下，可以先在 API 函数中简单处理：

```js
// src/api/user.js
import http from '../utils/request';

export async function getUserList(params) {
  const response = await http.get('/users', {
    params
  });

  return response.data;
}
```

这段代码在做什么：

它请求用户列表，然后直接返回 `response.data`，而不是返回完整的 Axios 响应对象。

关键逻辑是：

```js
return response.data;
```

为什么这样写：

如果页面只关心业务数据，就可以在 API 层先把 Axios 响应对象剥掉一层。页面代码会更简洁。

运行结果或预期现象：

页面中可以这样写：

```js
const users = await getUserList({
  page: 1,
  pageSize: 10
});

console.log(users);
```

初学者容易犯的错误是项目里返回风格不统一。

有些 API 函数返回完整响应：

```js
export function getUserList() {
  return http.get('/users');
}
```

有些 API 函数返回 `response.data`：

```js
export async function getArticleList() {
  const response = await http.get('/articles');

  return response.data;
}
```

这样调用者会很困惑：

```js
const users = await getUserList();
const articles = await getArticleList();

console.log(users.data);
console.log(articles);
```

一个要 `.data`，一个不用 `.data`，非常容易出错。

所以团队里要尽早约定一种风格：

|API 返回风格|页面调用方式|特点|
|---|---|---|
|返回完整 `response`|`const res = await getUserList(); res.data`|保留状态码、响应头等信息|
|返回 `response.data`|`const users = await getUserList();`|页面更简洁|
|返回业务内层 `data`|`const users = await getUserList();`|常配合统一响应结构和拦截器|

入门阶段可以先选择一种简单风格：

```text
API 函数返回 response.data
页面代码直接使用业务响应对象
```

例如，如果后端返回：

```js
{
  code: 0,
  message: 'success',
  data: [...]
}
```

那么 API 函数返回的是这个业务响应对象：

```js
{
  code: 0,
  message: 'success',
  data: [...]
}
```

页面再判断 `code`：

```js
const result = await getUserList();

if (result.code === 0) {
  console.log(result.data);
} else {
  console.log(result.message);
}
```

等到第 8 章学习响应拦截器后，我们可以把这类重复处理进一步统一。

### 全局默认配置与实例配置的区别

Axios 还有一种配置方式：修改全局默认配置。

例如：

```js
import axios from 'axios';

axios.defaults.baseURL = 'https://api.example.com/api';
axios.defaults.timeout = 5000;
axios.defaults.headers.common['Content-Type'] = 'application/json';
```

这段代码在做什么：

它修改了 Axios 的全局默认配置。之后通过原始 `axios` 发出的请求，都会受到这些默认配置影响。

关键逻辑是：

```js
axios.defaults.baseURL = 'https://api.example.com/api';
```

为什么这样写：

如果项目非常简单，只使用一个接口服务，全局默认配置也能减少重复代码。

运行结果或预期现象：

后续请求可以这样写：

```js
const response = await axios.get('/users');
```

它会使用全局配置中的 `baseURL`。

但在真实项目中，更推荐使用 `axios.create()` 创建实例，而不是大量依赖全局默认配置。

原因是实例更独立。

比如一个项目需要请求两个后端服务：

```text
用户服务：https://user-api.example.com
订单服务：https://order-api.example.com
```

可以创建两个实例：

```js
import axios from 'axios';

export const userHttp = axios.create({
  baseURL: 'https://user-api.example.com',
  timeout: 5000
});

export const orderHttp = axios.create({
  baseURL: 'https://order-api.example.com',
  timeout: 8000
});
```

这段代码在做什么：

它创建了两个不同的 Axios 实例。`userHttp` 专门请求用户服务，`orderHttp` 专门请求订单服务。它们可以有不同的 `baseURL` 和 `timeout`。

关键逻辑是：

```js
const userHttp = axios.create(...)
const orderHttp = axios.create(...)
```

为什么这样写：

不同服务可能有不同接口前缀、超时时间、请求头规则。如果全部写在全局默认配置里，就很难区分。实例配置可以让不同请求体系互不影响。

运行结果或预期现象：

```js
userHttp.get('/users');
orderHttp.get('/orders');
```

会分别请求不同的服务地址。

初学者容易犯的错误是把所有配置都堆到全局：

```js
axios.defaults.baseURL = 'https://user-api.example.com';

// 后面又想请求订单服务
axios.get('https://order-api.example.com/orders');
```

这样虽然可以运行，但代码会越来越不清晰。尤其是项目中多人协作时，某个地方修改了全局默认配置，可能影响很多请求。

可以这样理解：

|配置方式|影响范围|适合场景|
|---|---|---|
|单次请求配置|只影响当前请求|当前请求有特殊需求|
|实例配置|影响当前实例发出的请求|项目中最常用，推荐|
|全局默认配置|影响原始 Axios 的默认行为|简单项目或特殊基础设置|

入门阶段建议优先掌握：

```js
const http = axios.create({
  baseURL: '...',
  timeout: 5000
});
```

这是最常见、也最容易维护的项目写法。

### 不要过早封装得太复杂

学到这里，很多初学者会产生一个想法：既然统一配置这么有用，那是不是应该马上封装一个“超级请求函数”？

比如：

```js
function request(url, method, params, data, headers, timeout, loading, retry, cache) {
  // 很复杂的封装
}
```

这类封装看起来很强大，但对初学者并不友好。

问题在于：如果封装层太厚，你反而看不清 Axios 原本的请求结构，也不容易排查问题。

更推荐从简单结构开始：

```text
第一步：创建 request.js，统一 baseURL 和 timeout
第二步：按模块拆分 api 文件
第三步：在 API 函数中保持清晰的参数和返回值
第四步：学习拦截器后，再统一处理 Token、响应和错误
```

一个适合入门项目的结构可以是：

```text
src/
├── utils/
│   └── request.js
├── api/
│   └── user.js
└── pages/
    └── UserPage.js
```

`request.js`：

```js
import axios from 'axios';

const http = axios.create({
  baseURL: 'https://api.example.com/api',
  timeout: 5000
});

export default http;
```

`api/user.js`：

```js
import http from '../utils/request';

export async function getUserList(params) {
  const response = await http.get('/users', {
    params
  });

  return response.data;
}

export async function createUser(data) {
  const response = await http.post('/users', data);

  return response.data;
}
```

`pages/UserPage.js`：

```js
import { getUserList, createUser } from '../api/user';

async function initPage() {
  const result = await getUserList({
    page: 1,
    pageSize: 10
  });

  console.log('用户列表响应：', result);
}

async function handleCreateUser() {
  const result = await createUser({
    name: 'Alice',
    age: 18
  });

  console.log('创建用户响应：', result);
}

initPage();
```

这组代码在做什么：

`request.js` 负责统一创建请求实例。  
`api/user.js` 负责封装用户相关接口。  
`UserPage.js` 负责调用接口并处理页面逻辑。

关键逻辑是：

```text
request.js 管配置
api/user.js 管接口
页面文件管业务展示和交互
```

为什么这样写：

这是一种比较清晰的分层。每一层职责都比较单一，不会把所有代码混在页面里。

运行结果或预期现象：

页面初始化时会请求用户列表；调用 `handleCreateUser()` 时会创建用户。所有请求都复用同一个 Axios 实例。

初学者容易犯的错误是封装时把层次弄反。

例如在 `request.js` 里写具体业务接口：

```js
// 不推荐
import axios from 'axios';

const http = axios.create({
  baseURL: 'https://api.example.com/api'
});

export function getUserList() {
  return http.get('/users');
}

export default http;
```

这样会让 `request.js` 同时承担“创建请求实例”和“管理业务接口”两个职责。

更清晰的方式是：

```text
request.js：只负责 Axios 实例和通用请求配置
api/user.js：负责用户相关接口
api/article.js：负责文章相关接口
api/order.js：负责订单相关接口
```

这样项目越大，结构越容易维护。

### 本章小结

这一章我们完成了一次重要升级：从“直接使用 axios 发请求”过渡到“使用 Axios 实例组织项目请求”。

本章最重要的几个结论是：

|结论|说明|
|---|---|
|`axios.create()` 用于创建请求实例|可以统一配置 `baseURL`、`timeout`、`headers`|
|实例配置比到处写重复配置更易维护|修改接口前缀或超时时间只需要改一处|
|`request.js` 适合统一管理 Axios 实例|让项目请求入口保持一致|
|API 文件适合按业务模块拆分|页面不直接关心接口地址细节|
|返回值风格要统一|不要有的函数返回 `response`，有的返回 `response.data`|
|不要过早复杂封装|先保持清晰，再逐步增强|

到这里，我们已经可以组织出一个比较基础的 Axios 项目结构：

```text
src/
├── utils/
│   └── request.js
├── api/
│   ├── user.js
│   ├── article.js
│   └── order.js
└── pages/
    └── UserPage.js
```

现在还有一个问题没有解决：

如果每个请求都需要携带 Token，难道要在每个 API 函数里手动加请求头吗？  
如果每个响应都要判断 `code`，难道要在每个页面里重复写 `if (result.code === 0)` 吗？  
如果每个请求失败都要统一提示，难道要在每个地方重复写 `try...catch` 吗？

这些重复逻辑，正是下一章要解决的重点：**拦截器**。

下一章我们会学习如何在请求发送前和响应返回后统一处理逻辑，让 Axios 从“统一配置”进一步升级为“统一请求流程管理”。
## 第 8 章：拦截器：在请求前和响应后统一处理

上一章我们已经创建了 Axios 实例，并把 `baseURL`、`timeout` 等公共配置集中到了 `request.js` 中。这样做解决了“配置重复”的问题。

但真实项目里还有另一类重复代码：

```js
const token = localStorage.getItem('token');

const response = await http.get('/users', {
  headers: {
    Authorization: `Bearer ${token}`
  }
});

const result = response.data;

if (result.code === 0) {
  console.log(result.data);
} else {
  console.log(result.message);
}
```

如果每个接口都要手动加 Token、手动取 `response.data`、手动判断错误，那代码依然会重复。

这一章要解决的问题就是：**如何用 Axios 拦截器统一处理请求前和响应后的公共逻辑。**

Axios 官方文档把拦截器描述为一种可以在请求发送前、响应返回前拦截并修改请求或响应的机制，常用于日志、修改请求头、处理响应等场景。Axios 还支持请求拦截器、响应拦截器，以及移除拦截器。([Axios](https://axios-http.com/docs/interceptors?trk=public_post_comment-text&utm_source=chatgpt.com "Interceptors | Axios Docs"))

### 拦截器可以解决什么重复代码问题

拦截器可以先理解成“请求流程中的检查站”。

一次普通 Axios 请求大致是这样：

```text
业务代码发起请求
        ↓
Axios 发送请求
        ↓
服务器处理请求
        ↓
Axios 收到响应
        ↓
业务代码处理响应
```

加入拦截器后，请求流程会变成：

```text
业务代码发起请求
        ↓
请求拦截器：请求发出去之前先处理
        ↓
Axios 发送请求
        ↓
服务器处理请求
        ↓
响应拦截器：响应交给业务代码之前先处理
        ↓
业务代码拿到处理后的结果
```

最常见的重复逻辑包括：

|重复逻辑|更适合放在哪里|
|---|---|
|每个请求都要带 Token|请求拦截器|
|每个请求都要记录日志|请求拦截器|
|每个响应都要取 `response.data`|响应拦截器|
|每个响应都要判断业务 `code`|响应拦截器|
|每个 401 都要跳转登录页|响应拦截器|
|每个请求失败都要统一提示|响应拦截器的错误分支|

先看一个没有拦截器的例子：

```js
import http from './request';

export async function getUserList() {
  const token = localStorage.getItem('token');

  const response = await http.get('/users', {
    headers: {
      Authorization: `Bearer ${token}`
    }
  });

  return response.data;
}

export async function getArticleList() {
  const token = localStorage.getItem('token');

  const response = await http.get('/articles', {
    headers: {
      Authorization: `Bearer ${token}`
    }
  });

  return response.data;
}
```

这段代码在做什么：

它分别请求用户列表和文章列表。每个请求都从 `localStorage` 中读取 Token，然后手动放到请求头中，最后返回 `response.data`。

关键逻辑是：

```js
headers: {
  Authorization: `Bearer ${token}`
}
```

以及：

```js
return response.data;
```

为什么这样写会有问题：

如果项目中有几十个接口，就要重复几十次读取 Token 和取 `response.data`。如果以后 Token 的存储位置变了，比如从 `localStorage` 改成状态管理工具，就要到处修改。

运行结果或预期现象：

代码可以正常请求数据，但重复逻辑很多。

初学者容易犯的错误是觉得“复制一下也不麻烦”。但项目越大，重复代码越容易造成不一致：有的接口带了 Token，有的忘了；有的返回 `response.data`，有的返回完整 `response`。

使用拦截器后，可以把公共逻辑放到 `request.js`：

```js
// src/utils/request.js
import axios from 'axios';

const http = axios.create({
  baseURL: 'https://api.example.com/api',
  timeout: 5000
});

http.interceptors.request.use(function (config) {
  const token = localStorage.getItem('token');

  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }

  return config;
});

http.interceptors.response.use(function (response) {
  return response.data;
});

export default http;
```

然后 API 文件中就可以简化成：

```js
// src/api/user.js
import http from '../utils/request';

export function getUserList() {
  return http.get('/users');
}
```

这段代码在做什么：

`request.js` 中的请求拦截器负责统一添加 Token，响应拦截器负责统一返回 `response.data`。业务 API 函数只需要写具体接口路径。

关键逻辑是：

```js
http.interceptors.request.use(...)
http.interceptors.response.use(...)
```

为什么这样写：

拦截器让公共逻辑集中在一个地方。业务代码不用关心“每次请求前要做什么”和“每次响应后要做什么”，只关心具体接口。

运行结果或预期现象：

当调用 `getUserList()` 时，请求发出前会自动加上 Token；响应返回后，业务代码拿到的是 `response.data`，而不是完整 Axios 响应对象。

初学者容易犯的错误是改了响应拦截器后，还继续写：

```js
const response = await getUserList();

console.log(response.data);
```

如果响应拦截器已经 `return response.data`，那么这里的 `response` 实际上已经是业务响应体了，不再是 Axios 原始响应对象。

这时应该写：

```js
const result = await getUserList();

console.log(result);
```

所以，一旦引入响应拦截器，项目里要统一约定：**API 函数返回的是完整响应对象，还是响应体数据，或者是业务内层数据。**

### 请求拦截器：发送请求前做处理

请求拦截器会在请求真正发送到服务器之前执行。Axios 官方文档中的基础用法是 `axios.interceptors.request.use(onFulfilled, onRejected)`，其中成功回调通常接收 `config`，处理完后必须返回 `config`。([Axios](https://axios-http.com/docs/interceptors?trk=public_post_comment-text&utm_source=chatgpt.com "Interceptors | Axios Docs"))

最常见场景是统一添加 Token。

```js
// src/utils/request.js
import axios from 'axios';

const http = axios.create({
  baseURL: 'https://api.example.com/api',
  timeout: 5000
});

http.interceptors.request.use(
  function (config) {
    const token = localStorage.getItem('token');

    if (token) {
      config.headers.Authorization = `Bearer ${token}`;
    }

    return config;
  },
  function (error) {
    return Promise.reject(error);
  }
);

export default http;
```

这段代码在做什么：

它给 `http` 实例添加了一个请求拦截器。每次通过 `http` 发请求之前，都会先读取本地 Token。如果 Token 存在，就把它添加到请求头 `Authorization` 中。

关键逻辑是：

```js
config.headers.Authorization = `Bearer ${token}`;
```

以及：

```js
return config;
```

为什么这样写：

`config` 就是本次请求的配置对象，里面包含请求地址、方法、参数、请求头等信息。请求发出去之前修改 `config.headers`，就相当于给这次请求添加请求头。

运行结果或预期现象：

业务代码只写：

```js
await http.get('/profile');
```

实际请求发出时，会自动带上：

```text
Authorization: Bearer mock-token
```

初学者容易犯的错误是忘记 `return config`：

```js
http.interceptors.request.use(function (config) {
  const token = localStorage.getItem('token');

  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }

  // 忘记 return config
});
```

这会导致请求流程拿不到处理后的配置，请求可能无法正常继续。

正确写法是：

```js
http.interceptors.request.use(function (config) {
  const token = localStorage.getItem('token');

  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }

  return config;
});
```

另一个常见场景是统一添加语言标识或请求来源：

```js
http.interceptors.request.use(function (config) {
  config.headers['Accept-Language'] = 'zh-CN';
  config.headers['X-Client-Type'] = 'web';

  return config;
});
```

这段代码在做什么：

它给每个请求添加两个请求头：一个告诉服务器当前语言偏好，一个告诉服务器客户端类型。

关键逻辑是：

```js
config.headers['Accept-Language'] = 'zh-CN';
config.headers['X-Client-Type'] = 'web';
```

为什么这样写：

有些后端服务需要根据语言返回不同文案，或者根据客户端类型做统计和兼容处理。统一放在请求拦截器中，可以避免每个请求重复写。

运行结果或预期现象：

所有通过 `http` 实例发出的请求都会自动携带这两个请求头。

初学者容易犯的错误是把请求拦截器加在原始 `axios` 上，却业务代码使用的是 `http` 实例：

```js
const http = axios.create({
  baseURL: 'https://api.example.com/api'
});

axios.interceptors.request.use(function (config) {
  config.headers.Authorization = 'Bearer mock-token';
  return config;
});

http.get('/users');
```

这段代码的问题是：拦截器加在了原始 `axios` 上，但请求是通过 `http` 实例发出的。这个拦截器不会自动作用到 `http`。

正确写法是：

```js
http.interceptors.request.use(function (config) {
  config.headers.Authorization = 'Bearer mock-token';
  return config;
});
```

记住：**给哪个实例加拦截器，就只影响哪个实例发出的请求。**

### 响应拦截器：拿到响应后做处理

响应拦截器会在服务器响应返回后、业务代码拿到结果前执行。

Axios 官方文档中的响应拦截器基础用法是 `axios.interceptors.response.use(onFulfilled, onRejected)`；默认情况下，2xx 范围内的响应会进入成功回调，超出这个范围的状态码会进入错误回调，不过这个行为会受到 `validateStatus` 配置影响。([Axios](https://axios-http.com/docs/interceptors?trk=public_post_comment-text&utm_source=chatgpt.com "Interceptors | Axios Docs"))

最简单的响应拦截器是统一返回 `response.data`：

```js
http.interceptors.response.use(
  function (response) {
    return response.data;
  },
  function (error) {
    return Promise.reject(error);
  }
);
```

这段代码在做什么：

每次请求成功后，Axios 原本会返回完整响应对象。这个响应拦截器把完整响应对象转换成 `response.data`，再交给业务代码。

关键逻辑是：

```js
return response.data;
```

为什么这样写：

上一章我们已经知道，业务代码大多数时候关心的是响应体数据，而不是完整响应对象。统一返回 `response.data` 后，业务代码可以少写一层。

运行结果或预期现象：

如果没有响应拦截器，业务代码通常写：

```js
const response = await http.get('/users');

console.log(response.data);
```

加了这个响应拦截器后，可以写成：

```js
const result = await http.get('/users');

console.log(result);
```

初学者容易犯的错误是没有意识到返回值已经变了。

例如响应拦截器已经写了：

```js
return response.data;
```

业务代码却还写：

```js
const result = await http.get('/users');

console.log(result.data);
```

这是否正确，取决于后端返回结构。

如果后端返回的是：

```js
{
  code: 0,
  message: 'success',
  data: [
    { id: 1, name: 'Alice' }
  ]
}
```

那么拦截器返回 `response.data` 后，`result` 是：

```js
{
  code: 0,
  message: 'success',
  data: [...]
}
```

这时 `result.data` 才是用户列表。

但如果后端直接返回数组：

```js
[
  { id: 1, name: 'Alice' }
]
```

那么 `result` 已经是数组，就不应该再写 `result.data`。

所以响应拦截器的设计必须和后端返回结构配合。

很多企业项目会使用统一响应结构：

```js
{
  code: 0,
  message: 'success',
  data: {}
}
```

这时响应拦截器可以进一步处理业务 `code`：

```js
http.interceptors.response.use(
  function (response) {
    const result = response.data;

    if (result.code === 0) {
      return result.data;
    }

    return Promise.reject(new Error(result.message || '业务处理失败'));
  },
  function (error) {
    return Promise.reject(error);
  }
);
```

这段代码在做什么：

它先取出 `response.data`，也就是后端返回的业务响应对象。如果 `code === 0`，说明业务成功，就直接返回 `result.data`。如果 `code` 不是 `0`，说明业务失败，就抛出一个错误。

关键逻辑是：

```js
if (result.code === 0) {
  return result.data;
}

return Promise.reject(new Error(result.message || '业务处理失败'));
```

为什么这样写：

这样做以后，页面代码可以直接拿到真正的业务数据，不需要每个页面都写 `if (result.code === 0)`。

运行结果或预期现象：

如果接口返回：

```js
{
  code: 0,
  message: 'success',
  data: [
    { id: 1, name: 'Alice' }
  ]
}
```

业务代码拿到的是：

```js
[
  { id: 1, name: 'Alice' }
]
```

如果接口返回：

```js
{
  code: 10001,
  message: '用户未登录',
  data: null
}
```

请求会进入调用处的 `catch`。

初学者容易犯的错误是过早把响应拦截器封装得太“死”。

例如所有接口都强制要求 `code === 0`：

```js
if (result.code === 0) {
  return result.data;
}

return Promise.reject(new Error(result.message));
```

这对统一业务接口很方便，但如果某些接口返回文件流、图片验证码、纯文本、第三方接口数据，就可能不适用。

更稳妥的做法是：先根据项目接口规范决定拦截器处理到哪一层。入门阶段可以先从最简单的 `return response.data` 开始，等项目确实需要统一业务 `code` 时，再进一步封装。

### 拦截器中的 `return config` 和 `return response` 为什么重要

拦截器本质上像一条 Promise 链。每个拦截器处理完以后，都要把结果交给下一个环节。

所以：

```text
请求拦截器通常要 return config
响应拦截器通常要 return response 或 response.data
错误分支通常要 return Promise.reject(error)
```

先看请求拦截器。

```js
http.interceptors.request.use(function (config) {
  config.headers['X-Request-From'] = 'axios-note';

  return config;
});
```

这段代码在做什么：

它给请求添加一个自定义请求头，然后返回修改后的 `config`。

关键逻辑是：

```js
return config;
```

为什么这样写：

Axios 需要拿到最终的请求配置，才能继续发送请求。如果不返回 `config`，后续请求流程就可能中断。

运行结果或预期现象：

请求会正常发出，并携带 `X-Request-From` 请求头。

错误示例：

```js
http.interceptors.request.use(function (config) {
  config.headers['X-Request-From'] = 'axios-note';
});
```

这段代码缺少 `return config`，容易导致请求异常。

再看响应拦截器。

```js
http.interceptors.response.use(function (response) {
  return response.data;
});
```

这段代码在做什么：

它把完整响应对象转换成响应体数据。

关键逻辑是：

```js
return response.data;
```

为什么这样写：

响应拦截器返回什么，业务代码 `await http.get(...)` 拿到的就是什么。

运行结果或预期现象：

业务代码中：

```js
const result = await http.get('/users');
```

`result` 就是拦截器返回的 `response.data`。

初学者容易犯的错误是误以为响应拦截器里 `console.log(response.data)` 就够了：

```js
http.interceptors.response.use(function (response) {
  console.log(response.data);

  // 忘记 return
});
```

这段代码虽然打印了数据，但没有把数据继续返回给业务代码。调用处可能拿到 `undefined`。

正确写法是：

```js
http.interceptors.response.use(function (response) {
  console.log(response.data);

  return response.data;
});
```

错误分支也一样重要。

```js
http.interceptors.response.use(
  function (response) {
    return response.data;
  },
  function (error) {
    console.error('请求失败：', error.message);

    return Promise.reject(error);
  }
);
```

这段代码在做什么：

成功时返回 `response.data`；失败时打印错误，并继续把错误抛给调用处。

关键逻辑是：

```js
return Promise.reject(error);
```

为什么这样写：

如果拦截器的错误分支只打印错误但不继续抛出，调用处的 `catch` 可能无法按预期执行。

运行结果或预期现象：

当请求失败时，响应拦截器会先打印错误，然后调用处仍然可以捕获：

```js
try {
  await http.get('/wrong-url');
} catch (error) {
  console.log('页面中捕获错误：', error.message);
}
```

初学者容易犯的错误是这样写：

```js
http.interceptors.response.use(
  function (response) {
    return response.data;
  },
  function (error) {
    console.error(error);

    // 忘记 return Promise.reject(error)
  }
);
```

这会让错误处理链变得不清晰。除非你明确想在拦截器中“吞掉错误”，否则通常应该继续 `Promise.reject(error)`。

### 拦截器执行顺序

一个项目中可以添加多个请求拦截器和多个响应拦截器。Axios 官方文档说明，请求拦截器按后添加先执行的顺序运行，也就是 LIFO；响应拦截器按先添加先执行的顺序运行，也就是 FIFO。([Axios](https://axios-http.com/docs/interceptors?trk=public_post_comment-text&utm_source=chatgpt.com "Interceptors | Axios Docs"))

简单说：

```text
请求拦截器：后添加的先执行
响应拦截器：先添加的先执行
```

看一个示例：

```js
import axios from 'axios';

const http = axios.create();

http.interceptors.request.use(function (config) {
  console.log('请求拦截器 1');
  return config;
});

http.interceptors.request.use(function (config) {
  console.log('请求拦截器 2');
  return config;
});

http.interceptors.response.use(function (response) {
  console.log('响应拦截器 1');
  return response;
});

http.interceptors.response.use(function (response) {
  console.log('响应拦截器 2');
  return response;
});

async function loadData() {
  await http.get('/api/users');
}

loadData();
```

这段代码在做什么：

它给同一个 Axios 实例添加了两个请求拦截器和两个响应拦截器，然后发送一次请求。

关键逻辑是：

```js
http.interceptors.request.use(...)
http.interceptors.response.use(...)
```

为什么这样写：

通过打印日志，可以观察多个拦截器的执行顺序。

运行结果或预期现象：

大致执行顺序是：

```text
请求拦截器 2
请求拦截器 1
发送 HTTP 请求
响应拦截器 1
响应拦截器 2
```

初学者容易犯的错误是以为所有拦截器都按添加顺序执行。实际上，请求和响应的顺序不同。

不过在入门阶段，不建议给同一个实例添加太多拦截器。更推荐把相关逻辑合并清楚：

```js
http.interceptors.request.use(function (config) {
  const token = localStorage.getItem('token');

  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }

  config.headers['X-Client-Type'] = 'web';

  return config;
});
```

这段代码在做什么：

它在一个请求拦截器里同时处理 Token 和客户端类型。

关键逻辑是：

```js
一个拦截器处理一组相关的请求前逻辑
```

为什么这样写：

对初学者来说，拦截器越多，执行顺序越难理解。先保持简单，更利于排查问题。

运行结果或预期现象：

每个请求都会自动携带 Token 和客户端类型。

初学者容易犯的错误是为了“职责拆分”添加很多小拦截器，但又不了解执行顺序，最后出现请求头被覆盖、日志顺序混乱等问题。

### 拦截器的移除与清理

Axios 支持移除已经添加的拦截器。添加拦截器时，`use()` 会返回一个拦截器 ID，可以通过 `eject()` 移除；Axios 文档还展示了 `clear()` 移除某类全部拦截器的方式。([Axios](https://axios-http.com/docs/interceptors?trk=public_post_comment-text&utm_source=chatgpt.com "Interceptors | Axios Docs"))

普通项目中，拦截器通常只在应用初始化时添加一次，不需要频繁移除。

但在某些场景下，移除拦截器很有用：

- 测试环境中临时添加拦截器
    
- 某个模块临时记录日志
    
- 微前端应用卸载时清理拦截器
    
- 避免重复注册导致同一逻辑执行多次
    

示例：

```js
import axios from 'axios';

const http = axios.create({
  baseURL: 'https://api.example.com/api'
});

const requestInterceptorId = http.interceptors.request.use(function (config) {
  console.log('临时请求日志：', config.url);

  return config;
});

async function loadUsers() {
  await http.get('/users');
}

loadUsers();

http.interceptors.request.eject(requestInterceptorId);
```

这段代码在做什么：

它添加了一个请求拦截器，并把 `use()` 返回的 ID 保存到 `requestInterceptorId`。之后调用 `eject()` 移除这个拦截器。

关键逻辑是：

```js
const requestInterceptorId = http.interceptors.request.use(...)
http.interceptors.request.eject(requestInterceptorId)
```

为什么这样写：

如果某个拦截器只是临时使用，使用完后应该移除，避免影响后续请求。

运行结果或预期现象：

在移除之前，请求会打印临时日志；移除之后，这个拦截器不再执行。

初学者容易犯的错误是重复注册拦截器。

例如在某个函数中这样写：

```js
function setupRequest() {
  http.interceptors.response.use(function (response) {
    console.log('响应拦截');
    return response;
  });
}
```

如果 `setupRequest()` 被调用多次，就会注册多个响应拦截器。一次请求回来后，可能打印多次“响应拦截”。

更好的方式是：把基础拦截器放在 `request.js` 顶层，只注册一次。

```js
// src/utils/request.js
const http = axios.create({
  baseURL: 'https://api.example.com/api'
});

http.interceptors.response.use(function (response) {
  return response.data;
});

export default http;
```

这段代码在做什么：

模块加载时注册一次响应拦截器，然后导出同一个 `http` 实例。

关键逻辑是：

```text
实例创建一次
拦截器注册一次
业务模块复用同一个实例
```

为什么这样写：

这样可以避免重复注册，也能保证项目中请求行为一致。

运行结果或预期现象：

所有通过 `http` 发出的请求都会经过同一个响应拦截器，但不会因为多次调用某个函数而重复执行多次。

### 一个适合入门项目的拦截器示例

现在把本章内容组合起来，写一个适合入门项目的 `request.js`。

假设后端统一返回：

```js
{
  code: 0,
  message: 'success',
  data: {}
}
```

我们希望实现：

```text
请求前：自动带 Token
响应后：业务成功时返回 data
业务失败：抛出错误
请求失败：统一处理 HTTP 错误和网络错误
```

示例代码：

```js
// src/utils/request.js
import axios from 'axios';

const http = axios.create({
  baseURL: 'https://api.example.com/api',
  timeout: 5000
});

http.interceptors.request.use(
  function (config) {
    const token = localStorage.getItem('token');

    if (token) {
      config.headers.Authorization = `Bearer ${token}`;
    }

    return config;
  },
  function (error) {
    return Promise.reject(error);
  }
);

http.interceptors.response.use(
  function (response) {
    const result = response.data;

    if (result.code === 0) {
      return result.data;
    }

    return Promise.reject(new Error(result.message || '业务处理失败'));
  },
  function (error) {
    if (error.response) {
      const status = error.response.status;

      if (status === 401) {
        console.error('登录状态已过期，请重新登录');
      } else if (status === 403) {
        console.error('没有权限访问该资源');
      } else if (status === 404) {
        console.error('请求的资源不存在');
      } else if (status >= 500) {
        console.error('服务器异常，请稍后重试');
      } else {
        console.error('请求失败：', status);
      }
    } else if (error.request) {
      console.error('网络异常或服务器无响应');
    } else {
      console.error('请求配置异常：', error.message);
    }

    return Promise.reject(error);
  }
);

export default http;
```

这段代码在做什么：

它创建了一个 Axios 实例，并添加了请求拦截器和响应拦截器。请求拦截器负责自动添加 Token。响应拦截器的成功分支负责处理统一业务响应结构，错误分支负责处理 HTTP 错误、网络错误和请求配置错误。

关键逻辑是：

```js
config.headers.Authorization = `Bearer ${token}`;
```

```js
if (result.code === 0) {
  return result.data;
}
```

```js
return Promise.reject(error);
```

为什么这样写：

这样做以后，业务代码可以保持简单。页面不需要每次手动加 Token，也不需要每次手动判断 `code`，常见错误也可以统一处理。

运行结果或预期现象：

API 文件可以这样写：

```js
// src/api/user.js
import http from '../utils/request';

export function getUserList(params) {
  return http.get('/users', {
    params
  });
}

export function createUser(data) {
  return http.post('/users', data);
}
```

页面可以这样写：

```js
import { getUserList } from '../api/user';

async function loadUsers() {
  try {
    const users = await getUserList({
      page: 1,
      pageSize: 10
    });

    console.log('用户列表：', users);
  } catch (error) {
    console.error('加载用户失败：', error.message);
  }
}

loadUsers();
```

如果后端返回：

```js
{
  code: 0,
  message: 'success',
  data: [
    { id: 1, name: 'Alice' }
  ]
}
```

页面中拿到的 `users` 就是：

```js
[
  { id: 1, name: 'Alice' }
]
```

初学者容易犯的错误是直接复制这套封装，却没有确认后端返回结构。

如果你的后端不是这样返回：

```js
{
  code: 0,
  message: 'success',
  data: {}
}
```

那这段响应拦截器就需要调整。

例如后端直接返回数组：

```js
[
  { id: 1, name: 'Alice' }
]
```

那就不应该写：

```js
if (result.code === 0) {
  return result.data;
}
```

而可以先简单写：

```js
http.interceptors.response.use(function (response) {
  return response.data;
});
```

所以，拦截器不是固定模板。它应该服务于你的接口规范。

### 本章小结

这一章我们从“减少重复请求逻辑”出发，学习了 Axios 拦截器。

现在你应该能理解：

|拦截器类型|执行时机|常见用途|
|---|---|---|
|请求拦截器|请求发送前|添加 Token、添加公共请求头、记录请求日志|
|响应拦截器成功分支|收到成功响应后|提取 `response.data`、统一处理业务 `code`|
|响应拦截器错误分支|请求失败后|统一处理 401、403、404、500、网络错误|

本章最重要的几个结论是：

```text
请求拦截器通常 return config
响应拦截器通常 return response 或 response.data
错误分支通常 return Promise.reject(error)
```

同时要注意：

```text
拦截器要加在实际使用的 Axios 实例上
不要重复注册拦截器
响应拦截器会改变业务代码拿到的返回值
拦截器封装必须匹配后端接口结构
```

到这里，我们已经从“统一配置”进一步走到了“统一请求流程管理”。

下一章会基于本章的请求拦截器和响应拦截器，进入一个真实项目中最常见的场景：**登录认证与 Token 处理**。那一章会专门讲 Token 从哪里来、放在哪里、如何自动携带、登录过期时如何处理，以及初学者在认证流程里最容易踩哪些坑。
## 第 9 章：登录认证与 Token 处理

上一章我们学习了 Axios 拦截器，知道了请求拦截器可以在请求发出前统一处理配置，响应拦截器可以在响应返回后统一处理结果。

这一章会把拦截器放进一个真实项目中最常见的场景：**登录认证与 Token 处理**。

在很多前后端分离项目中，用户登录成功后，服务器会返回一个 Token。前端保存这个 Token，后续访问需要登录权限的接口时，把 Token 一起带给服务器。服务器根据 Token 判断“你是谁、有没有权限”。

这一章重点解决几个问题：

```text
Token 是什么
Token 从哪里来
Token 应该怎么带到请求里
登录过期时怎么处理
Token 存在哪里比较合适
初学者在认证流程中容易犯哪些错
```

### Token 是什么，为什么请求要携带 Token

Token 可以先理解成一张“临时通行证”。

当用户输入用户名和密码登录时，前端会把登录信息提交给服务器：

```text
用户输入账号密码
        ↓
前端调用登录接口
        ↓
服务器校验账号密码
        ↓
校验通过后返回 Token
```

之后，前端访问需要登录权限的接口时，就把 Token 带上：

```text
前端请求用户资料 / 订单 / 后台数据
        ↓
请求头中携带 Token
        ↓
服务器校验 Token
        ↓
校验通过后返回数据
```

可以把它类比成进入办公楼：

第一次进入时，你需要出示身份证明，前台确认身份后给你一张临时门禁卡。之后你进会议室、资料室、办公区，不需要每次都重新出示身份证，只需要刷门禁卡。

在接口请求里：

```text
用户名和密码：第一次证明身份
Token：登录成功后用于后续请求的身份凭证
```

一个常见的登录请求可能是这样：

```js
import axios from 'axios';

async function login() {
  const response = await axios.post('/api/login', {
    username: 'alice',
    password: '123456'
  });

  console.log(response.data);
}

login();
```

假设服务器返回：

```js
{
  code: 0,
  message: '登录成功',
  data: {
    token: 'mock-token-123',
    userInfo: {
      id: 1,
      username: 'alice'
    }
  }
}
```

这段代码在做什么：

它向 `/api/login` 发送 POST 请求，提交用户名和密码。服务器校验成功后，返回 Token 和用户信息。

关键逻辑是：

```js
const response = await axios.post('/api/login', {
  username: 'alice',
  password: '123456'
});
```

为什么这样写：

登录属于提交数据的场景，所以使用 POST。用户名和密码放在请求体中，而不是拼到 URL 上。

运行结果或预期现象：

如果登录成功，前端会拿到服务器返回的 Token。后续请求就可以携带这个 Token 访问需要登录权限的接口。

初学者容易犯的错误是以为登录成功后浏览器会“自动记住身份”。在前后端分离项目中，除非后端使用 Cookie 等机制自动维护会话，否则前端通常需要主动保存并携带 Token。

另一个常见错误是把 Token 当作普通业务数据随便传：

```js
await axios.get(`/api/profile?token=${token}`);
```

这种写法不推荐。Token 出现在 URL 中，可能会被浏览器历史、日志系统、代理服务器记录。更常见的方式是放在请求头中：

```js
await axios.get('/api/profile', {
  headers: {
    Authorization: `Bearer ${token}`
  }
});
```

这里的 `Authorization` 是常见的认证请求头，`Bearer` 是一种常见的 Token 携带方式。具体格式要以你的后端接口文档为准。

### 登录成功后保存 Token

登录成功后，前端通常需要把 Token 保存起来。否则页面刷新、跳转后，Token 就丢失了，后续请求也无法证明用户身份。

先看一个简单示例：

```js
import axios from 'axios';

async function login() {
  try {
    const response = await axios.post('/api/login', {
      username: 'alice',
      password: '123456'
    });

    const result = response.data;

    if (result.code === 0) {
      const token = result.data.token;

      localStorage.setItem('token', token);

      console.log('登录成功，Token 已保存');
    } else {
      console.log('登录失败：', result.message);
    }
  } catch (error) {
    console.error('请求异常：', error.message);
  }
}

login();
```

这段代码在做什么：

它发送登录请求。登录成功后，从 `result.data.token` 中取出 Token，并保存到 `localStorage` 中。

关键逻辑是：

```js
const token = result.data.token;

localStorage.setItem('token', token);
```

为什么这样写：

`localStorage` 可以在浏览器中持久保存字符串数据。页面刷新后，数据仍然存在。这样后续请求可以从 `localStorage` 中重新读取 Token。

运行结果或预期现象：

登录成功后，浏览器的 `localStorage` 中会出现一个名为 `token` 的字段，值类似：

```text
mock-token-123
```

之后可以通过下面代码读取：

```js
const token = localStorage.getItem('token');
```

初学者容易犯的错误是只把 Token 存在普通变量里：

```js
let token = '';

async function login() {
  const response = await axios.post('/api/login', {
    username: 'alice',
    password: '123456'
  });

  token = response.data.data.token;
}
```

这段代码的问题是：普通变量只存在于当前 JavaScript 运行期间。一旦刷新页面，变量会重新初始化，Token 就没了。

另一个常见错误是没有判断业务成功就直接保存 Token：

```js
const response = await axios.post('/api/login', form);

localStorage.setItem('token', response.data.data.token);
```

如果登录失败，`response.data.data` 可能是 `null`，这段代码就可能报错。

更稳妥的写法是：

```js
const result = response.data;

if (result.code === 0 && result.data?.token) {
  localStorage.setItem('token', result.data.token);
} else {
  console.log(result.message || '登录失败');
}
```

这里的关键是：先确认业务成功，再保存 Token。

如果你的项目已经在第 8 章那样通过响应拦截器统一返回了业务内层 `data`，登录代码会稍微不同：

```js
import http from '../utils/request';

async function login() {
  try {
    const data = await http.post('/login', {
      username: 'alice',
      password: '123456'
    });

    localStorage.setItem('token', data.token);

    console.log('登录成功');
  } catch (error) {
    console.error('登录失败：', error.message);
  }
}
```

这段代码在做什么：

它假设响应拦截器已经处理了统一响应结构，并在 `code === 0` 时直接返回 `result.data`。所以这里的 `data` 就是：

```js
{
  token: 'mock-token-123',
  userInfo: {
    id: 1,
    username: 'alice'
  }
}
```

关键逻辑是：

```js
const data = await http.post('/login', form);

localStorage.setItem('token', data.token);
```

为什么这样写：

如果拦截器已经统一处理业务响应，页面代码就不需要每次判断 `code`。但前提是团队已经明确约定：`http` 返回的是业务内层数据。

运行结果或预期现象：

登录成功后保存 Token，登录失败时进入 `catch`。

初学者容易犯的错误是没有搞清楚“拦截器返回了什么”。

如果响应拦截器写的是：

```js
return response.data;
```

那登录返回值是业务响应对象：

```js
{
  code: 0,
  message: '登录成功',
  data: {
    token: 'mock-token-123'
  }
}
```

如果响应拦截器写的是：

```js
return result.data;
```

那登录返回值才是：

```js
{
  token: 'mock-token-123'
}
```

所以项目中一定要统一返回值风格，否则登录逻辑很容易写错。

### 在请求拦截器中统一添加 Token

前面我们已经知道，访问用户资料这类接口时，需要携带 Token。

如果每个请求都手动添加：

```js
const token = localStorage.getItem('token');

await http.get('/profile', {
  headers: {
    Authorization: `Bearer ${token}`
  }
});
```

代码会非常重复。

更好的做法是放到请求拦截器中统一处理：

```js
// src/utils/request.js
import axios from 'axios';

const http = axios.create({
  baseURL: 'https://api.example.com/api',
  timeout: 5000
});

http.interceptors.request.use(
  function (config) {
    const token = localStorage.getItem('token');

    if (token) {
      config.headers.Authorization = `Bearer ${token}`;
    }

    return config;
  },
  function (error) {
    return Promise.reject(error);
  }
);

export default http;
```

这段代码在做什么：

每次通过 `http` 发送请求之前，请求拦截器都会先执行。它从 `localStorage` 中读取 Token，如果 Token 存在，就把 Token 放进请求头。

关键逻辑是：

```js
const token = localStorage.getItem('token');

if (token) {
  config.headers.Authorization = `Bearer ${token}`;
}
```

为什么这样写：

Token 可能会在登录后才出现，也可能在退出登录后被删除。把读取 Token 的逻辑写在请求拦截器中，可以保证每次请求发出前都拿到当前最新的 Token，而不是实例创建时的旧 Token。

运行结果或预期现象：

业务代码可以这样写：

```js
import http from '../utils/request';

export function getProfile() {
  return http.get('/profile');
}
```

调用 `getProfile()` 时，请求会自动携带 Token。

初学者容易犯的错误是把 Token 写死在 `axios.create()` 中：

```js
const token = localStorage.getItem('token');

const http = axios.create({
  baseURL: 'https://api.example.com/api',
  headers: {
    Authorization: `Bearer ${token}`
  }
});
```

这段代码的问题是：`token` 只会在实例创建时读取一次。如果用户后来登录、退出、重新登录，这里的 Token 可能不是最新的。

更推荐的方式是：

```js
http.interceptors.request.use(function (config) {
  const token = localStorage.getItem('token');

  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }

  return config;
});
```

另一个常见错误是没有判断 Token 是否存在：

```js
config.headers.Authorization = `Bearer ${localStorage.getItem('token')}`;
```

如果没有 Token，请求头可能变成：

```text
Authorization: Bearer null
```

或者：

```text
Authorization: Bearer undefined
```

这可能让后端误判，也会增加排查难度。

更好的写法是：

```js
const token = localStorage.getItem('token');

if (token) {
  config.headers.Authorization = `Bearer ${token}`;
}
```

也就是说：**有 Token 才加认证头，没有 Token 就不要乱加。**

### 在响应拦截器中处理 401 登录过期

Token 不是永久有效的。很多系统会让 Token 在一段时间后过期。

当 Token 过期后，用户再访问需要登录权限的接口，服务器可能返回：

```text
HTTP 状态码：401
```

或者返回业务响应：

```js
{
  code: 401,
  message: '登录已过期，请重新登录',
  data: null
}
```

具体方式取决于后端设计。

先看 HTTP 401 的处理方式：

```js
// src/utils/request.js
http.interceptors.response.use(
  function (response) {
    return response.data;
  },
  function (error) {
    if (error.response && error.response.status === 401) {
      localStorage.removeItem('token');

      console.log('登录已过期，请重新登录');

      // 在真实项目中，这里通常会跳转到登录页
      // window.location.href = '/login';
    }

    return Promise.reject(error);
  }
);
```

这段代码在做什么：

它在响应错误分支中判断 HTTP 状态码。如果状态码是 401，就删除本地 Token，并提示用户重新登录。

关键逻辑是：

```js
if (error.response && error.response.status === 401) {
  localStorage.removeItem('token');
}
```

为什么这样写：

401 通常表示未认证，也就是用户没有有效登录身份。继续保留过期 Token 没有意义，应该清理掉，并引导用户重新登录。

运行结果或预期现象：

如果接口返回 401，前端会删除本地 Token，并提示登录过期。后续可以跳转到登录页。

初学者容易犯的错误是只提示错误，但不删除过期 Token：

```js
if (error.response.status === 401) {
  alert('登录过期');
}
```

这样用户重新操作时，前端还是会继续带着旧 Token 请求，导致反复 401。

更合理的是：

```js
if (error.response && error.response.status === 401) {
  localStorage.removeItem('token');
  window.location.href = '/login';
}
```

不过在 Vue、React 这类单页应用中，更常见的是使用路由跳转，而不是直接操作 `window.location.href`。例如伪代码：

```js
router.push('/login');
```

这里不展开具体框架，因为本笔记重点是 Axios。

如果后端使用业务 `code` 表示登录过期，可以在响应成功分支中处理：

```js
http.interceptors.response.use(
  function (response) {
    const result = response.data;

    if (result.code === 0) {
      return result.data;
    }

    if (result.code === 401) {
      localStorage.removeItem('token');

      console.log('登录已过期，请重新登录');

      return Promise.reject(new Error('登录已过期，请重新登录'));
    }

    return Promise.reject(new Error(result.message || '业务处理失败'));
  },
  function (error) {
    return Promise.reject(error);
  }
);
```

这段代码在做什么：

它先判断业务 `code`。如果 `code === 0`，返回业务数据。如果 `code === 401`，说明登录过期，清除 Token，并抛出错误。

关键逻辑是：

```js
if (result.code === 401) {
  localStorage.removeItem('token');
  return Promise.reject(new Error('登录已过期，请重新登录'));
}
```

为什么这样写：

有些后端即使登录过期，也会返回 HTTP 200，只是在响应体中用业务 `code` 表示未登录。此时不会进入响应错误分支，所以要在响应成功分支中判断业务状态。

运行结果或预期现象：

如果接口返回：

```js
{
  code: 401,
  message: '登录已过期，请重新登录',
  data: null
}
```

前端会删除 Token，并让调用处进入 `catch`。

初学者容易犯的错误是只处理 HTTP 401，却忘了项目实际可能是 `200 + code=401`：

```js
function (error) {
  if (error.response.status === 401) {
    // 处理登录过期
  }
}
```

如果后端始终返回 HTTP 200，这段代码根本不会执行。

所以一定要先确认后端认证失败时的返回规范：

```text
方式一：HTTP 401
方式二：HTTP 200 + 业务 code 401
方式三：两者结合
```

Axios 处理方式要和接口规范保持一致。

### Token 存在哪里：localStorage、sessionStorage、Cookie 的简单对比

初学者经常会问：Token 到底应该存在哪里？

常见选择有三种：

|存储方式|特点|页面刷新后是否保留|浏览器关闭后是否保留|
|---|---|---|---|
|`localStorage`|使用简单，持久保存|保留|通常保留|
|`sessionStorage`|当前标签页会话级保存|保留|通常不保留|
|Cookie|可由浏览器自动携带，也可由服务器设置|取决于配置|取决于配置|

先看 `localStorage`。

```js
localStorage.setItem('token', token);

const token = localStorage.getItem('token');

localStorage.removeItem('token');
```

这段代码在做什么：

分别表示保存 Token、读取 Token、删除 Token。

关键逻辑是：

```js
localStorage.setItem('token', token);
```

为什么这样写：

`localStorage` 使用简单，刷新页面后仍然存在，适合入门示例和很多普通项目。

运行结果或预期现象：

Token 会保存在浏览器本地，除非主动删除，通常不会因为关闭页面而消失。

初学者容易犯的错误是把复杂对象直接存进去：

```js
localStorage.setItem('userInfo', {
  id: 1,
  username: 'alice'
});
```

这样保存的结果不是你想要的对象，而可能是字符串：

```text
[object Object]
```

正确写法是：

```js
localStorage.setItem('userInfo', JSON.stringify({
  id: 1,
  username: 'alice'
}));

const userInfo = JSON.parse(localStorage.getItem('userInfo'));
```

不过 Token 通常本身就是字符串，不需要 `JSON.stringify()`。

再看 `sessionStorage`。

```js
sessionStorage.setItem('token', token);

const token = sessionStorage.getItem('token');

sessionStorage.removeItem('token');
```

它的 API 和 `localStorage` 很像，但生命周期不同。`sessionStorage` 更偏“当前会话”。如果你希望用户关闭标签页后就需要重新登录，可以考虑它。

最后是 Cookie。

Cookie 的特点是：在符合条件时，浏览器可以自动把 Cookie 带到请求中。很多传统 Web 应用和一些前后端分离项目会使用 Cookie 进行身份认证。

如果后端使用 Cookie 认证，前端可能不需要手动加 `Authorization` 请求头，而是需要配置是否允许跨域携带 Cookie，例如：

```js
const http = axios.create({
  baseURL: 'https://api.example.com/api',
  withCredentials: true
});
```

这段代码在做什么：

它创建 Axios 实例，并设置 `withCredentials: true`，表示跨域请求时允许携带凭据，例如 Cookie。

关键逻辑是：

```js
withCredentials: true
```

为什么这样写：

如果后端使用 Cookie 认证，并且前端与后端不同域名，浏览器默认不会随便携带跨域 Cookie。此时可能需要前后端一起配置。

运行结果或预期现象：

请求会尝试携带 Cookie。是否成功还取决于后端 CORS、Cookie 属性、域名、安全策略等配置。

初学者容易犯的错误是把 Token 认证和 Cookie 认证混成一套。

例如后端已经要求：

```text
Authorization: Bearer token
```

前端却只设置：

```js
withCredentials: true
```

这不一定有用。`withCredentials` 主要解决 Cookie 这类凭据携带问题，不会自动帮你生成 `Authorization` 请求头。

反过来也一样，如果后端使用 Cookie Session 认证，前端却一直手动加不存在的 Token，也可能没有效果。

所以最重要的是：**先看后端认证方案，再决定前端如何存储和携带身份凭证。**

对于初学阶段，可以先用这条简化建议：

```text
普通 Token 示例：localStorage + Authorization 请求头
需要关闭页面后失效：sessionStorage
后端使用 Cookie 会话：按 Cookie 方案处理，并关注 withCredentials
```

### 退出登录时清理 Token

登录时保存 Token，退出登录时就应该清理 Token。

一个简单退出登录函数：

```js
function logout() {
  localStorage.removeItem('token');

  console.log('已退出登录');

  // 真实项目中通常还会跳转登录页
  // window.location.href = '/login';
}
```

这段代码在做什么：

它从 `localStorage` 中删除 Token，并提示用户已退出登录。

关键逻辑是：

```js
localStorage.removeItem('token');
```

为什么这样写：

退出登录后，前端不应该继续携带旧 Token 请求受保护接口。删除 Token 后，请求拦截器就无法读取到 Token，也就不会再添加认证头。

运行结果或预期现象：

退出后再请求 `/profile` 这类接口时，请求头中不会再有 `Authorization`。服务器通常会返回未登录错误。

初学者容易犯的错误是只跳转页面，不清理 Token：

```js
function logout() {
  window.location.href = '/login';
}
```

这样用户虽然回到了登录页，但 Token 仍然存在。之后如果某些逻辑继续发请求，可能仍然被服务器认为是登录状态。

更完整一点的退出逻辑可以是：

```js
function logout() {
  localStorage.removeItem('token');
  localStorage.removeItem('userInfo');

  console.log('登录信息已清理');

  window.location.href = '/login';
}
```

这段代码在做什么：

它同时清理 Token 和用户信息，然后跳转登录页。

关键逻辑是：

```js
localStorage.removeItem('token');
localStorage.removeItem('userInfo');
```

为什么这样写：

Token 是身份凭证，用户信息是登录状态相关数据。退出登录时，两者通常都要清理，避免页面显示旧用户信息。

运行结果或预期现象：

退出后本地登录状态清空，页面跳转到登录页。

如果项目有状态管理工具，例如 Vuex、Pinia、Redux、Zustand，还需要同步清理内存中的用户状态。这里先不展开，只记住一点：**退出登录不只是跳转页面，还要清理身份相关数据。**

### 初学者容易犯的安全与逻辑错误

Token 处理看起来简单，但很容易出现安全和逻辑问题。

**错误一：把用户名和密码放到 URL 中**

```js
await axios.get(`/api/login?username=alice&password=123456`);
```

这不推荐。

问题在于 URL 可能被浏览器历史、服务器日志、代理日志记录。登录应该使用 POST，并把用户名密码放在请求体中：

```js
await axios.post('/api/login', {
  username: 'alice',
  password: '123456'
});
```

这段代码在做什么：

它通过 POST 请求提交登录表单。

关键逻辑是：

```js
axios.post('/api/login', loginForm)
```

为什么这样写：

登录信息属于敏感信息，不应该暴露在 URL 查询字符串中。

运行结果或预期现象：

服务器从请求体中读取用户名和密码并校验。

**错误二：把 Token 写死在代码里**

```js
config.headers.Authorization = 'Bearer fixed-token';
```

这不推荐。

Token 应该来自登录结果，而不是写死在前端代码中。正确思路是：

```js
const token = localStorage.getItem('token');

if (token) {
  config.headers.Authorization = `Bearer ${token}`;
}
```

这段代码在做什么：

每次请求前动态读取当前 Token。

关键逻辑是：

```js
localStorage.getItem('token')
```

为什么这样写：

不同用户的 Token 不一样，同一个用户重新登录后 Token 也可能变化。写死 Token 会导致身份混乱，也存在泄露风险。

运行结果或预期现象：

当前登录用户的请求会携带当前用户的 Token。

**错误三：没有处理 Token 过期**

```js
http.interceptors.response.use(
  response => response.data,
  error => Promise.reject(error)
);
```

这段代码只把错误继续抛出，没有对 401 做处理。

更合理的是：

```js
http.interceptors.response.use(
  response => response.data,
  error => {
    if (error.response && error.response.status === 401) {
      localStorage.removeItem('token');
      console.log('登录已过期，请重新登录');
    }

    return Promise.reject(error);
  }
);
```

这段代码在做什么：

请求失败时，如果状态码是 401，就清理 Token 并提示重新登录。

关键逻辑是：

```js
error.response.status === 401
```

为什么这样写：

Token 过期后继续保留它没有意义。清理后才能让用户重新建立有效登录状态。

运行结果或预期现象：

接口返回 401 时，前端清理 Token，后续可以跳转登录页。

**错误四：登录接口也强制携带 Token**

请求拦截器通常会给所有请求加 Token：

```js
http.interceptors.request.use(function (config) {
  const token = localStorage.getItem('token');

  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }

  return config;
});
```

这在大多数情况下没问题。但有些项目要求登录接口、注册接口不携带 Token。这时可以根据 URL 做排除：

```js
http.interceptors.request.use(function (config) {
  const token = localStorage.getItem('token');
  const noAuthUrls = ['/login', '/register'];

  if (token && !noAuthUrls.includes(config.url)) {
    config.headers.Authorization = `Bearer ${token}`;
  }

  return config;
});
```

这段代码在做什么：

它定义了不需要认证的接口列表。如果当前请求地址在 `noAuthUrls` 中，就不添加 Token。

关键逻辑是：

```js
!noAuthUrls.includes(config.url)
```

为什么这样写：

不是所有接口都需要身份认证。登录、注册、验证码、公开文章等接口通常不需要 Token。

运行结果或预期现象：

请求 `/login` 和 `/register` 时不会自动添加 Token；其他接口会根据 Token 是否存在添加认证头。

初学者容易犯的错误是直接用字符串判断复杂 URL：

```js
config.url !== '/login'
```

如果真实请求地址是：

```text
/auth/login
```

或者带了 `baseURL`、查询参数，就可能判断失效。真实项目中可以根据团队规范做更稳妥的匹配，比如统一接口路径、添加自定义配置字段等。

例如：

```js
http.post('/login', form, {
  skipAuth: true
});
```

然后在拦截器中判断：

```js
http.interceptors.request.use(function (config) {
  const token = localStorage.getItem('token');

  if (token && !config.skipAuth) {
    config.headers.Authorization = `Bearer ${token}`;
  }

  return config;
});
```

这个思路更灵活，但涉及自定义配置，初学阶段先理解即可。

**错误五：认为前端保存 Token 就绝对安全**

无论 Token 存在哪里，都要有安全意识。

前端保存 Token 只是认证流程的一部分。真正的权限判断必须在服务器端完成。前端可以控制按钮是否显示、页面是否跳转，但不能代替后端权限校验。

例如，前端隐藏“删除用户”按钮：

```js
if (user.role === 'admin') {
  showDeleteButton();
}
```

这只能改善用户界面，不能作为安全保障。恶意用户仍然可能手动发请求：

```js
await axios.delete('/api/users/1');
```

所以后端必须再次判断这个 Token 对应的用户是否真的有删除权限。

初学阶段可以记住：

```text
前端负责携带 Token 和改善交互
后端负责校验 Token 和判断权限
```

### 本章小结

这一章我们把 Axios 拦截器应用到了登录认证场景中。

现在你应该理解一个常见 Token 认证流程：

```text
用户登录
  ↓
服务器返回 Token
  ↓
前端保存 Token
  ↓
请求拦截器自动携带 Token
  ↓
服务器校验 Token
  ↓
Token 无效或过期时返回 401
  ↓
响应拦截器清理 Token 并引导重新登录
```

本章最重要的几个结论是：

|结论|说明|
|---|---|
|Token 是登录后的身份凭证|后续请求通过它证明用户身份|
|登录成功后要保存 Token|常见方式是 `localStorage`、`sessionStorage` 或 Cookie|
|推荐在请求拦截器中动态读取 Token|避免使用实例创建时的旧 Token|
|401 通常表示未认证或登录过期|应清理 Token 并引导重新登录|
|Token 认证要以后端规范为准|有的项目用请求头，有的项目用 Cookie|
|前端不能代替后端做权限校验|真正安全的权限判断必须在服务器端完成|

到这里，我们已经掌握了 Axios 在真实项目中非常核心的一块能力：**统一认证请求**。

下一章会继续进入真实项目中的另一个常见问题：请求不是发出去就不用管了。有些请求太慢，有些请求已经不需要结果，有些按钮可能被重复点击。我们会学习 **超时、取消请求与重复请求处理**，让请求流程更加稳定。
## 第 10 章：超时、取消请求与重复请求处理

前面几章我们已经把 Axios 的基础请求、响应、错误处理、实例封装、拦截器和 Token 认证串了起来。

到这里，很多初学者已经能写出项目中常见的请求代码了：

```js
const users = await getUserList({
  page: 1,
  pageSize: 10
});
```

但真实项目里，请求不是“发出去就结束了”。

有些请求可能很慢，有些请求发出去后已经不需要结果了，有些按钮可能被用户连续点击，有些搜索请求可能因为返回顺序不同导致页面显示旧数据。

这一章要解决的问题是：**如何处理慢请求、无效请求和重复请求，让 Axios 请求流程更稳定。**

Axios 支持通过 `timeout` 设置请求超时时间；也支持使用 `AbortController` 取消请求。Axios 官方文档也说明，早期的 `CancelToken` API 已被弃用，新项目更推荐使用 `AbortController`。([axios-http.cn](https://www.axios-http.cn/docs/cancellation), [axios.rest](https://axios.rest/pages/advanced/cancellation))

### 为什么需要请求超时

先看一个真实场景。

用户点击“查询订单”按钮后，页面一直转圈，10 秒、20 秒、甚至 1 分钟都没有响应。用户不知道是网络慢、服务器卡住，还是系统坏了。

如果没有超时控制，请求可能会一直等待，页面体验会很差。

请求超时就是给一次请求设置最长等待时间：

```text
如果在指定时间内请求完成：正常处理响应
如果超过指定时间还没完成：认为请求失败，进入错误处理
```

在 Axios 中，可以使用 `timeout`：

```js
import axios from 'axios';

async function loadOrders() {
  try {
    const response = await axios.get('/api/orders', {
      timeout: 5000
    });

    console.log('订单数据：', response.data);
  } catch (error) {
    console.error('请求失败：', error.message);
  }
}

loadOrders();
```

这段代码在做什么：

它向 `/api/orders` 发送 GET 请求，并设置最长等待时间为 5000 毫秒，也就是 5 秒。

关键逻辑是：

```js
timeout: 5000
```

为什么这样写：

网络请求不应该无限等待。设置超时时间后，如果服务器长时间没有返回，前端可以进入错误处理逻辑，提示用户稍后重试。

运行结果或预期现象：

如果接口在 5 秒内返回，正常打印订单数据。  
如果接口超过 5 秒还没有返回，请求会失败，进入 `catch`。

初学者容易犯的错误是把单位理解错：

```js
timeout: 5
```

这不是 5 秒，而是 5 毫秒。几乎所有正常请求都会超时。

正确写法应该是：

```js
timeout: 5000
```

也就是 5 秒。

在第 7 章中，我们已经见过把 `timeout` 放到 Axios 实例里：

```js
import axios from 'axios';

const http = axios.create({
  baseURL: 'https://api.example.com/api',
  timeout: 5000
});

export default http;
```

这段代码在做什么：

它创建了一个统一请求实例，并给所有通过 `http` 发出的请求设置默认超时时间 5 秒。

关键逻辑是：

```js
timeout: 5000
```

为什么这样写：

大多数普通接口都可以使用统一超时时间，避免每个请求都重复配置。

运行结果或预期现象：

所有通过 `http.get()`、`http.post()` 等方法发出的请求，默认最多等待 5 秒。

初学者容易犯的错误是所有接口都使用同一个超时时间，但不考虑接口类型。

例如，普通列表接口 5 秒可能够用，但文件导出接口可能需要 30 秒甚至更久：

```js
export function exportOrders(params) {
  return http.get('/orders/export', {
    params,
    timeout: 30000
  });
}
```

这段代码在做什么：

它请求订单导出接口，并单独把超时时间设置为 30 秒。

关键逻辑是：

```js
timeout: 30000
```

为什么这样写：

导出文件、生成报表、上传大文件这类操作本身就可能比较慢。如果仍然使用 5 秒超时，可能会误判为请求失败。

运行结果或预期现象：

订单导出请求最多等待 30 秒，而不是使用实例默认的 5 秒。

初学者容易犯的错误是看到超时就盲目把全局超时时间调得很长：

```js
const http = axios.create({
  timeout: 120000
});
```

这会让所有请求都可能等待 2 分钟，普通页面体验会很差。

更好的方式是：

```text
普通接口使用统一默认超时
特殊慢接口单独设置更长超时
```

### 使用 `timeout` 处理慢请求

超时不仅要设置，还要处理好提示。

比如：

```js
import http from '../utils/request';

async function loadUsers() {
  try {
    const users = await http.get('/users', {
      timeout: 5000
    });

    console.log('用户列表：', users);
  } catch (error) {
    console.error('加载用户失败：', error.message);
  }
}
```

如果你的 `request.js` 响应拦截器已经统一返回业务数据，那么 `users` 可能就是最终数据。这个前提来自第 8 章的约定：拦截器返回什么，业务代码拿到什么。

为了区分超时错误，可以根据错误信息或错误码判断。Axios 超时后通常会抛出错误，错误信息可能包含 `timeout`。实际项目中，不同运行环境和版本的错误表现可能略有差异，所以不要只依赖一种判断。

一个简单写法是：

```js
async function loadUsers() {
  try {
    const users = await http.get('/users', {
      timeout: 5000
    });

    console.log('用户列表：', users);
  } catch (error) {
    if (error.code === 'ECONNABORTED') {
      console.log('请求超时，请稍后重试');
    } else {
      console.log('请求失败：', error.message);
    }
  }
}
```

这段代码在做什么：

它发送用户列表请求。如果请求超过 5 秒，就在 `catch` 中判断是否为超时错误，并给出更明确的提示。

关键逻辑是：

```js
if (error.code === 'ECONNABORTED') {
  console.log('请求超时，请稍后重试');
}
```

为什么这样写：

“请求失败”太笼统。对用户来说，“请求超时，请稍后重试”比“Request failed”更容易理解。

运行结果或预期现象：

如果接口响应慢到超过超时时间，会打印：

```text
请求超时，请稍后重试
```

初学者容易犯的错误是把超时当成服务器一定出错。

实际上，请求超时可能有很多原因：

```text
用户网络很慢
服务器压力大
接口逻辑耗时
网关超时
本地设置的 timeout 太短
```

所以排查时不能只看前端，要结合浏览器 Network 面板、后端日志、接口耗时一起判断。

如果使用第 8 章中的统一响应拦截器，也可以把超时提示集中处理：

```js
// src/utils/request.js
http.interceptors.response.use(
  function (response) {
    return response.data;
  },
  function (error) {
    if (error.code === 'ECONNABORTED') {
      console.error('请求超时，请稍后重试');
    } else if (error.response) {
      console.error('服务器返回错误：', error.response.status);
    } else if (error.request) {
      console.error('网络异常或服务器无响应');
    } else {
      console.error('请求配置异常：', error.message);
    }

    return Promise.reject(error);
  }
);
```

这段代码在做什么：

它在响应拦截器的错误分支中统一判断超时、HTTP 错误、网络错误和配置错误。

关键逻辑是：

```js
error.code === 'ECONNABORTED'
```

为什么这样写：

超时属于常见请求错误，统一放在拦截器中处理，可以避免每个页面都重复判断。

运行结果或预期现象：

请求超时时，统一打印“请求超时，请稍后重试”，同时错误继续抛给调用处。

初学者容易犯的错误是拦截器里处理完错误后，不继续抛出：

```js
function (error) {
  console.error('请求失败');

  // 忘记 return Promise.reject(error)
}
```

这样调用处的 `catch` 可能无法按预期执行。除非你明确要在拦截器中吞掉错误，否则应该写：

```js
return Promise.reject(error);
```

### 使用 `AbortController` 取消请求

超时解决的是“请求太慢”的问题。取消请求解决的是“请求已经不需要了”的问题。

例如：

- 用户离开当前页面，页面上的请求结果已经没用了。
    
- 用户在搜索框连续输入关键词，旧关键词对应的请求已经没必要返回。
    
- 用户点击“取消上传”按钮，希望主动停止上传请求。
    
- 用户快速切换 Tab，前一个 Tab 的请求不应该再更新页面。
    

Axios 支持使用 `AbortController` 取消请求。官方文档中的用法是创建 `AbortController`，把 `controller.signal` 传给请求配置，然后调用 `controller.abort()` 取消请求。([axios.rest](https://axios.rest/pages/advanced/cancellation), [axios-http.cn](https://www.axios-http.cn/docs/cancellation))

基础示例：

```js
import axios from 'axios';

const controller = new AbortController();

async function loadUsers() {
  try {
    const response = await axios.get('/api/users', {
      signal: controller.signal
    });

    console.log(response.data);
  } catch (error) {
    console.error('请求失败或已取消：', error.message);
  }
}

loadUsers();

// 某个时机取消请求
controller.abort();
```

这段代码在做什么：

它创建了一个 `AbortController`，并把 `controller.signal` 传给 Axios 请求。之后调用 `controller.abort()` 时，请求会被取消。

关键逻辑是：

```js
const controller = new AbortController();

axios.get('/api/users', {
  signal: controller.signal
});

controller.abort();
```

为什么这样写：

`AbortController` 是一种标准的取消控制方式。请求开始时把 `signal` 交给 Axios，之后就可以通过 `abort()` 通知这次请求取消。

运行结果或预期现象：

如果请求还没完成时调用 `controller.abort()`，请求会被取消，并进入 `catch`。

初学者容易犯的错误是创建了 `AbortController`，但没有把 `signal` 传给请求：

```js
const controller = new AbortController();

axios.get('/api/users');

controller.abort();
```

这段代码不会取消这个请求，因为请求根本不知道这个 `controller` 的存在。

正确写法是：

```js
axios.get('/api/users', {
  signal: controller.signal
});
```

另一个常见错误是请求已经完成后才取消：

```js
const response = await axios.get('/api/users', {
  signal: controller.signal
});

controller.abort();
```

如果请求已经完成，再调用 `abort()` 对这次请求就没有实际意义了。取消请求通常发生在请求还未完成时。

### 搜索框场景：取消上一次请求

取消请求最典型的场景之一是搜索框。

假设用户输入：

```text
a
al
ali
alic
alice
```

每输入一次都发请求。如果旧请求返回得比新请求晚，就可能出现页面显示旧结果的问题。

例如：

```text
请求 A：搜索 al，比较慢
请求 B：搜索 alice，比较快

B 先返回，页面显示 alice 结果
A 后返回，页面又被 al 结果覆盖
```

这就是请求竞态问题。解决思路之一是：每次发新搜索请求前，取消上一次还没完成的请求。

示例：

```js
import axios from 'axios';

let searchController = null;

async function searchUsers(keyword) {
  if (searchController) {
    searchController.abort();
  }

  searchController = new AbortController();

  try {
    const response = await axios.get('/api/users/search', {
      params: {
        keyword
      },
      signal: searchController.signal
    });

    console.log('搜索结果：', response.data);
  } catch (error) {
    if (error.name === 'CanceledError' || error.code === 'ERR_CANCELED') {
      console.log('上一次搜索请求已取消');
      return;
    }

    console.error('搜索失败：', error.message);
  }
}
```

这段代码在做什么：

它用 `searchController` 保存当前搜索请求的控制器。每次新的搜索开始前，如果上一次请求还存在，就先调用 `abort()` 取消。然后创建新的 `AbortController`，发送新的搜索请求。

关键逻辑是：

```js
if (searchController) {
  searchController.abort();
}

searchController = new AbortController();
```

以及：

```js
signal: searchController.signal
```

为什么这样写：

搜索场景中，用户通常只关心最新关键词的结果。旧关键词的请求即使返回了，也没有展示价值。取消旧请求可以减少无效请求，也能避免旧结果覆盖新结果。

运行结果或预期现象：

当用户快速输入多个关键词时，前面的搜索请求会被取消，最后只处理最新关键词对应的结果。

初学者容易犯的错误是只发新请求，不处理旧请求：

```js
async function searchUsers(keyword) {
  const response = await axios.get('/api/users/search', {
    params: {
      keyword
    }
  });

  console.log(response.data);
}
```

这段代码在网络很快时看不出问题，但在网络波动时可能出现旧结果覆盖新结果。

另一个常见错误是把取消请求当成真正的异常提示给用户：

```js
catch (error) {
  alert('搜索失败');
}
```

如果请求是被主动取消的，不应该提示“搜索失败”。取消是预期行为。

更好的写法是：

```js
catch (error) {
  if (error.code === 'ERR_CANCELED') {
    return;
  }

  alert('搜索失败，请稍后重试');
}
```

这里的核心思路是：**主动取消和异常失败要区分处理。**

### 页面切换场景：组件卸载时取消请求

在前端框架中，另一个常见场景是页面切换。

假设用户进入用户详情页，请求还没返回，就切换到了其他页面。旧页面已经不显示了，但请求稍后返回后，代码还试图更新旧页面状态，就可能产生问题。

在框架里，这类问题经常表现为：

```text
组件已经卸载
请求后来返回
代码仍然试图 setState 或更新响应式数据
```

虽然不同框架写法不同，但 Axios 取消请求的核心思路一样：**进入页面时创建 controller，离开页面时 abort。**

用普通函数模拟：

```js
import axios from 'axios';

function createUserPage() {
  const controller = new AbortController();

  async function loadUserDetail(id) {
    try {
      const response = await axios.get(`/api/users/${id}`, {
        signal: controller.signal
      });

      console.log('用户详情：', response.data);
    } catch (error) {
      if (error.code === 'ERR_CANCELED') {
        console.log('页面已离开，请求取消');
        return;
      }

      console.error('加载用户详情失败：', error.message);
    }
  }

  function destroyPage() {
    controller.abort();
  }

  return {
    loadUserDetail,
    destroyPage
  };
}

const userPage = createUserPage();

userPage.loadUserDetail(1);

// 模拟用户离开页面
userPage.destroyPage();
```

这段代码在做什么：

`createUserPage()` 创建页面逻辑时，同时创建一个 `AbortController`。请求用户详情时传入 `signal`。当页面销毁时，调用 `destroyPage()`，内部执行 `controller.abort()` 取消请求。

关键逻辑是：

```js
const controller = new AbortController();

signal: controller.signal

controller.abort();
```

为什么这样写：

页面已经离开时，旧请求的结果通常不应该再更新页面。取消请求可以减少无效处理，也能避免状态更新到已经不存在的页面上。

运行结果或预期现象：

如果请求未完成时页面销毁，请求会被取消，并打印：

```text
页面已离开，请求取消
```

初学者容易犯的错误是只在页面加载时发请求，不考虑页面离开：

```js
async function loadUserDetail(id) {
  const response = await axios.get(`/api/users/${id}`);

  updatePage(response.data);
}
```

这在简单页面里可能没问题，但在复杂应用中，页面切换很快时容易产生状态更新问题。

在 React 中，这个思路通常放在 `useEffect` 的清理函数里；在 Vue 中，通常放在组件卸载相关生命周期里。这里不展开具体框架语法，只要先掌握 Axios 层面的取消机制即可。

### 重复提交与重复请求的处理思路

取消请求解决的是“旧请求不需要了”。但还有一种常见问题：用户重复点击按钮。

例如用户点击“提交订单”按钮，网络比较慢，于是连续点了三次。结果可能发出三次订单提交请求。

这种问题不一定适合直接用取消请求解决。

因为提交订单、支付、删除数据这类操作，已经发出的请求可能已经被服务器处理了。前端取消请求只代表“不再等待结果”，不一定代表服务器没有执行。

所以对于“提交类请求”，更常见的处理方式是：**按钮防重复提交**。

```js
import http from '../utils/request';

let submitting = false;

async function submitOrder(orderForm) {
  if (submitting) {
    return;
  }

  submitting = true;

  try {
    const result = await http.post('/orders', orderForm);

    console.log('提交成功：', result);
  } catch (error) {
    console.error('提交失败：', error.message);
  } finally {
    submitting = false;
  }
}
```

这段代码在做什么：

它使用 `submitting` 变量表示当前是否正在提交。如果已经在提交中，后续点击直接忽略。请求完成后，无论成功还是失败，都在 `finally` 中恢复状态。

关键逻辑是：

```js
if (submitting) {
  return;
}

submitting = true;
```

以及：

```js
finally {
  submitting = false;
}
```

为什么这样写：

提交类操作通常不希望重复发送。通过提交状态控制，可以防止用户短时间内多次触发同一个请求。

运行结果或预期现象：

用户第一次点击会发送请求。请求未完成时再次点击，不会重复提交。请求完成后，按钮可以再次提交。

初学者容易犯的错误是只在成功时恢复状态：

```js
try {
  submitting = true;

  await http.post('/orders', orderForm);

  submitting = false;
} catch (error) {
  console.error(error);
}
```

如果请求失败，`submitting` 可能一直是 `true`，按钮就再也不能提交了。

正确写法是放到 `finally`：

```js
try {
  submitting = true;

  await http.post('/orders', orderForm);
} catch (error) {
  console.error(error);
} finally {
  submitting = false;
}
```

`finally` 的作用是：无论成功还是失败，最后都会执行。

还可以配合按钮禁用：

```html
<button id="submitBtn">提交订单</button>
```

```js
const submitBtn = document.querySelector('#submitBtn');

let submitting = false;

async function handleSubmit() {
  if (submitting) {
    return;
  }

  submitting = true;
  submitBtn.disabled = true;
  submitBtn.textContent = '提交中...';

  try {
    await http.post('/orders', {
      productId: 1,
      count: 2
    });

    console.log('提交成功');
  } catch (error) {
    console.error('提交失败：', error.message);
  } finally {
    submitting = false;
    submitBtn.disabled = false;
    submitBtn.textContent = '提交订单';
  }
}

submitBtn.addEventListener('click', handleSubmit);
```

这段代码在做什么：

点击按钮后，按钮会进入禁用状态并显示“提交中...”。请求完成后，按钮恢复可点击状态。

关键逻辑是：

```js
submitBtn.disabled = true;
```

以及：

```js
submitBtn.disabled = false;
```

为什么这样写：

除了用变量阻止重复提交，也应该在界面上给用户反馈。按钮禁用能明确告诉用户“请求正在处理中”。

运行结果或预期现象：

请求过程中按钮不可重复点击，请求结束后恢复正常。

初学者容易犯的错误是只做前端防重复，却以为这样就绝对安全。

前端防重复只能改善用户体验，不能完全防止重复提交。恶意用户仍然可以绕过前端限制直接调用接口。因此，重要业务还需要后端做幂等处理，例如订单号、请求唯一 ID、服务端状态校验等。

可以这样理解：

```text
前端：减少误操作和重复点击
后端：保证业务最终不会重复执行
```

### 自动取消重复请求的简单实现

有些场景中，我们希望同一个请求如果还没完成，就不要重复发，或者新请求发出前先取消旧请求。

比如：

```text
GET /api/users?page=1
```

如果短时间内重复触发多次，可以取消上一次相同请求。

下面写一个简单版本，帮助理解思路。它不追求覆盖所有复杂情况，只适合入门学习。

```js
// src/utils/request.js
import axios from 'axios';

const http = axios.create({
  baseURL: 'https://api.example.com/api',
  timeout: 5000
});

const pendingRequests = new Map();

function getRequestKey(config) {
  const method = config.method || 'get';
  const url = config.url || '';
  const params = JSON.stringify(config.params || {});
  const data = JSON.stringify(config.data || {});

  return [method, url, params, data].join('&');
}

http.interceptors.request.use(function (config) {
  const requestKey = getRequestKey(config);

  if (pendingRequests.has(requestKey)) {
    const controller = pendingRequests.get(requestKey);

    controller.abort();

    pendingRequests.delete(requestKey);
  }

  const controller = new AbortController();

  config.signal = controller.signal;
  pendingRequests.set(requestKey, controller);

  return config;
});

http.interceptors.response.use(
  function (response) {
    const requestKey = getRequestKey(response.config);

    pendingRequests.delete(requestKey);

    return response.data;
  },
  function (error) {
    if (error.config) {
      const requestKey = getRequestKey(error.config);

      pendingRequests.delete(requestKey);
    }

    return Promise.reject(error);
  }
);

export default http;
```

这段代码在做什么：

它使用 `pendingRequests` 保存正在进行中的请求。请求发出前，根据请求方法、地址、参数和请求体生成一个唯一 key。如果发现相同 key 的请求还没完成，就取消旧请求，然后保存新请求。请求成功或失败后，从 `pendingRequests` 中删除对应记录。

关键逻辑是：

```js
const pendingRequests = new Map();
```

```js
if (pendingRequests.has(requestKey)) {
  const controller = pendingRequests.get(requestKey);

  controller.abort();
}
```

```js
config.signal = controller.signal;
pendingRequests.set(requestKey, controller);
```

为什么这样写：

`Map` 适合保存“请求标识”和“取消控制器”的对应关系。请求开始时登记，请求结束时删除。遇到重复请求时，可以找到旧请求并取消。

运行结果或预期现象：

如果短时间内重复发送相同请求，前一个未完成请求会被取消，只保留最新请求。

初学者容易犯的错误是只添加，不删除：

```js
pendingRequests.set(requestKey, controller);
```

如果请求结束后不删除，`pendingRequests` 会越来越大，也会错误地认为很多已经完成的请求仍然在进行中。

所以成功和失败都要清理：

```js
pendingRequests.delete(requestKey);
```

另一个常见问题是请求 key 设计得太简单：

```js
return config.url;
```

如果只用 URL 作为 key，那么下面两个请求会被误认为相同：

```js
http.get('/users', {
  params: {
    page: 1
  }
});

http.get('/users', {
  params: {
    page: 2
  }
});
```

它们 URL 路径一样，但查询参数不同，实际不是同一个请求。

更合理的 key 至少包含：

```text
method
url
params
data
```

不过这只是入门版。真实项目里还要考虑参数序列化顺序、文件上传、FormData、是否允许某些接口重复请求等问题。

### 什么时候取消，什么时候不取消

学会取消请求之后，初学者容易走向另一个极端：什么请求都想取消。

但不是所有请求都适合取消。

可以参考下面的判断：

|场景|是否适合取消|原因|
|---|---|---|
|搜索建议|适合|只关心最新关键词|
|页面切换时的列表请求|适合|页面已离开，旧结果没意义|
|Tab 快速切换请求|适合|只展示当前 Tab 数据|
|文件上传|适合提供取消按钮|用户可能主动取消|
|登录请求|一般不需要自动取消|通常是一次明确操作|
|提交订单|不建议简单取消代替防重复|服务器可能已经处理|
|支付请求|不建议随意取消|涉及重要业务状态|
|删除数据|不建议只靠取消处理|需要后端确认结果|

核心原则是：

```text
查询类请求：可以根据场景取消旧请求
提交类请求：优先防重复提交，并依赖后端保证幂等
```

看一个搜索请求，适合取消：

```js
let controller = null;

async function search(keyword) {
  if (controller) {
    controller.abort();
  }

  controller = new AbortController();

  const response = await http.get('/search', {
    params: {
      keyword
    },
    signal: controller.signal
  });

  return response;
}
```

这段代码在做什么：

每次搜索前取消上一次搜索请求，只保留最新关键词请求。

关键逻辑是：

```js
controller.abort();
```

为什么这样写：

搜索结果只和最新输入有关，旧请求没有继续处理的价值。

运行结果或预期现象：

快速输入时，只保留最后一次请求结果。

再看提交订单，不建议简单用取消请求解决重复提交：

```js
const controller = new AbortController();

await http.post('/orders', orderForm, {
  signal: controller.signal
});

controller.abort();
```

这段代码的问题是：即使前端取消等待，服务器可能已经创建了订单。用户界面上看起来取消了，但后端业务可能已经发生。

更适合的是：

```js
let submitting = false;

async function submitOrder(orderForm) {
  if (submitting) {
    return;
  }

  submitting = true;

  try {
    await http.post('/orders', orderForm);
  } finally {
    submitting = false;
  }
}
```

同时后端也应该用订单号、请求 ID 或业务状态防止重复创建。

### 本章小结

这一章我们从“请求发出去后如何管理”出发，学习了三个重要能力：

```text
超时：请求太慢时，不要无限等待
取消：请求不再需要时，主动终止
防重复：避免同一操作短时间内多次触发
```

本章最重要的几个结论是：

|能力|解决的问题|常用方式|
|---|---|---|
|`timeout`|请求等待太久|设置毫秒级超时时间|
|`AbortController`|请求结果已经不需要|传入 `signal`，调用 `abort()`|
|搜索请求取消|旧结果覆盖新结果|新请求开始前取消旧请求|
|页面离开取消|避免旧请求更新旧页面|页面卸载时调用 `abort()`|
|防重复提交|避免按钮连续点击|`submitting` 状态 + 按钮禁用|
|重复请求管理|避免相同请求并发|`Map` 保存 pending 请求|

也要记住一个关键区别：

```text
查询类请求：旧请求没价值时，可以取消
提交类请求：不要只靠取消，要做防重复和后端幂等
```

到这里，我们已经把 Axios 请求的稳定性向前推进了一步：不仅会发请求，还知道什么时候该等待、什么时候该取消、什么时候要防止重复。

下一章会继续进入真实项目中的高频场景：**表单、文件上传与常见数据格式**。那一章会把 JSON、普通表单、`multipart/form-data`、上传进度、下载进度和 `Content-Type` 常见错误讲清楚。
## 第 11 章：表单、文件上传与常见数据格式

前面几章我们已经能比较完整地管理一次请求：知道怎么配置实例、怎么加 Token、怎么处理错误、怎么设置超时和取消请求。

这一章进入一个非常常见、也很容易让初学者混乱的话题：**请求数据格式**。

在真实项目里，请求不总是简单的 JSON。你可能会遇到：

```text
普通 JSON 提交
登录表单提交
传统表单格式 application/x-www-form-urlencoded
文件上传 multipart/form-data
上传进度
下载进度
Content-Type 不匹配导致后端收不到参数
```

这一章重点解决的问题是：**不同数据格式分别适合什么场景，Axios 中应该怎么写，为什么后端有时会说“参数没收到”。**

Axios 默认会把 JavaScript 对象序列化为 JSON；如果需要发送 `application/x-www-form-urlencoded`，可以使用 `URLSearchParams`、`qs` 等方式；如果发送 `multipart/form-data`，常见方式是使用 `FormData`，Axios 也提供了 multipart 相关能力。([axios-http.cn](https://www.axios-http.cn/docs/urlencoded?utm_source=chatgpt.com "请求体编码 | Axios中文文档 | Axios中文网"))

### JSON 请求体

JSON 是现代前后端分离项目中最常见的数据格式。

我们前面一直写的这种代码，通常就是 JSON 请求：

```js
import http from '../utils/request';

async function createUser() {
  const result = await http.post('/users', {
    name: 'Alice',
    age: 18,
    email: 'alice@example.com'
  });

  console.log('创建结果：', result);
}

createUser();
```

这段代码在做什么：

它向 `/users` 发送 POST 请求，并提交一个 JavaScript 对象。Axios 默认会把这个对象作为请求体发送，通常以 JSON 格式提交给服务器。

关键逻辑是：

```js
http.post('/users', {
  name: 'Alice',
  age: 18,
  email: 'alice@example.com'
})
```

为什么这样写：

创建用户、提交订单、保存文章、更新资料这类接口，通常都适合用 JSON。JSON 能表达对象、数组、数字、字符串、布尔值等结构，非常适合现代 API。

运行结果或预期现象：

后端如果按 JSON 解析请求体，通常会收到类似：

```json
{
  "name": "Alice",
  "age": 18,
  "email": "alice@example.com"
}
```

服务器处理成功后，可能返回：

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "id": 101,
    "name": "Alice",
    "age": 18,
    "email": "alice@example.com"
  }
}
```

如果你的第 8 章响应拦截器已经统一返回了业务内层 `data`，那么页面里拿到的 `result` 可能就是：

```js
{
  id: 101,
  name: 'Alice',
  age: 18,
  email: 'alice@example.com'
}
```

初学者容易犯的错误是手动 `JSON.stringify()`，但又没有必要：

```js
await http.post('/users', JSON.stringify({
  name: 'Alice',
  age: 18
}));
```

这段代码不一定错，但在大多数普通 JSON 请求中没有必要。Axios 默认就能处理普通 JavaScript 对象。更推荐先写成：

```js
await http.post('/users', {
  name: 'Alice',
  age: 18
});
```

另一个常见错误是请求体结构和后端约定不一致。

后端期望收到：

```json
{
  "name": "Alice",
  "age": 18
}
```

前端却写成：

```js
await http.post('/users', {
  data: {
    name: 'Alice',
    age: 18
  }
});
```

这样后端收到的是：

```json
{
  "data": {
    "name": "Alice",
    "age": 18
  }
}
```

如果后端没有按这个结构解析，就会出现“参数没收到”。

正确写法应该以接口文档为准。如果后端要求直接传 `name` 和 `age`，就不要多包一层 `data`：

```js
await http.post('/users', {
  name: 'Alice',
  age: 18
});
```

这里要特别注意：Axios 请求配置里的 `data` 和业务请求体里的 `data` 不是一回事。

配置对象写法中：

```js
await http({
  method: 'post',
  url: '/users',
  data: {
    name: 'Alice',
    age: 18
  }
});
```

这里的 `data` 是 Axios 配置项，表示请求体。

但方法别名写法中：

```js
await http.post('/users', {
  name: 'Alice',
  age: 18
});
```

第二个参数本身就是请求体数据。

### `application/x-www-form-urlencoded`

`application/x-www-form-urlencoded` 是一种传统表单编码格式。

它长得像 URL 查询字符串：

```text
username=alice&password=123456
```

和 JSON 相比，它不是：

```json
{
  "username": "alice",
  "password": "123456"
}
```

而是更接近：

```text
username=alice&password=123456
```

有些老系统、传统后端框架、OAuth 接口、支付接口、网关接口，可能会要求这种格式。

Axios 官方文档说明，默认情况下 Axios 会把 JavaScript 对象序列化为 JSON；如果要以 `application/x-www-form-urlencoded` 格式发送，可以使用 `URLSearchParams`，也可以使用 `qs` 等工具处理更复杂对象。([axios-http.cn](https://www.axios-http.cn/docs/urlencoded?utm_source=chatgpt.com "请求体编码 | Axios中文文档 | Axios中文网"))

先看 `URLSearchParams` 写法：

```js
import http from '../utils/request';

async function login() {
  const params = new URLSearchParams();

  params.append('username', 'alice');
  params.append('password', '123456');

  const result = await http.post('/login', params, {
    headers: {
      'Content-Type': 'application/x-www-form-urlencoded'
    }
  });

  console.log('登录结果：', result);
}

login();
```

这段代码在做什么：

它创建了一个 `URLSearchParams` 对象，把用户名和密码以键值对形式追加进去，然后用 POST 请求提交给服务器，并设置 `Content-Type` 为 `application/x-www-form-urlencoded`。

关键逻辑是：

```js
const params = new URLSearchParams();

params.append('username', 'alice');
params.append('password', '123456');
```

以及：

```js
headers: {
  'Content-Type': 'application/x-www-form-urlencoded'
}
```

为什么这样写：

如果后端明确要求 `application/x-www-form-urlencoded`，前端就不能随便提交 JSON。`URLSearchParams` 能把数据组织成传统表单格式。

运行结果或预期现象：

请求体大致会变成：

```text
username=alice&password=123456
```

后端如果按 urlencoded 格式解析，就能读取到 `username` 和 `password`。

初学者容易犯的错误是只设置请求头，但仍然随便传对象：

```js
await http.post('/login', {
  username: 'alice',
  password: '123456'
}, {
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded'
  }
});
```

在较新的 Axios 中，当请求头设置为 `application/x-www-form-urlencoded` 时，Axios 支持自动序列化普通对象；但在项目协作和兼容不同后端时，初学者最好先明确知道自己到底发出去的是什么格式。对于复杂嵌套对象，官方文档也提到可以使用 `qs` 这类库。([axios-http.cn](https://www.axios-http.cn/docs/urlencoded?utm_source=chatgpt.com "请求体编码 | Axios中文文档 | Axios中文网"))

如果使用 `qs`：

```js
import qs from 'qs';
import http from '../utils/request';

async function login() {
  const data = {
    username: 'alice',
    password: '123456'
  };

  const result = await http.post('/login', qs.stringify(data), {
    headers: {
      'Content-Type': 'application/x-www-form-urlencoded'
    }
  });

  console.log('登录结果：', result);
}

login();
```

这段代码在做什么：

它使用 `qs.stringify()` 把对象转换成 urlencoded 字符串，再发送给服务器。

关键逻辑是：

```js
qs.stringify(data)
```

为什么这样写：

对于一些复杂对象或需要兼容特定后端解析方式的场景，`qs` 比手写字符串更稳定。

运行结果或预期现象：

请求体大致是：

```text
username=alice&password=123456
```

初学者容易犯的错误是把 `params` 和 urlencoded 请求体混淆。

```js
await http.post('/login', null, {
  params: {
    username: 'alice',
    password: '123456'
  }
});
```

这段代码会把参数放到 URL 上：

```text
/login?username=alice&password=123456
```

而不是放到请求体里。

如果后端要求的是 urlencoded 请求体，应该写成：

```js
const params = new URLSearchParams();

params.append('username', 'alice');
params.append('password', '123456');

await http.post('/login', params, {
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded'
  }
});
```

这一点要和第 4 章联系起来理解：

```text
params：URL 查询参数
data：请求体数据
application/x-www-form-urlencoded：请求体的一种编码格式
```

### `multipart/form-data` 与文件上传

文件上传通常使用 `multipart/form-data`。

普通 JSON 不适合直接上传文件。上传头像、上传附件、上传 Excel、上传图片、上传视频时，最常见的做法是使用 `FormData`。

Axios 官方 multipart 文档展示了使用 `FormData` 追加字段和文件后发送请求的方式；文档也说明，Axios 支持 `multipart/form-data`，并在较新版本中提供了自动序列化和 `postForm` 等能力。([axios-http.cn](https://www.axios-http.cn/docs/multipart?utm_source=chatgpt.com "Multipart 实体请求 | Axios中文文档 | Axios中文网"))

先看一个普通 HTML 文件上传示例：

```html
<input type="file" id="avatarInput" />
<button id="uploadBtn">上传头像</button>
```

```js
import http from '../utils/request';

const avatarInput = document.querySelector('#avatarInput');
const uploadBtn = document.querySelector('#uploadBtn');

uploadBtn.addEventListener('click', async function () {
  const file = avatarInput.files[0];

  if (!file) {
    console.log('请先选择文件');
    return;
  }

  const formData = new FormData();

  formData.append('avatar', file);

  try {
    const result = await http.post('/upload/avatar', formData);

    console.log('上传成功：', result);
  } catch (error) {
    console.error('上传失败：', error.message);
  }
});
```

这段代码在做什么：

用户选择文件后，代码从 `avatarInput.files[0]` 中取出第一个文件。然后创建 `FormData`，把文件以 `avatar` 字段名追加进去，最后通过 POST 请求提交给服务器。

关键逻辑是：

```js
const file = avatarInput.files[0];

const formData = new FormData();

formData.append('avatar', file);
```

为什么这样写：

`FormData` 可以同时携带普通字段和文件字段。浏览器会按照 `multipart/form-data` 的方式组织请求体，后端可以用对应的文件上传中间件或解析器读取文件。

运行结果或预期现象：

后端会收到一个名为 `avatar` 的文件字段。如果上传成功，可能返回文件访问地址：

```json
{
  "code": 0,
  "message": "上传成功",
  "data": {
    "url": "https://cdn.example.com/avatar/alice.png"
  }
}
```

如果响应拦截器返回业务内层 `data`，前端拿到的可能是：

```js
{
  url: 'https://cdn.example.com/avatar/alice.png'
}
```

初学者容易犯的错误是把文件对象放到普通 JSON 里：

```js
await http.post('/upload/avatar', {
  avatar: file
});
```

这不一定能按后端期望上传文件。文件上传通常应该使用 `FormData`：

```js
const formData = new FormData();

formData.append('avatar', file);

await http.post('/upload/avatar', formData);
```

另一个常见错误是字段名和后端不一致。

前端写：

```js
formData.append('file', file);
```

后端却要求字段名叫：

```text
avatar
```

那后端可能会说“没有收到文件”。

正确写法应该和接口文档一致：

```js
formData.append('avatar', file);
```

如果同时上传文件和普通字段，也可以这样写：

```js
const formData = new FormData();

formData.append('avatar', file);
formData.append('nickname', 'Alice');
formData.append('description', '这是我的头像');

await http.post('/upload/profile', formData);
```

这段代码在做什么：

它同时上传头像文件和用户昵称、描述信息。

关键逻辑是：

```js
formData.append('avatar', file);
formData.append('nickname', 'Alice');
```

为什么这样写：

`multipart/form-data` 不只能传文件，也能传普通字段。头像上传、身份证上传、附件上传等场景经常需要文件和其他字段一起提交。

运行结果或预期现象：

后端可以读取到文件字段 `avatar`，也可以读取到普通字段 `nickname` 和 `description`。

初学者容易犯的错误是手动设置错误的 `Content-Type`。

很多时候，使用 `FormData` 上传时，可以先不手动写：

```js
headers: {
  'Content-Type': 'multipart/form-data'
}
```

原因是浏览器在发送 `FormData` 时会自动生成包含边界信息的 `Content-Type`。如果手动写错，可能导致后端无法解析。初学阶段可以先记住：**使用浏览器原生 `FormData` 时，优先让浏览器和 Axios 处理请求头，不要乱手写边界。**

如果你的团队或接口文档明确要求写，也应该保证测试通过：

```js
await http.post('/upload/avatar', formData, {
  headers: {
    'Content-Type': 'multipart/form-data'
  }
});
```

但如果出现“后端收不到文件”，要把 `Content-Type`、字段名、后端解析器一起检查。

### 上传多个文件

多个文件上传也很常见，比如上传多张图片。

HTML：

```html
<input type="file" id="imageInput" multiple />
<button id="uploadImagesBtn">上传图片</button>
```

JavaScript：

```js
import http from '../utils/request';

const imageInput = document.querySelector('#imageInput');
const uploadImagesBtn = document.querySelector('#uploadImagesBtn');

uploadImagesBtn.addEventListener('click', async function () {
  const files = imageInput.files;

  if (!files.length) {
    console.log('请先选择图片');
    return;
  }

  const formData = new FormData();

  Array.from(files).forEach(function (file) {
    formData.append('images', file);
  });

  try {
    const result = await http.post('/upload/images', formData);

    console.log('上传成功：', result);
  } catch (error) {
    console.error('上传失败：', error.message);
  }
});
```

这段代码在做什么：

它允许用户选择多个文件。代码把 `FileList` 转成数组，然后逐个把文件追加到 `FormData` 中，字段名都叫 `images`。

关键逻辑是：

```js
Array.from(files).forEach(function (file) {
  formData.append('images', file);
});
```

为什么这样写：

多文件上传时，后端通常会按照相同字段名接收多个文件，例如 `images`。具体字段名和接收方式要看后端接口文档。

运行结果或预期现象：

后端会收到多个名为 `images` 的文件字段，并保存这些图片。

初学者容易犯的错误是直接把 `FileList` 当成单个文件：

```js
formData.append('images', imageInput.files);
```

`imageInput.files` 是一个类数组对象，不是单个文件。更常见的写法是遍历：

```js
Array.from(imageInput.files).forEach(file => {
  formData.append('images', file);
});
```

还有一种常见字段名写法是：

```js
formData.append('images[]', file);
```

到底用 `images` 还是 `images[]`，取决于后端如何解析。不要凭感觉写，应该看接口文档或和后端约定。

### 上传进度与下载进度

上传大文件时，如果页面没有任何反馈，用户会不知道请求是否还在进行。

这时可以使用上传进度。

Axios 的请求配置中可以使用 `onUploadProgress` 监听上传进度；下载大文件时也可以使用 `onDownloadProgress` 监听下载进度。它们都属于请求配置项，常用于显示进度条。([axios-http.cn](https://www.axios-http.cn/docs/req_config?utm_source=chatgpt.com "请求配置 | Axios中文文档 | Axios中文网"))

先看上传进度：

```html
<input type="file" id="fileInput" />
<button id="uploadBtn">上传文件</button>
<progress id="uploadProgress" value="0" max="100"></progress>
<span id="uploadText">0%</span>
```

```js
import http from '../utils/request';

const fileInput = document.querySelector('#fileInput');
const uploadBtn = document.querySelector('#uploadBtn');
const uploadProgress = document.querySelector('#uploadProgress');
const uploadText = document.querySelector('#uploadText');

uploadBtn.addEventListener('click', async function () {
  const file = fileInput.files[0];

  if (!file) {
    console.log('请先选择文件');
    return;
  }

  const formData = new FormData();

  formData.append('file', file);

  try {
    const result = await http.post('/upload/file', formData, {
      onUploadProgress: function (progressEvent) {
        if (!progressEvent.total) {
          return;
        }

        const percent = Math.round(
          (progressEvent.loaded * 100) / progressEvent.total
        );

        uploadProgress.value = percent;
        uploadText.textContent = `${percent}%`;
      }
    });

    console.log('上传成功：', result);
  } catch (error) {
    console.error('上传失败：', error.message);
  }
});
```

这段代码在做什么：

它上传用户选择的文件，并通过 `onUploadProgress` 获取上传进度。每次进度变化时，代码计算已上传比例，然后更新 `<progress>` 和文字百分比。

关键逻辑是：

```js
onUploadProgress: function (progressEvent) {
  const percent = Math.round(
    (progressEvent.loaded * 100) / progressEvent.total
  );
}
```

其中：

```text
progressEvent.loaded：已经上传的字节数
progressEvent.total：总字节数
```

为什么这样写：

文件上传可能需要几秒甚至几分钟。进度条能让用户知道上传正在进行，而不是误以为页面卡住。

运行结果或预期现象：

选择文件并点击上传后，进度条会从 0% 逐渐变到 100%。上传完成后，控制台打印上传结果。

初学者容易犯的错误是没有判断 `progressEvent.total`：

```js
const percent = Math.round(
  (progressEvent.loaded * 100) / progressEvent.total
);
```

如果某些情况下 `total` 不存在或为 0，计算结果可能异常。更稳妥的写法是：

```js
if (!progressEvent.total) {
  return;
}
```

再看下载进度：

```js
import http from '../utils/request';

async function downloadReport() {
  try {
    const data = await http.get('/reports/monthly', {
      responseType: 'blob',
      onDownloadProgress: function (progressEvent) {
        if (!progressEvent.total) {
          return;
        }

        const percent = Math.round(
          (progressEvent.loaded * 100) / progressEvent.total
        );

        console.log(`下载进度：${percent}%`);
      }
    });

    console.log('下载完成：', data);
  } catch (error) {
    console.error('下载失败：', error.message);
  }
}

downloadReport();
```

这段代码在做什么：

它请求一个报表文件，并设置 `responseType: 'blob'`，表示希望以二进制 Blob 的形式接收响应。同时通过 `onDownloadProgress` 监听下载进度。

关键逻辑是：

```js
responseType: 'blob'
```

以及：

```js
onDownloadProgress: function (progressEvent) {
  // 计算下载百分比
}
```

为什么这样写：

下载 Excel、PDF、图片、压缩包等文件时，不能总是按普通 JSON 处理。`blob` 更适合浏览器里的文件下载场景。

运行结果或预期现象：

控制台会打印下载进度。请求完成后，拿到 Blob 数据。

初学者容易犯的错误是下载文件时仍然按 JSON 处理：

```js
const result = await http.get('/reports/monthly');

console.log(result.data);
```

如果接口返回的是文件流，这种处理方式可能不符合预期。通常要根据接口设置：

```js
responseType: 'blob'
```

不过还要注意第 8 章的响应拦截器。如果响应拦截器强制做：

```js
return response.data;
```

那文件下载时业务代码拿到的是 Blob 本身，这可能是你想要的。但如果响应拦截器强制判断：

```js
if (result.code === 0) {
  return result.data;
}
```

那文件下载可能会出问题，因为 Blob 没有 `code` 字段。

因此，文件下载或上传接口有时需要在拦截器中做特殊处理。例如：

```js
http.interceptors.response.use(
  function (response) {
    if (response.config.responseType === 'blob') {
      return response.data;
    }

    const result = response.data;

    if (result.code === 0) {
      return result.data;
    }

    return Promise.reject(new Error(result.message || '业务处理失败'));
  },
  function (error) {
    return Promise.reject(error);
  }
);
```

这段代码在做什么：

它先判断当前请求是否是 `blob` 响应。如果是，就直接返回 `response.data`，不再按统一业务结构处理。

关键逻辑是：

```js
if (response.config.responseType === 'blob') {
  return response.data;
}
```

为什么这样写：

文件下载接口返回的不是普通 JSON，不能用 `code/message/data` 结构去解析。拦截器要给这类接口留出口。

运行结果或预期现象：

普通接口仍然按业务 `code` 处理；文件下载接口直接返回 Blob。

初学者容易犯的错误是封装过度，导致所有响应都被当成 JSON 业务对象处理。拦截器越强，越要注意特殊接口。

### 常见 Content-Type 错误

`Content-Type` 表示请求体的数据格式。很多“后端收不到参数”的问题，其实都和它有关。

常见类型可以先这样理解：

|Content-Type|数据长相|常见场景|
|---|---|---|
|`application/json`|`{"name":"Alice"}`|现代 API、提交对象|
|`application/x-www-form-urlencoded`|`name=Alice&age=18`|传统表单、部分网关接口|
|`multipart/form-data`|多段表单数据|文件上传|
|不设置或自动设置|由 Axios / 浏览器推断|普通 JSON、FormData 场景|

**错误一：后端要 JSON，前端发了 urlencoded**

后端期望：

```json
{
  "username": "alice",
  "password": "123456"
}
```

前端却写：

```js
const params = new URLSearchParams();

params.append('username', 'alice');
params.append('password', '123456');

await http.post('/login', params);
```

这会发送 urlencoded 风格的数据。后端如果只按 JSON 解析，就可能拿不到。

正确写法是：

```js
await http.post('/login', {
  username: 'alice',
  password: '123456'
});
```

这段代码在做什么：

它发送普通 JSON 请求体。

关键逻辑是：

```js
http.post('/login', loginForm)
```

为什么这样写：

后端要 JSON，前端就应该提交对象并让 Axios 按 JSON 处理。

运行结果或预期现象：

后端可以从 JSON 请求体中读取用户名和密码。

**错误二：后端要 urlencoded，前端发了 JSON**

后端期望：

```text
username=alice&password=123456
```

前端却写：

```js
await http.post('/login', {
  username: 'alice',
  password: '123456'
});
```

这通常会发送 JSON。后端如果只按 urlencoded 解析，就可能拿不到。

正确写法是：

```js
const params = new URLSearchParams();

params.append('username', 'alice');
params.append('password', '123456');

await http.post('/login', params, {
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded'
  }
});
```

**错误三：上传文件时字段名不对**

接口文档要求字段名：

```text
file
```

前端写：

```js
formData.append('avatar', file);
```

后端可能收不到。

正确写法是：

```js
formData.append('file', file);
```

**错误四：把请求头写到请求体里**

```js
await http.post('/users', {
  name: 'Alice',
  headers: {
    'Content-Type': 'application/json'
  }
});
```

这段代码的问题是：`headers` 变成了请求体字段，不是真正的请求头。

正确写法是：

```js
await http.post(
  '/users',
  {
    name: 'Alice'
  },
  {
    headers: {
      'Content-Type': 'application/json'
    }
  }
);
```

这和第 4 章讲过的规则一致：

```text
axios.post(url, data, config)
```

第二个参数是请求体，第三个参数才是配置。

**错误五：拦截器强制设置 Content-Type，影响特殊请求**

有些人会在实例里写：

```js
const http = axios.create({
  headers: {
    'Content-Type': 'application/json'
  }
});
```

这对大多数 JSON 接口没问题，但文件上传、urlencoded 请求可能需要特殊格式。

更稳妥的方式是：默认不要过度强制所有请求头，特殊接口单独配置。

例如普通 JSON：

```js
await http.post('/users', {
  name: 'Alice'
});
```

urlencoded：

```js
await http.post('/login', params, {
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded'
  }
});
```

文件上传：

```js
await http.post('/upload/avatar', formData);
```

这样不同请求保持各自适合的格式。

### 选择数据格式的简单规则

学完这一章，初学者不需要记住所有底层细节，但要能根据场景做选择。

可以先用这张表：

|场景|推荐格式|Axios 常见写法|
|---|---|---|
|创建用户、提交订单、保存文章|JSON|`http.post(url, object)`|
|搜索、分页、筛选|URL 查询参数|`http.get(url, { params })`|
|传统登录表单、旧接口|urlencoded|`URLSearchParams` 或 `qs.stringify()`|
|上传头像、附件、图片|multipart/form-data|`FormData`|
|下载文件|blob|`responseType: 'blob'`|
|上传大文件显示进度|multipart + progress|`FormData + onUploadProgress`|
|下载大文件显示进度|blob + progress|`responseType: 'blob' + onDownloadProgress`|

再用代码做一次对比。

JSON：

```js
await http.post('/users', {
  name: 'Alice',
  age: 18
});
```

URL 查询参数：

```js
await http.get('/users', {
  params: {
    page: 1,
    pageSize: 10
  }
});
```

urlencoded：

```js
const params = new URLSearchParams();

params.append('username', 'alice');
params.append('password', '123456');

await http.post('/login', params, {
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded'
  }
});
```

文件上传：

```js
const formData = new FormData();

formData.append('file', file);

await http.post('/upload', formData);
```

文件下载：

```js
const blob = await http.get('/export', {
  responseType: 'blob'
});
```

这些代码在做什么：

它们分别展示了五种常见请求数据处理方式。每种方式对应不同的后端解析逻辑。

关键逻辑是：

```text
对象提交：JSON
params 配置：URL 查询参数
URLSearchParams：urlencoded 请求体
FormData：文件上传
responseType: 'blob'：文件下载
```

为什么这样写：

请求格式要和后端接口约定一致。Axios 能帮你发送请求，但不能替你决定后端应该按什么格式解析。

运行结果或预期现象：

如果前后端格式匹配，后端就能正确读取参数或文件。如果格式不匹配，就容易出现“参数为空”“文件为空”“返回乱码”“下载文件损坏”等问题。

初学者容易犯的错误是只看前端代码“有没有传”，不看 Network 面板里“实际传成了什么”。

排查这类问题时，建议按顺序检查：

```text
1. 请求方法是否正确
2. 请求地址是否正确
3. 参数放在 params 还是请求体
4. Content-Type 是否符合后端要求
5. 请求体实际格式是什么
6. 文件字段名是否和后端一致
7. 响应拦截器是否错误处理了文件或特殊响应
```

### 本章小结

这一章我们把 Axios 中常见的数据格式系统梳理了一遍。

最重要的是记住：

```text
JSON：最常见的现代 API 请求体
params：URL 查询参数，不是请求体
application/x-www-form-urlencoded：传统表单编码
multipart/form-data：文件上传
blob：浏览器下载文件常见响应类型
Content-Type：告诉服务器请求体是什么格式
```

也要记住几个高频坑：

```text
后端要 JSON，前端不要乱发 urlencoded
后端要 urlencoded，前端不要直接发 JSON
上传文件优先使用 FormData
文件字段名必须和后端约定一致
下载文件时注意 responseType: 'blob'
响应拦截器不要把所有响应都强制当成 code/message/data 结构
```

到这里，我们已经补齐了 Axios 在真实业务中非常关键的一块能力：**不同请求数据格式的处理**。

下一章会在已有基础上继续向工程化靠近：**在 TypeScript 项目中使用 Axios**。那一章会重点讲如何给请求参数、响应数据、统一响应结构加类型，让接口调用从“能跑”进一步变成“更可靠、更容易维护”。
## 第 12 章：在 TypeScript 项目中使用 Axios

前面几章我们已经把 Axios 的核心使用方式基本串起来了：

```text
会发请求
知道参数放在哪里
理解响应对象
能处理错误
能创建实例
会使用拦截器
能处理 Token、超时、取消请求、文件上传
```

这一章开始，我们把 Axios 放到 TypeScript 项目中继续学习。

TypeScript 的作用不是让请求“变得能发送”，而是让请求代码在开发阶段更可靠。它可以帮助我们提前发现字段名写错、响应结构理解错、函数返回值不清晰等问题。

Axios 内置了 TypeScript 类型定义，可以直接从 `axios` 中导入相关类型；在请求时也可以使用泛型标注响应数据类型。Axios 的 TypeScript 示例文档中也展示了 `axios.get<Post>()`、`AxiosRequestConfig`、`AxiosResponse`、`AxiosError`、`AxiosInstance`、`axios.isAxiosError()` 等常见写法。([axios.rest](https://axios.rest/zh/pages/getting-started/examples/typescript?utm_source=chatgpt.com "TypeScript 示例 | axios | Promise based HTTP client"))

### 为什么 Axios 项目中常配合 TypeScript

先看一个普通 JavaScript 请求：

```js
async function getUser() {
  const response = await http.get('/users/1');

  return response.data;
}

async function main() {
  const user = await getUser();

  console.log(user.userName);
}
```

这段代码在做什么：

它请求用户详情，并打印 `user.userName`。

问题是：如果后端真实返回的是：

```js
{
  id: 1,
  username: 'alice',
  email: 'alice@example.com'
}
```

字段名是 `username`，不是 `userName`，JavaScript 在开发阶段不会提醒你。代码只有运行到这里时，才可能发现 `user.userName` 是 `undefined`。

TypeScript 可以帮助我们提前发现这类问题。

```ts
type User = {
  id: number;
  username: string;
  email: string;
};

async function getUser(): Promise<User> {
  const response = await http.get<User>('/users/1');

  return response.data;
}

async function main() {
  const user = await getUser();

  console.log(user.username);
}
```

这段代码在做什么：

它定义了一个 `User` 类型，明确说明用户对象应该包含 `id`、`username`、`email` 三个字段。然后在 `http.get<User>()` 中告诉 TypeScript：这次响应数据应该是 `User` 类型。

关键逻辑是：

```ts
type User = {
  id: number;
  username: string;
  email: string;
};
```

以及：

```ts
const response = await http.get<User>('/users/1');
```

为什么这样写：

`<User>` 是泛型写法。它告诉 TypeScript：这次请求返回的 `response.data` 应该按照 `User` 类型来理解。这样后续访问字段时，编辑器能给出提示，字段写错也更容易被发现。

运行结果或预期现象：

当你写：

```ts
console.log(user.username);
```

编辑器会知道 `username` 是字符串。

如果你写：

```ts
console.log(user.userName);
```

TypeScript 会提示：`User` 类型上不存在 `userName` 这个属性。

初学者容易犯的错误是觉得“接口返回什么 TypeScript 自己会知道”。

实际上，TypeScript 只检查代码中的类型，不会自动知道后端真实返回什么。我们写的类型是“前端对接口数据结构的约定”。如果后端返回结构变了，而前端类型没更新，TypeScript 也无法凭空知道。

所以要记住：

```text
TypeScript 提供的是开发阶段的类型约束
不是运行时的数据校验
```

如果你需要运行时校验接口数据，需要额外使用 Zod、Valibot、Yup 等校验库。这属于更进阶的方向，本章先不展开。

### 给响应数据定义接口类型

在 TypeScript 中，可以用 `type` 或 `interface` 描述响应数据结构。

例如用户对象：

```ts
type User = {
  id: number;
  username: string;
  email: string;
  avatarUrl?: string;
};
```

这段类型在表达什么：

`User` 表示一个用户对象。它必须有 `id`、`username`、`email`，其中 `avatarUrl` 后面有 `?`，表示这个字段可选。

关键逻辑是：

```ts
avatarUrl?: string;
```

为什么这样写：

有些用户可能没有头像，后端也可能不返回 `avatarUrl`。用可选字段可以表达这种情况。

接着写请求函数：

```ts
import http from '../utils/request';

type User = {
  id: number;
  username: string;
  email: string;
  avatarUrl?: string;
};

export async function getUserDetail(id: number): Promise<User> {
  const response = await http.get<User>(`/users/${id}`);

  return response.data;
}
```

这段代码在做什么：

它定义了 `getUserDetail()` 函数，接收一个数字类型的用户 ID，请求用户详情，并返回一个 `Promise<User>`。

关键逻辑是：

```ts
export async function getUserDetail(id: number): Promise<User>
```

以及：

```ts
http.get<User>(`/users/${id}`)
```

为什么这样写：

`id: number` 可以防止调用者传入错误参数类型。`Promise<User>` 可以明确告诉调用者：这个异步函数最终会返回一个 `User` 对象。

运行结果或预期现象：

调用时：

```ts
const user = await getUserDetail(1);

console.log(user.username);
```

编辑器会知道 `user` 是 `User` 类型。

初学者容易犯的错误是把所有字段都写成 `any`：

```ts
type User = {
  id: any;
  username: any;
  email: any;
};
```

这样写基本等于放弃了 TypeScript 的价值。更推荐写出具体类型：

```ts
type User = {
  id: number;
  username: string;
  email: string;
};
```

另一个常见错误是把可能不存在的字段写成必填字段。

后端有时返回：

```json
{
  "id": 1,
  "username": "alice",
  "email": "alice@example.com"
}
```

有时返回：

```json
{
  "id": 1,
  "username": "alice",
  "email": "alice@example.com",
  "avatarUrl": "https://example.com/avatar.png"
}
```

那么 `avatarUrl` 更适合写成可选：

```ts
avatarUrl?: string;
```

如果你写成：

```ts
avatarUrl: string;
```

代码中就会默认认为它一定存在。后续直接使用：

```ts
console.log(user.avatarUrl.toUpperCase());
```

如果运行时后端没有返回 `avatarUrl`，就可能报错。

更稳妥的写法是：

```ts
if (user.avatarUrl) {
  console.log(user.avatarUrl.toUpperCase());
}
```

TypeScript 不只是为了“标注类型”，更重要的是帮助你意识到哪些数据可能不存在。

### 给请求参数定义类型

不只是响应数据，请求参数也应该有类型。

比如获取用户列表时，常见参数有：

```text
page
pageSize
keyword
status
```

可以定义类型：

```ts
type UserListParams = {
  page: number;
  pageSize: number;
  keyword?: string;
  status?: 'active' | 'disabled';
};
```

这段类型在表达什么：

`page` 和 `pageSize` 是必填数字。`keyword` 是可选字符串。`status` 是可选字段，但只能是 `'active'` 或 `'disabled'` 两个值之一。

关键逻辑是：

```ts
status?: 'active' | 'disabled';
```

为什么这样写：

状态字段通常不是任意字符串，而是几个固定值。用联合类型可以避免拼写错误。

请求函数：

```ts
import http from '../utils/request';

type User = {
  id: number;
  username: string;
  email: string;
  status: 'active' | 'disabled';
};

type UserListParams = {
  page: number;
  pageSize: number;
  keyword?: string;
  status?: 'active' | 'disabled';
};

export async function getUserList(params: UserListParams): Promise<User[]> {
  const response = await http.get<User[]>('/users', {
    params
  });

  return response.data;
}
```

这段代码在做什么：

它定义了用户列表参数类型和用户对象类型。`getUserList()` 接收符合 `UserListParams` 的参数，返回用户数组。

关键逻辑是：

```ts
params: UserListParams
```

以及：

```ts
Promise<User[]>
```

为什么这样写：

调用接口时，参数类型可以防止很多低级错误。

运行结果或预期现象：

正确调用：

```ts
const users = await getUserList({
  page: 1,
  pageSize: 10,
  status: 'active'
});
```

错误调用：

```ts
const users = await getUserList({
  page: '1',
  pageSize: 10,
  status: 'enable'
});
```

TypeScript 会提醒：

```text
page 应该是 number，不应该是 string
status 只能是 'active' 或 'disabled'
```

初学者容易犯的错误是给参数写一个太宽泛的类型：

```ts
type UserListParams = Record<string, any>;
```

这样虽然方便，但失去了约束能力。调用者传什么都可以，TypeScript 就帮不上忙了。

更好的做法是：接口参数越稳定，类型越应该明确。

```ts
type UserListParams = {
  page: number;
  pageSize: number;
  keyword?: string;
};
```

当然，如果某些高级搜索条件确实很动态，可以局部使用更灵活的类型，但不要一开始就全部 `any`。

### 封装通用响应类型

前面第 5 章和第 8 章都提到过，很多后端会使用统一响应结构：

```json
{
  "code": 0,
  "message": "success",
  "data": {}
}
```

在 TypeScript 中，可以给这个结构定义一个泛型类型：

```ts
type ApiResponse<T> = {
  code: number;
  message: string;
  data: T;
};
```

这段类型在表达什么：

`ApiResponse<T>` 表示一个通用业务响应结构。其中 `code` 是业务状态码，`message` 是提示信息，`data` 的类型由 `T` 决定。

关键逻辑是：

```ts
data: T;
```

为什么这样写：

不同接口的 `code` 和 `message` 结构类似，但 `data` 不一样。

用户详情接口的 `data` 是用户对象：

```ts
ApiResponse<User>
```

用户列表接口的 `data` 是用户数组：

```ts
ApiResponse<User[]>
```

登录接口的 `data` 是登录结果：

```ts
ApiResponse<LoginResult>
```

看一个完整示例：

```ts
import http from '../utils/request';

type ApiResponse<T> = {
  code: number;
  message: string;
  data: T;
};

type User = {
  id: number;
  username: string;
  email: string;
};

export async function getUserDetail(id: number): Promise<ApiResponse<User>> {
  const response = await http.get<ApiResponse<User>>(`/users/${id}`);

  return response.data;
}
```

这段代码在做什么：

它告诉 TypeScript：Axios 的 `response.data` 不是直接的 `User`，而是一个 `ApiResponse<User>`。

关键逻辑是：

```ts
http.get<ApiResponse<User>>(`/users/${id}`)
```

为什么这样写：

如果后端返回的是统一响应结构，那么不能直接把 `response.data` 当成 `User`。真正的用户对象在 `response.data.data` 里。

运行结果或预期现象：

调用时：

```ts
const result = await getUserDetail(1);

if (result.code === 0) {
  console.log(result.data.username);
}
```

TypeScript 会知道：

```text
result.code 是 number
result.message 是 string
result.data 是 User
result.data.username 是 string
```

初学者容易犯的错误是类型标注和响应拦截器不匹配。

如果你的响应拦截器写的是：

```ts
http.interceptors.response.use(function (response) {
  return response.data;
});
```

那么业务函数里拿到的通常是 `ApiResponse<User>`。

但如果你的响应拦截器写的是：

```ts
http.interceptors.response.use(function (response) {
  const result = response.data;

  if (result.code === 0) {
    return result.data;
  }

  return Promise.reject(new Error(result.message));
});
```

那么业务函数最终拿到的是 `User`，不是 `ApiResponse<User>`。

这两种封装方式会影响类型设计。

**方式一：拦截器返回 `response.data`**

```ts
type ApiResponse<T> = {
  code: number;
  message: string;
  data: T;
};

export async function getUserDetail(id: number): Promise<ApiResponse<User>> {
  return http.get<ApiResponse<User>>(`/users/${id}`);
}
```

调用时：

```ts
const result = await getUserDetail(1);

if (result.code === 0) {
  console.log(result.data.username);
}
```

**方式二：拦截器返回业务内层 `data`**

```ts
export async function getUserDetail(id: number): Promise<User> {
  return http.get<ApiResponse<User>>(`/users/${id}`);
}
```

调用时：

```ts
const user = await getUserDetail(1);

console.log(user.username);
```

第二种写法看起来更简洁，但类型上有一个细节：Axios 原始类型默认认为 `http.get<T>()` 返回的是 `Promise<AxiosResponse<T>>`，而不是直接返回 `Promise<T>`。如果响应拦截器改变了返回值，TypeScript 不一定能自动准确推断，需要进一步封装请求函数或调整实例类型。

对初学者来说，建议先选更容易理解的方式：

```text
先让 API 函数内部 await 请求，再明确 return response.data 或 result.data
不要一开始追求极致类型封装
```

例如：

```ts
export async function getUserDetail(id: number): Promise<User> {
  const response = await http.get<ApiResponse<User>>(`/users/${id}`);

  const result = response.data;

  if (result.code !== 0) {
    throw new Error(result.message);
  }

  return result.data;
}
```

这段代码虽然多写几行，但类型关系非常清楚。

### API 函数的类型约束

在项目中，建议把接口请求封装成有明确输入和输出类型的函数。

例如登录接口。

先定义类型：

```ts
type LoginForm = {
  username: string;
  password: string;
};

type LoginResult = {
  token: string;
  userInfo: {
    id: number;
    username: string;
    email: string;
  };
};

type ApiResponse<T> = {
  code: number;
  message: string;
  data: T;
};
```

再写请求函数：

```ts
import http from '../utils/request';

export async function login(form: LoginForm): Promise<LoginResult> {
  const response = await http.post<ApiResponse<LoginResult>>('/login', form);

  const result = response.data;

  if (result.code !== 0) {
    throw new Error(result.message);
  }

  return result.data;
}
```

这段代码在做什么：

它定义了登录表单类型、登录成功结果类型和通用响应类型。`login()` 函数接收 `LoginForm`，返回 `Promise<LoginResult>`。

关键逻辑是：

```ts
export async function login(form: LoginForm): Promise<LoginResult>
```

为什么这样写：

调用者不需要知道登录接口内部是怎么请求的，只需要知道：传入用户名和密码，成功后得到 Token 和用户信息。

运行结果或预期现象：

调用时：

```ts
const result = await login({
  username: 'alice',
  password: '123456'
});

localStorage.setItem('token', result.token);

console.log(result.userInfo.username);
```

TypeScript 会知道 `result.token` 是字符串，`result.userInfo.username` 也是字符串。

初学者容易犯的错误是让页面直接操作原始 Axios 响应：

```ts
const response = await http.post('/login', form);

localStorage.setItem('token', response.data.data.token);
```

这种写法把太多接口结构暴露到了页面中。后端响应结构稍微变化，页面代码就要跟着改。

更好的方式是把接口细节收在 API 函数里：

```ts
const result = await login(form);

localStorage.setItem('token', result.token);
```

页面只关心业务结果，不关心 `response.data.data` 这种层级。

再看创建用户接口：

```ts
type CreateUserInput = {
  username: string;
  email: string;
  password: string;
};

type User = {
  id: number;
  username: string;
  email: string;
};

export async function createUser(input: CreateUserInput): Promise<User> {
  const response = await http.post<ApiResponse<User>>('/users', input);

  const result = response.data;

  if (result.code !== 0) {
    throw new Error(result.message);
  }

  return result.data;
}
```

这段代码在做什么：

它把创建用户的请求参数和返回结果都定义清楚。输入参数必须包含用户名、邮箱和密码；返回结果是新创建的用户对象。

关键逻辑是：

```ts
type CreateUserInput = {
  username: string;
  email: string;
  password: string;
};
```

以及：

```ts
Promise<User>
```

为什么这样写：

创建用户时，前端提交的数据和后端返回的数据通常不是完全一样的。比如提交时需要 `password`，但返回用户对象时通常不会返回密码。把输入类型和输出类型分开，可以更准确。

运行结果或预期现象：

调用时：

```ts
const user = await createUser({
  username: 'alice',
  email: 'alice@example.com',
  password: '123456'
});

console.log(user.id);
```

TypeScript 会检查调用参数是否完整，也会提示返回对象有哪些字段。

初学者容易犯的错误是输入输出共用一个类型：

```ts
type User = {
  id: number;
  username: string;
  email: string;
  password: string;
};
```

然后创建用户时也用它，返回用户时也用它。这可能导致两个问题：

```text
创建时还没有 id
返回时不应该有 password
```

更合理的是拆开：

```ts
type CreateUserInput = {
  username: string;
  email: string;
  password: string;
};

type User = {
  id: number;
  username: string;
  email: string;
};
```

类型不是越少越好，而是要准确表达不同阶段的数据结构。

### 使用 `axios.isAxiosError()` 处理错误类型

在 TypeScript 中，`catch (error)` 里的 `error` 默认并不是你想当然的 `AxiosError`。

也就是说，不能直接放心地写：

```ts
catch (error) {
  console.log(error.response.status);
}
```

因为 TypeScript 不确定这个 `error` 一定是 Axios 错误。

Axios 提供了 `axios.isAxiosError()` 用于判断错误是否来自 Axios，并进行类型收窄。Axios TypeScript 示例中也展示了使用 `axios.isAxiosError<ApiError>(error)` 来让 `error.response?.data` 获得更明确的类型。([axios.rest](https://axios.rest/zh/pages/getting-started/examples/typescript?utm_source=chatgpt.com "TypeScript 示例 | axios | Promise based HTTP client"))

示例：

```ts
import axios from 'axios';

type ApiError = {
  code: number;
  message: string;
};

async function loadProfile() {
  try {
    const response = await axios.get('/api/profile');

    console.log(response.data);
  } catch (error) {
    if (axios.isAxiosError<ApiError>(error)) {
      console.log('HTTP 状态码：', error.response?.status);
      console.log('错误信息：', error.response?.data.message);
    } else {
      console.log('未知错误：', error);
    }
  }
}
```

这段代码在做什么：

它请求用户资料。如果请求失败，先用 `axios.isAxiosError()` 判断错误是不是 Axios 错误。如果是，就可以安全访问 `error.response`、`error.response?.data` 等字段。

关键逻辑是：

```ts
if (axios.isAxiosError<ApiError>(error)) {
  console.log(error.response?.data.message);
}
```

为什么这样写：

`catch` 捕获到的错误可能来自 Axios，也可能来自普通代码错误、手动抛出的错误、运行时异常。先判断类型可以让错误处理更安全。

运行结果或预期现象：

如果后端返回错误响应，例如：

```json
{
  "code": 401,
  "message": "登录已过期"
}
```

那么 `error.response?.data.message` 会有类型提示。

初学者容易犯的错误是直接类型断言：

```ts
catch (error) {
  const axiosError = error as AxiosError;

  console.log(axiosError.response?.status);
}
```

这段代码能绕过 TypeScript 检查，但并不保证运行时真的安全。更推荐使用：

```ts
if (axios.isAxiosError(error)) {
  // 这里再处理 Axios 错误
}
```

另一个常见错误是忘记 `response` 可能不存在：

```ts
if (axios.isAxiosError(error)) {
  console.log(error.response.status);
}
```

如果是网络错误，没有收到服务器响应，`error.response` 可能是 `undefined`。更安全的写法是：

```ts
console.log(error.response?.status);
```

或者：

```ts
if (error.response) {
  console.log(error.response.status);
} else if (error.request) {
  console.log('请求已发出，但没有收到响应');
} else {
  console.log(error.message);
}
```

这和第 6 章的错误分层是一致的，只是在 TypeScript 中多了一层类型安全。

### 给 Axios 实例和拦截器加类型

Axios 内置了一些常用类型，例如：

```ts
import type {
  AxiosInstance,
  AxiosResponse,
  AxiosError,
  InternalAxiosRequestConfig
} from 'axios';
```

Axios TypeScript 示例中提到，Axios v1.x 的请求拦截器配置类型应使用 `InternalAxiosRequestConfig`，而不是普通的 `AxiosRequestConfig`。([axios.rest](https://axios.rest/zh/pages/getting-started/examples/typescript?utm_source=chatgpt.com "TypeScript 示例 | axios | Promise based HTTP client"))

一个基础 `request.ts` 可以这样写：

```ts
// src/utils/request.ts
import axios from 'axios';
import type {
  AxiosInstance,
  AxiosResponse,
  InternalAxiosRequestConfig
} from 'axios';

const http: AxiosInstance = axios.create({
  baseURL: 'https://api.example.com/api',
  timeout: 5000
});

http.interceptors.request.use(
  function (config: InternalAxiosRequestConfig) {
    const token = localStorage.getItem('token');

    if (token) {
      config.headers.Authorization = `Bearer ${token}`;
    }

    return config;
  },
  function (error) {
    return Promise.reject(error);
  }
);

http.interceptors.response.use(
  function (response: AxiosResponse) {
    return response;
  },
  function (error) {
    return Promise.reject(error);
  }
);

export default http;
```

这段代码在做什么：

它创建了一个带类型的 Axios 实例，并给请求拦截器、响应拦截器标注了基础类型。

关键逻辑是：

```ts
const http: AxiosInstance = axios.create(...)
```

以及：

```ts
function (config: InternalAxiosRequestConfig)
```

为什么这样写：

`AxiosInstance` 表示这是一个 Axios 实例。`InternalAxiosRequestConfig` 表示请求拦截器内部拿到的配置对象。给这些地方加类型后，编辑器可以提供更准确的提示。

运行结果或预期现象：

当你写 `config.headers`、`response.data`、`response.status` 时，TypeScript 能提供类型提示。

初学者容易犯的错误是盲目给所有地方手写复杂类型。

其实很多时候 TypeScript 可以自动推断：

```ts
const http = axios.create({
  baseURL: 'https://api.example.com/api',
  timeout: 5000
});
```

这已经能推断出 `http` 是 Axios 实例。

入门阶段可以先重点给这些地方加类型：

```text
请求参数
响应数据
API 函数返回值
错误响应数据
```

至于 Axios 实例和拦截器的内部类型，可以在项目变复杂后再补充。

### 类型安全与过度封装的平衡

学到 TypeScript 以后，很多人会想把 Axios 封装成非常复杂的泛型请求函数：

```ts
request<TResponse, TData, TParams, TError, TConfig>(...)
```

这种封装在大型项目里可能有价值，但对初学者来说，容易让重点跑偏。

一个更适合入门阶段的封装是：

```ts
// src/types/api.ts
export type ApiResponse<T> = {
  code: number;
  message: string;
  data: T;
};
```

```ts
// src/api/user.ts
import http from '../utils/request';
import type { ApiResponse } from '../types/api';

type User = {
  id: number;
  username: string;
  email: string;
};

type UserListParams = {
  page: number;
  pageSize: number;
  keyword?: string;
};

export async function getUserList(params: UserListParams): Promise<User[]> {
  const response = await http.get<ApiResponse<User[]>>('/users', {
    params
  });

  const result = response.data;

  if (result.code !== 0) {
    throw new Error(result.message);
  }

  return result.data;
}
```

这段代码在做什么：

它把统一响应类型放在 `types/api.ts`，把用户相关接口放在 `api/user.ts`。API 函数明确接收什么参数，返回什么数据。

关键逻辑是：

```ts
Promise<User[]>
```

以及：

```ts
http.get<ApiResponse<User[]>>(...)
```

为什么这样写：

这套写法虽然不是最短，但很清楚。初学者能看明白数据从哪里来、经过了哪一层、最终返回什么。

运行结果或预期现象：

页面中使用时：

```ts
const users = await getUserList({
  page: 1,
  pageSize: 10
});

users.forEach(user => {
  console.log(user.username);
});
```

TypeScript 会知道 `users` 是 `User[]`，`user.username` 是字符串。

初学者容易犯的错误是为了让调用处“少写一点”，把所有东西都塞进一个看不懂的泛型封装里。短期代码好像简洁了，但团队新人看不懂，调试也困难。

可以用下面的顺序逐步升级：

```text
第一步：给响应数据定义类型
第二步：给请求参数定义类型
第三步：给 API 函数标注返回值
第四步：抽出 ApiResponse<T>
第五步：再考虑封装通用 request<T>()
```

如果团队已经熟悉 TypeScript，再进一步封装：

```ts
async function request<T>(promise: Promise<{ data: ApiResponse<T> }>): Promise<T> {
  const response = await promise;
  const result = response.data;

  if (result.code !== 0) {
    throw new Error(result.message);
  }

  return result.data;
}
```

使用：

```ts
export function getUserList(params: UserListParams): Promise<User[]> {
  return request<User[]>(
    http.get<ApiResponse<User[]>>('/users', {
      params
    })
  );
}
```

这段代码在做什么：

它把“判断 `code` 并返回 `data`”的逻辑抽成 `request<T>()` 函数。API 函数只需要传入 Axios 请求 Promise。

关键逻辑是：

```ts
request<User[]>(...)
```

为什么这样写：

当所有接口都遵循统一响应结构时，这种封装可以减少重复代码。

运行结果或预期现象：

`getUserList()` 返回的仍然是 `Promise<User[]>`。

初学者容易犯的错误是还没统一接口结构就强行封装。比如有的接口返回 `code/message/data`，有的接口直接返回数组，有的接口返回 Blob。此时强行统一会导致特殊情况越来越多。

封装的原则是：

```text
先观察重复，再抽象封装
不要为了封装而封装
类型越复杂，越要保证收益足够明显
```

### 本章小结

这一章我们把 Axios 和 TypeScript 结合起来，重点不是让代码“更炫”，而是让接口调用更可靠、更可维护。

本章最重要的几个结论是：

|内容|作用|
|---|---|
|`http.get<User>()`|告诉 TypeScript 响应数据类型|
|请求参数类型|防止调用接口时传错参数|
|响应数据类型|防止字段名写错、结构理解错|
|`ApiResponse<T>`|表达统一后端响应结构|
|`Promise<User>`|明确 API 函数最终返回什么|
|`axios.isAxiosError()`|安全处理 Axios 错误类型|
|`AxiosInstance` 等类型|给实例和拦截器提供更明确的类型约束|

也要记住几个常见坑：

```text
TypeScript 不会自动知道后端真实返回什么
类型标注要和响应拦截器返回值保持一致
不要滥用 any
不要把输入类型和输出类型强行混用
不要过早写复杂泛型封装
文件下载、特殊响应不要强行套 ApiResponse<T>
```

到这里，我们已经从 JavaScript 用法走到了 TypeScript 工程化用法。

下一章会把前面所有内容进一步整合：**项目级 Axios 封装最佳实践**。那一章会从文件结构、实例创建、请求拦截、响应处理、API 模块拆分、类型定义等角度，组合出一套适合中小型前端项目的 Axios 封装方案。
## 第 13 章：项目级 Axios 封装最佳实践

前面我们已经分别学习了 Axios 的核心能力：

```text
基本请求方法
请求参数与请求体
响应对象
错误处理
Axios 实例
拦截器
Token 认证
超时与取消请求
文件上传与数据格式
TypeScript 类型约束
```

这一章要把这些内容整合起来，形成一套更接近真实项目的 Axios 封装方案。

本章的目标不是写一个“万能请求库”，而是帮助你理解：**一个中小型前端项目中，Axios 通常应该如何组织，哪些逻辑应该放在请求层，哪些逻辑应该留给业务层。**

### 一个典型的 Axios 封装文件结构

在小 Demo 里，我们可以直接在页面里写：

```ts
const response = await axios.get('/api/users');
```

但在真实项目中，更推荐把请求相关代码分层管理。

一个比较常见的结构是：

```text
src/
├── api/
│   ├── user.ts
│   ├── article.ts
│   └── order.ts
├── types/
│   └── api.ts
├── utils/
│   └── request.ts
└── pages/
    └── UserPage.ts
```

这些文件大致负责：

|文件或目录|主要职责|
|---|---|
|`utils/request.ts`|创建 Axios 实例，配置请求拦截器和响应拦截器|
|`api/user.ts`|管理用户相关接口|
|`api/article.ts`|管理文章相关接口|
|`api/order.ts`|管理订单相关接口|
|`types/api.ts`|定义通用接口响应类型|
|`pages/UserPage.ts`|调用 API 函数，处理页面业务逻辑|

可以先用一句话记住：

```text
request.ts 管请求基础设施，api/*.ts 管具体接口，页面只负责调用接口和展示数据。
```

为什么要这样拆分？

因为页面代码不应该到处关心：

```text
接口前缀是什么
Token 怎么加
业务 code 怎么判断
错误怎么统一处理
/users 接口到底怎么写
response.data.data 要不要取
```

这些逻辑如果都堆在页面里，页面会很快变得臃肿。

先看一个不推荐的写法：

```ts
import axios from 'axios';

async function loadUsers() {
  const token = localStorage.getItem('token');

  const response = await axios.get('https://api.example.com/api/users', {
    params: {
      page: 1,
      pageSize: 10
    },
    headers: {
      Authorization: `Bearer ${token}`
    },
    timeout: 5000
  });

  if (response.data.code === 0) {
    console.log(response.data.data);
  } else {
    console.log(response.data.message);
  }
}
```

这段代码在做什么：

它直接在页面中完成了接口地址拼接、Token 获取、请求配置、响应结构判断和业务数据处理。

关键问题是：

```text
页面承担了太多职责
```

为什么这样不好：

如果每个页面都这样写，请求逻辑会大量重复。一旦接口前缀变了、Token 规则变了、统一响应结构变了，就要修改很多地方。

更合理的结构是：

```text
request.ts：统一处理 baseURL、timeout、Token、错误
api/user.ts：封装 getUserList()
页面：只调用 getUserList()
```

页面代码可以变成：

```ts
import { getUserList } from '../api/user';

async function loadUsers() {
  const users = await getUserList({
    page: 1,
    pageSize: 10
  });

  console.log(users);
}
```

这段代码在做什么：

页面只调用 `getUserList()`，并使用返回的用户列表。它不再关心 Axios 的底层配置。

关键逻辑是：

```ts
const users = await getUserList(...)
```

为什么这样写：

页面代码更接近业务语义：“加载用户列表”。具体怎么请求、怎么处理响应，由 API 层和请求工具层完成。

运行结果或预期现象：

页面能拿到用户列表数据，同时请求会自动使用统一配置、自动携带 Token、自动处理基础错误。

初学者容易犯的错误是把“封装”理解成“把所有东西都塞进一个文件”。

例如：

```text
src/
└── request.ts
```

然后在 `request.ts` 里同时写 Axios 实例、用户接口、文章接口、订单接口、页面跳转逻辑、弹窗逻辑。这样文件会越来越大，反而不利于维护。

更好的拆分原则是：

```text
通用请求能力放 request.ts
业务接口按模块放 api/*.ts
业务页面逻辑放页面或组件
通用类型放 types/*.ts
```

### 创建请求实例：让配置集中管理

先写 `src/utils/request.ts`。

这一层负责创建 Axios 实例，并配置项目中大部分请求都需要的基础能力。

```ts
// src/utils/request.ts
import axios from 'axios';

const http = axios.create({
  baseURL: 'https://api.example.com/api',
  timeout: 5000
});

export default http;
```

这段代码在做什么：

它创建了一个 Axios 实例 `http`，统一配置了接口基础地址和请求超时时间。

关键逻辑是：

```ts
const http = axios.create({
  baseURL: 'https://api.example.com/api',
  timeout: 5000
});
```

为什么这样写：

项目中大多数接口通常都有相同的前缀和基础超时设置。集中配置后，业务接口只需要写相对路径。

运行结果或预期现象：

当你写：

```ts
http.get('/users');
```

实际请求地址会基于 `baseURL` 拼接为：

```text
https://api.example.com/api/users
```

初学者容易犯的错误是把 `baseURL` 写死在每个 API 文件里：

```ts
export function getUserList() {
  return axios.get('https://api.example.com/api/users');
}
```

这样短期能跑，但后期切换环境时很麻烦。

更推荐统一放在实例里：

```ts
const http = axios.create({
  baseURL: 'https://api.example.com/api'
});
```

在真实项目中，`baseURL` 通常不会直接写死，而是来自环境变量。

例如 Vite 项目中常见写法：

```ts
const http = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL,
  timeout: 5000
});
```

这段代码在做什么：

它从环境变量 `VITE_API_BASE_URL` 中读取接口基础地址。

关键逻辑是：

```ts
import.meta.env.VITE_API_BASE_URL
```

为什么这样写：

开发环境、测试环境、生产环境的接口地址可能不同。如果写死在代码里，每次发布都要改代码。使用环境变量后，可以通过不同配置文件控制。

例如：

```text
.env.development
VITE_API_BASE_URL=https://dev-api.example.com/api

.env.production
VITE_API_BASE_URL=https://api.example.com/api
```

运行结果或预期现象：

开发环境请求开发接口，生产环境请求生产接口，代码本身不用改。

初学者容易犯的错误是把生产接口地址直接写死：

```ts
baseURL: 'https://api.example.com/api'
```

这样本地开发时也会打到生产接口，可能造成数据污染或调试困难。

另一个常见错误是环境变量没配置好，导致 `baseURL` 是 `undefined`。

可以加一个简单检查：

```ts
const baseURL = import.meta.env.VITE_API_BASE_URL;

if (!baseURL) {
  console.warn('未配置 VITE_API_BASE_URL');
}

const http = axios.create({
  baseURL,
  timeout: 5000
});
```

这段代码在做什么：

它在创建实例前读取环境变量，并在没有配置时给出警告。

关键逻辑是：

```ts
if (!baseURL) {
  console.warn(...)
}
```

为什么这样写：

请求地址配置错误时，接口可能全部失败。提前提示能减少排查时间。

### 统一请求拦截：Token、公共请求头与特殊配置

请求拦截器适合处理“请求发出前”的公共逻辑。

最常见的是自动携带 Token。

```ts
// src/utils/request.ts
import axios from 'axios';

const http = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL,
  timeout: 5000
});

http.interceptors.request.use(
  function (config) {
    const token = localStorage.getItem('token');

    if (token) {
      config.headers.Authorization = `Bearer ${token}`;
    }

    return config;
  },
  function (error) {
    return Promise.reject(error);
  }
);

export default http;
```

这段代码在做什么：

每次通过 `http` 发请求之前，都会从 `localStorage` 中读取当前 Token。如果 Token 存在，就添加到请求头 `Authorization` 中。

关键逻辑是：

```ts
const token = localStorage.getItem('token');

if (token) {
  config.headers.Authorization = `Bearer ${token}`;
}
```

为什么这样写：

Token 可能在登录后才出现，也可能在退出登录后被删除。请求发出前动态读取，可以避免使用旧 Token。

运行结果或预期现象：

业务代码中不需要手动写请求头：

```ts
http.get('/profile');
```

请求发出时会自动携带：

```text
Authorization: Bearer xxx
```

初学者容易犯的错误是把 Token 写在实例创建时：

```ts
const token = localStorage.getItem('token');

const http = axios.create({
  headers: {
    Authorization: `Bearer ${token}`
  }
});
```

这只会在实例创建时读取一次 Token，不适合 Token 会变化的场景。

更好的方式是请求拦截器动态读取。

有些接口不需要 Token，比如登录、注册、验证码。可以通过自定义配置跳过认证。

先定义一种约定：当请求配置里有 `skipAuth: true` 时，就不加 Token。

在 TypeScript 项目中，如果直接写：

```ts
http.post('/login', form, {
  skipAuth: true
});
```

TypeScript 可能会提示：`skipAuth` 不是 Axios 配置的标准字段。

为了入门理解，我们可以先用简单写法说明思路：

```ts
http.interceptors.request.use(function (config) {
  const token = localStorage.getItem('token');

  if (token && !(config as any).skipAuth) {
    config.headers.Authorization = `Bearer ${token}`;
  }

  return config;
});
```

然后登录接口：

```ts
export function login(form: LoginForm) {
  return http.post('/login', form, {
    skipAuth: true
  } as any);
}
```

这段代码在做什么：

登录接口通过 `skipAuth: true` 表示不需要自动加 Token。请求拦截器读取这个标记，如果存在，就跳过添加认证头。

关键逻辑是：

```ts
!(config as any).skipAuth
```

为什么这样写：

不是所有接口都需要认证。给请求配置增加一个业务标记，可以比单纯判断 URL 更灵活。

运行结果或预期现象：

调用 `/login` 时不会自动携带 Token，调用其他接口时会携带 Token。

初学者容易犯的错误是完全根据 URL 字符串硬判断：

```ts
if (config.url !== '/login') {
  config.headers.Authorization = `Bearer ${token}`;
}
```

这样如果登录接口路径变成 `/auth/login`，或者多个接口不需要 Token，就要不断修改判断逻辑。

更可维护的方式是：特殊请求显式声明自己的特殊行为。

不过，自定义 Axios 配置在 TypeScript 中可以做得更规范，比如扩展类型声明。这属于更进阶的 TypeScript 内容，本章先不展开过深。初学阶段先理解这个设计思路即可：

```text
普通请求走默认规则
特殊请求通过配置显式跳过某些规则
```

还可以在请求拦截器中添加公共请求头：

```ts
http.interceptors.request.use(function (config) {
  const token = localStorage.getItem('token');

  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }

  config.headers['X-Client-Type'] = 'web';
  config.headers['Accept-Language'] = 'zh-CN';

  return config;
});
```

这段代码在做什么：

它给所有请求添加客户端类型和语言偏好。

关键逻辑是：

```ts
config.headers['X-Client-Type'] = 'web';
config.headers['Accept-Language'] = 'zh-CN';
```

为什么这样写：

后端可能需要根据客户端类型做统计，根据语言标识返回不同文案。统一放在请求拦截器中，可以避免每个请求重复配置。

运行结果或预期现象：

所有请求都会携带这些公共请求头。

初学者容易犯的错误是把不稳定的、每个接口不同的内容也放进全局请求头。比如某个接口独有的 `Content-Type`、某个上传接口的特殊标识，不一定适合全局配置。

可以用这条规则判断：

```text
大多数请求都需要：可以放请求拦截器
只有少数请求需要：放单次请求配置
```

### 统一响应处理：业务成功、业务失败和 HTTP 错误

响应拦截器适合处理“服务器返回后、业务代码拿到数据前”的公共逻辑。

假设后端统一响应结构是：

```ts
type ApiResponse<T> = {
  code: number;
  message: string;
  data: T;
};
```

成功时：

```json
{
  "code": 0,
  "message": "success",
  "data": [
    { "id": 1, "username": "alice" }
  ]
}
```

业务失败时：

```json
{
  "code": 10001,
  "message": "用户未登录",
  "data": null
}
```

可以在 `types/api.ts` 中定义：

```ts
// src/types/api.ts
export type ApiResponse<T> = {
  code: number;
  message: string;
  data: T;
};
```

然后在 `request.ts` 中处理：

```ts
// src/utils/request.ts
import axios from 'axios';

const http = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL,
  timeout: 5000
});

http.interceptors.request.use(
  function (config) {
    const token = localStorage.getItem('token');

    if (token) {
      config.headers.Authorization = `Bearer ${token}`;
    }

    return config;
  },
  function (error) {
    return Promise.reject(error);
  }
);

http.interceptors.response.use(
  function (response) {
    const result = response.data;

    if (result.code === 0) {
      return result.data;
    }

    if (result.code === 401) {
      localStorage.removeItem('token');
      return Promise.reject(new Error('登录已过期，请重新登录'));
    }

    return Promise.reject(new Error(result.message || '业务处理失败'));
  },
  function (error) {
    if (error.response) {
      const status = error.response.status;

      if (status === 401) {
        localStorage.removeItem('token');
        console.error('登录已过期，请重新登录');
      } else if (status === 403) {
        console.error('没有权限访问该资源');
      } else if (status === 404) {
        console.error('请求的资源不存在');
      } else if (status >= 500) {
        console.error('服务器异常，请稍后重试');
      } else {
        console.error('请求失败：', status);
      }
    } else if (error.request) {
      console.error('网络异常或服务器无响应');
    } else {
      console.error('请求配置异常：', error.message);
    }

    return Promise.reject(error);
  }
);

export default http;
```

这段代码在做什么：

它统一处理了三类情况：

```text
业务成功：code === 0，返回 result.data
业务失败：code !== 0，抛出错误
请求异常：HTTP 错误、网络错误、配置错误
```

关键逻辑是：

```ts
if (result.code === 0) {
  return result.data;
}
```

以及：

```ts
return Promise.reject(new Error(result.message || '业务处理失败'));
```

为什么这样写：

这样页面代码就不用每次都写：

```ts
if (result.code === 0) {
  ...
} else {
  ...
}
```

响应拦截器统一把“成功业务数据”交给页面，把“失败情况”交给 `catch`。

运行结果或预期现象：

API 函数中：

```ts
export function getUserList(params: UserListParams) {
  return http.get<ApiResponse<User[]>>('/users', {
    params
  });
}
```

页面中：

```ts
try {
  const users = await getUserList({
    page: 1,
    pageSize: 10
  });

  console.log(users);
} catch (error) {
  console.error(error);
}
```

如果接口返回 `code === 0`，`users` 就是用户数组。  
如果接口返回业务错误，代码进入 `catch`。

初学者容易犯的错误是忘记响应拦截器会改变返回值。

如果响应拦截器返回的是 `result.data`，那么页面中不要再写：

```ts
const response = await getUserList();

console.log(response.data);
```

因为 `response` 已经不是 Axios 原始响应对象了。

正确写法是：

```ts
const users = await getUserList();

console.log(users);
```

另一个常见问题是：所有响应都强制按 `code/message/data` 处理，导致文件下载失败。

比如文件下载接口返回的是 Blob，不是：

```json
{
  "code": 0,
  "message": "success",
  "data": {}
}
```

所以响应拦截器应该给特殊响应留出口：

```ts
http.interceptors.response.use(
  function (response) {
    if (response.config.responseType === 'blob') {
      return response.data;
    }

    const result = response.data;

    if (result.code === 0) {
      return result.data;
    }

    return Promise.reject(new Error(result.message || '业务处理失败'));
  },
  function (error) {
    return Promise.reject(error);
  }
);
```

这段代码在做什么：

它先判断是否是文件下载响应。如果是 Blob，直接返回 `response.data`。否则才按统一业务结构处理。

关键逻辑是：

```ts
if (response.config.responseType === 'blob') {
  return response.data;
}
```

为什么这样写：

不是所有接口都返回 JSON。响应拦截器越统一，越要考虑特殊接口。

运行结果或预期现象：

普通接口返回业务数据；文件下载接口返回 Blob。

初学者容易犯的错误是为了省事，把所有特殊情况都塞进拦截器，最后拦截器变成几百行。更好的做法是：只把高度通用的规则放在拦截器里，少数特殊接口可以在 API 函数内部单独处理。

### API 模块拆分：让接口调用更有业务语义

有了 `request.ts` 后，就可以按业务模块创建 API 文件。

例如用户接口：

```ts
// src/api/user.ts
import http from '../utils/request';
import type { ApiResponse } from '../types/api';

export type User = {
  id: number;
  username: string;
  email: string;
  status: 'active' | 'disabled';
};

export type UserListParams = {
  page: number;
  pageSize: number;
  keyword?: string;
  status?: 'active' | 'disabled';
};

export type CreateUserInput = {
  username: string;
  email: string;
  password: string;
};

export function getUserList(params: UserListParams): Promise<User[]> {
  return http.get<ApiResponse<User[]>>('/users', {
    params
  }) as unknown as Promise<User[]>;
}

export function getUserDetail(id: number): Promise<User> {
  return http.get<ApiResponse<User>>(`/users/${id}`) as unknown as Promise<User>;
}

export function createUser(data: CreateUserInput): Promise<User> {
  return http.post<ApiResponse<User>>('/users', data) as unknown as Promise<User>;
}

export function deleteUser(id: number): Promise<void> {
  return http.delete<ApiResponse<void>>(`/users/${id}`) as unknown as Promise<void>;
}
```

这段代码在做什么：

它把用户相关接口统一放在 `user.ts` 中，包括获取列表、获取详情、创建用户和删除用户。

关键逻辑是：

```ts
getUserList(params: UserListParams): Promise<User[]>
```

为什么这样写：

页面调用时不需要知道请求路径和请求方法，只需要调用语义明确的函数。

运行结果或预期现象：

页面可以这样写：

```ts
import { getUserList, createUser } from '../api/user';

async function init() {
  const users = await getUserList({
    page: 1,
    pageSize: 10
  });

  console.log(users);
}

async function handleCreate() {
  const user = await createUser({
    username: 'alice',
    email: 'alice@example.com',
    password: '123456'
  });

  console.log(user.id);
}
```

初学者可能会疑惑这里为什么用了：

```ts
as unknown as Promise<User[]>
```

这是因为 Axios 的 TypeScript 默认类型认为 `http.get<T>()` 返回的是 `Promise<AxiosResponse<T>>`。但我们的响应拦截器已经把返回值改成了 `result.data`。TypeScript 不一定能自动知道这个变化。

这种写法能让类型先跑通，但并不是最优雅的长期方案。更推荐进一步封装一个请求函数，让类型更自然。

例如创建 `src/utils/http.ts`：

```ts
// src/utils/http.ts
import http from './request';
import type { ApiResponse } from '../types/api';
import type { AxiosRequestConfig } from 'axios';

export async function get<T>(
  url: string,
  config?: AxiosRequestConfig
): Promise<T> {
  return http.get<ApiResponse<T>>(url, config) as unknown as Promise<T>;
}

export async function post<T, D = unknown>(
  url: string,
  data?: D,
  config?: AxiosRequestConfig
): Promise<T> {
  return http.post<ApiResponse<T>>(url, data, config) as unknown as Promise<T>;
}

export async function put<T, D = unknown>(
  url: string,
  data?: D,
  config?: AxiosRequestConfig
): Promise<T> {
  return http.put<ApiResponse<T>>(url, data, config) as unknown as Promise<T>;
}

export async function del<T>(
  url: string,
  config?: AxiosRequestConfig
): Promise<T> {
  return http.delete<ApiResponse<T>>(url, config) as unknown as Promise<T>;
}
```

然后 API 文件可以写成：

```ts
// src/api/user.ts
import { get, post, del } from '../utils/http';

export type User = {
  id: number;
  username: string;
  email: string;
  status: 'active' | 'disabled';
};

export type UserListParams = {
  page: number;
  pageSize: number;
  keyword?: string;
  status?: 'active' | 'disabled';
};

export type CreateUserInput = {
  username: string;
  email: string;
  password: string;
};

export function getUserList(params: UserListParams): Promise<User[]> {
  return get<User[]>('/users', {
    params
  });
}

export function getUserDetail(id: number): Promise<User> {
  return get<User>(`/users/${id}`);
}

export function createUser(data: CreateUserInput): Promise<User> {
  return post<User, CreateUserInput>('/users', data);
}

export function deleteUser(id: number): Promise<void> {
  return del<void>(`/users/${id}`);
}
```

这段代码在做什么：

它在 `utils/http.ts` 中封装了 `get`、`post`、`put`、`del` 方法，让 API 文件可以直接声明“最终返回什么类型”。

关键逻辑是：

```ts
return get<User[]>('/users', { params });
```

为什么这样写：

API 文件中不再需要反复写 `ApiResponse<T>` 和类型断言，接口函数更清晰。

运行结果或预期现象：

页面调用 `getUserList()` 时，得到的类型就是 `User[]`。

初学者容易犯的错误是封装太多层后，忘记每一层返回什么。

可以用下面的层次理解：

```text
Axios 原始响应：AxiosResponse<ApiResponse<T>>
响应拦截器处理后：T
utils/http.ts 对外承诺：Promise<T>
api/user.ts 对页面暴露：Promise<User[]>、Promise<User>
```

如果这个链路想不清楚，就不要继续加复杂封装。

### 文件上传和下载的特殊封装

普通 JSON 接口可以统一处理，但文件上传和下载通常需要特殊处理。

先看文件上传 API：

```ts
// src/api/file.ts
import { post } from '../utils/http';

export type UploadResult = {
  url: string;
  filename: string;
};

export function uploadAvatar(file: File): Promise<UploadResult> {
  const formData = new FormData();

  formData.append('avatar', file);

  return post<UploadResult, FormData>('/upload/avatar', formData);
}
```

这段代码在做什么：

它接收一个 `File` 对象，创建 `FormData`，把文件以 `avatar` 字段名追加进去，然后调用上传接口。

关键逻辑是：

```ts
formData.append('avatar', file);
```

为什么这样写：

上传文件通常使用 `FormData`。把 `FormData` 组装逻辑放到 API 函数里，页面只需要传入文件。

运行结果或预期现象：

页面中可以这样调用：

```ts
const result = await uploadAvatar(file);

console.log(result.url);
```

初学者容易犯的错误是让页面自己到处组装 `FormData`：

```ts
const formData = new FormData();
formData.append('avatar', file);
await http.post('/upload/avatar', formData);
```

如果只有一个上传接口，问题不大。但如果多个页面都要上传头像，就会重复。更好的方式是封装成 `uploadAvatar(file)`。

如果需要上传进度，可以把回调作为参数传进去：

```ts
import http from '../utils/request';
import type { ApiResponse } from '../types/api';

export type UploadResult = {
  url: string;
  filename: string;
};

export function uploadAvatar(
  file: File,
  onProgress?: (percent: number) => void
): Promise<UploadResult> {
  const formData = new FormData();

  formData.append('avatar', file);

  return http.post<ApiResponse<UploadResult>>('/upload/avatar', formData, {
    onUploadProgress: function (progressEvent) {
      if (!progressEvent.total || !onProgress) {
        return;
      }

      const percent = Math.round(
        (progressEvent.loaded * 100) / progressEvent.total
      );

      onProgress(percent);
    }
  }) as unknown as Promise<UploadResult>;
}
```

这段代码在做什么：

它上传头像文件，并在上传过程中计算进度百分比，把结果交给外部传入的 `onProgress` 回调。

关键逻辑是：

```ts
onProgress(percent);
```

为什么这样写：

API 函数负责上传逻辑，页面负责怎么展示进度。这样职责更清楚。

运行结果或预期现象：

页面可以这样写：

```ts
await uploadAvatar(file, function (percent) {
  console.log(`上传进度：${percent}%`);
});
```

初学者容易犯的错误是把页面 DOM 操作写进 API 函数：

```ts
// 不推荐
progressBar.value = percent;
```

API 层不应该直接操作页面。它应该把进度告诉页面，由页面决定展示方式。

再看文件下载。

由于我们在响应拦截器里对 `blob` 做了特殊处理，下载函数可以这样写：

```ts
// src/api/report.ts
import http from '../utils/request';

export function downloadMonthlyReport(params: {
  year: number;
  month: number;
}): Promise<Blob> {
  return http.get('/reports/monthly', {
    params,
    responseType: 'blob',
    timeout: 30000
  }) as unknown as Promise<Blob>;
}
```

这段代码在做什么：

它请求月度报表文件，设置响应类型为 `blob`，并把超时时间单独设置为 30 秒。

关键逻辑是：

```ts
responseType: 'blob'
```

以及：

```ts
timeout: 30000
```

为什么这样写：

文件下载返回的不是普通 JSON，应该按 Blob 处理。导出文件可能较慢，所以单独设置更长超时时间。

运行结果或预期现象：

页面拿到 Blob 后，可以创建下载链接：

```ts
const blob = await downloadMonthlyReport({
  year: 2026,
  month: 5
});

const url = URL.createObjectURL(blob);
const link = document.createElement('a');

link.href = url;
link.download = 'monthly-report.xlsx';
link.click();

URL.revokeObjectURL(url);
```

这段代码在做什么：

它把 Blob 转成临时 URL，创建一个 `<a>` 标签，触发浏览器下载，然后释放临时 URL。

关键逻辑是：

```ts
URL.createObjectURL(blob)
```

为什么这样写：

浏览器下载二进制文件时，常用 Blob 和临时 URL 触发下载。

运行结果或预期现象：

浏览器会下载一个名为 `monthly-report.xlsx` 的文件。

初学者容易犯的错误是没有设置 `responseType: 'blob'`，导致文件内容被当作普通文本或 JSON 处理，下载后文件损坏。

### 页面中如何调用 API

封装的最终目标，是让页面调用更清晰。

假设用户列表页面需要：

```text
加载用户列表
创建用户
删除用户
处理 loading
处理错误
```

页面代码可以这样写：

```ts
// src/pages/UserPage.ts
import {
  getUserList,
  createUser,
  deleteUser,
  type User
} from '../api/user';

let users: User[] = [];
let loading = false;

async function loadUsers() {
  loading = true;

  try {
    users = await getUserList({
      page: 1,
      pageSize: 10
    });

    console.log('用户列表：', users);
  } catch (error) {
    console.error('加载用户失败：', error);
  } finally {
    loading = false;
  }
}

async function handleCreateUser() {
  try {
    const user = await createUser({
      username: 'alice',
      email: 'alice@example.com',
      password: '123456'
    });

    console.log('创建成功：', user);

    await loadUsers();
  } catch (error) {
    console.error('创建用户失败：', error);
  }
}

async function handleDeleteUser(id: number) {
  try {
    await deleteUser(id);

    console.log('删除成功');

    await loadUsers();
  } catch (error) {
    console.error('删除用户失败：', error);
  }
}

loadUsers();
```

这段代码在做什么：

页面调用用户 API 函数完成加载、创建和删除。页面自己管理 `loading` 状态，并在操作成功后重新加载用户列表。

关键逻辑是：

```ts
users = await getUserList(...)
```

```ts
await createUser(...)
```

```ts
await deleteUser(id)
```

为什么这样写：

页面不再关心 Axios 配置和响应结构，只关注页面行为。加载数据、创建用户、删除用户这些动作都通过语义明确的 API 函数完成。

运行结果或预期现象：

页面初始化加载用户列表；创建用户成功后刷新列表；删除用户成功后刷新列表。

初学者容易犯的错误是因为已经有响应拦截器，就完全不写页面层错误处理：

```ts
const users = await getUserList({
  page: 1,
  pageSize: 10
});
```

如果请求失败，这段代码会抛出错误。页面层仍然应该根据场景决定如何提示用户、是否关闭 loading、是否重试。

更稳妥的是：

```ts
try {
  const users = await getUserList(params);
} catch (error) {
  console.error(error);
} finally {
  loading = false;
}
```

也就是说：

```text
请求层负责统一规则
页面层负责具体交互
```

例如请求层可以统一识别 401，页面层可以决定当前页面显示什么错误提示。

### 如何避免封装过度

Axios 封装很容易从“清晰”变成“复杂”。

下面这些现象，通常说明封装可能过度了：

```text
一个 request.ts 超过几百行
每个请求都要传一堆看不懂的配置
为了兼容特殊接口写了大量 if else
页面调用 API 时反而不知道真实发生了什么
TypeScript 泛型层层嵌套，新人不敢改
调试时不知道错误在哪一层被吞掉了
```

看一个过度封装的例子：

```ts
request({
  url: '/users',
  method: 'GET',
  auth: true,
  loading: true,
  retry: 3,
  cache: true,
  toast: true,
  unwrap: true,
  normalize: true,
  silent: false,
  businessCode: true
});
```

这段代码的问题是：

它看起来功能很多，但初学者很难判断每个配置到底影响什么。请求层承担了太多 UI 行为、缓存策略、重试策略、业务规则，后期非常难维护。

更推荐从简单、稳定的封装开始：

```ts
getUserList({
  page: 1,
  pageSize: 10
});
```

封装原则可以这样理解：

|应该放请求层|不一定放请求层|
|---|---|
|`baseURL`|页面 loading|
|`timeout`|具体弹窗文案|
|Token 注入|页面跳转细节|
|基础错误分类|每个页面的业务提示|
|统一响应结构处理|复杂业务判断|
|文件下载特殊响应|表单字段级错误展示|

例如表单校验错误。

后端返回：

```json
{
  "code": 40001,
  "message": "表单校验失败",
  "data": {
    "email": "邮箱格式不正确"
  }
}
```

请求层可以识别这是业务失败，但具体把错误显示在哪里，应该由页面表单处理：

```text
请求层：告诉你业务失败
页面层：把 email 错误显示在邮箱输入框下方
```

如果请求层直接弹窗：

```ts
alert(result.message);
```

那页面就很难做字段级提示。

所以不要把请求层写成“所有业务都管”的超级层。

更好的边界是：

```text
请求层处理通用技术问题
业务层处理具体业务体验
```

### 一个中小型项目的完整示例

下面整合一套相对清晰的入门方案。

`src/types/api.ts`：

```ts
export type ApiResponse<T> = {
  code: number;
  message: string;
  data: T;
};
```

`src/utils/request.ts`：

```ts
import axios from 'axios';

const http = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL,
  timeout: 5000
});

http.interceptors.request.use(
  function (config) {
    const token = localStorage.getItem('token');

    if (token) {
      config.headers.Authorization = `Bearer ${token}`;
    }

    config.headers['X-Client-Type'] = 'web';

    return config;
  },
  function (error) {
    return Promise.reject(error);
  }
);

http.interceptors.response.use(
  function (response) {
    if (response.config.responseType === 'blob') {
      return response.data;
    }

    const result = response.data;

    if (result.code === 0) {
      return result.data;
    }

    if (result.code === 401) {
      localStorage.removeItem('token');

      return Promise.reject(new Error('登录已过期，请重新登录'));
    }

    return Promise.reject(new Error(result.message || '业务处理失败'));
  },
  function (error) {
    if (error.code === 'ECONNABORTED') {
      console.error('请求超时，请稍后重试');
    } else if (error.response) {
      const status = error.response.status;

      if (status === 401) {
        localStorage.removeItem('token');
        console.error('登录已过期，请重新登录');
      } else if (status === 403) {
        console.error('没有权限访问该资源');
      } else if (status === 404) {
        console.error('请求的资源不存在');
      } else if (status >= 500) {
        console.error('服务器异常，请稍后重试');
      } else {
        console.error('请求失败：', status);
      }
    } else if (error.request) {
      console.error('网络异常或服务器无响应');
    } else {
      console.error('请求配置异常：', error.message);
    }

    return Promise.reject(error);
  }
);

export default http;
```

`src/utils/http.ts`：

```ts
import http from './request';
import type { ApiResponse } from '../types/api';
import type { AxiosRequestConfig } from 'axios';

export function get<T>(
  url: string,
  config?: AxiosRequestConfig
): Promise<T> {
  return http.get<ApiResponse<T>>(url, config) as unknown as Promise<T>;
}

export function post<T, D = unknown>(
  url: string,
  data?: D,
  config?: AxiosRequestConfig
): Promise<T> {
  return http.post<ApiResponse<T>>(url, data, config) as unknown as Promise<T>;
}

export function put<T, D = unknown>(
  url: string,
  data?: D,
  config?: AxiosRequestConfig
): Promise<T> {
  return http.put<ApiResponse<T>>(url, data, config) as unknown as Promise<T>;
}

export function del<T>(
  url: string,
  config?: AxiosRequestConfig
): Promise<T> {
  return http.delete<ApiResponse<T>>(url, config) as unknown as Promise<T>;
}
```

`src/api/user.ts`：

```ts
import { get, post, put, del } from '../utils/http';

export type User = {
  id: number;
  username: string;
  email: string;
  status: 'active' | 'disabled';
};

export type UserListParams = {
  page: number;
  pageSize: number;
  keyword?: string;
  status?: 'active' | 'disabled';
};

export type CreateUserInput = {
  username: string;
  email: string;
  password: string;
};

export type UpdateUserInput = {
  username?: string;
  email?: string;
  status?: 'active' | 'disabled';
};

export function getUserList(params: UserListParams): Promise<User[]> {
  return get<User[]>('/users', {
    params
  });
}

export function getUserDetail(id: number): Promise<User> {
  return get<User>(`/users/${id}`);
}

export function createUser(data: CreateUserInput): Promise<User> {
  return post<User, CreateUserInput>('/users', data);
}

export function updateUser(id: number, data: UpdateUserInput): Promise<User> {
  return put<User, UpdateUserInput>(`/users/${id}`, data);
}

export function deleteUser(id: number): Promise<void> {
  return del<void>(`/users/${id}`);
}
```

`src/api/auth.ts`：

```ts
import { post } from '../utils/http';

export type LoginForm = {
  username: string;
  password: string;
};

export type LoginResult = {
  token: string;
  userInfo: {
    id: number;
    username: string;
    email: string;
  };
};

export function login(form: LoginForm): Promise<LoginResult> {
  return post<LoginResult, LoginForm>('/login', form);
}

export function logout() {
  localStorage.removeItem('token');
  localStorage.removeItem('userInfo');
}
```

页面调用：

```ts
import { login } from '../api/auth';
import { getUserList } from '../api/user';

async function handleLogin() {
  try {
    const result = await login({
      username: 'alice',
      password: '123456'
    });

    localStorage.setItem('token', result.token);
    localStorage.setItem('userInfo', JSON.stringify(result.userInfo));

    console.log('登录成功');
  } catch (error) {
    console.error('登录失败：', error);
  }
}

async function loadUsers() {
  try {
    const users = await getUserList({
      page: 1,
      pageSize: 10
    });

    console.log('用户列表：', users);
  } catch (error) {
    console.error('加载用户失败：', error);
  }
}
```

这组代码在做什么：

它展示了一套完整的 Axios 项目封装：

```text
types/api.ts 定义通用响应类型
request.ts 创建 Axios 实例和拦截器
http.ts 封装 get/post/put/delete
api/user.ts 管理用户接口
api/auth.ts 管理认证接口
页面调用 API 函数
```

关键逻辑是：

```text
页面不直接接触 axios
API 函数返回明确业务类型
请求实例统一处理 Token 和响应结构
```

为什么这样写：

这套结构兼顾了清晰度和实用性。它没有追求特别复杂的封装，但已经能满足中小型项目的常见需求。

运行结果或预期现象：

登录成功后保存 Token；后续请求自动带 Token；用户列表接口返回 `User[]`；请求失败时进入 `catch`。

初学者容易犯的错误是直接复制这套代码，却没有确认自己的后端响应结构。

如果你的后端不是：

```json
{
  "code": 0,
  "message": "success",
  "data": {}
}
```

那么响应拦截器就必须调整。

例如后端直接返回数据：

```json
[
  { "id": 1, "username": "alice" }
]
```

那就不应该写：

```ts
if (result.code === 0) {
  return result.data;
}
```

而应该简单返回：

```ts
return response.data;
```

所以，项目级封装不是固定模板。它必须和后端接口规范匹配。

### 本章小结

这一章我们把前面学过的 Axios 能力组合成了一套项目级封装方案。

本章最重要的几个结论是：

|内容|建议|
|---|---|
|文件结构|`request.ts`、`http.ts`、`api/*.ts`、`types/*.ts` 分层|
|Axios 实例|用 `axios.create()` 统一配置 `baseURL` 和 `timeout`|
|请求拦截器|动态添加 Token 和公共请求头|
|响应拦截器|统一处理业务成功、业务失败和 HTTP 错误|
|API 模块|按业务拆分，如 `user.ts`、`auth.ts`、`order.ts`|
|TypeScript 类型|给请求参数、响应数据、API 返回值加类型|
|文件上传下载|不要强行套普通 JSON 响应结构|
|页面调用|页面只关心业务动作和交互状态|
|封装边界|请求层处理通用规则，业务层处理具体体验|

也要记住：

```text
封装不是越多越好
封装要服务于清晰和复用
响应拦截器必须匹配后端结构
特殊接口要留出口
页面层仍然需要处理 loading、错误提示和业务交互
```

到这里，你已经具备了在中小型项目中组织 Axios 请求代码的能力。

下一章会进入一个非常实用的部分：**常见问题、误区与排查思路**。我们会集中解决初学者最容易遇到的跨域、参数丢失、请求头不生效、`response.data` 取错、拦截器重复执行、本地正常线上失败等问题。
## 第 14 章：常见问题、误区与排查思路

前面我们已经从 Axios 的基础用法一路走到了项目级封装。到这里，很多请求代码已经能写得比较规范了。

但在真实开发中，Axios 相关问题依然很常见，比如：

```text
接口在浏览器里报跨域
POST 参数后端收不到
请求头明明写了却没有生效
response.data 取不到想要的数据
拦截器执行了很多次
本地开发正常，线上环境失败
```

这一章不再引入太多新 API，而是集中训练一个能力：**遇到请求问题时，如何判断问题发生在哪一层。**

排查 Axios 问题时，建议始终按这个顺序看：

```text
1. 请求有没有发出去
2. 请求地址是否正确
3. 请求方法是否正确
4. 参数放的位置是否正确
5. 请求头是否真的发出去了
6. 后端是否返回了响应
7. 响应结构是否符合预期
8. 拦截器是否改变了请求或响应
9. 开发环境和线上环境配置是否一致
```

### 为什么接口在浏览器里报跨域错误

跨域是前端初学者最常遇到的问题之一。

你可能会看到类似错误：

```text
Access to XMLHttpRequest at 'https://api.example.com/users'
from origin 'http://localhost:5173'
has been blocked by CORS policy
```

这类错误不是 Axios 独有的。即使用 `fetch`，浏览器也会报类似错误。

跨域问题的核心是：**浏览器出于安全考虑，限制网页随意请求不同源的接口。**

所谓“同源”，通常要求：

```text
协议相同
域名相同
端口相同
```

例如：

|页面地址|接口地址|是否同源|
|---|---|---|
|`http://localhost:5173`|`http://localhost:5173/api/users`|是|
|`http://localhost:5173`|`http://localhost:3000/api/users`|否，端口不同|
|`http://localhost:5173`|`https://api.example.com/users`|否，协议和域名不同|
|`https://www.example.com`|`https://api.example.com`|否，子域名不同|

看一个常见错误示例：

```ts
import axios from 'axios';

async function loadUsers() {
  const response = await axios.get('https://api.example.com/users');

  console.log(response.data);
}

loadUsers();
```

这段代码在做什么：

它从本地前端页面请求远程接口 `https://api.example.com/users`。

关键逻辑是：

```ts
axios.get('https://api.example.com/users')
```

为什么会出问题：

如果当前页面运行在 `http://localhost:5173`，而接口在 `https://api.example.com`，浏览器会认为这是跨域请求。是否允许这个请求，不由 Axios 决定，而由浏览器和服务器的 CORS 配置共同决定。

运行结果或预期现象：

如果服务器没有允许当前前端域名访问，就会报跨域错误。此时请求可能在浏览器层面被拦截，前端代码进入 `catch`，但你未必能拿到正常的后端错误响应。

初学者容易犯的错误是以为“Axios 配置一下就能解决跨域”。

例如：

```ts
axios.get('https://api.example.com/users', {
  headers: {
    'Access-Control-Allow-Origin': '*'
  }
});
```

这通常没有用。

`Access-Control-Allow-Origin` 是服务器响应头，不是前端请求头。它应该由后端服务器返回，而不是前端自己设置。

正确的解决方向通常有两个。

**方式一：后端配置 CORS**

后端需要允许前端来源访问。例如允许：

```text
http://localhost:5173
```

或者生产环境的：

```text
https://www.example.com
```

这属于后端或网关配置，不是 Axios 本身能单独解决的。

**方式二：开发环境使用代理**

在 Vite 项目中，开发环境可以配置代理，把前端请求转发到后端。

例如前端请求写成：

```ts
import http from '../utils/request';

export function getUserList() {
  return http.get('/users');
}
```

`request.ts`：

```ts
import axios from 'axios';

const http = axios.create({
  baseURL: '/api',
  timeout: 5000
});

export default http;
```

Vite 代理配置示例：

```ts
// vite.config.ts
import { defineConfig } from 'vite';

export default defineConfig({
  server: {
    proxy: {
      '/api': {
        target: 'https://api.example.com',
        changeOrigin: true,
        rewrite: path => path.replace(/^\/api/, '')
      }
    }
  }
});
```

这段代码在做什么：

前端请求 `/api/users`，开发服务器会把请求代理到 `https://api.example.com/users`。浏览器看到的是请求本地开发服务器，因此绕开了浏览器直接跨域的问题。

关键逻辑是：

```ts
baseURL: '/api'
```

以及：

```ts
proxy: {
  '/api': {
    target: 'https://api.example.com'
  }
}
```

为什么这样写：

开发环境代理只是本地开发服务器帮你转发请求。它不是让浏览器忽略安全策略，而是让浏览器请求同源地址，再由开发服务器去请求后端。

运行结果或预期现象：

开发时请求 `/api/users` 不再直接跨域。浏览器 Network 面板中看到的是 `/api/users`，实际由 Vite 转发到后端。

初学者容易犯的错误是以为开发代理能解决线上跨域。

开发代理只在本地开发服务器中生效。线上部署后，Vite 开发服务器不存在了。如果线上前端和后端仍然不同源，仍然需要后端、网关或 Nginx 配置 CORS 或反向代理。

### 为什么 `response.data` 取不到想要的数据

这是第 5 章中反复强调的问题，但真实项目里仍然非常常见。

先看一个错误示例：

```ts
const response = await http.get('/users');

console.log(response.data);
```

这段代码看起来没问题，但是否正确取决于你的响应拦截器。

如果你的 `request.ts` 中响应拦截器是这样：

```ts
http.interceptors.response.use(function (response) {
  return response.data;
});
```

那么业务代码中：

```ts
const result = await http.get('/users');
```

这里的 `result` 已经是 `response.data`，不是 Axios 原始响应对象。

如果你继续写：

```ts
console.log(result.data);
```

就要看后端返回结构是什么。

假设后端返回：

```json
{
  "code": 0,
  "message": "success",
  "data": [
    { "id": 1, "username": "alice" }
  ]
}
```

响应拦截器返回 `response.data` 后，业务代码拿到的是：

```ts
{
  code: 0,
  message: 'success',
  data: [
    { id: 1, username: 'alice' }
  ]
}
```

这时 `result.data` 是用户列表。

但如果响应拦截器是这样：

```ts
http.interceptors.response.use(function (response) {
  const result = response.data;

  if (result.code === 0) {
    return result.data;
  }

  return Promise.reject(new Error(result.message));
});
```

那么业务代码拿到的已经是用户数组：

```ts
[
  { id: 1, username: 'alice' }
]
```

这时再写：

```ts
console.log(result.data);
```

就会拿不到，因为数组没有 `data` 字段。

正确写法应该是：

```ts
const users = await http.get('/users');

console.log(users);
```

这段代码在做什么：

它假设响应拦截器已经返回了业务内层 `data`，所以 `users` 就是最终用户列表。

关键逻辑是：

```ts
return result.data;
```

决定了调用方拿到什么。

为什么这样写：

响应拦截器会改变 Axios 的返回值。你不能只根据 `axios.get()` 的默认行为判断，还要看项目里的封装。

运行结果或预期现象：

如果后端返回统一响应结构，并且拦截器返回 `result.data`，那么页面中拿到的就是最终业务数据。

初学者容易犯的错误是不同地方返回风格不统一：

```ts
// 有的函数返回完整 response
export function getUserList() {
  return http.get('/users');
}

// 有的函数返回 response.data
export async function getArticleList() {
  const response = await http.get('/articles');

  return response.data;
}
```

这样调用时就会混乱：

```ts
const users = await getUserList();
const articles = await getArticleList();

console.log(users.data);
console.log(articles);
```

更好的做法是统一约定：

```text
要么 API 函数统一返回完整响应
要么统一返回 response.data
要么统一返回业务内层 data
```

项目里最怕的是三种风格混用。

### 为什么请求头没有生效

请求头不生效，通常有几类原因。

第一类：请求头写错位置。

错误示例：

```ts
await http.post('/users', {
  username: 'alice',
  headers: {
    Authorization: 'Bearer token'
  }
});
```

这段代码在做什么：

它看起来像是给请求加了 `Authorization`，但实际上 `headers` 被放进了请求体里。

关键问题是：

```ts
headers
```

出现在了 `post` 的第二个参数中。

为什么这样错：

`axios.post(url, data, config)` 中，第二个参数是请求体，第三个参数才是配置对象。

正确写法是：

```ts
await http.post(
  '/users',
  {
    username: 'alice'
  },
  {
    headers: {
      Authorization: 'Bearer token'
    }
  }
);
```

这段代码在做什么：

它把用户数据放到请求体，把请求头放到第三个配置参数中。

关键逻辑是：

```ts
axios.post(url, data, config)
```

运行结果或预期现象：

请求头中会真正出现：

```text
Authorization: Bearer token
```

第二类：拦截器覆盖了请求头。

例如你在单次请求中写：

```ts
await http.get('/users', {
  headers: {
    Authorization: 'Bearer special-token'
  }
});
```

但请求拦截器里又写：

```ts
http.interceptors.request.use(function (config) {
  const token = localStorage.getItem('token');

  config.headers.Authorization = `Bearer ${token}`;

  return config;
});
```

这段代码在做什么：

无论单次请求中设置了什么 `Authorization`，拦截器都会用 `localStorage` 中的 Token 覆盖它。

关键逻辑是：

```ts
config.headers.Authorization = `Bearer ${token}`;
```

为什么会出问题：

如果某个接口需要特殊 Token，或者不需要 Token，拦截器的统一逻辑可能会覆盖单次配置。

更稳妥的写法是：

```ts
http.interceptors.request.use(function (config) {
  const token = localStorage.getItem('token');

  if (token && !config.headers.Authorization) {
    config.headers.Authorization = `Bearer ${token}`;
  }

  return config;
});
```

这段代码在做什么：

只有当当前请求没有手动设置 `Authorization` 时，才使用默认 Token。

关键逻辑是：

```ts
!config.headers.Authorization
```

为什么这样写：

它给单次请求配置保留了优先级，避免统一拦截器过度覆盖。

运行结果或预期现象：

普通请求自动带 Token；特殊请求可以自己指定请求头。

第三类：跨域预检或服务端不允许某些请求头。

如果你添加了自定义请求头：

```ts
await http.get('/users', {
  headers: {
    'X-Client-Type': 'web'
  }
});
```

浏览器可能会先发送一个预检请求，也就是 `OPTIONS` 请求。服务器需要允许这个自定义请求头，否则浏览器可能拦截正式请求。

初学者容易犯的错误是只在 Axios 里反复改请求头，却不看浏览器 Network 面板。

排查请求头问题时，建议看：

```text
Network 面板中实际 Request Headers 有没有这个头
是否出现 OPTIONS 预检请求
预检请求是否成功
服务器是否允许这个请求头
请求是否经过了代理或网关
```

Axios 代码写了请求头，不代表服务器一定能收到。中间还可能经过浏览器安全策略、代理、网关和服务器配置。

### 为什么 POST 参数后端收不到

这是最常见的问题之一。

原因通常不是 Axios 没发，而是**参数放错位置或格式不匹配**。

先看第一种：把 POST 请求体写成了 `params`。

错误示例：

```ts
await http.post('/login', null, {
  params: {
    username: 'alice',
    password: '123456'
  }
});
```

这段代码在做什么：

它会把参数拼到 URL 上，形成类似：

```text
/login?username=alice&password=123456
```

关键逻辑是：

```ts
params
```

为什么后端可能收不到：

如果后端期望从请求体中读取用户名和密码，而你把参数放到了 URL 查询字符串中，后端自然可能拿不到。

正确写法是：

```ts
await http.post('/login', {
  username: 'alice',
  password: '123456'
});
```

这段代码在做什么：

它把用户名和密码作为 POST 请求体提交给服务器。

关键逻辑是：

```ts
http.post('/login', data)
```

运行结果或预期现象：

后端如果按 JSON 请求体解析，就可以读取到 `username` 和 `password`。

第二种：后端要 urlencoded，前端发了 JSON。

前端写：

```ts
await http.post('/login', {
  username: 'alice',
  password: '123456'
});
```

这通常会发送 JSON。

但后端如果只支持：

```text
username=alice&password=123456
```

就可能收不到。

正确写法可以是：

```ts
const data = new URLSearchParams();

data.append('username', 'alice');
data.append('password', '123456');

await http.post('/login', data, {
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded'
  }
});
```

这段代码在做什么：

它把登录数据转换为 urlencoded 格式，并告诉服务器请求体格式是 `application/x-www-form-urlencoded`。

关键逻辑是：

```ts
new URLSearchParams()
```

以及：

```ts
'Content-Type': 'application/x-www-form-urlencoded'
```

为什么这样写：

请求体格式必须和后端解析方式匹配。前端发 JSON，后端按表单解析，就容易出现参数为空。

运行结果或预期现象：

请求体大致是：

```text
username=alice&password=123456
```

第三种：请求体多包了一层。

后端期望：

```json
{
  "username": "alice",
  "password": "123456"
}
```

前端却写：

```ts
await http.post('/login', {
  data: {
    username: 'alice',
    password: '123456'
  }
});
```

后端实际收到：

```json
{
  "data": {
    "username": "alice",
    "password": "123456"
  }
}
```

如果后端没有按这个结构取值，就会说参数不存在。

正确写法是：

```ts
await http.post('/login', {
  username: 'alice',
  password: '123456'
});
```

初学者容易犯的错误是看到 Axios 配置里有 `data` 字段，就以为方法别名里也要手动包一层 `data`。

要记住：

```text
axios(config) 写法：data 是配置项
axios.post(url, data, config) 写法：第二个参数就是请求体
```

### 为什么拦截器重复执行

拦截器重复执行，通常是因为重复注册了拦截器。

错误示例：

```ts
import axios from 'axios';

const http = axios.create({
  baseURL: '/api'
});

export function setupInterceptors() {
  http.interceptors.response.use(function (response) {
    console.log('响应拦截器执行');

    return response.data;
  });
}
```

如果 `setupInterceptors()` 被调用多次，就会注册多个响应拦截器。

例如：

```ts
setupInterceptors();
setupInterceptors();
setupInterceptors();

await http.get('/users');
```

运行结果可能是：

```text
响应拦截器执行
响应拦截器执行
响应拦截器执行
```

这段代码在做什么：

每调用一次 `setupInterceptors()`，都会新增一个响应拦截器。Axios 不会自动帮你判断“这个拦截器是不是已经加过了”。

关键逻辑是：

```ts
http.interceptors.response.use(...)
```

为什么这样会出问题：

拦截器是追加注册的。重复注册会导致同一段逻辑执行多次，可能造成重复提示、重复跳转、重复处理响应数据等问题。

正确做法是把拦截器放在 `request.ts` 顶层，只注册一次：

```ts
// src/utils/request.ts
import axios from 'axios';

const http = axios.create({
  baseURL: '/api',
  timeout: 5000
});

http.interceptors.response.use(
  function (response) {
    return response.data;
  },
  function (error) {
    return Promise.reject(error);
  }
);

export default http;
```

这段代码在做什么：

模块加载时创建一次 Axios 实例，并注册一次响应拦截器。其他文件都复用这个实例。

关键逻辑是：

```text
创建实例一次
注册拦截器一次
导出实例复用
```

运行结果或预期现象：

每次请求只经过这一组拦截器，不会因为页面重新渲染或函数重复调用而重复注册。

在 React、Vue 这类框架中，初学者容易把拦截器写到组件内部：

```ts
function UserPage() {
  http.interceptors.response.use(function (response) {
    return response.data;
  });

  // 页面逻辑
}
```

如果组件多次渲染，就可能多次注册拦截器。

更好的方式是：组件只调用 API，不注册全局拦截器。全局拦截器放在请求工具文件中。

如果确实需要临时拦截器，要保存 ID 并在不需要时移除：

```ts
const interceptorId = http.interceptors.response.use(function (response) {
  console.log('临时拦截');

  return response;
});

// 不需要时移除
http.interceptors.response.eject(interceptorId);
```

这段代码在做什么：

它注册一个临时响应拦截器，并保存拦截器 ID。之后通过 `eject()` 移除。

关键逻辑是：

```ts
http.interceptors.response.eject(interceptorId)
```

为什么这样写：

临时逻辑使用完应该清理，避免影响后续请求。

### 为什么本地正常、线上失败

“本地正常，线上失败”是很典型的工程化问题。

Axios 层面常见原因有这些：

```text
baseURL 配错
开发代理在线上不存在
线上接口没有配置 CORS
HTTP 和 HTTPS 混用
Cookie 或 Token 策略不同
环境变量没有正确注入
线上网关路径和本地路径不一致
```

先看开发代理问题。

本地开发时，你可能这样配置：

```ts
// vite.config.ts
export default defineConfig({
  server: {
    proxy: {
      '/api': {
        target: 'https://api.example.com',
        changeOrigin: true,
        rewrite: path => path.replace(/^\/api/, '')
      }
    }
  }
});
```

然后 Axios：

```ts
const http = axios.create({
  baseURL: '/api'
});
```

本地请求：

```text
/api/users
```

由 Vite 开发服务器代理到：

```text
https://api.example.com/users
```

本地没问题。

但线上部署后，Vite 开发服务器不存在了。如果你的线上 Nginx、网关或后端没有配置 `/api` 转发，那么请求：

```text
https://www.example.com/api/users
```

可能会 404。

这段问题的关键是：

```text
开发代理只在本地开发环境生效
线上需要单独配置反向代理或正确 baseURL
```

正确做法之一是线上也配置 Nginx 代理：

```nginx
location /api/ {
  proxy_pass https://api.example.com/;
}
```

或者使用环境变量区分：

```ts
const http = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL,
  timeout: 5000
});
```

开发环境：

```text
VITE_API_BASE_URL=/api
```

生产环境：

```text
VITE_API_BASE_URL=https://api.example.com
```

这段代码在做什么：

它让不同环境使用不同的接口基础地址。

关键逻辑是：

```ts
import.meta.env.VITE_API_BASE_URL
```

为什么这样写：

不同环境的接口地址、代理方式、网关路径可能不同。环境变量可以避免把地址写死在代码中。

运行结果或预期现象：

本地开发走 `/api` 代理，线上环境请求真实接口地址或线上网关地址。

初学者容易犯的错误是只测试本地代理，不验证线上真实请求路径。

排查线上问题时，一定要打开浏览器 Network 面板，看真实请求地址：

```text
请求的是 /api/users 还是 https://api.example.com/users
状态码是多少
是否被重定向
是否报 CORS
请求头有没有 Token
响应内容是不是 HTML 错误页
```

另一个常见问题是 HTTPS 页面请求 HTTP 接口。

例如页面地址是：

```text
https://www.example.com
```

接口地址是：

```text
http://api.example.com/users
```

浏览器可能会因为混合内容安全策略拦截请求。生产环境中通常应该让接口也使用 HTTPS。

还有一种常见情况：线上返回的不是 JSON，而是 HTML。

比如请求地址写错后，服务器返回了前端 `index.html` 或 404 页面。Axios 仍然收到响应，但响应内容不是你期望的业务 JSON。

这时你可能看到：

```text
Cannot read properties of undefined
```

或者响应拦截器中：

```ts
if (result.code === 0)
```

结果 `result.code` 是 `undefined`。

排查方式是看 Network 的 Response 内容。如果返回的是一大段 HTML，说明你请求的可能不是正确接口。

### 为什么取消请求后仍然进入 `catch`

第 10 章讲过，使用 `AbortController` 可以取消请求。

取消请求后，Axios 通常会把它当作一次被拒绝的请求处理，所以会进入 `catch`。

示例：

```ts
const controller = new AbortController();

try {
  await http.get('/users', {
    signal: controller.signal
  });
} catch (error) {
  console.error('请求失败：', error);
}

controller.abort();
```

更常见的写法是：

```ts
const controller = new AbortController();

async function loadUsers() {
  try {
    const users = await http.get('/users', {
      signal: controller.signal
    });

    console.log(users);
  } catch (error: any) {
    if (error.code === 'ERR_CANCELED') {
      console.log('请求已取消');
      return;
    }

    console.error('请求失败：', error.message);
  }
}

loadUsers();

controller.abort();
```

这段代码在做什么：

它发起请求后，调用 `controller.abort()` 取消请求。`catch` 中先判断错误是否是取消请求导致的，如果是，就不当作真正失败处理。

关键逻辑是：

```ts
if (error.code === 'ERR_CANCELED') {
  return;
}
```

为什么这样写：

主动取消请求是预期行为，不应该提示用户“请求失败”。例如搜索框取消旧请求时，用户不需要看到错误提示。

运行结果或预期现象：

请求取消时打印“请求已取消”，不会弹出失败提示。

初学者容易犯的错误是把所有 `catch` 都统一提示：

```ts
catch (error) {
  alert('请求失败');
}
```

如果搜索框每取消一次旧请求都弹出“请求失败”，用户体验会非常差。

更好的做法是区分：

```text
主动取消：静默处理
真实失败：提示用户或记录日志
```

### 为什么文件上传或下载失败

文件上传和下载问题，通常和数据格式、字段名、响应类型、拦截器有关。

上传失败常见原因：

```text
没有使用 FormData
字段名和后端不一致
Content-Type 手动设置错误
文件大小超过后端限制
请求超时时间太短
Token 没有携带
```

错误示例：

```ts
await http.post('/upload/avatar', {
  file
});
```

这段代码在做什么：

它把 `file` 放进普通对象中提交。后端如果期望 `multipart/form-data`，就可能收不到文件。

正确写法：

```ts
const formData = new FormData();

formData.append('avatar', file);

await http.post('/upload/avatar', formData);
```

这段代码在做什么：

它创建 `FormData`，把文件以 `avatar` 字段名追加进去，然后提交。

关键逻辑是：

```ts
formData.append('avatar', file)
```

为什么这样写：

文件上传通常使用 `multipart/form-data`。字段名必须和后端约定一致。

运行结果或预期现象：

后端能够从 `avatar` 字段读取文件。

下载失败常见原因：

```text
没有设置 responseType: 'blob'
响应拦截器把 Blob 当成普通 JSON 处理
后端实际返回错误 JSON，但前端当文件下载
文件名没有正确处理
```

正确下载示例：

```ts
const blob = await http.get('/reports/monthly', {
  responseType: 'blob',
  timeout: 30000
});
```

这段代码在做什么：

它请求报表文件，并告诉 Axios 把响应当作 Blob 处理。

关键逻辑是：

```ts
responseType: 'blob'
```

为什么这样写：

Excel、PDF、图片、压缩包等文件不应该按普通 JSON 处理。

运行结果或预期现象：

前端拿到 Blob 后，可以创建下载链接。

初学者容易犯的错误是响应拦截器强制判断 `code`：

```ts
http.interceptors.response.use(function (response) {
  const result = response.data;

  if (result.code === 0) {
    return result.data;
  }

  return Promise.reject(new Error(result.message));
});
```

如果 `response.data` 是 Blob，它没有 `code` 字段，这段逻辑就不适用。

更稳妥的是：

```ts
http.interceptors.response.use(function (response) {
  if (response.config.responseType === 'blob') {
    return response.data;
  }

  const result = response.data;

  if (result.code === 0) {
    return result.data;
  }

  return Promise.reject(new Error(result.message));
});
```

### 一个实用的 Axios 排查清单

遇到 Axios 请求问题时，不要只盯着代码。一定要结合浏览器 Network 面板。

可以按下面顺序排查。

**第一步：看请求是否发出**

如果 Network 里没有请求，说明代码可能没有执行，或者请求在发送前就被拦截器、条件判断、错误逻辑中断了。

检查：

```text
函数有没有被调用
按钮事件有没有绑定
是否被 return 提前结束
请求拦截器有没有报错
```

**第二步：看请求地址**

检查真实 URL：

```text
baseURL 是否正确
路径是否重复 /api/api
路径是否少了前缀
开发代理是否只在本地生效
线上环境变量是否正确
```

常见错误：

```text
https://api.example.com/api/api/users
```

或者：

```text
undefined/users
```

**第三步：看请求方法**

确认是：

```text
GET
POST
PUT
PATCH
DELETE
```

后端要求 POST，你发 GET，参数再正确也可能没用。

**第四步：看参数位置**

检查：

```text
GET 查询参数是否在 Query String Parameters
POST 请求体是否在 Request Payload 或 Form Data
是否错误地把 params 写进 body
是否错误地把 headers 写进 body
```

**第五步：看请求头**

检查：

```text
Authorization 是否真的存在
Content-Type 是否符合后端要求
自定义请求头是否触发预检
Cookie 是否携带
```

**第六步：看响应状态码**

常见判断：

```text
200：HTTP 请求成功，但业务不一定成功
201：创建成功
204：成功但没有响应体
400：请求参数错误
401：未登录或登录过期
403：无权限
404：接口或资源不存在
500：服务器异常
```

**第七步：看响应内容**

确认响应到底是：

```text
业务 JSON
错误 JSON
HTML 页面
Blob 文件
空响应
```

不要只根据代码猜，要看 Network 里的 Response。

**第八步：看拦截器**

检查：

```text
请求拦截器有没有改 headers
响应拦截器返回的是 response、response.data 还是 result.data
错误分支有没有 Promise.reject(error)
拦截器是否重复注册
文件下载是否被当作普通 JSON 处理
```

**第九步：看环境差异**

本地和线上不一致时，重点查：

```text
环境变量
代理配置
CORS
HTTPS
网关路径
Cookie 域名
Token 是否存在
部署后的静态资源和接口路径
```

这个清单比单纯记某个错误更重要。因为真实项目里的问题经常不是单点错误，而是多个环节叠加。

### 本章小结

这一章我们集中处理了 Axios 初学者最容易遇到的问题。

最重要的是建立排查思路：

```text
不要只看 Axios 代码
要看请求是否真的发出
要看 Network 面板里的真实请求和真实响应
要区分浏览器问题、Axios 配置问题、后端问题、环境问题
```

本章常见问题可以总结成这张表：

|问题|常见原因|排查重点|
|---|---|---|
|跨域错误|后端未配置 CORS，或线上代理缺失|CORS 响应头、开发代理、线上网关|
|`response.data` 取不到|响应结构或拦截器返回值理解错|看响应拦截器返回什么|
|请求头不生效|写错位置、被拦截器覆盖、CORS 不允许|Network Request Headers|
|POST 参数收不到|`params` 和请求体混淆，格式不匹配|Query、Payload、Content-Type|
|拦截器重复执行|重复注册拦截器|拦截器是否写在组件或函数内部|
|本地正常线上失败|代理、环境变量、CORS、HTTPS 差异|线上真实请求地址和响应|
|文件上传失败|没用 FormData，字段名不一致|Form Data、字段名、后端限制|
|文件下载失败|没设 `responseType: 'blob'`，拦截器误处理|Response Type、Blob 特殊处理|
|取消请求仍进 catch|主动取消也会被 reject|区分 `ERR_CANCELED` 和真实失败|

到这里，我们已经不只是会写 Axios 请求，也具备了排查常见请求问题的能力。

下一章是整份学习笔记的收束：**Axios 的进阶方向与继续学习路线**。我们会把 Axios 放回更大的前端工程背景中，看看继续深入应该学习 HTTP、浏览器安全、接口设计、前端数据管理，以及 Axios、Fetch 和其他请求方案之间的选择。
## 第 15 章：Axios 的进阶方向与继续学习路线

到这里，我们已经完成了 Axios 从入门到项目实践的主要内容。

这份笔记前面一直围绕一个核心目标展开：**让你不仅会写 `axios.get()`，还知道请求在真实项目中如何组织、如何排错、如何继续扩展。**

但 Axios 不是孤立存在的。它背后涉及 HTTP 协议、浏览器安全、前后端接口设计、前端数据管理、TypeScript 工程化等更大的知识体系。

这一章作为整份学习笔记的收束，不再继续堆 Axios API，而是帮你建立后续学习路线：**学完 Axios 之后，接下来应该继续补哪些能力。**

### 深入理解 HTTP 协议

Axios 是 HTTP 请求工具，所以继续深入时，第一件事不是研究更多封装技巧，而是回到 HTTP 本身。

前面我们已经接触过很多 HTTP 相关概念：

```text
GET、POST、PUT、PATCH、DELETE
status 状态码
headers 请求头和响应头
params 查询参数
data 请求体
Content-Type
Authorization
CORS
timeout
```

这些不是 Axios 发明的，而是 HTTP 请求体系的一部分。

你可以按下面顺序继续学习：

|主题|为什么重要|
|---|---|
|请求方法|理解 GET、POST、PUT、PATCH、DELETE 的语义|
|状态码|判断 200、201、204、400、401、403、404、500 的含义|
|请求头|理解 `Authorization`、`Content-Type`、`Accept`、Cookie|
|请求体|理解 JSON、表单、文件上传的区别|
|缓存|理解浏览器和服务器如何减少重复请求|
|HTTPS|理解为什么生产环境应使用加密连接|
|CORS|理解为什么浏览器会限制跨域请求|

先看一个简单请求：

```ts
await http.get('/users', {
  params: {
    page: 1,
    pageSize: 10
  },
  headers: {
    Authorization: 'Bearer token'
  }
});
```

这段代码在做什么：

它发送一个 GET 请求，请求用户列表。分页条件通过 URL 查询参数传递，Token 通过请求头传递。

关键逻辑是：

```ts
params: {
  page: 1,
  pageSize: 10
}
```

以及：

```ts
headers: {
  Authorization: 'Bearer token'
}
```

为什么这样写：

分页、搜索、筛选属于查询条件，通常放在 URL 查询参数中；身份凭证属于请求附加信息，通常放在请求头中。

运行结果或预期现象：

请求地址可能变成：

```text
/users?page=1&pageSize=10
```

请求头中带有：

```text
Authorization: Bearer token
```

初学者容易犯的错误是只记住 Axios 写法，却不知道这些写法背后的 HTTP 含义。

例如：

```ts
await http.get('/deleteUser', {
  params: {
    id: 1
  }
});
```

这段代码可能能跑，但从 HTTP 语义上看，“删除用户”更适合 `DELETE` 请求：

```ts
await http.delete('/users/1');
```

当然，最终要以后端接口文档为准。但理解 HTTP 语义，会让你更容易和后端沟通接口设计，也更容易判断接口是否清晰。

继续学习 HTTP 时，不要只背概念，最好结合浏览器 Network 面板观察真实请求：

```text
Request URL
Request Method
Status Code
Request Headers
Query String Parameters
Request Payload
Response Headers
Response
```

这些信息比单纯看代码更接近真实请求过程。

### 学习浏览器跨域、Cookie、CORS 与缓存

如果你主要在浏览器前端项目中使用 Axios，那么浏览器网络机制是必须补的一块。

Axios 能帮你发请求，但浏览器会决定：

```text
这个跨域请求是否允许
Cookie 是否可以携带
自定义请求头是否触发预检
缓存是否命中
HTTP 和 HTTPS 是否混用
```

比如跨域问题，很多初学者会以为是 Axios 错了。实际上，跨域限制来自浏览器安全模型，不是 Axios 独有问题。MDN 对 Fetch API 的说明中也提到，Fetch 涉及 CORS 和 HTTP Origin 头等相关概念，这些同样会影响 Axios 请求，因为它们都运行在浏览器网络安全规则之下。([MDN 웹 문서](https://developer.mozilla.org/zh-CN/docs/Web/API/Fetch_API?utm_source=chatgpt.com "Fetch API - MDN Web Docs"))

继续学习时，建议重点掌握这些概念：

|概念|你需要理解什么|
|---|---|
|同源策略|协议、域名、端口都相同才是同源|
|CORS|后端如何允许指定前端来源访问|
|预检请求|为什么某些请求前会先发 OPTIONS|
|Cookie|浏览器如何保存和自动携带 Cookie|
|`withCredentials`|跨域请求是否携带 Cookie|
|缓存头|`Cache-Control`、`ETag`、`Last-Modified` 的基本作用|
|混合内容|HTTPS 页面请求 HTTP 接口为什么可能失败|

看一个 Cookie 认证场景：

```ts
const http = axios.create({
  baseURL: 'https://api.example.com',
  withCredentials: true
});
```

这段代码在做什么：

它创建 Axios 实例，并设置跨域请求时允许携带凭据，例如 Cookie。

关键逻辑是：

```ts
withCredentials: true
```

为什么这样写：

如果后端使用 Cookie Session 认证，并且前端和后端不同源，就可能需要这个配置。但是否能真正携带 Cookie，还取决于后端 CORS 配置、Cookie 的 `SameSite`、`Secure`、域名等设置。

运行结果或预期现象：

请求会尝试携带符合条件的 Cookie。服务器可以根据 Cookie 判断用户身份。

初学者容易犯的错误是以为：

```ts
withCredentials: true
```

能解决所有登录问题。

实际上，如果后端认证方案是：

```text
Authorization: Bearer token
```

那么你需要在请求头里加 Token；`withCredentials` 不会自动生成 `Authorization`。

反过来，如果后端使用 Cookie 认证，你只加：

```ts
Authorization: Bearer token
```

也不一定有用。

所以认证相关问题要先问清楚：

```text
后端用 Token 请求头认证？
后端用 Cookie Session 认证？
是否跨域？
Cookie 是否允许跨站携带？
CORS 是否允许凭据？
```

这些内容不是 Axios 专属，但学好它们后，你排查请求问题的能力会明显提升。

### 学习接口设计与前后端协作

学 Axios 不能只站在前端视角。真实项目里，请求代码是否清晰，很大程度上取决于后端接口设计是否清晰。

一个清晰的接口通常会明确：

```text
请求地址
请求方法
请求参数
请求体格式
请求头要求
响应结构
错误码
权限要求
分页格式
文件上传字段名
```

例如一个用户列表接口文档可以写成：

```text
GET /users

Query:
- page: number
- pageSize: number
- keyword?: string
- status?: active | disabled

Response:
{
  code: 0,
  message: "success",
  data: [
    {
      id: number,
      username: string,
      email: string,
      status: "active" | "disabled"
    }
  ]
}
```

对应 Axios + TypeScript 代码：

```ts
type User = {
  id: number;
  username: string;
  email: string;
  status: 'active' | 'disabled';
};

type UserListParams = {
  page: number;
  pageSize: number;
  keyword?: string;
  status?: 'active' | 'disabled';
};

export function getUserList(params: UserListParams): Promise<User[]> {
  return get<User[]>('/users', {
    params
  });
}
```

这段代码在做什么：

它把接口文档中的请求参数和响应数据转成 TypeScript 类型，并封装成语义明确的 API 函数。

关键逻辑是：

```ts
type UserListParams = {
  page: number;
  pageSize: number;
  keyword?: string;
  status?: 'active' | 'disabled';
};
```

为什么这样写：

接口文档和前端类型应该尽量对应。这样一旦接口变化，前端能更快发现需要调整的地方。

运行结果或预期现象：

调用 `getUserList()` 时，TypeScript 会约束参数结构，返回值也有明确类型提示。

初学者容易犯的错误是没有接口文档，只靠猜：

```ts
await http.post('/user/list', {
  data: {
    pageNo: 1,
    size: 10
  }
});
```

如果后端实际要求的是：

```json
{
  "page": 1,
  "pageSize": 10
}
```

那就会出问题。

在团队协作中，前后端最好提前约定这些内容：

|约定项|示例|
|---|---|
|成功业务码|`code === 0` 表示成功|
|登录过期码|HTTP 401 或业务 `code === 401`|
|分页字段|`page` / `pageSize` / `total`|
|错误结构|`{ code, message, data }`|
|文件上传字段|`file`、`avatar`、`images`|
|Token 位置|`Authorization: Bearer token`|
|时间格式|ISO 字符串、时间戳、日期字符串|
|空数据返回|`[]`、`null`、`{}` 的使用规则|

Axios 封装越统一，越依赖接口规范稳定。没有规范时，前端封装会越来越多特殊判断。

### Axios 与 React、Vue、Next.js、Node.js 的结合

Axios 可以在很多环境中使用，但不同框架中关注点不同。

**在 React 中**

React 项目里，Axios 常和组件生命周期、状态管理、数据请求库结合。

普通写法可能是：

```tsx
import { useEffect, useState } from 'react';
import { getUserList, type User } from '../api/user';

export function UserPage() {
  const [users, setUsers] = useState<User[]>([]);
  const [loading, setLoading] = useState(false);

  useEffect(() => {
    let ignore = false;

    async function loadUsers() {
      setLoading(true);

      try {
        const data = await getUserList({
          page: 1,
          pageSize: 10
        });

        if (!ignore) {
          setUsers(data);
        }
      } finally {
        if (!ignore) {
          setLoading(false);
        }
      }
    }

    loadUsers();

    return () => {
      ignore = true;
    };
  }, []);

  return (
    <div>
      {loading ? '加载中...' : users.map(user => (
        <div key={user.id}>{user.username}</div>
      ))}
    </div>
  );
}
```

这段代码在做什么：

组件加载时请求用户列表，并把数据保存到 React 状态中。组件卸载时通过 `ignore` 避免旧请求返回后继续更新状态。

关键逻辑是：

```tsx
useEffect(() => {
  loadUsers();

  return () => {
    ignore = true;
  };
}, []);
```

为什么这样写：

React 组件可能在请求完成前卸载。需要避免旧请求结果更新已经不需要的页面状态。第 10 章讲过，也可以使用 `AbortController` 取消请求。

运行结果或预期现象：

页面加载时显示用户列表，请求过程中显示加载状态。

初学者容易犯的错误是直接在组件函数体中请求：

```tsx
export function UserPage() {
  const users = await getUserList();

  return <div>{users.length}</div>;
}
```

普通客户端组件不能这样直接写。请求通常放在 `useEffect`、事件处理函数，或者框架提供的数据加载机制中。

**在 Vue 中**

Vue 项目里，Axios 常和 `ref`、`onMounted`、组合式函数一起用。

```ts
import { ref, onMounted } from 'vue';
import { getUserList, type User } from '../api/user';

export function useUsers() {
  const users = ref<User[]>([]);
  const loading = ref(false);

  async function loadUsers() {
    loading.value = true;

    try {
      users.value = await getUserList({
        page: 1,
        pageSize: 10
      });
    } finally {
      loading.value = false;
    }
  }

  onMounted(loadUsers);

  return {
    users,
    loading,
    loadUsers
  };
}
```

这段代码在做什么：

它把用户列表请求封装成一个组合式函数 `useUsers()`。组件可以复用这个函数获取用户列表、加载状态和刷新方法。

关键逻辑是：

```ts
onMounted(loadUsers)
```

为什么这样写：

Vue 中可以把可复用逻辑封装成组合式函数，让页面组件更简洁。

运行结果或预期现象：

组件挂载后自动加载用户列表，`loading` 会随着请求状态变化。

Vue 生态中也有基于 Fetch 的组合式工具，例如 VueUse 的 `useFetch`，它提供响应式 Fetch 能力，支持请求前拦截、取消请求、URL 变化时自动重新请求，也可以基于预设选项创建自己的 `useFetch`。这类工具更偏 Vue 响应式场景，而 Axios 更偏通用 HTTP 客户端。([VueUse](https://vueuse.org/core/usefetch/?utm_source=chatgpt.com "useFetch - VueUse"))

**在 Next.js 中**

Next.js 同时涉及浏览器端和服务端环境。使用 Axios 时要特别注意：

```text
代码运行在浏览器还是服务器
能不能访问 localStorage
Cookie 从哪里读取
接口是否应该走内部 API Route
是否需要服务端渲染时获取数据
```

例如下面代码不能直接在服务端执行：

```ts
const token = localStorage.getItem('token');
```

因为 `localStorage` 是浏览器对象，服务端没有。

在 Next.js 中，如果请求发生在服务端，Token 或 Cookie 的读取方式通常和浏览器端不同。此时要根据 Next.js 的数据获取模式、运行环境和认证方案专门设计请求层。

**在 Node.js 中**

Axios 也可以用于 Node.js，例如调用第三方 API：

```ts
import axios from 'axios';

async function syncUserFromRemote() {
  const response = await axios.get('https://third-party.example.com/users', {
    headers: {
      Authorization: 'Bearer server-token'
    }
  });

  return response.data;
}
```

这段代码在做什么：

它在 Node.js 环境中请求第三方服务，并携带服务器端 Token。

关键逻辑是：

```ts
headers: {
  Authorization: 'Bearer server-token'
}
```

为什么这样写：

服务端也经常需要调用外部 HTTP 接口，比如支付服务、短信服务、地图服务、内部微服务。

运行结果或预期现象：

Node.js 服务拿到第三方 API 返回的数据。

初学者容易犯的错误是把浏览器和 Node.js 混为一谈。比如 Node.js 中没有浏览器 CORS 限制，也没有 `localStorage`；浏览器中不能随便读取服务器文件系统，也不能访问 Node.js 原生模块。

Axios API 很像，但运行环境不同，限制也不同。

### Axios、Fetch 与请求库生态的选择

学完 Axios 后，很多人会问：以后到底用 Axios 还是 Fetch？

Fetch 是浏览器提供的现代原生请求 API。MDN 将 Fetch API 描述为用于获取资源的接口，是 XMLHttpRequest 的更强大、更灵活的替代；`fetch()` 返回 Promise，并在服务器返回响应头时解析为 `Response` 对象，即使 HTTP 状态是错误状态也会解析成功。([MDN 웹 문서](https://developer.mozilla.org/zh-CN/docs/Web/API/Fetch_API?utm_source=chatgpt.com "Fetch API - MDN Web Docs"))

Axios 是第三方 HTTP 客户端，特点是项目化能力比较完整，例如实例、拦截器、统一配置、错误处理、取消请求、上传下载进度等。Axios 官方文档也说明，可以在请求或响应被 `then` / `catch` 处理前通过拦截器统一处理逻辑，并且可以给自定义实例添加拦截器。([Axios中文网](https://www.axios-http.cn/docs/interceptors?utm_source=chatgpt.com "拦截器 | Axios中文文档 | Axios中文网"))

可以先用这张表粗略比较：

|方案|适合场景|主要特点|
|---|---|---|
|Axios|中小型项目、需要统一封装、拦截器、Token、错误处理|封装完整，API 友好|
|Fetch|简单请求、现代浏览器环境、想减少依赖|原生 API，无需安装|
|TanStack Query|React/Vue/Solid/Svelte/Angular 中管理服务端状态|缓存、重新获取、分页、请求取消、SSR 等|
|VueUse `useFetch`|Vue 组合式场景|响应式 Fetch，支持取消、拦截、URL 变化重新请求|
|框架内置请求方案|Next.js、Nuxt 等全栈框架|和服务端渲染、缓存、路由深度结合|

TanStack Query 并不是 Axios 的替代品，而是更高一层的“服务端状态管理”工具。它关注缓存、重新获取、并行查询、依赖查询、分页、无限滚动、请求取消、SSR 等问题，底层可以配合 Fetch、Axios 或其他请求函数使用。([TanStack](https://tanstack.com.cn/query?utm_source=chatgpt.com "TanStack Query - TanStack 文档"))

一个常见组合是：

```ts
// api/user.ts
import { get } from '../utils/http';

export function getUserList() {
  return get<User[]>('/users');
}
```

然后在 React Query / TanStack Query 中使用：

```ts
useQuery({
  queryKey: ['users'],
  queryFn: getUserList
});
```

这段代码在做什么：

Axios 请求封装负责“怎么请求接口”，TanStack Query 负责“如何缓存、刷新、管理加载状态和错误状态”。

关键逻辑是：

```ts
queryFn: getUserList
```

为什么这样写：

请求库和数据状态库职责不同。Axios 负责 HTTP 客户端能力；TanStack Query 负责服务端状态管理。

运行结果或预期现象：

组件可以获得数据、加载状态、错误状态，并享受缓存和自动重新请求等能力。

初学者容易犯的错误是把所有工具都看成互相替代。

更准确的关系是：

```text
Axios / Fetch：负责发请求
TanStack Query：负责管理请求结果形成的服务端状态
框架请求方案：负责和框架渲染、缓存、路由机制结合
```

选择时可以用简单规则：

```text
只是简单发请求：Fetch 或 Axios 都可以
项目需要统一拦截、Token、错误处理：Axios 很方便
组件里有大量列表缓存、分页、刷新、重试：考虑 TanStack Query
Vue 项目想用组合式响应式 Fetch：可以了解 VueUse useFetch
Next.js / Nuxt 项目：优先理解框架自己的数据获取机制
```

### 从封装请求到构建前端数据层

项目变大后，Axios 封装只是第一步。

你会发现页面关心的不只是“请求成功没有”，还包括：

```text
数据是否正在加载
错误如何展示
是否需要缓存
页面切换后是否保留列表
是否需要分页和无限滚动
是否需要乐观更新
是否需要自动重试
是否需要后台刷新
多个组件是否共享同一份数据
```

这时你会从“请求封装”走向“前端数据层”。

例如，最简单页面写法是：

```ts
const users = await getUserList({
  page: 1,
  pageSize: 10
});
```

但真实页面可能需要：

```text
loading
error
data
refresh
pagination
cache
empty state
retry
```

在没有数据管理库时，你可能会自己写很多状态：

```ts
let users = [];
let loading = false;
let error = null;
let page = 1;
let total = 0;

async function loadUsers() {
  loading = true;
  error = null;

  try {
    const result = await getUserList({
      page,
      pageSize: 10
    });

    users = result.list;
    total = result.total;
  } catch (err) {
    error = err;
  } finally {
    loading = false;
  }
}
```

这段代码在做什么：

它管理用户列表、加载状态、错误状态、分页页码和总数。

关键逻辑是：

```ts
loading / error / data / pagination
```

为什么这样写：

真实页面不只是拿数据，还要管理用户体验。请求层只解决 HTTP 通信问题，页面还需要状态管理。

运行结果或预期现象：

页面可以根据 `loading` 显示加载，根据 `error` 显示错误，根据 `users` 展示列表。

初学者容易犯的错误是把这些状态都塞进 Axios 拦截器。

例如在响应拦截器里控制所有页面 loading：

```ts
showGlobalLoading();
hideGlobalLoading();
```

这在简单项目中可能可以，但复杂页面中，不同请求的 loading 体验不同。有些请求要全屏 loading，有些只在按钮上显示，有些静默刷新，不应该全部由 Axios 决定。

更合理的边界是：

```text
Axios 层：统一请求、认证、错误分类、响应转换
API 层：提供语义化接口函数
数据层：管理缓存、刷新、分页、重试
页面层：管理具体交互和展示
```

当项目复杂度上升时，可以逐步引入：

```text
React Query / TanStack Query
SWR
Vue Query
Pinia / Redux / Zustand
框架内置数据加载能力
```

但不要一开始就把所有工具都引入。先掌握 Axios 请求本身，再根据项目痛点选择数据层方案。

### 建议的继续学习路线

学完这份 Axios 笔记后，可以按下面路线继续深入。

**第一阶段：巩固 Axios 基础**

你应该能独立完成：

```text
发送 GET / POST 请求
区分 params 和 data
理解 response 和 response.data
处理 try...catch
配置 baseURL 和 timeout
创建 Axios 实例
使用请求和响应拦截器
```

练习任务：

```text
写一个用户列表查询接口
写一个用户登录接口
写一个创建文章接口
写一个删除文章接口
写一个统一 request.js
```

**第二阶段：掌握真实项目常用能力**

继续练习：

```text
Token 自动携带
401 登录过期处理
文件上传
文件下载
上传进度
请求超时
取消搜索旧请求
重复提交防护
```

练习任务：

```text
做一个登录页
做一个用户列表页
做一个头像上传功能
做一个 Excel 导出功能
做一个搜索框并取消旧请求
```

**第三阶段：补 HTTP 和浏览器网络基础**

重点学习：

```text
HTTP 方法
HTTP 状态码
请求头和响应头
Cookie
CORS
缓存
HTTPS
浏览器 Network 面板
```

练习任务：

```text
用 Network 分析一次完整登录请求
分析一次跨域失败
分析一次文件上传请求
分析一次 401 登录过期请求
分析一次缓存命中的请求
```

**第四阶段：进入 TypeScript 和接口类型化**

重点练习：

```text
定义请求参数类型
定义响应数据类型
定义 ApiResponse<T>
给 API 函数标注 Promise<T>
用 axios.isAxiosError() 处理错误
避免 any 滥用
```

练习任务：

```text
把 user.js 改成 user.ts
给登录接口加 LoginForm 和 LoginResult
给分页接口加 PageResult<T>
给上传接口加 UploadResult
给错误响应加 ApiError 类型
```

**第五阶段：学习数据请求生态**

根据技术栈选择：

```text
React：学习 TanStack Query / SWR
Vue：学习 Vue Query / VueUse useFetch / Pinia
Next.js：学习 Server Components、Route Handler、fetch 缓存
Nuxt：学习 useFetch、server routes、运行时配置
Node.js：学习服务端调用第三方 API、重试、限流
```

注意：这些不是 Axios 的“下一组 API”，而是更高层的工程化能力。

### 本章小结

这一章我们把 Axios 放回了更大的技术背景中。

Axios 只是起点。继续深入时，应该逐步补齐这些能力：

|方向|你会获得什么能力|
|---|---|
|HTTP 协议|看懂请求方法、状态码、请求头、响应头|
|浏览器网络机制|能排查 CORS、Cookie、缓存、HTTPS 问题|
|接口设计|能和后端约定清晰的请求与响应结构|
|框架结合|能在 React、Vue、Next.js、Node.js 中正确组织请求|
|TypeScript|能让接口调用更可靠、更易维护|
|数据层工具|能管理缓存、分页、重试、刷新、服务端状态|
|调试能力|能用 Network 面板定位真实问题|

整份笔记的学习路径可以总结成：

```text
认识 Axios
  ↓
发送请求
  ↓
理解参数、请求体、请求头
  ↓
理解响应和错误
  ↓
创建实例和统一配置
  ↓
使用拦截器处理公共逻辑
  ↓
结合 Token、超时、取消、文件上传
  ↓
使用 TypeScript 约束接口
  ↓
完成项目级封装
  ↓
掌握排查思路
  ↓
继续深入 HTTP、浏览器网络和前端数据层
```

如果你已经能看懂并写出下面这种结构，说明 Axios 入门阶段已经比较扎实了：

```text
src/
├── api/
│   ├── auth.ts
│   ├── user.ts
│   └── file.ts
├── types/
│   └── api.ts
├── utils/
│   ├── request.ts
│   └── http.ts
└── pages/
    └── UserPage.ts
```

最后记住一句话：

**Axios 的核心不是背 API，而是理解一次 HTTP 请求从发出、携带参数、经过拦截、得到响应、处理错误、更新页面的完整链路。**

掌握这条链路后，你再学习 Fetch、TanStack Query、VueUse、Next.js 数据获取、服务端接口调用时，都会轻松很多。