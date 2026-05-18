# CSS Flex 布局完全笔记

Flex 不是一堆零散属性，而是一套很完整的布局思维。很多人学不透，不是因为属性太难，而是因为一开始就陷入“背属性”，没有先建立整体模型。

你要真正掌握 Flex，只需要按下面这个顺序理解：

1. 它到底在解决什么问题
2. 它的核心坐标系是什么
3. 容器控制什么，子项控制什么
4. 空间是怎么分的
5. 常见布局怎么翻译成 Flex
6. 哪些地方最容易踩坑

只要这六件事真正打通，Flex 基本就算掌握了。

------

## 一、Flex 到底是什么

Flex 是 **Flexible Box Layout**，也就是“弹性盒子布局”。它最核心的能力是：

- 让一组元素沿着一个方向排列
- 控制它们之间如何分配剩余空间
- 控制它们在这个方向以及垂直方向上的对齐方式

它本质上是一个**一维布局系统**。

这里“一维”很关键。意思不是它只能横着排，而是说它每次主要解决的是**一个方向上的布局问题**。这个方向可以是横向，也可以是纵向，但重点始终是一条主线。

所以你可以这样理解：

- 需要处理“一行怎么排”“一列怎么排”时，Flex 非常强
- 需要同时精确控制“行和列”时，更适合 Grid

例如：

- 导航栏左右排布，用 Flex
- 卡片头部图标和文字对齐，用 Flex
- 按钮组、工具栏、表单行，用 Flex
- 页面整体宫格区域划分，常用 Grid

一句话概括：

> Flex 擅长处理一组元素在一个方向上的排列、伸缩和对齐。

------

## 二、学 Flex 先建立唯一核心：主轴和交叉轴

Flex 里几乎所有属性，最终都绕不开两个概念：

-不开两个概念：

- **主轴（main axis）**
- **交叉轴（cross axis）**

这是整个 Flex 的底层坐标系。

默认情况下，只要一个元素设置了：

```css
.container {
  display: flex;
}
```

那么它的子元素就会沿着**主轴**排列。默认主轴是水平方向，也就是从左到右。与主轴垂直的方向，就是交叉轴，也就是垂直方向。

所以默认状态下：

- 主轴：横向
- 交叉轴：纵向

这一步必须真正理解，因为之后你会频繁遇到两个属性：

- `justify-content`
- `align-items`

它们并不是一个管“水平”，一个管“垂直”。这是初学者最容易误解的地方。

正确说法是：

- `justify-content` 控制**主轴**上的对齐
- `align-items` 控制**交叉轴**上的对齐

也就是说，它们控制的不是固定方向，而是**相对于轴线的方向**。一旦主轴变了，它们控制的实际方向也会跟着变。

比如默认 `flex-direction: row` 时：

- 主轴是横向
- `justify-content` 控制横向对齐
- `align-items` 控制纵向对齐

但如果改成：

```css
.container {
  display: flex;
  flex-direction: column;
}
```

那么：

- 主轴变成纵向
- 交叉轴变成横向
- `justify-content` 改为控制纵向对齐
- `align-items` 改为控制横向对齐

这就是为什么很多人明明背了属性，却总感觉一上手就乱。根本原因不是记不住，而是没有先把“轴”的概念建立起来。

你以后看到任何 Flex 布局，第一反应都应该是：

> 主轴现在朝哪里？

只要这个问题想清楚，后面的属性选择就很顺了。

------

## 三、Flex 的两个角色：容器和项目

Flex 中只有两类角色：

- **Flex 容器（flex container）**
- **Flex 项目（flex item）**

设置了 `display: flex` 的元素，就是 Flex 容器。它的**直接子元素**，就是 Flex 项目。

例如：

```html
<div class="container">
  <div class="item">A</div>
  <div class="item">B</div>
  <div class="item">C</div>
</div>
.container {
  display: flex;
}
```

在这个结构里：

- `.container` 是容器
- 三个 `.item` 是项目

要特别注意一点：**只有直接子元素才是 flex item**。孙子元素不会自动进入这一层 Flex 规则中。很多布局写不出效果，往往就是层级没看清。

Flex 开启以后，浏览器会对这些直接子元素采用弹性布局规则。它们不再像普通块元素那样独占一行，而会按照主轴进行排列，并参与弹性空间计算。

------

## 四、容器负责什么：方向、换行、对齐、间距

容器属性决定的是“这组 item 整体怎么排”。

最核心的容器属性，真正高频的就这几个：

- `flex-direction`
- `flex-wrap`
- `justify-content`
- `align-items`
- `align-content`
- `gap`

### 1. `flex-direction`：决定主轴方向

它决定项目沿哪个方向排列。

```css
flex-direction: row;
```

表示主轴水平，从左到右。这是默认值。

```css
flex-direction: row-reverse;
```

表示水平，但方向反转，从右到左。

```css
flex-direction: column;
```

表示主轴垂直，从上到下。

```css
flex-direction: column-reverse;
```

表示垂直，但方向反转，从下到上。

这个属性最重要的意义，不只是“横排还是竖排”，更重要的是它会直接改变后续所有对齐属性的参照方向。因为主轴变了，`justify-content` 和 `align-items` 的实际作用方向也会跟着变。

所以学到这里，请建立一个非常重要的记忆：

> `flex-direction` 决定主轴是谁，后面所有对齐逻辑都跟着它走。

------

### 2. `flex-wrap`：空间不够时要不要换行

默认情况下，Flex 容器是**不换行**的：

```css
flex-wrap: nowrap;
```

这意味着如果子项总宽度超过容器，浏览器会优先尝试压缩它们，而不是自动换到下一行。

如果你希望项目放不下时换行：

```css
flex-wrap: wrap;
```

这样一旦一行排不下，多余的项目就会掉到下一行。

还有一个 `wrap-reverse`，也是换行，但行堆叠方向反过来。这个不常用，知道有这个值就够了。

Flex 常常被人误以为“会自动智能换行”，其实默认并不会，默认是尽量挤在一行里。想换行，必须明确写 `wrap`。

------

### 3. `justify-content`：主轴上的对齐方式

这是 Flex 最核心的属性之一。

它控制的是：**项目在主轴上怎么排布**。

常见值有：

```css
justify-content: flex-start;
justify-content: flex-end;
justify-content: center;
justify-content: space-between;
justify-content: space-around;
justify-content: space-evenly;
```

它们的含义分别是：

`flex-start`：靠主轴起点对齐。默认就是这个。
`flex-end`：靠主轴终点对齐。
`center`：在主轴上居中。
`space-between`：首尾贴边，中间项目之间平均留白。
`space-around`：每个项目两边都有空间，但边缘空间只有中间的一半。
`space-evenly`：所有空隙完全相等，包括边缘。

比如默认横向主轴下：

```css
.container {
  display: flex;
  justify-content: center;
}
```

表示的是横向居中。

但如果主轴改成纵向：

```css
.container {
  display: flex;
  flex-direction: column;
  justify-content: center;
}
```

那它就变成纵向居中。

所以不要把 `justify-content` 记成“水平对齐”，而要记成：

> 主轴对齐。

------

### 4. `align-items`：项目在交叉轴上怎么对齐

`align-items` 控制的是**所有项目**在交叉轴上的对齐方式。

常见值：

```css
align-items: stretch;
align-items: flex-start;
align-items: flex-end;
align-items: center;
align-items: baseline;
```

默认值是 `stretch`。意思是：如果项目在交叉轴方向上没有明确尺寸，浏览器会尝试把它们拉伸到和容器一样高（或一样宽，取决于交叉轴方向）。

`flex-start` 表示交叉轴起点对齐。
`flex-end` 表示交叉轴终点对齐。
`center` 表示交叉轴居中。
`baseline` 表示按文本基线对齐，适合一行中有不同字号文字时使用。

最经典的例子，是一个盒子内的水平垂直居中：

```css
.container {
  display: flex;
  justify-content: center;
  align-items: center;
}
```

默认 `row` 情况下：

- `justify-content: center` 负责横向居中
- `align-items: center` 负责纵向居中

于是形成真正的双轴居中。

但请你继续从“轴”的角度理解，而不是死背成“一个横向一个纵向”。因为一旦 `flex-direction` 改成 `column`，它们的实际方向就对调了。

------

### 5. `align-content`：多行时，行与行怎么分布

这是最容易混淆的属性之一。

它和 `align-items` 的区别在于：

- `align-items` 管的是**每个项目**
- `align-content` 管的是**多行整体**

它只在下面几个条件同时满足时才明显生效：

1. 容器允许换行，也就是 `flex-wrap: wrap`
2. 项目确实分成了多行
3. 容器在交叉轴方向有多余空间

如果只有一行，或者虽然写了 `wrap` 但实际上没有换行，那么 `align-content` 基本看不出效果。

常见值和 `justify-content` 很像：

```css
align-content: flex-start;
align-content: flex-end;
align-content: center;
align-content: space-between;
align-content: space-around;
align-content: space-evenly;
align-content: stretch;
```

你可以这样记：

> `align-items` 是“项目怎么站”
> `align-content` 是“多行怎么摆”

如果项目只有一行，就不要指望 `align-content` 帮你对齐。

------

### 6. `gap`：项目之间的间距

现代 Flex 布局里，`gap` 非常值得优先使用。

```css
.container {
  display: flex;
  gap: 16px;
}
```

它表示 item 与 item 之间间距是 16px。

相比过去习惯在子元素上写 `margin-right`，`gap` 有明显优势：

- 不需要单独处理最后一个元素的 margin
- 横向、纵向、多行布局都更统一
- 间距从容器统一管理，代码更清晰
- 更适合组件化和复用

还可以拆开写：

```css
row-gap: 12px;
column-gap: 20px;
```

或者：

```css
gap: 12px 20px;
```

这表示行间距 12px，列间距 20px。

在现代项目里，只要浏览器环境允许，优先考虑 `gap`，它比给每个 item 写 margin 干净得多。

------

## 五、子项负责什么：顺序、伸缩、基准尺寸、单独对齐

如果说容器决定“整体怎么排”，那么子项属性决定的就是“这个 item 自己如何参与分配”。

最重要的子项属性有：

- `order`
- `flex-grow`
- `flex-shrink`
- `flex-basis`
- `flex`
- `align-self`

### 1. `order`：视觉顺序

默认所有 item 的 `order` 都是 `0`。数值越小，越靠前显示。

```css
.a { order: 2; }
.b { order: 1; }
.c { order: 3; }
```

最终显示顺序是：b、a、c。

但一定要注意，`order` 改变的是**视觉顺序**，不是 DOM 结构顺序。也就是说：

- HTML 源码顺序没变
- 键盘导航顺序可能没变
- 屏幕阅读器语义可能仍按原结构读

所以 `order` 可以用于一些轻度视觉调整，但不要拿它大量替代真实的结构设计。

------

### 2. `flex-grow`：有剩余空间时，谁来长大

它表示项目在主轴方向上如何瓜分**剩余空间**。

默认值：

```css
flex-grow: 0;
```

表示这个 item 默认不主动扩张。

如果某个 item 写：

```css
.item {
  flex-grow: 1;
}
```

那它就会去吃掉剩余空间。

最常见的实战场景就是：

```css
.sidebar {
  width: 200px;
}

.main {
  flex-grow: 1;
}
```

左边固定宽度，右边自动占满剩余区域。

如果多个 item 都有 grow 值，那么它们按比例分配剩余空间。比如：

```css
.a { flex-grow: 1; }
.b { flex-grow: 2; }
.c { flex-grow: 1; }
```

剩余空间会按 1:2:1 分。

所以 `flex-grow` 的本质是：

> 当空间多出来时，谁有资格变大，按什么比例变大。

------

### 3. `flex-shrink`：空间不够时，谁来缩小

当所有子项的基准总大小超过容器时，就进入“压缩”阶段。这时由 `flex-shrink` 决定谁参与缩小，以及缩小比例。

默认值：

```css
flex-shrink: 1;
```

也就是说，默认 item 是允许缩小的。

这就是为什么你明明给元素写了宽度，它在 Flex 里仍可能被挤窄。因为那个宽度未必是最终宽度，它只是计算中的参考，空间不够时浏览器还会继续压缩。

如果你不希望一个项目被压缩，可以这样写：

```css
.item {
  flex-shrink: 0;
}
```

这很常见于：

- 图标不想被压扁
- 图片不想变形
- 固定按钮宽度不想被挤
- 侧边栏必须维持固定宽度

所以 `flex-shrink` 的本质是：

> 当空间不足时，谁愿意缩，按什么比例缩。

------

### 4. `flex-basis`：正式参与弹性计算前，这个项目先按多大看待

这是 Flex 最重要也最容易模糊的属性之一。

它表示：**项目在 grow/shrink 计算之前的基准尺寸**。

常见写法：

```css
flex-basis: auto;
flex-basis: 200px;
flex-basis: 30%;
```

如果是默认主轴 `row`，那么 `flex-basis` 主要决定主轴方向上的“起步宽度”；如果主轴是 `column`，它主要决定“起步高度”。

`flex-basis: auto` 的含义是：优先参考当前元素已有的尺寸设定，比如 `width`或`height`，如果没有，就参考内容本身大小。

最容易困惑的一点是：`flex-basis` 和 `width` 的关系。

在普通块布局里，你写 `width` 就是宽度。但在 Flex 里，如果同时写了：

```css
.item {
  width: 300px;
  flex-basis: 100px;
}
```

那么在主轴尺寸计算里，通常会优先按 `flex-basis: 100px` 作为基准，而不是直接按 `width: 300px`。

所以从 Flex 思维来说：

- `width` 更像普通尺寸声明
- `flex-basis` 更像“弹性计算的起点”

这也是为什么在 Flex 场景里，很多时候用 `flex-basis` 比单纯写 `width` 更准确。

------

### 5. `flex`：最常用的简写

`flex` 是下面三个属性的简写：

```css
flex: flex-grow flex-shrink flex-basis;
```

比如：

```css
flex: 1 1 200px;
```

表示：

- 可以增长
- 可以收缩
- 基准尺寸 200px

它是实战中最常见的写法之一。

#### `flex: 1`

这是最常见的形式，通常可理解为：

```css
flex: 1 1 0%;
```

它表示这个元素：

- 愿意参与剩余空间分配
- 也允许在空间不足时收缩
- 初始基准很小

所以多个 `flex: 1` 的元素，常常表现为平均分栏。

例如：

```css
.item {
  flex: 1;
}
```

三个 item 都写 `flex: 1`，它们通常会均分一整行。

#### `flex: auto`

```css
flex: auto;
```

大致等于：

```css
flex: 1 1 auto;
```

表示先按自身内容或既有尺寸作为基准，然后再参与伸缩。

#### `flex: none`

```css
flex: none;
```

大致等于：

```css
flex: 0 0 auto;
```

表示不增长、不收缩，按自身自然尺寸存在。

这是“内容决定大小，同时不参与弹性变化”的一种简洁写法。

在实际业务中，最常用的 `flex` 模式通常是这几种：

```css
flex: 1;          /* 自适应填充 */
flex: 0 0 240px;  /* 固定宽度 */
flex: none;       /* 不伸缩，保持自然尺寸 */
```

------

### 6. `align-self`：单独调整某个项目的交叉轴对齐

当容器上统一设置了 `align-items` 后，如果其中某个项目想单独例外，可以用 `align-self`。

```css
.container {
  display: flex;
  align-items: center;
}

.special {
  align-self: flex-start;
}
```

这时大多数项目都按交叉轴居中，只有 `.special` 自己靠交叉轴起点对齐。

它的作用本质上就是：

> 覆盖容器统一对齐规则，为单个项目单独指定交叉轴位置。

------

## 六、Flex 真正的运行逻辑：先定基准，再算空间，再做对齐

你学 Flex，不能只停留在“这个属性有什么值”，还要知道浏览器大致在怎么想。

可以把 Flex 的核心过程理解成三步。

### 第一步：先给每个项目一个基准尺寸

这个基准通常来自：

- `flex-basis`
- 或 `width / height`
- 或内容本身大小

浏览器会先估算：每个子项“本来想占多大”。

### 第二步：比较总和和容器空间

如果所有子项基准尺寸加起来 **小于容器**，说明有剩余空间。此时浏览器会看 `flex-grow`，决定谁来吃掉这些多余空间。

如果所有子项基准尺寸加起来 **大于容器**，说明空间不够。此时浏览器会看 `flex-shrink`，决定谁需要收缩。

### 第三步：空间分完之后，再决定怎么对齐

这时候才轮到：

- `justify-content` 处理主轴对齐
- `align-items` 处理交叉轴对齐
- `align-content` 处理多行整体分布

所以 Flex 的底层思路可以概括成一句话：

> 先确定每个项目起步多大，再决定空间多了怎么分、空间少了怎么缩，最后决定怎么摆正。

这句话很重要，因为它能帮助你区分“尺寸问题”和“对齐问题”。很多时候布局写不对，不是对齐错了，而是空间分配前就已经出问题了。

------

## 七、最常见的 Flex 布局，怎么一眼翻译成代码

真正会 Flex，不是会背属性，而是能把自然语言需求快速翻译成布局代码。

下面是几个高频场景。

### 1. 左边固定，右边自适应

```html
<div class="layout">
  <aside class="sidebar">侧边栏</aside>
  <main class="main">主内容</main>
</div>
.layout {
  display: flex;
}

.sidebar {
  flex: 0 0 240px;
}

.main {
  flex: 1;
  min-width: 0;
}
```

思路很清晰：左边不长不缩，固定 240px；右边用 `flex: 1` 吃掉剩余空间。

------

### 2. 整体水平垂直居中

```css
.container {
  display: flex;
  justify-content: center;
  align-items: center;
}
```

默认主轴水平，所以一个管横向，一个管纵向。

------

### 3. 导航栏左右拉开

```css
.nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
```

Logo 在左，菜单在右，是最典型的 `space-between` 场景。

------

### 4. 按钮组横向排列，右对齐

```css
.actions {
  display: flex;
  justify-content: flex-end;
  gap: 8px;
}
```

注意：间距用 `gap`，不要在按钮上逐个写 `margin-right`。

------

### 5. 多个区块平均分列

```css
.row {
  display: flex;
  gap: 16px;
}

.col {
  flex: 1;
}
```

几个子项都写 `flex: 1`，就会自动均分剩余空间。

------

### 6. 放不下就换行的卡片列表

```css
.list {
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
}

.card {
  flex: 0 0 200px;
}
```

或者需要百分比分栏时：

```css
.card {
  flex: 0 0 calc(33.333% - 16px);
}
```

------

### 7. 某个元素被推到最右边

这是 Flex 中非常实用的一个技巧：

```css
.last {
  margin-left: auto;
}
```

比如：

```css
.toolbar {
  display: flex;
  gap: 12px;
  align-items: center;
}
<div class="toolbar">
  <button>返回</button>
  <button>保存</button>
  <button class="last">删除</button>
</div>
```

这里 `.last` 会被推到最右边。

原因是：在 Flex 布局中，主轴方向上的 `auto margin` 会吞掉剩余空间。它不是简单的“加个边距”，而是在参与空间分配。

这个技巧在很多工具栏、信息头部、列表项尾部都特别常见。

------

## 八、最容易踩坑的地方，一定要真正搞懂

这部分非常关键。很多人不是不会 Flex，而是总被这些细节卡住。

### 1. `justify-content` 和 `align-items` 老是反

根本解决方式不是死记，而是每次都先问自己：

> 主轴现在是什么方向？

主轴方向由 `flex-direction` 决定。
`justify-content` 永远看主轴。
`align-items` 永远看交叉轴。

只要你脑中先有轴，属性就不会乱。

------

### 2. `align-content` 明明写了却没效果

原因通常只有三个：

- 容器没有换行
- 实际上只有一行
- 交叉轴上没有多余空间

所以别把 `align-content` 当作 `align-items` 的高级版，它们根本不是一回事。

------

### 3. 文本省略号不生效，内容把布局撑爆

这是 Flex 实战中最经典的坑之一。

你可能写了：

```css
.title {
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
```

结果放在 flex item 里，文本仍然不肯缩，还把整行撑开。

这通常不是省略号写错了，而是因为这个 flex item 默认有最小尺寸限制，不愿意被压缩。

解决方式非常关键：

```css
.content {
  flex: 1;
  min-width: 0;
}
```

`min-width: 0` 在 Flex 中经常是“省略号生效开关”。

例如：

```html
<div class="row">
  <div class="avatar"></div>
  <div class="content">
    <div class="title">这是一段非常非常长的文本……</div>
  </div>
</div>
.row {
  display: flex;
  width: 300px;
}

.avatar {
  flex: 0 0 50px;
  height: 50px;
  background: #999;
}

.content {
  flex: 1;
  min-width: 0;
}

.title {
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
```

如果没有 `min-width: 0`，`.content` 可能不愿收缩，导致省略失败。

这个点你要重点记住。

------

### 4. 图片、图标、按钮被压扁

因为 Flex 子项默认 `flex-shrink: 1`，所以空间不足时它们会被压缩。

如果你不想让某个元素被挤变形，就明确写：

```css
.thumb,
.icon,
.button {
  flex-shrink: 0;
}
```

尤其是头像、商品图、操作按钮，经常需要这样处理。

------

### 5. 把 `text-align: center` 当成布局居中

`text-align: center` 只负责文本和内联内容在盒子内部的对齐，不负责盒子本身的布局位置。

如果你想让一个子元素整体居中，应该从父容器用 Flex 控制：

```css
.parent {
  display: flex;
  justify-content: center;
  align-items: center;
}
```

不要混淆“内容对齐”和“盒子对齐”。

------

### 6. 以为写了固定宽度就绝对不会变

在普通文档流中，`width` 往往比较稳定。但在 Flex 中，宽度只是尺寸计算的一部分。只要空间不足，而 `flex-shrink` 又不为 0，它就可能被继续压缩。

所以如果你真的要“固定不可缩”，更稳的写法是：

```css
.sidebar {
  flex: 0 0 240px;
}
```

这比单写 `width: 240px` 更符合 Flex 语义。

------

## 九、真正实战里最有价值的几个模板

下面这些几乎可以直接形成你的肌肉记忆。

### 1. 通用居中模板

```css
.center {
  display: flex;
  justify-content: center;
  align-items: center;
}
```

### 2. 左右两端模板

```css
.between {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
```

### 3. 固定 + 自适应模板

```css
.layout {
  display: flex;
}

.fixed {
  flex: 0 0 200px;
}

.auto {
  flex: 1;
  min-width: 0;
}
```

### 4. 按钮组模板

```css
.actions {
  display: flex;
  align-items: center;
  gap: 8px;
}
```

### 5. 自动换行卡片模板

```css
.cards {
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
}
```

这些模板之所以常用，是因为它们正好覆盖了 Flex 最核心的三种需求：

- 对齐
- 分空间
- 换行

------

## 十、怎么判断什么时候用 Flex，什么时候不用

Flex 很强，但也不是所有布局问题都该用它。

当你面对的是：

- 一行里的左右结构
- 一列里的上下结构
- 一组元素的对齐与间距
- 一部分固定，一部分自适应
- 工具栏、表单行、信息头部、导航项

优先考虑 Flex。

当你面对的是：

- 整个页面严格的行列网格
- 二维区域划分
- 明确的多行多列关系
- 仪表盘、宫格布局、复杂版式

优先考虑 Grid。

实际项目里很常见的做法是：

> 页面骨架用 Grid，组件内部用 Flex。

这是非常自然的搭配。

------

## 十一、你以后写 Flex，应该按这个顺序思考

这部分我建议你记下来。以后看到一个布局，不要上来就乱试属性，而是按下面顺序判断：

先看谁是容器，谁是项目。
再判断主轴应该朝哪边，是 row 还是 column。
然后想清楚要不要换行。
接着判断哪些元素固定，哪些元素自适应。
之后再决定主轴怎么对齐，也就是 `justify-content`。
最后才是交叉轴怎么对齐，也就是 `align-items` 或 `align-self`。

换句话说，Flex 的思考顺序不是“先居中”，而是：

> 方向 → 换行 → 空间分配 → 对齐

这才是正确顺序。

------

## 十二、最后把 Flex 压缩成一套真正能记住的理解

如果你学完后，只想带走最核心的内容，那就记住下面这些：

Flex 是一种一维布局模型。
它的所有规则都围绕主轴和交叉轴展开。
容器决定方向、换行、整体对齐和间距。
子项决定顺序、是否放大、是否缩小、起步大小和单独对齐。
空间多了看 `flex-grow`，空间少了看 `flex-shrink`，起步大小看 `flex-basis`。
`justify-content` 永远管主轴，`align-items` 永远管交叉轴。
默认不换行，想换行要写 `flex-wrap: wrap`。
文本省略在 Flex 里常常需要 `min-width: 0`。
固定宽度如果真不想缩，优先用 `flex: 0 0 xxxpx`。
多个 `flex: 1` 的元素，通常会平均分配空间。

你把这些真正吃透，Flex 就已经不是“会一点”，而是已经能独立拆布局了。
