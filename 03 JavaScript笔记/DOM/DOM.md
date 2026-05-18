# DOM 编程核心笔记 

### 1. 什么是 DOM？

DOM (Document Object Model) 是浏览器将 HTML 文档解析成的一个**树状结构**。

- **节点 (Node)**：树上的每一个点（标签、文本、注释）都是节点。
- **元素 (Element)**：特指 HTML 标签节点（如 `<div>`, `<body>`）。
- **核心作用**：它是 JS 与 HTML 交互的**接口 (API)**。

------

### 2. 获取元素

这是第一步，先找到你要操作的对象。

#### 🏆 现代推荐方法 (类似于 CSS 选择器)

这组方法最灵活，支持 ID、类、属性等所有 CSS 写法。

```JavaScript
// 1. 获取单个元素 (首次匹配到的第一个)
const title = document.querySelector('.main-title'); 
const submitBtn = document.querySelector('#submit');
const firstLi = document.querySelector('ul li:first-child');

// 2. 获取多个元素 (返回 NodeList)
// ⚠️ 注意：NodeList 不是数组，但可以使用 forEach
const allButtons = document.querySelectorAll('.btn');

allButtons.forEach(btn => console.log(btn));
```

#### 🏚️ 传统方法 (兼容性极好，但略显繁琐)

```JavaScript
const box = document.getElementById('box'); // 仅通过 ID
const items = document.getElementsByClassName('item'); // 返回 HTMLCollection (实时集合)
const tags = document.getElementsByTagName('div');
```

> **⚡ 领航员提示 (Gotcha)**：
>
> `querySelectorAll` 返回的是 **静态** NodeList（快照），而 `getElementsBy...` 返回的是 **动态** 集合（HTMLCollection，DOM 变它也变）。**现代开发 99% 的情况推荐用 `querySelector / querySelectorAll`。**

------

### 3. 操作内容与属性

#### 修改文本内容

```JavaScript
const heading = document.querySelector('h1');

// ✅ textContent (推荐): 获取/设置纯文本，包括隐藏元素的文本，性能好
heading.textContent = 'Welcome Back!'; 

// ⚠️ innerHTML: 解析 HTML 标签。有 XSS 安全风险，仅在必须插入 HTML 时使用
heading.innerHTML = '<span style="color:red">Hello</span>'; 

// ℹ️ innerText: 仅获取“人类可见”的文本（受 CSS 样式影响）
```

#### 修改样式

```JavaScript
const box = document.querySelector('.box');

// 1. 直接修改内联样式 (优先级高，但写法繁琐)
box.style.backgroundColor = '#f00'; // 注意：CSS 的 background-color 变成驼峰命名
box.style.fontSize = '20px';

// 2. ✅ 操作 CSS 类名 (最佳实践)
// 推荐将样式写在 CSS 文件中，JS 只负责切换类名
box.classList.add('active');    // 添加类
box.classList.remove('hidden'); // 删除类
box.classList.toggle('dark-mode'); // 切换：有则删，无则加
const hasClass = box.classList.contains('active'); // 检查是否存在
```

#### 操作属性 

```JavaScript
const link = document.querySelector('a');

// 标准属性
const href = link.getAttribute('href'); 
link.setAttribute('href', 'https://google.com');
link.hasAttribute('target'); // true/false
link.removeAttribute('target');

// 🔥 Data 属性 (自定义数据)
// HTML: <div id="user" data-id="123" data-role="admin"></div>
const user = document.querySelector('#user');
console.log(user.dataset.id);   // "123"
console.log(user.dataset.role); // "admin"
```

------

### 4. DOM 遍历

有时你需要根据当前元素去找它的“亲戚”。

```JavaScript
const el = document.querySelector('.child');

// 1. 向上找 (父级)
const parent = el.parentElement;
// 查找最近的符合 CSS 选择器的祖先 (非常有用！)
const card = el.closest('.card'); 

// 2. 向下找 (子级)
const children = el.children; // 仅包含元素节点 (HTMLCollection)
const first = el.firstElementChild;
const last = el.lastElementChild;

// 3. 左右找 (兄弟)
const prev = el.previousElementSibling;
const next = el.nextElementSibling;
```

------

### 5. DOM 节点的增删

动态改变网页结构。

```JavaScript
// 1. 创建元素
const newDiv = document.createElement('div');
newDiv.classList.add('message');
newDiv.textContent = 'Data Saved!';

// 2. 插入元素
const container = document.querySelector('.container');

// ✅ 现代插入 API (更直观)
container.append(newDiv);  // 放在内部的最后
container.prepend(newDiv); // 放在内部的最前
container.before(newDiv);  // 放在容器本身的前面 (做兄弟)
container.after(newDiv);   // 放在容器本身的后面

// 3. 删除元素
const itemToDelete = document.querySelector('.trash');
itemToDelete.remove(); // 直接自杀
// 老式写法: itemToDelete.parentElement.removeChild(itemToDelete);
```

------

### 6. 事件监听 —— **重中之重**

这是交互的核心。

#### 基础监听

```JavaScript
const btn = document.querySelector('.btn');

// ✅ addEventListener (推荐)
// 优点：可以给同一个事件绑定多个函数，支持选项配置
btn.addEventListener('click', function(e) {
  console.log('Button Clicked!');
});

// ❌ btn.onclick = function() {...} (不推荐)
// 缺点：后面的赋值会覆盖前面的，导致难以维护
```

#### 事件对象

浏览器会自动传入一个参数 `e` (或 event)，包含事件的所有细节。

```JavaScript
input.addEventListener('keydown', function(e) {
  console.log(e.key); // 按下了哪个键，例如 "Enter"
  
  // 阻止默认行为 (非常重要！)
  // 例如：阻止表单提交刷新页面、阻止链接跳转
  // e.preventDefault(); 
});
```

#### 🔥 进阶：事件冒泡与委托

- **冒泡 (Bubbling)**：当你点击一个按钮，事件不仅仅发生在按钮上，还会向上传递给父容器、Body、HTML、Document。
- **事件委托 (Delegation)**：利用冒泡原理，把事件绑定在父元素上，管理所有子元素的事件（性能优化神器）。

```JavaScript
// 场景：列表中有很多 li，或者 li 是动态生成的
const list = document.querySelector('ul');

list.addEventListener('click', function(e) {
  // 检查真正被点击的是不是 li
  if (e.target.closest('li')) {
    console.log('你点击了列表项:', e.target.textContent);
  }
});
// 优点：只需要绑定 1 次事件，而不是给 100 个 li 绑定 100 次。
```

------

### 7. 性能与生命周期

- **DOMContentLoaded**：HTML 解析完成，DOM 树构建完毕（图片可能还没加载完）。这是执行 JS 初始化逻辑的最佳时机。

  ```JavaScript
  document.addEventListener('DOMContentLoaded', () => {
    console.log('DOM ready!');
  });
  ```

- **load**：页面所有资源（图片、CSS）都加载完毕。
