# 06 CSS 显示模式 (`display`)

> **核心概念**：在 CSS 中，HTML 元素分为不同的“帮派”。有的独占一行（如 `div`），有的挤在一起（如 `span`）。`display` 属性就是用来**改变**这些元素帮派身份的魔法。

## 一、 三大核心显示模式

### 1. 块级元素 (`display: block`)

> **形象比喻**：霸道的方块，只有它自己。

- **默认标签**：`<div>`, `<p>`, `<h1>`-`<h6>`, `<ul>`, `<li>` 等。
- **核心特点**：
  1. **独占一行**：无论宽度多少，它总是另起一行。
  2. **宽高生效**：可以设置 `width` 和 `height`。
  3. **完全盒子模型**：`margin` 和 `padding` 的上下左右都有效。
  4. **容器特性**：默认宽度是父容器的 100%。

### 2. 行内/内联元素 (`display: inline`)

> **形象比喻**：像文字一样流动，谁也不挨着谁。

- **默认标签**：`<span>`, `<a>`, `<b>`, `<strong>` 等。
- **核心特点**：
  1. **并排显示**：一行放不下才会换行。
  2. **宽高无效**：**不能**设置 `width` 和 `height`（设置了也没用），大小由内容撑开。
  3. **盒子模型受限**：
     - 左右 `margin/padding` 有效。
     - **上下 `margin` 无效**（垂直方向推不开别人）。

### 3. 行内块元素 (`display: inline-block`)

> **形象比喻**：混血儿，结合了前两者的优点。

- **默认标签**：`<input>`, `<img>`, `<button>`, `<td>`。
- **核心特点**：
  1. **并排显示** (像行内)。
  2. **宽高生效** (像块级)。
  3. **完全盒子模型** (像块级)。
- **常用场景**：横向导航栏、商品列表、Tag 标签云。

------

## 二、 代码实战解析

三个非常经典的 `display` 应用场景，我把它们提取出来详细讲。

### 场景 1：侧边导航栏 (扩大点击范围)

**对应代码**：`.subbar li a { display: block; ... }`

- **问题**：`<a>` 标签默认是行内元素，它的大小只有文字那么大。如果只给 `<a>` 加背景色，用户必须精准点击到文字上才能跳转，体验很差。
- **解决方案**：
  - 将 `<a>` 转为 `display: block`。
  - **效果**：`<a>` 变成了块级，宽度会自动撑满整个 `<li>`。
  - **优势**：用户只要点到这一整行（包括文字旁边的空白处），都能触发链接。

### 场景 2：横向标签云 (设置宽高)

**对应代码**：`.list a { display: inline-block; ... }`

- **问题**：你想做一个像“热搜词”一样的横向列表，且每个词要有背景色、圆角和固定的高度。如果直接用 `<a>`（行内元素），设置 `height` 和 `width` 是不起作用的。
- **解决方案**：
  - 将 `<a>` 转为 `display: inline-block`。
  - **效果**：既能排成一行，又能设置宽高和圆角。

### 场景 3：去除行内块的“幽灵缝隙”

**对应代码**：`ul[class="box"] { font-size: 0; }`

- **现象**：当你把几个 `li` 设为 `inline-block` 让它们并排时，你会发现它们之间莫名其妙多了一点**白色的空隙**，怎么也去不掉。
- **原因**：这是因为你在 HTML 代码里换行了！浏览器把代码里的**换行符**当成了一个**空格字符**渲染出来了。
- **解决方案 (你的笔记里写的)**：
  1. 给父元素 (`ul`) 设置 `font-size: 0;` (把空格的大小变成 0，看不见了)。
  2. 再给子元素 (`li`) 单独设置 `font-size: 14px;` (让文字恢复正常大小)。

------

## 三、 标准代码

```HTML
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <title>CSS Display 详解</title>
  <style>
    /* === 基础重置 === */
    * { margin: 0; padding: 0; box-sizing: border-box; }
    ul { list-style: none; }
    a { text-decoration: none; }

    /* 
       案例1：侧边导航栏 (Block 的应用)
       核心技巧：把行内元素 a 转为 block，扩大点击区域
    */
    .subbar {
      width: 200px;
      background-color: #333;
      margin: 20px;
      padding: 10px 0;
    }

    .subbar a {
      /* 重点：转为块级，让链接占满一行 */
      display: block; 
      height: 40px;
      line-height: 40px; /* 文字垂直居中 */
      color: #fff;
      padding-left: 20px;
      /* 鼠标悬停变色 */
      transition: all 0.3s;
    }

    .subbar a:hover {
      background-color: orange;
    }

    /* 
       案例2：标签云 (Inline-Block 的应用)
       核心技巧：保留并排特性，同时启用宽高设置
    */
    .tag-list {
      margin: 20px;
    }

    .tag-list a {
      /* 重点：转为行内块，既能并排又能设宽高 */
      display: inline-block;
      height: 30px;
      line-height: 30px;
      padding: 0 15px;
      background-color: #f0f0f0;
      color: #333;
      border-radius: 15px; /* 圆角胶囊样式 */
      margin-right: 10px;  /* 标签之间的距离 */
    }

    .tag-list a:hover {
      background-color: orange;
      color: white;
    }

    /* 
       案例3：消除行内块缝隙 (经典面试题)
       核心技巧：父级字号设为0，子级重置字号
    */
    .no-gap-box {
      background-color: #eee;
      /* 关键步骤1：消除换行符产生的间隙 */
      font-size: 0; 
    }

    .no-gap-box li {
      /* 转为行内块 */
      display: inline-block;
      width: 80px;
      height: 80px;
      background-color: skyblue;
      text-align: center;
      line-height: 80px;
      
      /* 关键步骤2：恢复子元素的字体大小，否则文字看不见 */
      font-size: 16px; 
    }
    
    /*为了演示，给第二个li换个色*/
    .no-gap-box li:nth-child(even) {
      background-color: pink;
    }
  </style>
</head>

<body>

  <h3>1. 块级显示 (Block)：侧边栏菜单</h3>
  <div class="subbar">
    <ul>
      <li><a href="#">手机 / 运营商</a></li>
      <li><a href="#">家电 / 电视</a></li>
      <li><a href="#">电脑 / 平板</a></li>
    </ul>
  </div>

  <h3>2. 行内块显示 (Inline-Block)：标签云</h3>
  <div class="tag-list">
    <a href="#">HTML5</a>
    <a href="#">CSS3</a>
    <a href="#">JavaScript</a>
    <a href="#">Vue</a>
  </div>

  <h3>3. 消除缝隙技巧</h3>
  <ul class="no-gap-box">
    <li>盒子1</li>
    <li>盒子2</li>
    <li>盒子3</li>
    <li>盒子4</li>
  </ul>

</body>
</html>
```

