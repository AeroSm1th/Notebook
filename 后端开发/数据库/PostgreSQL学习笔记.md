## 第 1 章 PostgreSQL 是什么：从数据库到数据库系统

在正式安装 PostgreSQL、编写 SQL、创建数据表之前，我们先解决一个更基础的问题：**PostgreSQL 到底是什么？**

很多初学者一开始接触数据库时，会把“数据库”“SQL”“PostgreSQL”“MySQL”“数据库表”混在一起。这样虽然也能照着教程运行命令，但很容易出现一种情况：命令能敲，概念不清楚；表能建，系统不会设计；报错能复制搜索，但不知道问题出在哪里。

所以本章先不急着写代码，而是先帮你建立一张清晰的认知地图。

---

### 为什么程序需要数据库

假设你正在写一个简单的博客系统。这个系统里至少会有这些数据：

|数据类型|示例|
|---|---|
|用户信息|用户名、邮箱、密码、注册时间|
|文章信息|标题、正文、作者、发布时间|
|评论信息|评论内容、评论人、所属文章|
|登录记录|谁在什么时候登录过|
|权限信息|谁是管理员，谁是普通用户|

这些数据有几个共同特点：

它们不能只存在内存里。因为程序一关闭，内存里的数据就会消失。

它们不能简单地全部写在一个文本文件里。因为数据量变大后，查找、修改、删除、并发访问都会变得困难。

它们还需要长期保存、快速查询、安全管理，并且在多人同时操作时保持正确。

这就是数据库出现的原因。

**数据库的核心价值，不只是“保存数据”，而是可靠、有组织、可查询、可管理地保存数据。**

举个例子，如果你用普通文件保存用户信息，可能是这样：

```text
1,alice,alice@example.com
2,bob,bob@example.com
3,carol,carol@example.com
```

这看起来很简单，但问题很快就会出现：

- 如何快速查找邮箱是 `bob@example.com` 的用户？
    
- 如何保证两个用户不能使用同一个邮箱？
    
- 如何在删除用户时，同时处理他的文章和评论？
    
- 如何让多个程序同时修改数据时不互相覆盖？
    
- 如何只允许管理员查看某些数据？
    
- 如何备份和恢复？
    

如果只靠自己写文件读写逻辑，这些问题都需要自己处理。而数据库系统已经帮我们解决了大量通用问题。

可以把数据库理解成一个专门管理数据的系统。你的程序不需要自己手动管理所有文件细节，而是通过数据库提供的规则和接口来存取数据。

---

### 数据库、数据库管理系统和 PostgreSQL 的关系

很多初学者会说：“我安装了一个数据库。”这句话在日常交流中没问题，但严格来说里面包含几个不同概念。

**数据库**，可以理解为一组有组织的数据集合。

例如，一个博客系统可以有一个名叫 `blog` 的数据库，里面保存用户、文章、评论等数据。

**数据库管理系统**，通常简称 DBMS，是负责管理数据库的软件。

它负责创建数据库、保存数据、查询数据、控制权限、处理事务、优化性能、备份恢复等工作。

**PostgreSQL**，就是一种数据库管理系统。

也就是说，PostgreSQL 不是某一张表，也不是某一个数据文件，而是一整套用于管理数据库的软件系统。

它们的关系可以这样理解：

|概念|直观理解|示例|
|---|---|---|
|数据|具体的信息|用户名、文章标题、订单金额|
|数据库|存放一组相关数据的空间|`blog` 数据库、`shop` 数据库|
|数据库管理系统|管理数据库的软件|PostgreSQL、MySQL、SQLite|
|PostgreSQL|一个具体的数据库管理系统|用来创建、查询、维护数据库|

如果用图书馆做类比：

- 数据是一本本书里的具体内容。
    
- 数据库是一间分类明确的书库。
    
- 数据库管理系统是图书馆管理系统。
    
- PostgreSQL 是其中一种具体的图书馆管理系统。
    

你的应用程序不会直接去“翻硬盘上的数据文件”，而是向 PostgreSQL 发出请求，例如：

```sql
SELECT * FROM users WHERE email = 'alice@example.com';
```

这句话的意思是：请 PostgreSQL 帮我从 `users` 表中找出邮箱是 `alice@example.com` 的用户。

真正去查找数据、读取文件、判断条件、返回结果的，是 PostgreSQL。

---

### SQL 和 PostgreSQL 是什么关系

学习 PostgreSQL 时，你一定会频繁看到 SQL。

SQL 是 Structured Query Language 的缩写，意思是结构化查询语言。

简单来说，**SQL 是我们和关系型数据库沟通的语言**。

你想让数据库创建一张表，可以写 SQL：

```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    name TEXT NOT NULL,
    email TEXT UNIQUE NOT NULL
);
```

你想插入一条数据，可以写 SQL：

```sql
INSERT INTO users (name, email)
VALUES ('Alice', 'alice@example.com');
```

你想查询数据，也可以写 SQL：

```sql
SELECT id, name, email
FROM users;
```

这里要注意一个重要关系：

**PostgreSQL 是数据库管理系统，SQL 是操作 PostgreSQL 的主要语言。**

这就像浏览器和 HTML 的关系：

- 浏览器是软件。
    
- HTML 是网页内容的描述语言。
    
- 不同浏览器都能理解 HTML，但支持细节可能略有不同。
    

数据库也是类似的：

- PostgreSQL、MySQL、SQLite 都是数据库管理系统。
    
- 它们都支持 SQL。
    
- 但每个数据库又有一些自己的扩展语法和特色能力。
    

因此，学习 PostgreSQL 时，你会同时学习两部分内容：

一部分是通用 SQL，例如查询、插入、更新、删除。

另一部分是 PostgreSQL 自己的能力，例如 `SERIAL`、`JSONB`、数组类型、全文搜索、扩展机制、事务实现等。

初学阶段不需要急着分清所有差异，但要先知道：**SQL 是语言，PostgreSQL 是执行和管理这些 SQL 的数据库系统。**

---

### PostgreSQL 的核心特点

PostgreSQL 是一个开源的关系型数据库管理系统。它历史悠久，功能成熟，在后端开发、数据分析、企业系统、地理信息系统、金融系统等场景中都有广泛使用。

对于初学者来说，可以先记住它的几个核心特点。

**第一，它是关系型数据库。**

关系型数据库最核心的组织方式是“表”。

例如用户表：

|id|name|email|
|---|---|---|
|1|Alice|[alice@example.com](mailto:alice@example.com)|
|2|Bob|[bob@example.com](mailto:bob@example.com)|

文章表：

|id|title|author_id|
|---|---|---|
|1|PostgreSQL 入门|1|
|2|SQL 查询基础|1|

这里的 `author_id` 可以关联到用户表中的 `id`。这就是“关系”的体现。

关系型数据库适合保存结构比较清晰的数据，例如用户、订单、商品、文章、评论、支付记录等。

**第二，它支持标准 SQL，并且功能非常完整。**

PostgreSQL 不只是能完成简单的增删改查，它还支持：

- 事务
    
- 外键
    
- 视图
    
- 索引
    
- 函数
    
- 触发器
    
- 窗口函数
    
- 公共表表达式
    
- JSONB
    
- 全文搜索
    
- 扩展插件
    

初学者不需要一开始掌握全部功能，但这说明 PostgreSQL 的上限很高。你可以先用它做基础项目，后续随着项目复杂度提升，再逐步学习更高级的能力。

**第三，它非常重视数据一致性和可靠性。**

数据库最重要的能力之一是保证数据正确。

比如一个转账操作：

1. 从 A 账户扣除 100 元。
    
2. 给 B 账户增加 100 元。
    

这两步必须要么都成功，要么都失败。如果只成功了一半，数据就出问题了。

PostgreSQL 通过事务、约束、锁、并发控制等机制，帮助我们维护数据一致性。后面的章节会逐步展开这些内容。

**第四，它扩展能力很强。**

PostgreSQL 不只是传统意义上的关系型数据库。它还支持很多增强能力。

例如：

- 用 `JSONB` 存储半结构化数据。
    
- 用数组类型存储一组值。
    
- 用全文搜索做关键词检索。
    
- 用 PostGIS 扩展处理地理位置数据。
    
- 用自定义函数扩展数据库能力。
    

这也是 PostgreSQL 很受开发者欢迎的原因之一：它既有关系型数据库的严谨性，又有比较强的灵活性。

**第五，它适合真实项目和生产环境。**

PostgreSQL 常用于：

- Web 后端系统
    
- 企业内部管理系统
    
- 电商系统
    
- 内容管理系统
    
- 数据分析平台
    
- 金融类业务系统
    
- 地理信息系统
    
- SaaS 产品
    

对初学者来说，学 PostgreSQL 不只是学一个工具，而是在学习真实软件系统中非常基础、非常核心的一环。

---

### PostgreSQL 适合解决哪些问题

PostgreSQL 特别适合处理结构清晰、关系明确、需要可靠保存和复杂查询的数据。

例如，一个电商系统可能有这些数据：

- 用户
    
- 商品
    
- 订单
    
- 订单明细
    
- 支付记录
    
- 收货地址
    
- 优惠券
    
- 库存变更记录
    

这些数据之间有明显关系：

- 一个用户可以有多个订单。
    
- 一个订单可以包含多个商品。
    
- 一个商品可以出现在多个订单中。
    
- 一个订单对应一条或多条支付记录。
    
- 一个用户可以有多个收货地址。
    

这种场景非常适合 PostgreSQL。

再比如一个内容平台：

- 用户发布文章。
    
- 文章有标签。
    
- 用户可以评论文章。
    
- 用户可以点赞文章。
    
- 管理员可以审核内容。
    

这些数据也天然适合用表和关系来组织。

PostgreSQL 适合的场景通常有这些特点：

|场景特点|PostgreSQL 是否适合|
|---|---|
|数据结构比较清晰|适合|
|数据之间有关联关系|适合|
|需要复杂查询|适合|
|需要事务保证一致性|适合|
|需要权限控制|适合|
|需要长期稳定保存数据|适合|
|需要支持 JSON 等灵活字段|也适合|

当然，PostgreSQL 不是所有问题的唯一答案。

如果只是临时保存一个很小的配置文件，可能直接用 JSON 文件就够了。

如果是极大规模的日志流处理，可能还需要 Kafka、ClickHouse、Elasticsearch 等工具配合。

如果是纯缓存场景，Redis 可能更合适。

但在大多数后端应用中，PostgreSQL 都可以作为核心数据存储系统。

---

### PostgreSQL 与 MySQL、SQLite 的简单对比

初学者经常会问：我应该学 PostgreSQL，还是 MySQL？SQLite 又是什么？

这里先做一个入门级对比，不深入讨论底层实现。

|数据库系统|适合场景|直观理解|
|---|---|---|
|PostgreSQL|功能完整、复杂查询、强一致性、真实生产系统|功能强大的专业数据库系统|
|MySQL|Web 应用、传统业务系统、互联网项目|使用广泛的关系型数据库|
|SQLite|小型应用、本地存储、移动端、嵌入式场景|一个轻量级数据库文件|

**PostgreSQL 和 MySQL**

PostgreSQL 和 MySQL 都是常见的关系型数据库，都支持 SQL，都可以用于 Web 后端开发。

MySQL 使用非常广泛，尤其在很多传统 Web 项目中很常见。

PostgreSQL 的特点是标准支持较好、功能完整、扩展能力强，在复杂查询、数据一致性、高级类型、地理信息、JSONB 等方面表现突出。

对于初学者来说，不需要陷入“谁一定更好”的争论。更重要的是先学会关系型数据库的基本思想：表、字段、主键、外键、SQL、事务、索引。掌握这些之后，再迁移到其他关系型数据库会容易很多。

**PostgreSQL 和 SQLite**

SQLite 更轻量。它通常不需要单独启动一个数据库服务，而是把数据保存在一个本地文件中。

它适合：

- 小工具
    
- 移动应用
    
- 桌面软件
    
- 单机项目
    
- 测试环境
    

PostgreSQL 则更适合多人访问、网络连接、权限管理、复杂业务和生产环境。

你可以把 SQLite 理解成一个方便携带的小笔记本，而 PostgreSQL 更像一个完整的图书馆管理系统。

---

### 初学者应该如何理解 PostgreSQL 的学习重点

刚开始学习 PostgreSQL 时，不建议一上来就研究太多高级概念。

比如这些内容虽然重要，但不适合第一天就深入：

- MVCC
    
- 查询优化器
    
- 锁机制
    
- 隔离级别
    
- WAL 日志
    
- 分区表
    
- 复制和高可用
    
- 执行计划调优
    

这些不是不重要，而是需要建立在基本使用经验之上。

更合理的入门顺序是：

|阶段|学习重点|
|---|---|
|第一阶段|理解 PostgreSQL 是什么，能安装和连接|
|第二阶段|会创建数据库、表，能增删改查|
|第三阶段|理解字段类型、主键、约束和表关系|
|第四阶段|掌握常用 SQL 查询、关联查询和统计|
|第五阶段|理解事务、索引、执行计划等机制|
|第六阶段|学习权限、备份、优化、扩展和生产实践|

也就是说，初学者不需要一开始就“理解所有原理”，而是应该先建立使用闭环：

会连接数据库。

会创建表。

会插入数据。

会查询数据。

知道数据之间如何建立关系。

知道出错时大概往哪个方向排查。

等你真的写过一些 SQL、设计过几张表、遇到过一些错误之后，再学习事务、索引、锁、执行计划，就会自然很多。

---

### 本章小结

本章我们没有急着写 PostgreSQL 命令，而是先建立了几个基础认知：

PostgreSQL 是一个关系型数据库管理系统，不是一张表，也不是一条 SQL。

数据库的价值不只是保存数据，而是可靠、有组织、可查询、可管理地保存数据。

SQL 是我们和 PostgreSQL 沟通的主要语言。

PostgreSQL 适合处理结构清晰、关系明确、需要长期保存和复杂查询的数据。

PostgreSQL 与 MySQL、SQLite 都属于数据库系统，但适用场景和能力边界有所不同。

接下来就可以从概念进入实践了。下一章会把 PostgreSQL 真正运行起来，理解服务端、客户端、用户、数据库之间的关系，并完成第一次连接。
## 第 2 章 安装与连接 PostgreSQL：把数据库真正跑起来

上一章我们解决了“PostgreSQL 是什么”：它是一个关系型数据库管理系统，负责可靠地保存、查询和管理数据。

从这一章开始，我们进入实践阶段。目标不是一次性掌握所有配置，而是先完成一个最重要的闭环：

**安装 PostgreSQL → 启动数据库服务 → 使用客户端连接 → 执行第一条 SQL 验证连接成功。**

初学者在这一章最容易混淆的是：我装好的到底是数据库，还是客户端？为什么有时候能打开 pgAdmin，却连不上数据库？为什么命令行里输入 `psql` 会报错？这些问题都和 PostgreSQL 的基本组成有关。

---

### PostgreSQL 的基本组成：服务端与客户端

PostgreSQL 不是一个“点开就能写 SQL 的单一软件”，它通常由两类角色组成：

|组成部分|负责什么|常见例子|
|---|---|---|
|服务端|真正保存数据、处理 SQL、管理连接|PostgreSQL Server，也就是 `postgres` 进程|
|客户端|帮助人或程序连接数据库、发送 SQL|`psql`、pgAdmin、后端程序、数据库驱动|

官方文档中也明确提到，客户端应用要访问数据库，需要连接到一个正在运行的 PostgreSQL 服务端实例；而 `psql` 是 PostgreSQL 的终端式交互客户端，可以输入并执行 SQL。([PostgreSQL](https://www.postgresql.org/docs/current/app-postgres.html?utm_source=chatgpt.com "PostgreSQL: Documentation: 18: postgres"))

可以把它类比成餐厅：

- PostgreSQL 服务端像后厨，真正负责处理订单、存放食材、做菜。
    
- `psql` 或 pgAdmin 像点餐窗口，负责把你的请求传给后厨。
    
- SQL 像菜单上的点餐语言。
    
- 数据库里的表和数据像后厨管理的食材和菜品记录。
    

所以，当你“连接 PostgreSQL”时，本质上是：

客户端通过主机、端口、用户名、密码、数据库名等信息，连接到 PostgreSQL 服务端。

一个最常见的本地连接信息长这样：

|参数|常见值|含义|
|---|---|---|
|Host|`localhost` 或 `127.0.0.1`|PostgreSQL 服务运行在哪台机器上|
|Port|`5432`|PostgreSQL 默认监听端口|
|User|`postgres` 或你创建的用户|用哪个数据库用户登录|
|Password|安装或创建用户时设置的密码|登录凭证|
|Database|`postgres` 或某个业务数据库|要进入哪个数据库|

这里要特别注意两个概念：

**数据库用户不是操作系统用户。**

你的电脑登录用户可能叫 `zhangsan`，但 PostgreSQL 里的数据库用户可能叫 `postgres`、`app_user`、`blog_user`。它们不是一回事。

**数据库服务启动了，客户端才能连上。**

如果服务端没有运行，`psql`、pgAdmin、后端程序都无法正常连接。官方文档也强调，在任何人访问数据库之前，必须先启动数据库服务。([PostgreSQL](https://www.postgresql.org/docs/current/server-start.html?utm_source=chatgpt.com "PostgreSQL: Documentation: 18: 18.3. Starting the Database Server"))

---

### 本地安装方式概览

PostgreSQL 可以在 Windows、macOS、Linux 等系统上安装。官方下载页提供了不同平台的软件包、安装器或源码包。([PostgreSQL](https://www.postgresql.org/download/?utm_source=chatgpt.com "PostgreSQL: Downloads"))

对于初学者，推荐先选择最容易成功的安装方式，不要一开始就追求复杂部署。

|系统或方式|推荐方式|适合人群|
|---|---|---|
|Windows|官方下载页提供的安装器|初学者、希望图形化安装|
|macOS|官方安装包或 Homebrew|有基础命令行经验的用户|
|Linux|系统包管理器或 PostgreSQL 官方软件源|熟悉 Linux 的用户|
|Docker|使用 PostgreSQL 镜像|已经熟悉 Docker 的开发者|

官方文档也提到，Linux 平台通常可以通过系统包管理器安装 PostgreSQL，这种方式能更好地与系统服务、补丁更新等机制集成。([PostgreSQL](https://www.postgresql.org/download/linux/?utm_source=chatgpt.com "PostgreSQL: Linux downloads (other)"))

本笔记后续会尽量使用通用 SQL 和 `psql` 命令，不强依赖某一个操作系统。你只需要保证本地有一个能连接的 PostgreSQL 服务即可。

**Windows 安装思路**

Windows 用户通常可以使用图形化安装器。安装过程中常见配置包括：

|配置项|建议|
|---|---|
|Installation Directory|使用默认路径即可|
|Components|初学阶段建议保留默认选项|
|Data Directory|使用默认路径即可|
|Password|给默认超级用户 `postgres` 设置密码|
|Port|使用默认 `5432`|
|Locale|使用默认即可|

安装完成后，通常会得到：

- PostgreSQL Server
    
- `psql` 命令行工具
    
- pgAdmin 图形化管理工具
    
- Stack Builder，可暂时不用
    

初学阶段最重要的是记住安装时设置的 `postgres` 用户密码。

**macOS 安装思路**

如果你使用 Homebrew，常见安装方式是：

```bash
brew install postgresql
```

这条命令在做什么：

它通过 Homebrew 安装 PostgreSQL 相关程序，包括服务端程序和客户端工具。

关键逻辑是什么：

Homebrew 会把 PostgreSQL 安装到自己的管理目录中，并提供命令行工具，例如 `psql`。

为什么这样写：

对于熟悉 macOS 命令行的用户，Homebrew 安装和升级软件比较方便。

运行结果或预期现象：

安装完成后，通常可以在终端执行：

```bash
psql --version
```

如果输出类似下面的内容，说明 `psql` 客户端工具已经可用：

```text
psql (PostgreSQL) 18.x
```

版本号不必和示例完全一致，以你本机实际安装版本为准。

初学者容易犯的错：

- 安装完成后没有启动 PostgreSQL 服务。
    
- 终端提示 `psql: command not found`，通常是路径环境变量没有配置好，或安装没有成功。
    
- 把安装了 `psql` 误认为数据库服务已经启动。`psql` 是客户端工具，不等于服务端正在运行。
    

**Linux 安装思路**

在 Ubuntu 或 Debian 系统中，常见安装方式类似：

```bash
sudo apt update
sudo apt install postgresql postgresql-client
```

这段命令在做什么：

第一行更新软件包索引，第二行安装 PostgreSQL 服务端和客户端工具。

关键逻辑是什么：

`postgresql` 通常包含数据库服务端，`postgresql-client` 通常包含 `psql` 等客户端工具。

为什么这样写：

Linux 上用包管理器安装可以让 PostgreSQL 更好地融入系统服务管理，例如使用 `systemctl` 启动或停止服务。

运行结果或预期现象：

安装完成后，系统中应该有 PostgreSQL 服务，并且可以执行：

```bash
psql --version
```

看到版本信息表示客户端工具可用。

初学者容易犯的错：

- 只安装了客户端，没有安装服务端。
    
- 服务没有启动。
    
- 当前 Linux 用户和 PostgreSQL 默认用户权限关系不清楚。
    
- 用 `root` 用户直接乱改数据库配置文件，导致服务启动失败。
    

**Docker 安装思路**

如果你已经熟悉 Docker，也可以用容器运行 PostgreSQL：

```bash
docker run --name pg-demo \
  -e POSTGRES_PASSWORD=postgres \
  -p 5432:5432 \
  -d postgres
```

这段命令在做什么：

它启动一个名为 `pg-demo` 的 PostgreSQL 容器，并设置默认用户 `postgres` 的密码为 `postgres`，同时把容器内的 `5432` 端口映射到本机的 `5432` 端口。

关键逻辑是什么：

`-e POSTGRES_PASSWORD=postgres` 设置数据库密码。

`-p 5432:5432` 让本机客户端可以通过 `localhost:5432` 连接到容器里的 PostgreSQL。

`-d postgres` 表示使用官方 PostgreSQL 镜像并在后台运行。

为什么这样写：

Docker 方式不会把数据库直接安装到操作系统中，适合快速测试和隔离环境。

运行结果或预期现象：

执行成功后，可以用下面命令查看容器是否运行：

```bash
docker ps
```

如果能看到 `pg-demo`，说明容器正在运行。

初学者容易犯的错：

- 本机已经有 PostgreSQL 占用了 `5432` 端口，导致容器启动失败。
    
- 忘记 `POSTGRES_PASSWORD`，后续无法登录。
    
- 删除容器后数据也丢了，因为没有挂载数据卷。初学测试可以先不处理，真实项目必须重视数据持久化。
    

---

### 启动服务并检查 PostgreSQL 是否可用

安装完成后，下一步不是马上写 SQL，而是确认 PostgreSQL 服务端是否正在运行。

在很多系统中，PostgreSQL 会作为后台服务运行。官方文档提到，如果你使用预打包版本安装 PostgreSQL，它通常会按照操作系统约定提供后台运行方式。([PostgreSQL](https://www.postgresql.org/docs/current/server-start.html?utm_source=chatgpt.com "PostgreSQL: Documentation: 18: 18.3. Starting the Database Server"))

在 Linux 中，可以尝试：

```bash
sudo systemctl status postgresql
```

这条命令在做什么：

它查看 PostgreSQL 系统服务的运行状态。

关键逻辑是什么：

`systemctl` 是很多 Linux 发行版管理系统服务的工具，`status` 用来查看服务是否正在运行。

为什么这样写：

在连接数据库前，先确认服务端是否启动，可以减少很多“连接失败”的排查成本。

运行结果或预期现象：

如果服务正常运行，你通常会看到类似 `active (running)` 的状态。

初学者容易犯的错：

- 看到 `inactive` 或 `failed` 后继续尝试连接数据库。
    
- 没有权限执行命令，需要加 `sudo`。
    
- 不同系统服务名可能略有差异，例如某些环境中服务名带版本号。
    

如果要启动服务，可以尝试：

```bash
sudo systemctl start postgresql
```

这条命令在做什么：

它启动 PostgreSQL 服务。

关键逻辑是什么：

只有服务端运行起来，客户端才能建立连接。

为什么这样写：

安装完成后，服务可能没有自动启动；手动启动可以确保当前环境可用。

运行结果或预期现象：

命令执行成功通常不会输出太多内容。你可以再执行：

```bash
sudo systemctl status postgresql
```

确认状态变成 `active (running)`。

初学者容易犯的错：

- 以为命令没有输出就是失败。很多 Linux 服务管理命令成功时不会打印明显信息。
    
- 启动失败后没有查看错误日志。
    
- 端口被占用，导致服务无法启动。
    

PostgreSQL 还提供了一个专门检查服务连接状态的工具：`pg_isready`。官方文档说明，`pg_isready` 用于检查 PostgreSQL 服务器的连接状态，并通过退出状态表示服务器是否接受连接。([PostgreSQL](https://www.postgresql.org/docs/current/app-pg-isready.html?utm_source=chatgpt.com "PostgreSQL: Documentation: 18: pg_isready"))

```bash
pg_isready -h localhost -p 5432
```

这条命令在做什么：

它检查本机 `5432` 端口上的 PostgreSQL 服务是否准备好接受连接。

关键逻辑是什么：

`-h localhost` 指定主机，`-p 5432` 指定端口。

为什么这样写：

`pg_isready` 比直接登录更轻量，适合先判断服务是否可连。

运行结果或预期现象：

如果服务正常，可能会看到：

```text
localhost:5432 - accepting connections
```

这表示 PostgreSQL 服务正在接受连接。

初学者容易犯的错：

- 把 `accepting connections` 理解成“用户名和密码一定正确”。它只能说明服务可连接，不代表你的登录账号一定正确。
    
- 使用了错误端口，例如服务实际运行在 `5433`。
    
- Docker 场景下容器没有正确映射端口。
    

---

### 使用 psql 连接 PostgreSQL

`psql` 是学习 PostgreSQL 时非常重要的命令行工具。官方文档把它描述为 PostgreSQL 的终端式前端工具，可以交互式输入查询、发送给 PostgreSQL 并查看结果。([PostgreSQL](https://www.postgresql.org/docs/current/app-psql.html?utm_source=chatgpt.com "PostgreSQL: Documentation: 18: psql"))

虽然图形化工具更直观，但我建议初学者至少掌握 `psql` 的基本用法。原因是：

- 它更接近数据库本身。
    
- 它适合学习 SQL。
    
- 它在服务器环境中很常见。
    
- 很多教程、文档和排查命令都基于 `psql`。
    

连接 PostgreSQL 的基本命令格式是：

```bash
psql -h localhost -p 5432 -U postgres -d postgres
```

这条命令在做什么：

它使用 `postgres` 用户连接本机 `5432` 端口上的 `postgres` 数据库。

关键逻辑是什么：

|参数|含义|
|---|---|
|`-h localhost`|连接本机 PostgreSQL 服务|
|`-p 5432`|使用默认端口|
|`-U postgres`|使用 `postgres` 数据库用户|
|`-d postgres`|连接名为 `postgres` 的数据库|

为什么这样写：

`postgres` 通常是初始安装时创建的默认超级用户，`postgres` 数据库通常也是默认存在的维护数据库。初学阶段用它验证连接比较方便。

运行结果或预期现象：

如果连接成功，你会进入一个类似这样的交互界面：

```text
postgres=#
```

这个提示符说明你已经进入 PostgreSQL，可以开始输入 SQL 或 `psql` 内置命令。

初学者容易犯的错：

- 少写了 `-U`，结果 PostgreSQL 尝试用当前操作系统用户名连接。
    
- 把数据库用户密码和电脑登录密码混淆。
    
- 数据库名写错，导致提示数据库不存在。
    
- 服务没启动，导致连接被拒绝。
    

进入 `psql` 后，可以先执行一条最简单的 SQL：

```sql
SELECT version();
```

这条 SQL 在做什么：

它查询当前 PostgreSQL 服务端的版本信息。

关键逻辑是什么：

`SELECT` 用来查询数据或表达式，`version()` 是 PostgreSQL 提供的函数，用来返回版本和构建信息。

为什么这样写：

这是验证“已经成功连接到 PostgreSQL 服务端”的常用方式。

运行结果或预期现象：

你会看到类似这样的结果：

```text
                                                   version
-------------------------------------------------------------------------------------------------------------
 PostgreSQL 18.x ...
(1 row)
```

版本号和后面的系统信息会因你的安装环境而不同。

初学者容易犯的错：

- 忘记 SQL 末尾的分号 `;`。在 `psql` 中，SQL 通常要用分号结束。
    
- 输入了中文分号 `；`，导致 SQL 无法正常结束。
    
- 以为没有立刻返回结果就是卡住了，其实可能是还没输入分号。
    

还可以查看当前连接信息：

```sql
\conninfo
```

这不是 SQL，而是 `psql` 的元命令。

它在做什么：

它显示当前连接的是哪个数据库、哪个用户、哪个主机和哪个端口。

关键逻辑是什么：

以反斜杠 `\` 开头的命令通常是 `psql` 自己提供的辅助命令，不会直接作为 SQL 发给数据库执行。

为什么这样写：

初学者经常搞不清自己连到了哪个数据库，`\conninfo` 可以快速确认当前上下文。

运行结果或预期现象：

你会看到类似：

```text
You are connected to database "postgres" as user "postgres" on host "localhost" at port "5432".
```

初学者容易犯的错：

- 把 `\conninfo` 当成普通 SQL，在其他工具里执行可能不支持。
    
- 忘记反斜杠。
    
- 以为 `psql` 元命令也必须加分号。大多数 `psql` 元命令不需要分号。
    

常用的几个 `psql` 入门命令如下：

|命令|作用|
|---|---|
|`\l`|查看数据库列表|
|`\c 数据库名`|切换数据库|
|`\dt`|查看当前数据库中的表|
|`\d 表名`|查看表结构|
|`\conninfo`|查看当前连接信息|
|`\q`|退出 `psql`|

例如退出 `psql`：

```sql
\q
```

这条命令在做什么：

退出当前 `psql` 交互环境，回到系统终端。

关键逻辑是什么：

`\q` 是 `psql` 的退出命令。

为什么这样写：

不要直接关闭终端窗口，使用 `\q` 更清楚，也能避免误以为数据库服务被关闭。

运行结果或预期现象：

你会回到普通命令行提示符。

初学者容易犯的错：

- 以为退出 `psql` 就是关闭 PostgreSQL 服务。不是，`psql` 只是客户端，退出客户端不会关闭服务端。
    
- 输入 `exit`，在某些情况下不如 `\q` 明确。
    
- 在 SQL 还没结束时输入 `\q`，可能因为当前输入状态混乱而没有按预期执行。
    

---

### 创建一个专门用于学习的数据库用户

在很多安装教程中，初学者会直接使用 `postgres` 用户学习所有内容。这样做在本地练习阶段可以接受，但要尽早建立一个意识：

**`postgres` 通常是超级用户，不应该在真实项目中随便使用。**

更好的做法是创建一个普通学习用户，例如 `learn_pg`。

PostgreSQL 提供了 `createuser` 工具，用于创建新的 PostgreSQL 用户，更准确地说是角色；官方文档也提醒，超级用户权限不应轻易授予。([PostgreSQL](https://www.postgresql.org/docs/current/app-createuser.html?utm_source=chatgpt.com "PostgreSQL: Documentation: 18: createuser"))

可以使用下面命令创建用户：

```bash
createuser -U postgres -P learn_pg
```

这条命令在做什么：

它使用已有的 `postgres` 用户连接数据库，并创建一个名为 `learn_pg` 的新数据库用户。

关键逻辑是什么：

`-U postgres` 表示用 `postgres` 用户执行创建操作。

`-P` 表示为新用户设置密码。

`learn_pg` 是新用户名称。

为什么这样写：

让后续学习不完全依赖超级用户，逐步接近真实项目中的权限习惯。

运行结果或预期现象：

命令会提示你输入新用户密码，并再次确认密码。输入密码时通常不会显示字符，这是正常现象。

初学者容易犯的错：

- 以为输入密码没反应，其实终端故意不显示。
    
- 当前用户没有创建角色的权限。
    
- 把 `-U postgres` 理解成创建名为 `postgres` 的用户，其实它表示“以 postgres 身份连接”。
    

接着创建一个学习用数据库：

```bash
createdb -U postgres -O learn_pg learn_pg_db
```

这条命令在做什么：

它创建一个名为 `learn_pg_db` 的数据库，并把所有者设置为 `learn_pg`。

关键逻辑是什么：

`-O learn_pg` 表示数据库所有者是 `learn_pg`。

最后的 `learn_pg_db` 是要创建的数据库名。

为什么这样写：

让学习用户拥有自己的数据库，后续建表、插入数据、查询数据都可以在这个数据库里完成。

运行结果或预期现象：

命令成功时通常不会输出明显信息。可以用下面命令验证连接：

```bash
psql -h localhost -p 5432 -U learn_pg -d learn_pg_db
```

如果能进入 `learn_pg_db=>` 这样的提示符，说明用户和数据库都可以正常使用。

初学者容易犯的错：

- 数据库已经存在，重复创建会报错。
    
- 用户不存在，导致 `-O learn_pg` 失败。
    
- 忘记用户密码。
    
- 用 `learn_pg` 去创建数据库，但这个用户没有 `CREATEDB` 权限。
    

如果你暂时不想创建新用户，也可以先继续使用 `postgres` 用户学习。只是要记住：后续讲权限和安全时，我们会专门回到这个问题。

---

### 使用图形化工具连接 PostgreSQL

除了 `psql`，初学者也可以使用图形化工具。最常见的是 pgAdmin。

pgAdmin 是 PostgreSQL 常用的开源管理工具，官方介绍中提到它可以通过图形界面创建、管理和查询 PostgreSQL 对象，也提供查询工具、语法高亮、自动补全等能力。([pgAdmin](https://www.pgadmin.org/?utm_source=chatgpt.com "pgAdmin - PostgreSQL Tools"))

图形化工具的优点是：

- 更容易查看数据库、表、字段。
    
- 可以通过界面执行 SQL。
    
- 查询结果以表格形式展示。
    
- 适合观察数据库结构。
    

但它也有缺点：

- 容易让初学者忽略 SQL 本身。
    
- 不同工具界面不同，学习迁移成本略高。
    
- 服务器环境中不一定有图形界面。
    

所以建议是：

**用 pgAdmin 辅助观察，用 psql 和 SQL 建立基本功。**

在 pgAdmin 中连接本地 PostgreSQL，一般需要填写这些信息：

|配置项|示例|
|---|---|
|Name|`Local PostgreSQL`|
|Host name/address|`localhost`|
|Port|`5432`|
|Maintenance database|`postgres` 或 `learn_pg_db`|
|Username|`postgres` 或 `learn_pg`|
|Password|对应用户的密码|

连接成功后，可以在左侧对象树中看到服务器、数据库、模式、表等对象。

在 pgAdmin 的 Query Tool 中执行：

```sql
SELECT current_database(), current_user;
```

这条 SQL 在做什么：

它查询当前连接的数据库名和当前登录的数据库用户。

关键逻辑是什么：

`current_database()` 返回当前数据库名，`current_user` 返回当前用户。

为什么这样写：

图形化工具中更容易误连到其他数据库，这条 SQL 可以快速确认当前上下文。

运行结果或预期现象：

你会看到类似：

|current_database|current_user|
|---|---|
|learn_pg_db|learn_pg|

初学者容易犯的错：

- 在 pgAdmin 中选中了一个数据库，却在另一个数据库的 Query Tool 里执行 SQL。
    
- 密码保存错误，导致反复连接失败。
    
- 连接名 `Name` 只是 pgAdmin 里的显示名称，不等于数据库名。
    
- 把左侧看到的 `postgres` 服务器节点误认为已经进入某个具体数据库。
    

---

### 常见连接错误与排查思路

初学 PostgreSQL，连接失败非常常见。不要一看到报错就慌，连接问题通常可以按固定顺序排查。

可以按这五个问题逐步检查：

1. PostgreSQL 服务端是否启动？
    
2. 主机地址是否正确？
    
3. 端口是否正确？
    
4. 用户名和密码是否正确？
    
5. 数据库名是否正确？
    

**错误一：connection refused**

常见报错类似：

```text
psql: error: connection to server at "localhost" (::1), port 5432 failed: Connection refused
```

这通常说明客户端找到了主机和端口，但没有成功连接到 PostgreSQL 服务。

可能原因：

- PostgreSQL 服务没启动。
    
- 端口不是 `5432`。
    
- Docker 容器没运行。
    
- 端口映射没有配置正确。
    
- 防火墙或网络规则阻止连接。
    

可以先检查：

```bash
pg_isready -h localhost -p 5432
```

这条命令在做什么：

它检查本机 `5432` 端口上的 PostgreSQL 是否接受连接。

关键逻辑是什么：

先确认服务状态，再排查用户名和密码，可以避免方向错误。

为什么这样写：

如果服务都没有接受连接，就没必要继续怀疑 SQL 写错了。

运行结果或预期现象：

如果看到：

```text
localhost:5432 - no response
```

或连接被拒绝，就说明服务端或端口层面有问题。

初学者容易犯的错：

- 反复修改密码，但真正问题是服务没启动。
    
- 改 SQL，但连接阶段根本还没执行 SQL。
    
- Docker 容器已经退出，却以为还在运行。
    

**错误二：password authentication failed**

常见报错类似：

```text
FATAL:  password authentication failed for user "postgres"
```

这说明 PostgreSQL 服务是能连上的，但用户名或密码验证失败。

可能原因：

- 密码输入错了。
    
- 连接的用户不是你以为的那个用户。
    
- 安装时设置的 `postgres` 密码忘记了。
    
- 使用了错误的认证方式或配置。
    

正确排查方式：

先确认命令中的用户是谁：

```bash
psql -h localhost -p 5432 -U postgres -d postgres
```

这条命令在做什么：

它明确指定使用 `postgres` 用户连接 `postgres` 数据库。

关键逻辑是什么：

加上 `-U postgres` 可以避免 `psql` 默认使用当前操作系统用户名。

为什么这样写：

很多初学者少写 `-U`，导致连接用户不是自己以为的用户。

运行结果或预期现象：

如果密码正确，会进入 `postgres=#` 提示符。

初学者容易犯的错：

- 把电脑登录密码当成数据库密码。
    
- 以为用户名 `postgres` 的密码一定也是 `postgres`。
    
- 输入密码时看到屏幕没有显示字符，就以为没有输入成功。
    

**错误三：database does not exist**

常见报错类似：

```text
FATAL:  database "learn_pg_db" does not exist
```

这说明用户名可能是对的，但你要连接的数据库不存在。

可以先连接默认数据库：

```bash
psql -h localhost -p 5432 -U postgres -d postgres
```

进入后执行：

```sql
\l
```

这条命令在做什么：

它列出当前 PostgreSQL 实例中的数据库。

关键逻辑是什么：

`\l` 是 `psql` 元命令，用于查看数据库列表。

为什么这样写：

先确认数据库是否真的存在，再决定是改连接参数还是创建数据库。

运行结果或预期现象：

你会看到一个数据库列表，其中可能包括 `postgres`、`template0`、`template1`，以及你自己创建的数据库。

初学者容易犯的错：

- 以为创建了用户就自动创建了同名数据库。
    
- 数据库名拼写错误。
    
- 在另一个 PostgreSQL 实例或 Docker 容器里创建了数据库，却连接到了本机另一个服务。
    

**错误四：role does not exist**

常见报错类似：

```text
FATAL:  role "learn_pg" does not exist
```

这说明你指定的数据库用户不存在。

可以先用已有管理员用户连接，然后查看角色：

```sql
\du
```

这条命令在做什么：

它列出当前 PostgreSQL 实例中的角色，也就是数据库用户及其权限信息。

关键逻辑是什么：

PostgreSQL 中“用户”本质上属于“角色”的一种使用方式。

为什么这样写：

连接前先确认用户是否存在，可以避免盲目重试密码。

运行结果或预期现象：

如果 `learn_pg` 存在，你会在角色列表中看到它。

初学者容易犯的错：

- 在操作系统里创建了用户，以为 PostgreSQL 里也自动有这个用户。
    
- 在另一个数据库实例里创建了用户。
    
- 用户名大小写不一致。PostgreSQL 默认会把未加双引号的标识符转成小写。
    

**错误五：psql: command not found**

这不是数据库连接失败，而是系统找不到 `psql` 命令。

可能原因：

- 没有安装 PostgreSQL 客户端工具。
    
- 安装了但命令没有加入 PATH。
    
- 当前终端没有刷新环境变量。
    
- Windows 中没有使用 PostgreSQL 安装目录下的命令行环境。
    

可以尝试：

```bash
psql --version
```

这条命令在做什么：

它检查系统是否能找到 `psql`，并显示版本信息。

关键逻辑是什么：

如果系统能识别 `psql`，至少说明客户端工具可用。

为什么这样写：

先确认客户端工具存在，再排查连接参数。

运行结果或预期现象：

成功时会输出 `psql (PostgreSQL) ...`。

初学者容易犯的错：

- 把“找不到 psql”误认为“PostgreSQL 服务坏了”。
    
- 只安装了图形化工具，没有安装命令行客户端。
    
- 在 Windows 中环境变量没有配置好。
    

---

### 本章小结

这一章我们把 PostgreSQL 从“概念”推进到了“可连接的系统”。

你需要记住几个关键点：

- PostgreSQL 分为服务端和客户端。
    
- 服务端负责真正保存和处理数据。
    
- `psql`、pgAdmin、后端程序都属于客户端。
    
- 连接 PostgreSQL 通常需要主机、端口、用户、密码和数据库名。
    
- 本地默认端口通常是 `5432`。
    
- `psql` 是非常重要的学习工具。
    
- pgAdmin 可以辅助观察数据库结构，但不要完全替代 SQL 学习。
    
- 连接失败时，优先按“服务、主机、端口、用户、密码、数据库名”的顺序排查。
    

到这里，你应该已经能完成一次基本连接，并知道自己连接的是哪个数据库、使用的是哪个用户。

下一章我们会开始真正操作数据：创建第一个数据库表，插入几条数据，然后用 `SELECT` 查询出来。也就是说，从下一章开始，PostgreSQL 不再只是“能连上”，而是开始真正帮我们管理业务数据。
## 第 3 章 第一个数据库：创建表、插入数据与查询数据

前两章我们已经完成了两个准备动作：先理解 PostgreSQL 是一个关系型数据库管理系统，再把 PostgreSQL 服务端和客户端连接起来。

这一章开始，我们真正操作数据。

本章的目标是完成一个最小闭环：

**创建数据库 → 进入数据库 → 创建表 → 插入数据 → 查询数据 → 修改数据 → 删除数据。**

这个闭环非常重要。后面无论学习表设计、关联查询、事务、索引，都是在这个基础上继续扩展。

---

### 创建数据库和切换数据库

在 PostgreSQL 中，数据库是存放一组相关数据的空间。

例如，一个博客系统可以有一个数据库，一个商城系统也可以有一个数据库。每个数据库里可以有很多表，每张表保存一种类型的数据。

上一章我们建议创建一个学习用数据库：

```bash
createdb -U postgres -O learn_pg learn_pg_db
```

这段命令在做什么：

它创建了一个名为 `learn_pg_db` 的数据库，并把这个数据库的所有者设置为 `learn_pg` 用户。

关键逻辑是什么：

`createdb` 是 PostgreSQL 提供的命令行工具，用来创建数据库。

`-U postgres` 表示用 `postgres` 用户执行创建操作。

`-O learn_pg` 表示新数据库归 `learn_pg` 用户所有。

`learn_pg_db` 是数据库名称。

为什么这样写：

我们不直接把所有练习都放在默认的 `postgres` 数据库里，而是创建一个专门用于学习的数据库。这样做更清晰，也更接近真实项目习惯。

运行结果或预期现象：

命令成功时通常不会输出内容。可以用下面命令连接它：

```bash
psql -h localhost -p 5432 -U learn_pg -d learn_pg_db
```

初学者容易犯的错：

- 以为命令没有输出就是失败。很多 PostgreSQL 命令成功时不会显示明显信息。
    
- 忘记 `-d learn_pg_db`，结果连接到了其他数据库。
    
- 用户 `learn_pg` 不存在，导致创建数据库失败。
    
- 数据库已经存在，再次执行创建命令会报错。
    

连接成功后，你可能会看到类似提示符：

```text
learn_pg_db=>
```

这个提示符说明你当前已经进入 `learn_pg_db` 数据库。

在 `psql` 中，可以用下面命令查看当前连接信息：

```sql
\conninfo
```

这条命令在做什么：

它显示当前连接的数据库、用户、主机和端口。

关键逻辑是什么：

`\conninfo` 是 `psql` 的元命令，不是标准 SQL。它由 `psql` 客户端解释执行，用来帮助我们确认当前连接环境。

为什么这样写：

初学者经常在错误的数据库里执行 SQL。每次开始练习前确认当前数据库，是一个很好的习惯。

运行结果或预期现象：

你可能会看到类似内容：

```text
You are connected to database "learn_pg_db" as user "learn_pg" on host "localhost" at port "5432".
```

初学者容易犯的错：

- 把 `\conninfo` 当成普通 SQL。它只能在 `psql` 里使用，很多图形化工具不支持。
    
- 忘记自己当前连接的是哪个数据库，导致表建错地方。
    
- 以为数据库名和用户名必须相同。它们可以相同，也可以不同。
    

---

### 创建第一张表

进入数据库之后，我们还不能直接插入用户数据，因为数据库里还没有表。

表可以理解为一种结构化的数据容器。比如我们要保存用户，就可以创建一张 `users` 表。

```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    name TEXT NOT NULL,
    email TEXT UNIQUE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

这段 SQL 在做什么：

它创建了一张名为 `users` 的表，用来保存用户数据。

这张表有四个字段：

|字段名|含义|
|---|---|
|`id`|用户编号|
|`name`|用户名称|
|`email`|用户邮箱|
|`created_at`|用户创建时间|

关键逻辑是什么：

`CREATE TABLE users` 表示创建一张名为 `users` 的表。

`id SERIAL PRIMARY KEY` 表示 `id` 是主键，并且可以自动递增。

`name TEXT NOT NULL` 表示用户名称是文本类型，并且不能为空。

`email TEXT UNIQUE NOT NULL` 表示邮箱是文本类型，不能为空，而且不能重复。

`created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP` 表示创建时间默认为当前时间。

为什么这样写：

用户表通常需要一个唯一编号，所以我们设置了 `id`。

用户名称和邮箱通常是必填信息，所以加了 `NOT NULL`。

邮箱通常不能重复注册，所以加了 `UNIQUE`。

创建时间通常由数据库自动记录，不需要每次手动填写，所以使用默认值。

运行结果或预期现象：

如果执行成功，PostgreSQL 会返回类似：

```text
CREATE TABLE
```

这表示表已经创建成功。

初学者容易犯的错：

- 忘记 SQL 末尾的分号 `;`。
    
- 把中文逗号 `，` 写进 SQL。
    
- 字段之间少写逗号。
    
- 表已经存在时再次执行，会报 `relation "users" already exists`。
    
- 把 `TEXT`、`SERIAL`、`TIMESTAMP` 这些数据类型写错。
    

可以用下面命令查看当前数据库中的表：

```sql
\dt
```

这条命令在做什么：

它列出当前数据库中可见的数据表。

关键逻辑是什么：

`\dt` 是 `psql` 的元命令，常用于快速查看当前数据库有哪些表。

为什么这样写：

创建表之后，马上确认表是否存在，可以帮助我们建立清晰反馈。

运行结果或预期现象：

你可能会看到类似：

```text
          List of relations
 Schema | Name  | Type  |  Owner
--------+-------+-------+----------
 public | users | table | learn_pg
```

初学者容易犯的错：

- 在错误的数据库里执行 `\dt`，看不到刚才创建的表。
    
- 以为 `\dt` 是 SQL。它是 `psql` 命令。
    
- 表名写成了大写或加了双引号，导致后续查询时名字不一致。
    

还可以查看表结构：

```sql
\d users
```

这条命令在做什么：

它查看 `users` 表的字段、类型、约束和索引信息。

关键逻辑是什么：

`\d 表名` 是 `psql` 中查看表结构的常用命令。

为什么这样写：

建表后不只要知道表存在，还要确认字段类型和约束是否符合预期。

运行结果或预期现象：

你会看到 `id`、`name`、`email`、`created_at` 等字段，以及主键、唯一约束等信息。

初学者容易犯的错：

- 表名写错。
    
- 当前数据库中没有这张表。
    
- 使用了其他数据库工具时，`\d` 不一定可用。
    

---

### 插入数据

表创建好之后，就可以插入数据了。

先插入一条用户数据：

```sql
INSERT INTO users (name, email)
VALUES ('Alice', 'alice@example.com');
```

这段 SQL 在做什么：

它向 `users` 表中插入一条用户记录，用户名称是 `Alice`，邮箱是 `alice@example.com`。

关键逻辑是什么：

`INSERT INTO users` 表示向 `users` 表插入数据。

`(name, email)` 表示本次要填写的字段。

`VALUES (...)` 表示这些字段对应的值。

为什么这样写：

我们没有手动填写 `id`，因为 `id` 使用了 `SERIAL`，PostgreSQL 会自动生成。

我们也没有手动填写 `created_at`，因为它有默认值 `CURRENT_TIMESTAMP`。

运行结果或预期现象：

执行成功后会看到：

```text
INSERT 0 1
```

这里的 `1` 表示插入了 1 行数据。

初学者容易犯的错：

- 字符串没有用单引号包起来。
    
- 字段数量和值数量不一致。
    
- 邮箱重复，触发 `UNIQUE` 约束报错。
    
- 试图插入空的 `name` 或 `email`，触发 `NOT NULL` 约束报错。
    

再插入几条数据：

```sql
INSERT INTO users (name, email)
VALUES 
    ('Bob', 'bob@example.com'),
    ('Carol', 'carol@example.com'),
    ('David', 'david@example.com');
```

这段 SQL 在做什么：

它一次性向 `users` 表中插入三条用户记录。

关键逻辑是什么：

`VALUES` 后面可以写多组值，每组值代表一行数据。

为什么这样写：

批量插入比一条一条插入更简洁，后续准备测试数据时经常会这样写。

运行结果或预期现象：

执行成功后会看到：

```text
INSERT 0 3
```

这表示成功插入了 3 行数据。

初学者容易犯的错：

- 多组值之间忘记逗号。
    
- 最后一组值后面多写了不该写的逗号。
    
- 某一行邮箱重复，导致整条插入语句失败。
    
- 字段顺序和值顺序对不上。
    

错误示例：

```sql
INSERT INTO users (name, email)
VALUES ('Eve');
```

这段 SQL 在做什么：

它试图只给 `name` 和 `email` 两个字段提供一个值。

关键逻辑是什么：

字段列表里有两个字段，但 `VALUES` 里只有一个值，数量不匹配。

为什么这是错误写法：

PostgreSQL 不知道 `'Eve'` 应该只对应 `name`，还是还缺少 `email`。字段和值必须一一对应。

运行结果或预期现象：

会出现类似错误：

```text
ERROR:  INSERT has more target columns than expressions
```

初学者容易犯的错：

- 以为没写的字段会自动为空。只有允许为空或设置了默认值的字段才可以省略。
    
- 省略了必填字段，例如 `email`。
    
- 不检查错误信息，只反复重试同一条 SQL。
    

正确写法是：

```sql
INSERT INTO users (name, email)
VALUES ('Eve', 'eve@example.com');
```

这段 SQL 在做什么：

它同时提供了 `name` 和 `email` 两个字段的值。

关键逻辑是什么：

字段数量和值数量一致，且都满足表中的约束。

为什么这样写：

这是插入一条完整用户数据的基本形式。

运行结果或预期现象：

执行成功后会看到：

```text
INSERT 0 1
```

初学者容易犯的错：

- 邮箱已经存在时仍然插入，会触发唯一约束错误。
    
- 把字符串写成双引号。PostgreSQL 中，字符串通常使用单引号，双引号常用于标识符。
    

---

### 查询数据

插入数据之后，我们要把数据查出来。

最简单的查询是：

```sql
SELECT * FROM users;
```

这段 SQL 在做什么：

它查询 `users` 表中的所有字段和所有数据。

关键逻辑是什么：

`SELECT` 表示查询。

`*` 表示所有字段。

`FROM users` 表示从 `users` 表中查询。

为什么这样写：

这是最简单的查看表数据方式，适合刚插入数据后快速确认结果。

运行结果或预期现象：

你可能会看到类似结果：

```text
 id | name  |       email       |         created_at
----+-------+-------------------+----------------------------
  1 | Alice | alice@example.com | 2026-05-06 10:15:20.123456
  2 | Bob   | bob@example.com   | 2026-05-06 10:15:25.123456
  3 | Carol | carol@example.com | 2026-05-06 10:15:25.123456
  4 | David | david@example.com | 2026-05-06 10:15:25.123456
  5 | Eve   | eve@example.com   | 2026-05-06 10:16:10.123456
```

初学者容易犯的错：

- 以为 `SELECT *` 是最佳实践。它适合学习和临时查看，但真实项目中通常建议明确写出需要的字段。
    
- 表名写错。
    
- 忘记 `FROM users`。
    
- 没有插入数据，却以为查询失败。空表查询会返回 0 行，不是错误。
    

更推荐的查询方式是明确指定字段：

```sql
SELECT id, name, email
FROM users;
```

这段 SQL 在做什么：

它只查询 `users` 表中的 `id`、`name` 和 `email` 三个字段。

关键逻辑是什么：

`SELECT id, name, email` 表示只返回这些列。

为什么这样写：

真实开发中，明确字段更清晰，也能避免返回不必要的数据。

运行结果或预期现象：

你会看到类似结果：

```text
 id | name  |       email
----+-------+-------------------
  1 | Alice | alice@example.com
  2 | Bob   | bob@example.com
  3 | Carol | carol@example.com
  4 | David | david@example.com
  5 | Eve   | eve@example.com
```

初学者容易犯的错：

- 字段名写错。
    
- 多个字段之间忘记逗号。
    
- 在最后一个字段后面多写逗号。
    

查询时还可以加条件：

```sql
SELECT id, name, email
FROM users
WHERE email = 'alice@example.com';
```

这段 SQL 在做什么：

它从 `users` 表中查询邮箱等于 `alice@example.com` 的用户。

关键逻辑是什么：

`WHERE` 用来筛选数据。

`email = 'alice@example.com'` 是筛选条件。

为什么这样写：

大多数真实查询都不会查询整张表，而是根据条件找到需要的数据。

运行结果或预期现象：

如果数据存在，你会看到 Alice 这一行。

```text
 id | name  |       email
----+-------+-------------------
  1 | Alice | alice@example.com
```

初学者容易犯的错：

- 把等号写成编程语言中的 `==`。SQL 中判断相等使用单个 `=`。
    
- 字符串没有加单引号。
    
- 字段名写错。
    
- 数据库中并没有符合条件的数据，返回 0 行，这不是错误。
    

还可以排序：

```sql
SELECT id, name, email
FROM users
ORDER BY id DESC;
```

这段 SQL 在做什么：

它查询用户列表，并按照 `id` 从大到小排序。

关键逻辑是什么：

`ORDER BY` 用来排序。

`DESC` 表示降序。

为什么这样写：

很多列表页面都希望最新的数据排在前面，而自增 `id` 越大通常代表越晚插入。

运行结果或预期现象：

你会看到 `id` 较大的用户排在前面。

初学者容易犯的错：

- 把 `ORDER BY` 写在 `WHERE` 前面。SQL 子句有固定顺序，通常是 `SELECT`、`FROM`、`WHERE`、`ORDER BY`。
    
- 忘记指定排序字段。
    
- 不理解 `ASC` 和 `DESC`：`ASC` 是升序，`DESC` 是降序。
    

---

### 修改数据

数据插入后，可能需要修改。

例如，把 Alice 的名字改成 `Alice Zhang`：

```sql
UPDATE users
SET name = 'Alice Zhang'
WHERE email = 'alice@example.com';
```

这段 SQL 在做什么：

它把邮箱为 `alice@example.com` 的用户名称更新为 `Alice Zhang`。

关键逻辑是什么：

`UPDATE users` 表示更新 `users` 表。

`SET name = 'Alice Zhang'` 表示把 `name` 字段设置为新值。

`WHERE email = 'alice@example.com'` 表示只更新符合这个条件的行。

为什么这样写：

更新数据时一定要明确条件。这里使用唯一邮箱作为条件，可以准确定位一名用户。

运行结果或预期现象：

执行成功后可能会看到：

```text
UPDATE 1
```

表示更新了 1 行数据。

初学者容易犯的错：

- 忘记 `WHERE` 条件，导致整张表所有用户都被修改。
    
- 条件写错，导致更新了 0 行。
    
- 字符串没有加单引号。
    
- 用了不唯一的条件，误改多行数据。
    

错误示例：

```sql
UPDATE users
SET name = 'Unknown';
```

这段 SQL 在做什么：

它会把 `users` 表中所有用户的 `name` 都改成 `Unknown`。

关键逻辑是什么：

这条 SQL 没有 `WHERE` 条件，所以 PostgreSQL 会更新整张表。

为什么这是危险写法：

真实项目中，漏写 `WHERE` 是非常严重的问题，可能导致大量数据被误修改。

运行结果或预期现象：

如果表中有 5 行数据，可能返回：

```text
UPDATE 5
```

这表示 5 行数据都被修改了。

初学者容易犯的错：

- 以为 PostgreSQL 会自动知道你只想修改某一行。
    
- 没有先用 `SELECT` 检查条件会匹配哪些数据。
    
- 在生产数据库中直接执行不带条件的更新语句。
    

更安全的习惯是，更新前先查询：

```sql
SELECT id, name, email
FROM users
WHERE email = 'alice@example.com';
```

这段 SQL 在做什么：

它先查看即将被更新的数据。

关键逻辑是什么：

用同样的 `WHERE` 条件先执行查询，确认匹配结果。

为什么这样写：

这是防止误更新的好习惯。尤其在真实项目中，先查再改非常重要。

运行结果或预期现象：

你应该只看到准备修改的那一行。

初学者容易犯的错：

- 没有检查匹配结果就直接更新。
    
- 查询条件和更新条件不一致。
    
- 查询时看到多行结果，但仍然直接执行更新。
    

---

### 删除数据

删除数据使用 `DELETE`。

例如删除邮箱为 `eve@example.com` 的用户：

```sql
DELETE FROM users
WHERE email = 'eve@example.com';
```

这段 SQL 在做什么：

它从 `users` 表中删除邮箱为 `eve@example.com` 的用户。

关键逻辑是什么：

`DELETE FROM users` 表示从 `users` 表删除数据。

`WHERE email = 'eve@example.com'` 表示只删除符合条件的行。

为什么这样写：

删除操作比更新更危险，所以必须明确条件。这里使用邮箱定位用户。

运行结果或预期现象：

如果删除成功，可能看到：

```text
DELETE 1
```

表示删除了 1 行数据。

初学者容易犯的错：

- 忘记 `WHERE`，删除整张表的数据。
    
- 条件写错，删除了 0 行。
    
- 条件不够精确，删除了多行。
    
- 以为删除后可以随便恢复。没有备份或事务保护时，恢复可能很困难。
    

错误示例：

```sql
DELETE FROM users;
```

这段 SQL 在做什么：

它会删除 `users` 表中的所有数据。

关键逻辑是什么：

没有 `WHERE` 条件时，`DELETE` 会作用于整张表。

为什么这是危险写法：

在真实项目中，这可能直接清空业务数据。

运行结果或预期现象：

如果表中还有 4 行用户数据，可能返回：

```text
DELETE 4
```

表示 4 行都被删除了。

初学者容易犯的错：

- 以为这只是删除某一行。
    
- 没有在执行前备份或确认。
    
- 在图形化工具中选错数据库或选错表。
    

更安全的习惯同样是先查询：

```sql
SELECT id, name, email
FROM users
WHERE email = 'eve@example.com';
```

这段 SQL 在做什么：

它先确认即将删除的是哪一行数据。

关键逻辑是什么：

先使用查询验证 `WHERE` 条件，再把同样的条件用于删除。

为什么这样写：

删除操作不可轻视。先查再删可以显著降低误删风险。

运行结果或预期现象：

你应该只看到准备删除的那一行。

初学者容易犯的错：

- 查询条件和删除条件不一致。
    
- 查询时发现多行匹配，但仍然继续删除。
    
- 删除后才发现连错了数据库。
    

---

### 初学者最常见的 SQL 错误

这一章已经接触了 `CREATE TABLE`、`INSERT`、`SELECT`、`UPDATE`、`DELETE`。这些都是最基础、最常用的 SQL。

初学者在这里经常会遇到一些看起来简单但很烦人的错误。

**忘记分号**

错误写法：

```sql
SELECT * FROM users
```

这段 SQL 在做什么：

它本来想查询 `users` 表的所有数据，但没有用分号结束。

关键逻辑是什么：

在 `psql` 中，SQL 通常要以分号 `;` 作为结束标志。

为什么这是错误写法：

没有分号时，`psql` 可能认为你还没有输入完 SQL，于是继续等待。

运行结果或预期现象：

你可能会看到提示符从：

```text
learn_pg_db=>
```

变成类似：

```text
learn_pg_db->
```

这表示 `psql` 还在等待你继续输入。

初学者容易犯的错：

- 以为 PostgreSQL 卡住了。
    
- 反复按回车。
    
- 不知道补一个分号就可以继续执行。
    

正确写法：

```sql
SELECT * FROM users;
```

这段 SQL 在做什么：

它完整地查询 `users` 表中的所有数据。

关键逻辑是什么：

末尾的分号告诉 `psql`：这条 SQL 已经结束，可以执行了。

为什么这样写：

这是在 `psql` 中执行 SQL 的基本习惯。

运行结果或预期现象：

会返回 `users` 表中的数据。

初学者容易犯的错：

- 使用中文分号 `；`。
    
- 在某些图形化工具中不写分号也能运行，于是到了 `psql` 中不适应。
    

**字符串使用了双引号**

错误写法：

```sql
SELECT id, name, email
FROM users
WHERE email = "alice@example.com";
```

这段 SQL 在做什么：

它本来想查询邮箱为 `alice@example.com` 的用户。

关键逻辑是什么：

在 PostgreSQL 中，单引号通常用于字符串，双引号通常用于标识符，例如表名、字段名。

为什么这是错误写法：

`"alice@example.com"` 会被 PostgreSQL 理解成一个标识符，而不是字符串值。

运行结果或预期现象：

可能会出现类似错误：

```text
ERROR:  column "alice@example.com" does not exist
```

初学者容易犯的错：

- 把 JavaScript、Java、Python 中的字符串写法习惯带到 SQL 里。
    
- 不理解单引号和双引号在 SQL 中的区别。
    
- 看到错误里有 `column does not exist`，却不知道是字符串引号写错了。
    

正确写法：

```sql
SELECT id, name, email
FROM users
WHERE email = 'alice@example.com';
```

这段 SQL 在做什么：

它查询邮箱等于 `alice@example.com` 的用户。

关键逻辑是什么：

`'alice@example.com'` 是字符串值。

为什么这样写：

SQL 中字符串通常使用单引号，这是最常见、最安全的写法。

运行结果或预期现象：

如果该用户存在，会返回对应行。

初学者容易犯的错：

- 单引号写成中文引号。
    
- 复制代码时引号被编辑器自动转换成弯引号。
    

**表名或字段名写错**

错误写法：

```sql
SELECT username
FROM users;
```

这段 SQL 在做什么：

它试图从 `users` 表中查询 `username` 字段。

关键逻辑是什么：

PostgreSQL 会检查 `users` 表中是否存在名为 `username` 的字段。

为什么这是错误写法：

我们创建表时字段名是 `name`，不是 `username`。

运行结果或预期现象：

会出现类似错误：

```text
ERROR:  column "username" does not exist
```

初学者容易犯的错：

- 记不清字段名。
    
- 在不同教程中混用不同表结构。
    
- 复制 SQL 时没有对应自己的表结构。
    

可以先查看表结构：

```sql
\d users
```

这段命令在做什么：

它查看 `users` 表有哪些字段。

关键逻辑是什么：

通过表结构确认字段名，再写查询语句。

为什么这样写：

当你不确定表结构时，不要靠猜，先查看。

运行结果或预期现象：

你会看到 `id`、`name`、`email`、`created_at` 等字段。

初学者容易犯的错：

- 不看表结构，凭感觉写字段名。
    
- 在错误数据库里查看表结构。
    
- 把 `\d` 当成所有 SQL 工具都支持的命令。
    

**唯一约束冲突**

错误写法：

```sql
INSERT INTO users (name, email)
VALUES ('Another Alice', 'alice@example.com');
```

这段 SQL 在做什么：

它试图插入一个新用户，但邮箱和已有用户重复。

关键逻辑是什么：

我们在创建表时给 `email` 加了 `UNIQUE` 约束，表示邮箱不能重复。

为什么这是错误写法：

重复邮箱违反了数据规则，PostgreSQL 会拒绝插入。

运行结果或预期现象：

可能会出现类似错误：

```text
ERROR:  duplicate key value violates unique constraint
```

初学者容易犯的错：

- 不理解约束是数据库帮我们守住数据规则。
    
- 以为报错是 PostgreSQL 出问题，其实是数据不符合规则。
    
- 重复执行同一条插入语句，导致第二次失败。
    

正确做法是使用不同邮箱：

```sql
INSERT INTO users (name, email)
VALUES ('Another Alice', 'another-alice@example.com');
```

这段 SQL 在做什么：

它插入一个邮箱不重复的新用户。

关键逻辑是什么：

数据满足 `email` 字段的唯一约束。

为什么这样写：

每个用户邮箱应该唯一，数据库通过约束帮助我们防止脏数据进入表中。

运行结果或预期现象：

执行成功后会看到：

```text
INSERT 0 1
```

初学者容易犯的错：

- 不先查询已有数据。
    
- 使用测试数据时反复插入同一邮箱。
    
- 不理解唯一约束和主键一样，都是保证数据可靠性的规则。
    

---

### 本章小结

这一章我们完成了 PostgreSQL 入门中最重要的第一个实践闭环。

你已经看到：

- 数据库用来存放一组相关数据。
    
- 表用来组织某一类结构化数据。
    
- `CREATE TABLE` 可以创建表。
    
- `INSERT` 可以插入数据。
    
- `SELECT` 可以查询数据。
    
- `UPDATE` 可以修改数据。
    
- `DELETE` 可以删除数据。
    
- `WHERE` 条件对修改和删除尤其重要。
    
- 约束可以帮助数据库阻止不合理的数据进入表中。
    

这一章我们创建的 `users` 表还比较简单，但已经包含了几个关键概念：字段、类型、主键、非空、唯一、默认值。

下一章会专门解释这些表结构设计基础。到那时，我们不会只是知道“这段建表 SQL 能运行”，而是要进一步理解：为什么需要主键，为什么字段要选择合适类型，为什么约束对数据质量很重要，以及一张表怎样才算设计得比较合理。
## 第 4 章 表结构设计基础：字段、类型、主键与约束

上一章我们已经创建了第一张 `users` 表，并完成了插入、查询、修改和删除。

当时我们写过这样一段建表 SQL：

```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    name TEXT NOT NULL,
    email TEXT UNIQUE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

这段 SQL 能运行，但对初学者来说，真正重要的问题不是“怎么照着写”，而是：

为什么要有 `id`？

为什么 `email` 要加 `UNIQUE`？

为什么 `name` 要加 `NOT NULL`？

为什么 `created_at` 可以不手动填写？

字段类型是不是随便选一个能存进去就行？

这一章就来专门解释这些问题。

表结构设计是数据库学习中非常关键的一步。因为数据库不只是“存数据的盒子”，它还应该帮助我们**约束数据、保护数据、表达业务规则**。

---

### 表、行、列的直观理解

关系型数据库最核心的组织方式是“表”。

一张表可以理解为一个二维表格：

|id|name|email|created_at|
|---|---|---|---|
|1|Alice|[alice@example.com](mailto:alice@example.com)|2026-05-06 10:15:20|
|2|Bob|[bob@example.com](mailto:bob@example.com)|2026-05-06 10:16:30|

在这个表格里：

|概念|直观理解|示例|
|---|---|---|
|表|存放同一类数据的容器|`users` 表|
|行|一条具体记录|Alice 这个用户|
|列|某个属性|`name`、`email`|
|字段|列的另一种叫法|`created_at` 字段|
|字段类型|这个字段能存什么数据|`TEXT`、`INTEGER`、`TIMESTAMP`|
|约束|这个字段必须遵守什么规则|`NOT NULL`、`UNIQUE`|

如果用编程语言类比，一张表有点像一个类或结构体的集合。

例如在 TypeScript 中，你可能会这样描述用户：

```ts
type User = {
  id: number;
  name: string;
  email: string;
  createdAt: Date;
};
```

而在 PostgreSQL 中，我们通过 `CREATE TABLE` 来描述类似结构：

```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    name TEXT NOT NULL,
    email TEXT UNIQUE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

这段 SQL 在做什么：

它告诉 PostgreSQL：我要创建一张 `users` 表，每一行用户数据都应该包含 `id`、`name`、`email` 和 `created_at` 这些字段，并且每个字段都有自己的类型和规则。

关键逻辑是什么：

`id` 是用户的唯一标识。

`name` 是用户名称，不能缺失。

`email` 是用户邮箱，不能缺失，也不能重复。

`created_at` 是创建时间，如果不手动填写，就默认使用当前时间。

为什么这样写：

因为用户数据不是随便堆在一起的文本，而是有固定结构和业务规则的数据。表结构就是提前告诉数据库：什么样的数据才是合法的。

运行结果或预期现象：

如果表不存在，执行成功后会看到：

```text
CREATE TABLE
```

如果表已经存在，会看到类似错误：

```text
ERROR:  relation "users" already exists
```

初学者容易犯的错：

- 把表当成 Excel 表格，只关注能不能填进去，不关注字段规则。
    
- 字段类型随便选，例如所有字段都用 `TEXT`。
    
- 不加约束，导致后续出现空邮箱、重复邮箱、非法状态等脏数据。
    
- 表名、字段名没有统一风格，后续写 SQL 时容易混乱。
    

---

### PostgreSQL 常用数据类型

字段类型决定了一个字段能存什么样的数据。

例如：

- 用户名适合用文本类型。
    
- 年龄适合用整数类型。
    
- 商品价格适合用精确数字类型。
    
- 创建时间适合用时间类型。
    
- 是否启用适合用布尔类型。
    

字段类型不是为了让 SQL 看起来严谨，而是为了让数据库知道如何存储、比较、计算和校验数据。

PostgreSQL 常见类型可以先掌握这些：

|类型|适合存什么|示例|
|---|---|---|
|`INTEGER`|普通整数|年龄、数量、排序值|
|`BIGINT`|较大的整数|大型系统中的 ID、计数|
|`TEXT`|长短不固定的文本|用户名、文章正文|
|`VARCHAR(n)`|限制长度的文本|不超过 50 字符的昵称|
|`BOOLEAN`|真或假|是否启用、是否删除|
|`DATE`|日期|生日、订单日期|
|`TIMESTAMP`|日期和时间|创建时间、更新时间|
|`TIMESTAMPTZ`|带时区的日期时间|跨时区系统中的时间|
|`NUMERIC`|精确小数|金额、价格|
|`UUID`|全局唯一标识|分布式系统中的 ID|
|`JSONB`|JSON 数据|配置、扩展属性|

初学阶段不需要一次性记住所有类型，但要建立一个意识：

**字段类型应该表达业务含义，而不是只追求“能存进去”。**

例如，商品价格不建议用 `TEXT`：

```sql
price TEXT
```

这样虽然能存：

```text
'19.99'
'100'
'free'
'不知道'
```

但问题是数据库无法可靠地把它当金额计算。

更合理的是：

```sql
price NUMERIC(10, 2)
```

这表示价格最多 10 位数字，其中 2 位是小数。

例如：

```sql
CREATE TABLE products (
    id SERIAL PRIMARY KEY,
    name TEXT NOT NULL,
    price NUMERIC(10, 2) NOT NULL,
    stock INTEGER NOT NULL DEFAULT 0,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

这段 SQL 在做什么：

它创建了一张 `products` 表，用来保存商品数据。

关键逻辑是什么：

`id` 是商品唯一编号。

`name` 保存商品名称。

`price NUMERIC(10, 2)` 保存商品价格，适合金额这种需要精确计算的数据。

`stock INTEGER` 保存库存数量。

`is_active BOOLEAN` 表示商品是否上架。

`created_at` 记录商品创建时间。

为什么这样写：

商品价格需要精确计算，所以用 `NUMERIC`，而不是 `FLOAT` 或 `TEXT`。

库存是整数，所以用 `INTEGER`。

是否上架只有两种状态，所以用 `BOOLEAN`。

创建时间由数据库自动生成，所以设置默认值。

运行结果或预期现象：

执行成功后会看到：

```text
CREATE TABLE
```

可以插入一条商品数据：

```sql
INSERT INTO products (name, price, stock)
VALUES ('PostgreSQL 入门课程', 99.00, 100);
```

执行成功后会看到：

```text
INSERT 0 1
```

再查询：

```sql
SELECT id, name, price, stock, is_active
FROM products;
```

可能得到：

```text
 id |        name         | price | stock | is_active
----+---------------------+-------+-------+-----------
  1 | PostgreSQL 入门课程 | 99.00 |   100 | t
```

初学者容易犯的错：

- 金额用 `FLOAT`。浮点数适合科学计算，不适合严肃金额计算，因为可能有精度问题。
    
- 库存用 `TEXT`，导致无法方便地做加减比较。
    
- 时间用字符串保存，后续排序、范围查询和时间计算都会很麻烦。
    
- 以为 `VARCHAR(255)` 永远比 `TEXT` 更好。PostgreSQL 中 `TEXT` 很常用，是否限制长度应看业务规则，而不是机械套模板。
    

---

### 主键是什么，为什么几乎每张表都需要主键

主键是表中每一行数据的唯一身份标识。

在上一章的 `users` 表中，`id` 就是主键：

```sql
id SERIAL PRIMARY KEY
```

可以把主键理解成每条记录的“身份证号”。

即使两个用户名字相同，邮箱相似，它们也应该有不同的 `id`。

例如：

|id|name|email|
|---|---|---|
|1|张伟|[zhangwei1@example.com](mailto:zhangwei1@example.com)|
|2|张伟|[zhangwei2@example.com](mailto:zhangwei2@example.com)|

这里两个用户都叫张伟，但它们不是同一个用户。真正区分它们的是 `id`。

主键通常有几个特点：

- 不能为空。
    
- 不能重复。
    
- 一旦确定，尽量不要改变。
    
- 适合被其他表引用。
    

在 PostgreSQL 中，传统写法常见于：

```sql
id SERIAL PRIMARY KEY
```

`SERIAL` 是 PostgreSQL 中常见的自增整数写法。它会让数据库自动生成递增的数字。

较新的写法也可以使用标准化的 identity column：

```sql
id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY
```

这两种写法对初学阶段来说都可以理解为：**让数据库自动生成主键 ID**。

我们可以新建一张更现代写法的用户表示例：

```sql
CREATE TABLE users_v2 (
    id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    name TEXT NOT NULL,
    email TEXT UNIQUE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

这段 SQL 在做什么：

它创建了一张 `users_v2` 表，其中 `id` 使用数据库自动生成的 `BIGINT` 主键。

关键逻辑是什么：

`BIGINT` 表示更大的整数范围。

`GENERATED BY DEFAULT AS IDENTITY` 表示如果插入数据时没有提供 `id`，数据库会自动生成。

`PRIMARY KEY` 表示 `id` 是主键，必须唯一且不能为空。

为什么这样写：

真实系统中，很多表都会使用一个稳定的数字主键。它不依赖用户名、邮箱等可能变化的业务字段，更适合作为内部唯一标识。

运行结果或预期现象：

执行成功后会看到：

```text
CREATE TABLE
```

插入数据时可以不写 `id`：

```sql
INSERT INTO users_v2 (name, email)
VALUES ('Alice', 'alice.v2@example.com');
```

执行成功后会看到：

```text
INSERT 0 1
```

查询：

```sql
SELECT id, name, email
FROM users_v2;
```

可能得到：

```text
 id | name  |        email
----+-------+---------------------
  1 | Alice | alice.v2@example.com
```

初学者容易犯的错：

- 不给表设计主键，导致后续很难准确更新、删除或关联某一行数据。
    
- 用 `name` 当主键。名字可能重复，也可能修改，不适合作主键。
    
- 用 `email` 当主键。邮箱虽然可以唯一，但用户可能换邮箱，作为主键不够稳定。
    
- 误以为主键一定要对用户展示。主键更多是系统内部使用，不一定要出现在页面上。
    

---

### 常见约束：让数据库帮你守住规则

约束是数据库中的规则。

如果字段类型回答的是“这个字段存什么类型的数据”，那么约束回答的是“这个数据必须满足什么条件”。

常见约束包括：

|约束|作用|示例|
|---|---|---|
|`NOT NULL`|不允许为空|用户邮箱不能为空|
|`UNIQUE`|不允许重复|邮箱不能重复注册|
|`PRIMARY KEY`|主键，唯一且非空|用户 ID|
|`DEFAULT`|默认值|创建时间默认为当前时间|
|`CHECK`|自定义条件检查|价格必须大于等于 0|
|`FOREIGN KEY`|外键，关联其他表|文章作者必须来自用户表|

这一章先重点讲前五种。外键涉及多表关系，后面会在“多表关系”章节详细讲。

先看一个带更多约束的商品表：

```sql
CREATE TABLE products_v2 (
    id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    name TEXT NOT NULL,
    price NUMERIC(10, 2) NOT NULL CHECK (price >= 0),
    stock INTEGER NOT NULL DEFAULT 0 CHECK (stock >= 0),
    status TEXT NOT NULL DEFAULT 'draft' CHECK (status IN ('draft', 'active', 'archived')),
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

这段 SQL 在做什么：

它创建了一张更严格的商品表 `products_v2`，不仅定义了字段类型，还定义了价格、库存和状态必须满足的规则。

关键逻辑是什么：

`name TEXT NOT NULL` 表示商品名称不能为空。

`price NUMERIC(10, 2) NOT NULL CHECK (price >= 0)` 表示价格不能为空，并且不能小于 0。

`stock INTEGER NOT NULL DEFAULT 0 CHECK (stock >= 0)` 表示库存不能为空，默认是 0，并且不能为负数。

`status TEXT NOT NULL DEFAULT 'draft' CHECK (status IN ('draft', 'active', 'archived'))` 表示商品状态只能是 `draft`、`active`、`archived` 之一。

`created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP` 表示创建时间不能为空，默认是当前时间。

为什么这样写：

这些约束把一部分业务规则交给数据库保护。即使应用程序代码写错了，数据库也会拒绝明显不合法的数据。

运行结果或预期现象：

执行成功后会看到：

```text
CREATE TABLE
```

插入一条合法数据：

```sql
INSERT INTO products_v2 (name, price, stock, status)
VALUES ('PostgreSQL 实战手册', 129.00, 50, 'active');
```

执行成功后会看到：

```text
INSERT 0 1
```

初学者容易犯的错：

- 只在后端代码里校验数据，不在数据库里加约束。
    
- 忘记给重要字段加 `NOT NULL`，导致表里出现大量空值。
    
- 状态字段随便存字符串，例如 `'上架'`、`'active'`、`'on_sale'` 混用。
    
- 以为约束越少越灵活，结果后续数据越来越混乱。
    

看一个违反约束的例子：

```sql
INSERT INTO products_v2 (name, price, stock, status)
VALUES ('错误商品', -10.00, 5, 'active');
```

这段 SQL 在做什么：

它试图插入一条价格为负数的商品数据。

关键逻辑是什么：

`price` 字段有 `CHECK (price >= 0)` 约束，所以价格不能小于 0。

为什么这是错误写法：

真实业务中，商品价格通常不应该是负数。数据库会拒绝这条不合法数据。

运行结果或预期现象：

会出现类似错误：

```text
ERROR:  new row for relation "products_v2" violates check constraint
```

初学者容易犯的错：

- 看到报错就以为 SQL 语法错了。其实这类错误往往是数据违反了业务规则。
    
- 不读错误信息中的约束名称。
    
- 为了让插入成功，直接删除约束，而不是修正数据。
    

再看一个状态错误的例子：

```sql
INSERT INTO products_v2 (name, price, stock, status)
VALUES ('状态错误商品', 59.00, 10, 'selling');
```

这段 SQL 在做什么：

它试图插入一个状态为 `selling` 的商品。

关键逻辑是什么：

`status` 字段只允许 `draft`、`active`、`archived` 三种值。

为什么这是错误写法：

如果状态值没有统一规则，后续查询和业务判断会很混乱。例如有人写 `active`，有人写 `selling`，有人写 `on_sale`，系统就很难判断哪些商品是真正上架的。

运行结果或预期现象：

会出现类似检查约束错误。

初学者容易犯的错：

- 状态字段没有统一枚举值。
    
- 后端代码和数据库约束定义不一致。
    
- 表里已经有脏数据后，再想加约束会变得麻烦。
    

正确写法：

```sql
INSERT INTO products_v2 (name, price, stock, status)
VALUES ('状态正确商品', 59.00, 10, 'active');
```

这段 SQL 在做什么：

它插入一条状态合法的商品数据。

关键逻辑是什么：

`status` 的值属于允许范围。

为什么这样写：

数据库结构应该帮助团队统一数据表达方式，避免同一个业务状态有多个写法。

运行结果或预期现象：

执行成功后会看到：

```text
INSERT 0 1
```

初学者容易犯的错：

- 记不住允许的状态值。可以通过查看建表语句或表结构确认。
    
- 手动插入测试数据时拼写错误。
    
- 忽略大小写差异，例如 `'Active'` 和 `'active'` 是不同字符串。
    

---

### 一个更合理的用户表设计示例

回到我们最开始的 `users` 表。

上一章的版本是：

```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    name TEXT NOT NULL,
    email TEXT UNIQUE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

这张表适合入门，但真实项目中通常还会考虑更多问题：

- 用户名是否要限制长度？
    
- 邮箱是否要统一唯一？
    
- 是否需要记录更新时间？
    
- 是否需要记录用户是否启用？
    
- 是否要避免空字符串？
    
- 是否应该使用带时区时间？
    

我们可以设计一个更完整的学习版用户表。为了避免和上一章的 `users` 表冲突，这里使用 `app_users` 作为表名：

```sql
CREATE TABLE app_users (
    id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE CHECK (length(username) >= 3),
    email TEXT NOT NULL UNIQUE CHECK (position('@' IN email) > 1),
    display_name TEXT,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

这段 SQL 在做什么：

它创建了一张更接近真实项目的用户表 `app_users`。

关键逻辑是什么：

`id` 是用户的内部唯一编号。

`username VARCHAR(50)` 表示用户名最多 50 个字符。

`UNIQUE` 表示用户名不能重复。

`CHECK (length(username) >= 3)` 表示用户名长度至少为 3。

`email TEXT NOT NULL UNIQUE` 表示邮箱不能为空且不能重复。

`CHECK (position('@' IN email) > 1)` 做了一个非常基础的邮箱格式检查。

`display_name TEXT` 是展示名称，可以为空。

`is_active BOOLEAN` 表示用户是否启用，默认启用。

`created_at TIMESTAMPTZ` 记录创建时间。

`updated_at TIMESTAMPTZ` 记录更新时间。

为什么这样写：

这张表比上一章的 `users` 表更强调数据质量。

用户名不能太短，邮箱不能重复，用户状态有默认值，创建和更新时间都由数据库记录。

这里使用 `TIMESTAMPTZ`，是因为真实项目中经常会涉及不同时区的用户。带时区时间更适合保存真实时间点。

运行结果或预期现象：

执行成功后会看到：

```text
CREATE TABLE
```

插入一条合法用户：

```sql
INSERT INTO app_users (username, email, display_name)
VALUES ('alice', 'alice@example.com', 'Alice Zhang');
```

执行成功后会看到：

```text
INSERT 0 1
```

查询：

```sql
SELECT id, username, email, display_name, is_active, created_at
FROM app_users;
```

可能得到：

```text
 id | username |       email       | display_name | is_active |          created_at
----+----------+-------------------+--------------+-----------+-------------------------------
  1 | alice    | alice@example.com | Alice Zhang  | t         | 2026-05-06 10:30:00.123456+08
```

初学者容易犯的错：

- 以为字段越多越好。表结构应该服务业务，不是堆字段。
    
- 把 `display_name` 和 `username` 混淆。`username` 通常用于登录或唯一标识，`display_name` 通常用于展示，可以重复。
    
- 以为简单的 `CHECK (position('@' IN email) > 1)` 就能完整验证邮箱格式。它只是基础检查，真实邮箱验证通常还需要应用层处理。
    
- 忘记 `updated_at` 不会在更新行时自动变化。这里只是设置插入时的默认值，后续自动更新时间需要触发器或应用程序配合。
    

看几个错误插入示例。

用户名太短：

```sql
INSERT INTO app_users (username, email)
VALUES ('ab', 'ab@example.com');
```

这段 SQL 在做什么：

它试图插入用户名为 `ab` 的用户。

关键逻辑是什么：

`username` 字段有 `CHECK (length(username) >= 3)` 约束。

为什么这是错误写法：

用户名长度不足 3，不符合我们定义的数据规则。

运行结果或预期现象：

PostgreSQL 会拒绝插入，并提示违反检查约束。

初学者容易犯的错：

- 不清楚错误来自哪个约束。
    
- 以为 `VARCHAR(50)` 只限制最大长度，不知道我们还额外加了最小长度检查。
    
- 为了插入测试数据而绕过规则，导致测试数据质量很差。
    

邮箱格式明显不合理：

```sql
INSERT INTO app_users (username, email)
VALUES ('bob', 'bob-example.com');
```

这段 SQL 在做什么：

它试图插入邮箱中没有 `@` 的用户数据。

关键逻辑是什么：

`CHECK (position('@' IN email) > 1)` 要求 `@` 至少出现在邮箱字符串中，并且不能是第一个字符。

为什么这是错误写法：

`bob-example.com` 不像一个正常邮箱地址。数据库会先做一个基础拦截。

运行结果或预期现象：

会提示违反 `email` 相关的检查约束。

初学者容易犯的错：

- 以为数据库能自动识别所有邮箱格式。
    
- 在数据库层写过于复杂的邮箱校验规则，导致维护困难。
    
- 忘记应用层也应该做更友好的输入提示。
    

邮箱重复：

```sql
INSERT INTO app_users (username, email)
VALUES ('alice2', 'alice@example.com');
```

这段 SQL 在做什么：

它试图插入一个新用户名，但邮箱和已有用户重复。

关键逻辑是什么：

`email` 字段有 `UNIQUE` 约束。

为什么这是错误写法：

通常一个邮箱只能注册一个账号。重复邮箱会导致登录、找回密码、通知发送等逻辑混乱。

运行结果或预期现象：

会出现类似：

```text
ERROR:  duplicate key value violates unique constraint
```

初学者容易犯的错：

- 不理解唯一约束是防止重复业务数据的重要手段。
    
- 只在后端检查邮箱是否存在，但数据库层没有唯一约束。并发注册时可能仍然出现重复。
    
- 错误地认为唯一约束只影响查询，不影响插入。
    

---

### 字段设计中的常见取舍

设计表结构时，不是每个问题都有唯一答案。很多时候需要根据业务取舍。

**`TEXT` 还是 `VARCHAR(n)`**

在 PostgreSQL 中，`TEXT` 很常用。

如果业务确实要求限制长度，例如用户名最多 50 个字符，可以用：

```sql
username VARCHAR(50)
```

如果只是普通文本，例如文章正文、备注、描述，则可以用：

```sql
bio TEXT
```

这段设计在做什么：

`VARCHAR(50)` 表达明确长度限制，`TEXT` 表达不固定长度文本。

关键逻辑是什么：

字段类型不只是存储选择，也是在表达业务规则。

为什么这样写：

用户名通常需要限制长度，个人简介则可能更灵活。

运行结果或预期现象：

如果插入超过 `VARCHAR(50)` 限制的用户名，会报长度超限错误；`TEXT` 则不受这种固定长度限制。

初学者容易犯的错：

- 所有字符串都写成 `VARCHAR(255)`，只是因为看过很多旧教程这么写。
    
- 明明业务需要限制长度，却用 `TEXT` 后完全不加检查。
    
- 以为 `TEXT` 一定性能很差。实际是否合适要结合业务和查询方式判断。
    

**时间用 `TIMESTAMP` 还是 `TIMESTAMPTZ`**

简单理解：

|类型|含义|
|---|---|
|`TIMESTAMP`|不带时区的日期时间|
|`TIMESTAMPTZ`|表示一个明确时间点，会考虑时区显示|

对于真实业务中的创建时间、更新时间、支付时间、登录时间，更推荐优先考虑 `TIMESTAMPTZ`。

例如：

```sql
created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
```

这段字段定义在做什么：

它记录数据创建时的真实时间点。

关键逻辑是什么：

`TIMESTAMPTZ` 更适合跨时区应用，因为同一个时间点可以根据会话时区显示成不同本地时间。

为什么这样写：

如果系统未来有海外用户、服务器部署在不同时区，带时区时间更不容易产生误解。

运行结果或预期现象：

查询时你可能看到类似：

```text
2026-05-06 10:30:00.123456+08
```

末尾的 `+08` 表示当前显示时区偏移。

初学者容易犯的错：

- 以为 `TIMESTAMPTZ` 会把每一行都保存一个用户输入的时区名称。它更准确地说是保存时间点，并按时区规则显示。
    
- 把时间存成字符串。
    
- 前端、后端、数据库时区设置混乱，导致显示时间和预期不一致。
    

**是否需要软删除字段**

很多业务不会真的删除数据，而是加一个字段表示是否删除：

```sql
is_deleted BOOLEAN NOT NULL DEFAULT FALSE
```

这段字段定义在做什么：

它表示这行数据是否已经被逻辑删除。

关键逻辑是什么：

数据仍然保留在表中，只是业务查询时过滤掉 `is_deleted = TRUE` 的记录。

为什么这样写：

软删除适合需要审计、恢复、追踪历史的场景。

运行结果或预期现象：

删除用户时不执行：

```sql
DELETE FROM app_users WHERE id = 1;
```

而是执行：

```sql
UPDATE app_users
SET is_deleted = TRUE
WHERE id = 1;
```

这表示数据还在，只是被标记为删除。

初学者容易犯的错：

- 加了 `is_deleted`，但查询时忘记过滤，导致页面显示已删除数据。
    
- 所有表都机械加软删除，不考虑是否真的需要。
    
- 以为软删除就不需要备份。软删除不能替代备份。
    

---

### 本章小结

这一章我们从“能建表”进一步走向“会设计表”。

需要重点记住：

- 表结构不是随便写的，它表达了数据的形状和规则。
    
- 字段类型决定数据能以什么方式被存储、比较和计算。
    
- 主键是每一行数据的稳定身份标识。
    
- `NOT NULL` 防止关键字段缺失。
    
- `UNIQUE` 防止重要字段重复。
    
- `DEFAULT` 可以让数据库自动填充常见默认值。
    
- `CHECK` 可以把简单业务规则放到数据库层保护。
    
- 更合理的表结构应该同时考虑可读性、数据质量和后续扩展。
    

上一章我们重点学习了增删改查，这一章解释了这些数据为什么能被可靠地组织起来。

下一章会继续在这些表结构基础上深入 SQL 查询。我们会从简单的 `SELECT` 走向更实用的筛选、排序、分页、别名和条件表达式。到那时，你会发现：表结构设计得越清晰，查询 SQL 就越容易写，也越不容易出错。
## 第 5 章 SQL 查询基础：从查一行数据到筛选、排序和分页

前面几章我们已经完成了 PostgreSQL 的基础准备：知道它是什么，能连接数据库，能创建表，也初步理解了字段类型、主键和约束。

从这一章开始，我们重点学习 `SELECT` 查询。

在真实项目中，查询是数据库最常见的操作之一。比如：

- 登录时，根据邮箱查找用户。
    
- 用户列表页，按注册时间倒序展示用户。
    
- 后台管理系统，筛选已启用或已禁用的用户。
    
- 搜索框中，根据用户名模糊搜索。
    
- 分页接口中，每次只返回 10 条数据。
    

这些需求背后，核心都是 `SELECT`。

这一章先不讲多表关联，只围绕单表查询，把 PostgreSQL 查询的基本结构打牢。

---

### 准备练习数据

上一章我们创建过一张 `app_users` 表：

```sql
CREATE TABLE app_users (
    id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE CHECK (length(username) >= 3),
    email TEXT NOT NULL UNIQUE CHECK (position('@' IN email) > 1),
    display_name TEXT,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

这张表已经比最开始的 `users` 表更接近真实项目，所以本章继续使用它。

为了方便查询练习，可以先插入一些测试数据：

```sql
INSERT INTO app_users (username, email, display_name, is_active)
VALUES
    ('alice', 'alice@example.com', 'Alice Zhang', TRUE),
    ('bob', 'bob@example.com', 'Bob Li', TRUE),
    ('carol', 'carol@example.com', 'Carol Wang', FALSE),
    ('david', 'david@example.com', 'David Chen', TRUE),
    ('emily', 'emily@example.com', 'Emily Xu', FALSE),
    ('frank', 'frank@example.com', NULL, TRUE);
```

这段 SQL 在做什么：

它向 `app_users` 表中插入 6 个用户，包含用户名、邮箱、展示名称和启用状态。

关键逻辑是什么：

`username` 和 `email` 都有唯一约束，所以每个用户的用户名和邮箱都不能重复。

`display_name` 没有加 `NOT NULL`，所以允许为空。这里的 `frank` 就没有展示名称。

`is_active` 是布尔类型，用来表示用户是否启用。

为什么这样写：

查询学习需要一批有差异的数据。这里故意准备了启用用户、禁用用户、有展示名称的用户、没有展示名称的用户，方便后面演示不同查询条件。

运行结果或预期现象：

如果插入成功，会看到：

```text
INSERT 0 6
```

这表示成功插入了 6 行数据。

初学者容易犯什么错：

如果你之前已经插入过同样的 `username` 或 `email`，再次执行会触发唯一约束错误。遇到这种情况，不代表 SQL 语法错了，而是表里已经有重复数据。可以换一组用户名和邮箱，或者先查询当前表里已有的数据。

---

### SELECT 的基本结构

最简单的查询是从一张表中查出数据。

```sql
SELECT id, username, email
FROM app_users;
```

这段 SQL 在做什么：

它从 `app_users` 表中查询 `id`、`username` 和 `email` 三个字段。

关键逻辑是什么：

`SELECT` 后面写要返回的字段。

`FROM` 后面写数据来自哪张表。

这条 SQL 的意思是：从 `app_users` 表里取出每个用户的编号、用户名和邮箱。

为什么这样写：

真实项目中不建议总是使用 `SELECT *`。明确写出字段可以让查询结果更清晰，也避免返回不必要的数据。

运行结果或预期现象：

你可能会看到类似结果：

```text
 id | username |       email
----+----------+-------------------
  1 | alice    | alice@example.com
  2 | bob      | bob@example.com
  3 | carol    | carol@example.com
  4 | david    | david@example.com
  5 | emily    | emily@example.com
  6 | frank    | frank@example.com
```

初学者容易犯什么错：

字段之间要用英文逗号分隔，不能用中文逗号。字段名必须和表结构一致，比如这里是 `username`，不是 `name`。如果不确定字段名，可以先用 `\d app_users` 查看表结构。

也可以查询所有字段：

```sql
SELECT *
FROM app_users;
```

这段 SQL 在做什么：

它查询 `app_users` 表中的所有字段。

关键逻辑是什么：

`*` 表示所有列，包括 `id`、`username`、`email`、`display_name`、`is_active`、`created_at` 和 `updated_at`。

为什么这样写：

在学习阶段或临时排查问题时，`SELECT *` 很方便，可以快速查看整行数据。

运行结果或预期现象：

你会看到 `app_users` 表中所有列的数据。

初学者容易犯什么错：

`SELECT *` 不适合作为所有场景的默认写法。真实接口中如果只需要用户名和邮箱，就不应该把所有字段都查出来。字段越多，返回数据越杂，也越容易暴露不该暴露的信息。

一个基本的 `SELECT` 查询可以先理解成这个结构：

```sql
SELECT 要返回的字段
FROM 表名;
```

后面我们会逐步给它加上条件、排序和分页。

---

### 使用 WHERE 过滤数据

多数时候，我们不是要查整张表，而是要查符合条件的数据。

例如，登录时通常会根据邮箱查用户：

```sql
SELECT id, username, email, is_active
FROM app_users
WHERE email = 'alice@example.com';
```

这段 SQL 在做什么：

它从 `app_users` 表中查找邮箱等于 `alice@example.com` 的用户。

关键逻辑是什么：

`WHERE` 用来添加过滤条件。

`email = 'alice@example.com'` 表示只返回邮箱匹配这一值的行。

为什么这样写：

邮箱在这张表中有 `UNIQUE` 约束，所以用邮箱查询用户通常最多只会返回一条记录。这很适合登录、找回密码等场景。

运行结果或预期现象：

如果 Alice 存在，会看到类似结果：

```text
 id | username |       email       | is_active
----+----------+-------------------+-----------
  1 | alice    | alice@example.com | t
```

初学者容易犯什么错：

SQL 中判断相等用单个 `=`，不是 `==`。字符串要用单引号包起来，不要写成双引号。双引号在 PostgreSQL 中通常用于表名、字段名这类标识符。

`WHERE` 也可以筛选布尔字段：

```sql
SELECT id, username, email
FROM app_users
WHERE is_active = TRUE;
```

这段 SQL 在做什么：

它查询所有启用状态为 `TRUE` 的用户。

关键逻辑是什么：

`is_active` 是布尔类型，只有 `TRUE` 或 `FALSE` 两类常见值。

`WHERE is_active = TRUE` 表示只保留启用用户。

为什么这样写：

后台系统经常需要区分启用用户和禁用用户，比如只允许启用用户登录，或者只展示启用用户列表。

运行结果或预期现象：

你可能会看到：

```text
 id | username |       email
----+----------+-------------------
  1 | alice    | alice@example.com
  2 | bob      | bob@example.com
  4 | david    | david@example.com
  6 | frank    | frank@example.com
```

初学者容易犯什么错：

不要把布尔值写成字符串 `'TRUE'`。虽然 PostgreSQL 在某些场景中可能会做类型转换，但初学阶段应养成清晰写法：布尔值写 `TRUE` 或 `FALSE`，字符串才写单引号。

也可以查询禁用用户：

```sql
SELECT id, username, email
FROM app_users
WHERE is_active = FALSE;
```

这段 SQL 在做什么：

它查询所有禁用状态的用户。

关键逻辑是什么：

`is_active = FALSE` 只匹配被标记为未启用的用户。

为什么这样写：

这类查询常见于后台管理系统，例如查看被禁用账号、待处理账号或暂时冻结账号。

运行结果或预期现象：

你可能会看到：

```text
 id | username |       email
----+----------+-------------------
  3 | carol    | carol@example.com
  5 | emily    | emily@example.com
```

初学者容易犯什么错：

不要把 `FALSE` 和 `NULL` 混为一谈。`FALSE` 表示明确的否定，`NULL` 表示未知或没有值。在我们的表结构中，`is_active` 有 `NOT NULL` 和默认值，所以它不会是 `NULL`。

---

### 多个条件：AND、OR 与括号

真实查询中，经常需要多个条件组合。

例如，查询已经启用，并且用户名是 `alice` 的用户：

```sql
SELECT id, username, email, is_active
FROM app_users
WHERE is_active = TRUE
  AND username = 'alice';
```

这段 SQL 在做什么：

它查询同时满足两个条件的用户：用户处于启用状态，并且用户名等于 `alice`。

关键逻辑是什么：

`AND` 表示“并且”。

只有两个条件都成立时，这一行才会被返回。

为什么这样写：

在真实业务中，查询条件经常需要同时满足多个规则。比如登录时，不仅要找到邮箱对应的用户，还要确认用户没有被禁用。

运行结果或预期现象：

如果 Alice 是启用状态，会返回 Alice 这一行。

初学者容易犯什么错：

不要把 `AND` 理解成“任意一个条件满足”。`AND` 要求所有条件都满足。如果查询结果为空，先检查是不是条件组合太严格。

再看 `OR`：

```sql
SELECT id, username, email, is_active
FROM app_users
WHERE username = 'alice'
   OR username = 'bob';
```

这段 SQL 在做什么：

它查询用户名是 `alice` 或 `bob` 的用户。

关键逻辑是什么：

`OR` 表示“或者”。

只要任意一个条件成立，这一行就会被返回。

为什么这样写：

当你希望查询多个可能值时，可以用 `OR`。比如查几个指定用户、几个指定状态、几个指定分类。

运行结果或预期现象：

你可能会看到 Alice 和 Bob 两行数据。

初学者容易犯什么错：

`OR` 条件多了以后 SQL 会变长，也容易写错。对于同一个字段的多个可能值，后面要讲的 `IN` 通常更简洁。

当 `AND` 和 `OR` 混在一起时，要特别注意括号。

错误风险较高的写法：

```sql
SELECT id, username, email, is_active
FROM app_users
WHERE is_active = TRUE
  AND username = 'alice'
   OR username = 'carol';
```

这段 SQL 在做什么：

它看起来像是在查询“启用状态下的 Alice 或 Carol”，但实际含义容易和预期不一致。

关键逻辑是什么：

SQL 中 `AND` 的优先级高于 `OR`。所以上面条件更接近：

```text
(is_active = TRUE AND username = 'alice') OR username = 'carol'
```

为什么这样写有风险：

如果 Carol 是禁用状态，她仍然可能被查出来，因为 `OR username = 'carol'` 单独成立。

运行结果或预期现象：

结果可能包含启用的 Alice，也可能包含禁用的 Carol。

初学者容易犯什么错：

看到 SQL 是从左到右写的，就以为数据库也是完全从左到右理解条件。实际条件有优先级。只要同时出现 `AND` 和 `OR`，建议主动加括号。

更清晰的写法：

```sql
SELECT id, username, email, is_active
FROM app_users
WHERE is_active = TRUE
  AND (username = 'alice' OR username = 'carol');
```

这段 SQL 在做什么：

它查询启用状态下，用户名是 `alice` 或 `carol` 的用户。

关键逻辑是什么：

括号先限定了用户名条件：用户名必须是 `alice` 或 `carol`。

然后再和 `is_active = TRUE` 组合。

为什么这样写：

括号让查询意图更明确，也能避免条件优先级造成误解。

运行结果或预期现象：

如果 Alice 启用、Carol 禁用，则只会返回 Alice。

初学者容易犯什么错：

条件复杂时不加括号，会导致结果多出来或少掉。查询结果不符合预期时，不要只怀疑数据，也要检查条件逻辑。

---

### IN、BETWEEN 和范围查询

当同一个字段需要匹配多个值时，可以使用 `IN`。

```sql
SELECT id, username, email
FROM app_users
WHERE username IN ('alice', 'bob', 'david');
```

这段 SQL 在做什么：

它查询用户名在 `alice`、`bob`、`david` 这几个值中的用户。

关键逻辑是什么：

`IN (...)` 表示字段值属于括号中的某一个值。

为什么这样写：

相比多个 `OR`，`IN` 更简洁，尤其适合同一个字段匹配多个候选值的场景。

运行结果或预期现象：

你可能会看到 Alice、Bob 和 David 三行数据。

初学者容易犯什么错：

`IN` 后面要用括号。字符串值仍然要用单引号。不要写成 `username IN 'alice', 'bob'`，这是错误语法。

也可以查询不在某些值中的数据：

```sql
SELECT id, username, email
FROM app_users
WHERE username NOT IN ('alice', 'bob');
```

这段 SQL 在做什么：

它查询用户名不是 `alice`，也不是 `bob` 的用户。

关键逻辑是什么：

`NOT IN` 是 `IN` 的反向条件。

为什么这样写：

当你想排除某些已知值时，`NOT IN` 很方便。比如排除测试账号、排除某些状态、排除某些分类。

运行结果或预期现象：

结果中不会包含 Alice 和 Bob。

初学者容易犯什么错：

当 `NOT IN` 的候选列表里涉及 `NULL` 时，结果可能和直觉不同。初学阶段先记住：列表中尽量放明确值，不要混入 `NULL`。

范围查询可以使用比较运算符：

```sql
SELECT id, username, created_at
FROM app_users
WHERE id >= 2
  AND id <= 5;
```

这段 SQL 在做什么：

它查询 `id` 在 2 到 5 之间的用户。

关键逻辑是什么：

`>=` 表示大于等于。

`<=` 表示小于等于。

两个条件用 `AND` 连接，表示同时满足。

为什么这样写：

范围查询常见于数字、时间等字段。比如查询某个价格区间、某个时间段、某个 ID 范围。

运行结果或预期现象：

可能返回 `id` 为 2、3、4、5 的用户。

初学者容易犯什么错：

不要把数学里的连写方式直接搬到 SQL 中，例如 `2 <= id <= 5` 在 SQL 中不是正确写法。要拆成两个条件。

也可以使用 `BETWEEN`：

```sql
SELECT id, username, created_at
FROM app_users
WHERE id BETWEEN 2 AND 5;
```

这段 SQL 在做什么：

它查询 `id` 在 2 到 5 范围内的用户。

关键逻辑是什么：

`BETWEEN 2 AND 5` 包含边界值，也就是包括 2 和 5。

为什么这样写：

`BETWEEN` 让范围查询更简洁，适合表达“从某个值到某个值之间”。

运行结果或预期现象：

结果和 `id >= 2 AND id <= 5` 类似。

初学者容易犯什么错：

很多人会忘记 `BETWEEN` 包含边界。如果你不想包含边界，就应该使用 `>` 和 `<`。

---

### 模糊查询：LIKE 与 ILIKE

有时候我们不记得完整值，只想根据一部分内容查找。

例如，查询用户名中包含字母 `a` 的用户：

```sql
SELECT id, username, email
FROM app_users
WHERE username LIKE '%a%';
```

这段 SQL 在做什么：

它查询 `username` 中包含 `a` 的用户。

关键逻辑是什么：

`LIKE` 用于模式匹配。

`%` 表示任意长度的任意字符。

`'%a%'` 表示只要字符串中包含 `a` 就匹配。

为什么这样写：

搜索框、后台筛选、简单关键词查询中经常需要模糊查询。

运行结果或预期现象：

可能返回 `alice`、`carol`、`david`、`frank` 等用户名中包含 `a` 的用户。

初学者容易犯什么错：

`%` 的位置很重要。`'a%'` 表示以 `a` 开头，`'%a'` 表示以 `a` 结尾，`'%a%'` 才表示包含 `a`。不要把这三种写法混淆。

查询以 `a` 开头的用户名：

```sql
SELECT id, username, email
FROM app_users
WHERE username LIKE 'a%';
```

这段 SQL 在做什么：

它查询用户名以 `a` 开头的用户。

关键逻辑是什么：

`'a%'` 表示第一个字符是 `a`，后面可以跟任意字符。

为什么这样写：

这类查询常用于前缀搜索，比如输入用户名开头几个字符后查找候选用户。

运行结果或预期现象：

如果表中有 `alice`，会返回 Alice 这一行。

初学者容易犯什么错：

不要写成 `'%a'`。那表示以 `a` 结尾，不是以 `a` 开头。

PostgreSQL 还支持 `ILIKE`，它和 `LIKE` 类似，但不区分大小写。

```sql
SELECT id, username, email
FROM app_users
WHERE display_name ILIKE '%alice%';
```

这段 SQL 在做什么：

它查询 `display_name` 中包含 `alice` 的用户，并且不区分大小写。

关键逻辑是什么：

`ILIKE` 是 PostgreSQL 中常用的不区分大小写模糊匹配方式。

`'%alice%'` 表示展示名称中任意位置包含 `alice`。

为什么这样写：

用户搜索时通常不希望大小写影响结果。比如搜索 `alice`，也应该能匹配到 `Alice Zhang`。

运行结果或预期现象：

如果 `display_name` 是 `Alice Zhang`，这条查询可以匹配到。

初学者容易犯什么错：

`ILIKE` 是 PostgreSQL 支持的写法，不是所有数据库都支持。如果以后切换到其他数据库，需要注意兼容性。

---

### NULL 的查询方式

上一章我们提到，`NULL` 表示“没有值”或“未知值”。

在 `app_users` 表中，`display_name` 允许为空。我们插入的 `frank` 就是：

```sql
('frank', 'frank@example.com', NULL, TRUE)
```

要查询没有展示名称的用户，不能这样写：

```sql
SELECT id, username, display_name
FROM app_users
WHERE display_name = NULL;
```

这段 SQL 在做什么：

它看起来像是在查询 `display_name` 等于 `NULL` 的用户。

关键逻辑是什么：

在 SQL 中，`NULL` 不是普通值，不能用 `=` 判断。

为什么这是错误写法：

`NULL` 表示未知，不等于任何值，也不能用普通等号比较。

运行结果或预期现象：

这条查询通常不会返回你预期中的空值记录。

初学者容易犯什么错：

很多人会把 `NULL` 当成空字符串 `''` 或普通值来比较，这是 SQL 初学阶段非常常见的问题。

正确写法是：

```sql
SELECT id, username, display_name
FROM app_users
WHERE display_name IS NULL;
```

这段 SQL 在做什么：

它查询 `display_name` 为空的用户。

关键逻辑是什么：

判断是否为 `NULL` 要使用 `IS NULL`。

为什么这样写：

这是 SQL 中专门用于判断空值的语法。

运行结果或预期现象：

如果 Frank 没有展示名称，会返回 Frank 这一行。

初学者容易犯什么错：

不要写成 `= NULL`。看到空值判断时，直接想起 `IS NULL`。

查询有展示名称的用户，可以写：

```sql
SELECT id, username, display_name
FROM app_users
WHERE display_name IS NOT NULL;
```

这段 SQL 在做什么：

它查询 `display_name` 不为空的用户。

关键逻辑是什么：

`IS NOT NULL` 表示字段存在明确值。

为什么这样写：

很多业务中需要筛选“资料已完善”的用户，例如只查填写了昵称、头像或手机号的用户。

运行结果或预期现象：

结果中不会包含 `display_name` 为 `NULL` 的用户。

初学者容易犯什么错：

不要把 `NULL` 和空字符串混为一谈。`NULL` 是没有值，`''` 是一个长度为 0 的字符串。它们不是同一个东西。

---

### 使用 ORDER BY 排序

如果不写排序条件，数据库返回数据的顺序不要依赖。

也就是说，你不能假设数据一定会按照插入顺序返回。

如果想明确排序，需要使用 `ORDER BY`。

```sql
SELECT id, username, email, created_at
FROM app_users
ORDER BY created_at DESC;
```

这段 SQL 在做什么：

它查询用户列表，并按照创建时间从新到旧排序。

关键逻辑是什么：

`ORDER BY created_at` 表示按 `created_at` 字段排序。

`DESC` 表示降序，也就是大的值在前。对于时间来说，通常就是较新的时间在前。

为什么这样写：

用户列表、文章列表、订单列表通常都需要按时间倒序展示，让最新数据排在前面。

运行结果或预期现象：

创建时间较晚的用户会排在前面。

初学者容易犯什么错：

如果没有写 `ORDER BY`，就不要依赖返回顺序。即使某次看起来是按 `id` 排的，也不代表数据库保证永远如此。

升序排序可以使用 `ASC`：

```sql
SELECT id, username, email, created_at
FROM app_users
ORDER BY created_at ASC;
```

这段 SQL 在做什么：

它按照创建时间从旧到新排序。

关键逻辑是什么：

`ASC` 表示升序。

对于数字来说，升序是从小到大；对于时间来说，升序是从早到晚。

为什么这样写：

如果你想查看最早注册的用户，或者按时间线顺序展示数据，就可以使用升序。

运行结果或预期现象：

创建时间较早的用户会排在前面。

初学者容易犯什么错：

`ASC` 是默认排序方向，不写时通常也是升序。但为了可读性，刚开始学习时可以明确写出来。

也可以按多个字段排序：

```sql
SELECT id, username, email, is_active, created_at
FROM app_users
ORDER BY is_active DESC, created_at DESC;
```

这段 SQL 在做什么：

它先把启用用户排在前面，再在同一启用状态内按照创建时间从新到旧排序。

关键逻辑是什么：

多个排序字段按从左到右的顺序依次生效。

先看 `is_active DESC`，因为 `TRUE` 通常排在 `FALSE` 前面。

如果 `is_active` 相同，再看 `created_at DESC`。

为什么这样写：

后台列表中常见这种需求：优先显示启用用户，同时每组内部按最新注册时间排序。

运行结果或预期现象：

启用用户会整体排在禁用用户前面；启用用户内部再按创建时间倒序排列。

初学者容易犯什么错：

多个排序字段之间要用逗号。不要误以为第二个排序字段会覆盖第一个，它只是在第一个字段相同的情况下继续排序。

---

### 使用 LIMIT 和 OFFSET 分页

真实项目中很少一次性返回所有数据。

比如用户列表有 10 万条记录，页面上每次只显示 20 条。这就需要分页。

PostgreSQL 中常用 `LIMIT` 和 `OFFSET` 做基础分页。

```sql
SELECT id, username, email, created_at
FROM app_users
ORDER BY id ASC
LIMIT 3;
```

这段 SQL 在做什么：

它查询用户列表，按 `id` 升序排序，只返回前 3 条。

关键逻辑是什么：

`ORDER BY id ASC` 明确排序。

`LIMIT 3` 限制最多返回 3 行。

为什么这样写：

分页前必须先有明确排序，否则“第一页是哪几条”可能不稳定。

运行结果或预期现象：

你会看到 `id` 最小的 3 个用户。

初学者容易犯什么错：

只写 `LIMIT` 不写 `ORDER BY`。这样虽然能返回几条数据，但顺序不稳定，不适合真实分页。

查询第二页可以使用 `OFFSET`：

```sql
SELECT id, username, email, created_at
FROM app_users
ORDER BY id ASC
LIMIT 3 OFFSET 3;
```

这段 SQL 在做什么：

它按 `id` 升序查询用户，跳过前 3 条，再返回 3 条。

关键逻辑是什么：

`LIMIT 3` 表示本页最多 3 条。

`OFFSET 3` 表示跳过前 3 条。

为什么这样写：

如果每页 3 条，那么第一页是 `LIMIT 3 OFFSET 0`，第二页是 `LIMIT 3 OFFSET 3`，第三页是 `LIMIT 3 OFFSET 6`。

运行结果或预期现象：

如果有 6 条数据，第二页会返回第 4、5、6 条。

初学者容易犯什么错：

分页时忘记排序，导致翻页结果可能重复或遗漏。还有人会把页码直接当成 `OFFSET`。如果每页大小是 `page_size`，页码从 1 开始，那么：

```text
OFFSET = (page - 1) * page_size
```

例如第 2 页，每页 3 条，`OFFSET = (2 - 1) * 3 = 3`。

分页查询通常写成：

```sql
SELECT id, username, email, created_at
FROM app_users
ORDER BY id ASC
LIMIT 10 OFFSET 0;
```

这段 SQL 在做什么：

它查询第一页用户列表，每页最多返回 10 条。

关键逻辑是什么：

`LIMIT 10` 表示一页 10 条。

`OFFSET 0` 表示不跳过任何数据，从第一条开始取。

为什么这样写：

这是很多列表接口最常见的形式，比如：

```text
GET /users?page=1&page_size=10
```

后端最终可能会转换成类似 SQL。

运行结果或预期现象：

如果表中不足 10 条，会返回所有现有数据；如果超过 10 条，只返回前 10 条。

初学者容易犯什么错：

`OFFSET` 很大时，数据库仍然需要跳过很多行，性能可能变差。初学阶段先掌握基本分页，后面性能优化章节会再讲更适合大数据量的分页方式。

---

### 查询结果的可读性与别名

有时候字段名适合数据库使用，但展示时不够直观。

例如：

```sql
SELECT username, display_name, is_active
FROM app_users;
```

这段 SQL 在做什么：

它查询用户名、展示名称和启用状态。

关键逻辑是什么：

返回的列名默认就是字段名：`username`、`display_name`、`is_active`。

为什么这样写：

字段名在数据库中通常使用英文小写和下划线风格，这对 SQL 很友好。

运行结果或预期现象：

你会看到类似：

```text
 username | display_name | is_active
----------+--------------+-----------
 alice    | Alice Zhang  | t
 bob      | Bob Li       | t
 carol    | Carol Wang   | f
```

初学者容易犯什么错：

看到 `t` 和 `f` 可能不习惯。它们分别代表 `TRUE` 和 `FALSE`。图形化工具里可能会显示成更直观的布尔值。

可以使用别名让结果更易读：

```sql
SELECT
    username AS user_name,
    display_name AS nickname,
    is_active AS enabled
FROM app_users;
```

这段 SQL 在做什么：

它查询三个字段，并给返回结果中的列起了别名。

关键逻辑是什么：

`AS` 用来给字段或表达式指定别名。

`username AS user_name` 表示结果列显示为 `user_name`。

为什么这样写：

别名可以让查询结果更适合接口返回、报表展示或临时分析。

运行结果或预期现象：

结果列名会变成：

```text
 user_name | nickname    | enabled
-----------+-------------+---------
 alice     | Alice Zhang | t
```

初学者容易犯什么错：

别名只影响查询结果的显示名称，不会修改表结构。不要以为用了 `AS nickname`，表里的字段名就从 `display_name` 变成了 `nickname`。

别名也可以用于表达式：

```sql
SELECT
    username,
    email,
    username || ' <' || email || '>' AS contact_label
FROM app_users;
```

这段 SQL 在做什么：

它查询用户名、邮箱，并拼接出一个联系标签。

关键逻辑是什么：

`||` 是 PostgreSQL 中常用的字符串拼接运算符。

`username || ' <' || email || '>'` 会把用户名和邮箱拼接成类似 `alice <alice@example.com>` 的格式。

`AS contact_label` 给这个拼接结果起名。

为什么这样写：

有时候查询结果不是直接返回原始字段，而是临时计算一个更适合展示的值。

运行结果或预期现象：

你可能会看到：

```text
 username |       email       |        contact_label
----------+-------------------+-----------------------------
 alice    | alice@example.com | alice <alice@example.com>
```

初学者容易犯什么错：

如果参与拼接的字段是 `NULL`，结果可能也会变成 `NULL`。比如 `display_name || email` 中，如果 `display_name` 是空值，就要特别注意。后面学习函数时会讲如何用 `COALESCE` 处理这类情况。

---

### 常用查询组合示例

现在把前面的能力组合起来，看几个更接近真实场景的查询。

**场景一：后台用户列表，只看启用用户，按最新注册排序，每页 10 条**

```sql
SELECT id, username, email, display_name, created_at
FROM app_users
WHERE is_active = TRUE
ORDER BY created_at DESC
LIMIT 10 OFFSET 0;
```

这段 SQL 在做什么：

它查询启用状态的用户列表，按照创建时间从新到旧排序，并只返回第一页的 10 条数据。

关键逻辑是什么：

`WHERE is_active = TRUE` 先筛选启用用户。

`ORDER BY created_at DESC` 再按创建时间倒序排列。

`LIMIT 10 OFFSET 0` 控制分页。

为什么这样写：

这是后台管理系统中非常常见的列表查询。先筛选，再排序，再分页，能够返回当前页面真正需要的数据。

运行结果或预期现象：

结果中只包含启用用户，并且最新创建的用户排在前面，最多返回 10 条。

初学者容易犯什么错：

分页查询要配合稳定排序。如果多个用户的 `created_at` 完全一样，排序可能仍然不够稳定。真实项目中有时会加上第二排序字段，例如 `ORDER BY created_at DESC, id DESC`。

**场景二：搜索用户名或展示名称中包含 `li` 的启用用户**

```sql
SELECT id, username, display_name, email
FROM app_users
WHERE is_active = TRUE
  AND (
      username ILIKE '%li%'
      OR display_name ILIKE '%li%'
  )
ORDER BY username ASC;
```

这段 SQL 在做什么：

它查询启用用户中，用户名或展示名称包含 `li` 的用户，并按用户名升序排序。

关键逻辑是什么：

`is_active = TRUE` 限定只查启用用户。

括号中的 `username ILIKE '%li%' OR display_name ILIKE '%li%'` 表示用户名或展示名称任意一个匹配关键词即可。

`ILIKE` 表示不区分大小写的模糊匹配。

为什么这样写：

这很像搜索框逻辑：用户输入关键词，系统从多个字段中查找可能匹配的数据。

运行结果或预期现象：

如果 `bob` 的展示名称是 `Bob Li`，那么搜索 `li` 可以查到他。

初学者容易犯什么错：

不要漏掉括号。如果不加括号，`AND` 和 `OR` 的优先级可能导致禁用用户也被查出来。复杂条件一定要主动用括号表达意图。

**场景三：查找资料不完整的用户**

```sql
SELECT id, username, email, display_name
FROM app_users
WHERE display_name IS NULL
ORDER BY id ASC;
```

这段 SQL 在做什么：

它查询没有填写展示名称的用户。

关键逻辑是什么：

`display_name IS NULL` 用来判断展示名称为空。

为什么这样写：

这类查询可以用于后台提醒用户完善资料，或者做数据质量检查。

运行结果或预期现象：

如果 Frank 的 `display_name` 是 `NULL`，结果会返回 Frank。

初学者容易犯什么错：

不要写成 `display_name = NULL`。判断空值必须使用 `IS NULL` 或 `IS NOT NULL`。

---

### 本章小结

这一章我们系统学习了单表查询的基础能力。

你需要重点掌握：

- `SELECT` 决定返回哪些字段。
    
- `FROM` 决定从哪张表查数据。
    
- `WHERE` 用来过滤数据。
    
- `AND` 表示多个条件都要满足。
    
- `OR` 表示多个条件满足任意一个即可。
    
- 条件复杂时要主动使用括号。
    
- `IN` 适合同一个字段匹配多个候选值。
    
- `BETWEEN` 适合范围查询，并且包含边界。
    
- `LIKE` 用于模糊匹配。
    
- `ILIKE` 是 PostgreSQL 中不区分大小写的模糊匹配。
    
- `IS NULL` 和 `IS NOT NULL` 用来判断空值。
    
- `ORDER BY` 用来明确排序。
    
- `LIMIT` 和 `OFFSET` 可以实现基础分页。
    
- `AS` 可以给查询结果设置别名。
    

到这里，我们已经能比较熟练地从一张表中查出需要的数据。

不过真实业务很少只有一张表。用户会发布文章，订单会包含商品，评论会属于文章，支付记录会属于订单。下一章会进入多表关系，学习外键、关联查询，以及最常用的 `JOIN`。这也是从“能查一张表”走向“能描述真实业务关系”的关键一步。
## 第 6 章 多表关系：外键、关联查询与数据建模

上一章我们重点学习了单表查询，已经能从 `app_users` 表中按条件、排序和分页查出需要的数据。

但真实业务几乎不会只靠一张表完成。

比如一个博客系统，至少会有：

- 用户表：保存用户信息
    
- 文章表：保存文章内容
    
- 评论表：保存评论内容
    
- 标签表：保存文章标签
    
- 点赞表：保存谁点赞了哪篇文章
    

这些数据之间不是孤立的。文章属于某个用户，评论属于某篇文章，点赞也需要知道“谁点赞了哪篇文章”。

这一章要解决的问题就是：

**当数据分散在多张表里时，如何表达它们之间的关系，又如何把相关数据查出来。**

---

### 为什么需要多张表

假设我们想在系统中保存用户和文章。

一种简单但不合理的方式，是把用户信息直接塞进文章表里：

```sql
CREATE TABLE bad_posts (
    id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    title TEXT NOT NULL,
    content TEXT NOT NULL,
    author_username TEXT NOT NULL,
    author_email TEXT NOT NULL,
    author_display_name TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

这段 SQL 在做什么：

它创建了一张 `bad_posts` 表，每篇文章里都保存文章信息，同时重复保存作者的用户名、邮箱和展示名称。

关键逻辑是什么：

表面看，这样查询文章时很方便，因为文章和作者信息都在一张表里。

为什么这是不合理写法：

如果同一个用户写了 100 篇文章，那么这个用户的邮箱、用户名、展示名称就会重复保存 100 次。

如果用户改了展示名称，我们就要更新他所有文章里的 `author_display_name`。只要漏改一行，数据就会不一致。

运行结果或预期现象：

这张表可以创建成功，也可以插入数据，但它会带来数据冗余和维护问题。

初学者容易犯什么错：

很多初学者会觉得“放在一张表里查询方便”，但忽略了重复数据带来的修改成本。数据库设计不是只看当前能不能查，还要看数据长期是否一致、是否容易维护。

更合理的做法是拆成两张表：

- `app_users` 表保存用户信息。
    
- `posts` 表保存文章信息。
    
- `posts` 表中只保存作者的用户 ID，用它指向 `app_users` 表。
    

这种设计可以避免重复保存用户信息。

```sql
CREATE TABLE posts (
    id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    author_id BIGINT NOT NULL,
    title TEXT NOT NULL,
    content TEXT NOT NULL,
    published BOOLEAN NOT NULL DEFAULT FALSE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

这段 SQL 在做什么：

它创建了一张 `posts` 表，用来保存文章数据。

关键逻辑是什么：

`author_id` 保存作者 ID，而不是重复保存作者的用户名、邮箱和展示名称。

为什么这样写：

作者的详细信息已经在 `app_users` 表里保存过了。文章表只需要保存“这篇文章属于哪个用户”，也就是 `author_id`。

运行结果或预期现象：

执行成功后会看到：

```text
CREATE TABLE
```

初学者容易犯什么错：

有些人会问：只存 `author_id`，那查询文章时怎么显示作者名字？答案是：通过关联查询。后面我们会用 `JOIN` 把文章和用户查在一起。

---

### 一对一、一对多、多对多关系

在多表设计中，最常见的关系有三种：一对一、一对多、多对多。

**一对一**

一对一表示一条数据最多对应另一张表中的一条数据。

例如：

- 一个用户对应一份用户详细资料。
    
- 一个账号对应一个实名认证信息。
    
- 一个订单对应一张发票信息。
    

示例：

```text
app_users 1 ---- 1 user_profiles
```

这种关系适合把不常用或比较独立的信息拆出去。

比如用户登录时经常需要 `username`、`email`、`is_active`，但用户简介、头像、个人网站等信息不是每次都需要，就可以放到 `user_profiles` 表里。

**一对多**

一对多是最常见的关系。

例如：

- 一个用户可以写多篇文章。
    
- 一篇文章只能属于一个作者。
    
- 一个订单可以有多个订单明细。
    
- 一个分类下可以有多个商品。
    

示例：

```text
app_users 1 ---- N posts
```

在这种关系里，通常会在“多”的那一方保存“一”的那一方的 ID。

所以文章表里有 `author_id`，它指向用户表中的 `id`。

**多对多**

多对多表示两边都可以对应多条数据。

例如：

- 一篇文章可以有多个标签。
    
- 一个标签也可以属于多篇文章。
    
- 一个学生可以选多门课。
    
- 一门课也可以有多个学生。
    
- 一个用户可以拥有多个角色。
    
- 一个角色也可以分配给多个用户。
    

示例：

```text
posts N ---- N tags
```

关系型数据库中，多对多通常不能直接靠两张表表达，而是需要一张中间表。

例如文章和标签：

```text
posts
tags
post_tags
```

`post_tags` 用来记录“哪篇文章拥有哪个标签”。

这部分我们会在本章后面用代码演示。

---

### 外键的作用

刚才我们创建的 `posts` 表里有一个 `author_id` 字段：

```sql
author_id BIGINT NOT NULL
```

但目前它只是一个普通数字字段。

这意味着 PostgreSQL 还不知道：

- `author_id` 应该对应 `app_users.id`
    
- 不存在的用户 ID 不能作为作者
    
- 用户被删除时，文章应该如何处理
    

例如，如果你插入一篇文章：

```sql
INSERT INTO posts (author_id, title, content, published)
VALUES (9999, '一篇没有真实作者的文章', '这是一段内容', TRUE);
```

这段 SQL 在做什么：

它向 `posts` 表插入一篇文章，并把作者 ID 设置为 `9999`。

关键逻辑是什么：

如果没有外键约束，PostgreSQL 只会检查 `author_id` 是不是 `BIGINT`，不会检查 `9999` 是否真的存在于 `app_users` 表。

为什么这是问题：

如果系统中根本没有 ID 为 `9999` 的用户，那么这篇文章就变成了“找不到真实作者”的脏数据。

运行结果或预期现象：

如果表中没有外键约束，这条插入语句可能会成功。

初学者容易犯什么错：

以为字段名叫 `author_id`，数据库就自动知道它关联 `app_users.id`。数据库不会靠字段名猜关系，必须显式定义外键。

更合理的写法是在建表时添加外键：

```sql
DROP TABLE IF EXISTS posts;

CREATE TABLE posts (
    id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    author_id BIGINT NOT NULL REFERENCES app_users(id),
    title TEXT NOT NULL,
    content TEXT NOT NULL,
    published BOOLEAN NOT NULL DEFAULT FALSE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

这段 SQL 在做什么：

它先删除已有的 `posts` 表，然后重新创建一张带外键约束的 `posts` 表。

关键逻辑是什么：

`author_id BIGINT NOT NULL REFERENCES app_users(id)` 表示：

- `author_id` 不能为空。
    
- `author_id` 必须引用 `app_users` 表中真实存在的 `id`。
    
- 如果 `app_users` 中没有对应 ID，插入文章会失败。
    

为什么这样写：

外键可以让数据库帮我们保证关系的正确性。文章必须属于一个真实存在的用户，而不能指向一个不存在的作者。

运行结果或预期现象：

执行成功后会看到：

```text
DROP TABLE
CREATE TABLE
```

如果原来没有 `posts` 表，`DROP TABLE IF EXISTS posts;` 也不会报错。

初学者容易犯什么错：

如果 `posts` 表已经有数据，直接删除会丢失数据。这里是学习环境，所以可以这样做。真实项目中修改表结构要非常谨慎，通常需要迁移脚本和备份。

现在再尝试插入不存在作者的文章：

```sql
INSERT INTO posts (author_id, title, content, published)
VALUES (9999, '一篇没有真实作者的文章', '这是一段内容', TRUE);
```

这段 SQL 在做什么：

它仍然试图插入作者 ID 为 `9999` 的文章。

关键逻辑是什么：

因为 `author_id` 有外键约束，PostgreSQL 会检查 `app_users(id)` 中是否存在 `9999`。

为什么这样写会失败：

如果没有 ID 为 `9999` 的用户，数据库会拒绝这条数据，避免产生无效关系。

运行结果或预期现象：

会看到类似错误：

```text
ERROR:  insert or update on table "posts" violates foreign key constraint
```

初学者容易犯什么错：

看到报错就以为外键麻烦。其实这正是外键的价值：它阻止了错误数据进入数据库。

---

### 插入文章测试数据

为了练习关联查询，我们先插入几篇文章。

假设 `app_users` 表中已经有这些用户：

```sql
SELECT id, username, email
FROM app_users
ORDER BY id ASC;
```

这段 SQL 在做什么：

它查询当前用户表中的用户 ID、用户名和邮箱。

关键逻辑是什么：

我们需要知道用户的 `id`，才能把文章的 `author_id` 指向真实用户。

为什么这样写：

插入文章前，先查作者 ID，可以避免随便猜数字造成外键错误。

运行结果或预期现象：

你可能会看到类似结果：

```text
 id | username |       email
----+----------+-------------------
  1 | alice    | alice@example.com
  2 | bob      | bob@example.com
  3 | carol    | carol@example.com
  4 | david    | david@example.com
```

初学者容易犯什么错：

不要假设 Alice 的 ID 一定是 1。如果你之前插入、删除过数据，自增 ID 可能已经变化。应该先查询实际 ID。

假设 Alice 的 ID 是 1，Bob 的 ID 是 2，David 的 ID 是 4，可以插入文章：

```sql
INSERT INTO posts (author_id, title, content, published)
VALUES
    (1, 'PostgreSQL 入门笔记', '这是一篇介绍 PostgreSQL 基础概念的文章。', TRUE),
    (1, 'SQL 查询基础', '这是一篇介绍 SELECT、WHERE 和 ORDER BY 的文章。', TRUE),
    (2, '数据库表设计经验', '这是一篇关于字段、主键和约束的文章。', TRUE),
    (4, '草稿：事务机制学习', '这篇文章还没有发布。', FALSE);
```

这段 SQL 在做什么：

它向 `posts` 表中插入 4 篇文章，其中 Alice 写了 2 篇，Bob 写了 1 篇，David 写了 1 篇。

关键逻辑是什么：

`author_id` 对应 `app_users.id`。

`published` 表示文章是否已经发布。

为什么这样写：

这些测试数据能帮助我们演示一对多关系：一个用户可以写多篇文章，一篇文章只属于一个作者。

运行结果或预期现象：

如果作者 ID 都存在，会看到：

```text
INSERT 0 4
```

初学者容易犯什么错：

如果 `author_id` 对应的用户不存在，会触发外键错误。解决方式不是删除外键，而是确认用户是否存在，或者插入正确的用户 ID。

---

### INNER JOIN：只查有关联的数据

现在我们想查询文章列表，同时显示作者用户名。

如果只查 `posts` 表：

```sql
SELECT id, title, author_id, published
FROM posts;
```

这段 SQL 在做什么：

它查询文章的 ID、标题、作者 ID 和发布状态。

关键逻辑是什么：

文章表里只有 `author_id`，没有作者用户名和邮箱。

为什么这样写还不够：

页面上通常不想显示“作者 ID 是 1”，而是想显示“作者是 Alice”。作者信息在 `app_users` 表中，所以需要关联查询。

运行结果或预期现象：

你会看到文章信息，但作者只是数字 ID。

初学者容易犯什么错：

看到 `author_id` 后，以为必须把作者名称也冗余保存到文章表中。其实应该通过 `JOIN` 从用户表查出来。

使用 `INNER JOIN` 可以把两张表关联起来：

```sql
SELECT
    posts.id,
    posts.title,
    app_users.username AS author_username,
    posts.published,
    posts.created_at
FROM posts
INNER JOIN app_users
    ON posts.author_id = app_users.id;
```

这段 SQL 在做什么：

它查询文章列表，并把每篇文章对应的作者用户名一起查出来。

关键逻辑是什么：

`FROM posts` 表示主查询从文章表开始。

`INNER JOIN app_users` 表示把用户表关联进来。

`ON posts.author_id = app_users.id` 表示关联条件是文章的 `author_id` 等于用户的 `id`。

`app_users.username AS author_username` 表示把作者用户名显示为 `author_username`。

为什么这样写：

文章表只保存作者 ID，用户表保存作者详细信息。通过 `JOIN`，我们可以在查询时把两边数据组合起来。

运行结果或预期现象：

你可能会看到类似结果：

```text
 id |       title        | author_username | published |          created_at
----+--------------------+-----------------+-----------+-------------------------------
  1 | PostgreSQL 入门笔记 | alice           | t         | 2026-05-06 11:00:00+08
  2 | SQL 查询基础        | alice           | t         | 2026-05-06 11:01:00+08
  3 | 数据库表设计经验    | bob             | t         | 2026-05-06 11:02:00+08
  4 | 草稿：事务机制学习  | david           | f         | 2026-05-06 11:03:00+08
```

初学者容易犯什么错：

- 忘记 `ON` 条件，导致查询结果异常膨胀。
    
- 两张表都有 `id` 字段时，只写 `id`，导致字段含义不清。
    
- 不给重复含义的字段起别名，结果难以阅读。
    
- 以为 `JOIN` 会改变表里的数据。`JOIN` 只是查询时组合结果，不会修改原表。
    

为了避免字段歧义，我们经常给表起别名：

```sql
SELECT
    p.id,
    p.title,
    u.username AS author_username,
    p.published,
    p.created_at
FROM posts AS p
INNER JOIN app_users AS u
    ON p.author_id = u.id;
```

这段 SQL 在做什么：

它和上一条 SQL 查询同样的数据，但使用了表别名 `p` 和 `u`。

关键逻辑是什么：

`posts AS p` 表示后面可以用 `p` 代表 `posts` 表。

`app_users AS u` 表示后面可以用 `u` 代表 `app_users` 表。

为什么这样写：

当查询涉及多张表时，表名可能很长。使用别名可以让 SQL 更简洁，也更易读。

运行结果或预期现象：

结果和上一条查询基本相同。

初学者容易犯什么错：

一旦给表起了别名，后面就应该使用别名。例如已经写了 `posts AS p`，后面就不要混用 `posts.id`，而应写 `p.id`。

---

### LEFT JOIN：保留左表中没有关联的数据

`INNER JOIN` 只返回两边能匹配上的数据。

但有些场景中，我们希望即使没有关联数据，也保留左边表的数据。

例如，我们想查询所有用户，以及他们写过的文章。即使某个用户还没有写文章，也希望显示出来。

这时可以使用 `LEFT JOIN`。

```sql
SELECT
    u.id AS user_id,
    u.username,
    p.id AS post_id,
    p.title
FROM app_users AS u
LEFT JOIN posts AS p
    ON u.id = p.author_id
ORDER BY u.id ASC, p.id ASC;
```

这段 SQL 在做什么：

它查询所有用户，并尽可能带出每个用户写过的文章。

关键逻辑是什么：

`FROM app_users AS u` 表示左表是用户表。

`LEFT JOIN posts AS p` 表示关联文章表。

`ON u.id = p.author_id` 表示用户 ID 匹配文章作者 ID。

`LEFT JOIN` 的特点是：左表中的行都会保留，即使右表没有匹配数据。

为什么这样写：

如果要做“用户及其文章数量”“作者列表”“用户内容贡献情况”等功能，不能只查有文章的用户，也要看到没有文章的用户。

运行结果或预期现象：

你可能会看到类似：

```text
 user_id | username | post_id |       title
---------+----------+---------+--------------------
       1 | alice    |       1 | PostgreSQL 入门笔记
       1 | alice    |       2 | SQL 查询基础
       2 | bob      |       3 | 数据库表设计经验
       3 | carol    |         |
       4 | david    |       4 | 草稿：事务机制学习
```

如果 Carol 没有文章，`post_id` 和 `title` 会显示为空。

初学者容易犯什么错：

- 以为 `LEFT JOIN` 只返回匹配上的数据。实际上它会保留左表所有数据。
    
- 不理解右表字段为什么会是空值。因为右表没有匹配记录时，右表字段自然是 `NULL`。
    
- 把左表和右表顺序写反，导致结果和预期不同。
    

如果只想找“还没有写过文章的用户”，可以这样写：

```sql
SELECT
    u.id,
    u.username,
    u.email
FROM app_users AS u
LEFT JOIN posts AS p
    ON u.id = p.author_id
WHERE p.id IS NULL;
```

这段 SQL 在做什么：

它查询没有任何文章的用户。

关键逻辑是什么：

先用 `LEFT JOIN` 保留所有用户。

对于没有文章的用户，`p.id` 会是 `NULL`。

所以 `WHERE p.id IS NULL` 可以筛选出没有匹配文章的用户。

为什么这样写：

这是 `LEFT JOIN` 的常见用法之一：查找“没有关联记录”的数据。

运行结果或预期现象：

如果 Carol 没有写过文章，就会返回 Carol。

初学者容易犯什么错：

不要写成 `p.id = NULL`。判断空值要用 `IS NULL`，这一点和上一章讲过的 NULL 查询规则一致。

---

### 多表查询中的 WHERE 条件位置

关联查询中，`WHERE` 条件非常重要。条件写在哪里，可能会影响结果。

例如，我们想查询所有用户，以及他们已经发布的文章。

很多初学者可能会这样写：

```sql
SELECT
    u.id AS user_id,
    u.username,
    p.id AS post_id,
    p.title,
    p.published
FROM app_users AS u
LEFT JOIN posts AS p
    ON u.id = p.author_id
WHERE p.published = TRUE;
```

这段 SQL 在做什么：

它看起来像是在查询所有用户和他们已发布的文章。

关键逻辑是什么：

`LEFT JOIN` 原本会保留所有用户。

但 `WHERE p.published = TRUE` 会在关联之后过滤结果。

为什么这可能不是预期结果：

对于没有文章的用户，`p.published` 是 `NULL`，不等于 `TRUE`，所以这些用户会被过滤掉。

这样一来，查询结果会更像 `INNER JOIN`，没有文章的用户不会出现。

运行结果或预期现象：

只会返回有已发布文章的用户，没有文章的用户会消失。

初学者容易犯什么错：

以为用了 `LEFT JOIN` 就一定保留左表全部数据，但后面的 `WHERE` 条件可能把右表为空的记录过滤掉。

如果希望保留所有用户，只把文章限制为已发布，可以把条件放到 `ON` 里：

```sql
SELECT
    u.id AS user_id,
    u.username,
    p.id AS post_id,
    p.title,
    p.published
FROM app_users AS u
LEFT JOIN posts AS p
    ON u.id = p.author_id
   AND p.published = TRUE
ORDER BY u.id ASC, p.id ASC;
```

这段 SQL 在做什么：

它查询所有用户，并只关联这些用户已经发布的文章。

关键逻辑是什么：

`LEFT JOIN` 仍然保留所有用户。

`AND p.published = TRUE` 放在 `ON` 条件里，表示右表只匹配已发布文章。

如果某个用户没有已发布文章，用户仍然会出现，只是文章字段为空。

为什么这样写：

当你想保留左表所有数据，同时限制右表匹配范围时，条件经常应该放在 `ON` 中。

运行结果或预期现象：

所有用户都会出现；没有已发布文章的用户，其文章字段会是 `NULL`。

初学者容易犯什么错：

不能机械记忆“条件都写 WHERE”。在 `LEFT JOIN` 中，右表条件写在 `WHERE` 还是 `ON`，结果可能不同。

---

### 多对多关系：文章和标签

接下来我们看一个典型多对多场景：文章和标签。

一篇文章可以有多个标签，例如：

- PostgreSQL 入门笔记：`PostgreSQL`、`数据库`、`入门`
    
- SQL 查询基础：`SQL`、`数据库`、`查询`
    

一个标签也可以属于多篇文章，例如 `数据库` 标签可以出现在很多文章上。

这就是多对多关系。

我们先创建标签表：

```sql
CREATE TABLE tags (
    id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    name TEXT NOT NULL UNIQUE
);
```

这段 SQL 在做什么：

它创建了一张 `tags` 表，用来保存标签。

关键逻辑是什么：

`id` 是标签主键。

`name` 是标签名称，不能为空且不能重复。

为什么这样写：

标签是独立的数据对象。多个文章可以复用同一个标签，所以标签应该单独成表，而不是每篇文章里随便写一串字符串。

运行结果或预期现象：

执行成功后会看到：

```text
CREATE TABLE
```

初学者容易犯什么错：

不要把多个标签直接写成一个字符串字段，例如 `'PostgreSQL,数据库,入门'`。这种写法后续很难查询、统计和维护。

插入标签：

```sql
INSERT INTO tags (name)
VALUES
    ('PostgreSQL'),
    ('SQL'),
    ('数据库'),
    ('入门'),
    ('查询');
```

这段 SQL 在做什么：

它插入 5 个标签。

关键逻辑是什么：

每个标签名称必须唯一。

为什么这样写：

标签可以被多篇文章复用，统一保存后可以避免同一个标签出现多个写法。

运行结果或预期现象：

执行成功后会看到：

```text
INSERT 0 5
```

初学者容易犯什么错：

如果重复执行这条 SQL，会因为 `name` 唯一约束而报错。这是正常的，因为标签不能重复。

现在创建中间表 `post_tags`：

```sql
CREATE TABLE post_tags (
    post_id BIGINT NOT NULL REFERENCES posts(id) ON DELETE CASCADE,
    tag_id BIGINT NOT NULL REFERENCES tags(id) ON DELETE CASCADE,
    PRIMARY KEY (post_id, tag_id)
);
```

这段 SQL 在做什么：

它创建了一张文章和标签的中间表，用来记录“哪篇文章拥有哪些标签”。

关键逻辑是什么：

`post_id` 引用 `posts(id)`。

`tag_id` 引用 `tags(id)`。

`PRIMARY KEY (post_id, tag_id)` 表示同一篇文章不能重复绑定同一个标签。

`ON DELETE CASCADE` 表示如果文章或标签被删除，对应的关联记录也自动删除。

为什么这样写：

多对多关系需要中间表表达。`post_tags` 不保存文章标题，也不保存标签名称，只保存两者之间的关系。

运行结果或预期现象：

执行成功后会看到：

```text
CREATE TABLE
```

初学者容易犯什么错：

- 忘记给中间表设置联合主键，导致同一篇文章可以重复绑定同一个标签。
    
- 在中间表中重复保存文章标题和标签名称，造成数据冗余。
    
- 不理解 `ON DELETE CASCADE`，误删文章或标签时关联关系也会被删除。真实项目中要谨慎选择删除策略。
    

假设文章和标签 ID 如下：

```sql
SELECT id, title FROM posts ORDER BY id;
SELECT id, name FROM tags ORDER BY id;
```

这两段 SQL 在做什么：

第一条查询文章 ID 和标题。

第二条查询标签 ID 和名称。

关键逻辑是什么：

绑定文章和标签前，要先知道它们各自的真实 ID。

为什么这样写：

不要凭感觉猜 ID，尤其是在你多次插入或删除数据之后，自增 ID 不一定连续。

运行结果或预期现象：

你会看到文章列表和标签列表。

初学者容易犯什么错：

在错误数据库中查询，或者假设 ID 一定从 1 开始且连续。

假设：

- 文章 1 是 `PostgreSQL 入门笔记`
    
- 文章 2 是 `SQL 查询基础`
    
- 标签 1 是 `PostgreSQL`
    
- 标签 2 是 `SQL`
    
- 标签 3 是 `数据库`
    
- 标签 4 是 `入门`
    
- 标签 5 是 `查询`
    

可以插入关联关系：

```sql
INSERT INTO post_tags (post_id, tag_id)
VALUES
    (1, 1),
    (1, 3),
    (1, 4),
    (2, 2),
    (2, 3),
    (2, 5);
```

这段 SQL 在做什么：

它给文章绑定标签。

关键逻辑是什么：

`(1, 1)` 表示文章 1 绑定标签 1。

`(1, 3)` 表示文章 1 绑定标签 3。

同一篇文章可以对应多个标签，同一个标签也可以对应多篇文章。

为什么这样写：

中间表把多对多关系拆成多条“一篇文章对应一个标签”的记录。

运行结果或预期现象：

执行成功后会看到：

```text
INSERT 0 6
```

初学者容易犯什么错：

如果插入不存在的 `post_id` 或 `tag_id`，会触发外键错误。如果重复插入同样的 `(post_id, tag_id)`，会触发主键冲突。

现在查询文章及其标签：

```sql
SELECT
    p.id AS post_id,
    p.title,
    t.name AS tag_name
FROM posts AS p
INNER JOIN post_tags AS pt
    ON p.id = pt.post_id
INNER JOIN tags AS t
    ON pt.tag_id = t.id
ORDER BY p.id ASC, t.id ASC;
```

这段 SQL 在做什么：

它查询文章以及每篇文章绑定的标签。

关键逻辑是什么：

先从 `posts` 表出发。

通过 `post_tags` 找到文章和标签的对应关系。

再通过 `tags` 表查到标签名称。

为什么这样写：

多对多查询通常需要经过中间表。文章表和标签表本身没有直接保存对方 ID，关系保存在 `post_tags` 中。

运行结果或预期现象：

你可能会看到：

```text
 post_id |       title        |  tag_name
---------+--------------------+------------
       1 | PostgreSQL 入门笔记 | PostgreSQL
       1 | PostgreSQL 入门笔记 | 数据库
       1 | PostgreSQL 入门笔记 | 入门
       2 | SQL 查询基础        | SQL
       2 | SQL 查询基础        | 数据库
       2 | SQL 查询基础        | 查询
```

初学者容易犯什么错：

- 忘记中间表，试图直接 `JOIN posts` 和 `tags`。
    
- `ON` 条件写错，例如把 `p.id = t.id` 当成文章和标签关系。
    
- 多表都有 `id` 字段时不写表别名，导致 SQL 难以理解或直接报错。
    

---

### 用用户和文章示例理解关联设计

到这里，我们已经接触了三组表：

```text
app_users
posts
tags
post_tags
```

它们之间的关系可以理解成：

```text
app_users 1 ---- N posts

posts N ---- N tags
posts 1 ---- N post_tags
tags  1 ---- N post_tags
```

换成人话就是：

- 一个用户可以写多篇文章。
    
- 一篇文章只能有一个作者。
    
- 一篇文章可以有多个标签。
    
- 一个标签可以被多篇文章使用。
    
- `post_tags` 负责记录文章和标签之间的绑定关系。
    

这就是数据建模的核心思路：

**先识别业务对象，再识别对象之间的关系，最后决定哪些字段放在哪张表里。**

如果把所有数据都放在一张表里，短期看似简单，长期会出现大量重复和不一致。

如果拆表过度，又会让查询复杂度变高，初学阶段也容易迷失。

一个实用判断方式是：

|问题|倾向设计|
|---|---|
|这个信息是否会被多处复用？|适合单独成表|
|这个信息是否属于某个对象的属性？|适合放在当前表|
|这个关系是否是一对多？|在“多”的一方放外键|
|这个关系是否是多对多？|使用中间表|
|这个字段是否会频繁变化？|避免在多处重复保存|

例如作者用户名会变化，也会被多篇文章使用，所以不应该重复存在每篇文章里。

文章标题属于文章本身，所以应该放在 `posts` 表中。

标签会被多篇文章复用，所以应该有独立的 `tags` 表。

文章和标签是多对多，所以需要 `post_tags` 中间表。

---

### 多表查询中的常见错误

**错误一：忘记关联条件**

错误示例：

```sql
SELECT
    p.title,
    u.username
FROM posts AS p
INNER JOIN app_users AS u;
```

这段 SQL 在做什么：

它试图把文章表和用户表关联起来，但没有写 `ON` 条件。

关键逻辑是什么：

没有关联条件时，数据库不知道文章和用户应该如何匹配。

为什么这是错误写法：

在 PostgreSQL 中，这通常会直接报语法错误，因为 `JOIN` 需要明确关联条件。即使在某些写法中形成笛卡尔积，也会产生大量无意义组合。

运行结果或预期现象：

可能会报错，提示需要 `ON` 或 `USING` 条件。

初学者容易犯什么错：

只记住了 `JOIN 表名`，忘了 `ON 表A.字段 = 表B.字段` 才是关联的核心。

正确写法：

```sql
SELECT
    p.title,
    u.username
FROM posts AS p
INNER JOIN app_users AS u
    ON p.author_id = u.id;
```

这段 SQL 在做什么：

它根据文章的 `author_id` 和用户的 `id` 关联文章与作者。

关键逻辑是什么：

`p.author_id = u.id` 是文章和作者之间的真实关系。

为什么这样写：

关联查询不是随便把两张表放在一起，而是通过明确的关系字段把数据连接起来。

运行结果或预期现象：

每篇文章会显示对应作者用户名。

初学者容易犯什么错：

`ON` 条件不要写成看起来相同但业务上无关的字段，例如 `p.id = u.id`。文章 ID 和用户 ID 即使数字碰巧相同，也不代表它们有关联。

**错误二：字段名歧义**

错误示例：

```sql
SELECT id, title, username
FROM posts AS p
INNER JOIN app_users AS u
    ON p.author_id = u.id;
```

这段 SQL 在做什么：

它想查询文章 ID、文章标题和作者用户名。

关键逻辑是什么：

`posts` 表和 `app_users` 表都有 `id` 字段。

为什么这是错误写法：

数据库不知道 `id` 指的是 `p.id`，还是 `u.id`。

运行结果或预期现象：

会出现类似：

```text
ERROR:  column reference "id" is ambiguous
```

初学者容易犯什么错：

多表查询时仍然像单表查询那样直接写字段名。只要多个表中有同名字段，就应该加表别名。

正确写法：

```sql
SELECT
    p.id AS post_id,
    p.title,
    u.id AS author_id,
    u.username
FROM posts AS p
INNER JOIN app_users AS u
    ON p.author_id = u.id;
```

这段 SQL 在做什么：

它明确查询文章 ID、文章标题、作者 ID 和作者用户名。

关键逻辑是什么：

`p.id AS post_id` 表示文章 ID。

`u.id AS author_id` 表示作者用户 ID。

为什么这样写：

加上表别名和字段别名后，查询含义清晰，结果也更容易被后端代码或读者理解。

运行结果或预期现象：

结果中会有清楚的列名：`post_id`、`title`、`author_id`、`username`。

初学者容易犯什么错：

只给部分字段加别名，结果仍然不清楚。多表查询中，重要字段最好显式写出来源和含义。

**错误三：把外键当成必须展示给用户的字段**

错误示例：

```sql
SELECT id, title, author_id
FROM posts;
```

这段 SQL 在做什么：

它查询文章 ID、标题和作者 ID。

关键逻辑是什么：

`author_id` 是内部关联字段。

为什么这在用户界面中通常不够好：

普通用户看不懂作者 ID 是谁。他们更希望看到作者用户名、展示名称或头像。

运行结果或预期现象：

结果会显示数字形式的作者 ID。

初学者容易犯什么错：

以为表里有什么字段，页面就直接展示什么字段。数据库内部字段和用户界面展示字段不是一回事。

更适合展示的查询：

```sql
SELECT
    p.id,
    p.title,
    u.display_name,
    u.username
FROM posts AS p
INNER JOIN app_users AS u
    ON p.author_id = u.id;
```

这段 SQL 在做什么：

它查询文章，并带出作者的展示名称和用户名。

关键逻辑是什么：

文章表通过 `author_id` 找到用户表，再从用户表中取展示信息。

为什么这样写：

数据库内部用 ID 建立稳定关系，对外展示时再通过关联查询拿到可读信息。

运行结果或预期现象：

页面可以显示文章标题和作者名称，而不是只显示作者 ID。

初学者容易犯什么错：

为了展示方便，把作者名称重复存到文章表里。这样短期少写一个 `JOIN`，长期会增加数据不一致风险。

---

### 本章小结

这一章我们从单表查询走向了真实业务中更常见的多表关系。

你需要重点掌握：

- 多张表可以减少重复数据，让数据更容易维护。
    
- 一对多关系通常在“多”的一方保存外键。
    
- 多对多关系通常需要中间表。
    
- 外键可以保证引用的数据真实存在。
    
- `INNER JOIN` 只返回两边能匹配上的数据。
    
- `LEFT JOIN` 会保留左表数据，即使右表没有匹配记录。
    
- 多表查询中要明确写出 `ON` 条件。
    
- 多张表有同名字段时，应使用表别名和字段别名。
    
- `LEFT JOIN` 中右表条件写在 `WHERE` 还是 `ON`，可能影响结果。
    
- 真实建模时，要先识别业务对象，再识别对象之间的关系。
    

到这里，我们已经能表达“用户写文章”“文章拥有标签”这样的业务关系。

下一章会继续使用这些表，学习聚合与分组。我们会从“查出每篇文章”进一步走向“统计每个用户写了多少篇文章”“统计每个标签下有多少篇文章”“筛选文章数量超过某个值的作者”。这会让 SQL 从查询明细数据，进入基础数据分析阶段。
## 第 7 章 聚合与分组：用 SQL 做基础数据统计

上一章我们从单表查询进入了多表关系，已经能表达“用户写文章”“文章拥有标签”这样的业务关系。

这一章继续使用这些表：

```text
app_users
posts
tags
post_tags
```

前面我们主要是在查“明细数据”，比如：

- 查出所有用户
    
- 查出所有文章
    
- 查出某篇文章的作者
    
- 查出每篇文章有哪些标签
    

但真实业务中，我们经常不只是想看每一条记录，还想看统计结果：

- 一共有多少个用户？
    
- 已发布文章有多少篇？
    
- 每个用户写了多少篇文章？
    
- 每个标签下有多少篇文章？
    
- 哪些作者写了 2 篇以上文章？
    
- 启用用户和禁用用户分别有多少？
    

这些问题就需要用到 SQL 的**聚合函数**和**分组查询**。

---

### 为什么数据库适合做基础统计

很多初学者会有一个习惯：先把所有数据查出来，再在程序里统计。

例如，想知道一共有多少用户，可能会先这样查：

```sql
SELECT id, username, email
FROM app_users;
```

这段 SQL 在做什么：

它把 `app_users` 表中的用户 ID、用户名和邮箱全部查出来。

关键逻辑是什么：

这是一条明细查询，返回的是一行一行的用户数据，而不是统计结果。

为什么这样写不适合统计总数：

如果用户只有 6 个，这样做问题不大。但如果用户有 100 万个，把所有用户都查到应用程序里再统计数量，就会浪费数据库、网络和应用服务器资源。

运行结果或预期现象：

它会返回很多行用户数据，每一行代表一个用户。

初学者容易犯什么错：

把“能实现”当成“合理实现”。小数据量下在程序里统计看不出问题，但数据量变大后会明显变慢。

更合理的方式是让数据库直接统计：

```sql
SELECT COUNT(*) AS user_count
FROM app_users;
```

这段 SQL 在做什么：

它统计 `app_users` 表中一共有多少行用户数据。

关键逻辑是什么：

`COUNT(*)` 是聚合函数，用来统计行数。

`AS user_count` 给统计结果起了一个更容易理解的列名。

为什么这样写：

数据库本来就擅长处理数据扫描、过滤和统计。让数据库直接返回统计结果，比把所有明细查出来再交给程序统计更合适。

运行结果或预期现象：

你可能会看到类似结果：

```text
 user_count
------------
          6
```

这表示当前用户表中有 6 行数据。

初学者容易犯什么错：

`COUNT(*)` 返回的是行数，不是某个字段值的数量。只要这一行存在，就会被统计进去。

---

### 常用聚合函数：COUNT、SUM、AVG、MAX、MIN

聚合函数的作用是：**把多行数据汇总成一个结果**。

常见聚合函数有：

|函数|作用|示例问题|
|---|---|---|
|`COUNT`|统计数量|一共有多少篇文章|
|`SUM`|求和|总库存是多少|
|`AVG`|求平均值|平均价格是多少|
|`MAX`|求最大值|最新创建时间是哪天|
|`MIN`|求最小值|最早注册时间是哪天|

先看 `COUNT`。

```sql
SELECT COUNT(*) AS post_count
FROM posts;
```

这段 SQL 在做什么：

它统计 `posts` 表中一共有多少篇文章。

关键逻辑是什么：

`COUNT(*)` 会统计表中的行数，每一行文章都会被计入。

为什么这样写：

文章数量是一个典型统计需求。比如后台首页可能要展示“当前系统共有多少篇文章”。

运行结果或预期现象：

如果 `posts` 表中有 4 篇文章，结果可能是：

```text
 post_count
------------
          4
```

初学者容易犯什么错：

不要以为 `COUNT(*)` 会返回所有文章内容。它只返回一个统计数字。

可以加上 `WHERE` 统计已发布文章数量：

```sql
SELECT COUNT(*) AS published_post_count
FROM posts
WHERE published = TRUE;
```

这段 SQL 在做什么：

它统计 `posts` 表中已发布的文章数量。

关键逻辑是什么：

`WHERE published = TRUE` 先筛选出已发布文章。

`COUNT(*)` 再统计筛选后的行数。

为什么这样写：

很多业务统计都不是统计全部数据，而是统计符合某个条件的数据。例如已发布文章、启用用户、未处理订单等。

运行结果或预期现象：

如果 4 篇文章中有 3 篇已发布，结果可能是：

```text
 published_post_count
----------------------
                    3
```

初学者容易犯什么错：

要理解执行逻辑：先通过 `WHERE` 过滤，再进行聚合统计。不是先统计全部文章，再去判断 `published`。

再看 `MAX` 和 `MIN`。

```sql
SELECT
    MIN(created_at) AS first_user_created_at,
    MAX(created_at) AS latest_user_created_at
FROM app_users;
```

这段 SQL 在做什么：

它查询用户表中最早的创建时间和最晚的创建时间。

关键逻辑是什么：

`MIN(created_at)` 返回最小的创建时间，也就是最早注册的用户时间。

`MAX(created_at)` 返回最大的创建时间，也就是最近注册的用户时间。

为什么这样写：

这类统计常用于了解数据时间范围，例如系统最早用户是什么时候创建的，最近一次注册发生在什么时候。

运行结果或预期现象：

你可能会看到：

```text
   first_user_created_at    |   latest_user_created_at
----------------------------+----------------------------
 2026-05-06 10:10:00+08     | 2026-05-06 10:30:00+08
```

初学者容易犯什么错：

`MIN` 和 `MAX` 不只可以用于数字，也可以用于时间。对时间来说，较小通常表示更早，较大表示更晚。

为了演示 `SUM` 和 `AVG`，可以继续使用上一章或前面创建过的 `products_v2` 表。如果你还没有创建，也可以先跳过这个示例。

```sql
SELECT
    COUNT(*) AS product_count,
    SUM(stock) AS total_stock,
    AVG(price) AS average_price,
    MAX(price) AS max_price,
    MIN(price) AS min_price
FROM products_v2;
```

这段 SQL 在做什么：

它统计商品数量、总库存、平均价格、最高价格和最低价格。

关键逻辑是什么：

`COUNT(*)` 统计商品行数。

`SUM(stock)` 把所有商品库存加起来。

`AVG(price)` 计算平均价格。

`MAX(price)` 找出最高价格。

`MIN(price)` 找出最低价格。

为什么这样写：

商品、订单、库存、金额这类数据非常适合用聚合函数做统计。

运行结果或预期现象：

你可能会看到类似结果：

```text
 product_count | total_stock |    average_price    | max_price | min_price
---------------+-------------+---------------------+-----------+-----------
             3 |         160 | 95.6666666666666667 |    129.00 |     59.00
```

初学者容易犯什么错：

`AVG` 的结果可能有很多小数位。如果要控制展示格式，可以在后续学习函数或格式化时处理。不要为了显示好看就把金额字段设计成 `TEXT`。

---

### COUNT(*)、COUNT(字段) 和 NULL 的区别

`COUNT` 是最常用的聚合函数，但也最容易被误解。

先看这个查询：

```sql
SELECT COUNT(*) AS total_users
FROM app_users;
```

这段 SQL 在做什么：

它统计 `app_users` 表中一共有多少行。

关键逻辑是什么：

`COUNT(*)` 不关心某个字段是否为空，只要这一行存在，就会被统计。

为什么这样写：

如果你想统计表中总共有多少条记录，通常使用 `COUNT(*)`。

运行结果或预期现象：

如果表中有 6 个用户，结果是：

```text
 total_users
-------------
           6
```

初学者容易犯什么错：

有些人以为 `*` 会查询所有字段，所以性能一定很差。这里的 `COUNT(*)` 不是返回所有字段，而是统计行数。

再看 `COUNT(display_name)`：

```sql
SELECT COUNT(display_name) AS users_with_display_name
FROM app_users;
```

这段 SQL 在做什么：

它统计 `display_name` 不为 `NULL` 的用户数量。

关键逻辑是什么：

`COUNT(字段名)` 只统计该字段不是 `NULL` 的行。

为什么这样写：

如果你想知道有多少用户填写了展示名称，就可以统计 `display_name` 字段。

运行结果或预期现象：

如果 6 个用户中有 5 个填写了展示名称，1 个用户的 `display_name` 是 `NULL`，结果可能是：

```text
 users_with_display_name
-------------------------
                       5
```

初学者容易犯什么错：

`COUNT(display_name)` 不是统计所有用户，而是统计 `display_name` 不为空的用户。这个区别非常重要。

可以把两者放在一起对比：

```sql
SELECT
    COUNT(*) AS total_users,
    COUNT(display_name) AS users_with_display_name
FROM app_users;
```

这段 SQL 在做什么：

它同时统计总用户数和填写了展示名称的用户数。

关键逻辑是什么：

`COUNT(*)` 统计所有行。

`COUNT(display_name)` 只统计 `display_name` 不为 `NULL` 的行。

为什么这样写：

这个查询可以快速观察字段完整度。例如有多少用户注册了账号，又有多少用户完善了展示名称。

运行结果或预期现象：

结果可能是：

```text
 total_users | users_with_display_name
-------------+-------------------------
           6 |                       5
```

初学者容易犯什么错：

不要把 `NULL` 和空字符串混为一谈。如果 `display_name = ''`，它不是 `NULL`，`COUNT(display_name)` 仍然会统计它。

---

### GROUP BY 的含义：按某个维度分组统计

前面的聚合查询都是把整张表汇总成一个结果。

例如：

```sql
SELECT COUNT(*) AS total_users
FROM app_users;
```

它只返回一个总数。

但真实业务中，我们经常想“按某个维度分别统计”。

比如：

- 按用户启用状态统计人数
    
- 按作者统计文章数量
    
- 按标签统计文章数量
    
- 按日期统计注册人数
    
- 按商品状态统计商品数量
    

这时就需要 `GROUP BY`。

先看一个简单例子：按用户启用状态统计人数。

```sql
SELECT
    is_active,
    COUNT(*) AS user_count
FROM app_users
GROUP BY is_active;
```

这段 SQL 在做什么：

它按照 `is_active` 字段把用户分成不同组，并统计每组有多少用户。

关键逻辑是什么：

`GROUP BY is_active` 表示按启用状态分组。

`COUNT(*)` 表示统计每个分组中的行数。

为什么这样写：

如果我们想知道启用用户和禁用用户分别有多少，就不能只统计一个总数，而要按 `is_active` 分组。

运行结果或预期现象：

你可能会看到：

```text
 is_active | user_count
-----------+------------
 f         |          2
 t         |          4
```

这表示禁用用户 2 个，启用用户 4 个。

初学者容易犯什么错：

`GROUP BY` 不是排序。它的作用是分组统计，而不是控制结果顺序。如果想排序，还需要写 `ORDER BY`。

可以加排序：

```sql
SELECT
    is_active,
    COUNT(*) AS user_count
FROM app_users
GROUP BY is_active
ORDER BY is_active DESC;
```

这段 SQL 在做什么：

它按启用状态统计用户数量，并让启用状态排在前面。

关键逻辑是什么：

`GROUP BY is_active` 负责分组。

`ORDER BY is_active DESC` 负责排序。

为什么这样写：

分组和排序是两个不同步骤。分组得到统计结果，排序决定这些结果的显示顺序。

运行结果或预期现象：

可能得到：

```text
 is_active | user_count
-----------+------------
 t         |          4
 f         |          2
```

初学者容易犯什么错：

不要以为 `GROUP BY` 后的结果天然有稳定顺序。需要顺序时，明确写 `ORDER BY`。

---

### 按作者统计文章数量

上一章我们建立了 `app_users` 和 `posts` 的一对多关系：

```text
app_users 1 ---- N posts
```

现在我们想统计：每个作者写了多少篇文章。

可以先从 `posts` 表统计：

```sql
SELECT
    author_id,
    COUNT(*) AS post_count
FROM posts
GROUP BY author_id
ORDER BY post_count DESC;
```

这段 SQL 在做什么：

它按照 `author_id` 分组，统计每个作者 ID 对应多少篇文章。

关键逻辑是什么：

`GROUP BY author_id` 把同一个作者的文章分到一组。

`COUNT(*)` 统计每组文章数量。

`ORDER BY post_count DESC` 按文章数量从多到少排序。

为什么这样写：

文章表中保存了 `author_id`，所以可以直接按作者 ID 统计文章数量。

运行结果或预期现象：

你可能会看到：

```text
 author_id | post_count
-----------+------------
         1 |          2
         2 |          1
         4 |          1
```

这表示作者 ID 为 1 的用户写了 2 篇文章，作者 ID 为 2 和 4 的用户各写了 1 篇。

初学者容易犯什么错：

这个结果只有作者 ID，不够直观。真实展示时通常还需要作者用户名，这就要结合 `JOIN`。

把用户表关联进来：

```sql
SELECT
    u.id AS author_id,
    u.username,
    COUNT(p.id) AS post_count
FROM app_users AS u
LEFT JOIN posts AS p
    ON u.id = p.author_id
GROUP BY u.id, u.username
ORDER BY post_count DESC, u.id ASC;
```

这段 SQL 在做什么：

它统计每个用户写了多少篇文章，并显示用户 ID 和用户名。

关键逻辑是什么：

`LEFT JOIN posts AS p ON u.id = p.author_id` 把用户和文章关联起来。

`GROUP BY u.id, u.username` 按用户分组。

`COUNT(p.id)` 统计每个用户关联到的文章数量。

为什么这样写：

这里使用 `LEFT JOIN`，是为了让没有写过文章的用户也出现在统计结果里。如果使用 `INNER JOIN`，没有文章的用户会被排除。

运行结果或预期现象：

你可能会看到：

```text
 author_id | username | post_count
-----------+----------+------------
         1 | alice    |          2
         2 | bob      |          1
         4 | david    |          1
         3 | carol    |          0
         5 | emily    |          0
         6 | frank    |          0
```

初学者容易犯什么错：

这里用的是 `COUNT(p.id)`，不是 `COUNT(*)`。在 `LEFT JOIN` 中，没有文章的用户仍然会产生一行结果，但右表 `p.id` 是 `NULL`。`COUNT(p.id)` 不统计 `NULL`，所以没有文章的用户数量是 0。

如果写成：

```sql
SELECT
    u.id AS author_id,
    u.username,
    COUNT(*) AS row_count
FROM app_users AS u
LEFT JOIN posts AS p
    ON u.id = p.author_id
GROUP BY u.id, u.username;
```

这段 SQL 在做什么：

它也按用户分组，但统计的是关联后的结果行数。

关键逻辑是什么：

`COUNT(*)` 会统计每个分组中的行，即使右表没有匹配文章，`LEFT JOIN` 仍然保留用户那一行。

为什么这可能不是我们想要的：

没有文章的用户也会被统计为 1，而不是 0。

运行结果或预期现象：

没有文章的用户可能显示 `row_count = 1`，这会误导你以为他写了一篇文章。

初学者容易犯什么错：

在 `LEFT JOIN` 统计右表数量时，通常应该 `COUNT(右表主键)`，而不是 `COUNT(*)`。

---

### 按发布状态统计文章数量

除了按作者统计，也可以按文章状态统计。

```sql
SELECT
    published,
    COUNT(*) AS post_count
FROM posts
GROUP BY published
ORDER BY published DESC;
```

这段 SQL 在做什么：

它按文章是否发布分组，统计已发布和未发布文章分别有多少篇。

关键逻辑是什么：

`GROUP BY published` 把文章分成 `TRUE` 和 `FALSE` 两组。

`COUNT(*)` 统计每组文章数量。

为什么这样写：

内容管理系统经常需要知道已发布文章、草稿文章、归档文章分别有多少。

运行结果或预期现象：

你可能会看到：

```text
 published | post_count
-----------+------------
 t         |          3
 f         |          1
```

初学者容易犯什么错：

如果状态不只是布尔值，而是 `draft`、`published`、`archived` 这类多个状态，建议使用明确的状态字段，而不是多个布尔字段混在一起。

也可以只统计每个作者的已发布文章数量：

```sql
SELECT
    u.id AS author_id,
    u.username,
    COUNT(p.id) AS published_post_count
FROM app_users AS u
LEFT JOIN posts AS p
    ON u.id = p.author_id
   AND p.published = TRUE
GROUP BY u.id, u.username
ORDER BY published_post_count DESC, u.id ASC;
```

这段 SQL 在做什么：

它统计每个用户已经发布的文章数量。

关键逻辑是什么：

`LEFT JOIN` 保留所有用户。

`AND p.published = TRUE` 放在 `ON` 条件中，表示只关联已发布文章。

`COUNT(p.id)` 统计每个用户匹配到的已发布文章数量。

为什么这样写：

如果把 `p.published = TRUE` 写在 `WHERE` 中，没有已发布文章的用户可能会被过滤掉。上一章我们已经讲过这个区别。

运行结果或预期现象：

没有已发布文章的用户会显示数量 0，而不会从结果里消失。

初学者容易犯什么错：

在 `LEFT JOIN` 中统计右表数据时，右表过滤条件放在 `ON` 还是 `WHERE`，会影响是否保留左表没有匹配的数据。

---

### HAVING 与 WHERE 的区别

`WHERE` 和 `HAVING` 都能筛选数据，但它们筛选的阶段不同。

简单理解：

|语句|作用阶段|适合筛选什么|
|---|---|---|
|`WHERE`|分组之前|原始行|
|`HAVING`|分组之后|聚合结果|

例如，我们想统计每个作者写了多少篇文章，并且只看文章数大于等于 2 的作者。

这时不能用 `WHERE COUNT(...) >= 2`，因为 `WHERE` 阶段还没有完成分组统计。

正确写法是：

```sql
SELECT
    u.id AS author_id,
    u.username,
    COUNT(p.id) AS post_count
FROM app_users AS u
LEFT JOIN posts AS p
    ON u.id = p.author_id
GROUP BY u.id, u.username
HAVING COUNT(p.id) >= 2
ORDER BY post_count DESC;
```

这段 SQL 在做什么：

它统计每个用户写了多少篇文章，并只返回文章数量大于等于 2 的用户。

关键逻辑是什么：

`GROUP BY u.id, u.username` 先按用户分组。

`COUNT(p.id)` 统计每个用户的文章数量。

`HAVING COUNT(p.id) >= 2` 在分组统计完成后筛选统计结果。

为什么这样写：

文章数量是聚合后的结果，不能在 `WHERE` 中筛选，必须用 `HAVING`。

运行结果或预期现象：

如果 Alice 写了 2 篇文章，其他人写得更少，结果可能是：

```text
 author_id | username | post_count
-----------+----------+------------
         1 | alice    |          2
```

初学者容易犯什么错：

把 `HAVING` 当成高级版 `WHERE`。它们不是谁替代谁，而是作用阶段不同。普通字段条件优先用 `WHERE`，聚合结果条件用 `HAVING`。

错误示例：

```sql
SELECT
    author_id,
    COUNT(*) AS post_count
FROM posts
WHERE COUNT(*) >= 2
GROUP BY author_id;
```

这段 SQL 在做什么：

它试图在 `WHERE` 中使用 `COUNT(*)` 筛选文章数量。

关键逻辑是什么：

`WHERE` 发生在分组之前，此时还没有 `COUNT(*)` 这个聚合结果。

为什么这是错误写法：

聚合函数不能这样直接放在 `WHERE` 条件中。

运行结果或预期现象：

PostgreSQL 会报错，提示聚合函数不能用于 `WHERE`。

初学者容易犯什么错：

看到“筛选条件”就都写进 `WHERE`。判断标准是：如果筛选的是原始行，用 `WHERE`；如果筛选的是分组后的统计值，用 `HAVING`。

也可以同时使用 `WHERE` 和 `HAVING`：

```sql
SELECT
    author_id,
    COUNT(*) AS published_post_count
FROM posts
WHERE published = TRUE
GROUP BY author_id
HAVING COUNT(*) >= 2
ORDER BY published_post_count DESC;
```

这段 SQL 在做什么：

它先筛选已发布文章，再按作者分组统计，并只返回已发布文章数量大于等于 2 的作者。

关键逻辑是什么：

`WHERE published = TRUE` 在分组前过滤原始文章，只保留已发布文章。

`GROUP BY author_id` 按作者分组。

`HAVING COUNT(*) >= 2` 在分组后筛选统计结果。

为什么这样写：

这是一个典型组合：先筛明细，再做统计，再筛统计结果。

运行结果或预期现象：

如果某个作者至少发布了 2 篇文章，就会出现在结果中。

初学者容易犯什么错：

不要把 `published = TRUE` 写进 `HAVING`，因为它是原始行字段条件，应该优先在 `WHERE` 中处理。这样更清晰，也通常更高效。

---

### 按标签统计文章数量

上一章我们设计了文章和标签的多对多关系：

```text
posts N ---- N tags
```

中间表是：

```text
post_tags
```

现在我们想统计每个标签下有多少篇文章。

```sql
SELECT
    t.id AS tag_id,
    t.name AS tag_name,
    COUNT(pt.post_id) AS post_count
FROM tags AS t
LEFT JOIN post_tags AS pt
    ON t.id = pt.tag_id
GROUP BY t.id, t.name
ORDER BY post_count DESC, t.id ASC;
```

这段 SQL 在做什么：

它统计每个标签被多少篇文章使用。

关键逻辑是什么：

`tags AS t` 是标签表。

`LEFT JOIN post_tags AS pt ON t.id = pt.tag_id` 把标签和文章标签关系表关联起来。

`COUNT(pt.post_id)` 统计每个标签关联到多少篇文章。

为什么这样写：

标签和文章是多对多关系，标签本身不知道被哪些文章使用，关系保存在 `post_tags` 表中。所以统计标签文章数时，需要经过中间表。

运行结果或预期现象：

你可能会看到：

```text
 tag_id |  tag_name  | post_count
--------+------------+------------
      3 | 数据库     |          2
      1 | PostgreSQL |          1
      2 | SQL        |          1
      4 | 入门       |          1
      5 | 查询       |          1
```

初学者容易犯什么错：

不要从 `posts` 直接关联 `tags`，因为它们之间没有直接外键。多对多关系通常要经过中间表。

如果只想看使用次数大于等于 2 的标签：

```sql
SELECT
    t.id AS tag_id,
    t.name AS tag_name,
    COUNT(pt.post_id) AS post_count
FROM tags AS t
LEFT JOIN post_tags AS pt
    ON t.id = pt.tag_id
GROUP BY t.id, t.name
HAVING COUNT(pt.post_id) >= 2
ORDER BY post_count DESC;
```

这段 SQL 在做什么：

它统计每个标签的文章数量，并只返回被至少 2 篇文章使用的标签。

关键逻辑是什么：

`GROUP BY t.id, t.name` 按标签分组。

`COUNT(pt.post_id)` 统计每个标签关联的文章数量。

`HAVING COUNT(pt.post_id) >= 2` 筛选统计结果。

为什么这样写：

“被多少篇文章使用”是聚合后的结果，所以要用 `HAVING`。

运行结果或预期现象：

如果 `数据库` 标签被 2 篇文章使用，结果会包含它。

初学者容易犯什么错：

如果使用 `INNER JOIN`，没有被任何文章使用的标签会消失；如果希望统计结果中包含 0 次使用的标签，应使用 `LEFT JOIN`。

---

### GROUP BY 中为什么要写多个字段

很多初学者写分组查询时会遇到这样的错误：

```sql
SELECT
    u.id,
    u.username,
    COUNT(p.id) AS post_count
FROM app_users AS u
LEFT JOIN posts AS p
    ON u.id = p.author_id
GROUP BY u.id;
```

这段 SQL 在做什么：

它试图按用户 ID 分组，并同时返回用户名和文章数量。

关键逻辑是什么：

查询结果中出现了 `u.username`，但它没有被聚合，也没有出现在 `GROUP BY` 中。

为什么这可能出错：

在 SQL 中，分组查询要求：`SELECT` 中非聚合字段通常需要出现在 `GROUP BY` 中。

运行结果或预期现象：

在很多情况下，PostgreSQL 会要求你把 `u.username` 加入 `GROUP BY`，否则会报错。

初学者容易犯什么错：

以为只按 `id` 分组就够了，但又在结果中查询其他普通字段。分组查询中，普通字段和聚合字段要区分清楚。

更清晰的写法：

```sql
SELECT
    u.id,
    u.username,
    COUNT(p.id) AS post_count
FROM app_users AS u
LEFT JOIN posts AS p
    ON u.id = p.author_id
GROUP BY u.id, u.username
ORDER BY u.id ASC;
```

这段 SQL 在做什么：

它按用户 ID 和用户名分组，统计每个用户的文章数量。

关键逻辑是什么：

`u.id` 和 `u.username` 都是普通字段，所以都写进 `GROUP BY`。

`COUNT(p.id)` 是聚合结果，不需要写进 `GROUP BY`。

为什么这样写：

这样可以让数据库明确知道每一组对应哪个用户和用户名，查询语义更清晰。

运行结果或预期现象：

每个用户返回一行，并显示对应文章数量。

初学者容易犯什么错：

不要把所有字段都机械塞进 `GROUP BY`。应该先想清楚：你的分组维度是什么？你要统计什么？普通展示字段是否和分组维度一致？

---

### 常见统计查询示例

下面把本章知识组合起来，看几个更接近真实业务的例子。

**场景一：统计每个启用用户发布了多少篇文章**

```sql
SELECT
    u.id AS user_id,
    u.username,
    COUNT(p.id) AS published_post_count
FROM app_users AS u
LEFT JOIN posts AS p
    ON u.id = p.author_id
   AND p.published = TRUE
WHERE u.is_active = TRUE
GROUP BY u.id, u.username
ORDER BY published_post_count DESC, u.id ASC;
```

这段 SQL 在做什么：

它统计每个启用用户发布了多少篇文章。

关键逻辑是什么：

`WHERE u.is_active = TRUE` 先过滤启用用户。

`LEFT JOIN posts AS p ... AND p.published = TRUE` 只关联已发布文章。

`GROUP BY u.id, u.username` 按用户分组。

`COUNT(p.id)` 统计每个用户的已发布文章数量。

为什么这样写：

启用用户是用户表的原始行条件，所以放在 `WHERE`。

已发布文章是右表关联条件，放在 `ON` 中可以保留没有发布文章的启用用户。

运行结果或预期现象：

启用用户都会出现在结果中，没有发布文章的启用用户数量为 0。

初学者容易犯什么错：

如果把 `p.published = TRUE` 放到 `WHERE` 中，没有发布文章的用户会被过滤掉，不再显示 0。

**场景二：找出写过文章的作者**

```sql
SELECT
    u.id AS user_id,
    u.username,
    COUNT(p.id) AS post_count
FROM app_users AS u
INNER JOIN posts AS p
    ON u.id = p.author_id
GROUP BY u.id, u.username
ORDER BY post_count DESC;
```

这段 SQL 在做什么：

它查询写过文章的用户，并统计每个用户的文章数量。

关键逻辑是什么：

这里使用 `INNER JOIN`，所以只有存在文章的用户会出现。

`COUNT(p.id)` 统计每个作者的文章数量。

为什么这样写：

如果业务目标是“只看有文章贡献的作者”，`INNER JOIN` 很合适。

运行结果或预期现象：

没有写过文章的用户不会出现在结果中。

初学者容易犯什么错：

不要在所有统计场景都默认使用 `INNER JOIN`。如果你需要显示 0，就应该考虑 `LEFT JOIN`。

**场景三：统计每篇文章有多少个标签**

```sql
SELECT
    p.id AS post_id,
    p.title,
    COUNT(pt.tag_id) AS tag_count
FROM posts AS p
LEFT JOIN post_tags AS pt
    ON p.id = pt.post_id
GROUP BY p.id, p.title
ORDER BY tag_count DESC, p.id ASC;
```

这段 SQL 在做什么：

它统计每篇文章绑定了多少个标签。

关键逻辑是什么：

`LEFT JOIN post_tags AS pt` 保留所有文章。

`COUNT(pt.tag_id)` 统计每篇文章关联到的标签数量。

为什么这样写：

如果某篇文章没有标签，也应该出现在结果里，并显示标签数量为 0。

运行结果或预期现象：

你可能会看到：

```text
 post_id |       title        | tag_count
---------+--------------------+-----------
       1 | PostgreSQL 入门笔记 |         3
       2 | SQL 查询基础        |         3
       3 | 数据库表设计经验    |         0
```

初学者容易犯什么错：

如果使用 `COUNT(*)`，没有标签的文章也可能被统计为 1。统计右表关联数量时，通常使用 `COUNT(pt.tag_id)`。

**场景四：找出标签数量超过 2 个的文章**

```sql
SELECT
    p.id AS post_id,
    p.title,
    COUNT(pt.tag_id) AS tag_count
FROM posts AS p
LEFT JOIN post_tags AS pt
    ON p.id = pt.post_id
GROUP BY p.id, p.title
HAVING COUNT(pt.tag_id) > 2
ORDER BY tag_count DESC;
```

这段 SQL 在做什么：

它查询绑定标签数量超过 2 个的文章。

关键逻辑是什么：

`GROUP BY p.id, p.title` 按文章分组。

`COUNT(pt.tag_id)` 统计每篇文章的标签数量。

`HAVING COUNT(pt.tag_id) > 2` 筛选标签数量超过 2 的文章。

为什么这样写：

标签数量是聚合后的结果，所以必须用 `HAVING` 筛选。

运行结果或预期现象：

如果文章 1 和文章 2 都有 3 个标签，它们会出现在结果中。

初学者容易犯什么错：

不要写成 `WHERE COUNT(pt.tag_id) > 2`。聚合结果不能在 `WHERE` 中这样使用。

---

### 本章小结

这一章我们从“查询明细数据”进入了“统计汇总数据”。

你需要重点掌握：

- 聚合函数可以把多行数据汇总成一个结果。
    
- `COUNT(*)` 统计行数。
    
- `COUNT(字段)` 只统计该字段不为 `NULL` 的行。
    
- `SUM` 用于求和。
    
- `AVG` 用于求平均值。
    
- `MAX` 和 `MIN` 可以用于数字，也可以用于时间。
    
- `GROUP BY` 用来按某个维度分组统计。
    
- `WHERE` 在分组前过滤原始行。
    
- `HAVING` 在分组后过滤聚合结果。
    
- `LEFT JOIN` 配合 `COUNT(右表主键)` 可以统计 0。
    
- 多对多统计通常需要经过中间表。
    
- 分组查询中，普通字段通常要出现在 `GROUP BY` 中。
    

到这里，我们已经能够回答很多基础数据分析问题，例如：

- 每个用户写了多少篇文章。
    
- 每个标签下有多少篇文章。
    
- 哪些作者文章数较多。
    
- 哪些文章标签数较多。
    
- 启用和禁用用户分别有多少。
    

下一章会从查询和统计转向另一个核心主题：事务。

前面的章节里，我们执行的很多 SQL 都是单条语句。但真实业务中，经常需要一组操作共同完成，比如转账、下单、扣库存、创建订单明细。下一章会讲清楚：为什么这些操作不能只靠一条条 SQL 随便执行，而需要事务保证“要么都成功，要么都失败”。
## 第 8 章 事务基础：让一组操作要么都成功，要么都失败

前面几章我们已经学会了很多单条 SQL 操作：

- 用 `INSERT` 插入数据
    
- 用 `UPDATE` 修改数据
    
- 用 `DELETE` 删除数据
    
- 用 `SELECT` 查询数据
    
- 用 `GROUP BY` 做统计
    

这些操作如果单独执行，理解起来并不难。

但真实业务中，很多功能并不是一条 SQL 就能完成的，而是一组 SQL 必须配合完成。

比如：

- 用户 A 给用户 B 转账
    
- 用户下单后创建订单、创建订单明细、扣减库存
    
- 用户删除账号时，同时清理个人资料、登录记录、草稿数据
    
- 发布文章时，同时更新文章状态、写入发布时间、记录操作日志
    

这些场景有一个共同点：

**一组操作必须作为一个整体成功或失败。**

这就是事务要解决的问题。

---

### 什么是事务

事务可以理解为数据库中的一个“操作包”。

这个操作包里面可以包含多条 SQL。数据库要保证这些 SQL 要么全部执行成功，要么只要中间出错，就把已经执行的部分撤回。

最经典的例子是转账。

假设 Alice 给 Bob 转账 100 元，至少需要两步：

1. Alice 的余额减少 100。
    
2. Bob 的余额增加 100。
    

如果第一步成功了，第二步失败了，就会出现严重问题：Alice 钱少了，但 Bob 没收到钱。

如果第二步成功了，第一步失败了，也会出问题：Bob 钱多了，但 Alice 没扣钱。

所以这两步必须被当成一个整体：

```text
Alice 扣款成功 + Bob 收款成功 = 整个转账成功

只要其中任意一步失败 = 整个转账失败，并撤回已经执行的操作
```

事务就是用来保证这种整体性的机制。

在 PostgreSQL 中，事务通常用三类语句控制：

|语句|作用|
|---|---|
|`BEGIN`|开始一个事务|
|`COMMIT`|提交事务，让修改真正生效|
|`ROLLBACK`|回滚事务，撤销本次事务中的修改|

可以先把它理解成这样：

```text
BEGIN：我要开始一组操作了

COMMIT：这组操作都没问题，正式保存

ROLLBACK：这组操作有问题，撤销回到开始之前
```

---

### 准备转账示例表

为了学习事务，我们先创建一张简单的账户表。

```sql
CREATE TABLE accounts (
    id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    owner_name TEXT NOT NULL,
    balance NUMERIC(12, 2) NOT NULL CHECK (balance >= 0),
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

这段 SQL 在做什么：

它创建了一张 `accounts` 表，用来保存账户信息。

关键逻辑是什么：

`id` 是账户主键。

`owner_name` 是账户所有者名称。

`balance NUMERIC(12, 2)` 表示账户余额，最多 12 位数字，其中 2 位小数。

`CHECK (balance >= 0)` 表示余额不能小于 0。

`created_at` 记录账户创建时间。

为什么这样写：

金额应该使用 `NUMERIC` 这类精确数值类型，而不是 `TEXT` 或浮点类型。

余额不能为负数，所以用 `CHECK` 约束保护数据规则。

运行结果或预期现象：

执行成功后会看到：

```text
CREATE TABLE
```

初学者容易犯什么错：

- 金额用 `TEXT` 保存，后续无法可靠计算。
    
- 金额用浮点类型保存，可能出现精度问题。
    
- 忘记余额不能为负数，导致错误数据进入表中。
    
- 以为应用层判断余额就够了，数据库层不需要约束。
    

插入两个账户：

```sql
INSERT INTO accounts (owner_name, balance)
VALUES
    ('Alice', 1000.00),
    ('Bob', 500.00);
```

这段 SQL 在做什么：

它向 `accounts` 表插入两个账户，Alice 初始余额 1000 元，Bob 初始余额 500 元。

关键逻辑是什么：

每一组括号代表一行账户数据。

`balance` 使用数字值，不需要加单引号。

为什么这样写：

我们需要准备两条账户数据，用来模拟转账场景。

运行结果或预期现象：

执行成功后会看到：

```text
INSERT 0 2
```

初学者容易犯什么错：

如果你重复执行这条 SQL，会再次插入 Alice 和 Bob，因为这里没有给 `owner_name` 加唯一约束。学习阶段可以接受；真实账户系统中，账户唯一性通常需要更严格设计。

查看账户余额：

```sql
SELECT id, owner_name, balance
FROM accounts
ORDER BY id ASC;
```

这段 SQL 在做什么：

它查询当前所有账户的 ID、账户名和余额。

关键逻辑是什么：

`ORDER BY id ASC` 按账户 ID 从小到大排序，让结果更稳定。

为什么这样写：

转账前先确认账户余额，是一个好习惯。后续执行事务后，也可以用同样的查询对比变化。

运行结果或预期现象：

你可能会看到：

```text
 id | owner_name | balance
----+------------+---------
  1 | Alice      | 1000.00
  2 | Bob        |  500.00
```

初学者容易犯什么错：

不要假设 Alice 的 ID 一定是 1。这里的示例结果只是为了讲解方便。如果你之前插入过其他数据，ID 可能不同。实际操作时应该先查询真实 ID。

---

### 没有事务时会出现什么问题

先看一个没有显式事务保护的转账过程。

假设 Alice 的账户 ID 是 1，Bob 的账户 ID 是 2。

第一步，从 Alice 扣除 100 元：

```sql
UPDATE accounts
SET balance = balance - 100.00
WHERE id = 1;
```

这段 SQL 在做什么：

它把 ID 为 1 的账户余额减少 100 元。

关键逻辑是什么：

`balance = balance - 100.00` 表示在原有余额基础上扣除 100。

`WHERE id = 1` 表示只更新 Alice 的账户。

为什么这样写：

转账时付款方余额要减少。

运行结果或预期现象：

如果更新成功，会看到：

```text
UPDATE 1
```

初学者容易犯什么错：

- 忘记 `WHERE`，导致所有账户都扣钱。
    
- ID 写错，扣错账户。
    
- 不先检查余额是否足够。
    
- 没有事务保护时，后续步骤失败会留下半完成状态。
    

第二步，给 Bob 增加 100 元：

```sql
UPDATE accounts
SET balance = balance + 100.00
WHERE id = 2;
```

这段 SQL 在做什么：

它把 ID 为 2 的账户余额增加 100 元。

关键逻辑是什么：

`balance = balance + 100.00` 表示在原有余额基础上增加 100。

`WHERE id = 2` 表示只更新 Bob 的账户。

为什么这样写：

转账时收款方余额要增加。

运行结果或预期现象：

如果更新成功，会看到：

```text
UPDATE 1
```

初学者容易犯什么错：

如果第一条 SQL 成功，第二条 SQL 因为网络、约束、写错 ID 或程序异常失败，就会造成数据不一致。单独执行多条 SQL 时，数据库不会自动知道它们属于同一个业务动作。

例如，如果第一步成功后，第二步写错了账户 ID：

```sql
UPDATE accounts
SET balance = balance + 100.00
WHERE id = 9999;
```

这段 SQL 在做什么：

它试图给 ID 为 9999 的账户增加 100 元。

关键逻辑是什么：

如果表中没有 ID 为 9999 的账户，`UPDATE` 不会更新任何行。

为什么这是危险情况：

付款方已经扣款，但收款方没有收到钱。业务动作只完成了一半。

运行结果或预期现象：

你可能会看到：

```text
UPDATE 0
```

这表示没有任何账户被更新。

初学者容易犯什么错：

很多人看到没有报错就以为成功了。`UPDATE 0` 虽然不是 SQL 语法错误，但对业务来说通常是异常信号。你需要检查影响行数是否符合预期。

---

### BEGIN、COMMIT、ROLLBACK 的基本用法

事务可以把多条 SQL 包起来。

完整结构通常是：

```sql
BEGIN;

-- 多条 SQL 操作

COMMIT;
```

如果中间发现问题，可以执行：

```sql
ROLLBACK;
```

先看一个成功转账事务。

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100.00
WHERE id = 1;

UPDATE accounts
SET balance = balance + 100.00
WHERE id = 2;

COMMIT;
```

这段 SQL 在做什么：

它在一个事务中完成 Alice 给 Bob 转账 100 元。

关键逻辑是什么：

`BEGIN` 开始事务。

第一条 `UPDATE` 扣除 Alice 的余额。

第二条 `UPDATE` 增加 Bob 的余额。

`COMMIT` 提交事务，让两次修改正式生效。

为什么这样写：

这两次余额变更属于同一个业务动作，必须一起成功。用事务包起来，可以让数据库把它们当成一个整体。

运行结果或预期现象：

你可能会看到：

```text
BEGIN
UPDATE 1
UPDATE 1
COMMIT
```

之后查询余额：

```sql
SELECT id, owner_name, balance
FROM accounts
ORDER BY id ASC;
```

可能看到：

```text
 id | owner_name | balance
----+------------+---------
  1 | Alice      |  900.00
  2 | Bob        |  600.00
```

初学者容易犯什么错：

- 忘记 `COMMIT`，导致事务一直处于未提交状态。
    
- 在事务中执行多条 SQL 后，以为已经永久保存，其实还需要提交。
    
- 没有检查每条 `UPDATE` 的影响行数。
    
- 在图形化工具中不清楚是否开启了自动提交模式。
    

再看回滚。

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 200.00
WHERE id = 1;

UPDATE accounts
SET balance = balance + 200.00
WHERE id = 9999;

ROLLBACK;
```

这段 SQL 在做什么：

它模拟一次失败转账：先从 Alice 扣 200 元，然后试图给不存在的账户 ID 9999 增加 200 元，最后回滚整个事务。

关键逻辑是什么：

第一条 `UPDATE` 可能更新成功。

第二条 `UPDATE` 可能返回 `UPDATE 0`，说明没有找到收款账户。

此时不应该提交，而应该执行 `ROLLBACK` 撤销事务中的所有修改。

为什么这样写：

业务上发现收款账户不存在，就应该取消整个转账。不能让 Alice 被扣钱。

运行结果或预期现象：

你可能会看到：

```text
BEGIN
UPDATE 1
UPDATE 0
ROLLBACK
```

再查询余额：

```sql
SELECT id, owner_name, balance
FROM accounts
ORDER BY id ASC;
```

你会发现 Alice 的余额不会因为刚才那次失败转账而减少。

初学者容易犯什么错：

`ROLLBACK` 只能撤销当前事务中尚未提交的修改。如果你已经执行了 `COMMIT`，再执行 `ROLLBACK` 就不能撤回刚才已经提交的修改。

---

### 用事务保护一组相关操作

转账是理解事务最经典的例子。我们再看一个更贴近前文内容的场景：发布文章。

前面我们有 `posts` 表，其中有一个字段：

```text
published
```

它表示文章是否已发布。

真实项目中，发布文章可能不只是把 `published` 从 `FALSE` 改成 `TRUE`。还可能需要：

- 更新文章状态
    
- 记录发布时间
    
- 写入一条操作日志
    
- 更新作者统计信息
    

为了保持示例简单，我们创建一张文章操作日志表。

```sql
CREATE TABLE post_audit_logs (
    id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    post_id BIGINT NOT NULL REFERENCES posts(id) ON DELETE CASCADE,
    action TEXT NOT NULL CHECK (action IN ('publish', 'unpublish', 'update')),
    message TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

这段 SQL 在做什么：

它创建一张 `post_audit_logs` 表，用来记录文章相关操作日志。

关键逻辑是什么：

`post_id` 引用 `posts(id)`，表示日志属于哪篇文章。

`action` 表示操作类型，只允许 `publish`、`unpublish`、`update`。

`message` 保存操作说明。

`created_at` 记录日志创建时间。

为什么这样写：

很多系统需要审计日志，记录谁在什么时候做了什么。这里为了聚焦事务，先不加入操作者字段，只记录文章和操作类型。

运行结果或预期现象：

执行成功后会看到：

```text
CREATE TABLE
```

初学者容易犯什么错：

- 日志表没有外键，导致日志可能指向不存在的文章。
    
- 操作类型不加约束，导致出现 `publish`、`published`、`pub` 等多种写法。
    
- 误以为日志只是可选信息。很多业务中，日志是排查问题和审计的重要依据。
    

假设我们要发布 ID 为 4 的草稿文章。

可以先查询文章状态：

```sql
SELECT id, title, published
FROM posts
WHERE id = 4;
```

这段 SQL 在做什么：

它查询 ID 为 4 的文章标题和发布状态。

关键逻辑是什么：

发布文章前，先确认这篇文章存在，并且当前是否还处于未发布状态。

为什么这样写：

操作前先查询目标数据，可以避免改错文章，也可以确认业务前置条件。

运行结果或预期现象：

如果文章存在，可能看到：

```text
 id |       title        | published
----+--------------------+-----------
  4 | 草稿：事务机制学习 | f
```

初学者容易犯什么错：

不要假设 ID 一定存在。真实业务中，用户可能传错 ID，或者文章已经被删除。

现在用事务完成“发布文章 + 写入日志”：

```sql
BEGIN;

UPDATE posts
SET published = TRUE
WHERE id = 4
  AND published = FALSE;

INSERT INTO post_audit_logs (post_id, action, message)
VALUES (4, 'publish', '文章已发布');

COMMIT;
```

这段 SQL 在做什么：

它在一个事务中完成两件事：把文章设置为已发布，并写入一条发布日志。

关键逻辑是什么：

`BEGIN` 开始事务。

`UPDATE posts ...` 修改文章发布状态。

`INSERT INTO post_audit_logs ...` 插入操作日志。

`COMMIT` 提交事务。

为什么这样写：

发布状态和操作日志属于同一个业务动作。不能文章发布了但日志没写，也不应该日志写了但文章没发布。事务可以保证它们一起完成。

运行结果或预期现象：

如果文章存在且原本未发布，可能看到：

```text
BEGIN
UPDATE 1
INSERT 0 1
COMMIT
```

然后可以查询文章和日志：

```sql
SELECT id, title, published
FROM posts
WHERE id = 4;

SELECT id, post_id, action, message, created_at
FROM post_audit_logs
WHERE post_id = 4
ORDER BY id DESC;
```

预期会看到文章已经发布，并且有一条 `publish` 日志。

初学者容易犯什么错：

第一条 `UPDATE` 可能返回 `UPDATE 0`，例如文章不存在，或者文章已经是发布状态。但后面的 `INSERT` 仍然可能执行。如果业务要求必须更新成功后才能写日志，那么应用程序需要检查影响行数，发现 `UPDATE 0` 时执行 `ROLLBACK`。

---

### 事务中的错误与回滚

在 PostgreSQL 中，如果事务中某条 SQL 出错，当前事务通常会进入失败状态。此时继续执行普通 SQL，可能会看到类似“当前事务已中止”的错误，需要先 `ROLLBACK`。

看一个例子。

```sql
BEGIN;

INSERT INTO post_audit_logs (post_id, action, message)
VALUES (4, 'delete', '尝试写入一个不允许的操作类型');

COMMIT;
```

这段 SQL 在做什么：

它尝试在事务中插入一条文章日志，操作类型是 `delete`。

关键逻辑是什么：

`post_audit_logs.action` 字段有检查约束：

```sql
CHECK (action IN ('publish', 'unpublish', 'update'))
```

而 `delete` 不在允许范围内。

为什么这是错误写法：

数据违反了表结构定义的业务规则，数据库会拒绝插入。

运行结果或预期现象：

执行 `INSERT` 时会报错，提示违反检查约束。

事务进入错误状态后，`COMMIT` 通常不会按正常方式提交这条错误操作。你应该执行：

```sql
ROLLBACK;
```

初学者容易犯什么错：

- 看到事务中某条 SQL 报错后，继续执行后续 SQL。
    
- 不知道当前事务已经失败，需要先 `ROLLBACK`。
    
- 为了让数据插入成功，随便删除约束，而不是修正错误数据。
    
- 忘记错误发生时事务可能还没结束，导致连接一直处于异常状态。
    

更安全的写法是：

```sql
BEGIN;

INSERT INTO post_audit_logs (post_id, action, message)
VALUES (4, 'update', '修正文章内容');

COMMIT;
```

这段 SQL 在做什么：

它插入一条合法的文章操作日志，操作类型是 `update`。

关键逻辑是什么：

`update` 属于 `action` 允许的值。

为什么这样写：

事务不仅要保护一组操作的一致性，也要配合表结构约束，保证写入的数据本身合法。

运行结果或预期现象：

执行成功后会看到：

```text
BEGIN
INSERT 0 1
COMMIT
```

初学者容易犯什么错：

事务不是用来绕过约束的。事务保证操作整体性，约束保证数据合法性，它们配合起来才能让数据更可靠。

---

### ACID 的入门解释

讲事务时，经常会看到一个词：ACID。

ACID 是事务的四个重要特性：

|字母|英文|中文含义|
|---|---|---|
|A|Atomicity|原子性|
|C|Consistency|一致性|
|I|Isolation|隔离性|
|D|Durability|持久性|

初学阶段不需要把它背成定义，先用场景理解。

**原子性：要么都成功，要么都失败**

转账时，扣款和加款必须作为一个整体。

```text
Alice 扣款成功，但 Bob 加款失败
```

这种半完成状态不应该存在。

事务通过 `ROLLBACK` 让已经执行但未提交的操作撤回。

**一致性：事务前后，数据要符合规则**

数据库中定义了很多规则：

- 余额不能小于 0
    
- 邮箱不能重复
    
- 文章作者必须是真实用户
    
- 日志操作类型只能是允许值
    

事务执行前，数据应该符合这些规则。

事务执行后，数据也应该符合这些规则。

如果某条操作违反规则，数据库会拒绝它。

**隔离性：多个事务同时执行时，彼此不能随便干扰**

如果两个人同时给同一个账户转账，或者两个用户同时抢购最后一件商品，就会出现并发问题。

隔离性就是用来处理这类“多人同时操作”的复杂场景。

这一章先不深入展开。下一章会专门讲并发、锁和隔离级别。

**持久性：提交后，数据应该可靠保存**

当事务执行 `COMMIT` 后，数据库应该保证修改被可靠保存。

也就是说，提交成功的数据不应该因为程序断开连接就消失。

对初学者来说，可以先记住：

```text
BEGIN 到 COMMIT 之间，是一个事务的工作区。

COMMIT 表示确认保存。

ROLLBACK 表示放弃修改。
```

---

### 初学者容易误解的事务问题

**误解一：每条 SQL 都必须手动写 BEGIN 和 COMMIT**

并不是。

很多数据库客户端和开发框架默认开启“自动提交”。

也就是说，如果你单独执行一条：

```sql
UPDATE accounts
SET balance = balance - 100.00
WHERE id = 1;
```

这段 SQL 在做什么：

它修改某个账户余额。

关键逻辑是什么：

如果客户端处于自动提交模式，这条 SQL 成功后会立即被提交。

为什么这样写：

单条独立 SQL 通常不需要你每次手动写 `BEGIN` 和 `COMMIT`。

运行结果或预期现象：

执行成功后，修改会立即生效。

初学者容易犯什么错：

以为没有写 `COMMIT`，数据就一定不会保存。实际上很多工具默认自动提交。你需要了解当前工具或框架的事务行为。

**误解二：事务可以撤销已经提交的数据**

不能。

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100.00
WHERE id = 1;

COMMIT;

ROLLBACK;
```

这段 SQL 在做什么：

它先开启事务，扣除余额，然后提交，最后又尝试回滚。

关键逻辑是什么：

一旦 `COMMIT` 成功，事务已经结束。

后面的 `ROLLBACK` 不能撤销已经提交的修改。

为什么这是错误理解：

`ROLLBACK` 只能撤销当前未提交事务中的操作，不能当作“万能后悔药”。

运行结果或预期现象：

扣款修改已经提交，后面的 `ROLLBACK` 不会把余额恢复回去。

初学者容易犯什么错：

在生产环境误执行更新后，才想用 `ROLLBACK` 撤回，但如果已经提交，就不能靠普通回滚恢复。此时通常需要备份、审计日志或反向修正 SQL。

**误解三：用了事务就不会出现任何并发问题**

事务很重要，但事务不等于自动解决所有并发问题。

比如两个事务同时读取同一个库存数量，然后都认为库存足够，再同时扣减，就可能出现复杂问题。

这一类问题涉及：

- 隔离级别
    
- 行锁
    
- 并发更新
    
- 死锁
    
- MVCC
    

这些内容会在下一章展开。

这一章只需要先掌握：

**事务保证一组操作的整体成功或失败，但并发场景下还需要理解隔离和锁。**

**误解四：事务越大越安全**

有些初学者会把很多不相关操作都放进一个大事务里。

例如：

```text
更新用户信息
写入文章
修改订单
统计报表
清理日志
发送通知
```

全都放在一个事务中。

这不一定好。

事务时间越长，可能占用资源越久，也可能更容易和其他操作发生冲突。

更合理的思路是：

**把真正属于同一个业务原子操作的 SQL 放在同一个事务中。**

例如：

- 下单：创建订单、创建订单明细、扣库存，可以放在一个事务中。
    
- 用户修改头像和清理过期日志，通常不应该放在同一个事务中。
    

---

### 实践建议：写事务前先想清楚业务边界

写事务前，不要先急着写 `BEGIN`。

可以先问几个问题：

|问题|目的|
|---|---|
|哪几条 SQL 必须一起成功？|确定事务范围|
|哪一步失败时必须撤销前面的操作？|确定回滚条件|
|每条 `UPDATE` 或 `DELETE` 预期影响几行？|避免误操作|
|是否需要先检查数据是否存在？|避免 `UPDATE 0` 被误认为成功|
|是否涉及并发修改同一批数据？|为下一步考虑锁和隔离|

例如转账事务中，至少要检查：

- 付款账户是否存在
    
- 收款账户是否存在
    
- 付款账户余额是否足够
    
- 扣款是否更新了 1 行
    
- 加款是否更新了 1 行
    

一个更严谨一点的扣款条件可以写成：

```sql
UPDATE accounts
SET balance = balance - 100.00
WHERE id = 1
  AND balance >= 100.00;
```

这段 SQL 在做什么：

它只在账户 ID 为 1 且余额至少 100 元时，才扣除 100 元。

关键逻辑是什么：

`balance >= 100.00` 是扣款前置条件。

如果余额不足，`UPDATE` 会影响 0 行。

为什么这样写：

这样可以避免把余额扣成负数，也能通过影响行数判断扣款是否成功。

运行结果或预期现象：

如果余额足够，会看到：

```text
UPDATE 1
```

如果余额不足，会看到：

```text
UPDATE 0
```

初学者容易犯什么错：

`UPDATE 0` 不一定是数据库错误，但可能是业务失败。应用程序应该识别这种情况，并执行 `ROLLBACK`，而不是继续提交后续操作。

结合事务，业务逻辑上应该是：

```text
BEGIN
扣款，要求 UPDATE 1
加款，要求 UPDATE 1
如果两步都符合预期，COMMIT
只要任一步不符合预期，ROLLBACK
```

在纯 SQL 手动练习时，你需要自己观察每一步的结果。在后端代码中，通常由程序检查影响行数，然后决定提交或回滚。

---

### 本章小结

这一章我们学习了 PostgreSQL 中非常核心的事务基础。

你需要重点掌握：

- 事务是一组 SQL 操作的整体。
    
- `BEGIN` 用来开始事务。
    
- `COMMIT` 用来提交事务。
    
- `ROLLBACK` 用来回滚事务。
    
- 转账、下单、扣库存、写日志等场景通常需要事务。
    
- `ROLLBACK` 只能撤销未提交事务中的修改。
    
- `COMMIT` 后数据已经提交，不能再靠普通回滚撤销。
    
- `UPDATE 0` 不一定是语法错误，但可能代表业务失败。
    
- 表约束和事务不是替代关系，而是相互配合。
    
- ACID 可以先理解为：整体性、规则正确、并发隔离、提交后可靠保存。
    

到这里，我们已经能理解为什么真实业务不能只是“一条条 SQL 随便执行”。

不过事务还有一个更复杂的问题：如果多个用户、多个程序、多个事务同时操作同一批数据，会发生什么？

下一章会继续深入并发、锁和隔离级别。我们会讨论为什么两个事务同时执行时可能互相影响，PostgreSQL 如何通过锁和 MVCC 保护数据，以及初学者应该如何理解常见的并发问题。
## 第 9 章 并发、锁与隔离级别：多人同时操作数据时会发生什么

上一章我们学习了事务，知道了如何用 `BEGIN`、`COMMIT`、`ROLLBACK` 把一组 SQL 作为整体执行。

但事务并不是只在“单人操作数据库”时存在。

真实系统里，数据库通常会同时接收很多请求：

- 多个用户同时登录
    
- 多个人同时下单
    
- 多个后台任务同时更新数据
    
- 多个接口同时查询文章、订单、库存
    
- 多个事务同时修改同一张表甚至同一行数据
    

这就引出了一个更复杂的问题：

**如果多个事务同时操作同一批数据，数据库如何保证结果仍然正确？**

这一章会从初学者视角解释三个关键词：

- 并发
    
- 锁
    
- 隔离级别
    

最后再初步理解 PostgreSQL 中非常重要的 MVCC。

---

### 什么是并发访问

并发访问，简单说就是：**多个操作在同一段时间内同时发生**。

在数据库里，并发通常表现为多个事务同时读写数据。

比如账户表 `accounts` 中有一条数据：

```text
id = 1
owner_name = Alice
balance = 1000.00
```

现在有两个请求几乎同时发生：

```text
事务 A：Alice 转账给 Bob，扣除 100 元

事务 B：Alice 支付订单，扣除 200 元
```

如果数据库不做任何控制，就可能出现问题。

我们先准备一个简单账户表。如果你已经在上一章创建过 `accounts` 表，可以继续使用；如果没有，可以执行下面 SQL。

```sql
CREATE TABLE accounts (
    id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    owner_name TEXT NOT NULL,
    balance NUMERIC(12, 2) NOT NULL CHECK (balance >= 0),
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

这段 SQL 在做什么：

它创建了一张 `accounts` 表，用来保存账户信息。

关键逻辑是什么：

`id` 是账户主键。

`owner_name` 是账户所有者。

`balance` 是账户余额，使用 `NUMERIC(12, 2)` 保存精确金额。

`CHECK (balance >= 0)` 保证余额不能小于 0。

为什么这样写：

账户余额是典型的并发敏感数据。多个事务同时修改余额时，如果处理不好，就可能造成余额错误。

运行结果或预期现象：

执行成功后会看到：

```text
CREATE TABLE
```

初学者容易犯什么错：

金额不要用 `TEXT` 保存，也不要随意使用浮点类型。账户余额这类数据需要精确计算，适合使用 `NUMERIC`。

插入一条账户数据：

```sql
INSERT INTO accounts (owner_name, balance)
VALUES ('Alice', 1000.00);
```

这段 SQL 在做什么：

它创建一个 Alice 账户，初始余额为 1000 元。

关键逻辑是什么：

`owner_name` 保存账户名，`balance` 保存账户余额。

为什么这样写：

后面我们会用这条数据演示多个事务同时操作同一行时会发生什么。

运行结果或预期现象：

执行成功后会看到：

```text
INSERT 0 1
```

初学者容易犯什么错：

如果你已经插入过 Alice，再次执行会新增一行新的 Alice，而不是覆盖旧数据。学习时可以先查询确认当前数据。

```sql
SELECT id, owner_name, balance
FROM accounts
ORDER BY id ASC;
```

这段 SQL 在做什么：

它查询当前账户列表。

关键逻辑是什么：

通过查询确认 Alice 的真实账户 ID，后续示例不要盲目假设 ID 一定是 1。

为什么这样写：

自增 ID 可能因为之前插入、删除过数据而不连续，真实操作前应该先确认。

运行结果或预期现象：

你可能看到：

```text
 id | owner_name | balance
----+------------+---------
  1 | Alice      | 1000.00
```

初学者容易犯什么错：

不要在没有查询的情况下随便写 `WHERE id = 1`。示例里为了方便会假设 Alice 的 ID 是 1，但实际练习时要以你查询到的结果为准。

---

### 常见并发问题：丢失更新、脏读、不可重复读、幻读

学习并发时，常见几个术语会让初学者感觉很抽象。我们先用场景理解。

**丢失更新**

丢失更新指的是：两个事务都基于同一个旧值计算并更新，后提交的结果覆盖了先提交的结果，导致其中一次修改“丢失”。

假设 Alice 余额是 1000。

两个事务几乎同时读取余额：

```text
事务 A 读取余额：1000，准备扣 100
事务 B 读取余额：1000，准备扣 200
```

如果它们都在应用程序里算好新余额：

```text
事务 A 计算新余额：900
事务 B 计算新余额：800
```

然后分别写回：

```text
事务 A 写入 balance = 900
事务 B 写入 balance = 800
```

最终余额是 800。

但真实结果应该是：

```text
1000 - 100 - 200 = 700
```

事务 A 的扣款效果被事务 B 覆盖了，这就是丢失更新。

错误风险较高的写法类似这样：

```sql
UPDATE accounts
SET balance = 900.00
WHERE id = 1;
```

这段 SQL 在做什么：

它直接把账户余额设置成 900。

关键逻辑是什么：

这个新余额可能是在应用程序中根据旧余额算出来的。

为什么这在并发下有风险：

如果多个事务都基于同一个旧余额计算，再把结果写回，就可能互相覆盖。

运行结果或预期现象：

单独执行时可能没有问题，但并发场景中可能导致余额不正确。

初学者容易犯什么错：

在程序里先查余额，再计算新余额，最后直接写回固定值。这种写法在并发扣款、库存扣减等场景中风险很高。

更好的写法是让数据库基于当前值更新：

```sql
UPDATE accounts
SET balance = balance - 100.00
WHERE id = 1
  AND balance >= 100.00;
```

这段 SQL 在做什么：

它在数据库中直接把当前余额减少 100，并且要求余额至少为 100。

关键逻辑是什么：

`balance = balance - 100.00` 是基于数据库当前值更新。

`balance >= 100.00` 是余额充足条件。

为什么这样写：

这样可以减少“先读到旧值，再写回旧值计算结果”的风险。数据库会在更新行时处理并发冲突。

运行结果或预期现象：

余额足够时返回：

```text
UPDATE 1
```

余额不足或账户不存在时返回：

```text
UPDATE 0
```

初学者容易犯什么错：

`UPDATE 0` 不是语法错误，但通常表示业务条件没有满足。后端程序应该检查影响行数，决定是否继续提交事务。

**脏读**

脏读指的是：一个事务读到了另一个事务尚未提交的数据。

例如：

```text
事务 A：把 Alice 余额从 1000 改成 900，但还没提交

事务 B：读到了 900

事务 A：后来回滚，余额恢复成 1000
```

这时事务 B 读到的 900 就是“脏数据”，因为它从来没有真正提交成功。

PostgreSQL 在常用隔离级别下不会发生脏读。也就是说，一个事务通常不能读到另一个事务未提交的数据。

**不可重复读**

不可重复读指的是：同一个事务中，两次读取同一行数据，结果不一样。

例如：

```text
事务 A：第一次读取 Alice 余额，看到 1000

事务 B：把 Alice 余额改成 800 并提交

事务 A：第二次读取 Alice 余额，看到 800
```

对事务 A 来说，同一个事务里读同一行，读到了不同结果，这叫不可重复读。

这是否允许，取决于事务隔离级别。

**幻读**

幻读指的是：同一个事务中，两次执行同一个范围查询，第二次多出或少了一些行。

例如：

```text
事务 A：查询余额大于 500 的账户，看到 3 个

事务 B：插入一个余额为 800 的新账户并提交

事务 A：再次查询余额大于 500 的账户，看到 4 个
```

这多出来的一行就像“幻影”一样，所以叫幻读。

初学阶段不需要把这些术语背得很死，可以先记住：

|问题|直观理解|
|---|---|
|丢失更新|两个修改互相覆盖，导致其中一个修改没了|
|脏读|读到了别人还没提交、后来可能回滚的数据|
|不可重复读|同一事务里两次读同一行，结果变了|
|幻读|同一事务里两次范围查询，行数变了|

---

### PostgreSQL 的事务隔离级别

隔离级别用来控制：**一个事务在多大程度上能看到其他事务的修改。**

PostgreSQL 常见隔离级别有：

|隔离级别|简单理解|
|---|---|
|`READ COMMITTED`|每条 SQL 只能看到执行前已经提交的数据|
|`REPEATABLE READ`|同一个事务中看到的数据快照基本保持一致|
|`SERIALIZABLE`|最严格，效果接近事务一个接一个执行|

PostgreSQL 中还有 `READ UNCOMMITTED` 这个 SQL 标准中的名字，但在 PostgreSQL 里它的行为和 `READ COMMITTED` 类似，不会让你读到未提交数据。

默认情况下，PostgreSQL 使用 `READ COMMITTED`。

可以查看当前隔离级别：

```sql
SHOW transaction_isolation;
```

这段 SQL 在做什么：

它查看当前会话的事务隔离级别。

关键逻辑是什么：

`transaction_isolation` 是 PostgreSQL 中表示当前事务隔离级别的设置项。

为什么这样写：

在分析并发问题时，先确认当前隔离级别很重要。不同隔离级别下，同样的 SQL 可能观察到不同现象。

运行结果或预期现象：

默认情况下，你可能看到：

```text
 transaction_isolation
-----------------------
 read committed
```

初学者容易犯什么错：

不要以为所有数据库默认隔离级别都一样。不同数据库系统的默认隔离级别和实现细节可能不同。

可以在事务开始时设置隔离级别：

```sql
BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ;

SELECT id, owner_name, balance
FROM accounts
WHERE id = 1;

COMMIT;
```

这段 SQL 在做什么：

它开启一个 `REPEATABLE READ` 隔离级别的事务，并查询 Alice 的账户余额。

关键逻辑是什么：

`BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ` 表示这个事务使用可重复读隔离级别。

为什么这样写：

如果你希望一个事务中多次查询看到相对一致的数据快照，可以考虑更高隔离级别。

运行结果或预期现象：

事务开始后，该事务会基于开始时的数据快照进行读取。其他事务提交的部分变化，当前事务不一定能看到。

初学者容易犯什么错：

隔离级别不是越高越无脑好。越严格的隔离通常意味着更多冲突、等待或重试成本。真实系统要根据业务场景选择。

---

### 用两个窗口观察 READ COMMITTED

要理解并发，最好用两个 `psql` 窗口模拟两个事务。

你可以打开两个终端，都连接到同一个数据库：

```bash
psql -h localhost -p 5432 -U learn_pg -d learn_pg_db
```

这条命令在做什么：

它使用 `learn_pg` 用户连接本机 PostgreSQL 的 `learn_pg_db` 数据库。

关键逻辑是什么：

打开两个终端窗口，就相当于创建两个独立数据库会话。

为什么这样写：

并发问题必须至少有两个会话才能观察出来。一个窗口模拟事务 A，另一个窗口模拟事务 B。

运行结果或预期现象：

两个窗口都应该进入类似：

```text
learn_pg_db=>
```

初学者容易犯什么错：

两个窗口必须连接同一个数据库。否则你在窗口 A 修改的数据，窗口 B 可能根本看不到，因为它们不在同一个数据库里。

假设窗口 A 是事务 A，窗口 B 是事务 B。

先在窗口 A 开启事务并查询余额：

```sql
BEGIN;

SELECT id, owner_name, balance
FROM accounts
WHERE id = 1;
```

这段 SQL 在做什么：

它在事务 A 中开启事务，并查询 Alice 的余额。

关键逻辑是什么：

此时事务 A 处于默认隔离级别 `READ COMMITTED`。

为什么这样写：

我们先观察事务 A 在事务开始后看到的初始余额。

运行结果或预期现象：

可能看到：

```text
 id | owner_name | balance
----+------------+---------
  1 | Alice      | 1000.00
```

初学者容易犯什么错：

不要急着 `COMMIT`，保持事务 A 打开，才能观察另一个事务提交后的影响。

然后在窗口 B 修改余额并提交：

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100.00
WHERE id = 1;

COMMIT;
```

这段 SQL 在做什么：

它在事务 B 中把 Alice 余额减少 100，并提交。

关键逻辑是什么：

事务 B 修改同一行数据，并通过 `COMMIT` 让修改正式生效。

为什么这样写：

我们要观察事务 A 在另一个事务提交后，再次查询会看到什么。

运行结果或预期现象：

窗口 B 可能看到：

```text
BEGIN
UPDATE 1
COMMIT
```

初学者容易犯什么错：

如果窗口 B 不提交，窗口 A 在默认情况下不会读到窗口 B 未提交的数据。

回到窗口 A，再查一次余额：

```sql
SELECT id, owner_name, balance
FROM accounts
WHERE id = 1;

COMMIT;
```

这段 SQL 在做什么：

它在同一个事务 A 中再次查询 Alice 余额，然后提交事务 A。

关键逻辑是什么：

在 `READ COMMITTED` 下，每条 SQL 都会看到它开始执行前已经提交的数据。

为什么这样写：

窗口 B 已经提交了修改，所以窗口 A 第二次查询可能看到新的余额。

运行结果或预期现象：

第二次查询可能看到：

```text
 id | owner_name | balance
----+------------+--------
  1 | Alice      | 900.00
```

这说明在默认 `READ COMMITTED` 下，同一个事务中的两次查询可能看到不同结果。

初学者容易犯什么错：

很多人以为只要写了 `BEGIN`，事务里看到的数据就一定完全不变。默认隔离级别下不是这样。`READ COMMITTED` 的重点是“不读未提交数据”，不是“整个事务快照不变”。

---

### 用 REPEATABLE READ 观察一致快照

现在我们观察 `REPEATABLE READ`。

为了便于观察，可以先把 Alice 余额重置成 1000：

```sql
UPDATE accounts
SET balance = 1000.00
WHERE id = 1;
```

这段 SQL 在做什么：

它把 Alice 的余额设置为 1000。

关键逻辑是什么：

这是为了让接下来的实验更清晰。

为什么这样写：

并发实验前统一初始数据，方便比较不同隔离级别的现象。

运行结果或预期现象：

如果 Alice 的 ID 是 1，会看到：

```text
UPDATE 1
```

初学者容易犯什么错：

这里只是学习实验。真实业务中不要随便把余额重置成固定值。

在窗口 A 开启 `REPEATABLE READ` 事务：

```sql
BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ;

SELECT id, owner_name, balance
FROM accounts
WHERE id = 1;
```

这段 SQL 在做什么：

它用 `REPEATABLE READ` 隔离级别开启事务 A，并查询 Alice 的余额。

关键逻辑是什么：

这个事务会基于事务开始时的数据快照读取数据。

为什么这样写：

我们要观察在同一个事务中，多次读取是否保持一致。

运行结果或预期现象：

可能看到：

```text
 id | owner_name | balance
----+------------+---------
  1 | Alice      | 1000.00
```

初学者容易犯什么错：

要保持窗口 A 的事务不要提交，否则就无法观察同一事务内的重复读取。

在窗口 B 修改并提交：

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100.00
WHERE id = 1;

COMMIT;
```

这段 SQL 在做什么：

事务 B 把 Alice 余额减少 100 并提交。

关键逻辑是什么：

事务 B 的修改已经提交，对后续新事务应该可见。

为什么这样写：

我们要看事务 A 是否会在同一事务内看到这次提交。

运行结果或预期现象：

窗口 B 会看到：

```text
BEGIN
UPDATE 1
COMMIT
```

初学者容易犯什么错：

窗口 B 提交成功不代表窗口 A 一定马上能看到新值。是否能看到取决于窗口 A 的隔离级别。

回到窗口 A，再查一次：

```sql
SELECT id, owner_name, balance
FROM accounts
WHERE id = 1;

COMMIT;
```

这段 SQL 在做什么：

它在事务 A 中再次查询 Alice 余额，并提交事务 A。

关键逻辑是什么：

因为事务 A 使用 `REPEATABLE READ`，它仍然基于事务开始时的快照读取。

为什么这样写：

这可以帮助我们理解“可重复读”：同一事务内重复读同一数据，结果保持一致。

运行结果或预期现象：

窗口 A 第二次查询仍可能看到：

```text
 id | owner_name | balance
----+------------+---------
  1 | Alice      | 1000.00
```

即使窗口 B 已经把余额改成 900 并提交了。

初学者容易犯什么错：

不要以为 PostgreSQL 没有更新数据。窗口 A 提交后，再开启一个新查询，就能看到最新提交结果。

```sql
SELECT id, owner_name, balance
FROM accounts
WHERE id = 1;
```

这时可能看到：

```text
 id | owner_name | balance
----+------------+--------
  1 | Alice      | 900.00
```

---

### 锁的基本概念

锁可以理解为数据库为了保护数据正确性而使用的一种协调机制。

当一个事务正在修改某一行数据时，另一个事务如果也想修改同一行，数据库通常不会让它们毫无控制地同时写。

比如窗口 A 执行：

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100.00
WHERE id = 1;
```

这段 SQL 在做什么：

它在事务 A 中修改 Alice 的余额，但暂时不提交。

关键逻辑是什么：

`UPDATE` 会对被修改的行加锁。只要事务 A 还没提交或回滚，这个锁就会保持一段时间。

为什么这样写：

数据库需要防止其他事务同时修改同一行导致混乱。

运行结果或预期现象：

窗口 A 会看到：

```text
BEGIN
UPDATE 1
```

此时不要提交，保持事务打开。

初学者容易犯什么错：

很多人以为 `UPDATE` 执行完就完全结束了。实际上，如果事务没有提交，相关锁可能仍然被持有。

在窗口 B 再尝试修改同一行：

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 50.00
WHERE id = 1;
```

这段 SQL 在做什么：

它在事务 B 中也试图修改 Alice 的余额。

关键逻辑是什么：

事务 A 已经锁住了这行数据，事务 B 也想更新同一行，就需要等待事务 A 释放锁。

为什么这样写：

数据库不允许两个事务同时随意修改同一行。等待可以避免并发写入导致错误。

运行结果或预期现象：

窗口 B 的 `UPDATE` 可能会卡住，暂时没有返回结果。

初学者容易犯什么错：

看到 SQL 卡住就以为 PostgreSQL 死了。很多时候不是数据库崩了，而是在等待锁。

如果在窗口 A 执行：

```sql
COMMIT;
```

这段 SQL 在做什么：

它提交事务 A。

关键逻辑是什么：

事务 A 提交后，会释放它持有的行锁。

为什么这样写：

锁释放后，等待中的事务 B 才能继续执行。

运行结果或预期现象：

窗口 A 返回：

```text
COMMIT
```

随后窗口 B 的 `UPDATE` 可能继续执行并返回：

```text
UPDATE 1
```

初学者容易犯什么错：

忘记在窗口 B 最后执行 `COMMIT` 或 `ROLLBACK`。如果窗口 B 继续保持事务打开，它也可能持有锁，影响其他事务。

窗口 B 可以提交：

```sql
COMMIT;
```

这段 SQL 在做什么：

它提交事务 B 的修改。

关键逻辑是什么：

事务 B 完成更新并释放锁。

为什么这样写：

事务结束后，应尽快提交或回滚，避免长时间占用锁。

运行结果或预期现象：

窗口 B 返回：

```text
COMMIT
```

初学者容易犯什么错：

长时间打开事务不提交，会让其他事务等待，甚至造成系统性能问题。

---

### SELECT FOR UPDATE：先锁住准备修改的数据

有些场景中，我们想先读取一行数据，然后基于它做复杂判断，再更新它。

例如：

```text
先读取账户余额
检查是否足够
写入转账记录
扣减余额
```

如果只是普通 `SELECT`，它不会阻止其他事务同时修改这行数据。

这时可以使用 `SELECT ... FOR UPDATE`。

```sql
BEGIN;

SELECT id, owner_name, balance
FROM accounts
WHERE id = 1
FOR UPDATE;
```

这段 SQL 在做什么：

它在事务中查询 Alice 的账户，并对查询到的行加更新锁。

关键逻辑是什么：

`FOR UPDATE` 表示：我接下来可能要更新这些行，请先把它们锁住。

为什么这样写：

在需要“先查再改”的复杂业务中，提前锁住目标行可以避免其他事务同时修改同一行。

运行结果或预期现象：

如果账户存在，会返回 Alice 账户信息。事务未结束前，其他事务试图更新这行数据可能会等待。

初学者容易犯什么错：

`FOR UPDATE` 必须在事务中使用才有意义。如果查询完事务马上结束，锁也很快释放，无法保护后续操作。

接着扣款：

```sql
UPDATE accounts
SET balance = balance - 100.00
WHERE id = 1
  AND balance >= 100.00;

COMMIT;
```

这段 SQL 在做什么：

它在同一个事务中扣减 Alice 的余额，并提交。

关键逻辑是什么：

先用 `SELECT ... FOR UPDATE` 锁住账户行。

再用 `UPDATE` 执行扣款。

最后 `COMMIT` 提交并释放锁。

为什么这样写：

如果扣款前还需要做多步检查或写多张表，锁可以保护这段关键操作过程。

运行结果或预期现象：

余额足够时，`UPDATE` 返回：

```text
UPDATE 1
```

提交后修改生效。

初学者容易犯什么错：

不要随便对大量数据使用 `FOR UPDATE`。锁太多、事务太长，会影响并发性能。

---

### 初步理解 MVCC

MVCC 是 Multi-Version Concurrency Control 的缩写，中文常译为“多版本并发控制”。

这个名字听起来很抽象，但直观理解是：

**PostgreSQL 不总是通过让读写互相阻塞来解决并发，而是会维护数据的多个版本，让读操作尽量看到合适的数据快照。**

举个简化例子。

Alice 的余额原来是 1000。

事务 B 把余额更新成 900，但还没提交。

这时数据库内部可以理解成存在两个版本：

```text
旧版本：balance = 1000
新版本：balance = 900，但还没提交
```

其他事务读取时，不会直接看到未提交的新版本，而是根据自己的隔离级别看到合适的已提交版本。

这就是为什么 PostgreSQL 中读操作通常不会被写操作简单粗暴地阻塞。

但要注意：

**MVCC 不等于没有锁。**

写操作之间仍然需要锁来协调。例如两个事务同时更新同一行，后一个通常需要等待前一个释放锁。

可以这样理解：

|机制|主要解决什么|
|---|---|
|MVCC|让读操作看到合适的数据版本，减少读写互相阻塞|
|锁|协调多个事务对同一数据的修改|
|隔离级别|决定事务能看到怎样的数据变化|

初学阶段不需要深入 MVCC 的内部实现，比如元组版本、事务 ID、可见性判断、VACUUM 等。现在先建立一个基础认知：

PostgreSQL 不是简单地“谁操作就把整张表锁住”，而是通过 MVCC 和锁配合，让并发读写尽量既正确又高效。

---

### 事务隔离和锁的常见误区

**误区一：事务开启后，别人就不能读这张表了**

不一定。

如果事务只是修改某一行，PostgreSQL 通常不会阻止其他事务普通查询这张表。由于 MVCC，其他事务可以看到合适的数据版本。

例如事务 A 执行：

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100.00
WHERE id = 1;
```

这段 SQL 在做什么：

事务 A 修改 Alice 的余额，但没有提交。

关键逻辑是什么：

被更新的行会被加锁，未提交的新版本不会被其他普通查询直接看到。

为什么不代表整张表不能读：

其他事务仍然可以查询 `accounts` 表，只是看不到事务 A 尚未提交的修改。

运行结果或预期现象：

窗口 B 执行普通 `SELECT` 通常不会被阻塞：

```sql
SELECT id, owner_name, balance
FROM accounts;
```

初学者容易犯什么错：

把“写锁住某一行”理解成“整张表都不能读”。实际情况要看 SQL 类型、锁类型和隔离级别。

**误区二：SQL 卡住一定是数据库性能差**

不一定。

SQL 长时间不返回，可能是在等待锁。

例如事务 A 修改某行但不提交，事务 B 也要修改同一行，事务 B 就可能等待。

排查时可以先想：

```text
有没有事务长时间没提交？
有没有两个事务在改同一行？
有没有后台任务批量更新数据？
```

初学阶段不必马上掌握所有系统视图，但要先建立意识：卡住不一定是“慢”，也可能是“等”。

**误区三：隔离级别越高越好**

不一定。

`SERIALIZABLE` 更严格，但也可能带来更多事务冲突和重试。

普通业务中，PostgreSQL 默认的 `READ COMMITTED` 已经能覆盖很多场景。

对于特别关键的业务，比如账户余额、库存扣减、抢购名额，通常还需要结合：

- 合理的 `UPDATE` 条件
    
- 行锁
    
- `SELECT ... FOR UPDATE`
    
- 唯一约束
    
- 重试机制
    
- 后端事务控制
    

隔离级别只是工具之一，不是唯一答案。

**误区四：只要用了 SELECT FOR UPDATE，就万事大吉**

也不是。

`SELECT ... FOR UPDATE` 可以锁住查询到的行，但如果你的查询条件不准确，或者要保护的是“某个范围内不能新增数据”，情况会更复杂。

例如：

```text
同一个用户一天只能创建一个订单
某个活动最多只能有 100 个报名名额
某个时间段不能重复预约
```

这类问题可能还需要唯一约束、排他约束、序列化隔离级别或更专门的设计。

初学阶段先记住：`FOR UPDATE` 很有用，但不是所有并发问题的万能解法。

---

### 一个更安全的扣款事务示例

结合前面内容，我们可以写一个更安全的扣款事务。

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100.00
WHERE id = 1
  AND balance >= 100.00;

COMMIT;
```

这段 SQL 在做什么：

它在一个事务中从账户 ID 为 1 的账户扣除 100 元，并要求余额足够。

关键逻辑是什么：

`balance = balance - 100.00` 在数据库中基于当前余额更新。

`balance >= 100.00` 防止余额不足时扣款。

事务提交后修改生效。

为什么这样写：

这种写法比“先查余额，再在应用程序里算好新余额，最后写回固定值”更适合并发场景。

运行结果或预期现象：

如果余额足够：

```text
UPDATE 1
COMMIT
```

如果余额不足：

```text
UPDATE 0
COMMIT
```

但业务上看到 `UPDATE 0` 时通常不应该简单提交后当作成功，而应该告诉用户余额不足，或者在程序中回滚并返回失败。

初学者容易犯什么错：

手动在 `psql` 中看到 `UPDATE 0` 后还以为扣款成功。真实后端代码一定要检查影响行数。

更完整的业务逻辑可以理解成：

```text
BEGIN

执行扣款 UPDATE
如果影响行数是 1：
    继续后续操作
    COMMIT
如果影响行数是 0：
    ROLLBACK
    返回余额不足或账户不存在
```

如果还要给另一个账户加款，可以放进同一个事务：

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100.00
WHERE id = 1
  AND balance >= 100.00;

UPDATE accounts
SET balance = balance + 100.00
WHERE id = 2;

COMMIT;
```

这段 SQL 在做什么：

它尝试从账户 1 扣款 100，并给账户 2 加款 100。

关键逻辑是什么：

两次更新属于同一个事务。

第一条更新必须影响 1 行，才说明扣款成功。

第二条更新也应该影响 1 行，才说明收款账户存在。

为什么这样写：

转账必须保证扣款和加款作为整体完成。

运行结果或预期现象：

理想情况下：

```text
BEGIN
UPDATE 1
UPDATE 1
COMMIT
```

初学者容易犯什么错：

这段 SQL 仍然需要应用程序检查两条 `UPDATE` 的影响行数。如果第一条是 `UPDATE 0` 或第二条是 `UPDATE 0`，就不应该提交，而应该 `ROLLBACK`。

在纯 SQL 手动练习时，你需要自己观察输出；在真实后端代码中，需要通过数据库驱动获取影响行数并控制提交或回滚。

---

### 本章小结

这一章我们从事务进一步进入了并发控制。

你需要重点掌握：

- 并发访问指多个事务同时读写数据库。
    
- 并发下可能出现丢失更新、脏读、不可重复读、幻读等问题。
    
- PostgreSQL 默认隔离级别通常是 `READ COMMITTED`。
    
- `READ COMMITTED` 下，每条 SQL 通常只能看到执行前已经提交的数据。
    
- `REPEATABLE READ` 可以让同一个事务看到更一致的数据快照。
    
- 写操作会对被修改的数据加锁。
    
- 一个事务修改某行未提交时，另一个事务修改同一行通常需要等待。
    
- SQL 卡住不一定是慢，也可能是在等锁。
    
- `SELECT ... FOR UPDATE` 可以在事务中提前锁住准备修改的行。
    
- MVCC 让 PostgreSQL 能通过多版本数据减少读写冲突。
    
- 事务、锁、隔离级别、MVCC 是配合工作的，不是互相替代的。
    

到这里，我们已经开始理解数据库为什么能在多人同时访问时保持正确。

下一章会转向性能问题：索引。

前面我们写过很多 `WHERE` 查询，比如按邮箱查用户、按作者查文章、按状态筛选数据。数据少时，这些查询都很快；数据多时，如果没有合适索引，数据库可能需要扫描大量数据。下一章会解释索引为什么能让查询变快，以及为什么索引也不是越多越好。
## 第 10 章 索引基础：为什么有些查询很快，有些查询很慢

前几章我们重点学习了数据的正确性：表结构、约束、事务、并发和锁。

从这一章开始，我们进入另一个非常重要的主题：**性能**。

在数据量很少的时候，几乎所有 SQL 都很快。例如一张表只有 10 行，数据库从头到尾扫一遍也没什么感觉。

但如果一张表有 100 万行、1000 万行，甚至更多，情况就完全不同了。

比如下面这类查询：

```sql
SELECT id, username, email
FROM app_users
WHERE email = 'alice@example.com';
```

如果没有合适的索引，数据库可能需要从第一行开始，一行一行检查每个用户的邮箱，直到找到符合条件的数据。

这就像在一本没有目录、没有索引的书里找某个词，只能从第一页翻到最后一页。

索引的作用，就是让数据库更快地找到目标数据。

---

### 索引的直观理解

索引可以理解为数据库为某些字段额外建立的一份“查找目录”。

假设 `app_users` 表中有很多用户：

|id|username|email|
|---|---|---|
|1|alice|[alice@example.com](mailto:alice@example.com)|
|2|bob|[bob@example.com](mailto:bob@example.com)|
|3|carol|[carol@example.com](mailto:carol@example.com)|
|...|...|...|

如果经常按 `email` 查用户，数据库可以为 `email` 建一个索引。

索引里不会简单复制整张表的所有数据，而是保存一种更适合快速查找的数据结构。

你可以先用书本目录类比：

|没有索引|有索引|
|---|---|
|从第一页翻到最后一页|先查目录，再跳到目标页|
|数据越多越慢|大量数据下仍然可以较快定位|
|不需要额外维护目录|需要维护目录，占空间|

注意，索引不是改变数据本身。

表中的数据仍然在表里，索引只是数据库额外维护的一份辅助结构。

比如下面这个查询：

```sql
SELECT id, username, email
FROM app_users
WHERE email = 'alice@example.com';
```

这段 SQL 在做什么：

它从 `app_users` 表中查找邮箱等于 `alice@example.com` 的用户。

关键逻辑是什么：

`WHERE email = 'alice@example.com'` 是查询条件。如果 `email` 字段上有合适索引，数据库可能通过索引快速定位目标行，而不是扫描整张表。

为什么这样写：

邮箱查询是用户登录、找回密码、账号查询中非常常见的场景。对于这类高频、精确匹配的查询，索引非常有价值。

运行结果或预期现象：

如果该邮箱存在，会返回对应用户。如果不存在，会返回 0 行。

初学者容易犯什么错：

很多人以为只要写了 `WHERE`，数据库就会自动很快。实际上，`WHERE` 只是筛选条件，不代表一定有索引。数据量大时，没有索引的筛选可能仍然很慢。

---

### 创建和删除索引

PostgreSQL 中创建普通索引可以使用 `CREATE INDEX`。

例如，为 `app_users.email` 创建索引：

```sql
CREATE INDEX idx_app_users_email
ON app_users (email);
```

这段 SQL 在做什么：

它在 `app_users` 表的 `email` 字段上创建一个索引，索引名称是 `idx_app_users_email`。

关键逻辑是什么：

`CREATE INDEX` 表示创建索引。

`idx_app_users_email` 是索引名称。

`ON app_users (email)` 表示这个索引属于 `app_users` 表，并且基于 `email` 字段建立。

为什么这样写：

如果系统经常通过邮箱查用户，给 `email` 建索引可以让这类查询更快。

运行结果或预期现象：

执行成功后会看到：

```text
CREATE INDEX
```

初学者容易犯什么错：

这里有一个重要细节：我们之前创建 `app_users` 表时，`email` 字段已经有 `UNIQUE` 约束。

```sql
email TEXT NOT NULL UNIQUE
```

在 PostgreSQL 中，唯一约束通常会自动创建用于保证唯一性的索引。所以如果你的表已经有 `email UNIQUE`，通常不需要再手动创建一个普通 `email` 索引。

也就是说，上面的 `CREATE INDEX idx_app_users_email` 更适合作为演示。真实项目中要先检查已有索引，避免重复创建。

可以使用 `\d app_users` 查看表结构和索引：

```sql
\d app_users
```

这条命令在做什么：

它查看 `app_users` 表的字段、约束和索引信息。

关键逻辑是什么：

在 `psql` 中，`\d 表名` 可以帮助我们确认表上已经有哪些主键、唯一约束和索引。

为什么这样写：

建索引前先查看已有索引，是避免重复索引的好习惯。

运行结果或预期现象：

你可能会看到主键索引、唯一约束对应的索引等信息。

初学者容易犯什么错：

不要看到查询里有 `email` 就马上建索引。先看表结构，因为 `UNIQUE`、`PRIMARY KEY` 这类约束通常已经带来了索引。

删除索引可以使用 `DROP INDEX`：

```sql
DROP INDEX idx_app_users_email;
```

这段 SQL 在做什么：

它删除名为 `idx_app_users_email` 的索引。

关键逻辑是什么：

`DROP INDEX` 删除的是索引，不是表，也不是表中的数据。

为什么这样写：

如果某个索引重复、无用，或者影响写入性能，可以考虑删除。

运行结果或预期现象：

如果索引存在，会看到：

```text
DROP INDEX
```

初学者容易犯什么错：

不要随便删除主键或唯一约束背后的索引。某些索引是约束的一部分，不能像普通索引一样随便删除。删除索引前要确认它是否支撑业务规则。

为了避免索引不存在时报错，可以写：

```sql
DROP INDEX IF EXISTS idx_app_users_email;
```

这段 SQL 在做什么：

它在索引存在时删除索引，不存在时也不会报错。

关键逻辑是什么：

`IF EXISTS` 用于避免对象不存在时中断执行。

为什么这样写：

在学习环境、迁移脚本或重复执行脚本时，这种写法更稳妥。

运行结果或预期现象：

如果索引存在，会删除；如果不存在，会提示跳过。

初学者容易犯什么错：

不要把 `DROP INDEX` 和 `DROP TABLE` 混淆。前者删除索引，后者删除整张表。

---

### 主键和唯一约束背后的索引

前面我们已经多次使用主键：

```sql
id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY
```

主键不仅表示每一行的唯一身份，也会自动带来索引。

例如 `app_users.id` 是主键，所以按 `id` 查用户通常很快：

```sql
SELECT id, username, email
FROM app_users
WHERE id = 1;
```

这段 SQL 在做什么：

它根据主键 ID 查询用户。

关键逻辑是什么：

`id` 是主键，PostgreSQL 会为主键创建唯一索引。数据库可以利用这个索引快速定位对应行。

为什么这样写：

主键查询是最常见、最高效的查询方式之一。真实业务中，经常通过主键查询详情页数据。

运行结果或预期现象：

如果 ID 为 1 的用户存在，会返回一行；如果不存在，返回 0 行。

初学者容易犯什么错：

不要为了主键字段再额外创建一个普通索引。例如 `app_users(id)` 已经因为主键有索引了，再建一个普通索引通常是重复的。

唯一约束也类似。

例如：

```sql
username VARCHAR(50) NOT NULL UNIQUE
```

这表示用户名不能重复。为了快速检查重复和支持查询，数据库通常会创建唯一索引。

所以这个查询也可能利用索引：

```sql
SELECT id, username, email
FROM app_users
WHERE username = 'alice';
```

这段 SQL 在做什么：

它根据用户名查询用户。

关键逻辑是什么：

`username` 有唯一约束，数据库通常已经有对应唯一索引。

为什么这样写：

用户名常用于登录、个人主页路径、用户资料查询等场景。唯一约束既保证用户名不重复，也能帮助按用户名查找。

运行结果或预期现象：

如果用户名存在，会返回对应用户。

初学者容易犯什么错：

不要把“唯一约束”和“普通索引”完全割裂。唯一约束是一条数据规则，而它通常通过唯一索引来实现。

---

### 哪些字段适合建索引

索引不是随便加的。

通常适合建索引的字段有这些：

|场景|示例|
|---|---|
|经常出现在 `WHERE` 条件中|`email`、`username`、`author_id`|
|经常用于表关联|`posts.author_id`|
|经常用于排序|`created_at`|
|经常用于分组或统计|`tag_id`、`status`|
|需要唯一性的字段|`email`、`username`|
|外键字段|`author_id`、`post_id`、`tag_id`|

前面我们创建了文章表 `posts`：

```sql
CREATE TABLE posts (
    id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    author_id BIGINT NOT NULL REFERENCES app_users(id),
    title TEXT NOT NULL,
    content TEXT NOT NULL,
    published BOOLEAN NOT NULL DEFAULT FALSE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

这张表中，`author_id` 是外键，表示文章作者。

如果经常查询某个作者的文章：

```sql
SELECT id, title, published, created_at
FROM posts
WHERE author_id = 1
ORDER BY created_at DESC;
```

这段 SQL 在做什么：

它查询作者 ID 为 1 的文章，并按创建时间从新到旧排序。

关键逻辑是什么：

`WHERE author_id = 1` 先筛选某个作者的文章。

`ORDER BY created_at DESC` 再按创建时间倒序排列。

为什么这样写：

个人主页、作者文章列表、后台内容管理都可能需要按作者查文章。

运行结果或预期现象：

会返回该作者的文章列表。

初学者容易犯什么错：

很多人以为外键字段自动就有索引。PostgreSQL 中，外键引用的目标字段通常是主键或唯一字段，所以目标表字段有索引；但外键字段本身不一定自动创建索引。比如 `posts.author_id` 是否有索引，需要你自己确认和设计。

可以为 `posts.author_id` 创建索引：

```sql
CREATE INDEX idx_posts_author_id
ON posts (author_id);
```

这段 SQL 在做什么：

它在 `posts` 表的 `author_id` 字段上创建索引。

关键逻辑是什么：

当查询条件是 `WHERE author_id = ...` 时，数据库可能利用这个索引快速找到某个作者的文章。

为什么这样写：

一对多关系中，“多”的一方经常会通过外键字段查询。例如查询某个用户的文章、某个订单的订单明细、某篇文章的评论。

运行结果或预期现象：

执行成功后会看到：

```text
CREATE INDEX
```

初学者容易犯什么错：

不要以为有外键就一定等于有外键字段索引。外键保证数据关系正确，索引提升查询速度，它们是不同概念。

如果经常查询已发布文章并按时间排序，可以考虑复合索引：

```sql
CREATE INDEX idx_posts_published_created_at
ON posts (published, created_at DESC);
```

这段 SQL 在做什么：

它在 `posts` 表上创建一个包含 `published` 和 `created_at` 的复合索引。

关键逻辑是什么：

索引的第一列是 `published`，第二列是 `created_at DESC`。

这类索引可能帮助下面这种查询：

```sql
SELECT id, title, created_at
FROM posts
WHERE published = TRUE
ORDER BY created_at DESC
LIMIT 10;
```

为什么这样写：

文章列表页经常只展示已发布文章，并按发布时间或创建时间倒序展示。复合索引可以同时服务筛选和排序。

运行结果或预期现象：

数据量较大时，这类查询可能比没有索引更快。

初学者容易犯什么错：

复合索引不是把所有字段随便堆进去。字段顺序很重要，应根据查询条件和排序方式设计。初学阶段先记住：索引应该服务具体查询，而不是服务想象中的所有查询。

---

### 复合索引的基本理解

复合索引就是一个索引包含多个字段。

例如：

```sql
CREATE INDEX idx_posts_author_created_at
ON posts (author_id, created_at DESC);
```

这段 SQL 在做什么：

它在 `posts` 表上创建一个复合索引，字段顺序是 `author_id`，然后是 `created_at DESC`。

关键逻辑是什么：

这个索引比较适合查询“某个作者的文章，并按创建时间倒序排列”。

为什么这样写：

因为查询通常是：

```sql
SELECT id, title, created_at
FROM posts
WHERE author_id = 1
ORDER BY created_at DESC
LIMIT 10;
```

数据库可以先根据 `author_id` 找到某个作者的文章，再利用索引中的时间顺序返回最新文章。

运行结果或预期现象：

当 `posts` 表数据量较大，并且某个作者文章较多时，这类索引可能明显改善查询速度。

初学者容易犯什么错：

复合索引的字段顺序很重要。`(author_id, created_at)` 和 `(created_at, author_id)` 不是完全一样的索引。

可以用通讯录类比：

```text
按“城市 + 姓名”排序的通讯录

适合先找某个城市，再在这个城市里按姓名查找

但不一定适合只按姓名全局查找
```

所以这个索引：

```sql
ON posts (author_id, created_at DESC)
```

更适合：

```sql
WHERE author_id = 1
ORDER BY created_at DESC
```

不一定同样适合：

```sql
WHERE created_at >= '2026-01-01'
```

这段 SQL 在做什么：

它只根据 `created_at` 查询文章，没有使用 `author_id` 条件。

关键逻辑是什么：

因为复合索引的第一列是 `author_id`，只按第二列 `created_at` 查询时，不一定能充分利用这个索引。

为什么这样写可能不理想：

索引设计要和查询方式匹配。如果你的高频查询是按时间范围查所有文章，可能需要单独考虑 `created_at` 索引。

运行结果或预期现象：

PostgreSQL 可能选择不使用这个复合索引，而是使用其他索引或顺序扫描。

初学者容易犯什么错：

以为复合索引包含了某个字段，就一定能高效支持所有涉及这个字段的查询。实际要看字段顺序、查询条件、数据分布和优化器判断。

---

### 索引带来的代价

索引可以加快查询，但它不是免费的。

每增加一个索引，数据库都要付出代价。

主要代价有三个：

|代价|说明|
|---|---|
|占用存储空间|索引本身需要额外保存数据结构|
|降低写入速度|插入、更新、删除数据时，相关索引也要维护|
|增加维护复杂度|索引太多会让优化器选择更复杂，也让维护更困难|

比如给 `posts.title` 创建索引：

```sql
CREATE INDEX idx_posts_title
ON posts (title);
```

这段 SQL 在做什么：

它在文章标题字段上创建索引。

关键逻辑是什么：

如果经常通过完整标题精确查询文章，这个索引可能有用。

为什么这样写不一定合适：

如果系统很少按完整标题查询，或者更多是模糊搜索标题中的关键词，这个普通 B-tree 索引可能价值有限。

运行结果或预期现象：

索引会被创建，但不代表所有标题搜索都会变快。

初学者容易犯什么错：

看到字段可能被查询，就给它建索引。索引应该基于真实查询频率和查询方式，而不是“也许以后会用”。

每次插入文章时，数据库不仅要写入表数据，还要维护相关索引。

例如：

```sql
INSERT INTO posts (author_id, title, content, published)
VALUES (1, '索引学习笔记', '这是一篇关于 PostgreSQL 索引的文章。', TRUE);
```

这段 SQL 在做什么：

它插入一篇新文章。

关键逻辑是什么：

如果 `posts` 表上有多个索引，例如 `author_id` 索引、`published + created_at` 索引、`title` 索引，插入时数据库需要同时更新这些索引。

为什么这样写会受到索引影响：

索引越多，写入时维护成本越高。读多写少的表可以接受更多索引；写入非常频繁的表要更加谨慎。

运行结果或预期现象：

数据会插入成功，但在高并发、大数据量场景中，索引过多可能让写入变慢。

初学者容易犯什么错：

只关注索引提升查询速度，不关注它对插入、更新、删除的影响。

更新索引字段时也有成本：

```sql
UPDATE posts
SET title = '更新后的索引学习笔记'
WHERE id = 1;
```

这段 SQL 在做什么：

它修改 ID 为 1 的文章标题。

关键逻辑是什么：

如果 `title` 字段上有索引，修改标题时，数据库也要更新相关索引项。

为什么这样写会有额外成本：

索引字段变化时，不只是表数据变了，索引结构也要同步变化。

运行结果或预期现象：

如果文章存在，会返回：

```text
UPDATE 1
```

初学者容易犯什么错：

频繁变化的字段不一定适合随便建索引。要看它是否真的承担高频查询条件。

---

### 常见索引误区

**误区一：索引越多越好**

不是。

索引越多，查询优化器可选择的路径越多，但写入和维护成本也越高。

错误思路：

```text
这个字段可能会查，建一个
那个字段也可能会查，建一个
每个字段都建索引，肯定最快
```

这会导致：

- 表数据写入变慢
    
- 索引占用大量磁盘
    
- 维护成本升高
    
- 某些索引长期没人用
    

更合理的思路是：

```text
先观察高频查询
再根据 WHERE、JOIN、ORDER BY 设计索引
最后用 EXPLAIN 验证是否有效
```

**误区二：建了索引，查询一定会用**

不一定。

PostgreSQL 会根据表数据量、条件选择性、统计信息、查询成本等因素决定是否使用索引。

例如小表查询：

```sql
SELECT id, username, email
FROM app_users
WHERE username = 'alice';
```

这段 SQL 在做什么：

它按用户名查询用户。

关键逻辑是什么：

`username` 有唯一索引，理论上可以使用索引。

为什么不一定看到索引扫描：

如果表只有几行，数据库可能认为直接顺序扫描整张表更便宜。

运行结果或预期现象：

查询仍然很快，但执行计划中可能显示 `Seq Scan`，也就是顺序扫描。

初学者容易犯什么错：

看到没有使用索引就紧张。对于很小的表，顺序扫描可能比走索引更简单更快。

**误区三：低选择性的字段一定适合单独建索引**

低选择性字段指的是不同值很少的字段。

例如布尔字段 `published`：

```sql
WHERE published = TRUE
```

如果一张文章表中 95% 的文章都是已发布，那么 `published = TRUE` 会匹配大量数据。单独给 `published` 建索引可能效果不明显。

```sql
CREATE INDEX idx_posts_published
ON posts (published);
```

这段 SQL 在做什么：

它在 `published` 字段上创建单列索引。

关键逻辑是什么：

这个索引可以帮助数据库查找 `published` 的值。

为什么不一定有用：

如果 `published = TRUE` 匹配大部分行，数据库即使用索引也要回表读取很多数据，可能不如顺序扫描。

运行结果或预期现象：

索引可以创建成功，但不代表查询一定变快。

初学者容易犯什么错：

看到字段出现在 `WHERE` 里，就直接建单列索引。布尔字段、状态字段这类低选择性字段要结合其他条件一起考虑。

更常见的做法可能是复合索引：

```sql
CREATE INDEX idx_posts_published_created_at
ON posts (published, created_at DESC);
```

这段 SQL 在做什么：

它创建一个复合索引，用于支持按发布状态筛选并按时间排序的查询。

关键逻辑是什么：

它不是单纯服务 `published = TRUE`，而是服务类似“查询已发布文章并按时间倒序取前 10 条”的场景。

为什么这样写：

列表页通常不只是筛选状态，还会排序和分页。复合索引更贴近真实查询模式。

运行结果或预期现象：

对下面查询可能更有帮助：

```sql
SELECT id, title, created_at
FROM posts
WHERE published = TRUE
ORDER BY created_at DESC
LIMIT 10;
```

初学者容易犯什么错：

复合索引要围绕真实 SQL 设计，不要只是把几个字段随便组合。

**误区四：普通索引能优化所有模糊查询**

上一章我们学过：

```sql
SELECT id, username, email
FROM app_users
WHERE username ILIKE '%ali%';
```

这段 SQL 在做什么：

它查询用户名中包含 `ali` 的用户，并且不区分大小写。

关键逻辑是什么：

`ILIKE '%ali%'` 是包含式模糊匹配，关键词前面有 `%`。

为什么普通 B-tree 索引通常不适合：

普通索引更擅长精确匹配、范围查询、前缀匹配等。像 `'%ali%'` 这种任意位置包含的查询，普通索引通常难以直接发挥作用。

运行结果或预期现象：

数据量大时，这类查询可能比较慢。

初学者容易犯什么错：

以为给 `username` 建普通索引后，所有 `LIKE`、`ILIKE` 都会变快。实际并不是这样。更复杂的文本搜索可以考虑后面会讲到的全文搜索或扩展能力。

---

### 使用 EXPLAIN 初步观察查询计划

讲索引不能只靠猜，要学会看数据库是否真的使用了索引。

PostgreSQL 提供了 `EXPLAIN`，可以显示一条 SQL 的执行计划。

先看一个普通查询：

```sql
EXPLAIN
SELECT id, username, email
FROM app_users
WHERE email = 'alice@example.com';
```

这段 SQL 在做什么：

它不真正返回查询结果，而是让 PostgreSQL 告诉我们这条查询打算怎么执行。

关键逻辑是什么：

`EXPLAIN` 会展示执行计划，例如顺序扫描、索引扫描、预计成本、预计行数等信息。

为什么这样写：

我们想知道查询是否使用了索引，而不是只凭感觉判断。

运行结果或预期现象：

你可能看到类似：

```text
Index Scan using app_users_email_key on app_users
```

也可能在小表中看到：

```text
Seq Scan on app_users
```

初学者容易犯什么错：

不要只看到 `Seq Scan` 就认为一定有问题。如果表很小，顺序扫描是正常选择。索引的价值通常在数据量变大后更明显。

常见执行计划节点可以先认识两个：

|执行计划|直观理解|
|---|---|
|`Seq Scan`|顺序扫描，逐行检查表数据|
|`Index Scan`|使用索引定位数据|
|`Index Only Scan`|尽量只通过索引返回结果|
|`Bitmap Index Scan`|先通过索引找出一批位置，再访问表数据|

初学阶段重点先看：

```text
有没有 Seq Scan？
有没有 Index Scan？
使用的是哪个索引？
预计返回多少行？
```

再看一个文章查询：

```sql
EXPLAIN
SELECT id, title, created_at
FROM posts
WHERE author_id = 1
ORDER BY created_at DESC
LIMIT 10;
```

这段 SQL 在做什么：

它查看“查询某个作者最新 10 篇文章”的执行计划。

关键逻辑是什么：

这条查询涉及 `WHERE author_id = 1`、`ORDER BY created_at DESC` 和 `LIMIT 10`。

为什么这样写：

如果我们已经创建了：

```sql
CREATE INDEX idx_posts_author_created_at
ON posts (author_id, created_at DESC);
```

那么这个查询有机会利用复合索引。

运行结果或预期现象：

数据量较大时，执行计划中可能出现对应索引名称。

初学者容易犯什么错：

建了索引后马上在很小的数据表上测试，可能看不出效果。优化器会根据成本判断，小表经常直接扫描更划算。

`EXPLAIN` 只显示计划，不实际执行查询。如果想看真实执行情况，可以使用：

```sql
EXPLAIN ANALYZE
SELECT id, title, created_at
FROM posts
WHERE author_id = 1
ORDER BY created_at DESC
LIMIT 10;
```

这段 SQL 在做什么：

它实际执行 SQL，并显示真实执行时间和执行计划。

关键逻辑是什么：

`EXPLAIN ANALYZE` 会运行查询，所以能看到实际耗时、实际返回行数等信息。

为什么这样写：

有时候估算计划和真实执行存在差异，`EXPLAIN ANALYZE` 可以帮助我们更接近真实性能表现。

运行结果或预期现象：

你会看到更详细的执行计划，包括实际时间。

初学者容易犯什么错：

`EXPLAIN ANALYZE` 会真的执行 SQL。对于 `SELECT` 通常问题不大，但如果是 `UPDATE`、`DELETE`、`INSERT`，它也会真的修改数据。初学阶段不要随便对写操作使用 `EXPLAIN ANALYZE`，除非你明确知道如何用事务回滚。

---

### 索引命名建议

索引名称不是随便写也能运行，但好的命名能降低维护成本。

常见命名方式是：

```text
idx_表名_字段名
```

例如：

```sql
CREATE INDEX idx_posts_author_id
ON posts (author_id);
```

这段 SQL 在做什么：

它创建一个名为 `idx_posts_author_id` 的索引。

关键逻辑是什么：

索引名称包含表名和字段名，一眼能看出这个索引用在哪张表、哪个字段。

为什么这样写：

数据库对象越来越多后，清晰命名可以帮助你维护、排查和沟通。

运行结果或预期现象：

执行成功后会看到：

```text
CREATE INDEX
```

初学者容易犯什么错：

索引名称写得太随意，例如 `idx1`、`test_index`。短期能用，长期很难维护。

对于复合索引，可以写成：

```sql
CREATE INDEX idx_posts_author_id_created_at
ON posts (author_id, created_at DESC);
```

这段 SQL 在做什么：

它创建一个包含 `author_id` 和 `created_at` 的复合索引。

关键逻辑是什么：

索引名称中体现两个核心字段。

为什么这样写：

看到索引名称时，就能大概知道它服务的查询方向。

运行结果或预期现象：

执行成功后会看到：

```text
CREATE INDEX
```

初学者容易犯什么错：

命名中字段顺序最好和索引字段顺序一致。否则后续排查时容易误解。

---

### 一个完整的索引设计示例

假设我们的博客系统有这些常见查询：

**查询一：用户登录时按邮箱查用户**

```sql
SELECT id, username, email, is_active
FROM app_users
WHERE email = 'alice@example.com';
```

这段 SQL 在做什么：

它根据邮箱查询用户，用于登录或账号查找。

关键逻辑是什么：

`email` 是精确匹配条件。

为什么这样写：

邮箱通常唯一，适合通过唯一约束保证数据规则，同时获得索引支持。

运行结果或预期现象：

返回一行用户或 0 行。

初学者容易犯什么错：

如果 `email` 已经有 `UNIQUE` 约束，就不需要重复创建普通索引。

**推荐设计：**

```sql
email TEXT NOT NULL UNIQUE
```

这段字段定义在做什么：

它要求邮箱不能为空且唯一。

关键逻辑是什么：

唯一约束保证邮箱不能重复，背后通常会有唯一索引支持快速查找。

为什么这样写：

登录字段既要保证唯一性，也要支持高频查询。

运行结果或预期现象：

重复邮箱插入会失败；按邮箱查询可以利用唯一索引。

初学者容易犯什么错：

只建普通索引但不加唯一约束。这样查询可能快了，但数据库仍然允许重复邮箱，业务数据会出问题。

**查询二：查看某个作者最新文章**

```sql
SELECT id, title, created_at
FROM posts
WHERE author_id = 1
ORDER BY created_at DESC
LIMIT 10;
```

这段 SQL 在做什么：

它查询某个作者最新的 10 篇文章。

关键逻辑是什么：

先按 `author_id` 筛选，再按 `created_at` 倒序，最后取 10 条。

为什么这样写：

这是作者主页、个人文章列表中非常常见的查询。

运行结果或预期现象：

返回该作者最新文章列表。

初学者容易犯什么错：

只给 `author_id` 建索引，可能能帮助筛选，但排序仍可能需要额外处理。数据量大时，可以考虑更贴合查询的复合索引。

**推荐索引：**

```sql
CREATE INDEX idx_posts_author_id_created_at
ON posts (author_id, created_at DESC);
```

这段 SQL 在做什么：

它创建一个适合“按作者查最新文章”的复合索引。

关键逻辑是什么：

`author_id` 用于筛选作者，`created_at DESC` 用于支持倒序时间排列。

为什么这样写：

索引顺序贴近查询方式，可能减少扫描和排序成本。

运行结果或预期现象：

当数据量较大时，这类查询可能更快。

初学者容易犯什么错：

不要为了这个查询再随便建很多类似索引，例如同时建：

```text
(author_id)
(created_at)
(author_id, created_at)
(created_at, author_id)
```

索引太多会增加写入和维护成本。应该根据真实查询选择最有价值的索引。

**查询三：查看首页最新已发布文章**

```sql
SELECT id, title, created_at
FROM posts
WHERE published = TRUE
ORDER BY created_at DESC
LIMIT 20;
```

这段 SQL 在做什么：

它查询首页最新的已发布文章。

关键逻辑是什么：

`published = TRUE` 过滤已发布文章。

`ORDER BY created_at DESC` 按时间倒序。

`LIMIT 20` 只取最新 20 条。

为什么这样写：

首页、文章列表页、信息流页面都常见这种查询。

运行结果或预期现象：

返回最新发布的文章列表。

初学者容易犯什么错：

单独给 `published` 建索引可能效果有限，因为布尔字段选择性通常较低。更适合结合排序字段设计复合索引。

**可考虑索引：**

```sql
CREATE INDEX idx_posts_published_created_at
ON posts (published, created_at DESC);
```

这段 SQL 在做什么：

它创建一个适合“按发布状态筛选，并按时间倒序取列表”的索引。

关键逻辑是什么：

索引先按 `published` 分组，再按 `created_at DESC` 排列。

为什么这样写：

这个索引服务的是完整查询模式，而不是单独服务 `published` 字段。

运行结果或预期现象：

当已发布文章很多，并且列表查询频繁时，可能提升性能。

初学者容易犯什么错：

不要只因为字段是布尔值就一定不建索引，也不要只因为它出现在 `WHERE` 里就一定建索引。要看它和其他条件、排序、分页组合后的实际查询价值。

---

### 本章小结

这一章我们从查询性能角度认识了索引。

你需要重点掌握：

- 索引是数据库为字段额外建立的查找结构。
    
- 索引可以提升查询速度，但不会改变表中数据本身。
    
- 主键和唯一约束通常会自动带来索引。
    
- 经常用于 `WHERE`、`JOIN`、`ORDER BY` 的字段适合考虑索引。
    
- 外键字段不一定自动有索引，常常需要根据查询手动创建。
    
- 复合索引要根据真实查询设计，字段顺序很重要。
    
- 索引会占用存储空间。
    
- 索引会增加插入、更新、删除的维护成本。
    
- 索引不是越多越好。
    
- 建了索引不代表查询一定会使用。
    
- 小表查询使用顺序扫描不一定是坏事。
    
- `EXPLAIN` 可以查看执行计划。
    
- `EXPLAIN ANALYZE` 会实际执行 SQL，要谨慎用于写操作。
    

到这里，我们已经知道索引为什么能让一些查询变快，也知道了索引设计不能靠猜。

下一章会继续深入查询执行计划。我们会进一步学习如何看懂 `EXPLAIN` 和 `EXPLAIN ANALYZE` 的输出，理解 `Seq Scan`、`Index Scan`、成本估算、实际耗时等信息。这样你就不只是“知道要建索引”，而是能初步判断：数据库到底有没有用上索引，慢查询可能慢在哪里。
## 第 11 章 查询执行计划入门：看懂 PostgreSQL 是如何执行 SQL 的

上一章我们学习了索引，知道索引可以帮助数据库更快地定位数据。

但仅仅知道“建索引可能会变快”还不够。真实开发中，我们更关心这些问题：

- 这条 SQL 到底有没有用上索引？
    
- 为什么我建了索引，查询还是很慢？
    
- 数据库是在扫描整张表，还是通过索引定位？
    
- 排序、分页、关联查询到底消耗在哪里？
    
- `EXPLAIN` 输出里的 `Seq Scan`、`Index Scan`、`cost` 是什么意思？
    

这一章就来解决这些问题。

执行计划可以理解为 PostgreSQL 在执行 SQL 前做出的“行动路线图”。它告诉我们：数据库准备怎么查、怎么过滤、怎么排序、怎么关联，以及大概会花多少成本。

---

### 为什么需要看执行计划

很多初学者优化 SQL 时，容易靠猜：

```text
这个查询慢，给字段加个索引吧。

加了索引还慢，那再加一个索引吧。

还是慢，那是不是 PostgreSQL 不行？
```

这种方式很危险。

数据库查询慢，原因可能很多：

- 没有合适索引
    
- 索引建了但没被使用
    
- 查询返回的数据太多
    
- 排序消耗很大
    
- `JOIN` 关联方式不合适
    
- 统计信息不准确
    
- 条件选择性太低
    
- 分页 `OFFSET` 太大
    
- 表本身太小，顺序扫描反而更合适
    

所以优化 SQL 前，最好先看执行计划。

例如我们有这样一条查询：

```sql
SELECT id, title, created_at
FROM posts
WHERE author_id = 1
ORDER BY created_at DESC
LIMIT 10;
```

这段 SQL 在做什么：

它查询作者 ID 为 1 的最新 10 篇文章。

关键逻辑是什么：

`WHERE author_id = 1` 先筛选某个作者的文章。

`ORDER BY created_at DESC` 按创建时间倒序排序。

`LIMIT 10` 只返回前 10 条。

为什么这样写：

这是作者主页或个人文章列表中非常常见的查询。

运行结果或预期现象：

如果作者 ID 为 1 的用户写过文章，会返回最多 10 篇最新文章。

初学者容易犯什么错：

看到 SQL 里有 `WHERE author_id = 1`，就以为数据库一定会快速找到数据。实际上，要看有没有合适索引，以及数据库是否选择使用它。

我们可以用 `EXPLAIN` 查看执行计划：

```sql
EXPLAIN
SELECT id, title, created_at
FROM posts
WHERE author_id = 1
ORDER BY created_at DESC
LIMIT 10;
```

这段 SQL 在做什么：

它让 PostgreSQL 展示这条查询的执行计划，但不真正返回查询结果。

关键逻辑是什么：

`EXPLAIN` 会告诉我们数据库准备用什么方式执行这条 SQL，比如顺序扫描、索引扫描、排序、限制返回行数等。

为什么这样写：

我们想确认数据库是否使用了合适的执行方式，而不是凭感觉判断。

运行结果或预期现象：

你可能会看到类似：

```text
Limit
  ->  Sort
        Sort Key: created_at DESC
        ->  Seq Scan on posts
              Filter: (author_id = 1)
```

这表示数据库先扫描 `posts` 表，再过滤 `author_id = 1`，然后排序，最后取前 10 条。

初学者容易犯什么错：

不要只看 SQL 能不能返回结果，还要看它是怎么返回的。小数据量下慢查询问题不明显，大数据量下执行方式就会非常关键。

---

### EXPLAIN 与 EXPLAIN ANALYZE

PostgreSQL 中最常用的两个分析命令是：

|命令|作用|是否真正执行 SQL|
|---|---|---|
|`EXPLAIN`|查看预计执行计划|通常不真正执行|
|`EXPLAIN ANALYZE`|查看实际执行计划和真实耗时|会真正执行|

先看 `EXPLAIN`：

```sql
EXPLAIN
SELECT id, username, email
FROM app_users
WHERE email = 'alice@example.com';
```

这段 SQL 在做什么：

它查看“按邮箱查询用户”这条 SQL 的预计执行计划。

关键逻辑是什么：

`EXPLAIN` 会让 PostgreSQL 估算这条 SQL 可能如何执行，例如是否使用索引、预计扫描多少行、预计成本是多少。

为什么这样写：

按邮箱查用户是高频查询。如果 `email` 有唯一约束，通常会有对应索引。我们可以通过执行计划确认数据库是否打算使用这个索引。

运行结果或预期现象：

你可能看到类似：

```text
Index Scan using app_users_email_key on app_users
  Index Cond: (email = 'alice@example.com'::text)
```

这表示数据库计划使用 `app_users_email_key` 这个索引查找用户。

初学者容易犯什么错：

`EXPLAIN` 看到的是“预计计划”，不是实际运行耗时。它基于数据库统计信息做估算，通常很有参考价值，但不等于真实执行结果。

再看 `EXPLAIN ANALYZE`：

```sql
EXPLAIN ANALYZE
SELECT id, username, email
FROM app_users
WHERE email = 'alice@example.com';
```

这段 SQL 在做什么：

它实际执行这条查询，并展示真实执行计划和耗时。

关键逻辑是什么：

`ANALYZE` 会让 PostgreSQL 运行 SQL，然后输出实际耗时、实际返回行数、循环次数等信息。

为什么这样写：

当你想知道 SQL 实际花了多久、实际扫描了多少行时，需要使用 `EXPLAIN ANALYZE`。

运行结果或预期现象：

你可能看到类似：

```text
Index Scan using app_users_email_key on app_users
  Index Cond: (email = 'alice@example.com'::text)
Planning Time: 0.100 ms
Execution Time: 0.050 ms
```

初学者容易犯什么错：

`EXPLAIN ANALYZE` 会真的执行 SQL。对于 `SELECT` 通常比较安全，但对于 `UPDATE`、`DELETE`、`INSERT`，它会真的修改数据。

错误风险示例：

```sql
EXPLAIN ANALYZE
DELETE FROM posts
WHERE published = FALSE;
```

这段 SQL 在做什么：

它会分析并实际执行删除未发布文章的操作。

关键逻辑是什么：

`EXPLAIN ANALYZE` 不只是展示计划，它会真实运行这条 `DELETE`。

为什么这是危险写法：

如果你只是想看删除计划，但没有事务保护，这条 SQL 会真的删除数据。

运行结果或预期现象：

未发布文章会被删除，并返回执行计划。

初学者容易犯什么错：

把 `EXPLAIN ANALYZE` 当成“安全预览”。它不是预览，写操作会真的执行。

如果必须分析写操作，可以在事务中手动回滚：

```sql
BEGIN;

EXPLAIN ANALYZE
UPDATE posts
SET published = TRUE
WHERE id = 4;

ROLLBACK;
```

这段 SQL 在做什么：

它在事务中实际执行一次更新并分析执行计划，最后用 `ROLLBACK` 撤销修改。

关键逻辑是什么：

`BEGIN` 开启事务。

`EXPLAIN ANALYZE UPDATE` 实际执行更新并输出计划。

`ROLLBACK` 撤销本事务中的修改。

为什么这样写：

这样可以观察真实执行情况，同时避免把测试更新永久提交。

运行结果或预期现象：

你会看到更新语句的实际执行计划，但最终数据不会被修改。

初学者容易犯什么错：

忘记 `ROLLBACK`，或者在中间执行了 `COMMIT`。一旦提交，普通回滚就不能撤销已经提交的数据。

---

### 常见执行计划节点：Seq Scan、Index Scan、Bitmap Scan

执行计划里最常见的内容之一是扫描方式。

扫描方式回答的是：**PostgreSQL 准备怎样从表里找到数据。**

常见节点有：

|节点|含义|直观理解|
|---|---|---|
|`Seq Scan`|顺序扫描|从头到尾扫描表|
|`Index Scan`|索引扫描|先查索引，再访问表|
|`Index Only Scan`|仅索引扫描|尽量只读索引就返回结果|
|`Bitmap Index Scan`|位图索引扫描|先用索引找出一批位置|
|`Bitmap Heap Scan`|位图堆扫描|再根据位置批量访问表数据|

**Seq Scan**

```sql
EXPLAIN
SELECT id, title
FROM posts
WHERE title = 'PostgreSQL 入门笔记';
```

这段 SQL 在做什么：

它查看按文章标题查询文章的执行计划。

关键逻辑是什么：

如果 `title` 字段没有合适索引，数据库可能选择顺序扫描 `posts` 表。

为什么这样写：

标题查询可以帮助我们观察没有索引时的扫描方式。

运行结果或预期现象：

可能看到：

```text
Seq Scan on posts
  Filter: (title = 'PostgreSQL 入门笔记'::text)
```

这表示 PostgreSQL 会扫描 `posts` 表中的行，并用 `Filter` 判断标题是否匹配。

初学者容易犯什么错：

看到 `Seq Scan` 不一定代表有问题。如果表很小，顺序扫描可能是最快、最简单的方式。只有在大表、高频查询、返回少量数据时，才更需要关注是否可以优化。

**Index Scan**

如果我们给 `posts.author_id` 建了索引：

```sql
CREATE INDEX idx_posts_author_id
ON posts (author_id);
```

这段 SQL 在做什么：

它在 `posts` 表的 `author_id` 字段上创建索引。

关键逻辑是什么：

这个索引用于帮助数据库快速查找某个作者的文章。

为什么这样写：

`author_id` 是文章表中的外键字段，经常用于查询某个作者的文章。

运行结果或预期现象：

执行成功后会看到：

```text
CREATE INDEX
```

初学者容易犯什么错：

如果索引已经存在，再次创建同名索引会报错。学习环境中可以先用 `\d posts` 查看已有索引。

再看查询计划：

```sql
EXPLAIN
SELECT id, title
FROM posts
WHERE author_id = 1;
```

这段 SQL 在做什么：

它查看按作者 ID 查询文章的执行计划。

关键逻辑是什么：

如果表数据量较大，并且 `author_id` 索引有价值，数据库可能选择 `Index Scan`。

为什么这样写：

我们想确认 `idx_posts_author_id` 是否可能被用于作者文章查询。

运行结果或预期现象：

可能看到：

```text
Index Scan using idx_posts_author_id on posts
  Index Cond: (author_id = 1)
```

这表示数据库使用 `idx_posts_author_id` 索引定位 `author_id = 1` 的文章。

初学者容易犯什么错：

不要以为只要索引存在就一定使用。小表、低选择性条件、统计信息等都会影响优化器选择。

**Index Only Scan**

有时查询只需要索引中已经包含的字段，数据库可能使用 `Index Only Scan`。

例如有一个索引：

```sql
CREATE INDEX idx_posts_author_id_created_at
ON posts (author_id, created_at DESC);
```

这段 SQL 在做什么：

它创建一个包含 `author_id` 和 `created_at` 的复合索引。

关键逻辑是什么：

索引中保存了作者 ID 和创建时间信息。

为什么这样写：

这个索引适合支持“按作者查文章，并按创建时间排序”的查询。

运行结果或预期现象：

索引创建成功后会看到：

```text
CREATE INDEX
```

初学者容易犯什么错：

这个索引不包含 `title` 字段。如果查询需要返回 `title`，数据库通常还需要访问表数据。

如果查询只涉及索引中的字段：

```sql
EXPLAIN
SELECT author_id, created_at
FROM posts
WHERE author_id = 1
ORDER BY created_at DESC;
```

这段 SQL 在做什么：

它查询作者 ID 和文章创建时间，且这两个字段都在复合索引中。

关键逻辑是什么：

理论上，数据库有机会只通过索引获取需要的信息。

为什么这样写：

这可以帮助理解 `Index Only Scan` 的使用场景。

运行结果或预期现象：

在合适条件下，你可能看到：

```text
Index Only Scan using idx_posts_author_id_created_at on posts
```

初学者容易犯什么错：

`Index Only Scan` 不一定每次都出现。PostgreSQL 还需要判断可见性等信息，有时仍然需要访问表。初学阶段只需要知道：当查询字段都在索引中时，数据库可能减少访问表数据的成本。

**Bitmap Index Scan 和 Bitmap Heap Scan**

当查询匹配多行数据时，PostgreSQL 有时会使用 Bitmap 扫描。

```sql
EXPLAIN
SELECT id, title, created_at
FROM posts
WHERE author_id = 1;
```

这段 SQL 在做什么：

它查看按作者 ID 查询文章的执行计划。

关键逻辑是什么：

如果匹配的数据不是特别少，也不是特别多，PostgreSQL 可能先通过索引找出匹配行的位置，再批量访问表。

为什么这样写：

这种方式在某些场景下比逐条索引扫描更合适。

运行结果或预期现象：

你可能看到类似：

```text
Bitmap Heap Scan on posts
  Recheck Cond: (author_id = 1)
  ->  Bitmap Index Scan on idx_posts_author_id
        Index Cond: (author_id = 1)
```

初学者容易犯什么错：

看到 `Bitmap` 不要紧张。它不是错误，而是 PostgreSQL 选择的一种执行方式。初学阶段先理解为“先通过索引批量找位置，再回表取数据”。

---

### Filter 与 Index Cond 的区别

执行计划中常见两个关键词：

|关键词|含义|
|---|---|
|`Index Cond`|可以用于索引定位的条件|
|`Filter`|扫描后再过滤的条件|

看一个示例：

```sql
EXPLAIN
SELECT id, title, published
FROM posts
WHERE author_id = 1
  AND published = TRUE;
```

这段 SQL 在做什么：

它查询作者 ID 为 1 且已发布的文章。

关键逻辑是什么：

查询条件有两个：`author_id = 1` 和 `published = TRUE`。

为什么这样写：

这是常见业务查询：查询某个作者已经发布的文章。

运行结果或预期现象：

如果只有 `author_id` 索引，执行计划可能类似：

```text
Index Scan using idx_posts_author_id on posts
  Index Cond: (author_id = 1)
  Filter: (published = true)
```

这表示：

```text
author_id = 1 用于索引定位

published = TRUE 是拿到候选行后再过滤
```

初学者容易犯什么错：

看到用了索引就以为所有条件都被索引优化了。实际上，有些条件可能只是后置过滤。要注意 `Index Cond` 和 `Filter` 的区别。

如果我们创建复合索引：

```sql
CREATE INDEX idx_posts_author_id_published
ON posts (author_id, published);
```

这段 SQL 在做什么：

它创建一个包含 `author_id` 和 `published` 的复合索引。

关键逻辑是什么：

这个索引可能同时服务作者筛选和发布状态筛选。

为什么这样写：

如果“按作者 + 发布状态”是高频查询，复合索引可能比单列索引更贴合查询。

运行结果或预期现象：

执行成功后会看到：

```text
CREATE INDEX
```

初学者容易犯什么错：

不要为了每一种条件组合都建一个复合索引。复合索引应该服务高频、重要、数据量大的查询。

再次查看计划：

```sql
EXPLAIN
SELECT id, title, published
FROM posts
WHERE author_id = 1
  AND published = TRUE;
```

可能看到：

```text
Index Scan using idx_posts_author_id_published on posts
  Index Cond: ((author_id = 1) AND (published = true))
```

这表示两个条件都可能参与索引定位。

初学者容易犯什么错：

不要只看有没有 `Index Scan`，还要看 `Index Cond` 中到底包含哪些条件。

---

### Sort：排序可能很耗时

执行计划中如果出现 `Sort`，说明数据库需要对结果排序。

例如：

```sql
EXPLAIN
SELECT id, title, created_at
FROM posts
WHERE published = TRUE
ORDER BY created_at DESC;
```

这段 SQL 在做什么：

它查询已发布文章，并按创建时间倒序排序。

关键逻辑是什么：

`WHERE published = TRUE` 筛选文章。

`ORDER BY created_at DESC` 要求结果按时间排序。

为什么这样写：

文章列表页通常按最新时间展示。

运行结果或预期现象：

如果没有合适索引，计划可能类似：

```text
Sort
  Sort Key: created_at DESC
  ->  Seq Scan on posts
        Filter: (published = true)
```

这表示数据库先扫描并过滤文章，再单独排序。

初学者容易犯什么错：

很多人只关注 `WHERE` 是否用索引，忽略了 `ORDER BY` 也可能消耗大量资源。数据量大时，排序可能非常贵。

可以创建一个更贴近查询的复合索引：

```sql
CREATE INDEX idx_posts_published_created_at
ON posts (published, created_at DESC);
```

这段 SQL 在做什么：

它创建一个按发布状态和创建时间组织的索引。

关键逻辑是什么：

`published` 用于筛选，`created_at DESC` 用于支持倒序返回。

为什么这样写：

如果查询经常是“已发布文章 + 最新排序 + 分页”，这个索引可能减少额外排序成本。

运行结果或预期现象：

执行计划可能变成使用索引扫描，而不再出现单独的 `Sort` 节点。

初学者容易犯什么错：

不要只为排序字段单独建索引，也不要只为筛选字段单独建索引。很多列表查询需要同时考虑筛选、排序和分页。

---

### Limit：LIMIT 不等于一定快

`LIMIT` 可以限制返回行数，但它不一定能让查询变得很快。

例如：

```sql
EXPLAIN
SELECT id, title, created_at
FROM posts
WHERE published = TRUE
ORDER BY created_at DESC
LIMIT 10;
```

这段 SQL 在做什么：

它查看“查询最新 10 篇已发布文章”的执行计划。

关键逻辑是什么：

`LIMIT 10` 只返回 10 条结果。

为什么这样写：

这是首页文章列表常见需求。

运行结果或预期现象：

如果有合适索引，例如 `(published, created_at DESC)`，数据库可能很快拿到前 10 条。

初学者容易犯什么错：

以为加了 `LIMIT 10` 就一定只处理 10 行。实际上，如果没有合适索引，数据库可能需要先扫描大量已发布文章并排序，然后才能取前 10 条。

没有合适索引时，计划可能是：

```text
Limit
  ->  Sort
        Sort Key: created_at DESC
        ->  Seq Scan on posts
              Filter: (published = true)
```

这表示：

```text
先扫描
再过滤
再排序
最后取 10 条
```

有合适索引时，可能是：

```text
Limit
  ->  Index Scan using idx_posts_published_created_at on posts
        Index Cond: (published = true)
```

这表示数据库可以沿着索引顺序更快地找到前 10 条。

初学者容易犯什么错：

分页查询中，`LIMIT` 和索引要配合使用。只写 `LIMIT` 不代表数据库处理的数据少。

---

### Nested Loop：理解关联查询中的循环

多表查询时，经常会看到 `Nested Loop`。

例如：

```sql
EXPLAIN
SELECT
    p.id,
    p.title,
    u.username
FROM posts AS p
INNER JOIN app_users AS u
    ON p.author_id = u.id
WHERE p.published = TRUE;
```

这段 SQL 在做什么：

它查询已发布文章，并带出作者用户名。

关键逻辑是什么：

`posts` 表和 `app_users` 表通过 `p.author_id = u.id` 关联。

为什么这样写：

文章列表通常需要显示标题和作者信息。

运行结果或预期现象：

执行计划可能出现：

```text
Nested Loop
  ->  Seq Scan on posts p
        Filter: (published = true)
  ->  Index Scan using app_users_pkey on app_users u
        Index Cond: (id = p.author_id)
```

这可以直观理解为：

```text
先找出符合条件的文章

对于每一篇文章，再根据 author_id 去用户表查作者
```

初学者容易犯什么错：

看到 `Nested Loop` 不一定代表坏。对于小结果集，嵌套循环可能很高效。问题通常出现在外层数据量很大、内层又没有合适索引时。

如果内层关联字段有索引，比如 `app_users.id` 是主键，那么每次查作者通常很快。

但如果关联条件写在没有索引的字段上，或者外层结果非常大，`Nested Loop` 可能会很慢。

---

### Hash Join 和 Merge Join 的简单认识

除了 `Nested Loop`，关联查询中还可能看到 `Hash Join` 和 `Merge Join`。

初学阶段不用深入算法，只要先理解它们的大概含义。

**Hash Join**

Hash Join 常见于两边数据量较大、等值连接的场景。

```sql
EXPLAIN
SELECT
    p.id,
    p.title,
    u.username
FROM posts AS p
INNER JOIN app_users AS u
    ON p.author_id = u.id;
```

这段 SQL 在做什么：

它查询所有文章和对应作者用户名。

关键逻辑是什么：

文章表和用户表通过作者 ID 关联。

为什么这样写：

这是最基础的文章作者关联查询。

运行结果或预期现象：

在某些数据量和成本估算下，计划可能出现：

```text
Hash Join
  Hash Cond: (p.author_id = u.id)
```

这可以粗略理解为：

```text
先把其中一张表构造成便于查找的哈希结构

再用另一张表的数据去匹配
```

初学者容易犯什么错：

不要看到不是 `Index Scan` 就认为一定不好。数据库会根据成本选择不同关联算法，`Hash Join` 在很多场景中是合理选择。

**Merge Join**

Merge Join 通常适用于两边数据已经按连接键排序，或者可以高效排序的场景。

执行计划中可能看到：

```text
Merge Join
  Merge Cond: (p.author_id = u.id)
```

可以粗略理解为：

```text
两边数据都按关联字段排好序

然后像合并两个有序列表一样匹配
```

初学阶段重点不在于记住每种 Join 算法细节，而是先能分辨：

|关联节点|粗略理解|
|---|---|
|`Nested Loop`|外层每一行去内层找匹配|
|`Hash Join`|先构建哈希表再匹配|
|`Merge Join`|两边有序后合并匹配|

真正优化时，要结合数据量、索引、过滤条件、执行时间一起判断。

---

### cost、rows、width 是什么意思

`EXPLAIN` 输出中经常有这样的内容：

```text
Seq Scan on posts  (cost=0.00..18.10 rows=3 width=48)
```

这里有三个常见字段：

|字段|含义|
|---|---|
|`cost`|估算成本|
|`rows`|预计返回行数|
|`width`|预计每行平均宽度，单位通常可理解为字节|

**cost**

`cost=0.00..18.10` 可以理解成：

```text
启动成本..总成本
```

启动成本是开始返回第一行前的大概成本。

总成本是完成整个节点的大概成本。

注意，`cost` 不是毫秒。它是 PostgreSQL 内部用于比较执行方案的相对成本单位。

初学阶段不要把 `cost=18.10` 理解成 18.10 毫秒。

**rows**

`rows=3` 表示 PostgreSQL 预计这个节点会返回 3 行。

如果预计行数和实际行数差距很大，优化器可能做出不理想的计划。

**width**

`width=48` 表示预计每行平均宽度约为 48 字节。

如果你 `SELECT *` 返回很多大字段，例如文章正文 `content`，行宽会更大，数据传输和处理成本也可能更高。

看一个对比：

```sql
EXPLAIN
SELECT id, title
FROM posts
WHERE published = TRUE;
```

这段 SQL 在做什么：

它查询已发布文章的 ID 和标题。

关键逻辑是什么：

只返回两个字段，结果行宽相对较小。

为什么这样写：

如果页面只需要标题，就不应该查询所有字段。

运行结果或预期现象：

执行计划中的 `width` 可能相对较小。

初学者容易犯什么错：

很多人习惯 `SELECT *`，导致返回了不需要的字段，尤其是 `content` 这种长文本字段。

对比：

```sql
EXPLAIN
SELECT *
FROM posts
WHERE published = TRUE;
```

这段 SQL 在做什么：

它查询已发布文章的所有字段。

关键逻辑是什么：

`*` 包括 `content` 等可能较大的字段。

为什么这样写可能不合适：

如果列表页只展示标题和时间，查出正文就是浪费。

运行结果或预期现象：

执行计划中的 `width` 可能更大。

初学者容易犯什么错：

不要把 `SELECT *` 当作默认写法。它适合临时调试，不适合所有生产查询。

---

### 实际时间与循环次数

`EXPLAIN ANALYZE` 会输出实际执行信息，例如：

```text
Index Scan using idx_posts_author_id on posts
  (cost=0.15..8.17 rows=1 width=48)
  (actual time=0.020..0.025 rows=2 loops=1)
```

重点看：

|字段|含义|
|---|---|
|`actual time`|实际耗时范围|
|`actual rows`|实际返回行数|
|`loops`|节点执行次数|

`actual time=0.020..0.025` 可以粗略理解为：

```text
从开始到返回第一行用了约 0.020 ms

到返回所有行用了约 0.025 ms
```

`rows=2` 表示实际返回 2 行。

`loops=1` 表示这个节点执行了 1 次。

在 `Nested Loop` 中，内层节点可能执行多次。

例如：

```text
Nested Loop
  -> Seq Scan on posts p
       (actual rows=100 loops=1)
  -> Index Scan on app_users u
       (actual rows=1 loops=100)
```

这可以理解为：

```text
外层找到了 100 篇文章

内层根据每篇文章的 author_id 去用户表查一次作者

所以内层执行了 100 次
```

初学者容易犯什么错：

只看单次耗时，不看 `loops`。如果一个节点单次很快，但执行了很多次，总成本也可能很高。

---

### 用执行计划定位慢查询的基本思路

初学阶段不需要一下子掌握所有优化技巧，可以先按一个简单顺序观察。

**第一步：看是不是扫描了太多数据**

如果看到：

```text
Seq Scan on large_table
```

并且表很大、过滤条件很明确，就要考虑是否缺少合适索引。

例如：

```sql
EXPLAIN ANALYZE
SELECT id, username, email
FROM app_users
WHERE email = 'alice@example.com';
```

这段 SQL 在做什么：

它查看按邮箱查询用户的实际执行计划。

关键逻辑是什么：

如果邮箱查询很频繁，且表很大，理想情况下应利用邮箱唯一索引。

为什么这样写：

登录场景对性能比较敏感，按邮箱查用户应该尽量稳定高效。

运行结果或预期现象：

如果使用索引，可能看到 `Index Scan`。

初学者容易犯什么错：

如果表只有几行，即使是 `Seq Scan` 也不用急着优化。优化要结合数据量和查询频率。

**第二步：看排序是否额外消耗**

如果看到：

```text
Sort
  Sort Key: created_at DESC
```

说明数据库做了排序。

如果排序数据很多，可以考虑查询是否需要合适的复合索引。

例如：

```sql
EXPLAIN ANALYZE
SELECT id, title, created_at
FROM posts
WHERE published = TRUE
ORDER BY created_at DESC
LIMIT 10;
```

这段 SQL 在做什么：

它查看首页最新文章查询的实际执行计划。

关键逻辑是什么：

这个查询同时包含筛选、排序和限制返回数量。

为什么这样写：

它非常适合观察索引是否同时服务 `WHERE` 和 `ORDER BY`。

运行结果或预期现象：

如果没有合适索引，可能出现 `Seq Scan + Sort + Limit`。

如果有 `(published, created_at DESC)` 索引，可能直接通过索引扫描拿到结果。

初学者容易犯什么错：

只给 `published` 建索引，却忽略 `created_at DESC` 排序。列表查询要同时考虑筛选和排序。

**第三步：看预计行数和实际行数差距**

如果 `EXPLAIN ANALYZE` 中估算行数和实际行数差距很大，例如：

```text
rows=10
actual rows=100000
```

说明 PostgreSQL 的估算可能不准确。

这可能和统计信息有关。

可以更新统计信息：

```sql
ANALYZE posts;
```

这段 SQL 在做什么：

它更新 `posts` 表的统计信息。

关键逻辑是什么：

PostgreSQL 的优化器依赖统计信息估算表中数据分布和返回行数。

为什么这样写：

如果表中数据变化很大，统计信息不准确，可能导致执行计划不理想。

运行结果或预期现象：

执行成功后会看到：

```text
ANALYZE
```

初学者容易犯什么错：

不要把 `ANALYZE` 和 `EXPLAIN ANALYZE` 混淆。`ANALYZE posts;` 是更新统计信息；`EXPLAIN ANALYZE SELECT ...` 是执行 SQL 并展示真实执行计划。

**第四步：看 JOIN 是否放大了数据量**

关联查询中，如果 `JOIN` 条件写错，结果可能突然变得非常大。

错误示例：

```sql
SELECT
    p.title,
    u.username
FROM posts AS p
INNER JOIN app_users AS u
    ON p.id = u.id;
```

这段 SQL 在做什么：

它试图关联文章和用户，但使用了错误条件 `p.id = u.id`。

关键逻辑是什么：

文章和用户的关系应该是 `p.author_id = u.id`，不是文章 ID 等于用户 ID。

为什么这是错误写法：

即使数字偶然相同，也不代表文章和用户有关联。错误条件会导致结果错误，也可能影响执行计划。

运行结果或预期现象：

可能返回看似合理但实际错误的数据。

初学者容易犯什么错：

多表都有 `id` 字段时，容易误把 `id = id` 当成关联条件。一定要从业务关系出发写 `ON` 条件。

正确写法：

```sql
SELECT
    p.title,
    u.username
FROM posts AS p
INNER JOIN app_users AS u
    ON p.author_id = u.id;
```

这段 SQL 在做什么：

它通过文章作者 ID 和用户 ID 正确关联文章与作者。

关键逻辑是什么：

`p.author_id` 是外键，引用 `u.id`。

为什么这样写：

这是文章和用户之间真实的关系。

运行结果或预期现象：

每篇文章会显示正确作者。

初学者容易犯什么错：

不要只看 SQL 没报错就认为关联正确。错误的关联条件可能返回错误业务结果。

---

### 一个完整示例：优化作者文章列表查询

假设我们有一个常见需求：

```text
查询某个作者已发布的最新 10 篇文章
```

初始 SQL：

```sql
SELECT id, title, created_at
FROM posts
WHERE author_id = 1
  AND published = TRUE
ORDER BY created_at DESC
LIMIT 10;
```

这段 SQL 在做什么：

它查询作者 ID 为 1 的已发布文章，并按创建时间倒序取前 10 条。

关键逻辑是什么：

`author_id = 1` 筛选作者。

`published = TRUE` 筛选已发布文章。

`ORDER BY created_at DESC` 按时间倒序。

`LIMIT 10` 取最新 10 条。

为什么这样写：

这是作者主页文章列表中非常常见的查询。

运行结果或预期现象：

返回该作者最新的 10 篇已发布文章。

初学者容易犯什么错：

只看业务语义没问题，但不看执行方式。数据量大时，如果没有合适索引，这条 SQL 可能扫描和排序很多数据。

查看执行计划：

```sql
EXPLAIN
SELECT id, title, created_at
FROM posts
WHERE author_id = 1
  AND published = TRUE
ORDER BY created_at DESC
LIMIT 10;
```

可能看到：

```text
Limit
  ->  Sort
        Sort Key: created_at DESC
        ->  Seq Scan on posts
              Filter: ((published = true) AND (author_id = 1))
```

这表示：

```text
扫描 posts 表
过滤作者和发布状态
排序
取前 10 条
```

如果 `posts` 很大，这可能会慢。

可以创建一个贴合查询的复合索引：

```sql
CREATE INDEX idx_posts_author_published_created_at
ON posts (author_id, published, created_at DESC);
```

这段 SQL 在做什么：

它创建一个包含作者 ID、发布状态和创建时间的复合索引。

关键逻辑是什么：

`author_id` 用于筛选作者。

`published` 用于筛选发布状态。

`created_at DESC` 用于支持倒序排序。

为什么这样写：

这个索引的字段顺序贴合查询条件和排序方式，可能帮助数据库更快地找到目标数据，并减少额外排序。

运行结果或预期现象：

执行成功后会看到：

```text
CREATE INDEX
```

初学者容易犯什么错：

不要看到一个查询就立即建索引。真实项目中要看这个查询是否高频、数据量是否大、已有索引是否已经覆盖类似需求。

再次查看执行计划：

```sql
EXPLAIN
SELECT id, title, created_at
FROM posts
WHERE author_id = 1
  AND published = TRUE
ORDER BY created_at DESC
LIMIT 10;
```

可能看到：

```text
Limit
  ->  Index Scan using idx_posts_author_published_created_at on posts
        Index Cond: ((author_id = 1) AND (published = true))
```

这表示数据库可能通过复合索引查找符合条件的数据，并利用索引中的时间顺序更快返回前 10 条。

初学者容易犯什么错：

执行计划不是永远固定的。数据量、数据分布、统计信息变化后，PostgreSQL 可能选择不同计划。优化不是一次性动作，而是需要观察和验证。

---

### 本章小结

这一章我们学习了 PostgreSQL 查询执行计划的入门知识。

你需要重点掌握：

- 执行计划是数据库执行 SQL 的路线图。
    
- `EXPLAIN` 查看预计执行计划。
    
- `EXPLAIN ANALYZE` 会真实执行 SQL 并显示实际耗时。
    
- 对写操作使用 `EXPLAIN ANALYZE` 要非常谨慎。
    
- `Seq Scan` 表示顺序扫描。
    
- `Index Scan` 表示使用索引扫描。
    
- `Index Only Scan` 表示尽量只通过索引返回结果。
    
- `Bitmap Index Scan` 和 `Bitmap Heap Scan` 常用于批量匹配场景。
    
- `Index Cond` 是参与索引定位的条件。
    
- `Filter` 是扫描后继续过滤的条件。
    
- `Sort` 表示数据库需要额外排序。
    
- `LIMIT` 不代表数据库一定只处理少量数据。
    
- `Nested Loop`、`Hash Join`、`Merge Join` 是常见关联方式。
    
- `cost` 是估算成本，不是毫秒。
    
- `rows` 是预计返回行数。
    
- `width` 是预计行宽。
    
- `actual time`、`actual rows`、`loops` 是 `EXPLAIN ANALYZE` 中的重要真实执行信息。
    
- 优化 SQL 要先看执行计划，再决定是否加索引或改写查询。
    

到这里，我们已经从“会写查询”进一步走向了“能观察查询是如何执行的”。

下一章会从性能分析回到开发实践，学习视图、函数与触发器。它们可以把常用查询、重复逻辑或自动化规则沉淀到数据库中，让 PostgreSQL 不只是保存数据，还能承担一部分结构化逻辑。
## 第 12 章 视图、函数与触发器：把常用逻辑沉淀到数据库中

前面几章我们已经学会了很多核心能力：

- 用表保存结构化数据
    
- 用约束保护数据质量
    
- 用 `JOIN` 关联多张表
    
- 用聚合查询做统计
    
- 用事务保证一组操作的一致性
    
- 用索引和执行计划分析查询性能
    

到这里，你已经能写出不少真实项目中的 SQL。

但随着项目变复杂，会出现新的问题：

- 某些查询很常用，每次都要重复写一大段 `JOIN`
    
- 某些统计逻辑经常被复用
    
- 某些字段每次更新时都要自动维护，比如 `updated_at`
    
- 某些操作需要自动记录日志
    
- 有些规则不只应该靠后端代码记住，也希望数据库层能帮忙执行
    

这一章要介绍 PostgreSQL 中三个常见能力：

- 视图：把常用查询封装成一个“虚拟表”
    
- 函数：把可复用逻辑封装成数据库函数
    
- 触发器：在数据发生变化时自动执行某些逻辑
    

这章的重点不是鼓励你把所有业务逻辑都塞进数据库，而是理解：**PostgreSQL 不只是存数据和查数据，也可以帮助我们沉淀一部分稳定、通用、靠近数据本身的逻辑。**

---

### 视图是什么，适合解决什么问题

视图可以理解为一条被保存下来的查询。

它看起来像一张表，但它本身通常不直接保存数据，而是基于已有表动态查询出来。

假设我们经常需要查询“已发布文章 + 作者信息”：

```sql
SELECT
    p.id AS post_id,
    p.title,
    p.content,
    p.created_at,
    u.id AS author_id,
    u.username AS author_username,
    u.display_name AS author_display_name
FROM posts AS p
INNER JOIN app_users AS u
    ON p.author_id = u.id
WHERE p.published = TRUE;
```

这段 SQL 在做什么：

它查询已发布文章，并关联 `app_users` 表取出作者信息。

关键逻辑是什么：

`posts` 表保存文章数据。

`app_users` 表保存用户数据。

`p.author_id = u.id` 是文章和作者之间的关联关系。

`WHERE p.published = TRUE` 表示只查询已发布文章。

为什么这样写：

文章列表页、文章详情页、后台内容管理中，经常需要同时显示文章信息和作者信息。如果每次都重复写这段 `JOIN`，代码会变得冗长，也容易出现字段别名不一致的问题。

运行结果或预期现象：

结果中会包含已发布文章的标题、正文、创建时间，以及作者 ID、用户名和展示名称。

初学者容易犯什么错：

看到查询变长后，有些人会选择把作者用户名、展示名称重复保存到文章表里。这样短期查询简单，但用户改名后历史文章中的作者信息可能不一致。更合理的方式是保留关系，通过查询或视图组合数据。

可以把这条查询创建成视图：

```sql
CREATE VIEW published_posts_view AS
SELECT
    p.id AS post_id,
    p.title,
    p.content,
    p.created_at,
    u.id AS author_id,
    u.username AS author_username,
    u.display_name AS author_display_name
FROM posts AS p
INNER JOIN app_users AS u
    ON p.author_id = u.id
WHERE p.published = TRUE;
```

这段 SQL 在做什么：

它创建了一个名为 `published_posts_view` 的视图，用来表示“已发布文章及其作者信息”。

关键逻辑是什么：

`CREATE VIEW published_posts_view AS` 表示把后面的查询保存为一个视图。

后面的 `SELECT` 仍然是普通查询，只是被封装起来了。

为什么这样写：

以后如果要查询已发布文章和作者信息，就不需要每次重复写完整的 `JOIN` 语句，可以直接查询视图。

运行结果或预期现象：

执行成功后会看到：

```text
CREATE VIEW
```

初学者容易犯什么错：

视图不是把查询结果复制一份保存下来。普通视图更像保存了一条查询规则。你查询视图时，PostgreSQL 会基于底层表重新计算结果。

---

### 查询和管理视图

视图创建好之后，可以像查询表一样查询它。

```sql
SELECT post_id, title, author_username, created_at
FROM published_posts_view
ORDER BY created_at DESC
LIMIT 10;
```

这段 SQL 在做什么：

它从 `published_posts_view` 视图中查询最新的 10 篇已发布文章。

关键逻辑是什么：

视图已经封装了“只查已发布文章”和“关联作者信息”的逻辑。

外层查询只需要关注返回哪些字段、如何排序、返回多少条。

为什么这样写：

这样可以让常用查询更简洁，也能让不同地方复用同一套查询定义，减少重复 SQL。

运行结果或预期现象：

你会看到最多 10 篇已发布文章，每篇文章包含文章 ID、标题、作者用户名和创建时间。

初学者容易犯什么错：

不要以为查询视图一定比查询原表更快。普通视图主要是简化 SQL 和统一逻辑，不等于自动缓存结果。如果底层查询本身很慢，查询视图也可能慢。

可以查看当前数据库中的视图：

```sql
\dv
```

这条命令在做什么：

它在 `psql` 中列出当前数据库可见的视图。

关键逻辑是什么：

`\dv` 是 `psql` 的元命令，不是标准 SQL。

为什么这样写：

当视图越来越多时，可以用它快速查看当前有哪些视图。

运行结果或预期现象：

你可能会看到类似：

```text
              List of relations
 Schema |        Name          | Type |  Owner
--------+----------------------+------ +----------
 public | published_posts_view | view | learn_pg
```

初学者容易犯什么错：

`\dv` 只能在 `psql` 中使用。如果你在某些图形化工具或后端代码里执行，可能不支持。

查看视图定义可以用：

```sql
\d+ published_posts_view
```

这条命令在做什么：

它查看 `published_posts_view` 视图的结构和定义信息。

关键逻辑是什么：

`\d+` 可以显示比 `\d` 更详细的信息，包括视图定义。

为什么这样写：

当你忘记视图里封装了哪些字段、关联了哪些表、过滤了哪些条件时，可以查看视图定义。

运行结果或预期现象：

你会看到视图字段以及底层查询定义。

初学者容易犯什么错：

同样，`\d+` 是 `psql` 元命令，不是普通 SQL。不要把它写进应用程序代码里。

如果想删除视图，可以使用：

```sql
DROP VIEW IF EXISTS published_posts_view;
```

这段 SQL 在做什么：

它删除名为 `published_posts_view` 的视图。如果视图不存在，也不会报错。

关键逻辑是什么：

`DROP VIEW` 删除视图定义。

`IF EXISTS` 避免视图不存在时报错。

为什么这样写：

在学习环境或迁移脚本中，可能需要重复创建视图。先删除旧视图可以避免名称冲突。

运行结果或预期现象：

如果视图存在，会看到：

```text
DROP VIEW
```

初学者容易犯什么错：

删除视图不会删除底层表中的数据。视图只是查询定义，`posts` 和 `app_users` 表仍然存在。

如果只是想修改视图定义，可以使用 `CREATE OR REPLACE VIEW`：

```sql
CREATE OR REPLACE VIEW published_posts_view AS
SELECT
    p.id AS post_id,
    p.title,
    p.created_at,
    u.id AS author_id,
    u.username AS author_username
FROM posts AS p
INNER JOIN app_users AS u
    ON p.author_id = u.id
WHERE p.published = TRUE;
```

这段 SQL 在做什么：

它创建或替换 `published_posts_view` 视图。

关键逻辑是什么：

如果视图不存在，就创建它。

如果视图已经存在，就用新的查询定义替换它。

为什么这样写：

当你想调整视图返回字段或查询逻辑时，`CREATE OR REPLACE VIEW` 比先删除再创建更方便。

运行结果或预期现象：

执行成功后会看到：

```text
CREATE VIEW
```

初学者容易犯什么错：

替换视图时要注意依赖关系。如果其他视图、函数或应用代码依赖这个视图的某些字段，删除或改名字段可能导致它们出错。

---

### 视图的适用场景与限制

视图适合这些场景：

|场景|示例|
|---|---|
|封装常用查询|已发布文章及作者信息|
|简化复杂 `JOIN`|订单、订单明细、商品、用户组合查询|
|统一字段别名|对外暴露更稳定的列名|
|隐藏部分字段|不把敏感字段暴露给某些查询|
|构建基础报表|每个作者文章数量、每个标签使用次数|

例如，可以创建一个作者文章统计视图：

```sql
CREATE OR REPLACE VIEW author_post_stats_view AS
SELECT
    u.id AS author_id,
    u.username,
    COUNT(p.id) AS post_count,
    COUNT(p.id) FILTER (WHERE p.published = TRUE) AS published_post_count
FROM app_users AS u
LEFT JOIN posts AS p
    ON u.id = p.author_id
GROUP BY u.id, u.username;
```

这段 SQL 在做什么：

它创建一个作者文章统计视图，用来显示每个用户写了多少篇文章，以及其中有多少篇已发布。

关键逻辑是什么：

`LEFT JOIN posts AS p ON u.id = p.author_id` 保留所有用户，即使某个用户没有文章。

`COUNT(p.id)` 统计该用户的全部文章数量。

`COUNT(p.id) FILTER (WHERE p.published = TRUE)` 只统计已发布文章数量。

`GROUP BY u.id, u.username` 按用户分组。

为什么这样写：

作者统计是一个很常见的报表类查询。封装成视图后，后续可以直接查询统计结果，而不用每次重写聚合逻辑。

运行结果或预期现象：

执行成功后会看到：

```text
CREATE VIEW
```

查询视图：

```sql
SELECT author_id, username, post_count, published_post_count
FROM author_post_stats_view
ORDER BY published_post_count DESC, author_id ASC;
```

这段 SQL 在做什么：

它查询每个作者的文章统计，并按已发布文章数量从多到少排序。

关键逻辑是什么：

统计逻辑已经在视图中封装，外层查询只负责排序和展示。

为什么这样写：

这样可以让报表查询更清晰，也方便后续多个页面复用同一个统计口径。

运行结果或预期现象：

你可能会看到类似：

```text
 author_id | username | post_count | published_post_count
-----------+----------+------------+----------------------
         1 | alice    |          2 |                    2
         2 | bob      |          1 |                    1
         4 | david    |          1 |                    0
```

初学者容易犯什么错：

这里的视图不是缓存表。每次查询视图时，底层聚合仍然需要执行。如果数据量很大、统计很复杂、查询很频繁，普通视图不一定能解决性能问题。

视图也有一些限制。

例如，有些视图可以更新，有些视图不适合更新。包含复杂 `JOIN`、聚合、分组的视图通常不应该被初学者当成可写表使用。

错误理解示例：

```sql
UPDATE author_post_stats_view
SET post_count = 100
WHERE author_id = 1;
```

这段 SQL 在做什么：

它试图直接修改统计视图中的 `post_count`。

关键逻辑是什么：

`post_count` 是通过 `COUNT(p.id)` 计算出来的聚合结果，并不是底层表中的真实字段。

为什么这是错误理解：

统计结果不能像普通字段一样直接修改。你应该修改底层数据，例如新增或删除文章，统计结果自然会变化。

运行结果或预期现象：

PostgreSQL 通常会拒绝这类更新。

初学者容易犯什么错：

把视图当成普通表来改。初学阶段建议把视图主要用于查询，不要急着通过视图写入数据。

---

### PostgreSQL 函数入门

函数可以把一段逻辑封装起来，之后通过函数名调用。

PostgreSQL 中可以创建数据库函数。函数可以用 SQL 写，也可以用 PL/pgSQL 写。

先从简单 SQL 函数开始。

假设我们经常需要统计某个作者的文章数量，可以写一个函数：

```sql
CREATE OR REPLACE FUNCTION count_posts_by_author(author_id_input BIGINT)
RETURNS BIGINT
LANGUAGE SQL
AS $$
    SELECT COUNT(*)
    FROM posts
    WHERE author_id = author_id_input;
$$;
```

这段 SQL 在做什么：

它创建一个名为 `count_posts_by_author` 的函数，用来统计某个作者写了多少篇文章。

关键逻辑是什么：

`author_id_input BIGINT` 是函数参数，表示传入作者 ID。

`RETURNS BIGINT` 表示函数返回一个大整数。

`LANGUAGE SQL` 表示函数体使用 SQL 编写。

`SELECT COUNT(*) FROM posts WHERE author_id = author_id_input` 是函数的实际查询逻辑。

为什么这样写：

如果某个统计逻辑经常被复用，可以封装成函数。以后只要传入作者 ID，就能得到文章数量。

运行结果或预期现象：

执行成功后会看到：

```text
CREATE FUNCTION
```

初学者容易犯什么错：

函数参数名不要和表字段名混淆。这里使用 `author_id_input`，是为了避免和 `posts.author_id` 产生理解上的冲突。

调用函数：

```sql
SELECT count_posts_by_author(1) AS post_count;
```

这段 SQL 在做什么：

它调用 `count_posts_by_author` 函数，查询作者 ID 为 1 的文章数量。

关键逻辑是什么：

`1` 会传给函数参数 `author_id_input`。

函数内部执行统计查询，并返回结果。

为什么这样写：

调用函数可以让外层 SQL 更简洁，尤其当逻辑较复杂或需要多处复用时。

运行结果或预期现象：

如果作者 ID 为 1 的用户有 2 篇文章，会返回：

```text
 post_count
------------
          2
```

初学者容易犯什么错：

函数返回的是结果值，不是表本身。调用方式要看函数返回类型。如果函数返回单个值，可以像普通表达式一样使用。

函数也可以用在查询中：

```sql
SELECT
    u.id,
    u.username,
    count_posts_by_author(u.id) AS post_count
FROM app_users AS u
ORDER BY u.id ASC;
```

这段 SQL 在做什么：

它查询所有用户，并为每个用户调用 `count_posts_by_author` 函数统计文章数量。

关键逻辑是什么：

每一行用户都会把 `u.id` 传给函数。

函数根据传入的用户 ID 查询文章数量。

为什么这样写：

这展示了函数可以和普通查询组合使用。

运行结果或预期现象：

每个用户会显示自己的文章数量。

初学者容易犯什么错：

这种写法虽然直观，但如果用户很多，函数可能被调用很多次，性能未必好。统计类需求通常也可以用 `LEFT JOIN + GROUP BY` 一次性完成。函数适合封装逻辑，但不代表一定更高效。

---

### 使用 PL/pgSQL 编写带流程控制的函数

SQL 函数适合简单查询。如果需要变量、条件判断、异常处理等，可以使用 PL/pgSQL。

例如，我们写一个发布文章的函数。

发布文章时，我们希望：

- 文章必须存在
    
- 只有未发布文章才需要发布
    
- 发布后写入操作日志
    
- 如果文章不存在，抛出错误
    

```sql
CREATE OR REPLACE FUNCTION publish_post(post_id_input BIGINT)
RETURNS VOID
LANGUAGE plpgsql
AS $$
DECLARE
    updated_count INTEGER;
BEGIN
    UPDATE posts
    SET published = TRUE
    WHERE id = post_id_input
      AND published = FALSE;

    GET DIAGNOSTICS updated_count = ROW_COUNT;

    IF updated_count = 0 THEN
        RAISE EXCEPTION 'Post % does not exist or is already published', post_id_input;
    END IF;

    INSERT INTO post_audit_logs (post_id, action, message)
    VALUES (post_id_input, 'publish', '文章已发布');
END;
$$;
```

这段 SQL 在做什么：

它创建一个 `publish_post` 函数，用来发布文章并写入日志。

关键逻辑是什么：

`post_id_input` 是传入的文章 ID。

`UPDATE posts ...` 只更新未发布的目标文章。

`GET DIAGNOSTICS updated_count = ROW_COUNT` 获取上一条 SQL 影响的行数。

如果 `updated_count = 0`，说明文章不存在或已经发布，于是抛出异常。

如果更新成功，就向 `post_audit_logs` 插入一条发布日志。

为什么这样写：

发布文章和写日志属于同一个业务动作。把它封装成函数后，可以减少后端重复 SQL，也能让数据库层保证这套操作流程一致。

运行结果或预期现象：

执行成功后会看到：

```text
CREATE FUNCTION
```

初学者容易犯什么错：

这类函数中涉及写操作和异常。如果在事务中调用，函数抛出异常会让事务进入错误状态，需要回滚。不要把异常当成普通返回值。

调用函数：

```sql
SELECT publish_post(4);
```

这段 SQL 在做什么：

它调用 `publish_post` 函数，尝试发布 ID 为 4 的文章。

关键逻辑是什么：

函数内部会修改 `posts` 表，并写入 `post_audit_logs` 表。

为什么这样写：

对调用者来说，只需要知道“发布文章”这个动作，不需要每次手写更新文章和插入日志的多条 SQL。

运行结果或预期现象：

如果文章 ID 为 4 且当前未发布，函数执行成功，文章会变成已发布，并生成一条日志。

如果文章不存在或已经发布，函数会抛出异常，类似：

```text
ERROR:  Post 4 does not exist or is already published
```

初学者容易犯什么错：

如果只是想测试函数，建议先查询文章状态：

```sql
SELECT id, title, published
FROM posts
WHERE id = 4;
```

这段 SQL 在做什么：

它查询 ID 为 4 的文章当前状态。

关键逻辑是什么：

确认文章是否存在，以及是否已经发布。

为什么这样写：

调用会修改数据的函数前，先确认目标数据，可以减少误操作。

运行结果或预期现象：

如果文章存在，会看到它的 `published` 状态。

初学者容易犯什么错：

不要在不了解当前数据状态的情况下反复调用写操作函数。第二次调用可能因为文章已经发布而报错。

---

### 触发器是什么

触发器可以理解为数据库中的“自动反应机制”。

当某张表发生特定操作时，比如：

- 插入数据
    
- 更新数据
    
- 删除数据
    

PostgreSQL 可以自动执行一个预先定义好的函数。

触发器通常由两部分组成：

|部分|作用|
|---|---|
|触发器函数|定义要自动执行什么逻辑|
|触发器|定义什么时候、在哪张表上执行这个函数|

常见用途包括：

- 自动维护 `updated_at`
    
- 自动写审计日志
    
- 自动检查复杂规则
    
- 自动同步派生数据
    

先看最常见的例子：自动更新 `updated_at`。

前面我们的 `app_users` 表有字段：

```text
updated_at
```

但现在它只是在插入时有默认值。更新用户数据时，它不会自动变化。

例如：

```sql
UPDATE app_users
SET display_name = 'Alice New Name'
WHERE username = 'alice';
```

这段 SQL 在做什么：

它把 Alice 的展示名称更新为 `Alice New Name`。

关键逻辑是什么：

这条 SQL 只修改了 `display_name` 字段，没有主动修改 `updated_at`。

为什么这样写有问题：

真实项目中，我们通常希望只要用户信息发生变化，`updated_at` 就自动更新为当前时间。如果每次都靠开发者手动写，很容易漏掉。

运行结果或预期现象：

执行成功后会看到：

```text
UPDATE 1
```

但 `updated_at` 可能不会自动变化。

初学者容易犯什么错：

以为字段有 `DEFAULT CURRENT_TIMESTAMP`，每次更新都会自动刷新。实际上，`DEFAULT` 只在插入时生效，不会在更新时自动执行。

---

### 用触发器自动维护 updated_at

先创建一个触发器函数：

```sql
CREATE OR REPLACE FUNCTION set_updated_at()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    NEW.updated_at = CURRENT_TIMESTAMP;
    RETURN NEW;
END;
$$;
```

这段 SQL 在做什么：

它创建一个名为 `set_updated_at` 的触发器函数，用来把即将写入的新行的 `updated_at` 设置为当前时间。

关键逻辑是什么：

`RETURNS TRIGGER` 表示这是触发器函数。

`NEW` 代表即将被插入或更新的新行数据。

`NEW.updated_at = CURRENT_TIMESTAMP` 修改新行中的 `updated_at` 字段。

`RETURN NEW` 表示把修改后的新行交还给 PostgreSQL 继续写入。

为什么这样写：

触发器函数可以在数据更新前自动修改某些字段。这里用它统一维护更新时间，避免每条 `UPDATE` 都手动写 `updated_at = CURRENT_TIMESTAMP`。

运行结果或预期现象：

执行成功后会看到：

```text
CREATE FUNCTION
```

初学者容易犯什么错：

触发器函数本身不会自动执行。创建函数之后，还必须把它绑定到具体表和具体操作上。

接着创建触发器：

```sql
CREATE TRIGGER trg_app_users_set_updated_at
BEFORE UPDATE ON app_users
FOR EACH ROW
EXECUTE FUNCTION set_updated_at();
```

这段 SQL 在做什么：

它在 `app_users` 表上创建一个触发器，每次更新用户行之前，自动执行 `set_updated_at()` 函数。

关键逻辑是什么：

`BEFORE UPDATE ON app_users` 表示在更新 `app_users` 表之前触发。

`FOR EACH ROW` 表示每更新一行，就执行一次触发器函数。

`EXECUTE FUNCTION set_updated_at()` 表示执行刚才创建的触发器函数。

为什么这样写：

我们希望每次用户信息更新时，数据库自动刷新该行的 `updated_at`。

运行结果或预期现象：

执行成功后会看到：

```text
CREATE TRIGGER
```

初学者容易犯什么错：

如果触发器已经存在，再次创建同名触发器会报错。可以先删除旧触发器，或使用不同名称。

测试触发器：

```sql
UPDATE app_users
SET display_name = 'Alice Updated'
WHERE username = 'alice';
```

这段 SQL 在做什么：

它更新 Alice 的展示名称。

关键逻辑是什么：

因为 `app_users` 表上有 `BEFORE UPDATE` 触发器，所以在更新写入前，`set_updated_at()` 会自动执行，把 `updated_at` 改成当前时间。

为什么这样写：

这可以验证触发器是否生效。

运行结果或预期现象：

如果 Alice 存在，会看到：

```text
UPDATE 1
```

再查询：

```sql
SELECT username, display_name, updated_at
FROM app_users
WHERE username = 'alice';
```

这段 SQL 在做什么：

它查询 Alice 的展示名称和更新时间。

关键逻辑是什么：

通过查看 `updated_at` 是否变化，确认触发器是否自动工作。

为什么这样写：

触发器是自动执行的，不能只看 `UPDATE` 成功，还要查询结果验证字段是否被正确维护。

运行结果或预期现象：

你应该看到 `display_name` 已更新，`updated_at` 也变成了较新的时间。

初学者容易犯什么错：

如果更新语句没有真正影响任何行，例如用户名写错导致 `UPDATE 0`，触发器也不会对任何行执行。

---

### 用触发器记录文章更新日志

除了自动更新时间，触发器还可以用于审计日志。

前面我们创建过 `post_audit_logs` 表，用于记录文章操作。

现在我们希望：每次文章内容被更新时，自动写一条日志。

先创建触发器函数：

```sql
CREATE OR REPLACE FUNCTION log_post_update()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    INSERT INTO post_audit_logs (post_id, action, message)
    VALUES (NEW.id, 'update', '文章内容或状态被更新');

    RETURN NEW;
END;
$$;
```

这段 SQL 在做什么：

它创建一个触发器函数，每次文章被更新时，向 `post_audit_logs` 插入一条更新日志。

关键逻辑是什么：

`NEW.id` 表示更新后的文章 ID。

`INSERT INTO post_audit_logs ...` 写入日志。

`RETURN NEW` 表示继续使用更新后的新行。

为什么这样写：

审计日志靠开发者每次手动写很容易遗漏。触发器可以把“文章更新后自动写日志”变成数据库层规则。

运行结果或预期现象：

执行成功后会看到：

```text
CREATE FUNCTION
```

初学者容易犯什么错：

触发器函数里如果插入日志失败，原来的文章更新也可能失败，因为它们在同一个事务中。触发器逻辑要尽量简单可靠。

创建触发器：

```sql
CREATE TRIGGER trg_posts_log_update
AFTER UPDATE ON posts
FOR EACH ROW
EXECUTE FUNCTION log_post_update();
```

这段 SQL 在做什么：

它在 `posts` 表上创建一个更新后触发器。每次文章被更新后，自动执行 `log_post_update()`。

关键逻辑是什么：

`AFTER UPDATE ON posts` 表示在文章更新完成后触发。

`FOR EACH ROW` 表示每更新一行文章，就写一条日志。

为什么这样写：

更新日志应该在文章更新发生后记录，所以使用 `AFTER UPDATE`。

运行结果或预期现象：

执行成功后会看到：

```text
CREATE TRIGGER
```

初学者容易犯什么错：

如果一次 `UPDATE` 更新了 100 行，`FOR EACH ROW` 触发器会执行 100 次，写入 100 条日志。这是预期行为，但也可能带来性能成本。

测试触发器：

```sql
UPDATE posts
SET title = 'PostgreSQL 入门笔记：更新版'
WHERE id = 1;
```

这段 SQL 在做什么：

它更新 ID 为 1 的文章标题。

关键逻辑是什么：

文章更新成功后，`trg_posts_log_update` 触发器会自动执行，向 `post_audit_logs` 写入一条日志。

为什么这样写：

这是验证文章更新日志触发器是否生效的测试。

运行结果或预期现象：

如果文章 ID 为 1 存在，会看到：

```text
UPDATE 1
```

然后查询日志：

```sql
SELECT id, post_id, action, message, created_at
FROM post_audit_logs
WHERE post_id = 1
ORDER BY id DESC;
```

这段 SQL 在做什么：

它查询文章 ID 为 1 的操作日志，并按日志 ID 倒序排列。

关键逻辑是什么：

最新日志通常 ID 更大，所以 `ORDER BY id DESC` 可以让最新日志排在前面。

为什么这样写：

更新文章后查询日志，可以确认触发器是否自动插入了日志记录。

运行结果或预期现象：

你应该看到一条 `action = 'update'` 的日志，说明文章被更新过。

初学者容易犯什么错：

如果触发器函数中的 `action` 值不符合 `post_audit_logs` 表的 `CHECK` 约束，文章更新本身也会失败。这说明触发器里的写入逻辑同样受到表约束保护。

---

### BEFORE 和 AFTER 的区别

创建触发器时，经常会看到 `BEFORE` 和 `AFTER`。

|类型|含义|常见用途|
|---|---|---|
|`BEFORE`|在数据写入前执行|修改即将写入的数据、校验数据|
|`AFTER`|在数据写入后执行|写日志、通知、同步派生数据|

前面自动维护 `updated_at` 用的是：

```sql
BEFORE UPDATE ON app_users
```

因为我们要在真正写入前修改 `NEW.updated_at`。

写文章更新日志用的是：

```sql
AFTER UPDATE ON posts
```

因为我们希望文章已经更新成功后，再记录日志。

如果你只是想改写新行中的字段，通常用 `BEFORE`。

如果你想基于已经发生的变化记录日志，通常用 `AFTER`。

初学者容易犯什么错：

不要机械选择 `BEFORE` 或 `AFTER`。先想清楚：你是要在写入前修改数据，还是在写入后记录结果？

---

### 什么时候不应该把逻辑放进数据库

视图、函数和触发器很强大，但不是所有逻辑都适合放进数据库。

数据库层逻辑适合处理：

- 靠近数据本身的规则
    
- 稳定、通用、跨应用复用的逻辑
    
- 数据完整性保护
    
- 自动维护时间字段
    
- 简单审计日志
    
- 常用查询封装
    

不太适合处理：

- 复杂业务流程编排
    
- 依赖外部服务的逻辑
    
- 频繁变化的产品规则
    
- 需要调用 API、发邮件、发消息的逻辑
    
- 大量复杂分支的业务代码
    
- 需要完整测试框架和版本发布流程管理的逻辑
    

例如，不建议在触发器里做这种事情：

```text
用户注册后发送欢迎邮件
订单支付后调用第三方物流接口
文章发布后通知所有粉丝
```

这些逻辑更适合放在后端应用、消息队列或异步任务系统中。

原因是：

- 数据库不适合直接处理外部网络调用
    
- 外部服务失败可能影响数据库事务
    
- 复杂业务逻辑放在触发器里不容易调试
    
- 后端代码通常更容易测试、部署和监控
    

一个更合理的边界是：

|逻辑类型|更适合放在哪里|
|---|---|
|邮箱唯一|数据库唯一约束|
|用户更新时间|数据库触发器或应用层都可以|
|发布文章时写简单日志|数据库函数或应用层事务|
|发送通知|应用层或异步任务|
|复杂权限判断|通常应用层为主，数据库权限辅助|
|常用查询组合|视图|
|高频复杂报表|视图、物化视图或专门分析系统|

初学阶段可以先遵守一个简单原则：

**数据库负责保护数据和封装稳定的数据逻辑，应用程序负责组织业务流程和对外交互。**

---

### 视图、函数、触发器的常见排查方式

这些数据库对象一旦多起来，就需要知道如何查看和删除。

查看视图：

```sql
\dv
```

这条命令在做什么：

它列出当前数据库中的视图。

关键逻辑是什么：

`\dv` 是 `psql` 元命令，用于查看视图对象。

为什么这样写：

当你不确定视图是否创建成功时，可以用它检查。

运行结果或预期现象：

会显示视图名称、类型和所有者。

初学者容易犯什么错：

`\dv` 不是标准 SQL。它适合在 `psql` 中使用。

查看函数：

```sql
\df
```

这条命令在做什么：

它列出当前数据库中的函数。

关键逻辑是什么：

`\df` 是 `psql` 元命令，可以查看函数名称、参数和返回类型。

为什么这样写：

当你创建了多个函数后，可以用它确认函数是否存在，以及参数签名是什么。

运行结果或预期现象：

会显示函数列表。

初学者容易犯什么错：

PostgreSQL 函数可以重载，也就是同名函数可以有不同参数。删除函数时通常需要写清楚参数类型。

删除函数示例：

```sql
DROP FUNCTION IF EXISTS count_posts_by_author(BIGINT);
```

这段 SQL 在做什么：

它删除参数类型为 `BIGINT` 的 `count_posts_by_author` 函数。

关键逻辑是什么：

PostgreSQL 删除函数时，需要通过函数名和参数类型确定具体函数。

为什么这样写：

同名函数可能有多个不同参数版本，只写函数名可能无法唯一定位。

运行结果或预期现象：

如果函数存在，会看到：

```text
DROP FUNCTION
```

初学者容易犯什么错：

忘记写参数类型，或者参数类型写错，导致删除失败。

查看表上的触发器：

```sql
\d app_users
```

这条命令在做什么：

它查看 `app_users` 表结构，包括字段、索引、约束和触发器信息。

关键逻辑是什么：

如果表上有触发器，`\d 表名` 的输出中通常会显示触发器相关内容。

为什么这样写：

当你发现更新数据时某些字段自动变化，就可以查看表上是否有触发器。

运行结果或预期现象：

你可能会看到 `trg_app_users_set_updated_at` 触发器。

初学者容易犯什么错：

忘记触发器存在，导致觉得数据库“自动改了我的数据”。自动行为越多，越需要文档和命名清晰。

删除触发器：

```sql
DROP TRIGGER IF EXISTS trg_app_users_set_updated_at ON app_users;
```

这段 SQL 在做什么：

它删除 `app_users` 表上的 `trg_app_users_set_updated_at` 触发器。

关键逻辑是什么：

删除触发器时，不仅要写触发器名称，还要写它属于哪张表。

为什么这样写：

触发器是绑定在表上的对象，所以需要通过 `ON app_users` 指定目标表。

运行结果或预期现象：

如果触发器存在，会看到：

```text
DROP TRIGGER
```

初学者容易犯什么错：

删除触发器不会自动删除触发器函数。触发器和触发器函数是两个对象。

如果不再需要触发器函数，可以继续删除：

```sql
DROP FUNCTION IF EXISTS set_updated_at();
```

这段 SQL 在做什么：

它删除没有参数的 `set_updated_at` 函数。

关键逻辑是什么：

`set_updated_at()` 后面的括号表示函数参数列表为空。

为什么这样写：

如果触发器已经删除，且没有其他触发器使用这个函数，就可以删除函数。

运行结果或预期现象：

如果函数存在，会看到：

```text
DROP FUNCTION
```

初学者容易犯什么错：

如果还有触发器依赖这个函数，删除可能失败。应该先删除依赖它的触发器，再删除函数。

---

### 本章小结

这一章我们学习了 PostgreSQL 中非常实用的三类能力：视图、函数和触发器。

你需要重点掌握：

- 视图是保存下来的查询，可以像表一样查询。
    
- 普通视图通常不缓存数据，主要用于封装查询和统一逻辑。
    
- 复杂 `JOIN`、常用报表、统一字段别名都适合用视图。
    
- 函数可以封装可复用的数据库逻辑。
    
- 简单函数可以用 `LANGUAGE SQL` 编写。
    
- 需要变量、条件判断、流程控制时，可以使用 `LANGUAGE plpgsql`。
    
- 触发器可以在插入、更新、删除时自动执行逻辑。
    
- `BEFORE` 触发器适合在写入前修改数据。
    
- `AFTER` 触发器适合在写入后记录日志。
    
- `updated_at` 自动维护是触发器的典型场景。
    
- 审计日志也可以用触发器实现，但逻辑要保持简单可靠。
    
- 不要把所有业务逻辑都塞进数据库。
    
- 数据库适合保护数据和封装稳定的数据逻辑；应用程序更适合复杂业务流程和外部系统交互。
    

到这里，我们已经看到 PostgreSQL 不只是“表 + SQL 查询”的组合，它还可以通过视图、函数和触发器承载一部分结构化逻辑。

下一章会介绍 PostgreSQL 的一些特色能力，比如 `JSONB`、数组、枚举和全文搜索。它们会让我们看到 PostgreSQL 更灵活的一面：它不仅能管理传统关系型数据，也能在一定程度上处理半结构化数据和搜索类需求。
## 第 13 章 PostgreSQL 特色能力：JSONB、数组、枚举与全文搜索

前面几章我们主要围绕关系型数据库的基础能力展开：

- 表
    
- 字段
    
- 主键
    
- 外键
    
- 约束
    
- 查询
    
- 聚合
    
- 事务
    
- 索引
    
- 视图
    
- 函数
    
- 触发器
    

这些内容构成了 PostgreSQL 作为关系型数据库的核心基础。

但 PostgreSQL 受欢迎的原因不只是“关系型数据库做得好”，还因为它在传统关系模型之上提供了很多灵活能力。

这一章我们先认识四类 PostgreSQL 特色能力：

- `JSONB`：保存和查询半结构化数据
    
- 数组类型：在一个字段中保存一组同类型值
    
- 枚举类型：限制字段只能取固定值
    
- 全文搜索：做简单的关键词检索
    

这些能力很实用，但也容易被滥用。学习它们时要始终记住一个原则：

**能用清晰关系表表达的数据，优先用关系表；确实灵活多变或搜索需求特殊时，再考虑 PostgreSQL 的特色类型和能力。**

---

### JSON 与 JSONB 的区别

在现代应用中，我们经常会遇到结构不完全固定的数据。

例如用户偏好设置：

```json
{
  "theme": "dark",
  "language": "zh-CN",
  "notifications": {
    "email": true,
    "sms": false
  }
}
```

如果把这些设置拆成很多字段，可能会变成：

```text
theme
language
notification_email
notification_sms
notification_push
...
```

问题是：用户设置可能经常变化。今天只有邮箱和短信通知，明天可能新增站内通知、营销通知、安全提醒、实验功能开关。

这类结构变化较多的数据，就可以考虑用 JSON。

PostgreSQL 支持两种 JSON 相关类型：

|类型|特点|
|---|---|
|`JSON`|保存原始 JSON 文本|
|`JSONB`|保存二进制格式，更适合查询和索引|

初学阶段可以简单记住：

**如果只是保存 JSON 原文，可以用 `JSON`；如果需要查询 JSON 内部字段，大多数情况下优先考虑 `JSONB`。**

在实际开发中，`JSONB` 更常用。

---

### 使用 JSONB 存储半结构化数据

我们先创建一张用户设置表：

```sql
CREATE TABLE user_settings (
    user_id BIGINT PRIMARY KEY REFERENCES app_users(id) ON DELETE CASCADE,
    preferences JSONB NOT NULL DEFAULT '{}'::jsonb,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

这段 SQL 在做什么：

它创建了一张 `user_settings` 表，用来保存用户偏好设置。

关键逻辑是什么：

`user_id` 是主键，同时也是外键，引用 `app_users(id)`。

`preferences JSONB` 用来保存用户偏好配置。

`DEFAULT '{}'::jsonb` 表示如果不传偏好设置，就默认保存一个空 JSON 对象。

`ON DELETE CASCADE` 表示如果用户被删除，对应设置也会被删除。

为什么这样写：

用户设置通常和用户是一对一关系。设置内容可能会变化，比如主题、语言、通知配置等，用 `JSONB` 比频繁改表结构更灵活。

运行结果或预期现象：

执行成功后会看到：

```text
CREATE TABLE
```

初学者容易犯什么错：

不要把所有用户字段都放进 `JSONB`。像用户名、邮箱、启用状态这些结构清晰、经常查询、需要约束的数据，应该继续放在普通字段里。`JSONB` 更适合保存扩展配置或半结构化数据。

插入一条用户设置：

```sql
INSERT INTO user_settings (user_id, preferences)
VALUES (
    1,
    '{
        "theme": "dark",
        "language": "zh-CN",
        "notifications": {
            "email": true,
            "sms": false
        }
    }'
);
```

这段 SQL 在做什么：

它给用户 ID 为 1 的用户插入一份偏好设置。

关键逻辑是什么：

`preferences` 字段接收的是一个 JSON 对象。

这个对象里有 `theme`、`language` 和嵌套对象 `notifications`。

为什么这样写：

用户偏好设置的结构可能不是每个用户都完全一样。用 `JSONB` 可以灵活保存这些配置。

运行结果或预期现象：

如果用户 ID 为 1 存在，会看到：

```text
INSERT 0 1
```

初学者容易犯什么错：

JSON 字符串必须是合法 JSON。键名要用双引号，字符串值也要用双引号。不要写成：

```json
{ theme: "dark" }
```

这不是合法 JSON，因为 `theme` 没有双引号。

---

### 查询 JSONB 字段中的值

保存 JSONB 之后，我们经常需要读取里面的某些字段。

PostgreSQL 提供了 `->` 和 `->>` 操作符。

|操作符|返回结果|
|---|---|
|`->`|返回 JSON/JSONB 值|
|`->>`|返回文本值|

例如查询用户主题：

```sql
SELECT
    user_id,
    preferences ->> 'theme' AS theme
FROM user_settings;
```

这段 SQL 在做什么：

它从 `preferences` JSONB 字段中取出 `theme` 的值。

关键逻辑是什么：

`preferences ->> 'theme'` 表示把 JSON 对象中的 `theme` 字段取出来，并作为文本返回。

为什么这样写：

如果只是用于展示、比较字符串、作为普通文本处理，通常使用 `->>`。

运行结果或预期现象：

你可能会看到：

```text
 user_id | theme
---------+-------
       1 | dark
```

初学者容易犯什么错：

`->` 和 `->>` 不一样。`->` 返回 JSON 值，`->>` 返回文本。如果你要和字符串比较，通常用 `->>` 更方便。

查询嵌套字段可以连续使用：

```sql
SELECT
    user_id,
    preferences -> 'notifications' ->> 'email' AS email_notification
FROM user_settings;
```

这段 SQL 在做什么：

它查询用户设置中 `notifications.email` 的值。

关键逻辑是什么：

`preferences -> 'notifications'` 先取出 `notifications` 这个 JSON 对象。

再用 `->> 'email'` 取出其中的 `email` 字段，并作为文本返回。

为什么这样写：

JSONB 支持嵌套结构，所以可以逐层读取内部值。

运行结果或预期现象：

你可能会看到：

```text
 user_id | email_notification
---------+--------------------
       1 | true
```

注意这里的 `true` 是文本形式。

初学者容易犯什么错：

如果你需要布尔值参与判断，最好明确转换类型，而不是混淆 JSON 布尔值和文本。

例如查询开启邮件通知的用户：

```sql
SELECT user_id
FROM user_settings
WHERE (preferences -> 'notifications' ->> 'email')::boolean = TRUE;
```

这段 SQL 在做什么：

它查询邮件通知开启的用户。

关键逻辑是什么：

`preferences -> 'notifications' ->> 'email'` 取出文本值。

`::boolean` 把文本转换成布尔值。

`= TRUE` 判断是否开启。

为什么这样写：

JSONB 中的值取出来后，很多时候需要转换为合适的 SQL 类型再比较。

运行结果或预期现象：

如果用户 ID 为 1 的 `email` 通知为 `true`，会返回该用户 ID。

初学者容易犯什么错：

如果某些用户的 JSON 中没有 `notifications.email`，转换可能出现问题。真实项目中要考虑字段缺失、默认值和数据格式不一致的情况。

---

### 更新 JSONB 中的某个字段

如果要更新整个 JSONB 字段，可以直接 `UPDATE`：

```sql
UPDATE user_settings
SET preferences = '{
    "theme": "light",
    "language": "en-US",
    "notifications": {
        "email": true,
        "sms": true
    }
}'
WHERE user_id = 1;
```

这段 SQL 在做什么：

它把用户 ID 为 1 的整份偏好设置替换成新的 JSON。

关键逻辑是什么：

`SET preferences = ...` 是整体替换 JSONB 字段。

为什么这样写：

如果前端或后端一次性提交完整配置，可以直接覆盖整份设置。

运行结果或预期现象：

如果用户设置存在，会看到：

```text
UPDATE 1
```

初学者容易犯什么错：

整体替换会覆盖原来的所有配置。如果原 JSON 中有一些字段新值里没有，这些字段会丢失。更新前要确认你是想整体替换，还是只修改某个字段。

如果只想修改一个字段，可以使用 `jsonb_set`。

例如只修改主题：

```sql
UPDATE user_settings
SET preferences = jsonb_set(
    preferences,
    '{theme}',
    '"dark"'
)
WHERE user_id = 1;
```

这段 SQL 在做什么：

它把用户 ID 为 1 的 `preferences.theme` 修改为 `dark`。

关键逻辑是什么：

`jsonb_set` 用来更新 JSONB 中的某个路径。

第一个参数 `preferences` 是原 JSONB。

第二个参数 `'{theme}'` 是要修改的路径。

第三个参数 `'"dark"'` 是新的 JSONB 值。注意 JSON 字符串值本身需要双引号。

为什么这样写：

当只想修改 JSONB 中某个字段时，`jsonb_set` 可以避免整体覆盖其他配置。

运行结果或预期现象：

执行成功后会看到：

```text
UPDATE 1
```

再查询：

```sql
SELECT user_id, preferences ->> 'theme' AS theme
FROM user_settings
WHERE user_id = 1;
```

预期会看到 `theme` 变成 `dark`。

初学者容易犯什么错：

第三个参数必须是 JSONB 表达形式。字符串值要写成 `'"dark"'`，不是简单的 `'dark'`。这是 JSON 字符串和 SQL 字符串嵌套时最容易出错的地方。

更新嵌套字段：

```sql
UPDATE user_settings
SET preferences = jsonb_set(
    preferences,
    '{notifications,sms}',
    'true'
)
WHERE user_id = 1;
```

这段 SQL 在做什么：

它把用户 ID 为 1 的短信通知设置为 `true`。

关键逻辑是什么：

`'{notifications,sms}'` 表示路径是 `notifications` 对象下的 `sms` 字段。

`'true'` 是 JSON 布尔值。

为什么这样写：

JSONB 可以更新嵌套字段，不必重写整个对象。

运行结果或预期现象：

执行成功后，`preferences.notifications.sms` 会变成 `true`。

初学者容易犯什么错：

路径写错时，可能达不到预期效果。更新复杂 JSON 前，建议先用 `SELECT` 查出当前结构。

---

### JSONB 适合用在哪里，不适合用在哪里

`JSONB` 很灵活，但灵活不等于万能。

适合使用 `JSONB` 的场景：

|场景|示例|
|---|---|
|配置项|用户偏好、系统配置|
|扩展属性|不同商品类型的扩展参数|
|外部 API 原始响应|第三方支付回调原始数据|
|结构变化频繁的数据|实验功能配置|
|不需要强关系建模的附加信息|页面布局配置|

不适合滥用 `JSONB` 的场景：

|不适合场景|原因|
|---|---|
|用户邮箱|需要唯一约束和高频查询|
|订单金额|需要精确计算和约束|
|外键关系|需要数据库保证引用完整性|
|高频统计字段|普通字段和索引更清晰|
|核心业务状态|应使用明确字段或枚举|

错误示例：

```sql
CREATE TABLE bad_orders (
    id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    data JSONB NOT NULL
);
```

这段 SQL 在做什么：

它创建了一张订单表，但所有订单信息都塞进一个 `data` JSONB 字段里。

关键逻辑是什么：

订单金额、用户 ID、订单状态、创建时间等都没有独立字段。

为什么这是不推荐写法：

订单是核心业务数据。它通常需要按用户查询、按状态筛选、按金额统计、按时间排序，还需要外键和约束。全部塞进 JSONB 会让约束、查询、索引和维护都变复杂。

运行结果或预期现象：

这张表可以创建成功，但后续维护会很困难。

初学者容易犯什么错：

把 PostgreSQL 当成文档数据库使用。PostgreSQL 支持 JSONB，但它的核心优势仍然是关系模型、约束、事务和 SQL 查询能力。

更合理的订单表应该类似：

```sql
CREATE TABLE orders (
    id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    user_id BIGINT NOT NULL REFERENCES app_users(id),
    status TEXT NOT NULL,
    total_amount NUMERIC(12, 2) NOT NULL CHECK (total_amount >= 0),
    extra_info JSONB NOT NULL DEFAULT '{}'::jsonb,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

这段 SQL 在做什么：

它创建一张更合理的订单表。

关键逻辑是什么：

`user_id` 是外键，明确关联用户。

`status` 是订单状态。

`total_amount` 是订单金额，用精确数字类型并加非负约束。

`extra_info` 用 JSONB 保存附加信息。

为什么这样写：

核心字段使用普通列，保证约束、查询和统计清晰。扩展信息使用 JSONB，保持灵活性。

运行结果或预期现象：

执行成功后会看到：

```text
CREATE TABLE
```

初学者容易犯什么错：

不要在“普通字段”和 `JSONB` 之间二选一。真实设计中经常是核心字段普通列，扩展信息 JSONB。

---

### 数组类型的基本用法

PostgreSQL 支持数组类型，也就是一个字段里可以保存一组同类型的值。

例如，一个文章可以有多个关键词：

```text
['PostgreSQL', 'SQL', '数据库']
```

可以创建一个带数组字段的表：

```sql
CREATE TABLE article_drafts (
    id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    title TEXT NOT NULL,
    keywords TEXT[] NOT NULL DEFAULT '{}',
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

这段 SQL 在做什么：

它创建一张文章草稿表，其中 `keywords` 字段是文本数组。

关键逻辑是什么：

`TEXT[]` 表示这是一个文本数组字段。

`DEFAULT '{}'` 表示默认是空数组。

为什么这样写：

关键词这种简单列表，可以用数组保存，尤其是在它不需要单独管理、没有复杂关系时。

运行结果或预期现象：

执行成功后会看到：

```text
CREATE TABLE
```

初学者容易犯什么错：

不要把数组用于所有“一对多”关系。如果每个关键词需要单独管理、统计、关联、去重，通常应该使用单独的标签表和中间表，而不是数组。

插入数据：

```sql
INSERT INTO article_drafts (title, keywords)
VALUES (
    'PostgreSQL 特色能力学习',
    ARRAY['PostgreSQL', 'JSONB', '全文搜索']
);
```

这段 SQL 在做什么：

它插入一篇文章草稿，并设置 3 个关键词。

关键逻辑是什么：

`ARRAY[...]` 是 PostgreSQL 中构造数组的一种写法。

为什么这样写：

当字段类型是 `TEXT[]` 时，可以用 `ARRAY['值1', '值2']` 传入数组值。

运行结果或预期现象：

执行成功后会看到：

```text
INSERT 0 1
```

初学者容易犯什么错：

数组中的元素类型要和字段类型匹配。`TEXT[]` 中应该放文本值，文本值要用单引号。

查询数组字段：

```sql
SELECT id, title, keywords
FROM article_drafts;
```

这段 SQL 在做什么：

它查询文章草稿及其关键词数组。

关键逻辑是什么：

数组字段会作为一个整体返回。

为什么这样写：

可以直观看到数组在 PostgreSQL 中的存储和展示形式。

运行结果或预期现象：

你可能会看到：

```text
 id |          title           |             keywords
----+--------------------------+-----------------------------------
  1 | PostgreSQL 特色能力学习  | {PostgreSQL,JSONB,全文搜索}
```

初学者容易犯什么错：

PostgreSQL 显示数组时常用 `{...}` 形式，不是 JSON 的 `[...]` 形式。不要把 PostgreSQL 数组和 JSON 数组完全混为一谈。

---

### 查询数组中是否包含某个值

可以使用 `ANY` 查询数组中是否包含某个元素。

```sql
SELECT id, title, keywords
FROM article_drafts
WHERE 'JSONB' = ANY(keywords);
```

这段 SQL 在做什么：

它查询关键词数组中包含 `JSONB` 的文章草稿。

关键逻辑是什么：

`'JSONB' = ANY(keywords)` 表示 `keywords` 数组中只要有任意一个元素等于 `JSONB`，条件就成立。

为什么这样写：

适合查询简单数组字段中是否包含某个值。

运行结果或预期现象：

如果某篇草稿的关键词包含 `JSONB`，它会被返回。

初学者容易犯什么错：

不要写成 `keywords = 'JSONB'`。`keywords` 是数组，不是单个文本值。

PostgreSQL 还支持数组包含操作符 `@>`：

```sql
SELECT id, title, keywords
FROM article_drafts
WHERE keywords @> ARRAY['PostgreSQL'];
```

这段 SQL 在做什么：

它查询 `keywords` 数组包含 `PostgreSQL` 的文章草稿。

关键逻辑是什么：

`@>` 表示左边数组是否包含右边数组。

为什么这样写：

如果要判断数组是否包含一个或多个元素，`@>` 很直观。

运行结果或预期现象：

包含 `PostgreSQL` 关键词的草稿会被返回。

初学者容易犯什么错：

右边也要是数组，所以写 `ARRAY['PostgreSQL']`，而不是单独写 `'PostgreSQL'`。

---

### 数组类型适合用在哪里，不适合用在哪里

数组适合保存：

- 简单关键词列表
    
- 简单配置项列表
    
- 少量固定含义的值
    
- 不需要单独维护关系的数据
    

例如文章草稿关键词：

```text
['PostgreSQL', 'SQL', '学习笔记']
```

如果这些关键词只是草稿内部的辅助信息，数组可以接受。

但如果关键词变成了正式标签系统，就不适合继续用数组了。

因为正式标签可能需要：

- 标签去重
    
- 标签改名
    
- 统计每个标签下有多少文章
    
- 查询热门标签
    
- 给标签添加描述
    
- 给标签设置颜色
    
- 控制标签权限
    

这时应该使用前面讲过的多对多设计：

```text
posts
tags
post_tags
```

对比一下：

|需求|更适合|
|---|---|
|文章草稿中的简单关键词|数组|
|正式文章标签系统|标签表 + 中间表|
|用户拥有多个角色|角色表 + 用户角色中间表|
|简单开关列表|数组或 JSONB|
|需要频繁统计和关联的数据|关系表|

初学阶段可以这样判断：

**如果数组里的每个值未来可能变成一个需要独立管理的对象，就不要用数组，应该建表。**

---

### 枚举类型：限制字段只能取固定值

前面我们经常用状态字段。

例如文章状态：

```text
draft
published
archived
```

一种简单写法是：

```sql
status TEXT NOT NULL CHECK (status IN ('draft', 'published', 'archived'))
```

这已经不错，使用 `CHECK` 约束限制了允许值。

PostgreSQL 还支持枚举类型，也就是先定义一个类型，规定它只能取固定值。

```sql
CREATE TYPE post_status AS ENUM ('draft', 'published', 'archived');
```

这段 SQL 在做什么：

它创建了一个名为 `post_status` 的枚举类型，只允许三个值：`draft`、`published`、`archived`。

关键逻辑是什么：

`ENUM` 定义了一组固定可选值。

字段使用这个类型后，就只能存这些值之一。

为什么这样写：

如果多个表或多个字段都需要使用同一组状态，枚举类型可以让状态定义更统一。

运行结果或预期现象：

执行成功后会看到：

```text
CREATE TYPE
```

初学者容易犯什么错：

枚举类型创建后，修改可选值比修改普通 `CHECK` 约束更麻烦一些。不要为经常变化的状态随便创建枚举。

使用枚举类型创建表：

```sql
CREATE TABLE post_reviews (
    id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    post_id BIGINT NOT NULL REFERENCES posts(id) ON DELETE CASCADE,
    status post_status NOT NULL DEFAULT 'draft',
    reviewer_note TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

这段 SQL 在做什么：

它创建一张文章审核表，其中 `status` 字段使用 `post_status` 枚举类型。

关键逻辑是什么：

`status post_status` 表示这个字段只能保存 `post_status` 类型允许的值。

`DEFAULT 'draft'` 表示默认状态是草稿。

为什么这样写：

审核状态应该是明确、有限、统一的。枚举类型可以防止写入未定义状态。

运行结果或预期现象：

执行成功后会看到：

```text
CREATE TABLE
```

初学者容易犯什么错：

不要把用户输入的自由文本做成枚举。枚举适合系统内部有限状态，不适合开放输入。

插入合法状态：

```sql
INSERT INTO post_reviews (post_id, status, reviewer_note)
VALUES (1, 'published', '审核通过');
```

这段 SQL 在做什么：

它给文章 ID 为 1 的文章插入一条审核记录，状态是 `published`。

关键逻辑是什么：

`published` 是 `post_status` 枚举中允许的值。

为什么这样写：

只有合法状态才能写入，数据库会帮我们防止拼写错误或非法状态。

运行结果或预期现象：

如果文章 ID 为 1 存在，会看到：

```text

运行结果或预期qe3d"
INSERT 0 1
```

初学者容易犯什么错：

如果 `post_id` 不存在，会触发外键错误。如果 `status` 不在枚举值里，会触发枚举输入错误。

插入非法状态：

```sql
INSERT INTO post_reviews (post_id, status)
VALUES (1, 'reviewing');
```

这段 SQL 在做什么：

它试图插入状态为 `reviewing` 的审核记录。

关键逻辑是什么：

`reviewing` 不属于 `post_status` 枚举类型允许的值。

为什么这是错误写法：

数据库会拒绝非法状态，避免表中出现未定义状态值。

运行结果或预期现象：

会看到类似错误：

```text
ERROR:  invalid input value for enum post_status: "reviewing"
```

初学者容易犯什么错：

看到状态不允许，就立刻想改枚举。真实项目中应该先确认业务状态是否真的需要新增，还是应用代码传错了值。

---

### 枚举类型与 CHECK 约束如何选择

枚举和 `CHECK` 都能限制字段值。

例如：

```sql
status TEXT NOT NULL CHECK (status IN ('draft', 'published', 'archived'))
```

和：

```sql
status post_status NOT NULL
```

都可以限制状态。

如何选择？

|方式|优点|缺点|
|---|---|---|
|`CHECK`|简单直观，修改相对方便|多张表复用时容易重复定义|
|`ENUM`|类型统一，可复用，语义清晰|修改枚举值相对更慎重|

初学阶段建议：

- 状态只在一张表中使用，且可能变化：优先考虑 `TEXT + CHECK`
    
- 状态非常稳定，并且多处复用：可以考虑 `ENUM`
    
- 复杂状态流转：除了字段约束，还需要应用层逻辑控制
    

例如订单状态：

```text
pending
paid
shipped
completed
cancelled
refunded
```

如果业务还在快速变化，使用 `CHECK` 可能更灵活。

如果状态已经非常稳定，多个表都要共享同一套状态，可以考虑枚举。

---

### 全文搜索入门

前面我们学习过 `LIKE` 和 `ILIKE`：

```sql
SELECT id, title
FROM posts
WHERE title ILIKE '%PostgreSQL%';
```

这段 SQL 在做什么：

它查询标题中包含 `PostgreSQL` 的文章。

关键逻辑是什么：

`ILIKE '%PostgreSQL%'` 表示不区分大小写地做包含匹配。

为什么这样写：

简单搜索场景中，这种写法很直观。

运行结果或预期现象：

标题包含 `PostgreSQL` 的文章会被返回。

初学者容易犯什么错：

`ILIKE '%关键词%'` 简单易用，但在数据量大、搜索字段长、搜索需求复杂时，性能和能力都有限。

全文搜索更适合这类需求：

- 搜索文章标题和正文
    
- 对文本进行分词
    
- 计算匹配相关性
    
- 支持更自然的关键词查询
    
- 对搜索字段建立专门索引
    

PostgreSQL 内置全文搜索能力，核心概念有两个：

|概念|含义|
|---|---|
|`tsvector`|可被搜索的文本向量|
|`tsquery`|搜索查询条件|

先看一个简单例子：

```sql
SELECT
    id,
    title
FROM posts
WHERE to_tsvector('simple', title || ' ' || content)
      @@ plainto_tsquery('simple', 'PostgreSQL');
```

这段 SQL 在做什么：

它在文章标题和正文中搜索关键词 `PostgreSQL`。

关键逻辑是什么：

`to_tsvector('simple', title || ' ' || content)` 把标题和正文合并后转换成可搜索的文本向量。

`plainto_tsquery('simple', 'PostgreSQL')` 把普通关键词转换成全文搜索查询条件。

`@@` 表示文本向量是否匹配查询条件。

为什么这样写：

相比 `ILIKE`，全文搜索更适合对大量文本进行关键词检索。

运行结果或预期现象：

标题或正文中匹配 `PostgreSQL` 的文章会被返回。

初学者容易犯什么错：

全文搜索不是简单字符串包含。它会经过分词、规范化等处理。不同语言配置会影响搜索效果。这里使用 `'simple'` 配置，是为了先演示基本用法。

---

### 为全文搜索建立索引

如果每次搜索都动态执行：

```sql
to_tsvector('simple', title || ' ' || content)
```

数据量大时可能会慢。

可以创建 GIN 索引：

```sql
CREATE INDEX idx_posts_full_text
ON posts
USING GIN (to_tsvector('simple', title || ' ' || content));
```

这段 SQL 在做什么：

它在 `posts` 表上创建一个全文搜索索引。

关键逻辑是什么：

`USING GIN` 表示使用 GIN 索引类型。

`to_tsvector('simple', title || ' ' || content)` 是索引表达式，表示索引基于标题和正文的全文搜索向量建立。

为什么这样写：

全文搜索通常需要专门索引。GIN 索引适合这类包含多个词项的搜索结构。

运行结果或预期现象：

执行成功后会看到：

```text
CREATE INDEX
```

初学者容易犯什么错：

创建索引表达式后，查询里的表达式要尽量和索引定义一致。否则数据库不一定能使用这个索引。

再次查询：

```sql
EXPLAIN
SELECT
    id,
    title
FROM posts
WHERE to_tsvector('simple', title || ' ' || content)
      @@ plainto_tsquery('simple', 'PostgreSQL');
```

这段 SQL 在做什么：

它查看全文搜索查询的执行计划。

关键逻辑是什么：

如果索引可用，执行计划可能显示使用 `idx_posts_full_text`。

为什么这样写：

和上一章讲的一样，建索引后要用 `EXPLAIN` 验证是否真的可能被使用。

运行结果或预期现象：

数据量较大时，可能看到类似 `Bitmap Index Scan` 或与 GIN 索引相关的执行计划。

初学者容易犯什么错：

小表中 PostgreSQL 仍可能选择顺序扫描。不要只看一次小数据测试就下结论。

---

### 搜索标题和正文，并按相关性排序

全文搜索不仅能判断是否匹配，还能计算相关性。

```sql
SELECT
    id,
    title,
    ts_rank(
        to_tsvector('simple', title || ' ' || content),
        plainto_tsquery('simple', 'PostgreSQL SQL')
    ) AS rank
FROM posts
WHERE to_tsvector('simple', title || ' ' || content)
      @@ plainto_tsquery('simple', 'PostgreSQL SQL')
ORDER BY rank DESC;
```

这段 SQL 在做什么：

它搜索包含 `PostgreSQL SQL` 相关内容的文章，并按相关性从高到低排序。

关键逻辑是什么：

`ts_rank(...)` 计算文本向量和查询条件的匹配相关性。

`WHERE ... @@ ...` 只保留匹配的文章。

`ORDER BY rank DESC` 让更相关的文章排在前面。

为什么这样写：

搜索结果通常不只是“能不能匹配”，还希望更相关的内容排在前面。

运行结果或预期现象：

匹配关键词越好的文章，`rank` 值通常越高，排序越靠前。

初学者容易犯什么错：

不要把 `rank` 当成绝对分数。它更适合在同一查询内部做相对排序，不适合跨不同搜索词直接比较。

---

### 这些能力什么时候该用，什么时候不该用

这一章介绍的能力都很强，但都需要控制使用边界。

**JSONB**

适合：

- 用户偏好
    
- 扩展配置
    
- 外部 API 原始数据
    
- 可选属性
    

不适合：

- 核心业务字段
    
- 需要外键的关系
    
- 需要频繁统计和强约束的数据
    

**数组**

适合：

- 简单关键词
    
- 少量简单列表
    
- 不需要独立管理的值集合
    

不适合：

- 正式标签系统
    
- 用户角色关系
    
- 需要统计、去重、权限控制的一对多或多对多关系
    

**枚举**

适合：

- 稳定的有限状态
    
- 多处复用的状态类型
    
- 数据库层需要强限制的状态字段
    

不适合：

- 经常变化的业务状态
    
- 用户自由输入
    
- 复杂状态流程本身
    

**全文搜索**

适合：

- 文章标题和正文搜索
    
- 简单站内搜索
    
- 关键词检索
    
- 比 `ILIKE '%关键词%'` 更强的搜索需求
    

不适合：

- 极复杂搜索业务
    
- 大规模搜索推荐系统
    
- 需要复杂分词、拼写纠错、同义词、排序策略的搜索平台
    

如果搜索需求非常复杂，可能需要 Elasticsearch、OpenSearch、Meilisearch 等专门搜索系统配合。

但对于很多中小型应用，PostgreSQL 内置全文搜索已经足够作为起点。

---

### 一个综合设计示例

假设我们要扩展文章系统。

文章表本身仍然使用普通字段保存核心数据：

```sql
CREATE TABLE enhanced_posts (
    id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    author_id BIGINT NOT NULL REFERENCES app_users(id),
    title TEXT NOT NULL,
    content TEXT NOT NULL,
    status post_status NOT NULL DEFAULT 'draft',
    keywords TEXT[] NOT NULL DEFAULT '{}',
    metadata JSONB NOT NULL DEFAULT '{}'::jsonb,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

这段 SQL 在做什么：

它创建一张增强版文章表，结合了普通字段、枚举、数组和 JSONB。

关键逻辑是什么：

`author_id` 是外键，保存作者关系。

`title` 和 `content` 是核心文章内容。

`status post_status` 使用枚举限制文章状态。

`keywords TEXT[]` 保存简单关键词列表。

`metadata JSONB` 保存扩展元数据，例如阅读时间、封面图、SEO 配置等。

为什么这样写：

核心结构化数据使用普通字段，状态使用枚举，简单关键词使用数组，扩展信息使用 JSONB。这样既保持关系模型清晰，又保留一定灵活性。

运行结果或预期现象：

如果 `post_status` 类型已经存在，执行成功后会看到：

```text
CREATE TABLE
```

初学者容易犯什么错：

这个示例不是说所有表都应该同时使用枚举、数组和 JSONB。它只是展示不同能力如何配合。真实设计时应该根据业务需要选择，不要为了使用新特性而使用新特性。

可以为全文搜索创建索引：

```sql
CREATE INDEX idx_enhanced_posts_full_text
ON enhanced_posts
USING GIN (to_tsvector('simple', title || ' ' || content));
```

这段 SQL 在做什么：

它为增强文章表创建全文搜索索引。

关键逻辑是什么：

索引基于标题和正文转换出来的 `tsvector`。

为什么这样写：

如果文章搜索是高频需求，全文索引可以帮助提高搜索性能。

运行结果或预期现象：

执行成功后会看到：

```text
CREATE INDEX
```

初学者容易犯什么错：

不要忘记用 `EXPLAIN` 验证查询是否使用索引。建了索引不代表任何搜索都会自动变快。

插入一篇文章：

```sql
INSERT INTO enhanced_posts (
    author_id,
    title,
    content,
    status,
    keywords,
    metadata
)
VALUES (
    1,
    'PostgreSQL 特色能力入门',
    '本文介绍 JSONB、数组、枚举和全文搜索等 PostgreSQL 特色能力。',
    'published',
    ARRAY['PostgreSQL', 'JSONB', '全文搜索'],
    '{
        "cover_image": "postgresql-features.png",
        "reading_minutes": 8,
        "seo": {
            "description": "面向初学者的 PostgreSQL 特色能力介绍"
        }
    }'
);
```

这段 SQL 在做什么：

它插入一篇增强文章，包含作者、标题、正文、状态、关键词和元数据。

关键逻辑是什么：

`status` 使用枚举值 `published`。

`keywords` 使用文本数组。

`metadata` 使用 JSONB 保存封面图、阅读时间和 SEO 描述。

为什么这样写：

这个例子展示了不同字段类型各自承担不同职责：关系、文本、状态、简单列表、扩展配置都分工清楚。

运行结果或预期现象：

如果作者 ID 为 1 存在，会看到：

```text
INSERT 0 1
```

初学者容易犯什么错：

如果 `post_status` 枚举中没有 `published`，会报错。如果作者 ID 不存在，会触发外键错误。如果 JSON 格式不合法，也会报错。

查询文章：

```sql
SELECT
    id,
    title,
    status,
    keywords,
    metadata ->> 'cover_image' AS cover_image,
    (metadata ->> 'reading_minutes')::integer AS reading_minutes
FROM enhanced_posts
WHERE status = 'published'
  AND keywords @> ARRAY['JSONB'];
```

这段 SQL 在做什么：

它查询已发布、并且关键词包含 `JSONB` 的增强文章，同时取出元数据中的封面图和阅读时间。

关键逻辑是什么：

`status = 'published'` 筛选发布状态。

`keywords @> ARRAY['JSONB']` 判断关键词数组是否包含 `JSONB`。

`metadata ->> 'cover_image'` 从 JSONB 中取出封面图。

`(metadata ->> 'reading_minutes')::integer` 把阅读时间转换成整数。

为什么这样写：

这个查询展示了普通字段、数组和 JSONB 可以组合使用。

运行结果或预期现象：

如果刚才插入的文章存在，会返回它，并显示封面图和阅读时间。

初学者容易犯什么错：

从 JSONB 中取出来的值通常是文本。如果要作为数字使用，需要显式转换类型。数组判断时右边也要写成数组形式。

---

### 本章小结

这一章我们认识了 PostgreSQL 的几类特色能力。

你需要重点掌握：

- `JSONB` 适合保存半结构化数据和扩展配置。
    
- `JSONB` 不应该替代所有普通字段。
    
- `->` 返回 JSON 值，`->>` 返回文本值。
    
- `jsonb_set` 可以更新 JSONB 中的某个路径。
    
- 数组类型可以保存一组同类型值。
    
- `ANY` 和 `@>` 可以查询数组是否包含某些值。
    
- 数组适合简单列表，不适合替代正式关系表。
    
- 枚举类型可以限制字段只能取固定值。
    
- 枚举适合稳定状态，不适合频繁变化的状态。
    
- `CHECK` 约束和 `ENUM` 都能限制状态值，需要根据变化频率和复用程度选择。
    
- 全文搜索适合比 `ILIKE` 更复杂的关键词检索。
    
- `to_tsvector` 把文本转成可搜索向量。
    
- `plainto_tsquery` 把普通关键词转成查询条件。
    
- `@@` 用来判断全文搜索是否匹配。
    
- GIN 索引常用于全文搜索和某些 JSONB、数组查询场景。
    
- 特色能力应该服务实际问题，而不是为了炫技。
    

到这里，我们已经看到 PostgreSQL 既有关系型数据库的严谨性，也有处理灵活数据和搜索场景的能力。

下一章会从数据能力转向安全与权限。前面我们一直在学习如何建表、写 SQL、设计查询，但真实项目中还有一个重要问题：不同用户不应该拥有相同权限。开发者、应用程序、管理员、只读分析账号应该能做的事情不同。下一章会学习 PostgreSQL 中的用户、角色、授权与基本安全原则。
## 第 14 章 用户、权限与安全：让不同的人只能做该做的事

前面我们一直在学习如何使用 PostgreSQL：

- 创建表
    
- 插入和查询数据
    
- 设计关系
    
- 使用事务
    
- 优化查询
    
- 创建视图、函数和触发器
    
- 使用 JSONB、数组、枚举和全文搜索
    

这些内容主要关注“数据库能做什么”。

从这一章开始，我们要关注另一个真实项目中非常重要的问题：

**谁可以对数据库做什么？**

在学习环境里，我们经常直接使用 `postgres` 这样的超级用户。这样做方便，但在真实项目中非常危险。

因为超级用户几乎什么都能做：

- 创建数据库
    
- 删除数据库
    
- 删除表
    
- 修改任意数据
    
- 创建用户
    
- 修改权限
    
- 读取所有数据
    
- 绕过很多普通权限限制
    

真实项目中，不应该让所有程序、开发者、分析人员都使用同一个超级用户账号。

这一章我们要学习 PostgreSQL 中的用户、角色、权限和基本安全原则。

---

### 用户和角色的关系

在 PostgreSQL 中，经常会看到两个词：

- 用户
    
- 角色
    

初学阶段可以先这样理解：

**角色是 PostgreSQL 权限系统的核心概念，用户可以看作是一种能够登录的角色。**

也就是说，PostgreSQL 内部主要使用“角色”来管理权限。

一个角色可以：

- 能登录数据库
    
- 不能登录数据库，只作为权限组
    
- 拥有某些表的查询权限
    
- 拥有某些数据库的连接权限
    
- 拥有创建数据库的权限
    
- 被赋予其他角色的权限
    

可以用公司权限做类比：

|数据库概念|类比|
|---|---|
|登录用户|某个具体员工账号|
|角色组|后端开发组、数据分析组、只读组|
|权限|能查看、能修改、能创建、能删除|
|授权|把某项能力分配给某个用户或角色|

例如，一个项目中可能有这些角色：

|角色名|用途|
|---|---|
|`app_user`|后端应用程序连接数据库使用|
|`readonly_user`|数据分析或报表查询使用|
|`migration_user`|执行数据库迁移脚本|
|`admin_user`|数据库管理员使用|
|`report_viewer`|只读权限组|
|`app_writer`|应用读写权限组|

注意，角色不一定都能登录。

例如 `report_viewer` 可以只是一个权限组，不能直接登录；然后把它授予某些具体用户。

查看当前数据库中的角色，可以在 `psql` 中执行：

```sql
\du
```

这条命令在做什么：

它列出当前 PostgreSQL 实例中的角色，以及这些角色具备的部分属性。

关键逻辑是什么：

`\du` 是 `psql` 的元命令，用来查看角色列表。

为什么这样写：

学习权限之前，先知道当前有哪些角色，是排查权限问题的基础。

运行结果或预期现象：

你可能会看到类似：

```text
                                   List of roles
 Role name |                         Attributes
-----------+------------------------------------------------------------
 postgres  | Superuser, Create role, Create DB, Replication, Bypass RLS
 learn_pg  |
```

初学者容易犯什么错：

`\du` 不是标准 SQL，只能在 `psql` 这类支持元命令的客户端中使用。如果你在后端代码或某些图形化工具里执行，可能会报错。

---

### 创建用户和角色

在 PostgreSQL 中，可以使用 `CREATE ROLE` 创建角色。

如果希望这个角色能登录，可以加上 `LOGIN`。

```sql
CREATE ROLE app_user LOGIN PASSWORD 'app_password';
```

这段 SQL 在做什么：

它创建了一个名为 `app_user` 的角色，并允许它登录数据库，同时设置登录密码为 `app_password`。

关键逻辑是什么：

`CREATE ROLE app_user` 创建角色。

`LOGIN` 表示这个角色可以作为数据库登录用户使用。

`PASSWORD 'app_password'` 设置登录密码。

为什么这样写：

真实项目中，后端应用程序应该使用专门的数据库用户连接数据库，而不是直接使用超级用户 `postgres`。

运行结果或预期现象：

执行成功后会看到：

```text
CREATE ROLE
```

初学者容易犯什么错：

不要在真实项目中使用简单密码，例如 `app_password`、`123456`、`postgres`。这里是学习示例。真实环境应使用强密码，并通过安全方式管理，比如环境变量、密钥管理系统或部署平台的 Secret。

也可以创建一个不能登录的权限组角色：

```sql
CREATE ROLE readonly_role;
```

这段 SQL 在做什么：

它创建了一个名为 `readonly_role` 的角色，但没有 `LOGIN` 属性，所以不能直接登录数据库。

关键逻辑是什么：

这个角色可以用来承载权限，然后再把它授予具体登录用户。

为什么这样写：

把“权限组”和“具体用户”分开，可以更容易管理权限。例如多个分析账号都需要只读权限，就可以统一授予 `readonly_role`。

运行结果或预期现象：

执行成功后会看到：

```text
CREATE ROLE
```

初学者容易犯什么错：

看到角色不能登录，以为它没用。其实不能登录的角色非常适合做权限组。

把权限组授予具体用户：

```sql
GRANT readonly_role TO app_user;
```

这段 SQL 在做什么：

它把 `readonly_role` 角色授予 `app_user`。

关键逻辑是什么：

`app_user` 会继承 `readonly_role` 中的权限。

为什么这样写：

如果多个用户都需要同一组权限，可以先把权限授予角色组，再把角色组授予用户，减少重复授权。

运行结果或预期现象：

执行成功后会看到：

```text
GRANT ROLE
```

初学者容易犯什么错：

角色继承和权限生效可能受角色属性、连接方式和当前角色设置影响。初学阶段先掌握基本授权模型，后续再深入角色继承细节。

如果要删除角色，可以使用：

```sql
DROP ROLE IF EXISTS app_user;
```

这段 SQL 在做什么：

它删除名为 `app_user` 的角色。如果角色不存在，不会报错。

关键逻辑是什么：

`DROP ROLE` 删除角色对象。

`IF EXISTS` 避免角色不存在时报错。

为什么这样写：

学习环境中经常需要重复实验，`IF EXISTS` 可以让脚本更容易反复执行。

运行结果或预期现象：

如果角色存在，会看到：

```text
DROP ROLE
```

初学者容易犯什么错：

如果某个角色仍然拥有数据库对象，或者仍被授予了权限，可能无法直接删除。删除角色前通常需要撤销权限、转移对象所有权或删除相关对象。

---

### 数据库连接权限

创建用户后，不代表它马上能访问所有数据库。

PostgreSQL 中，连接数据库本身也是一种权限。

假设我们有学习数据库 `learn_pg_db`，可以授予 `app_user` 连接权限：

```sql
GRANT CONNECT ON DATABASE learn_pg_db TO app_user;
```

这段 SQL 在做什么：

它允许 `app_user` 连接到 `learn_pg_db` 数据库。

关键逻辑是什么：

`CONNECT ON DATABASE learn_pg_db` 表示连接数据库的权限。

`TO app_user` 表示把这个权限授予 `app_user`。

为什么这样写：

数据库权限是分层的。先允许用户连接数据库，再进一步授权访问具体 schema、表、视图等对象。

运行结果或预期现象：

执行成功后会看到：

```text
GRANT
```

初学者容易犯什么错：

能连接数据库不等于能查询表。连接权限只是第一步，后面还需要 schema 权限和表权限。

可以尝试使用新用户连接：

```bash
psql -h localhost -p 5432 -U app_user -d learn_pg_db
```

这条命令在做什么：

它使用 `app_user` 用户连接 `learn_pg_db` 数据库。

关键逻辑是什么：

`-U app_user` 指定登录用户。

`-d learn_pg_db` 指定目标数据库。

为什么这样写：

验证权限时，最好真的使用目标用户登录，而不是一直用管理员账号猜测权限是否生效。

运行结果或预期现象：

如果连接权限和密码正确，会进入数据库提示符。

初学者容易犯什么错：

如果能登录但查询表失败，不要以为连接失败。连接成功和表访问成功是两个不同层级的权限。

---

### Schema 权限：为什么能连上却看不了表

PostgreSQL 中，一个数据库里可以有多个 schema。

初学阶段我们常用默认 schema：

```text
public
```

表名 `app_users` 实际上更完整地说是：

```text
public.app_users
```

用户想访问 schema 中的对象，通常需要 schema 的 `USAGE` 权限。

授予 `app_user` 使用 `public` schema 的权限：

```sql
GRANT USAGE ON SCHEMA public TO app_user;
```

这段 SQL 在做什么：

它允许 `app_user` 使用 `public` schema 中的对象名称。

关键逻辑是什么：

`USAGE ON SCHEMA public` 表示可以访问这个 schema 的命名空间。

为什么这样写：

即使用户对某张表有权限，如果没有 schema 的使用权限，也可能无法正常访问表。

运行结果或预期现象：

执行成功后会看到：

```text
GRANT
```

初学者容易犯什么错：

很多初学者只给表授权，忘记 schema 权限，结果仍然查询失败。权限问题要分层排查：数据库连接权限、schema 权限、表权限。

---

### 表权限：SELECT、INSERT、UPDATE、DELETE

表权限控制用户能对表做什么。

常见表权限包括：

|权限|作用|
|---|---|
|`SELECT`|查询数据|
|`INSERT`|插入数据|
|`UPDATE`|修改数据|
|`DELETE`|删除数据|
|`TRUNCATE`|快速清空表|
|`REFERENCES`|创建外键引用|
|`TRIGGER`|创建触发器|

如果希望 `app_user` 只能查询用户表，可以授予 `SELECT`：

```sql
GRANT SELECT ON TABLE app_users TO app_user;
```

这段 SQL 在做什么：

它允许 `app_user` 查询 `app_users` 表。

关键逻辑是什么：

`GRANT SELECT ON TABLE app_users` 表示授予表查询权限。

`TO app_user` 表示授权对象是 `app_user`。

为什么这样写：

只读用户、报表用户或调试用户可能只需要查询权限，不应该拥有修改权限。

运行结果或预期现象：

执行成功后会看到：

```text
GRANT
```

初学者容易犯什么错：

授予 `SELECT` 后，用户只能查询这张表，不能插入、更新或删除。不要以为给了一个权限就拥有所有表操作能力。

使用 `app_user` 查询：

```sql
SELECT id, username, email
FROM app_users
LIMIT 5;
```

这段 SQL 在做什么：

它查询 `app_users` 表中的前 5 个用户。

关键逻辑是什么：

如果 `app_user` 具有 `SELECT` 权限，这条查询可以执行。

为什么这样写：

这是验证表查询权限是否生效的最直接方式。

运行结果或预期现象：

如果权限正确，会返回最多 5 行用户数据。

初学者容易犯什么错：

如果报 `permission denied for table app_users`，说明表权限不足。此时不要用超级用户继续测试，而要回到管理员账号给目标用户正确授权。

如果希望应用用户能读写文章表，可以授权多个权限：

```sql
GRANT SELECT, INSERT, UPDATE, DELETE
ON TABLE posts
TO app_user;
```

这段 SQL 在做什么：

它允许 `app_user` 对 `posts` 表执行查询、插入、更新和删除。

关键逻辑是什么：

多个权限可以用逗号分隔。

`ON TABLE posts` 表示权限作用于 `posts` 表。

为什么这样写：

后端应用通常需要对业务表执行增删改查。但不同表的权限应根据业务需要授予，不应该一次性授予所有权限。

运行结果或预期现象：

执行成功后会看到：

```text
GRANT
```

初学者容易犯什么错：

不要为了省事给所有表、所有权限。比如应用程序可能需要操作 `posts`，但不应该能删除审计日志表或修改用户权限表。

---

### 对所有表批量授权

如果一个 schema 中有很多表，一张张授权会很麻烦。

可以对 schema 中已有的所有表批量授权：

```sql
GRANT SELECT ON ALL TABLES IN SCHEMA public TO readonly_role;
```

这段 SQL 在做什么：

它把 `public` schema 中所有已有表的 `SELECT` 权限授予 `readonly_role`。

关键逻辑是什么：

`ALL TABLES IN SCHEMA public` 表示当前 `public` schema 下已有的所有表。

为什么这样写：

给只读角色批量授权很常见，比如数据分析用户需要读取业务表。

运行结果或预期现象：

执行成功后会看到：

```text
GRANT
```

初学者容易犯什么错：

这条语句只影响当前已经存在的表。以后新创建的表不会自动继承这个授权，除非设置默认权限。

对已有序列授权也很重要。

如果表使用自增 ID，插入数据时可能需要访问序列。

可以执行：

```sql
GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA public TO app_user;
```

这段 SQL 在做什么：

它把 `public` schema 中所有已有序列的使用和查询权限授予 `app_user`。

关键逻辑是什么：

自增主键背后通常会使用序列或 identity 机制。插入数据时，数据库可能需要从序列中取下一个值。

为什么这样写：

如果用户有表的 `INSERT` 权限，但没有对应序列权限，插入时可能仍然失败。

运行结果或预期现象：

执行成功后会看到：

```text
GRANT
```

初学者容易犯什么错：

只给表 `INSERT` 权限，却忘了序列权限。结果插入时出现权限错误。

---

### 默认权限：让以后新建的表也自动授权

刚才说过：

```sql
GRANT SELECT ON ALL TABLES IN SCHEMA public TO readonly_role;
```

只会影响已有表。

如果以后新建了表，`readonly_role` 不会自动拥有查询权限。

这时可以设置默认权限：

```sql
ALTER DEFAULT PRIVILEGES IN SCHEMA public
GRANT SELECT ON TABLES TO readonly_role;
```

这段 SQL 在做什么：

它设置默认权限，让以后在 `public` schema 中新创建的表自动把 `SELECT` 权限授予 `readonly_role`。

关键逻辑是什么：

`ALTER DEFAULT PRIVILEGES` 影响未来创建的对象。

`GRANT SELECT ON TABLES TO readonly_role` 表示未来新表默认给只读角色查询权限。

为什么这样写：

如果一个系统中经常新增表，默认权限可以减少忘记授权的问题。

运行结果或预期现象：

执行成功后会看到：

```text
ALTER DEFAULT PRIVILEGES
```

初学者容易犯什么错：

默认权限和执行它的角色有关。也就是说，它通常只影响某个角色以后创建的对象。真实项目中，如果表由迁移用户创建，就应该用迁移用户设置或执行默认权限配置。

也可以给未来新序列设置默认权限：

```sql
ALTER DEFAULT PRIVILEGES IN SCHEMA public
GRANT USAGE, SELECT ON SEQUENCES TO app_user;
```

这段 SQL 在做什么：

它让以后在 `public` schema 中创建的新序列，自动授予 `app_user` 使用和查询权限。

关键逻辑是什么：

新表如果使用自增 ID，可能会创建新序列。应用用户插入数据时需要相应权限。

为什么这样写：

避免未来新表插入时报序列权限不足。

运行结果或预期现象：

执行成功后会看到：

```text
ALTER DEFAULT PRIVILEGES
```

初学者容易犯什么错：

只设置表默认权限，不设置序列默认权限，仍然可能导致插入失败。

---

### 撤销权限：REVOKE

授权之后，也可以撤销权限。

例如撤销 `app_user` 对 `posts` 表的删除权限：

```sql
REVOKE DELETE ON TABLE posts FROM app_user;
```

这段 SQL 在做什么：

它撤销 `app_user` 对 `posts` 表的 `DELETE` 权限。

关键逻辑是什么：

`REVOKE DELETE ON TABLE posts` 表示撤销删除权限。

`FROM app_user` 表示从 `app_user` 身上撤销。

为什么这样写：

如果应用程序不应该物理删除文章，而是只允许软删除或更新状态，就不应该给它 `DELETE` 权限。

运行结果或预期现象：

执行成功后会看到：

```text
REVOKE
```

初学者容易犯什么错：

撤销直接授予的权限后，用户可能仍然通过其他角色间接拥有该权限。例如 `app_user` 如果属于另一个拥有 `DELETE` 权限的角色，仍可能能删除数据。排查权限时要考虑角色继承。

撤销只读角色对所有表的查询权限：

```sql
REVOKE SELECT ON ALL TABLES IN SCHEMA public FROM readonly_role;
```

这段 SQL 在做什么：

它撤销 `readonly_role` 对 `public` schema 中所有已有表的查询权限。

关键逻辑是什么：

`ALL TABLES IN SCHEMA public` 作用于当前已有表。

为什么这样写：

当某个角色不再需要访问某批表时，可以批量撤销权限。

运行结果或预期现象：

执行成功后会看到：

```text
REVOKE
```

初学者容易犯什么错：

这不会撤销默认权限设置。如果之前设置了 `ALTER DEFAULT PRIVILEGES`，未来新表可能仍然自动授权。需要分别处理已有权限和默认权限。

---

### 常见权限设计场景

权限设计不是把命令背下来，而是根据角色职责分配最小必要权限。

下面看几个常见场景。

**场景一：后端应用用户**

后端应用通常需要：

- 连接业务数据库
    
- 使用业务 schema
    
- 对业务表进行必要的增删改查
    
- 使用自增序列
    
- 不应该拥有创建角色、删除数据库等超级权限
    

示例：

```sql
CREATE ROLE app_user LOGIN PASSWORD 'strong_password_here';

GRANT CONNECT ON DATABASE learn_pg_db TO app_user;
GRANT USAGE ON SCHEMA public TO app_user;

GRANT SELECT, INSERT, UPDATE, DELETE
ON ALL TABLES IN SCHEMA public
TO app_user;

GRANT USAGE, SELECT
ON ALL SEQUENCES IN SCHEMA public
TO app_user;
```

这段 SQL 在做什么：

它创建应用用户，并授予连接数据库、使用 schema、操作已有表和使用已有序列的权限。

关键逻辑是什么：

应用程序不使用超级用户，而是使用权限受控的 `app_user`。

为什么这样写：

即使应用程序被攻击，攻击者也只能在 `app_user` 权限范围内操作，不能直接控制整个数据库实例。

运行结果或预期现象：

执行成功后，应用可以用 `app_user` 连接数据库并操作业务表。

初学者容易犯什么错：

真实项目中不建议应用用户拥有所有表的所有写权限。这里是入门示例。更严格的系统应该按业务表分类授权，例如日志表只允许插入，不允许更新或删除。

**场景二：只读分析用户**

数据分析人员通常只需要查询，不应该修改业务数据。

```sql
CREATE ROLE analyst_user LOGIN PASSWORD 'strong_password_here';

GRANT CONNECT ON DATABASE learn_pg_db TO analyst_user;
GRANT USAGE ON SCHEMA public TO analyst_user;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO analyst_user;
```

这段 SQL 在做什么：

它创建一个分析用户，并授予数据库连接、schema 使用和所有已有表的查询权限。

关键逻辑是什么：

`analyst_user` 只能读数据，不能插入、更新或删除。

为什么这样写：

分析查询不应该影响业务数据。只读账号可以降低误操作风险。

运行结果或预期现象：

分析用户可以执行 `SELECT`，但执行 `UPDATE` 或 `DELETE` 会被拒绝。

初学者容易犯什么错：

不要为了“方便分析”直接给分析账号超级用户权限。只读账号才是更安全的默认选择。

**场景三：迁移用户**

数据库迁移工具可能需要：

- 创建表
    
- 修改表
    
- 创建索引
    
- 创建函数
    
- 创建触发器
    
- 设置权限
    

这个用户权限通常比应用用户高，但仍然不一定需要超级用户。

示例：

```sql
CREATE ROLE migration_user LOGIN PASSWORD 'strong_password_here';

GRANT CONNECT ON DATABASE learn_pg_db TO migration_user;
GRANT USAGE, CREATE ON SCHEMA public TO migration_user;
```

这段 SQL 在做什么：

它创建迁移用户，并允许它连接数据库、使用 `public` schema，以及在 `public` schema 中创建对象。

关键逻辑是什么：

`CREATE ON SCHEMA public` 允许创建表、视图、函数等对象。

为什么这样写：

迁移工具负责管理数据库结构，因此需要比普通应用用户更多的结构变更权限。

运行结果或预期现象：

迁移用户可以在 `public` schema 中创建对象。

初学者容易犯什么错：

不要让后端应用运行时用户和迁移用户混用。应用运行时通常不应该随时拥有改表结构的权限。

---

### 安全使用 PostgreSQL 的基本原则

权限管理最终服务于安全。

下面是初学阶段最应该建立的几条原则。

**第一，不要在应用程序中使用超级用户**

错误做法：

```text
DATABASE_USER=postgres
DATABASE_PASSWORD=postgres
```

为什么危险：

如果应用程序配置泄露，攻击者可能获得数据库超级权限。

更好的做法是：

```text
DATABASE_USER=app_user
DATABASE_PASSWORD=强密码
```

并且 `app_user` 只拥有应用真正需要的权限。

**第二，遵循最小权限原则**

最小权限原则的意思是：

**一个用户只应该拥有完成它工作所必需的最低权限。**

例如：

|用户|应该拥有|
|---|---|
|应用用户|业务表必要读写权限|
|分析用户|只读权限|
|迁移用户|创建和修改结构权限|
|管理员|管理权限，但应谨慎使用|
|普通开发者|开发环境权限，不直接操作生产数据|

不要因为方便就给所有人所有权限。

**第三，区分环境**

开发环境、测试环境、生产环境应该使用不同数据库和不同账号。

不要让开发环境账号能连接生产数据库。

不要把生产数据库密码写进本地测试脚本。

不要把 `.env` 文件提交到 Git 仓库。

**第四，定期清理不用的账号**

离职人员账号、废弃服务账号、临时测试账号都应该及时停用或删除。

禁用登录可以使用：

```sql
ALTER ROLE analyst_user NOLOGIN;
```

这段 SQL 在做什么：

它让 `analyst_user` 不能再登录数据库。

关键逻辑是什么：

`NOLOGIN` 撤销角色的登录能力，但角色本身仍然存在。

为什么这样写：

如果暂时不想删除角色，但要阻止它继续登录，可以使用 `NOLOGIN`。

运行结果或预期现象：

执行成功后会看到：

```text
ALTER ROLE
```

初学者容易犯什么错：

`NOLOGIN` 不等于删除权限。它只是不能登录。如果以后重新设置 `LOGIN`，原有权限可能仍然存在。

重新允许登录：

```sql
ALTER ROLE analyst_user LOGIN;
```

这段 SQL 在做什么：

它恢复 `analyst_user` 的登录能力。

关键逻辑是什么：

`LOGIN` 允许角色作为用户连接数据库。

为什么这样写：

临时禁用后，如果确认需要恢复，可以重新开启登录。

运行结果或预期现象：

执行成功后会看到：

```text
ALTER ROLE
```

初学者容易犯什么错：

恢复登录前要确认密码、权限和使用场景是否仍然安全。

**第五，不要明文散落数据库密码**

数据库密码不应该硬编码在代码里：

```js
const password = "strong_password_here";
```

这段代码在做什么：

它把数据库密码直接写在源码中。

关键逻辑是什么：

源码可能会被提交、复制、打包、泄露。

为什么这是错误写法：

密码一旦进入代码仓库，就很难彻底清理。多人协作、日志输出、CI/CD 构建都可能扩大泄露风险。

运行结果或预期现象：

程序可以连接数据库，但安全风险很高。

初学者容易犯什么错：

觉得“这是内部项目”就把密码写死。内部项目同样可能泄露。

更好的做法是使用环境变量：

```js
const password = process.env.DATABASE_PASSWORD;
```

这段代码在做什么：

它从环境变量中读取数据库密码。

关键逻辑是什么：

密码不写进源码，而由运行环境提供。

为什么这样写：

环境变量、Secret 管理、配置中心等方式更适合管理敏感信息。

运行结果或预期现象：

只要运行环境正确设置 `DATABASE_PASSWORD`，程序就能读取密码并连接数据库。

初学者容易犯什么错：

不要把包含真实密码的 `.env` 文件提交到代码仓库。`.env` 可以用于本地开发，但真实密码仍然要妥善保护。

---

### 常见权限错误与排查思路

权限问题很常见，尤其是在你开始使用非超级用户之后。

**错误一：permission denied for database**

可能原因：

用户没有数据库连接权限。

解决方向：

```sql
GRANT CONNECT ON DATABASE learn_pg_db TO app_user;
```

这段 SQL 在做什么：

它授予 `app_user` 连接 `learn_pg_db` 的权限。

关键逻辑是什么：

连接数据库是访问表之前的第一层权限。

为什么这样写：

如果连数据库都不允许，后续 schema 和表权限都无从谈起。

运行结果或预期现象：

授权后，`app_user` 应该可以尝试连接数据库。

初学者容易犯什么错：

只给了表权限，却忘记数据库连接权限。

**错误二：permission denied for schema public**

可能原因：

用户没有 `public` schema 的 `USAGE` 权限。

解决方向：

```sql
GRANT USAGE ON SCHEMA public TO app_user;
```

这段 SQL 在做什么：

它允许 `app_user` 使用 `public` schema。

关键逻辑是什么：

schema 是表、视图、函数等对象所在的命名空间。

为什么这样写：

没有 schema 使用权限，即使表权限存在，也可能无法访问对象。

运行结果或预期现象：

授权后，用户可以继续尝试访问 schema 中的表。

初学者容易犯什么错：

不理解 schema 这一层权限，看到不能访问表就只重复授权表权限。

**错误三：permission denied for table posts**

可能原因：

用户没有 `posts` 表的相应操作权限。

如果是查询失败：

```sql
GRANT SELECT ON TABLE posts TO app_user;
```

如果是插入失败：

```sql
GRANT INSERT ON TABLE posts TO app_user;
```

如果是更新失败：

```sql
GRANT UPDATE ON TABLE posts TO app_user;
```

如果是删除失败：

```sql
GRANT DELETE ON TABLE posts TO app_user;
```

这些 SQL 在做什么：

它们分别授予 `app_user` 对 `posts` 表的查询、插入、更新和删除权限。

关键逻辑是什么：

表权限是按操作类型分别控制的。

为什么这样写：

不同用户可能需要不同操作能力。只读用户只给 `SELECT`，应用用户可能需要增删改查，日志用户可能只需要 `INSERT`。

运行结果或预期现象：

授权后，对应操作可以执行。

初学者容易犯什么错：

看到某个操作失败，就直接授予所有权限。更好的做法是明确缺少哪种权限，再授予最小必要权限。

**错误四：permission denied for sequence**

可能原因：

用户插入带自增 ID 的表时，没有对应序列权限。

解决方向：

```sql
GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA public TO app_user;
```

这段 SQL 在做什么：

它授予 `app_user` 使用 `public` schema 中所有已有序列的权限。

关键逻辑是什么：

插入自增 ID 时，数据库可能需要调用序列生成下一个值。

为什么这样写：

表 `INSERT` 权限不一定包含序列使用权限。

运行结果或预期现象：

授权后，插入带自增 ID 的表时不再因为序列权限失败。

初学者容易犯什么错：

只盯着表权限，不知道自增 ID 背后还涉及序列。

---

### 本章小结

这一章我们学习了 PostgreSQL 中的用户、角色、授权和安全基础。

你需要重点掌握：

- PostgreSQL 中权限系统的核心是角色。
    
- 能登录的角色可以理解为数据库用户。
    
- 不能登录的角色适合作为权限组。
    
- 不应该在应用程序中使用超级用户。
    
- 数据库访问权限是分层的：数据库、schema、表、序列等都可能需要单独授权。
    
- `GRANT CONNECT ON DATABASE` 控制数据库连接权限。
    
- `GRANT USAGE ON SCHEMA` 控制 schema 使用权限。
    
- `GRANT SELECT/INSERT/UPDATE/DELETE ON TABLE` 控制表操作权限。
    
- 自增 ID 可能需要序列权限。
    
- `GRANT ... ON ALL TABLES` 只影响已有表。
    
- `ALTER DEFAULT PRIVILEGES` 可以影响未来新建对象的默认授权。
    
- `REVOKE` 可以撤销权限。
    
- 权限设计应遵循最小权限原则。
    
- 应区分应用用户、只读用户、迁移用户和管理员用户。
    
- 数据库密码不应硬编码在源码中。
    
- 遇到权限错误时，要按数据库、schema、表、序列的层级排查。
    

到这里，我们已经开始从“会用 PostgreSQL”走向“更安全地使用 PostgreSQL”。

下一章会继续进入生产环境基础能力：备份、恢复与迁移。因为权限能减少误操作和越权访问，但它不能替代备份。真实系统中，数据一定要有可恢复方案。下一章会讲 `pg_dump`、`pg_restore`、逻辑备份和迁移时的基本注意事项。
## 第 15 章 备份、恢复与迁移：数据不能只存在于“当前这台机器”

上一章我们学习了用户、角色和权限，知道了不能让所有人都使用超级用户，也不能让应用程序拥有不必要的数据库权限。

权限可以减少误操作和越权访问，但它不能解决所有问题。

真实项目中还会遇到这些情况：

- 开发者误删了数据
    
- 程序 bug 写入了错误数据
    
- 服务器磁盘损坏
    
- 云数据库实例故障
    
- 需要把数据从旧服务器迁移到新服务器
    
- 需要把生产数据导出到测试环境做问题复现
    
- 需要升级 PostgreSQL 或调整部署架构
    

这些场景都离不开一个核心能力：**备份与恢复**。

数据库学习不能只学“怎么写入数据”，还必须学“数据出问题后怎么恢复”。

---

### 为什么备份是数据库学习中的必修课

数据库里保存的通常是系统最重要的资产。

代码丢了，还可以从 Git 仓库重新拉取。

服务挂了，可以重新部署。

但如果数据库数据丢了，影响可能非常严重。

比如：

- 用户账号丢失
    
- 订单记录丢失
    
- 支付记录丢失
    
- 审计日志丢失
    
- 文章内容丢失
    
- 业务统计结果不可信
    

所以备份不是“上线以后再考虑”的事情，而是从学习阶段就应该建立的意识。

先记住一句话：

**没有验证过恢复流程的备份，不能算真正可靠的备份。**

很多人以为只要定时生成了一个备份文件就安全了，但真实问题往往是：

- 备份文件损坏
    
- 备份文件不完整
    
- 备份里缺少某些数据库对象
    
- 不知道如何恢复
    
- 恢复时间太长
    
- 恢复后应用连接不上
    
- 备份文件和数据库版本不兼容
    
- 从来没有演练过恢复
    

所以备份至少要考虑三个问题：

|问题|含义|
|---|---|
|备份什么|是整个数据库、某几张表，还是整个数据库实例|
|什么时候备份|手动备份、定时备份、上线前备份|
|如何恢复|备份文件能不能真的还原出可用数据库|

本章主要讲 PostgreSQL 初学者最常接触的逻辑备份工具：`pg_dump`、`pg_restore` 和 `psql`。

---

### 逻辑备份与物理备份的区别

PostgreSQL 备份大体可以分成两类：

|类型|直观理解|常见工具或方式|
|---|---|---|
|逻辑备份|把数据库对象和数据导出成可重建的内容|`pg_dump`、`pg_dumpall`|
|物理备份|复制数据库底层数据文件和日志|文件系统备份、基础备份、WAL 归档|

初学阶段先重点掌握逻辑备份。

逻辑备份可以理解为：

```text
把数据库中的表结构、索引、约束、数据等导出成一份可重新导入的文件
```

它的优点是：

- 使用简单
    
- 适合迁移数据库
    
- 适合单个数据库备份
    
- 可以跨机器恢复
    
- 可以选择备份某个数据库或某些表
    
- 文件可读性相对更强，尤其是 SQL 格式
    

它的缺点是：

- 大数据库备份和恢复可能比较慢
    
- 不一定适合作为大型生产库的唯一备份方案
    
- 恢复时通常需要重新执行建表、插入、建索引等过程
    

物理备份更接近直接复制数据库底层文件，适合更大规模、更严格恢复要求的生产环境。它和 WAL、时间点恢复、高可用等内容关系更紧密，属于进阶运维方向。

本章先围绕逻辑备份展开，因为它最适合初学者建立备份和恢复的基本能力。

---

### 使用 pg_dump 备份数据库

`pg_dump` 是 PostgreSQL 中最常用的逻辑备份工具之一。

它可以备份一个数据库。

假设我们要备份前面一直使用的学习数据库：

```text
learn_pg_db
```

可以执行：

```bash
pg_dump -h localhost -p 5432 -U learn_pg -d learn_pg_db -f learn_pg_db_backup.sql
```

这条命令在做什么：

它把 `learn_pg_db` 数据库备份到一个名为 `learn_pg_db_backup.sql` 的文件中。

关键逻辑是什么：

`pg_dump` 是备份工具。

`-h localhost` 指定 PostgreSQL 服务地址。

`-p 5432` 指定端口。

`-U learn_pg` 指定连接数据库的用户。

`-d learn_pg_db` 指定要备份的数据库。

`-f learn_pg_db_backup.sql` 指定输出文件。

为什么这样写：

这是最直观的 SQL 格式备份。生成的 `.sql` 文件中通常包含重建数据库对象和插入数据所需的 SQL 语句。

运行结果或预期现象：

命令成功时通常不会输出太多内容。你可以在当前目录看到：

```text
learn_pg_db_backup.sql
```

初学者容易犯什么错：

- 忘记 `-d`，导致不知道备份的是哪个数据库。
    
- 当前用户没有足够权限读取某些表。
    
- 把备份文件保存在不安全的位置。
    
- 以为命令没有输出就是失败。很多命令成功时不会打印明显信息。
    
- 在生产环境备份时，没有确认备份文件大小和生成时间。
    

可以查看备份文件前几行：

```bash
head -n 20 learn_pg_db_backup.sql
```

这条命令在做什么：

它查看备份 SQL 文件的前 20 行。

关键逻辑是什么：

SQL 格式备份文件本质上是文本文件，可以用普通文本工具查看。

为什么这样写：

检查文件是否生成、是否看起来像 PostgreSQL dump 文件，是一个基础验证步骤。

运行结果或预期现象：

你可能会看到一些注释、数据库设置和 SQL 语句。

初学者容易犯什么错：

能打开文件不代表备份一定可恢复。真正可靠的验证方式是把它恢复到另一个数据库中测试。

---

### 备份为自定义格式

除了普通 SQL 文件，`pg_dump` 还支持自定义格式，通常使用 `-F c`。

```bash
pg_dump -h localhost -p 5432 -U learn_pg -d learn_pg_db -F c -f learn_pg_db_backup.dump
```

这条命令在做什么：

它把 `learn_pg_db` 数据库备份成 PostgreSQL 自定义格式文件 `learn_pg_db_backup.dump`。

关键逻辑是什么：

`-F c` 表示使用 custom format，也就是自定义格式。

`-f learn_pg_db_backup.dump` 指定输出文件。

为什么这样写：

自定义格式通常更适合配合 `pg_restore` 使用。它支持更灵活的恢复方式，比如选择恢复哪些对象、并行恢复等。

运行结果或预期现象：

命令成功后，会生成：

```text
learn_pg_db_backup.dump
```

初学者容易犯什么错：

自定义格式文件不是普通 SQL 文本，不适合直接用 `psql` 执行恢复。它应该使用 `pg_restore` 恢复。

可以用下面命令查看自定义格式备份包含哪些内容：

```bash
pg_restore -l learn_pg_db_backup.dump
```

这条命令在做什么：

它列出自定义格式备份文件中的对象目录。

关键逻辑是什么：

`pg_restore -l` 不会真正恢复数据，只是查看备份文件里包含哪些对象。

为什么这样写：

恢复前先查看备份内容，可以确认里面是否包含表、索引、约束、数据等对象。

运行结果或预期现象：

你会看到类似表、序列、索引、约束等对象列表。

初学者容易犯什么错：

不要把 `pg_restore -l` 当成恢复命令。它只是列出备份内容。

---

### 只备份某一张表

有时候不需要备份整个数据库，只想备份某张表。

例如只备份 `app_users` 表：

```bash
pg_dump -h localhost -p 5432 -U learn_pg -d learn_pg_db -t app_users -f app_users_backup.sql
```

这条命令在做什么：

它只备份 `learn_pg_db` 数据库中的 `app_users` 表，并输出到 `app_users_backup.sql`。

关键逻辑是什么：

`-t app_users` 表示只备份指定表。

为什么这样写：

如果只是迁移某张表、临时保存某张关键表，或者排查问题时导出局部数据，单表备份很有用。

运行结果或预期现象：

命令成功后，会生成：

```text
app_users_backup.sql
```

初学者容易犯什么错：

只备份单表时，要考虑依赖关系。例如 `posts.author_id` 依赖 `app_users.id`，如果只恢复 `posts` 而没有对应用户数据，可能触发外键问题。

如果表在特定 schema 中，可以写完整名称：

```bash
pg_dump -h localhost -p 5432 -U learn_pg -d learn_pg_db -t public.app_users -f app_users_backup.sql
```

这条命令在做什么：

它明确备份 `public` schema 下的 `app_users` 表。

关键逻辑是什么：

`public.app_users` 是表的完整限定名。

为什么这样写：

当数据库中有多个 schema，或者不同 schema 中存在同名表时，写完整表名更准确。

运行结果或预期现象：

会生成包含 `public.app_users` 相关结构和数据的备份文件。

初学者容易犯什么错：

表名大小写、schema 名称和 shell 通配符可能造成困惑。复杂场景中要特别注意命令行参数是否被 shell 解释。

---

### 只备份表结构或只备份数据

有时候我们只想备份表结构，不要数据。

可以使用 `--schema-only`：

```bash
pg_dump -h localhost -p 5432 -U learn_pg -d learn_pg_db --schema-only -f learn_pg_db_schema.sql
```

这条命令在做什么：

它只备份 `learn_pg_db` 数据库的结构，不备份表中的数据。

关键逻辑是什么：

`--schema-only` 表示只导出 schema，也就是表结构、索引、约束、视图、函数等数据库对象定义。

为什么这样写：

如果你想在新环境中创建相同表结构，但不需要真实数据，可以使用结构备份。

运行结果或预期现象：

会生成：

```text
learn_pg_db_schema.sql
```

这个文件里通常包含大量 `CREATE TABLE`、`CREATE INDEX`、`CREATE VIEW` 等语句。

初学者容易犯什么错：

这里的 schema 不是只指 `public` schema，而是指数据库结构定义。不要把 `--schema-only` 理解成“只备份某个 schema 名称”。

如果只想备份数据，不备份结构，可以使用 `--data-only`：

```bash
pg_dump -h localhost -p 5432 -U learn_pg -d learn_pg_db --data-only -f learn_pg_db_data.sql
```

这条命令在做什么：

它只备份数据，不备份表结构。

关键逻辑是什么：

`--data-only` 表示只导出表中的数据插入或复制内容。

为什么这样写：

如果目标数据库已经有相同结构，只需要导入数据，可以使用数据备份。

运行结果或预期现象：

会生成：

```text
learn_pg_db_data.sql
```

初学者容易犯什么错：

只恢复数据时，目标数据库必须已经有兼容的表结构。否则导入时会因为表不存在或字段不匹配而失败。

---

### 使用 psql 恢复 SQL 格式备份

如果备份文件是普通 SQL 格式，例如：

```text
learn_pg_db_backup.sql
```

通常可以用 `psql` 恢复。

建议不要直接恢复到原数据库，初学阶段可以创建一个新的测试数据库：

```bash
createdb -h localhost -p 5432 -U learn_pg learn_pg_restore_test
```

这条命令在做什么：

它创建一个名为 `learn_pg_restore_test` 的新数据库，用来测试恢复。

关键逻辑是什么：

`createdb` 创建数据库。

`learn_pg_restore_test` 是新数据库名。

为什么这样写：

恢复测试不应该直接覆盖原数据库。先恢复到新数据库，可以验证备份是否可用，也避免破坏当前学习数据。

运行结果或预期现象：

命令成功时通常没有明显输出。

初学者容易犯什么错：

如果数据库已经存在，会报错。可以换一个新名称，或者确认后删除旧测试库再创建。

恢复 SQL 文件：

```bash
psql -h localhost -p 5432 -U learn_pg -d learn_pg_restore_test -f learn_pg_db_backup.sql
```

这条命令在做什么：

它把 `learn_pg_db_backup.sql` 中的 SQL 语句执行到 `learn_pg_restore_test` 数据库中。

关键逻辑是什么：

`psql` 是客户端工具。

`-d learn_pg_restore_test` 指定恢复目标数据库。

`-f learn_pg_db_backup.sql` 表示从文件读取 SQL 并执行。

为什么这样写：

SQL 格式备份本质上是一组 SQL 语句，所以可以通过 `psql` 执行恢复。

运行结果或预期现象：

你会看到一系列 `CREATE TABLE`、`INSERT`、`COPY`、`CREATE INDEX` 等输出。

恢复完成后，可以连接测试库检查：

```bash
psql -h localhost -p 5432 -U learn_pg -d learn_pg_restore_test
```

然后执行：

```sql
\dt
```

查看表是否恢复成功。

初学者容易犯什么错：

- 把 SQL 格式备份拿去用 `pg_restore` 恢复。
    
- 恢复到已有对象的数据库，导致对象已存在错误。
    
- 没有检查恢复结果，只看到命令跑完就以为成功。
    
- 目标数据库用户权限不足，导致部分对象无法创建。
    

---

### 使用 pg_restore 恢复自定义格式备份

如果备份文件是自定义格式，例如：

```text
learn_pg_db_backup.dump
```

应该使用 `pg_restore`。

先创建恢复测试数据库：

```bash
createdb -h localhost -p 5432 -U learn_pg learn_pg_restore_custom_test
```

这条命令在做什么：

它创建一个新的测试数据库，用来恢复自定义格式备份。

关键逻辑是什么：

自定义格式备份通常恢复到一个已经存在的数据库中。

为什么这样写：

和 SQL 格式恢复一样，先恢复到测试库可以验证备份，不影响原数据库。

运行结果或预期现象：

成功时通常没有明显输出。

初学者容易犯什么错：

目标数据库不存在时，`pg_restore -d` 通常不能凭空把它创建出来，除非使用特定方式和备份选项。初学阶段先手动创建目标库更清晰。

执行恢复：

```bash
pg_restore -h localhost -p 5432 -U learn_pg -d learn_pg_restore_custom_test learn_pg_db_backup.dump
```

这条命令在做什么：

它把 `learn_pg_db_backup.dump` 恢复到 `learn_pg_restore_custom_test` 数据库中。

关键逻辑是什么：

`pg_restore` 用来恢复非纯 SQL 格式的备份。

`-d learn_pg_restore_custom_test` 指定目标数据库。

最后的 `learn_pg_db_backup.dump` 是备份文件。

为什么这样写：

自定义格式备份需要由 `pg_restore` 解析和恢复。

运行结果或预期现象：

恢复过程中可能输出创建对象、恢复数据、创建索引等信息。

初学者容易犯什么错：

不要用 `psql -f learn_pg_db_backup.dump` 去恢复自定义格式文件。它不是普通 SQL 文本，不能直接用 `psql` 执行。

可以使用 `--clean` 在恢复前删除目标数据库中已有对象：

```bash
pg_restore -h localhost -p 5432 -U learn_pg -d learn_pg_restore_custom_test --clean learn_pg_db_backup.dump
```

这条命令在做什么：

它在恢复对象前，尝试先删除目标数据库中已有的对应对象。

关键逻辑是什么：

`--clean` 会生成删除已有对象的操作，例如 `DROP TABLE`、`DROP INDEX` 等。

为什么这样写：

如果目标数据库里已经有同名表或对象，直接恢复可能报“对象已存在”。`--clean` 可以帮助先清理再恢复。

运行结果或预期现象：

可能会看到一些 `DROP` 和 `CREATE` 相关输出。

初学者容易犯什么错：

`--clean` 可能删除目标库中已有对象。不要在不确认的情况下对生产数据库使用。恢复前要确认目标库是否可以被清理。

---

### 备份与恢复中的角色和权限问题

备份恢复不仅涉及表和数据，还可能涉及角色、权限、所有者。

例如，一个备份文件中可能包含：

```text
ALTER TABLE public.posts OWNER TO learn_pg;
GRANT SELECT ON TABLE public.posts TO readonly_role;
```

如果目标环境中没有 `learn_pg` 或 `readonly_role`，恢复时可能出现错误。

这类问题在迁移数据库时很常见。

可以使用 `--no-owner` 避免恢复对象所有者：

```bash
pg_restore -h localhost -p 5432 -U learn_pg -d learn_pg_restore_custom_test --no-owner learn_pg_db_backup.dump
```

这条命令在做什么：

它恢复备份文件时，不尝试恢复对象原来的所有者信息。

关键逻辑是什么：

`--no-owner` 表示恢复出来的对象通常会归当前执行恢复的用户所有。

为什么这样写：

当源环境和目标环境的角色不一致时，`--no-owner` 可以减少所有者不存在导致的恢复问题。

运行结果或预期现象：

恢复过程会跳过设置原始所有者。

初学者容易犯什么错：

`--no-owner` 会影响对象所有权。恢复后需要确认目标环境中的用户和权限是否符合预期。

普通 SQL 格式备份也可以在备份时使用 `--no-owner`：

```bash
pg_dump -h localhost -p 5432 -U learn_pg -d learn_pg_db --no-owner -f learn_pg_db_no_owner.sql
```

这条命令在做什么：

它导出数据库时，不包含恢复对象所有者的语句。

关键逻辑是什么：

`--no-owner` 让备份文件更容易恢复到角色不同的环境。

为什么这样写：

开发环境、测试环境、生产环境中的数据库用户名可能不同。去掉所有者信息可以提高迁移灵活性。

运行结果或预期现象：

会生成一个不包含对象所有者设置的 SQL 备份文件。

初学者容易犯什么错：

去掉所有者不等于自动配置好所有权限。恢复后仍然可能需要重新执行授权脚本。

---

### 使用 pg_dumpall 备份全局对象

`pg_dump` 备份的是单个数据库。

但 PostgreSQL 里还有一些全局对象，例如：

- 角色
    
- 表空间
    
- 部分全局权限信息
    

这些不是某一个数据库内部的普通表。

如果需要备份整个 PostgreSQL 实例中的全局对象，可以使用 `pg_dumpall`。

例如只备份全局对象：

```bash
pg_dumpall -h localhost -p 5432 -U postgres --globals-only -f globals_backup.sql
```

这条命令在做什么：

它备份 PostgreSQL 实例中的全局对象，例如角色和权限相关信息，并输出到 `globals_backup.sql`。

关键逻辑是什么：

`pg_dumpall` 用于整个 PostgreSQL 集群层面的导出。

`--globals-only` 表示只导出全局对象，不导出每个数据库的数据。

`-U postgres` 使用具有足够权限的用户执行。

为什么这样写：

迁移数据库时，光有数据库表和数据可能不够。如果目标环境缺少角色，恢复数据库时可能出现所有者或权限问题。

运行结果或预期现象：

会生成：

```text
globals_backup.sql
```

其中可能包含 `CREATE ROLE`、`ALTER ROLE` 等语句。

初学者容易犯什么错：

不要把 `pg_dump` 和 `pg_dumpall` 混淆。`pg_dump` 备份单个数据库，`pg_dumpall` 可以导出整个实例相关内容。真实生产环境中要谨慎处理角色密码和权限信息。

恢复全局对象通常可以用 `psql` 执行：

```bash
psql -h localhost -p 5432 -U postgres -f globals_backup.sql
```

这条命令在做什么：

它把 `globals_backup.sql` 中的全局对象创建语句执行到目标 PostgreSQL 实例中。

关键逻辑是什么：

全局对象不是恢复到某个具体业务数据库，而是作用于 PostgreSQL 实例。

为什么这样写：

目标环境需要先有相应角色和权限，后续数据库恢复才更顺利。

运行结果或预期现象：

会看到角色创建、修改等语句执行输出。

初学者容易犯什么错：

全局对象恢复可能影响目标实例已有角色。不要在不了解内容的情况下直接对生产实例执行。

---

### 迁移数据库时的基本流程

数据库迁移是备份恢复的常见应用。

比如：

```text
从本地迁移到云服务器

从旧服务器迁移到新服务器

从测试环境复制数据到开发环境

从 PostgreSQL 旧版本迁移到新版本
```

一个基础迁移流程可以是：

```text
1. 确认源数据库版本和目标数据库版本
2. 确认需要迁移哪些数据库、角色、权限和扩展
3. 在源库执行备份
4. 把备份文件安全传输到目标机器
5. 在目标库创建角色和数据库
6. 恢复备份
7. 检查表、数据量、索引、权限
8. 修改应用连接配置
9. 做功能验证
10. 保留旧库一段时间，确认无误后再下线
```

例如从源库导出：

```bash
pg_dump -h old-host -p 5432 -U learn_pg -d learn_pg_db -F c -f learn_pg_db_migration.dump
```

这条命令在做什么：

它从旧服务器 `old-host` 上导出 `learn_pg_db` 数据库，并保存为自定义格式备份文件。

关键逻辑是什么：

`-h old-host` 指向源 PostgreSQL 服务。

`-F c` 使用自定义格式，方便后续用 `pg_restore` 恢复。

为什么这样写：

自定义格式适合迁移场景，恢复时更灵活。

运行结果或预期现象：

会生成：

```text
learn_pg_db_migration.dump
```

初学者容易犯什么错：

迁移前没有确认源库是否仍在写入数据。如果备份过程中源库继续发生变化，需要考虑业务停机、只读窗口或更专业的迁移方案。

把文件传到新服务器后，在目标库恢复：

```bash
createdb -h new-host -p 5432 -U learn_pg learn_pg_db
```

这条命令在做什么：

它在新服务器 `new-host` 上创建目标数据库 `learn_pg_db`。

关键逻辑是什么：

恢复前先准备一个目标数据库。

为什么这样写：

`pg_restore -d` 通常需要目标数据库已经存在。

运行结果或预期现象：

成功时通常没有明显输出。

初学者容易犯什么错：

目标数据库名和应用配置中的数据库名要保持一致，或者迁移后同步修改应用连接配置。

执行恢复：

```bash
pg_restore -h new-host -p 5432 -U learn_pg -d learn_pg_db --no-owner learn_pg_db_migration.dump
```

这条命令在做什么：

它把迁移备份恢复到新服务器上的 `learn_pg_db` 数据库中。

关键逻辑是什么：

`--no-owner` 避免源库对象所有者在目标环境不存在时导致问题。

为什么这样写：

迁移到新环境时，角色名称可能不完全一致，去掉所有者信息可以减少恢复阻碍。

运行结果或预期现象：

恢复完成后，目标数据库应包含源库中的表结构和数据。

初学者容易犯什么错：

恢复成功不等于迁移完成。还要验证数据量、索引、权限、扩展、应用连接和核心功能。

可以检查表数量：

```sql
\dt
```

检查关键表数据量：

```sql
SELECT COUNT(*) AS user_count FROM app_users;
SELECT COUNT(*) AS post_count FROM posts;
```

这两条 SQL 在做什么：

它们分别统计用户表和文章表的数据量。

关键逻辑是什么：

通过和源库对比关键表行数，可以初步确认数据是否完整。

为什么这样写：

迁移后必须做数据校验，不能只看恢复命令有没有报错。

运行结果或预期现象：

目标库中的行数应该和源库备份时的行数一致。

初学者容易犯什么错：

只验证应用能启动，不验证关键表数据。应用能连上数据库，不代表数据完整。

---

### 迁移时要注意扩展、函数和触发器

前面我们学习过：

- 视图
    
- 函数
    
- 触发器
    
- 枚举类型
    
- 全文索引
    
- JSONB
    
- 数组
    

这些对象通常都属于数据库结构的一部分，会被 `pg_dump` 导出。

但有些 PostgreSQL 扩展需要目标环境提前支持。

例如，如果你使用了某些扩展：

```sql
CREATE EXTENSION IF NOT EXISTS pg_trgm;
```

这段 SQL 在做什么：

它启用 `pg_trgm` 扩展，常用于三元组匹配、模糊搜索等场景。

关键逻辑是什么：

扩展需要 PostgreSQL 实例中已经安装对应扩展文件，数据库中才能创建。

为什么这样写：

一些高级索引或搜索能力依赖扩展。迁移时目标环境也必须支持这些扩展。

运行结果或预期现象：

如果扩展可用，会看到：

```text
CREATE EXTENSION
```

初学者容易犯什么错：

源库有扩展，目标库没有安装扩展支持，恢复时可能失败。迁移前要检查源库使用了哪些扩展。

查看当前数据库扩展：

```sql
\dx
```

这条命令在做什么：

它在 `psql` 中列出当前数据库已安装的扩展。

关键逻辑是什么：

`\dx` 是 `psql` 元命令，用来查看扩展列表。

为什么这样写：

迁移前查看扩展，可以提前确认目标环境是否需要安装相同扩展。

运行结果或预期现象：

你可能看到 `plpgsql`，也可能看到其他扩展。

初学者容易犯什么错：

只迁移表和数据，忘记扩展、函数、触发器、视图等对象。结果应用运行时某些查询或函数调用失败。

---

### 备份文件的安全

备份文件本身也很敏感。

因为备份文件里可能包含：

- 用户邮箱
    
- 手机号
    
- 地址
    
- 订单
    
- 支付记录
    
- 内部业务数据
    
- 密码哈希
    
- 日志信息
    
- 权限结构
    

所以备份文件不能随便放。

应该注意：

|风险|建议|
|---|---|
|备份文件被下载|控制文件权限|
|备份文件泄露到 Git|不要提交备份文件|
|本地长期保存生产备份|使用加密和访问控制|
|备份文件无人清理|设置保留策略|
|备份传输被截获|使用安全传输方式|

错误示例：

```bash
git add learn_pg_db_backup.sql
git commit -m "add database backup"
```

这两条命令在做什么：

它们把数据库备份文件加入 Git 仓库并提交。

关键逻辑是什么：

备份文件会进入代码版本历史。

为什么这是危险做法：

即使后续删除文件，它也可能仍然存在于 Git 历史中。数据库备份通常包含敏感数据，不应该提交到代码仓库。

运行结果或预期现象：

命令可能成功，但安全风险很高。

初学者容易犯什么错：

觉得“只是测试数据”就随手提交。真实项目中，测试库也可能包含从生产脱敏不完整的数据。

更好的做法是把备份文件加入 `.gitignore`：

```text
*.sql
*.dump
backups/
```

这段配置在做什么：

它让 Git 默认忽略 `.sql`、`.dump` 文件和 `backups/` 目录。

关键逻辑是什么：

`.gitignore` 可以防止误提交备份文件。

为什么这样写：

减少敏感数据进入代码仓库的风险。

运行结果或预期现象：

这些文件不会被 `git status` 显示为待提交文件，除非之前已经被 Git 跟踪。

初学者容易犯什么错：

`.gitignore` 只对尚未被跟踪的文件生效。如果文件已经提交过，需要额外从 Git 跟踪中移除，并处理历史泄露问题。

---

### 备份策略的基本建议

初学阶段可以先建立几个简单但实用的备份习惯。

**第一，上线前备份**

每次执行高风险变更前，先备份。

高风险变更包括：

- 删除表
    
- 修改大量数据
    
- 改表结构
    
- 批量导入数据
    
- 执行迁移脚本
    
- 升级 PostgreSQL
    
- 清理历史数据
    

例如：

```bash
pg_dump -h localhost -p 5432 -U learn_pg -d learn_pg_db -F c -f before_migration.dump
```

这条命令在做什么：

它在迁移前生成一份数据库备份。

关键逻辑是什么：

备份文件名 `before_migration.dump` 表达了它的用途。

为什么这样写：

如果迁移脚本出错，可以用这份备份恢复到迁移前状态。

运行结果或预期现象：

会生成迁移前备份文件。

初学者容易犯什么错：

只在出问题后才想起备份。备份必须发生在高风险操作之前。

**第二，定期备份**

学习阶段可以手动备份，生产环境应该定期自动备份。

例如每天凌晨备份：

```text
每天 02:00 备份业务数据库
保留最近 7 天备份
每周保留一份周备份
每月保留一份月备份
```

这不是 PostgreSQL 命令，而是一种策略思路。

为什么这样做：

数据问题不一定当天发现。如果只保留最近一次备份，可能已经把错误数据也备份进去了。

初学者容易犯什么错：

只保留一份最新备份。这样一旦最新备份也有问题，就没有其他恢复点。

**第三，定期恢复演练**

备份是否可靠，要通过恢复验证。

可以定期做：

```text
从最新备份恢复到测试数据库
检查关键表行数
运行核心查询
启动应用连接测试库验证功能
记录恢复耗时
```

为什么这样做：

真正事故发生时，不应该第一次尝试恢复。提前演练可以暴露权限、脚本、版本、数据完整性等问题。

初学者容易犯什么错：

只检查备份文件是否存在，不做恢复演练。

**第四，备份要离开原机器**

如果备份文件和数据库在同一台机器、同一个磁盘上，磁盘损坏时可能一起丢失。

更安全的做法是：

- 本机生成备份
    
- 传输到另一台机器或对象存储
    
- 控制访问权限
    
- 定期清理过期备份
    
- 必要时加密保存
    

初学者容易犯什么错：

把备份文件放在数据库服务器同一个目录下就觉得安全。它只能防误删部分数据，不能防整机故障。

---

### 本章小结

这一章我们学习了 PostgreSQL 的备份、恢复和迁移基础。

你需要重点掌握：

- 备份是数据库学习和生产使用中的必修课。
    
- 没有验证恢复流程的备份不可靠。
    
- 逻辑备份适合初学者掌握，常用工具是 `pg_dump`。
    
- SQL 格式备份可以用 `psql -f` 恢复。
    
- 自定义格式备份适合用 `pg_restore` 恢复。
    
- `pg_dump -F c` 可以生成自定义格式备份。
    
- `--schema-only` 只备份结构。
    
- `--data-only` 只备份数据。
    
- `-t` 可以备份指定表。
    
- `--no-owner` 可以减少跨环境恢复时的角色所有者问题。
    
- `pg_dumpall --globals-only` 可以备份角色等全局对象。
    
- 迁移数据库时要关注角色、权限、扩展、函数、触发器、索引和数据量校验。
    
- 备份文件本身包含敏感数据，不能随便提交到 Git 或公开存放。
    
- 高风险操作前要备份。
    
- 生产环境要有定期备份和恢复演练。
    
- 备份文件最好保存在数据库服务器之外的安全位置。
    

到这里，我们已经补上了 PostgreSQL 生产使用中非常关键的一块能力：数据出问题时如何恢复。

下一章会集中整理常见问题与排查思路。前面我们已经遇到过连接失败、权限不足、SQL 语法错误、数据类型不匹配、锁等待、慢查询等问题。下一章会把这些问题按类别组织起来，帮助你建立一套从报错信息定位问题的基本方法。
## 第 16 章 常见问题与排查思路：从报错信息找到解决方向

前面我们已经学习了 PostgreSQL 的核心入门内容：安装连接、建表、查询、事务、索引、权限、备份与恢复。

但真实学习和开发中，最常见的情况不是“一路顺利”，而是不断遇到各种报错：

```text
connection refused
password authentication failed
syntax error
relation does not exist
permission denied
duplicate key value violates unique constraint
invalid input syntax
query is slow
transaction is waiting
```

初学者遇到这些错误时，很容易直接复制报错去搜索。但更重要的是建立一套排查思路。

这一章会按问题类型整理 PostgreSQL 中最常见的错误和排查方向。

重点不是背错误信息，而是学会判断：

**这是连接问题、SQL 问题、权限问题、数据问题、性能问题，还是并发问题。**

---

### 连接失败类问题

连接失败通常发生在你还没有真正进入数据库之前。

也就是说，SQL 还没有执行，问题出在客户端和 PostgreSQL 服务端之间。

常见连接命令是：

```bash
psql -h localhost -p 5432 -U learn_pg -d learn_pg_db
```

这条命令在做什么：

它使用 `learn_pg` 用户连接本机 `5432` 端口上的 `learn_pg_db` 数据库。

关键逻辑是什么：

`-h localhost` 指定主机。

`-p 5432` 指定端口。

`-U learn_pg` 指定数据库用户。

`-d learn_pg_db` 指定数据库名。

为什么这样写：

连接 PostgreSQL 通常需要主机、端口、用户、密码和数据库名。任何一个信息错了，都可能导致连接失败。

运行结果或预期现象：

连接成功后，会进入类似下面的提示符：

```text
learn_pg_db=>
```

初学者容易犯什么错：

- 把数据库用户密码和电脑登录密码混淆。
    
- 忘记指定 `-U`，导致 PostgreSQL 尝试使用当前操作系统用户名登录。
    
- 数据库服务没有启动。
    
- 数据库名写错。
    
- Docker 容器没有运行或端口没有映射出来。
    

如果看到：

```text
connection refused
```

通常说明客户端无法连接到 PostgreSQL 服务。

可以先检查服务是否可用：

```bash
pg_isready -h localhost -p 5432
```

这条命令在做什么：

它检查本机 `5432` 端口上的 PostgreSQL 是否正在接受连接。

关键逻辑是什么：

`pg_isready` 不负责登录查询数据，只检查服务连接状态。

为什么这样写：

如果服务都没有响应，就不应该先怀疑 SQL、权限或表结构问题。

运行结果或预期现象：

服务正常时可能看到：

```text
localhost:5432 - accepting connections
```

如果服务没有响应，可能看到：

```text
localhost:5432 - no response
```

初学者容易犯什么错：

看到 `no response` 后继续修改 SQL。此时 SQL 根本还没执行，应该先启动服务、检查端口、检查 Docker 容器或防火墙。

如果使用 Linux，可以查看服务状态：

```bash
sudo systemctl status postgresql
```

这条命令在做什么：

它查看 PostgreSQL 系统服务是否正在运行。

关键逻辑是什么：

`systemctl status` 用于检查服务状态。

为什么这样写：

连接失败时，先确认服务端是否启动，是最基础的排查步骤。

运行结果或预期现象：

如果正常运行，可能看到：

```text
active (running)
```

初学者容易犯什么错：

不同系统中 PostgreSQL 服务名可能不同。某些环境里服务名可能带版本号。Docker 场景中也不能用这个命令检查容器内服务，而应该用 `docker ps`。

如果是 Docker 运行 PostgreSQL，可以检查容器：

```bash
docker ps
```

这条命令在做什么：

它列出当前正在运行的 Docker 容器。

关键逻辑是什么：

如果 PostgreSQL 容器不在运行列表里，说明它没有运行，客户端自然连不上。

为什么这样写：

Docker 环境中，PostgreSQL 服务运行在容器里。连接失败时，要先确认容器是否启动。

运行结果或预期现象：

你应该能看到类似 `postgres` 或你自定义名称的容器。

初学者容易犯什么错：

- 容器已经退出，但自己以为还在运行。
    
- 容器端口没有映射到宿主机。
    
- 本机已有 PostgreSQL 占用 `5432`，导致 Docker 映射失败。
    
- 连接到了本机 PostgreSQL，而不是容器里的 PostgreSQL。
    

如果看到：

```text
password authentication failed
```

说明服务端能连上，但用户名或密码不对。

可以明确指定用户和数据库：

```bash
psql -h localhost -p 5432 -U postgres -d postgres
```

这条命令在做什么：

它使用默认管理员用户 `postgres` 连接默认数据库 `postgres`。

关键逻辑是什么：

这能帮助你确认管理员账号是否可用，再进一步排查普通用户。

为什么这样写：

如果普通用户登录失败，先用管理员用户检查角色是否存在、密码是否需要重置、权限是否正确。

运行结果或预期现象：

密码正确时会进入 `postgres=#` 提示符。

初学者容易犯什么错：

以为用户名是 `postgres`，密码就一定也是 `postgres`。密码取决于安装或创建用户时的设置。

---

### SQL 语法错误

SQL 语法错误通常会包含：

```text
syntax error at or near ...
```

这类错误说明 PostgreSQL 已经接收到了 SQL，但无法理解它的语法。

最常见的是忘记分号。

错误示例：

```sql
SELECT id, username, email
FROM app_users
```

这段 SQL 在做什么：

它想查询 `app_users` 表中的用户 ID、用户名和邮箱。

关键逻辑是什么：

在 `psql` 中，一条 SQL 通常需要用英文分号 `;` 结束。

为什么这是错误写法：

没有分号时，`psql` 可能认为你还没输入完 SQL，于是继续等待输入。

运行结果或预期现象：

提示符可能从：

```text
learn_pg_db=>
```

变成：

```text
learn_pg_db->
```

这表示 `psql` 还在等待你继续输入。

初学者容易犯什么错：

看到提示符变化后以为数据库卡住了。其实只需要补一个分号：

```sql
;
```

正确写法是：

```sql
SELECT id, username, email
FROM app_users;
```

这段 SQL 在做什么：

它完整查询 `app_users` 表中的三个字段。

关键逻辑是什么：

末尾的 `;` 告诉 `psql`：这条 SQL 已经结束，可以执行。

为什么这样写：

这是在命令行客户端中执行 SQL 的基础习惯。

运行结果或预期现象：

如果表存在并且有权限，会返回用户数据。

初学者容易犯什么错：

使用中文分号 `；`。SQL 中应该使用英文分号 `;`。

另一个常见问题是字符串引号写错。

错误示例：

```sql
SELECT id, username, email
FROM app_users
WHERE email = "alice@example.com";
```

这段 SQL 在做什么：

它想查询邮箱为 `alice@example.com` 的用户。

关键逻辑是什么：

在 PostgreSQL 中，双引号通常用于标识符，例如表名、字段名；单引号用于字符串值。

为什么这是错误写法：

`"alice@example.com"` 会被 PostgreSQL 当成一个字段名或标识符，而不是字符串。

运行结果或预期现象：

可能报错：

```text
ERROR:  column "alice@example.com" does not exist
```

初学者容易犯什么错：

把 JavaScript、Python 或 Java 中的字符串习惯带到 SQL 里。SQL 字符串通常用单引号。

正确写法：

```sql
SELECT id, username, email
FROM app_users
WHERE email = 'alice@example.com';
```

这段 SQL 在做什么：

它查询邮箱等于 `alice@example.com` 的用户。

关键逻辑是什么：

`'alice@example.com'` 是字符串值。

为什么这样写：

SQL 中字符串比较应该使用单引号包裹文本值。

运行结果或预期现象：

如果用户存在，会返回对应行；如果不存在，返回 0 行。

初学者容易犯什么错：

复制代码时，引号可能被文档工具自动转换成弯引号，例如 `‘alice@example.com’`。这也可能导致语法错误。

字段之间忘记逗号也很常见。

错误示例：

```sql
SELECT id username email
FROM app_users;
```

这段 SQL 在做什么：

它想查询三个字段，但字段之间没有用逗号分隔。

关键逻辑是什么：

`SELECT` 多个字段时，字段之间要用英文逗号。

为什么这是错误写法：

数据库无法明确区分你要返回哪些字段。

运行结果或预期现象：

可能出现语法错误，或被解释成别名导致结果不是你想要的。

初学者容易犯什么错：

以为换行就能分隔字段。SQL 中换行主要是为了可读性，字段分隔仍然需要逗号。

正确写法：

```sql
SELECT id, username, email
FROM app_users;
```

这段 SQL 在做什么：

它查询 `id`、`username` 和 `email` 三个字段。

关键逻辑是什么：

字段之间用逗号分隔。

为什么这样写：

这是 `SELECT` 多字段查询的标准写法。

运行结果或预期现象：

返回包含三列的结果集。

初学者容易犯什么错：

最后一个字段后面不要多写逗号：

```sql
SELECT id, username, email,
FROM app_users;
```

这也是常见语法错误。

---

### relation does not exist：表或对象不存在

常见报错：

```text
ERROR:  relation "app_user" does not exist
```

这里的 `relation` 可以理解为数据库对象，最常见是表或视图。

错误示例：

```sql
SELECT id, username, email
FROM app_user;
```

这段 SQL 在做什么：

它试图从 `app_user` 表中查询数据。

关键逻辑是什么：

前面我们创建的表名是 `app_users`，不是 `app_user`。

为什么这是错误写法：

表名写错了，PostgreSQL 找不到这个表。

运行结果或预期现象：

会报：

```text
ERROR:  relation "app_user" does not exist
```

初学者容易犯什么错：

表名少写 `s`、大小写不一致、连错数据库、忘记 schema，都会导致类似错误。

可以先查看当前数据库有哪些表：

```sql
\dt
```

这条命令在做什么：

它列出当前数据库中可见的表。

关键逻辑是什么：

`\dt` 是 `psql` 元命令，用来查看表列表。

为什么这样写：

当你不确定表是否存在或表名怎么写时，不要猜，先查看。

运行结果或预期现象：

你可能会看到：

```text
 public | app_users | table | learn_pg
 public | posts     | table | learn_pg
```

初学者容易犯什么错：

`\dt` 只能在 `psql` 中使用。图形化工具或后端代码里不一定支持。

如果表在某个 schema 中，可以写完整名称：

```sql
SELECT id, username, email
FROM public.app_users;
```

这段 SQL 在做什么：

它从 `public` schema 下的 `app_users` 表查询数据。

关键逻辑是什么：

`public.app_users` 是完整表名，包含 schema 名称和表名。

为什么这样写：

当数据库中有多个 schema，或者搜索路径不明确时，写完整名称可以减少歧义。

运行结果或预期现象：

如果表存在并有权限，会返回数据。

初学者容易犯什么错：

只知道表名，不知道 schema。真实项目中，表不一定都在 `public` schema 中。

---

### 权限不足问题

权限错误通常会出现：

```text
permission denied
```

例如：

```text
ERROR:  permission denied for table posts
```

这说明你已经连接到了数据库，也写了合法 SQL，但当前用户没有权限执行这个操作。

比如使用 `app_user` 执行：

```sql
DELETE FROM posts
WHERE id = 1;
```

这段 SQL 在做什么：

它试图删除 ID 为 1 的文章。

关键逻辑是什么：

`DELETE` 需要当前用户拥有 `posts` 表的删除权限。

为什么可能失败：

上一章我们讲过，权限是按操作类型控制的。用户可能有 `SELECT` 权限，但没有 `DELETE` 权限。

运行结果或预期现象：

如果没有权限，会报：

```text
ERROR:  permission denied for table posts
```

初学者容易犯什么错：

看到权限错误后直接切换超级用户执行。这样虽然能绕过问题，但不利于排查真实权限配置，也可能掩盖安全风险。

管理员可以授予删除权限：

```sql
GRANT DELETE ON TABLE posts TO app_user;
```

这段 SQL 在做什么：

它授予 `app_user` 对 `posts` 表的删除权限。

关键逻辑是什么：

`GRANT DELETE` 表示授予删除能力。

`ON TABLE posts` 表示权限作用于 `posts` 表。

为什么这样写：

如果业务确实允许应用用户删除文章，就可以授予对应权限。

运行结果或预期现象：

执行成功后会看到：

```text
GRANT
```

初学者容易犯什么错：

不要为了省事直接授予所有权限。应该先确认应用是否真的需要物理删除能力。如果业务使用软删除，可能只需要 `UPDATE` 权限。

如果只是查询失败，可以授予 `SELECT`：

```sql
GRANT SELECT ON TABLE posts TO app_user;
```

这段 SQL 在做什么：

它允许 `app_user` 查询 `posts` 表。

关键逻辑是什么：

`SELECT` 只代表查询权限，不包括插入、更新或删除。

为什么这样写：

只读用户或分析用户通常只需要 `SELECT` 权限。

运行结果或预期现象：

授权后，`app_user` 可以查询 `posts` 表。

初学者容易犯什么错：

如果仍然报 schema 权限错误，还需要检查：

```sql
GRANT USAGE ON SCHEMA public TO app_user;
```

这段 SQL 在做什么：

它授予 `app_user` 使用 `public` schema 的权限。

关键逻辑是什么：

访问表前，用户还需要能使用表所在的 schema。

为什么这样写：

权限排查要分层：数据库连接权限、schema 权限、表权限、序列权限。

运行结果或预期现象：

执行成功后会看到：

```text
GRANT
```

初学者容易犯什么错：

只给表权限，忘记 schema 权限。这样用户可能仍然无法访问对象。

插入自增 ID 表时报：

```text
permission denied for sequence
```

可以授予序列权限：

```sql
GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA public TO app_user;
```

这段 SQL 在做什么：

它允许 `app_user` 使用 `public` schema 中已有序列。

关键逻辑是什么：

自增主键可能依赖序列生成新 ID。

为什么这样写：

用户有表的 `INSERT` 权限，不代表一定有序列使用权限。

运行结果或预期现象：

授权后，插入使用自增 ID 的表时不再因为序列权限失败。

初学者容易犯什么错：

把序列权限错误误认为表权限错误。看到 `sequence` 时，要想到自增 ID 背后的序列。

---

### 数据类型不匹配

数据类型错误通常出现在插入、更新或条件比较时。

常见报错：

```text
invalid input syntax for type bigint
```

错误示例：

```sql
SELECT id, username
FROM app_users
WHERE id = 'abc';
```

这段 SQL 在做什么：

它试图查询 ID 等于 `'abc'` 的用户。

关键逻辑是什么：

`id` 是 `BIGINT` 类型，应该和数字比较。

为什么这是错误写法：

`'abc'` 无法转换成整数，所以 PostgreSQL 报类型转换错误。

运行结果或预期现象：

会报类似：

```text
ERROR:  invalid input syntax for type bigint: "abc"
```

初学者容易犯什么错：

从接口参数中拿到的值默认是字符串，没有校验就直接拼进 SQL。后端应该先验证参数类型。

正确写法：

```sql
SELECT id, username
FROM app_users
WHERE id = 1;
```

这段 SQL 在做什么：

它查询 ID 等于 1 的用户。

关键逻辑是什么：

数字字段和数字值比较。

为什么这样写：

字段类型和比较值类型一致，SQL 更清晰，也更不容易出错。

运行结果或预期现象：

如果 ID 为 1 的用户存在，会返回对应行；否则返回 0 行。

初学者容易犯什么错：

不要把所有输入都当字符串。SQL 中数字、布尔值、日期时间、JSON 都有自己的类型规则。

布尔类型也常出错。

错误示例：

```sql
SELECT id, username
FROM app_users
WHERE is_active = 'yes';
```

这段 SQL 在做什么：

它想查询启用用户，但把布尔值写成了字符串 `'yes'`。

关键逻辑是什么：

`is_active` 是 `BOOLEAN` 类型，应该使用 `TRUE` 或 `FALSE`。

为什么这是不推荐写法：

字符串和布尔值混用会让 SQL 含义不清，某些值还可能无法转换。

运行结果或预期现象：

可能报类型错误，也可能因类型转换行为导致结果不符合预期。

初学者容易犯什么错：

把前端显示文案和数据库真实值混在一起。页面上显示“启用/禁用”，数据库中应该保存 `TRUE/FALSE` 或明确状态值。

正确写法：

```sql
SELECT id, username
FROM app_users
WHERE is_active = TRUE;
```

这段 SQL 在做什么：

它查询所有启用用户。

关键逻辑是什么：

`TRUE` 是布尔值，不是字符串。

为什么这样写：

字段类型和查询条件类型一致，表达清楚。

运行结果或预期现象：

返回 `is_active` 为真值的用户。

初学者容易犯什么错：

不要写成 `'TRUE'`。虽然某些情况下 PostgreSQL 可能转换，但初学阶段应养成类型清晰的写法。

JSONB 类型也容易写错。

错误示例：

```sql
INSERT INTO user_settings (user_id, preferences)
VALUES (1, '{theme: "dark"}');
```

这段 SQL 在做什么：

它试图插入一份用户偏好设置。

关键逻辑是什么：

`preferences` 是 `JSONB` 类型，需要合法 JSON。

为什么这是错误写法：

JSON 的键名必须使用双引号。`{theme: "dark"}` 不是合法 JSON。

运行结果或预期现象：

会报 JSON 解析错误。

初学者容易犯什么错：

把 JavaScript 对象写法当成 JSON。JSON 比 JavaScript 对象字面量更严格。

正确写法：

```sql
INSERT INTO user_settings (user_id, preferences)
VALUES (1, '{"theme": "dark"}');
```

这段 SQL 在做什么：

它插入合法 JSONB 数据，内容是主题设置。

关键逻辑是什么：

JSON 字符串中的键名和值都使用双引号。

为什么这样写：

这是合法 JSON，可以被 PostgreSQL 转换为 JSONB。

运行结果或预期现象：

如果用户 ID 存在，并且没有主键冲突，会插入成功。

初学者容易犯什么错：

如果 `user_id` 是主键，重复插入同一个 `user_id` 会报唯一冲突。这是数据约束问题，不是 JSON 格式问题。

---

### 约束冲突：数据不符合规则

约束错误说明 SQL 语法没问题，但数据违反了表规则。

最常见的是唯一约束冲突：

```text
duplicate key value violates unique constraint
```

错误示例：

```sql
INSERT INTO app_users (username, email, display_name)
VALUES ('alice2', 'alice@example.com', 'Another Alice');
```

这段 SQL 在做什么：

它试图插入一个新用户，但邮箱使用了已经存在的 `alice@example.com`。

关键逻辑是什么：

`app_users.email` 有唯一约束：

```sql
email TEXT NOT NULL UNIQUE
```

为什么这是错误写法：

邮箱不能重复。数据库会拒绝违反唯一规则的数据。

运行结果或预期现象：

会报：

```text
ERROR:  duplicate key value violates unique constraint
```

初学者容易犯什么错：

以为是 PostgreSQL 出问题。其实这是数据库在保护数据质量。

可以先查询是否存在：

```sql
SELECT id, username, email
FROM app_users
WHERE email = 'alice@example.com';
```

这段 SQL 在做什么：

它查询邮箱是否已经被使用。

关键逻辑是什么：

插入前先查重，可以帮助理解为什么插入失败。

为什么这样写：

如果邮箱已经存在，应该提示用户更换邮箱，或者执行更新逻辑，而不是强行插入。

运行结果或预期现象：

如果邮箱已存在，会返回对应用户。

初学者容易犯什么错：

只在应用层查重，不在数据库层加唯一约束。在并发注册场景中，可能仍然产生重复数据。数据库唯一约束是最后一道保护。

检查约束也很常见。

错误示例：

```sql
INSERT INTO products_v2 (name, price, stock, status)
VALUES ('错误商品', -10.00, 5, 'active');
```

这段 SQL 在做什么：

它试图插入价格为负数的商品。

关键逻辑是什么：

`price` 字段有类似这样的约束：

```sql
CHECK (price >= 0)
```

为什么这是错误写法：

商品价格不能为负数，数据库拒绝这条数据。

运行结果或预期现象：

会报检查约束错误。

初学者容易犯什么错：

为了插入成功而删除约束。正确做法是修正数据或重新确认业务规则。

外键约束错误也很常见：

```sql
INSERT INTO posts (author_id, title, content, published)
VALUES (9999, '没有作者的文章', '内容', TRUE);
```

这段 SQL 在做什么：

它试图插入一篇作者 ID 为 9999 的文章。

关键逻辑是什么：

`posts.author_id` 引用 `app_users(id)`。作者必须是真实存在的用户。

为什么这是错误写法：

如果 `app_users` 表中没有 ID 为 9999 的用户，这篇文章就会指向不存在的作者。

运行结果或预期现象：

会报外键约束错误。

初学者容易犯什么错：

以为字段名叫 `author_id` 就自动能随便填数字。外键约束要求这个数字必须在被引用表中真实存在。

正确做法是先查作者：

```sql
SELECT id, username
FROM app_users
WHERE username = 'alice';
```

这段 SQL 在做什么：

它查询 Alice 的真实用户 ID。

关键逻辑是什么：

插入文章时，应该使用真实存在的用户 ID。

为什么这样写：

不要凭感觉猜 ID。尤其是插入、删除多次后，自增 ID 不一定连续。

运行结果或预期现象：

如果 Alice 存在，会返回她的 ID。

初学者容易犯什么错：

假设 Alice 一定是 ID 1。学习示例中常这样写，但真实数据库中必须查询确认。

---

### 查询很慢的问题

慢查询不一定是 PostgreSQL 慢，通常要先看 SQL 怎么执行。

例如：

```sql
SELECT id, title, created_at
FROM posts
WHERE published = TRUE
ORDER BY created_at DESC
LIMIT 10;
```

这段 SQL 在做什么：

它查询最新的 10 篇已发布文章。

关键逻辑是什么：

`published = TRUE` 筛选已发布文章。

`ORDER BY created_at DESC` 按创建时间倒序。

`LIMIT 10` 只返回前 10 条。

为什么可能变慢：

如果没有合适索引，数据库可能需要扫描大量文章、过滤、排序，然后再取前 10 条。

运行结果或预期现象：

数据少时很快；数据多时可能明显变慢。

初学者容易犯什么错：

以为有 `LIMIT 10` 就一定只处理 10 行。没有合适索引时，数据库可能仍然要处理大量数据后才能确定前 10 条。

先看执行计划：

```sql
EXPLAIN
SELECT id, title, created_at
FROM posts
WHERE published = TRUE
ORDER BY created_at DESC
LIMIT 10;
```

这段 SQL 在做什么：

它查看这条文章列表查询的预计执行计划。

关键逻辑是什么：

`EXPLAIN` 可以显示数据库准备用顺序扫描、索引扫描、排序等哪种方式执行。

为什么这样写：

慢查询排查不要靠猜。先看执行计划，再决定是否加索引或改 SQL。

运行结果或预期现象：

如果看到：

```text
Seq Scan
Sort
```

说明数据库可能扫描表后再排序。

初学者容易犯什么错：

看到 `Seq Scan` 就立刻建索引。小表顺序扫描很正常。要结合表大小、查询频率和实际耗时判断。

如果这是高频列表查询，可以考虑索引：

```sql
CREATE INDEX idx_posts_published_created_at
ON posts (published, created_at DESC);
```

这段 SQL 在做什么：

它为 `posts` 表创建一个复合索引，包含发布状态和创建时间。

关键逻辑是什么：

`published` 用于筛选。

`created_at DESC` 用于支持倒序排序。

为什么这样写：

这个索引贴合“查询已发布文章并按时间倒序取前几条”的查询模式。

运行结果或预期现象：

执行成功后会看到：

```text
CREATE INDEX
```

初学者容易犯什么错：

索引不是越多越好。这个索引适合该查询，但不代表每个字段都应该建索引。

如果想看真实耗时，可以使用：

```sql
EXPLAIN ANALYZE
SELECT id, title, created_at
FROM posts
WHERE published = TRUE
ORDER BY created_at DESC
LIMIT 10;
```

这段 SQL 在做什么：

它实际执行查询，并显示真实执行计划和耗时。

关键逻辑是什么：

`EXPLAIN ANALYZE` 会真的运行 SQL。

为什么这样写：

预计计划和真实执行可能不同，真实耗时更适合定位性能问题。

运行结果或预期现象：

输出中会包含 `actual time`、`actual rows`、`loops` 等信息。

初学者容易犯什么错：

对 `UPDATE`、`DELETE`、`INSERT` 使用 `EXPLAIN ANALYZE` 时要小心，因为它们会真的修改数据。

慢查询排查时，可以按这个顺序看：

|检查点|说明|
|---|---|
|是否返回了太多字段|避免不必要的 `SELECT *`|
|是否扫描了大量数据|看有没有 `Seq Scan`|
|是否有额外排序|看有没有 `Sort`|
|是否有合适索引|看 `Index Scan` 和索引名|
|条件是否有选择性|布尔字段单独索引未必有用|
|分页是否 OFFSET 很大|大偏移分页可能很慢|
|JOIN 条件是否正确|错误关联会放大数据量|

---

### 事务卡住或锁等待问题

有时候 SQL 不是慢，而是在等待。

典型场景是：一个事务修改了某行但没有提交，另一个事务也要修改同一行，于是后者等待锁。

窗口 A 执行：

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100.00
WHERE id = 1;
```

这段 SQL 在做什么：

它开启事务，并修改 ID 为 1 的账户余额。

关键逻辑是什么：

`UPDATE` 会锁住被修改的行。只要事务没有 `COMMIT` 或 `ROLLBACK`，锁就可能继续存在。

为什么这样写：

事务中修改数据后，数据库需要保护这行数据，避免其他事务同时修改造成冲突。

运行结果或预期现象：

窗口 A 会看到：

```text
BEGIN
UPDATE 1
```

但事务还没结束。

初学者容易犯什么错：

忘记提交或回滚事务。长时间打开事务会影响其他操作。

窗口 B 执行：

```sql
UPDATE accounts
SET balance = balance - 50.00
WHERE id = 1;
```

这段 SQL 在做什么：

它也试图修改同一个账户余额。

关键逻辑是什么：

窗口 A 还持有这行的锁，窗口 B 需要等待锁释放。

为什么可能卡住：

数据库不能让两个事务同时随意修改同一行，所以后一个更新会等待前一个事务结束。

运行结果或预期现象：

窗口 B 可能长时间没有返回，看起来像“卡住”。

初学者容易犯什么错：

以为数据库崩了。实际上可能只是等待锁。

解决方式通常是让窗口 A 尽快结束事务：

```sql
COMMIT;
```

或：

```sql
ROLLBACK;
```

这两条命令在做什么：

`COMMIT` 提交事务中的修改。

`ROLLBACK` 放弃事务中的修改。

关键逻辑是什么：

事务结束后，锁会释放，等待中的事务才能继续。

为什么这样写：

锁等待最常见的解决方向是找到持锁事务，并让它提交或回滚。

运行结果或预期现象：

窗口 A 结束事务后，窗口 B 的更新会继续执行。

初学者容易犯什么错：

在事务中执行了更新，然后离开电脑或关闭客户端窗口前没有确认事务状态。良好习惯是：事务尽量短，操作完成后及时提交或回滚。

可以查看当前活动连接：

```sql
SELECT
    pid,
    usename,
    state,
    query
FROM pg_stat_activity
WHERE datname = current_database();
```

这段 SQL 在做什么：

它查询当前数据库中的活动连接和正在执行的 SQL。

关键逻辑是什么：

`pg_stat_activity` 是 PostgreSQL 提供的系统视图，可以帮助观察连接状态。

`state` 可以显示连接是否 active、idle、idle in transaction 等。

为什么这样写：

当怀疑有事务长时间未提交时，可以查看当前有哪些连接和查询。

运行结果或预期现象：

你可能看到某些连接状态是：

```text
idle in transaction
```

这通常表示事务打开了，但当前没有执行 SQL。

初学者容易犯什么错：

看到 `idle in transaction` 要警惕。它可能持有锁、占用资源，影响其他事务。

如果要查看谁在等待锁，可以使用较复杂的系统视图查询。初学阶段先掌握一个基本判断：

```text
SQL 卡住 + 涉及 UPDATE/DELETE + 另一个事务未提交
```

很可能是锁等待。

---

### 数据不见了或结果不符合预期

有时候 SQL 不报错，但结果不对。

这类问题更难，因为数据库不会告诉你“业务含义错了”。

例如你查询已发布文章：

```sql
SELECT id, title, published
FROM posts
WHERE published = TRUE;
```

这段 SQL 在做什么：

它查询所有已发布文章。

关键逻辑是什么：

`published = TRUE` 只返回发布状态为真值的文章。

为什么这样写：

文章列表页通常只展示已发布内容。

运行结果或预期现象：

返回所有 `published` 为 `TRUE` 的文章。

初学者容易犯什么错：

如果查询结果为空，不一定是 SQL 错了。可能是表里真的没有已发布文章，也可能是你连错了数据库。

可以先查全部状态分布：

```sql
SELECT published, COUNT(*) AS post_count
FROM posts
GROUP BY published;
```

这段 SQL 在做什么：

它按文章发布状态统计文章数量。

关键逻辑是什么：

`GROUP BY published` 把文章分成已发布和未发布两组。

为什么这样写：

当筛选结果不符合预期时，先统计数据分布，可以判断是条件太严格，还是数据本身没有对应状态。

运行结果或预期现象：

可能看到：

```text
 published | post_count
-----------+------------
 t         |          3
 f         |          1
```

初学者容易犯什么错：

只盯着查询语句，不检查基础数据。排查结果异常时，要先确认数据到底是什么样。

另一个常见问题是 `LEFT JOIN` 被 `WHERE` 条件变成类似 `INNER JOIN`。

错误风险示例：

```sql
SELECT
    u.id,
    u.username,
    p.title
FROM app_users AS u
LEFT JOIN posts AS p
    ON u.id = p.author_id
WHERE p.published = TRUE;
```

这段 SQL 在做什么：

它看起来像是查询所有用户及其已发布文章。

关键逻辑是什么：

`LEFT JOIN` 原本会保留所有用户。

但 `WHERE p.published = TRUE` 会过滤掉没有文章或没有已发布文章的用户。

为什么可能不是预期结果：

没有匹配文章的用户，`p.published` 是 `NULL`，不等于 `TRUE`，因此被过滤掉。

运行结果或预期现象：

结果中只剩下有已发布文章的用户。

初学者容易犯什么错：

以为用了 `LEFT JOIN` 就一定保留左表所有数据。后面的 `WHERE` 条件仍然可能过滤掉右表为空的行。

如果希望保留所有用户，只关联已发布文章，应写：

```sql
SELECT
    u.id,
    u.username,
    p.title
FROM app_users AS u
LEFT JOIN posts AS p
    ON u.id = p.author_id
   AND p.published = TRUE;
```

这段 SQL 在做什么：

它查询所有用户，并尽可能关联他们的已发布文章。

关键逻辑是什么：

`p.published = TRUE` 放在 `ON` 中，限制右表匹配范围，但不删除左表用户。

为什么这样写：

当你想保留左表所有数据，同时筛选右表匹配内容时，右表条件经常应该放在 `ON` 中。

运行结果或预期现象：

没有已发布文章的用户也会出现，只是文章字段为 `NULL`。

初学者容易犯什么错：

不区分 `ON` 和 `WHERE` 的作用阶段，导致查询结果少了很多行。

---

### 备份恢复中的常见问题

恢复 SQL 格式备份时，常见错误是对象已存在。

例如：

```bash
psql -h localhost -p 5432 -U learn_pg -d learn_pg_db -f learn_pg_db_backup.sql
```

这条命令在做什么：

它把 `learn_pg_db_backup.sql` 中的 SQL 执行到 `learn_pg_db` 数据库中。

关键逻辑是什么：

SQL 格式备份通常包含 `CREATE TABLE`、插入数据、创建索引等语句。

为什么可能报错：

如果目标数据库里已经有同名表，执行 `CREATE TABLE` 时会报对象已存在。

运行结果或预期现象：

可能看到：

```text
ERROR:  relation "app_users" already exists
```

初学者容易犯什么错：

直接把完整备份恢复到已有业务库中，导致大量对象冲突。

更安全的做法是先恢复到新库：

```bash
createdb -h localhost -p 5432 -U learn_pg learn_pg_restore_test
```

这条命令在做什么：

它创建一个新的恢复测试数据库。

关键逻辑是什么：

新数据库里没有已有业务对象，更适合测试完整备份恢复。

为什么这样写：

避免破坏原数据库，也避免对象冲突。

运行结果或预期现象：

成功时通常没有明显输出。

初学者容易犯什么错：

恢复测试完成后，忘记检查关键表数据量和应用功能。

使用自定义格式备份时，常见错误是用错工具。

错误示例：

```bash
psql -h localhost -p 5432 -U learn_pg -d learn_pg_restore_test -f learn_pg_db_backup.dump
```

这条命令在做什么：

它试图用 `psql` 执行 `.dump` 自定义格式文件。

关键逻辑是什么：

`.dump` 自定义格式不是普通 SQL 文本，不能直接用 `psql -f` 执行。

为什么这是错误写法：

`psql` 只能执行 SQL 文本格式备份。自定义格式应该用 `pg_restore`。

运行结果或预期现象：

可能出现乱码、语法错误或无法识别内容。

初学者容易犯什么错：

根据文件后缀猜恢复工具。真正要看备份时使用的格式。

正确写法：

```bash
pg_restore -h localhost -p 5432 -U learn_pg -d learn_pg_restore_test learn_pg_db_backup.dump
```

这条命令在做什么：

它使用 `pg_restore` 把自定义格式备份恢复到目标数据库。

关键逻辑是什么：

`pg_restore` 专门处理自定义格式、目录格式等备份。

为什么这样写：

备份和恢复工具要匹配：SQL 文件用 `psql`，自定义格式用 `pg_restore`。

运行结果或预期现象：

恢复过程中会创建对象、导入数据、创建索引等。

初学者容易犯什么错：

目标数据库不存在时恢复失败。通常要先 `createdb` 创建目标库。

---

### 一套通用排查顺序

遇到 PostgreSQL 问题时，可以按下面顺序排查。

**第一步：判断问题发生在哪一层**

|现象|可能层级|
|---|---|
|连不上数据库|服务、网络、端口、用户密码|
|能连上但不能查表|schema 权限、表权限|
|SQL 报 syntax error|SQL 语法|
|relation does not exist|表名、schema、数据库连接|
|duplicate key|唯一约束|
|foreign key violation|外键关系|
|invalid input syntax|数据类型|
|SQL 很慢|执行计划、索引、数据量|
|SQL 卡住|锁等待、长事务|

**第二步：确认当前连接环境**

```sql
\conninfo
```

这条命令在做什么：

它显示当前连接的数据库、用户、主机和端口。

关键逻辑是什么：

很多问题其实是连错库、用错用户、连错环境。

为什么这样写：

排查前先确认自己在哪个数据库里。

运行结果或预期现象：

你会看到当前连接信息。

初学者容易犯什么错：

在测试库里建表，却在开发库里查询；或者在本地库里修改，以为改的是 Docker 容器里的库。

**第三步：确认对象是否存在**

```sql
\dt
```

这条命令在做什么：

它列出当前数据库中的表。

关键逻辑是什么：

如果表不存在，就不用继续怀疑权限、索引或 SQL 条件。

为什么这样写：

先确认对象存在，再排查更深层问题。

运行结果或预期现象：

显示当前可见表列表。

初学者容易犯什么错：

忽略 schema。必要时使用完整表名，例如 `public.app_users`。

**第四步：确认表结构**

```sql
\d app_users
```

这条命令在做什么：

它查看 `app_users` 表结构、字段类型、约束和索引。

关键逻辑是什么：

字段名、字段类型、约束都可以通过表结构确认。

为什么这样写：

字段写错、类型不匹配、约束冲突，都需要先看表结构。

运行结果或预期现象：

会显示字段、类型、索引和约束。

初学者容易犯什么错：

凭记忆写字段名。学习过程中表结构经常变化，最好以数据库实际结构为准。

**第五步：用最小 SQL 复现问题**

如果一个复杂查询出错，先拆小。

例如复杂查询：

```sql
SELECT
    u.username,
    p.title,
    t.name AS tag_name
FROM app_users AS u
INNER JOIN posts AS p
    ON u.id = p.author_id
INNER JOIN post_tags AS pt
    ON p.id = pt.post_id
INNER JOIN tags AS t
    ON pt.tag_id = t.id
WHERE u.is_active = TRUE
  AND p.published = TRUE
ORDER BY p.created_at DESC;
```

这段 SQL 在做什么：

它查询启用用户发布的文章及其标签。

关键逻辑是什么：

它涉及四张表、多个 `JOIN`、多个过滤条件和排序。

为什么可能难排查：

如果结果不对，很难一眼知道是哪个环节出问题。

运行结果或预期现象：

应该返回用户、文章和标签组合结果。

初学者容易犯什么错：

复杂 SQL 出问题后不拆解，直接整条反复修改。

可以先拆成几步：

```sql
SELECT id, username
FROM app_users
WHERE is_active = TRUE;
```

这段 SQL 在做什么：

它先确认启用用户是否存在。

关键逻辑是什么：

先检查最基础的用户条件。

为什么这样写：

如果这里没有结果，后面复杂关联自然也不会有结果。

运行结果或预期现象：

返回启用用户。

初学者容易犯什么错：

不检查基础数据，直接怀疑 `JOIN`。

再查文章：

```sql
SELECT id, author_id, title
FROM posts
WHERE published = TRUE;
```

这段 SQL 在做什么：

它确认已发布文章是否存在。

关键逻辑是什么：

检查文章数据和发布状态。

为什么这样写：

如果没有已发布文章，完整查询为空是正常的。

运行结果或预期现象：

返回已发布文章。

初学者容易犯什么错：

没有确认中间表数据，例如 `post_tags` 是否真的存在关联记录。

最后再逐步加 `JOIN`，这样更容易定位是哪一步让结果消失。

---

### 本章小结

这一章我们把 PostgreSQL 学习和开发中常见的问题做了集中整理。

你需要重点掌握：

- 连接失败时，先检查服务、主机、端口、用户、密码和数据库名。
    
- `connection refused` 通常说明服务或网络层有问题。
    
- `password authentication failed` 通常说明用户或密码不正确。
    
- SQL 语法错误要重点检查分号、逗号、引号和关键字顺序。
    
- `relation does not exist` 常见原因是表名写错、schema 不对、连错数据库。
    
- `permission denied` 要按数据库、schema、表、序列分层排查。
    
- 类型错误通常来自字段类型和值类型不匹配。
    
- 约束错误说明数据不符合表规则，不一定是 SQL 语法错。
    
- 唯一约束、外键约束、检查约束都是数据库保护数据质量的机制。
    
- 慢查询要先看 `EXPLAIN`，不要盲目加索引。
    
- SQL 卡住可能是在等锁，不一定是查询本身慢。
    
- 事务打开后要及时 `COMMIT` 或 `ROLLBACK`。
    
- 恢复备份时，SQL 格式用 `psql`，自定义格式用 `pg_restore`。
    
- 遇到复杂问题时，先确认连接环境，再检查对象和表结构，最后用最小 SQL 逐步复现。
    

到这里，我们已经从“学习 PostgreSQL 的各个能力”走到了“遇到问题时如何排查”。

下一章会作为整份笔记的收束，整理 PostgreSQL 的进阶路线和生态方向。你会看到从入门到实际项目，还可以继续深入哪些方向：SQL 能力、性能优化、数据库设计、后端集成、ORM、连接池、迁移工具、扩展生态和实践项目。
## 第 17 章 PostgreSQL 进阶路线与生态：从会用到用好

到这里，我们已经完成了一条比较完整的 PostgreSQL 入门路径。

前面我们从“PostgreSQL 是什么”开始，逐步学习了：

- 安装与连接
    
- 建库、建表、增删改查
    
- 字段类型、主键、约束
    
- 单表查询、多表关系、聚合统计
    
- 事务、并发、锁、隔离级别
    
- 索引与执行计划
    
- 视图、函数、触发器
    
- JSONB、数组、枚举、全文搜索
    
- 用户、角色、权限
    
- 备份、恢复与迁移
    
- 常见问题排查
    

这一章作为整份学习笔记的收束，不再重点讲某一个具体语法，而是帮你整理下一步的学习方向。

目标是回答一个问题：

**学完 PostgreSQL 入门之后，接下来应该如何继续深入？**

---

### SQL 能力进阶路线

入门阶段，我们已经学习了常用 SQL：

```sql
SELECT id, username, email
FROM app_users
WHERE is_active = TRUE
ORDER BY created_at DESC
LIMIT 10;
```

这段 SQL 在做什么：

它查询启用用户，并按创建时间倒序返回前 10 条。

关键逻辑是什么：

`WHERE` 负责筛选，`ORDER BY` 负责排序，`LIMIT` 负责限制返回数量。

为什么这样写：

这是最常见的列表查询形式，适合用户列表、文章列表、订单列表等场景。

运行结果或预期现象：

返回最多 10 个启用用户。

初学者容易犯什么错：

以为掌握 `SELECT + WHERE + ORDER BY + LIMIT` 就已经掌握 SQL。实际上，这只是 SQL 的基础层。

继续深入 SQL，可以按下面路线学习：

|阶段|学习重点|
|---|---|
|基础查询|`SELECT`、`WHERE`、`ORDER BY`、`LIMIT`|
|多表查询|`JOIN`、外键、多对多|
|聚合统计|`GROUP BY`、`HAVING`、聚合函数|
|子查询|在查询中嵌套查询|
|公共表表达式|`WITH`|
|窗口函数|排名、分组内统计、累计值|
|高级查询|递归查询、复杂报表、数据分析 SQL|

接下来尤其建议学习两个内容：**CTE** 和 **窗口函数**。

CTE，也就是 `WITH`，可以让复杂 SQL 更清晰。

示例：

```sql
WITH published_posts AS (
    SELECT id, author_id, title, created_at
    FROM posts
    WHERE published = TRUE
)
SELECT
    u.username,
    COUNT(p.id) AS published_post_count
FROM app_users AS u
LEFT JOIN published_posts AS p
    ON u.id = p.author_id
GROUP BY u.id, u.username
ORDER BY published_post_count DESC;
```

这段 SQL 在做什么：

它先用 `WITH published_posts` 找出已发布文章，再统计每个用户发布了多少篇文章。

关键逻辑是什么：

`WITH published_posts AS (...)` 定义了一个临时查询结果。

主查询再使用这个临时结果和 `app_users` 关联。

为什么这样写：

当 SQL 变复杂时，CTE 可以把查询拆成更清晰的步骤，减少一大段 SQL 混在一起的阅读压力。

运行结果或预期现象：

返回每个用户的已发布文章数量。

初学者容易犯什么错：

不要把 CTE 理解成永久表。它只在当前 SQL 中有效，执行完就不存在了。

窗口函数则适合处理“每组内排序、排名、累计”等问题。

例如查询每个作者最新的文章：

```sql
SELECT *
FROM (
    SELECT
        p.id,
        p.author_id,
        p.title,
        p.created_at,
        ROW_NUMBER() OVER (
            PARTITION BY p.author_id
            ORDER BY p.created_at DESC
        ) AS row_num
    FROM posts AS p
    WHERE p.published = TRUE
) AS ranked_posts
WHERE row_num = 1;
```

这段 SQL 在做什么：

它查询每个作者最新发布的一篇文章。

关键逻辑是什么：

`ROW_NUMBER()` 给每个作者的文章按创建时间倒序编号。

`PARTITION BY p.author_id` 表示每个作者单独编号。

`ORDER BY p.created_at DESC` 表示最新文章排在前面。

外层 `WHERE row_num = 1` 只保留每个作者的第一篇文章。

为什么这样写：

这类“每组取第一条”的需求，用普通 `GROUP BY` 不太直观，窗口函数更适合。

运行结果或预期现象：

每个作者最多返回一篇最新发布文章。

初学者容易犯什么错：

窗口函数不会像 `GROUP BY` 那样把多行合并成一行。它是在保留明细行的基础上，额外计算排名、累计、分组统计等值。

---

### 性能优化进阶方向

前面我们已经学习了索引和执行计划，但性能优化是一个可以长期深入的方向。

入门阶段你需要知道：

```text
慢查询不要靠猜，先看 EXPLAIN。
```

进阶阶段你需要进一步理解：

|方向|需要掌握的问题|
|---|---|
|索引设计|单列索引、复合索引、部分索引、表达式索引|
|执行计划|扫描方式、JOIN 算法、排序、估算行数|
|统计信息|为什么优化器会估错|
|慢查询定位|如何发现真正慢的 SQL|
|大表优化|分区、归档、批量处理|
|写入优化|批量插入、事务大小、索引数量|
|连接优化|连接池、最大连接数、连接泄漏|
|缓存策略|哪些查询适合缓存，哪些不适合|

例如，前面我们创建过普通复合索引：

```sql
CREATE INDEX idx_posts_published_created_at
ON posts (published, created_at DESC);
```

这段 SQL 在做什么：

它为文章表创建一个复合索引，支持按发布状态筛选并按创建时间倒序查询。

关键逻辑是什么：

`published` 用于过滤。

`created_at DESC` 用于排序。

为什么这样写：

它适合支持类似首页文章列表这样的查询：

```sql
SELECT id, title, created_at
FROM posts
WHERE published = TRUE
ORDER BY created_at DESC
LIMIT 10;
```

运行结果或预期现象：

当数据量较大时，PostgreSQL 可能使用这个索引更快地找到最新已发布文章。

初学者容易犯什么错：

只知道“查询慢就加索引”，但不知道索引会增加写入成本，也不知道复合索引字段顺序会影响效果。

进阶时还可以学习**部分索引**。

例如，如果大多数查询只关心已发布文章，可以创建：

```sql
CREATE INDEX idx_posts_published_only_created_at
ON posts (created_at DESC)
WHERE published = TRUE;
```

这段 SQL 在做什么：

它只为 `published = TRUE` 的文章创建索引，并按 `created_at DESC` 组织。

关键逻辑是什么：

`WHERE published = TRUE` 是索引条件，表示只有已发布文章会进入这个索引。

为什么这样写：

如果未发布草稿很多，但首页只查已发布文章，部分索引可以更小、更贴合查询。

运行结果或预期现象：

这个索引可能帮助下面的查询：

```sql
SELECT id, title, created_at
FROM posts
WHERE published = TRUE
ORDER BY created_at DESC
LIMIT 10;
```

初学者容易犯什么错：

部分索引只对符合条件的查询有用。如果查询条件没有包含 `published = TRUE`，这个索引不一定能使用。

性能优化时可以记住一个顺序：

```text
先确认慢 SQL
再看执行计划
再分析数据量和返回行数
再考虑索引或 SQL 改写
最后验证优化效果
```

不要一上来就盲目加索引。

---

### 数据库设计进阶方向

入门阶段，我们已经学习了表、字段、主键、外键和约束。

进阶阶段，你需要继续提升的是**建模能力**。

也就是看到一个业务需求后，能判断：

- 哪些对象应该单独成表
    
- 哪些字段应该放在当前表
    
- 哪些关系是一对一、一对多、多对多
    
- 哪些数据需要唯一约束
    
- 哪些数据需要外键
    
- 哪些状态应该用 `CHECK`、枚举或状态表
    
- 哪些字段适合普通列，哪些适合 JSONB
    
- 哪些数据需要保留历史版本
    

例如，一个订单系统通常不是一张 `orders` 表就够了。

可能需要：

```text
users
orders
order_items
products
payments
addresses
coupons
inventory_logs
```

简单结构可能是：

```text
users 1 ---- N orders
orders 1 ---- N order_items
products 1 ---- N order_items
orders 1 ---- N payments
```

这种设计背后的关键是：

**不要只看页面上显示什么，要看业务对象之间的关系。**

一个常见错误是把订单商品直接塞进 JSONB：

```sql
CREATE TABLE bad_orders (
    id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    user_id BIGINT NOT NULL,
    items JSONB NOT NULL,
    total_amount NUMERIC(12, 2) NOT NULL
);
```

这段 SQL 在做什么：

它创建了一张订单表，并把订单商品明细放进 `items` JSONB 字段。

关键逻辑是什么：

所有商品明细都被塞进一个 JSONB 字段里。

为什么这通常不适合核心订单系统：

订单明细通常需要统计、退款、对账、库存扣减、商品快照、发票、售后等逻辑。放进 JSONB 后，约束、查询和关联都会变复杂。

运行结果或预期现象：

表可以创建成功，但后续业务扩展会困难。

初学者容易犯什么错：

觉得 JSONB 灵活，就把核心业务关系都塞进 JSONB。灵活短期方便，长期可能变成维护负担。

更合理的方向是拆出订单明细表：

```sql
CREATE TABLE order_items (
    id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    order_id BIGINT NOT NULL,
    product_id BIGINT NOT NULL,
    quantity INTEGER NOT NULL CHECK (quantity > 0),
    unit_price NUMERIC(12, 2) NOT NULL CHECK (unit_price >= 0)
);
```

这段 SQL 在做什么：

它创建订单明细表，每一行表示某个订单中的一个商品项。

关键逻辑是什么：

`order_id` 表示属于哪个订单。

`product_id` 表示对应哪个商品。

`quantity` 表示购买数量。

`unit_price` 表示下单时的单价。

为什么这样写：

订单明细是独立、可统计、可关联的数据，适合单独成表。

运行结果或预期现象：

执行成功后会创建订单明细表。

初学者容易犯什么错：

示例中为了聚焦结构，没有加外键。真实设计中通常应该让 `order_id` 引用 `orders(id)`，让 `product_id` 引用 `products(id)`。

---

### PostgreSQL 常见扩展

PostgreSQL 的扩展机制非常强大。扩展可以为数据库增加额外能力。

查看当前数据库已有扩展：

```sql
\dx
```

这条命令在做什么：

它列出当前数据库已经安装的扩展。

关键逻辑是什么：

`\dx` 是 `psql` 元命令，用于查看扩展列表。

为什么这样写：

在使用某个扩展能力前，先确认它是否已经启用。

运行结果或预期现象：

你通常至少会看到 `plpgsql`。

初学者容易犯什么错：

`\dx` 是 `psql` 命令，不是普通 SQL。后端代码中不要使用它。

常见扩展包括：

|扩展|作用|
|---|---|
|`pg_trgm`|三元组匹配，常用于模糊搜索|
|`uuid-ossp`|生成 UUID|
|`pgcrypto`|加密、哈希、随机值等能力|
|`PostGIS`|地理信息系统能力|
|`citext`|不区分大小写的文本类型|
|`btree_gin`|扩展 GIN 索引支持能力|

例如启用 `pg_trgm`：

```sql
CREATE EXTENSION IF NOT EXISTS pg_trgm;
```

这段 SQL 在做什么：

它启用 `pg_trgm` 扩展。

关键逻辑是什么：

`pg_trgm` 可以帮助 PostgreSQL 做更强的模糊匹配和相似度搜索。

为什么这样写：

如果系统需要按标题、用户名、邮箱做模糊搜索，`pg_trgm` 可能比普通 `ILIKE '%xxx%'` 更适合。

运行结果或预期现象：

如果扩展可用，会看到：

```text
CREATE EXTENSION
```

如果已经存在，则不会重复创建。

初学者容易犯什么错：

扩展需要数据库实例支持。某些托管数据库可能限制可用扩展。迁移数据库时，也要确认目标环境支持同样扩展。

启用 UUID 扩展后，可以生成 UUID：

```sql
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

SELECT uuid_generate_v4();
```

这段 SQL 在做什么：

第一条语句启用 `uuid-ossp` 扩展。

第二条语句生成一个随机 UUID。

关键逻辑是什么：

`uuid_generate_v4()` 返回一个版本 4 UUID。

为什么这样写：

有些系统不希望使用自增整数作为公开 ID，可以考虑使用 UUID。

运行结果或预期现象：

你会看到类似：

```text
550e8400-e29b-41d4-a716-446655440000
```

实际值每次不同。

初学者容易犯什么错：

不要因为 UUID 看起来高级就到处使用。UUID 的索引、存储、排序和可读性与自增 ID 不同，要根据业务场景选择。

---

### PostgreSQL 与后端应用的协作

PostgreSQL 通常不是单独使用，而是和后端应用一起工作。

常见组合包括：

|后端语言|常见连接方式|
|---|---|
|Node.js|`pg`、Prisma、TypeORM、Knex|
|Python|`psycopg`、SQLAlchemy、Django ORM|
|Java|JDBC、JPA、MyBatis|
|Go|`pgx`、`database/sql`|
|Rust|`sqlx`、Diesel|
|PHP|PDO、Laravel Eloquent|

无论使用哪种语言，都要理解一个核心事实：

**后端应用最终还是通过连接数据库、发送 SQL、接收结果来使用 PostgreSQL。**

例如 Node.js 中使用 `pg` 查询用户，形式可能类似：

```js
const { Pool } = require("pg");

const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
});

async function findUserByEmail(email) {
  const result = await pool.query(
    "SELECT id, username, email FROM app_users WHERE email = $1",
    [email]
  );

  return result.rows[0] ?? null;
}
```

这段代码在做什么：

它创建 PostgreSQL 连接池，并定义一个根据邮箱查询用户的函数。

关键逻辑是什么：

`pool.query(...)` 向 PostgreSQL 发送 SQL。

`$1` 是参数占位符。

`[email]` 是参数值。

为什么这样写：

使用参数化查询可以避免把用户输入直接拼接进 SQL，降低 SQL 注入风险。

运行结果或预期现象：

如果邮箱存在，返回用户对象；如果不存在，返回 `null`。

初学者容易犯什么错：

不要这样拼接 SQL：

```js
const sql = `SELECT id, username, email FROM app_users WHERE email = '${email}'`;
```

这种写法容易造成 SQL 注入风险。

参数化查询是后端连接数据库时必须养成的习惯。

Python 中使用 `psycopg` 的形式可能类似：

```python
import psycopg

def find_user_by_email(conn, email):
    with conn.cursor() as cur:
        cur.execute(
            "SELECT id, username, email FROM app_users WHERE email = %s",
            (email,)
        )
        return cur.fetchone()
```

这段代码在做什么：

它使用 Python 查询 `app_users` 表中指定邮箱的用户。

关键逻辑是什么：

`%s` 是参数占位符。

`(email,)` 是参数元组。

为什么这样写：

同样是为了使用参数化查询，避免手动拼接用户输入。

运行结果或预期现象：

如果用户存在，返回一行结果；否则返回 `None`。

初学者容易犯什么错：

不要用 Python 字符串格式化直接拼 SQL，例如 `f"WHERE email = '{email}'"`。这同样有注入风险。

---

### ORM、连接池与迁移工具

真实项目中，你很可能不会只手写 SQL，还会接触 ORM、连接池和迁移工具。

**ORM**

ORM 是 Object-Relational Mapping 的缩写，可以理解为“对象和关系表之间的映射”。

它可以让你用语言对象操作数据库。

例如：

```text
User.findByEmail("alice@example.com")
```

背后可能生成 SQL：

```sql
SELECT id, username, email
FROM app_users
WHERE email = 'alice@example.com';
```

ORM 的优点：

- 开发效率高
    
- 代码结构统一
    
- 常见 CRUD 更简单
    
- 支持迁移工具
    
- 减少部分手写 SQL
    

ORM 的缺点：

- 生成的 SQL 不一定总是最优
    
- 复杂查询可能不直观
    
- 容易让开发者忽略数据库原理
    
- 性能问题仍然需要看 SQL 和执行计划
    

建议：

**可以用 ORM，但不要只懂 ORM。**

你仍然要能看懂它生成的 SQL。

**连接池**

每次请求都新建数据库连接，成本很高。

连接池的作用是维护一组可复用连接。

后端应用从连接池借连接，用完归还，而不是每次都重新连接数据库。

连接池要注意：

|问题|说明|
|---|---|
|最大连接数|不要无限开连接|
|连接泄漏|借了连接不归还会耗尽连接池|
|空闲连接|太多空闲连接浪费资源|
|事务边界|事务结束前不要把连接归还给其他请求|
|数据库最大连接数|应用连接池总数不能超过数据库承受能力|

**迁移工具**

数据库结构会随着项目变化。

例如：

- 新增表
    
- 新增字段
    
- 修改字段类型
    
- 创建索引
    
- 添加约束
    
- 创建视图
    
- 创建函数
    

不建议手动在生产数据库中随便执行零散 SQL，而应该使用迁移工具管理结构变更。

常见迁移工具包括：

|技术栈|常见工具|
|---|---|
|Node.js|Prisma Migrate、Knex migrations、TypeORM migrations|
|Python|Alembic、Django migrations|
|Java|Flyway、Liquibase|
|Go|golang-migrate|
|通用|Flyway、Liquibase|

迁移脚本应该做到：

- 可追踪
    
- 可审查
    
- 可重复部署
    
- 有执行顺序
    
- 高风险操作前有备份
    
- 尽量支持回滚或补救方案
    

例如一个简单迁移可能是：

```sql
ALTER TABLE app_users
ADD COLUMN last_login_at TIMESTAMPTZ;
```

这段 SQL 在做什么：

它给 `app_users` 表新增一个 `last_login_at` 字段，用来记录用户最近登录时间。

关键逻辑是什么：

`ALTER TABLE` 修改已有表结构。

`ADD COLUMN` 新增字段。

为什么这样写：

随着业务发展，用户表可能需要记录更多信息。

运行结果或预期现象：

执行成功后，`app_users` 表会多出 `last_login_at` 字段，已有数据这一列默认为 `NULL`。

初学者容易犯什么错：

在大表上执行结构变更前不评估影响。某些 `ALTER TABLE` 操作可能锁表或耗时较长，生产环境要谨慎。

---

### 继续深入的最佳实践方向

学完入门内容后，可以按下面方向继续提升。

**第一，建立 SQL 基本功**

建议继续练习：

- 多表查询
    
- 子查询
    
- CTE
    
- 窗口函数
    
- 复杂统计
    
- 报表查询
    
- 数据修正 SQL
    

目标不是只会写简单 CRUD，而是能独立分析业务问题并写出清晰 SQL。

**第二，强化数据建模能力**

可以多练习这些问题：

- 用户和角色如何建模
    
- 订单和订单明细如何建模
    
- 评论和回复如何建模
    
- 标签系统如何建模
    
- 权限系统如何建模
    
- 审计日志如何建模
    
- 多租户系统如何建模
    

建模能力决定数据库长期可维护性。

**第三，掌握性能排查闭环**

闭环是：

```text
发现慢 SQL
看 EXPLAIN ANALYZE
分析扫描、过滤、排序、JOIN
调整 SQL 或索引
再次验证
记录原因
```

不要只做“加索引工程师”。

**第四，养成安全习惯**

包括：

- 应用不使用超级用户
    
- 最小权限原则
    
- 密码不进代码仓库
    
- 生产环境谨慎操作
    
- 高风险变更前备份
    
- 敏感数据脱敏
    
- 定期清理不用账号
    

**第五，养成备份和恢复意识**

尤其要练习：

- 用 `pg_dump` 备份
    
- 用 `psql` 恢复 SQL 文件
    
- 用 `pg_restore` 恢复自定义格式
    
- 恢复到测试库验证
    
- 检查关键表行数
    
- 记录恢复步骤
    

备份不是为了生成文件，而是为了能恢复业务。

---

### 推荐实践项目

学习数据库最好的方式不是只看语法，而是做项目。

可以从下面几个项目练习 PostgreSQL。

**项目一：博客系统**

涉及内容：

- 用户表
    
- 文章表
    
- 标签表
    
- 评论表
    
- 文章标签中间表
    
- 已发布文章列表
    
- 作者文章统计
    
- 全文搜索
    
- 后台草稿管理
    

适合练习：

- 一对多
    
- 多对多
    
- `JOIN`
    
- 聚合统计
    
- 索引
    
- 视图
    
- 全文搜索
    

**项目二：任务管理系统**

涉及内容：

- 用户
    
- 项目
    
- 任务
    
- 任务状态
    
- 任务评论
    
- 截止日期
    
- 优先级
    
- 操作日志
    

适合练习：

- 状态字段设计
    
- 枚举或 `CHECK`
    
- 时间查询
    
- 权限角色
    
- 触发器维护 `updated_at`
    
- 审计日志
    

**项目三：电商订单系统**

涉及内容：

- 用户
    
- 商品
    
- 库存
    
- 订单
    
- 订单明细
    
- 支付记录
    
- 地址
    
- 优惠券
    

适合练习：

- 事务
    
- 外键
    
- 金额类型
    
- 库存扣减
    
- 订单统计
    
- 并发问题
    
- 备份恢复
    

**项目四：个人知识库**

涉及内容：

- 笔记
    
- 标签
    
- 文件夹
    
- 搜索
    
- 收藏
    
- 最近访问
    
- JSONB 元数据
    

适合练习：

- 多对多标签
    
- 全文搜索
    
- JSONB
    
- 视图
    
- 模糊查询
    
- 分页
    

**项目五：简单 SaaS 多租户系统**

涉及内容：

- 租户
    
- 用户
    
- 团队
    
- 角色
    
- 权限
    
- 项目数据隔离
    

适合练习：

- 多租户建模
    
- 权限设计
    
- 复合唯一约束
    
- 查询隔离
    
- 最小权限原则
    

---

### 一份后续学习路线

可以把后续学习拆成 5 个阶段。

|阶段|目标|
|---|---|
|第 1 阶段|熟练写基础 SQL 和多表查询|
|第 2 阶段|能独立设计中小型项目表结构|
|第 3 阶段|能用事务、约束和外键保证数据正确性|
|第 4 阶段|能用索引和执行计划排查慢查询|
|第 5 阶段|能处理权限、备份、迁移和生产环境基础问题|

更具体一点：

```text
第 1 周：复习 SELECT、WHERE、JOIN、GROUP BY

第 2 周：做一个博客系统数据库设计

第 3 周：加入事务、评论、标签、全文搜索

第 4 周：为高频查询设计索引，并用 EXPLAIN 验证

第 5 周：加入用户权限、只读账号、备份恢复演练

第 6 周：尝试接入一个后端项目和迁移工具
```

这个计划不需要死板执行，但它体现了一个合理顺序：

```text
先会用
再会设计
再会保证正确
再会优化性能
最后走向真实项目和生产实践
```

---

### 全书收束：如何理解 PostgreSQL 的完整学习框架

现在回头看，PostgreSQL 不只是一个“存数据的工具”。

它至少包含六层能力。

|层次|代表内容|
|---|---|
|数据组织|数据库、schema、表、字段、类型|
|数据规则|主键、外键、唯一、非空、检查约束|
|数据查询|SQL、JOIN、聚合、视图、全文搜索|
|数据正确性|事务、锁、隔离级别、MVCC|
|数据性能|索引、执行计划、统计信息、慢查询分析|
|数据安全与运维|用户权限、备份恢复、迁移、扩展|

初学者最容易犯的错误，是只把 PostgreSQL 当成“能执行 SQL 的地方”。

更成熟的理解应该是：

**PostgreSQL 是应用系统的数据核心，它负责结构化地保存数据、约束数据、查询数据、保护数据，并在多人并发访问时尽量保证正确和高效。**

当你写一条 SQL 时，不应该只关心它能不能运行，还应该逐步考虑：

- 表结构是否合理
    
- 字段类型是否正确
    
- 是否需要约束保护数据
    
- 查询是否能利用索引
    
- 并发时是否安全
    
- 权限是否过大
    
- 数据是否可备份恢复
    
- 后续业务变化是否容易扩展
    

这就是从“会用 PostgreSQL”走向“用好 PostgreSQL”的过程。

---

### 本章小结

这一章我们整理了 PostgreSQL 入门后的进阶路线。

你需要重点记住：

- SQL 进阶可以继续学习 CTE、窗口函数、复杂统计和报表查询。
    
- 性能优化要围绕执行计划、索引设计、统计信息和真实查询场景展开。
    
- 数据库设计能力比记语法更重要。
    
- JSONB、数组、枚举、全文搜索和扩展都很有用，但要控制使用边界。
    
- 后端应用要使用参数化查询，避免 SQL 注入。
    
- ORM 可以提升效率，但仍然需要理解它生成的 SQL。
    
- 连接池是后端系统连接 PostgreSQL 的常见基础设施。
    
- 数据库迁移工具可以让结构变更可追踪、可审查、可部署。
    
- 最小权限、备份恢复、恢复演练是生产环境必备意识。
    
- 实践项目是巩固 PostgreSQL 最有效的方式。
    

到这里，这份 PostgreSQL 入门学习笔记就形成了一个完整闭环：

从“PostgreSQL 是什么”，到“能写 SQL”，再到“能设计表结构、处理事务、优化查询、管理权限、备份恢复”，最后走向真实项目实践。

后续继续学习时，不要只追求记住更多语法，而要不断把新知识放回这个框架里：

```text
这个知识解决什么问题？
它属于查询、建模、性能、安全，还是运维？
它适合什么场景？
它有什么代价？
真实项目中如何验证它是否有效？
```

带着这些问题继续深入，你就会逐步从 PostgreSQL 入门者，成长为能在真实项目中稳定使用 PostgreSQL 的开发者。