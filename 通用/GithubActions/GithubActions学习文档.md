## 第 1 章：GitHub Actions 是什么，为什么值得学习

### GitHub Actions 是什么

GitHub Actions 是 GitHub 提供的一套自动化工作流能力。简单来说，它可以让你在 GitHub 仓库里定义一些规则：当某些事情发生时，自动执行一系列任务。

比如：

- 当你把代码推送到 GitHub 时，自动运行测试；
- 当有人提交 Pull Request 时，自动检查代码格式；
- 当代码合并到主分支后，自动构建并部署网站；
- 当每天凌晨到来时，自动执行定时任务；
- 当有人创建 issue 时，自动打标签或发送通知。

GitHub 官方文档将 GitHub Actions 描述为一种可以在仓库中自动化、定制和执行软件开发工作流的能力，也可以用于 CI/CD，也就是持续集成和持续交付 / 部署。([GitHub Docs](https://docs.github.com/en/actions?utm_source=chatgpt.com))

如果用一句更适合初学者的话来理解：

> GitHub Actions 就是 GitHub 仓库里的“自动化助手”。

你原本需要手动做的事情，比如安装依赖、运行测试、打包项目、上传产物、部署网站，都可以交给这个自动化助手来做。

它的核心思路可以先记成这一句话：

> 当 GitHub 仓库中发生某个事件时，自动执行一组预先写好的任务。

这里有三个关键词：

| 关键词   | 初步理解                                             |
| -------- | ---------------------------------------------------- |
| 事件     | 什么时候开始做，比如 push、pull request、手动触发    |
| 任务     | 要做什么，比如安装依赖、运行测试、构建项目           |
| 自动执行 | 不需要开发者每次手动操作，由 GitHub Actions 自动完成 |

这一章先不展开 workflow、job、step、runner 这些术语。现在只需要建立整体感觉：GitHub Actions 是围绕 GitHub 仓库运行的一套自动化系统。

------

### 它解决了什么问题

在没有 GitHub Actions 之前，很多团队会遇到类似的问题。

假设你正在开发一个前端项目，每次修改代码后，你可能需要手动执行这些命令：

```bash
npm install
npm run lint
npm test
npm run build
```

如果只是你一个人开发，这样做还可以接受。但一旦项目变大、团队人数变多，问题就会慢慢出现。

有人可能忘记运行测试，直接提交了有问题的代码。

有人可能本地环境和别人不一样，导致“我电脑上没问题，为什么你那里报错”。

有人可能在部署前忘记重新构建项目，线上代码不是最新的。

有人可能手动部署时传错文件，导致生产环境出问题。

这些问题本质上都和“重复操作依赖人工完成”有关。

GitHub Actions 的价值，就是把这些容易重复、容易遗忘、容易出错的操作，变成一套稳定的自动化流程。

比如原来是这样：

```text
开发者写代码
→ 手动运行测试
→ 手动打包
→ 手动部署
→ 手动确认结果
```

使用 GitHub Actions 后，可以变成这样：

```text
开发者写代码
→ 推送到 GitHub
→ GitHub Actions 自动运行测试
→ 自动打包
→ 自动部署
→ 输出执行结果
```

这并不意味着开发者什么都不用管，而是开发者可以把精力放在更重要的事情上：写代码、设计功能、修复问题，而不是反复执行同样的命令。

------

### 从“手动操作”到“自动化流程”

学习 GitHub Actions 时，初学者最容易误以为它只是“在 GitHub 上运行几行命令”。

这种理解不算错，但太浅了。

更准确地说，GitHub Actions 管理的是一整套自动化流程。

举一个生活化的类比。

假设你开了一家奶茶店，每次有顾客下单，你都要做这些事情：

```text
接单
→ 看配方
→ 准备杯子
→ 加茶底
→ 加小料
→ 封口
→ 打包
→ 交给顾客
```

如果每一步都靠临时记忆，很容易出错。于是你写了一张标准流程表，员工只要按流程执行即可。

GitHub Actions 中的 workflow，也就是工作流，就很像这张标准流程表。

在软件项目里，它可能长这样：

```text
代码提交
→ 拉取最新代码
→ 安装依赖
→ 运行代码检查
→ 运行测试
→ 构建项目
→ 部署到服务器
```

这就是“自动化流程”的意义。

它不是单独执行一个命令，而是把多个步骤按照一定顺序组织起来，并且在合适的时机自动运行。

GitHub 官方文档也提到，GitHub Actions 的 workflow 可以在仓库中发生事件时被触发，并且一个 workflow 可以包含一个或多个 jobs，每个 job 又可以包含多个 steps。([GitHub Docs](https://docs.github.com/en/actions/get-started/understand-github-actions?utm_source=chatgpt.com))

现在你不需要完全理解 job 和 step 的细节，只要先知道：

> GitHub Actions 不是零散命令的集合，而是可以描述完整自动化流程的工具。

------

### GitHub Actions 常见使用场景

GitHub Actions 的应用范围很广。对初学者来说，先重点理解几个最常见的场景就足够了。

| 场景           | 它能做什么                  | 举例                                   |
| -------------- | --------------------------- | -------------------------------------- |
| 自动测试       | 每次提交代码后自动运行测试  | 检查新代码有没有破坏旧功能             |
| 代码检查       | 自动检查代码风格和潜在错误  | 运行 ESLint、Prettier、TypeScript 检查 |
| 项目构建       | 自动打包项目                | 执行 `npm run build`                   |
| 自动部署       | 构建成功后自动发布          | 部署到 GitHub Pages、服务器或云平台    |
| 发布流程       | 自动生成版本、发布包        | 发布 npm 包、Docker 镜像               |
| 项目管理自动化 | 根据 issue、PR 自动处理事务 | 自动打标签、自动分配负责人             |
| 定时任务       | 按固定时间运行任务          | 每天同步数据、定期生成报告             |

对于前端开发者来说，最常见的入门场景通常是：

```text
push 代码
→ 自动安装依赖
→ 自动运行 lint
→ 自动运行测试
→ 自动构建项目
```

再进一步，就是：

```text
合并到 main 分支
→ 自动构建
→ 自动部署到线上环境
```

这也是很多团队引入 GitHub Actions 的第一步。

它不只适用于前端项目。后端项目、移动端项目、文档项目、开源项目、基础设施项目都可以使用 GitHub Actions。原因很简单：只要你的项目中存在重复性的命令或流程，就可能适合自动化。

------

### 它和 CI/CD 的关系

学习 GitHub Actions 时，经常会看到 CI/CD 这个词。

初学者可以先这样理解：

> CI/CD 是一种软件工程实践，GitHub Actions 是实现这种实践的工具之一。

CI 是 Continuous Integration，中文通常叫“持续集成”。

它关注的是：代码频繁合并时，如何尽早发现问题。

比如团队里有三个人同时写代码，每个人都觉得自己的代码没问题。但代码合到一起之后，可能出现冲突、测试失败、类型错误或构建失败。

CI 的作用就是在代码提交或合并时，自动执行检查流程，例如：

```text
安装依赖
→ 代码格式检查
→ 单元测试
→ 类型检查
→ 项目构建
```

如果这些步骤都通过，说明这次代码变更比较安全。

CD 可以有两种常见解释：

| 缩写                  | 含义     | 关注点                         |
| --------------------- | -------- | ------------------------------ |
| Continuous Delivery   | 持续交付 | 代码随时处于可以发布的状态     |
| Continuous Deployment | 持续部署 | 代码通过检查后自动部署到环境中 |

对于初学者来说，不必一开始纠结这两个词的边界。可以先记住：

> CI 更偏向“检查代码是否可靠”，CD 更偏向“把可靠的代码发布出去”。

GitHub Actions 同时可以支持 CI 和 CD。官方快速入门文档也明确说明，它可以用于自动化构建、测试和部署流程。([GitHub Docs](https://docs.github.com/en/actions/get-started/quickstart?utm_source=chatgpt.com))

一个典型流程可以这样理解：

```text
开发者提交代码
→ CI：自动检查、测试、构建
→ CD：自动发布或部署
```

如果放到前端项目里，可能是：

```text
提交代码到 main 分支
→ 安装依赖
→ 运行 ESLint
→ 运行测试
→ 打包 dist 目录
→ 部署到 GitHub Pages
```

这里前半部分属于 CI，后半部分属于 CD。

------

### 初学 GitHub Actions 前需要具备什么基础

学习 GitHub Actions 不要求你一开始就是 DevOps 工程师，也不要求你精通服务器、Docker 或云平台。

但最好具备一些基础知识：

| 基础能力                       | 为什么有帮助                                    |
| ------------------------------ | ----------------------------------------------- |
| 会使用 Git 和 GitHub           | GitHub Actions 是围绕 GitHub 仓库工作的         |
| 能看懂基本命令行               | workflow 里经常会执行 shell 命令                |
| 理解项目的安装、测试、构建命令 | 比如 `npm install`、`npm test`、`npm run build` |
| 能看懂简单 YAML                | GitHub Actions 的配置文件使用 YAML 编写         |

如果你是前端开发者，最好知道一个项目通常会有这些命令：

```bash
npm install
npm run dev
npm run lint
npm test
npm run build
```

因为 GitHub Actions 很多时候就是把你本地会运行的命令，搬到 GitHub 提供的执行环境中自动运行。

这也是一个非常重要的理解：

> GitHub Actions 不是替代你的项目命令，而是自动帮你运行这些命令。

比如你本地可以运行：

```bash
npm run build
```

那么 GitHub Actions 也可以在远程环境中运行它。

如果你本地项目本身不能正确安装、测试或构建，那么 GitHub Actions 通常也不会神奇地帮你修好。它只是把问题更早、更稳定地暴露出来。

------

### 这一章先建立的核心认知

到这里，我们先不要急着写配置文件。这一章最重要的是建立几个基础判断。

GitHub Actions 是 GitHub 提供的自动化能力。

它可以在仓库发生某些事件时，自动执行预先定义好的任务。

它常用于测试、构建、部署、发布、项目管理和定时任务。

它可以帮助团队减少重复操作，降低人为失误，让代码变更更可控。

它和 CI/CD 密切相关，但它本身不仅限于 CI/CD，也可以做很多仓库自动化工作。

如果用一句话收束本章：

> GitHub Actions 让 GitHub 仓库从“代码存放的地方”，变成了“可以自动执行开发流程的平台”。

下一章会正式进入 GitHub Actions 的核心概念。我们会把这一章中提到的“事件”“任务”“自动化流程”拆开来看，理解 workflow、event、job、step、action、runner 分别是什么，以及它们如何协作完成一次自动化执行。

## 第 2 章：GitHub Actions 的核心概念

### 从一条主线理解所有概念

上一章我们把 GitHub Actions 理解成 GitHub 仓库里的“自动化助手”：

```text
当 GitHub 仓库中发生某个事件时，
自动执行一组预先定义好的任务。
```

这一章要做的事情，就是把这句话拆开。

GitHub Actions 里最重要的几个概念是：

| 概念     | 中文理解          | 它回答的问题                   |
| -------- | ----------------- | ------------------------------ |
| workflow | 工作流            | 整个自动化流程是什么           |
| event    | 触发事件          | 什么时候执行                   |
| job      | 任务              | 要分成哪些任务执行             |
| step     | 步骤              | 每个任务里具体做什么           |
| action   | 可复用动作        | 哪些步骤可以复用别人写好的能力 |
| runner   | 运行器 / 执行环境 | 这些任务在哪里执行             |

它们之间的关系可以先这样理解：

```text
event 触发 workflow
workflow 包含一个或多个 job
job 运行在 runner 上
job 包含一个或多个 step
step 可以执行命令，也可以使用 action
```

GitHub 官方文档也用类似方式描述这些组成部分：workflow 由事件触发，包含一个或多个 job；job 在 runner 上执行，并由多个 step 组成；step 可以运行脚本，也可以运行可复用的 action。([GitHub Docs](https://docs.github.com/en/actions/get-started/understand-github-actions?utm_source=chatgpt.com))

这一章先建立概念地图，不急着追求完整配置细节。下一章我们会把这些概念写进真正的 YAML 文件中。

------

### workflow：自动化流程

workflow，中文可以叫“工作流”。

它是 GitHub Actions 中最大的执行单位。你可以把 workflow 理解成一份自动化流程说明书。

比如一个前端项目可能需要这样一条流程：

```text
当代码推送到 main 分支时
→ 拉取代码
→ 安装依赖
→ 检查代码格式
→ 运行测试
→ 构建项目
```

这整套流程，就是一个 workflow。

在 GitHub Actions 中，workflow 使用 YAML 文件来定义，并且要放在仓库的 `.github/workflows` 目录下。一个仓库可以有多个 workflow，每个 workflow 可以负责不同事情，例如测试、构建、部署、发布 npm 包等。([GitHub Docs](https://docs.github.com/en/actions/concepts/workflows-and-actions/workflows?utm_source=chatgpt.com))

例如：

```text
.github/
  workflows/
    ci.yml
    deploy.yml
    release.yml
```

这表示仓库中有三个工作流：

| 文件          | 可能负责的事情           |
| ------------- | ------------------------ |
| `ci.yml`      | 运行代码检查、测试和构建 |
| `deploy.yml`  | 自动部署项目             |
| `release.yml` | 发布版本或发布 npm 包    |

初学者可以先记住：

> workflow 是你写给 GitHub Actions 的“自动化流程说明书”。

后面我们写第一个工作流时，就会创建类似这样的文件：

```yaml
name: First Workflow

on: push

jobs:
  hello:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Hello GitHub Actions"
```

现在不用急着理解每一行。你只需要先看到它的大致结构：

```text
name：这个工作流叫什么
on：什么时候触发
jobs：触发后要执行哪些任务
```

这就是 workflow 的骨架。

------

### event：触发工作流的事件

event，中文可以叫“触发事件”。

workflow 不会无缘无故运行，它需要被某个事件触发。

比如：

```text
你把代码推送到 GitHub
→ 发生 push 事件
→ GitHub Actions 检查是否有 workflow 监听 push
→ 如果有，就运行对应 workflow
```

常见事件包括：

| 事件                | 什么时候发生               | 常见用途               |
| ------------------- | -------------------------- | ---------------------- |
| `push`              | 推送代码到仓库时           | 自动测试、构建         |
| `pull_request`      | 创建或更新 Pull Request 时 | 检查 PR 是否安全可合并 |
| `workflow_dispatch` | 手动点击按钮触发           | 手动部署、临时任务     |
| `schedule`          | 定时触发                   | 定期同步、定期检查     |
| `release`           | 创建 release 时            | 发布包、构建产物       |

GitHub Actions 支持仓库内事件、定时事件、手动事件，也支持一些外部事件触发方式。([GitHub Docs](https://docs.github.com/en/actions/reference/workflows-and-actions?utm_source=chatgpt.com))

在 workflow 文件中，触发事件通过 `on` 配置。

最简单的写法是：

```yaml
on: push
```

意思是：

```text
只要发生 push 事件，就运行这个工作流。
```

也可以写成多个事件：

```yaml
on:
  - push
  - pull_request
```

意思是：

```text
push 时运行；
创建或更新 pull request 时也运行。
```

对初学者来说，最先需要掌握的是 `push` 和 `pull_request`。

因为它们对应最常见的开发场景：

```text
push：我提交了代码，需要自动检查
pull_request：我准备合并代码，需要自动验证
```

初学阶段不要一上来就记所有事件。GitHub Actions 支持很多事件，但真正高频使用的，通常先从这几个开始。

------

### job：工作流中的任务

job，中文可以叫“任务”。

一个 workflow 可以包含一个或多个 job。你可以把 job 理解成工作流里的一个相对独立的任务单元。

比如一个前端项目的 CI 工作流，可能包含这些任务：

```text
lint：检查代码格式
test：运行测试
build：构建项目
```

它们可以写成三个 job：

```text
workflow: CI
  job 1: lint
  job 2: test
  job 3: build
```

也可以暂时写成一个 job：

```text
workflow: CI
  job: check
    step 1: 安装依赖
    step 2: 运行 lint
    step 3: 运行 test
    step 4: 运行 build
```

初学阶段建议先用一个 job，把流程跑通；等熟悉之后，再拆成多个 job。

在 YAML 中，job 写在 `jobs` 下面：

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Build project"
```

这里的 `build` 是 job 的 ID，也就是这个任务在配置文件里的名字。

需要注意的是，job ID 主要给 GitHub Actions 识别用，不一定是显示在界面上的完整标题。后面还可以用 `name` 给 job 设置更友好的展示名称。

一个 workflow 中如果有多个 job，默认情况下它们通常可以并行执行；如果你希望某个 job 等另一个 job 成功后再执行，需要使用 `needs` 来声明依赖关系。GitHub 官方文档也说明，`needs` 可以用来定义一个 job 必须等待哪些 job 成功完成。([GitHub Docs](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-jobs?utm_source=chatgpt.com))

例如：

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Run tests"

  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - run: echo "Build project"
```

这段配置表达的是：

```text
先运行 test；
test 成功后，再运行 build。
```

但这属于稍微进阶一点的内容。现在你只需要先记住：

> job 是 workflow 里的任务单元，一个 workflow 可以有一个或多个 job。

------

### step：任务中的具体步骤

step，中文可以叫“步骤”。

如果 job 是一个任务，那么 step 就是这个任务里一条一条要执行的具体动作。

例如有一个 job 叫 `build`，它可能包含这些 step：

```text
step 1：拉取代码
step 2：安装 Node.js
step 3：安装依赖
step 4：运行测试
step 5：构建项目
```

在 YAML 里大致长这样：

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Step 1"
      - run: echo "Step 2"
```

在同一个 job 中，step 通常是按照从上到下的顺序执行。

这点很重要。

比如下面这个流程是合理的：

```text
先安装依赖
再运行测试
再构建项目
```

对应到命令就是：

```bash
npm install
npm test
npm run build
```

如果顺序写反了，就很可能失败：

```bash
npm test
npm install
```

因为依赖还没安装，测试命令可能找不到需要的包。

在 GitHub Actions 里，step 有两种常见写法：

第一种是直接运行命令：

```yaml
- run: npm install
```

第二种是使用别人写好的 action：

```yaml
- uses: actions/checkout@v4
```

你可以先这样区分：

| 写法   | 作用                  |
| ------ | --------------------- |
| `run`  | 直接执行命令          |
| `uses` | 使用一个现成的 action |

下一章我们写第一个 workflow 时，会看到 `run` 的用法。后面的章节会专门讲 `uses` 和 action。

------

### action：可复用的动作

action，中文可以理解为“可复用动作”。

这是 GitHub Actions 里非常重要、也很容易让初学者混淆的概念。

先看一个问题：

如果每个项目都需要“拉取仓库代码”，那是不是每个人都要自己写一遍拉取代码的逻辑？

当然不需要。

GitHub Actions 生态中有很多已经写好的 action，可以直接复用。

最常见的例子是：

```yaml
- uses: actions/checkout@v4
```

这行配置的作用是：

```text
把当前 GitHub 仓库的代码拉取到 runner 上，
让后续步骤可以访问项目文件。
```

如果没有这一步，runner 虽然启动了，但你的项目代码不一定已经出现在执行环境中。对于初学者来说，这是一个非常常见的疑惑：

> 我的仓库里明明有 `package.json`，为什么 GitHub Actions 里运行 `npm install` 时却找不到？

很多时候原因就是没有先使用 `actions/checkout` 拉取代码。

action 的价值在于复用。

比如这些事情通常都可以用 action 简化：

| 需求                | 常用 action 思路            |
| ------------------- | --------------------------- |
| 拉取代码            | `actions/checkout`          |
| 安装 Node.js        | `actions/setup-node`        |
| 上传构建产物        | `actions/upload-artifact`   |
| 下载构建产物        | `actions/download-artifact` |
| 部署到 GitHub Pages | 使用官方 Pages 相关 actions |

GitHub 官方文档说明，action 是可以组合进 job 的独立任务，可以自己创建，也可以使用 GitHub 社区共享的 action。([GitHub Docs](https://docs.github.com/en/actions/concepts/workflows-and-actions?utm_source=chatgpt.com))

不过，初学阶段不需要马上学习如何自己写 action。你可以先把 action 理解成：

> 别人已经封装好的自动化步骤，我们可以在 workflow 里直接拿来用。

------

### runner：真正执行任务的机器

runner，中文可以叫“运行器”或“执行环境”。

这是很多初学者容易忽略但非常关键的概念。

当你在 GitHub Actions 里写：

```yaml
- run: npm install
```

这条命令不是在你的电脑上执行，也不是在 GitHub 网页里执行，而是在一个 runner 上执行。

runner 可以理解成 GitHub Actions 为 workflow 准备的一台机器。

这台机器会：

```text
接收 GitHub Actions 分配的 job
→ 准备执行环境
→ 执行 steps
→ 把日志和结果回传给 GitHub
```

GitHub 提供 Linux、Windows 和 macOS 类型的虚拟机来运行 workflow；也可以使用自己维护的 self-hosted runner。([GitHub Docs](https://docs.github.com/en/actions/get-started/understand-github-actions?utm_source=chatgpt.com))

在配置文件中，runner 通过 `runs-on` 指定：

```yaml
runs-on: ubuntu-latest
```

意思是：

```text
这个 job 在 GitHub 提供的 Ubuntu 环境中运行。
```

常见选择有：

| 配置             | 含义                 | 常见场景                |
| ---------------- | -------------------- | ----------------------- |
| `ubuntu-latest`  | 最新稳定 Ubuntu 环境 | 前端、后端、大多数 CI   |
| `windows-latest` | Windows 环境         | 需要 Windows 环境的软件 |
| `macos-latest`   | macOS 环境           | iOS、macOS 相关构建     |

对于大多数前端项目，初学阶段通常使用：

```yaml
runs-on: ubuntu-latest
```

因为它速度快、成本低、生态支持好，也最常见。

runner 还有一个重要特点：

> 每次 workflow 运行时，通常可以把它理解成一台新的、干净的机器。

这意味着你不能假设上一次运行留下的文件、依赖或构建结果还在。

所以在 CI 中经常需要重新执行：

```bash
npm install
npm run build
```

后面讲缓存时，我们会再解释如何减少重复安装依赖带来的时间消耗。

------

### 把这些概念串起来

现在我们把这一章的概念重新串成一条完整流程。

假设你有一个前端项目，你希望每次推送代码时自动构建。

GitHub Actions 的执行过程可以这样理解：

```text
1. 你 push 代码到 GitHub 仓库
2. GitHub 发现发生了 push event
3. GitHub 检查 .github/workflows 目录下的 workflow 文件
4. 如果某个 workflow 配置了 on: push，就触发它
5. workflow 开始运行
6. workflow 中的 job 被分配到 runner
7. runner 按顺序执行 job 里的 steps
8. step 可能执行 shell 命令，也可能使用 action
9. 所有步骤完成后，GitHub 显示运行成功或失败
```

如果用一张结构图来表示：

```text
event
  ↓
workflow
  ↓
jobs
  ↓
runner
  ↓
steps
  ↓
run / uses action
```

再放进一个具体例子：

```yaml
name: CI

on: push

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm install
      - run: npm run build
```

这段配置可以先粗略理解为：

```text
这个工作流叫 CI；
当 push 代码时触发；
它有一个叫 build 的任务；
这个任务运行在 Ubuntu runner 上；
任务会先拉取代码；
然后安装依赖；
最后构建项目。
```

现在你还不需要完全掌握 YAML 的每个细节，但应该已经能看懂它的大致结构。

这正是本章的目标：不是立刻写复杂工作流，而是先知道每个概念在整体流程中的位置。

------

### 初学者容易混淆的几个点

刚接触 GitHub Actions 时，下面几个概念特别容易混在一起。

| 容易混淆的点             | 正确理解                                             |
| ------------------------ | ---------------------------------------------------- |
| workflow 和 job          | workflow 是整个流程，job 是流程里的任务              |
| job 和 step              | job 是任务单元，step 是任务里的具体步骤              |
| action 和 GitHub Actions | GitHub Actions 是整套平台，action 是其中可复用的步骤 |
| runner 和 GitHub 仓库    | runner 是执行任务的机器，仓库是存放代码和配置的地方  |
| `run` 和 `uses`          | `run` 执行命令，`uses` 使用现成 action               |

还有一个特别重要的提醒：

> GitHub Actions 运行失败，不一定是 GitHub Actions 本身错了，也可能是你的项目命令在干净环境中本来就跑不通。

比如你在本地可以构建成功，但 CI 中失败，可能是因为：

```text
本地有未提交的文件；
本地装过全局依赖；
本地 Node.js 版本和 runner 不一致；
某些环境变量只在本地存在；
代码依赖了大小写不一致的文件路径。
```

这些问题我们会在后面的实践和排错章节详细讲。

------

### 本章小结

这一章我们正式认识了 GitHub Actions 的核心概念。

可以先记住这条主线：

```text
event 触发 workflow，
workflow 包含 job，
job 运行在 runner 上，
job 由 step 组成，
step 可以 run 命令，也可以 uses action。
```

如果你能理解这句话，后面写 workflow 文件时就不会觉得 YAML 是一堆陌生配置了。

下一章我们会进入第一次真正的实践：创建 `.github/workflows` 目录，编写一个最小可运行的 workflow，并在 GitHub 的 Actions 页面查看它的执行结果。

## 第 3 章：写出第一个 GitHub Actions 工作流

### 这一章要完成什么

前两章我们已经建立了两个基础认知：

```text
GitHub Actions 是 GitHub 仓库里的自动化助手。
```

以及：

```text
event 触发 workflow，
workflow 包含 job，
job 运行在 runner 上，
job 由 step 组成，
step 可以 run 命令，也可以 uses action。
```

这一章开始，我们不再只看概念，而是写出第一个真正可以运行的 GitHub Actions 工作流。

这一章的目标很明确：

```text
当我们向 GitHub 仓库 push 代码时，
自动运行一个 workflow，
在 GitHub Actions 日志中输出几行信息。
```

也就是说，我们先不急着做前端项目的安装、测试、构建，而是先把最小流程跑通。

这一步非常重要。初学者学习 GitHub Actions 时，不要一开始就写复杂 CI。应该先确认三件事：

```text
workflow 文件放对了位置；
YAML 语法没有写错；
GitHub Actions 能被成功触发并执行。
```

只要这三件事跑通，后面再逐步加入 `npm install`、`npm run lint`、`npm test`、`npm run build` 就会顺很多。

------

### 创建 `.github/workflows` 目录

GitHub Actions 的工作流文件必须放在仓库中的 `.github/workflows` 目录下。每个 workflow 都是一个单独的 YAML 文件，文件扩展名通常是 `.yml` 或 `.yaml`。GitHub 官方文档也明确说明，工作流文件需要存放在仓库的 `.github/workflows` 目录中。([GitHub Docs](https://docs.github.com/zh/actions/get-started/quickstart?utm_source=chatgpt.com))

最终目录结构可以是这样：

```text
your-project/
  .github/
    workflows/
      hello-github-actions.yml
  package.json
  src/
  README.md
```

如果你的项目还没有 `.github` 目录，就自己创建。

在本地命令行中，可以这样操作：

```bash
mkdir -p .github/workflows
touch .github/workflows/hello-github-actions.yml
```

这两行命令在做什么：

```text
mkdir -p .github/workflows
```

表示创建 `.github/workflows` 目录。`-p` 的作用是：如果中间目录不存在，就一起创建；如果目录已经存在，也不会报错。

```text
touch .github/workflows/hello-github-actions.yml
```

表示创建一个名为 `hello-github-actions.yml` 的文件。

为什么要这样写：

GitHub 只会在约定目录中寻找 workflow 文件。如果你把文件放在项目根目录，例如：

```text
hello-github-actions.yml
```

GitHub Actions 不会把它当成工作流文件。

正确位置必须是：

```text
.github/workflows/hello-github-actions.yml
```

初学者很容易犯的错误是把目录写成：

```text
.github/workflow/
.github/action/
.github/actions/
github/workflows/
```

这些都不是正确目录。

注意第一个目录名是：

```text
.github
```

前面有一个点。

------

### 编写第一个最小工作流

现在打开 `.github/workflows/hello-github-actions.yml`，写入下面这段代码：

```yaml
name: Hello GitHub Actions

on: push

jobs:
  say-hello:
    runs-on: ubuntu-latest
    steps:
      - name: Print greeting
        run: echo "Hello GitHub Actions"

      - name: Print current time
        run: date

      - name: Print runner info
        run: echo "This job is running on $RUNNER_OS"
```

这就是一个最小但完整的 GitHub Actions 工作流。

它的效果是：

```text
当你 push 代码到 GitHub 仓库时，
GitHub Actions 会自动运行这个 workflow，
并在日志中输出问候语、当前时间和 runner 系统信息。
```

我们先整体看它的结构：

```yaml
name: Hello GitHub Actions

on: push

jobs:
  say-hello:
    runs-on: ubuntu-latest
    steps:
      - name: Print greeting
        run: echo "Hello GitHub Actions"
```

这几部分正好对应上一章讲过的核心概念。

| 配置        | 对应概念      | 作用                               |
| ----------- | ------------- | ---------------------------------- |
| `name`      | workflow 名称 | 显示在 GitHub Actions 页面上的名字 |
| `on`        | event         | 定义什么时候触发工作流             |
| `jobs`      | job 集合      | 定义要执行哪些任务                 |
| `say-hello` | job ID        | 当前任务的标识                     |
| `runs-on`   | runner        | 指定任务在哪种环境中运行           |
| `steps`     | step 集合     | 定义任务中的具体步骤               |
| `run`       | 执行命令      | 在 runner 中运行 shell 命令        |

GitHub Actions 的 workflow 使用 `on` 来定义触发事件，可以配置一个事件，也可以配置多个事件；`jobs` 用来定义工作流中要执行的任务。([GitHub Docs](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax?utm_source=chatgpt.com))

这段代码在做什么：

第一行：

```yaml
name: Hello GitHub Actions
```

表示这个 workflow 的名字叫 `Hello GitHub Actions`。

它主要用于 GitHub 页面展示，不影响执行逻辑。你可以理解为给这个自动化流程起一个容易识别的名字。

这一行：

```yaml
on: push
```

表示当仓库发生 `push` 事件时触发工作流。

也就是说，只要你把代码推送到 GitHub，这个 workflow 就会运行。

这一部分：

```yaml
jobs:
  say-hello:
```

表示这个 workflow 中有一个 job，job 的 ID 叫 `say-hello`。

注意，`say-hello` 不是固定写法，你也可以叫：

```yaml
jobs:
  demo:
```

或者：

```yaml
jobs:
  first-job:
```

但是建议名字要有意义，让别人一看就知道这个任务大概做什么。

这一行：

```yaml
runs-on: ubuntu-latest
```

表示这个 job 会运行在 GitHub 提供的 Ubuntu runner 上。

上一章说过，runner 就是真正执行任务的机器。对大多数前端项目和入门示例来说，`ubuntu-latest` 是最常见的选择。

这一部分：

```yaml
steps:
  - name: Print greeting
    run: echo "Hello GitHub Actions"
```

表示这个 job 里有一个 step，步骤名字叫 `Print greeting`，执行的命令是：

```bash
echo "Hello GitHub Actions"
```

它会在日志中打印：

```text
Hello GitHub Actions
```

第二个 step：

```yaml
- name: Print current time
  run: date
```

会执行 `date` 命令，输出 runner 当前环境中的时间。

第三个 step：

```yaml
- name: Print runner info
  run: echo "This job is running on $RUNNER_OS"
```

会输出当前 job 运行在哪种操作系统上。

`$RUNNER_OS` 是 GitHub Actions runner 环境中可以读取到的环境变量之一。你现在不需要记住所有环境变量，只要先知道：在 workflow 中可以读取一些由 GitHub Actions 提供的运行环境信息。

这段代码的关键逻辑是：

```text
push 事件发生
→ 触发 workflow
→ 创建 say-hello 这个 job
→ 分配 Ubuntu runner
→ 按顺序执行三个 steps
→ 在日志中看到输出结果
```

为什么第一个示例不直接写前端项目构建？

因为初学阶段最重要的是先验证 GitHub Actions 的完整链路：

```text
文件位置正确
→ 触发条件正确
→ runner 能启动
→ step 能执行
→ 日志能查看
```

如果第一步就写 `npm install`、`npm run build`，一旦失败，初学者很难判断到底是 GitHub Actions 配置错了，还是项目依赖、Node 版本、构建命令出了问题。

------

### 提交并推送到 GitHub

写好文件后，需要把它提交并推送到 GitHub。

本地可以执行：

```bash
git add .github/workflows/hello-github-actions.yml
git commit -m "add first github actions workflow"
git push
```

这几行命令在做什么：

```bash
git add .github/workflows/hello-github-actions.yml
```

把新创建的 workflow 文件加入 Git 暂存区。

```bash
git commit -m "add first github actions workflow"
```

创建一次提交。

```bash
git push
```

把提交推送到 GitHub 远程仓库。

因为我们的 workflow 中写了：

```yaml
on: push
```

所以当 `git push` 成功后，GitHub 仓库会收到一次 push 事件，然后触发这个 workflow。

官方快速入门文档中也说明，将 workflow 文件提交到仓库分支会触发 `push` 事件并运行工作流。([GitHub Docs](https://docs.github.com/zh/actions/get-started/quickstart?utm_source=chatgpt.com))

预期现象是：

```text
push 完成后，
打开 GitHub 仓库页面，
进入 Actions 标签页，
能看到一个名为 Hello GitHub Actions 的 workflow run。
```

如果你没有看到运行记录，先不要急着怀疑代码逻辑。优先检查这些地方：

```text
文件是否真的被 push 到 GitHub；
文件是否放在 .github/workflows 目录下；
文件扩展名是不是 .yml 或 .yaml；
当前仓库是否启用了 GitHub Actions；
这次 push 是否推到了当前 GitHub 仓库。
```

------

### 在 GitHub 页面查看运行结果

推送完成后，可以在 GitHub 页面查看运行结果。

操作路径通常是：

```text
进入 GitHub 仓库
→ 点击 Actions 标签页
→ 选择 Hello GitHub Actions
→ 点击最新的一次运行记录
→ 点击 say-hello 这个 job
→ 展开每个 step 查看日志
```

在日志中，你应该能看到类似内容：

```text
Hello GitHub Actions
Tue May 5 10:20:30 UTC 2026
This job is running on Linux
```

具体时间会根据 runner 运行时的时间变化，不一定和你本地电脑时间完全一致。

这说明几个关键点已经成功了：

```text
GitHub 找到了 workflow 文件；
push 事件成功触发了 workflow；
job 被分配到了 Ubuntu runner；
steps 按顺序执行完成；
日志成功回传到了 GitHub 页面。
```

如果 workflow 成功，GitHub Actions 页面通常会显示绿色对勾。

如果失败，则会显示红色叉号。

失败并不可怕。GitHub Actions 的排查方式主要就是看日志。你需要点进失败的 job，再展开失败的 step，找到具体报错信息。

初学者不要只看最外层的“失败”状态，而要进入具体 step 看日志。因为真正有价值的信息通常在 step 里面。

------

### 让工作流输出更多上下文信息

刚才的示例已经可以运行，但输出内容还比较简单。

我们可以稍微扩展一下，让它输出更多 GitHub Actions 上下文信息。

把 workflow 改成这样：

```yaml
name: Hello GitHub Actions

on: push

jobs:
  say-hello:
    runs-on: ubuntu-latest
    steps:
      - name: Print basic info
        run: |
          echo "Hello GitHub Actions"
          echo "Repository: $GITHUB_REPOSITORY"
          echo "Workflow: $GITHUB_WORKFLOW"
          echo "Actor: $GITHUB_ACTOR"
          echo "Event name: $GITHUB_EVENT_NAME"
          echo "Runner OS: $RUNNER_OS"
```

这里有一个新写法：

```yaml
run: |
```

它表示后面是一段多行命令。

下面这些命令会按顺序执行：

```bash
echo "Hello GitHub Actions"
echo "Repository: $GITHUB_REPOSITORY"
echo "Workflow: $GITHUB_WORKFLOW"
echo "Actor: $GITHUB_ACTOR"
echo "Event name: $GITHUB_EVENT_NAME"
echo "Runner OS: $RUNNER_OS"
```

这段代码在做什么：

它会输出当前 workflow 运行时的一些信息，例如：

| 变量                 | 含义                     |
| -------------------- | ------------------------ |
| `$GITHUB_REPOSITORY` | 当前仓库                 |
| `$GITHUB_WORKFLOW`   | 当前 workflow 名称       |
| `$GITHUB_ACTOR`      | 触发 workflow 的用户     |
| `$GITHUB_EVENT_NAME` | 触发 workflow 的事件名称 |
| `$RUNNER_OS`         | runner 的操作系统        |

预期输出大致类似：

```text
Hello GitHub Actions
Repository: username/demo-repo
Workflow: Hello GitHub Actions
Actor: username
Event name: push
Runner OS: Linux
```

这段代码的关键逻辑是：

```text
通过 GitHub Actions 提供的环境变量，
让我们知道当前 workflow 是谁触发的、在哪个仓库运行、由什么事件触发、运行在哪个系统上。
```

为什么这样写：

因为初学者刚开始学习 GitHub Actions 时，经常会觉得 workflow 像一个黑盒。输出这些上下文信息，可以帮助你建立一个更直观的感受：

```text
我 push 了代码；
GitHub 知道是谁 push 的；
GitHub 知道当前仓库是谁；
GitHub 知道这是 push 事件；
GitHub 把任务放到了 Linux runner 上执行。
```

初学者容易犯的错误是把多行命令写成这样：

```yaml
run:
  echo "Hello"
  echo "World"
```

这是错误写法。

正确写法应该使用 `|`：

```yaml
run: |
  echo "Hello"
  echo "World"
```

------

### 加入 `actions/checkout`：让 runner 拿到仓库代码

前面的示例只是输出信息，所以不需要读取项目文件。

但真实项目里，我们通常要运行：

```bash
npm install
npm run build
```

这些命令需要访问仓库里的 `package.json`、源码文件和配置文件。

这时就需要一个非常常见的 action：

```yaml
- uses: actions/checkout@v6
```

官方快速入门示例中也使用了 `actions/checkout` 来检出仓库代码，使 runner 可以访问仓库内容。([GitHub Docs](https://docs.github.com/zh/actions/get-started/quickstart?utm_source=chatgpt.com))

我们可以把 workflow 改成下面这样：

```yaml
name: Hello GitHub Actions

on: push

jobs:
  inspect-repository:
    runs-on: ubuntu-latest
    steps:
      - name: Check out repository code
        uses: actions/checkout@v6

      - name: List files
        run: ls -la

      - name: Print working directory
        run: pwd
```

这段代码在做什么：

第一步：

```yaml
- name: Check out repository code
  uses: actions/checkout@v6
```

使用 `actions/checkout` 这个 action，把当前仓库的代码下载到 runner 中。

第二步：

```yaml
- name: List files
  run: ls -la
```

列出当前目录下的文件。

第三步：

```yaml
- name: Print working directory
  run: pwd
```

输出当前所在目录。

关键逻辑是：

```text
runner 启动后，并不等于自动拥有你的项目代码；
使用 actions/checkout 后，runner 才能检出仓库内容；
后续步骤才能基于项目文件执行命令。
```

为什么这样写：

因为绝大多数真实 CI 工作流都需要先拿到代码。比如：

```text
读取 package.json；
安装依赖；
运行测试；
构建 src 目录；
读取配置文件。
```

如果没有 `actions/checkout`，后续命令很可能找不到项目文件。

预期现象是：

在 `List files` 这个 step 的日志中，你应该能看到仓库里的文件，例如：

```text
.github
README.md
package.json
src
```

具体内容取决于你的项目结构。

初学者容易犯的错误是直接写：

```yaml
steps:
  - run: npm install
  - run: npm run build
```

但没有先写：

```yaml
- uses: actions/checkout@v6
```

这样在某些情况下就会出现找不到 `package.json` 或项目文件的问题。

正确顺序通常是：

```yaml
steps:
  - uses: actions/checkout@v6
  - run: npm install
  - run: npm run build
```

先拿代码，再基于代码执行命令。

------

### 理解这个 workflow 的执行过程

现在我们用完整流程再串一次。

假设你的 workflow 文件是：

```yaml
name: Hello GitHub Actions

on: push

jobs:
  inspect-repository:
    runs-on: ubuntu-latest
    steps:
      - name: Check out repository code
        uses: actions/checkout@v6

      - name: List files
        run: ls -la

      - name: Print working directory
        run: pwd
```

当你执行：

```bash
git push
```

之后，会发生这些事情：

```text
1. GitHub 收到一次 push 事件。
2. GitHub 检查仓库中的 .github/workflows 目录。
3. GitHub 找到 hello-github-actions.yml。
4. GitHub 发现这个 workflow 配置了 on: push。
5. workflow 被触发。
6. GitHub 创建 inspect-repository 这个 job。
7. job 被分配到 ubuntu-latest runner。
8. runner 执行第一个 step：使用 actions/checkout 检出代码。
9. runner 执行第二个 step：运行 ls -la。
10. runner 执行第三个 step：运行 pwd。
11. GitHub 收集日志并显示成功或失败。
```

和上一章的概念对应起来就是：

| 执行阶段                    | 对应概念          |
| --------------------------- | ----------------- |
| `git push`                  | 触发事件 event    |
| `hello-github-actions.yml`  | 工作流 workflow   |
| `inspect-repository`        | 任务 job          |
| `ubuntu-latest`             | 运行器 runner     |
| `checkout`、`ls -la`、`pwd` | 步骤 steps        |
| `actions/checkout@v6`       | 可复用动作 action |
| `ls -la`、`pwd`             | shell 命令        |

这就是 GitHub Actions 的基本运行模型。

你会发现，workflow 文件并没有做什么神秘的事情。它只是把“什么时候运行”“在哪里运行”“按什么顺序运行哪些步骤”写清楚。

------

### 初学者常见错误

第一个 workflow 最容易出错的地方，通常不是逻辑复杂，而是格式和位置问题。

| 问题                | 错误示例                          | 正确做法                   |
| ------------------- | --------------------------------- | -------------------------- |
| 文件位置错误        | `workflows/ci.yml`                | `.github/workflows/ci.yml` |
| 扩展名错误          | `ci.txt`                          | `ci.yml` 或 `ci.yaml`      |
| 目录名错误          | `.github/workflow/ci.yml`         | `.github/workflows/ci.yml` |
| 缩进错误            | `steps` 和 `runs-on` 同级关系写乱 | 使用两个空格保持层级       |
| 忘记冒号            | `jobs`                            | `jobs:`                    |
| 把 `on` 写错        | `On: push`                        | `on: push`                 |
| 没有 push 到 GitHub | 只在本地创建文件                  | 提交并 `git push`          |
| 仓库禁用了 Actions  | Actions 页不可用                  | 检查仓库 Actions 设置      |

YAML 对缩进非常敏感。下面是一个错误示例：

```yaml
name: Bad Workflow

on: push

jobs:
say-hello:
runs-on: ubuntu-latest
steps:
- run: echo "Hello"
```

它的问题是层级完全丢失了。

正确写法应该是：

```yaml
name: Good Workflow

on: push

jobs:
  say-hello:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Hello"
```

可以观察缩进关系：

```text
jobs:
  say-hello:
    runs-on:
    steps:
      - run:
```

`jobs` 下面是具体 job。

具体 job 下面是 `runs-on` 和 `steps`。

`steps` 下面是一条一条的 step。

还有一个常见问题是把 YAML 当成 JavaScript 或 JSON 来写。

错误写法：

```yaml
on = push
```

正确写法：

```yaml
on: push
```

YAML 使用冒号表示键值关系，不使用等号。

------

### 本章小结

这一章我们完成了第一个真正可运行的 GitHub Actions workflow。

你已经知道：

```text
workflow 文件必须放在 .github/workflows 目录下；
workflow 文件通常使用 .yml 或 .yaml 后缀；
on: push 表示 push 代码时触发；
jobs 定义工作流中的任务；
runs-on 指定 runner 环境；
steps 定义任务中的步骤；
run 可以执行 shell 命令；
uses 可以使用现成 action；
actions/checkout 可以把仓库代码检出到 runner 中。
```

更重要的是，我们完成了从概念到实践的第一步。

现在你已经可以写出这样的自动化流程：

```text
push 代码
→ 触发 workflow
→ 启动 Ubuntu runner
→ 检出仓库代码
→ 执行几条命令
→ 查看运行日志
```

下一章会继续深入一个关键问题：workflow 到底什么时候会运行？我们会围绕 `on` 展开，学习 `push`、`pull_request`、`workflow_dispatch`，以及如何限制只在特定分支或特定文件变化时触发工作流。

## 第 4 章：触发机制：什么时候执行工作流

### 先理解 `on`：工作流的“启动开关”

上一章我们写出了第一个可以运行的工作流：

```yaml
name: Hello GitHub Actions

on: push

jobs:
  say-hello:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Hello GitHub Actions"
```

其中最关键的一行是：

```yaml
on: push
```

它的意思是：

```text
当仓库发生 push 事件时，运行这个 workflow。
```

在 GitHub Actions 中，`on` 用来定义 workflow 的触发条件。workflow 不会自己随便运行，它必须由某个事件触发，比如代码推送、Pull Request 更新、手动点击按钮、定时任务等。GitHub 官方文档也把这些触发 workflow 运行的事件称为 workflow triggers。([GitHub Docs](https://docs.github.com/actions/using-workflows/events-that-trigger-workflows?utm_source=chatgpt.com))

可以把 `on` 理解成自动化流程的“启动开关”。

上一章我们已经见过：

```text
push 代码
→ 发生 push 事件
→ on: push 匹配成功
→ workflow 开始执行
```

这一章要重点解决的问题就是：

> 如何控制 workflow 在合适的时机运行，而不是每次都乱跑，或者该跑的时候没跑。

------

### `push`：代码推送时触发

`push` 是初学 GitHub Actions 时最常用的触发事件之一。

最简单的写法是：

```yaml
on: push
```

它表示：只要有人向仓库推送代码，就触发这个 workflow。

例如：

```bash
git add .
git commit -m "update homepage"
git push
```

当 `git push` 成功后，GitHub 仓库会收到一次 `push` 事件。如果 workflow 配置了 `on: push`，它就会自动运行。

一个完整示例：

```yaml
name: Push Demo

on: push

jobs:
  show-message:
    runs-on: ubuntu-latest
    steps:
      - name: Print message
        run: echo "This workflow was triggered by push"
```

这段代码在做什么：

```text
当代码被 push 到仓库时，
GitHub Actions 会启动 Push Demo 这个 workflow，
然后在 Ubuntu runner 上运行 show-message 这个 job，
最后执行 echo 命令输出一段文字。
```

关键逻辑是：

```text
push 是触发事件；
show-message 是任务；
ubuntu-latest 是执行环境；
echo 是具体执行的命令。
```

为什么这样写：

因为 `push` 非常适合用来做基础 CI。比如每次代码推送后自动检查：

```text
代码是否能安装依赖；
代码格式是否正确；
测试是否通过；
项目是否能成功构建。
```

一个更接近真实项目的写法可能是：

```yaml
name: Basic CI

on: push

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - name: Check out repository code
        uses: actions/checkout@v6

      - name: Install dependencies
        run: npm install

      - name: Run build
        run: npm run build
```

这段代码的预期现象是：

```text
每次 push 后，
GitHub Actions 自动拉取仓库代码，
安装依赖，
执行构建命令。
```

如果构建成功，workflow 显示绿色对勾。

如果构建失败，workflow 显示红色叉号，并且可以在失败的 step 日志中看到具体错误。

初学者容易犯的错误是：以为 `on: push` 只在推送到 `main` 分支时触发。

实际上，简单写成 `on: push` 时，它通常会响应仓库中的 push 事件；如果你只希望某些分支触发，就需要加分支过滤。GitHub 的 workflow 语法支持为 `push` 配置 `branches`、`branches-ignore`、`tags`、`tags-ignore` 等过滤条件。([GitHub Docs](https://docs.github.com/actions/reference/workflows-and-actions/workflow-syntax?utm_source=chatgpt.com))

------

### 只在指定分支 push 时触发

真实项目里，我们通常不希望所有分支 push 都触发完整流程。

比如：

```text
feature/login 分支 push：只需要基础检查；
main 分支 push：需要检查、构建，甚至部署；
release 分支 push：可能需要打包发布。
```

如果只希望在 `main` 分支发生 push 时运行，可以这样写：

```yaml
name: Main Branch CI

on:
  push:
    branches:
      - main

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - run: echo "This workflow only runs on push to main"
```

这段代码在做什么：

```text
只有当代码 push 到 main 分支时，
这个 workflow 才会运行。
```

关键逻辑在这里：

```yaml
on:
  push:
    branches:
      - main
```

它不是简单地监听所有 push，而是监听：

```text
push 事件 + 目标分支是 main
```

为什么这样写：

因为 `main` 分支通常代表项目的主线代码。很多团队会把更严格、更耗时的检查放在主分支，避免每个临时分支都触发完整流程。

如果希望多个分支触发，可以这样写：

```yaml
on:
  push:
    branches:
      - main
      - develop
```

表示：

```text
push 到 main 时触发；
push 到 develop 时也触发。
```

还可以使用通配符匹配一类分支：

```yaml
on:
  push:
    branches:
      - 'release/**'
```

这表示匹配类似这样的分支：

```text
release/v1.0
release/v1.1
release/2026-05
```

注意这里的 `'release/**'` 建议加引号。因为 `*` 在 YAML 中有特殊含义，加引号可以减少解析问题。

初学者常见错误是把 `branches` 写错层级。

错误写法：

```yaml
on:
  push:
  branches:
    - main
```

这个写法中，`branches` 没有正确放在 `push` 下面。

正确写法：

```yaml
on:
  push:
    branches:
      - main
```

观察缩进：

```text
on
  push
    branches
      main
```

YAML 中的缩进就是层级。触发条件写错层级时，workflow 可能不会按你预期运行。

------

### `pull_request`：提交合并请求时触发

`pull_request` 是另一个非常重要的触发事件。

它通常用于检查 Pull Request 是否可以安全合并。

比如团队开发中常见流程是：

```text
开发者从 main 拉出 feature 分支
→ 在 feature 分支开发功能
→ 提交 Pull Request
→ GitHub Actions 自动运行检查
→ 检查通过后再合并
```

最简单写法：

```yaml
on: pull_request
```

完整示例：

```yaml
name: Pull Request Check

on: pull_request

jobs:
  check-pr:
    runs-on: ubuntu-latest
    steps:
      - name: Print message
        run: echo "This workflow was triggered by a pull request"
```

这段代码在做什么：

```text
当有人创建或更新 Pull Request 时，
GitHub Actions 会运行这个 workflow，
用来检查这次准备合并的代码。
```

`pull_request` 非常适合做这些事情：

```text
运行 lint；
运行测试；
检查 TypeScript 类型；
构建项目；
检查代码覆盖率；
阻止不合格代码进入主分支。
```

对于团队协作来说，`pull_request` 比单纯的 `push` 更适合做合并前检查。

因为它的关注点不是“有人推送了代码”，而是：

```text
这批代码准备合并进目标分支，合并前要不要先检查？
```

一个前端项目的 Pull Request 检查可以写成这样：

```yaml
name: PR Check

on:
  pull_request:
    branches:
      - main

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - name: Check out repository code
        uses: actions/checkout@v6

      - name: Install dependencies
        run: npm install

      - name: Run lint
        run: npm run lint

      - name: Run tests
        run: npm test

      - name: Run build
        run: npm run build
```

这段代码在做什么：

```text
当有人向 main 分支发起 Pull Request 时，
自动拉取代码，
安装依赖，
运行 lint、test 和 build。
```

关键逻辑是：

```yaml
on:
  pull_request:
    branches:
      - main
```

这里的 `branches` 指的是 Pull Request 的目标分支，也就是准备合并到哪个分支。GitHub 官方文档也说明，`pull_request` 和 `pull_request_target` 可以使用 `branches` 过滤目标分支。([GitHub Docs](https://docs.github.com/actions/how-tos/write-workflows/choose-when-workflows-run/trigger-a-workflow?utm_source=chatgpt.com))

为什么这样写：

因为通常我们最关心的是：

```text
准备合并进 main 的代码是否可靠。
```

只要这条 PR 检查不通过，就可以要求开发者先修复问题，再合并。

预期现象是：

```text
创建 Pull Request 后，
PR 页面会出现 GitHub Actions 检查状态；
检查通过显示绿色对勾；
检查失败显示红色叉号；
点击详情可以进入日志页面。
```

初学者容易混淆 `push` 和 `pull_request`。

| 触发事件       | 关注点             | 常见用途                 |
| -------------- | ------------------ | ------------------------ |
| `push`         | 有代码被推送到仓库 | 提交后检查、主分支构建   |
| `pull_request` | 有代码准备合并     | 合并前验证、代码质量检查 |

如果是个人项目，刚开始用 `push` 就够了。

如果是团队项目，建议尽早使用 `pull_request` 做合并前检查。

------

### `workflow_dispatch`：手动触发工作流

前面两个事件都是自动触发：

```text
push：推送代码时触发；
pull_request：创建或更新 PR 时触发。
```

但有些流程不适合每次自动运行，而是希望开发者手动点击按钮再运行。

比如：

```text
手动部署测试环境；
手动发布一个版本；
手动清理缓存；
手动生成报告；
临时执行一次数据同步。
```

这时可以使用 `workflow_dispatch`。

最简单写法：

```yaml
on: workflow_dispatch
```

完整示例：

```yaml
name: Manual Run Demo

on: workflow_dispatch

jobs:
  manual-job:
    runs-on: ubuntu-latest
    steps:
      - name: Print message
        run: echo "This workflow was triggered manually"
```

这段代码在做什么：

```text
这个 workflow 不会因为 push 自动运行；
它需要用户进入 GitHub Actions 页面，
手动点击 Run workflow 按钮后才会运行。
```

GitHub 官方文档说明，当 workflow 配置了 `workflow_dispatch` 事件后，可以通过 GitHub 的 Actions 标签页、GitHub CLI 或 REST API 手动运行。([GitHub Docs](https://docs.github.com/actions/managing-workflow-runs/manually-running-a-workflow?utm_source=chatgpt.com))

它的使用路径通常是：

```text
进入 GitHub 仓库
→ 点击 Actions
→ 选择对应 workflow
→ 点击 Run workflow
→ 选择分支
→ 点击运行
```

为什么这样写：

因为有些操作风险比较高，不应该每次 push 都自动执行。

例如部署生产环境：

```text
push 到 main 后自动测试可以；
但是否立刻部署生产环境，可能需要人工确认。
```

这时可以先用手动触发：

```yaml
name: Manual Deploy

on: workflow_dispatch

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploying project..."
```

预期现象是：

```text
只有手动点击 Run workflow 后，
deploy job 才会运行。
```

初学者容易犯的错误是写了 `workflow_dispatch`，但找不到按钮。

可以检查：

```text
workflow 文件是否已经 push 到 GitHub；
文件是否在 .github/workflows 目录下；
当前是否在仓库的 Actions 页面；
仓库是否启用了 GitHub Actions；
workflow 文件是否存在于可运行的分支上。
```

------

### 给手动触发添加输入参数

`workflow_dispatch` 还可以接收输入参数。

例如，你希望手动运行部署流程时选择部署环境：

```text
dev
staging
production
```

可以这样写：

```yaml
name: Manual Deploy With Input

on:
  workflow_dispatch:
    inputs:
      environment:
        description: 'Choose deploy environment'
        required: true
        default: 'staging'

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Print target environment
        run: echo "Deploying to ${{ github.event.inputs.environment }}"
```

这段代码在做什么：

```text
手动运行 workflow 时，
GitHub 页面会让用户填写 environment；
workflow 运行后，
step 中会输出用户填写的环境名称。
```

关键逻辑是：

```yaml
inputs:
  environment:
    description: 'Choose deploy environment'
    required: true
    default: 'staging'
```

它定义了一个输入参数 `environment`。

在 step 中读取它：

```yaml
run: echo "Deploying to ${{ github.event.inputs.environment }}"
```

这里出现了一个新语法：

```text
${{ ... }}
```

它是 GitHub Actions 的表达式语法。现在不需要深入展开，只要先知道：它可以读取 GitHub Actions 上下文中的信息。后面讲变量、Secrets 和权限时，我们会更系统地学习它。

为什么这样写：

因为手动触发常常需要人工选择参数。

比如：

```text
部署到哪个环境；
发布哪个版本；
是否跳过测试；
是否执行清理任务。
```

预期现象是：

```text
点击 Run workflow 时，
页面出现 environment 输入框；
默认值是 staging；
运行后日志中显示 Deploying to staging。
```

初学者容易犯的错误是把输入参数当成普通 shell 变量使用。

错误写法：

```yaml
run: echo "Deploying to $environment"
```

这样通常读不到你在 `workflow_dispatch.inputs` 中定义的值。

正确写法是使用 GitHub Actions 表达式：

```yaml
run: echo "Deploying to ${{ github.event.inputs.environment }}"
```

------

### 路径过滤：只在特定文件变化时触发

有些项目是 monorepo，也就是一个仓库里放了多个项目。

例如：

```text
my-repo/
  frontend/
  backend/
  docs/
```

这时你可能不希望每次改文档都触发前端构建。

比如：

```text
修改 frontend/ 下的文件 → 运行前端 CI；
修改 docs/ 下的文件 → 不运行前端 CI。
```

这时可以使用 `paths`。

示例：

```yaml
name: Frontend CI

on:
  push:
    paths:
      - 'frontend/**'

jobs:
  frontend-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - run: echo "Frontend files changed"
```

这段代码在做什么：

```text
只有当 push 中包含 frontend/ 目录下的文件变化时，
这个 workflow 才会运行。
```

GitHub 官方文档说明，`push` 和 `pull_request` 事件可以根据变更文件路径来决定 workflow 是否运行；如果同时配置分支过滤和路径过滤，需要两个条件都满足才会运行。([GitHub Docs](https://docs.github.com/actions/reference/workflows-and-actions/workflow-syntax?utm_source=chatgpt.com))

关键逻辑是：

```yaml
paths:
  - 'frontend/**'
```

它表示匹配 `frontend/` 目录下的所有文件。

如果你修改的是：

```text
frontend/src/App.tsx
```

会触发。

如果你只修改：

```text
docs/README.md
```

不会触发。

为什么这样写：

因为大型项目中，减少不必要的 workflow 运行非常重要。它可以节省时间、减少排队、降低资源消耗，也让检查结果更聚焦。

还可以使用 `paths-ignore` 忽略某些路径：

```yaml
on:
  push:
    paths-ignore:
      - 'docs/**'
```

这表示：

```text
如果只修改 docs/ 下的文件，就不触发；
如果修改了 docs/ 之外的文件，仍然可能触发。
```

初学者容易犯的错误是同时使用 `paths` 和 `paths-ignore` 来表达复杂逻辑。刚入门时建议先掌握一种写法，不要一开始写过于复杂的过滤规则。

------

### 同时使用分支过滤和路径过滤

分支过滤和路径过滤可以一起使用。

比如你希望：

```text
只有 push 到 main 分支；
并且修改了 frontend/ 目录；
才运行前端 CI。
```

可以这样写：

```yaml
name: Frontend Main CI

on:
  push:
    branches:
      - main
    paths:
      - 'frontend/**'

jobs:
  frontend-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - run: echo "Frontend changed on main branch"
```

这段代码在做什么：

```text
workflow 需要同时满足两个条件：
1. push 到 main 分支；
2. 变更文件包含 frontend/ 下的内容。
```

关键逻辑是：

```yaml
branches:
  - main
paths:
  - 'frontend/**'
```

它们不是“满足任意一个就运行”，而是更接近：

```text
branches 条件满足，并且 paths 条件也满足，才运行。
```

这点对初学者很重要。

举几个例子：

| 操作                                             | 是否触发 |
| ------------------------------------------------ | -------- |
| push 到 `main`，修改 `frontend/App.tsx`          | 触发     |
| push 到 `main`，只修改 `docs/README.md`          | 不触发   |
| push 到 `feature/login`，修改 `frontend/App.tsx` | 不触发   |
| push 到 `feature/login`，修改 `docs/README.md`   | 不触发   |

为什么这样写：

这种配置适合比较成熟的项目。比如主分支上只有前端代码变化时，才执行前端构建或部署。

但在初学阶段，不建议一开始就把过滤条件写得太细。

更推荐的学习顺序是：

```text
先用 on: push 跑通；
再限制 branches；
最后根据项目复杂度加入 paths。
```

------

### 多事件触发：一个 workflow 支持多种启动方式

一个 workflow 可以配置多个触发事件。

比如你希望：

```text
push 到 main 时运行；
向 main 提交 PR 时运行；
必要时也可以手动运行。
```

可以这样写：

```yaml
name: CI

on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main

  workflow_dispatch:

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - run: echo "Run CI checks"
```

这段代码在做什么：

```text
这个 workflow 有三种触发方式：
1. push 到 main；
2. 创建或更新目标分支为 main 的 Pull Request；
3. 在 GitHub Actions 页面手动触发。
```

GitHub 官方部署文档也把 `pull_request`、`push` 和 `workflow_dispatch` 列为常见的部署触发方式。([GitHub Docs](https://docs.github.com/actions/deployment/about-deployments/deploying-with-github-actions?utm_source=chatgpt.com))

关键逻辑是：

```yaml
on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main

  workflow_dispatch:
```

注意 `workflow_dispatch:` 后面虽然没有更多配置，但冒号不能省略。

为什么这样写：

因为真实项目中，同一个检查流程可能需要在不同场景中运行。

例如 CI 检查：

```text
PR 阶段运行：提前发现问题；
main 分支 push 后运行：确认主分支状态；
手动运行：临时复查或排查问题。
```

初学者容易犯的错误是把多事件写成这样：

```yaml
on:
  push
  pull_request
```

这是错误的 YAML。

如果只是简单列多个事件，可以写成数组：

```yaml
on:
  - push
  - pull_request
```

但这种写法不方便给每个事件配置分支或路径过滤。

如果需要给事件添加细节，建议使用对象写法：

```yaml
on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main
```

------

### `schedule`：定时触发工作流

除了代码事件和手动触发，GitHub Actions 也支持定时触发。

例如：

```text
每天凌晨运行一次检查；
每周生成一次报告；
定期同步外部数据；
定期扫描依赖安全问题。
```

定时触发使用 `schedule`，并通过 cron 表达式配置时间。GitHub 文档说明，workflow 可以在指定时间表上运行，也可以由 GitHub 上的活动或外部事件触发。([GitHub Docs](https://docs.github.com/actions/using-workflows/events-that-trigger-workflows?utm_source=chatgpt.com))

示例：

```yaml
name: Scheduled Demo

on:
  schedule:
    - cron: '0 0 * * *'

jobs:
  scheduled-job:
    runs-on: ubuntu-latest
    steps:
      - run: echo "This workflow runs on a schedule"
```

这段代码在做什么：

```text
按照 cron 表达式定义的时间，
自动运行这个 workflow。
```

这里的：

```yaml
cron: '0 0 * * *'
```

大致可以理解为每天运行一次。

cron 表达式对初学者来说不必一开始深入掌握。先知道它由 5 个字段组成：

```text
分钟 小时 日期 月份 星期
```

比如：

```text
0 0 * * *
```

表示在每天的 0 点 0 分触发。

但这里要特别注意：GitHub Actions 的定时任务通常按 UTC 时间理解，而不是你本地所在时区。初学者如果发现“为什么没有在我电脑显示的时间运行”，经常是因为时区理解不同。

对于入门阶段，`schedule` 不是最优先要掌握的触发方式。建议先熟悉：

```text
push
pull_request
workflow_dispatch
```

再学习定时任务。

------

### 触发机制的常见设计方式

现在我们已经认识了几种常见触发事件。

真实项目里，应该如何选择？

可以先用下面这张表建立判断：

| 需求                   | 推荐触发方式        |
| ---------------------- | ------------------- |
| 每次提交代码后自动检查 | `push`              |
| 合并 PR 前自动检查     | `pull_request`      |
| 只在主分支变化后构建   | `push` + `branches` |
| 只在某个目录变化时运行 | `paths`             |
| 手动部署或手动发布     | `workflow_dispatch` |
| 每天或每周自动运行     | `schedule`          |

对初学者来说，推荐从这三种组合开始：

**个人项目：**

```yaml
on: push
```

简单直接，适合快速入门。

**团队项目：**

```yaml
on:
  pull_request:
    branches:
      - main
```

适合在合并前做质量检查。

**需要手动部署的项目：**

```yaml
on: workflow_dispatch
```

适合避免误部署，让发布动作由人工确认。

随着项目复杂度提高，再加入：

```text
branches；
paths；
schedule；
多个事件组合。
```

不要一开始就写过度复杂的触发条件。触发规则越复杂，排查“为什么没运行”就越困难。

------

### 初学者常见问题

**问题一：为什么我 push 了代码，但 workflow 没有运行？**

优先检查：

```text
workflow 文件是否放在 .github/workflows 目录；
文件后缀是否是 .yml 或 .yaml；
是否真的把文件 push 到 GitHub；
on 条件是否匹配当前事件；
branches 是否匹配当前分支；
paths 是否匹配本次修改的文件；
仓库 Actions 是否启用。
```

例如你写了：

```yaml
on:
  push:
    branches:
      - main
```

但你实际 push 到：

```text
feature/login
```

那么 workflow 不会运行，这是正常现象。

**问题二：为什么修改了文件，但路径过滤没有触发？**

看这个配置：

```yaml
on:
  push:
    paths:
      - 'frontend/**'
```

只有当本次 push 中包含 `frontend/` 下的文件变化时才会触发。

如果你只改了：

```text
README.md
```

它不会运行。

这不是错误，而是过滤条件生效了。

**问题三：为什么 Pull Request 没有触发？**

看这个配置：

```yaml
on:
  pull_request:
    branches:
      - main
```

这里的 `branches` 匹配的是 PR 的目标分支。

如果你的 PR 是：

```text
feature/login → develop
```

它不会触发。

只有 PR 目标是：

```text
feature/login → main
```

才会触发。

**问题四：为什么手动触发按钮不出现？**

如果配置了：

```yaml
on: workflow_dispatch
```

但没有看到按钮，可以检查：

```text
workflow 文件是否已经 push；
是否进入了 Actions 页面；
是否选中了对应 workflow；
workflow 文件是否语法正确；
仓库是否允许运行 Actions。
```

**问题五：为什么我写了多个事件后 YAML 报错？**

错误写法：

```yaml
on:
  push:
  pull_request:
    branches:
      - main
```

这个写法看起来接近正确，但如果你后续给 `push` 添加配置，很容易因为缩进错乱导致问题。

更清晰的写法是：

```yaml
on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main
```

保持每个事件平级，事件内部的过滤条件再缩进一层。

------

### 本章小结

这一章我们重点学习了 GitHub Actions 的触发机制，也就是 `on` 的用法。

现在你应该能理解：

```text
on 决定 workflow 什么时候运行；
push 适合代码推送后自动检查；
pull_request 适合合并前检查；
workflow_dispatch 适合手动触发；
schedule 适合定时任务；
branches 可以限制分支；
paths 可以限制文件路径；
多个事件可以组合在同一个 workflow 中。
```

最重要的是，要形成一个判断习惯：

```text
workflow 没运行时，先检查 on 条件是否匹配；
workflow 运行太频繁时，考虑 branches 或 paths 过滤。
```

到目前为止，我们已经知道：

```text
workflow 放在哪里；
workflow 如何被触发；
workflow 运行在哪个 runner 上；
workflow 里可以执行 steps。
```

下一章会继续深入 workflow 内部：一个工作流中可以有多个 job，一个 job 中可以有多个 step。我们会重点学习 job 和 step 的组织方式、执行顺序、默认并行机制，以及如何使用 `needs` 控制任务之间的依赖关系。

## 第 5 章：Job 和 Step：任务是如何组织执行的

### 从 workflow 进入内部结构

前面几章我们已经知道：

```text
event 负责决定 workflow 什么时候运行；
workflow 负责描述一整套自动化流程；
runner 负责真正执行任务。
```

但一个 workflow 触发之后，里面的任务到底是怎样组织的？

这一章重点看两个概念：

| 概念 | 中文理解 | 关注点                             |
| ---- | -------- | ---------------------------------- |
| job  | 任务     | 一个 workflow 中相对独立的执行单元 |
| step | 步骤     | 一个 job 中按顺序执行的具体动作    |

GitHub Actions 的 workflow 是由一个或多个 job 组成的，每个 job 都通过 `jobs.<job_id>` 定义；一个 job 里面再包含多个 step，用来执行命令或使用 action。([GitHub Docs](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-jobs?utm_source=chatgpt.com))

可以先用一句话理解：

```text
workflow 是一整套流程；
job 是流程中的一组任务；
step 是任务中的一条条具体操作。
```

如果类比成做饭：

```text
workflow：准备一顿晚餐
job：做主菜、做汤、做甜点
step：洗菜、切菜、开火、调味、装盘
```

回到前端项目中，一个 workflow 可能是：

```text
CI 工作流
  job：检查项目
    step：拉取代码
    step：安装依赖
    step：运行 lint
    step：运行测试
    step：构建项目
```

这一章先从最常见的“一个 job，多个 step”开始，再逐步过渡到“多个 job”和“job 之间的依赖关系”。

------

### 一个 job 中可以有多个 step

上一章我们已经写过类似的工作流：

```yaml
name: Basic CI

on: push

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - name: Check out repository code
        uses: actions/checkout@v6

      - name: Install dependencies
        run: npm install

      - name: Run build
        run: npm run build
```

这段代码在做什么：

```text
当代码 push 到仓库时，
触发 Basic CI 工作流；
工作流中有一个 job，叫 check；
check 运行在 ubuntu-latest runner 上；
check 里面有三个 step；
三个 step 从上到下依次执行。
```

这里的 job 是：

```yaml
check:
  runs-on: ubuntu-latest
  steps:
    ...
```

这里的 steps 是：

```yaml
steps:
  - name: Check out repository code
    uses: actions/checkout@v6

  - name: Install dependencies
    run: npm install

  - name: Run build
    run: npm run build
```

每一个以 `-` 开头的块，就是一个 step。

这几个 step 的职责分别是：

| step                        | 作用                       |
| --------------------------- | -------------------------- |
| `Check out repository code` | 把仓库代码检出到 runner 中 |
| `Install dependencies`      | 安装项目依赖               |
| `Run build`                 | 执行项目构建               |

其中 `actions/checkout` 是 GitHub 官方维护的常用 action，用于把仓库代码检出到 runner 的工作目录中，后续步骤才能访问项目文件。当前示例沿用前文的 `actions/checkout@v6` 写法。([GitHub](https://github.com/actions/checkout?utm_source=chatgpt.com))

这段代码的关键逻辑是：

```text
先拿到代码；
再根据代码中的 package.json 安装依赖；
最后基于安装好的依赖执行构建。
```

为什么这样写：

因为 step 的顺序很重要。你不能还没拿到代码就安装依赖，也不能还没安装依赖就构建项目。

错误顺序示例：

```yaml
steps:
  - name: Run build
    run: npm run build

  - name: Install dependencies
    run: npm install
```

这个写法很可能失败。

原因是：

```text
npm run build 依赖项目中的脚本和依赖包；
但此时依赖还没有安装；
runner 是一个新的执行环境，不会自动拥有你本地 node_modules。
```

正确顺序应该是：

```yaml
steps:
  - uses: actions/checkout@v6
  - run: npm install
  - run: npm run build
```

预期现象是：

```text
checkout 成功后，runner 中能看到仓库文件；
npm install 成功后，依赖安装完成；
npm run build 成功后，项目构建通过；
整个 job 显示成功。
```

初学者容易犯的错误是：只记住了命令，却忽略了命令之间的前后依赖。

在本地开发时，你可能已经安装过依赖，所以直接运行 `npm run build` 没问题。但在 GitHub Actions 中，每次执行都应把 runner 理解成一个新的环境，因此依赖安装步骤不能随便省略。

------

### step 默认按顺序执行

在同一个 job 里，steps 通常按照 YAML 中写出来的顺序，从上到下执行。

例如：

```yaml
name: Step Order Demo

on: push

jobs:
  order-demo:
    runs-on: ubuntu-latest
    steps:
      - name: Step 1
        run: echo "First step"

      - name: Step 2
        run: echo "Second step"

      - name: Step 3
        run: echo "Third step"
```

这段代码在做什么：

```text
触发 workflow 后，
order-demo 这个 job 会启动；
然后依次执行 Step 1、Step 2、Step 3。
```

预期日志顺序是：

```text
First step
Second step
Third step
```

关键逻辑是：

```text
同一个 job 里的 steps 是一个有顺序的步骤列表；
前面的 step 执行完成后，才会继续执行后面的 step。
```

为什么这样写：

因为很多自动化流程天然有前后顺序。

比如前端 CI：

```text
拉取代码
→ 安装 Node.js
→ 安装依赖
→ 运行 lint
→ 运行测试
→ 构建项目
```

如果顺序打乱，就可能失败。

再看一个更接近真实前端项目的例子：

```yaml
name: Frontend Check

on: push

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - name: Check out repository code
        uses: actions/checkout@v6

      - name: Show files
        run: ls -la

      - name: Install dependencies
        run: npm install

      - name: Run lint
        run: npm run lint

      - name: Run tests
        run: npm test

      - name: Run build
        run: npm run build
```

这段代码在做什么：

```text
先检出仓库代码；
再查看当前目录文件；
然后安装依赖；
之后运行 lint；
再运行测试；
最后构建项目。
```

关键逻辑是：

```text
越基础的准备工作越靠前；
越依赖前面结果的操作越靠后。
```

为什么这样写：

`npm run lint`、`npm test`、`npm run build` 通常都依赖项目依赖已经安装完成，所以必须放在 `npm install` 后面。

预期现象是：

```text
如果所有命令都成功，job 成功；
如果某一步失败，通常后面的步骤不会继续执行；
你可以在失败的 step 日志中看到具体错误。
```

关于失败行为，初学阶段可以先记一个简单规则：

> 一个关键 step 失败时，通常说明这个 job 没有完成预期任务，应该先看失败 step 的日志。

后面讲问题排查时，我们会再学习 `if`、`continue-on-error`、`always()` 这些更细的控制方式。现在不要过早引入太多条件语法。

------

### `name`、`run` 和 `uses`：step 中最常见的三个字段

一个 step 最常见的字段有三个：

| 字段   | 作用                   |
| ------ | ---------------------- |
| `name` | 给 step 起一个显示名称 |
| `run`  | 直接执行命令           |
| `uses` | 使用一个现成 action    |

例如：

```yaml
steps:
  - name: Install dependencies
    run: npm install
```

这里：

```text
name 用于在 GitHub Actions 页面显示；
run 用于真正执行命令。
```

再看：

```yaml
steps:
  - name: Check out repository code
    uses: actions/checkout@v6
```

这里：

```text
name 仍然是显示名称；
uses 表示使用 actions/checkout 这个 action。
```

`name` 不是必须的，但强烈建议写。

不写 `name` 也可以：

```yaml
steps:
  - run: npm install
  - run: npm run build
```

GitHub Actions 仍然能运行。

但在日志页面中，带 `name` 的写法更清晰：

```yaml
steps:
  - name: Install dependencies
    run: npm install

  - name: Build project
    run: npm run build
```

为什么这样写：

当 workflow 失败时，你需要快速定位到底是哪一步失败。清晰的 step 名称可以降低排查成本。

比如下面这个日志更容易理解：

```text
Install dependencies failed
```

比下面这个更友好：

```text
Run npm install failed
```

尤其当命令比较长时，`name` 的价值会更明显。

还可以使用多行 `run`：

```yaml
steps:
  - name: Print project info
    run: |
      echo "Current directory:"
      pwd

      echo "Files:"
      ls -la

      echo "Node version:"
      node -v
```

这段代码在做什么：

```text
在一个 step 中连续执行多条 shell 命令；
输出当前目录；
列出文件；
输出 Node.js 版本。
```

关键逻辑是：

```text
run: | 表示后面是一段多行命令；
这些命令会在同一个 step 中顺序执行。
```

为什么这样写：

有些检查动作很短，没有必要拆成多个 step。比如打印环境信息、查看目录、输出版本号，可以放在一个 step 中。

但不要把所有命令都堆到一个巨大 step 里。

不推荐：

```yaml
steps:
  - name: Do everything
    run: |
      npm install
      npm run lint
      npm test
      npm run build
```

更推荐：

```yaml
steps:
  - name: Install dependencies
    run: npm install

  - name: Run lint
    run: npm run lint

  - name: Run tests
    run: npm test

  - name: Build project
    run: npm run build
```

原因是：

```text
拆开后，哪一步失败更清楚；
日志更容易查看；
后续也更容易对某一步单独加条件、缓存或上传产物。
```

------

### 一个 workflow 可以有多个 job

前面的示例都只有一个 job：

```yaml
jobs:
  check:
    ...
```

但一个 workflow 可以包含多个 job。GitHub 官方文档中也说明，可以在一个 workflow 中运行多个 jobs，并通过不同的 `job_id` 标识它们。([GitHub Docs](https://docs.github.com/zh/actions/how-tos/write-workflows/choose-what-workflows-do/use-jobs?utm_source=chatgpt.com))

例如：

```yaml
name: Multiple Jobs Demo

on: push

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - name: Run lint
        run: echo "Running lint..."

  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - name: Run tests
        run: echo "Running tests..."

  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - name: Run build
        run: echo "Running build..."
```

这段代码在做什么：

```text
这个 workflow 中定义了三个 job：
lint：负责代码检查；
test：负责运行测试；
build：负责构建项目。
```

关键逻辑是：

```text
jobs 下面可以有多个同级任务；
每个 job 都需要自己的 runs-on；
每个 job 都有自己的 steps。
```

为什么这样写：

当项目流程变复杂后，把所有事情都塞进一个 job 会变得不清晰。

例如这个写法虽然能跑：

```yaml
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - run: npm install
      - run: npm run lint
      - run: npm test
      - run: npm run build
```

但从职责上看，lint、test、build 是三类不同任务。拆成多个 job 后，GitHub Actions 页面会更直观：

```text
lint 通过了；
test 失败了；
build 还没开始或已经跳过。
```

预期现象是：

```text
Actions 页面中会看到 lint、test、build 三个 job；
每个 job 都有独立日志；
每个 job 都有自己的成功或失败状态。
```

初学者容易犯的错误是：以为多个 job 会共享同一个执行环境。

实际上，每个 job 都会运行在自己的 runner 环境中。也就是说：

```text
lint job 里安装的依赖，不会自动出现在 test job；
test job 里生成的文件，不会自动出现在 build job。
```

所以你会看到上面的三个 job 都写了：

```yaml
- uses: actions/checkout@v6
```

原因是：每个 job 都需要自己拿到仓库代码。

------

### 多个 job 默认可以并行执行

当一个 workflow 中有多个 job，并且没有声明依赖关系时，这些 job 默认可以并行运行。GitHub 的官方资料也说明，可以通过 `needs` 来定义 job 之间的依赖关系；没有依赖时，多个 job 不必天然等待彼此完成。([GitHub Docs](https://docs.github.com/zh/actions/how-tos/write-workflows/choose-what-workflows-do/use-jobs?utm_source=chatgpt.com))

例如：

```yaml
name: Parallel Jobs Demo

on: push

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Linting..."

  test:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Testing..."

  build:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Building..."
```

这段代码在做什么：

```text
workflow 被触发后，
lint、test、build 三个 job 都可以开始运行；
它们之间没有先后依赖。
```

关键逻辑是：

```text
多个 job 如果没有 needs，通常不保证按顺序执行；
它们是相互独立的任务。
```

为什么这样设计：

并行执行可以节省时间。

假设三个任务耗时如下：

| job   | 耗时   |
| ----- | ------ |
| lint  | 1 分钟 |
| test  | 3 分钟 |
| build | 2 分钟 |

如果串行执行：

```text
lint → test → build
总耗时约 6 分钟
```

如果并行执行：

```text
lint、test、build 同时运行
总耗时约 3 分钟左右
```

这对大型项目非常有价值。

但不是所有任务都适合并行。

例如部署流程通常不能这样：

```text
deploy 在 build 之前运行
```

因为部署需要构建产物。

这时就需要用 `needs` 控制 job 依赖关系。

------

### 使用 `needs` 控制 job 的执行顺序

`needs` 用来声明一个 job 依赖另一个 job。GitHub 官方文档说明，`jobs.<job_id>.needs` 可以指定当前 job 在运行前必须成功完成的 job；如果依赖 job 失败或被跳过，依赖它的 job 通常也会被跳过，除非额外使用条件表达式。([GitHub Docs](https://docs.github.com/zh/actions/how-tos/write-workflows/choose-what-workflows-do/use-jobs?utm_source=chatgpt.com))

先看一个最简单的例子：

```yaml
name: Job Dependency Demo

on: push

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - name: Run tests
        run: echo "Running tests..."

  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - name: Build project
        run: echo "Building project..."
```

这段代码在做什么：

```text
先运行 test job；
只有 test job 成功后，build job 才会运行。
```

关键逻辑是：

```yaml
build:
  needs: test
```

它表示：

```text
build 依赖 test。
```

为什么这样写：

在真实项目中，我们通常希望：

```text
测试通过后再构建；
构建成功后再部署；
部署前确保前面的质量检查已经通过。
```

如果 test 失败，build 就没有继续运行的必要。

预期现象是：

```text
Actions 页面中先看到 test 运行；
test 成功后 build 开始运行；
如果 test 失败，build 会被跳过。
```

再看一个更完整的流程：

```yaml
name: CI Pipeline

on:
  push:
    branches:
      - main

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - name: Install dependencies
        run: npm install
      - name: Run lint
        run: npm run lint

  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - name: Install dependencies
        run: npm install
      - name: Run tests
        run: npm test

  build:
    needs:
      - lint
      - test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - name: Install dependencies
        run: npm install
      - name: Build project
        run: npm run build
```

这段代码在做什么：

```text
lint 和 test 可以并行运行；
build 会等待 lint 和 test 都成功后再运行；
如果 lint 或 test 任意一个失败，build 通常不会运行。
```

关键逻辑是：

```yaml
build:
  needs:
    - lint
    - test
```

它表示：

```text
build 同时依赖 lint 和 test。
```

为什么这样写：

`build` 代表更靠后的流程。我们希望代码格式检查和测试都通过后，再进行构建。

预期现象是：

```text
lint 和 test 同时开始；
lint 结束后等待 test；
test 也成功后，build 才开始；
最终三个 job 都成功，workflow 才整体成功。
```

初学者容易犯的错误是：以为 YAML 中的书写顺序决定 job 执行顺序。

例如：

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Build"

  test:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Test"
```

你可能以为 `build` 一定先执行，`test` 一定后执行。

但多个 job 的先后关系不应该靠书写顺序判断，而应该靠 `needs` 明确声明。

如果你需要 `build` 等 `test`，就要写：

```yaml
build:
  needs: test
```

------

### 单 job 还是多 job：初学者如何选择

刚开始学习时，很容易纠结：

```text
我到底应该把 lint、test、build 写在一个 job 里，
还是拆成多个 job？
```

可以先用一个简单原则：

> 流程简单时用一个 job；任务边界明显、耗时较长、需要并行或依赖关系时，再拆成多个 job。

例如，入门阶段可以这样写：

```yaml
name: Simple CI

on: push

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - run: npm install
      - run: npm run lint
      - run: npm test
      - run: npm run build
```

这适合：

```text
个人项目；
小型前端项目；
刚开始接入 GitHub Actions；
希望先把流程跑通。
```

当项目变大后，可以再拆成：

```yaml
name: Split CI

on: push

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - run: npm install
      - run: npm run lint

  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - run: npm install
      - run: npm test

  build:
    needs:
      - lint
      - test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - run: npm install
      - run: npm run build
```

这适合：

```text
团队项目；
任务耗时较长；
希望 lint 和 test 并行；
希望 build 等检查通过后再运行；
希望在 Actions 页面清楚看到每类任务的状态。
```

但拆成多个 job 也有代价：

```text
每个 job 都要准备自己的 runner；
每个 job 通常都要 checkout；
每个 job 可能都要安装依赖；
不同 job 之间不能直接共享本地文件。
```

所以不要为了“看起来高级”而过早拆分。

更合理的演进路线是：

```text
先写一个 job 跑通；
再根据耗时和职责拆成多个 job；
最后用 needs 管理依赖关系。
```

------

### job ID 和 job name 的区别

在 job 中，经常会看到两个“名字”：

```yaml
jobs:
  build:
    name: Build frontend project
    runs-on: ubuntu-latest
    steps:
      - run: echo "Building..."
```

这里有两个容易混淆的地方：

| 写法                           | 含义                               |
| ------------------------------ | ---------------------------------- |
| `build`                        | job ID，配置中引用这个 job 时使用  |
| `name: Build frontend project` | 显示在 GitHub Actions 页面上的名称 |

GitHub 文档中也说明，`jobs.<job_id>` 用于给 job 设置唯一标识符，而 `jobs.<job_id>.name` 可以设置显示在 GitHub UI 中的作业名称。([GitHub Docs](https://docs.github.com/zh/actions/how-tos/write-workflows/choose-what-workflows-do/use-jobs?utm_source=chatgpt.com))

例如：

```yaml
jobs:
  test:
    name: Run unit tests
    runs-on: ubuntu-latest
    steps:
      - run: echo "Testing..."

  build:
    name: Build production assets
    needs: test
    runs-on: ubuntu-latest
    steps:
      - run: echo "Building..."
```

这段代码在做什么：

```text
test 是第一个 job 的 ID；
它在页面上显示为 Run unit tests；
build 是第二个 job 的 ID；
它依赖 test；
它在页面上显示为 Build production assets。
```

关键逻辑是：

```yaml
needs: test
```

这里要写的是 job ID，而不是显示名称。

错误写法：

```yaml
needs: Run unit tests
```

正确写法：

```yaml
needs: test
```

为什么这样写：

因为 GitHub Actions 内部识别 job 依赖时，使用的是 job ID。

建议初学者给 job ID 起简短、稳定、语义清楚的名字，例如：

```text
lint
test
build
deploy
```

给 `name` 起更适合阅读的名字，例如：

```text
Run ESLint
Run unit tests
Build frontend app
Deploy to GitHub Pages
```

------

### 一个更完整的前端 CI 示例

现在我们把这一章的内容组合成一个更完整的前端 CI workflow。

```yaml
name: Frontend CI

on:
  pull_request:
    branches:
      - main
  workflow_dispatch:

jobs:
  lint:
    name: Run ESLint
    runs-on: ubuntu-latest
    steps:
      - name: Check out repository code
        uses: actions/checkout@v6

      - name: Install dependencies
        run: npm install

      - name: Run lint
        run: npm run lint

  test:
    name: Run tests
    runs-on: ubuntu-latest
    steps:
      - name: Check out repository code
        uses: actions/checkout@v6

      - name: Install dependencies
        run: npm install

      - name: Run tests
        run: npm test

  build:
    name: Build project
    needs:
      - lint
      - test
    runs-on: ubuntu-latest
    steps:
      - name: Check out repository code
        uses: actions/checkout@v6

      - name: Install dependencies
        run: npm install

      - name: Build project
        run: npm run build
```

这段代码在做什么：

```text
当有人向 main 分支提交 Pull Request 时，运行这个 CI；
也可以在 Actions 页面手动触发；
lint job 负责运行代码检查；
test job 负责运行测试；
build job 等 lint 和 test 都成功后再运行构建。
```

关键逻辑是：

```text
pull_request 负责合并前触发；
workflow_dispatch 提供手动运行入口；
lint 和 test 没有互相依赖，可以并行；
build 使用 needs 等待 lint 和 test；
每个 job 都有自己的 runner 和 steps。
```

为什么这样写：

这个结构符合很多前端项目的基本质量检查流程：

```text
先确认代码风格没问题；
再确认测试没问题；
最后确认项目能构建成功。
```

运行结果或预期现象：

```text
创建 Pull Request 后，
GitHub Actions 页面会显示三个 job；
Run ESLint 和 Run tests 可以同时运行；
两个都成功后，Build project 开始运行；
如果 lint 或 test 失败，build 不会继续执行；
PR 页面会显示检查是否通过。
```

初学者容易犯的错误：

```text
以为 build 会自动等 test，其实需要 needs；
以为一个 job 中安装的依赖另一个 job 可以复用，其实不行；
忘记每个 job 都 checkout，导致找不到项目文件；
把 needs 写成显示名称，而不是 job ID；
把 steps 缩进到 jobs 同级，导致 YAML 结构错误。
```

------

### 常见错误示例与修正

**错误一：把 `steps` 写到错误层级**

错误示例：

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
  steps:
    - run: echo "Build"
```

问题在于：

```text
steps 应该属于 build job；
但这里 steps 和 build 变成了同级。
```

正确写法：

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Build"
```

**错误二：多个 job 没有各自写 `runs-on`**

错误示例：

```yaml
jobs:
  lint:
    steps:
      - run: echo "Lint"

  test:
    steps:
      - run: echo "Test"
```

问题在于：

```text
每个 job 都需要指定运行环境；
否则 GitHub Actions 不知道该把任务分配到哪种 runner。
```

正确写法：

```yaml
jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Lint"

  test:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Test"
```

**错误三：把 step 的 `run` 和 `uses` 同时乱用**

不推荐这样写：

```yaml
steps:
  - name: Bad step
    uses: actions/checkout@v6
    run: npm install
```

一个 step 通常要么使用 `uses` 调用 action，要么使用 `run` 执行命令。更清晰的写法是拆成两个 step：

```yaml
steps:
  - name: Check out repository code
    uses: actions/checkout@v6

  - name: Install dependencies
    run: npm install
```

这样日志更清楚，也更符合 step 的职责划分。

**错误四：误以为 job 之间自动共享文件**

错误示例思路：

```yaml
jobs:
  install:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - run: npm install

  build:
    needs: install
    runs-on: ubuntu-latest
    steps:
      - run: npm run build
```

问题在于：

```text
install job 中安装的 node_modules 不会自动出现在 build job；
build job 是新的 runner 环境；
它甚至没有 checkout 项目代码。
```

更适合初学者的修正方式是：

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - run: npm install
      - run: npm run build
```

如果确实需要跨 job 传递文件，后面可以学习 artifact 或 cache。但这已经属于稍后章节的内容，不建议初学阶段一开始就处理。

------

### 本章小结

这一章我们把 workflow 内部的任务组织方式讲清楚了。

现在你应该能理解：

```text
workflow 可以包含一个或多个 job；
job 是相对独立的任务单元；
每个 job 都需要 runs-on 指定 runner；
一个 job 里可以有多个 step；
同一个 job 中的 step 通常按顺序执行；
step 可以用 run 执行命令，也可以用 uses 调用 action；
多个 job 默认可以并行；
如果需要控制 job 顺序，要使用 needs；
needs 引用的是 job ID，不是显示名称；
不同 job 通常不共享本地文件和依赖环境。
```

这一章最重要的判断是：

```text
有先后依赖的操作，放在同一个 job 的 steps 中按顺序执行；
相对独立、可以并行或需要单独展示结果的任务，可以拆成多个 job；
有明确前后关系的 job，用 needs 连接起来。
```

到这里，我们已经能写出结构比较清晰的 CI workflow 了。

下一章会继续解释一个容易被初学者低估的概念：runner。我们会重点看 `runs-on: ubuntu-latest` 到底代表什么，GitHub-hosted runner 和 self-hosted runner 有什么区别，以及为什么“本地能跑，CI 里却失败”经常和执行环境有关。

## 第 6 章：Runner：GitHub Actions 的执行环境

### 先回答一个关键问题：命令在哪里执行

前面几章我们反复写过这一行：

```yaml
runs-on: ubuntu-latest
```

它看起来只是一行普通配置，但它背后其实回答了一个非常重要的问题：

```text
这个 job 到底在哪里运行？
```

当你在 workflow 中写：

```yaml
steps:
  - name: Run build
    run: npm run build
```

这条命令不是在你的电脑上执行，也不是在 GitHub 网页里执行，而是在 runner 上执行。

runner 可以理解为：

> GitHub Actions 用来执行 job 的机器或执行环境。

GitHub 官方文档也明确说明，runner 是执行 GitHub Actions workflow 中 job 的机器；如果使用 GitHub-hosted runner，GitHub 会提供托管虚拟机来运行工作流。([GitHub Docs](https://docs.github.com/actions/using-github-hosted-runners/about-github-hosted-runners/about-github-hosted-runners?utm_source=chatgpt.com))

所以，一个 job 的执行过程可以这样理解：

```text
workflow 被触发
→ GitHub 创建 job
→ 根据 runs-on 找到合适的 runner
→ runner 准备执行环境
→ runner 按顺序执行 steps
→ 执行结果和日志回传到 GitHub
```

这也是为什么 `runs-on` 是每个 job 中非常核心的配置。

如果没有它，GitHub Actions 就不知道这个任务应该交给哪种环境来执行。

------

### `runs-on` 的作用

`runs-on` 用来指定 job 运行在哪种 runner 上。

最常见的写法是：

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Hello runner"
```

这段代码在做什么：

```text
定义一个名为 build 的 job；
告诉 GitHub Actions 这个 job 要运行在 ubuntu-latest runner 上；
然后在这个 runner 中执行 echo 命令。
```

关键逻辑是：

```yaml
runs-on: ubuntu-latest
```

它表示：

```text
请给这个 job 分配一个 Ubuntu 类型的 GitHub-hosted runner。
```

GitHub 官方文档说明，使用 GitHub-hosted runner 时，可以通过 `runs-on` 指定处理 job 的 runner 类型，例如 `ubuntu-latest`、`windows-latest` 或 `macos-latest`。([GitHub Docs](https://docs.github.com/actions/using-github-hosted-runners/using-github-hosted-runners?utm_source=chatgpt.com))

常见写法有：

| 写法             | 含义                            | 常见用途                               |
| ---------------- | ------------------------------- | -------------------------------------- |
| `ubuntu-latest`  | 使用 GitHub 托管的 Ubuntu 环境  | 前端、后端、大多数 CI                  |
| `windows-latest` | 使用 GitHub 托管的 Windows 环境 | Windows 软件、PowerShell、特定平台测试 |
| `macos-latest`   | 使用 GitHub 托管的 macOS 环境   | iOS、macOS 应用、Safari 相关测试       |
| `self-hosted`    | 使用自己维护的 runner           | 内网环境、特殊硬件、私有部署           |

对于大多数前端项目，初学阶段建议优先使用：

```yaml
runs-on: ubuntu-latest
```

原因很简单：

```text
Ubuntu 环境常见；
CI 生态支持好；
执行速度通常较快；
大多数 Node.js、前端构建工具都能顺利运行；
官方和社区示例也大量使用它。
```

不过要注意，`ubuntu-latest` 不是你的本地电脑，也不是一个永久不变的服务器。它是 GitHub 提供的执行环境，里面预装了一些常用工具，但你的项目依赖仍然需要在 workflow 中明确安装。

------

### GitHub-hosted runner：GitHub 提供的执行环境

GitHub-hosted runner，就是 GitHub 帮你维护好的 runner。

你不需要自己买服务器、安装系统、配置 runner 程序。只要在 workflow 中写：

```yaml
runs-on: ubuntu-latest
```

GitHub 就会在合适的环境中帮你运行这个 job。

GitHub-hosted runner 的基本特点是：

```text
由 GitHub 维护；
系统和常用工具已经预装；
每个 job 根据 runs-on 分配执行环境；
运行结束后，环境通常不会像你的本地电脑一样长期保留。
```

GitHub 文档说明，GitHub-hosted runner 的虚拟机包含可供 GitHub Actions 使用的工具、软件包和设置；如果需要额外软件，也可以在 workflow 中安装。([GitHub Docs](https://docs.github.com/actions/using-github-hosted-runners/about-github-hosted-runners/about-github-hosted-runners?utm_source=chatgpt.com))

例如：

```yaml
name: Runner Info

on: push

jobs:
  show-runner-info:
    runs-on: ubuntu-latest
    steps:
      - name: Print runner information
        run: |
          echo "Runner OS: $RUNNER_OS"
          echo "Workspace: $GITHUB_WORKSPACE"
          echo "Repository: $GITHUB_REPOSITORY"
          pwd
          ls -la
```

这段代码在做什么：

```text
当 push 触发 workflow 时；
GitHub Actions 分配一个 Ubuntu runner；
这个 runner 执行多行 shell 命令；
日志中输出 runner 系统、工作目录、仓库信息和当前目录文件。
```

关键逻辑是：

```bash
echo "Runner OS: $RUNNER_OS"
echo "Workspace: $GITHUB_WORKSPACE"
```

这里读取的是 GitHub Actions 提供的默认环境变量。GitHub 文档说明，GitHub 会为每次 workflow run 设置默认变量，例如仓库、工作目录、触发信息等。([GitHub Docs](https://docs.github.com/actions/reference/workflows-and-actions/variables?utm_source=chatgpt.com))

为什么这样写：

初学者刚开始会觉得 runner 很抽象。通过打印这些信息，可以看到：

```text
当前 job 运行在哪个系统；
当前工作目录在哪里；
当前仓库是什么；
runner 里一开始有哪些文件。
```

预期现象类似：

```text
Runner OS: Linux
Workspace: /home/runner/work/demo-repo/demo-repo
Repository: username/demo-repo
/home/runner/work/demo-repo/demo-repo
...
```

具体路径会根据仓库名、系统和 runner 类型变化，不需要死记。

初学者容易犯的错误是：以为 runner 一启动就自动拥有完整项目代码。

在真实项目中，如果你要访问仓库文件，通常仍然需要先使用 checkout action，例如：

```yaml
steps:
  - name: Check out repository code
    uses: actions/checkout@v5

  - name: List files
    run: ls -la
```

这段代码的意思是：

```text
先把仓库代码检出到 runner；
再列出当前目录文件。
```

如果没有检出代码，后续命令可能找不到 `package.json`、`src`、配置文件等项目内容。

------

### runner 通常是“干净环境”

学习 GitHub Actions 时，必须建立一个很重要的习惯：

> 不要假设 runner 里已经有你本地电脑上的东西。

在你的本地电脑上，可能已经有：

```text
node_modules；
全局安装的 npm 包；
本地环境变量；
本地缓存；
未提交的文件；
某些系统工具；
某些配置文件。
```

但 GitHub-hosted runner 是远程执行环境。对于标准 GitHub-hosted runner，官方文档说明，除部分特殊 runner 类型外，每个 job 会运行在 GitHub 托管的新虚拟机中。([GitHub Docs](https://docs.github.com/actions/using-jobs/choosing-the-runner-for-a-job?utm_source=chatgpt.com))

这意味着你应该把每次 workflow 运行都理解成：

```text
GitHub 准备了一台新机器；
你需要明确告诉它要做什么；
需要代码，就 checkout；
需要 Node.js，就 setup；
需要依赖，就 install；
需要构建，就执行 build 命令。
```

例如，下面这个 workflow 看起来很短，但可能会失败：

```yaml
name: Bad Build

on: push

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Build project
        run: npm run build
```

这段代码的问题是：

```text
没有检出仓库代码；
没有安装依赖；
runner 中可能找不到 package.json；
即使找到项目文件，也可能没有 node_modules。
```

更合理的写法是：

```yaml
name: Good Build

on: push

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Check out repository code
        uses: actions/checkout@v5

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 20

      - name: Install dependencies
        run: npm install

      - name: Build project
        run: npm run build
```

这段代码在做什么：

```text
先检出仓库代码；
再安装指定版本的 Node.js；
然后安装项目依赖；
最后运行构建命令。
```

关键逻辑是：

```text
runner 是新的执行环境；
workflow 必须显式准备代码、运行时和依赖；
不能依赖本地电脑已有状态。
```

为什么这样写：

因为 CI 的价值之一，就是在干净环境中验证项目是否真的可以从零安装、测试和构建。

如果你的项目只在你本地电脑能跑，而在干净 runner 中跑不通，说明项目可能隐藏了环境依赖问题。

预期现象是：

```text
checkout 成功后，runner 中有项目代码；
setup-node 成功后，runner 中有指定 Node.js 版本；
npm install 成功后，依赖安装完成；
npm run build 成功后，项目可以正常构建。
```

初学者容易犯的错误是：本地能运行 `npm run build`，就以为 CI 一定也能运行。

实际上，本地成功只能说明：

```text
你的本地环境可以运行。
```

CI 成功才更能说明：

```text
项目在一个可复现的干净环境中也可以运行。
```

------

### Ubuntu、Windows、macOS 应该怎么选

`runs-on` 可以选择不同操作系统。

例如：

```yaml
runs-on: ubuntu-latest
runs-on: windows-latest
runs-on: macos-latest
```

它们的区别不只是名字不同，而是底层系统、默认 shell、文件路径格式、预装工具和平台能力都可能不同。GitHub-hosted runner 的参考文档提供了不同 runner 类型、规格和镜像信息。([GitHub Docs](https://docs.github.com/actions/reference/runners/github-hosted-runners?utm_source=chatgpt.com))

对初学者来说，可以先按这个思路选择：

| 项目类型                | 推荐 runner      | 原因                      |
| ----------------------- | ---------------- | ------------------------- |
| 普通前端项目            | `ubuntu-latest`  | 最常见，生态支持好        |
| Node.js 后端项目        | `ubuntu-latest`  | 大多数服务端 CI 足够使用  |
| 需要 Windows 环境的软件 | `windows-latest` | 需要验证 Windows 平台行为 |
| iOS / macOS 应用        | `macos-latest`   | 构建环境依赖 macOS        |
| 跨平台库                | 多个 runner      | 验证不同系统是否都能运行  |

例如，一个普通前端项目一般这样写就可以：

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm install
      - run: npm run build
```

这段代码在做什么：

```text
在 Ubuntu runner 上检出代码；
安装 Node.js 20；
安装依赖；
构建前端项目。
```

为什么这样写：

大多数前端项目最终构建出来的是静态资源，例如：

```text
HTML；
CSS；
JavaScript；
图片；
字体；
其他静态文件。
```

这些构建过程通常不依赖 Windows 或 macOS，所以 Ubuntu 足够使用。

但如果你要验证跨平台差异，可以写多个 job：

```yaml
name: Cross Platform Check

on: push

jobs:
  check-ubuntu:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Running on Ubuntu"

  check-windows:
    runs-on: windows-latest
    steps:
      - run: echo "Running on Windows"

  check-macos:
    runs-on: macos-latest
    steps:
      - run: echo "Running on macOS"
```

这段代码在做什么：

```text
同一个 workflow 中定义三个 job；
分别运行在 Ubuntu、Windows 和 macOS runner 上；
用于观察不同 runner 的执行效果。
```

关键逻辑是：

```text
每个 job 可以选择不同的 runs-on；
不同 job 运行在不同执行环境中；
这适合验证跨平台兼容性。
```

初学者容易犯的错误是：写了只能在 Linux shell 中运行的命令，却放到 Windows runner 上。

例如：

```yaml
runs-on: windows-latest
steps:
  - run: ls -la
```

有时会因为 shell 和命令差异导致问题。

如果你刚入门，不需要一开始处理跨平台细节。先统一使用 `ubuntu-latest`，把主要流程跑通，再根据项目需要扩展到其他系统。

------

### Node.js 版本为什么要显式指定

前端项目经常遇到一个问题：

```text
本地能构建，GitHub Actions 里构建失败。
```

其中一个常见原因是 Node.js 版本不一致。

例如：

```text
你本地使用 Node.js 20；
runner 默认环境中可用的 Node.js 版本和你本地不同；
项目依赖或构建工具对 Node.js 版本有要求；
于是 CI 中安装依赖或构建失败。
```

更稳妥的做法是使用 `actions/setup-node` 明确指定 Node.js 版本：

```yaml
name: Node Version Demo

on: push

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Check out repository code
        uses: actions/checkout@v5

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 20

      - name: Print Node.js version
        run: node -v

      - name: Install dependencies
        run: npm install

      - name: Build project
        run: npm run build
```

这段代码在做什么：

```text
检出仓库代码；
设置 Node.js 20；
打印当前 Node.js 版本；
安装依赖；
构建项目。
```

关键逻辑是：

```yaml
uses: actions/setup-node@v4
with:
  node-version: 20
```

它表示：

```text
在 runner 中准备 Node.js 20 环境。
```

为什么这样写：

因为 CI 应该尽量可复现。你不能只依赖 runner 默认安装了什么版本，而应该把项目需要的关键运行时写清楚。

预期现象是：

```text
日志中 node -v 输出 v20.x.x；
npm install 使用这个 Node.js 版本安装依赖；
npm run build 使用同一个 Node.js 环境构建项目。
```

初学者容易犯的错误是：

```text
本地升级了 Node.js，但 workflow 没更新；
package.json 中要求较新 Node.js，但 CI 里使用旧版本；
本地用 pnpm，CI 里却默认写 npm install；
没有提交 lockfile，导致依赖解析结果不稳定。
```

这里先重点记住一个原则：

> 项目依赖什么运行时，就在 workflow 中明确准备什么运行时。

后面讲前端项目 CI 时，我们会再细讲 npm、pnpm、yarn 的差异。

------

### GitHub-hosted runner 和 self-hosted runner 的区别

目前我们一直使用的是 GitHub-hosted runner，也就是 GitHub 托管的 runner。

但 GitHub Actions 还支持 self-hosted runner。

self-hosted runner 可以理解为：

> 由你自己准备和维护的机器，用来执行 GitHub Actions job。

GitHub 文档说明，你可以托管自己的 runner，并自定义用于运行 GitHub Actions job 的环境；self-hosted runner 可以添加到仓库、组织或企业中。([GitHub Docs](https://docs.github.com/actions/concepts/runners/self-hosted-runners?utm_source=chatgpt.com))

两者区别可以这样理解：

| 对比项     | GitHub-hosted runner                      | self-hosted runner           |
| ---------- | ----------------------------------------- | ---------------------------- |
| 谁维护机器 | GitHub                                    | 你或你的团队                 |
| 上手难度   | 低                                        | 较高                         |
| 环境控制   | 相对标准化                                | 高度可控                     |
| 适合初学者 | 非常适合                                  | 不建议一开始使用             |
| 适合场景   | 常规 CI/CD                                | 内网访问、特殊工具、特殊硬件 |
| 安全责任   | GitHub 负责基础环境，你负责 workflow 安全 | 你还要负责机器安全和隔离     |

使用 GitHub-hosted runner：

```yaml
runs-on: ubuntu-latest
```

使用 self-hosted runner 的基本写法可能是：

```yaml
runs-on: self-hosted
```

也可以通过 label 选择更具体的 self-hosted runner。GitHub 文档说明，使用 self-hosted runner 时，可以用标签或 runner group 指定 job 要路由到哪些 runner。([GitHub Docs](https://docs.github.com/actions/hosting-your-own-runners/using-self-hosted-runners-in-a-workflow?utm_source=chatgpt.com))

例如：

```yaml
jobs:
  deploy:
    runs-on: [self-hosted, linux, production]
    steps:
      - run: echo "Deploying on self-hosted runner"
```

这段代码在做什么：

```text
这个 job 不使用 GitHub 托管的 Ubuntu runner；
而是寻找带有 self-hosted、linux、production 标签的自托管 runner；
找到匹配 runner 后，在那台机器上执行步骤。
```

为什么要用 self-hosted runner？

常见原因有：

```text
需要访问公司内网资源；
需要连接私有数据库或内部服务器；
需要使用 GitHub-hosted runner 没有的软件；
需要特殊硬件，例如 GPU；
需要更强的环境控制；
需要把部署动作放在自己的机器上执行。
```

但初学阶段不建议一开始使用 self-hosted runner。

原因是它会额外引入很多问题：

```text
机器要长期在线；
runner 程序要维护；
权限和安全隔离要处理；
依赖环境可能被历史任务污染；
多个项目共用 runner 时要注意互相影响。
```

对于当前学习路线来说，可以先这样判断：

```text
普通学习、普通前端 CI：用 GitHub-hosted runner；
有内网、特殊环境、企业部署需求：再考虑 self-hosted runner。
```

------

### 为什么“本地能跑，CI 里失败”

这是 GitHub Actions 初学者最常见的问题之一。

你可能会遇到：

```text
本地 npm run build 成功；
GitHub Actions 里 npm run build 失败。
```

这并不奇怪，因为本地环境和 runner 环境可能有很多差异。

常见原因包括：

| 原因               | 说明                                        |
| ------------------ | ------------------------------------------- |
| Node.js 版本不同   | 本地和 CI 使用不同 Node.js 版本             |
| 依赖没有正确安装   | CI 中没有 `node_modules`，需要重新安装      |
| 未提交必要文件     | 本地有文件，GitHub 仓库里没有               |
| 文件名大小写问题   | macOS/Windows 本地不敏感，Linux runner 敏感 |
| 缺少环境变量       | 本地 `.env` 有配置，CI 中没有               |
| 依赖平台差异       | 某些包在不同系统上表现不同                  |
| 命令假设了本地工具 | 本地全局安装过工具，runner 中没有           |

举一个常见错误。

本地代码中这样导入：

```js
import Header from './components/header';
```

但真实文件名是：

```text
components/Header.jsx
```

在某些本地环境中可能没有暴露问题，但在 Linux runner 中，文件路径大小写更容易导致构建失败。

更稳妥的写法是保持大小写一致：

```js
import Header from './components/Header';
```

这类问题为什么在 CI 中更容易暴露？

因为 CI 环境更接近一个从零开始的标准环境，不会带着你的本地历史状态。

再看环境变量问题。

本地可能有 `.env`：

```text
VITE_API_BASE_URL=https://api.example.com
```

但 `.env` 通常不会提交到 GitHub。到了 GitHub Actions 里，如果 workflow 没有配置对应变量，构建就可能失败。

错误现象可能是：

```text
Missing environment variable: VITE_API_BASE_URL
```

这时不要直接把敏感信息写进代码仓库，而应该在后续学习 Secrets 和变量时，用 GitHub 提供的安全方式管理。

这一章先记住：

> CI 失败不是坏事，它是在提醒你：项目依赖了某些没有被明确声明的环境条件。

------

### 在 workflow 中检查 runner 环境

当你怀疑 runner 环境和本地不同，可以在 workflow 中加入一些诊断 step。

例如：

```yaml
name: Debug Runner Environment

on: workflow_dispatch

jobs:
  debug:
    runs-on: ubuntu-latest
    steps:
      - name: Print system info
        run: |
          echo "Runner OS: $RUNNER_OS"
          uname -a
          pwd
          ls -la

      - name: Print tool versions
        run: |
          node -v || true
          npm -v || true
          git --version || true
```

这段代码在做什么：

```text
手动触发 workflow；
打印 runner 操作系统信息；
打印当前目录和文件；
尝试输出 Node.js、npm、Git 版本。
```

关键逻辑是：

```bash
node -v || true
```

这里的 `|| true` 表示：即使 `node -v` 失败，也不要让整个 step 因此失败。

为什么这样写：

诊断环境时，我们的目标是尽量收集信息，而不是一条命令失败就中断。

预期现象是：

```text
你可以在 Actions 日志中看到 runner 系统信息；
看到当前工作目录；
看到工具版本；
据此判断和本地环境有什么差异。
```

初学者容易犯的错误是：看到 CI 报错后立刻乱改 workflow。

更推荐的排查顺序是：

```text
先看失败 step 的日志；
再打印关键环境信息；
确认 Node.js、包管理器、路径、文件是否符合预期；
最后再修改 workflow 或项目配置。
```

------

### 前端项目通常如何选择 runner

对于前端项目，初学阶段可以使用一套相对固定的思路。

如果你的项目是：

```text
React；
Vue；
Vite；
Next.js；
Nuxt；
普通 TypeScript 项目；
组件库；
文档站点。
```

大多数情况下都可以先用：

```yaml
runs-on: ubuntu-latest
```

再配合：

```yaml
uses: actions/setup-node@v4
with:
  node-version: 20
```

一个基础模板可以是：

```yaml
name: Frontend Runner Demo

on:
  pull_request:
    branches:
      - main
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Check out repository code
        uses: actions/checkout@v5

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 20

      - name: Print environment
        run: |
          echo "Runner OS: $RUNNER_OS"
          node -v
          npm -v

      - name: Install dependencies
        run: npm install

      - name: Build project
        run: npm run build
```

这段代码在做什么：

```text
当有人向 main 提交 Pull Request，或者手动触发 workflow 时；
使用 Ubuntu runner；
检出仓库代码；
安装 Node.js 20；
打印环境信息；
安装依赖；
执行构建。
```

关键逻辑是：

```text
runner 负责提供系统环境；
setup-node 负责准备 Node.js；
npm install 负责准备项目依赖；
npm run build 负责执行项目自己的构建逻辑。
```

为什么这样写：

它把“系统环境”“运行时环境”“项目依赖”“项目命令”分开了。

这样出现问题时更容易定位：

```text
checkout 失败：可能是仓库访问问题；
setup-node 失败：可能是 Node.js 版本配置问题；
npm install 失败：可能是依赖问题；
npm run build 失败：可能是项目构建问题。
```

预期现象是：

```text
Actions 页面显示 build job；
日志中能看到 Runner OS；
日志中能看到 Node.js 和 npm 版本；
依赖安装成功；
构建成功后 workflow 通过。
```

初学者容易犯的错误是：

```text
没有指定 Node.js 版本；
没有先 checkout；
把本地开发命令 npm run dev 放到 CI 里长期运行；
没有区分 build 命令和 dev 命令；
构建需要环境变量，但 workflow 中没有配置。
```

特别注意：

```bash
npm run dev
```

通常是本地开发服务器命令，不适合作为 CI 的主要验证命令。

CI 中更常见的是：

```bash
npm run lint
npm test
npm run build
```

因为它们是可以执行完并返回结果的命令。

------

### 本章小结

这一章我们重点理解了 runner，也就是 GitHub Actions 的执行环境。

现在你应该能理解：

```text
runner 是执行 job 的机器；
runs-on 用来选择 runner 类型；
ubuntu-latest 是最常见的入门选择；
GitHub-hosted runner 由 GitHub 提供和维护；
self-hosted runner 由自己或团队维护；
每个 job 通常运行在独立环境中；
不要假设 runner 拥有你的本地文件、依赖和环境变量；
前端项目应显式 checkout、setup Node.js、install 依赖，再执行 lint、test、build。
```

这一章最重要的思维转变是：

```text
不要把 GitHub Actions 当成“远程点一下本地命令”；
它是在一个独立 runner 环境中，从零执行你定义好的流程。
```

这也解释了为什么很多问题会表现为：

```text
本地能跑，CI 里失败。
```

因为 CI 更严格、更干净，也更能暴露项目真实依赖的环境条件。

下一章会继续学习另一个高频概念：`run` 和 `uses`。我们会重点讲清楚直接执行命令和使用现成 action 的区别，为什么 `actions/checkout`、`actions/setup-node` 这类 action 很常用，以及如何安全地选择第三方 action。

## 第 7 章：Action 与命令：复用别人写好的自动化能力

### 从 `run` 和 `uses` 的区别开始

前面几章我们已经写过两类 step：

```yaml
- name: Install dependencies
  run: npm install
```

以及：

```yaml
- name: Check out repository code
  uses: actions/checkout@v5
```

它们看起来都写在 `steps` 下面，但含义不一样。

| 写法   | 中文理解        | 适合做什么               |
| ------ | --------------- | ------------------------ |
| `run`  | 直接执行命令    | 执行项目脚本、shell 命令 |
| `uses` | 使用现成 action | 复用别人封装好的能力     |

可以先这样理解：

```text
run：我自己写命令，让 runner 执行；
uses：我使用别人已经封装好的动作。
```

比如：

```yaml
- run: npm install
```

意思是让 runner 执行一条命令：

```bash
npm install
```

而：

```yaml
- uses: actions/checkout@v5
```

意思是使用 `actions/checkout` 这个已经封装好的 action，把仓库代码检出到 runner 的工作目录中。GitHub Marketplace 对 `actions/checkout` 的说明是：它会把仓库检出到 `$GITHUB_WORKSPACE` 下，让 workflow 可以访问仓库内容；默认只拉取触发本次 workflow 的那一个 commit。([GitHub](https://github.com/marketplace/actions/checkout))

所以，`run` 和 `uses` 的关系不是谁替代谁，而是各自负责不同层次的事情：

```text
run 更像“现场执行一条命令”；
uses 更像“调用一个别人写好的工具”。
```

在真实 workflow 中，它们经常配合使用。

------

### `run`：直接执行命令

`run` 是最直观的 step 写法。

例如：

```yaml
name: Run Command Demo

on: push

jobs:
  demo:
    runs-on: ubuntu-latest
    steps:
      - name: Print message
        run: echo "Hello from run"

      - name: Show current directory
        run: pwd

      - name: List files
        run: ls -la
```

这段代码在做什么：

```text
当 push 触发 workflow 时；
创建 demo 这个 job；
在 Ubuntu runner 上依次执行三条命令；
分别输出消息、当前目录和目录文件。
```

关键逻辑是：

```yaml
run: echo "Hello from run"
```

`run` 后面的内容会被交给 runner 的 shell 执行。

为什么这样写：

因为很多项目任务本来就是命令行任务。

比如前端项目里经常有：

```bash
npm install
npm run lint
npm test
npm run build
```

这些命令在本地可以执行，在 GitHub Actions 中也可以通过 `run` 执行。

一个接近真实项目的例子：

```yaml
name: Frontend Command Demo

on: push

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Install dependencies
        run: npm install

      - name: Build project
        run: npm run build
```

不过这个例子仍然不完整，因为它还缺少两个关键步骤：

```text
没有检出仓库代码；
没有明确设置 Node.js 版本。
```

所以真实前端项目更推荐这样写：

```yaml
name: Frontend Build

on: push

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Check out repository code
        uses: actions/checkout@v5

      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: 20

      - name: Install dependencies
        run: npm install

      - name: Build project
        run: npm run build
```

这段代码在做什么：

```text
先使用 action 检出仓库代码；
再使用 action 准备 Node.js 环境；
然后用 run 执行项目自己的安装和构建命令。
```

关键逻辑是：

```text
通用准备工作用 action；
项目自身命令用 run。
```

为什么这样写：

`checkout` 和 `setup-node` 是大量项目都会遇到的通用问题，使用现成 action 更稳妥；而 `npm install` 和 `npm run build` 是你项目自己的命令，直接用 `run` 更清晰。

运行结果或预期现象：

```text
Actions 页面中能看到 build job；
checkout step 会检出代码；
setup-node step 会准备 Node.js；
Install dependencies step 会安装依赖；
Build project step 会构建项目。
```

初学者容易犯的错误是：只写项目命令，不准备运行环境。

错误示例：

```yaml
steps:
  - run: npm run build
```

更稳妥的写法是：

```yaml
steps:
  - uses: actions/checkout@v5
  - uses: actions/setup-node@v6
    with:
      node-version: 20
  - run: npm install
  - run: npm run build
```

------

### 多行 `run`：适合放少量相关命令

如果一个 step 里需要执行多条相关命令，可以使用：

```yaml
run: |
```

例如：

```yaml
name: Multi-line Run Demo

on: workflow_dispatch

jobs:
  demo:
    runs-on: ubuntu-latest
    steps:
      - name: Print environment info
        run: |
          echo "Current directory:"
          pwd

          echo "Files:"
          ls -la

          echo "Runner OS:"
          echo "$RUNNER_OS"
```

这段代码在做什么：

```text
手动触发 workflow；
在一个 step 中连续执行多条命令；
输出当前目录、文件列表和 runner 操作系统。
```

关键逻辑是：

```yaml
run: |
  echo "Current directory:"
  pwd
```

`|` 表示后面是一段多行文本，GitHub Actions 会把它作为脚本执行。

为什么这样写：

这些命令都属于“打印环境信息”这一件事，放在同一个 step 里比较自然。

但不要把所有事情都塞进一个巨大的 `run`：

```yaml
- name: Do everything
  run: |
    npm install
    npm run lint
    npm test
    npm run build
```

这种写法虽然能运行，但不利于排查问题。

更推荐拆开：

```yaml
- name: Install dependencies
  run: npm install

- name: Run lint
  run: npm run lint

- name: Run tests
  run: npm test

- name: Build project
  run: npm run build
```

原因是：

```text
每个 step 职责更清晰；
哪一步失败更容易定位；
日志页面更容易阅读；
后续更容易单独优化某一步。
```

初学者可以记住这个判断：

```text
几条命令共同完成一个小动作，可以放在一个 run；
不同阶段的任务，尽量拆成多个 step。
```

------

### `uses`：使用现成 action

`uses` 用来调用一个 action。

action 是别人或自己封装好的一段可复用自动化逻辑。

例如：

```yaml
- uses: actions/checkout@v5
```

这一行不是普通 shell 命令，而是告诉 GitHub Actions：

```text
使用 actions/checkout 这个 action 的 v5 版本。
```

再比如：

```yaml
- uses: actions/setup-node@v6
  with:
    node-version: 20
```

意思是：

```text
使用 actions/setup-node 这个 action；
并通过 with 传入 node-version 参数；
让它帮我们准备 Node.js 20。
```

`actions/setup-node` 的 README 示例中也展示了通过 `uses: actions/setup-node@v6` 和 `with.node-version` 指定 Node.js 版本的用法，并说明推荐显式指定 Node.js 版本，而不是依赖系统默认版本。([GitHub](https://github.com/actions/setup-node))

可以把 action 理解成“安装好的工具箱”。

例如：

| 需求              | action 帮你做什么             |
| ----------------- | ----------------------------- |
| 检出仓库代码      | `actions/checkout`            |
| 设置 Node.js 环境 | `actions/setup-node`          |
| 上传构建产物      | `actions/upload-artifact`     |
| 下载构建产物      | `actions/download-artifact`   |
| 部署 GitHub Pages | GitHub Pages 相关 actions     |
| 登录云服务        | 云厂商或社区提供的登录 action |

`uses` 的基本格式通常是：

```yaml
uses: owner/repository@version
```

例如：

```yaml
uses: actions/checkout@v5
```

拆开来看：

| 部分       | 含义                            |
| ---------- | ------------------------------- |
| `actions`  | action 所在的 GitHub 组织或用户 |
| `checkout` | action 仓库名                   |
| `@v5`      | 使用的版本                      |

为什么要带版本？

因为 action 也会更新。写版本可以让 workflow 更稳定。

不推荐：

```yaml
uses: actions/checkout
```

推荐：

```yaml
uses: actions/checkout@v5
```

更严格的生产环境安全做法是固定到完整 commit SHA。GitHub 安全文档指出，将 action 固定到完整长度提交 SHA 是把 action 当作不可变版本使用的方式；如果使用标签版本，则应该只在信任创建者时这样做。([GitHub Docs](https://docs.github.com/zh/actions/reference/security/secure-use))

不过对初学者来说，可以先按这个顺序学习：

```text
入门阶段：固定大版本，例如 @v5、@v6；
生产关键流程：了解并逐步使用完整 commit SHA；
团队项目：配合 Dependabot 或统一策略更新 action 版本。
```

------

### `with`：给 action 传参数

很多 action 都支持参数。

参数写在 `with` 下面。

例如：

```yaml
- name: Set up Node.js
  uses: actions/setup-node@v6
  with:
    node-version: 20
```

这段代码在做什么：

```text
调用 actions/setup-node；
告诉它要准备 Node.js 20。
```

关键逻辑是：

```yaml
with:
  node-version: 20
```

`with` 是传给 action 的输入参数。

不同 action 支持的参数不同，要看这个 action 的文档。

以 `actions/setup-node` 为例，它不仅可以指定 Node.js 版本，还可以配置依赖缓存。它的 README 中展示了 `cache: 'npm'` 的用法，并说明可以缓存 npm、yarn、pnpm 依赖数据。([GitHub](https://github.com/actions/setup-node))

例如：

```yaml
- name: Set up Node.js
  uses: actions/setup-node@v6
  with:
    node-version: 20
    cache: 'npm'
```

这段代码在做什么：

```text
准备 Node.js 20；
同时启用 npm 依赖缓存能力。
```

缓存会在后面的章节专门讲，这里先只需要知道：

```text
with 是给 action 传配置；
action 支持什么配置，要看 action 自己的文档。
```

再看 `actions/checkout` 的例子。

默认情况下，`actions/checkout` 只拉取触发 workflow 的那个提交。如果需要完整 Git 历史，可以配置 `fetch-depth: 0`；Marketplace 说明中也提到可以用 `fetch-depth: 0` 拉取所有分支和标签历史。([GitHub](https://github.com/marketplace/actions/checkout))

```yaml
- name: Check out full history
  uses: actions/checkout@v5
  with:
    fetch-depth: 0
```

这段代码在做什么：

```text
检出仓库代码；
并拉取完整 Git 历史记录。
```

什么时候需要这样写？

例如：

```text
需要根据 Git tag 生成版本号；
需要比较多个历史提交；
需要 changelog 工具读取提交历史。
```

什么时候不需要？

```text
普通安装依赖；
运行测试；
构建前端项目。
```

大多数入门 CI 不需要 `fetch-depth: 0`，直接使用默认 checkout 就够了。

初学者容易犯的错误是：把所有看到的参数都复制进 workflow。

更好的习惯是：

```text
先用最小配置跑通；
遇到明确需求时，再查文档添加参数。
```

------

### 常见官方 action：`checkout` 和 `setup-node`

对前端初学者来说，最先应该熟悉两个 action：

```text
actions/checkout
actions/setup-node
```

它们几乎是前端 CI 的基础搭档。

**`actions/checkout`：让 runner 拿到仓库代码**

示例：

```yaml
- name: Check out repository code
  uses: actions/checkout@v5
```

它解决的问题是：

```text
runner 启动后，需要把当前仓库代码下载到工作目录；
后续 step 才能访问 package.json、src、配置文件等。
```

没有它时，后续命令可能会遇到：

```text
找不到 package.json；
找不到源码目录；
构建命令无法读取项目文件。
```

**`actions/setup-node`：准备 Node.js 环境**

示例：

```yaml
- name: Set up Node.js
  uses: actions/setup-node@v6
  with:
    node-version: 20
```

它解决的问题是：

```text
为当前 job 准备指定版本的 Node.js；
避免依赖 runner 默认环境；
让 CI 和项目要求的 Node.js 版本保持一致。
```

前端项目通常会把它们放在安装依赖之前：

```yaml
steps:
  - name: Check out repository code
    uses: actions/checkout@v5

  - name: Set up Node.js
    uses: actions/setup-node@v6
    with:
      node-version: 20

  - name: Install dependencies
    run: npm install
```

这段代码的关键顺序是：

```text
先拿代码；
再准备 Node.js；
再安装依赖。
```

如果顺序写反，容易出问题。

错误示例：

```yaml
steps:
  - name: Install dependencies
    run: npm install

  - name: Check out repository code
    uses: actions/checkout@v5
```

问题是：

```text
npm install 需要读取 package.json；
但此时仓库代码还没有检出；
所以很可能找不到 package.json。
```

正确示例：

```yaml
steps:
  - uses: actions/checkout@v5
  - uses: actions/setup-node@v6
    with:
      node-version: 20
  - run: npm install
```

------

### `run` 和 `uses` 如何协作完成前端 CI

现在我们把 `run` 和 `uses` 放到一个完整例子里。

```yaml
name: Frontend CI

on:
  pull_request:
    branches:
      - main
  workflow_dispatch:

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - name: Check out repository code
        uses: actions/checkout@v5

      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: 20

      - name: Install dependencies
        run: npm install

      - name: Run lint
        run: npm run lint

      - name: Run tests
        run: npm test

      - name: Build project
        run: npm run build
```

这段代码在做什么：

```text
当有人向 main 分支提交 Pull Request 时，运行检查；
也允许手动触发；
在 Ubuntu runner 上执行 check job；
先用 checkout action 检出代码；
再用 setup-node action 设置 Node.js；
然后用 run 执行项目自己的 lint、test、build 命令。
```

关键逻辑是：

```text
uses 负责复用通用能力；
run 负责执行项目自己的命令；
二者共同组成完整 CI 流程。
```

为什么这样写：

因为前端 CI 通常需要两类能力。

第一类是通用能力：

```text
检出代码；
准备 Node.js；
缓存依赖；
上传构建产物。
```

这些适合用 action。

第二类是项目能力：

```text
npm run lint；
npm test；
npm run build。
```

这些是你项目自己的脚本，适合用 `run`。

运行结果或预期现象：

```text
PR 创建或更新后，Frontend CI 自动运行；
如果 lint、test、build 都成功，检查通过；
如果某一步失败，PR 页面会显示失败状态；
点击失败 step 可以查看具体日志。
```

初学者容易犯的错误是：以为所有事情都要找 action。

比如运行测试不一定需要找一个“test action”。

如果你的 `package.json` 已经有：

```json
{
  "scripts": {
    "test": "vitest",
    "build": "vite build",
    "lint": "eslint ."
  }
}
```

那么 workflow 里直接写：

```yaml
- run: npm test
- run: npm run build
- run: npm run lint
```

就很清晰。

GitHub Actions 不要求每一步都必须是 action。很多时候，项目脚本才是最稳定、最可控的自动化入口。

------

### 不要滥用第三方 action

GitHub Actions 的生态很丰富，但这并不意味着看到 action 就应该直接复制。

action 本质上是会在你的 workflow 中执行的代码。尤其当 workflow 可以访问 Secrets、`GITHUB_TOKEN` 或部署权限时，第三方 action 的安全性就非常重要。

GitHub 安全文档提醒，工作流中单个 action 被攻破可能造成严重影响，因为它可能访问仓库中的机密并使用 `GITHUB_TOKEN` 写入仓库；因此使用来自第三方仓库的 action 存在风险。([GitHub Docs](https://docs.github.com/zh/actions/reference/security/secure-use))

初学者可以先建立一个选择顺序：

```text
优先使用 GitHub 官方 action；
其次使用主流云厂商或知名组织维护的 action；
谨慎使用个人维护、长期不更新、文档不清晰的 action；
能用简单 run 解决的问题，不一定要引入第三方 action。
```

比如：

```yaml
- run: npm run build
```

这很清楚，不需要找一个陌生的“build action”。

但下面这种能力，使用 action 更合适：

```text
检出仓库代码；
设置 Node.js；
上传 artifact；
部署 GitHub Pages；
登录云平台。
```

选择第三方 action 时，可以看几个信号：

| 检查项                 | 为什么重要                      |
| ---------------------- | ------------------------------- |
| 是否来自官方或可信组织 | 降低供应链风险                  |
| 是否有清楚 README      | 知道它到底做什么                |
| 是否维护活跃           | 避免使用过时或无人维护的 action |
| 是否有较多使用者       | 说明生态认可度较高              |
| 是否需要 Secrets       | 需要更严格审查                  |
| 是否固定版本           | 避免被不可预期更新影响          |

不要这样写：

```yaml
- uses: some-random-user/deploy-action@main
```

问题是：

```text
来源不清楚；
直接跟随 main 分支变化；
未来 action 改了什么，你的 workflow 也会受影响；
如果它能访问密钥，风险更高。
```

更稳妥的写法是：

```yaml
- uses: trusted-owner/trusted-action@v1
```

更严格的生产做法是固定到完整 commit SHA。

这一点现在不需要你马上全部实践，但要先建立意识：

> `uses` 不是普通配置，它会引入外部代码执行能力。

------

### `run` 更透明，`uses` 更省力

学习到这里，可能会出现一个问题：

```text
既然第三方 action 有风险，那是不是都应该用 run？
```

不是。

`run` 和 `uses` 各有优缺点。

| 对比     | `run`          | `uses`                |
| -------- | -------------- | --------------------- |
| 可读性   | 命令直观       | 需要看 action 文档    |
| 复用性   | 需要自己写     | 封装程度高            |
| 灵活性   | 高             | 取决于 action 参数    |
| 安全审查 | 命令清楚       | 要信任 action 代码    |
| 维护成本 | 复杂逻辑会变长 | action 维护者帮你封装 |
| 入门难度 | 适合项目脚本   | 适合通用能力          |

可以用一个简单判断：

```text
这是项目已有命令吗？用 run。
这是通用平台能力吗？优先看是否有可靠 action。
```

例如：

| 任务            | 推荐                              |
| --------------- | --------------------------------- |
| `npm run lint`  | `run`                             |
| `npm test`      | `run`                             |
| `npm run build` | `run`                             |
| 检出仓库代码    | `uses: actions/checkout`          |
| 设置 Node.js    | `uses: actions/setup-node`        |
| 上传构建产物    | `uses: actions/upload-artifact`   |
| 下载构建产物    | `uses: actions/download-artifact` |

一个好的 workflow 往往不是全用 `run`，也不是全用 `uses`，而是把二者结合起来：

```yaml
steps:
  - uses: actions/checkout@v5
  - uses: actions/setup-node@v6
    with:
      node-version: 20
  - run: npm install
  - run: npm run lint
  - run: npm test
  - run: npm run build
```

这段代码的结构很清楚：

```text
前两步准备通用环境；
后四步执行项目命令。
```

这就是初学阶段最推荐的写法。

------

### 使用 action 时如何阅读文档

每个 action 都可能有自己的参数、默认行为和注意事项。

阅读 action 文档时，不需要一开始看所有内容，可以重点看这几部分：

```text
这个 action 解决什么问题；
最小使用示例是什么；
需要哪些 inputs；
会产生哪些 outputs；
是否需要权限或 Secrets；
推荐使用哪个版本；
是否有安全注意事项。
```

以 `actions/setup-node` 为例，最小使用方式大致是：

```yaml
- uses: actions/setup-node@v6
  with:
    node-version: 20
```

再进一步，才考虑缓存：

```yaml
- uses: actions/setup-node@v6
  with:
    node-version: 20
    cache: 'npm'
```

不要一上来就复制复杂示例。

比如看到一个很长的配置：

```yaml
- uses: actions/setup-node@v6
  with:
    node-version: 20
    cache: 'npm'
    registry-url: 'https://registry.npmjs.org'
    scope: '@my-scope'
```

如果你只是普通构建项目，不发布 npm 包，也不使用私有 scope，那么后两个参数可能暂时不需要。

初学者阅读 action 文档时，可以使用这个顺序：

```text
先复制最小示例；
跑通；
理解每个参数；
再按需求增加配置。
```

这比一开始复制完整高级配置更可靠。

------

### 一个错误示例：把 action 当命令用

初学者有时会把 `uses` 和 `run` 混在一起。

错误示例：

```yaml
steps:
  - name: Checkout
    run: actions/checkout@v5
```

这个写法是错的。

原因是：

```text
actions/checkout@v5 不是 shell 命令；
它是一个 action 引用；
应该通过 uses 调用。
```

正确写法：

```yaml
steps:
  - name: Check out repository code
    uses: actions/checkout@v5
```

再看另一个错误示例：

```yaml
steps:
  - name: Install dependencies
    uses: npm install
```

这也是错的。

原因是：

```text
npm install 是 shell 命令；
不是 action；
应该通过 run 执行。
```

正确写法：

```yaml
steps:
  - name: Install dependencies
    run: npm install
```

可以记住：

```text
像 npm install、npm test、ls、pwd 这种命令，用 run；
像 actions/checkout@v5 这种 owner/repo@version 格式，用 uses。
```

------

### 一个完整示例：加入 artifact 上传

除了 `checkout` 和 `setup-node`，另一个常见 action 是上传构建产物。

比如前端项目执行：

```bash
npm run build
```

之后，通常会生成：

```text
dist/
```

这个目录就是构建产物。

如果你想在 workflow 运行结束后，把 `dist` 保存到 GitHub Actions 的运行结果里，可以使用上传 artifact 的 action。

示例：

```yaml
name: Build And Upload Artifact

on:
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Check out repository code
        uses: actions/checkout@v5

      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: 20

      - name: Install dependencies
        run: npm install

      - name: Build project
        run: npm run build

      - name: Upload build artifact
        uses: actions/upload-artifact@v4
        with:
          name: frontend-dist
          path: dist
```

这段代码在做什么：

```text
手动触发 workflow；
检出代码；
准备 Node.js；
安装依赖；
构建项目；
把 dist 目录作为 artifact 上传。
```

关键逻辑是：

```yaml
uses: actions/upload-artifact@v4
with:
  name: frontend-dist
  path: dist
```

它表示：

```text
把 dist 目录保存为名为 frontend-dist 的构建产物。
```

为什么这样写：

构建产物可以用于后续检查、下载、部署或跨 job 传递文件。

运行结果或预期现象：

```text
workflow 成功后；
在本次 Actions 运行页面中可以看到 artifact；
artifact 名称为 frontend-dist；
下载后可以看到 dist 中的构建文件。
```

初学者容易犯的错误是：`path` 写错。

比如你的项目构建产物实际在：

```text
build/
```

但你写了：

```yaml
path: dist
```

就会上传失败或找不到文件。

要先确认你的项目构建输出目录。

常见前端构建目录包括：

| 工具 / 项目      | 常见输出目录   |
| ---------------- | -------------- |
| Vite             | `dist`         |
| Vue CLI          | `dist`         |
| Create React App | `build`        |
| Next.js 静态导出 | `out`          |
| 文档站点         | 取决于工具配置 |

这一节只是提前让你认识 artifact，后面讲部署和构建产物时会更深入。

------

### 本章小结

这一章我们重点学习了 `run` 和 `uses`。

现在你应该能理解：

```text
run 用来直接执行命令；
uses 用来调用现成 action；
action 是可复用的自动化动作；
with 用来给 action 传参数；
actions/checkout 用来检出仓库代码；
actions/setup-node 用来准备 Node.js 环境；
项目自己的 lint、test、build 命令通常用 run；
通用平台能力通常优先使用可靠 action；
第三方 action 要谨慎选择并固定版本。
```

这一章最重要的判断是：

```text
项目自己的命令，用 run；
别人已经可靠封装好的通用能力，用 uses；
涉及密钥、部署、写权限的 action，要格外谨慎。
```

到这里，我们已经具备了写前端基础 CI 的关键知识：

```text
知道 workflow 什么时候触发；
知道 job 和 step 怎么组织；
知道 runner 是执行环境；
知道用 uses 准备通用能力；
知道用 run 执行项目命令。
```

下一章会把这些内容集中应用到真实前端项目中。我们会写一个更完整的前端 CI：安装 Node.js、安装依赖、运行 lint、运行测试、构建项目，并讨论 npm、pnpm、yarn 在 workflow 中的差异，以及常见失败原因。

## 第 8 章：前端项目中的基础 CI 实践

### 这一章要解决什么问题

前面几章我们已经分别学过：

```text
workflow：自动化流程
event：什么时候触发
job：任务
step：步骤
runner：执行环境
run：执行命令
uses：使用 action
```

这一章开始把这些概念放进一个真实前端项目里。

前端项目中最常见的 GitHub Actions 入门场景，就是 CI，也就是持续集成。

对初学者来说，可以先把前端 CI 理解为：

> 每次提交代码或提交 Pull Request 时，自动安装依赖、检查代码、运行测试、构建项目，尽早发现问题。

一个典型前端 CI 流程通常长这样：

```text
触发 workflow
→ 检出仓库代码
→ 准备 Node.js 环境
→ 安装依赖
→ 运行 lint
→ 运行测试
→ 构建项目
→ 根据结果判断本次代码是否可靠
```

这一章会先用 npm 项目写一个完整示例，然后再分别说明 pnpm、yarn 项目应该怎么改。

本章示例使用当前官方 README 中展示的 `actions/checkout@v6` 和 `actions/setup-node@v6` 写法；`checkout` 用来把仓库代码检出到 runner 的工作目录，`setup-node` 用来准备指定版本的 Node.js 环境。([GitHub](https://github.com/actions/checkout/blob/main/README.md))

------

### 准备一个前端项目

假设你的项目是一个常见的 Vite、React、Vue 或普通 Node.js 前端项目，根目录中有一个 `package.json`。

例如：

```json
{
  "scripts": {
    "lint": "eslint .",
    "test": "vitest run",
    "build": "vite build"
  },
  "dependencies": {
    "@vitejs/plugin-react": "latest",
    "vite": "latest"
  },
  "devDependencies": {
    "eslint": "latest",
    "vitest": "latest"
  }
}
```

这里最重要的是 `scripts` 部分。

GitHub Actions 并不会自动知道你的项目应该如何检查、测试和构建。它只是帮你在 runner 中执行命令。

所以你需要在项目中先定义好这些命令：

```bash
npm run lint
npm test
npm run build
```

如果你的项目没有测试，也可以暂时没有 `test` 命令；如果你的项目暂时没有 lint，也可以先不写 lint 步骤。

但是一个较完整的前端 CI 通常会包括：

| 命令                      | 作用                   |
| ------------------------- | ---------------------- |
| `npm ci` 或 `npm install` | 安装依赖               |
| `npm run lint`            | 检查代码风格和潜在错误 |
| `npm test`                | 运行测试               |
| `npm run build`           | 构建生产产物           |

这里要注意：

```bash
npm run dev
```

通常不适合作为 CI 命令。

因为 `npm run dev` 一般会启动本地开发服务器，它会持续运行，不会像 `npm run build` 那样执行完就退出。CI 更适合运行那些“执行完成后返回成功或失败”的命令。

比如：

```bash
npm run lint
npm test
npm run build
```

这些命令执行完后，GitHub Actions 可以根据退出状态判断成功或失败。

------

### 一个最基础的 npm 前端 CI

先看完整示例。

创建文件：

```text
.github/workflows/frontend-ci.yml
```

写入：

```yaml
name: Frontend CI

on:
  pull_request:
    branches:
      - main

  push:
    branches:
      - main

  workflow_dispatch:

jobs:
  check:
    name: Check frontend project
    runs-on: ubuntu-latest

    steps:
      - name: Check out repository code
        uses: actions/checkout@v6

      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: 20

      - name: Install dependencies
        run: npm ci

      - name: Run lint
        run: npm run lint

      - name: Run tests
        run: npm test

      - name: Build project
        run: npm run build
```

这段代码在做什么：

```text
当有人向 main 分支提交 Pull Request 时，运行 CI；
当 main 分支收到 push 时，也运行 CI；
必要时也可以手动触发；
CI 会在 Ubuntu runner 上运行；
先检出仓库代码；
再安装 Node.js 20；
然后安装依赖；
最后依次运行 lint、test、build。
```

关键逻辑是：

```text
checkout 解决“runner 里没有项目代码”的问题；
setup-node 解决“runner 里 Node.js 版本不确定”的问题；
npm ci 解决“按照锁文件干净安装依赖”的问题；
lint、test、build 负责验证项目质量。
```

为什么这样写：

前端 CI 的目标不是“模拟你本地开发”，而是在一个干净的 runner 环境中验证：

```text
项目能不能从零安装依赖；
代码风格是否符合规则；
测试是否通过；
生产构建是否成功。
```

运行结果或预期现象：

```text
如果所有 step 都成功，workflow 显示绿色对勾；
如果 lint 失败，说明代码检查没通过；
如果 test 失败，说明测试没通过；
如果 build 失败，说明项目无法成功构建；
失败时应该点进对应 step 查看日志。
```

初学者容易犯的错误是：直接从本地复制命令，但没有准备代码和 Node.js 环境。

错误示例：

```yaml
steps:
  - run: npm ci
  - run: npm run build
```

这通常不够稳妥，因为它缺少：

```yaml
- uses: actions/checkout@v6
- uses: actions/setup-node@v6
```

更合理的基础顺序是：

```yaml
steps:
  - uses: actions/checkout@v6
  - uses: actions/setup-node@v6
    with:
      node-version: 20
  - run: npm ci
  - run: npm run build
```

------

### 为什么 CI 中更推荐 `npm ci`

在本地开发时，我们经常使用：

```bash
npm install
```

但在 CI 中，更推荐使用：

```bash
npm ci
```

npm 官方文档说明，`npm ci` 类似 `npm install`，但它面向测试平台、持续集成和部署等自动化环境；它要求项目中已有 `package-lock.json` 或 `npm-shrinkwrap.json`，如果锁文件和 `package.json` 不匹配会直接失败，而不是修改锁文件。([npm 文档](https://docs.npmjs.net.cn/cli/v10/commands/npm-ci/))

可以这样理解：

| 命令          | 更适合场景 | 特点                 |
| ------------- | ---------- | -------------------- |
| `npm install` | 本地开发   | 可以更新 lockfile    |
| `npm ci`      | CI 环境    | 严格按 lockfile 安装 |

`npm ci` 的价值在于稳定。

如果你的仓库里有：

```text
package.json
package-lock.json
```

那么 CI 中使用：

```bash
npm ci
```

可以让依赖安装更接近“可复现”。

如果你使用 `npm ci`，一定要把 `package-lock.json` 提交到仓库。

否则会出现类似问题：

```text
npm ci 无法运行，因为缺少 package-lock.json。
```

错误示例：

```text
项目使用 npm；
workflow 里写 npm ci；
但仓库没有提交 package-lock.json。
```

正确做法：

```bash
npm install
git add package.json package-lock.json
git commit -m "add lockfile"
git push
```

之后 CI 中再使用：

```bash
npm ci
```

如果你刚开始接入 CI，而项目暂时没有 lockfile，可以先用：

```yaml
- name: Install dependencies
  run: npm install
```

但更推荐尽快补齐 lockfile，并改成：

```yaml
- name: Install dependencies
  run: npm ci
```

------

### lint、test、build 分别负责什么

在前端 CI 中，`lint`、`test`、`build` 经常一起出现，但它们检查的问题并不一样。

| 步骤  | 主要检查什么                     | 常见命令        |
| ----- | -------------------------------- | --------------- |
| lint  | 代码风格、潜在语法问题、规则约束 | `npm run lint`  |
| test  | 功能逻辑是否符合预期             | `npm test`      |
| build | 项目是否能成功生产构建           | `npm run build` |

可以用一个简单场景理解。

假设你写了一个组件：

```tsx
export function Button() {
  const text = 'Submit'

  return <button>{text}</button>
}
```

lint 可能会检查：

```text
是否缺少分号；
是否有未使用变量；
是否违反团队代码规范；
是否有潜在问题写法。
```

test 可能会检查：

```text
Button 是否能正常渲染；
点击按钮后是否触发回调；
输入不同 props 时表现是否正确。
```

build 可能会检查：

```text
TypeScript 是否能编译；
Vite / Webpack / Next.js 是否能打包；
生产环境代码是否能生成；
是否存在错误导入或构建配置问题。
```

三者不是重复关系，而是互补关系。

例如：

```text
lint 通过，不代表测试一定通过；
测试通过，不代表生产构建一定成功；
构建通过，也不代表业务逻辑一定正确。
```

所以一个比较完整的前端 CI 才会把它们组合起来：

```yaml
- name: Run lint
  run: npm run lint

- name: Run tests
  run: npm test

- name: Build project
  run: npm run build
```

为什么要拆成三个 step，而不是写成一个？

不推荐：

```yaml
- name: Check project
  run: |
    npm run lint
    npm test
    npm run build
```

更推荐：

```yaml
- name: Run lint
  run: npm run lint

- name: Run tests
  run: npm test

- name: Build project
  run: npm run build
```

原因是：

```text
日志更清楚；
失败位置更明确；
GitHub Actions 页面更容易定位问题；
以后可以单独给某一步加缓存、条件或上传报告。
```

------

### 如果项目暂时没有测试怎么办

很多初学者项目刚开始并没有测试命令。

但模板里写了：

```yaml
- name: Run tests
  run: npm test
```

结果 CI 失败了。

这时不要机械复制模板，而要看你的 `package.json`。

如果你的项目是这样：

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build"
  }
}
```

它没有：

```json
"test": "..."
```

那么 workflow 里就不应该直接写：

```yaml
- run: npm test
```

可以先写一个更适合当前项目的版本：

```yaml
name: Frontend CI

on:
  pull_request:
    branches:
      - main
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6

      - uses: actions/setup-node@v6
        with:
          node-version: 20

      - name: Install dependencies
        run: npm ci

      - name: Build project
        run: npm run build
```

这段代码在做什么：

```text
只验证项目能否安装依赖并成功构建；
暂时不运行 lint 和 test。
```

为什么这样写：

CI 应该服务于当前项目的真实情况。没有测试时，可以先从构建检查开始；后续引入 ESLint、Vitest、Jest、Playwright 等工具后，再逐步增加步骤。

一个合理的演进路线是：

```text
第一阶段：install + build
第二阶段：install + lint + build
第三阶段：install + lint + test + build
第四阶段：加入缓存、覆盖率、部署、矩阵测试
```

不要因为模板里有所有步骤，就一开始强行加入项目还没有的命令。

------

### pnpm 项目怎么写

如果你的项目使用 pnpm，通常会看到：

```text
pnpm-lock.yaml
```

而不是：

```text
package-lock.json
```

pnpm 官方文档说明，`pnpm install` 用于安装项目所有依赖；在 CI 环境中，如果 lockfile 存在但需要更新，安装会失败。`--frozen-lockfile` 在 CI 中默认会启用，作用是避免安装过程修改 `pnpm-lock.yaml`。([pnpm](https://pnpm.io/cli/install))

一个 pnpm 版本的前端 CI 可以这样写：

```yaml
name: Frontend CI

on:
  pull_request:
    branches:
      - main
  workflow_dispatch:

jobs:
  check:
    runs-on: ubuntu-latest

    steps:
      - name: Check out repository code
        uses: actions/checkout@v6

      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: 20
          cache: 'pnpm'

      - name: Enable Corepack
        run: corepack enable

      - name: Install dependencies
        run: pnpm install --frozen-lockfile

      - name: Run lint
        run: pnpm run lint

      - name: Run tests
        run: pnpm test

      - name: Build project
        run: pnpm run build
```

这段代码在做什么：

```text
检出仓库代码；
准备 Node.js 20；
启用 pnpm 缓存配置；
启用 Corepack；
使用 pnpm 按锁文件安装依赖；
运行 lint、test、build。
```

这里出现了一个新命令：

```bash
corepack enable
```

Node.js 文档说明，Corepack 是一个实验性工具，可以根据项目中的包管理器配置为支持的包管理器提供代理，并且需要显式启用后才会生效；它可以帮助团队使用指定的包管理器版本。([Node.js](https://nodejs.org/download/release/v22.12.0/docs/api/corepack.html))

为什么 pnpm 示例里要注意 Corepack？

因为很多现代前端项目会在 `package.json` 中写：

```json
{
  "packageManager": "pnpm@10.0.0"
}
```

这表示项目希望使用指定版本的 pnpm。Corepack 可以根据这个字段准备对应包管理器版本。

初学者容易犯的错误是：

```text
本地用 pnpm；
CI 里却写 npm ci；
仓库有 pnpm-lock.yaml；
但 workflow 按 npm 项目处理。
```

错误示例：

```yaml
- run: npm ci
```

如果项目使用 pnpm，更合理的是：

```yaml
- run: corepack enable
- run: pnpm install --frozen-lockfile
```

还要注意：

```text
使用 pnpm 时，应该提交 pnpm-lock.yaml；
不要同时混用 package-lock.json、yarn.lock、pnpm-lock.yaml；
团队应该统一一个包管理器。
```

------

### yarn 项目怎么写

如果你的项目使用 yarn，通常会看到：

```text
yarn.lock
```

yarn 项目的 workflow 可以这样写：

```yaml
name: Frontend CI

on:
  pull_request:
    branches:
      - main
  workflow_dispatch:

jobs:
  check:
    runs-on: ubuntu-latest

    steps:
      - name: Check out repository code
        uses: actions/checkout@v6

      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: 20
          cache: 'yarn'

      - name: Enable Corepack
        run: corepack enable

      - name: Install dependencies
        run: yarn install --immutable

      - name: Run lint
        run: yarn lint

      - name: Run tests
        run: yarn test

      - name: Build project
        run: yarn build
```

这段代码在做什么：

```text
检出代码；
准备 Node.js；
启用 yarn 缓存配置；
启用 Corepack；
使用 yarn install --immutable 安装依赖；
运行 lint、test、build。
```

Yarn 文档说明，如果设置了 `--immutable`，当 lockfile 会被修改时，Yarn 会中止并返回错误；该选项在 CI 中默认通常为 true。([yarnpkg.com](https://yarnpkg.com/cli/install))

为什么这样写：

CI 中不希望安装依赖时悄悄修改 `yarn.lock`。如果 `package.json` 和 `yarn.lock` 不一致，CI 应该失败，提醒开发者在本地修复并提交更新后的 lockfile。

初学者容易犯的错误是：

```text
本地用 yarn；
CI 里写 npm ci；
或者本地升级依赖后忘记提交 yarn.lock。
```

正确思路是：

```text
npm 项目提交 package-lock.json；
pnpm 项目提交 pnpm-lock.yaml；
yarn 项目提交 yarn.lock。
```

不要在一个项目中同时维护多个 lockfile。多个 lockfile 会让 CI 和团队成员很难判断到底应该使用哪个包管理器。

------

### npm、pnpm、yarn 的 CI 写法对比

可以用下面这张表快速判断。

| 包管理器 | 常见锁文件          | CI 安装命令                      | setup-node 缓存值 |
| -------- | ------------------- | -------------------------------- | ----------------- |
| npm      | `package-lock.json` | `npm ci`                         | `cache: 'npm'`    |
| pnpm     | `pnpm-lock.yaml`    | `pnpm install --frozen-lockfile` | `cache: 'pnpm'`   |
| yarn     | `yarn.lock`         | `yarn install --immutable`       | `cache: 'yarn'`   |

`actions/setup-node` 文档说明，它支持缓存 npm、yarn、pnpm 的依赖数据；缓存使用的是包管理器的全局缓存数据，并不会缓存 `node_modules`。([GitHub](https://github.com/actions/setup-node/blob/main/README.md))

这一章先不深入展开缓存。你现在只需要知道：

```text
cache: 'npm'、cache: 'pnpm'、cache: 'yarn'
可以帮助后续依赖安装更快；
但它不是把 node_modules 整个保存下来。
```

缓存的细节会放到下一章，因为它涉及 cache key、lockfile、缓存失效和构建加速。

------

### 常见失败原因一：缺少 lockfile

如果 workflow 中写了：

```yaml
- name: Install dependencies
  run: npm ci
```

但仓库没有：

```text
package-lock.json
```

CI 就会失败。

原因是 `npm ci` 要求项目中已有 lockfile，并且不会像 `npm install` 那样帮你更新锁文件。([npm 文档](https://docs.npmjs.net.cn/cli/v10/commands/npm-ci/))

解决方式：

```bash
npm install
git add package.json package-lock.json
git commit -m "add package lock"
git push
```

然后再运行 CI。

pnpm 和 yarn 也类似：

```text
pnpm 项目要提交 pnpm-lock.yaml；
yarn 项目要提交 yarn.lock。
```

不要把 lockfile 当成“自动生成的无关文件”。在 CI 中，它是保证依赖一致性的重要文件。

------

### 常见失败原因二：Node.js 版本不一致

前面 runner 章节已经讲过，本地能跑不代表 CI 一定能跑。

例如你的本地版本是：

```bash
node -v
# v20.x.x
```

但 workflow 没有指定 Node.js 版本：

```yaml
steps:
  - uses: actions/checkout@v6
  - run: npm ci
  - run: npm run build
```

这会让 CI 依赖 runner 当前 PATH 中的 Node.js 版本。

`actions/setup-node` 的文档建议显式指定 Node.js 版本，而不是依赖系统默认版本。([GitHub](https://github.com/actions/setup-node/blob/main/README.md))

更稳妥的写法是：

```yaml
- name: Set up Node.js
  uses: actions/setup-node@v6
  with:
    node-version: 20
```

如果你的团队使用 `.nvmrc` 或 `.node-version`，也可以让 workflow 读取版本文件。

例如项目中有：

```text
.node-version
```

内容是：

```text
20
```

workflow 可以写：

```yaml
- name: Set up Node.js
  uses: actions/setup-node@v6
  with:
    node-version-file: '.node-version'
```

这样本地和 CI 更容易保持一致。

------

### 常见失败原因三：脚本名称和 `package.json` 不一致

假设 workflow 写了：

```yaml
- name: Run lint
  run: npm run lint
```

但你的 `package.json` 是：

```json
{
  "scripts": {
    "format": "prettier . --check",
    "build": "vite build"
  }
}
```

这里没有 `lint` 脚本。

CI 会失败，因为 `npm run lint` 找不到对应脚本。

解决方式有两个。

第一种：修改 workflow，使用真实存在的命令。

```yaml
- name: Check format
  run: npm run format
```

第二种：补充 `package.json` 脚本。

```json
{
  "scripts": {
    "lint": "eslint .",
    "format": "prettier . --check",
    "build": "vite build"
  }
}
```

不要把 workflow 当成魔法配置。它最终还是在执行 `package.json` 中定义的脚本。

------

### 常见失败原因四：测试命令进入 watch 模式

前端测试工具在本地开发时经常默认进入 watch 模式。

例如某些测试命令会持续监听文件变化，不会自动退出。

如果 CI 中执行后一直卡住，可能是测试命令没有使用 CI 模式。

比如 Vitest 项目更适合：

```json
{
  "scripts": {
    "test": "vitest run"
  }
}
```

而不是：

```json
{
  "scripts": {
    "test": "vitest"
  }
}
```

这段配置在做什么：

```text
vitest run 会执行一次测试后退出；
vitest 可能更偏向本地交互或监听模式。
```

对于 Jest 项目，也经常会看到：

```json
{
  "scripts": {
    "test": "jest --ci"
  }
}
```

核心原则是：

```text
CI 中的命令应该能执行完成并退出；
不要让它像开发服务器一样一直运行。
```

如果 workflow 一直卡住，优先检查：

```text
是否运行了 dev server；
测试是否进入 watch 模式；
命令是否需要人工输入；
是否有进程一直不退出。
```

------

### 常见失败原因五：构建需要环境变量

前端项目经常依赖环境变量。

例如 Vite 项目中可能读取：

```text
VITE_API_BASE_URL
```

本地 `.env` 中有：

```text
VITE_API_BASE_URL=https://api.example.com
```

但 `.env` 通常不会提交到仓库。到了 GitHub Actions 中，如果没有配置这个变量，构建可能失败。

可以先用非敏感变量示例：

```yaml
- name: Build project
  run: npm run build
  env:
    VITE_API_BASE_URL: https://api.example.com
```

这段代码在做什么：

```text
只在 Build project 这个 step 中提供 VITE_API_BASE_URL；
npm run build 执行时可以读取这个环境变量。
```

关键逻辑是：

```yaml
env:
  VITE_API_BASE_URL: https://api.example.com
```

为什么这样写：

CI 环境不会自动拥有你的本地 `.env` 文件。需要在 workflow 中显式提供构建需要的变量。

但要注意：

```text
普通公开配置可以写在 env 中；
敏感信息不要直接写进 workflow；
密钥、token、密码应该放到 GitHub Secrets。
```

Secrets 会在后面的章节专门讲。现在先记住：

> 构建需要什么环境变量，CI 中也要提供；但敏感值不能明文写进仓库。

------

### 一个更稳妥的前端 CI 模板

综合前面的内容，一个适合 npm 前端项目的入门模板可以写成这样：

```yaml
name: Frontend CI

on:
  pull_request:
    branches:
      - main

  push:
    branches:
      - main

  workflow_dispatch:

jobs:
  check:
    name: Lint, test and build
    runs-on: ubuntu-latest

    steps:
      - name: Check out repository code
        uses: actions/checkout@v6

      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: 20
          cache: 'npm'

      - name: Print environment info
        run: |
          node -v
          npm -v

      - name: Install dependencies
        run: npm ci

      - name: Run lint
        run: npm run lint

      - name: Run tests
        run: npm test

      - name: Build project
        run: npm run build
```

这段代码在做什么：

```text
PR 到 main 时检查；
push 到 main 时检查；
也支持手动触发；
使用 Ubuntu runner；
检出代码；
安装 Node.js 20；
启用 npm 缓存；
打印 Node 和 npm 版本；
按锁文件安装依赖；
运行 lint、test、build。
```

关键逻辑是：

```text
触发条件服务于代码合并和主分支稳定；
执行环境明确指定；
依赖安装尽量可复现；
代码检查、测试和构建分成独立 step；
日志信息足够排查基础问题。
```

为什么这样写：

这个模板适合大多数刚接入 GitHub Actions 的前端项目。它不会过度复杂，但已经具备基本工程实践：

```text
不依赖本地环境；
不跳过依赖安装；
不把所有命令塞进一个 step；
不只在本地验证；
不等部署时才发现构建失败。
```

运行结果或预期现象：

```text
创建 Pull Request 后，CI 自动运行；
代码合并到 main 后，CI 再次运行；
手动触发时也能运行；
如果所有步骤成功，说明项目至少通过了基础质量检查；
如果失败，可以根据失败的 step 定位问题。
```

------

### 初学者如何逐步接入，而不是一次做到完美

刚开始使用 GitHub Actions 时，不建议一上来就追求完整流水线。

更好的方式是逐步接入。

第一步，只验证构建：

```yaml
steps:
  - uses: actions/checkout@v6
  - uses: actions/setup-node@v6
    with:
      node-version: 20
  - run: npm ci
  - run: npm run build
```

第二步，加入 lint：

```yaml
steps:
  - uses: actions/checkout@v6
  - uses: actions/setup-node@v6
    with:
      node-version: 20
  - run: npm ci
  - run: npm run lint
  - run: npm run build
```

第三步，加入测试：

```yaml
steps:
  - uses: actions/checkout@v6
  - uses: actions/setup-node@v6
    with:
      node-version: 20
  - run: npm ci
  - run: npm run lint
  - run: npm test
  - run: npm run build
```

第四步，再优化缓存、拆分 job、上传构建产物、自动部署。

这种方式更适合初学者，因为每次只引入一个变量。出了问题，也更容易知道是哪一步带来的。

------

### 本章小结

这一章我们把 GitHub Actions 用到了真实前端项目中。

现在你应该能理解：

```text
前端 CI 的核心目标是自动验证代码质量；
常见流程是 checkout、setup-node、install、lint、test、build；
npm 项目在 CI 中通常优先使用 npm ci；
pnpm 项目应使用 pnpm-lock.yaml 和 pnpm install --frozen-lockfile；
yarn 项目应使用 yarn.lock 和 yarn install --immutable；
CI 中不要运行长期不退出的 dev 命令；
workflow 中的命令必须和 package.json scripts 对应；
Node.js 版本、lockfile、环境变量都会影响 CI 是否成功。
```

这一章最重要的判断是：

```text
GitHub Actions 不是替你决定前端项目怎么构建；
它是把你项目中已经定义好的命令，放到干净、可复现的 runner 环境中自动执行。
```

到这里，我们已经能写出一个基础可用的前端 CI。

下一章会继续解决一个非常实际的问题：为什么每次 CI 都要重新安装依赖，为什么 workflow 有时很慢，以及如何使用缓存减少重复下载依赖的时间。

## 第 9 章：缓存、依赖和构建加速

### 为什么每次 CI 都像“重新开始”

上一章我们写出了一个基础前端 CI：

```yaml
name: Frontend CI

on:
  pull_request:
    branches:
      - main

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6

      - uses: actions/setup-node@v6
        with:
          node-version: 20

      - run: npm ci
      - run: npm run lint
      - run: npm test
      - run: npm run build
```

这个 workflow 是可以工作的，但你很快会发现一个问题：

```text
每次 CI 运行时，npm ci 都要重新下载依赖。
```

如果项目依赖很多，安装依赖可能会花很久。

原因和第 6 章讲过的 runner 有关：

```text
每次 job 运行时，通常可以把 runner 理解成一个新的、干净的执行环境。
```

也就是说，你本地电脑上的 `node_modules` 不会自动出现在 GitHub Actions 里；上一次 workflow 中下载过的依赖，也不能直接假设这一次还在。

所以每次运行 CI 都需要重新经历：

```text
检出代码
→ 准备 Node.js
→ 安装依赖
→ 运行检查
→ 构建项目
```

缓存要解决的问题就是：

> 不要每次都从零下载所有依赖，尽量复用之前运行中已经下载过的依赖数据。

但要注意，缓存不是跳过安装依赖，也不是把本地电脑的文件上传到 GitHub。它只是让安装过程可以更快地复用一部分历史下载结果。

GitHub 的依赖缓存文档说明，缓存命中时会把缓存内容恢复到指定路径；缓存未命中时，如果 job 成功完成，就会使用当前 key 自动创建新缓存。([GitHub Docs](https://docs.github.com/zh/actions/reference/workflows-and-actions/dependency-caching))

------

### 缓存到底缓存的是什么

很多初学者会以为：

```text
缓存依赖 = 缓存 node_modules
```

但在前端项目里，尤其使用 `actions/setup-node` 的缓存能力时，更准确的理解是：

```text
缓存的是包管理器的下载缓存数据，而不是 node_modules 本身。
```

`actions/setup-node` 的 README 明确说明，它支持缓存 npm、yarn、pnpm 的全局包数据，并且不缓存 `node_modules`。([GitHub](https://github.com/actions/setup-node))

这点非常重要。

以 npm 为例：

```text
node_modules：项目实际安装后的依赖目录
~/.npm：npm 下载依赖时使用的缓存目录
```

GitHub Actions 中启用 npm 缓存后，通常缓存的是类似 `~/.npm` 这样的 npm 缓存数据。

下一次执行：

```bash
npm ci
```

时，npm 仍然会重新安装 `node_modules`，但可以从缓存中读取已经下载过的包，减少网络下载时间。

所以正确理解是：

```text
没有缓存：npm ci 需要下载依赖并安装；
有缓存：npm ci 仍然会安装依赖，但下载过程可能明显更快。
```

这也是为什么加了缓存后，你仍然应该保留：

```yaml
- name: Install dependencies
  run: npm ci
```

不要以为有缓存就可以删除依赖安装步骤。

错误示例：

```yaml
steps:
  - uses: actions/checkout@v6

  - uses: actions/setup-node@v6
    with:
      node-version: 20
      cache: 'npm'

  - name: Build project
    run: npm run build
```

这个 workflow 缺少安装依赖步骤。

正确示例：

```yaml
steps:
  - uses: actions/checkout@v6

  - uses: actions/setup-node@v6
    with:
      node-version: 20
      cache: 'npm'

  - name: Install dependencies
    run: npm ci

  - name: Build project
    run: npm run build
```

这段代码的关键逻辑是：

```text
cache 让依赖下载更快；
npm ci 负责真正安装项目依赖；
两者不是替代关系，而是协作关系。
```

------

### 使用 `actions/setup-node` 开启 npm 缓存

对于普通 npm 前端项目，最简单的缓存方式是在 `actions/setup-node` 中加上：

```yaml
cache: 'npm'
```

完整示例：

```yaml
name: Frontend CI With npm Cache

on:
  pull_request:
    branches:
      - main

  push:
    branches:
      - main

  workflow_dispatch:

jobs:
  check:
    name: Lint, test and build
    runs-on: ubuntu-latest

    steps:
      - name: Check out repository code
        uses: actions/checkout@v6

      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: 20
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Run lint
        run: npm run lint

      - name: Run tests
        run: npm test

      - name: Build project
        run: npm run build
```

这段代码在做什么：

```text
当 PR、main 分支 push 或手动触发时运行 CI；
使用 Ubuntu runner；
检出仓库代码；
准备 Node.js 20；
启用 npm 依赖缓存；
按 package-lock.json 安装依赖；
运行 lint、test、build。
```

关键逻辑在这里：

```yaml
- name: Set up Node.js
  uses: actions/setup-node@v6
  with:
    node-version: 20
    cache: 'npm'
```

`actions/setup-node` 支持通过 `cache` 输入缓存 npm、yarn、pnpm 依赖数据；它默认会在仓库根目录查找依赖文件，例如 `package-lock.json` 或 `yarn.lock`，并使用依赖文件的 hash 作为缓存 key 的一部分。([GitHub](https://github.com/actions/setup-node))

为什么这样写：

因为 npm 项目的依赖版本主要由两个文件决定：

```text
package.json
package-lock.json
```

其中 `package-lock.json` 更精确地记录了实际安装的依赖版本。依赖没有变化时，缓存可以复用；依赖变化时，缓存 key 也会变化，从而生成新的缓存。

运行结果或预期现象：

```text
第一次运行时，通常缓存未命中；
npm ci 正常安装依赖；
job 成功完成后，GitHub Actions 保存缓存；
后续运行时，如果 lockfile 没变，缓存可能命中；
依赖安装速度可能变快。
```

初学者容易犯的错误是：启用了缓存，但没有提交 `package-lock.json`。

如果项目使用 npm，并且 workflow 中写了：

```yaml
cache: 'npm'
```

同时使用：

```bash
npm ci
```

就应该确保仓库中存在：

```text
package-lock.json
```

否则缓存 key 和依赖安装都可能出现问题。

------

### pnpm 项目中的缓存写法

如果项目使用 pnpm，通常会有：

```text
pnpm-lock.yaml
```

pnpm 项目的基础 CI 可以这样写：

```yaml
name: Frontend CI With pnpm Cache

on:
  pull_request:
    branches:
      - main

  workflow_dispatch:

jobs:
  check:
    runs-on: ubuntu-latest

    steps:
      - name: Check out repository code
        uses: actions/checkout@v6

      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: 20
          cache: 'pnpm'

      - name: Enable Corepack
        run: corepack enable

      - name: Install dependencies
        run: pnpm install --frozen-lockfile

      - name: Run lint
        run: pnpm run lint

      - name: Run tests
        run: pnpm test

      - name: Build project
        run: pnpm run build
```

这段代码在做什么：

```text
检出代码；
准备 Node.js；
启用 pnpm 缓存；
启用 Corepack；
使用 pnpm 按锁文件安装依赖；
运行 lint、test、build。
```

关键逻辑是：

```yaml
with:
  node-version: 20
  cache: 'pnpm'
```

以及：

```yaml
- name: Install dependencies
  run: pnpm install --frozen-lockfile
```

为什么这样写：

pnpm 项目应该使用 pnpm 的锁文件和安装命令。不要本地用 pnpm，CI 里却写 npm。

错误示例：

```yaml
- name: Install dependencies
  run: npm ci
```

如果项目使用 pnpm，更合理的是：

```yaml
- name: Enable Corepack
  run: corepack enable

- name: Install dependencies
  run: pnpm install --frozen-lockfile
```

运行结果或预期现象：

```text
第一次运行可能缓存未命中；
pnpm 正常安装依赖；
后续运行如果 pnpm-lock.yaml 没变，依赖安装可能更快。
```

初学者容易犯的错误是：

```text
忘记提交 pnpm-lock.yaml；
项目使用 pnpm，但 workflow 使用 npm ci；
没有启用 Corepack，导致 runner 中找不到合适的 pnpm；
多个 lockfile 同时存在，导致团队不知道该用哪个包管理器。
```

建议一个项目只保留一种包管理器对应的 lockfile：

```text
npm → package-lock.json
pnpm → pnpm-lock.yaml
yarn → yarn.lock
```

------

### yarn 项目中的缓存写法

如果项目使用 yarn，通常会有：

```text
yarn.lock
```

yarn 项目的基础 CI 可以这样写：

```yaml
name: Frontend CI With yarn Cache

on:
  pull_request:
    branches:
      - main

  workflow_dispatch:

jobs:
  check:
    runs-on: ubuntu-latest

    steps:
      - name: Check out repository code
        uses: actions/checkout@v6

      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: 20
          cache: 'yarn'

      - name: Enable Corepack
        run: corepack enable

      - name: Install dependencies
        run: yarn install --immutable

      - name: Run lint
        run: yarn lint

      - name: Run tests
        run: yarn test

      - name: Build project
        run: yarn build
```

这段代码在做什么：

```text
检出仓库代码；
准备 Node.js；
启用 yarn 缓存；
启用 Corepack；
按照 yarn.lock 安装依赖；
运行 lint、test、build。
```

关键逻辑是：

```yaml
cache: 'yarn'
```

以及：

```yaml
yarn install --immutable
```

为什么这样写：

CI 中不应该在安装依赖时悄悄修改 lockfile。`--immutable` 的思路就是：如果 lockfile 需要变化，就让 CI 失败，提醒开发者在本地更新并提交正确的 `yarn.lock`。

运行结果或预期现象：

```text
依赖文件没有变化时，缓存可能命中；
依赖安装速度可能更快；
如果 package.json 和 yarn.lock 不一致，安装步骤会失败；
开发者需要修复 lockfile 后重新提交。
```

初学者容易犯的错误是：

```text
本地使用 yarn；
CI 中复制了 npm 模板；
workflow 写了 npm ci；
但仓库里只有 yarn.lock。
```

CI 的包管理器要和项目保持一致。

------

### monorepo 中的 `cache-dependency-path`

有些项目不是简单的单前端仓库，而是 monorepo。

例如：

```text
my-repo/
  apps/
    web/
      package.json
      package-lock.json
  packages/
    ui/
      package.json
  package.json
```

如果 lockfile 不在仓库根目录，或者仓库里有多个 lockfile，就需要告诉 `setup-node` 应该根据哪个文件生成缓存 key。

这时可以使用：

```yaml
cache-dependency-path
```

`actions/setup-node` 文档说明，`cache-dependency-path` 用于指定依赖文件路径，例如 `package-lock.json`、`yarn.lock` 等；当依赖文件位于子目录或存在多个依赖文件时，可以使用它。([GitHub](https://github.com/actions/setup-node))

示例：

```yaml
name: Monorepo Frontend CI

on:
  pull_request:
    branches:
      - main

jobs:
  web:
    runs-on: ubuntu-latest

    defaults:
      run:
        working-directory: apps/web

    steps:
      - name: Check out repository code
        uses: actions/checkout@v6

      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: 20
          cache: 'npm'
          cache-dependency-path: apps/web/package-lock.json

      - name: Install dependencies
        run: npm ci

      - name: Build web app
        run: npm run build
```

这段代码在做什么：

```text
workflow 在仓库根目录启动；
默认把 run 命令的工作目录设置为 apps/web；
setup-node 根据 apps/web/package-lock.json 处理 npm 缓存；
然后在 apps/web 目录中安装依赖并构建项目。
```

关键逻辑有两处。

第一处：

```yaml
defaults:
  run:
    working-directory: apps/web
```

它表示后面的 `run` 命令默认在 `apps/web` 下执行。

第二处：

```yaml
cache-dependency-path: apps/web/package-lock.json
```

它表示缓存依赖时，使用 `apps/web/package-lock.json` 这个文件来判断依赖是否变化。

为什么这样写：

如果不写 `cache-dependency-path`，`setup-node` 默认可能会在仓库根目录寻找依赖文件。对于 monorepo，这可能不符合你的真实项目结构。

运行结果或预期现象：

```text
CI 会进入 apps/web 执行 npm ci 和 build；
缓存 key 会跟 apps/web/package-lock.json 相关；
web 应用依赖没变时，缓存更容易复用。
```

初学者容易犯的错误是：

```text
working-directory 指向 apps/web；
但 cache-dependency-path 仍然默认找根目录 lockfile；
或者 cache-dependency-path 写错路径，导致缓存无法按预期工作。
```

------

### 手动使用 `actions/cache`

多数前端项目用 `actions/setup-node` 的内置缓存就够了。

但有时你会看到更底层的写法：

```yaml
uses: actions/cache@v4
```

GitHub 的缓存文档说明，`actions/cache` 需要配置 `path` 和 `key`；`path` 表示要缓存或恢复的路径，`key` 表示保存和查找缓存时使用的键。([GitHub Docs](https://docs.github.com/zh/actions/reference/workflows-and-actions/dependency-caching))

一个 npm 示例：

```yaml
name: Manual Cache Demo

on:
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Check out repository code
        uses: actions/checkout@v6

      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: 20

      - name: Cache npm data
        uses: actions/cache@v4
        with:
          path: ~/.npm
          key: ${{ runner.os }}-npm-${{ hashFiles('package-lock.json') }}
          restore-keys: |
            ${{ runner.os }}-npm-

      - name: Install dependencies
        run: npm ci

      - name: Build project
        run: npm run build
```

这段代码在做什么：

```text
检出代码；
准备 Node.js；
使用 actions/cache 缓存 ~/.npm；
缓存 key 包含 runner 操作系统和 package-lock.json 的 hash；
安装依赖；
构建项目。
```

关键逻辑是：

```yaml
path: ~/.npm
key: ${{ runner.os }}-npm-${{ hashFiles('package-lock.json') }}
```

`hashFiles('package-lock.json')` 会根据 lockfile 内容生成 hash。GitHub 缓存文档也用 lockfile hash 作为示例，说明依赖文件变化时，key 会变化，从而创建新的缓存。([GitHub Docs](https://docs.github.com/zh/actions/reference/workflows-and-actions/dependency-caching))

为什么这样写：

缓存 key 应该反映依赖是否变化。

如果 `package-lock.json` 没变，说明依赖版本基本没变，可以尝试复用缓存。

如果 `package-lock.json` 变了，说明依赖可能变化，应生成新的缓存，避免复用过旧缓存。

运行结果或预期现象：

```text
第一次运行没有缓存，cache miss；
job 成功后保存 ~/.npm 缓存；
下一次运行如果 key 相同，cache hit；
npm ci 仍然执行，但下载依赖可能更快。
```

初学者现在不一定要手写 `actions/cache`。更推荐先使用：

```yaml
uses: actions/setup-node@v6
with:
  node-version: 20
  cache: 'npm'
```

等你需要缓存非 Node.js 依赖、特殊目录，或者做更细控制时，再学习 `actions/cache`。

------

### cache hit 和 cache miss

使用缓存时，经常会看到两个词：

| 术语       | 含义                   |
| ---------- | ---------------------- |
| cache hit  | 找到了完全匹配的缓存   |
| cache miss | 没有找到完全匹配的缓存 |

GitHub 文档说明，当 `key` 与现有缓存完全匹配时就是 cache hit；如果没有完全匹配，就是 cache miss，并且在 job 成功完成后会自动创建新缓存。([GitHub Docs](https://docs.github.com/zh/actions/reference/workflows-and-actions/dependency-caching))

可以这样理解：

```text
cache hit：之前存过一份可以用的缓存，这次拿来复用；
cache miss：没有找到合适缓存，这次正常执行，成功后保存新缓存。
```

第一次运行 CI 时，通常是 cache miss。

这很正常。

因为之前还没有任何缓存。

第二次运行时，如果这些条件没有变化：

```text
操作系统没变；
lockfile 没变；
缓存路径没变；
cache key 没变。
```

就更可能出现 cache hit。

如果你修改了依赖，例如执行：

```bash
npm install lodash
```

并提交了新的：

```text
package-lock.json
```

那么 lockfile hash 会变化，cache key 也会变化，下一次运行可能是 cache miss，然后生成新的缓存。

这不是坏事。

因为依赖变了，就应该重新生成缓存。

------

### `restore-keys`：找不到精确缓存时的备选方案

在手动使用 `actions/cache` 时，可以配置 `restore-keys`。

例如：

```yaml
- name: Cache npm data
  uses: actions/cache@v4
  with:
    path: ~/.npm
    key: ${{ runner.os }}-npm-${{ hashFiles('package-lock.json') }}
    restore-keys: |
      ${{ runner.os }}-npm-
```

这段代码在做什么：

```text
优先查找完整 key；
如果完整 key 没找到；
再尝试查找以 runner.os-npm- 开头的旧缓存。
```

GitHub 文档说明，如果没有命中完整 `key`，缓存 action 会按顺序搜索 `restore-keys`；如果找到部分匹配，会恢复最近创建的匹配缓存。([GitHub Docs](https://docs.github.com/zh/actions/reference/workflows-and-actions/dependency-caching))

关键逻辑是：

```yaml
restore-keys: |
  ${{ runner.os }}-npm-
```

为什么这样写：

假设你只是新增了一个小依赖，完整 key 因 lockfile 变化而无法命中。但旧缓存里仍然有大量相同依赖包。通过 `restore-keys`，CI 可以先恢复一份相近缓存，再下载差异部分。

这通常比完全从零下载更快。

但初学阶段不需要一上来就复杂配置多个 `restore-keys`。先掌握：

```text
key 用于精确匹配；
restore-keys 用于兜底匹配；
从具体到宽泛排列。
```

------

### 缓存失效的常见原因

如果你开启了缓存，但发现没有明显加速，可以从几个方向排查。

| 现象                 | 可能原因                                        |
| -------------------- | ----------------------------------------------- |
| 每次都是 cache miss  | lockfile 经常变化，或 key 写得太容易变化        |
| 缓存命中但安装仍然慢 | 缓存的是包管理器数据，不是 `node_modules`       |
| pnpm 缓存不生效      | 没有提交 `pnpm-lock.yaml`，或包管理器配置不一致 |
| monorepo 缓存不准    | 没有正确设置 `cache-dependency-path`            |
| 不同分支缓存表现不同 | 缓存查找有分支和 key 匹配规则                   |
| 缓存后仍然失败       | 缓存不能修复依赖或构建错误                      |

这里最容易误解的是：

```text
缓存命中 ≠ 不需要安装依赖。
```

即使缓存命中，仍然要执行：

```bash
npm ci
```

或者：

```bash
pnpm install --frozen-lockfile
```

或者：

```bash
yarn install --immutable
```

缓存只是让安装过程可以利用历史数据。

还有一种常见错误是 cache key 设计太宽泛。

例如：

```yaml
key: npm-cache
```

这个 key 永远不随 lockfile 变化。

问题是：

```text
依赖变了，缓存 key 仍然不变；
可能复用到不合适的旧缓存；
缓存更新也不清晰。
```

更推荐：

```yaml
key: ${{ runner.os }}-npm-${{ hashFiles('package-lock.json') }}
```

这样依赖文件变化时，缓存也会跟着变化。

------

### 缓存不应该保存敏感信息

缓存可以提升速度，但不能随便把任何目录都缓存起来。

GitHub 的缓存文档提醒，不建议把访问令牌、登录凭据等敏感信息存储在缓存路径中，因为有读取权限的人可能通过 Pull Request 访问缓存内容。([GitHub Docs](https://docs.github.com/zh/actions/reference/workflows-and-actions/dependency-caching))

所以不要缓存这类内容：

```text
.env
包含 token 的配置文件
私钥文件
部署凭据
云服务登录信息
```

错误示例：

```yaml
- uses: actions/cache@v4
  with:
    path: |
      ~/.npm
      .env
      secrets/
    key: unsafe-cache
```

问题是：

```text
.env 和 secrets/ 可能包含敏感信息；
缓存可能被不该访问的人间接读取；
这会带来安全风险。
```

正确思路是：

```text
缓存依赖下载数据；
不要缓存密钥、token、凭据；
敏感信息使用 GitHub Secrets 管理。
```

Secrets 会在后面的安全章节专门讲。

------

### 什么时候不应该过度使用缓存

缓存不是越多越好。

适合缓存的情况：

```text
依赖安装耗时明显；
项目依赖较多；
CI 频繁运行；
lockfile 相对稳定；
缓存配置简单清晰。
```

不适合过度缓存的情况：

```text
项目很小，依赖安装只需几秒；
缓存配置比安装过程还复杂；
缓存路径不清楚；
缓存中可能混入敏感文件；
缓存导致问题更难排查。
```

比如一个非常小的项目：

```text
npm ci 只需要 8 秒
```

这时为了节省几秒钟写一大段复杂缓存配置，可能并不值得。

更好的做法是：

```text
先写清晰正确的 CI；
观察耗时；
如果依赖安装确实慢，再加缓存；
优先使用 setup-node 内置缓存；
必要时再使用 actions/cache。
```

缓存优化应该建立在 workflow 已经稳定工作的基础上。

如果你的 CI 还经常因为依赖、脚本、环境变量失败，先不要急着优化缓存。应该先让流程稳定。

------

### 一个推荐的 npm CI 加缓存模板

对于普通 npm 前端项目，可以先使用下面这个模板：

```yaml
name: Frontend CI

on:
  pull_request:
    branches:
      - main

  push:
    branches:
      - main

  workflow_dispatch:

jobs:
  check:
    name: Lint, test and build
    runs-on: ubuntu-latest

    steps:
      - name: Check out repository code
        uses: actions/checkout@v6

      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: 20
          cache: 'npm'

      - name: Print environment info
        run: |
          node -v
          npm -v

      - name: Install dependencies
        run: npm ci

      - name: Run lint
        run: npm run lint

      - name: Run tests
        run: npm test

      - name: Build project
        run: npm run build
```

这段代码在做什么：

```text
为前端项目建立基础 CI；
通过 setup-node 准备 Node.js；
通过 cache: npm 启用依赖缓存；
使用 npm ci 按 lockfile 安装依赖；
运行 lint、test、build。
```

关键逻辑是：

```text
cache: npm 负责缓存 npm 下载数据；
npm ci 负责安装项目依赖；
package-lock.json 决定依赖版本；
lockfile 变化会影响缓存复用。
```

为什么这样写：

它足够简单，适合大多数入门项目；同时比完全不加缓存的版本更适合频繁运行的 CI。

运行结果或预期现象：

```text
第一次运行可能没有明显加速；
第二次及之后，如果依赖没变，安装步骤可能更快；
如果依赖变化，缓存可能重新生成；
无论是否缓存命中，lint、test、build 都应该正常运行。
```

初学者容易犯的错误是：

```text
以为缓存命中就可以跳过 npm ci；
以为 setup-node 会缓存 node_modules；
忘记提交 package-lock.json；
项目用 pnpm 或 yarn，却复制 npm 缓存模板；
缓存配置写得太复杂，反而难以排查。
```

------

### 本章小结

这一章我们学习了 GitHub Actions 中的依赖缓存和构建加速。

现在你应该能理解：

```text
runner 通常是干净环境，所以每次 CI 都需要安装依赖；
缓存可以复用包管理器下载数据，减少重复下载；
setup-node 支持 npm、pnpm、yarn 的依赖缓存；
setup-node 不缓存 node_modules；
cache: npm、cache: pnpm、cache: yarn 要和项目包管理器一致；
lockfile 是缓存判断依赖是否变化的重要依据；
monorepo 中可能需要 cache-dependency-path；
actions/cache 可以做更底层的手动缓存；
cache hit 表示命中缓存，cache miss 表示没有完全匹配的缓存；
缓存不能保存敏感信息；
缓存是优化手段，不是修复 CI 问题的手段。
```

这一章最重要的判断是：

```text
先保证 CI 正确稳定，再用缓存加速；
缓存依赖下载数据，不等于跳过依赖安装；
缓存配置应该跟 lockfile 和包管理器保持一致。
```

到这里，我们已经能写出一个比较完整的前端 CI：

```text
触发 workflow
→ 检出代码
→ 准备 Node.js
→ 恢复依赖缓存
→ 安装依赖
→ 运行 lint/test/build
→ 输出检查结果
```

下一章会进入另一个非常实用的场景：自动部署。我们会学习构建产物是什么，如何把前端项目部署到 GitHub Pages，以及部署到服务器或云平台时需要注意哪些基本问题。

## 第 10 章：自动部署：从构建到发布

### 从 CI 到 CD：检查通过之后还可以做什么

前面几章我们已经完成了一个比较完整的前端 CI 流程：

```text
push 或 pull_request 触发 workflow
→ 检出代码
→ 准备 Node.js
→ 安装依赖
→ 运行 lint
→ 运行测试
→ 构建项目
```

这个流程解决的是：

```text
代码是否可靠？
项目是否能正常构建？
这次修改是否适合合并？
```

但真实项目通常还会继续往后走一步：

```text
构建成功之后，把结果发布出去。
```

这一步就是部署。

如果说 CI 更关注“代码是否通过检查”，那么 CD 更关注“通过检查的代码如何发布到用户能访问的环境”。

对前端项目来说，自动部署经常做的是：

```text
构建出静态文件
→ 上传构建产物
→ 发布到 GitHub Pages、服务器或云平台
→ 得到一个可以访问的网站地址
```

这一章我们重点学习：

```text
构建产物是什么；
为什么部署应该放在构建之后；
如何部署到 GitHub Pages；
部署到服务器或云平台时大致是什么思路；
自动部署中有哪些安全注意事项。
```

------

### 构建产物是什么

前端项目开发时，我们通常写的是源码。

例如：

```text
src/App.tsx
src/components/Button.tsx
src/main.ts
public/logo.svg
vite.config.ts
package.json
```

但用户访问网站时，浏览器并不直接理解你的整个工程结构。项目通常需要经过构建工具处理，例如 Vite、Webpack、Rollup、Next.js、Nuxt 等。

以常见 Vite 项目为例，执行：

```bash
npm run build
```

通常会生成一个 `dist` 目录。Vite 官方部署文档也说明，默认情况下构建输出会进入 `dist` 文件夹，可以把这个目录部署到任意平台。([vitejs](https://vitejs.cn/vite5-cn/guide/static-deploy.html?utm_source=chatgpt.com))

构建前：

```text
your-project/
  src/
  public/
  package.json
  vite.config.ts
```

构建后：

```text
your-project/
  dist/
    index.html
    assets/
      index-xxxx.js
      index-xxxx.css
```

这个 `dist` 目录就是构建产物。

可以把它理解为：

> 构建产物是源码经过构建工具处理后，真正准备发布给用户访问的文件。

常见前端项目的构建产物目录可能不同：

| 项目 / 工具      | 常见构建产物目录       |
| ---------------- | ---------------------- |
| Vite             | `dist`                 |
| Vue CLI          | `dist`                 |
| Create React App | `build`                |
| Next.js 静态导出 | `out`                  |
| VitePress        | `docs/.vitepress/dist` |
| Astro            | `dist`                 |

所以部署前一定要先确认：

```text
你的项目构建命令是什么；
构建之后输出到哪个目录；
部署平台需要上传哪个目录。
```

初学者容易犯的错误是：把整个项目源码上传为网站。

例如把这些都部署出去：

```text
src/
node_modules/
package.json
vite.config.ts
```

这通常不是我们想要的结果。

大多数静态前端项目真正要部署的是：

```text
dist/
```

或者对应框架生成的构建输出目录。

------

### 自动部署解决什么问题

如果没有自动部署，前端发布流程可能是这样的：

```text
本地拉最新代码
→ 本地安装依赖
→ 本地运行 npm run build
→ 找到 dist 目录
→ 手动上传到服务器或平台
→ 手动检查页面是否正常
```

这套流程有几个问题：

```text
依赖本地环境；
容易忘记拉最新代码；
容易上传错目录；
容易漏掉构建步骤；
团队成员操作方式不一致；
出问题后很难追踪是谁在什么版本部署的。
```

使用 GitHub Actions 后，可以把它变成：

```text
push 到 main
→ 自动安装依赖
→ 自动运行检查
→ 自动构建
→ 自动上传构建产物
→ 自动部署到目标平台
```

这就是自动部署的价值。

它并不是为了“炫技”，而是为了让发布过程：

```text
更稳定；
更可追踪；
更少依赖人工操作；
更容易和代码版本对应；
更容易在团队中统一。
```

一个好的自动部署流程通常遵循这个顺序：

```text
先检查，再构建，最后部署。
```

不要一开始就直接部署。

不推荐：

```text
push 到 main
→ 直接部署
```

更推荐：

```text
push 到 main
→ 安装依赖
→ lint
→ test
→ build
→ deploy
```

原因是：

```text
部署应该发布通过检查的代码；
如果项目都无法构建成功，就不应该进入部署阶段。
```

------

### 部署到 GitHub Pages 的基本思路

GitHub Pages 是 GitHub 提供的静态站点托管能力。它适合部署：

```text
个人主页；
项目文档；
组件库文档；
前端 Demo；
静态博客；
Vite、React、Vue 构建出的静态站点。
```

如果你使用 GitHub Actions 自定义 workflow 部署 GitHub Pages，官方文档中给出的核心流程是：

```text
构建网站
→ 使用 upload-pages-artifact 上传 Pages artifact
→ 使用 deploy-pages 部署 artifact
```

GitHub Pages 自定义 workflow 文档说明，可以通过 GitHub Actions 构建 Pages 站点；`configure-pages` 支持 Pages 相关配置，`upload-pages-artifact` 用于打包并上传 artifact，`deploy-pages` 用于部署该 artifact。([GitHub Docs](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages))

一个典型部署流程可以分为两个 job：

```text
build job：安装依赖、构建项目、上传构建产物
deploy job：等待 build 成功后，把 artifact 发布到 GitHub Pages
```

为什么拆成两个 job？

因为职责更清楚：

| job      | 职责                     |
| -------- | ------------------------ |
| `build`  | 负责把源码变成可部署产物 |
| `deploy` | 负责把产物发布出去       |

这和前面第 5 章讲过的 `needs` 正好衔接起来：

```text
deploy 依赖 build；
build 成功后，deploy 才能运行。
```

------

### GitHub Pages 部署前的仓库设置

在写 workflow 之前，需要确认仓库的 Pages 来源。

通常路径是：

```text
进入 GitHub 仓库
→ Settings
→ Pages
→ Build and deployment
→ Source 选择 GitHub Actions
```

GitHub Pages 自定义 workflow 文档也提到，要使用自定义 workflow，需要先为当前仓库启用对应的 GitHub Pages 发布来源。([GitHub Docs](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages))

如果这一步没配置好，workflow 可能能构建成功，但部署阶段会失败，或者 Pages 页面不会按预期更新。

初学者可以先记住：

```text
workflow 负责构建和部署；
仓库 Settings 里的 Pages 配置负责告诉 GitHub Pages 使用 Actions 作为发布来源。
```

另外，GitHub Pages 更适合静态文件。

也就是说，最终部署出去的目录里一般应该有：

```text
index.html
assets/
```

如果你构建后的目录里没有 `index.html`，访问页面时很可能会出现 404 或空白页面。

------

### 示例：把 Vite 项目部署到 GitHub Pages

下面我们写一个比较完整的 Vite 前端项目部署示例。

假设项目满足这些条件：

```text
使用 npm；
Node.js 版本使用 20；
构建命令是 npm run build；
构建输出目录是 dist；
代码合并到 main 后自动部署；
也允许手动触发部署。
```

创建文件：

```text
.github/workflows/deploy-pages.yml
```

写入：

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches:
      - main

  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: true

jobs:
  build:
    name: Build site
    runs-on: ubuntu-latest

    steps:
      - name: Check out repository code
        uses: actions/checkout@v6

      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: 20
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Build project
        run: npm run build

      - name: Configure GitHub Pages
        uses: actions/configure-pages@v5

      - name: Upload GitHub Pages artifact
        uses: actions/upload-pages-artifact@v4
        with:
          path: dist

  deploy:
    name: Deploy site
    needs: build
    runs-on: ubuntu-latest

    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}

    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

这段代码在做什么：

```text
当 main 分支收到 push 时，自动运行部署流程；
也可以在 Actions 页面手动触发；
build job 负责检出代码、设置 Node.js、安装依赖、构建项目、上传 dist；
deploy job 等 build 成功后运行；
deploy job 使用 deploy-pages 把上传的 artifact 发布到 GitHub Pages。
```

关键逻辑分几块看。

**第一块：触发条件**

```yaml
on:
  push:
    branches:
      - main

  workflow_dispatch:
```

这表示：

```text
push 到 main 时自动部署；
需要时也可以手动部署。
```

为什么这样写：

部署通常不应该在每个 feature 分支都运行。对初学项目来说，先限制在 `main` 分支更安全。

**第二块：权限**

```yaml
permissions:
  contents: read
  pages: write
  id-token: write
```

这表示：

```text
允许读取仓库内容；
允许写入 GitHub Pages；
允许使用 OIDC token 完成 Pages 部署校验。
```

GitHub Pages 自定义 workflow 文档要求部署 job 至少具备 `pages: write` 和 `id-token: write` 权限；`actions/deploy-pages` 的 README 也强调部署 job 需要这些权限。([GitHub Docs](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages))

为什么这样写：

GitHub Actions 默认权限不应该过大。部署 Pages 需要什么权限，就明确授予什么权限。

**第三块：并发控制**

```yaml
concurrency:
  group: pages
  cancel-in-progress: true
```

这表示：

```text
同一时间尽量只保留一个 Pages 部署流程；
如果新的部署来了，可以取消还在进行中的旧部署。
```

为什么这样写：

假设你短时间连续 push 多次，可能触发多个部署。并发控制可以避免旧版本部署和新版本部署互相打架。

**第四块：build job**

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
```

`build` job 负责把源码变成可部署产物。

它的核心步骤是：

```yaml
- uses: actions/checkout@v6
- uses: actions/setup-node@v6
- run: npm ci
- run: npm run build
```

这部分和第 8、9 章的前端 CI 很像。

区别在于，构建成功后多了：

```yaml
- name: Configure GitHub Pages
  uses: actions/configure-pages@v5

- name: Upload GitHub Pages artifact
  uses: actions/upload-pages-artifact@v4
  with:
    path: dist
```

它表示：

```text
配置 Pages；
把 dist 目录作为 Pages artifact 上传。
```

GitHub Pages 文档中的示例也使用 `actions/configure-pages@v5`、`actions/upload-pages-artifact@v4` 和 `actions/deploy-pages@v4` 来连接构建与部署 job。([GitHub Docs](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages))

**第五块：deploy job**

```yaml
deploy:
  needs: build
```

这表示：

```text
deploy 必须等待 build 成功。
```

如果构建失败，就不会部署。

这正是我们希望看到的行为：

```text
构建失败 → 不发布；
构建成功 → 才发布。
```

部署步骤是：

```yaml
- name: Deploy to GitHub Pages
  id: deployment
  uses: actions/deploy-pages@v4
```

`actions/deploy-pages` 的 README 说明，它用于把此前上传的 Pages artifact 部署到 GitHub Pages，并且推荐在专门的 deploy job 中使用。([GitHub](https://github.com/actions/deploy-pages))

运行结果或预期现象：

```text
push 到 main 后，Actions 页面出现 Deploy to GitHub Pages；
build job 成功后，deploy job 开始；
deploy 成功后，environment URL 会显示 Pages 地址；
打开该地址可以看到部署后的网站。
```

初学者容易犯的错误：

```text
Pages 设置里没有选择 GitHub Actions；
构建产物不是 dist，却写了 path: dist；
build 失败了还以为是 deploy 问题；
没有配置 pages: write 和 id-token: write；
deploy 没写 needs: build，导致部署 job 找不到 artifact；
Vite 项目部署到子路径时没有配置 base。
```

------

### Vite 项目的 `base` 路径问题

部署到 GitHub Pages 时，Vite 项目经常遇到一个经典问题：

```text
部署成功了；
页面能打开；
但 CSS、JS 加载失败；
页面一片空白。
```

一个常见原因是资源路径不对。

如果你的 GitHub Pages 地址是用户站点，例如：

```text
https://<USERNAME>.github.io/
```

通常可以使用默认 `base: '/'`。

但如果你的项目部署到仓库子路径，例如：

```text
https://<USERNAME>.github.io/<REPO>/
```

Vite 官方部署文档说明，此时应该把 `base` 设置为 `'/<REPO>/'`。([vitejs](https://vite.dev/guide/static-deploy?utm_source=chatgpt.com))

例如仓库名是：

```text
github-actions-demo
```

那么可以在 `vite.config.ts` 中写：

```ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  base: '/github-actions-demo/',
  plugins: [react()],
})
```

这段代码在做什么：

```text
告诉 Vite，构建后的静态资源会部署在 /github-actions-demo/ 这个子路径下；
生成 HTML 时，JS 和 CSS 的引用路径会带上正确前缀。
```

关键逻辑是：

```ts
base: '/github-actions-demo/'
```

为什么这样写：

GitHub Pages 的项目站点通常不是部署在域名根路径，而是在仓库名对应的子路径下。如果构建产物仍然假设资源从 `/assets/...` 加载，浏览器就可能请求错误地址。

预期现象：

```text
部署后访问 https://<USERNAME>.github.io/github-actions-demo/；
页面正常显示；
浏览器 Network 中 JS、CSS 资源能正常加载。
```

初学者容易犯的错误：

```text
base 写成 'github-actions-demo'，缺少前后斜杠；
仓库名改了，但 base 没同步；
用户站点和项目站点混淆；
部署成功后只看 Actions 绿色对勾，没有打开页面检查资源是否加载。
```

正确写法通常是：

```ts
base: '/github-actions-demo/'
```

不是：

```ts
base: 'github-actions-demo'
```

------

### 把 CI 和部署合在一起，还是分开写

现在你可能会问：

```text
我已经有 frontend-ci.yml 了，还需要单独写 deploy-pages.yml 吗？
```

两种方式都可以。

**方式一：CI 和部署写在同一个 workflow**

例如：

```text
lint
→ test
→ build
→ deploy
```

优点是：

```text
流程完整；
依赖关系清晰；
一次运行中能看到从检查到部署的全过程。
```

缺点是：

```text
文件可能变长；
CI 和部署触发条件可能不完全一样；
部署失败和普通检查失败混在一起。
```

**方式二：CI 和部署分成两个 workflow**

例如：

```text
frontend-ci.yml：PR 和 push 时检查
deploy-pages.yml：main 分支 push 时部署
```

优点是：

```text
职责更清楚；
PR 检查和正式部署分开；
更适合团队项目逐步维护。
```

缺点是：

```text
需要维护两个 workflow 文件；
初学者可能一开始觉得文件变多。
```

对于初学者，我建议：

```text
先单独写 frontend-ci.yml，确保检查流程稳定；
再单独写 deploy-pages.yml，处理部署；
等熟悉后，再根据团队习惯合并或拆分。
```

不要一开始就把所有复杂逻辑塞进一个文件。

------

### 部署到服务器的大致思路

GitHub Pages 适合静态站点，但真实项目也可能部署到自己的服务器。

例如：

```text
一台 Linux 服务器；
Nginx 托管前端静态文件；
构建产物上传到 /var/www/my-site；
用户访问域名时由 Nginx 返回 index.html 和 assets。
```

这种部署流程大致是：

```text
GitHub Actions 构建项目
→ 得到 dist 目录
→ 使用 SSH 或 rsync 上传到服务器
→ 服务器上的 Nginx 提供静态资源访问
```

一个概念化流程可以这样表示：

```text
build job:
  npm ci
  npm run build

deploy job:
  连接服务器
  上传 dist
  重启或刷新服务
```

这类部署通常会涉及敏感信息：

```text
服务器地址；
SSH 私钥；
登录用户名；
部署目录；
云服务 token。
```

这些都不应该明文写进 workflow。

错误示例：

```yaml
- name: Deploy
  run: |
    ssh root@1.2.3.4
```

更糟糕的是把密码、私钥直接写进文件：

```yaml
env:
  SERVER_PASSWORD: "my-password"
```

这是非常危险的，因为 workflow 文件会提交到仓库。

正确思路是：

```text
敏感值放到 GitHub Secrets；
workflow 中通过 secrets 读取；
部署 job 尽量只在 main 分支或手动触发时运行；
生产部署最好配合 environment 审批。
```

服务器部署涉及安全和权限，本章只建立思路。下一章会专门讲 Secrets、变量与权限控制。

------

### 部署到云平台的大致思路

除了 GitHub Pages 和自己的服务器，前端项目还经常部署到云平台。

例如：

```text
Vercel；
Netlify；
Cloudflare Pages；
AWS S3 + CloudFront；
Azure Static Web Apps；
Firebase Hosting。
```

它们的流程大体类似：

```text
安装依赖
→ 构建项目
→ 使用平台提供的 CLI 或 action
→ 上传构建产物
→ 平台生成访问地址
```

例如概念上可能是：

```yaml
- name: Build project
  run: npm run build

- name: Deploy to cloud platform
  run: some-cloud-cli deploy dist
```

或者：

```yaml
- name: Deploy to cloud platform
  uses: some-cloud-provider/deploy-action@v1
  with:
    path: dist
```

这里要回到第 7 章的判断：

```text
如果部署平台有官方 action，可以优先考虑官方 action；
如果平台推荐 CLI，也可以用 run 执行 CLI；
涉及 token 和密钥时，要认真阅读官方文档和权限要求。
```

不同云平台的细节差异很大，所以不要机械套用 GitHub Pages 的写法。

GitHub 官方的部署文档也提醒，部署 workflow 可以通过不同事件触发，可以使用 environments 控制部署规则和密钥访问，也可以通过并发控制限制同时部署数量。([githubdocs.cn](https://githubdocs.cn/en/actions/use-cases-and-examples/deploying/deploying-with-github-actions?utm_source=chatgpt.com))

------

### 使用 environment 表示部署环境

部署时经常会区分不同环境：

```text
development：开发环境
staging：预发布环境
production：生产环境
```

GitHub Actions 提供了 environment 的概念，用来描述部署目标。官方文档说明，environment 可以表示 `production`、`staging`、`development` 这类部署目标；workflow 部署到某个 environment 后，该环境会显示在仓库页面上，并且可以结合审批、分支限制、环境密钥等能力使用。([GitHub Docs](https://docs.github.com/en/actions/concepts/workflows-and-actions/deployment-environments))

在 GitHub Pages 示例中，我们写过：

```yaml
environment:
  name: github-pages
  url: ${{ steps.deployment.outputs.page_url }}
```

这表示：

```text
这个 deploy job 部署到 github-pages 环境；
部署完成后的 URL 来自 deployment step 的输出。
```

如果是生产环境部署，也可能写成：

```yaml
environment:
  name: production
  url: https://example.com
```

这段配置在做什么：

```text
告诉 GitHub Actions：这个 job 是一次 production 部署；
GitHub 可以在部署记录中展示它；
如果 production 环境配置了审批规则，需要审批通过后 job 才会继续。
```

GitHub 的部署保护规则支持要求人工审批、等待时间、限制哪些分支或标签可以部署到某个环境。([GitHub Docs](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments))

这对团队项目非常有用。

例如：

```text
main 分支 push 后可以自动部署 staging；
production 部署必须手动触发；
production 环境需要负责人审批；
只有 main 或 release 分支能部署 production。
```

初学阶段不必马上配置复杂审批，但要先知道：

> environment 不是普通字符串，它可以成为部署权限、安全和审计的一部分。

------

### 自动部署中的安全注意事项

自动部署比普通 CI 更敏感。

因为 CI 多数时候只是检查代码，而部署会影响真实环境。

所以部署 workflow 要更加谨慎。

**第一，不要在 Pull Request 中直接部署生产环境。**

尤其是开源仓库，如果对外部贡献者的 PR 自动执行部署流程，会带来很高风险。

更合理的做法是：

```text
PR：只运行 lint、test、build；
main push：部署测试环境或 GitHub Pages；
生产部署：手动触发或需要审批。
```

**第二，不要把密钥写进 workflow。**

错误示例：

```yaml
env:
  DEPLOY_TOKEN: "abc123"
```

正确思路：

```yaml
env:
  DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

Secrets 下一章会系统讲，这里先记住：

```text
密钥不进代码仓库；
workflow 中只引用 secrets；
能不用长期密钥就不要用长期密钥；
权限尽量最小化。
```

**第三，部署权限要尽量小。**

比如 GitHub Pages 示例中，我们显式写了：

```yaml
permissions:
  contents: read
  pages: write
  id-token: write
```

而不是给一个过大的默认权限。

这符合最小权限原则：

```text
只给 workflow 完成任务所需的权限。
```

**第四，部署要能追踪。**

建议保持：

```text
清晰的 workflow 名称；
清晰的 job 名称；
部署环境 environment；
部署触发来源；
部署 commit；
部署日志。
```

当线上出问题时，你需要能回答：

```text
哪一次 workflow 部署的？
部署的是哪个 commit？
部署人是谁？
部署到哪个环境？
部署时有没有报错？
```

这就是自动部署比手动上传更可靠的地方。

------

### 常见部署问题与排查方向

**问题一：Actions 显示成功，但页面没有更新。**

可能原因：

```text
浏览器缓存；
GitHub Pages 生效有延迟；
访问的不是正确 URL；
部署到了错误分支或错误环境；
构建产物内容没有变化。
```

排查方式：

```text
打开 deploy job 日志；
确认 page_url；
确认 Upload artifact 上传的是正确目录；
下载 artifact 看里面是否是新内容；
清理浏览器缓存或换无痕窗口访问。
```

**问题二：部署后页面空白。**

可能原因：

```text
静态资源路径错误；
Vite base 没配置；
构建产物缺少 assets；
访问路径和项目部署路径不一致。
```

如果是 Vite 部署到仓库子路径，优先检查：

```ts
base: '/<REPO>/'
```

**问题三：deploy job 找不到 artifact。**

可能原因：

```text
build job 没有上传 artifact；
upload-pages-artifact 的 path 写错；
deploy job 没有 needs: build；
build job 失败了，deploy 却仍然尝试运行。
```

正确关系应该是：

```yaml
deploy:
  needs: build
```

并且 build 中应该有：

```yaml
- uses: actions/upload-pages-artifact@v4
  with:
    path: dist
```

**问题四：权限不足。**

可能原因：

```text
没有配置 pages: write；
没有配置 id-token: write；
仓库 Pages 设置没有选择 GitHub Actions；
environment 或分支保护规则限制了部署。
```

检查：

```yaml
permissions:
  contents: read
  pages: write
  id-token: write
```

**问题五：构建失败，但误以为是部署失败。**

排查时不要只看 workflow 最终失败状态，要点进具体 job。

如果失败发生在：

```text
npm ci
npm run build
```

那是构建阶段问题。

如果失败发生在：

```text
actions/deploy-pages
```

才更可能是部署阶段问题。

------

### 一个更适合初学者的部署演进路线

不要一上来就做复杂生产部署。

建议按这个顺序来：

**第一步：只做 CI。**

```text
install
→ lint
→ test
→ build
```

目标是让项目能在 GitHub Actions 中稳定构建。

**第二步：上传构建产物。**

```yaml
- name: Upload build artifact
  uses: actions/upload-artifact@v4
  with:
    name: frontend-dist
    path: dist
```

目标是确认构建输出目录正确。

**第三步：部署到 GitHub Pages。**

```text
build
→ upload-pages-artifact
→ deploy-pages
```

目标是完成一个低风险静态站点部署。

**第四步：再考虑服务器或云平台部署。**

```text
引入 Secrets；
配置环境；
限制部署分支；
加入审批；
控制并发；
记录部署历史。
```

这样学习会更稳。

不要在还没理解 CI、artifact、Secrets 的情况下，直接上生产服务器自动部署。

------

### 本章小结

这一章我们从 CI 走到了自动部署。

现在你应该能理解：

```text
部署是把构建后的产物发布到用户可以访问的环境；
前端项目通常部署的是 dist、build、out 这类构建产物目录；
自动部署可以减少手动操作和人为错误；
GitHub Pages 适合部署静态站点、文档、Demo 和博客；
GitHub Pages 的 Actions 部署通常包括 configure-pages、upload-pages-artifact、deploy-pages；
deploy job 应该依赖 build job；
部署需要明确 permissions、environment 和构建产物路径；
Vite 项目部署到仓库子路径时要注意 base；
服务器和云平台部署通常会涉及 Secrets、token、SSH 或平台 CLI；
生产部署要特别注意权限、审批和安全。
```

这一章最重要的判断是：

```text
不要把部署理解成“再跑一条命令”；
部署是 CI 之后的发布阶段，它需要正确的构建产物、合适的权限、明确的环境和可追踪的流程。
```

到这里，我们已经可以从代码提交一路走到静态站点发布：

```text
push 到 main
→ 安装依赖
→ 检查代码
→ 构建项目
→ 上传构建产物
→ 部署到 GitHub Pages
→ 获得访问地址
```

下一章会专门处理自动部署中最关键也最容易出问题的一块：Secrets、变量与权限控制。我们会讲清楚为什么不能把密钥写进代码，GitHub Secrets 如何使用，普通环境变量和 Secrets 有什么区别，以及 `GITHUB_TOKEN` 和最小权限原则应该如何理解。

## 第 11 章：Secrets、变量与权限控制

### 为什么这一章很重要

前面一章我们已经把前端项目部署到了 GitHub Pages。部署流程中出现了一些明显比普通 CI 更敏感的内容：

```text
部署权限；
访问 token；
服务器地址；
SSH 私钥；
云平台凭据；
生产环境配置；
GitHub Pages 写入权限。
```

在只做 CI 时，workflow 通常只是执行：

```bash
npm ci
npm run lint
npm test
npm run build
```

这些命令主要验证项目是否可靠。

但进入部署、发布、上传产物、调用 GitHub API、访问云平台之后，workflow 就可能接触到敏感信息和写入权限。

这一章要解决的问题是：

```text
哪些信息可以直接写在 workflow 中；
哪些信息必须放进 Secrets；
普通变量和 Secrets 有什么区别；
GITHUB_TOKEN 是什么；
permissions 应该如何配置；
为什么要遵守最小权限原则。
```

可以先记住一句话：

> CI 让自动化流程跑起来，Secrets 和权限控制让自动化流程安全地跑起来。

------

### 普通变量和敏感信息不要混在一起

在 GitHub Actions 中，有些值只是普通配置。

比如：

```text
Node.js 版本；
部署目录名；
构建输出目录；
API 基础路径；
是否开启调试模式；
部署环境名称。
```

这些信息通常不一定敏感，可以用普通变量或 `env` 配置。

例如：

```yaml
name: Variable Demo

on: workflow_dispatch

env:
  NODE_VERSION: 20
  BUILD_DIR: dist

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Print variables
        run: |
          echo "Node version: $NODE_VERSION"
          echo "Build directory: $BUILD_DIR"
```

这段代码在做什么：

```text
在 workflow 顶层定义 NODE_VERSION 和 BUILD_DIR；
后续 step 中可以通过 shell 环境变量读取它们；
打印出 Node.js 版本和构建目录。
```

GitHub 文档说明，可以在 workflow 文件中使用 `env` 为单个 workflow 设置自定义环境变量，GitHub 也会为每次 workflow run 设置默认变量。([GitHub Docs](https://docs.github.com/actions/learn-github-actions/variables?utm_source=chatgpt.com))

但有些值是敏感信息，不能明文写进 workflow。

例如：

```text
服务器密码；
SSH 私钥；
云平台访问 token；
npm 发布 token；
数据库密码；
第三方服务 API key；
生产环境 webhook secret。
```

这些信息应该放进 GitHub Secrets，而不是直接写进 YAML 文件。GitHub 文档将 Secrets 描述为可在组织、仓库或仓库环境中创建并用于 GitHub Actions workflow 的敏感变量。([GitHub Docs](https://docs.github.com/en/actions/concepts/security/secrets?utm_source=chatgpt.com))

错误示例：

```yaml
env:
  DEPLOY_TOKEN: "abc123-my-real-token"
```

这个写法的问题是：

```text
token 会进入代码仓库；
别人能从提交历史中看到；
即使之后删除，也可能已经泄露；
如果仓库是公开的，风险更高。
```

正确思路是：

```yaml
env:
  DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

这里的 `DEPLOY_TOKEN` 真实值不写在 workflow 文件里，而是存放在 GitHub Secrets 中。

------

### Secrets 是什么

Secrets 可以理解为：

> GitHub 帮你保存的敏感配置，workflow 运行时可以按需读取，但不会直接暴露在仓库代码中。

GitHub Actions 支持在仓库、环境和组织级别创建 Secrets；workflow 只有在你显式引用某个 secret 时才能读取它。([GitHub Docs](https://docs.github.com/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets?utm_source=chatgpt.com))

常见 Secrets 示例：

| Secret 名称            | 可能用途                 |
| ---------------------- | ------------------------ |
| `NPM_TOKEN`            | 发布 npm 包              |
| `DEPLOY_TOKEN`         | 部署到云平台             |
| `SSH_PRIVATE_KEY`      | 通过 SSH 部署到服务器    |
| `SERVER_HOST`          | 服务器地址，如果不想公开 |
| `CLOUDFLARE_API_TOKEN` | 调用 Cloudflare API      |
| `VERCEL_TOKEN`         | 部署到 Vercel            |
| `DOCKERHUB_TOKEN`      | 发布 Docker 镜像         |

在 workflow 中读取 secret 的基本语法是：

```yaml
${{ secrets.SECRET_NAME }}
```

例如：

```yaml
name: Secret Demo

on: workflow_dispatch

jobs:
  show-secret-usage:
    runs-on: ubuntu-latest
    steps:
      - name: Use secret safely
        run: echo "Using deploy token"
        env:
          DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

这段代码在做什么：

```text
从 GitHub Secrets 中读取 DEPLOY_TOKEN；
把它注入到当前 step 的环境变量中；
step 执行时可以通过 DEPLOY_TOKEN 使用它。
```

关键逻辑是：

```yaml
env:
  DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

为什么这样写：

这样可以避免把真实 token 明文写进仓库。workflow 文件中只保留引用方式，真实值由 GitHub Secrets 管理。

但注意，不要故意打印 secret：

```yaml
- name: Bad example
  run: echo "$DEPLOY_TOKEN"
  env:
    DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

GitHub 会尝试在日志中屏蔽 secret，但这不代表你可以随意打印敏感信息。GitHub 的 Secrets 参考文档也提醒，为了确保日志脱敏正确，不建议把结构化数据作为 secret 值。([GitHub Docs](https://docs.github.com/en/actions/reference/security/secrets?utm_source=chatgpt.com))

更安全的写法是只把 secret 传给真正需要它的命令：

```yaml
- name: Deploy
  run: some-deploy-cli deploy
  env:
    DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

------

### 如何创建 Repository Secret

最常见的入门方式是在仓库级别创建 Secret。

操作路径通常是：

```text
进入 GitHub 仓库
→ Settings
→ Secrets and variables
→ Actions
→ Secrets
→ New repository secret
```

然后填写：

```text
Name：例如 DEPLOY_TOKEN
Secret：真实 token 值
```

GitHub 文档中也说明，可以在仓库的 Settings 中进入 “Secrets and variables” 的 Actions 页面，然后在 Secrets 选项卡中新建 repository secret。([GitHub Docs](https://docs.github.com/zh/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets?utm_source=chatgpt.com))

创建后，workflow 中可以这样引用：

```yaml
env:
  DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

完整示例：

```yaml
name: Use Repository Secret

on: workflow_dispatch

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Deploy with token
        run: |
          echo "Start deploying..."
          some-deploy-cli deploy
        env:
          DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

这段代码在做什么：

```text
手动触发 deploy job；
从仓库 Secrets 中读取 DEPLOY_TOKEN；
部署命令运行时可以使用这个环境变量。
```

关键逻辑是：

```text
Secret 存在 GitHub 仓库设置中；
workflow 中只写 secrets.DEPLOY_TOKEN；
运行时才把它注入到 step 环境里。
```

初学者容易犯的错误是 Secret 名称不一致。

比如 GitHub 页面里创建的是：

```text
DEPLOY_TOKEN
```

但 workflow 中写成：

```yaml
${{ secrets.DEPLOY_TOEKN }}
```

拼写错了，读取到的就不是你想要的 secret。

建议 Secret 命名使用大写字母和下划线：

```text
NPM_TOKEN
DEPLOY_TOKEN
SSH_PRIVATE_KEY
SERVER_HOST
```

GitHub Secrets 参考文档也规定，secret 名称只能包含字母、数字或下划线，不能包含空格，也不能以 `GITHUB_` 前缀开头。([GitHub Docs](https://docs.github.com/en/actions/reference/security/secrets?utm_source=chatgpt.com))

------

### Repository Secrets、Environment Secrets、Organization Secrets

GitHub Actions 中常见的 Secrets 有三个层级：

| 类型                | 中文理解      | 适合场景                 |
| ------------------- | ------------- | ------------------------ |
| Repository Secret   | 仓库级 Secret | 单个仓库使用             |
| Environment Secret  | 环境级 Secret | 不同部署环境使用不同密钥 |
| Organization Secret | 组织级 Secret | 多个仓库共享             |

GitHub 文档说明，可以在 repository、environment 和 organization 级别创建 Secrets；组织级 secret 还可以通过访问策略限制哪些仓库可用。([GitHub Docs](https://docs.github.com/zh/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets?utm_source=chatgpt.com))

**Repository Secret**

适合一个仓库独立使用：

```text
某个前端项目的 DEPLOY_TOKEN；
某个文档站点的 API_TOKEN；
某个 npm 包的 NPM_TOKEN。
```

**Environment Secret**

适合不同环境使用不同值：

```text
staging 环境使用 STAGING_DEPLOY_TOKEN；
production 环境使用 PRODUCTION_DEPLOY_TOKEN；
或者两个环境都叫 DEPLOY_TOKEN，但值不同。
```

例如：

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment:
      name: production
    steps:
      - name: Deploy
        run: some-deploy-cli deploy
        env:
          DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

这段代码在做什么：

```text
deploy job 指定部署到 production environment；
如果 production 环境中配置了 DEPLOY_TOKEN；
workflow 会读取该环境对应的 secret。
```

Environment 不只是一个名字。GitHub 文档说明，environments 可以表示 production、staging、development 等部署目标，并且可以结合环境密钥、审批和部署保护规则使用。([GitHub Docs](https://docs.github.com/actions/reference/environments?utm_source=chatgpt.com))

**Organization Secret**

适合组织内多个仓库共享：

```text
多个仓库共用同一个内部部署平台 token；
多个服务共用同一个扫描工具 token；
组织统一管理的云服务凭据。
```

但组织级 secret 要更谨慎，因为影响范围更大。能只给少数仓库用，就不要开放给所有仓库。

------

### 普通变量、Repository Variables 和 Secrets 的区别

除了 Secrets，GitHub Actions 还有变量。

变量适合保存非敏感配置，例如：

```text
默认 Node.js 版本；
部署区域；
构建目录；
非敏感 API 地址；
项目名称；
默认环境名称。
```

GitHub 文档说明，GitHub 会设置默认变量，也支持你创建自定义变量；自定义变量可以用于单个 workflow，也可以在多个 workflow 中使用。([GitHub Docs](https://docs.github.com/actions/learn-github-actions/variables?utm_source=chatgpt.com))

一个简单对比：

| 类型      | 适合保存                            | 是否敏感         |
| --------- | ----------------------------------- | ---------------- |
| `env`     | 当前 workflow 或 job 的普通环境变量 | 不建议放敏感信息 |
| `vars`    | 仓库、组织、环境级普通配置变量      | 不放敏感信息     |
| `secrets` | token、密码、私钥等敏感信息         | 用来放敏感信息   |

例如，普通变量可以这样用：

```yaml
name: Vars Demo

on: workflow_dispatch

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Print config
        run: echo "Build directory is ${{ vars.BUILD_DIR }}"
```

如果你在仓库变量中配置了：

```text
BUILD_DIR=dist
```

那么 workflow 可以通过：

```yaml
${{ vars.BUILD_DIR }}
```

读取它。

而敏感值应该通过：

```yaml
${{ secrets.DEPLOY_TOKEN }}
```

读取。

不要把 token 放进 `vars`。

错误示例：

```yaml
run: echo "Token is ${{ vars.DEPLOY_TOKEN }}"
```

更合理的是：

```yaml
env:
  DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

可以用一个简单标准判断：

```text
别人看到也没关系：可以考虑变量；
别人看到会造成风险：必须用 Secret。
```

------

### 在 workflow 中使用 `env`

`env` 可以出现在不同层级。

**workflow 顶层：**

```yaml
name: Env Demo

on: workflow_dispatch

env:
  NODE_VERSION: 20

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Node version is $NODE_VERSION"
```

这个变量对整个 workflow 中的 job 和 step 可用。

**job 层级：**

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    env:
      BUILD_DIR: dist
    steps:
      - run: echo "Build directory is $BUILD_DIR"
```

这个变量主要对当前 job 可用。

**step 层级：**

```yaml
steps:
  - name: Build
    run: npm run build
    env:
      VITE_API_BASE_URL: https://api.example.com
```

这个变量只给当前 step 使用。

为什么要区分层级？

因为变量应该尽量放在最小需要范围。

例如，只有构建步骤需要：

```text
VITE_API_BASE_URL
```

那就可以只放在 build step 中：

```yaml
- name: Build project
  run: npm run build
  env:
    VITE_API_BASE_URL: https://api.example.com
```

不一定要放在 workflow 顶层。

这样做的好处是：

```text
变量影响范围更小；
排查时更容易知道变量在哪里生效；
敏感信息更不容易被无关步骤接触。
```

------

### 前端项目中的环境变量示例

前端项目经常会在构建时读取环境变量。

以 Vite 为例，客户端可暴露变量通常会使用 `VITE_` 前缀。假设项目构建时需要：

```text
VITE_API_BASE_URL
```

workflow 可以这样写：

```yaml
name: Frontend Build With Env

on:
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Check out repository code
        uses: actions/checkout@v6

      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: 20
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Build project
        run: npm run build
        env:
          VITE_API_BASE_URL: https://api.example.com
```

这段代码在做什么：

```text
构建项目时，为 npm run build 提供 VITE_API_BASE_URL；
构建工具可以读取这个值；
最终生成的前端代码会按这个 API 地址工作。
```

关键逻辑是：

```yaml
env:
  VITE_API_BASE_URL: https://api.example.com
```

为什么这样写：

本地 `.env` 文件通常不会提交到仓库。CI 中如果构建需要某个环境变量，就要显式提供。

但这里有一个非常重要的提醒：

> 前端构建时注入到客户端代码中的变量，最终可能被用户在浏览器里看到。

所以不要把真正的密钥作为前端环境变量注入。

错误示例：

```yaml
env:
  VITE_SECRET_TOKEN: ${{ secrets.SECRET_TOKEN }}
```

如果构建工具把这个值打包进前端 JS，用户可能通过浏览器看到它。

正确思路是：

```text
前端可以拿公开 API 地址；
前端不应该拿数据库密码、服务端私钥、云平台 token；
真正敏感的操作应该放在服务端。
```

------

### `GITHUB_TOKEN` 是什么

除了你自己创建的 Secrets，GitHub Actions 还有一个很特殊的 token：

```text
GITHUB_TOKEN
```

GitHub 文档说明，每个 workflow job 开始时，GitHub 会自动创建一个唯一的 `GITHUB_TOKEN` secret，workflow 可以使用它进行身份验证。([GitHub Docs](https://docs.github.com/actions/concepts/security/github_token?utm_source=chatgpt.com))

可以把它理解为：

> GitHub 自动为当前 workflow job 准备的临时访问令牌。

它常用于：

```text
读取仓库内容；
创建 release；
给 issue 添加评论；
推送生成文件；
部署 GitHub Pages；
调用 GitHub API；
发布 package。
```

在 workflow 中可以这样使用：

```yaml
env:
  GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

或者某些 action 会自动使用它。GitHub 安全文档也提醒，action 可以通过 `github.token` context 访问 `GITHUB_TOKEN`，所以应该确保它只有完成任务所需的最小权限。([GitHub Docs](https://docs.github.com/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions?learn=getting_started&utm_source=chatgpt.com))

初学者需要特别注意：

```text
GITHUB_TOKEN 不是你手动创建的 Secret；
它由 GitHub 自动生成；
它的权限可以通过 permissions 配置；
不要默认认为它什么都能做；
也不要默认给它过大权限。
```

------

### 使用 `permissions` 控制 `GITHUB_TOKEN` 权限

前面部署 GitHub Pages 时，我们写过：

```yaml
permissions:
  contents: read
  pages: write
  id-token: write
```

这就是在配置当前 workflow 中 `GITHUB_TOKEN` 的权限。

GitHub 文档说明，可以通过 `permissions` 修改授予 `GITHUB_TOKEN` 的默认权限；安全建议是给 `GITHUB_TOKEN` 最小必要权限，例如默认只给 repository contents 读权限，需要时再为具体 job 提升权限。([GitHub Docs](https://docs.github.com/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions?learn=getting_started&utm_source=chatgpt.com))

一个普通 CI workflow 通常只需要读取代码：

```yaml
name: Frontend CI

on:
  pull_request:
    branches:
      - main

permissions:
  contents: read

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6

      - uses: actions/setup-node@v6
        with:
          node-version: 20
          cache: 'npm'

      - run: npm ci
      - run: npm run build
```

这段代码在做什么：

```text
限制 workflow 的 token 只具备读取仓库内容的权限；
然后执行普通前端构建检查。
```

关键逻辑是：

```yaml
permissions:
  contents: read
```

为什么这样写：

普通 CI 不需要写 issue、不需要发布包、不需要部署、不需要改仓库内容。只给读权限更安全。

部署 GitHub Pages 时，则需要更多权限：

```yaml
permissions:
  contents: read
  pages: write
  id-token: write
```

这段配置的含义是：

```text
contents: read：读取仓库代码；
pages: write：写入 GitHub Pages 部署；
id-token: write：用于身份令牌相关能力。
```

GitHub Pages 自定义 workflow 文档也要求 Pages 部署相关 workflow 具备 `pages: write` 和 `id-token: write` 权限。([GitHub Docs](https://docs.github.com/actions/reference/environments?utm_source=chatgpt.com))

------

### workflow 级权限和 job 级权限

`permissions` 可以写在 workflow 顶层，也可以写在 job 里。

**workflow 顶层：**

```yaml
permissions:
  contents: read
```

表示整个 workflow 默认使用这个权限。

**job 层级：**

```yaml
jobs:
  deploy:
    permissions:
      contents: read
      pages: write
      id-token: write
```

表示只给这个 job 这些权限。

对部署 workflow 来说，更细的做法是：

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches:
      - main

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - run: echo "Build site"

  deploy:
    needs: build
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pages: write
      id-token: write
    steps:
      - run: echo "Deploy site"
```

这段代码在做什么：

```text
workflow 默认只有 contents: read；
build job 不需要部署权限；
deploy job 需要部署，所以单独提升 pages 和 id-token 权限。
```

关键逻辑是：

```yaml
deploy:
  permissions:
    contents: read
    pages: write
    id-token: write
```

为什么这样写：

不是每个 job 都需要部署权限。

例如：

```text
build job：只需要读代码；
test job：只需要读代码；
deploy job：才需要写入部署环境。
```

这就是最小权限原则：

> 哪个 job 需要什么权限，就只给它什么权限。

------

### 最小权限原则

最小权限原则可以简单理解为：

```text
不要为了省事给 workflow 过大的权限；
只授予完成当前任务所必需的权限。
```

为什么重要？

因为 GitHub Actions 会执行代码。

如果某个 workflow 运行了不可信代码，或者某个第三方 action 出现安全问题，而 workflow 又拥有过大的 token 权限，风险就会被放大。

GitHub 的安全加固文档提醒，第三方 action 可能访问仓库中的机密并使用 `GITHUB_TOKEN` 写入仓库，因此应确保 `GITHUB_TOKEN` 被授予最小必要权限。([GitHub Docs](https://docs.github.com/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions?learn=getting_started&utm_source=chatgpt.com))

可以用几个例子理解。

**普通 CI：**

```yaml
permissions:
  contents: read
```

因为它只需要读取代码。

**GitHub Pages 部署：**

```yaml
permissions:
  contents: read
  pages: write
  id-token: write
```

因为它需要读取代码并写入 Pages。

**发布 npm 包：**

可能需要：

```text
读取仓库；
读取 npm token；
调用 npm publish。
```

这里重点不是记住每种权限，而是形成习惯：

```text
先问：这个 workflow 到底要做什么？
再问：完成这件事需要什么最小权限？
最后才写 permissions。
```

不要图方便写一个过大的配置。

------

### Secrets 在 Pull Request 中的安全边界

Pull Request 是 GitHub Actions 安全中非常重要的场景。

如果仓库是公开的，外部贡献者也可能提交 PR。此时如果 workflow 能随意读取 Secrets，就会有风险。

GitHub 的 Secrets 使用文档说明，除 `GITHUB_TOKEN` 外，当 workflow 从 forked repository 触发时，Secrets 不会传递给 runner。([GitHub Docs](https://docs.github.com/zh/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets?utm_source=chatgpt.com))

这意味着：

```text
不要期望外部 fork PR 能读取你的部署 token；
不要在不可信 PR 中执行生产部署；
不要把 secrets 暴露给来自未知代码的 workflow。
```

一个更安全的设计是：

```text
pull_request：只运行 lint、test、build；
push 到 main：部署测试站点或 GitHub Pages；
workflow_dispatch + environment approval：部署生产环境。
```

错误思路：

```text
任何 PR 都自动部署生产环境。
```

正确思路：

```text
PR 只检查；
合并后再部署；
生产环境部署需要更严格控制。
```

这也是为什么前面我们多次建议：

```yaml
on:
  pull_request:
    branches:
      - main
```

用于检查，而不是直接部署。

------

### 使用 Environment 保护生产部署

如果项目有生产环境，可以考虑使用 GitHub Environments。

例如：

```yaml
jobs:
  deploy-production:
    runs-on: ubuntu-latest

    environment:
      name: production
      url: https://example.com

    steps:
      - name: Deploy
        run: some-deploy-cli deploy
        env:
          DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

这段代码在做什么：

```text
声明这个 job 部署到 production 环境；
可以使用 production 环境下配置的 secrets；
GitHub 会记录这次部署和环境信息。
```

GitHub Environments 支持部署保护规则，例如 required reviewers、等待时间、限制可部署分支或标签等。([GitHub Docs](https://docs.github.com/actions/reference/environments?utm_source=chatgpt.com))

这对生产环境很有价值。

例如你可以设计：

```text
staging：main 分支自动部署；
production：必须手动触发；
production：必须经过负责人审批；
production：只允许 main 或 release 分支部署。
```

初学阶段不需要马上配置复杂审批，但要理解：

> Environment 可以把部署环境、环境级 Secrets、审批规则和部署记录连接起来。

这比单纯在 workflow 里写一个 `DEPLOY_TOKEN` 更适合团队项目。

------

### Secret 使用中的常见错误

**错误一：把密钥直接写进 workflow。**

错误示例：

```yaml
env:
  NPM_TOKEN: "npm_xxx_real_token"
```

正确写法：

```yaml
env:
  NPM_TOKEN: ${{ secrets.NPM_TOKEN }}
```

**错误二：在日志中打印 Secret。**

错误示例：

```yaml
- run: echo "$NPM_TOKEN"
  env:
    NPM_TOKEN: ${{ secrets.NPM_TOKEN }}
```

正确做法：

```yaml
- run: npm publish
  env:
    NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }}
```

只把 secret 传给真正需要的命令。

**错误三：Secret 名称写错。**

GitHub 中创建的是：

```text
DEPLOY_TOKEN
```

workflow 中写成：

```yaml
${{ secrets.DEPLOYTOKEN }}
```

这会导致读取不到正确值。

**错误四：把普通变量和 Secret 混用。**

错误示例：

```yaml
${{ vars.NPM_TOKEN }}
```

token 应该放到 `secrets`，不是 `vars`。

**错误五：把前端可见变量当成安全密钥。**

错误示例：

```yaml
env:
  VITE_ADMIN_TOKEN: ${{ secrets.ADMIN_TOKEN }}
```

如果这个值被打包进前端产物，就可能被浏览器用户看到。

正确思路：

```text
前端只放公开配置；
敏感操作放在服务端；
真正的 token 不打包进浏览器代码。
```

------

### 权限配置中的常见错误

**错误一：普通 CI 给了过大权限。**

不推荐：

```yaml
permissions: write-all
```

更推荐：

```yaml
permissions:
  contents: read
```

普通 lint、test、build 通常只需要读代码。

**错误二：部署缺少必要权限。**

GitHub Pages 部署如果缺少：

```yaml
pages: write
id-token: write
```

就可能部署失败。GitHub Pages 部署文档要求部署 job 具备这些权限。([GitHub Docs](https://docs.github.com/actions/reference/environments?utm_source=chatgpt.com))

**错误三：把部署权限放在整个 workflow 顶层。**

如果只有 deploy job 需要写权限，可以考虑只在 deploy job 中配置：

```yaml
jobs:
  deploy:
    permissions:
      contents: read
      pages: write
      id-token: write
```

这样 build、test 等 job 不会拥有不必要的部署权限。

**错误四：以为 `GITHUB_TOKEN` 永远权限足够。**

`GITHUB_TOKEN` 的权限受仓库设置和 workflow 中 `permissions` 配置影响。GitHub 文档说明，可以配置 `GITHUB_TOKEN` 的权限，让它具备所需访问能力。([GitHub Docs](https://docs.github.com/actions/writing-workflows/choosing-what-your-workflow-does/controlling-permissions-for-github_token?utm_source=chatgpt.com))

所以如果某个 action 报权限不足，不要只看 action 本身，也要检查：

```text
workflow 的 permissions；
job 的 permissions；
仓库 Actions 设置；
分支保护或 environment 规则。
```

------

### 一个完整示例：安全一点的 GitHub Pages 部署

把前面内容组合起来，一个更清晰的 GitHub Pages 部署 workflow 可以写成这样：

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches:
      - main

  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: pages
  cancel-in-progress: true

jobs:
  build:
    name: Build site
    runs-on: ubuntu-latest

    steps:
      - name: Check out repository code
        uses: actions/checkout@v6

      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: 20
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Build project
        run: npm run build
        env:
          VITE_API_BASE_URL: ${{ vars.VITE_API_BASE_URL }}

      - name: Upload GitHub Pages artifact
        uses: actions/upload-pages-artifact@v4
        with:
          path: dist

  deploy:
    name: Deploy site
    needs: build
    runs-on: ubuntu-latest

    permissions:
      contents: read
      pages: write
      id-token: write

    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}

    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

这段代码在做什么：

```text
push 到 main 或手动触发时运行；
workflow 默认只有 contents: read；
build job 负责检出、安装依赖、构建和上传 Pages artifact；
构建时读取普通变量 VITE_API_BASE_URL；
deploy job 等 build 成功后运行；
deploy job 单独获得 pages: write 和 id-token: write 权限；
deploy job 发布到 github-pages environment。
```

关键逻辑是：

```yaml
permissions:
  contents: read
```

先把全局权限限制为读。

然后在 deploy job 中单独提升：

```yaml
permissions:
  contents: read
  pages: write
  id-token: write
```

为什么这样写：

```text
build job 不需要部署权限；
deploy job 才需要写入 Pages；
普通配置用 vars；
敏感信息才用 secrets；
部署环境用 environment 记录。
```

运行结果或预期现象：

```text
build 成功后上传 dist；
deploy 成功后 GitHub Pages 更新；
环境中显示部署 URL；
如果权限不足，失败点通常出现在 deploy-pages step；
如果构建变量缺失，失败点通常出现在 npm run build。
```

初学者容易犯的错误：

```text
把 VITE_API_BASE_URL 放到 secrets，但它其实是公开配置；
把真正的 token 放到 vars；
把 pages 权限放给整个 workflow；
没有设置 environment；
没有区分 build 失败和 deploy 失败；
把生产 token 注入到前端构建产物。
```

------

### 本章小结

这一章我们学习了 GitHub Actions 中非常关键的安全基础：Secrets、变量和权限控制。

现在你应该能理解：

```text
普通配置可以用 env 或 vars；
敏感信息应该用 secrets；
Secrets 可以存在仓库、环境或组织级别；
workflow 中通过 ${{ secrets.NAME }} 引用 Secret；
不要把密钥写进 YAML 文件；
不要故意在日志中打印 Secret；
前端构建变量不等于安全密钥，打包进浏览器的值可能被用户看到；
GITHUB_TOKEN 是 GitHub 为 workflow job 自动生成的临时 token；
permissions 用来控制 GITHUB_TOKEN 权限；
普通 CI 通常只需要 contents: read；
部署 job 才需要更高权限；
生产部署可以使用 environment、环境级 Secrets 和审批规则保护。
```

这一章最重要的判断是：

```text
变量解决配置问题；
Secrets 解决敏感信息存储问题；
permissions 解决 workflow 能做什么的问题。
```

到这里，我们的 GitHub Actions 学习路线已经从基础 CI 进入到了安全部署：

```text
代码提交
→ 自动检查
→ 构建产物
→ 自动部署
→ 使用 Secrets 保护敏感信息
→ 使用 permissions 控制访问权限
```

下一章会集中进入常见错误、误区与排查方法。我们会把前面章节中零散提到的问题系统整理起来，包括 YAML 缩进错误、workflow 没触发、依赖安装失败、本地能跑但 CI 失败、Secret 读取不到、部署权限不足等。

## 第 12 章：常见错误、误区与排查方法

### 先建立排查思路：不要一上来就乱改

前面我们已经完成了从基础 CI 到自动部署的完整路径：

```text
触发 workflow
→ 检出代码
→ 准备 runner 和 Node.js
→ 安装依赖
→ 运行 lint/test/build
→ 上传构建产物
→ 部署
→ 使用 Secrets 和 permissions 控制安全
```

到这一章，我们换一个角度：当它不工作时，应该怎么排查？

初学者最容易犯的错误是看到红色叉号后立刻乱改 YAML。更好的做法是先判断问题发生在哪一层。

可以按这个顺序排查：

```text
1. workflow 有没有被触发？
2. workflow 文件有没有被 GitHub 识别？
3. job 有没有开始运行？
4. 失败发生在哪个 step？
5. 是命令失败、环境问题、依赖问题，还是权限问题？
6. 失败日志中第一条真正的 error 是什么？
```

GitHub 官方也提供了专门的 workflow 排查入口，可以通过失败的 workflow run、job 和 step 日志定位问题；所以排错时不要只看最外层的失败状态，要进入具体 job 和具体 step。([GitHub Docs](https://docs.github.com/actions/monitoring-and-troubleshooting-workflows/troubleshooting-workflows/about-troubleshooting-workflows?utm_source=chatgpt.com))

可以把 GitHub Actions 排查理解成“分层定位”：

| 层级   | 常见问题                                           |
| ------ | -------------------------------------------------- |
| 文件层 | 文件位置错误、后缀错误、YAML 语法错误              |
| 触发层 | `on` 条件不匹配、分支或路径过滤不匹配              |
| 环境层 | runner 系统不同、Node.js 版本不同、缺少工具        |
| 依赖层 | lockfile 缺失、包管理器混用、依赖安装失败          |
| 脚本层 | `package.json` 没有对应脚本、测试进入 watch 模式   |
| 安全层 | Secret 读不到、`GITHUB_TOKEN` 权限不足             |
| 部署层 | 构建产物路径错误、Pages 权限不足、环境保护规则限制 |

排查时不要先问“GitHub Actions 为什么坏了”，而是问：

> 它到底失败在自动化流程的哪一步？

------

### 问题一：workflow 文件没有被识别

GitHub Actions 的 workflow 文件必须使用 YAML 语法，并且文件后缀应为 `.yml` 或 `.yaml`；workflow 本质上是由一个或多个 job 组成的自动化流程。([GitHub Docs](https://docs.github.com/actions/reference/workflows-and-actions/workflow-syntax?utm_source=chatgpt.com))

常见正确路径是：

```text
.github/workflows/frontend-ci.yml
```

错误路径示例：

```text
.github/workflow/frontend-ci.yml
.github/actions/frontend-ci.yml
workflows/frontend-ci.yml
frontend-ci.yml
```

这些文件即使写得再正确，也可能不会被 GitHub 当作 workflow 文件识别。

正确目录结构应该是：

```text
your-project/
  .github/
    workflows/
      frontend-ci.yml
  package.json
  src/
```

这段结构在做什么：

```text
.github/workflows 是 GitHub Actions 约定的 workflow 文件目录；
frontend-ci.yml 是一个具体的 workflow 文件；
GitHub 会扫描这个目录下的 YAML workflow 文件。
```

关键逻辑是：

```text
位置正确，GitHub 才能识别 workflow；
内容正确但位置错误，workflow 仍然不会运行。
```

为什么这样写：

GitHub Actions 不是扫描整个仓库里的所有 YAML 文件，而是根据约定目录读取 workflow 配置。

预期现象是：

```text
文件 push 到 GitHub 后；
进入仓库 Actions 页面；
能看到 frontend-ci 这个 workflow 或对应 name 名称。
```

初学者容易犯的错误是：

```text
少写 workflows 里的 s；
忘记 .github 前面的点；
文件只在本地创建了，没有 git push；
文件后缀写成 .txt 或 .json；
把 workflow 文件放到项目根目录。
```

------

### 问题二：YAML 缩进或语法错误

GitHub Actions 的 workflow 使用 YAML。YAML 最大的特点是：缩进代表层级。

错误示例：

```yaml
name: Bad CI

on: push

jobs:
check:
runs-on: ubuntu-latest
steps:
- run: echo "Hello"
```

这段代码想做什么：

```text
想定义一个 push 时触发的 workflow；
里面有一个 check job；
在 Ubuntu runner 上执行 echo 命令。
```

但它的问题是：

```text
jobs、check、runs-on、steps 之间没有正确缩进；
GitHub Actions 无法正确理解层级关系。
```

正确写法：

```yaml
name: Good CI

on: push

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Hello"
```

这段代码在做什么：

```text
当 push 事件发生时；
运行 Good CI workflow；
创建 check job；
在 ubuntu-latest runner 上执行 echo "Hello"。
```

关键逻辑是：

```text
jobs 下面是 check；
check 下面是 runs-on 和 steps；
steps 下面是一条条 step。
```

为什么这样写：

YAML 不使用大括号来表示层级，而是使用缩进。缩进错了，GitHub Actions 看到的结构就不是你想表达的结构。

预期现象是：

```text
workflow 可以被 GitHub 识别；
push 后 job 正常运行；
日志中输出 Hello。
```

初学者容易犯的错误是：

```text
用 Tab 缩进；
不同层级缩进混乱；
冒号漏写；
把数组项 - 写到错误层级；
复制代码时空格被破坏。
```

建议统一使用两个空格缩进，不要使用 Tab。

------

### 问题三：workflow 没有被触发

workflow 文件被识别了，但你 push 代码后没有运行，这通常是触发条件不匹配。

先看一个示例：

```yaml
name: Main CI

on:
  push:
    branches:
      - main

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Run CI"
```

这段代码在做什么：

```text
只有当代码 push 到 main 分支时；
才会触发 Main CI workflow；
然后运行 check job。
```

关键逻辑是：

```yaml
on:
  push:
    branches:
      - main
```

这里不是监听所有 push，而是监听：

```text
push 事件，并且目标分支是 main。
```

如果你实际 push 到：

```text
feature/login
```

workflow 不运行是正常的。

为什么这样写：

分支过滤可以避免每个临时分支都运行完整流程，但它也会让初学者误以为 workflow “坏了”。GitHub Actions 的触发条件可以按事件、分支、路径等进行配置；如果条件不匹配，workflow 就不会启动。([GitHub Docs](https://docs.github.com/actions/how-tos/write-workflows/choose-when-workflows-run/trigger-a-workflow?utm_source=chatgpt.com))

预期现象是：

```text
push 到 main：workflow 运行；
push 到 feature/login：workflow 不运行。
```

初学者容易犯的错误是：

```text
写了 branches: main，但实际推送到 master；
写了 paths 过滤，但本次没有改匹配路径；
写了 pull_request，但自己只是 push，没有创建 PR；
写了 workflow_dispatch，但不知道要去 Actions 页面手动点 Run workflow。
```

排查清单：

```text
确认当前事件是 push、pull_request 还是 workflow_dispatch；
确认分支名是否匹配；
确认路径过滤是否匹配；
确认 workflow 文件已经存在于目标分支；
确认仓库 Actions 没有被禁用。
```

------

### 问题四：`paths` 过滤导致 workflow 没运行

路径过滤是一个很实用但也很容易误解的配置。

示例：

```yaml
name: Frontend CI

on:
  push:
    paths:
      - 'frontend/**'

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Frontend changed"
```

这段代码在做什么：

```text
只有当 push 中包含 frontend/ 目录下的文件变化时；
workflow 才会运行。
```

关键逻辑是：

```yaml
paths:
  - 'frontend/**'
```

它表示只关心：

```text
frontend/ 目录及其子目录下的变更。
```

为什么这样写：

monorepo 或多项目仓库中，路径过滤可以减少不必要的 CI 运行。

预期现象：

| 本次修改                | 是否触发 |
| ----------------------- | -------- |
| `frontend/src/App.tsx`  | 触发     |
| `frontend/package.json` | 触发     |
| `docs/README.md`        | 不触发   |
| `backend/server.js`     | 不触发   |

初学者容易犯的错误是：只修改了文档，却期待前端 CI 运行。

例如本次只改了：

```text
README.md
```

但 workflow 写了：

```yaml
paths:
  - 'frontend/**'
```

那么它不运行是符合预期的。

排查时可以先临时简化触发条件：

```yaml
on: push
```

如果这样能运行，说明问题大概率在 `branches` 或 `paths` 过滤条件上。

------

### 问题五：依赖安装失败

前端 CI 最常见失败点之一是依赖安装。

比如：

```yaml
- name: Install dependencies
  run: npm ci
```

这段代码在做什么：

```text
按照 package-lock.json 干净安装项目依赖；
适合在 CI 环境中使用。
```

但它可能失败，常见原因包括：

```text
没有提交 package-lock.json；
package.json 和 package-lock.json 不一致；
项目实际使用 pnpm 或 yarn，却写了 npm ci；
私有包需要 token，但 workflow 没有配置；
Node.js 版本不满足依赖要求。
```

正确的 npm 项目写法通常是：

```yaml
steps:
  - name: Check out repository code
    uses: actions/checkout@v6

  - name: Set up Node.js
    uses: actions/setup-node@v6
    with:
      node-version: 20
      cache: 'npm'

  - name: Install dependencies
    run: npm ci
```

这段代码在做什么：

```text
先检出仓库代码；
再准备 Node.js 20；
启用 npm 缓存；
最后使用 npm ci 安装依赖。
```

关键逻辑是：

```text
npm ci 依赖 package-lock.json；
setup-node 负责准备 Node.js；
cache 只是加速下载，不替代安装。
```

为什么这样写：

GitHub 官方 Node.js 指南也展示了使用 GitHub Actions 构建和测试 Node.js 项目的流程，核心仍然是先准备运行环境，再安装依赖并运行项目命令。([GitHub Docs](https://docs.github.com/actions/language-and-framework-guides/using-nodejs-with-github-actions?utm_source=chatgpt.com))

预期现象是：

```text
checkout 成功；
Node.js 版本符合预期；
npm ci 成功；
后续 lint、test、build 才能继续。
```

初学者容易犯的错误是：

```text
本地用 pnpm，CI 写 npm ci；
忘记提交 lockfile；
以为 cache: npm 会自动安装 node_modules；
本地能 npm install，CI 的 npm ci 却失败，就误以为 GitHub Actions 有问题。
```

如果项目使用 pnpm，应该改成：

```yaml
- name: Enable Corepack
  run: corepack enable

- name: Install dependencies
  run: pnpm install --frozen-lockfile
```

如果项目使用 yarn，应该改成：

```yaml
- name: Enable Corepack
  run: corepack enable

- name: Install dependencies
  run: yarn install --immutable
```

------

### 问题六：本地能跑，CI 里失败

这是最经典的问题。

本地成功，只说明：

```text
你的本地环境可以运行。
```

CI 成功，才更能说明：

```text
项目能在干净、可复现的远程环境中运行。
```

常见差异包括：

| 差异                    | 可能造成的问题                  |
| ----------------------- | ------------------------------- |
| Node.js 版本不同        | 构建工具或依赖不兼容            |
| 操作系统不同            | 文件路径、大小写、命令差异      |
| 缺少本地 `.env`         | 构建时报环境变量缺失            |
| 未提交文件              | CI 找不到本地存在但未提交的文件 |
| 全局依赖差异            | 本地全局有命令，CI 没有         |
| lockfile 不一致         | CI 安装依赖失败                 |
| 测试命令进入 watch 模式 | workflow 一直不结束             |

可以加一个诊断 step：

```yaml
name: Debug CI Environment

on: workflow_dispatch

jobs:
  debug:
    runs-on: ubuntu-latest
    steps:
      - name: Check out repository code
        uses: actions/checkout@v6

      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: 20

      - name: Print environment info
        run: |
          echo "Runner OS: $RUNNER_OS"
          echo "Current directory:"
          pwd
          echo "Files:"
          ls -la
          echo "Node version:"
          node -v
          echo "npm version:"
          npm -v
```

这段代码在做什么：

```text
手动触发一个调试 workflow；
检出仓库代码；
准备 Node.js；
打印 runner 系统、当前目录、文件列表、Node.js 和 npm 版本。
```

关键逻辑是：

```text
先看 CI 实际运行环境；
再判断它和本地环境有什么差异。
```

为什么这样写：

排查环境问题时，不要凭感觉猜。把版本、目录、文件打印出来，很多问题会立刻变清楚。

预期现象是：

```text
日志中看到 Runner OS；
看到当前工作目录；
看到仓库文件；
看到 Node.js 和 npm 版本。
```

初学者容易犯的错误是：

```text
失败后直接改构建配置；
不看日志；
不确认 Node.js 版本；
不确认文件是否已经提交；
不确认 CI 当前目录是不是项目目录。
```

------

### 问题七：找不到 `package.json`

如果日志里出现类似：

```text
npm ERR! enoent Could not read package.json
```

通常说明当前目录下没有 `package.json`。

常见原因有两个。

第一，没有 checkout：

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Install dependencies
        run: npm ci
```

这段代码的问题是：

```text
runner 启动了；
但仓库代码没有检出；
当前目录没有项目文件。
```

正确写法：

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Check out repository code
        uses: actions/checkout@v6

      - name: Install dependencies
        run: npm ci
```

第二，项目在子目录中。

例如：

```text
repo/
  apps/
    web/
      package.json
```

但 workflow 在仓库根目录执行：

```yaml
- run: npm ci
```

这会找不到根目录的 `package.json`。

正确写法之一是使用 `working-directory`：

```yaml
jobs:
  build:
    runs-on: ubuntu-latest

    defaults:
      run:
        working-directory: apps/web

    steps:
      - name: Check out repository code
        uses: actions/checkout@v6

      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: 20

      - name: Install dependencies
        run: npm ci

      - name: Build project
        run: npm run build
```

这段代码在做什么：

```text
检出整个仓库；
把后续 run 命令的默认执行目录设置为 apps/web；
在 apps/web 中安装依赖并构建项目。
```

关键逻辑是：

```yaml
defaults:
  run:
    working-directory: apps/web
```

为什么这样写：

`npm ci` 会在当前目录寻找 `package.json` 和 lockfile。项目不在根目录时，就要明确告诉 workflow 到哪里执行命令。

预期现象是：

```text
npm ci 在 apps/web 中执行；
能找到 apps/web/package.json；
构建命令也在 apps/web 中执行。
```

初学者容易犯的错误是：

```text
只设置了 cache-dependency-path，却没有设置 working-directory；
或者设置了 working-directory，但 checkout 之后没有确认目录结构。
```

------

### 问题八：测试命令一直卡住

有些测试命令适合本地开发，但不适合 CI。

错误示例：

```json
{
  "scripts": {
    "test": "vitest"
  }
}
```

如果这个命令进入 watch 模式，它可能一直等待文件变化，导致 workflow 长时间不结束。

更适合 CI 的写法：

```json
{
  "scripts": {
    "test": "vitest run"
  }
}
```

workflow 中写：

```yaml
- name: Run tests
  run: npm test
```

这段配置在做什么：

```text
workflow 执行 npm test；
npm test 对应 package.json 中的 vitest run；
测试执行一次后退出。
```

关键逻辑是：

```text
CI 命令应该能执行完成并返回退出状态；
不应该像本地 dev server 一样一直运行。
```

为什么这样写：

GitHub Actions 需要根据命令退出码判断 step 成功或失败。如果命令一直不退出，workflow 就会一直等待。

预期现象是：

```text
测试运行；
输出测试结果；
命令退出；
step 成功或失败。
```

初学者容易犯的错误是：

```text
把 npm run dev 放进 CI；
测试默认进入 watch；
命令等待人工输入；
启动服务后没有结束条件。
```

------

### 问题九：Secret 读取不到

如果 workflow 中使用：

```yaml
env:
  DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

但部署命令报 token 缺失，常见原因包括：

```text
仓库中没有创建 DEPLOY_TOKEN；
Secret 名称拼写不一致；
Secret 创建在 environment 中，但 job 没有指定 environment；
workflow 来自 fork PR，不能读取对应 Secrets；
使用 vars 读取了本该放在 secrets 的值。
```

GitHub 文档说明，Secrets 可以创建在仓库、环境和组织级别；同时，除 `GITHUB_TOKEN` 外，从 fork 仓库触发的 workflow 不会获得 Secrets。([GitHub Docs](https://docs.github.com/actions/security-guides/using-secrets-in-github-actions?utm_source=chatgpt.com))

错误示例：

```yaml
env:
  DEPLOY_TOKEN: ${{ vars.DEPLOY_TOKEN }}
```

如果 `DEPLOY_TOKEN` 是敏感 token，就不应该放在 `vars` 中。

正确示例：

```yaml
- name: Deploy
  run: some-deploy-cli deploy
  env:
    DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

这段代码在做什么：

```text
从 GitHub Secrets 中读取 DEPLOY_TOKEN；
只把它注入到 Deploy 这个 step；
部署命令在运行时可以使用该环境变量。
```

关键逻辑是：

```text
敏感信息放 secrets；
只在需要的 step 中注入；
不要打印 token。
```

为什么这样写：

这样可以避免密钥进入仓库代码，同时缩小 secret 的使用范围。

预期现象是：

```text
部署命令能读取 DEPLOY_TOKEN；
日志中不应该出现 token 原文；
如果 Secret 缺失，部署命令会报认证失败或 token 为空。
```

初学者容易犯的错误是：

```text
Secret 名字写错；
以为 fork PR 可以读取部署 token；
把 secret echo 到日志；
把前端可见变量误当成安全 secret。
```

------

### 问题十：`GITHUB_TOKEN` 权限不足

如果某个 step 要写入仓库、创建 release、部署 Pages 或调用 GitHub API，可能会遇到权限不足。

GitHub 会在每个 workflow job 开始时自动创建唯一的 `GITHUB_TOKEN`，它可以用于 workflow 中的认证；同时你可以通过 `permissions` 配置它的访问权限。([GitHub Docs](https://docs.github.com/actions/concepts/security/github_token?utm_source=chatgpt.com))

例如普通 CI 可以写：

```yaml
permissions:
  contents: read
```

这表示：

```text
当前 workflow 的 GITHUB_TOKEN 只需要读取仓库内容。
```

但部署 GitHub Pages 需要更高权限：

```yaml
permissions:
  contents: read
  pages: write
  id-token: write
```

这段配置在做什么：

```text
允许读取仓库内容；
允许写入 GitHub Pages；
允许使用身份令牌相关能力完成部署。
```

关键逻辑是：

```text
普通 CI 不需要写权限；
部署 job 才需要写权限。
```

为什么这样写：

这是最小权限原则。只给 workflow 完成任务所需的权限，避免 token 权限过大。

预期现象是：

```text
普通 CI 能 checkout 和 build；
Pages 部署 job 有足够权限完成部署；
如果缺少 pages: write 或 id-token: write，部署可能失败。
```

初学者容易犯的错误是：

```text
所有 workflow 都写 write-all；
或者部署 workflow 完全不写 permissions；
看到权限不足后只改 action 版本，不检查 permissions；
没有区分 workflow 顶层权限和 job 级权限。
```

更稳妥的做法是只给 deploy job 提升权限：

```yaml
permissions:
  contents: read

jobs:
  deploy:
    permissions:
      contents: read
      pages: write
      id-token: write
```

------

### 问题十一：缓存没有加速，甚至让人更困惑

缓存常见误区是：

```text
我已经加了 cache，为什么还在 npm ci？
```

原因是缓存不等于跳过依赖安装。

GitHub 的依赖缓存文档说明，缓存恢复时会根据 key 查找匹配缓存；如果没有完全匹配，会尝试部分匹配或 restore keys；如果没有命中，则正常执行，成功后创建新缓存。([GitHub Docs](https://docs.github.com/actions/writing-workflows/choosing-what-your-workflow-does/caching-dependencies-to-speed-up-workflows?utm_source=chatgpt.com))

以 npm 为例：

```yaml
- name: Set up Node.js
  uses: actions/setup-node@v6
  with:
    node-version: 20
    cache: 'npm'

- name: Install dependencies
  run: npm ci
```

这段代码在做什么：

```text
setup-node 启用 npm 缓存；
npm ci 仍然负责真正安装依赖。
```

关键逻辑是：

```text
缓存帮助减少重复下载；
安装步骤仍然必须保留。
```

为什么这样写：

runner 是干净环境。即使缓存命中，也需要把依赖安装到当前 job 的工作目录中。

预期现象是：

```text
第一次运行可能 cache miss；
后续运行如果 lockfile 没变，可能 cache hit；
npm ci 仍然运行，但可能更快。
```

初学者容易犯的错误是：

```text
删除 npm ci；
以为 setup-node 缓存 node_modules；
项目用 pnpm，却写 cache: npm；
monorepo 中没写 cache-dependency-path；
lockfile 经常变化导致缓存经常 miss。
```

如果缓存让排查更复杂，可以先临时去掉缓存，确认 CI 正确，再重新加回来。

------

### 问题十二：部署成功但页面空白或 404

这类问题通常不是 GitHub Actions “执行失败”，而是部署产物或访问路径有问题。

常见原因：

```text
构建产物路径写错；
dist 中没有 index.html；
Vite base 配置不对；
GitHub Pages 访问的是仓库子路径；
部署到了旧产物；
浏览器缓存。
```

示例：

```yaml
- name: Upload GitHub Pages artifact
  uses: actions/upload-pages-artifact@v4
  with:
    path: dist
```

这段代码在做什么：

```text
把 dist 目录上传为 GitHub Pages 部署产物。
```

关键逻辑是：

```yaml
path: dist
```

为什么这样写：

如果你的项目构建输出目录就是 `dist`，那么 Pages 应该部署这个目录。

预期现象是：

```text
dist 中包含 index.html；
还包含 assets 等静态资源；
部署后访问 Pages URL 能看到页面。
```

初学者容易犯的错误是：

```text
实际输出目录是 build，却写 path: dist；
实际输出目录是 out，却写 path: dist；
Vite 项目部署到 /repo-name/，但 base 仍然是 /；
Actions 绿色对勾后没有打开页面检查 Network 请求。
```

排查方式：

```text
在 build 后增加 ls -la dist；
确认 dist/index.html 是否存在；
下载 artifact 看内容；
打开浏览器 Network 看 JS/CSS 是否 404；
检查 Vite base 或框架部署路径配置。
```

可以加一个检查 step：

```yaml
- name: Inspect build output
  run: |
    echo "Build output:"
    ls -la dist
    echo "Assets:"
    ls -la dist/assets || true
```

这段代码在做什么：

```text
构建后列出 dist 目录；
如果存在 assets 目录，也列出其中内容；
如果 assets 不存在，不让这个诊断命令直接失败。
```

关键逻辑是：

```bash
ls -la dist/assets || true
```

为什么这样写：

诊断阶段希望尽量看到更多信息，而不是因为某个目录不存在就提前中断。

预期现象是：

```text
日志中能看到 dist 下是否有 index.html；
能看到构建后的静态资源文件；
如果 dist 不存在，说明构建输出路径或构建命令有问题。
```

------

### 问题十三：workflow 自己提交代码后没有再次触发

有时你会写一个 workflow 自动生成文件并 push 回仓库，然后发现另一个 `on: push` 的 workflow 没有被触发。

这不是一定出错。GitHub 文档说明，如果 workflow 使用仓库的 `GITHUB_TOKEN` 推送代码，通常不会触发新的 workflow run；如果确实要触发，需要使用 GitHub App installation access token 或 PAT 等方式。([GitHub Docs](https://docs.github.com/actions/how-tos/write-workflows/choose-when-workflows-run/trigger-a-workflow?utm_source=chatgpt.com))

这背后的目的可以简单理解为：

```text
避免 workflow 触发 workflow；
再触发 workflow；
形成无限循环。
```

初学者不需要一开始深入处理这个场景。先记住：

```text
普通 push 会触发 on: push；
workflow 使用 GITHUB_TOKEN 自动 push，不一定触发另一个 workflow；
如果需要链式触发，要认真设计 token 和触发方式。
```

不要在不了解后果的情况下，用高权限 PAT 解决所有触发问题。

------

### 一个实用的排查模板

当 CI 失败但看不出来原因时，可以临时加一个调试 job 或调试 step。

例如前端项目：

```yaml
name: Debug Frontend CI

on: workflow_dispatch

jobs:
  debug:
    runs-on: ubuntu-latest

    steps:
      - name: Check out repository code
        uses: actions/checkout@v6

      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: 20

      - name: Inspect environment
        run: |
          echo "Runner OS: $RUNNER_OS"
          echo "Repository: $GITHUB_REPOSITORY"
          echo "Event: $GITHUB_EVENT_NAME"
          echo "Current directory:"
          pwd
          echo "Files:"
          ls -la
          echo "Node:"
          node -v
          echo "npm:"
          npm -v

      - name: Inspect package scripts
        run: cat package.json
```

这段代码在做什么：

```text
手动运行调试 workflow；
检出代码；
设置 Node.js；
打印 runner、仓库、触发事件、当前目录和版本信息；
输出 package.json 内容，确认 scripts 是否存在。
```

关键逻辑是：

```text
先确认环境和文件；
再确认 package.json；
最后再排查具体安装、测试或构建错误。
```

为什么这样写：

很多 CI 错误其实不是 GitHub Actions 难，而是基础信息没有确认：

```text
当前目录对不对；
文件有没有；
Node 版本对不对；
scripts 有没有；
触发事件是不是预期的。
```

运行结果或预期现象：

```text
你可以在日志中看到当前 runner 的关键信息；
如果 package.json 不存在，说明目录或 checkout 有问题；
如果 scripts 不存在，说明 workflow 命令和项目配置不匹配。
```

初学者容易犯的错误是：调试信息没删。

调试完成后，可以删除这个 workflow，或者保留 `workflow_dispatch` 手动触发，不要让它在每次 push 时都运行。

------

### 一张常见问题速查表

| 现象                                     | 优先检查                                                     |
| ---------------------------------------- | ------------------------------------------------------------ |
| Actions 页面看不到 workflow              | 文件是否在 `.github/workflows`，后缀是否 `.yml` 或 `.yaml`   |
| push 后没运行                            | `on`、`branches`、`paths` 是否匹配                           |
| PR 后没运行                              | `pull_request.branches` 是否匹配目标分支                     |
| 找不到 `package.json`                    | 是否 checkout，是否在正确目录执行                            |
| `npm ci` 失败                            | 是否提交 `package-lock.json`，lockfile 是否和 `package.json` 一致 |
| 本地能跑 CI 失败                         | Node 版本、操作系统、环境变量、未提交文件                    |
| 测试一直卡住                             | 是否进入 watch 模式，是否运行了 dev server                   |
| Secret 为空                              | Secret 是否创建、名称是否一致、是否来自 fork PR              |
| 部署权限不足                             | `permissions` 是否包含必要权限                               |
| Pages 页面空白                           | 构建产物路径、Vite base、资源是否 404                        |
| 缓存没效果                               | lockfile、包管理器、cache key、`cache-dependency-path`       |
| workflow 自动 push 后没触发别的 workflow | 是否使用 `GITHUB_TOKEN` 推送                                 |

------

### 本章小结

这一章我们系统整理了 GitHub Actions 初学阶段最常见的问题。

现在你应该能理解：

```text
workflow 不运行，先查文件位置和触发条件；
job 失败，先点进失败 step 看日志；
YAML 错误多半和缩进、冒号、层级有关；
依赖失败要检查包管理器、lockfile 和 Node.js 版本；
本地能跑但 CI 失败，通常是环境差异暴露了隐藏问题；
Secret 读不到，要检查名称、层级、触发来源和 environment；
权限不足，要检查 permissions 和 GITHUB_TOKEN；
部署成功但页面异常，要检查构建产物和访问路径；
缓存是加速手段，不是修复错误的手段。
```

这一章最重要的排查原则是：

```text
先定位失败层级，再看具体日志，最后再改配置。
```

到这里，你已经不仅能写 GitHub Actions workflow，也开始具备排查它的能力了。

下一章会进入最佳实践。我们会在已经能写、能跑、能排错的基础上，总结如何让 workflow 更清晰、更安全、更稳定、更适合长期维护。

## 第 13 章：GitHub Actions 最佳实践

### 最佳实践不是“高级写法”，而是让 workflow 长期好维护

前面我们已经学会了：

```text
写 workflow；
配置触发条件；
组织 job 和 step；
使用 runner；
区分 run 和 uses；
接入前端 CI；
使用缓存加速；
部署到 GitHub Pages；
使用 Secrets 和 permissions 控制安全；
排查常见问题。
```

到这一章，我们不再新增很多陌生概念，而是把前面学过的内容整理成一套更适合长期维护的写法。

所谓最佳实践，不是为了把 workflow 写得更复杂，而是为了让它：

```text
更清晰；
更稳定；
更安全；
更容易排查；
更容易被团队成员理解；
更适合项目长期演进。
```

初学阶段只要能跑起来就很好。但项目一旦多人协作，workflow 就会变成团队工程流程的一部分。此时，写得“能跑”还不够，还要写得“可靠、可读、可维护”。

------

### workflow 文件命名要清晰

GitHub Actions 的 workflow 文件放在：

```text
.github/workflows/
```

如果项目里只有一个 workflow，随便叫 `ci.yml` 问题不大。

但随着项目发展，可能会出现多个 workflow：

```text
.github/workflows/
  ci.yml
  deploy.yml
  release.yml
  docs.yml
  codeql.yml
```

这时文件命名就很重要。

不推荐：

```text
.github/workflows/
  test1.yml
  new.yml
  action.yml
  build-old.yml
  final.yml
```

这些名字看不出职责，后续维护时很痛苦。

更推荐：

```text
.github/workflows/
  frontend-ci.yml
  deploy-pages.yml
  publish-npm.yml
  e2e-tests.yml
  dependency-review.yml
```

这样一看就知道：

| 文件                    | 职责              |
| ----------------------- | ----------------- |
| `frontend-ci.yml`       | 前端项目检查      |
| `deploy-pages.yml`      | 部署 GitHub Pages |
| `publish-npm.yml`       | 发布 npm 包       |
| `e2e-tests.yml`         | 端到端测试        |
| `dependency-review.yml` | 依赖审查          |

workflow 文件内部的 `name` 也要清晰。

示例：

```yaml
name: Frontend CI
```

比下面这种更好：

```yaml
name: Test
```

为什么这样写：

GitHub Actions 页面显示的是 workflow 的 `name`。如果名字太模糊，失败时很难快速判断是哪条流程出了问题。

预期效果：

```text
打开 Actions 页面；
能从 workflow 名称快速判断用途；
打开 .github/workflows 目录；
能从文件名快速判断维护对象。
```

初学者容易犯的错误是：

```text
所有 workflow 都叫 CI；
文件名和实际职责不一致；
旧 workflow 不再使用但没有删除；
部署 workflow 和测试 workflow 混在一个含糊文件名里。
```

------

### 触发条件要刚好合适

触发条件写得太宽，会让 workflow 运行太频繁。

例如：

```yaml
on: push
```

这表示任意分支 push 都可能触发。

对于小项目这没问题，但团队项目里可能会造成：

```text
每个临时分支都跑完整 CI；
文档改动也触发前端构建；
频繁 push 导致 Actions 排队；
部署流程被误触发。
```

更合理的做法是根据 workflow 职责设计触发条件。

**PR 检查：**

```yaml
on:
  pull_request:
    branches:
      - main
```

适合合并前检查。

**主分支部署：**

```yaml
on:
  push:
    branches:
      - main
```

适合代码进入主分支后部署。

**手动发布：**

```yaml
on:
  workflow_dispatch:
```

适合发布、生产部署、临时任务。

**按路径触发：**

```yaml
on:
  push:
    branches:
      - main
    paths:
      - 'frontend/**'
```

适合 monorepo 或多项目仓库。

GitHub workflow 语法支持单事件、多事件、分支过滤、路径过滤等触发配置。触发条件越具体，workflow 越不容易误运行；但条件过复杂也会增加排查难度。([GitHub Docs](https://docs.github.com/zh/actions/reference/workflows-and-actions/workflow-syntax?utm_source=chatgpt.com))

推荐原则是：

```text
CI 可以相对频繁；
部署要更谨慎；
生产操作尽量手动触发或加审批；
路径过滤只在确实有必要时使用。
```

不要一开始就写过度复杂的 `on`。先让流程稳定，再逐步收紧触发范围。

------

### job 拆分要合理，不要为了拆而拆

前面我们讲过，一个 workflow 可以有多个 job：

```yaml
jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - run: npm run lint

  test:
    runs-on: ubuntu-latest
    steps:
      - run: npm test

  build:
    runs-on: ubuntu-latest
    steps:
      - run: npm run build
```

拆分 job 的好处是：

```text
职责清楚；
可以并行执行；
Actions 页面结果更直观；
可以用 needs 控制依赖；
不同 job 可以配置不同权限和环境。
```

但拆分也有成本：

```text
每个 job 都要启动 runner；
每个 job 通常都要 checkout；
每个 job 可能都要安装依赖；
job 之间默认不共享 node_modules 和本地文件。
```

所以不要为了“看起来专业”而把每条命令都拆成 job。

不推荐：

```yaml
jobs:
  checkout:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6

  install:
    runs-on: ubuntu-latest
    steps:
      - run: npm ci

  build:
    runs-on: ubuntu-latest
    steps:
      - run: npm run build
```

这个写法的问题是：

```text
checkout job 中检出的代码不会自动出现在 install job；
install job 中安装的依赖不会自动出现在 build job；
每个 job 都是独立环境；
流程看似拆分了，实际上更容易失败。
```

更适合初学项目的写法：

```yaml
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with:
          node-version: 20
          cache: 'npm'
      - run: npm ci
      - run: npm run lint
      - run: npm test
      - run: npm run build
```

等项目变大后，再拆成：

```yaml
jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with:
          node-version: 20
          cache: 'npm'
      - run: npm ci
      - run: npm run lint

  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with:
          node-version: 20
          cache: 'npm'
      - run: npm ci
      - run: npm test

  build:
    needs:
      - lint
      - test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with:
          node-version: 20
          cache: 'npm'
      - run: npm ci
      - run: npm run build
```

这段代码在做什么：

```text
lint 和 test 可以并行运行；
build 等 lint 和 test 都成功后再运行；
每个 job 都独立 checkout、setup-node、install；
结构更清楚，但执行成本也更高。
```

关键判断是：

```text
任务边界明显、适合并行、需要单独权限或环境时，拆成 job；
有强顺序依赖、共享同一工作目录时，放在同一个 job 的 steps 中。
```

------

### step 要有清晰名称

step 的 `name` 不是必需的，但强烈建议写。

不推荐：

```yaml
steps:
  - uses: actions/checkout@v6
  - uses: actions/setup-node@v6
    with:
      node-version: 20
  - run: npm ci
  - run: npm run build
```

能运行，但日志页面不够友好。

更推荐：

```yaml
steps:
  - name: Check out repository code
    uses: actions/checkout@v6

  - name: Set up Node.js
    uses: actions/setup-node@v6
    with:
      node-version: 20

  - name: Install dependencies
    run: npm ci

  - name: Build project
    run: npm run build
```

这段代码在做什么：

```text
每个 step 都有明确名称；
失败时可以快速知道是检出代码、安装环境、安装依赖还是构建项目出了问题。
```

为什么这样写：

当 workflow 很短时，`name` 的价值不明显。但项目复杂后，日志可读性很重要。

例如失败提示：

```text
Build project failed
```

比：

```text
Run npm run build failed
```

更容易被非维护者理解。

命名建议：

```text
用动词开头；
说明这一步做什么；
不要写过度抽象的名字；
不要所有 step 都叫 Run command。
```

推荐：

```text
Check out repository code
Set up Node.js
Install dependencies
Run lint
Run tests
Build project
Upload build artifact
Deploy to GitHub Pages
```

------

### 固定 action 版本，不要直接跟随分支

第 7 章已经讲过，`uses` 会引入外部 action。

不推荐：

```yaml
- uses: actions/checkout@main
```

也不推荐省略版本：

```yaml
- uses: actions/checkout
```

更推荐：

```yaml
- uses: actions/checkout@v6
```

对于生产关键流程，更严格的做法是固定到完整 commit SHA。GitHub 安全指南说明，将 action 固定到完整长度提交 SHA 是当前把 action 用作不可变版本的唯一方式；如果使用标签版本，应确保信任该 action 的创建者。([GitHub Docs](https://docs.github.com/zh/actions/reference/security/secure-use?utm_source=chatgpt.com))

可以这样理解：

| 写法        | 稳定性 | 适合场景               |
| ----------- | ------ | ---------------------- |
| `@main`     | 不稳定 | 不推荐                 |
| `@v6`       | 较稳定 | 入门和多数普通项目     |
| `@完整 SHA` | 最严格 | 生产关键、安全敏感流程 |

初学阶段可以先使用官方 action 的大版本：

```yaml
uses: actions/checkout@v6
uses: actions/setup-node@v6
uses: actions/upload-artifact@v4
```

但要有安全意识：

```text
不要随便复制陌生第三方 action；
不要用 @main 指向会变化的分支；
涉及 Secrets 和部署权限时更要谨慎；
团队项目可以考虑定期审查和升级 action 版本。
```

GitHub 安全指南也建议审查第三方 action 的源代码，确认它按预期处理仓库内容和 Secrets。([GitHub Docs](https://docs.github.com/zh/actions/reference/security/secure-use?utm_source=chatgpt.com))

------

### 权限默认收紧，需要时再放开

安全章节中我们讲过 `permissions`。

普通 CI 推荐从最小权限开始：

```yaml
permissions:
  contents: read
```

这表示：

```text
workflow 默认只需要读取仓库内容。
```

如果是 GitHub Pages 部署，再给 deploy job 单独提升权限：

```yaml
permissions:
  contents: read

jobs:
  deploy:
    permissions:
      contents: read
      pages: write
      id-token: write
```

GitHub 安全指南建议把 `GITHUB_TOKEN` 的默认权限设置为只读仓库内容，再根据需要为 workflow 文件中的单个 job 提升权限。([GitHub Docs](https://docs.github.com/zh/actions/reference/security/secure-use?utm_source=chatgpt.com))

为什么这样写：

```text
build job 不需要部署权限；
test job 不需要写仓库权限；
deploy job 才需要 Pages 写权限；
权限越小，意外影响范围越小。
```

不推荐：

```yaml
permissions: write-all
```

除非你非常明确知道为什么需要它。

更推荐先问：

```text
这个 workflow 要读代码吗？
要写 issue 吗？
要发 release 吗？
要部署 Pages 吗？
要请求 OIDC token 吗？
```

然后按需配置权限。

------

### Secrets 只给真正需要的 step

不要把 Secret 放到 workflow 顶层，除非整个 workflow 都需要它。

不推荐：

```yaml
env:
  DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: npm ci
      - run: npm run build
```

这个写法的问题是：

```text
build 其实不需要 DEPLOY_TOKEN；
但整个 workflow 都能看到这个环境变量；
Secret 暴露范围过大。
```

更推荐：

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Deploy
        run: some-deploy-cli deploy
        env:
          DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

这段代码在做什么：

```text
只在 Deploy 这个 step 中注入 DEPLOY_TOKEN；
其他 step 无需接触这个 Secret。
```

GitHub 安全指南提醒，敏感信息不应以明文存储在 workflow 文件中，并且应尽量限制凭据权限；还建议定期审查和轮换 Secrets。([GitHub Docs](https://docs.github.com/zh/actions/reference/security/secure-use?utm_source=chatgpt.com))

实践建议：

```text
Secret 不放 workflow 顶层；
Secret 只注入需要它的 step；
不要 echo Secret；
不要把结构化 JSON/YAML 整包塞进一个 Secret；
长期不用的 Secret 要删除；
生产 Secret 尽量放在 environment 中并配合审批。
```

------

### 缓存要简单、可解释、和 lockfile 对齐

第 9 章我们讲过，缓存是优化手段，不是修复手段。

推荐的 npm 缓存写法：

```yaml
- name: Set up Node.js
  uses: actions/setup-node@v6
  with:
    node-version: 20
    cache: 'npm'
```

pnpm：

```yaml
- name: Set up Node.js
  uses: actions/setup-node@v6
  with:
    node-version: 20
    cache: 'pnpm'
```

yarn：

```yaml
- name: Set up Node.js
  uses: actions/setup-node@v6
  with:
    node-version: 20
    cache: 'yarn'
```

GitHub 依赖缓存文档建议，如果使用特定包管理器对应的 setup action，通常只需要最小配置，它会帮你创建和恢复依赖缓存。([GitHub Docs](https://docs.github.com/zh/actions/reference/workflows-and-actions/dependency-caching?utm_source=chatgpt.com))

最佳实践是：

```text
npm 项目用 package-lock.json；
pnpm 项目用 pnpm-lock.yaml；
yarn 项目用 yarn.lock；
缓存类型和包管理器一致；
monorepo 中使用 cache-dependency-path；
不要缓存敏感文件；
不要过早手写复杂 cache key。
```

不推荐：

```yaml
- uses: actions/cache@v4
  with:
    path: .
    key: all-files-cache
```

这个写法可能缓存过多无关内容，甚至引入安全风险。

更推荐先从 `setup-node` 的内置缓存开始。只有当你确实需要缓存其他目录，才考虑使用 `actions/cache`。

------

### 控制并发，避免重复部署互相覆盖

部署类 workflow 经常需要控制并发。

例如短时间内连续 push 三次：

```text
第一次 push 触发部署 A；
第二次 push 触发部署 B；
第三次 push 触发部署 C。
```

如果不控制并发，可能会出现：

```text
旧部署还没结束，新部署已经开始；
较旧的构建结果覆盖较新的结果；
部署日志变得混乱。
```

可以使用 `concurrency`：

```yaml
concurrency:
  group: pages
  cancel-in-progress: true
```

这段配置在做什么：

```text
同一个 concurrency group 中；
如果已有 workflow 正在运行；
新的运行会取消正在进行的旧运行。
```

GitHub workflow 语法文档说明，可以使用 `concurrency` 和 `cancel-in-progress: true` 来取消同一并发组中正在运行的 workflow 或 job。([GitHub Docs](https://docs.github.com/zh/actions/reference/workflows-and-actions/workflow-syntax?utm_source=chatgpt.com))

GitHub Pages 部署常见写法：

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches:
      - main

concurrency:
  group: pages
  cancel-in-progress: true
```

为什么这样写：

部署通常只需要最新一次结果。旧提交的部署没有必要继续占用资源，也不应该覆盖新提交的部署。

但并不是所有 workflow 都要取消旧运行。

例如：

```text
发布 npm 包；
生成正式 release；
数据库迁移；
需要完整审计记录的任务。
```

这些场景不能随便取消，需要更谨慎设计。

------

### 避免把所有逻辑都写进 YAML

workflow 文件应该描述自动化流程，而不是承载所有业务逻辑。

不推荐在 YAML 中写大量复杂 shell：

```yaml
- name: Complex deploy
  run: |
    if [ "$ENV" = "production" ]; then
      echo "prod"
      # 很多复杂逻辑
      # 很多条件判断
      # 很多部署命令
    else
      echo "staging"
      # 更多复杂逻辑
    fi
```

如果逻辑越来越多，可以把它放进项目脚本中。

例如创建：

```text
scripts/deploy.sh
```

内容类似：

```bash
#!/usr/bin/env bash
set -euo pipefail

echo "Deploying..."
# 这里放部署逻辑
```

workflow 中只写：

```yaml
- name: Deploy
  run: bash scripts/deploy.sh
```

这段代码在做什么：

```text
workflow 负责调用部署脚本；
具体部署逻辑由 scripts/deploy.sh 管理；
脚本可以在本地审查、测试和复用。
```

为什么这样写：

```text
YAML 更清爽；
复杂逻辑可以被代码编辑器检查；
脚本可以本地运行；
多人 review 更容易；
减少缩进和引号导致的 YAML 问题。
```

不过也不要过度抽象。简单命令直接写在 workflow 里就可以：

```yaml
- run: npm run build
```

判断标准是：

```text
一两条简单命令：留在 workflow；
多条件、多步骤、可复用逻辑：放到脚本。
```

------

### 复用工作流，减少重复配置

当多个仓库或多个项目有类似流程时，不要无限复制粘贴。

例如多个前端项目都有：

```text
checkout
setup-node
npm ci
npm run lint
npm test
npm run build
```

GitHub Actions 支持 reusable workflows，也就是可复用工作流。GitHub 文档说明，复用 workflow 可以避免重复，让 workflow 更容易维护，也可以基于已经测试和验证过的流程更快创建新 workflow。([GitHub Docs](https://docs.github.com/actions/concepts/workflows-and-actions/avoiding-duplication?utm_source=chatgpt.com))

一个可复用 workflow 需要使用：

```yaml
on:
  workflow_call:
```

GitHub 复用 workflow 文档说明，workflow 若要可复用，`on` 必须包含 `workflow_call`，并且可以定义 inputs 和 secrets 供调用方传入。([GitHub Docs](https://docs.github.com/zh/actions/how-tos/reuse-automations/reuse-workflows?utm_source=chatgpt.com))

简单示意：

```yaml
name: Reusable Node CI

on:
  workflow_call:
    inputs:
      node-version:
        required: false
        type: string
        default: '20'

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with:
          node-version: ${{ inputs.node-version }}
          cache: 'npm'
      - run: npm ci
      - run: npm run build
```

调用方 workflow 可以类似这样使用：

```yaml
name: Frontend CI

on:
  pull_request:
    branches:
      - main

jobs:
  call-node-ci:
    uses: owner/repo/.github/workflows/reusable-node-ci.yml@main
    with:
      node-version: '20'
```

这段代码在做什么：

```text
第一个 workflow 定义通用 Node CI；
第二个 workflow 调用它；
调用方只传入 Node.js 版本等参数。
```

初学阶段不需要马上使用 reusable workflows。建议等你遇到这些情况再考虑：

```text
多个仓库复制同一套 CI；
多个项目维护成本变高；
团队希望统一安全策略；
workflow 修改一次要同步很多仓库。
```

不要为了“高级”而提前抽象。复用是为了解决重复，不是为了增加理解成本。

------

### 对 workflow 文件使用代码审查

`.github/workflows` 目录中的文件很重要。

原因是：

```text
workflow 可以访问 Secrets；
workflow 可以使用 GITHUB_TOKEN；
workflow 可以部署生产环境；
workflow 可以调用第三方 action；
workflow 可以修改仓库或发布产物。
```

所以修改 workflow 文件不应该随便合并。

GitHub 安全指南建议可以使用 CODEOWNERS 控制 workflow 文件的修改方式，例如把 `.github/workflows` 加入代码所有者规则，使对这些文件的变更需要指定人员审查。([GitHub Docs](https://docs.github.com/zh/actions/reference/security/secure-use?utm_source=chatgpt.com))

例如在 `.github/CODEOWNERS` 中：

```text
.github/workflows/ @team/devops @team/frontend-leads
```

这表示：

```text
修改 .github/workflows 目录下的文件时；
需要对应团队或负责人参与 review。
```

为什么这样写：

workflow 文件不是普通配置。它影响项目的自动化、安全和发布流程。

最佳实践：

```text
workflow 修改走 Pull Request；
关键部署 workflow 需要负责人 review；
涉及 Secrets、permissions、第三方 action 的改动重点检查；
删除旧 workflow 前确认没有依赖。
```

------

### 日志要有帮助，但不要泄露信息

好的 workflow 日志应该帮助排查问题。

例如：

```yaml
- name: Print environment info
  run: |
    node -v
    npm -v
```

这很有用，因为它帮助确认运行环境。

但不要打印敏感信息：

```yaml
- name: Bad debug
  run: echo "$DEPLOY_TOKEN"
  env:
    DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

不推荐这样做，即使 GitHub 可能会尝试脱敏。

更合理的调试方式：

```yaml
- name: Check required environment
  run: |
    if [ -z "$DEPLOY_TOKEN" ]; then
      echo "DEPLOY_TOKEN is missing"
      exit 1
    fi
    echo "DEPLOY_TOKEN is configured"
  env:
    DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

这段代码在做什么：

```text
检查 DEPLOY_TOKEN 是否存在；
存在时只输出已配置；
不输出真实 token。
```

为什么这样写：

排查时我们需要知道 Secret 有没有传入，但不需要看到 Secret 的真实值。

GitHub 安全指南也提醒，敏感数据绝不能以明文存储在 workflow 文件中，日志中意外暴露 secret 后应删除日志并轮换 secret。([GitHub Docs](https://docs.github.com/zh/actions/reference/security/secure-use?utm_source=chatgpt.com))

------

### 让 workflow 逐步演进，而不是一次写到满

很多初学者容易直接复制一大段完整 workflow：

```text
CI；
缓存；
矩阵；
部署；
Secrets；
artifact；
环境审批；
并发；
release；
通知。
```

结果一旦失败，不知道哪里出了问题。

更推荐的演进方式是：

```text
第一步：checkout + setup-node + install + build
第二步：加入 lint 和 test
第三步：加入缓存
第四步：上传 artifact
第五步：部署 GitHub Pages
第六步：加入 Secrets 和 permissions
第七步：拆分 job 或引入 needs
第八步：根据需要再做 reusable workflow、matrix、environment 审批
```

每次只引入一个变化。

这样有两个好处：

```text
出了问题更容易定位；
团队成员更容易理解演进过程。
```

workflow 是工程流程，不是一次性写完就永远不动的文件。随着项目变复杂，它也需要持续维护。

------

### 一个相对稳妥的前端项目 workflow 示例

下面是一个适合普通前端项目的 CI 示例：

```yaml
name: Frontend CI

on:
  pull_request:
    branches:
      - main

  workflow_dispatch:

permissions:
  contents: read

jobs:
  check:
    name: Lint, test and build
    runs-on: ubuntu-latest

    steps:
      - name: Check out repository code
        uses: actions/checkout@v6

      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: 20
          cache: 'npm'

      - name: Print environment info
        run: |
          node -v
          npm -v

      - name: Install dependencies
        run: npm ci

      - name: Run lint
        run: npm run lint

      - name: Run tests
        run: npm test

      - name: Build project
        run: npm run build
```

这段代码在做什么：

```text
对目标分支为 main 的 PR 运行检查；
也允许手动触发；
默认只授予 contents: read 权限；
在 Ubuntu runner 上检出代码、设置 Node.js、安装依赖、运行 lint/test/build。
```

关键逻辑是：

```text
触发条件适合合并前检查；
权限收紧到只读；
step 名称清楚；
Node.js 版本明确；
缓存和 npm 包管理器一致；
lint/test/build 分成独立 step。
```

如果再加 GitHub Pages 部署，可以单独写：

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches:
      - main

  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: pages
  cancel-in-progress: true

jobs:
  build:
    name: Build site
    runs-on: ubuntu-latest

    steps:
      - name: Check out repository code
        uses: actions/checkout@v6

      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: 20
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Build project
        run: npm run build

      - name: Upload GitHub Pages artifact
        uses: actions/upload-pages-artifact@v4
        with:
          path: dist

  deploy:
    name: Deploy site
    needs: build
    runs-on: ubuntu-latest

    permissions:
      contents: read
      pages: write
      id-token: write

    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}

    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

这段代码在做什么：

```text
main 分支更新后或手动触发时部署；
默认权限只读；
使用 concurrency 避免重复 Pages 部署互相影响；
build job 负责构建并上传 artifact；
deploy job 等 build 成功后，用最小必要权限发布 GitHub Pages。
```

这个结构不是唯一标准，但它体现了前面讲过的原则：

```text
职责清楚；
权限收紧；
触发合理；
部署依赖构建；
缓存简单；
日志可读；
action 版本固定。
```

------

### 本章小结

这一章我们总结了 GitHub Actions 的最佳实践。

现在你应该能理解：

```text
workflow 文件名和 name 要清楚；
触发条件要服务于实际流程；
不要让部署在不该运行的时候运行；
job 拆分要根据职责、并行和依赖关系决定；
step 应该有清晰名称；
actions 要固定版本，不要直接使用 @main；
普通 CI 默认使用 contents: read；
只有真正需要的 job 才提升权限；
Secrets 只注入需要它的 step；
缓存要和包管理器、lockfile 对齐；
部署类 workflow 可以使用 concurrency；
复杂逻辑可以放到脚本，而不是塞满 YAML；
重复流程多了再考虑 reusable workflows；
workflow 文件应走代码审查；
日志要帮助排查，但不能泄露敏感信息；
workflow 应该逐步演进，而不是一次堆满所有能力。
```

这一章最重要的判断是：

```text
好的 GitHub Actions workflow，不只是能跑成功，还应该让后来的人看得懂、改得动、排得出问题，并且不会轻易扩大安全风险。
```

到这里，我们已经从“会写 workflow”走到了“会维护 workflow”。

下一章是整份学习笔记的收束章节。我们会介绍 GitHub Actions 的进阶方向和继续学习路线，包括 reusable workflows、matrix、多环境部署、自定义 action、self-hosted runner，以及如何把 GitHub Actions 和 Docker、云平台、DevOps 流程结合起来。

