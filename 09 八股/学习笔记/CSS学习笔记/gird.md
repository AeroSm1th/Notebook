# CSS Grid 布局完全笔记

Grid 是 CSS 里最强大的布局系统之一。它和 Flex 最大的不同，不在于“谁更高级”，而在于它们解决的问题不同。

Flex 更擅长处理**一条轴线上的排列**，比如一行怎么排、一列怎么排。
Grid 更擅长处理**二维布局**，也就是同时处理“行”和“列”。

所以真正理解 Grid 的第一步，不是去背 `grid-template-columns`、`fr`、`gap` 这些属性，而是先建立一句最核心的话：

> Grid 是一个基于网格的二维布局系统，它让你可以同时控制列、行、区域和项目的位置。

只要这句话真正立住了，后面所有属性都会变得顺。

------

## 一、Grid 到底在解决什么问题

传统布局里，如果你想做一个复杂页面，常常会遇到这些需求：

- 页面分成左右两栏，上面还有头部，下面还有底部
- 内容区域是卡片宫格
- 某个模块横跨两列，另一个模块占满整行
- 各区块既要对齐，又要有统一间距
- 不同区域的宽高比例要清楚可控

这种场景如果用传统流布局、浮动、定位，或者只用 Flex，往往会写得很绕。因为这些布局本质上不是只处理“一个方向”，而是同时处理“横向和纵向”。

这就是 Grid 出场的地方。

Grid 最擅长的是：

- 明确地定义列和行
- 让元素放进指定网格中
- 让元素跨列、跨行
- 用区域名表达页面结构
- 做出稳定、清晰、可维护的二维布局

所以一句话理解：

> 只要你的布局需求开始涉及“这一块在第几列第几行”“它要占几列几行”，Grid 就会非常顺手。

------

## 二、先建立 Grid 的核心模型：容器、网格线、轨道、单元格、区域

学 Grid，必须先把脑中模型建立出来。否则你会感觉属性很多，但不知道它们在操作什么。

Grid 中最基本的角色还是两个：

- **Grid 容器**
- **Grid 项目**

设置了：

```css
.container {
  display: grid;
}
```

的元素，就是 Grid 容器。它的直接子元素，就是 Grid 项目。

但 Grid 和 Flex 不同的地方在于：Flex 更强调“轴”；Grid 更强调“格子”。

你可以把 Grid 容器想象成一张表格，但它不是 HTML 的 `<table>`，而是一张更灵活的、可以自由定义的布局网格。

这张网格里有几个必须弄懂的概念。

### 1. 网格线（grid lines）

每一列、每一行的边界，都是网格线。

比如你定义三列，就会有四条竖线；定义两行，就会有三条横线。Grid 里的定位，很多时候就是通过这些线来完成的。

### 2. 轨道（track）

两条相邻网格线之间的空间，叫一个轨道。可以理解成一列或者一行本身。

所以：

- 列轨道，就是 column track
- 行轨道，就是 row track

### 3. 单元格（cell）

一行和一列交叉出来的最小格子，就是单元格。它相当于最基础的一个“网格格”。

### 4. 区域（area）

多个单元格拼起来，可以组成一个更大的区域。Grid 很适合直接让某个项目占一个区域，而不是只占一个格子。

你可以先把 Grid 想成这样：

> 我先在容器里画出若干列和若干行，再决定每个子元素放到哪一块，或者占几块。

这就是 Grid 的底层思维。

------

## 三、Grid 容器最核心的能力：先把网格画出来

Grid 和 Flex 最大的差异之一就是：**Flex 更像先有内容，再排；Grid 更像先画格子，再放内容。**

所以学 Grid 时，第一件事一定是学会定义网格。

最核心的两个属性是：

- `grid-template-columns`
- `grid-template-rows`

### 1. `grid-template-columns`：定义列

例如：

```css
.container {
  display: grid;
  grid-template-columns: 200px 1fr 1fr;
}
```

这表示容器有三列：

- 第一列固定 200px
- 第二列 1fr
- 第三列 1fr

这里出现了 Grid 最关键的单位之一：`fr`。

`fr` 的意思不是固定长度，而是**剩余空间的份额**。它可以理解成“可分配空间的比例单位”。

比如：

```css
grid-template-columns: 1fr 1fr 1fr;
```

表示三列平均分。

```css
grid-template-columns: 1fr 2fr 1fr;
```

表示按 1:2:1 分配剩余空间。

如果容器宽度是 800px，而没有其他固定列，那么这三列就是：

- 第一列 200px
- 第二列 400px
- 第三列 200px

你可以把 `fr` 理解成 Grid 世界里最自然的“弹性列宽”。

------

### 2. `grid-template-rows`：定义行

和列一样，行也是先定义出来的。

```css
.container {
  display: grid;
  grid-template-rows: 80px auto 60px;
}
```

表示三行：

- 第一行 80px
- 第二行根据内容或剩余规则
- 第三行 60px

如果不显式写行高，很多行会由内容撑开，或者由自动布局生成。

------

### 3. `gap`：网格间距

Grid 的间距管理非常自然：

```css
.container {
  display: grid;
  gap: 16px;
}
```

表示行和列之间都留 16px 间距。

也可以拆开：

```css
row-gap: 12px;
column-gap: 20px;
```

或者：

```css
gap: 12px 20px;
```

和 Flex 一样，现代布局里优先用 `gap`，不要老想着给每个子项写 margin。

------

### 4. 一个最基本的 Grid 例子

```html
<div class="container">
  <div class="item">1</div>
  <div class="item">2</div>
  <div class="item">3</div>
  <div class="item">4</div>
</div>
.container {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 16px;
}
```

这表示：

- 整个容器有两列
- 所有项目按两列自动往下排
- 项目之间间距 16px

于是会形成：

- 第一行：1、2
- 第二行：3、4

这已经是一个最基础的二维布局了。

------

## 四、Grid 真正的灵魂：列宽和行高怎么定义

Grid 的强大，很大程度来自于它定义轨道尺寸的方式非常灵活。你需要真正掌握几种常见尺寸单位。

### 1. 固定尺寸：`px`

最直接：

```css
grid-template-columns: 200px 300px;
```

适合明确固定宽度的场景，但灵活性有限。

------

### 2. 百分比：`%`

```css
grid-template-columns: 30% 70%;
```

相对于容器宽度来算。

------

### 3. 内容尺寸：`auto`

`auto` 往往表示由内容或剩余空间规则来决定尺寸。

```css
grid-template-columns: 200px auto;
```

经常用于左边固定、右边自动撑满。

但要注意，`auto` 不等于“平均分”；它更像“按照内容与可用空间综合决定”。

------

### 4. 剩余空间单位：`fr`

这是 Grid 最值得掌握的单位。

```css
grid-template-columns: 1fr 2fr 1fr;
```

表示剩余空间按 1:2:1 分。

在实际开发中，Grid 很多优雅写法都离不开 `fr`。它比百分比更自然，因为它不用你先手算总比例和减去 gap 后的宽度。

------

### 5. `repeat()`：重复写法

如果多列重复，很适合用 `repeat()`：

```css
grid-template-columns: repeat(3, 1fr);
```

等价于：

```css
grid-template-columns: 1fr 1fr 1fr;
```

如果是四列固定宽度：

```css
grid-template-columns: repeat(4, 200px);
```

这会让代码更干净。

------

### 6. `minmax()`：定义最小和最大范围

这是 Grid 非常实战的能力。

```css
grid-template-columns: minmax(200px, 1fr) 2fr;
```

表示第一列最小 200px，最大可以增长到 1fr 的范围内。

尤其做响应式卡片布局时非常常见，比如：

```css
grid-template-columns: repeat(3, minmax(200px, 1fr));
```

意思是三列，每列最小 200px，但可以继续弹性扩展。

它的核心价值在于：

> 不让格子小得太难看，但也允许它随着容器变宽而变大。

------

### 7. `fit-content()` 和内容相关尺寸

这类内容相关尺寸更偏进阶。初学阶段你只要先把 `fr`、`repeat()`、`minmax()` 吃透，就已经能解决大多数实际布局问题。

------

## 五、项目怎么放进去：Grid 的定位与跨行跨列

Grid 最强的地方，不只是能“分格子”，更在于可以明确指定一个项目放到哪里。

最基础的放置方式是靠网格线。

### 1. `grid-column` 和 `grid-row`

例如：

```css
.item {
  grid-column: 1 / 3;
}
```

表示这个项目从第 1 条列线开始，到第 3 条列线结束。也就是横向占两列。

同理：

```css
.item {
  grid-row: 2 / 4;
}
```

表示它从第 2 条行线到第 4 条行线，也就是纵向占两行。

你可以这样记：

> `grid-column` 看横向从哪条线到哪条线
> `grid-row` 看纵向从哪条线到哪条线

------

### 2. 简写 `span`

如果你不想明确写结束线，也可以写“跨几格”：

```css
.item {
  grid-column: span 2;
}
```

表示横向跨两列。

```css
.item {
  grid-row: span 3;
}
```

表示纵向跨三行。

这在卡片布局、瀑布感布局、重点模块放大等场景很常用。

------

### 3. 一个典型例子

```css
.container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
}

.item-large {
  grid-column: 1 / 3;
}
```

这表示容器分三列，而 `.item-large` 会占前两列。

如果一个卡片既想横跨两列又想纵跨两行：

```css
.item-large {
  grid-column: span 2;
  grid-row: span 2;
}
```

Grid 在这一点上比 Flex 强很多，因为 Flex 天生不擅长“这个元素要占几列几行”的问题。

------

## 六、Grid 的另一种强大写法：区域命名

如果你用 Grid 写的是**页面级布局**，最舒服的一种方式通常不是手写很多线号，而是直接给区域起名字。

这就要用到：

- `grid-template-areas`
- `grid-area`

例如一个经典页面结构：

- 顶部 header
- 左侧 sidebar
- 中间 main
- 底部 footer

可以这样写：

```css
.container {
  display: grid;
  grid-template-columns: 240px 1fr;
  grid-template-rows: 80px 1fr 60px;
  grid-template-areas:
    "header header"
    "sidebar main"
    "footer footer";
  gap: 16px;
}
```

然后每个子项写上自己的区域名：

```css
.header {
  grid-area: header;
}

.sidebar {
  grid-area: sidebar;
}

.main {
  grid-area: main;
}

.footer {
  grid-area: footer;
}
```

这时结构就变得非常直观。你甚至不用去脑补第几行第几列，因为页面结构已经被“画”出来了。

这就是 Grid 最适合做页面骨架的一点：**可读性极强**。

你可以把 `grid-template-areas` 理解为：

> 直接用字符串把页面版式画出来。

这里还有两个规则要记住：

1. 同一个命名区域必须是一个连续的矩形
2. 没有内容的位置可以用 `.` 表示空白

例如：

```css
grid-template-areas:
  "header header header"
  "sidebar main ads"
  "footer footer footer";
```

或者中间留空：

```css
grid-template-areas:
  "header header"
  "sidebar ."
  "footer footer";
```

对于页面布局、后台管理布局、仪表盘布局，这种写法非常好用。

------

## 七、Grid 的自动布局：项目不指定位置时会怎样排

很多时候你并不会给每个项目都手动写位置。Grid 也支持自动放置。

只要你定义了列，项目就会自动按顺序流入网格。

例如：

```css
.container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
}
```

如果里面有 7 个 item，它们会按顺序填充：

- 第一行 3 个
- 第二行 3 个
- 第三行 1 个

这就是 Grid 的自动排布。

默认自动排布方向是**按行**。也就是说先把一行填满，再排下一行。这由 `grid-auto-flow` 控制。

```css
grid-auto-flow: row;
```

这是默认值。

如果你写：

```css
grid-auto-flow: column;
```

则会优先按列填充。

不过大多数场景默认的按行排就足够了。

------

### 1. 自动生成的行和列：`grid-auto-rows` / `grid-auto-columns`

如果你的项目数量超出了显式定义的网格，浏览器会自动创建额外的轨道。

这时你可以控制这些“自动生成轨道”的尺寸。

例如：

```css
.container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-auto-rows: 120px;
}
```

表示：显式定义三列；如果内容自动往下生成新行，那么这些自动行统一高 120px。

这在卡片列表中非常有用。

------

## 八、Grid 中的对齐：整个网格怎么摆，单元格里的内容怎么摆

Grid 的对齐比 Flex 稍复杂，因为它同时有“网格整体对齐”和“项目内部对齐”两层意思。

你先抓住最重要的几组：

- `justify-items`
- `align-items`
- `justify-content`
- `align-content`
- `justify-self`
- `align-self`

### 1. `justify-items` 和 `align-items`

它们控制的是：**每个 grid item 在自己单元格里的对齐方式**。

```css
.container {
  display: grid;
  justify-items: center;
  align-items: center;
}
```

表示所有项目都在各自格子内部居中。

其中：

- `justify-items` 控制水平方向
- `align-items` 控制垂直方向

这里和 Flex 不一样。Grid 的 `justify-items` / `align-items` 不再围绕“主轴、交叉轴”，而是更接近字面含义：横向与纵向。

------

### 2. `justify-content` 和 `align-content`

这两个控制的是：**整个网格在容器里的对齐方式**。

只有当整个网格尺寸小于容器，且存在多余空间时，才看得出效果。

比如容器很宽，但你定义的网格总宽度没有占满，这时可以用：

```css
justify-content: center;
```

让整张网格在容器中横向居中。

所以你可以这样区分：

- `justify-items / align-items`：项目在格子里怎么对齐
- `justify-content / align-content`：整张网格在容器里怎么对齐

------

### 3. `justify-self` 和 `align-self`

如果你想让某一个项目单独例外，可以给它自己设置：

```css
.item {
  justify-self: end;
  align-self: start;
}
```

表示这个 item 在自己的格子中：

- 水平靠右
- 垂直靠上

这和 Flex 的 `align-self` 有点类似，但 Grid 里它被拆成两个方向，控制更细。

------

## 九、Grid 最常见的实战写法，应该怎么理解

真正掌握 Grid，不是记住属性表，而是看到布局需求时，脑中能迅速翻译成网格。

下面是几个最典型的场景。

### 1. 三列等宽卡片布局

```css
.list {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
}
```

非常适合卡片列表、商品列表、功能入口宫格。

------

### 2. 左窄右宽的页面结构

```css
.layout {
  display: grid;
  grid-template-columns: 240px 1fr;
  gap: 20px;
}
```

左侧固定导航，右侧内容自适应，这是后台布局的经典模式。

------

### 3. 页头 + 侧边栏 + 主内容 + 页脚

```css
.layout {
  display: grid;
  grid-template-columns: 240px 1fr;
  grid-template-rows: 80px 1fr 60px;
  grid-template-areas:
    "header header"
    "sidebar main"
    "footer footer";
  min-height: 100vh;
}
```

这已经是一个完整页面骨架了。

------

### 4. 响应式卡片网格

这是 Grid 最实战的一种写法：

```css
.list {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 16px;
}
```

这句很重要，你最好真正吃透。

它的意思是：

- 自动决定一行放多少列
- 每列最小 220px
- 如果空间充足，每列可以继续扩张到 1fr

于是浏览器会自动根据屏幕宽度调整一行显示几个卡片，而你不需要手写多个媒体查询。

这就是 Grid 在响应式布局里极有价值的一点。

这里顺便说一下：

- `auto-fit`
- `auto-fill`

它们都常和 `repeat()` 配合出现。

一般你先记住最常用的：

```css
repeat(auto-fit, minmax(220px, 1fr))
```

它非常适合自适应网格。

可以先粗略理解为：

> 尽量往一行里塞下更多列，但每列不能小于 220px。

------

## 十、Grid 最容易踩坑的地方

这部分很关键，因为很多人 Grid 学了一半，问题都卡在这里。

### 1. 把 Grid 当成“二维版 Flex”，但没先画网格

Grid 不是“开了就自己变成高级布局”。它最大的特点是你得先定义列和行。

如果只是写：

```css
.container {
  display: grid;
}
```

但没有定义列，布局未必会按你想的方式展开。

所以 Grid 的第一反应应该是：

> 我要几列？这些列怎么宽？行怎么高？

------

### 2. `fr` 不是“百分比”

`1fr` 不是固定 25%、50% 这种概念。它是**剩余空间的比例单位**。
只有在扣除固定尺寸、gap 等之后，剩下的空间才拿来按 fr 分。

所以它比百分比更灵活，但也更依赖整体计算。

------

### 3. `justify-items` 和 `justify-content` 混淆

这个是高频坑。

- `justify-items`：单个项目在自己格子里怎么摆
- `justify-content`：整个网格作为整体，在容器里怎么摆

一个管“格子里的内容”，一个管“整张网格”。

------

### 4. `grid-template-areas` 命名区域不连续

例如你这样写：

```css
grid-template-areas:
  "header header"
  "main sidebar"
  "main footer";
```

如果某个区域名字拼出来不是矩形，就会有问题。
Grid 命名区域要求同一区域必须是连续矩形，不能拐弯。

------

### 5. 明明设置了跨列跨行，但结果和预期不一样

这通常不是 `grid-column` 写错，而是你对“线号”理解偏了。

记住：**你定位的是线，不是格子编号。**

比如三列网格：

- 有 4 条竖线
- `grid-column: 1 / 3` 表示从第 1 条线到第 3 条线
- 实际占的是前两列

这点一定要想清楚。

------

### 6. 自动行高度失控

如果内容很多，而你没控制自动生成行高，某些行可能被内容撑得很夸张。

这时往往需要：

```css
grid-auto-rows: 120px;
```

或者用更灵活的 `minmax()` 控制范围。

------

## 十一、什么时候用 Grid，什么时候用 Flex

这点一定要建立清楚，不然会经常“工具选错”。

当你的需求是：

- 一组按钮横向排列
- 一行里的左右对齐
- 某个组件内部横排或竖排
- 图标和文字在一条轴上对齐

优先考虑 Flex。

当你的需求是：

- 几行几列的二维结构
- 页面整体版式
- 宫格卡片
- 某元素横跨几列、纵跨几行
- 明确的区域划分

优先考虑 Grid。

实际开发里最常见的组合是：

> 页面外层骨架用 Grid，组件内部细节用 Flex。

比如整个后台页面：

- 外层：header / sidebar / main / footer → 用 Grid
- 顶栏里的 logo、搜索框、按钮组 → 用 Flex
- 卡片头部的标题和操作按钮 → 用 Flex

这个组合非常自然。

------

## 十二、你以后写 Grid，应该按这个顺序思考

以后看到一个布局，别直接开始试属性。最好按这个顺序想：

先判断这是不是真正的二维布局。
如果是，先想需要几列、几行。
再确定列宽和行高应该怎么定义，是固定、`fr`、还是 `minmax()`。
然后决定项目是自动流入，还是要手动指定位置。
如果是页面结构，再考虑是否用 `grid-template-areas`。
最后再处理格子里的对齐和整张网格的对齐。

你会发现 Grid 的正确思考顺序其实是：

> 先画网格，再放项目，最后再微调对齐。

这和 Flex 很不一样。Flex 更像“先排项目，再调整空间”；Grid 更像“先规划格局，再填内容”。

------

## 十三、最后把 Grid 压缩成一套真正能记住的理解

如果你学完后只想带走最重要的内容，那就记住下面这些：

Grid 是二维布局系统，同时处理行和列。
使用 Grid 时，要先定义网格，再放项目。
最重要的容器属性是 `grid-template-columns`、`grid-template-rows` 和 `gap`。
`fr` 是剩余空间比例单位，是 Grid 中最核心的尺寸方式。
`repeat()` 用来简化重复轨道，`minmax()` 用来控制尺寸范围。
项目可以通过 `grid-column`、`grid-row` 指定位置，并且可以跨列跨行。
页面级布局非常适合用 `grid-template-areas` 直接画区域。
默认自动布局是按行填充，不够的行会自动生成。
`justify-items` / `align-items` 控制项目在格子里的对齐，`justify-content` / `align-content` 控制整张网格的对齐。
Grid 适合页面骨架、宫格布局、复杂二维结构；Flex 更适合组件内部的一维排列。

你真正把这些吃透，Grid 就不再是一堆零散属性，而是一套非常清晰的布局语言。