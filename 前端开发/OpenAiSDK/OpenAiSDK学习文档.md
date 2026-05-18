## 第一章：你到底在学什么：OpenAI 官方 SDK 的定位与全景

### 1.1 什么是 SDK（Software Development Kit）

先把最容易被忽略、但最关键的一件事讲清楚：**SDK 不是模型，SDK 也不是 OpenAI 平台本身。**
SDK（Software Development Kit，软件开发工具包）可以理解成“官方为某种编程语言准备的一套开发工具”。你当然可以不用它，直接自己发 HTTP 请求；但用了它，你通常会少写一层鉴权、请求封装、错误处理和数据结构适配代码。OpenAI 官方文档也明确把 SDK 和“你自己喜欢的 HTTP 客户端”并列看待：两条路都能访问 API，只是 SDK 是官方为特定语言准备的更顺手的入口。([OpenAI 开发者](https://developers.openai.com/api/docs/libraries/?utm_source=chatgpt.com))

如果用一个初学者更容易接受的类比：

- **模型（Model）**像“真正干活的大脑”
- **HTTP API**像“你和这个大脑沟通的通用窗口”
- **SDK**像“官方给你配好的语言版工具箱”
  所以你学 `openai` 这个 npm 包，本质上是在学：**如何用 JavaScript / TypeScript 更稳、更省心地调用 OpenAI API。** 这也是为什么这份笔记会反复提醒你：**“会用 SDK”不等于“理解了模型”，但它是你把模型能力接进项目的第一步。** ([OpenAI 开发者](https://developers.openai.com/api/docs/libraries/?utm_source=chatgpt.com))

------

### 1.2 SDK、HTTP API、模型：这三者不要混为一谈

很多初学者第一次接触时，会把下面三件事混在一起：

第一，**SDK 是你写代码时用的库**。在这份笔记里，它就是官方 JS/TS SDK，也就是 npm 包 `openai`。官方 quickstart 里给 Node.js、Deno、Bun 的 JavaScript 示例，都是从安装这个包开始的。([OpenAI 开发者](https://developers.openai.com/api/docs/quickstart/?utm_source=chatgpt.com))

第二，**HTTP API 是平台暴露出来的接口协议**。官方 API Overview 明确说明：OpenAI 提供的是 REST、streaming、realtime 等 API；其中 REST API 可以在任何支持 HTTP 请求的环境里使用。也就是说，即使你完全不用 SDK，只要你会发 HTTP 请求，也能直接调用接口。([OpenAI 开发者](https://developers.openai.com/api/reference/overview/?utm_source=chatgpt.com))

第三，**模型是被你调用的能力本体**。比如文档里的模型页面会列出不同模型、它们的能力、成本、延迟和适用场景。你在代码里传入 `model`，是在“这次请求选择哪个模型”；这和“你用什么 SDK、什么语言发起请求”是两回事。模型通过 API 和 SDK 被访问，但它本身不是 SDK。([OpenAI 开发者](https://developers.openai.com/api/docs/models?utm_source=chatgpt.com))

把这三层分开后，很多后面的概念就会顺很多。比如下一章你会看到 `new OpenAI()` 和 `model: "..."` 同时出现：

- `new OpenAI()` 是在创建 **客户端（client）**
- `model: "..."` 是在选择 **这次请求要用的模型**
  二者处在不同层级。初学者如果没先建立这个分层，后面很容易把“初始化客户端”和“选择模型”误当成一件事。

------

### 1.3 为什么这份笔记先教官方 JS/TS SDK，而不是先教裸 HTTP

因为对大多数刚入门的人来说，**先学官方 SDK，学习成本更低，出错也更少。**
官方文档本身就是这样组织的：quickstart 直接给出 `npm install openai` 的路径，文本生成指南也把 Responses API 的 JavaScript 示例作为新项目推荐入口之一。换句话说，如果你的目标不是“研究底层协议细节”，而是“先把一个 Node.js / TypeScript 小应用跑起来”，那么先学官方 SDK 是更自然的路线。([OpenAI 开发者](https://developers.openai.com/api/docs/quickstart/?utm_source=chatgpt.com))

这里还有一个对初学者非常友好的点：**TypeScript 类型提示（type hints）本身就是学习工具。**
当你在编辑器里写 `client.responses.create(...)` 时，参数、返回结构、可选字段会比“自己拼 HTTP 请求体”更容易被看懂。它不只是“写得更工程化”，更重要的是，它能帮你在学习阶段形成结构化认知：

- 哪些字段属于客户端配置
- 哪些字段属于某一次请求
- 返回值里哪些是文本、哪些是结构化内容、哪些是状态或元数据
  这类理解在纯手写 HTTP 时往往更抽象，而在 TS 里会更直观。

当然，这并不意味着 HTTP 不重要。恰恰相反，**会用 SDK 的更高阶目标，是慢慢理解 SDK 只是对 HTTP API 的一层封装。**
等你后面学到流式返回、结构化输出、工具调用时，你会更容易理解：SDK 让事情变得更顺手，但它没有改变平台的基本工作原理。它只是把“该怎么发请求、怎么收响应”这件事，包装成了更适合 JS/TS 开发者使用的形式。([OpenAI 开发者](https://developers.openai.com/api/docs/libraries/?utm_source=chatgpt.com))

------

### 1.4 为什么当前主线是 Responses API，而不是到处都从旧教程抄代码

这一点需要尽早建立正确方向。
OpenAI 当前文档已经把 **Responses API** 放在很靠前的位置：quickstart 的第一个接口调用就是 `/v1/responses`，文本生成指南也明确把 **Responses API** 作为“新项目的推荐 API”，并直接围绕它给示例。([OpenAI 开发者](https://developers.openai.com/api/docs/quickstart/?utm_source=chatgpt.com))

这意味着：**你现在学官方 JS/TS SDK，主线应该优先围绕 `client.responses.create(...)` 建立。**
不是说互联网上那些 `chat.completions.create(...)` 的文章都完全不能看，而是它们更适合作为“历史背景 / 对比理解 / 迁移认知”来读，而不应该充当你的第一学习路径。否则你会在最开始就同时面对两套写法、两套心智模型，学习负担会明显变重。

更进一步，官方迁移文档把 Responses API 描述为未来方向，并且专门提供了从旧接口向新接口迁移的说明；Assistants API 也已经进入弃用流程。这些都说明一个事实：**对初学者来说，先把 Responses API 学明白，收益最大，也更不容易学偏。** ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/migrate-to-responses/?utm_source=chatgpt.com))

所以这份笔记后面会坚持一个原则：
**主线讲当前推荐写法，旧写法只在专门的“历史背景 / 对比理解 / 迁移认知”章节里讲。**
这样你不会一上来就被旧教程干扰。

------

### 1.5 为什么服务端调用更常见

如果你只记住这一章一个工程结论，那应该是这一句：
**OpenAI SDK 更常见、也更推荐的使用位置，是服务端（server-side），不是浏览器前端。** 官方 quickstart 在 JavaScript 部分写得很明确：它面向的是 Node.js、Deno、Bun 这类服务端 JavaScript 运行环境。([OpenAI 开发者](https://developers.openai.com/api/docs/quickstart/?utm_source=chatgpt.com))

原因并不神秘，核心就两点。

第一，**API Key 是服务端密钥，不该暴露给最终用户。**
谁拿到了这个 Key，谁就可能以你的身份调用接口、消耗额度，甚至访问你本不想暴露的能力。浏览器代码天生更容易被查看、调试、复制，所以把 Key 直接放进前端，通常就是把“你的调用权限”交到用户手里。

第二，**很多真实项目本来就需要服务端做中间层。**
例如：

- 统一读取环境变量和配置
- 控制哪些请求可以发出去
- 记录日志、限流、审计
- 对用户输入先做校验
- 对模型输出再做过滤或结构化处理
- 把工具调用、数据库查询、第三方 API 接入这些能力放在你自己的业务后端里
  所以从工程实践看，服务端并不只是“更安全”，也通常是“更合理”。

你可以把它理解成：
**前端更适合负责界面和交互，服务端更适合持有密钥、调用模型、组织业务逻辑。**
这也是为什么后面我们的示例会默认使用 Node.js / TypeScript 服务端结构，而不是直接在浏览器里调用 SDK。

------

### 1.6 为什么不能随便在前端暴露 API Key

这件事值得单独拎出来强调一次。
OpenAI 官方 Node SDK 的 README 明确写着：**浏览器环境默认是禁用的**，目的就是避免你暴露秘密 API 凭证；只有在显式设置 `dangerouslyAllowBrowser: true` 时才会开启浏览器支持。注意这个选项名字本身就很直白：`dangerously` 不是装饰词，它是在提醒你“这件事有明确风险”。([GitHub](https://github.com/openai/openai-node/blob/master/README.md?utm_source=chatgpt.com))

这背后的教学意义也很大。
它说明官方并不是“不知道有人想在前端直接调”，而是**知道这很诱人，但默认不鼓励你这么做**。对初学者来说，这能帮助你建立一个很重要的工程直觉：
“能运行”不代表“应该这么做”。
有些代码示例看起来省事，但它省掉的不是复杂度，而是安全边界。

所以在这份笔记里，凡是涉及 API Key、模型调用、工具调用、日志、文件处理这些内容，我们都会默认按**服务端安全写法**来讲。后面即使提到前端、Realtime 或更复杂的交互场景，也会先说明边界，而不是把它们包装成入门主线。

------

### 1.7 TypeScript 在这条学习路径里为什么特别有价值

很多人会把 TypeScript 只看成“给大型项目加静态类型”的东西，但在学习 OpenAI SDK 时，它还有一个很朴素的价值：**帮你少混淆概念。**

比如你以后会不断见到这些对象和字段：

- `client`
- `responses`
- `model`
- `input`
- `output_text`
- `stream`
- `tools`

如果只把它们当成“文档里抄来的几个属性名”，很容易一知半解；而 TypeScript 会不断提醒你：

- 哪些东西属于客户端实例
- 哪些字段是请求参数
- 哪些内容是响应对象上的属性
- 哪些能力不是“天然就有”，而是需要你显式声明或处理

这对初学者特别重要，因为学 SDK 最怕的不是“代码报错”，而是“代码能跑，但脑子里没有结构”。
TypeScript 的价值，不只是让编辑器更聪明，而是帮助你在学习阶段建立“**对象之间的边界感**”。等你进入后面的结构化输出、工具调用、错误处理章节时，这种边界感会越来越重要。

所以这份笔记默认代码使用 TypeScript，不是为了显得更“高级”，而是因为它更适合教学。对于特别适合 JS 初学者理解的片段，我们后面会少量补充 JavaScript 对照，但不会把整本笔记都写成双份代码。

------

### 1.8 这份笔记接下来会学什么，不会一开始学什么

从这一章开始，你应该已经有一个最基本的地图了：
你要学的是 **OpenAI 官方 JS/TS SDK `openai` 在 Node.js / TypeScript 服务端项目中的主流用法**，并且以 **Responses API** 作为主线。([OpenAI 开发者](https://developers.openai.com/api/docs/quickstart/?utm_source=chatgpt.com))

接下来这份笔记会优先覆盖这些内容：

- 安装与初始化
- 环境变量与 API Key 管理
- Responses API 的基础调用
- 文本生成
- 流式输出
- 结构化输出
- 工具调用
- 文件、图像、音频等常见能力的基本接入
- 错误处理、日志、重试与可维护性

但有些内容不会在前几章一上来就塞给你，比如：

- Agents SDK
- Realtime
- Batch
- Embeddings
- Fine-tuning
- 更复杂的多代理或产品化架构

不是因为这些不重要，而是因为它们不适合在你还没搞清“SDK、模型、服务端调用、Responses API”这些基础概念时一起涌上来。学习最怕“平台能力很多，于是每个都看了一点，但没有形成主线”。这份笔记会尽量避免这种情况。

到这里，第一章的目标就完成了：
你不需要马上会写代码，但你应该已经知道自己接下来学的到底是什么、为什么以这种顺序学、以及哪些看似“方便”的做法其实不该当成入门默认方案。

下一章我们就不再停留在概念层，而是正式进入：**安装 `openai`、配置环境变量、跑通第一个最小可运行示例。**

## 第二章：先跑起来：安装、初始化与第一个最小可运行示例

上一章我们解决的是“你到底在学什么”。这一章开始动手，目标非常明确：**把官方 JS/TS SDK 安装好，配置好 API Key，成功发出一次 Responses API 请求，并看懂最小示例的基本结构。**
官方 quickstart 给 Node.js / Deno / Bun 的 JavaScript 示例，主线就是安装 `openai` 包，然后在服务端环境里创建 `OpenAI` 客户端并调用 `responses.create()`；官方 SDK README 也把 Responses API 作为主要入口。([OpenAI 开发者](https://developers.openai.com/api/docs/quickstart/?utm_source=chatgpt.com))

### 2.1 先把“这章要跑通什么”说清楚

这章不是要让你立刻写一个完整应用，而是先完成一个最小目标：

1. 本地项目里安装官方 npm 包 `openai`
2. 用环境变量提供 `OPENAI_API_KEY`
3. 用 TypeScript 写一个最小脚本
4. 调用 `client.responses.create(...)`
5. 成功拿到并打印返回文本

如果你已经会一点 Node.js / npm，这一章的重点不是语法，而是**建立一个正确的最小工作流**。后面无论你写脚本、CLI、小型后端服务，还是 Express / Fastify / Next.js API Route，底层主线都差不多：
**服务端代码读取环境变量 → 创建客户端 → 发请求 → 处理响应。**

这里再强调一次方向：官方把 JS/TS SDK 放在**服务端 JavaScript 环境**里讲，而不是把它当成浏览器前端默认方案。([OpenAI 开发者](https://developers.openai.com/api/docs/quickstart/?utm_source=chatgpt.com))

------

### 2.2 准备一个最小项目结构

先不要一上来就搭特别复杂的工程。对初学者最合适的是一个很小但不乱的目录。

可以先建成这样：

```text
openai-sdk-notes-demo/
├─ package.json
├─ tsconfig.json
├─ .env
└─ scripts/
   └─ demo.ts
```

这个结构有几个好处：

- `scripts/demo.ts` 很直观：你一看就知道这是“实验脚本”
- `.env` 单独存放本地环境变量，不把 Key 写死到代码里
- 后面如果你要升级成真实项目，再把能力迁移到 `src/lib/openai.ts`、`src/services/...` 就行

你可以先初始化项目：

```bash
npm init -y
npm install openai
npm install -D typescript tsx @types/node
```

官方 quickstart 明确要求先安装 `openai` 包。至于 `typescript`、`tsx`、`@types/node`，这是一个对初学者比较友好的本地开发组合：TypeScript 负责类型检查，`tsx` 让你可以直接运行 `.ts` 文件，不用先手动编译。SDK 本身是官方提供的 TypeScript / JavaScript 库。([OpenAI 开发者](https://developers.openai.com/api/docs/quickstart/?utm_source=chatgpt.com))

再补一个简单的 `tsconfig.json`：

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true
  },
  "include": ["scripts/**/*.ts", "src/**/*.ts"]
}
```

这份配置不是唯一正确答案，但很适合作为入门起点。
它做的事情是：

- 让 TS 以现代 Node.js 的模块方式工作
- 打开 `strict`，尽早发现低级问题
- 兼容我们后面要写的 `import OpenAI from "openai"` 这种写法

**为什么这样写：**
因为你后面学 SDK 时，不应该同时被“模块系统不对”“TS 配置过旧”这些问题绊住。先用一个稳定起步配置，后面再逐步理解细节。

**预期现象：**
到这一步你还没调用 API，但项目依赖和目录已经准备好了。

**初学者容易犯的错：**

- 只装了 `openai`，没装 TS 运行工具，结果 `.ts` 文件不会跑
- `tsconfig.json` 还沿用很老的 CommonJS 配置，导致导入方式混乱
- 目录一开始就设计得过于复杂，反而不知道入口在哪

------

### 2.3 配置 API Key：为什么一定要用环境变量

OpenAI API 使用 API Key 进行鉴权，官方生产最佳实践文档也明确建议用环境变量或密钥管理服务来提供 Key，而不是把 Key 直接写在代码里。官方 SDK README 还说明：`apiKey: process.env['OPENAI_API_KEY']` 是默认行为，所以很多时候你甚至可以不显式传这个字段。([OpenAI 开发者](https://developers.openai.com/api/docs/guides/production-best-practices/?utm_source=chatgpt.com))

本地开发时，你可以先在 `.env` 里写：

```env
OPENAI_API_KEY=你的_API_Key
```

这里要立刻建立一个习惯：
**`.env` 是本地开发方便，不是“把敏感信息安全地提交到仓库”。**
真实项目里你至少要做到：

- `.env` 加进 `.gitignore`
- 不要把 Key 发到群里、截图里、公开仓库里
- 部署时改用平台提供的环境变量配置

补一份 `.gitignore`：

```gitignore
node_modules
.env
```

**这段配置在做什么：**
它让你的 Key 存在本地环境里，而不是明文硬编码在脚本里。

**关键逻辑：**
SDK 运行时去读取 `OPENAI_API_KEY`，而不是从你手写的字符串字面量里拿值。

**为什么这样写：**
因为一旦你把 Key 写进代码，后面复制、提交、分享示例时极容易泄露。

**预期现象：**
后面脚本运行时能拿到 `process.env.OPENAI_API_KEY`。

**初学者容易犯的错：**

- 把 `.env` 提交到 Git
- `.env` 写成 `OPENAI_KEY=...`，但代码读的是 `OPENAI_API_KEY`
- 修改了 `.env` 后忘了重启当前终端 / 开发进程
- 在前端项目里直接读取这个值，误以为“只是本地调试没关系”

------

### 2.4 第一个最小可运行示例

现在写第一段真正调用 SDK 的代码。先放在 `scripts/demo.ts`：

```ts
import OpenAI from "openai";

async function main() {
  const client = new OpenAI({
    apiKey: process.env.OPENAI_API_KEY,
  });

  const response = await client.responses.create({
    model: "gpt-5",
    input: "请用三句话解释什么是 TypeScript。",
  });

  console.log(response.output_text);
}

main().catch((error) => {
  console.error("运行失败：", error);
  process.exit(1);
});
```

你可以在 `package.json` 里补一个脚本：

```json
{
  "name": "openai-sdk-notes-demo",
  "version": "1.0.0",
  "scripts": {
    "demo": "tsx scripts/demo.ts"
  }
}
```

然后运行：

```bash
npm run demo
```

官方 quickstart 和文本生成指南都展示了同样的主线：创建 `OpenAI` 客户端，然后调用 `client.responses.create(...)`。官方 SDK README 也展示了使用 `response.output_text` 读取文本输出的方式。模型名会随着平台更新而变化，因此写代码时应以当前官方模型文档和示例为准；这里使用的是文本生成文档中的主线写法。([OpenAI 开发者](https://developers.openai.com/api/docs/quickstart/?utm_source=chatgpt.com))

**这段代码在做什么：**

- `import OpenAI from "openai"`：导入官方 SDK
- `new OpenAI(...)`：创建客户端实例
- `client.responses.create(...)`：发起一次 Responses API 请求
- `model`：指定这次请求使用哪个模型
- `input`：传入你要模型处理的输入
- `response.output_text`：读取常见的文本输出
- `main().catch(...)`：统一兜住异步错误，避免报错被吞掉

**关键逻辑是什么：**
这里最关键的是理解“客户端”和“请求”不是一回事：

- `client` 是你和 OpenAI API 打交道的入口
- `responses.create(...)` 才是某一次具体调用
- `model` 是这次调用的参数，不是初始化 SDK 的配置

**为什么这样写：**
因为这是当前最贴近官方主线、同时对初学者最友好的最小形式。你先不要急着加 `instructions`、流式、结构化输出、工具调用，先把最短闭环跑通。

**运行结果或预期现象：**
如果一切正常，终端会打印一段关于 TypeScript 的简短解释文本。
每次措辞可能不完全一样，这是模型生成的正常现象。

**初学者容易犯什么错：**

- 把 `model` 写到 `new OpenAI({...})` 里
- 以为 `response` 就是纯字符串，直接 `console.log(response)`
- 忘了 `await`
- 在没有配置 Key 的情况下就运行
- 看到返回文本不是固定的，就误以为代码有问题

------

### 2.5 一个更贴近真实学习场景的版本

上面的示例已经够最小了，但你很快会发现：
“只写 `input`”虽然能跑，但不利于你理解“提示约束”和“用户输入”之间的区别。

所以可以再看一个稍微进阶一点、但仍然非常基础的版本：

```ts
import OpenAI from "openai";

async function main() {
  const client = new OpenAI();

  const response = await client.responses.create({
    model: "gpt-5",
    instructions: "你是一名面向初学者的编程老师，回答要短小、清楚、少术语。",
    input: "请解释 JavaScript 和 TypeScript 的关系。",
  });

  console.log("模型输出：");
  console.log(response.output_text);
}

main().catch((error) => {
  console.error("运行失败：", error);
  process.exit(1);
});
```

这段代码和上一版有两个值得注意的变化。

第一，`new OpenAI()` 里没有手动传 `apiKey`。
这是因为官方 SDK README 说明：如果你使用 `OPENAI_API_KEY` 环境变量，SDK 会默认读取它，所以可以省略显式传参。([GitHub](https://github.com/openai/openai-node?utm_source=chatgpt.com))

第二，多了 `instructions`。
这不是“另一个用户输入”，而更像是你给模型的一段行为约束。官方文本生成文档展示的也是这种思路：可以在请求里同时提供 `instructions` 和 `input`。([OpenAI 开发者](https://developers.openai.com/api/docs/guides/text/?utm_source=chatgpt.com))

**这段代码在做什么：**
它让模型不仅回答问题，还尽量按“初学者老师”的方式回答。

**关键逻辑是什么：**
把“怎么回答”与“回答什么问题”分开：

- `instructions`：约束风格、身份、语气、边界
- `input`：当前任务内容

**为什么这样写：**
因为从这一步开始，你就应该逐渐形成“请求不只是一个字符串”的意识。后面讲结构化输出、工具调用时，这种意识会非常重要。

**预期现象：**
你会看到一段更像“老师解释”的输出，而不是随意发挥的文本。

**初学者容易犯什么错：**

- 把很长很乱的业务逻辑全塞进 `instructions`
- 以为 `instructions` 一定能百分百约束模型
- 把 `instructions` 和 `input` 的职责完全混掉

------

### 2.6 给 JavaScript 初学者一个最简对照版

虽然本书默认用 TypeScript，但这里给一个 JavaScript 版本，帮助你降低第一道门槛：

```js
import OpenAI from "openai";

async function main() {
  const client = new OpenAI();

  const response = await client.responses.create({
    model: "gpt-5",
    input: "用一句话解释什么是 Node.js。"
  });

  console.log(response.output_text);
}

main().catch((error) => {
  console.error("运行失败：", error);
  process.exit(1);
});
```

这个版本和 TypeScript 的核心逻辑完全一样。
区别只是：

- 没有类型检查
- 编辑器对参数和返回结构的提示通常会弱一些
- 后面遇到结构化输出、工具调用时，理解成本会更高一点

所以 JS 可以帮助你快速看懂“最小调用长什么样”，但如果你的目标是“写一个可维护的小应用”，还是建议尽早回到 TypeScript 主线。

------

### 2.7 第一次运行失败时，先查这几类问题

这一节非常重要。初学者第一次跑不通，常见原因通常不是“OpenAI SDK 很难”，而是环境细节出了问题。

**第一类：API Key 没有读到**

现象可能是：

- 报认证错误
- 提示没有提供 API key
- 代码看起来没问题，但就是调用失败

先检查：

- `.env` 变量名是不是 `OPENAI_API_KEY`
- 当前进程是否真的加载了它
- 你是不是改了 `.env` 后没有重新运行脚本

官方 SDK README 说明了默认读取 `OPENAI_API_KEY` 的行为，因此变量名拼错是非常常见的第一类错误。([GitHub](https://github.com/openai/openai-node?utm_source=chatgpt.com))

**第二类：环境变量文件根本没生效**

这不是 OpenAI 特有的问题，而是 Node 本地开发里很常见的问题。
`.env` 文件只是“存放配置的文件”，不是“自动生效的魔法”。你需要确保自己的运行方式会把它加载进进程环境。常见做法包括：

- 用支持 env 文件的本地运行方式
- 用 `dotenv` 一类工具手动加载
- 在终端里直接导出环境变量后再运行

如果你发现 `process.env.OPENAI_API_KEY` 是 `undefined`，先不要怀疑 SDK，先怀疑环境变量加载链路。

**第三类：模块系统问题**

现象可能是：

- `Cannot use import statement outside a module`
- TS 能写，运行时报模块错误
- `tsx` / Node 的运行方式和 `tsconfig` 对不上

这通常不是 OpenAI API 问题，而是你的 TS / Node 运行配置问题。
所以我前面才建议先用一个尽量稳定的最小配置，不要把精力浪费在老旧模块写法上。

**第四类：网络请求失败**

官方 API Overview 说明 REST API 本质上就是 HTTP 请求，所以只要是 HTTP 可能遇到的问题，这里都可能遇到，比如网络不可达、代理问题、DNS 问题、请求超时。([OpenAI 开发者](https://developers.openai.com/api/reference/overview/?utm_source=chatgpt.com))

你可以先做最基础判断：

- 网络是否正常
- 终端是否能访问外部网络
- 是否有公司网络 / 代理 / 防火墙限制

**第五类：模型名或请求字段不合适**

如果你从旧教程里抄来参数，很可能和当前主线不一致。
这也是为什么这份笔记坚持用 Responses API 主线，并且建议你参考当前官方文档中的示例，而不是混抄旧时代教程。官方文本生成文档明确把 Responses API 作为新项目推荐路径。([OpenAI 开发者](https://developers.openai.com/api/docs/guides/text/?utm_source=chatgpt.com))

------

### 2.8 为什么这章还不急着封装 `src/lib/openai.ts`

你可能已经开始想：
“是不是应该立刻建一个 `src/lib/openai.ts`，把 client 抽出来？”

答案是：**可以，但先别急。**

这章最重要的是让你彻底明白一个最小脚本怎么跑通。
如果你一开始就引入太多“工程结构正确性”，很容易出现一种情况：目录看上去很专业，但你并没有真正理解：

- client 何时创建
- 请求在哪里发出
- 响应从哪里回来
- 错误在哪一层被捕获

所以这章先把所有核心逻辑放在一个小脚本里，是有意为之。
这不是说真实项目应该一直这么写，而是说：**先学清楚调用闭环，再谈封装。**

到了后面的工程化章节，我们会把这套逻辑逐步迁移到更合理的目录里，比如：

```text
src/
├─ lib/
│  └─ openai.ts
├─ services/
│  └─ chat.ts
└─ routes/
   └─ chat.ts
```

但那是后话。现在你最需要的是：**亲手跑通一次，亲眼看到一次返回。**

------

### 2.9 本章你应该真正掌握了什么

学完这一章，你应该已经建立起这几个很具体的能力：

- 知道官方 JS/TS SDK 的包名就是 `openai`
- 知道当前主线调用方式是 `client.responses.create(...)`
- 知道 API Key 应通过 `OPENAI_API_KEY` 环境变量提供
- 知道 `new OpenAI()` 创建的是客户端，不是“选择模型”
- 知道 `response.output_text` 是读取常见文本输出的一种方便方式
- 知道第一次跑不通时，优先查环境变量、模块配置和网络问题，而不是盲目怀疑模型

如果说第一章解决的是“脑子里的地图”，那这一章解决的就是“手上的第一步”。
从下一章开始，我们不再满足于“能跑”，而是要认真拆开这段最小代码：**客户端、模型、输入、输出，这四者到底各负责什么。*

## 第三章：一次请求到底发生了什么：客户端、模型、输入、输出

第二章里，我们已经把最小示例跑通了。但“能跑通”还不等于“看懂它”。
这一章的任务，就是把那段最小代码拆开，建立一个更稳定的心智模型：**`client` 是什么，`model` 是什么，`input` 和 `instructions` 各管什么，`response` 又到底是什么对象。**
这一步很关键，因为后面你学流式输出、结构化输出、工具调用时，都会反复依赖这里的分层认知。官方文档当前把 Responses API 作为 JS/TS SDK 的主线入口，而它和旧式 Chat Completions 在输入、输出对象形态上都已经有明显区别。([GitHub](https://github.com/openai/openai-node))

### 3.1 先把第二章那段代码“拆层”看一遍

我们先把第二章的最小示例再放一次，但这次不是为了抄，而是为了拆：

```ts
import OpenAI from "openai";

async function main() {
  const client = new OpenAI();

  const response = await client.responses.create({
    model: "gpt-5.4",
    instructions: "你是一名面向初学者的编程老师，回答要清楚、简洁。",
    input: "请解释 JavaScript 和 TypeScript 的关系。",
  });

  console.log(response.output_text);
}

main().catch((error) => {
  console.error("运行失败：", error);
  process.exit(1);
});
```

这段代码里，其实同时出现了四个层级：

| 层级         | 代码里对应什么                     | 它负责什么                       |
| ------------ | ---------------------------------- | -------------------------------- |
| SDK 客户端层 | `const client = new OpenAI()`      | 负责和 OpenAI API 建立“调用入口” |
| 单次请求层   | `client.responses.create({...})`   | 代表这一次具体的模型调用         |
| 请求参数层   | `model`、`instructions`、`input`   | 告诉模型“用谁、怎么答、答什么”   |
| 响应结果层   | `response`、`response.output_text` | 保存这次调用返回的结果           |

如果你先把这四层分开，后面很多混淆就会自动消失。比如：

- `client` 不是模型
- `model` 不是初始化 SDK 的配置
- `input` 不是唯一能控制模型行为的地方
- `response` 也不是“纯字符串”

官方 quickstart 和 SDK README 都是按这个结构来展示最小调用的：先创建客户端，再调用 `responses.create()`，再从响应对象里取 `output_text`。([OpenAI 开发者](https://developers.openai.com/api/docs/quickstart/))

------

### 3.2 `OpenAI` client 到底是什么，初始化时做了什么

先看最容易被一笔带过的这行：

```ts
const client = new OpenAI();
```

它创建的是 **OpenAI 客户端（client）**。
你可以把它理解成：**你项目里“访问 OpenAI API 的总入口”**。以后你要调用文本生成、流式输出、文件上传，或者别的能力，通常都会从这个客户端实例出发。官方 JS/TS SDK README 也是这样组织示例的：`new OpenAI()` 之后，再访问 `client.responses`、`client.files` 等资源。([GitHub](https://github.com/openai/openai-node))

这里还有一个容易被忽略的点：
如果你已经把 `OPENAI_API_KEY` 配置成环境变量，官方 SDK 会默认读取它，所以第二章里 `new OpenAI()` 可以不手动传 `apiKey`。这不是“魔法”，而是 SDK 的默认行为。官方 quickstart 和 SDK README 都明确写了这一点。([OpenAI 开发者](https://developers.openai.com/api/docs/quickstart/))

可以把“client 初始化”理解为两件事：

- 准备好调用 API 所需的基础配置
- 给你一个统一入口，后续所有请求都从这里发出去

但它**没有**做下面这些事：

- 没有替你选模型
- 没有自动发出请求
- 没有保存你这次想问的问题
- 没有自动决定输出格式

这也是为什么“客户端”和“请求参数”一定要分开看。

来看一个常见误写。

**错误示例：把模型当成客户端初始化配置**

```ts
import OpenAI from "openai";

const client = new OpenAI({
  model: "gpt-5.4",
});
```

这个写法的问题不在于“语法一定长这样会报错”这一点，而在于思路已经乱了：
`model` 属于**某次请求的参数**，不是“SDK 客户端的全局身份”。官方示例里，`model` 都是写在 `client.responses.create({...})` 这层，而不是 `new OpenAI({...})` 这层。([OpenAI 开发者](https://developers.openai.com/api/docs/quickstart/))

**正确理解：**

```ts
import OpenAI from "openai";

const client = new OpenAI();

const response = await client.responses.create({
  model: "gpt-5.4",
  input: "你好，请自我介绍一下。",
});
```

**这段代码在做什么：**
客户端负责“连接入口”，请求对象负责“这次具体调用”。

**关键逻辑是什么：**
`client` 是长期可复用的；`create({...})` 里的参数是一次性的。

**为什么这样写：**
因为在真实项目里，同一个客户端实例常常会被多个请求复用，但每次请求的模型、输入、工具、输出格式可能都不同。

**预期现象：**
你可以在同一个项目里保留一个客户端实例，然后为不同场景发起不同请求。

**初学者容易犯什么错：**

- 以为 `new OpenAI()` 时就必须绑定固定模型
- 以为“换模型”就要重新创建整个客户端
- 把所有业务逻辑都塞进客户端初始化阶段

------

### 3.3 `model` 参数不是“初始化 SDK”，而是“这次请求选择谁来回答”

现在看第二层最容易混淆的东西：`model`。

```ts
const response = await client.responses.create({
  model: "gpt-5.4",
  input: "请解释什么是闭包。",
});
```

`model` 的作用非常直接：**告诉 OpenAI，这一次请求你想调用哪个模型来处理。**
它是一次请求的参数，不是 SDK 的身份信息，也不是“安装了哪个 npm 包就只能用哪个模型”。官方 quickstart 当前的 JavaScript 示例就是在 `responses.create()` 里传 `model: "gpt-5.4"`；官方推理模型文档还明确给出了 `gpt-5.4`、`gpt-5-mini`、`gpt-5-nano` 这样的选择路径。([OpenAI 开发者](https://developers.openai.com/api/docs/quickstart/))

这意味着一件很重要的事：
**同一个 client，可以在不同请求里调用不同模型。**

例如：

```ts
import OpenAI from "openai";

const client = new OpenAI();

const detailed = await client.responses.create({
  model: "gpt-5.4",
  input: "请详细解释 TypeScript 的泛型。",
});

const cheaper = await client.responses.create({
  model: "gpt-5-mini",
  input: "请用一句话解释什么是泛型。",
});

console.log("详细版：", detailed.output_text);
console.log("简短版：", cheaper.output_text);
```

这个示例想表达的不是“你现在就该背所有模型名”，而是让你建立正确分层：
**客户端负责调用平台，请求里的 `model` 负责本次选择。** 官方模型与推理指南也说明，不同模型在能力、成本和延迟上会有取舍，因此“模型选择”天然属于请求层决策。([OpenAI 开发者](https://developers.openai.com/api/docs/guides/reasoning/?utm_source=chatgpt.com))

**这段代码在做什么：**
用同一个客户端，发出两次不同模型的调用。

**关键逻辑是什么：**
`client` 可以复用，`model` 可以每次变化。

**为什么这样写：**
因为真实应用往往不是“全站永远只用一个模型”，而是不同场景做不同取舍。

**预期现象：**
两个请求都能成功返回文本，只是风格、长度、速度、成本策略可能不同。

**初学者容易犯什么错：**

- 把 npm 包 `openai` 当成某个固定模型的“专属 SDK”
- 以为 `model` 是“SDK 版本号”一类的东西
- 看到文档里模型名变化，就误以为整个 SDK 用法也变了

------

### 3.4 `input` 和 `instructions`：一个偏“任务内容”，一个偏“行为约束”

这是第三章最值得学透的地方之一。

官方提示工程文档明确说明：`instructions` 用来给模型提供高层行为指令，例如语气、目标、正确回答方式示例等；而且通过 `instructions` 提供的指令，在优先级上会高于 `input` 参数里的普通提示文本。([OpenAI 开发者](https://developers.openai.com/api/docs/guides/prompt-engineering/))

可以先这样理解：

- `input`：你要模型处理的**当前任务内容**
- `instructions`：你希望模型在处理任务时遵循的**总体行为要求**

看一个最简单的对照：

```ts
import OpenAI from "openai";

const client = new OpenAI();

const response = await client.responses.create({
  model: "gpt-5.4",
  instructions: "你是一名耐心的编程老师，回答时先下定义，再给一个简单例子。",
  input: "解释什么是 JavaScript 的闭包。",
});

console.log(response.output_text);
```

这里：

- `input` 决定“要解释闭包”
- `instructions` 决定“按老师风格回答，并且先定义后举例”

**这段代码在做什么：**
给模型同时提供任务和答题方式。

**关键逻辑是什么：**
不要把所有东西都塞进一个大字符串。把“内容”和“规则”拆开，后面会更容易维护。

**为什么这样写：**
因为当你的应用逐渐复杂时，`instructions` 往往会比较稳定，而 `input` 会不断变化。把它们拆开，比把所有提示词揉成一团更清楚。

**预期现象：**
输出不仅会讲闭包，还会更接近“老师解释”的风格。

**初学者容易犯什么错：**

- 把所有要求都堆进 `input`
- 以为 `instructions` 是“可有可无的装饰”
- 以为只要写了 `instructions`，模型就永远 100% 严格执行

接下来再看一个稍微进阶一点的点：**`input` 不一定只是一个简单字符串。**
官方 quickstart 和相关指南展示了两种很常见的写法：

第一种，直接给字符串，适合最简单的文本任务。([OpenAI 开发者](https://developers.openai.com/api/docs/quickstart/))

```ts
const response = await client.responses.create({
  model: "gpt-5.4",
  input: "请用两句话解释什么是 Node.js。",
});
```

第二种，给“带角色和内容”的输入项数组，这种写法更适合多模态输入、对话上下文、文件输入等场景。官方 quickstart 展示了 `input` 里放 `role` 和 `content`，而迁移文档也明确说明：Responses API 使用的是更通用的 **Items**，而不只是旧式 `messages`。([OpenAI 开发者](https://developers.openai.com/api/docs/quickstart/))

```ts
const response = await client.responses.create({
  model: "gpt-5.4",
  input: [
    {
      role: "user",
      content: "请解释 JavaScript 和 TypeScript 的关系。",
    },
  ],
});

console.log(response.output_text);
```

你现在不需要立刻记住所有 item 结构细节，但你应该建立一个认知：
**Responses API 的 `input` 是可以从“简单字符串”逐步升级到“结构化输入项”的。**
这也是为什么后面学图片、文件、工具调用时，我们不需要换一套全新思维，而是在同一个 Responses API 心智模型上扩展。([OpenAI 开发者](https://developers.openai.com/api/docs/guides/migrate-to-responses/))

------

### 3.5 `response` 到底是什么：为什么不是纯字符串，为什么常见示例又总写 `output_text`

第二章里你已经见过这行：

```ts
console.log(response.output_text);
```

很多初学者会自然地以为：
“那 `response` 应该差不多就是个字符串对象吧？”

不是。
**`response` 是一个有结构的响应对象**。官方迁移文档明确说明，Responses API 返回的是一个 typed response object；它和旧式 Chat Completions 返回的 `choices` 数组不同，Responses API 的结果里有 `output` 这一层，里面放的是更通用的 Items。([OpenAI 开发者](https://developers.openai.com/api/docs/guides/migrate-to-responses/?utm_source=chatgpt.com))

这件事非常重要，因为后面你会遇到：

- 文本输出
- 工具调用项
- 推理相关项
- 其他非纯文本输出项

官方提示工程文档专门提醒：**不要假设模型文本一定在 `output[0].content[0].text` 这个位置。** 因为 `output` 数组里往往不止一种东西。官方 SDK 之所以提供 `output_text`，就是为了把所有文本输出聚合成一个更方便使用的字符串快捷入口。([OpenAI 开发者](https://developers.openai.com/api/docs/guides/prompt-engineering/?utm_source=chatgpt.com))

所以你可以这样理解：

- `response`：完整响应对象，信息更全
- `response.output`：更底层、更真实的输出项数组
- `response.output_text`：官方 SDK 给你的文本快捷方式

看一个更适合学习的例子：

```ts
import OpenAI from "openai";

const client = new OpenAI();

const response = await client.responses.create({
  model: "gpt-5.4",
  input: "请简要解释什么是 API。",
});

console.log("完整响应对象的 id：", response.id);
console.log("聚合后的文本输出：", response.output_text);
console.log("底层 output 数组：", response.output);
```

**这段代码在做什么：**
同一次请求里，同时观察“方便读”的结果和“真实结构”的结果。

**关键逻辑是什么：**
`output_text` 很适合入门和纯文本场景；`output` 更适合你后面处理复杂能力时使用。

**为什么这样写：**
因为如果你一直把 SDK 返回值理解成“就是一段字符串”，到了结构化输出和工具调用时会突然断层。

**预期现象：**
你会看到：

- `response.id` 这种元信息
- `response.output_text` 这种便于直接显示的文本
- `response.output` 这种更原始、结构更复杂的数组

**初学者容易犯什么错：**

- 以为 `response` 本身就是最终文本
- 盲目写死 `response.output[0].content[0].text`
- 看到 `output` 是数组就慌，误以为 SDK 变复杂了
  其实这恰恰说明 Responses API 更通用，后续很多能力都能挂在同一个结构里。([OpenAI 开发者](https://developers.openai.com/api/docs/guides/prompt-engineering/?utm_source=chatgpt.com))

------

### 3.6 Responses API 为什么比旧写法更值得先学

这一节不是要展开历史迁移，而是帮你把第三章的认知再钉牢一次。

官方迁移文档明确说，Chat Completions 的输入和输出以 `messages` 与 `choices` 为中心，而 Responses API 则改成了更通用的 **Items** 与 `output`。文档还强调：Items 把不同关注点拆开了，不像旧 Message 那样把很多事情揉在一个对象里。([OpenAI 开发者](https://developers.openai.com/api/docs/guides/migrate-to-responses/))

这对初学者反而是好事。
因为你从一开始就会学到一个更接近平台真实能力边界的模型：

- 文本只是输出的一种
- 工具调用也是输出的一种
- 多模态输入不是“额外接口”，而是 input items 的扩展
- 后续很多高级能力都还是围绕 Responses API 在长出来

也正因为如此，这本笔记才一直把 Responses API 当主线，而把旧式 Chat Completions 放到后面的“历史背景 / 对比理解 / 迁移认知”章节里再处理。官方 SDK README 也把 Responses API 标为 primary API，同时把 Chat Completions 标成 previous standard。([GitHub](https://github.com/openai/openai-node))

------

### 3.7 本章最该记住的几条“别混了”

如果你读完这一章，脑子里能稳定留下下面几句话，这章就值了：

**第一，`client` 不是模型。**
它是你访问 OpenAI API 的客户端入口。([GitHub](https://github.com/openai/openai-node))

**第二，`model` 不是初始化 SDK 的配置。**
它是某一次请求里选择哪个模型来处理任务。([OpenAI 开发者](https://developers.openai.com/api/docs/quickstart/))

**第三，`instructions` 和 `input` 不是一回事。**
前者更像“怎么答”，后者更像“答什么”；而且 `instructions` 的高层约束优先级更高。([OpenAI 开发者](https://developers.openai.com/api/docs/guides/prompt-engineering/))

**第四，`response` 不是纯字符串。**
它是结构化响应对象；`output_text` 只是官方 SDK 提供的便捷入口。([OpenAI 开发者](https://developers.openai.com/api/docs/guides/migrate-to-responses/?utm_source=chatgpt.com))

**第五，Responses API 的心智模型比旧式 `messages + choices` 更通用。**
这正是它适合作为当前学习主线的原因之一。([OpenAI 开发者](https://developers.openai.com/api/docs/guides/migrate-to-responses/))

到这里，你已经不只是“能跑一个 demo”了，而是开始真正看懂一个请求由哪些层组成。
下一章我们会在这个基础上继续往前走：不再只盯着字段含义，而是开始系统练习 **文本生成**——也就是怎样把 Responses API 用得更顺手，写出更稳定、更像真实项目的调用代码。

## 第四章：文本生成入门：把 Responses API 用顺手

前一章我们把“客户端、模型、输入、输出”这几层拆清楚了。
这一章开始进入真正高频的日常用法：**文本生成（text generation）**。官方文本生成指南明确把 **Responses API** 作为新项目的推荐主线；官方 JS/TS quickstart 里的最小示例也是 `client.responses.create(...)` 然后读取 `response.output_text`。这意味着，对大多数 Node.js / TypeScript 初学者来说，先把文本生成这条主线练顺，后面再进入流式、结构化输出、工具调用，会轻松很多。 ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/text/))

### 4.1 最简单的文本生成调用

先看一个最基础、最适合当“手感练习”的版本：

```ts
import OpenAI from "openai";

async function main() {
  const client = new OpenAI();

  const response = await client.responses.create({
    model: "gpt-5.4",
    input: "请用三句话解释什么是 REST API。",
  });

  console.log(response.output_text);
}

main().catch((error) => {
  console.error("运行失败：", error);
  process.exit(1);
});
```

这段代码和第二章的最小示例几乎一样，但现在你应该能更清楚地看出它的意图：

- `client` 是 SDK 客户端
- `responses.create(...)` 是一次具体调用
- `model` 选择本次要用的模型
- `input` 是本次任务内容
- `response.output_text` 是官方 SDK 提供的文本快捷入口，用来聚合响应中的文本内容。官方文档和 SDK README 都使用了这种“最短文本生成路径”作为主示例。 ([OpenAI 开发者](https://developers.openai.com/api/docs/quickstart/))

**这段代码在做什么**
它向模型发送一个简单文本任务，让模型直接输出自然语言答案。

**关键逻辑是什么**
你现在先把注意力集中在“任务描述是否清楚”上，而不是一口气引入很多高级参数。对于文本生成入门来说，最重要的不是“参数写得多”，而是“请求意图写得明白”。

**为什么这样写**
因为官方文本生成指南就是从最简单 prompt 开始，再逐步引入更复杂的提示组织方式。先把最短闭环练熟，比一开始堆很多配置更有学习价值。 ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/text/))

**运行结果或预期现象**
终端会输出一段关于 REST API 的解释。措辞和细节不一定每次完全一样，这是生成式模型的正常表现。

**初学者容易犯什么错**

- 以为“同一个问题每次答案必须一模一样”
- 以为 `response` 本身就是字符串
- 还没把文本生成跑顺，就急着学流式和工具调用

------

### 4.2 给模型加“回答方式”：`instructions` 的价值

只写 `input` 能跑，但很快你就会发现一个问题：
模型知道“要回答什么”，却未必完全知道“你希望它怎么回答”。

这就是 `instructions` 的价值。官方 SDK README 的主示例，就是同时传 `instructions` 和 `input`；官方提示工程指南也把提示词拆成了更清楚的几个部分，其中包括 **Identity（身份）**、**Instructions（规则）**、**Examples（示例）**、**Context（上下文）**。 ([GitHub](https://github.com/openai/openai-node/blob/master/README.md))

先看一个更像真实项目的文本生成示例：

```ts
import OpenAI from "openai";

async function main() {
  const client = new OpenAI();

  const response = await client.responses.create({
    model: "gpt-5.4",
    instructions: [
      "你是一名面向初学者的编程老师。",
      "回答时尽量少用术语。",
      "先给定义，再给一个很小的例子。",
      "总长度控制在 150 字以内。"
    ].join("\n"),
    input: "解释什么是 JavaScript 的闭包。",
  });

  console.log(response.output_text);
}

main().catch((error) => {
  console.error(error);
  process.exit(1);
});
```

**这段代码在做什么**
它不仅告诉模型“解释闭包”，还告诉模型“按老师口吻、用短回答、先定义后举例”。

**关键逻辑是什么**
把“任务内容”和“回答规则”拆开：

- `input` 负责“这次要处理什么”
- `instructions` 负责“处理时遵循什么风格和约束”

**为什么这样写**
因为一旦你的项目进入真实使用场景，很多“回答规则”是相对稳定的，而“具体问题”是不断变化的。把它们拆开，代码更清晰，也更便于后面复用。官方提示工程指南就是按“身份 / 指令 / 示例 / 上下文”的思路来组织提示内容的。 ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/prompt-engineering/))

**运行结果或预期现象**
你会发现输出更像“老师在解释”，而不是泛泛而谈。

**初学者容易犯什么错**

- 把所有要求都写进 `input` 一个大字符串里
- 以为 `instructions` 是可有可无的装饰
- 以为写了 `instructions` 就能 100% 严格控制模型
  后面你会慢慢体会到：**`instructions` 很重要，但“清楚、具体、可执行”的表达方式同样重要。** 官方提示工程文档也强调，要通过规则、结构和示例把预期写清楚。 ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/prompt-engineering/))

------

### 4.3 文本生成要更稳，关键不是“玄学提示词”，而是把任务说清楚

很多初学者第一次接触提示词，会误以为“模型效果不好，是因为我没学会某种神秘写法”。
其实更常见的情况是：**任务本身没有说清楚。**

你可以先比较下面两个版本。

**版本 A：要求过于模糊**

```ts
const response = await client.responses.create({
  model: "gpt-5.4",
  input: "帮我写一下 TypeScript。",
});
```

这个输入的问题不是“完全不能用”，而是目标太模糊。
模型可能会：

- 解释 TypeScript 是什么
- 写一段示例代码
- 给学习建议
- 写成长文概述

也就是说，它不知道你到底要哪一种。

**版本 B：把任务边界讲清楚**

```ts
const response = await client.responses.create({
  model: "gpt-5.4",
  instructions: "你是一名给初学者上课的老师，回答要简短。",
  input: [
    "请完成下面任务：",
    "1. 用 80~120 字解释 TypeScript 是什么；",
    "2. 必须提到它和 JavaScript 的关系；",
    "3. 再给出一个最小类型标注示例；",
    "4. 不要展开讲泛型、接口等进阶内容。"
  ].join("\n"),
});
```

官方提示工程指南建议把提示组织成清楚的结构，例如 Identity、Instructions、Examples、Context；还建议在需要时提供示例，让模型更容易把握你要的输出模式。这个思路本质上就是：**别让模型猜你的需求，要把需求写出来。** ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/prompt-engineering/))

**这段代码在做什么**
它把“写一下 TypeScript”拆成了可执行的小要求：长度、内容范围、必须包含什么、不要展开什么。

**关键逻辑是什么**
让模型更少猜测，更少自由发挥。

**为什么这样写**
因为文本生成的稳定性，很多时候来自任务边界的清晰，而不是来自“词藻很高级的提示词”。

**运行结果或预期现象**
版本 B 的输出通常会更接近你真正想要的内容：短、聚焦、可用。

**初学者容易犯什么错**

- 只给一个模糊目标，然后对输出不满意
- 想要短文，却不写长度约束
- 想要解释，不说受众是谁
- 想要例子，却不明确要求给例子

------

### 4.4 少量示例（few-shot）往往比空泛要求更有效

当你发现“我已经写了规则，但模型还是不够稳定”时，一个很实用的办法是：**给它看你想要的样子。**
官方提示工程指南明确提到 **Examples（示例）** 和 **Few-shot learning（少样本提示）**：你可以通过少量输入/输出示例，让模型学会你期待的回答模式，而不一定一开始就需要 fine-tuning。 ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/prompt-engineering/))

来看一个很适合初学者理解的例子。假设你要做一个“术语解释器”，希望模型每次都按同一个骨架输出：

```ts
import OpenAI from "openai";

const client = new OpenAI();

const instructions = `
# Identity
你是一名术语讲解助手，面向刚入门的前端学习者。

# Instructions
- 每次都按固定格式回答
- 先给一句“是什么”
- 再给一句“为什么重要”
- 最后给一个非常短的小例子
- 总长度不要超过 180 字

# Examples
用户：解释什么是变量
助手：
是什么：变量是用来保存数据的命名容器。
为什么重要：程序需要反复读取和修改数据。
例子：let age = 18;

用户：解释什么是函数
助手：
是什么：函数是一段可以重复调用的代码。
为什么重要：它能把重复逻辑封装起来。
例子：function add(a, b) { return a + b; }
`;

async function main() {
  const response = await client.responses.create({
    model: "gpt-5.4",
    instructions,
    input: "解释什么是对象。",
  });

  console.log(response.output_text);
}

main().catch(console.error);
```

**这段代码在做什么**
它先定义一套固定回答风格，再给两个样例，让模型模仿这个模式回答“对象”。

**关键逻辑是什么**
与其反复说“请保持统一格式”，不如直接给出“统一格式长什么样”。

**为什么这样写**
因为模型对“模式”非常敏感。官方提示工程指南也明确说，few-shot 的作用就是通过少量示例，让模型“看懂你要的输出范式”。 ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/prompt-engineering/))

**运行结果或预期现象**
你通常会得到一个更接近固定模板的回答，而不是每次都换一套组织方式。

**初学者容易犯什么错**

- 示例太多、太长，把简单任务写得很重
- 示例风格彼此不一致，反而让模型混乱
- 示例里要求一种格式，真正期待的却是另一种格式

这里先记一个很实用的经验：
**当你追求“稳定风格”时，示例通常比空喊规则更管用。**
后面学结构化输出时，你会发现那是“比示例更强的一种约束方式”；但在纯文本阶段，few-shot 已经很实用。 ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/prompt-engineering/))

------

### 4.5 什么时候该把文本生成封装成函数

到现在为止，我们写的还都是 demo 风格代码。但你一旦开始在项目里多处使用文本生成，很快就会遇到一个问题：
**难道每个地方都要手写一遍 `new OpenAI()`、`responses.create(...)`、`console.log(...)` 吗？**

通常不是。更合理的做法是：

- 把 SDK 客户端放到公共位置
- 把某类文本任务封装成函数
- 让业务代码调用这个函数，而不是直接拼请求

先看一个很轻量的封装版本。

`src/lib/openai.ts`：

```ts
import OpenAI from "openai";

export const openai = new OpenAI();
```

`src/services/explain.ts`：

```ts
import { openai } from "../lib/openai";

export async function explainTerm(term: string) {
  const response = await openai.responses.create({
    model: "gpt-5.4",
    instructions: [
      "你是一名编程术语老师。",
      "输出面向初学者。",
      "使用“是什么 / 为什么重要 / 小例子”三段式。"
    ].join("\n"),
    input: `请解释：${term}`,
  });

  return response.output_text;
}
```

`scripts/demo.ts`：

```ts
import { explainTerm } from "../src/services/explain";

async function main() {
  const result = await explainTerm("闭包");
  console.log(result);
}

main().catch((error) => {
  console.error("运行失败：", error);
  process.exit(1);
});
```

**这段代码在做什么**
它把“术语解释”这类文本生成任务抽成了一个服务函数。

**关键逻辑是什么**
把“调用 OpenAI”与“业务功能名称”对应起来。以后你看到 `explainTerm("闭包")`，就比看到一大段请求参数更容易理解代码意图。

**为什么这样写**
因为真实项目里，文本生成通常不是孤零零的一次调用，而是业务能力的一部分。把它封装起来，会让后面做错误处理、日志、结构化输出升级时更自然。

**运行结果或预期现象**
`demo.ts` 依然会打印关于“闭包”的解释，但代码结构开始更像小型应用，而不是单文件脚本。

**初学者容易犯什么错**

- 还没搞懂最小调用，就过度封装
- 把所有场景都做成一个“万能生成函数”
- 函数名和业务意图无关，比如全都叫 `askOpenAI()`
  真正更好的方向不是“万能”，而是“按业务能力命名”。这样代码会越来越清楚。

------

### 4.6 从 demo 到一个简单问答服务

再往前一步，你就可以把文本生成放进一个很小的服务函数里，模拟真实接口层的用法。

例如：

```
src/services/chat.ts
import { openai } from "../lib/openai";

export async function answerQuestion(question: string) {
  const response = await openai.responses.create({
    model: "gpt-5.4",
    instructions: [
      "你是一名编程学习助手。",
      "优先给直接答案。",
      "如果用户问题太模糊，先指出模糊点，再给一个最可能的解释。"
    ].join("\n"),
    input: question,
  });

  return response.output_text;
}
```

如果未来你用 Express、Fastify、Next.js Route Handler，这个 `answerQuestion()` 就可以直接被路由层调用。
这样做的好处是，你的“OpenAI 调用逻辑”不会散落在每个接口文件里，而是集中在服务层。虽然这一章不展开完整工程化，但这已经是从“能跑 demo”走向“能维护小应用”的第一步了。官方 SDK 本身就是围绕这种“客户端 + 资源方法”的方式设计的，天然适合被封装进服务层。 ([GitHub](https://github.com/openai/openai-node/blob/master/README.md))

**这段代码在做什么**
它把一个“回答问题”的能力做成了独立函数。

**关键逻辑是什么**
你的业务代码未来关心的是“回答问题”这个能力，而不是每次都重新拼完整请求体。

**为什么这样写**
因为后面你很快会遇到：

- 错误处理
- 日志记录
- 统一模型选择
- 重试和超时策略
  如果不先把文本生成入口收拢起来，这些事情会越来越难做。

**初学者容易犯什么错**

- 一开始就把路由、数据库、OpenAI 调用全部混在一起
- demo 能跑，就继续无限往单文件里加代码
- 把 `instructions` 写死在每个地方，后面改风格会很痛苦

------

### 4.7 这一章先别做的几件事

学到这里，你已经可以比较自然地完成“文本生成”这类基本任务了。
但这时候很容易出现一种冲动：
“既然我会调用了，那我是不是应该立刻把流式、JSON、函数调用、文件、图像都一起加进来？”

先别急。
官方文档把这些能力分别拆成独立指南，就是因为它们对应的是不同层次的问题：文本生成先解决“让模型回答”，流式解决“怎么更早拿到结果”，结构化输出解决“怎么让结果更可解析”，工具调用解决“怎么让模型与应用逻辑协作”。这些不适合在同一个入门章节里一锅炖。 ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/text/))

所以这一章结束时，你最该掌握的是这几件事：

- 能写出一个清楚的文本生成调用
- 知道 `instructions` 和 `input` 如何分工
- 知道用更明确的任务描述来提高输出稳定性
- 知道 few-shot 示例什么时候有帮助
- 知道如何把文本生成封装成项目里的一个小能力函数

而下一章，我们就会进入这条主线里的第一道机制门槛：**流式输出（Streaming）**。
因为官方流式文档明确说明，默认情况下 API 会等整个输出生成完再一次性返回；而流式响应允许你在生成还没结束时，就开始逐步接收和处理内容。也正因如此，流式不是“自动打印”，而是你需要自己消费事件流。 ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/streaming-responses/))第四章：文本生成入门：把 Responses API 用顺手

前一章我们把“客户端、模型、输入、输出”这几层拆清楚了。
这一章开始进入真正高频的日常用法：**文本生成（text generation）**。官方文本生成指南明确把 **Responses API** 作为新项目的推荐主线；官方 JS/TS quickstart 里的最小示例也是 `client.responses.create(...)` 然后读取 `response.output_text`。这意味着，对大多数 Node.js / TypeScript 初学者来说，先把文本生成这条主线练顺，后面再进入流式、结构化输出、工具调用，会轻松很多。 ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/text/))

### 4.1 最简单的文本生成调用

先看一个最基础、最适合当“手感练习”的版本：

```ts
import OpenAI from "openai";

async function main() {
  const client = new OpenAI();

  const response = await client.responses.create({
    model: "gpt-5.4",
    input: "请用三句话解释什么是 REST API。",
  });

  console.log(response.output_text);
}

main().catch((error) => {
  console.error("运行失败：", error);
  process.exit(1);
});
```

这段代码和第二章的最小示例几乎一样，但现在你应该能更清楚地看出它的意图：

- `client` 是 SDK 客户端
- `responses.create(...)` 是一次具体调用
- `model` 选择本次要用的模型
- `input` 是本次任务内容
- `response.output_text` 是官方 SDK 提供的文本快捷入口，用来聚合响应中的文本内容。官方文档和 SDK README 都使用了这种“最短文本生成路径”作为主示例。 ([OpenAI 开发者](https://developers.openai.com/api/docs/quickstart/))

**这段代码在做什么**
它向模型发送一个简单文本任务，让模型直接输出自然语言答案。

**关键逻辑是什么**
你现在先把注意力集中在“任务描述是否清楚”上，而不是一口气引入很多高级参数。对于文本生成入门来说，最重要的不是“参数写得多”，而是“请求意图写得明白”。

**为什么这样写**
因为官方文本生成指南就是从最简单 prompt 开始，再逐步引入更复杂的提示组织方式。先把最短闭环练熟，比一开始堆很多配置更有学习价值。 ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/text/))

**运行结果或预期现象**
终端会输出一段关于 REST API 的解释。措辞和细节不一定每次完全一样，这是生成式模型的正常表现。

**初学者容易犯什么错**

- 以为“同一个问题每次答案必须一模一样”
- 以为 `response` 本身就是字符串
- 还没把文本生成跑顺，就急着学流式和工具调用

------

### 4.2 给模型加“回答方式”：`instructions` 的价值

只写 `input` 能跑，但很快你就会发现一个问题：
模型知道“要回答什么”，却未必完全知道“你希望它怎么回答”。

这就是 `instructions` 的价值。官方 SDK README 的主示例，就是同时传 `instructions` 和 `input`；官方提示工程指南也把提示词拆成了更清楚的几个部分，其中包括 **Identity（身份）**、**Instructions（规则）**、**Examples（示例）**、**Context（上下文）**。 ([GitHub](https://github.com/openai/openai-node/blob/master/README.md))

先看一个更像真实项目的文本生成示例：

```ts
import OpenAI from "openai";

async function main() {
  const client = new OpenAI();

  const response = await client.responses.create({
    model: "gpt-5.4",
    instructions: [
      "你是一名面向初学者的编程老师。",
      "回答时尽量少用术语。",
      "先给定义，再给一个很小的例子。",
      "总长度控制在 150 字以内。"
    ].join("\n"),
    input: "解释什么是 JavaScript 的闭包。",
  });

  console.log(response.output_text);
}

main().catch((error) => {
  console.error(error);
  process.exit(1);
});
```

**这段代码在做什么**
它不仅告诉模型“解释闭包”，还告诉模型“按老师口吻、用短回答、先定义后举例”。

**关键逻辑是什么**
把“任务内容”和“回答规则”拆开：

- `input` 负责“这次要处理什么”
- `instructions` 负责“处理时遵循什么风格和约束”

**为什么这样写**
因为一旦你的项目进入真实使用场景，很多“回答规则”是相对稳定的，而“具体问题”是不断变化的。把它们拆开，代码更清晰，也更便于后面复用。官方提示工程指南就是按“身份 / 指令 / 示例 / 上下文”的思路来组织提示内容的。 ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/prompt-engineering/))

**运行结果或预期现象**
你会发现输出更像“老师在解释”，而不是泛泛而谈。

**初学者容易犯什么错**

- 把所有要求都写进 `input` 一个大字符串里
- 以为 `instructions` 是可有可无的装饰
- 以为写了 `instructions` 就能 100% 严格控制模型
  后面你会慢慢体会到：**`instructions` 很重要，但“清楚、具体、可执行”的表达方式同样重要。** 官方提示工程文档也强调，要通过规则、结构和示例把预期写清楚。 ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/prompt-engineering/))

------

### 4.3 文本生成要更稳，关键不是“玄学提示词”，而是把任务说清楚

很多初学者第一次接触提示词，会误以为“模型效果不好，是因为我没学会某种神秘写法”。
其实更常见的情况是：**任务本身没有说清楚。**

你可以先比较下面两个版本。

**版本 A：要求过于模糊**

```ts
const response = await client.responses.create({
  model: "gpt-5.4",
  input: "帮我写一下 TypeScript。",
});
```

这个输入的问题不是“完全不能用”，而是目标太模糊。
模型可能会：

- 解释 TypeScript 是什么
- 写一段示例代码
- 给学习建议
- 写成长文概述

也就是说，它不知道你到底要哪一种。

**版本 B：把任务边界讲清楚**

```ts
const response = await client.responses.create({
  model: "gpt-5.4",
  instructions: "你是一名给初学者上课的老师，回答要简短。",
  input: [
    "请完成下面任务：",
    "1. 用 80~120 字解释 TypeScript 是什么；",
    "2. 必须提到它和 JavaScript 的关系；",
    "3. 再给出一个最小类型标注示例；",
    "4. 不要展开讲泛型、接口等进阶内容。"
  ].join("\n"),
});
```

官方提示工程指南建议把提示组织成清楚的结构，例如 Identity、Instructions、Examples、Context；还建议在需要时提供示例，让模型更容易把握你要的输出模式。这个思路本质上就是：**别让模型猜你的需求，要把需求写出来。** ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/prompt-engineering/))

**这段代码在做什么**
它把“写一下 TypeScript”拆成了可执行的小要求：长度、内容范围、必须包含什么、不要展开什么。

**关键逻辑是什么**
让模型更少猜测，更少自由发挥。

**为什么这样写**
因为文本生成的稳定性，很多时候来自任务边界的清晰，而不是来自“词藻很高级的提示词”。

**运行结果或预期现象**
版本 B 的输出通常会更接近你真正想要的内容：短、聚焦、可用。

**初学者容易犯什么错**

- 只给一个模糊目标，然后对输出不满意
- 想要短文，却不写长度约束
- 想要解释，不说受众是谁
- 想要例子，却不明确要求给例子

------

### 4.4 少量示例（few-shot）往往比空泛要求更有效

当你发现“我已经写了规则，但模型还是不够稳定”时，一个很实用的办法是：**给它看你想要的样子。**
官方提示工程指南明确提到 **Examples（示例）** 和 **Few-shot learning（少样本提示）**：你可以通过少量输入/输出示例，让模型学会你期待的回答模式，而不一定一开始就需要 fine-tuning。 ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/prompt-engineering/))

来看一个很适合初学者理解的例子。假设你要做一个“术语解释器”，希望模型每次都按同一个骨架输出：

```ts
import OpenAI from "openai";

const client = new OpenAI();

const instructions = `
# Identity
你是一名术语讲解助手，面向刚入门的前端学习者。

# Instructions
- 每次都按固定格式回答
- 先给一句“是什么”
- 再给一句“为什么重要”
- 最后给一个非常短的小例子
- 总长度不要超过 180 字

# Examples
用户：解释什么是变量
助手：
是什么：变量是用来保存数据的命名容器。
为什么重要：程序需要反复读取和修改数据。
例子：let age = 18;

用户：解释什么是函数
助手：
是什么：函数是一段可以重复调用的代码。
为什么重要：它能把重复逻辑封装起来。
例子：function add(a, b) { return a + b; }
`;

async function main() {
  const response = await client.responses.create({
    model: "gpt-5.4",
    instructions,
    input: "解释什么是对象。",
  });

  console.log(response.output_text);
}

main().catch(console.error);
```

**这段代码在做什么**
它先定义一套固定回答风格，再给两个样例，让模型模仿这个模式回答“对象”。

**关键逻辑是什么**
与其反复说“请保持统一格式”，不如直接给出“统一格式长什么样”。

**为什么这样写**
因为模型对“模式”非常敏感。官方提示工程指南也明确说，few-shot 的作用就是通过少量示例，让模型“看懂你要的输出范式”。 ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/prompt-engineering/))

**运行结果或预期现象**
你通常会得到一个更接近固定模板的回答，而不是每次都换一套组织方式。

**初学者容易犯什么错**

- 示例太多、太长，把简单任务写得很重
- 示例风格彼此不一致，反而让模型混乱
- 示例里要求一种格式，真正期待的却是另一种格式

这里先记一个很实用的经验：
**当你追求“稳定风格”时，示例通常比空喊规则更管用。**
后面学结构化输出时，你会发现那是“比示例更强的一种约束方式”；但在纯文本阶段，few-shot 已经很实用。 ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/prompt-engineering/))

------

### 4.5 什么时候该把文本生成封装成函数

到现在为止，我们写的还都是 demo 风格代码。但你一旦开始在项目里多处使用文本生成，很快就会遇到一个问题：
**难道每个地方都要手写一遍 `new OpenAI()`、`responses.create(...)`、`console.log(...)` 吗？**

通常不是。更合理的做法是：

- 把 SDK 客户端放到公共位置
- 把某类文本任务封装成函数
- 让业务代码调用这个函数，而不是直接拼请求

先看一个很轻量的封装版本。

`src/lib/openai.ts`：

```ts
import OpenAI from "openai";

export const openai = new OpenAI();
```

`src/services/explain.ts`：

```ts
import { openai } from "../lib/openai";

export async function explainTerm(term: string) {
  const response = await openai.responses.create({
    model: "gpt-5.4",
    instructions: [
      "你是一名编程术语老师。",
      "输出面向初学者。",
      "使用“是什么 / 为什么重要 / 小例子”三段式。"
    ].join("\n"),
    input: `请解释：${term}`,
  });

  return response.output_text;
}
```

`scripts/demo.ts`：

```ts
import { explainTerm } from "../src/services/explain";

async function main() {
  const result = await explainTerm("闭包");
  console.log(result);
}

main().catch((error) => {
  console.error("运行失败：", error);
  process.exit(1);
});
```

**这段代码在做什么**
它把“术语解释”这类文本生成任务抽成了一个服务函数。

**关键逻辑是什么**
把“调用 OpenAI”与“业务功能名称”对应起来。以后你看到 `explainTerm("闭包")`，就比看到一大段请求参数更容易理解代码意图。

**为什么这样写**
因为真实项目里，文本生成通常不是孤零零的一次调用，而是业务能力的一部分。把它封装起来，会让后面做错误处理、日志、结构化输出升级时更自然。

**运行结果或预期现象**
`demo.ts` 依然会打印关于“闭包”的解释，但代码结构开始更像小型应用，而不是单文件脚本。

**初学者容易犯什么错**

- 还没搞懂最小调用，就过度封装
- 把所有场景都做成一个“万能生成函数”
- 函数名和业务意图无关，比如全都叫 `askOpenAI()`
  真正更好的方向不是“万能”，而是“按业务能力命名”。这样代码会越来越清楚。

------

### 4.6 从 demo 到一个简单问答服务

再往前一步，你就可以把文本生成放进一个很小的服务函数里，模拟真实接口层的用法。

例如：

```
src/services/chat.ts
import { openai } from "../lib/openai";

export async function answerQuestion(question: string) {
  const response = await openai.responses.create({
    model: "gpt-5.4",
    instructions: [
      "你是一名编程学习助手。",
      "优先给直接答案。",
      "如果用户问题太模糊，先指出模糊点，再给一个最可能的解释。"
    ].join("\n"),
    input: question,
  });

  return response.output_text;
}
```

如果未来你用 Express、Fastify、Next.js Route Handler，这个 `answerQuestion()` 就可以直接被路由层调用。
这样做的好处是，你的“OpenAI 调用逻辑”不会散落在每个接口文件里，而是集中在服务层。虽然这一章不展开完整工程化，但这已经是从“能跑 demo”走向“能维护小应用”的第一步了。官方 SDK 本身就是围绕这种“客户端 + 资源方法”的方式设计的，天然适合被封装进服务层。 ([GitHub](https://github.com/openai/openai-node/blob/master/README.md))

**这段代码在做什么**
它把一个“回答问题”的能力做成了独立函数。

**关键逻辑是什么**
你的业务代码未来关心的是“回答问题”这个能力，而不是每次都重新拼完整请求体。

**为什么这样写**
因为后面你很快会遇到：

- 错误处理
- 日志记录
- 统一模型选择
- 重试和超时策略
  如果不先把文本生成入口收拢起来，这些事情会越来越难做。

**初学者容易犯什么错**

- 一开始就把路由、数据库、OpenAI 调用全部混在一起
- demo 能跑，就继续无限往单文件里加代码
- 把 `instructions` 写死在每个地方，后面改风格会很痛苦

------

### 4.7 这一章先别做的几件事

学到这里，你已经可以比较自然地完成“文本生成”这类基本任务了。
但这时候很容易出现一种冲动：
“既然我会调用了，那我是不是应该立刻把流式、JSON、函数调用、文件、图像都一起加进来？”

先别急。
官方文档把这些能力分别拆成独立指南，就是因为它们对应的是不同层次的问题：文本生成先解决“让模型回答”，流式解决“怎么更早拿到结果”，结构化输出解决“怎么让结果更可解析”，工具调用解决“怎么让模型与应用逻辑协作”。这些不适合在同一个入门章节里一锅炖。 ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/text/))

所以这一章结束时，你最该掌握的是这几件事：

- 能写出一个清楚的文本生成调用
- 知道 `instructions` 和 `input` 如何分工
- 知道用更明确的任务描述来提高输出稳定性
- 知道 few-shot 示例什么时候有帮助
- 知道如何把文本生成封装成项目里的一个小能力函数

而下一章，我们就会进入这条主线里的第一道机制门槛：**流式输出（Streaming）**。
因为官方流式文档明确说明，默认情况下 API 会等整个输出生成完再一次性返回；而流式响应允许你在生成还没结束时，就开始逐步接收和处理内容。也正因如此，流式不是“自动打印”，而是你需要自己消费事件流。 ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/streaming-responses/))

## 第五章：流式输出（Streaming）：为什么不是“加个参数就自动打印”

前面几章里，我们看到的都是“等模型把整段答案生成完，再一次性返回”的模式。官方流式指南明确说明：默认情况下，请求会等完整输出生成后再通过一次 HTTP 响应返回；而把 `stream` 设为 `true` 后，Responses API 会通过 **Server-Sent Events（SSE）** 把结果边生成边发回来。官方也特别推荐：如果你要做流式，优先用 **Responses API**，因为它是围绕流式事件专门设计的。([OpenAI 开发者](https://developers.openai.com/api/docs/guides/streaming-responses/?utm_source=chatgpt.com))

这一章要解决的核心问题不是“怎么把 `stream: true` 写上去”，而是这三件更关键的事：
第一，流式返回的到底是什么；第二，为什么它不是自动打印；第三，如何在 Node.js 里把它接住、显示出来、甚至继续转发给前端。官方 quickstart 和 SDK README 都给出了最基本的 JS 流式入口：`await client.responses.create({ ..., stream: true })`，然后用 `for await ... of` 迭代这个流。([OpenAI 开发者](https://developers.openai.com/api/docs/guides/streaming-responses/))

### 5.1 什么是流式响应，什么时候该用

先把直觉建立起来。
非流式像这样：你发问题，服务端安静等完整答案出来，然后一次性把整段文本交给你。
流式像这样：你发问题，模型一边生成，服务端一边把片段陆续往外推，所以用户能更早看到开头内容。官方流式指南就是这样定义它的：**让你在完整回答尚未结束时，就开始打印或处理前面的输出。** ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/streaming-responses/?utm_source=chatgpt.com))

它特别适合这几类场景：

- 回答可能比较长，用户不想一直盯着空白界面
- 聊天界面想做“字一个个冒出来”的感觉
- 你想一边接收文本，一边做增量处理
- 你后面要把模型输出继续转发给浏览器客户端

但它不是所有场景都更好。
如果你的目标是“拿到一个稳定的最终 JSON 再解析”，或者“整个结果很短，一次性返回也很快”，那流式未必值得增加复杂度。官方流式指南还专门提醒了一个生产问题：**流式会让内容审核更难**，因为你拿到的是不完整的中间片段，而不是完整最终结果。([OpenAI 开发者](https://developers.openai.com/api/docs/guides/streaming-responses/))

另外，别把这里的 HTTP 流式和 Realtime API 混为一谈。
这一章讲的是 **`stream=true` + SSE** 的 HTTP 流式；而官方 Realtime API 讲的是 WebRTC / WebSocket 等更低延迟、支持音频和更强交互的接口，适合语音代理等场景。也就是说，“流式输出”不等于“Realtime”。([OpenAI 开发者](https://developers.openai.com/api/docs/guides/streaming-responses/?utm_source=chatgpt.com))

------

### 5.2 在 SDK 里，流式返回的不是字符串，而是“事件流”

这是第五章最容易帮你纠正误区的一点。
很多初学者看到 `stream: true`，会下意识以为返回值像这样：

```ts
const text = await client.responses.create({
  model: "gpt-5.4",
  input: "写一段自我介绍",
  stream: true,
});
```

然后再想当然地认为 `text` 是“会一点点变长的字符串”。
不是。官方流式指南和 SDK README 都表明：在 JS/TS 里，你拿到的是一个**可异步迭代的事件流**，需要用 `for await (const event of stream)` 去消费。Responses API 的流式还是**语义化事件（semantic events）**，不是随便一坨文本块。([OpenAI 开发者](https://developers.openai.com/api/docs/guides/streaming-responses/))

官方流式指南还给出了非常关键的一点：
如果你用 SDK，每个事件都是带类型的实例，而且你也可以通过 `event.type` 去识别事件种类。对于“纯文本流式”最常见的几个事件，官方列出的就是：

- `response.created`
- `response.output_text.delta`
- `response.completed`
- `error` ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/streaming-responses/))

所以你应该把“流式响应”理解成：
**服务器持续发来一连串事件，你的程序自己决定要监听哪些事件、怎么处理这些事件。**

------

### 5.3 先写一个最小可运行的终端流式示例

先看最小版本。这个版本的目标不是封装得多漂亮，而是让你亲眼看到：**流式不是一次性 `console.log(response.output_text)`，而是自己逐个事件处理。**

```
scripts/stream-demo.ts
import OpenAI from "openai";

async function main() {
  const client = new OpenAI();

  const stream = await client.responses.create({
    model: "gpt-5.4",
    input: "请用通俗语言解释什么是 HTTP，并举一个生活类比。",
    stream: true,
  });

  let fullText = "";

  for await (const event of stream) {
    if (event.type === "response.output_text.delta") {
      process.stdout.write(event.delta);
      fullText += event.delta;
    }

    if (event.type === "response.completed") {
      process.stdout.write("\n\n");
      console.log("最终拼接结果：");
      console.log(fullText);
    }

    if (event.type === "error") {
      console.error("流式事件报错：", event);
    }
  }
}

main().catch((error) => {
  console.error("运行失败：", error);
  process.exit(1);
});
```

这段代码的写法，是沿着官方的事件模型来组织的：

- 用 `stream: true` 开启 Responses API 流式
- 用 `for await ... of` 逐个读取事件
- 针对 `response.output_text.delta` 做增量文本处理
- 在 `response.completed` 时收尾
  官方文档已经明确说明了这种基本调用方式，以及“最常见要监听的文本事件”就是这些。([OpenAI 开发者](https://developers.openai.com/api/docs/guides/streaming-responses/))

**这段代码在做什么**
它一边从流里拿到文本增量，一边实时打印到终端，同时手动把这些片段拼成最终完整文本。

**关键逻辑是什么**
流式时，“最终答案”不是 SDK 自动帮你打印出来的，而是你自己在增量事件里一点点处理出来的。

**为什么这样写**
因为这最能帮助你建立正确认知：
`stream` 是事件来源，`event.type` 是路标，`event.delta` 是其中一种常见的文本增量负载。

**运行结果或预期现象**
终端里会逐步出现回答内容，而不是等很久后突然整段出现。等到 `response.completed` 事件到来后，再打印完整拼接结果。

**初学者容易犯什么错**

- 还按非流式思路去读 `response.output_text`
- 只打印整个 `event`，却没处理自己真正关心的 `delta`
- 以为 `stream: true` 后 SDK 会自动替你做逐字打印

------

### 5.4 为什么“流式不是自动打印”这件事一定要想明白

这一点值得单独强调。
非流式时，你拿到的是一个已经完成的响应对象，所以 `console.log(response.output_text)` 很自然。
但流式时，你拿到的是一连串还在生成中的事件，所以“打印文本”只是其中一种处理方式，不是这个 API 的本质。官方流式指南明确把它描述为：你可以**打印或处理**输出开头部分，而不是说“API 会自动显示文本”。([OpenAI 开发者](https://developers.openai.com/api/docs/guides/streaming-responses/?utm_source=chatgpt.com))

这背后其实是一个很重要的工程思想：
**流式的核心价值不只是“早点看到字”，而是“你获得了对生成过程的控制权”。**
比如你完全可以不用 `process.stdout.write()`，而是：

- 把增量文本推给网页前端
- 按句子切分后再显示
- 一边收流，一边统计 token 或字符长度
- 监听工具调用相关事件，而不只是文本事件

官方流式事件列表本身也说明了这一点：Responses API 的流式事件不只有文本，还包括输出项、函数调用参数、文件搜索、代码解释器等事件类型。([OpenAI 开发者](https://developers.openai.com/api/docs/guides/streaming-responses/))

所以“流式不是自动打印”这句话，不是实现细节，而是心智模型。
你拿到的是**事件**，不是“会自己显示的答案”。

------

### 5.5 在终端打印流，和在服务端转发流，是两回事

前面的 `process.stdout.write()` 只适合本地脚本或 CLI。
一旦你要做 Web 应用，通常不会直接在 Node 服务端把流打印出来，而是要**把流继续转发给浏览器**。官方 SDK 仓库里有一个 Express 示例，展示了“服务端从 OpenAI 收流，再把数据分块写给客户端”的思路；虽然那个示例使用的是 Chat Completions 流式，但“服务端作为中间层转发流”的工程思路是完全一致的。([GitHub](https://github.com/openai/openai-node/blob/master/examples/stream-to-client-express.ts))

下面给一个更贴近我们这份笔记主线、基于 Responses API 的简化版示意。

```
src/routes/stream.ts
import type { Request, Response } from "express";
import { openai } from "../lib/openai";

export async function streamAnswer(req: Request, res: Response) {
  const question = String(req.body?.question ?? "");

  res.setHeader("Content-Type", "text/plain; charset=utf-8");
  res.setHeader("Cache-Control", "no-cache");
  res.setHeader("Connection", "keep-alive");

  try {
    const stream = await openai.responses.create({
      model: "gpt-5.4",
      input: question,
      stream: true,
    });

    for await (const event of stream) {
      if (event.type === "response.output_text.delta") {
        res.write(event.delta);
      }

      if (event.type === "response.completed") {
        res.end();
      }

      if (event.type === "error") {
        res.write("\n[stream error]");
        res.end();
      }
    }
  } catch (error) {
    console.error("streamAnswer failed:", error);
    if (!res.headersSent) {
      res.status(500).send("stream failed");
      return;
    }
    res.end();
  }
}
```

**这段代码在做什么**
它不是把流显示在服务端终端，而是把文本增量继续写给 HTTP 响应，让前端边收边显示。

**关键逻辑是什么**
服务端在这里承担的是“安全中间层”角色：
前端不直接拿 API Key 调 OpenAI，而是请求你自己的服务端；服务端再代表前端去接 OpenAI 的流，并把安全可控的结果往回转发。

**为什么这样写**
因为这正是前面几章一直强调的那条主线：
**OpenAI 调用通常放在服务端更合理、更安全。**
而流式只是在这个主线上，把“一次性返回”换成了“边生成边转发”。

**运行结果或预期现象**
浏览器客户端如果按流式方式读取响应，会逐步看到文本，而不是等整个答案完成后才一起出现。

**初学者容易犯什么错**

- 在服务端 `console.log()` 了流，却忘了 `res.write()` 给前端
- 只在结束时 `res.send()`，结果就失去了流式意义
- 前端读响应时还按一次性 JSON 解析思路处理

------

### 5.6 流式处理中断、超时和用户体验，要提前想

流式一旦进入真实应用，就不只是“有没有内容出来”这么简单了。
因为流式是持续的事件序列，所以你要提前考虑：如果网络断了、用户取消了、服务端异常了、模型还没生成完就被中断了，界面应该怎么办。官方 API 文档说明 OpenAI 提供的是 REST 与 streaming API；而官方流式指南也把 `error` 作为需要监听的关键事件之一。([OpenAI 开发者](https://developers.openai.com/api/reference/overview/?utm_source=chatgpt.com))

在工程上，至少要做好这几件事：

- 前端 / CLI 上给用户一个“正在生成”的状态
- 支持取消请求或在断流时提示“输出已中断”
- 不要把“已经显示出来的部分”误当作“完整最终答案”
- 在服务端记录流式过程中的错误，方便排查

可以先看一个简化的 Node.js CLI 处理版本：

```ts
import OpenAI from "openai";

async function main() {
  const client = new OpenAI();

  let fullText = "";

  try {
    const stream = await client.responses.create({
      model: "gpt-5.4",
      input: "写一段 200 字以内的 Node.js 入门介绍。",
      stream: true,
    });

    for await (const event of stream) {
      if (event.type === "response.output_text.delta") {
        process.stdout.write(event.delta);
        fullText += event.delta;
      }

      if (event.type === "error") {
        console.error("\n流式事件异常：", event);
      }
    }

    console.log("\n\n最终缓存文本：", fullText);
  } catch (error) {
    console.error("\n请求失败：", error);
  }
}

main();
```

这里故意把两层错误分开：

- `for await` 里面的 `event.type === "error"`：处理流里的错误事件
- 最外层 `catch`：处理请求本身失败、网络问题、认证问题等更外层异常
  这样的分层，在后面的错误处理章节会继续展开。

------

### 5.7 流式不是一定更快，也不是一定更简单

这是第五章最需要主动提醒你的误区。

**误区一：流式一定更快。**
更准确地说，流式通常能让用户**更早看到第一部分内容**，但不等于“总耗时一定更短”。有时候总生成时间差别不大，只是用户体感更好。这个区别很重要：**流式优化的是感知延迟，不总是绝对完成时间。**

**误区二：流式只是多加一个参数。**
从 API 入口看，确实只是多了 `stream: true`；但从程序处理逻辑看，你已经从“拿一个最终对象”切换成了“消费一连串事件”。这会影响你的日志、前端显示、错误处理、审核、缓存策略。官方流式文档列出了一整套事件类型，也专门提醒了生产中的 moderation 风险，这恰恰说明它不是“只多一个参数”那么简单。([OpenAI 开发者](https://developers.openai.com/api/docs/guides/streaming-responses/))

**误区三：流式和 Realtime 是一回事。**
不是。
这一章讲的是 HTTP + SSE 流式；Realtime 是另一套更适合低延迟音频、多模态实时交互的接口。官方文档明确把它们分开介绍。([OpenAI 开发者](https://developers.openai.com/api/docs/guides/streaming-responses/?utm_source=chatgpt.com))

**误区四：流式拿到的每一段都能立刻当最终结果使用。**
也不是。
你收到的是中间增量。只有当流完整结束，或者你拿到了对应完成事件时，才能更有把握地把它当作“这轮输出已经结束”。

------

### 5.8 本章你应该真正掌握了什么

学完这一章，你应该已经把下面几件事想明白了：

- `stream: true` 开启的是 **SSE 流式事件**，不是“自动打印模式” ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/streaming-responses/?utm_source=chatgpt.com))
- 在 JS/TS SDK 里，流式结果要用 `for await ... of` 去消费 ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/streaming-responses/))
- Responses API 的流式是**语义化事件流**，常见文本事件包括 `response.created`、`response.output_text.delta`、`response.completed`、`error` ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/streaming-responses/))
- 流式输出的核心不是“字会自己冒出来”，而是“你要自己处理事件、自己决定怎么展示”
- 在真实项目里，服务端通常负责接 OpenAI 的流，再把合适的数据安全地转发给前端
- 流式改善的主要是用户体感，不一定是总耗时；同时它会让审核和错误处理变得更复杂 ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/streaming-responses/))

到这里，文本生成这条主线已经从“完整返回”进化到“增量返回”了。
下一章我们会继续往前走，但方向会发生一个变化：不再关注“结果什么时候到”，而是关注“结果长什么样”。也就是——**结构化输出（Structured Outputs）**。

## 第六章：结构化输出（Structured Outputs）：让模型按你要的结构说话

前一章我们关心的是“结果什么时候到”，也就是流式输出。
这一章换一个角度，关心的是“结果长什么样”。很多初学者第一次接触这类需求时，会说：“那我让模型直接输出 JSON 不就行了？”
这句话只对了一半。因为“输出看起来像 JSON”并不等于“它一定符合你要的字段结构”。OpenAI 的 **Structured Outputs** 就是用来解决这个问题的：它让模型按你提供的 **JSON Schema** 生成结构化结果，而不只是“尽量像 JSON”。官方文档把它定义为：模型输出会遵循你提供的 JSON Schema，从而避免缺字段、枚举值乱写等问题；同时官方也明确建议：**能用 Structured Outputs 时，优先用它，而不是只用 JSON mode。** ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/structured-outputs/))

对这份笔记的主线来说，你现在只需要先抓住两个结论：
第一，**Structured Outputs 不是“让模型别废话”的小技巧，而是一种输出约束机制。**
第二，在 **Responses API** 里，它的接口形状和旧教程里常见的 Chat Completions 不一样：当前主线用的是 `text.format`，不是旧式 `response_format`。官方迁移文档专门写了这一点。 ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/migrate-to-responses/))

### 6.1 为什么“让模型返回 JSON”经常还不够

先看一个你很可能会自然写出来的版本：

```ts
import OpenAI from "openai";

const client = new OpenAI();

const response = await client.responses.create({
  model: "gpt-5.4",
  instructions: "请把结果以 JSON 格式返回。",
  input: "把这句话提取成事件：明天下午 3 点，Aero 和 Bob 在会议室开项目评审会。",
});

console.log(response.output_text);
```

这段代码的问题不是“完全不能用”，而是**它缺少可验证的结构约束**。
模型也许会输出：

```json
{
  "title": "项目评审会",
  "time": "明天下午3点",
  "people": ["Aero", "Bob"],
  "location": "会议室"
}
```

但下一次也许会变成：

```json
{
  "event_name": "项目评审会",
  "date_time": "tomorrow 3pm",
  "participants": ["Aero", "Bob"],
  "place": "会议室"
}
```

从“人类读起来差不多”的角度看，这两个 JSON 都还能理解；
但从“程序能不能稳定解析”的角度看，它们已经是两种不同结构了。

这正是 Structured Outputs 要解决的问题。官方文档明确说明，它能确保模型输出遵循你提供的 JSON Schema，因此你不用再担心遗漏必填字段，或者输出了不合法的枚举值。官方还把它的好处总结成三点：

- 更可靠的类型安全
- 可以程序化识别拒答
- 不需要再靠特别重的提示词强行逼格式 ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/structured-outputs/))

所以这一章最重要的认知就是：
**“合法 JSON”只是最低要求；“符合你的 schema”才是真正能接进业务代码的关键。** ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/structured-outputs/))

------

### 6.2 Structured Outputs 和 JSON mode，到底差在哪

这两个概念特别容易混。
官方文档把 **Structured Outputs** 直接定义为 **JSON mode 的进化版**。两者都能让输出是有效 JSON，但只有 Structured Outputs 会保证**遵循你指定的 schema**；JSON mode 只保证“这是合法 JSON”，不保证字段名、字段类型、必填项一定符合你的预期。官方因此明确建议：**如果条件允许，优先用 Structured Outputs，而不是 JSON mode。** ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/structured-outputs/))

把它们放进一个初学者视角的对比表里会更直观：

| 能力                          | JSON mode                              | Structured Outputs                          |
| ----------------------------- | -------------------------------------- | ------------------------------------------- |
| 输出是合法 JSON               | 是                                     | 是                                          |
| 保证符合你定义的 schema       | 否                                     | 是                                          |
| 适合直接接业务解析            | 不够稳                                 | 更稳                                        |
| 在 Responses API 里的开启方式 | `text.format: { type: "json_object" }` | `text.format: { type: "json_schema", ... }` |

官方还特别提醒了 JSON mode 的一个坑：
如果你开了 JSON mode，却没有在上下文里明确要求“输出 JSON”，模型可能会一直输出空白，直到打满 token 限制；为防止这种情况，API 甚至会检查上下文里是否出现了 “JSON” 这个词。这个提醒非常能说明问题：**JSON mode 只是更基础的能力，你仍然要自己承担很多格式稳定性和边界处理工作。** ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/structured-outputs/))

所以在这份笔记里，我们会把使用顺序讲得很明确：

- **优先学 Structured Outputs**
- **把 JSON mode 当作更基础、约束更弱的兜底方案**
- **不要把“我让它输出 JSON”误以为“我已经拿到稳定结构化数据了”** ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/structured-outputs/))

------

### 6.3 在 Responses API 里，结构化输出该怎么写

这里要先提醒一个“旧教程陷阱”。
如果你去网上搜很多旧文章，会看到 `response_format` 这个字段。但官方迁移文档已经写得很清楚：**在 Responses API 里，Structured Outputs 的形状不同，应该使用 `text.format`。** 旧式 `response_format` 更多对应 Chat Completions 语境。 ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/migrate-to-responses/))

先看一个最贴近机制本身、也最容易看懂原理的原生 schema 写法。官方 Structured Outputs 指南给出的 Responses API 示例，就是在 `text.format` 里写 `type: "json_schema"`、`name`、`schema`、`strict: true`。 ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/structured-outputs/))

```ts
import OpenAI from "openai";

const client = new OpenAI();

async function main() {
  const response = await client.responses.create({
    model: "gpt-4o-2024-08-06",
    input: [
      {
        role: "system",
        content: "你是一名信息提取助手。请把用户输入提取成结构化事件数据。"
      },
      {
        role: "user",
        content: "明天下午 3 点，Aero 和 Bob 在会议室开项目评审会。"
      }
    ],
    text: {
      format: {
        type: "json_schema",
        name: "calendar_event",
        schema: {
          type: "object",
          properties: {
            title: { type: "string" },
            time: { type: "string" },
            participants: {
              type: "array",
              items: { type: "string" }
            },
            location: { type: "string" }
          },
          required: ["title", "time", "participants", "location"],
          additionalProperties: false
        },
        strict: true
      }
    }
  });

  console.log(response.output_text);
}

main().catch(console.error);
```

**这段代码在做什么**
它告诉模型：不要自由发挥成任意文本，而是必须输出一个叫 `calendar_event` 的 JSON 结构，并且这个结构必须有 `title`、`time`、`participants`、`location` 这些字段。

**关键逻辑是什么**
真正起约束作用的不是 `input` 里那句“请结构化提取”，而是 `text.format` 里的 JSON Schema。
换句话说，**提示词仍然有用，但最终“结构长什么样”这件事，靠的是 schema。**

**为什么这样写**
因为你后面可能会把输出直接交给数据库写入、表单渲染、前端卡片展示、业务规则判断。那时“字段稳定”比“文风优雅”重要得多。

**运行结果或预期现象**
你会拿到一段 JSON 文本，而且它应该符合你定义的 schema。官方文档说明，Structured Outputs 保证的是 schema adherence，也就是遵循你指定的 schema。 ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/structured-outputs/))

**初学者容易犯什么错**

- 在 Responses API 里还写 `response_format`
- 忘了 `additionalProperties: false`，结果模型多输出一堆你没定义的字段
- 以为 `strict: true` 可有可无
  官方示例里明确使用了 `strict: true` 和 `additionalProperties: false`，这正是在把“输出范围”收紧。 ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/structured-outputs/))

还有一个官方文档里的现实提醒也值得你提前知道：
**同一份 schema 第一次请求时，可能会有额外延迟；之后再次使用同一个 schema，就不会再有这部分额外延迟。** 这对真实项目很重要，因为你第一次联调时可能会觉得“怎么结构化输出慢一点”，但那不一定是你的代码有问题。 ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/structured-outputs/))

------

### 6.4 TypeScript + Zod：为什么这会比“手写 JSON Schema + JSON.parse”更舒服

前面那个原生 schema 版本适合理解机制，但一旦进入真实 TS 项目，你很快就会觉得：
“我要手写一份 JSON Schema，再在 TypeScript 里手写一份类型，还要保证两边一直同步？”
官方 Structured Outputs 指南给 JavaScript SDK 的答案就是：可以配合 **Zod** 使用。官方明确写到，Python SDK 和 JavaScript SDK 分别提供了和 Pydantic、Zod 更顺手的集成方式；在 JS/TS 里，Responses API 的官方示例使用的是 `zodTextFormat(...)`，并通过 `responses.parse(...)` 得到 `response.output_parsed`。 ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/structured-outputs/))

先安装依赖：

```bash
npm install zod
```

然后写一个更贴近 TypeScript 学习路径的版本。

```
src/services/extractEvent.ts
import OpenAI from "openai";
import { z } from "zod";
import { zodTextFormat } from "openai/helpers/zod";

const client = new OpenAI();

const CalendarEvent = z.object({
  title: z.string(),
  time: z.string(),
  participants: z.array(z.string()),
  location: z.string(),
});

export type CalendarEvent = z.infer<typeof CalendarEvent>;

export async function extractEvent(text: string): Promise<CalendarEvent | null> {
  const response = await client.responses.parse({
    model: "gpt-4o-2024-08-06",
    input: [
      {
        role: "system",
        content: "你是一名信息提取助手。请把用户输入提取成结构化事件。"
      },
      {
        role: "user",
        content: text
      }
    ],
    text: {
      format: zodTextFormat(CalendarEvent, "calendar_event"),
    },
  });

  return response.output_parsed;
}
scripts/demo.ts
import { extractEvent } from "../src/services/extractEvent";

async function main() {
  const result = await extractEvent("明天下午 3 点，Aero 和 Bob 在会议室开项目评审会。");
  console.log(result);
}

main().catch((error) => {
  console.error("运行失败：", error);
  process.exit(1);
});
```

这套写法和官方 JS 示例非常接近：

- 用 `z.object(...)` 定义结构
- 用 `zodTextFormat(...)` 把 schema 接到 `text.format`
- 用 `client.responses.parse(...)` 获取解析后的结果
- 从 `response.output_parsed` 直接拿到结构化对象 ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/structured-outputs/))

**这段代码在做什么**
它把“事件提取”做成一个真正能返回 TypeScript 对象的服务函数，而不是返回一段 JSON 字符串再让你自己去猜。

**关键逻辑是什么**
你只维护一份 schema 定义，既能帮助请求约束输出，又能帮助 TypeScript 理解返回结构。

**为什么这样写**
因为这正是 TypeScript 在工程实践里的价值：
不是“为了显得更高级”，而是让编辑器、编译器和你的业务代码一起知道“这个对象应该长什么样”。

**运行结果或预期现象**
`console.log(result)` 打出来的应该是一个普通 JS 对象，例如：

```json
{
  "title": "项目评审会",
  "time": "明天下午3点",
  "participants": ["Aero", "Bob"],
  "location": "会议室"
}
```

**初学者容易犯什么错**

- 还在 `responses.create()` 后自己 `JSON.parse(response.output_text)`，结果徒增出错点
- 写了 Zod schema，但没有使用 `responses.parse()` 或 `zodTextFormat(...)`
- 以为 `output_parsed` 是“模型天然自带”的，而不是 parse helper 帮你整理出来的结果

这也是为什么我在第一章特别强调 TypeScript 的学习价值。
结构化输出这一章会把这个价值放大得很明显：**类型提示不只是舒服，而是在帮你把“模型返回什么”变成“程序知道自己拿到了什么”。** ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/structured-outputs/))

------

### 6.5 Structured Outputs 和工具调用（Function / Tool Calling）不是一回事

这里必须提前把边界画清楚，不然下一章你会很容易混。
官方 Structured Outputs 指南明确写了一个判断原则：

- 如果你是想让模型连接你系统里的函数、工具、数据，那应该用 **function calling / tool calling**
- 如果你是想让模型在“回答用户时”输出一个固定结构，那应该用 **structured `text.format`** ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/structured-outputs/))

这两者看起来都像“结构化”，但用途完全不同。

举个很直观的对比：

**场景 A：提取简历信息为对象**
你想得到：

```json
{
  "name": "张三",
  "skills": ["React", "TypeScript"],
  "years_of_experience": 2
}
```

这属于：**Structured Outputs**
因为你要的是“模型对用户内容的结构化回答”。

**场景 B：根据用户问题查询订单状态**
用户问：“我上周那单发货了吗？”
这时模型不应该胡编一个结构化对象，而应该先说：“我需要调用 `getOrderStatus(orderId)` 这个工具”。
这属于：**工具调用**
因为模型是在请求你的程序去访问外部系统。

所以可以先记住一句非常实用的话：
**Structured Outputs 用来“约束回答长什么样”，工具调用用来“让模型请求你执行动作”。** ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/structured-outputs/))

这一章我们只讲前者。下一章会专门把后者拆开讲透。

------

### 6.6 结构化输出不是“从此再也不会出错”

这是初学者很容易走向另一个极端的地方。
你学完 Structured Outputs 后，可能会觉得：“那我以后是不是就不用做边界处理了？”
不是。官方文档明确提醒：即使使用 Structured Outputs，仍然存在一些你要处理的边界情况，比如：

- **模型拒答（refusal）**
- **达到最大 token 限制导致输出不完整**
- 其他导致结果不符合预期的情况 ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/structured-outputs/))

官方还特别强调了“显式拒答可程序化检测”这一点，这是 Structured Outputs 的一个优点。也就是说，模型如果因为安全原因不回答，不是悄悄塞给你一份乱 JSON，而是会有更明确的 refusal 信号。 ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/structured-outputs/))

这对工程实践很重要。你可以先写一个最朴素的防御式版本：

```ts
import OpenAI from "openai";
import { z } from "zod";
import { zodTextFormat } from "openai/helpers/zod";

const client = new OpenAI();

const ResumeSchema = z.object({
  name: z.string(),
  skills: z.array(z.string()),
  years_of_experience: z.number(),
});

async function extractResume(text: string) {
  try {
    const response = await client.responses.parse({
      model: "gpt-4o-2024-08-06",
      input: [
        {
          role: "system",
          content: "你是一名简历信息提取助手。"
        },
        {
          role: "user",
          content: text
        }
      ],
      text: {
        format: zodTextFormat(ResumeSchema, "resume"),
      },
    });

    return {
      ok: true as const,
      data: response.output_parsed,
    };
  } catch (error) {
    console.error("结构化提取失败：", error);
    return {
      ok: false as const,
      error: "parse_failed",
    };
  }
}
```

**这段代码在做什么**
它没有盲目假设“结构化输出一定永远成功”，而是给解析链路留了失败出口。

**关键逻辑是什么**
就算你已经有 schema，也仍然要有错误处理思维。
这和前面几章的原则是一致的：**模型能力很强，但你的程序不能把“成功”当默认真理。**

**为什么这样写**
因为真实项目一定会遇到：

- 输入脏数据
- 模型拒答
- token 截断
- 网络中断
- 请求异常
  结构化输出解决了“格式稳定”的一大块问题，但没有消灭所有失败场景。

**初学者容易犯什么错**

- 以为用了 schema 就不用写 `try/catch`
- 以为 `output_parsed` 一定永远有值
- 只关注“成功路径”，不设计失败回退

------

### 6.7 JSON 解析失败这件事，为什么在 Structured Outputs 时代会轻很多

你在本书的要求里专门提到了“JSON 解析失败”，这正好也是这一章最该解决的一类问题。
如果你走的是“普通文本 + 自己要求它输出 JSON + 自己 `JSON.parse(...)`”这条路，那么失败点很多：

- 模型输出前后多了说明文字
- 字段名漂移
- 少字段
- 多字段
- 类型不对
- 半截 JSON
- 拒答文本根本不是 JSON

而 Structured Outputs 的目标，就是尽量把这些问题前移到“由 API + schema 约束”这一层去解决。官方文档明确说，它能确保模型输出遵循你提供的 JSON Schema，并减少为了稳定格式而写重提示词的需要。 ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/structured-outputs/))

但你仍然要知道一个现实边界：
**Structured Outputs 不是“宇宙无敌 JSON 修复器”，它只是把大量原本要你手动兜底的格式问题，转成了更可靠的 schema 约束与更可检测的失败类型。**
所以你会发现，本章推荐的工程方向不是：

```ts
const obj = JSON.parse(response.output_text);
```

而是更倾向于：

```ts
const response = await client.responses.parse(...);
const obj = response.output_parsed;
```

这也是为什么这一章我会更推荐你在 TypeScript 项目里尽快上 `Zod + responses.parse()` 这条路。
它不是“语法更帅”，而是**能显著降低初学者自己处理 JSON 解析和类型不一致时的心智负担。** ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/structured-outputs/))

------

### 6.8 本章你应该真正掌握了什么

到这里，你应该已经建立起下面这套判断力：

- **“让模型输出 JSON”** 不等于 **“拿到稳定可解析的业务对象”**
- Structured Outputs 的核心价值，是让模型输出遵循你提供的 JSON Schema，而不只是“看起来像 JSON” ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/structured-outputs/))
- 在 **Responses API** 里，当前主线写法是 `text.format`，不是旧式 `response_format` ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/migrate-to-responses/))
- **JSON mode** 只保证合法 JSON，不保证符合你的 schema；官方建议能用 Structured Outputs 时优先用它 ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/structured-outputs/))
- 在 JS/TS 项目里，官方支持配合 **Zod** 使用，并提供了 `zodTextFormat(...)`、`responses.parse(...)`、`response.output_parsed` 这样的更顺手路径 ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/structured-outputs/))
- 结构化输出适合“约束回答长什么样”，而不是“替你访问外部系统”；后者属于工具调用 ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/structured-outputs/))
- 即使有 schema，也仍然要处理拒答、截断、异常等边界情况 ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/structured-outputs/))

如果说前几章让你学会了“怎么问模型”，那这一章让你开始学会“怎么把模型回答接进程序”。
而下一章，我们会继续往前走一步：不再只要求模型**按结构回答**，而是让模型**提出要调用某个函数 / 工具**。也就是——**工具调用（Function Calling / Tool Calling）**。

## 第七章：工具调用（Function Calling / Tool Calling）：模型不是在执行函数，而是在请求你执行函数

上一章我们讲的是“让模型按你要的结构回答”。这一章再往前走一步：**不只是让模型回答，而是让模型在需要的时候“提出调用某个工具”的请求。**
官方文档把工具调用定义成一个**多步循环**：先把可用工具告诉模型，模型返回一个工具调用请求，你的应用在本地或服务端执行真实代码，再把工具结果发回模型，最后模型才给出最终回答；这个过程也可能继续触发更多工具调用。换句话说，工具调用不是“一次请求自动干完所有事”，而是**模型和你的应用之间的一轮轮协作**。([developers.openai.com](https://developers.openai.com/api/docs/guides/function-calling/))

另外还要先分清“工具”的范围。官方文档里，**function** 是工具的一种，它通过 JSON Schema 描述输入参数；除此之外，还有 OpenAI 平台内建工具，比如 web search、file search、code interpreter、remote MCP 等。Responses API 也正是把这些能力统一放在一个更“agent-like”的接口里，所以官方把它称作“agentic by default”。这一章我们先聚焦**你自己定义函数**的这一类，也就是最适合初学者理解的 tool calling 主线。([developers.openai.com](https://developers.openai.com/api/docs/guides/tools/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/migrate-to-responses/)))

### 7.1 什么是工具调用：它不是“模型自己去查数据库”

先用一句最重要的话把误区拆掉：
**工具调用不是模型真的执行了函数，而是模型返回一条结构化指令，请求你的程序去执行函数。**
官方函数调用指南明确把第 3 步写成“在应用侧执行代码”，而不是“模型自己执行代码”；第 4 步则是由你的应用把工具输出再送回模型。([developers.openai.com](https://developers.openai.com/api/docs/guides/function-calling/))

这意味着，模型在工具调用场景里更像一个“调度者”或“决策者”。它会说：
“我认为这里应该调用 `get_weather`，参数是北京、摄氏度。”
但真正有没有这个函数、怎么查、查出来是什么、是否允许执行，**全都由你的程序决定**。([developers.openai.com](https://developers.openai.com/api/docs/guides/function-calling/))

你可以把它和上一章的结构化输出做一个很实用的区分：

- **结构化输出**：模型直接把答案按结构给你
- **工具调用**：模型先说“我需要调用一个工具”，然后等你把工具结果喂回来，再继续回答
  官方 Structured Outputs 指南也专门强调了这个边界：如果你是桥接你自己系统里的功能，应该优先考虑 function calling；如果只是要固定回答格式，则用 `text.format` 的结构化输出。([developers.openai.com](https://developers.openai.com/api/docs/guides/structured-outputs/))

------

### 7.2 什么场景应该用工具调用，而不是纯文本回答

一个简单判断标准是：**如果答案依赖外部真实数据、外部动作或你自己系统里的能力，通常就该考虑工具调用。**
比如：

- 查天气、查汇率、查订单状态
- 搜索你自己的知识库
- 发邮件、发消息、创建工单
- 调用数据库或第三方 API
- 把用户请求转成你后端系统的真实操作

因为这些事情不是模型“想一想”就能可靠得到的，它需要借助外部世界。官方工具文档也正是这样定义 tools 的用途：扩展模型能力，让它能搜索网页、访问文件、调用你自己的函数或第三方服务。([developers.openai.com](https://developers.openai.com/api/docs/guides/tools/))

反过来说，如果你只是想让模型：

- 总结一段文本
- 改写一句话
- 生成一段文案
- 提取固定结构数据

那通常先不必上工具调用。因为这类任务更像“模型自己就能完成的推理与生成”，不一定需要额外调用外部函数。
这也是为什么上一章讲结构化输出时，我们一直强调“结构化输出”和“工具调用”不是一回事。([developers.openai.com](https://developers.openai.com/api/docs/guides/structured-outputs/))

这里再给你一个非常实用的直觉：

**当你说“模型应该帮我做某事”时，先问自己两个问题：**
第一，这件事是不是必须接触我系统外部的真实信息？
第二，这件事是不是最终要由我的程序执行一个动作？
只要有一个答案是“是”，工具调用就很可能比纯文本回答更合适。([developers.openai.com](https://developers.openai.com/api/docs/guides/function-calling/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/tools/)))

------

### 7.3 工具调用的完整流程：先给工具，再收调用，再回传结果

官方函数调用指南把整个流程总结成 5 个高层步骤：

1. 先把工具定义发给模型
2. 模型返回一个 tool call
3. 你的应用执行对应函数
4. 把函数输出作为 `function_call_output` 发回去
5. 模型返回最终回答，或者继续发起更多工具调用。([developers.openai.com](https://developers.openai.com/api/docs/guides/function-calling/))

这 5 步非常值得你记住，因为后面你无论写单工具、双工具，还是更复杂的 agent loop，本质上都没离开这个骨架。

我们先用一个最简单、最适合教学的例子：
做一个 `getWeather` 函数，输入城市和温度单位，输出一段假的天气文本。这里故意不用真实天气 API，是为了让你把注意力放在**调用流程**上，而不是第三方服务细节上。

------

### 7.4 第一步：定义工具，让模型知道“它可以请求什么”

先写一个最小的工具定义和函数本体。

```
src/services/weather.ts
export type WeatherArgs = {
  location: string;
  units: "celsius" | "fahrenheit";
};

export async function getWeather(args: WeatherArgs): Promise<string> {
  const mockData: Record<string, { celsius: string; fahrenheit: string }> = {
    北京: { celsius: "18°C，多云", fahrenheit: "64°F, cloudy" },
    上海: { celsius: "22°C，小雨", fahrenheit: "72°F, light rain" },
    新加坡: { celsius: "30°C，阵雨", fahrenheit: "86°F, showers" },
  };

  const weather = mockData[args.location];

  if (!weather) {
    return `未找到 ${args.location} 的天气数据`;
  }

  return `${args.location} 当前天气：${weather[args.units]}`;
}
```

再写工具定义：

```
src/lib/tools.ts
export const weatherTool = {
  type: "function" as const,
  name: "get_weather",
  description: "获取指定城市的当前天气",
  strict: true,
  parameters: {
    type: "object",
    properties: {
      location: {
        type: "string",
        description: "城市名称，例如：北京、上海、新加坡",
      },
      units: {
        type: "string",
        enum: ["celsius", "fahrenheit"],
        description: "温度单位",
      },
    },
    required: ["location", "units"],
    additionalProperties: false,
  },
};
```

这段工具定义里，有几个点要特别注意。
第一，工具类型是 `function`；第二，参数通过 JSON Schema 描述；第三，官方文档建议在函数工具上使用 `strict: true`，并且在参数 schema 里显式写出 `required` 和 `additionalProperties: false`，这样模型给出的参数会更稳定。([developers.openai.com](https://developers.openai.com/api/docs/guides/function-calling/))

**这段代码在做什么**
它把“你程序里有一个天气函数”翻译成“模型能理解的一份函数说明书”。

**关键逻辑是什么**
模型并不会读取你 TypeScript 里的真实函数签名。
它只看得到你通过 `tools` 传进去的这份工具描述。

**为什么这样写**
因为工具调用的本质不是“把函数传给模型”，而是“把函数的可调用接口描述传给模型”。

**初学者容易犯什么错**

- 只写函数本体，不写 `tools` 描述，结果模型根本不知道这个函数存在
- 把参数写得很随意，没有 `required`、没有 `enum`、没有 `additionalProperties: false`
- 忘了 `strict: true`，导致参数形状更松散
  这些点在官方函数调用指南里都有明确示例和对比。([developers.openai.com](https://developers.openai.com/api/docs/guides/function-calling/))

------

### 7.5 第二步：把工具交给模型，让它决定要不要调用

现在开始第一次请求。

```
scripts/tool-demo.ts
import OpenAI from "openai";
import { weatherTool } from "../src/lib/tools";

const client = new OpenAI();

async function main() {
  const response = await client.responses.create({
    model: "gpt-5.4",
    input: "帮我看看新加坡现在的天气，并用摄氏度回答。",
    tools: [weatherTool],
  });

  console.log(response.output);
}

main().catch(console.error);
```

这里最核心的新参数就是 `tools`。
你把工具定义放进 `tools` 数组里，模型才有机会在这次请求中决定是否调用它。官方函数调用指南和 tools 指南都采用这种模式：把工具列表作为请求的一部分传入，然后由模型返回相应的工具调用项。([developers.openai.com](https://developers.openai.com/api/docs/guides/function-calling/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/tools/)))

而在 Responses API 里，返回结果不再只是旧式 message；它是一个更通用的 response object，`output` 里可能出现 `function_call`、`function_call_output` 等不同类型的 item。官方迁移文档专门说明了这一点：在 Responses API 里，`function_call` 和 `function_call_output` 都是 item 类型，而不是旧时代那种把所有关注点都塞进 message 里。([developers.openai.com](https://developers.openai.com/api/docs/guides/migrate-to-responses/))

**这段代码在做什么**
把“天气函数可用”这件事告诉模型，并观察模型返回了什么。

**关键逻辑是什么**
有了 `tools`，并不等于模型一定会直接给最终自然语言答案；它也可能先返回一个 `function_call` item。

**为什么这样写**
因为工具调用的第一轮，常常不是为了拿最终人类可读答案，而是为了拿到“模型建议调用哪个工具、参数是什么”。

**运行结果或预期现象**
你大概率会在 `response.output` 里看到 `type: "function_call"` 的项目，其中包含 `name`、`arguments`、`call_id` 等字段。官方 API 参考和函数调用指南都明确说明，函数调用项会有这些字段，而 `arguments` 是一个 JSON 字符串。([developers.openai.com](https://developers.openai.com/api/reference/resources/responses/methods/retrieve/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/function-calling/)))

**初学者容易犯什么错**

- 看到 `response.output_text` 为空，就以为调用失败
- 以为模型没回答自然语言就是坏了
- 没意识到此时真正该看的不是 `output_text`，而是 `response.output` 里的 `function_call`

------

### 7.6 第三步：收到 `function_call` 后，由你的程序执行真实函数

现在进入工具调用最关键的一步：**你来执行函数。**

完整闭环看起来像这样：

```ts
import OpenAI from "openai";
import { weatherTool } from "../src/lib/tools";
import { getWeather } from "../src/services/weather";

const client = new OpenAI();

async function main() {
  const firstResponse = await client.responses.create({
    model: "gpt-5.4",
    input: "帮我看看新加坡现在的天气，并用摄氏度回答。",
    tools: [weatherTool],
  });

  const input: Array<unknown> = [];

  for (const item of firstResponse.output) {
    if (item.type !== "function_call") continue;

    if (item.name === "get_weather") {
      const args = JSON.parse(item.arguments);
      const result = await getWeather(args);

      input.push({
        type: "function_call_output",
        call_id: item.call_id,
        output: result,
      });
    }
  }

  const secondResponse = await client.responses.create({
    model: "gpt-5.4",
    tools: [weatherTool],
    input,
  });

  console.log(secondResponse.output_text);
}

main().catch(console.error);
```

这里的核心动作和官方函数调用指南是一致的：

- 遍历 `response.output`
- 找到 `type === "function_call"` 的项
- 解析 `item.arguments` 这个 JSON 字符串
- 执行你自己的函数
- 把结果作为 `type: "function_call_output"`、带上对应 `call_id` 再传回模型。([developers.openai.com](https://developers.openai.com/api/docs/guides/function-calling/))

官方文档还特别说明：传回去的 `function_call_output.output` 通常就是一个字符串；你可以传 JSON 字符串、错误码字符串、纯文本等，格式由你决定。如果函数返回的是文件或图片，也可以传数组对象；如果函数本身没有返回值，比如 `send_email`，也应返回一个表示成功或失败的字符串。([developers.openai.com](https://developers.openai.com/api/docs/guides/function-calling/))

**这段代码在做什么**
第一轮向模型询问；第二轮根据模型要求执行函数；第三轮把函数结果再喂回模型，让它生成对用户可读的最终答案。

**关键逻辑是什么**
`call_id` 是把“这条函数结果”绑定回“哪一次工具调用”的关键线索。
你不是随便发一段字符串回去，而是要告诉模型：“这是对你刚才那条 call 的输出。”

**为什么这样写**
因为工具调用是一个闭环。
模型负责决定“该不该调、调哪个、参数是什么”；你的程序负责“真正执行”；模型最后再负责“基于工具结果组织最终回答”。

**运行结果或预期现象**
`secondResponse.output_text` 现在才更像用户真正想看到的回答，例如“新加坡当前天气是 30°C，阵雨”。

**初学者容易犯什么错**

- 忘了 `JSON.parse(item.arguments)`
- 没把 `call_id` 原样带回去
- 执行完函数后直接 `console.log(result)` 就结束，没有再发第二次请求
- 误以为“只要模型发起了 tool call，就已经算完成了”

------

### 7.7 更贴近真实项目的写法：做一个“工具路由器”

上面那段代码已经能跑通闭环，但如果你的工具不止一个，`if (item.name === "...")` 会越来越乱。
更合理的做法，是做一个小型“工具路由器”。

```
src/lib/toolExecutor.ts
import { getWeather } from "../services/weather";

type ToolArgs = Record<string, unknown>;

export async function callFunction(name: string, args: ToolArgs): Promise<string> {
  switch (name) {
    case "get_weather": {
      return getWeather({
        location: String(args.location),
        units: args.units === "fahrenheit" ? "fahrenheit" : "celsius",
      });
    }

    default:
      return `未知工具：${name}`;
  }
}
scripts/tool-demo.ts
import OpenAI from "openai";
import { weatherTool } from "../src/lib/tools";
import { callFunction } from "../src/lib/toolExecutor";

const client = new OpenAI();

async function main() {
  const firstResponse = await client.responses.create({
    model: "gpt-5.4",
    input: "请告诉我北京天气，再顺便用一句话解释为什么我该带外套。",
    tools: [weatherTool],
  });

  const input: Array<unknown> = [];

  for (const item of firstResponse.output) {
    if (item.type !== "function_call") continue;

    const args = JSON.parse(item.arguments);
    const result = await callFunction(item.name, args);

    input.push({
      type: "function_call_output",
      call_id: item.call_id,
      output: result,
    });
  }

  const secondResponse = await client.responses.create({
    model: "gpt-5.4",
    tools: [weatherTool],
    input,
  });

  console.log(secondResponse.output_text);
}

main().catch(console.error);
```

官方函数调用指南在示例里也用了类似的 `call_function` / `callFunction` 思路：先判断工具名，再把参数路由到对应实现。这个思路非常适合小型应用，因为它让“模型怎么说”和“你的系统怎么做”分层更清楚。([developers.openai.com](https://developers.openai.com/api/docs/guides/function-calling/))

**这段代码在做什么**
把“执行哪个工具”的逻辑收口到一个地方，避免每个调用点都自己写一堆 `if/else`。

**关键逻辑是什么**
工具定义是“给模型看的”；工具执行器是“给你自己程序用的”。
这两个层面应该对应，但不必混写在一起。

**为什么这样写**
因为真实项目里，工具数量一多，就需要有统一入口做参数校验、权限检查、日志、异常处理。

**初学者容易犯什么错**

- 工具一多就把所有业务逻辑塞在一个脚本文件里
- 工具定义和真实执行逻辑完全分离失联，后面维护时很容易对不上
- 只做“名字路由”，不做参数清洗和最基本校验

------

### 7.8 `tool_choice`、并行工具调用，以及“默认让模型决定”是什么意思

到这里，你会自然想到一个问题：
“模型是不是总会自己决定什么时候调用工具？我能不能控制它？”

可以。官方函数调用指南明确说明，`tool_choice` 可以控制工具调用行为：

- 默认是 `"auto"`，模型可选择 0 个、1 个或多个函数
- `"required"` 表示必须调用一个或多个函数
- 也可以强制调用某个特定函数
- 还可以限制当前轮只允许一部分工具可调用。([developers.openai.com](https://developers.openai.com/api/docs/guides/function-calling/))

比如，强制只调用天气函数：

```ts
const response = await client.responses.create({
  model: "gpt-5.4",
  input: "帮我看看上海天气",
  tools: [weatherTool],
  tool_choice: {
    type: "function",
    name: "get_weather",
  },
});
```

这段代码的意义是：
不是让模型自己判断“要不要调天气工具”，而是直接告诉它“这轮就调这个函数”。

另外，官方文档还说明了**并行函数调用**：模型可能在单轮里调用多个函数；如果你不想让它这样做，可以把 `parallel_tool_calls` 设为 `false`，确保这一轮最多 0 个或 1 个工具调用。文档也特别说明：并行函数调用不适用于 built-in tools。([developers.openai.com](https://developers.openai.com/api/docs/guides/function-calling/))

**这段配置在做什么**
它让你从“全自动工具选择”切换到“部分受控工具选择”。

**关键逻辑是什么**
默认自动很方便，但在某些场景下，受控比自动更安全。
例如你只想允许一个低风险查询工具，不想让模型自由挑所有工具。

**为什么这样写**
因为真实系统里，不是所有工具都应该无条件暴露给模型。

**初学者容易犯什么错**

- 以为 `tools` 一传进去，模型就一定会调用
- 以为模型一次只会调用一个工具
- 不理解 `tool_choice` 是“策略控制”，不是“工具定义的一部分”

------

### 7.9 推理模型下，一个用户问题里可能不止一次工具循环

这一点是初学者往往低估的。
官方迁移文档明确说，Responses API 是“agentic by default”，模型可以在一个请求跨度内调用多个工具。官方 reasoning 指南还特别提醒：如果你在 Responses API 里用 reasoning model 做 function calling，**强烈建议把上一次函数调用相关的 reasoning items、function call items、function call output items 一并传回去**；最简单的做法就是用 `previous_response_id`，或者手动把之前的 output items 放回下一次 input。([developers.openai.com](https://developers.openai.com/api/docs/guides/migrate-to-responses/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/reasoning/)))

这背后的意思是：
不要把工具调用想成“第一轮发起，第二轮结束”这么机械。
很多复杂任务会变成：

- 模型先调工具 A
- 你返回工具 A 结果
- 模型发现还要调工具 B
- 你再返回工具 B 结果
- 模型最后才给用户完整答案

所以一个更贴近真实项目的写法，往往是“循环直到没有新的 `function_call` 为止”。

可以先看一个简化版循环框架：

```ts
import OpenAI from "openai";
import { weatherTool } from "../src/lib/tools";
import { callFunction } from "../src/lib/toolExecutor";

const client = new OpenAI();

async function runAgentLoop(userInput: string) {
  let response = await client.responses.create({
    model: "gpt-5.4",
    input: userInput,
    tools: [weatherTool],
  });

  while (true) {
    const toolOutputs: Array<unknown> = [];

    for (const item of response.output) {
      if (item.type !== "function_call") continue;

      const args = JSON.parse(item.arguments);
      const result = await callFunction(item.name, args);

      toolOutputs.push({
        type: "function_call_output",
        call_id: item.call_id,
        output: result,
      });
    }

    if (toolOutputs.length === 0) {
      return response.output_text;
    }

    response = await client.responses.create({
      model: "gpt-5.4",
      tools: [weatherTool],
      input: toolOutputs,
    });
  }
}
```

这段代码不是要你现在就把所有 agent loop 细节都学完，而是让你先建立一个现实认知：
**工具调用经常是循环，不一定是两步走。**
而 Responses API 之所以适合作为主线，也正因为它把这种多工具、多 item 的交互模型设计成了第一等公民。([developers.openai.com](https://developers.openai.com/api/docs/guides/migrate-to-responses/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/function-calling/)))

------

### 7.10 常见误区：把工具调用误解为自动执行，是最危险的一种

这一章最后，必须集中拆一轮误区。

**误区一：模型会自己执行函数。**
不会。真正执行函数的是你的应用。模型只会产出 `function_call`，你的代码再决定是否执行、如何执行、是否拒绝执行。([developers.openai.com](https://developers.openai.com/api/docs/guides/function-calling/))

**误区二：工具定义就是函数实现。**
不是。
工具定义只是“给模型看的接口描述”；真实实现仍然是你项目里的普通 TypeScript / JavaScript 函数。([developers.openai.com](https://developers.openai.com/api/docs/guides/function-calling/))

**误区三：模型给了参数，就可以直接信任。**
也不应该。
即便你使用了 `strict: true` 和较严格的参数 schema，真实项目里仍然应该做服务端校验、权限检查和安全限制。因为工具调用最终连接的是你自己的系统能力，风险要比纯文本回答高。`strict: true` 会让参数形状更稳定，但它不是你的业务安全网。([developers.openai.com](https://developers.openai.com/api/docs/guides/function-calling/))

**误区四：工具调用适合所有结构化任务。**
不是。
如果你只是想让结果长成固定 JSON，很多时候上一章的 Structured Outputs 更直接；工具调用更适合“模型请求你执行动作”这类场景。([developers.openai.com](https://developers.openai.com/api/docs/guides/structured-outputs/))

**误区五：拿到 tool call 就算完成了。**
也不是。
完整流程至少包括：收到调用、执行函数、回传 `function_call_output`、再向模型拿最终回答。([developers.openai.com](https://developers.openai.com/api/docs/guides/function-calling/))

------

### 7.11 本章你应该真正掌握了什么

到这里，你应该已经把工具调用的主线想清楚了：

- 工具调用是**模型和应用之间的多步协作循环**，不是“一次请求自动执行函数” ([developers.openai.com](https://developers.openai.com/api/docs/guides/function-calling/))
- `function` 是工具的一种；Responses API 同时也支持 built-in tools、remote MCP 等更广义的 tools ([developers.openai.com](https://developers.openai.com/api/docs/guides/tools/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/migrate-to-responses/)))
- 你需要先把工具定义通过 `tools` 发给模型，模型才知道可以请求哪些函数 ([developers.openai.com](https://developers.openai.com/api/docs/guides/function-calling/))
- 在 Responses API 里，工具调用结果会出现在 `response.output` 的 item 中，常见类型包括 `function_call` 和 `function_call_output` ([developers.openai.com](https://developers.openai.com/api/docs/guides/migrate-to-responses/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/function-calling/)))
- `arguments` 是 JSON 字符串，需要你自己解析；`call_id` 用来把函数结果对应回具体那次调用 ([developers.openai.com](https://developers.openai.com/api/reference/resources/responses/methods/retrieve/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/function-calling/)))
- `strict: true`、`required`、`additionalProperties: false` 能帮助工具参数更稳定 ([developers.openai.com](https://developers.openai.com/api/docs/guides/function-calling/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/function-calling/)))
- `tool_choice` 和 `parallel_tool_calls` 可以让你更精细地控制工具调用行为 ([developers.openai.com](https://developers.openai.com/api/docs/guides/function-calling/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/function-calling/)))
- 在更复杂的推理场景里，工具调用可能要循环多轮，而不是两步结束 ([developers.openai.com](https://developers.openai.com/api/docs/guides/reasoning/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/migrate-to-responses/)))

如果说前一章解决的是“让模型按结构回答”，那这一章解决的就是“让模型和你的程序协作起来”。
下一章，我们会从“自定义函数工具”往外扩一层，进入一些初学者也很常见、但更偏能力接入的问题：**文件、图像、音频等常见多模态能力，如何通过 SDK 接进来。**

## 第八章：常见多模态与文件能力：文件、图像、音频如何接入 SDK

前一章我们讲的是“模型如何和你的程序协作”。这一章把视野再放宽一点：**官方 JS/TS SDK 不只会处理纯文本，还能接入文件、图像、音频这些非常常见的能力。** 从当前官方文档看，Responses API 本身就支持把**文本、图像、文件**作为输入来生成文本或 JSON；图像生成既可以走 Responses API，也可以走专门的 Images API；音频则主要通过专门的 Audio API 来做转写和语音合成。([developers.openai.com](https://developers.openai.com/api/reference/resources/responses/methods/create/) ([OpenAI 开发者](https://developers.openai.com/api/reference/resources/responses/methods/create/)))

这一章的目标不是把所有多模态能力一次讲满，而是帮你建立一个“够用的地图”：

- **文件输入**：把 PDF、文档、表格等交给模型分析
- **图像理解**：把图片作为输入，让模型描述、识别、总结
- **图像生成**：让模型产出图片文件
- **音频转文字**：把语音文件转成文本
- **文字转语音**：把文本合成音频文件

这样你就能从“只会问答”走到“能处理常见媒体输入输出”的阶段。([developers.openai.com](https://developers.openai.com/api/docs/guides/file-inputs/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/file-inputs/)))

### 8.1 先建立地图：哪些能力还在 Responses 主线里，哪些走专门 API

先把路线图说清楚，不然初学者很容易一上来就混。

**第一类：仍然属于 Responses API 主线的能力**
这包括：

- 文本输入
- 图像输入
- 文件输入
- 文本 / JSON 输出
- 工具调用
  官方 Responses API 参考明确写到：`/responses` 可以接收 text、image input，输出 text 或 JSON，也可以调用自定义代码或内建工具。([developers.openai.com](https://developers.openai.com/api/reference/resources/responses/methods/create/) ([OpenAI 开发者](https://developers.openai.com/api/reference/resources/responses/methods/create/)))

**第二类：虽然和同一个 SDK 有关，但通常走专门 API**
最典型的是音频：

- `audio.transcriptions.create(...)`：语音转文字
- `audio.speech.create(...)`：文字转语音
  官方音频概览页明确把音频能力拆成“构建语音代理、转写音频、生成语音”几类，转写和语音合成都有单独指南。([developers.openai.com](https://developers.openai.com/api/docs/guides/audio/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/audio/)))

**第三类：这一章只点到为止，不作为当前主线**
比如 Realtime、语音代理、实时转写。这些都存在，而且官方文档也有完整指南，但它们更适合放在后面的“进阶方向 / 生态扩展”里，而不是和本章的基础接入混在一起。([developers.openai.com](https://developers.openai.com/api/docs/guides/realtime/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/realtime/?utm_source=chatgpt.com)))

所以这一章你可以先记住一句话：
**能放进 Responses 主线的，优先按 Responses 的心智模型去理解；音频则先按专门的 Audio API 来学。** 这样学习路径最清楚。([developers.openai.com](https://developers.openai.com/api/reference/resources/responses/methods/create/) ([OpenAI 开发者](https://developers.openai.com/api/reference/resources/responses/methods/create/)))

------

### 8.2 文件输入：把 PDF、文档、表格交给模型

这是最容易在真实项目里立刻用上的能力之一。
官方文件输入指南明确说明：OpenAI 模型可以接受 `input_file` 项；在 Responses API 里，你可以通过三种方式提供文件：

- Base64 编码的数据
- Files API 返回的 `file_id`
- 外部 URL。([developers.openai.com](https://developers.openai.com/api/docs/guides/file-inputs/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/file-inputs/)))

官方还说明了不同文件类型的大致处理方式：

- **PDF**：在支持视觉能力的模型上，会提取文本和页面图像
- **普通文档 / 文本文件**：主要提取文本
- **表格文件**：会走表格增强流程
  这说明“把文件交给模型”并不是简单地把字节丢进去，而是平台会根据文件类型做不同处理。([developers.openai.com](https://developers.openai.com/api/docs/guides/file-inputs/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/file-inputs/)))

先看最简单的文件 URL 版本：

```ts
import OpenAI from "openai";

const client = new OpenAI();

async function main() {
  const response = await client.responses.create({
    model: "gpt-5",
    input: [
      {
        role: "user",
        content: [
          {
            type: "input_text",
            text: "请总结这份 PDF 的核心观点，并列出 3 个重点。"
          },
          {
            type: "input_file",
            file_url: "https://www.berkshirehathaway.com/letters/2024ltr.pdf"
          }
        ]
      }
    ]
  });

  console.log(response.output_text);
}

main().catch(console.error);
```

这个写法和官方文件输入指南里的 JS 示例是一致的：在同一个 `content` 数组里同时放 `input_text` 和 `input_file`，其中 `input_file` 可以直接用 `file_url`。([developers.openai.com](https://developers.openai.com/api/docs/guides/file-inputs/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/file-inputs/)))

**这段代码在做什么**
它让模型阅读一个远程 PDF，并按你的要求输出总结。

**关键逻辑是什么**
文件不是“单独上传后自动生效”的，你仍然是在一次具体请求里把“问题”和“文件”一起交给模型。
也就是说，文件输入仍然属于 Responses API 的 `input` 心智模型，只不过 `content` 里多了一类 `input_file` 项。([developers.openai.com](https://developers.openai.com/api/docs/guides/file-inputs/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/file-inputs/)))

**为什么这样写**
因为对初学者来说，URL 文件输入最直观：不需要先处理本地上传，就能先理解“文件如何作为上下文进入模型”。

**运行结果或预期现象**
你会拿到一段自然语言总结，而不是文件原文。

**初学者容易犯什么错**

- 以为“文件能力”要换一套全新接口思维
- 忘了在 `content` 里同时提供问题文本
- 把文件 URL 当成普通文本塞进 `input` 字符串里

------

### 8.3 当文件要重复使用时，用 `Files API + file_id` 更合适

如果文件是你本地的，或者你想在多次请求中复用它，那么直接用 `file_id` 往往更合理。
官方文件输入指南的 JS 示例展示了这种路径：先 `client.files.create(...)` 上传文件，然后在 `responses.create(...)` 的 `input_file` 项里传 `file_id`。示例里上传文件时使用的 `purpose` 是 `"user_data"``。([developers.openai.com](https://developers.openai.com/api/docs/guides/file-inputs/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/file-inputs/)))

```ts
import fs from "fs";
import OpenAI from "openai";

const client = new OpenAI();

async function main() {
  const file = await client.files.create({
    file: fs.createReadStream("docs/report.pdf"),
    purpose: "user_data",
  });

  const response = await client.responses.create({
    model: "gpt-5",
    input: [
      {
        role: "user",
        content: [
          {
            type: "input_file",
            file_id: file.id,
          },
          {
            type: "input_text",
            text: "请用 5 个要点总结这份文档。"
          }
        ]
      }
    ]
  });

  console.log(response.output_text);
}

main().catch(console.error);
```

**这段代码在做什么**
它先把本地 PDF 上传到 OpenAI 文件系统中，再在模型请求里引用这个文件。

**关键逻辑是什么**
上传文件和使用文件是两步：

1. `client.files.create(...)`
2. `input_file` 里传 `file_id`

**为什么这样写**
因为本地文件不能像远程 URL 那样直接被模型读取；另外，如果同一个文件要分析多次，先上传再复用 `file_id` 也更自然。

**运行结果或预期现象**
模型会读取你上传的文件内容，并返回总结文本。

**初学者容易犯什么错**

- 上传完文件后，以为模型会“自动记住它”
- 忘了在后续请求里显式引用 `file_id`
- 把 `file.id` 当成普通文本拼进 prompt 里
  真正有效的做法，是把它放进 `type: "input_file"` 这一层。([developers.openai.com](https://developers.openai.com/api/docs/guides/file-inputs/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/file-inputs/)))

到这里，你应该能形成一个简单判断：

- **一次性远程文档分析**：优先 `file_url`
- **本地文件或要复用的文件**：优先 `Files API + file_id`
- **特别临时的小文件**：也可以考虑 Base64
  官方文档也正是按这三种提供方式来组织文件输入指南的。([developers.openai.com](https://developers.openai.com/api/docs/guides/file-inputs/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/file-inputs/)))

------

### 8.4 图像相关能力：看图和生图要分开理解

这一节特别容易混，所以一定要先分开。

**看图（图像理解 / vision input）**
意思是：把图片作为输入，让模型描述、识别、总结、回答与图有关的问题。
这通常还是走 Responses API 主线。官方图像与视觉指南明确写到：Responses API 可以“分析图像并把图像作为输入”；同时你可以通过 URL、Base64 数据 URL、或 `file_id` 把图片提供给模型。([developers.openai.com](https://developers.openai.com/api/docs/guides/images-vision/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/images-vision/)))

**生图（图像生成 / image generation）**
意思是：让模型产出新图片。
官方图像指南说明，图像生成或编辑既可以走 **Image API**，也可以走 **Responses API**；并且官方把 `gpt-image-1` 描述为当前最新的图像生成模型。([developers.openai.com](https://developers.openai.com/api/docs/guides/images-vision/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/images-vision/)))

这两件事虽然都叫“图像能力”，但对代码来说是两个方向：

- 一个是**图像作为输入**
- 一个是**图像作为输出**

------

### 8.5 图像理解：把图片作为输入交给模型

先看最简单的 URL 版本。官方图像与视觉指南的 JS 示例就是在 `content` 数组里放一个 `input_text` 和一个 `input_image`，其中 `input_image` 使用 `image_url`。([developers.openai.com](https://developers.openai.com/api/docs/guides/images-vision/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/images-vision/)))

```ts
import OpenAI from "openai";

const client = new OpenAI();

async function main() {
  const response = await client.responses.create({
    model: "gpt-4.1-mini",
    input: [
      {
        role: "user",
        content: [
          {
            type: "input_text",
            text: "请描述这张图片的主要内容，并判断它更像照片还是绘画。"
          },
          {
            type: "input_image",
            image_url: "https://api.nga.gov/iiif/a2e6da57-3cd1-4235-b20e-95dcaefed6c8/full/!800,800/0/default.jpg"
          }
        ]
      }
    ]
  });

  console.log(response.output_text);
}

main().catch(console.error);
```

**这段代码在做什么**
它把一张图片和一个问题一起发给模型，让模型基于视觉内容回答。

**关键逻辑是什么**
图像输入不是“替代文本”，而是和文本一起组成一轮更丰富的输入。
你仍然应该通过 `input_text` 明确告诉模型“你希望它做什么”。

**为什么这样写**
因为“给模型一张图”和“问模型关于这张图的问题”是两件配合在一起的事。只给图，不给任务，输出通常会更发散。

**运行结果或预期现象**
你会得到一段关于图片内容的描述性回答。

**初学者容易犯什么错**

- 只给图，不问问题
- 还按纯文本时代的写法，把图片 URL 当成普通字符串 prompt
- 把 `input_image` 和上一章的 `input_file` 完全混为一谈
  虽然它们都属于多模态输入，但语义类型不同。([developers.openai.com](https://developers.openai.com/api/docs/guides/images-vision/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/images-vision/)))

官方文档还明确说，图片输入可以通过三种形式提供：

- 完整 URL
- Base64 data URL
- `file_id`
  而且一个请求里可以放多张图片，只是图片会计入 token 和计费。([developers.openai.com](https://developers.openai.com/api/docs/guides/images-vision/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/images-vision/)))

------

### 8.6 图像生成：通过 Responses API 产出图片文件

如果你希望“模型画出一张图”，那就进入图像生成方向了。
官方图像与视觉指南明确写到：图像生成和编辑可以通过 **Image API** 或 **Responses API** 完成；并且给出了一个 JS 示例：在 `responses.create(...)` 里传入文本输入，同时通过 `tools: [{ type: "image_generation" }]` 请求生成图片，最后从 `response.output` 中筛出 `image_generation_call` 的结果，再把 Base64 写入本地文件。([developers.openai.com](https://developers.openai.com/api/docs/guides/images-vision/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/images-vision/)))

```ts
import OpenAI from "openai";
import fs from "fs";

const client = new OpenAI();

async function main() {
  const response = await client.responses.create({
    model: "gpt-4.1-mini",
    input: "生成一张灰色虎斑猫拥抱一只戴橙色围巾的水獭的插画。",
    tools: [{ type: "image_generation" }],
  });

  const imageData = response.output
    .filter((item) => item.type === "image_generation_call")
    .map((item) => item.result);

  if (imageData.length > 0) {
    fs.writeFileSync(
      "cat-and-otter.png",
      Buffer.from(imageData[0], "base64")
    );
    console.log("图片已保存到 cat-and-otter.png");
  } else {
    console.log("没有拿到图片结果");
  }
}

main().catch(console.error);
```

**这段代码在做什么**
它不是让模型“描述一张画”，而是让模型真正生成图片，并把图片字节保存为 PNG 文件。

**关键逻辑是什么**
图像生成结果不会出现在 `output_text` 里，而是在 `response.output` 的 `image_generation_call` 项里。
这和上一章工具调用的思路有一点像：**不是所有结果都是文本。**

**为什么这样写**
因为图像生成属于多模态输出，最终拿到的是 Base64 图片数据，而不是自然语言。

**运行结果或预期现象**
你的项目目录里会生成一个 `cat-and-otter.png` 文件。

**初学者容易犯什么错**

- 调完图像生成还去读 `response.output_text`
- 看到 `response.output` 不是纯文本就慌
- 忘了把 Base64 转成二进制写文件

这里还要再提醒一个边界：
官方同时提供了 **Responses API** 路径和 **Images API** 路径。对这份笔记的主线来说，我们优先展示 Responses 风格，是为了保持你对“统一输入 / 输出心智模型”的连续性；但你要知道，做纯图片生成产品时，Images API 也是正经主线。([developers.openai.com](https://developers.openai.com/api/docs/guides/images-vision/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/images-vision/)))

------

### 8.7 音频转文字：最实用的入门能力之一

音频这部分我们先从**语音转文字（speech-to-text / transcription）**开始，因为它通常比语音代理、Realtime 更容易立即落地。
官方转写指南说明：

- 转写接口接收音频文件
- 文件上传目前限制为 **25 MB**
- 支持的输入格式包括 `mp3`、`mp4`、`mpeg`、`mpga`、`m4a`、`wav`、`webm`
- `gpt-4o-transcribe` 和 `gpt-4o-mini-transcribe` 支持 `json` 或纯文本输出
  官方 JS quickstart 示例则直接使用 `openai.audio.transcriptions.create(...)`，并从返回值上读取 `.text`。([developers.openai.com](https://developers.openai.com/api/docs/guides/speech-to-text/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/speech-to-text/)))

```ts
import fs from "fs";
import OpenAI from "openai";

const openai = new OpenAI();

async function main() {
  const transcription = await openai.audio.transcriptions.create({
    file: fs.createReadStream("audio/meeting.mp3"),
    model: "gpt-4o-transcribe",
  });

  console.log(transcription.text);
}

main().catch(console.error);
```

**这段代码在做什么**
它读取本地音频文件，把语音内容转成文本，并打印转写结果。

**关键逻辑是什么**
这里走的不是 Responses API，而是 Audio API 的 `transcriptions` 资源。
这正好对应了本章开头讲的“同一个 SDK 下，不同能力可能有不同的主入口”。

**为什么这样写**
因为转写已经是一个非常成熟、非常明确的专门任务，用专门端点更清楚，也更贴近官方文档的组织方式。

**运行结果或预期现象**
终端会打印一段音频转写文本。

**初学者容易犯什么错**

- 还试图把音频文件塞进普通文本生成接口
- 忘了用 `fs.createReadStream(...)`
- 不知道返回值不是 `output_text`，而是 `transcription.text`
- 忽略文件大小与格式限制

官方文档还给出了流式转写示例：`audio.transcriptions.create(...)` 支持 `stream: true`，你可以用 `for await ... of` 逐步消费转写事件。这个能力很实用，但属于“本章知道它存在即可，先不展开”的层级。([developers.openai.com](https://developers.openai.com/api/docs/guides/speech-to-text/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/speech-to-text/)))

------

### 8.8 文字转语音：把文本保存成 MP3 或直接播放

和转写相反，**文字转语音（text-to-speech, TTS）** 是把文本变成可播放的音频。
官方文本转语音指南明确说明，`speech` 端点的三个关键输入是：

1. `model`
2. 要转成音频的 `text`
3. 发声的 `voice`
   官方 JS 示例使用的是 `openai.audio.speech.create(...)`，然后把返回内容转成 `ArrayBuffer` 再写成音频文件。([developers.openai.com](https://developers.openai.com/api/docs/guides/text-to-speech/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/text-to-speech/)))

```ts
import fs from "fs";
import path from "path";
import OpenAI from "openai";

const openai = new OpenAI();

async function main() {
  const speechFile = path.resolve("./speech.mp3");

  const mp3 = await openai.audio.speech.create({
    model: "gpt-4o-mini-tts",
    voice: "coral",
    input: "今天适合把一个小 demo 打磨成真正能用的小应用。",
    instructions: "请用温和、鼓励初学者的语气朗读。",
  });

  const buffer = Buffer.from(await mp3.arrayBuffer());
  await fs.promises.writeFile(speechFile, buffer);

  console.log("语音文件已生成：", speechFile);
}

main().catch(console.error);
```

**这段代码在做什么**
它把一段文本合成为 MP3 文件，并保存到本地。

**关键逻辑是什么**
返回值不是普通 JSON，而是一段音频响应体，所以你需要把它转成二进制再写入文件。

**为什么这样写**
因为对初学者来说，“先生成文件再试听”是最直观的起点，比一上来做实时播放更容易理解。

**运行结果或预期现象**
目录下会生成一个 `speech.mp3`，可以直接播放试听。

**初学者容易犯什么错**

- 以为 TTS 返回的是字符串
- 忘了把 `arrayBuffer()` 转成 `Buffer`
- 只写 `input`，却没意识到 `voice` 也是关键输入
  官方文档把 `model / text / voice` 明确列为这类调用的三大核心输入。([developers.openai.com](https://developers.openai.com/api/docs/guides/text-to-speech/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/text-to-speech/)))

另外，官方文档还说明 Speech API 支持流式音频输出，可以边生成边播放；示例里甚至提供了 `openai/helpers/audio` 里的 `playAudio` 帮助函数。这个方向很适合未来做语音交互或播放器体验，但现在先不展开。([developers.openai.com](https://developers.openai.com/api/docs/guides/text-to-speech/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/text-to-speech/)))

------

### 8.9 这一章真正该先会的，和可以暂时不深挖的

学到这里，你会发现“多模态能力”听起来很多，但真正需要立刻掌握的其实没有那么多。

**建议你先会的**
第一，知道 **文件 / 图像输入仍然能挂在 Responses API 主线里**。
也就是说，你不需要为“多模态输入”重新发明一套完全不同的心智模型：本质上还是 `input` 里的不同 item 类型。([developers.openai.com](https://developers.openai.com/api/reference/resources/responses/methods/create/) ([OpenAI 开发者](https://developers.openai.com/api/reference/resources/responses/methods/create/)))

第二，知道 **文件可以用 URL、`file_id`、Base64**；图像也可以用 **URL、Base64、`file_id`**。
这会帮助你在真实项目里快速做出判断：是临时分析、长期复用，还是本地上传。([developers.openai.com](https://developers.openai.com/api/docs/guides/file-inputs/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/file-inputs/)))

第三，知道 **音频能力先按专门的 Audio API 来理解**。
转写用 `audio.transcriptions.create(...)`，语音合成用 `audio.speech.create(...)`，不要硬把一切都塞回纯文本接口。([developers.openai.com](https://developers.openai.com/api/docs/guides/speech-to-text/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/speech-to-text/)))

**可以暂时不深挖的**

- 实时语音代理
- Realtime API
- 流式实时播放
- 更复杂的图片编辑链路
- 大规模文件检索 / tool search / file search 生态
  这些都存在，也都值得以后学，但不适合在“刚学会基本多模态接入”时一起压过来。([developers.openai.com](https://developers.openai.com/api/docs/guides/realtime/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/realtime/?utm_source=chatgpt.com)))

所以这章结束时，你最应该建立的不是“我已经精通多模态”，而是这句更现实的话：
**我已经知道常见文件、图片、音频能力分别从哪里接入，以及它们和 Responses 主线的关系。**

下一章我们就从“能力接进来了”继续往前走，进入一个真正决定项目能不能长期维护的问题：**错误处理与可观测性**。因为从这里开始，项目痛点往往不再是“会不会调用”，而是“报错了怎么查、失败了怎么兜、线上出了问题怎么定位”。

## 第九章：错误处理与可观测性：不要只会 `console.log(error)`

前面几章，你已经学会了调用 Responses API、做流式输出、做结构化输出、做工具调用，也知道文件、图像、音频能力大致怎么接进来。
从这一章开始，重点会从“功能能不能跑”切到“出了问题怎么查、失败了怎么兜、线上怎么定位”。这很关键，因为官方 JS/TS SDK 本身就提供了比较完整的错误类型、自动重试、超时、请求 ID 和日志能力；如果你只会在 `catch` 里打一个 `console.log(error)`，很多排查线索都会白白丢掉。([github.com](https://github.com/openai/openai-node/blob/master/README.md) ([GitHub](https://github.com/openai/openai-node/blob/master/README.md))

### 9.1 先建立一个现实认知：错误不是例外，而是正常路径的一部分

在真实项目里，OpenAI 调用失败并不稀奇。
可能是 Key 配错了，可能是环境变量没生效，可能是网络抖动、请求超时、速率限制、配额耗尽，也可能是你在结构化输出里自己 `JSON.parse(...)` 时把结果解析炸了。官方错误码指南把 401、429、500、503 等情况都单独列出来了；官方 Node SDK README 也明确说明：连接失败或收到 4xx/5xx 时，SDK 会抛出 `APIError` 的子类。([developers.openai.com](https://developers.openai.com/api/docs/guides/error-codes) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/error-codes/))

所以这一章最重要的出发点是：
**错误处理不是补丁，而是主线设计的一部分。**
你要尽量做到两件事：

- 用户看到的是“可理解的失败提示”
- 开发者拿到的是“足够定位问题的日志线索”

这两件事如果一开始不分层，后面越做越痛。([github.com](https://github.com/openai/openai-node/blob/master/README.md) ([GitHub](https://github.com/openai/openai-node/blob/master/README.md))

------

### 9.2 在 JS/TS SDK 里，先学会“按错误类型处理”

官方 Node SDK README 给了一个非常有用的起点：
当 SDK 连不上 API，或者 API 返回 4xx / 5xx 时，会抛出 `APIError` 的子类；你可以从错误对象上拿到 `status`、`name`、`headers`、`request_id`。README 还列出了常见映射：
400 `BadRequestError`、401 `AuthenticationError`、403 `PermissionDeniedError`、404 `NotFoundError`、422 `UnprocessableEntityError`、429 `RateLimitError`、`>=500` `InternalServerError`，以及无状态码的 `APIConnectionError`。([github.com](https://github.com/openai/openai-node/blob/master/README.md) ([GitHub](https://github.com/openai/openai-node/blob/master/README.md))

先看一个最值得你抄到项目里的基础模板。

```
src/lib/openai.ts
import OpenAI from "openai";

export const openai = new OpenAI({
  maxRetries: 2,
  timeout: 30_000,
});
src/services/ask.ts
import OpenAI from "openai";
import { openai } from "../lib/openai";

export async function ask(question: string) {
  try {
    const response = await openai.responses.create({
      model: "gpt-5.4",
      input: question,
    });

    return {
      ok: true as const,
      data: response.output_text,
      requestId: response._request_id,
    };
  } catch (error) {
    if (error instanceof OpenAI.APIError) {
      return {
        ok: false as const,
        errorType: error.name,
        status: error.status,
        requestId: error.request_id,
        message: error.message,
      };
    }

    return {
      ok: false as const,
      errorType: "UnknownError",
      message: error instanceof Error ? error.message : "未知错误",
    };
  }
}
```

**这段代码在做什么**
它把“成功路径”和“失败路径”都结构化地返回，而不是简单抛给最外层。

**关键逻辑是什么**
先判断是不是 `OpenAI.APIError`。
如果是，就尽量把 `status`、`name`、`request_id` 保留下来；这些信息对排查非常有价值。SDK 官方示例就是这么处理的。([github.com](https://github.com/openai/openai-node/blob/master/README.md) ([GitHub](https://github.com/openai/openai-node/blob/master/README.md))

**为什么这样写**
因为“只打印报错字符串”通常不够。你真正需要的是：

- 这是认证问题还是网络问题
- 是 429 还是 500
- 这次失败对应哪个请求 ID

**运行结果或预期现象**
成功时返回 `ok: true` 和文本；失败时返回 `ok: false` 和足够细的错误信息。

**初学者容易犯什么错**

- `catch (error)` 后只打印一句“请求失败”
- 直接把原始错误对象整包返回给前端
- 丢掉 `request_id`，导致后面很难追查具体请求

------

### 9.3 API Key 配置错误：先查 Key，再查组织 / 项目，再查环境变量链路

这是最常见的第一类问题。
官方错误码指南里，401 相关错误包括：

- `Invalid Authentication`
- `Incorrect API key provided`
- `You must be a member of an organization to use the API`
- `IP not authorized`
  文档给出的原因包括：Key 不对、Key 被删了、Key 属于别的组织或项目、Key 权限不够、账号不在组织里，或者请求 IP 不在 allowlist 里。([developers.openai.com](https://developers.openai.com/api/docs/guides/error-codes) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/error-codes/))

对应到你本地开发时，最常见的检查顺序应该是：

第一步，确认变量名是不是 **`OPENAI_API_KEY`**。
官方 TypeScript 参考和 SDK README 都把 `apiKey: process.env['OPENAI_API_KEY']` 写成默认做法，说明这个变量名就是主线约定。([developers.openai.com](https://developers.openai.com/api/reference/typescript) ([OpenAI 开发者](https://developers.openai.com/api/reference/typescript/))

第二步，确认运行进程里真的读到了值。
最实用的排查不是立刻怀疑 SDK，而是先看：

```ts
console.log("OPENAI_API_KEY loaded:", Boolean(process.env.OPENAI_API_KEY));
```

如果这里是 `false`，问题大概率不在 API 本身，而在你的 `.env` 加载链路、终端进程、运行脚本方式，或者变量名拼写。

第三步，确认这个 Key 真的属于当前组织 / 项目，且没有被删除、撤销或换掉。
官方错误码文档明确提到，Key 错误常见原因包括“属于别的组织 / 项目”“被删除或停用”“本地缓存了旧 Key”。([developers.openai.com](https://developers.openai.com/api/docs/guides/error-codes) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/error-codes/))

你可以把这类问题包装成一个更友好的初始化检查。

```
src/lib/env.ts
export function requireEnv(name: string): string {
  const value = process.env[name];

  if (!value) {
    throw new Error(`缺少环境变量：${name}`);
  }

  return value;
}
src/lib/openai.ts
import OpenAI from "openai";
import { requireEnv } from "./env";

export const openai = new OpenAI({
  apiKey: requireEnv("OPENAI_API_KEY"),
});
```

**这段代码在做什么**
它让“环境变量没生效”在应用启动阶段就暴露出来，而不是等第一次请求时才炸。

**关键逻辑是什么**
把“配置错误”从运行期业务错误，提前成启动期配置错误。

**为什么这样写**
因为“请求发出去才发现没 Key”会让排查路径更绕。

**初学者容易犯什么错**

- `.env` 写了，但进程根本没加载
- 改完 `.env` 不重启脚本
- Key 前后多了空格或换行
- 误以为只要能在本地跑，前端暴露 Key 也没关系
  前面第一章已经讲过：不要把 API Key 放到浏览器前端。这里的目标是让服务端更稳地管理它，而不是让它“更方便泄露”。

------

### 9.4 网络失败、自动重试、超时：不要自己瞎写一层“死循环重试”

官方 Node SDK README 明确写了三件很实用的事：

第一，某些错误默认会自动重试 **2 次**，采用短指数退避。
默认会重试的包括：

- 连接错误
- `408 Request Timeout`
- `409 Conflict`
- `429 Rate Limit`
- `>=500` 内部错误。([github.com](https://github.com/openai/openai-node/blob/master/README.md) ([GitHub](https://github.com/openai/openai-node/blob/master/README.md))

第二，SDK 默认超时时间是 **10 分钟**，可以通过 `timeout` 配置修改。([github.com](https://github.com/openai/openai-node/blob/master/README.md) ([GitHub](https://github.com/openai/openai-node/blob/master/README.md))

第三，超时时会抛出 `APIConnectionTimeoutError`，而且**超时请求默认也会重试两次**。([github.com](https://github.com/openai/openai-node/blob/master/README.md) ([GitHub](https://github.com/openai/openai-node/blob/master/README.md))

这意味着：
你通常不需要一开始就自己写特别复杂的“无限重试器”。更合理的起点是先把 SDK 的默认机制用好，再根据业务场景微调。

例如：

```ts
import OpenAI from "openai";

export const openai = new OpenAI({
  maxRetries: 2,
  timeout: 20_000,
});
```

或者只对某个请求单独改：

```ts
const response = await openai.responses.create(
  {
    model: "gpt-5.4",
    input: "请总结这段文本",
  },
  {
    timeout: 5_000,
    maxRetries: 1,
  }
);
```

**这段代码在做什么**
它分别演示了“全局超时 / 重试策略”和“单次请求覆盖策略”。

**关键逻辑是什么**
不是所有请求都值得等很久。
比如：

- 聊天接口可以容忍短重试
- 后台批处理可以容忍更长超时
- 用户前台点击操作通常不适合无限等待

**为什么这样写**
因为“超时”和“重试”不是越大越好。
太短会误伤正常请求，太长会拖垮用户体验；重试太激进还可能放大拥塞。

**初学者容易犯什么错**

- 在外层自己套一个 `while(true)` 死循环
- 既保留 SDK 自动重试，又自己再重试多层，导致同一个失败被放大很多次
- 不区分前台请求和后台任务，一律给超长 timeout

另外，官方错误码文档对 500 / 503 的建议也很一致：
遇到服务器内部错误或过载时，应该短暂等待后重试，并关注状态页；其中 503 还可能提示你“Slow Down”，即先把请求速率降下来再逐步恢复。([developers.openai.com](https://developers.openai.com/api/docs/guides/error-codes) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/error-codes/))

------

### 9.5 429 不只有一种：速率限制和额度 / 配额耗尽不是同一个问题

很多人看到 429，会下意识理解成“我发太快了”。
这只对了一半。官方错误码指南明确区分了两种常见 429：

- **`Rate limit reached for requests`**：你发得太快了
- **`You exceeded your current quota`**：你额度 / 预算 / 预付费额度用完了，或者达到月度上限。([developers.openai.com](https://developers.openai.com/api/docs/guides/error-codes) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/error-codes/))

这两种 429 的处理方式完全不一样。

如果是第一种“发太快”，你该做的是：

- 降低频率
- 减少并发
- 实施指数退避
- 避免无意义重复调用
  官方文档还特别提醒，组织内多人共享使用、脚本循环频繁调用、免费层或低额度计划，都可能触发这种速率限制。([developers.openai.com](https://developers.openai.com/api/docs/guides/error-codes) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/error-codes/))

如果是第二种“额度耗尽”，你该查的是：

- 当前 usage
- 项目 / 组织预算
- 预付费余额或月度限制
  这时单纯重试通常没用。([developers.openai.com](https://developers.openai.com/api/docs/guides/error-codes) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/error-codes/))

可以先写一个很实用的分类处理：

```ts
import OpenAI from "openai";
import { openai } from "../lib/openai";

export async function safeAsk(input: string) {
  try {
    const response = await openai.responses.create({
      model: "gpt-5.4",
      input,
    });

    return response.output_text;
  } catch (error) {
    if (error instanceof OpenAI.RateLimitError) {
      throw new Error("请求过快或额度不足，请稍后再试并检查配额。");
    }

    if (error instanceof OpenAI.APIError) {
      throw new Error(`OpenAI API 错误：${error.status} ${error.name}`);
    }

    throw error;
  }
}
```

**这段代码在做什么**
它先把 429 从其他错误里单独拎出来处理。

**关键逻辑是什么**
429 不是只有“等一会儿再试”这一种解释。
你还要结合错误信息和账户情况，判断究竟是速率限制还是额度问题。

**为什么这样写**
因为用户层提示应该更像“请稍后再试或检查额度”，而不是笼统的“服务器异常”。

**初学者容易犯什么错**

- 所有 429 都暴力重试
- 没有并发控制，多个请求一起把限额打爆
- 在前端重复点击时没有做去抖 / 禁用按钮，导致自己制造 429

------

### 9.6 JSON 解析失败：不要把“模型返回文本”直接当“业务对象”

这一节要和第六章呼应。
很多初学者第一次做结构化任务时，会写出这种代码：

```ts
const response = await openai.responses.create({
  model: "gpt-5.4",
  instructions: "请只返回 JSON",
  input: "提取这段文字里的联系人信息",
});

const data = JSON.parse(response.output_text);
```

问题在于，这条链路的失败点很多：

- 模型多说了一句解释
- 字段名漂移
- 输出半截 JSON
- 拒答时根本不是 JSON
  而官方 Structured Outputs 指南明确建议：**能用 Structured Outputs 时优先用它，而不是只靠 JSON mode 或“请输出 JSON”的提示词。** 文档还明确提到：当返回里出现 `refusal` 时，你应该在代码里单独处理这种拒答情况。([developers.openai.com](https://developers.openai.com/api/docs/guides/structured-outputs/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/structured-outputs/))

所以更稳的方向应该是：

```ts
import OpenAI from "openai";
import { z } from "zod";
import { zodTextFormat } from "openai/helpers/zod";

const client = new OpenAI();

const ContactSchema = z.object({
  name: z.string(),
  email: z.string(),
});

async function extractContact(text: string) {
  const response = await client.responses.parse({
    model: "gpt-4o-2024-08-06",
    input: text,
    text: {
      format: zodTextFormat(ContactSchema, "contact"),
    },
  });

  return response.output_parsed;
}
```

**这段代码在做什么**
它不是先拿文本再自己硬解析，而是让 API 按 schema 约束输出，并通过 SDK 辅助拿到解析后的对象。

**关键逻辑是什么**
把“格式约束”和“解析动作”尽量前移，不要全压在 `JSON.parse(...)` 上。

**为什么这样写**
因为这能显著减少“格式看着像对，程序却接不住”的情况。

**初学者容易犯什么错**

- 觉得 `JSON.parse` 报错只是“小问题”
- 结构化输出已经能用，却还坚持手写解析链
- 没有给拒答、空输出、截断输出留回退逻辑

如果你暂时还没上 Structured Outputs，至少也要给 `JSON.parse(...)` 单独做保护：

```ts
function safeJsonParse<T>(text: string): T | null {
  try {
    return JSON.parse(text) as T;
  } catch {
    return null;
  }
}
```

这不如 schema 方案稳，但至少比“解析一炸就把整个请求链路打断”要强。

------

### 9.7 流式处理中断：你要同时考虑“用户体验”和“程序状态”

前面第五章已经讲过：流式返回的是事件流，不是自动打印。
这也意味着，流式失败时的问题比普通请求更复杂：可能是网络断了，可能是服务端中途异常，可能是用户主动取消，也可能是你自己提前 `break` 了循环。官方 TypeScript 参考明确说明：对流式 SSE 响应，你可以通过 `break` 跳出循环，或调用 `stream.controller.abort()` 取消流。([developers.openai.com](https://developers.openai.com/api/reference/typescript) ([OpenAI 开发者](https://developers.openai.com/api/reference/typescript/?utm_source=chatgpt.com))

一个更稳的 CLI 版本通常会这样写：

```ts
import OpenAI from "openai";

async function main() {
  const client = new OpenAI();
  let fullText = "";

  try {
    const stream = await client.responses.create({
      model: "gpt-5.4",
      input: "请用简单语言解释什么是缓存。",
      stream: true,
    });

    for await (const event of stream) {
      if (event.type === "response.output_text.delta") {
        process.stdout.write(event.delta);
        fullText += event.delta;
      }

      if (event.type === "error") {
        console.error("\n流式事件错误：", event);
      }
    }

    console.log("\n\n最终文本：", fullText);
  } catch (error) {
    console.error("\n流式请求失败：", error);
    console.log("\n已收到的部分文本：", fullText);
  }
}

main().catch(console.error);
```

**这段代码在做什么**
它即使在流式中途失败，也尽量保留已经拿到的部分文本，避免用户看到“全没了”。

**关键逻辑是什么**
流式场景里，“部分结果”本身也是状态。
你不能把所有中断都当成“等于没有任何结果”。

**为什么这样写**
因为真实用户最怕的是：

- 一直显示“正在生成”却没有结束
- 网络断了但界面没提示
- 已经显示出来的内容突然全部丢失

**初学者容易犯什么错**

- 流式中断后没有收尾状态
- 只顾着终端打印，不缓存已收到内容
- 用户取消和网络失败混在一起处理

如果你是在服务端把流转发给前端，还要额外处理“客户端断开连接后，服务端是否还继续读 OpenAI 流”的问题。这个细节越早意识到，后面做 Web 应用会越少踩坑。

------

### 9.8 请求 ID 和日志：排错时最值钱的不是“报错了”，而是“这次是哪个请求报错了”

官方 Node SDK README 明确说明：
所有对象响应都会带一个 `_request_id`，它来自响应头里的 `x-request-id`；你也可以通过 `.withResponse()` 拿到 `request_id`，这在流式场景尤其有用。([github.com](https://github.com/openai/openai-node/blob/master/README.md) ([GitHub](https://github.com/openai/openai-node/blob/master/README.md))

这件事非常重要。因为当你遇到：

- 偶发 500
- 某个用户特定请求总失败
- 某轮流式中断
  你最需要留住的线索之一，就是 `request_id`。

例如普通请求：

```ts
const response = await openai.responses.create({
  model: "gpt-5.4",
  input: "hello",
});

console.log("request id:", response._request_id);
```

流式请求：

```ts
const { data: stream, request_id } = await openai.responses
  .create({
    model: "gpt-5.4",
    input: "请写一段短文",
    stream: true,
  })
  .withResponse();

console.log("stream request id:", request_id);
```

**这段代码在做什么**
它把请求追踪号明确打出来，方便后续查日志、比对用户反馈、定位异常。

**关键逻辑是什么**
排错时，真正有价值的往往不是“用户说它坏了”，而是“用户那次失败对应 `req_xxx`”。

**为什么这样写**
因为后面你只要做一点线上排查，就会发现：
没有 request id，很多问题只能靠猜。

除了 request id，官方 SDK 还自带日志能力。README 明确写到：

- 可以用 `OPENAI_LOG` 环境变量设置日志级别
- 或用 `logLevel` 客户端选项覆盖
- 可选级别有 `debug`、`info`、`warn`、`error`、`off`
- 默认是 `warn`
- `debug` 级别会记录 HTTP 请求和响应，包括 headers 和 bodies；虽然某些认证头会被打码，但请求 / 响应体里仍可能出现敏感数据。([github.com](https://github.com/openai/openai-node/blob/master/README.md) ([GitHub](https://github.com/openai/openai-node/blob/master/README.md))

所以非常实用的建议是：

- 本地开发可临时开 `debug`
- 测试环境慎用 `debug`
- 生产环境默认别长期开 `debug`
- 特别注意不要把用户隐私、长 prompt、模型输出原文全量打进日志

一个更稳妥的客户端配置可以这样写：

```ts
import OpenAI from "openai";

export const openai = new OpenAI({
  timeout: 30_000,
  maxRetries: 2,
  logLevel: process.env.NODE_ENV === "development" ? "info" : "warn",
});
```

------

### 9.9 给初学者一个能立刻照抄的“统一调用包装”

学到这里，你已经能把很多零散点串起来了。
下面给一个更贴近真实项目的小包装：它同时处理请求 ID、APIError 分类、超时 / 重试默认配置，以及统一返回结构。

```
src/lib/openai.ts
import OpenAI from "openai";

export const openai = new OpenAI({
  timeout: 30_000,
  maxRetries: 2,
  logLevel: process.env.NODE_ENV === "development" ? "info" : "warn",
});
src/services/chat.ts
import OpenAI from "openai";
import { openai } from "../lib/openai";

type ChatResult =
  | {
      ok: true;
      text: string;
      requestId?: string;
    }
  | {
      ok: false;
      errorType: string;
      message: string;
      status?: number;
      requestId?: string;
    };

export async function answerQuestion(question: string): Promise<ChatResult> {
  try {
    const response = await openai.responses.create({
      model: "gpt-5.4",
      instructions: "你是一名面向初学者的编程学习助手，回答清楚、简洁。",
      input: question,
    });

    return {
      ok: true,
      text: response.output_text,
      requestId: response._request_id,
    };
  } catch (error) {
    if (error instanceof OpenAI.RateLimitError) {
      return {
        ok: false,
        errorType: "RateLimitError",
        status: error.status,
        requestId: error.request_id,
        message: "请求过快或额度不足，请稍后再试。",
      };
    }

    if (error instanceof OpenAI.AuthenticationError) {
      return {
        ok: false,
        errorType: "AuthenticationError",
        status: error.status,
        requestId: error.request_id,
        message: "API Key 或权限配置有问题，请检查服务端配置。",
      };
    }

    if (error instanceof OpenAI.APIConnectionTimeoutError) {
      return {
        ok: false,
        errorType: "APIConnectionTimeoutError",
        requestId: undefined,
        message: "请求超时，请稍后重试。",
      };
    }

    if (error instanceof OpenAI.APIError) {
      return {
        ok: false,
        errorType: error.name,
        status: error.status,
        requestId: error.request_id,
        message: `OpenAI API 调用失败：${error.message}`,
      };
    }

    return {
      ok: false,
      errorType: "UnknownError",
      message: error instanceof Error ? error.message : "未知错误",
    };
  }
}
```

**这段代码在做什么**
它把“最常见的 OpenAI 调用失败形态”统一包装成了业务层更容易消费的结果。

**关键逻辑是什么**
前端或上层路由不需要知道所有 SDK 细节，但你仍然把最有价值的诊断信息保留下来了。

**为什么这样写**
因为这类统一包装，会让你后面接：

- Express / Fastify / Next.js 路由
- 监控系统
- 日志系统
- 前端错误提示
  都变得更顺。

**初学者容易犯什么错**

- 每个调用点都自己写一套不同的错误处理
- 有的地方丢 request id，有的地方丢 status
- 业务层直接依赖底层 SDK 错误对象，导致耦合越来越深

------

### 9.10 本章你应该真正掌握了什么

学完这一章，你应该已经具备了比较实用的排错骨架：

- 知道 SDK 会抛 `APIError` 的子类，并且不同状态码有较清晰的错误类别映射。([github.com](https://github.com/openai/openai-node/blob/master/README.md) ([GitHub](https://github.com/openai/openai-node/blob/master/README.md))
- 知道认证问题常见于 Key 错误、组织 / 项目不匹配、账号不在组织里、IP allowlist 不匹配。([developers.openai.com](https://developers.openai.com/api/docs/guides/error-codes) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/error-codes/))
- 知道环境变量不生效时，先查 `OPENAI_API_KEY` 是否真的进了进程。([developers.openai.com](https://developers.openai.com/api/reference/typescript) ([OpenAI 开发者](https://developers.openai.com/api/reference/typescript/))
- 知道 SDK 默认会对连接错误、408、409、429、5xx 做 2 次自动重试，默认超时是 10 分钟，超时会抛 `APIConnectionTimeoutError`。([github.com](https://github.com/openai/openai-node/blob/master/README.md) ([GitHub](https://github.com/openai/openai-node/blob/master/README.md))
- 知道 429 既可能是“发太快”，也可能是“额度 / 预算 / 配额耗尽”。([developers.openai.com](https://developers.openai.com/api/docs/guides/error-codes) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/error-codes/))
- 知道 JSON 解析失败最好通过 Structured Outputs 和 `responses.parse()` 这类路径前移规避，而不是把一切压到手写 `JSON.parse` 上。([developers.openai.com](https://developers.openai.com/api/docs/guides/structured-outputs/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/structured-outputs/))
- 知道流式请求可以通过 `break` 或 `stream.controller.abort()` 取消，流式中断时要特别重视“部分结果”和“收尾状态”。([developers.openai.com](https://developers.openai.com/api/reference/typescript) ([OpenAI 开发者](https://developers.openai.com/api/reference/typescript/?utm_source=chatgpt.com))
- 知道 `_request_id`、`.withResponse()`、`OPENAI_LOG` / `logLevel` 是排错和可观测性的关键入口；同时也知道 `debug` 日志可能暴露请求体里的敏感信息。([github.com](https://github.com/openai/openai-node/blob/master/README.md) ([GitHub](https://github.com/openai/openai-node/blob/master/README.md))

到这里，你已经不只是“会调用 OpenAI SDK”，而是开始具备“把调用放进真实项目里”的基本功了。
下一章我们就顺势进入这条主线的工程化阶段：**从 demo 到小型应用：目录结构、配置管理与基础封装。**

## 第十章：从 demo 到小型应用：目录结构、配置管理与基础封装

前一章我们已经把“怎么排错、怎么留日志、怎么拿 request id”这套基本功搭起来了。
这一章要解决的是另一个很现实的问题：**为什么很多人明明已经把 OpenAI SDK 跑通了，项目却还是越写越乱。**
根本原因通常不是“不会调用接口”，而是**没有把 demo 代码和可维护代码分层**。官方 quickstart 当然会从一个单文件示例开始，这是最适合入门的方式；但官方同时也一直强调服务端环境、环境变量、超时 / 重试、日志级别等工程配置，这些都说明 SDK 是面向真实应用使用的，不只是一次性脚本。([developers.openai.com](https://developers.openai.com/api/docs/quickstart/) ([OpenAI 开发者](https://developers.openai.com/api/docs/quickstart/?utm_source=chatgpt.com)))

这一章不会引入新 API，而是把前面学过的东西放回一个更合理的项目结构里。目标很朴素：
**让你的 OpenAI 调用，从“能跑一个 demo”变成“能支撑一个小型应用继续长大”。**

### 10.1 为什么不建议把所有调用都写在 `scripts/demo.ts`

第二章我们故意把最小示例放进 `scripts/demo.ts`，那是对的。
因为刚入门时，你最需要的是看懂“客户端创建 → 发请求 → 打印结果”这条最短链路。官方 quickstart 也是按这个思路组织的：单文件、最小示例、立刻运行。([developers.openai.com](https://developers.openai.com/api/docs/quickstart/) ([OpenAI 开发者](https://developers.openai.com/api/docs/quickstart/?utm_source=chatgpt.com)))

但一旦你开始加入下面这些东西：

- `instructions`
- 结构化输出 schema
- 工具定义
- 错误处理
- 流式处理
- 日志与 request id
- 文件 / 图像 / 音频能力

如果还都堆在一个脚本里，通常会很快失控。
因为脚本文件天然倾向于“一路往下写”，而真实项目需要的是“按职责分层”。OpenAI 的 JS/TS SDK 本身就是围绕客户端资源来组织的：`client.responses.create(...)`、`client.files.create(...)`、`client.audio.transcriptions.create(...)` 等资源方法天然适合被封装进不同层级，而不是所有调用都黏在同一个入口文件里。([developers.openai.com](https://developers.openai.com/api/reference/typescript/resources/responses/methods/create) ([OpenAI 开发者](https://developers.openai.com/api/reference/typescript/resources/responses/methods/create?utm_source=chatgpt.com)))

所以你可以把 `scripts/demo.ts` 理解成：

- 适合验证最小示例
- 适合做局部实验
- 适合写一次性检查脚本

但它通常**不适合**继续承载业务逻辑。
一个很实用的判断标准是：**当你准备复制第二段相似 OpenAI 调用代码时，就该考虑抽层了。**

------

### 10.2 一个对初学者友好的目录：先少而清楚，不要一开始就“企业级”

对刚起步的小项目来说，我更推荐这种结构：

```text
src/
├─ lib/
│  ├─ env.ts
│  └─ openai.ts
├─ services/
│  ├─ chat.ts
│  ├─ extract.ts
│  └─ tools/
│     └─ weather.ts
├─ routes/
│  └─ chat.ts
scripts/
└─ demo.ts
.env
```

这个结构的好处是，每一层都很容易向初学者解释：

- `lib/`：基础设施层，放公共客户端、配置读取、通用工具
- `services/`：业务能力层，放“回答问题”“提取结构化数据”“执行工具函数”这类可复用能力
- `routes/`：接口层，负责接 HTTP 请求、调用 service、组织响应
- `scripts/`：实验脚本或一次性脚本，尽量不要承载核心业务

之所以推荐这样分，不是因为“大家都这么分”，而是因为它刚好和前面几章学过的内容自然对应：

- Key 和客户端配置 → `lib`
- 文本生成 / 结构化输出 / 工具调用 → `services`
- Web 接口转发流、暴露 HTTP API → `routes`

而且这套分法和官方主线是吻合的：OpenAI API 的使用核心仍然是**服务端通过环境变量安全加载 API Key**，再通过 SDK 发起请求。官方 API 概览和生产最佳实践都强调，Key 应该从服务端环境变量或密钥管理服务安全加载，而不是散落在各处代码里。([developers.openai.com](https://developers.openai.com/api/docs/guides/production-best-practices/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/production-best-practices/?utm_source=chatgpt.com)))

------

### 10.3 先把配置入口收拢：环境变量不要在业务代码里到处读

前面我们已经强调过 `OPENAI_API_KEY` 应该从环境变量读取。官方 TypeScript 参考和 SDK README 也都说明了：SDK 默认会从 `OPENAI_API_KEY` 读取 Key；日志级别还能通过 `OPENAI_LOG` 或 `logLevel` 配置。([developers.openai.com](https://developers.openai.com/api/reference/typescript) ([GitHub](https://github.com/openai/openai-node?utm_source=chatgpt.com)))

这件事在工程上最重要的延伸是：
**不要在业务代码里到处写 `process.env.XXX`。**

更合理的做法，是把环境变量统一收口在一个地方。

```
src/lib/env.ts
function requireEnv(name: string): string {
  const value = process.env[name];

  if (!value) {
    throw new Error(`缺少环境变量：${name}`);
  }

  return value;
}

export const env = {
  OPENAI_API_KEY: requireEnv("OPENAI_API_KEY"),
  NODE_ENV: process.env.NODE_ENV ?? "development",
  OPENAI_LOG: process.env.OPENAI_LOG,
};
```

**这段代码在做什么**
它把配置读取集中起来，并且在启动阶段就暴露缺失配置，而不是等业务请求时再报错。

**关键逻辑是什么**
配置属于“应用运行条件”，不是“某个业务函数的细节”。

**为什么这样写**
因为一旦业务代码到处直接读环境变量，你后面会遇到这些问题：

- 同一个变量名在不同文件里拼写不一致
- 有的地方做了兜底，有的地方没做
- 测试环境和生产环境的读取逻辑混乱

**初学者容易犯什么错**

- `chat.ts` 里读一次 `process.env.OPENAI_API_KEY`
- `extract.ts` 里再读一次
- `routes/chat.ts` 里又读一次
  最后你很难知道“配置到底应该在哪里失败”。

------

### 10.4 `src/lib/openai.ts`：统一客户端实例，而不是每个函数都 `new OpenAI()`

这一条特别重要。
官方 quickstart 的最小示例当然会在文件里直接 `const client = new OpenAI()`，这是为了教学简单；但在真实项目里，更自然的做法通常是**统一导出一个客户端实例**。因为 SDK 客户端配置本身就是应用级基础设施：Key、超时、重试、日志级别，天然适合集中配置。官方 SDK README 和 TypeScript 参考都明确展示了这些客户端选项，如 `logLevel`、`timeout`、`maxRetries` 等。([developers.openai.com](https://developers.openai.com/api/reference/typescript) ([GitHub](https://github.com/openai/openai-node?utm_source=chatgpt.com)))

```
src/lib/openai.ts
import OpenAI from "openai";
import { env } from "./env";

export const openai = new OpenAI({
  apiKey: env.OPENAI_API_KEY,
  timeout: 30_000,
  maxRetries: 2,
  logLevel: env.NODE_ENV === "development" ? "info" : "warn",
});
```

**这段代码在做什么**
它把所有 OpenAI SDK 的基础配置都收敛到一个公共入口。

**关键逻辑是什么**
客户端是“应用级基础设施”，不是“某个具体业务功能的一次性局部变量”。

**为什么这样写**
因为你后面很可能需要统一修改：

- 默认超时
- 默认重试
- 日志级别
- 代理 / fetch 等更底层选项
  如果到处都是 `new OpenAI()`，你改一次配置就得全项目搜。

**初学者容易犯什么错**

- 每个 service 里都自己 `new OpenAI()`
- 有的地方 timeout 是 5 秒，有的地方 30 秒，有的地方没配
- 日志级别到处不一致

这里顺手再建立一个认知：
**统一客户端实例，不等于所有请求都一样。**
客户端配置是应用基础设施；而 `model`、`input`、`tools`、`text.format` 这些仍然属于单次请求层。也就是说，第三章里讲的“client 和 model 不是一回事”，到了工程化阶段依然成立。

------

### 10.5 业务能力要按“功能”封装，而不是按“SDK 调用动作”封装

这是从 demo 走向小型应用时最容易提升可读性的地方。
很多初学者第一次封装，会写出这种函数名：

- `callOpenAI()`
- `askOpenAI()`
- `sendToModel()`

这些名字当然不算错，但问题是：**它们没有体现业务意图。**

更好的方向是按能力来封装，例如：

- `answerQuestion(question)`
- `extractResume(text)`
- `summarizePdf(fileId)`
- `generateImage(prompt)`
- `transcribeAudio(filePath)`

因为从调用方的角度，它关心的是“我想干什么”，而不是“底层是不是调用了 SDK”。官方 API 参考本身是按资源与能力拆分的：Responses 负责生成、Files 负责上传文件、Audio 负责转写和语音；这也给了我们一个很自然的工程启发——**业务层应该围绕能力组织，而不是围绕底层 HTTP 动作组织。**([developers.openai.com](https://developers.openai.com/api/reference/resources/responses/methods/create) ([OpenAI 开发者](https://developers.openai.com/api/reference/typescript/resources/responses/methods/create?utm_source=chatgpt.com)))

例如：

```
src/services/chat.ts
import { openai } from "../lib/openai";

export async function answerQuestion(question: string) {
  const response = await openai.responses.create({
    model: "gpt-5.4",
    instructions: "你是一名面向初学者的编程助手，回答清楚、简洁。",
    input: question,
  });

  return response.output_text;
}
src/services/extract.ts
import { z } from "zod";
import { zodTextFormat } from "openai/helpers/zod";
import { openai } from "../lib/openai";

const ContactSchema = z.object({
  name: z.string(),
  email: z.string(),
});

export async function extractContact(text: string) {
  const response = await openai.responses.parse({
    model: "gpt-4o-2024-08-06",
    input: text,
    text: {
      format: zodTextFormat(ContactSchema, "contact"),
    },
  });

  return response.output_parsed;
}
```

**这段代码在做什么**
它把“聊天问答”和“联系人提取”变成两个语义清晰的业务函数。

**关键逻辑是什么**
业务层暴露“能力”，底层 SDK 只是这个能力的实现方式之一。

**为什么这样写**
因为以后你要改提示词、改模型、改 schema、加日志、加缓存时，调用方最好完全不用知道这些细节。

**初学者容易犯什么错**

- 把所有能力都塞进一个万能 `askOpenAI()` 函数
- 为了省事，业务层直接在路由文件里拼 prompt
- 函数名完全不体现业务含义，后面看代码越来越像“这儿也调一下那儿也调一下”

------

### 10.6 把“提示词、schema、工具定义”从路由层抽出去

这个建议非常值钱。
当你刚开始写一个接口时，很容易在 `routes/chat.ts` 里这样写：

```ts
router.post("/chat", async (req, res) => {
  const response = await openai.responses.create({
    model: "gpt-5.4",
    instructions: "......一大段提示词......",
    input: req.body.question,
  });

  res.json({ text: response.output_text });
});
```

短期看这很省事，长期看问题很多：

- 路由层混进了业务规则
- 一大段提示词不方便测试与复用
- 结构化 schema 和工具定义会把接口文件撑得很臃肿
- 后面改 prompt 时容易影响接口逻辑

更合理的分法是：

- **路由层**：收参数、调 service、回响应
- **service 层**：组织 OpenAI 请求
- **prompt / schema / tools 定义**：作为可复用常量或模块单独管理

例如：

```
src/prompts/chat.ts
export const beginnerTutorInstructions = [
  "你是一名面向初学者的编程学习助手。",
  "优先给直接答案。",
  "术语先解释，再展开。",
  "回答不要过长。"
].join("\n");
src/services/chat.ts
import { openai } from "../lib/openai";
import { beginnerTutorInstructions } from "../prompts/chat";

export async function answerQuestion(question: string) {
  const response = await openai.responses.create({
    model: "gpt-5.4",
    instructions: beginnerTutorInstructions,
    input: question,
  });

  return response.output_text;
}
src/routes/chat.ts
import type { Request, Response } from "express";
import { answerQuestion } from "../services/chat";

export async function chatHandler(req: Request, res: Response) {
  const question = String(req.body?.question ?? "");

  const text = await answerQuestion(question);
  res.json({ text });
}
```

**这段代码在做什么**
它把“接口职责”和“AI 能力职责”拆开了。

**关键逻辑是什么**
路由层不应该知道太多“模型如何被提示”；它只应该知道“调用哪个能力”。

**为什么这样写**
因为后面你很可能有：

- CLI 也要复用同一个能力
- 后台任务也要复用
- 不同接口共用同一套 prompt 或 schema
  如果一开始全写在路由里，后面拆出来会很痛。

**初学者容易犯什么错**

- “先能跑再说”，最后路由文件变成 300 行
- schema、prompt、工具定义和 HTTP 状态码逻辑全部揉一起
- 觉得“抽文件太麻烦”，结果一个月后任何修改都麻烦

------

### 10.7 路由层、服务层、基础设施层：分别负责什么

到这里，你可以把一个小型 Node.js / TypeScript 应用理解成三层。

**基础设施层（Infrastructure / lib）**
负责：

- 环境变量
- OpenAI 客户端实例
- 通用日志 / 包装
- 低层工具函数
  这是“运行条件”和“共用依赖”的层。

**服务层（Services）**
负责：

- 具体业务能力
- Prompt 组织
- Structured Outputs schema 使用
- Tool calling 编排
- 错误向上收敛
  这是“应用真正提供什么能力”的层。

**接口层（Routes / Controllers）**
负责：

- 读请求参数
- 调用 service
- 返回 HTTP 响应
- 把业务结果翻译成前端可消费格式
  这是“外界怎么使用你这个应用”的层。

这套分层不是 OpenAI SDK 独有的，但 SDK 很适合这样放置。因为官方文档本身就把 API 组织成清晰的资源能力，且强调服务端环境、安全加载 API Key、生产配置等内容。它天然更像“应用的一项后端能力”，而不是“随手写在页面里的一个临时脚本”。([developers.openai.com](https://developers.openai.com/api/docs/quickstart/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/production-best-practices/?utm_source=chatgpt.com)))

你可以用一句更直白的话记住：

- `lib` 管“怎么接 OpenAI”
- `services` 管“用 OpenAI 做什么”
- `routes` 管“让谁来用这个能力”

------

### 10.8 为后续扩展留接口，但不要一上来过度设计

工程化最容易走向两个极端：

一个极端是完全不封装，所有代码堆一起。
另一个极端是还没做出一个功能，就先设计十几层抽象、接口、基类、工厂模式。

对初学者来说，更好的策略是：
**只为“已经出现的重复”和“马上会继续增长的能力”做抽层。**

例如，这些抽层通常是值得的：

- `lib/openai.ts`：值得
- `lib/env.ts`：值得
- `services/chat.ts`：值得
- `services/extract.ts`：值得
- `prompts/...`、`schemas/...`、`tools/...`：当相关内容开始变多时值得

但这些事情通常可以先不做得太重：

- 一开始就写一个“支持任意模型、任意输出格式、任意工具调用的超级抽象基类”
- 提前做一套复杂插件系统
- 把所有服务都塞进统一 DI 容器，只为显得“专业”

为什么这么说？
因为 OpenAI SDK 的主线已经足够明确：客户端创建、Responses API 调用、专门资源调用、服务端配置。你真正需要的不是“抽象很多”，而是“边界清楚”。官方文档也是从最小示例逐步走向生产最佳实践，而不是要求一上来就搭复杂框架。([developers.openai.com](https://developers.openai.com/api/docs/quickstart/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/production-best-practices/?utm_source=chatgpt.com)))

一个非常务实的判断标准是：
**如果某段代码只出现一次，而且短小清楚，就先别急着抽。**
**如果某段代码已经出现第二次，并且你确信以后还会长，就该抽。**

------

### 10.9 给初学者一份“现在就能照着建”的小型项目骨架

把上面的建议落成一个你可以直接照着建的版本，会更有感觉。

```text
src/
├─ lib/
│  ├─ env.ts
│  └─ openai.ts
├─ prompts/
│  └─ chat.ts
├─ services/
│  ├─ chat.ts
│  ├─ extract.ts
│  └─ tools/
│     ├─ definitions.ts
│     └─ executor.ts
├─ routes/
│  ├─ chat.ts
│  └─ extract.ts
scripts/
└─ demo.ts
```

每个文件大致职责：

- `lib/env.ts`：统一读取 `OPENAI_API_KEY` 等配置
- `lib/openai.ts`：统一导出 SDK 客户端实例
- `prompts/chat.ts`：存放稳定可复用的提示词
- `services/chat.ts`：封装文本生成能力
- `services/extract.ts`：封装结构化输出能力
- `services/tools/definitions.ts`：放工具 schema
- `services/tools/executor.ts`：放真实工具执行逻辑
- `routes/*.ts`：只负责 HTTP 输入输出
- `scripts/demo.ts`：保留实验脚本，不参与主业务

这一套骨架最重要的价值不是“长得标准”，而是它会让你后面学到的新能力都能自然放进来：

- 新增一个结构化任务 → 加一个 service
- 新增一个工具 → 加一份 definition 和 executor
- 新增一套 prompt → 放进 prompts
- 想统一改 timeout / logLevel → 改 `lib/openai.ts`

而且它不会把复杂度过早抬高，仍然非常适合初学者掌控。

------

### 10.10 本章你应该真正掌握了什么

到这里，你应该已经完成从“单脚本 demo”到“小型应用骨架”的思维切换了：

- `scripts/demo.ts` 适合最小示例和一次性实验，但通常不适合长期承载业务
- 环境变量应该统一读取，尤其是 `OPENAI_API_KEY` 这类服务端配置；官方也明确建议通过服务端环境变量或密钥管理服务安全加载 API Key。([developers.openai.com](https://developers.openai.com/api/docs/guides/production-best-practices/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/production-best-practices/?utm_source=chatgpt.com)))
- SDK 客户端实例适合集中在 `lib/openai.ts` 中统一配置 `timeout`、`maxRetries`、`logLevel` 等客户端选项。([developers.openai.com](https://developers.openai.com/api/reference/typescript) ([GitHub](https://github.com/openai/openai-node?utm_source=chatgpt.com)))
- 业务层应按“能力”封装，如 `answerQuestion()`、`extractContact()`，而不是笼统地封装成 `askOpenAI()`
- Prompt、schema、工具定义不要长期堆在路由层，应该逐渐抽成可复用模块
- 一个小型应用最重要的不是抽象很多，而是边界清楚：`lib`、`services`、`routes` 各司其职

如果说前一章解决的是“出了问题怎么查”，那这一章解决的就是“项目继续变大时怎么不乱”。
下一章我们会在这个工程化基础上，专门讲一件越早养成越好的事：**安全边界与最佳实践**。也就是哪些写法看起来方便，但其实很危险；哪些习惯初学者现在就应该立刻养成。

## 第十一章：安全边界与最佳实践：初学者最该尽早养成的习惯

前一章我们把项目结构理顺了。这一章要讲的，是比“结构整齐”更重要的底线：**哪些写法看起来省事，但其实很危险；哪些习惯现在就该养成，不要等项目出过一次事故才补。**
OpenAI 官方文档把“Going live / 生产最佳实践”单独拎了出来，明确把**安全访问 API、组织权限管理、数据处理、错误处理**这些内容视为从原型走向生产的关键部分。API Overview 也直接提醒：**API key 是秘密，不要暴露在浏览器或 app 端代码里，应通过服务端环境变量或密钥管理服务安全加载。** ([developers.openai.com](https://developers.openai.com/api/docs/guides/production-best-practices/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/production-best-practices/)))

这一章的目标不是讲抽象原则，而是把“安全写法”落到你现在就能照着做的工程习惯上。

### 11.1 API Key 管理的底线要求：不要写死，不要乱传，不要到处读

先把最重要的一句再说一遍：**API Key 是服务端密钥，不是前端配置项。**
OpenAI 的 API Overview 明确写到：API key 不要分享给别人，也不要暴露在任何客户端代码里；应该从服务端环境变量或密钥管理服务安全加载。官方 Libraries 页面也说明，SDK 会自动从系统环境读取 `OPENAI_API_KEY`。([developers.openai.com](https://developers.openai.com/api/reference/overview/) ([OpenAI 开发者](https://developers.openai.com/api/reference/overview/)))

所以对 Node.js / TypeScript 项目来说，最基本的安全起点应该是：

- `OPENAI_API_KEY` 放在服务端环境变量里
- `.env` 不提交到仓库
- 业务代码不要到处直接读 `process.env`
- Key 只在统一配置层读取一次
- 日志里不要打印完整 Key

先看一个你现在就可以照抄的最小安全配置。

```
src/lib/env.ts
function requireEnv(name: string): string {
  const value = process.env[name];

  if (!value) {
    throw new Error(`缺少环境变量：${name}`);
  }

  return value;
}

export const env = {
  OPENAI_API_KEY: requireEnv("OPENAI_API_KEY"),
  NODE_ENV: process.env.NODE_ENV ?? "development",
};
src/lib/openai.ts
import OpenAI from "openai";
import { env } from "./env";

export const openai = new OpenAI({
  apiKey: env.OPENAI_API_KEY,
  timeout: 30_000,
  maxRetries: 2,
  logLevel: env.NODE_ENV === "development" ? "info" : "warn",
});
```

**这段代码在做什么**
它把 Key 的读取和 SDK 的初始化都集中到基础设施层，而不是让每个 service 或 route 自己读环境变量。

**关键逻辑是什么**
配置是“应用运行条件”，应该在统一入口失败，而不是等某个业务请求跑到一半才发现没 Key。

**为什么这样写**
因为一旦你在多个文件里到处读 `process.env.OPENAI_API_KEY`，后面就容易出现：

- 有的地方拼错变量名
- 有的地方做了兜底，有的地方没做
- 本地和部署环境行为不一致

**运行结果或预期现象**
如果 `OPENAI_API_KEY` 没配置，应用会在启动或首次 import 时尽早报错；如果配置正确，后续业务函数都能复用同一个客户端实例。

**初学者容易犯什么错**

- 把 Key 直接写进代码常量
- `.env` 提交进 Git 仓库
- 在调试时把完整 Key 打到控制台
- 不同文件里重复读取和处理 Key

官方生产最佳实践页还明确建议：不要把 API key 暴露在代码或公开仓库里，而应通过环境变量或 secret management service 提供给应用。([developers.openai.com](https://developers.openai.com/api/docs/guides/production-best-practices/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/production-best-practices/)))

------

### 11.2 为什么不要前端直连 OpenAI：不是“麻烦一点”，而是安全边界完全不同

很多初学者会问：“前端直接调不是更简单吗？”
从代码行数看，也许是；从安全边界看，通常不是。API Overview 明确要求不要在任何 client-side code 里暴露 API key。官方 Node SDK README 更进一步：**浏览器默认就是禁用的**，要显式设置 `dangerouslyAllowBrowser: true` 才能开启，而且 README 直接解释了为什么危险——浏览器端代码天然更容易被查看、提取和滥用凭证。([developers.openai.com](https://developers.openai.com/api/reference/overview/) ([OpenAI 开发者](https://developers.openai.com/api/reference/overview/)))

换句话说，前端直连的问题不是“风格不推荐”，而是：

- 用户能看到你的请求代码
- 用户能提取你的 Key
- 一旦 Key 被拿走，对方就能以你的身份消耗额度
- 你失去了服务端统一的权限控制、日志、限流、输入校验、输出过滤能力

官方 SDK README 甚至把浏览器支持开关命名成 `dangerouslyAllowBrowser`，这个名字本身就已经是在提醒你：**这不是默认安全路径。** ([github.com](https://github.com/openai/openai-node/blob/master/README.md) ([GitHub](https://github.com/openai/openai-node/blob/master/README.md)))

所以更合理的默认架构应该是：

```text
浏览器前端  ->  你自己的服务端  ->  OpenAI API
```

前端负责界面和交互；服务端负责持有 Key、调用 SDK、做校验、记日志、做权限和成本控制。这个方向和官方文档的整体组织方式是一致的：Libraries 页面把 JS SDK主线放在 **Node.js / Deno / Bun** 这类服务端 JavaScript 环境里，而不是把浏览器当默认入口。([developers.openai.com](https://developers.openai.com/api/docs/libraries/) ([OpenAI 开发者](https://developers.openai.com/api/docs/libraries/)))

这里顺手给你一个“错误示例”和“正确方向”对照。

**错误示例：在浏览器代码里持有 Key**

```ts
import OpenAI from "openai";

const client = new OpenAI({
  apiKey: "sk-xxxxxx",
  dangerouslyAllowBrowser: true,
});
```

**正确方向：前端调你自己的服务端接口**

前端：

```ts
const res = await fetch("/api/chat", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ question: "解释什么是闭包" }),
});
```

服务端：

```ts
import type { Request, Response } from "express";
import { answerQuestion } from "../services/chat";

export async function chatHandler(req: Request, res: Response) {
  const question = String(req.body?.question ?? "");
  const text = await answerQuestion(question);
  res.json({ text });
}
```

**这段代码在做什么**
它把“真正调用 OpenAI”的动作留在服务端，让浏览器只和你自己的后端通信。

**关键逻辑是什么**
浏览器不应该知道你的 OpenAI API key；浏览器只应该知道“我的后端提供了一个聊天接口”。

**为什么这样写**
因为你一旦有服务端中间层，就能顺手做很多安全和工程上的事：

- 校验用户输入
- 控制频率和用量
- 记录 request id
- 拒绝高风险工具调用
- 过滤敏感输出

**初学者容易犯什么错**

- 觉得“只是本地测试，先放前端没关系”
- React / Vue 页面里直接初始化 `OpenAI`
- 把 `dangerouslyAllowBrowser: true` 当成“正常配置项”

这章里可以给出一个很实用的经验：
**只要你看到 `dangerouslyAllowBrowser` 这类名字，就应该先停下来想：我是不是在绕过默认安全边界。** ([github.com](https://github.com/openai/openai-node/blob/master/README.md) ([GitHub](https://github.com/openai/openai-node/blob/master/README.md)))

------

### 11.3 输入校验、输出校验与最小权限思维：不要把“模型生成的内容”直接当“可信命令”

这一节是很多项目真正容易出问题的地方。
大模型的输出很强大，但**强大不等于天然可信**。官方的 Agent Builder Safety 指南明确提醒：不要把不可信变量直接塞进 developer messages；应把不可信输入通过 user messages 传递，减少其对高优先级上下文的影响。它还建议使用 structured outputs 来约束数据流，降低 prompt injection 通过自由文本传播的风险。([developers.openai.com](https://developers.openai.com/api/docs/guides/agent-builder-safety/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/agent-builder-safety/)))

这意味着，在真实项目里，你至少要校验三类东西：

**第一类：进入你系统的用户输入**
例如：

- 请求体字段是否存在
- 字符串长度是否超限
- 文件类型是否在允许范围内
- 城市名、邮箱、ID 这类字段是否基本合法

**第二类：模型返回给你、准备进入业务逻辑的结构化数据**
这正是前一章为什么强调 Structured Outputs 和 `responses.parse()` 的原因。官方文档明确说，Structured Outputs 可以用 schema 约束模型输出，减少格式漂移。([developers.openai.com](https://developers.openai.com/api/docs/guides/structured-outputs/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/structured-outputs/?utm_source=chatgpt.com)))

**第三类：工具调用参数**
即使你给工具定义写了 `strict: true`、`required`、`additionalProperties: false`，也不等于业务上就可以毫无防备。官方函数调用文档明确推荐使用严格 schema；而更广义的 OpenAI API 参考也明确提醒：工具参数是模型生成的 JSON，可能不总是有效，调用函数前应在你自己的代码里做校验。([developers.openai.com](https://developers.openai.com/api/docs/guides/function-calling/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/function-calling/)))

先看一个对初学者非常实用的“请求输入 + 工具参数”双重校验示例。

```
src/routes/chat.ts
import { z } from "zod";
import type { Request, Response } from "express";
import { answerQuestion } from "../services/chat";

const ChatBodySchema = z.object({
  question: z.string().min(1).max(2000),
});

export async function chatHandler(req: Request, res: Response) {
  const parsed = ChatBodySchema.safeParse(req.body);

  if (!parsed.success) {
    res.status(400).json({ error: "请求参数不合法" });
    return;
  }

  const text = await answerQuestion(parsed.data.question);
  res.json({ text });
}
src/services/tools/executor.ts
import { z } from "zod";
import { getWeather } from "./weather";

const WeatherArgsSchema = z.object({
  location: z.string().min(1).max(100),
  units: z.enum(["celsius", "fahrenheit"]),
});

export async function callFunction(name: string, rawArgs: unknown): Promise<string> {
  switch (name) {
    case "get_weather": {
      const args = WeatherArgsSchema.parse(rawArgs);
      return getWeather(args);
    }

    default:
      throw new Error(`未知工具：${name}`);
  }
}
```

**这段代码在做什么**
第一段先把外部 HTTP 输入挡在服务入口；第二段再把模型生成的工具参数挡在真正执行函数之前。

**关键逻辑是什么**
“进入系统的输入”和“模型生成的指令”都不是自动可信数据。
两层都要挡。

**为什么这样写**
因为最危险的不是“模型答错一个概念题”，而是“模型生成的内容直接驱动了你系统里的动作”。

**运行结果或预期现象**

- 请求体不合法时，接口直接返回 400
- 工具参数不符合预期时，不会继续执行底层函数

**初学者容易犯什么错**

- 认为“我都写 TypeScript 了，所以已经校验过了”
  TypeScript 只在编译期帮助你，不会替你校验运行时外部输入。
- 认为“模型都按 schema 了，所以参数天然可信”
  Schema 很重要，但业务仍要做最后一道防线。
- 把用户原始文本直接拼进 developer instructions
  官方安全指南明确不建议这样做。([developers.openai.com](https://developers.openai.com/api/docs/guides/agent-builder-safety/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/agent-builder-safety/)))

这里还有一个很值得提前养成的习惯：
**不可信数据尽量走 user message，不要走 developer message。**
因为 developer message 优先级更高，一旦你把未处理的外部文本塞进去，等于给了攻击者更高的影响力。官方安全指南就是这么提醒的。([developers.openai.com](https://developers.openai.com/api/docs/guides/agent-builder-safety/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/agent-builder-safety/)))

------

### 11.4 日志、数据与权限：别把“为了排错”变成“扩大泄露面”

这是另一个很容易被低估的安全面。
官方 Data Controls 页面明确写到：API 数据默认不会用于训练或改进 OpenAI 模型，除非你主动选择共享；同时，默认会生成 abuse monitoring logs，并保留最多 30 天，除非法律另有要求。官方生产最佳实践也提醒你要考虑数据存储、传输、保留，以及在可能时做加密和匿名化，并遵循输入清洗与正确错误处理等安全编码实践。([developers.openai.com](https://developers.openai.com/api/docs/guides/your-data/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/your-data/)))

这对日常开发有两个直接含义。

**第一，不要为了调试把 prompt、工具参数、模型原文输出全量长期落日志。**
前一章我们已经讲过，官方 SDK 支持 `OPENAI_LOG` 或 `logLevel`，并且 `debug` 级别可能记录请求和响应内容；虽然某些认证头会被打码，但请求体和响应体本身仍可能包含敏感数据。([github.com](https://github.com/openai/openai-node/blob/master/README.md) ([GitHub](https://github.com/openai/openai-node/blob/master/README.md)))

**第二，权限应该按最小权限原则来给。**
官方 RBAC 指南明确建议使用最小权限原则（least privilege），先给最小需要的权限，再按需增加；并支持按 organization / project、group / role 来控制 Models Request、Files Read/Write、Keys 管理等权限。([developers.openai.com](https://developers.openai.com/api/docs/guides/rbac/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/rbac/)))

所以在项目里，更稳的日志和权限写法通常像这样：

```ts
type SafeLogMeta = {
  requestId?: string;
  route?: string;
  model?: string;
  errorType?: string;
  status?: number;
};

export function logInfo(message: string, meta: SafeLogMeta = {}) {
  console.log(message, meta);
}

export function logError(message: string, meta: SafeLogMeta = {}) {
  console.error(message, meta);
}
```

使用方式：

```ts
const response = await openai.responses.create({
  model: "gpt-5.4",
  input: question,
});

logInfo("OpenAI request success", {
  requestId: response._request_id,
  route: "/api/chat",
  model: "gpt-5.4",
});
```

而不是这样：

```ts
console.log("prompt=", question);
console.log("response=", response);
console.log("apiKey=", process.env.OPENAI_API_KEY);
```

**这段代码在做什么**
它只记录排错真正需要的元信息，而不是把全部用户内容和敏感配置都打出去。

**关键逻辑是什么**
日志的目标是定位问题，不是复制一份敏感数据副本。

**为什么这样写**
因为一旦你的日志系统被更多人访问，或者日志被导出、聚合、长期存储，过度日志化本身就会变成新的泄露面。

**初学者容易犯什么错**

- 为了图省事，整个 `response` 对象直接打印
- 把用户原始输入全文和输出全文长期存日志
- 把 API Key、Authorization header 打出来
- 本地调试时没问题，结果同样的 verbose log 被带进生产环境

权限方面也有一个特别实用的工程建议：
**按项目分隔应用，不要所有东西都混在一个大项目里；能用 project 级权限就别默认给 org 级权限；非 owner 账户也要实际验证一下能不能正常工作。** 官方 RBAC 指南明确建议用非 owner 账户验证访问范围，并从最小权限开始配置。([developers.openai.com](https://developers.openai.com/api/docs/guides/rbac/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/rbac/)))

------

### 11.5 初学者现在就能照着做的安全实践清单

这一节我不讲空话，直接给你一份“现在就能执行”的清单。每一条都尽量对应前面讲过的官方边界。

**第一，永远把 OpenAI 调用放在服务端。**
API Overview 明确要求不要把 API key 放到浏览器或 app 端代码里；Node SDK 也默认禁用浏览器环境。([developers.openai.com](https://developers.openai.com/api/reference/overview/) ([OpenAI 开发者](https://developers.openai.com/api/reference/overview/)))

**第二，统一在 `lib/env.ts` 和 `lib/openai.ts` 里处理 Key 与客户端配置。**
SDK 官方就是围绕环境变量读取 Key 来设计的，把配置集中管理会明显更稳。([developers.openai.com](https://developers.openai.com/api/docs/libraries/) ([OpenAI 开发者](https://developers.openai.com/api/docs/libraries/)))

**第三，外部输入一律先做运行时校验。**
不要把 `req.body`、表单文本、上传文件元信息直接交给 model 或工具执行器。输入清洗和错误处理也被官方生产最佳实践明确列入安全编码建议。([developers.openai.com](https://developers.openai.com/api/docs/guides/production-best-practices/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/production-best-practices/)))

**第四，结构化任务优先用 Structured Outputs，不要长期依赖“请输出 JSON”。**
Structured Outputs 可以用 schema 约束数据流，官方也明确建议能用时优先用它。([developers.openai.com](https://developers.openai.com/api/docs/guides/structured-outputs/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/structured-outputs/?utm_source=chatgpt.com)))

**第五，工具调用参数在执行前再校验一次。**
即便你已经写了严格 schema，也不要把模型生成的参数直接视为可信命令。官方文档对 function calling 的整体思路就是“模型提出调用，你的应用执行”。([developers.openai.com](https://developers.openai.com/api/docs/guides/function-calling/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/function-calling/)))

**第六，不要把用户原始不可信文本直接塞进 developer message。**
官方 Agent Builder Safety 专门提醒了这一点，因为 developer message 优先级更高。([developers.openai.com](https://developers.openai.com/api/docs/guides/agent-builder-safety/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/agent-builder-safety/)))

**第七，日志只留必要元信息，尤其要保留 request id。**
API Overview 明确建议在生产环境记录 request id，以便排障。([developers.openai.com](https://developers.openai.com/api/reference/overview/) ([OpenAI 开发者](https://developers.openai.com/api/reference/overview/)))

**第八，用最小权限原则管理组织、项目和角色。**
RBAC 指南明确建议从最小权限开始，并用非 owner 账户验证实际访问范围。([developers.openai.com](https://developers.openai.com/api/docs/guides/rbac/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/rbac/)))

**第九，提前想清楚数据会不会进入日志、文件、长期存储。**
官方数据控制文档清楚说明了日志与保留的大方向；这意味着你自己的应用层同样应该有数据最小化意识。([developers.openai.com](https://developers.openai.com/api/docs/guides/your-data/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/your-data/)))

**第十，把“安全”当成默认写法，而不是上线前补丁。**
官方生产最佳实践的整体逻辑就是：从原型到生产，安全和架构不是最后再补的一层，而是主线的一部分。([developers.openai.com](https://developers.openai.com/api/docs/guides/production-best-practices/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/production-best-practices/)))

到这里，这份学习笔记的“当前主线”其实已经走得很完整了：
你已经知道 SDK 是什么、Responses API 怎么用、流式、结构化输出、工具调用、文件 / 图像 / 音频接入、错误处理、工程结构和安全边界。

下一章我们会专门做一件很有必要的事：**把互联网上大量旧教程和旧写法放回正确位置。**
也就是——**历史背景 / 对比理解 / 迁移认知：Chat Completions、旧版 SDK 风格、旧教程该怎么看。**

## 第十二章：历史背景 / 对比理解 / 迁移认知：Chat Completions、旧教程与旧写法怎么看

到这一章，你已经把当前主线学得比较完整了。
现在回头看互联网上的文章、视频、博客、仓库示例，你会发现一个很现实的问题：**很多教程并不是错，而是“时代不同”。**
OpenAI 官方现在已经把 **Responses API** 作为新项目的推荐主线；同时也明确说明，**Chat Completions 仍然受支持**。这意味着：旧教程不必一概丢掉，但你必须知道它们处在什么历史位置，哪些适合“对比理解”，哪些不该再当成入门主线。([developers.openai.com](https://developers.openai.com/api/docs/guides/migrate-to-responses/) ([developers.openai.com](https://developers.openai.com/api/docs/guides/text/)))

### 12.1 为什么你搜到的很多文章和现在长得不一样

最核心的原因只有一个：**官方主线在演进。**
现在官方迁移指南明确写着：**Responses API 是新的 API primitive（新的核心原语）**，而且“While Chat Completions remains supported, Responses is recommended for all new projects.” 也就是：Chat Completions 还支持，但新项目推荐用 Responses。官方文本生成指南也重复了这个方向：如果你在构建文本生成应用，推荐优先使用 Responses API，而不是更老的 Chat Completions API。([developers.openai.com](https://developers.openai.com/api/docs/guides/migrate-to-responses/) ([developers.openai.com](https://developers.openai.com/api/docs/guides/text/)))

所以你今天看到的资料，大致会分成三代：

- **更老一代：Completions API**
- **中间一代：Chat Completions API**
- **当前主线：Responses API** ([developers.openai.com](https://developers.openai.com/api/docs/guides/completions/) ([developers.openai.com](https://developers.openai.com/api/docs/guides/migrate-to-responses/)))

其中最老的 **Completions API** 官方已经明确标注：这个端点在 **2023 年 7 月** 收到最后一次更新，而且它的接口和新的 Chat Completions 不同，输入是自由文本 `prompt`。所以如果你现在还看到大量 `prompt: "..."` 风格的老教程，要先意识到：那已经是更早一代的接口认知，不该和当前主线混在一起。([developers.openai.com](https://developers.openai.com/api/docs/guides/completions/))

也就是说，很多旧教程“长得不一样”，不是因为作者乱写，而是因为它们写的是**当时的主流接口**。你现在要做的不是一刀切地说它们“过时没用”，而是学会给它们贴正确标签：

- 当前主线
- 历史背景
- 迁移参考
- 不再建议作为入门起点。([developers.openai.com](https://developers.openai.com/api/docs/guides/migrate-to-responses/) ([developers.openai.com](https://developers.openai.com/api/docs/guides/text/)))

------

### 12.2 Responses API 和 Chat Completions 到底是什么关系

官方迁移指南对这件事说得很清楚：**Responses API 是 Chat Completions 的演进版本（an evolution of Chat Completions）**。它不是一个完全无关的新世界，而是在原来“调用模型生成结果”的基础上，朝更统一、更 agentic、更适合工具和多模态的方向发展。([developers.openai.com](https://developers.openai.com/api/docs/guides/migrate-to-responses/))

官方总结的 Responses API 主要优势包括：

- 更适合 agent-like 应用
- 内建工具能力更丰富
- 支持更自然的多轮与状态延续
- 原生多模态支持文本和图像
- 对 reasoning 模型更有利
- 对新功能更 future-proof。([developers.openai.com](https://developers.openai.com/api/docs/guides/migrate-to-responses/) ([developers.openai.com](https://developers.openai.com/api/docs/guides/reasoning/)))

尤其对推理模型这件事，官方文档讲得非常直接：
**Reasoning models work better with the Responses API**；如果继续用 Chat Completions，复杂 agentic 场景里 reasoning items 不会被带入上下文，会导致模型表现略差、reasoning token 使用更多。([developers.openai.com](https://developers.openai.com/api/docs/guides/reasoning/) ([developers.openai.com](https://developers.openai.com/api/docs/guides/reasoning-best-practices/)))

这也是为什么本书一直把 Responses 放在主线，而把 Chat Completions 放到这章再讲。
不是因为 Chat Completions 完全不能用，而是因为**你先学 Responses，更能对齐官方现在和未来的重点方向**。([developers.openai.com](https://developers.openai.com/api/docs/guides/migrate-to-responses/) ([developers.openai.com](https://developers.openai.com/api/docs/guides/text/)))

------

### 12.3 老代码里的 `messages`，新主线里的 `input`：不要只看字段名，要看心智模型

这是最容易一眼看出来的变化。
旧式 Chat Completions 的核心输入是 `messages` 数组；而 Responses API 的主线输入是 `input`。官方迁移指南还专门解释了两者背后的思路差异：
**Chat Completions 以 Messages 为核心单位；Responses API 以 Items 为核心单位。**
而 `message` 只是 Item 的一种；`function_call`、`function_call_output` 也是 Item。官方文档强调，这比旧式“把很多关注点都粘在一个 message 对象里”的方式更通用。([developers.openai.com](https://developers.openai.com/api/docs/guides/migrate-to-responses/))

先看一个最小对照。

**旧写法：Chat Completions**

```ts
import OpenAI from "openai";

const client = new OpenAI();

const completion = await client.chat.completions.create({
  model: "gpt-5",
  messages: [
    {
      role: "user",
      content: "写一句关于独角兽的睡前故事。",
    },
  ],
});

console.log(completion.choices[0].message.content);
```

**新主线：Responses API**

```ts
import OpenAI from "openai";

const client = new OpenAI();

const response = await client.responses.create({
  model: "gpt-5",
  input: "写一句关于独角兽的睡前故事。",
});

console.log(response.output_text);
```

这组对照，官方迁移指南就给了非常接近的示例。([developers.openai.com](https://developers.openai.com/api/docs/guides/migrate-to-responses/))

**这两段代码在做什么**
它们都在做文本生成，只是入口和返回形状不同。

**关键逻辑是什么**
别只盯着“`messages` 变成了 `input`”。更大的变化是：

- 旧接口更像“对话消息数组”
- 新接口更像“通用输入项 / 输出项容器”

**为什么这样写**
因为 Responses API 从设计上就要承载：

- 文本
- 图像
- 文件
- 工具调用
- 多轮状态
- agentic loop
  而不只是“聊天消息”。([developers.openai.com](https://developers.openai.com/api/docs/guides/migrate-to-responses/) ([developers.openai.com](https://developers.openai.com/api/reference/resources/responses/methods/create/)))

**初学者容易犯什么错**

- 以为只是“字段换名”
- 把 Responses 当成“Chat Completions 的皮肤版”
- 继续按 `choices[0].message.content` 的思路去理解新接口

------

### 12.4 输出结构也变了：`choices[0].message.content` 不再是主线思维

除了输入，输出也有明显差异。
官方迁移指南明确说明：Chat Completions 返回的是 completion 对象，里面有 `choices`；而 Responses API 返回的是 typed response object，有自己的 `id`，输出则通过 `output` 和 `output_text` 这类字段来表达。([developers.openai.com](https://developers.openai.com/api/docs/guides/migrate-to-responses/))

这就是为什么我们前面几章一直在强调：

- 旧式常见读取方式：`completion.choices[0].message.content`
- 当前主线常见读取方式：`response.output_text`

这里不是谁“更高级”，而是谁更符合现在平台的能力边界。
因为当输出不再只是纯文本，而可能包括 function call、reasoning items、image generation call 等不同类型时，旧式“所有结果都塞到一条 message 里”的模型就不够自然了；Responses API 的 item 化输出更适合承载这些能力。([developers.openai.com](https://developers.openai.com/api/docs/guides/migrate-to-responses/) ([developers.openai.com](https://developers.openai.com/api/docs/guides/function-calling/) ([developers.openai.com](https://developers.openai.com/api/docs/guides/images-vision/)))

所以你以后在阅读旧代码时，要自动做这样一个翻译：

- `messages` → 想到新主线里的 `input`
- `choices[0].message.content` → 想到新主线里的 `output_text`
- message-centric → item-centric

有了这层翻译能力，你再看旧教程就不会觉得它和现在“完全是两门技术”。

------

### 12.5 Chat Completions 现在还能不能用？能，但别再拿它当入门主线

这个问题的标准答案，官方已经给了：
**Chat Completions 仍然支持，但新项目推荐使用 Responses。**
这个判断在迁移指南、文本生成指南、甚至 Chat Completions API 参考页里都写得很一致。Chat Completions 参考页甚至直接写着：“Starting a new project? We recommend trying Responses to take advantage of the latest OpenAI platform features.” ([developers.openai.com](https://developers.openai.com/api/docs/guides/migrate-to-responses/) ([developers.openai.com](https://developers.openai.com/api/docs/guides/text/) ([developers.openai.com](https://developers.openai.com/api/reference/python/resources/chat/subresources/completions/methods/create/)))

这意味着，在今天的学习路径里，Chat Completions 更适合这几种用途：

- **看懂旧项目**
- **理解大量历史教程**
- **做迁移对照**
- **在某些已上线旧系统中继续维护**

但它通常**不适合**再承担这些角色：

- 初学者第一次入门的主线
- 新项目默认起点
- 学 reasoning / 多工具 / 更 agentic 流程时的默认选择。([developers.openai.com](https://developers.openai.com/api/docs/guides/migrate-to-responses/) ([developers.openai.com](https://developers.openai.com/api/docs/guides/reasoning/) ([developers.openai.com](https://developers.openai.com/api/docs/guides/reasoning-best-practices/)))

一个很实用的判断标准是：
**如果你是在读旧代码，学习 Chat Completions 是有价值的；如果你是在开新项目，从 Responses 起步通常更对。**

------

### 12.6 更老的 `prompt` 风格：你看到 `completions.create()` 时该怎么想

在 Chat Completions 之前，还有更老的 **Completions API**。
官方文档已经明确标注：它的端点在 **2023 年 7 月** 收到最后一次更新，输入不是消息数组，而是一个自由文本 `prompt`。([developers.openai.com](https://developers.openai.com/api/docs/guides/completions/))

如果你看到类似这种代码：

```ts
const completion = await client.completions.create({
  model: "some-legacy-model",
  prompt: "Explain JavaScript closures in one paragraph.",
});
```

你要立刻意识到三件事：

第一，这不是当前主线。
第二，这比 Chat Completions 还更早。
第三，它的学习价值主要是“历史认知”，不是“今天从零入门的最佳路径”。([developers.openai.com](https://developers.openai.com/api/docs/guides/completions/) ([developers.openai.com](https://developers.openai.com/api/docs/guides/migrate-to-responses/)))

这类资料仍然可能在搜索结果里大量出现，因为互联网内容会长期存在。
但对你来说，最重要的不是去把它全部学会，而是**能一眼识别它处在历史链条上的哪一层**。

------

### 12.7 Assistants API 也要放回“历史 / 迁移”位置看

这一点也很重要。
官方 Assistants migration guide 现在已经明确写到：**在 Responses API 达到功能对等后，Assistants API 已经 deprecated（已弃用）**，并且计划在 **2026 年 8 月 26 日** 关闭。官方 Deprecations 页面也列出了同样的关停日期，并建议迁移到 Responses API 和 Conversations API。([developers.openai.com](https://developers.openai.com/api/docs/assistants/migration/) ([developers.openai.com](https://developers.openai.com/api/docs/deprecations/)))

这对初学者意味着什么？
意味着如果你看到很多老教程还在讲：

- assistant
- thread
- run
- beta.threads.messages.create(...)
- beta.threads.runs.create(...)

你不要把它们当成当前主线来学。
它们现在更适合放进“历史背景 / 迁移理解”的脑区，而不是“新项目起步模板”的脑区。([developers.openai.com](https://developers.openai.com/api/docs/assistants/migration/) ([developers.openai.com](https://developers.openai.com/api/docs/deprecations/)))

这也是为什么前面我们一直没有把 Assistants 放进主线章节。不是因为它完全不值得知道，而是因为**它现在最有价值的用途是帮助你理解旧资料和旧系统，而不是指导新项目从零起步。**

------

### 12.8 阅读旧教程时，最该学的是“翻译能力”

到这里，你应该已经能把旧教程大致分层了。
但真正有用的不是死记“哪个旧、哪个新”，而是学会一种迁移翻译能力。

下面这张对照表，建议你记住：

| 看到的旧概念                          | 你脑中该自动翻译成什么                            |
| ------------------------------------- | ------------------------------------------------- |
| `client.chat.completions.create(...)` | 当前新项目优先考虑 `client.responses.create(...)` |
| `messages`                            | 当前主线更常见的是 `input` / items                |
| `choices[0].message.content`          | 当前主线更常读 `response.output_text`             |
| 纯 message 聊天思维                   | 更通用的 item / tool / multimodal 思维            |
| 旧 `response_format` 讨论             | 在 Responses 语境下优先想 `text.format`           |
| thread / run / assistant              | 放进 Assistants 迁移和历史理解里                  |

其中前几项，官方迁移指南都给出了很明确的对比；Structured Outputs 的新旧接口差异，前面第六章也已经讲过，在 Responses API 里主线应优先理解 `text.format`。([developers.openai.com](https://developers.openai.com/api/docs/guides/migrate-to-responses/) ([developers.openai.com](https://developers.openai.com/api/docs/guides/structured-outputs/))

这张表最大的价值，不是帮助你“背知识点”，而是帮助你在读旧文章时迅速判断：

- 这篇文章是在讲哪个时代的接口
- 我能借它学到什么
- 我要把哪些写法翻译成今天的主线语言

一旦你有了这种翻译能力，旧教程就不再是噪音，而会变成“可利用但不会带偏你”的资料。

------

### 12.9 哪些旧资料仍然有价值，哪些最容易误导初学者

不是所有旧资料都一样。

**仍然有价值的旧资料** 通常是这些：

- 讲 prompt 设计思路、任务拆解、few-shot 示例的
- 讲“为什么要服务端调用”“为什么不要暴露 API key”的
- 讲工程组织、错误处理、日志、重试思路的
- 讲旧系统如何迁移到新接口的。([developers.openai.com](https://developers.openai.com/api/docs/guides/text/) ([developers.openai.com](https://developers.openai.com/api/docs/guides/production-best-practices/) ([developers.openai.com](https://developers.openai.com/api/docs/guides/migrate-to-responses/)))

**最容易误导初学者的旧资料** 通常是这些：

- 把 Chat Completions 当成今天唯一主线的
- 完全不区分 Responses 和 Chat Completions 的
- 把 Assistants 当成新项目首选的
- 在浏览器里直接放 API key 的
- 还在用更老的 completions `prompt` 风格，却不说明历史背景的。([developers.openai.com](https://developers.openai.com/api/docs/guides/migrate-to-responses/) ([developers.openai.com](https://developers.openai.com/api/docs/assistants/migration/) ([developers.openai.com](https://developers.openai.com/api/reference/overview/) ([developers.openai.com](https://developers.openai.com/api/docs/guides/completions/)))

所以以后你读资料时，可以先问自己两个问题：

第一，这篇文章是在教“今天怎么开始”，还是在解释“过去怎么写”？
第二，它有没有明确标出这是当前推荐，还是历史背景？

如果没有这种区分，你就要自己做区分。

------

### 12.10 一个最小迁移思路：从“旧能跑”到“新主线”

如果你以后接手一个老项目，最现实的问题通常不是“重写一切”，而是“怎么逐步迁移”。
官方迁移指南的核心方向很明确：从 Chat Completions 迁到 Responses，重点理解这些变化：

- `messages` → `input`
- `message / choices` → `response / output`
- 更多能力直接围绕 Responses 展开
- 新项目推荐从 Responses 起步。([developers.openai.com](https://developers.openai.com/api/docs/guides/migrate-to-responses/))

一个朴素、适合初学者的迁移顺序通常是：

第一步，先把最简单的文本生成功能迁掉。
也就是把旧的：

```ts
const completion = await client.chat.completions.create({
  model: "gpt-5",
  messages: [{ role: "user", content: question }],
});

const text = completion.choices[0].message.content;
```

改成新的：

```ts
const response = await client.responses.create({
  model: "gpt-5",
  input: question,
});

const text = response.output_text;
```

第二步，再迁移结构化输出、工具调用、多模态输入这些更复杂能力。
因为这些地方恰恰是 Responses 相比旧接口收益更明显的区域。([developers.openai.com](https://developers.openai.com/api/docs/guides/migrate-to-responses/) ([developers.openai.com](https://developers.openai.com/api/docs/guides/function-calling/) ([developers.openai.com](https://developers.openai.com/api/reference/resources/responses/methods/create/)))

第三步，如果项目里还在用 Assistants 概念，则单独做更明确的迁移规划。
因为它不是简单的字段替换，而是整套交互模型在变化。官方已经给了单独的 Assistants migration guide。([developers.openai.com](https://developers.openai.com/api/docs/assistants/migration/))

------

### 12.11 本章你应该真正掌握了什么

学完这一章，你最重要的收获不是“背会旧接口”，而是具备了判断资料年代和主线位置的能力：

- 官方当前推荐：**新项目优先使用 Responses API**；Chat Completions 仍然支持。([developers.openai.com](https://developers.openai.com/api/docs/guides/migrate-to-responses/) ([developers.openai.com](https://developers.openai.com/api/docs/guides/text/)))
- Chat Completions 和 Responses 不是毫无关系，而是前者到后者的演进关系。([developers.openai.com](https://developers.openai.com/api/docs/guides/migrate-to-responses/))
- 旧式核心输入 / 输出心智模型是 `messages` 与 `choices`；当前主线更应理解为 `input`、items、`output_text`。([developers.openai.com](https://developers.openai.com/api/docs/guides/migrate-to-responses/))
- 更老的 Completions API 使用 `prompt`，并且官方明确说它在 2023 年 7 月收到最后一次更新。([developers.openai.com](https://developers.openai.com/api/docs/guides/completions/))
- Assistants API 已被官方标注为 deprecated，并计划于 **2026 年 8 月 26 日** 关闭，因此现在更适合作为迁移和历史理解对象，而不是新项目起点。([developers.openai.com](https://developers.openai.com/api/docs/assistants/migration/) ([developers.openai.com](https://developers.openai.com/api/docs/deprecations/)))
- 旧教程并非都没价值，但你要学会把它们翻译成今天的主线语言，而不是直接照搬。

到这里，这份学习笔记的“主线 + 历史边界”已经完整闭环了。
下一章我们会收个尾，但不是结束学习，而是给你一张更清楚的后续路线图：**进阶方向与生态视图：学完主线后，接下来往哪里走。**

## 第十三章：进阶方向与生态视图：学完主线后往哪里走

到这里，这份学习笔记的“必学主线”已经基本走完了。
你已经知道：

- SDK 是什么
- 为什么以服务端 Node.js / TypeScript 为主线
- Responses API 怎么调用
- 文本生成、流式输出、结构化输出、工具调用怎么理解
- 文件、图像、音频怎么接入
- 错误处理、工程结构、安全边界怎么落地

所以最后这一章，不是再塞一堆新 API，而是帮你建立一个更重要的东西：**后续学习路线图。**
因为 OpenAI 生态现在已经不只是“发一个模型请求”这么简单了。官方当前文档已经把 **Responses API、内建工具、Agents SDK、Realtime API、Batch API、MCP / Connectors、Background mode** 等能力放成了一整套逐层展开的体系。学会主线之后，真正关键的不是“看到什么都去学”，而是**知道什么该先学，什么该按场景进入**。([developers.openai.com](https://developers.openai.com/api/docs/guides/migrate-to-responses/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/migrate-to-responses/?utm_source=chatgpt.com)))

### 13.1 先定一个总原则：继续深入时，优先“沿主线扩展”，不要“横向到处开坑”

学完这本笔记后，最容易出现的情况是：
你突然发现还有很多很酷的东西——Agents SDK、Realtime、file search、MCP、Batch、background mode、deep research 模型、语音代理……然后每个都想点一点。
这其实很危险，因为你会很快从“掌握了一条主线”重新回到“每样都看过一点，但没有形成实战能力”的状态。

更合理的策略是：
**先沿着你已经掌握的 Responses API 主线往外扩。**
因为官方迁移指南把 Responses API 定义成统一接口，它已经覆盖了 built-in tools、多轮状态传递、文本与图像输入等核心能力；很多后续扩展，本质上都是在这条主线上长出来的。([developers.openai.com](https://developers.openai.com/api/docs/guides/migrate-to-responses/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/migrate-to-responses/?utm_source=chatgpt.com)))

可以先把后续方向分成三类：

**第一类：主线延伸型**
适合你现在马上继续往下学：

- file search
- code interpreter
- web search
- MCP / connectors
- background mode
  这些都和 Responses API 的“工具 + 多步交互”心智模型贴得很近。([developers.openai.com](https://developers.openai.com/api/docs/guides/tools/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/tools/?utm_source=chatgpt.com)))

**第二类：交互形态升级型**
适合你已经能做小应用后再进入：

- Realtime API
- 语音代理 / speech-to-speech
- 更强的低延迟多模态交互
  这些不是“多学一个参数”，而是会改变你的产品交互方式。官方 Realtime 指南强调它面向低延迟、多模态、语音到语音交互。([developers.openai.com](https://developers.openai.com/api/docs/guides/realtime/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/realtime/?utm_source=chatgpt.com)))

**第三类：批量 / 长任务 / 更复杂 agent 编排型**
适合你进入更真实的生产需求后再学：

- Batch API
- Background mode
- Agents SDK / AgentKit
  这些能力解决的是“任务更复杂、时间更长、工具更多、编排更重”的问题。([developers.openai.com](https://developers.openai.com/api/docs/guides/batch/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/batch/?utm_source=chatgpt.com)))

------

### 13.2 什么时候该去看 Realtime API

这是很多人很容易过早扑进去的方向。
官方 Realtime API 指南明确把它定义成：**用于构建低延迟、多模态 LLM 应用**，支持语音到语音交互，也支持音频、图像、文本作为输入，音频和文本作为输出；同一套能力还可以用于实时音频转写。([developers.openai.com](https://developers.openai.com/api/docs/guides/realtime/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/realtime/?utm_source=chatgpt.com)))

所以它适合这些场景：

- 你要做真正的语音助手
- 你要做实时口语对话
- 你要让模型边听边说
- 你要强交互、低延迟、流式音频体验

但它**不适合**作为你现在的第一优先级，如果你当前还处在这些阶段：

- 还在熟悉普通 Responses API
- 普通流式文本界面都还没做稳
- 还没把服务端中间层、日志、错误处理理顺
- 只是想做一个网页问答 / 总结 / 提取类应用

因为 Realtime 会引入新的复杂度：

- WebSocket / WebRTC
- 音频流输入输出
- 实时状态同步
- 更复杂的前后端交互
  这些复杂度和“OpenAI SDK 基础调用”不是一个级别。([developers.openai.com](https://developers.openai.com/api/docs/guides/realtime/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/realtime/?utm_source=chatgpt.com)))

所以一个很实用的建议是：
**当你已经能稳定做文本流式、文件输入、工具调用，并且明确要做语音 / 低延迟交互产品时，再系统学 Realtime。**
否则它很容易变成“又一个看起来很酷，但现在消化不了”的分支。

------

### 13.3 什么时候该去看 Agents SDK / AgentKit

官方现在已经把 Agents 这一条线单独拉出来了：
有 **Agents guide**，也有 **Agents SDK / AgentKit** 的文档。官方 Agents SDK 指南把它描述成：用很少的抽象来构建 agentic 应用，支持 tools、handoffs、streaming、tracing；TypeScript 版官方文档则强调它是一个轻量、生产可用的 SDK，核心原语很少。([developers.openai.com](https://developers.openai.com/api/docs/guides/agents-sdk/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/agents-sdk/?utm_source=chatgpt.com)))

那它和你现在学的 Responses API 是什么关系？
可以这样理解：

- **Responses API**：更底层、更通用，是统一的模型调用与工具交互接口
- **Agents SDK**：在此基础上，帮你更方便地组织 agent、tool、handoff、trace 等结构

也就是说，如果你现在还只是：

- 一个模型
- 几个工具
- 一个简单循环
  那前面学到的 Responses API 往往已经够用。

但如果你开始遇到这些需求：

- 不同角色的 agent 分工协作
- 一个 agent 调另一个 agent
- 想系统化地看 trace / 运行过程
- 想把 agent 编排写得比手搓 while 循环更清楚
- 想构建更完整的 agent 工作流

这时 Agents SDK 就会开始变得很有价值。官方 quickstart 甚至明确提到，Agents SDK 会自动生成 traces，你可以在 Dashboard 的 Trace viewer 里查看 agent 运行、工具调用和 handoff 过程。([openai.github.io](https://openai.github.io/openai-agents-js/guides/quickstart/) ([OpenAI](https://openai.github.io/openai-agents-js/guides/quickstart/?utm_source=chatgpt.com)))

所以这条路线最合适的进入时机通常是：
**你已经手写过至少一个工具调用循环，并且开始觉得“功能是能做，但编排越来越乱”时。**
那时你看 Agents SDK，会真正觉得它是在帮你减负；否则它很容易只是又多了一层新概念。

------

### 13.4 什么时候需要 Batch API 和 Background mode

这两个能力特别适合放在一起理解，因为它们都在处理一个共同问题：
**不是所有 OpenAI 调用都适合“用户点一下，马上等结果”。**

官方 Batch API 指南明确写到，它适合**异步批量任务**，有 **50% 更低成本**、**单独且更高的速率限制池**，并给出 **24 小时周转时间**，适合那些不需要立即返回的工作。([developers.openai.com](https://developers.openai.com/api/docs/guides/batch/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/batch/?utm_source=chatgpt.com)))

这类场景很典型，比如：

- 批量摘要一堆文档
- 批量打标签
- 批量抽取结构化信息
- 夜间离线处理历史数据

而官方 Background mode 指南则解决另一类问题：
**单个任务很长，普通同步请求容易超时或连接中断。**
文档明确说，background mode 允许你把长任务可靠地放到后台运行，适合像 GPT-5.2、GPT-5.2 pro 这类可能花几分钟完成复杂任务的模型调用。([developers.openai.com](https://developers.openai.com/api/docs/guides/background/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/background/?utm_source=chatgpt.com)))

所以你可以这样区分：

- **很多条任务，一起异步跑** → 看 Batch API
- **单条任务很长，要可靠后台执行** → 看 Background mode

这两者都不属于入门阶段必须掌握的内容，但一旦你进入生产环境，很可能很快遇到。
尤其当你发现自己开始写：

- 后台脚本
- 定时处理
- 大规模文档流水线
- 长时间 agent 任务
  那就说明你已经接近它们的适用边界了。([developers.openai.com](https://developers.openai.com/api/docs/guides/batch/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/batch/?utm_source=chatgpt.com)))

------

### 13.5 什么时候需要 Embeddings、File Search、Code Interpreter、MCP

这几个方向经常被人一起提，但其实用途很不一样。

**File Search**
官方 File Search 指南明确写到，它是 Responses API 的一个工具，允许模型在你上传过的文件知识库里做语义和关键词检索；实现上通过 vector stores 和文件上传来增强模型对你私有知识库的访问。([developers.openai.com](https://developers.openai.com/api/docs/guides/tools-file-search/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/tools-file-search/?utm_source=chatgpt.com)))

适合你在这些场景下进入：

- 你已经不满足于“单次上传文件问一次”
- 你希望模型检索一批长期维护的知识库文件
- 你要做问答式知识库、文档问答、资料助手

**Code Interpreter**
虽然这章不展开它的 API 细节，但官方 building agents 资料把它描述得很清楚：当问题涉及数字、表格、计算、代码执行时，code interpreter 会让模型先生成并执行 Python 代码，再给出答案。([developers.openai.com](https://developers.openai.com/tracks/building-agents/) ([OpenAI 开发者](https://developers.openai.com/tracks/building-agents/?utm_source=chatgpt.com)))

适合你在这些场景下进入：

- 数据分析
- 表格处理
- 图表与统计
- “只靠文本推理不如算一遍” 的任务

**MCP / Connectors**
官方 MCP and Connectors 指南说明，两者都可以通过 `mcp` built-in tool type 接入 Responses API；remote MCP server 用 `server_url`，connectors 则是把模型连接到更多外部数据源和能力。([developers.openai.com](https://developers.openai.com/api/docs/guides/tools-connectors-mcp/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/tools-connectors-mcp/?utm_source=chatgpt.com)))

适合你在这些场景下进入：

- 你不只想调用自己写的 function tools
- 你想把模型接到更多第三方系统
- 你要构建更开放的数据 / 工具生态

**Embeddings**
这一章不深入展开，因为它不在我们这份笔记的当前主线里；但从学习路线角度讲，通常它最值得进入的时机是：
**你已经知道自己为什么需要“向量检索 / 语义检索 / 相似度搜索”**，而不是因为“大家都在说 RAG”。
如果你当前只是想做“模型能读我的文件”，那很多时候先看官方 File Search，会比直接从 embeddings 底层开始更贴近需求。([developers.openai.com](https://developers.openai.com/api/docs/guides/tools-file-search/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/tools-file-search/?utm_source=chatgpt.com)))

一个很实用的顺序建议是：

1. 先学 File Search
2. 再学 Code Interpreter
3. 再学 MCP / Connectors
4. 最后再补 Embeddings 底层原理和自建检索体系

这样更符合“先满足应用需求，再补底层机制”的节奏。

------

### 13.6 一个面向初学者的后续学习顺序

如果你现在问：“那我学完这份笔记后，最合理的下一步顺序是什么？”
我会建议按下面这条路线继续走：

**第一步：补强主线，不要急着换赛道**
先把这些做熟：

- 多写几个 Responses API 小项目
- 至少写一个流式界面
- 至少写一个 Structured Outputs 项目
- 至少写一个 Tool Calling 闭环
  因为这些能力会成为后面所有进阶方向的地基。

**第二步：学 1~2 个最有真实业务价值的 built-in tools**
优先推荐：

- File Search
- Code Interpreter
  因为它们和你已经学过的“工具调用 / 文件输入 / 结构化输出”衔接很好。([developers.openai.com](https://developers.openai.com/api/docs/guides/tools-file-search/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/tools-file-search/?utm_source=chatgpt.com)))

**第三步：按产品类型选择方向**

- 做知识库 / 文档助手 → File Search
- 做数据分析 / 报表 → Code Interpreter
- 做语音助手 / 陪练 → Realtime
- 做多 agent 工作流 → Agents SDK
- 做离线批量处理 → Batch API
- 做长时间复杂任务 → Background mode
  这些方向分别对应官方不同的能力页。([developers.openai.com](https://developers.openai.com/api/docs/guides/realtime/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/realtime/?utm_source=chatgpt.com)))

**第四步：再去补生态层能力**

- MCP
- Connectors
- 更复杂的 agent orchestration
- 深度检索与研究型模型

这时你会更容易理解它们在整个系统里的位置，而不是把它们当成“又一堆新名词”。

------

### 13.7 学完主线后，最值得做的练习项目

最后给你一些比“继续看文档”更有效的方向。
如果你的目标是从“会用 SDK”真正过渡到“能做应用”，我更建议你做下面这些小项目：

**项目 1：一个流式问答页面**
目标：把第五章的流式能力真正做成前后端闭环。
你会练到：

- 服务端转发流
- 前端边收边显示
- 中断 / 错误处理

**项目 2：一个结构化提取工具**
比如：简历提取器、会议纪要提取器、联系人提取器。
你会练到：

- Zod schema
- `responses.parse()`
- 输出校验与错误兜底

**项目 3：一个带 1~2 个工具的助手**
比如：

- 天气 + 日历
- FAQ + 工单创建
- 文件问答 + 总结
  你会练到：
- function tools
- 工具执行器
- 多轮 tool loop

**项目 4：一个文档问答小应用**
目标：从“单文件 input_file”进化到“长期知识库检索”。
这时你就可以顺势去学 File Search。([developers.openai.com](https://developers.openai.com/api/docs/guides/tools-file-search/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/tools-file-search/?utm_source=chatgpt.com)))

**项目 5：一个简单语音 Demo**
在你已经做稳文本应用后，再去做：

- 语音转文字
- 文字转语音
- 最后才考虑 Realtime
  这样上升节奏会更稳。([developers.openai.com](https://developers.openai.com/api/docs/guides/audio/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/realtime/?utm_source=chatgpt.com)))

------

### 13.8 本章你应该真正带走什么

这最后一章，最重要的不是“我又认识了几个新名词”，而是你已经有了一张相对不容易走偏的路线图：

- **Responses API** 仍然是你后续学习的主干，它已经是统一的 agent-like 接口。([developers.openai.com](https://developers.openai.com/api/docs/guides/migrate-to-responses/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/migrate-to-responses/?utm_source=chatgpt.com)))
- **Realtime API** 适合低延迟、语音、多模态实时交互，不适合在基础还没稳时提前扑进去。([developers.openai.com](https://developers.openai.com/api/docs/guides/realtime/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/realtime/?utm_source=chatgpt.com)))
- **Agents SDK / AgentKit** 适合当你开始觉得手写 agent 编排、tools、handoffs、traces 越来越乱时再进入。([developers.openai.com](https://developers.openai.com/api/docs/guides/agents-sdk/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/agents-sdk/?utm_source=chatgpt.com)))
- **Batch API** 适合离线批量任务；**Background mode** 适合单个长任务。([developers.openai.com](https://developers.openai.com/api/docs/guides/batch/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/batch/?utm_source=chatgpt.com)))
- **File Search、Code Interpreter、MCP / Connectors** 是很值得沿主线继续扩展的方向。([developers.openai.com](https://developers.openai.com/api/docs/guides/tools-file-search/) ([OpenAI 开发者](https://developers.openai.com/api/docs/guides/tools-file-search/?utm_source=chatgpt.com)))
- 学习顺序上，最稳妥的方式不是“什么新就学什么”，而是“先把主线做熟，再按产品需求进入对应方向”。

到这里，这份围绕 **OpenAI 官方 JS/TS SDK（`openai`）** 的学习笔记主线就完整了。
接下来最适合做的，不是再多看几篇教程，而是选一个小项目，把这 13 章里至少 3~4 个能力真正串起来。
